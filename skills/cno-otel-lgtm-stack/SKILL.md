---
name: cno-otel-lgtm-stack
description: OpenTelemetry Collector spanmetrics, edge PII redaction, Prometheus, Loki TSDB v13, Tempo, single-node host-loopback VPS profile, and 9 Grafana dashboard configuration patterns for github.com/abeta-dev/cloud-native-observability (v0.7.2).
---

# `cno-otel-lgtm-stack` Subskill (`v0.7.2`)

Key configuration paths:
- `compose.yaml`, `deploy/docker-compose/docker-compose.yml`, & `deploy/docker-compose/docker-compose.single-node.yml` (`deploy/docker-compose/single-node/`, `docs/SINGLE_NODE_VPS_GUIDE.md`)
- `deploy/docker-compose/otel-collector/otel-collector-config.yml`, `deploy/docker-compose/single-node/otel-collector-config.yml`, & `deploy/kubernetes/helm/otel-collector/values.yaml`
- `deploy/docker-compose/prometheus/prometheus.yml`
- `deploy/docker-compose/loki/loki-config.yml` & `deploy/kubernetes/helm/loki/values.yaml`
- `deploy/docker-compose/tempo/tempo-config.yml` & `deploy/kubernetes/helm/tempo/values.yaml`
- `deploy/docker-compose/grafana/provisioning/datasources/datasources.yml`
- `deploy/docker-compose/grafana/dashboards/{microservice-apm,platform-overview,logs-explorer,microservice-golden-signals,frontend-rum-errors,outbox-cdc-health,go-runtime-workers-cache,database-pool-storage,vps-host-edge-proxy}.json`

## 1. OpenTelemetry Collector Pipeline (`deploy/docker-compose/otel-collector/otel-collector-config.yml`)

- **Receivers**: `otlp` on `0.0.0.0:4317` (gRPC) and `0.0.0.0:4318` (HTTP).
- **Processors**:
  - `memory_limiter` MUST be first in every pipeline (`traces`, `metrics`, `logs`) to prevent OOM kills under traffic spikes.
  - `transform/pii_redaction` scrubs sensitive span/spanevent/log attributes (`authorization`, `cookie`, `set-cookie`, `password`, `passwd`, `token`, `secret`, `api_key`, `apikey`, `private_key`, `ssn`, `cvv`, `credit_card`, `card_number`, `aadhaar`, `pan`) and Go RE2-safe Bearer/JWT/provider-key/JSON-KV/email/PAN/Aadhaar/`+91` phone patterns before exporting to Tempo or Loki without corrupting `trace_id`, `span_id`, or RFC 4122 UUIDs.
  - `k8sattributes` (in `deploy/kubernetes/helm/otel-collector/values.yaml`) or `resource` (in Docker Compose / Single-Node VPS) enriches telemetry with pod/environment metadata.
  - `batch` MUST be last in every pipeline to group outgoing telemetry before export.
- **Connectors**:
  - `spanmetrics` and `servicegraph` consume `traces` and emit RED metrics to the dedicated `metrics/spanmetrics` pipeline (with stable SemConv `http.response.status_code` / `http.request.method` alongside legacy `http.status_code` / `http.method` dimensions).
- **Exporters**:
  - `otlp/tempo` (`tempo:4317` in Compose; `tempo-distributor.tracing.svc.cluster.local:4317` in Kubernetes) for traces
  - `prometheus/spanmetrics` (`0.0.0.0:8889` with `namespace: traces_spanmetrics`) for trace-derived spanmetrics (`metrics/spanmetrics` pipeline)
  - `prometheus/app` (`0.0.0.0:8890` with NO `namespace:` prefix) for OTLP-pushed application metrics (`metrics/app` pipeline), preserving canonical metric names
  - `otlphttp/loki` (`http://loki:3100/otlp` in Compose; `http://loki-gateway.logging.svc.cluster.local/otlp` in Kubernetes) for structured logs
  - Note: Escape OTTL capture-group backreferences as `$${1}` in collector YAML configs for strict confmap resolution (`0.119.0+`), and configure internal self-telemetry via `service.telemetry.metrics.readers` (`pull.exporter.prometheus` with `without_scope_info: true`, `without_type_suffix: true`, `without_units: true`) instead of deprecated `service.telemetry.metrics.address`.

## 2. Loki TSDB `v13` & High-Cardinality Guardrails (`deploy/docker-compose/loki/loki-config.yml`)

- Uses schema `v13` with `store: tsdb` and `allow_structured_metadata: true`.
- **Cardinality Rule**: Keep Loki stream labels restricted to low-cardinality resource attributes (`service.name`, `service`, `app`, `deployment.environment`, `deployment.environment.name`, `environment`, `level`). Store `trace_id`, `span_id`, `request_id`, `traceId`, `spanId`, and `requestId` in **structured metadata**, never as indexed stream labels.

## 3. OpenTelemetry Collector `spanmetrics` Connector (`:8889`)

- The OpenTelemetry Collector `spanmetrics` connector synthesizes RED metrics from OTLP trace spans and exposes them via the `prometheus` exporter on `:8889` (`namespace: traces_spanmetrics`).
- When querying trace-derived span metrics in Grafana (`deploy/docker-compose/grafana/dashboards/microservice-apm.json`) or Prometheus rules, always query `traces_spanmetrics_calls_total` and `traces_spanmetrics_duration_milliseconds_bucket`.

## 4. Grafana Datasource & Dashboard Provisioning (`deploy/docker-compose/grafana/`)

- Datasources (`deploy/docker-compose/grafana/provisioning/datasources/datasources.yml`) pre-wire:
  - Loki derived fields / structured metadata → Tempo (`trace_id`)
  - Tempo `tracesToLogsV2` & `serviceMap` → Loki & Prometheus
- All dashboard PromQL queries in `deploy/docker-compose/grafana/dashboards/*.json` and `deploy/terraform/modules/grafana_provisioning/files/microservice-golden-signals.json` are statically validated against the exported metrics catalog by `./scripts/check_version.sh`.
