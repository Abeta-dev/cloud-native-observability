# CodeGraph & Artifact Symbol Index — `cloud-native-observability` (`v0.8.0`)

> **Step 5 of the Mandatory Grounding Order** (`AGENTS.md` -> `ARCHITECTURE.md` -> `docs/FLOWS.md` -> `skills/*/SKILL.md` -> **`docs/CODEGRAPH.md`** -> targeted source reads only for verification).

This deterministic cross-artifact index maps the Go symbols in `deploy/docker-compose/demo-app`, Canonical SLI & PromQL recording/alert symbols, OTel Collector edge PII redaction (`transform/pii_redaction`), Grafana dashboard metric bindings, Single-Node Host-Loopback VPS profile, ArgoCD App-of-Apps manifests, and Terraform IaC modules for `github.com/abeta-dev/cloud-native-observability` (`v0.8.0`, Go `1.26.0`).

---

## 1. Cross-Artifact Dependency Graph

```mermaid
flowchart LR
    Demo["deploy/docker-compose/demo-app/main.go\n(Pure stdlib Go 1.26.0)"] --> OTel["OTel Collector\n(spanmetrics :8889 +\nOTLP app metrics :8890 +\nLoki TSDB v13)"]
    Demo --> Metrics["Exported Metrics\n(http_requests_total, app_*)"]
    SLI["deploy/slo/canonical_sli.promql"] --> CompAlerts["deploy/docker-compose/prometheus/alerts.yml"]
    SLI --> K8sAlerts["deploy/kubernetes/alerts/slo-alerts.yaml"]
    SLI --> TFAlerts["deploy/terraform/modules/grafana_provisioning/alerts.tf"]
    AM["deploy/kubernetes/alerts/alertmanager.yaml"] <-->|strict parity| HelmAM["deploy/kubernetes/helm/kube-prometheus-stack/values-base.yaml"]
    ArgoRoot["deploy/kubernetes/argocd/app-of-apps.yaml"] --> ArgoApps["deploy/kubernetes/argocd/apps/*.yaml (7 apps)"]
    TFRoot["deploy/terraform/main.tf"] --> TFMods["modules/{storage,kubernetes_stack,grafana_provisioning}"]
```

---

## 2. Go Reference Service Symbol Map (`deploy/docker-compose/demo-app`)

Zero external third-party imports (`100%` Go standard library; verified by `./scripts/check_leaf_imports.sh`, `100.0%` statement coverage).

| Symbol | Kind | Coordinate | Role |
| :--- | :--- | :--- | :--- |
| `Metrics` | struct | `deploy/docker-compose/demo-app/main.go:30` | Atomic counters & synchronized per-bucket histogram counters exposed at `/metrics` |
| `CircuitBreaker` | struct | `deploy/docker-compose/demo-app/main.go:50` | 3-state circuit breaker emitting `app_circuit_breaker_*` metrics |
| `newHTTPServer` | func | `deploy/docker-compose/demo-app/main.go:78` | `http.Server` with `ReadHeaderTimeout` 5s, `ReadTimeout` 15s, `WriteTimeout` 30s, `IdleTimeout` 60s |
| `serveWithTimeouts` | func | `deploy/docker-compose/demo-app/main.go:90` | `listenAndServe` default: `ListenAndServe` on a `newHTTPServer` |
| `(*CircuitBreaker).RecordFailure` | method | `deploy/docker-compose/demo-app/main.go:105` | Failure tracking & Closed -> Open trip transition |
| `(*CircuitBreaker).RecordSuccess` | method | `deploy/docker-compose/demo-app/main.go:134` | Success tracking & HalfOpen -> Closed recovery |
| `(*CircuitBreaker).AllowRequest` | method | `deploy/docker-compose/demo-app/main.go:155` | Request admission gate & state gauge reporting |
| `(*CircuitBreaker).CheckWatchdog` | method | `deploy/docker-compose/demo-app/main.go:175` | Open -> HalfOpen cooldown transition check |
| `(*CircuitBreaker).StartWatchdog` | method | `deploy/docker-compose/demo-app/main.go:189` | Background state watchdog ticker |
| `sendOTLPLog` | func | `deploy/docker-compose/demo-app/main.go:347` | OTLP HTTP log export with `trace_id`/`span_id` correlation |
| `sendOTLPSpan` | func | `deploy/docker-compose/demo-app/main.go:396` | OTLP HTTP trace span export to collector `:4318` |
| `recordDuration` | func | `deploy/docker-compose/demo-app/main.go:451` | Clamped, write-locked per-bucket duration recording + observation count |
| `withInstrumentation` | func | `deploy/docker-compose/demo-app/main.go:467` | HTTP RED middleware (trace, logs, duration buckets) |
| `handleItems` | func | `deploy/docker-compose/demo-app/main.go:518` | Cache hit/miss endpoint (`app_cache_*`) |
| `tryEnqueueTask` | func | `deploy/docker-compose/demo-app/main.go:533` | Mutex-guarded bounded workerpool admission (`<= maxWorkerQueueCapacity`) |
| `completeTask` | func | `deploy/docker-compose/demo-app/main.go:546` | Mutex-guarded workerpool completion without negative queue underflow |
| `handleTasks` | func | `deploy/docker-compose/demo-app/main.go:555` | Bounded workerpool endpoint (`app_workerpool_*`) |
| `handleQuotes` | func | `deploy/docker-compose/demo-app/main.go:584` | Circuit-breaker protected endpoint |
| `handleError` | func | `deploy/docker-compose/demo-app/main.go:620` | Controlled 5xx fault injection for SLO burn testing |
| `handleMetrics` | func | `deploy/docker-compose/demo-app/main.go:639` | Atomic Prometheus text-format `/metrics` exposition |
| `newHandler` | func | `deploy/docker-compose/demo-app/main.go:711` | HTTP router assembly |

---

## 3. Canonical SLI, Recording Rules & Alert Parity Map

| Artifact | Path | Enforced Contract |
| :--- | :--- | :--- |
| **Canonical Availability SLI** | `deploy/slo/canonical_sli.promql` | Single source of truth for HTTP `status=~"5.."` error ratio PromQL AST |
| **Docker Compose Alerts** | `deploy/docker-compose/prometheus/alerts.yml` | Golden Signals (`ServiceDown`, `HighErrorRate` matching Canonical SLI AST, `HighLatencyP99`, `WorkerpoolQueueNearFull`) + HTTP Resilience (`OutboundHTTPClientErrorRateHigh`, `HTTPRequestTimeoutSpike`), mounted in `deploy/docker-compose/docker-compose.yml` & tested via `./scripts/test_alerts.sh` |
| **Kubernetes SLO Alerts** | `deploy/kubernetes/alerts/slo-alerts.yaml` | 5 recording rules (`job:http_requests:error_rate_{5m,30m,1h,6h,3d}`) + `14.4x` (5m/1h), `6.0x` (30m/6h), `1.0x` (6h/3d) |
| **Terraform Grafana Alerts** | `deploy/terraform/modules/grafana_provisioning/alerts.tf` | Must match Canonical SLI AST (`./scripts/check_version.sh`) |
| **Alertmanager Config** | `deploy/kubernetes/alerts/alertmanager.yaml` | Semantically identical to `deploy/kubernetes/helm/kube-prometheus-stack/values-base.yaml` |
| **Frontend RUM Alerts & Tests** | `deploy/docker-compose/prometheus/alerts-rum.yml` & `alerts-rum-test.yaml` | `FrontendUnhandledErrorBurst`, `FrontendMainThreadFreezeSpike`, `FrontendAPIFiveXXSurge` (`>= 20` req/5m volume floor; `docs/FRONTEND_RUM_TELEMETRY.md`) |
| **Outbox & CDC Alerts & Tests** | `deploy/docker-compose/prometheus/alerts-outbox-cdc.yml` & `alerts-outbox-cdc-test.yaml` | `TransactionalOutboxBacklogHigh`, `TransactionalOutboxDeadLetterSpike`, `CDCReplicationLagHigh` (`docs/OUTBOX_CDC_OBSERVABILITY.md`) |
| **Runtime, DB Pool, Storage & Host Alerts & Tests** | `deploy/docker-compose/prometheus/alerts-infra-runtime.yml` & `alerts-infra-runtime-test.yaml` | Volume-gated recording rules (`job:http_requests:{volume_5m,errors_5m,error_ratio_5m}`) + `LowTrafficHighErrorBurst`, `HostCPUUsageHigh`, `HostMemoryUsageHigh`, `HostDiskUsageWarning`, `HostDiskUsageCritical`, `HostDiskWillFillIn14d`, `GoGoroutineLeak`, `DBConnectionPoolSaturation`, `DBStorageQuotaWarning`, `DBStorageQuotaCritical`, `CircuitBreakerOpen` |
| **Compliance, Security & Serverless DB Pool Alerts & Tests** | `deploy/docker-compose/prometheus/alerts-compliance-security.yml` & `alerts-compliance-security-test.yaml` | `HighAuthDeniedBurst`, `AnomalousBulkExportBurst`, `FeatureFlagKillSwitchActive`, `LongRunningImpersonationSession`, `ServerlessDBPoolSaturationHigh`, `ServerlessDBPoolWaitLatencyHigh` |
| **Incident Runbooks** | `docs/RUNBOOKS.md` | Must cover every firing alert name |

---

## 4. Grafana Dashboard Catalog (`deploy/docker-compose/grafana/dashboards/`)

| Dashboard JSON | Primary Metrics Queried |
| :--- | :--- |
| `microservice-golden-signals.json` | `http_requests_total`, `http_request_duration_seconds_bucket`, `job:http_requests:error_rate_*` |
| `microservice-apm.json` | `traces_spanmetrics_calls_total`, `traces_spanmetrics_duration_milliseconds_bucket`, `app_circuit_breaker_*`, `app_workerpool_*`, `app_cache_*` |
| `logs-explorer.json` | Loki TSDB `v13` streams correlated by structured metadata (`trace_id`, `span_id`, `request_id`) |
| `platform-overview.json` | `up`, `prometheus_tsdb_head_series`, `loki_ingester_memory_chunks`, `tempo_ingester_blocks_active`, `otelcol_process_memory_rss` |
| `frontend-rum-errors.json` | `rum_frontend_errors_total`, `rum_ui_freeze_duration_ms_bucket`, `rum_api_requests_total`, `rum_events_ingested_total` |
| `outbox-cdc-health.json` | `outbox_pending_events`, `outbox_events_processed_total`, `outbox_dead_letter_total`, `cdc_replication_lag_seconds` |
| `go-runtime-workers-cache.json` | `go_memstats_alloc_bytes`, `go_memstats_heap_inuse_bytes`, `go_memstats_sys_bytes`, `go_gc_duration_seconds`, `go_gc_duration_seconds_sum`, `go_gc_duration_seconds_count`, `go_goroutines`, `app_workerpool_queue_depth`, `app_cache_hits_total`, `app_cache_misses_total`, `app_circuit_breaker_state` |
| `database-pool-storage.json` | `db_pool_checked_out`, `db_pool_max_open`, `db_query_duration_seconds_bucket`, `db_storage_used_bytes`, `db_storage_quota_bytes`, `object_storage_ops_total`, `object_storage_op_duration_seconds_bucket` |
| `vps-host-edge-proxy.json` | `node_cpu_seconds_total`, `node_memory_MemAvailable_bytes`, `node_memory_MemTotal_bytes`, `node_memory_Cached_bytes`, `node_memory_Buffers_bytes`, `node_filesystem_avail_bytes`, `node_filesystem_size_bytes`, `node_filefd_allocated`, `node_netstat_Tcp_CurrEstab`, `caddy_http_requests_total`, `caddy_http_request_duration_seconds_bucket`, `caddy_http_request_duration_seconds_count`, `caddy_reverse_proxy_upstreams_healthy` |

---

## 5. GitOps (ArgoCD) & Terraform IaC Index

- **Single-Node VPS Profile**: `deploy/docker-compose/docker-compose.single-node.yml` + loopback configs (`deploy/docker-compose/single-node/{otel-collector-config.yml,prometheus.yml,loki-config.yml,tempo-config.yml,datasources.yml}`), documented in `docs/SINGLE_NODE_VPS_GUIDE.md` & `docs/adr/0004-single-node-host-loopback-lgtm.md`
- **OTel Collector Helm Profile**: `deploy/kubernetes/helm/otel-collector/values.yaml` (`service.telemetry.metrics.readers`, disabled unused chart default `metrics` pipeline & legacy Jaeger/Zipkin ports, `podMonitor` & `serviceMonitor` with `extraLabels: { release: kube-prometheus-stack }` scraping `:8888`, `:8889`, and `:8890`) + `values-sampling-tail.yaml` (anchored prefix regex + `cache_max_size: 1024` on stable OTel SemConv `url.path` with query-safe `http.target` fallback) + `deploy/kubernetes/network-policies/observability-netpol.yaml` (`monitoring` & `opentelemetry` namespace isolation)
- **ArgoCD Root App**: `deploy/kubernetes/argocd/app-of-apps.yaml` (`targetRevision: v0.8.0`)
- **ArgoCD Child Apps (`deploy/kubernetes/argocd/apps/`)**:
  - `kube-prometheus-stack.yaml`, `loki-stack.yaml`, `tempo-stack.yaml`, `otel-collector.yaml`, `observability-alerts.yaml`, `network-policies.yaml`, `secrets.yaml` (ignores `/data` drift after bootstrap)
- **Terraform Root & Modules (`deploy/terraform/`)**:
  - Root entrypoint: `deploy/terraform/main.tf`
  - `deploy/terraform/modules/storage/main.tf`
  - `deploy/terraform/modules/kubernetes_stack/main.tf`
  - `deploy/terraform/modules/grafana_provisioning/main.tf` (+ `alerts.tf`)
- **Local Semantic Graph (Optional)**: `graphify-out/GRAPH_REPORT.md` & `graphify-out/graph.json` (gitignored local cache).
