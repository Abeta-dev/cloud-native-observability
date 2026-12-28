# cloud-native-observability · v0.7.2

> **Note on Repository History**: History reconstructed on 2026-09-11; see [CHANGELOG.md](CHANGELOG.md) for the real feature timeline.

[![CI](https://github.com/abeta-dev/cloud-native-observability/actions/workflows/ci.yml/badge.svg)](https://github.com/abeta-dev/cloud-native-observability/actions/workflows/ci.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/abeta-dev/cloud-native-observability/badge)](https://scorecard.dev/viewer/?uri=github.com/abeta-dev/cloud-native-observability)
[![Docs Portal](https://img.shields.io/badge/docs-abeta--dev.github.io%2Fcloud--native--observability-00ADD8?logo=read-the-docs&logoColor=white)](https://abeta-dev.github.io/cloud-native-observability/)
[![demo-app Coverage](https://img.shields.io/badge/demo--app%20coverage-100.0%25-brightgreen)](deploy/docker-compose/demo-app)
[![llms.txt](https://img.shields.io/badge/llms.txt-AI--Ready-7C3AED)](https://abeta-dev.github.io/cloud-native-observability/llms.txt)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.28+-326ce5.svg?logo=kubernetes&logoColor=white)](https://kubernetes.io)
[![Prometheus](https://img.shields.io/badge/Prometheus-v2.55+-e6522c.svg?logo=prometheus&logoColor=white)](https://prometheus.io)
[![Grafana](https://img.shields.io/badge/Grafana-v11.6+-f46800.svg?logo=grafana&logoColor=white)](https://grafana.com)
[![Loki](https://img.shields.io/badge/Loki-v3.4+-f46800.svg?logo=grafana&logoColor=white)](https://grafana.com/oss/loki/)
[![Tempo](https://img.shields.io/badge/Tempo-v2.7+-f46800.svg?logo=grafana&logoColor=white)](https://grafana.com/oss/tempo/)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-v0.119+-425CC7.svg?logo=opentelemetry&logoColor=white)](https://opentelemetry.io)
[![ArgoCD](https://img.shields.io/badge/GitOps-ArgoCD-ef6b48.svg?logo=argo&logoColor=white)](https://argo-cd.readthedocs.io)
[![Terraform](https://img.shields.io/badge/IaC-Terraform_1.5+-7b42bc.svg?logo=terraform&logoColor=white)](deploy/terraform)

An enterprise-grade, GitOps-ready **Cloud-Native Observability Platform** implementing the modern **LGTM Stack** (Loki, Grafana, Tempo, Prometheus / Thanos) unified with **OpenTelemetry (OTel)**, automated **Google SRE multi-window burn-rate SLO alerting**, production **incident runbooks**, and **trace-to-log cross-telemetry correlation**.

---

## 🏛️ System Architecture

```mermaid
flowchart TD
    subgraph "Microservices Layer"
        App["Microservice (e.g. go-libs)"]
        Ingress["API Gateway / Envoy"]
    end

    subgraph "OpenTelemetry Ingestion"
        OTelCol["OTel Collector Gateway\n(:4317 gRPC / :4318 HTTP)"]
    end

    subgraph "Distributed Storage Backends"
        Tempo["Grafana Tempo (Traces)\nS3 / GCS Long-Term Storage"]
        Loki["Grafana Loki (Logs)\nTSDB + Object Storage"]
        Prom["Prometheus / Thanos (Metrics)\n30-Day Retention"]
    end

    subgraph "Alerting & SRE Governance"
        AlertMgr["Alertmanager Cluster"]
        Slack["Slack (#alerts-warning)"]
        PagerDuty["PagerDuty (High-Urgency Page)"]
    end

    subgraph "Unified Visualization"
        Grafana["Grafana 11.6+ Single-Pane-of-Glass"]
    end

    App -->|OTLP Traces & Logs| OTelCol
    App -->|/metrics| Prom
    Ingress -->|OTLP Traces| OTelCol

    OTelCol -->|Spans| Tempo
    OTelCol -->|Span Metrics| Prom
    OTelCol -->|OTLP Logs| Loki

    Prom -->|SLO Alerts| AlertMgr
    AlertMgr --> Slack
    AlertMgr --> PagerDuty

    Tempo <-->|Trace-to-Logs| Grafana
    Loki <-->|Logs-to-Traces| Grafana
    Prom <-->|Metrics-to-Traces| Grafana
```

---

## ⚡ 1-Click Local Platform Sandbox

Experience the complete enterprise platform locally on your laptop with zero cloud dependencies:

```bash
# Clone the repository
git clone https://github.com/abeta-dev/cloud-native-observability.git
cd cloud-native-observability

# Spin up Prometheus, Loki, Tempo, OTel Collector, Grafana, Alertmanager, Demo App, and Traffic Generator
make up
```

### Access Endpoints

| Service | Port | Description | Credentials |
|---|:---:|---|---|
| **Grafana** | [`http://localhost:3000`](http://localhost:3000) | Unified visualization UI with pre-provisioned dashboards | Anonymous (Viewer) / `admin` with `GF_ADMIN_PASSWORD` (default `admin`) |
| **Prometheus** | [`http://localhost:9090`](http://localhost:9090) | Time-series metrics engine & PromQL console | None |
| **Tempo** | [`http://localhost:3200`](http://localhost:3200) | Distributed trace search and retrieval | None |
| **Loki** | [`http://localhost:3100`](http://localhost:3100) | Log stream query endpoint | None |
| **Alertmanager** | [`http://localhost:9093`](http://localhost:9093) | Alert routing, silencing, and notification dispatcher | None |
| **Demo App** | [`http://localhost:8080`](http://localhost:8080) | Reference microservice emitting RED metrics, spans, and structured logs | None |
| **OTel Collector** | `localhost:4317` (gRPC) / `localhost:4318` (HTTP) | OTLP telemetry ingestion gateway | None |

Every port binds to `127.0.0.1` by default. `make` targets run Compose against the root `compose.yaml`, so a `.env` file next to it is picked up (running `docker compose -f deploy/docker-compose/docker-compose.yml` directly ignores that `.env`). Data lives in named volumes and survives `make restart`; `make down` and `make clean` delete it. Loki keeps 7 days (`168h`, compactor retention) and Prometheus keeps `PROMETHEUS_RETENTION` (default `7d`).

#### Compose environment variables

| Variable | Default | Purpose |
|---|---|---|
| `CNO_BIND_ADDR` | `127.0.0.1` | Host address every published port binds to. |
| `GF_ADMIN_USER` | `admin` | Grafana admin user name. |
| `GF_ADMIN_PASSWORD` | `admin` | Grafana admin password. Only applied when the `grafana-data` volume is first created; after that, change it in Grafana or run `make down` to start fresh. |
| `GF_AUTH_ANONYMOUS_ENABLED` | `true` | Anonymous Viewer access to dashboards. Set `false` for anything beyond your own machine. |
| `PROMETHEUS_RETENTION` | `7d` | Prometheus TSDB retention. |

> [!WARNING]
> **Only set `CNO_BIND_ADDR=0.0.0.0` on a trusted network.** Prometheus (with `--web.enable-lifecycle`, so anyone who can reach it can `POST /-/reload` or `/-/quit`), Loki, Tempo, Alertmanager and the OTel Collector have no authentication, and Grafana allows anonymous viewing by default. Before binding beyond loopback, put these in `.env` next to `compose.yaml`:
>
> ```bash
> GF_ADMIN_PASSWORD=<a strong password>
> GF_AUTH_ANONYMOUS_ENABLED=false
> CNO_BIND_ADDR=0.0.0.0
> ```
>
> For a host reachable from the internet, use the single-node profile (`make up-single-node`), which keeps every port on `127.0.0.1` behind an authenticating reverse proxy.

### Synthetic Traffic Generation
The sandbox automatically runs a continuous traffic generator targeting `demo-app` to populate Prometheus metrics, Loki logs, and Tempo traces upon `make up`. You can also trigger additional bursts manually:
```bash
make traffic
```

---

## 🎯 Pre-Configured Grafana Dashboards

The platform automatically provisions production-grade Grafana dashboards with zero manual import required:

1. **Platform Overview & Telemetry Health** (`platform-overview.json`):
   - Real-time ingestion uptime for Prometheus, Loki, Tempo, and OTel Collector.
   - Global HTTP request throughput (RPS).
   - Ingestion memory footprint across backends.
2. **Microservice APM & Resilience Dashboard** (`microservice-apm.json`):
   - Outbound Circuit Breaker request throughput, failure rates, and state indicator (Closed / Half-Open / Open).
   - Worker pool task velocities (Submitted vs Completed vs Dropped).
   - Cache hit ratio percentages.
3. **Logs Explorer & Error Streams** (`logs-explorer.json`):
   - Centralized container log stream viewer.
   - Real-time error filter isolating 5xx events and stack traces.
4. **Microservice Golden Signals & RED Metrics** (`microservice-golden-signals.json`):
   - Request rate (RPS), HTTP 5xx error ratio, P50/P95/P99 latency distributions, and worker pool saturation.
5. **Frontend RUM & Runtime Errors** (`frontend-rum-errors.json`):
   - Uncaught JS errors by `error_kind`, browser main-thread freezes (> 1500ms P95), client-observed API 4xx/5xx ratio, and RUM ingest throughput.
6. **Transactional Outbox & CDC Health** (`outbox-cdc-health.json`):
   - Outbox pending queue depth, worker drain rate, dead-letter events (15m window), and CDC replication lag seconds.
7. **Go Runtime, Workers, Cache & Circuit Breakers** (`go-runtime-workers-cache.json`):
   - Go heap alloc/in-use/sys (`go_memstats_*`), GC pause duration & cycle rate (`go_gc_duration_seconds`), goroutine count (`go_goroutines`), bounded worker queue depth (`app_workerpool_queue_depth`), typed cache hit ratio (`app_cache_hits_total` / (`app_cache_hits_total` + `app_cache_misses_total`)), and circuit breaker states (`app_circuit_breaker_state`).
8. **Database Pool, Storage Capacity & Object Storage** (`database-pool-storage.json`):
   - Database connection pool saturation (`db_pool_checked_out` / `db_pool_max_open`), query P95 latency (`db_query_duration_seconds_bucket`), storage capacity with 14-day `predict_linear` forecast (`db_storage_used_bytes` / `db_storage_quota_bytes`), and object-storage operation rate, errors, and P95 latency.
9. **VPS Host & Reverse-Proxy Edge Telemetry** (`vps-host-edge-proxy.json`):
   - `node_exporter` CPU, memory, root filesystem saturation with 14-day forecast, open file descriptors, and TCP established connections alongside reverse-proxy edge RPS, status classes, P95 latency, and upstream health.

---

## 🔗 Cross-Telemetry Correlation (Zero Context Switching)

This platform configures native bidirectional correlation across telemetry types in Grafana:

- **Log to Trace**: Click any highlighted `trace_id` in a Loki log line to immediately jump to the trace in Grafana Tempo.
- **Trace to Log**: Click any span in Tempo to query Loki logs emitted by that exact pod during that span's timeframe.
- **Trace to Metric**: Visualize service dependency graphs and RED metrics derived directly from OTLP trace spans.

---

## 🚨 Google SRE Multiwindow Burn-Rate Alerting

Alerting follows Google's SRE Book (Chapter 5) multi-window multi-burn-rate standard to eliminate alert fatigue while preventing SLA breaches:

| Alert | Short Window | Long Window | Burn Rate | SLA Impact | Action |
|---|:---:|:---:|:---:|:---:|:---:|
| `ServiceErrorBudgetBurnRateHigh1h` | 5m | 1h | **14.4x** | 2% budget consumed in 1 hour | 🚨 **PagerDuty Immediate Page** |
| `ServiceErrorBudgetBurnRateHigh6h` | 30m | 6h | **6.0x** | 5% budget consumed in 6 hours | 🚨 **PagerDuty Immediate Page** |
| `ServiceErrorBudgetBurnRateSlow3d` | 6h | 3d | **1.0x** | 10% budget consumed in 3 days | 📋 **Slack Warning / Jira Ticket** |

Every alert includes a direct `runbook_url` linking to actionable incident response procedures in [`docs/RUNBOOKS.md`](docs/RUNBOOKS.md).

---

## 📊 Prometheus Recording Rules & SLO Error Budget Precomputation

To prevent expensive, ad-hoc PromQL range scans over long windows (1h, 6h, 3d) from exhausting Prometheus TSDB memory and CPU during alert evaluation, precomputed **recording rules** are defined in [`deploy/kubernetes/alerts/slo-alerts.yaml`](deploy/kubernetes/alerts/slo-alerts.yaml) under the `slo.availability.recording` group:

- `job:http_requests:error_rate_5m`: Precomputes 5-minute HTTP 5xx error percentage.
- `job:http_requests:error_rate_30m`: Precomputes 30-minute HTTP 5xx error percentage.
- `job:http_requests:error_rate_1h`: Precomputes 1-hour HTTP 5xx error percentage.
- `job:http_requests:error_rate_6h`: Precomputes 6-hour HTTP 5xx error percentage.
- `job:http_requests:error_rate_3d`: Precomputes 3-day HTTP 5xx error percentage.

### Label Preservation & Alertmanager Routing
All recording rules preserve essential telemetry dimension labels (`service`, `namespace`) using explicit `by (service, namespace)` aggregation clauses. Alert rules then bind operational routing metadata (`severity: critical`, `tier: slo`, `alert_group: slo_availability`). This ensures downstream Alertmanager routes (e.g., PagerDuty for critical incidents vs. Slack for warnings) receive complete service metadata and environment context without label stripping, while inhibit rules (`equal: ["alert_group", "cluster", "service", "namespace"]`) accurately suppress lower-priority warnings.

---

## 📈 Spanmetrics & Trace-Derived RED Metrics

Distributed traces ingested via OpenTelemetry Collector and Grafana Tempo are automatically synthesized into RED (Rate, Errors, Duration) metrics without requiring application-level metric instrumentation:

1. **Span-to-Metric Synthesis**: The OpenTelemetry pipeline extracts telemetry from raw OTLP spans to generate Prometheus metrics:
   - `traces_spanmetrics_calls_total`: Counter tracking total invocations partitioned by `service.name`, `span.name`, and `status.code`.
   - `traces_spanmetrics_duration_milliseconds_bucket`: Latency histogram capturing duration distributions across configurable buckets (e.g. 2ms to 10s).
2. **Prometheus Scraping & Federation**: Prometheus scrapes these span-derived metrics via the Collector's Prometheus exporter on port `:8889` (`/metrics`), feeding Grafana APM dashboards and service maps directly from distributed traces.

---

## 🗄️ Loki TSDB Indexing & High-Cardinality Protection

Grafana Loki 3.4+ is configured in [`deploy/docker-compose/loki/loki-config.yml`](deploy/docker-compose/loki/loki-config.yml) using the `tsdb` store with a 24-hour index period (`schema: v13`). To avoid catastrophic label cardinality explosions, incoming telemetry is strictly partitioned into indexed labels vs. structured metadata:

| Attribute Type | Configuration | Field Names | Architectural Purpose |
|---|---|---|---|
| **Indexed Stream Labels** | `action: index_label` | `service.name`, `service`, `app`, `deployment.environment`, `environment`, `level` | Low-cardinality streams that partition chunk files in object storage and power fast LogQL stream selectors (`{service="order-svc"}`). |
| **Structured Metadata** | `action: structured_metadata` (`allow_structured_metadata: true`) | `trace_id`, `span_id`, `request_id`, `traceId`, `spanId`, `requestId` | High-cardinality attributes attached to log records without creating distinct streams. Eliminates TSDB index memory bloat while preserving full LogQL filtering and 1-click trace correlation in Grafana. |

---

## 🔔 Golden Signals & Microservice Alerting Rules

In addition to multi-window burn rate alerts, the stack defines production-ready alerting rules for the **4 Golden Signals**, core instance health, frontend RUM telemetry, transactional outbox / CDC replication, single-node host, Go runtime, database pool, storage quota, volume-gated low-traffic SLO protection, and compliance/security & serverless DB pool health in [`deploy/docker-compose/prometheus/alerts.yml`](deploy/docker-compose/prometheus/alerts.yml), [`deploy/docker-compose/prometheus/alerts-rum.yml`](deploy/docker-compose/prometheus/alerts-rum.yml), [`deploy/docker-compose/prometheus/alerts-outbox-cdc.yml`](deploy/docker-compose/prometheus/alerts-outbox-cdc.yml), [`deploy/docker-compose/prometheus/alerts-infra-runtime.yml`](deploy/docker-compose/prometheus/alerts-infra-runtime.yml), and [`deploy/docker-compose/prometheus/alerts-compliance-security.yml`](deploy/docker-compose/prometheus/alerts-compliance-security.yml). Aggregation expressions preserve routing labels (`job`, `service`, `service_name`, `namespace`, `severity`) via `by (...)` to maintain Alertmanager grouping:

| Alert | Condition / PromQL | Severity | Golden Signal | Action |
|---|---|:---:|:---:|---|
| `ServiceDown` | `up == 0` for 1m | `critical` | Availability | Immediate on-call page via PagerDuty / Slack |
| `HighErrorRate` | `rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total{status!=""}[5m]) > 0.01` (`>= 30` req/5m) for 2m | `critical` | Errors | Page engineer; triage via Loki logs & APM |
| `HighLatencyP99` | `histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)) > 1.0` (`>= 30` req/5m) for 2m | `warning` | Latency | Slack notification; inspect Tempo distributed traces |
| `WorkerpoolQueueNearFull` | `app_workerpool_queue_depth / (app_workerpool_queue_capacity > 0) > 0.85` for 2m | `warning` | Saturation | Slack notification; check async worker pool utilization |
| `OutboundHTTPClientErrorRateHigh` | `sum(rate(http_client_requests_total{status=~"5..|error"}[5m])) by (service, target) / (sum(rate(http_client_requests_total[5m])) by (service, target) > 0) > 0.05` (`>= 20` req/5m) for 2m | `warning` | Errors (Outbound) | Slack notification; inspect downstream target spans & circuit breakers |
| `HTTPRequestTimeoutSpike` | `sum(rate(http_requests_total{status="504"}[5m])) by (service, instance) / (sum(rate(http_requests_total{status!=""}[5m])) by (service, instance) > 0) > 0.01` (`>= 50` req/5m) for 2m | `critical` | Latency / Errors | Immediate page; inspect Tempo traces & `ginmw.Timeout` deadline breaches |
| `FrontendUnhandledErrorBurst` | `sum(rate(rum_frontend_errors_total[5m])) by (service_name, error_kind) > 0.5` for 2m | `warning` | Errors (RUM) | Slack notification; inspect `frontend-rum-errors.json` & Loki |
| `FrontendMainThreadFreezeSpike` | `histogram_quantile(0.95, sum(rate(rum_ui_freeze_duration_ms_bucket[5m])) by (le, service_name)) > 1500` for 2m | `warning` | Latency (RUM) | Slack notification; inspect client long tasks & payloads |
| `FrontendAPIFiveXXSurge` | `sum(rate(rum_api_requests_total{status_class="5xx"}[5m])) by (service_name) / (sum(rate(rum_api_requests_total{status_class!=""}[5m])) by (service_name) > 0) > 0.02` (`>= 20` req/5m) for 2m | `critical` | Availability (RUM) | Immediate page; correlate client 5xx with `api-gateway` |
| `TransactionalOutboxBacklogHigh` | `sum(outbox_pending_events) by (service_name) > 1000` for 5m | `warning` | Saturation (Outbox) | Slack notification; scale `outbox-worker` & inspect queue |
| `TransactionalOutboxDeadLetterSpike` | `sum(increase(outbox_dead_letter_total[15m])) by (service_name, event_type) > 5` | `critical` | Errors (Outbox) | Immediate page; inspect dead-letter events & replay |
| `CDCReplicationLagHigh` | `max(cdc_replication_lag_seconds) by (service_name, connector) > 30` for 5m | `critical` | Latency (CDC) | Immediate page; verify replication slot & connector health |
| `LowTrafficHighErrorBurst` | Volume-gated 5xx ratio `> 5%` with `>= 30` req/5m and `>= 3` errors/5m for 2m | `warning` | Errors (SLO Guard) | Slack notification; suppresses low-RPS false positives |
| `HostCPUUsageHigh` / `HostMemoryUsageHigh` | Host CPU `> 90%` / Memory `> 85%` for 5m | `warning` | Saturation (Host) | Inspect `vps-host-edge-proxy.json` & host container limits |
| `HostDiskUsageWarning` / `HostDiskUsageCritical` / `HostDiskWillFillIn14d` | Root FS `> 80%` / `> 90%` or 14d `predict_linear` exhaustion | `warning` / `critical` | Saturation (Disk) | Prune container images/logs, verify TSDB caps, or expand disk |
| `GoGoroutineLeak` | `go_goroutines > 2000` for 5m | `warning` | Saturation (Runtime) | Inspect `go-runtime-workers-cache.json` & `pprof/goroutine` |
| `DBConnectionPoolSaturation` | `db_pool_checked_out / db_pool_max_open > 0.85` for 5m | `warning` | Saturation (DB) | Inspect `database-pool-storage.json` & slow queries |
| `DBStorageQuotaWarning` / `DBStorageQuotaCritical` | `db_storage_used_bytes / db_storage_quota_bytes > 0.80` / `0.90` | `warning` / `critical` | Saturation (DB) | Archive stale data or expand database storage quota |
| `CircuitBreakerOpen` | `app_circuit_breaker_state == 2` for 1m | `critical` | Availability | Inspect downstream dependency outage & fallback paths |
| `HighAuthDeniedBurst` | HTTP `401`/`403` `> 50` in 5m AND ratio `> 20%` (`status!=""` denominator, `by (service)`) for 5m | `warning` | Security | Investigate credential stuffing, RBAC probing, or JWKS key drift |
| `AnomalousBulkExportBurst` | `sum by (service) (increase(audit_export_requests_total[15m])) > 25` for 5m | `warning` | Compliance | Audit bulk CSV/PDF export spikes for exfiltration or client loops |
| `FeatureFlagKillSwitchActive` | Critical feature flag disabled (`enabled == 0` & `critical == 1`) for 15m | `warning` | Availability / Control | Verify intentional kill-switch window or re-enable gradually |
| `LongRunningImpersonationSession` | `max by (service) (impersonation_session_age_seconds) > 3600` for 5m | `critical` | Security | Force-revoke overdue privileged impersonation session via Loki audit logs & check TTL sweeper |
| `ServerlessDBPoolSaturationHigh` | `pgxpool_acquired_conns / (pgxpool_max_conns > 1) > 0.85` (`1 < max_conns <= 10`, with `db_pool_*` fallback) for 5m | `warning` | Saturation (DB) | Inspect slow queries/long transactions on serverless or PgBouncer txn pools |
| `ServerlessDBPoolWaitLatencyHigh` | `rate(pgxpool_empty_acquire_count_total[5m]) > 1` AND pool saturation `> 80%` (`0 < max_conns <= 10`, with `db_pool_*` fallback) for 5m | `critical` | Saturation (DB) | Immediate page; mitigate active `pgxpool` connection-starvation queuing |

---

## 🖥️ Single-Node Host-Loopback VPS Deployment

For single-host Linux VPS (`linux/arm64` & `linux/amd64`) production deployments, use [`deploy/docker-compose/docker-compose.single-node.yml`](deploy/docker-compose/docker-compose.single-node.yml):
- Runs OTel Collector, Prometheus, Loki TSDB `v13`, Tempo, Alertmanager, Grafana, and `node-exporter` strictly on `127.0.0.1` (`network_mode: host`) with **zero public telemetry ports**.
- Enforces hard container memory caps totaling **`2,112 MiB` (~2.06 GiB)** and bounded disk retention (`15d` / `2 GB` Prometheus, `14d` Loki, `7d` Tempo).
- Secures Grafana exclusively via reverse-proxy `forward_auth` Auth-Proxy SSO (`GF_AUTH_PROXY_ENABLED=true`, stripping client `X-WEBAUTH-*` headers, zero static passwords).

See [`docs/SINGLE_NODE_VPS_GUIDE.md`](docs/SINGLE_NODE_VPS_GUIDE.md) and [`docs/adr/0004-single-node-host-loopback-lgtm.md`](docs/adr/0004-single-node-host-loopback-lgtm.md) for Caddy/NGINX `forward_auth` templates and operations runbooks.

---

## ☸️ Production Kubernetes GitOps Deployment

Deploy the entire stack to Kubernetes using the **ArgoCD App-of-Apps** pattern:

```bash
# Deploy the root ArgoCD Application
kubectl apply -f deploy/kubernetes/argocd/app-of-apps.yaml
```

ArgoCD automatically reconciles and manages:
- `observability-secrets` (Sync-Wave `-1`: namespace & credential bootstrap)
- `kube-prometheus-stack` (Sync-Wave `0`: Prometheus Operator, Alertmanager, Node Exporter)
- `loki` (Sync-Wave `0`: Scalable TSDB log storage with S3/GCS)
- `tempo-distributed` (Sync-Wave `0`: Scalable trace storage with S3/GCS)
- `opentelemetry-collector` (Sync-Wave `1`: DaemonSet with `k8sattributes` processor)
- `observability-alerts` (Sync-Wave `1`: Google SRE multi-window burn-rate & Kubernetes node `PrometheusRule` CRDs)
- `observability-network-policies` (Sync-Wave `2`: `monitoring` & `opentelemetry` `NetworkPolicy` isolation, after the collector app creates `opentelemetry`)

`observability-secrets` creates development credentials once and then ignores their values, so ArgoCD will not reset a rotated value. Grafana persists its users in `grafana.db` (`grafana.persistence.enabled: true`) and reads `admin-password` only when that database is first created, so rotating the Secret after the first bootstrap does **not** change the live admin password: change it in Grafana too (UI or `grafana cli admin reset-admin-password`), or put the real value in place through Sealed Secrets or External Secrets **before** the first sync.

Cloud provider overlay templates are available in [`deploy/kubernetes/examples/overlays/`](deploy/kubernetes/examples/overlays/) for AWS EKS (`values-eks.yaml` with gp3 & IRSA) and GCP GKE (`values-gke.yaml` with Workload Identity).

---

## 🏗️ Observability as Code (Terraform & OpenTofu)

Manage telemetry infrastructure, long-term cloud storage, and Grafana configurations declaratively via [deploy/terraform](deploy/terraform):

| Pillar | When to Use | Where to Use | Why Terraform |
|---|---|---|---|
| **Cloud Storage** | Long-term trace & log retention | AWS S3 / GCS / Azure Blob | Enforces AES-256 SSE encryption, public access block, and automated lifecycle migration to Infrequent Access. |
| **Workloads** | Kubernetes monitoring provisioning | AWS EKS / GCP GKE / Minikube | Orchestrates `kube-prometheus-stack`, `tempo-distributed`, `loki`, and `opentelemetry-collector` Helm releases via declarative state. |
| **OaC (Dashboards & Alerts)** | Multi-environment promotion | Grafana Cloud / Self-hosted Grafana | Eliminates ClickOps drift; peer-reviews P1/P2 alert rules, SLO thresholds, and PagerDuty/Slack routing via Git PRs. |

```bash
cd deploy/terraform
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform plan
terraform apply
```

Read the full [Terraform Observability Guide](docs/TERRAFORM_GUIDE.md) for architectural trade-offs, drift detection, and secrets management.

---

## 📁 Repository Structure

```
.
├── .github/workflows/ci.yml         # CI workflow validating configs and alerts
├── ARCHITECTURE.md                  # Detailed architectural specification
├── Makefile                         # Platform automation (up, down, traffic, lint)
├── deploy/
│   ├── docker-compose/              # Local sandbox & single-node VPS LGTM profiles
│   │   ├── docker-compose.yml       # Local sandbox: Prometheus + Loki + Tempo + OTel + Grafana
│   │   ├── docker-compose.single-node.yml # Hardened 127.0.0.1 VPS profile (~2.06 GiB cap + node-exporter)
│   │   ├── single-node/             # Loopback-only OTel, Prometheus, Loki, Tempo & Grafana configs
│   │   ├── grafana/                 # Datasources & 9 pre-provisioned dashboards
│   │   ├── loki/                    # Loki TSDB configuration
│   │   ├── otel-collector/          # OTLP pipeline gateway configuration
│   │   ├── prometheus/              # Scrape jobs & alert suites (alerts.yml, alerts-rum.yml, alerts-outbox-cdc.yml, alerts-infra-runtime.yml, alerts-compliance-security.yml)
│   │   ├── tempo/                   # Distributed tracing configuration
│   │   └── traffic-generator/       # Synthetic microservice traffic simulator
│   ├── kubernetes/                  # Production GitOps infrastructure
│   │   ├── alerts/                  # Alertmanager & Google SRE PrometheusRules
│   │   ├── argocd/                  # ArgoCD App-of-Apps declarations
│   │   ├── examples/overlays/       # Cloud provider overlay templates (EKS/GKE)
│   │   └── helm/                    # Base values for core stack
│   └── terraform/                   # Observability as Code (Storage, Helm, Grafana OaC)
│       ├── main.tf                  # Root multi-tier composition
│       ├── modules/                 # Storage, Kubernetes, and Grafana modules
│       └── README.md                # Decision framework & deployment runbook
└── docs/
    ├── adr/                         # Architecture Decision Records (0001, 0004)
    ├── FRONTEND_RUM_TELEMETRY.md    # Browser RUM OTLP ingest, PII scrubbing & SLOs
    ├── INTEGRATION_GUIDE.md         # Microservice connection tutorial (go-libs)
    ├── OUTBOX_CDC_OBSERVABILITY.md  # Transactional outbox & CDC metrics, alerts & SLOs
    ├── RUNBOOKS.md                  # SRE incident response runbooks
    ├── SAMPLING_STRATEGIES.md       # OpenTelemetry trace sampling strategies guide
    ├── SINGLE_NODE_VPS_GUIDE.md     # Single-node host-loopback VPS LGTM & Auth-Proxy SSO guide
    ├── SLO_DESIGN.md                # Mathematical error budget & volume-gated SLO guide
    ├── TERRAFORM_GUIDE.md           # Observability as Code architecture & drift runbook
    └── VERSIONING.md                # SemVer stability matrix & N+2 deprecation policy
```

---

## 🤝 Integration with `go-libs` & the Abeta Go Ecosystem

Microservices built on [`github.com/abeta-dev/go-libs`](https://github.com/abeta-dev/go-libs) connect natively:
1. **Metrics**: Scraped automatically via `ServiceMonitor` on `/metrics`.
2. **APM & Traces**: Exported via `go-libs/telemetry` (`ginmw.Telemetry`) to OTel Collector on port `4317`.
3. **Logs**: Structured JSON with `trace_id` fields auto-correlated in Grafana.

See the full [Integration Guide](docs/INTEGRATION_GUIDE.md) for copy-paste recipes.

### 🌐 Abeta Go Ecosystem

| Repository | Role in Ecosystem | Documentation Portal | Go Reference |
| :--- | :--- | :--- | :--- |
| **[`github.com/abeta-dev/go-libs`](https://github.com/abeta-dev/go-libs)** | 50 foundational Go infrastructure packages (v0.10.0) (`httpclient`, `compress` Brotli/Gzip, `ginmw`, `httpmw`, `urlguard`, `reverseproxy`, `cryptoutil`, `fieldcrypto`, `hmacauth`, `deltasync`, `circuitbreaker`, `retry`, `ratelimit`, `workerpool`, `cache`, `telemetry`, `logger`, `db`, `sqlite`, `rbac`, `jwks`) | [abeta-dev.github.io/go-libs](https://abeta-dev.github.io/go-libs/) | [pkg.go.dev/github.com/abeta-dev/go-libs](https://pkg.go.dev/github.com/abeta-dev/go-libs) |
| **[`github.com/abeta-dev/go-fintech-india`](https://github.com/abeta-dev/go-fintech-india)** | Zero-dependency India FinTech & statutory compliance engine (v0.9.0, 23 domain files: exact int64 paise Money, GST/TDS + ITA 2025, EPF/ESIC/Gratuity/Challan, Form 24Q, Tally XML, PII redaction, GSTIN, PAN, Aadhaar, IFSC, UPI, webhooks) | [abeta-dev.github.io/go-fintech-india](https://abeta-dev.github.io/go-fintech-india/) | [pkg.go.dev/github.com/abeta-dev/go-fintech-india](https://pkg.go.dev/github.com/abeta-dev/go-fintech-india) |
| **[`github.com/abeta-dev/go-app-kit`](https://github.com/abeta-dev/go-app-kit)** | Enterprise application workflow engines (v0.10.0: transactional outbox, multi-channel notifications with 24h cascade router, audit trails, streaming CSV export, Chromium/pure-Go PDF, local/cloud storage, flock/distributed scheduler, expirywatch, consent) | [abeta-dev.github.io/go-app-kit](https://abeta-dev.github.io/go-app-kit/) | [pkg.go.dev/github.com/abeta-dev/go-app-kit](https://pkg.go.dev/github.com/abeta-dev/go-app-kit) |
| **[`github.com/abeta-dev/cloud-native-observability`](https://github.com/abeta-dev/cloud-native-observability)** | Production OpenTelemetry + LGTM (`Loki`, `Grafana`, `Tempo`, `Prometheus`) platform (v0.7.2), OTel Collector edge PII redaction, Single-Node VPS profile, 9 Grafana dashboards, Frontend RUM, Outbox/CDC, HTTP resilience, Runtime/Host & Compliance/Serverless DB Pool alerts, Google SRE burn-rate SLOs, ArgoCD GitOps & Terraform IaC | [abeta-dev.github.io/cloud-native-observability](https://abeta-dev.github.io/cloud-native-observability/) | [pkg.go.dev/github.com/abeta-dev/cloud-native-observability](https://pkg.go.dev/github.com/abeta-dev/cloud-native-observability) |

---

## 🤖 AI Agent Skills & Multi-Model Context Routing

`cloud-native-observability` ships with vendor-neutral **Agent Skills (`SKILL.md`)** and a root **[`AGENTS.md`](AGENTS.md)** router for any LLM coding agent (Antigravity, Gemini CLI, Claude Code, OpenAI Codex, Cursor, Windsurf):

| Skill | Path | Covered Capabilities |
| :--- | :--- | :--- |
| **`cloud-native-observability` (Umbrella)** | [`skills/cloud-native-observability/SKILL.md`](skills/cloud-native-observability/SKILL.md) | Architecture overview, repository layout, and truth-gate verification |
| **`cno-otel-lgtm-stack`** | [`skills/cno-otel-lgtm-stack/SKILL.md`](skills/cno-otel-lgtm-stack/SKILL.md) | OpenTelemetry Collector pipeline (`:4317`/`:4318`, `spanmetrics` connector `traces_spanmetrics_calls_total`), Prometheus, Loki TSDB `v13` structured metadata, Tempo, and Grafana dashboards |
| **`cno-sre-slo-alerting`** | [`skills/cno-sre-slo-alerting/SKILL.md`](skills/cno-sre-slo-alerting/SKILL.md) | Google SRE multi-window burn-rate alerts (`14.4x`, `6.0x`, `1.0x`), recording rules, Alertmanager parity, and PromQL AST equivalence gates |
| **`cno-gitops-terraform`** | [`skills/cno-gitops-terraform/SKILL.md`](skills/cno-gitops-terraform/SKILL.md) | Kubernetes Helm overlays (`values-eks.yaml`, `values-gke.yaml`), ArgoCD App-of-Apps manifests, and Terraform Observability-as-Code |

---

## 📄 License

MIT License. Copyright (c) 2026 Abeta.
