---
applyTo: "{deploy/**,compose.yaml,prometheus/**,grafana/**,helm/**,terraform/**,otel/**}"
---

# Observability, SLO, GitOps & Terraform Instructions

These rules apply to OpenTelemetry Collector pipelines, Prometheus/Alertmanager rules, Loki/Tempo configs, Grafana dashboards, Kubernetes Helm/ArgoCD manifests, and Terraform IaC modules.

## OpenTelemetry Collector, Single-Node VPS & LGTM Pipelines

- Always place `memory_limiter` **first**, run `transform/pii_redaction` edge PII & credential redaction before Tempo/Loki export, and place `batch` **last** in every OpenTelemetry Collector pipeline (`traces`, `metrics`, `logs`) across standard Docker Compose, Single-Node VPS (`deploy/docker-compose/single-node/otel-collector-config.yml`), and Kubernetes Helm (`deploy/kubernetes/helm/otel-collector/values.yaml` & `sampling-strategies.yaml`) to prevent OOM cascades and telemetry PII leaks.
- Expose trace-derived RED metrics via the `spanmetrics` connector on `:8889` (`traces_spanmetrics_calls_total`, `traces_spanmetrics_duration_milliseconds_bucket`).
- Keep Loki configured with TSDB schema `v13` and `allow_structured_metadata: true`. Store high-cardinality IDs (`trace_id`, `span_id`, `request_id`) in structured metadata, never as indexed stream labels.
- Keep the Single-Node Host-Loopback VPS profile (`deploy/docker-compose/docker-compose.single-node.yml`, `deploy/docker-compose/single-node/`, `docs/SINGLE_NODE_VPS_GUIDE.md`, `docs/adr/0004-single-node-host-loopback-lgtm.md`) strictly bound to `127.0.0.1` (`network_mode: host`), within its `2,112 MiB` (~2.06 GiB) container memory budget, and protected by reverse-proxy `forward_auth` Grafana Auth-Proxy SSO (`X-WEBAUTH-*` header stripping).
- Preserve Frontend RUM (`rum_*`, `alerts-rum.yml`, `frontend-rum-errors.json`, PII scrubbing per `docs/FRONTEND_RUM_TELEMETRY.md`) and Transactional Outbox/CDC (`outbox_*`, `cdc_replication_lag_seconds`, `alerts-outbox-cdc.yml`, `outbox-cdc-health.json`, per `docs/OUTBOX_CDC_OBSERVABILITY.md`) contracts.

## Canonical Availability SLI, Prometheus Alerts & Alertmanager Parity

- Preserve **exact PromQL AST equivalence** for HTTP `5xx` availability error ratio (`status=~"5.."` over total `http_requests_total`, excluding `4xx` client faults) across all four layers:
  1. `deploy/slo/canonical_sli.promql`
  2. `deploy/docker-compose/prometheus/alerts.yml` (`HighErrorRate`)
  3. `deploy/kubernetes/alerts/slo-alerts.yaml` (all 5 `job:http_requests:error_rate_{5m,30m,1h,6h,3d}` recording rules + `14.4x` 5m/1h, `6.0x` 30m/6h, `1.0x` 6h/3d burn-rate alerts)
  4. `deploy/terraform/modules/grafana_provisioning/alerts.tf` (`HighErrorRateP1`)
- Keep `deploy/kubernetes/alerts/alertmanager.yaml` and `alertmanager.config` in `deploy/kubernetes/helm/kube-prometheus-stack/values-base.yaml` strictly identical (`global`, `route`, `inhibit_rules`, `receivers`).
- Every `deploy/docker-compose/prometheus/alerts*.yml` file (`alerts.yml`, `alerts-rum.yml`, `alerts-outbox-cdc.yml`, `alerts-infra-runtime.yml`, `alerts-compliance-security.yml`) must:
  - Be listed in both `deploy/docker-compose/prometheus/prometheus.yml` and `deploy/docker-compose/single-node/prometheus.yml` with matching read-only volume mounts in `deploy/docker-compose/docker-compose.yml` and `deploy/docker-compose/docker-compose.single-node.yml` (enforced by `./scripts/check_docs_guardrails.sh`)
  - Preserve explicit denominator `> 0` guards and minimum 5-minute traffic volume gates on HTTP resilience (`OutboundHTTPClientErrorRateHigh`, `HTTPRequestTimeoutSpike`) and low-traffic SLO alerts (`LowTrafficHighErrorBurst`)
  - Have a matching `alerts*-test.yaml` Promtool test file wired into `scripts/test_alerts.sh`
  - Map every firing alert to an actionable runbook section in `docs/RUNBOOKS.md`.
- Validate all alert changes with `./scripts/test_alerts.sh` and `./scripts/check_version.sh`.

## Grafana Dashboards

- All 9 dashboard JSONs under `deploy/docker-compose/grafana/dashboards/` (`platform-overview.json`, `microservice-apm.json`, `logs-explorer.json`, `microservice-golden-signals.json`, `frontend-rum-errors.json`, `outbox-cdc-health.json`, `go-runtime-workers-cache.json`, `database-pool-storage.json`, `vps-host-edge-proxy.json`) must be indexed in `docs/CODEGRAPH.md`.
- Every PromQL expression in Grafana dashboards must query only real, exported metrics registered in the `VALID_METRICS` catalog in `scripts/check_version.sh`.

## Kubernetes, Helm, ArgoCD & Terraform IaC

- Keep all ArgoCD `targetRevision` fields and raw `valueFiles` URLs in `deploy/kubernetes/argocd/` synchronized to the canonical release version (`v0.7.1`).
- Validate both Docker Compose profiles (`docker compose -f deploy/docker-compose/docker-compose.yml config --quiet`, `docker compose -f deploy/docker-compose/docker-compose.single-node.yml config --quiet`), Helm base values and cloud overlays (`values-eks.yaml`, `values-gke.yaml`), and Kubernetes manifests with `helm template ... | kubeconform -strict -ignore-missing-schemas` and `python3 -m yamllint .`.
- Keep containers hardened (`readOnlyRootFilesystem: true`, `runAsNonRoot: true`, `drop: ["ALL"]`) and RBAC/NetworkPolicies least-privilege.
- Keep `deploy/terraform/` cleanly formatted (`terraform -chdir=deploy/terraform fmt -check -recursive`), valid (`terraform validate`), and clean under `tflint --recursive`. Never commit plaintext credentials, live tokens, or `.tfvars` secrets.
