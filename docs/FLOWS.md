# End-to-End Execution Flows — `cloud-native-observability` (`v0.8.0`)

> **Step 3 of the Mandatory Grounding Order** (`AGENTS.md` -> `ARCHITECTURE.md` -> **`docs/FLOWS.md`** -> `skills/*/SKILL.md` -> `docs/CODEGRAPH.md` -> targeted source reads only for verification).

This document traces the core telemetry, edge PII redaction, single-node host-loopback VPS, SLO alerting, GitOps, Infrastructure-as-Code, and truth-gate flows across `github.com/abeta-dev/cloud-native-observability` (`v0.8.0`, Go `1.26.0`).

---

## 1. Telemetry Ingestion & Correlation Flow (OTel Collector -> LGTM)

```mermaid
flowchart LR
    App["Instrumented Service\n(demo-app or go-libs service)"] -->|"OTLP gRPC :4317 / HTTP :4318\n(Traces + Structured Logs)"| Lim["OTel Collector\n1. memory_limiter (FIRST)"]
    App -->|"GET /metrics"| Prom["Prometheus\n(App RED + Runtime Metrics)"]
    Lim --> Redact["2. transform/pii_redaction\n(Scrub credentials & PII)"]
    Redact --> Batch["3. batch processor"]
    Batch -->|Traces| Tempo["Grafana Tempo\n(Distributed Traces)"]
    Batch -->|spanmetrics connector| SpanM["Collector :8889\ntraces_spanmetrics_calls_total\ntraces_spanmetrics_duration_milliseconds_bucket"]
    Batch -->|metrics/app pipeline| AppM["Collector :8890\nUnprefixed OTLP App Metrics"]
    SpanM -->|Scrape| Prom
    AppM -->|Scrape| Prom
    Batch -->|Logs + trace_id/span_id\nas structured metadata| Loki["Grafana Loki\n(TSDB v13)"]
    Prom --> Graf["Grafana 11.6+\n(Unified Exemplars + Trace-to-Logs)"]
    Tempo --> Graf
    Loki --> Graf
```

### Flow Invariants
- **`memory_limiter` is always the first processor** in every OTel Collector pipeline (`traces`, `metrics`, `logs`) to prevent OOM cascades under traffic bursts.
- **Edge PII & credential redaction (`transform/pii_redaction`)** scrubs sensitive span, span-event, and log attributes (`authorization`, `cookie`, `password`, `token`, `secret`, `api_key`) and Bearer/credential patterns in attribute values and log bodies before export to Tempo or Loki.
- **Loki TSDB `v13` cardinality guardrail**: High-cardinality IDs (`trace_id`, `span_id`, `request_id`) flow into Loki **structured metadata**, never into indexed stream labels.
- **Spanmetrics & OTLP app metrics separation**: Trace-derived RED metrics flow through `metrics/spanmetrics` -> `prometheus/spanmetrics` on `:8889` (`namespace: traces_spanmetrics`), while application-pushed OTLP metrics flow through `metrics/app` -> `prometheus/app` on `:8890` with **no namespace prefix** so canonical metric names are never mangled. In Kubernetes (`deploy/kubernetes/helm/otel-collector/values.yaml`), both `podMonitor` (DaemonSet default) and `serviceMonitor` (Deployment/StatefulSet override) scrape `:8888`, `:8889`, and `:8890` for full Docker Compose parity.

---

## 2. Canonical Availability SLI -> Multi-Window Burn-Rate Alerting Flow

```mermaid
flowchart TD
    SLI["deploy/slo/canonical_sli.promql\n(Single Source of Truth HTTP 5xx / Total AST)"] --> RR["1. Recording Rules\njob:http_requests:error_rate_{5m,30m,1h,6h,3d}"]
    RR --> Fast["2a. Critical Fast Burn (14.4x)\n5m AND 1h windows -> Page"]
    RR --> Med["2b. Critical Medium Burn (6.0x)\n30m AND 6h windows -> Page"]
    RR --> Slow["2c. Warning Slow Burn (1.0x)\n6h AND 3d windows -> Ticket/Slack"]
    Fast --> AM["3. Alertmanager Routing\n(deploy/kubernetes/alerts/alertmanager.yaml\n=== Helm values-base.yaml)"]
    Med --> AM
    Slow --> AM
    AM --> RB["4. Incident Triage\n(docs/RUNBOOKS.md)"]
```

- **Cross-deployment AST equivalence**: `./scripts/test_alerts.sh` and `./scripts/check_version.sh` verify that `deploy/slo/canonical_sli.promql`, Docker Compose alerts (`deploy/docker-compose/prometheus/alerts.yml`), Kubernetes alerts (`deploy/kubernetes/alerts/slo-alerts.yaml`), and Terraform alerts (`deploy/terraform/modules/grafana_provisioning/alerts.tf`) share the exact same canonical error-ratio PromQL AST.
- **Frontend RUM, Transactional Outbox/CDC, Runtime/Host & Compliance/Serverless DB Pool Observability**: Browser RUM telemetry (`rum_frontend_errors_total`, `rum_ui_freeze_duration_ms_*`, `rum_api_requests_total`, `rum_events_ingested_total`) is evaluated by `deploy/docker-compose/prometheus/alerts-rum.yml` and visualized in `frontend-rum-errors.json` (`docs/FRONTEND_RUM_TELEMETRY.md`). Transactional outbox and CDC metrics (`outbox_pending_events`, `outbox_events_processed_total`, `outbox_dead_letter_total`, `cdc_replication_lag_seconds`) are evaluated by `deploy/docker-compose/prometheus/alerts-outbox-cdc.yml` and visualized in `outbox-cdc-health.json` (`docs/OUTBOX_CDC_OBSERVABILITY.md`). Volume-gated low-traffic SLO protection (`LowTrafficHighErrorBurst`), Go runtime/worker/cache metrics, DB pool/storage quotas, circuit breaker state, and host `node_exporter` saturation are evaluated by `deploy/docker-compose/prometheus/alerts-infra-runtime.yml` and visualized across `go-runtime-workers-cache.json`, `database-pool-storage.json`, and `vps-host-edge-proxy.json`. Compliance, audit security, and low-`MaxConns` serverless `pgxpool` saturation/wait-starvation telemetry (`HighAuthDeniedBurst`, `AnomalousBulkExportBurst`, `FeatureFlagKillSwitchActive`, `LongRunningImpersonationSession`, `ServerlessDBPoolSaturationHigh`, `ServerlessDBPoolWaitLatencyHigh`) is evaluated by `deploy/docker-compose/prometheus/alerts-compliance-security.yml`. Every alert suite is unit-tested via `promtool` in `./scripts/test_alerts.sh`.
- **Single-Node Host-Loopback VPS Topology (`deploy/docker-compose/docker-compose.single-node.yml`)**: Single-host Linux VPS deployments (`linux/arm64` & `linux/amd64`) bind all 7 LGTM + OTel + `node-exporter` containers strictly to `127.0.0.1` (`network_mode: host`, `2,112 MiB` hard memory budget) and front Grafana exclusively through a reverse proxy (`forward_auth`) that strips client `X-WEBAUTH-*` headers (`docs/SINGLE_NODE_VPS_GUIDE.md`, `docs/adr/0004-single-node-host-loopback-lgtm.md`).

---

## 3. Kubernetes GitOps Delivery Flow (ArgoCD App-of-Apps + Helm Overlays)

1. Root application [`deploy/kubernetes/argocd/app-of-apps.yaml`](../deploy/kubernetes/argocd/app-of-apps.yaml) tracks release tag `v0.8.0`.
2. Child `Application` manifests under `deploy/kubernetes/argocd/apps/` reconcile (by sync-wave):
   - `observability-secrets` (wave `-1`: Grafana admin & Alertmanager receiver Secrets, values ignored after first sync)
   - `kube-prometheus-stack` (Prometheus, Alertmanager, Grafana), `loki`, `tempo` (wave `0`)
   - `opentelemetry-collector` and `observability-alerts` (SLO recording rules, burn-rate alerts, Alertmanager config) (wave `1`)
   - `observability-network-policies` (wave `2`: `monitoring` & `opentelemetry` `NetworkPolicy` isolation, once the collector app has created `opentelemetry`)
3. Each chart layers base values (`deploy/kubernetes/helm/*/values-base.yaml`) with cloud-specific overlays (`values-eks.yaml`, `values-gke.yaml`) and strict `NetworkPolicy` isolation (`deploy/kubernetes/network-policies/`).

---

## 4. Three-Layer Terraform Observability-as-Code Flow (`deploy/terraform/`)

1. **`modules/storage`**: Provisions S3 / GCS object storage buckets and IAM/workload-identity bindings for Loki chunks, Tempo blocks, and Thanos/Prometheus long-term storage.
2. **`modules/kubernetes_stack`**: Deploys Helm releases (Prometheus stack, Loki, Tempo, OpenTelemetry Collector) referencing storage module outputs.
3. **`modules/grafana_provisioning`**: Provisions Grafana folders, 4 validated dashboards (`microservice-golden-signals`, `microservice-apm`, `logs-explorer`, `platform-overview`), and canonical SLO alert rules (`alerts.tf`).

---

## 5. Pre-Commit & CI Truth-Gate Verification Flow

1. `./scripts/check_secrets.sh` — TruffleHog verified git history + static secret/DSN scan.
2. `./scripts/check_leaf_imports.sh` — Confirms `deploy/docker-compose/demo-app` remains 100% pure Go standard library (`0` third-party dependencies).
3. `./scripts/check_deprecation.sh` — Enforces strict `N + 2` deprecation window formatting.
4. `./scripts/check_version.sh` — Validates `v0.8.0` parity across `README.md`, `CHANGELOG.md`, `AGENTS.md`, `skills/*/SKILL.md`, ArgoCD manifests, Prometheus alert volume mounts, Grafana dashboard metric catalogs, and documentation claims.
5. `./scripts/test_alerts.sh` — Validates PromQL AST equivalence and Alertmanager standalone/Helm parity.
6. `(cd deploy/docker-compose/demo-app && go test -race -cover ./...)` — Enforces `100.0%` statement coverage with zero data races.
