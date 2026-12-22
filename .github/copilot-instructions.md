# GitHub Copilot Instructions — `cloud-native-observability`

Repository: `github.com/abeta-dev/cloud-native-observability` (`v0.7.2`, Go `1.26.0`, OpenTelemetry + LGTM Stack, OTel Collector edge PII redaction, Single-Node Host-Loopback VPS profile, 9 Grafana dashboards, Google SRE Multi-Window Burn-Rate, Volume-Gated SLO & Compliance/Serverless DB Pool alerts, ArgoCD GitOps, Terraform IaC).

## 1. Mandatory 6-Step Grounding Order

Before generating, modifying, or reviewing code, alerts, dashboards, Helm values, Terraform modules, or docs, follow this exact analysis order:

1. **`AGENTS.md`** — Identify the matching domain skill, Module Code-Owner Agent, telemetry/SLO invariants, and verification gates.
2. **Architecture Docs** — Read `ARCHITECTURE.md`, `docs/SLO_DESIGN.md`, and `docs/adr/` for LGTM + OTel Collector topology and cardinality guardrails.
3. **Flow Docs** — Read `docs/FLOWS.md` for OTel ingestion (`memory_limiter` -> `transform/pii_redaction` -> `spanmetrics` -> `batch` -> LGTM), single-node host-loopback VPS topology, Canonical SLI -> burn-rate alerting, ArgoCD GitOps, and 3-layer Terraform flows.
4. **Domain Subskills** — Load the narrowest matching `skills/<domain>/SKILL.md` (`cloud-native-observability`, `cno-otel-lgtm-stack`, `cno-sre-slo-alerting`, `cno-gitops-terraform`).
5. **CodeGraph & LLM Index** — Consult `docs/CODEGRAPH.md` (Go AST `file:line` coordinates, dashboard metric catalog, alert/IaC indices) and `llms.txt`.
6. **Targeted Source Reads** — Open raw `.go`, `.yaml`, `.yml`, `.promql`, `.json`, or `.tf` files only to verify exact fields, coordinates, and tests before editing.

## 2. Core Engineering & Observability Invariants

- **Go `1.26.0` Reference Service (`deploy/docker-compose/demo-app`)**:
  - Maintain 100% pure Go standard library isolation (`0` external third-party dependencies; verified by `./scripts/check_leaf_imports.sh`).
  - Pass `go test -race -cover ./...` with **`100.0%` statement coverage**, `gofmt`, and `go vet ./...`.
  - Use strict `N + 2` minor-release deprecation comments when deprecating exported symbols:
    `// Deprecated: Since vX.Y.Z (remove in >= vA.B.C). Use <Replacement> instead.` (`./scripts/check_deprecation.sh`).
- **OpenTelemetry, LGTM, Single-Node VPS, RUM & Outbox/CDC Hygiene**:
  - Keep `memory_limiter` **first**, `transform/pii_redaction` edge PII & credential scrubbing before Tempo/Loki export, and `batch` **last** in every OpenTelemetry Collector pipeline (`traces`, `metrics`, `logs`) across standard Docker Compose, Single-Node VPS (`deploy/docker-compose/single-node/otel-collector-config.yml`), and Kubernetes Helm (`deploy/kubernetes/helm/otel-collector/values.yaml` & `sampling-strategies.yaml`), and export spanmetrics on `:8889` (`traces_spanmetrics_calls_total`, `traces_spanmetrics_duration_milliseconds_bucket`).
  - Keep Loki on TSDB schema `v13` with `allow_structured_metadata: true`; store `trace_id`, `span_id`, and `request_id` in structured metadata, never as indexed stream labels.
  - Keep the Single-Node Host-Loopback VPS profile (`deploy/docker-compose/docker-compose.single-node.yml`, `deploy/docker-compose/single-node/`, `docs/SINGLE_NODE_VPS_GUIDE.md`, `docs/adr/0004-single-node-host-loopback-lgtm.md`) strictly bound to `127.0.0.1` (`network_mode: host`), capped at `2,112 MiB` (~2.06 GiB), with Grafana Auth-Proxy SSO (`GF_AUTH_PROXY_ENABLED=true`, stripping client `X-WEBAUTH-*` headers, zero static passwords).
  - Keep Frontend RUM (`rum_*`, `alerts-rum.yml`, `frontend-rum-errors.json`, `docs/FRONTEND_RUM_TELEMETRY.md`) and Transactional Outbox/CDC (`outbox_*`, `cdc_replication_lag_seconds`, `alerts-outbox-cdc.yml`, `outbox-cdc-health.json`, `docs/OUTBOX_CDC_OBSERVABILITY.md`) metrics, PII scrubbing, alerts, and Promtool tests synchronized.
- **Prometheus Alerts, Canonical SLI & Alertmanager Parity**:
  - Preserve Canonical Availability SLI PromQL AST equivalence (`status=~"5.."` over total `http_requests_total`) across `deploy/slo/canonical_sli.promql`, `deploy/docker-compose/prometheus/alerts.yml`, `deploy/kubernetes/alerts/slo-alerts.yaml`, and `deploy/terraform/modules/grafana_provisioning/alerts.tf`.
  - Keep `deploy/kubernetes/alerts/alertmanager.yaml` and `alertmanager.config` in `deploy/kubernetes/helm/kube-prometheus-stack/values-base.yaml` semantically identical.
  - Wire every `deploy/docker-compose/prometheus/alerts*.yml` file (`alerts.yml`, `alerts-rum.yml`, `alerts-outbox-cdc.yml`, `alerts-infra-runtime.yml`, `alerts-compliance-security.yml`) into both `deploy/docker-compose/prometheus/prometheus.yml` and `deploy/docker-compose/single-node/prometheus.yml` with matching read-only volume mounts in `docker-compose.yml` and `docker-compose.single-node.yml` (enforced by `./scripts/check_docs_guardrails.sh`), pair each with an `alerts*-test.yaml` Promtool test wired into `./scripts/test_alerts.sh`, preserve denominator `> 0` and minimum volume gates on HTTP resilience, compliance/security & low-traffic SLO alerts, and document every firing alert in `docs/RUNBOOKS.md`.
- **Helm, ArgoCD, Terraform & Grafana Conventions**:
  - Keep ArgoCD `targetRevision` and raw `valueFiles` URLs in `deploy/kubernetes/argocd/` locked to the canonical release version (`v0.7.2`).
  - Keep Helm overlays (`deploy/kubernetes/helm/`), `NetworkPolicy` manifests, and Terraform modules (`deploy/terraform/modules/{storage,kubernetes_stack,grafana_provisioning}`) valid under `kubeconform`, `terraform fmt -check -recursive`, `terraform validate`, and `tflint --recursive`, with zero plaintext secrets.
  - Index all 9 Grafana dashboards under `deploy/docker-compose/grafana/dashboards/*.json` in `docs/CODEGRAPH.md` and use only exported metrics verified by `./scripts/check_version.sh`.
- **Docs, `llms.txt`, `/impeccable` & Security Hygiene**:
  - Keep `llms.txt` and `docs/llms.txt` **byte-for-byte identical**, keep `SECURITY.md` aligned to the active minor series (`0.7.x`), and keep companion ecosystem pins synchronized (`go-libs v0.10.0`, `go-fintech-india v0.9.0`, `go-app-kit v0.10.0`).
  - Never commit secrets, keys, `.env` files, non-local credentialed DSNs, or hardcoded local/home-directory filesystem paths (enforced by `./scripts/check_docs_guardrails.sh`).
  - Verify `docs/index.html` passes `impeccable detect --json docs/index.html` with `[]` (zero anti-patterns), retains `<main>` and semantic CSS `--` custom properties, and uses canonical lowercase `abeta-dev` links.
  - Keep `.github/workflows/*.yml` SHA-pinned on every `uses:`, set `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24: true`, use least-privilege `permissions:`, and never interpolate `${{ github.event.* }}` or `${{ github.head_ref }}` inside `run:`.

## 3. Scoped Instructions & Custom Agents

- **Path-Scoped Instructions (`.github/instructions/`)**:
  - `go.instructions.md` — Go `1.26.0` stdlib, race/coverage, deprecation, and OTLP telemetry rules.
  - `observability.instructions.md` — OTel Collector, Loki `v13`, Prometheus/SLO AST, Alertmanager, Grafana, Helm/ArgoCD, and Terraform rules.
  - `docs.instructions.md` — Grounding order, `llms.txt` parity, version lock-step, truthfulness, and `/impeccable` portal rules.
  - `workflows.instructions.md` — Supply-chain SHA pinning, Node 24, fork-safety, and script-injection hardening.
- **Custom GitHub Agents (`.github/agents/`)**:
  - `pr-reviewer` — Read-only PR reviewer enforcing repository truth gates and architecture invariants.
  - `security-auditor` — Read-only security auditor for secrets, GitHub Actions supply-chain, RBAC, and container hardening.
  - `docs-sync` — Synchronizes canonical docs, `llms.txt` ↔ `docs/llms.txt`, `docs/CODEGRAPH.md`, `SECURITY.md`, skills, and `docs/index.html`.
  - `observability-engineer` — Implements and validates OTel/LGTM pipelines, SLO alerts, Promtool tests, `demo-app`, Helm, and Terraform.

## 4. Required Verification Commands

```bash
./scripts/check_secrets.sh
./scripts/check_leaf_imports.sh
./scripts/check_deprecation.sh
./scripts/check_docs_guardrails.sh
./scripts/check_version.sh
./scripts/test_alerts.sh
(cd deploy/docker-compose/demo-app && go test -race -cover ./...)
./scripts/module_agent_review.sh --base origin/main --head HEAD
impeccable detect --json docs/index.html
```
