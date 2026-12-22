# Downstream Microservice Integration Guide

This guide explains how to connect any microservice — specifically Go services built on [`github.com/abeta-dev/go-libs`](https://github.com/abeta-dev/go-libs) (`v0.10.0+`) — to this centralized Cloud-Native Observability platform (`v0.7.1`).

---

## 1. The Three Telemetry Pillars

To achieve full cross-telemetry correlation across Prometheus, Loki, Tempo, and Grafana, every service must provide:

1. **Metrics**: Expose Prometheus OpenMetrics on `/metrics` using canonical low-cardinality RED counters/histograms (`http_requests_total`, `http_request_duration_seconds_bucket`, `http_client_requests_total`).
2. **Logs**: Emit structured JSON logs to `stdout` (or via OTLP HTTP/gRPC) with `trace_id` and `span_id` fields stored as Loki TSDB `v13` structured metadata — never as indexed stream labels — and with sensitive fields redacted before emission.
3. **Traces**: Export OTLP spans to the OpenTelemetry Collector (`:4317` gRPC / `:4318` HTTP), where `memory_limiter`, `transform/pii_redaction`, and `spanmetrics` protect backend storage and derive RED metrics on `:8889`.

---

## 2. Required Docker Compose Config Volume Mounts

When embedding this observability stack into a downstream repository's `docker-compose.yml`, mount **every** `rule_files` entry declared in `prometheus.yml` alongside the Collector, Loki, Tempo, and Grafana configuration files. Omitting any rule file mount causes Prometheus to fail rule loading on startup (enforced in this repository by `./scripts/check_docs_guardrails.sh`).

```yaml
services:
  prometheus:
    image: prom/prometheus:v2.55.1
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./prometheus/alerts.yml:/etc/prometheus/alerts.yml:ro
      - ./prometheus/alerts-rum.yml:/etc/prometheus/alerts-rum.yml:ro
      - ./prometheus/alerts-outbox-cdc.yml:/etc/prometheus/alerts-outbox-cdc.yml:ro
      - ./prometheus/alerts-infra-runtime.yml:/etc/prometheus/alerts-infra-runtime.yml:ro
      - ./prometheus/alerts-compliance-security.yml:/etc/prometheus/alerts-compliance-security.yml:ro
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.path=/prometheus"
      - "--web.enable-lifecycle"

  otel-collector:
    image: otel/opentelemetry-collector-contrib:0.119.0
    volumes:
      # Includes memory_limiter, transform/pii_redaction, spanmetrics, and servicegraph
      - ./otel-collector/otel-collector-config.yml:/etc/otelcol-contrib/config.yaml:ro
    command: ["--config=/etc/otelcol-contrib/config.yaml"]

  loki:
    image: grafana/loki:3.4.2
    volumes:
      - ./loki/loki-config.yml:/etc/loki/local-config.yaml:ro
    command: -config.file=/etc/loki/local-config.yaml

  tempo:
    image: grafana/tempo:2.7.2
    volumes:
      - ./tempo/tempo-config.yml:/etc/tempo.yaml:ro
    command: ["-config.file=/etc/tempo.yaml"]

  grafana:
    image: grafana/grafana:11.6.16
    volumes:
      - ./grafana/provisioning/datasources:/etc/grafana/provisioning/datasources:ro
      - ./grafana/provisioning/dashboards:/etc/grafana/provisioning/dashboards:ro
      - ./grafana/dashboards:/var/lib/grafana/dashboards:ro
```

---

## 3. Canonical SLI, Timeout & Outbound HTTP Client Wiring (`go-libs`)

Use `go-libs/telemetry`, `go-libs/ginmw`, and `go-libs/httpclient` together so every inbound request and outbound dependency call automatically aligns with the Canonical Availability SLI (`deploy/slo/canonical_sli.promql`), `HTTPRequestTimeoutSpike` (`status="504"`), and `OutboundHTTPClientErrorRateHigh` (`http_client_requests_total`).

### Step 1: Initialize OTLP Distributed Tracing (`telemetry`)

```go
package main

import (
	"context"

	"github.com/abeta-dev/go-libs/telemetry"
	"go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
)

func initTracer(ctx context.Context) (*telemetry.TracerProvider, func(context.Context) error, error) {
	// Create an instance-scoped TracerProvider configured with service metadata
	tp, cleanup, err := telemetry.NewTracerProvider(
		telemetry.WithServiceName("order-service"),
		telemetry.WithServiceVersion("0.7.1"),
		telemetry.WithEnvironment("production"),
		telemetry.WithSampleRate(1.0),
	)
	if err != nil {
		return nil, nil, err
	}

	// Export spans over OTLP gRPC to the OpenTelemetry Collector (:4317)
	exporter, err := otlptracegrpc.New(ctx,
		otlptracegrpc.WithInsecure(),
		otlptracegrpc.WithEndpoint("otel-collector:4317"),
	)
	if err != nil {
		return nil, nil, err
	}
	otelTP := sdktrace.NewTracerProvider(sdktrace.WithBatcher(exporter))
	telemetry.InitProvider(otelTP)
	return tp, cleanup, nil
}
```

### Step 2: Wire `ginmw.Telemetry`, `ginmw.Timeout`, `ginmw.NewMetricsTracker` & `httpclient.NewInstrumented`

```go
package main

import (
	"net/http"
	"time"

	"github.com/abeta-dev/go-libs/ginmw"
	"github.com/abeta-dev/go-libs/httpclient"
	"github.com/gin-gonic/gin"
	"go.opentelemetry.io/otel"
)

func newRouter(outboundMetrics httpclient.Metrics) (*gin.Engine, *http.Client) {
	router := gin.New()
	router.Use(gin.Recovery())

	// 1. W3C Trace Context extraction/injection with normalized route labels (c.FullPath())
	router.Use(ginmw.Telemetry("order-service"))

	// 2. Canonical RED metrics (http_requests_total{service,status}, http_request_duration_seconds_bucket)
	//    Feeds deploy/slo/canonical_sli.promql, HighErrorRate, HighLatencyP99, and HTTPRequestTimeoutSpike.
	tracker := ginmw.NewMetricsTracker(ginmw.WithServiceName("order-service"))
	router.Use(ginmw.REDMetrics(tracker))
	router.GET("/metrics", ginmw.MetricsEndpoint(tracker))

	// 3. Request context deadline boundary (handlers / error middleware translate
	//    context.DeadlineExceeded into HTTP 504, tracked by HTTPRequestTimeoutSpike).
	router.Use(ginmw.Timeout(10 * time.Second))

	// 4. Outbound HTTP client pre-configured with DefaultTransport, OTel tracing,
	//    total timeout, per-attempt timeout, and Prometheus client metrics
	//    (export http_client_requests_total{service,target,status} for OutboundHTTPClientErrorRateHigh).
	outboundClient := httpclient.NewInstrumented(
		otel.Tracer("order-service"),
		5*time.Second,
		httpclient.WithPerAttemptTimeout(2*time.Second),
		httpclient.WithMetrics(outboundMetrics),
	)

	return router, outboundClient
}
```

> **Cardinality Guardrail**: Always normalize route templates (`c.FullPath()`, e.g., `/api/v1/orders/:id`) and logical downstream `target` names (`payment-gateway`) — never raw URLs, query strings, or entity UUIDs — to prevent Prometheus TSDB series explosions.

---

## 4. Redacted Structured Logging with Loki-to-Tempo Trace Correlation (`go-libs/logger`)

Combine `logger.NewRedactingHandler` and `logger.NewTraceContextHandler` so every `slog` JSON record:
1. Scrubs sensitive keys (`authorization`, `cookie`, `password`, `token`, `secret`, `api_key`) and credential patterns **before** leaving the process (defense-in-depth alongside the OTel Collector's `transform/pii_redaction` edge processor).
2. Automatically attaches `trace_id` and `span_id` from the active OpenTelemetry span in `ctx` so Loki TSDB `v13` indexes them as structured metadata and Grafana renders clickable **Logs → Tempo** hyperlinks.

```go
package main

import (
	"log/slog"
	"os"

	"github.com/abeta-dev/go-libs/logger"
	"github.com/abeta-dev/go-libs/telemetry"
	"github.com/gin-gonic/gin"
)

func initStructuredLogger() *slog.Logger {
	baseJSON := slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
		Level: slog.LevelInfo,
	})

	// Layer 1 (inner): Redact sensitive keys & Bearer/API-key patterns before serialization
	redactingHandler := logger.NewRedactingHandler(baseJSON)

	// Layer 2 (outer): Extract active OTel trace_id & span_id from ctx for Loki -> Tempo links
	traceCorrelatedHandler := logger.NewTraceContextHandler(redactingHandler, telemetry.TraceAndSpanID)

	appLogger := slog.New(traceCorrelatedHandler).With(
		"service", "order-service",
		"environment", "production",
	)
	slog.SetDefault(appLogger)
	return appLogger
}

func handleProcessOrder(c *gin.Context) {
	ctx, span := telemetry.StartSpan(c.Request.Context(), "order-service", "process-order")
	defer span.End()

	// trace_id and span_id are automatically injected by NewTraceContextHandler;
	// any sensitive attributes are scrubbed by NewRedactingHandler and OTel transform/pii_redaction.
	logger.FromContext(ctx).InfoContext(ctx, "processing order request",
		"order_id", "ord-9921",
		"status", "accepted",
	)

	c.JSON(200, gin.H{"status": "accepted"})
}
```

**Result in Grafana**:
When inspecting log lines in Loki (`{service="order-service"}`), `trace_id` is stored as TSDB `v13` structured metadata and automatically underlined as a clickable hyperlink that opens the exact distributed trace waterfall in Grafana Tempo.

---

## 5. Kubernetes Metrics Scrape Contract (`ServiceMonitor`)

In your microservice Helm chart, enable `ServiceMonitor` so Prometheus Operator scrapes `/metrics` automatically:

```yaml
serviceMonitor:
  enabled: true
  interval: 15s
  path: /metrics
  labels:
    release: kube-prometheus-stack
```

---

## 6. Local Development Integration

When testing locally using Docker Compose (`make up`), point downstream services to:
- **Metrics Scraper**: Prometheus auto-scrapes targets configured in `deploy/docker-compose/prometheus/prometheus.yml` and evaluates all mounted alert suites (`alerts.yml`, `alerts-rum.yml`, `alerts-outbox-cdc.yml`, `alerts-infra-runtime.yml`, `alerts-compliance-security.yml`).
- **Trace & Log Ingestion (OTLP)**: `localhost:4317` (gRPC) or `localhost:4318` (HTTP) via OpenTelemetry Collector (with `memory_limiter`, `transform/pii_redaction`, and `spanmetrics` active).
- **Direct Log Push (optional)**: Loki endpoint at `http://localhost:3100/loki/api/v1/push` (OTel Collector OTLP ingestion via `http://loki:3100/otlp` is preferred so edge PII redaction is applied uniformly).
