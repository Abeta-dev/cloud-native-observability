# Frontend RUM & Runtime Error Telemetry

Guide for ingesting browser Real User Monitoring (RUM) metrics, unhandled JavaScript runtime exceptions, main-thread long-task freezes, and client-observed API errors into the OpenTelemetry + LGTM stack.

---

## 1. OTLP/HTTP Ingest Schema

Browser clients (e.g., `frontend-web`) emit telemetry batches via `POST /v1/metrics` and `POST /v1/logs` to the OpenTelemetry Collector HTTP receiver on port `4318` (typically fronted by `api-gateway` with CORS and rate limiting).

### Resource Attributes
| Attribute | Example Value | Cardinality Tier | Notes |
|---|---|---|---|
| `service.name` | `frontend-web` | Low (Indexed) | Mapped to Prometheus `service_name` label. |
| `deployment.environment` | `production` | Low (Indexed) | Environment partition (`staging`, `production`). |
| `service.version` | `1.4.2` | Low (Indexed) | Release SHA or SemVer tag for regression correlation. |

### Exported Prometheus Metrics
| Metric Name | Type | Labels | Description |
|---|---|---|---|
| `rum_frontend_errors_total` | Counter | `service_name`, `error_kind` | Total uncaught exceptions, unhandled promise rejections, and render boundary crashes (`error_kind` in `unhandled_exception`, `promise_rejection`, `render_error`). |
| `rum_ui_freeze_duration_ms_bucket` | Histogram | `service_name`, `le` | Browser main-thread freeze / long-task duration in milliseconds (`le` buckets: `100`, `250`, `500`, `1500`, `3000`, `+Inf`). |
| `rum_api_requests_total` | Counter | `service_name`, `status_class` | Client-observed HTTP fetch/XHR responses grouped by status class (`2xx`, `4xx`, `5xx`). |
| `rum_events_ingested_total` | Counter | `service_name` | Total RUM telemetry events accepted by the ingestion endpoint. |

### Example OTLP/HTTP JSON Payload (`POST /v1/metrics`)
```json
{
  "resourceMetrics": [
    {
      "resource": {
        "attributes": [
          { "key": "service.name", "value": { "stringValue": "frontend-web" } },
          { "key": "deployment.environment", "value": { "stringValue": "production" } }
        ]
      },
      "scopeMetrics": [
        {
          "scope": { "name": "rum-web-sdk", "version": "1.0.0" },
          "metrics": [
            {
              "name": "rum_frontend_errors_total",
              "sum": {
                "isMonotonic": true,
                "aggregationTemporality": 1,
                "dataPoints": [
                  {
                    "attributes": [
                      { "key": "service_name", "value": { "stringValue": "frontend-web" } },
                      { "key": "error_kind", "value": { "stringValue": "unhandled_exception" } }
                    ],
                    "asInt": "1"
                  }
                ]
              }
            }
          ]
        }
      ]
    }
  ]
}
```

---

## 2. PII Scrubbing & Cardinality Protection

Browser telemetry frequently originates from untrusted client contexts and must be sanitized before reaching Prometheus or Loki:

1. **Client-Side Sanitization**:
   - Strip query strings and URL fragments from route attributes (normalize `/users/12345/settings` to `/users/:id/settings`).
   - Redact authorization headers, bearer tokens, session cookies, and email addresses from error stack messages prior to `navigator.sendBeacon` or `fetch` dispatch.
   - Never attach user identifiers, IP addresses, or free-form URLs as Prometheus metric labels.
2. **Collector-Side Filtering**:
   - Use the OpenTelemetry Collector `attributes` and `transform` processors to drop non-allowlisted attributes (`http.request.header.authorization`, `client.address`, `enduser.id`) before forwarding logs to Loki or metrics to Prometheus.
   - Enforce a maximum batch payload limit and per-IP rate limit at `api-gateway` in front of `:4318`.

---

## 3. SLO Thresholds & Alerting Rules

Alerting rules are defined in [`deploy/docker-compose/prometheus/alerts-rum.yml`](../deploy/docker-compose/prometheus/alerts-rum.yml) with unit tests in [`deploy/docker-compose/prometheus/alerts-rum-test.yaml`](../deploy/docker-compose/prometheus/alerts-rum-test.yaml) and visualized in [`frontend-rum-errors.json`](../deploy/docker-compose/grafana/dashboards/frontend-rum-errors.json):

| Alert | PromQL Condition | Window | Severity | Target SLO |
|---|---|---|---|---|
| `FrontendUnhandledErrorBurst` | `sum(rate(rum_frontend_errors_total[5m])) by (service_name, error_kind) > 0.5` | `2m` | `warning` | `< 0.5` uncaught JS errors/sec per `error_kind` |
| `FrontendMainThreadFreezeSpike` | `histogram_quantile(0.95, sum(rate(rum_ui_freeze_duration_ms_bucket[5m])) by (le, service_name)) > 1500` | `2m` | `warning` | P95 main-thread freeze duration `<= 1500ms` |
| `FrontendAPIFiveXXSurge` | `(sum(rate(rum_api_requests_total{status_class="5xx"}[5m])) by (service_name) / (sum(rate(rum_api_requests_total{status_class!=""}[5m])) by (service_name) > 0)) > 0.02 and sum(increase(rum_api_requests_total{status_class!=""}[5m])) by (service_name) >= 20` | `2m` | `critical` | `>= 98.0%` client-observed API success ratio (min `20` req/5m floor) |
