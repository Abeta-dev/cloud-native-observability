# Changelog

> **Note on Repository History**: History reconstructed on 2026-09-15; see CHANGELOG.md for the real feature timeline.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.8.0] - 2026-12-29

Security-hardened and retention-complete minor release binding Docker Compose telemetry ports strictly to `127.0.0.1` (`CNO_BIND_ADDR`), defaulting anonymous Grafana access to `Viewer` with `GF_ADMIN_PASSWORD` and root `.env` support, routing host port `4317` gRPC traffic through the OTel Collector, enabling named-volume persistence and Loki `/loki` compactor retention (`168h` Compose / `30d` Helm & Terraform), enforcing ArgoCD `observability-secrets` `/data` drift protection and a new `observability-network-policies` child app (`sync-wave: 2`), asserting `loki`/`tempo`/`alertmanager` health in `smoke_test.sh`, and adding explicit HTTP server timeouts in `demo-app` — synchronized to `v0.8.0` across docs, skills, ArgoCD manifests, and portal metadata.

### Security
- compose: Every published port in `deploy/docker-compose/docker-compose.yml` now binds to `127.0.0.1` (override with `CNO_BIND_ADDR`), so the unauthenticated Prometheus lifecycle API, Loki, Tempo, Alertmanager and the collector are no longer reachable from the network by default.
- compose: Anonymous Grafana visitors get `Viewer` instead of `Admin`, and the admin password comes from `GF_ADMIN_PASSWORD` (default `admin` for loopback-only use).
- argocd: `observability-secrets` sets `ignoreDifferences` on Secret `/data` with `RespectIgnoreDifferences=true`, so a rotated Grafana password or an External Secrets value is no longer reset to the committed development default by self-heal. `deploy/kubernetes/secrets/secrets.yaml` now uses base64 `data:` instead of write-only `stringData:` so that ignore compares cleanly; README and the manifests note that rotating the Secret after first bootstrap does not change the password already stored in `grafana.db`.
- compose: `make up`/`logs`/`ps`/`clean` now run against the root `compose.yaml`, so `GF_ADMIN_PASSWORD`, `GF_AUTH_ANONYMOUS_ENABLED` and `CNO_BIND_ADDR` in `./.env` are applied (the nested file ignored that `.env`). README gains a Compose variable table and a trusted-network warning for the unauthenticated Prometheus lifecycle API, Loki, Tempo, Alertmanager and collector.
- compose: Grafana sets `GF_USERS_AUTO_ASSIGN_ORG_ROLE=Viewer`; `kube-prometheus-stack` `values-base.yaml` pins `grafana.ini` anonymous auth off, sign-up off and `auto_assign_org_role: Viewer`.

### Fixed
- compose: Host port `4317` now goes to the OTel Collector instead of Tempo, so OTLP gRPC traffic gets the same `memory_limiter`, PII redaction and `spanmetrics` as OTLP HTTP. Tempo's OTLP receiver stays internal.
- compose: Prometheus, Loki, Tempo, Grafana and Alertmanager keep data in named volumes, and Prometheus retention is bounded by `PROMETHEUS_RETENTION` (default `7d`). Loki's volume and paths are `/loki` (the only directory the uid-10001 image owns; a volume at `/tmp/loki` crash-looped Loki on `mkdir` permission denied), and its compactor deletes logs older than `168h`.
- compose: `make restart` uses `docker compose restart` and keeps the named volumes (it previously ran `down -v`).
- smoke test: `scripts/smoke_test.sh` asserts `up{job="loki"}`, `up{job="tempo"}` and `up{job="alertmanager"}` are `1`, so a crash-looping backend fails CI.
- kubernetes: `deploy/kubernetes/helm/loki/values.yaml` enables compactor retention with `delete_request_store: s3` (not the removed `shared_store`), so `retention_period: 30d` actually deletes old chunks. The Terraform `kubernetes_stack` Loki release gets the same compactor retention, driven by `log_retention_days`.
- kubernetes: New ArgoCD child app `deploy/kubernetes/argocd/apps/network-policies.yaml` (sync-wave `2`, `CreateNamespace=true`) syncs `deploy/kubernetes/network-policies/`, which the app-of-apps never applied before. Before turning it on, `observability-netpol.yaml` now lets the collector reach `loki-gateway` (TCP `8080`/`80`) for OTLP logs, lets the kube-apiserver reach the Prometheus Operator admission webhook (`10250`), and lets the monitoring plane reach the kube-apiserver (`6443`), kubelet (`10250`) and host-network node-exporter (`9100`).
- demo-app: The HTTP server sets read-header, read, write and idle timeouts (`newHTTPServer`, unit-tested for the exact `5s`/`15s`/`30s`/`60s` values).

### Changed
- release: Synchronized `AGENTS.md`, `skills/*/SKILL.md`, `README.md`, `CONTRIBUTING.md`, `SECURITY.md` (`0.8.x` Active / Current, currently `v0.8.0`), `Makefile`, `.github/module-agents.json`, `.github/copilot-instructions.md`, `.github/agents/*.agent.md`, `.github/instructions/*.instructions.md`, `.github/workflows/release.yml`, `docs/FLOWS.md`, `docs/CODEGRAPH.md`, `docs/INTEGRATION_GUIDE.md`, `docs/VERSIONING.md`, `docs/index.html`, `docs/llms.txt`, `llms.txt`, `deploy/kubernetes/argocd/` manifests (`targetRevision: v0.8.0`), `scripts/check_version.sh`, and `scripts/module_agent_review.sh` to `v0.8.0`.

## [0.7.2] - 2026-12-22

Hardening patch release adding a 5-minute request volume floor (`>= 20` req/5m) and `{status_class!=""}` double-counting guard to `FrontendAPIFiveXXSurge`, wiring Kubernetes OTel Collector `podMonitor`/`serviceMonitor` metrics scraping (`:8888`/`:8889`/`:8890`) with tightened `monitoring`/`opentelemetry` `NetworkPolicy` isolation, migrating tail sampling to anchored RE2 prefix regexes on stable OTel SemConv `url.path` and modern `service.telemetry.metrics.readers` (`>= 0.110` confmap-safe), running `demo-app` as non-root on `alpine:3.23.8` (`golang:1.26.0-alpine3.23`), and upgrading multi-arch LGTM + OTel container images — synchronized to `v0.7.2` across docs, skills, ArgoCD manifests, and portal metadata.

### Fixed
- alerts: Added a minimum 5-minute request volume floor (`and sum(increase(rum_api_requests_total{status_class!=""}[5m])) by (service_name) >= 20`) and `{status_class!=""}` double-counting guard to `FrontendAPIFiveXXSurge` in `deploy/docker-compose/prometheus/alerts-rum.yml` (and `frontend-rum-errors.json`), expanded Promtool boundary regression tests in `deploy/docker-compose/prometheus/alerts-rum-test.yaml` (`eval_time: 2m`, exact `20`/`19` req/5m floor, `2.0%` healthy boundary, unlabeled counter guard), and synchronized `docs/RUNBOOKS.md`, `docs/FRONTEND_RUM_TELEMETRY.md`, and `README.md`.
- kubernetes: Enabled `ports.metrics` (`:8888`), disabled unused inherited chart default `metrics` pipeline and legacy Jaeger/Zipkin `hostPort`s, and wired `podMonitor`/`serviceMonitor` (with `extraLabels: { release: kube-prometheus-stack }`) in `deploy/kubernetes/helm/otel-collector/values.yaml` to scrape collector self-telemetry (`:8888`), trace-derived `spanmetrics` (`:8889`), and unprefixed OTLP application metrics (`:8890`); tightened `deploy/kubernetes/network-policies/observability-netpol.yaml` to restrict internal scrape/backend ports strictly to observability namespaces and added a companion `opentelemetry-collector-plane` `NetworkPolicy` for the ArgoCD `opentelemetry` namespace.
- otel: Migrated critical-route tail sampling in `deploy/kubernetes/helm/otel-collector/values-sampling-tail.yaml` and `deploy/kubernetes/helm/otel-collector/sampling-strategies.yaml` to anchored RE2 prefix regexes (`^/api/v1/checkout(/|$)`, `^/api/v1/payments(/|$)`) with bounded `cache_max_size: 1024` on stable OTel HTTP semantic convention `url.path` (plus query-string-safe `http.target` fallback `([/?]|$)`), migrated all three OTel Collector configs from deprecated `service.telemetry.metrics.address` to `service.telemetry.metrics.readers` (`pull.exporter.prometheus` preserving `otelcol_process_memory_rss` naming, with `address: null` in Helm `values.yaml`), and escaped OTTL regex capture-group backreferences (`${1}` -> `$${1}`) for strict confmap compatibility (`>= 0.110`).

### Changed
- containers: Hardened `deploy/docker-compose/demo-app/Dockerfile` to execute as a dedicated non-root `app` user, replaced EOL `alpine:3.19.1` with supported `alpine:3.23.8`, and pinned builder to `golang:1.26.0-alpine3.23`; upgraded multi-arch (`linux/amd64` + `linux/arm64`) stack images across `deploy/docker-compose/docker-compose.yml`, `deploy/docker-compose/docker-compose.single-node.yml`, `deploy/kubernetes/helm/otel-collector/values.yaml`, `deploy/terraform/modules/grafana_provisioning/main.tf` (`prometheusVersion = "2.55.1"`), CI/Release workflows (expanding Helm mode/overlay + NetworkPolicy `kubeconform` + `smoke_test.sh` OTel target checks), and documentation to `prom/prometheus:v2.55.1`, `prom/alertmanager:v0.28.1`, `prom/node-exporter:v1.9.1`, `grafana/loki:3.4.2`, `grafana/tempo:2.7.2`, `grafana/grafana:11.6.16`, `otel/opentelemetry-collector-contrib:0.119.0`, and `curlimages/curl:8.13.0`.
- release: Synchronized `AGENTS.md`, `skills/*/SKILL.md`, `README.md`, `CONTRIBUTING.md`, `SECURITY.md` (`0.7.x` Active / Current, currently `v0.7.2`), `Makefile`, `.github/module-agents.json`, `.github/copilot-instructions.md`, `.github/agents/*.agent.md`, `.github/instructions/*.instructions.md`, `.github/workflows/release.yml`, `docs/FLOWS.md`, `docs/CODEGRAPH.md`, `docs/INTEGRATION_GUIDE.md`, `docs/VERSIONING.md`, `docs/index.html`, `docs/llms.txt`, `llms.txt`, `deploy/kubernetes/argocd/` manifests (`targetRevision: v0.7.2`), `scripts/check_version.sh`, and `scripts/module_agent_review.sh` to `v0.7.2`.

## [0.7.1] - 2026-12-21

Hardening patch release eliminating 2x PromQL denominator double-counting (`{status!=""}`) across Canonical SLI, Compose, Kubernetes, Terraform, and dashboards, isolating OTel Collector `spanmetrics` (`:8889`) from unprefixed OTLP app metrics (`:8890`), fixing alert cardinality/denominator/inhibition edge cases, eliminating `demo-app` histogram double-accumulation and data races (`100.0%` coverage), hardening Grafana dashboard expressions, and enforcing fail-closed Module Code-Owner Agent PR governance — synchronized to `v0.7.1` across docs, skills, ArgoCD manifests, and portal metadata.

### Fixed
- promql: Added `{status!=""}` denominator and volume filtering across `deploy/slo/canonical_sli.promql`, `deploy/docker-compose/prometheus/alerts.yml` (`HighErrorRate`, `HTTPRequestTimeoutSpike`), `deploy/docker-compose/prometheus/alerts-infra-runtime.yml`, `deploy/docker-compose/prometheus/alerts-compliance-security.yml` (`HighAuthDeniedBurst`), `deploy/kubernetes/alerts/slo-alerts.yaml` (and synced `rules/slo-rules.yaml`, plus `or (0 * ...)` numerator fallback so healthy zero-5xx services retain their SLO series), `deploy/terraform/modules/grafana_provisioning/alerts.tf` (aligned `by (service)` grouping), and `microservice-golden-signals.json` / `microservice-apm.json` dashboards to eliminate 2x denominator double-counting against `go-libs/ginmw.MetricsEndpoint()` unlabeled summary counters; updated `scripts/check_version.sh` Canonical SLI AST gate to enforce denominator `{status!=""}` parity across all layers.
- otel: Split OpenTelemetry Collector metrics into two isolated pipelines across standard Compose (`deploy/docker-compose/otel-collector/otel-collector-config.yml`), single-node VPS (`deploy/docker-compose/single-node/otel-collector-config.yml`), and Kubernetes Helm (`deploy/kubernetes/helm/otel-collector/values.yaml`): `metrics/spanmetrics` -> `prometheus/spanmetrics` (`:8889`, `namespace: traces_spanmetrics`) and `metrics/app` -> `prometheus/app` (`:8890`, unprefixed) so OTLP application metrics retain canonical names; wired `:8890` scrape jobs in Prometheus configs, Docker Compose ports, and Kubernetes `NetworkPolicy`, and added stable OTel SemConv dimensions (`http.response.status_code`, `http.request.method`, `deployment.environment.name`).
- alerts: Eliminated unbounded `session_id` cardinality bomb from `LongRunningImpersonationSession` (aggregated strictly `by (service)`), standardized `alerts-compliance-security.yml` on the `service` label for Alertmanager routing templates, fixed `ServerlessDBPoolSaturationHigh` and `ServerlessDBPoolWaitLatencyHigh` (`> 0` / `> 1` denominator guards eliminating `max_conns == 0` and 1-connection `MaxConns == 1` false fires, plus canonical `db_pool_checked_out` / `db_pool_max_open` fallback parity), and replaced dead `equal: ["alertname", ...]` Alertmanager `inhibit_rules` in `deploy/kubernetes/alerts/alertmanager.yaml` and `deploy/kubernetes/helm/kube-prometheus-stack/values-base.yaml` with `alert_group`-scoped inhibition paired across critical/warning rules.
- alerts: Added `(app_workerpool_queue_capacity > 0)` divide-by-zero guard to `WorkerpoolQueueNearFull`, guarded `FrontendAPIFiveXXSurge` denominator with `(sum(rate(rum_api_requests_total[5m])) by (service_name) > 0)` in `alerts-rum.yml` (and synced `docs/RUNBOOKS.md`), and added low-traffic minimum volume floors (`>= 30` req/5m) to `HighErrorRate` and `HighLatencyP99` in `deploy/docker-compose/prometheus/alerts.yml` with Promtool regression and boundary unit tests across all modified suites.
- demo-app: Fixed double-cumulative Prometheus histogram bug in `deploy/docker-compose/demo-app/main.go` (`recordDuration` now clamps negative/`NaN`/`±Inf` samples, increments only the matching bucket under `durationMu`, and `handleMetrics` snapshots buckets/`+Inf`/`_sum`/`_count` atomically under `RLock`), eliminated `otelEndpoint` data race and worker-pool `poolQueueDepth` TOCTOU/underflow races (`endpointMu`, `tryEnqueueTask`, `completeTask`), bounded OTLP HTTP requests with `context.WithTimeout`, marshal error checks, and 4 KiB body draining, emitted stable OTel SemConv attributes (`deployment.environment.name`, `http.response.status_code`, `http.request.method`), and added concurrent `-race` regression tests maintaining `100.0%` statement coverage.
- dashboards: Fixed metric name typos in `go-runtime-workers-cache.json` (`app_worker_queue_depth` -> `app_workerpool_queue_depth`, `app_cache_requests_total` -> `app_cache_hits_total + app_cache_misses_total`), guarded divide-by-zero and `0/0 -> NaN` cache/error ratio expressions across `frontend-rum-errors.json`, `microservice-apm.json`, and `microservice-golden-signals.json` (both Docker Compose and Terraform copies), and replaced hardcoded `{service="demo-app"}` filters in `microservice-apm.json` with a `$service` template variable.
- governance: Hardened Module Code-Owner Agent gate (`.github/workflows/module-agent-review.yml` + `scripts/module_agent_review.sh`) with fail-closed anti-rubber-stamp checks (per-PR branch checkout, GraphQL unresolved non-outdated review threads, active non-bot `CHANGES_REQUESTED`, and unresolved `NEEDS FIXES`/`**[P0`/`**[P1` HEAD reviews -> dismiss stale bot approval & emit `⏸️ HOLD — Unresolved Review Findings`) plus changed-file tracking-prefix, brand, and local-path hygiene checks.

### Changed
- release: Synchronized `AGENTS.md`, `skills/*/SKILL.md`, `README.md`, `CONTRIBUTING.md`, `SECURITY.md` (`0.7.x` Active / Current, currently `v0.7.1`), `Makefile`, `.github/module-agents.json`, `.github/copilot-instructions.md`, `.github/agents/*.agent.md`, `.github/instructions/*.instructions.md`, `.github/workflows/release.yml`, `docs/FLOWS.md`, `docs/CODEGRAPH.md`, `docs/INTEGRATION_GUIDE.md`, `docs/VERSIONING.md`, `docs/index.html`, `docs/llms.txt`, `llms.txt`, `deploy/kubernetes/argocd/` manifests (`targetRevision: v0.7.1`), `scripts/check_version.sh`, and `scripts/module_agent_review.sh` to `v0.7.1`.

## [0.7.0] - 2026-12-16

Pure-tech compliance, security, and serverless/low-`MaxConns` database pool Prometheus alerting suite (`deploy/docker-compose/prometheus/alerts-compliance-security.yml`) with full Promtool firing and non-firing unit tests (`alerts-compliance-security-test.yaml`), standard and single-node Docker Compose wiring, incident response SOPs in `docs/RUNBOOKS.md`, and synchronized `v0.7.0` documentation, skills, ArgoCD GitOps manifests, and portal metadata.

### Added
- alerts: Added generic compliance, authorization, audit security, and serverless database pool alerting rules in `deploy/docker-compose/prometheus/alerts-compliance-security.yml`:
  - `compliance_security_alerts`: `HighAuthDeniedBurst` (volume-gated HTTP 401/403 burst `>50/5m` and `>20%` ratio), `AnomalousBulkExportBurst` (`>25` bulk export requests in `15m`), `FeatureFlagKillSwitchActive` (critical feature flag disabled `>15m`), and `LongRunningImpersonationSession` (privileged impersonation session age `>3600s`).
  - `serverless_db_pool_alerts`: `ServerlessDBPoolSaturationHigh` (`pgxpool` saturation `>85%` on low-`MaxConns <= 10` serverless/PgBouncer transaction-mode pools) and `ServerlessDBPoolWaitLatencyHigh` (empty acquire wait rate `>1/s` while pool utilization `>80%`).
- tests: Added comprehensive Promtool firing and non-firing unit tests covering all 6 alert rules (including low-traffic suppression, healthy ratios, non-critical flags, large traditional pools, and zero-`MaxConns` clamping) in `deploy/docker-compose/prometheus/alerts-compliance-security-test.yaml`, wired into `scripts/test_alerts.sh`.
- compose: Wired `alerts-compliance-security.yml` into `deploy/docker-compose/prometheus/prometheus.yml`, `deploy/docker-compose/single-node/prometheus.yml`, `deploy/docker-compose/docker-compose.yml`, and `deploy/docker-compose/docker-compose.single-node.yml`.
- docs: Added incident triage and mitigation runbooks for all 6 new alerts in `docs/RUNBOOKS.md` and documented 401/403 security alerting separation in `docs/SLO_DESIGN.md`.

### Changed
- release: Synchronized `AGENTS.md`, `skills/*/SKILL.md`, `README.md`, `CONTRIBUTING.md`, `SECURITY.md` (`0.7.x` Active / Current), `Makefile`, `.github/module-agents.json`, `.github/copilot-instructions.md`, `.github/agents/*.agent.md`, `.github/instructions/*.instructions.md`, `.github/workflows/release.yml`, `docs/FLOWS.md`, `docs/CODEGRAPH.md`, `docs/INTEGRATION_GUIDE.md`, `docs/SINGLE_NODE_VPS_GUIDE.md`, `docs/VERSIONING.md`, `docs/index.html`, `docs/llms.txt`, `llms.txt`, `deploy/kubernetes/argocd/` manifests (`targetRevision: v0.7.0`), `scripts/check_version.sh`, and `scripts/module_agent_review.sh` to `v0.7.0`.

## [0.6.0] - 2026-12-14

Single-node host-loopback VPS LGTM observability profile (`linux/arm64` & `linux/amd64`, ~2.06 GiB container memory budget, reverse-proxy `forward_auth` Grafana Auth-Proxy SSO), three new generic production Grafana dashboards (Go runtime/workers/cache, database pool/storage capacity, and VPS host/edge proxy), generic runtime/DB/host/volume-gated SLO Prometheus alert rules with full Promtool firing & non-firing unit tests, GitHub Copilot custom agents + setup steps + CVE-2026-54316-hardened `/ai-review` + zero-secret `issue-triage` automation, and synchronized `v0.6.0` documentation, skills, portal, ArgoCD GitOps manifests, and companion ecosystem pins (`go-libs v0.10.0`, `go-fintech-india v0.9.0`, `go-app-kit v0.10.0`).

### Added
- docker-compose: Added production-hardened single-node host-loopback VPS LGTM compose profile (`deploy/docker-compose/docker-compose.single-node.yml` and loopback configurations under `deploy/docker-compose/single-node/`) running OTel Collector, Prometheus, Loki TSDB `v13`, Tempo, Alertmanager, Grafana (Auth-Proxy SSO with zero static passwords), and `node-exporter` strictly on `127.0.0.1` (`network_mode: host`) within a `2,112 MiB` (~2.06 GiB) container memory cap.
- docs: Added `docs/SINGLE_NODE_VPS_GUIDE.md` (loopback isolation, reverse-proxy Caddy/NGINX `forward_auth` header stripping for `X-WEBAUTH-*`, retention/disk sizing, and health-check/reload commands) and `docs/adr/0004-single-node-host-loopback-lgtm.md`.
- dashboards: Added 3 generic production Grafana dashboards under `deploy/docker-compose/grafana/dashboards/`:
  - `go-runtime-workers-cache.json` (Go heap alloc/in-use/sys, GC pause/cycle rate, goroutines, bounded worker pool queue depth, typed cache hit ratio, and circuit breaker states).
  - `database-pool-storage.json` (DB connection pool saturation, query P95 latency, DB storage capacity with 14-day `predict_linear` forecast, and object-storage operation rate/errors/P95 latency).
  - `vps-host-edge-proxy.json` (`node_exporter` CPU, memory, root filesystem saturation + 14-day forecast, open FDs, TCP established connections, plus reverse-proxy edge RPS, status classes, P95 latency, and upstream health).
- alerts: Added generic runtime, database pool, storage quota, host VPS, circuit breaker, and volume-gated low-traffic SLO alert rules (`deploy/docker-compose/prometheus/alerts-infra-runtime.yml`) and comprehensive Promtool firing + non-firing unit tests (`deploy/docker-compose/prometheus/alerts-infra-runtime-test.yaml`), wired into `deploy/docker-compose/prometheus/prometheus.yml`, `deploy/docker-compose/docker-compose.yml`, and `scripts/test_alerts.sh`.
- docs: Documented volume-gated low-traffic burn-rate protection in `docs/SLO_DESIGN.md` and added incident triage/mitigation runbooks for every new alert in `docs/RUNBOOKS.md`.
- agents: Configured GitHub Copilot repository and path-scoped instructions (`.github/copilot-instructions.md`, `.github/instructions/{go,observability,docs,workflows}.instructions.md`), 4 official GitHub Custom Agents (`.github/agents/{pr-reviewer,security-auditor,docs-sync,observability-engineer}.agent.md`), Copilot environment setup workflow (`.github/workflows/copilot-setup-steps.yml` pre-installing Go `1.26.0`, Helm, Terraform, Python YAML linters, and SHA-256-verified `impeccable`), CVE-2026-54316-hardened fork-safe maintainer `/ai-review` workflow (`.github/workflows/ai-pr-review.yml`, trusted `main`-only checkout, live collaborator permission verification, 24 KiB diff cap, `<UNTRUSTED_PR_DATA>` prompt-injection isolation, advisory sticky comment), and zero-secret deterministic issue triage (`.github/workflows/issue-triage.yml`), wired into `AGENTS.md`, `.github/module-agents.json`, `llms.txt`, and `docs/llms.txt` (#31).

### Fixed
- otel: Hardened `transform/pii_redaction` across standard Docker Compose, Single-Node VPS (`deploy/docker-compose/single-node/otel-collector-config.yml`), Kubernetes Helm (`values.yaml`), and AWS X-Ray / GCP Cloud Trace sampling overlays (`sampling-strategies.yaml`) to scrub JSON-quoted credentials, JWTs, provider API keys, emails, Indian PAN, Aadhaar, and `+91` mobile numbers across `span`, `spanevent`, `log` attributes, and string `log` bodies (`where IsString(body)`) without corrupting `trace_id`, `span_id`, or RFC 4122 UUIDs; fixed Docker Compose OTel pipeline processor ordering (`memory_limiter` first, `transform/pii_redaction` + `resource` before `batch`, `batch` last).
- alerts: Added explicit denominator `> 0` guards and minimum 5-minute traffic volume gates (`>= 20` outbound requests for `OutboundHTTPClientErrorRateHigh`, `>= 50` inbound requests for `HTTPRequestTimeoutSpike`) with negative low-volume Promtool unit tests to prevent false pages during quiet windows, and fixed the invalid Loki LogQL operator (`|= "504" or |= "deadline exceeded"` -> `|~ "504|deadline exceeded"`) in `docs/RUNBOOKS.md`.
- docs: Corrected `go-libs` integration recipes in `docs/INTEGRATION_GUIDE.md` to match verified exported signatures (`ginmw.NewMetricsTracker` / `ginmw.REDMetrics` / `ginmw.MetricsEndpoint`, `httpclient.NewInstrumented(tracer, totalTimeout, opts...)`, `logger.NewTraceContextHandler(redactingHandler, telemetry.TraceAndSpanID)`), and extended `scripts/check_docs_guardrails.sh` + `scripts/module_agent_review.sh` to validate both standard and single-node Compose profiles.

### Changed
- release: Synchronized `AGENTS.md`, `skills/*/SKILL.md`, `README.md`, `CONTRIBUTING.md`, `SECURITY.md` (`0.6.x` Active / Current), `Makefile`, `.github/CODEOWNERS`, `.github/module-agents.json`, `.github/copilot-instructions.md`, `.github/agents/docs-sync.agent.md`, `.github/instructions/docs.instructions.md`, `.github/workflows/release.yml`, `docs/FLOWS.md`, `docs/CODEGRAPH.md`, `docs/INTEGRATION_GUIDE.md`, `docs/VERSIONING.md`, `docs/index.html`, `docs/llms.txt`, `llms.txt`, `deploy/kubernetes/argocd/` manifests, `scripts/check_version.sh`, and `scripts/module_agent_review.sh` to `v0.6.0`, and aligned companion ecosystem pins to `go-libs v0.10.0` (50 packages), `go-fintech-india v0.9.0` (23 domain files), and `go-app-kit v0.10.0`.

## [0.5.2] - 2026-12-14

Prometheus alert volume-mount fix & automated guardrail, OpenTelemetry Collector edge PII/credential redaction (`transform/pii_redaction`) across Docker Compose and Kubernetes Helm, outbound HTTP client & HTTP 504 request-timeout alerting with Promtool unit tests and incident runbooks, expanded `go-libs` downstream integration recipes, and synchronized `v0.5.2` ArgoCD manifests, docs portal, skills, and companion pins.

### Fixed
- compose: Mounted `./prometheus/alerts-rum.yml:/etc/prometheus/alerts-rum.yml:ro` and `./prometheus/alerts-outbox-cdc.yml:/etc/prometheus/alerts-outbox-cdc.yml:ro` into `cno-prometheus` in `deploy/docker-compose/docker-compose.yml` so every `rule_files` entry declared in `deploy/docker-compose/prometheus/prometheus.yml` loads cleanly on startup.
- guardrails: Added an automated verification check in `scripts/check_docs_guardrails.sh` enforcing that every `rule_files` entry in `deploy/docker-compose/prometheus/prometheus.yml` exists on disk and has a matching volume mount in `deploy/docker-compose/docker-compose.yml`.

### Added
- otel: Added `transform/pii_redaction` edge PII & credential redaction processor to `deploy/docker-compose/otel-collector/otel-collector-config.yml` and `deploy/kubernetes/helm/otel-collector/values.yaml` (plus sampling overlays) scrubbing sensitive span/spanevent/log attribute keys (`authorization`, `cookie`, `password`, `passwd`, `token`, `secret`, `api_key`, `apikey`) and Bearer/credential patterns in attribute values and log bodies before exporting to Tempo or Loki.
- alerts: Added `http-resilience.alerts` rules (`OutboundHTTPClientErrorRateHigh` and `HTTPRequestTimeoutSpike`) in `deploy/docker-compose/prometheus/alerts.yml`, Promtool unit tests in `deploy/docker-compose/prometheus/alerts-test.yaml`, and incident response SOPs in `docs/RUNBOOKS.md`.
- docs: Expanded `docs/INTEGRATION_GUIDE.md` with copy-ready downstream consumer recipes for required Docker Compose config volume mounts, `go-libs/httpclient.NewInstrumented` + `ginmw.Timeout` + `ginmw.REDMetricsHandler` canonical SLI wiring, and `go-libs/logger.NewRedactingHandler` + `logger.NewTraceContextHandler` Loki-to-Tempo trace correlation.

### Changed
- release: Synchronized `AGENTS.md`, `skills/*/SKILL.md`, `README.md`, `SECURITY.md`, `CONTRIBUTING.md`, `Makefile`, `.github/module-agents.json`, `.github/workflows/release.yml`, `docs/FLOWS.md`, `docs/CODEGRAPH.md`, `docs/INTEGRATION_GUIDE.md`, `docs/VERSIONING.md`, `docs/index.html`, `docs/llms.txt`, `llms.txt`, `deploy/kubernetes/argocd/` manifests (`targetRevision: v0.5.2`), `scripts/check_version.sh`, and `scripts/module_agent_review.sh` to `v0.5.2`, and updated companion ecosystem pins (`go-libs v0.9.0`, `go-fintech-india v0.8.0`, `go-app-kit v0.10.0`).

## [0.5.1] - 2026-12-10

Automated PR documentation, `llms.txt` parity, Prometheus alert/Promtool wiring, Grafana dashboard CodeGraph completeness, and zero-local-path guardrails (`scripts/check_docs_guardrails.sh`) wired into `scripts/check_version.sh`, plus synchronized `v0.5.1` ArgoCD GitOps manifests and documentation portals.

### Changed
- governance: Added `scripts/check_docs_guardrails.sh` (invoked automatically by `scripts/check_version.sh` on every PR) enforcing byte-for-byte `llms.txt` ↔ `docs/llms.txt` parity, zero hardcoded local paths across all tracked files, `vX.Y.Z` lock-step across canonical docs/Makefile/skills/portal, Prometheus alert ↔ Promtool test ↔ `prometheus.yml` wiring, and Grafana dashboard ↔ `docs/CODEGRAPH.md` parity.
- release: Synchronized `AGENTS.md`, `skills/*/SKILL.md`, `README.md`, `CONTRIBUTING.md`, `Makefile`, `.github/module-agents.json`, `.github/PULL_REQUEST_TEMPLATE.md`, `docs/FLOWS.md`, `docs/CODEGRAPH.md`, `docs/INTEGRATION_GUIDE.md`, `docs/VERSIONING.md`, `docs/index.html`, `docs/llms.txt`, `llms.txt`, `deploy/kubernetes/argocd/` manifests, and `scripts/check_version.sh` to `v0.5.1`.

## [0.5.0] - 2026-12-09

Frontend RUM error telemetry and Transactional Outbox / CDC replication observability packs (Prometheus alert rules, Promtool unit tests, Grafana dashboards, incident runbooks, and architecture guides), SHA-pinned GitHub Actions updates, and synchronized `v0.5.0` ArgoCD GitOps manifests & `/impeccable`-audited portal.

### Added
- alerts: Added Transactional Outbox & CDC Replication Prometheus alerting rules (`deploy/docker-compose/prometheus/alerts-outbox-cdc.yml`) and unit tests (`deploy/docker-compose/prometheus/alerts-outbox-cdc-test.yaml`) covering `TransactionalOutboxBacklogHigh`, `TransactionalOutboxDeadLetterSpike`, and `CDCReplicationLagHigh`, wired into `deploy/docker-compose/prometheus/prometheus.yml` and `scripts/test_alerts.sh`.
- dashboards: Added `deploy/docker-compose/grafana/dashboards/outbox-cdc-health.json` for outbox queue depth, worker drain rate, dead-letter events, and CDC replication lag seconds.
- docs: Added `docs/OUTBOX_CDC_OBSERVABILITY.md` and updated `docs/RUNBOOKS.md`, `README.md`, `llms.txt`, and `docs/llms.txt`.
- alerts: Added Frontend RUM & Runtime Error Prometheus alerting rules (`deploy/docker-compose/prometheus/alerts-rum.yml`) and unit tests (`deploy/docker-compose/prometheus/alerts-rum-test.yaml`) covering `FrontendUnhandledErrorBurst`, `FrontendMainThreadFreezeSpike`, and `FrontendAPIFiveXXSurge`, wired into `deploy/docker-compose/prometheus/prometheus.yml` and `scripts/test_alerts.sh`.
- dashboards: Added `deploy/docker-compose/grafana/dashboards/frontend-rum-errors.json` for uncaught JS errors by kind, main-thread freezes > 1500ms, client-observed API 4xx/5xx ratio, and RUM error ingest throughput.
- docs: Added `docs/FRONTEND_RUM_TELEMETRY.md` (OTLP/HTTP ingest schema, PII scrubbing, SLO thresholds) and updated `docs/RUNBOOKS.md`, `README.md`, `llms.txt`, and `docs/llms.txt`.

### Changed
- release: Synchronized `AGENTS.md`, `skills/*/SKILL.md`, `README.md`, `docs/FLOWS.md`, `docs/CODEGRAPH.md`, `docs/INTEGRATION_GUIDE.md`, `docs/VERSIONING.md`, `docs/index.html`, `docs/llms.txt`, `llms.txt`, `deploy/kubernetes/argocd/` manifests, and `scripts/check_version.sh` to `v0.5.0`, bumped SHA-pinned GitHub Actions across `.github/workflows/*.yml`, and hardened `module-agent-review.yml` stale review dismissal.

## [0.4.1] - 2026-11-29

Mandatory 6-step AI agent grounding contract (`AGENTS.md` -> `ARCHITECTURE.md` -> `docs/FLOWS.md` -> `skills/<domain>/SKILL.md` -> `docs/CODEGRAPH.md` -> targeted verification), `/impeccable` documentation portal polish, and synchronized `v0.4.1` ArgoCD GitOps manifests.

### Documentation
- governance: Added the mandatory 6-step grounding order to `AGENTS.md`, added `docs/FLOWS.md` and `docs/CODEGRAPH.md` (deterministic cross-artifact dependency map, `demo-app` AST coordinates, Canonical SLI parity table, dashboard metric bindings, and ArgoCD/Terraform index), and registered both files in `.github/CODEOWNERS` and `.github/module-agents.json`.
- portal: Completed `/impeccable` polish on `docs/index.html` (added `FLOWS.md` and `CODEGRAPH.md` documentation cards, footer grounding links, and Abeta Go Ecosystem version sync) and synchronized `README.md`, `llms.txt`, `docs/llms.txt`, `docs/VERSIONING.md`, `docs/INTEGRATION_GUIDE.md`, `skills/*/SKILL.md`, `deploy/kubernetes/argocd/`, and `scripts/check_version.sh` to `v0.4.1`.

## [0.4.0] - 2026-11-21

Module Code-Owner Agent PR governance system (`.github/CODEOWNERS`, `.github/module-agents.json`, `scripts/module_agent_review.sh`, `.github/workflows/module-agent-review.yml`) with live Multi-Skill Quality & Architecture gates (`/impeccable`, `@uncle-bob-craft`, `@effective-agent-skills`, `@security-auditor`), SHA-pinned CodeQL, OpenSSF Scorecard, and Dependabot workflows, hardened GitHub Pages deployment, and `llms.txt` / `docs/llms.txt` AI discovery index.

### Added
- governance: Added `.github/CODEOWNERS`, `.github/module-agents.json`, `scripts/module_agent_review.sh` (Bash 3.2 compatible), and `.github/workflows/module-agent-review.yml` enforcing module-scoped review across `@cno-otel-lgtm-stack-agent`, `@cno-sre-slo-alerting-agent`, `@cno-gitops-terraform-agent`, and `@cno-platform-governance-agent` plus live `/impeccable`, `@uncle-bob-craft`, `@effective-agent-skills`, and `@security-auditor` checks.
- security: Added SHA-pinned CodeQL SAST (`.github/workflows/codeql.yml`), OpenSSF Scorecard (`.github/workflows/scorecard.yml`), and grouped Dependabot (`.github/dependabot.yml`) workflows with `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24: true` and upgraded `.github/PULL_REQUEST_TEMPLATE.md`.
- docs: Added `llms.txt` and `docs/llms.txt` AI discovery indexes, hardened `.github/workflows/pages.yml`, and documented the Abeta Go Ecosystem in `README.md`.

### Changed
- release: Synchronized `AGENTS.md`, `skills/*/SKILL.md`, `README.md`, `docs/index.html`, `docs/llms.txt`, `llms.txt`, `deploy/kubernetes/argocd/` manifests, and `scripts/check_version.sh` to `v0.4.0`, and bumped SHA-pinned GitHub Actions dependencies across `.github/workflows/*.yml`.

## [0.3.0] - 2026-11-05

Complete lowercase `github.com/abeta-dev/cloud-native-observability` module and documentation migration, Kubernetes OTel Collector Loki log pipeline parity, `AGENTS.md` / `skills/` path & architecture truthfulness alignment, TruffleHog + `scripts/check_secrets.sh` security gate, polished `docs/index.html` documentation portal, and `100.0%` statement coverage across `deploy/docker-compose/demo-app`.

### Added
- demo-app: Added `deploy/docker-compose/demo-app/go.mod` (`github.com/abeta-dev/cloud-native-observability/deploy/docker-compose/demo-app`, `Go 1.26.0`) and comprehensive unit test suite (`main_test.go`) achieving `100.0%` statement coverage with bounded OTLP telemetry dispatch concurrency.
- security: Added `scripts/check_secrets.sh` and TruffleHog CI secret-scanning gate enforcing zero tracked credential files, private key headers, cloud/API tokens, or embedded DSN passwords across tracked files and git history.
- otel-collector: Added `otlphttp/loki` exporter and `logs` pipeline (`[memory_limiter, k8sattributes, batch] -> [otlphttp/loki]`) to `deploy/kubernetes/helm/otel-collector/values.yaml` for parity with the Docker Compose OTLP log pipeline.
- scripts: Extended `scripts/check_version.sh` truthfulness gates to cover `AGENTS.md`, `skills/*/SKILL.md`, `scripts/check_secrets.sh`, and `demo-app` `100.0%` statement coverage verification.

### Changed
- docs: Standardized all repository and module paths to lowercase `github.com/abeta-dev/cloud-native-observability`, updated `docs/INTEGRATION_GUIDE.md` to use `github.com/abeta-dev/go-libs/telemetry`, `ginmw.Telemetry`, and `logger.FromContext`, and polished `docs/index.html` for semantic landmarks, WCAG AA contrast, responsive mobile navigation, and reduced-motion accessibility.
- skills: Synchronized `AGENTS.md` and all 4 `skills/*/SKILL.md` files with exact repository file paths, verification gates (`./scripts/check_secrets.sh`, `./scripts/check_version.sh`, `./scripts/test_alerts.sh`, `100.0%` `demo-app` coverage), and OpenTelemetry Collector `spanmetrics` connector semantics (`v0.3.0`).
- docker-compose: Removed duplicate `deploy/docker-compose/prometheus/prometheus.remote-write.yml` in favor of `deploy/docker-compose/prometheus/mimir-remote-write.yml`, and upgraded `demo-app/Dockerfile` builder image to `golang:1.26-alpine`.

## [0.2.5] - 2026-11-05

Portable multi-model AI Agent Skills (`SKILL.md`), root `AGENTS.md` context router, and synchronized GitOps/documentation release references.

### Documentation
- skills: Added portable multi-model `AGENTS.md` router and 4 operational Agent Skills (`cloud-native-observability`, `cno-otel-lgtm-stack`, `cno-sre-slo-alerting`, `cno-gitops-terraform`) in `skills/`.
- docs: Documented AI Agent Skills & Multi-Model Context Routing in `README.md` and `ARCHITECTURE.md`, and synchronized ArgoCD manifests and portal version references to `v0.2.5`.

## [0.2.4] - 2026-09-24

Interactive documentation portal for GitHub Pages, unified CI Quality Gate with intelligent path filtering, standardized issue and PR templates, and expanded contributor workflows.

### Added
- docs: Interactive documentation portal for GitHub Pages (`docs/index.html`) with interactive golden signal metrics visualizer, SLO budget calculators, and stack component architecture guides.
- ci: Unified CI Quality Gate workflow with intelligent path filtering (`dorny/paths-filter`) to optimize build times across Terraform, Kubernetes, and documentation changes.
- community: Standardized GitHub issue templates (bug report, feature request) and pull request templates (`.github/PULL_REQUEST_TEMPLATE.md`).

### Changed
- CONTRIBUTING.md: Expanded contributor guidelines with local verification workflows and truth gate compliance standards.

## [0.2.3] - 2026-09-19

TFLint rule resolution across Terraform modules, CI-gated automated release pipeline, and Abeta ecosystem documentation rebranding.

### Fixed
- terraform: Resolved TFLint module-level provider and required version rule violations (`terraform_required_version`, `terraform_required_providers`) across `modules/grafana_provisioning`, `modules/kubernetes_stack`, and `modules/storage`.
- terraform: Modernized `.tflint.hcl` to use `call_module_type = "local"` instead of deprecated `module = true` while preserving the full `recommended` ruleset.
- terraform: Removed duplicate inline `terraform` provider configuration in `modules/grafana_provisioning/main.tf` in favor of dedicated `versions.tf`.

### Added
- ci: Redesigned `.github/workflows/release.yml` with a pre-requisite `gate-ci-and-verify` job verifying commit check-runs and running the complete validation suite before publishing releases.
- ci: Expanded `.github/workflows/ci.yml` trigger configurations to execute on `tags: ["v*"]`, `fix/**`, `feat/**`, and `workflow_dispatch`.
- tooling: Added `scripts/check_tag_readiness.sh` for pre-release validation and added `make lint-terraform` and `make check-release-readiness` targets to `Makefile`.

### Documentation
- branding: Synchronized all documentation, README badges, licenses, security advisories, codes of conduct, alert runbook URLs, and ArgoCD GitOps manifests with `Abeta` and `abeta-dev`.

## [0.2.2] - 2026-09-17

Path cardinality guardrails, cluster observability documentation, canonical SLI division-by-zero resilience, and CI/CD security hardening.

### Added
- architecture: Documented route path normalization guidelines in `docs/CLUSTERED_OBSERVABILITY.md` and comments in `deploy/slo/canonical_sli.promql` to prevent high-cardinality time-series explosions in Prometheus TSDB and Mimir ingester rings.

### Fixed
- slo: Resolved division-by-zero edge condition in canonical SLI query with SRE vector fallback guard (`(sum(...) > 0) or vector(0)`).

### Security
- ci: Pinned GitHub Actions workflows to immutable commit SHAs and enforced `permissions: read-all` across automation pipelines.

## [0.2.1] - 2026-09-17

Clustered observability architecture, Mimir remote-write overlays, and compose modernization.

### Added
- architecture: Published clustered observability architecture guide (`docs/CLUSTERED_OBSERVABILITY.md`) detailing high-availability Grafana Mimir deployment, multi-tenant metric aggregation, and remote-write buffer tuning.
- docker-compose: Added `deploy/docker-compose/mimir-remote-write.yaml` overlay configuring Prometheus remote-write streaming to enterprise Mimir endpoints.

### Changed
- docker-compose: Purged deprecated `version: "3.8"` attributes across all docker compose stacks to comply with Compose V2 specification.

## [0.2.0] - 2026-09-15

Clean-slate architecture: No backward compatibility preserved. Legacy un-versioned metrics, deprecated dashboard schemas, and unwired cloud provider manifests have been purged without backwards-compatibility shims, as no external developers are actively consuming pre-release revisions.

### Changed
- demo-app: Deduplicated worker pool queue metrics, standardizing on `app_workerpool_queue_depth` and `app_workerpool_queue_capacity` with consistent `app_workerpool_*` metric prefixing across demo-app, Prometheus alert rules, Grafana dashboards, and runbooks.
- kubernetes: Relocated unwired cloud-specific overlays (`values-eks.yaml`, `values-gke.yaml`) from `deploy/kubernetes/helm/kube-prometheus-stack/` to `deploy/kubernetes/examples/overlays/` with explicit `TEMPLATE ONLY - NOT WIRED IN BASE` headers detailing cloud prerequisites (EBS CSI/PD StorageClasses, AWS IRSA / GCP Workload Identity, and Thanos secrets).
- otel-collector: Clarified OpenTelemetry sampling strategy overlay contracts in `sampling-strategies.yaml` and `docs/SAMPLING_STRATEGIES.md`, introducing modular Helm overlays (`values-sampling-probabilistic.yaml`, `values-sampling-tail.yaml`) with a dual-pipeline pattern protecting 100% Golden Signals metrics while reducing Tempo trace storage costs.

### Added
- ci: Promoted yamllint rules `line-length`, `truthy`, and `comments-indentation` to error level and fixed all violations.
- ci: Enhanced manifest validation by piping rendered Helm templates through `kubeconform -strict -ignore-missing-schemas` and covering `k8s-node-alerts.yaml` in manifest verification.
- deps: Pinned all GitHub Actions (`actions/checkout@v4.1.7`, `hashicorp/setup-terraform@v3.1.2`, `terraform-linters/setup-tflint@v4.1.1`, `azure/setup-helm@v4.2.0`), TFLint version (`v0.51.1`), and demo-app Dockerfile base images (`golang:1.24.4-alpine`, `alpine:3.19.1`) to explicit minor/patch versions.
- secrets: Added `deploy/kubernetes/secrets/thanos-objstore-secret.yaml.example` template for S3 and GCS Thanos object storage credentials.
- docs: Added `deploy/kubernetes/examples/overlays/README.md` documenting cloud overlay prerequisites, IAM identity mappings, and Helm deployment steps.

## [0.1.0] - 2026-09-09

Initial public release.

### Added
- docker-compose: Local observability sandbox running Prometheus, Grafana, Tempo, Loki, and OpenTelemetry Collector.
- demo-app: Go HTTP service emitting 4 Golden Signals, trace contexts, dropped task counters, and circuit breaker states.
- traffic-generator: POSIX sh traffic script exercising HTTP endpoints and error distributions.
- kubernetes: Helm value overlays for kube-prometheus-stack, Loki, Tempo, and OpenTelemetry Collector.
- argocd: Declarative App-of-Apps GitOps manifests with sync-wave secrets provisioning.
- terraform: Modular AWS and Kubernetes infrastructure definitions for S3 storage, Helm releases, and Grafana provisioning.
- alerts: Prometheus multi-window multi-burn-rate SLO alerting rules with label preservation.
- dashboards: Pre-provisioned Grafana dashboards for RED metrics and log inspection.

### Known limitations
- Local Docker Compose sandbox uses single-binary storage for Tempo and Loki rather than distributed object storage.
- Alertmanager Slack and PagerDuty routes require operator-provided webhook URLs via Kubernetes Secret or environment variables.
- Pre-commit terraform validation requires local terraform CLI and AWS provider credentials.
