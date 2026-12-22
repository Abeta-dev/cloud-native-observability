# AGENTS.md — `cloud-native-observability` (`github.com/abeta-dev/cloud-native-observability`)

Production-grade OpenTelemetry + LGTM (`Loki` + `Grafana` + `Tempo` + `Prometheus`) observability blueprint (`v0.7.2`, `Go 1.26.0`) with Google SRE multi-window burn-rate alerting, compliance/security & serverless DB pool alerting, OTel Collector edge PII redaction (`transform/pii_redaction`), single-node host-loopback VPS LGTM profile, Kubernetes ArgoCD GitOps overlays, and Terraform Observability-as-Code.

## Mandatory Grounding Before Generation (Fixed Analysis Order)

Before generating, modifying, or reviewing any code, alert rule, dashboard, Helm chart, or Terraform module in this repository, **follow this exact 6-step analysis order**:

1. **`AGENTS.md`** *(this file)* — Identify the matching domain subskill, Module Code-Owner Agent, telemetry/SLO invariants, and verification gates.
2. **Architecture Docs** — Read [`ARCHITECTURE.md`](ARCHITECTURE.md), [`docs/SLO_DESIGN.md`](docs/SLO_DESIGN.md), and [`docs/adr/`](docs/adr/) to understand LGTM + OTel Collector topology and cardinality guardrails.
3. **Flow Docs** — Read [`docs/FLOWS.md`](docs/FLOWS.md) to trace OTel ingestion (`memory_limiter` -> `spanmetrics` -> LGTM), Canonical SLI -> multi-window burn-rate alerting, ArgoCD GitOps delivery, and 3-layer Terraform provisioning.
4. **Pattern Docs (Domain Subskills)** — Load the narrowest matching `skills/<domain>/SKILL.md` from the Skill Routing Table below (single source of truth for PromQL, collector, Helm, and Terraform patterns).
5. **CodeGraph & Artifact Symbol Index** — Consult [`docs/CODEGRAPH.md`](docs/CODEGRAPH.md) (cross-artifact dependency map, `demo-app` Go AST `file:line` coordinates, dashboard metric catalog, ArgoCD/Terraform index) and [`llms.txt`](llms.txt) — plus local `graphify-out/GRAPH_REPORT.md` when available.
6. **Source Reads Only for Verification** — Open raw `.go`, `.yaml`, `.promql`, `.json`, or `.tf` files **only** to verify exact fields, line coordinates, and tests for the specific targets identified in Steps 1–5 before editing.

## Skill Routing Table

Load the smallest subskill that matches your task:

| Skill | Path | When to Load |
| :--- | :--- | :--- |
| **`cloud-native-observability` (Umbrella)** | [`skills/cloud-native-observability/SKILL.md`](skills/cloud-native-observability/SKILL.md) | Architecture overview, repository layout, and truth-gate verification (`./scripts/check_secrets.sh`, `./scripts/check_version.sh`, `./scripts/test_alerts.sh`, `100.0%` `demo-app` statement coverage). |
| **`cno-otel-lgtm-stack`** | [`skills/cno-otel-lgtm-stack/SKILL.md`](skills/cno-otel-lgtm-stack/SKILL.md) | OpenTelemetry Collector pipeline (`:4317`/`:4318`) with `spanmetrics` (`traces_spanmetrics_calls_total`, `traces_spanmetrics_duration_milliseconds_bucket` on `:8889`), Prometheus scraping, Loki TSDB `v13` structured metadata, Tempo traces, and Grafana dashboards. |
| **`cno-sre-slo-alerting`** | [`skills/cno-sre-slo-alerting/SKILL.md`](skills/cno-sre-slo-alerting/SKILL.md) | Google SRE multi-window multi-burn-rate alerts (`14.4x`, `6.0x`, `1.0x`), recording rules (`job:http_requests:error_rate_*`), Alertmanager parity, and PromQL AST equivalence gates. |
| **`cno-gitops-terraform`** | [`skills/cno-gitops-terraform/SKILL.md`](skills/cno-gitops-terraform/SKILL.md) | Kubernetes Helm value profiles (`deploy/kubernetes/helm/`) and cloud overlays (`values-eks.yaml`, `values-gke.yaml`), ArgoCD App-of-Apps manifests (`deploy/kubernetes/argocd/`), and Terraform (`deploy/terraform/`) provisioning. |

## Module Code-Owner Agents & Automated PR Review

Every path in `cloud-native-observability` (`v0.7.2`) is mapped via [`.github/CODEOWNERS`](.github/CODEOWNERS) and [`.github/module-agents.json`](.github/module-agents.json) to one of 4 domain-specialized Module Code-Owner Agents (`@umesh0492`), audited automatically on every Pull Request by `./scripts/module_agent_review.sh` and [`.github/workflows/module-agent-review.yml`](.github/workflows/module-agent-review.yml):

| Module Code-Owner Agent | Companion Skill | Owned Paths | Enforced PR Verification Gates |
| :--- | :--- | :--- | :--- |
| **`@cno-otel-lgtm-stack-agent`** | [`skills/cno-otel-lgtm-stack/SKILL.md`](skills/cno-otel-lgtm-stack/SKILL.md) | `/compose.yaml`, `/deploy/docker-compose/`, `/docs/SAMPLING_STRATEGIES.md`, `/docs/INTEGRATION_GUIDE.md`, `/docs/CLUSTERED_OBSERVABILITY.md`, `/docs/FRONTEND_RUM_TELEMETRY.md`, `/docs/OUTBOX_CDC_OBSERVABILITY.md`, `/docs/SINGLE_NODE_VPS_GUIDE.md` | `demo-app` unit & race tests (`100.0%` coverage), OTel Collector `memory_limiter` + `transform/pii_redaction` + `spanmetrics` (`:8889`), Prometheus `rule_files` mount parity, Loki TSDB `v13` structured metadata, Grafana dashboard metric catalog validation |
| **`@cno-sre-slo-alerting-agent`** | [`skills/cno-sre-slo-alerting/SKILL.md`](skills/cno-sre-slo-alerting/SKILL.md) | `/deploy/slo/`, `/deploy/kubernetes/alerts/`, `/docs/SLO_DESIGN.md`, `/docs/RUNBOOKS.md`, `/scripts/test_alerts.sh` | Canonical Availability SLI PromQL AST equivalence, Google SRE multi-window burn-rate alerts (`14.4x`, `6.0x`, `1.0x`), Alertmanager standalone/Helm parity, runbook synchronization |
| **`@cno-gitops-terraform-agent`** | [`skills/cno-gitops-terraform/SKILL.md`](skills/cno-gitops-terraform/SKILL.md) | `/deploy/kubernetes/argocd/`, `/deploy/kubernetes/helm/`, `/deploy/kubernetes/examples/`, `/deploy/kubernetes/overlays/`, `/deploy/kubernetes/secrets/`, `/deploy/kubernetes/network-policies/`, `/deploy/terraform/`, `/docs/TERRAFORM_GUIDE.md` | ArgoCD `v0.7.2` revision parity, Helm values & cloud overlays (`values-eks.yaml`, `values-gke.yaml`), Terraform module & Canonical SLI AST equivalence |
| **`@cno-platform-governance-agent`** | [`skills/cloud-native-observability/SKILL.md`](skills/cloud-native-observability/SKILL.md) | `/.github/`, `/scripts/`, `/docs/index.html`, `/docs/llms.txt`, `/docs/FLOWS.md`, `/docs/CODEGRAPH.md`, `/docs/VERSIONING.md`, `/docs/adr/`, `/skills/`, `/AGENTS.md`, `/ARCHITECTURE.md`, `/README.md`, `/CHANGELOG.md`, `/llms.txt`, `/Makefile`, `/.yamllint` | `./scripts/check_secrets.sh`, `./scripts/check_leaf_imports.sh`, `./scripts/check_deprecation.sh`, `./scripts/check_version.sh`, SHA-pinned GitHub Actions (`FORCE_JAVASCRIPT_ACTIONS_TO_NODE24: true`), Bash 3.2 syntax, and `yamllint` verification |

Run the local Module Code-Owner Agent review before pushing:

```bash
./scripts/module_agent_review.sh --base origin/main --head HEAD
```

## GitHub Copilot Agents & Fork-Safe Automation

- **Repository & Scoped Copilot Instructions**: [`.github/copilot-instructions.md`](.github/copilot-instructions.md) encodes the 6-step grounding order and repository truth gates; path-scoped rules live under `.github/instructions/` (`go.instructions.md`, `observability.instructions.md`, `docs.instructions.md`, `workflows.instructions.md`).
- **Custom GitHub Agents (`.github/agents/`)**: Invocable custom agents tailored for this repository:
  - [`pr-reviewer.agent.md`](.github/agents/pr-reviewer.agent.md) — Read-only PR reviewer enforcing Go, OTel/LGTM, Canonical SLI AST, Helm/Terraform, and docs parity.
  - [`security-auditor.agent.md`](.github/agents/security-auditor.agent.md) — Read-only security auditor for secrets, SHA-pinned Actions, fork safety, OTel edge PII redaction, loopback/Auth-Proxy isolation, RBAC, and container hardening.
  - [`docs-sync.agent.md`](.github/agents/docs-sync.agent.md) — Keeps docs, `llms.txt` ↔ `docs/llms.txt`, `docs/CODEGRAPH.md`, `SECURITY.md`, skills, and `docs/index.html` (`/impeccable`) synchronized.
  - [`observability-engineer.agent.md`](.github/agents/observability-engineer.agent.md) — Implements and validates OTel Collector (`transform/pii_redaction`), Single-Node VPS profile, Loki `v13`, 9 Grafana dashboards, SLO & infra alerts, Promtool tests, `demo-app`, Helm, and Terraform IaC.
- **Copilot Environment Setup**: [`.github/workflows/copilot-setup-steps.yml`](.github/workflows/copilot-setup-steps.yml) pre-installs Go `1.26.0`, Helm, Terraform, Python YAML linters, and SHA-256-verified `impeccable`.
- **Fork-Safe Maintainer `/ai-review`**: Maintainers (`admin`/`write`) can comment `/ai-review` (or run `workflow_dispatch`) to trigger [`.github/workflows/ai-pr-review.yml`](.github/workflows/ai-pr-review.yml), which checks out trusted `main` only, fetches PR diffs read-only (capped at 24 KiB), wraps untrusted PR data against prompt injection, and posts an advisory sticky comment without approving or merging PRs.
- **Deterministic Issue Triage**: [`.github/workflows/issue-triage.yml`](.github/workflows/issue-triage.yml) applies matching existing labels and posts grounding links with zero third-party actions and zero user secrets.

## Mandatory Verification Gates

Before committing or opening a PR in this repository, always run:

```bash
./scripts/check_secrets.sh
./scripts/check_leaf_imports.sh
./scripts/check_deprecation.sh
./scripts/check_version.sh
./scripts/check_docs_guardrails.sh
./scripts/test_alerts.sh
(cd deploy/docker-compose/demo-app && go test -race -cover ./...)
```

- **PR Docs, `llms.txt`, CodeGraph & Path-Agnostic Guardrails (`./scripts/check_docs_guardrails.sh`)**: Automatically invoked by `check_version.sh` on every PR to enforce byte-for-byte `llms.txt` ↔ `docs/llms.txt` parity, `vX.Y.Z` lock-step across all canonical docs/Makefile/skills/portal, Prometheus alert ↔ Promtool test ↔ `prometheus.yml` ↔ `docker-compose.yml` volume mount wiring, Grafana dashboard ↔ `docs/CODEGRAPH.md` parity, and zero hardcoded local or home-directory paths across all tracked files.
- **Secret & Credential Scanning Gate (`./scripts/check_secrets.sh`)**: Enforces zero tracked key/`.env` files, PEM private key headers, cloud/API tokens, embedded DSN credentials, and verified git history secrets via TruffleHog.
- **Zero-Dependency Standard-Library Isolation Gate (`./scripts/check_leaf_imports.sh`)**: Enforces that `deploy/docker-compose/demo-app` remains 100% pure Go standard library (`0` external third-party dependencies).
- **Strict `N + 2` Deprecation Window Gate (`./scripts/check_deprecation.sh`)**: Enforces `// Deprecated: Since vX.Y.Z (remove in >= vA.B.C). Use <Replacement> instead.` with at least a 2-minor-release (`N + 2`) deprecation window.
- **Demo App Coverage Gate**: `deploy/docker-compose/demo-app` unit tests must pass `go test -race -cover ./...` with `100.0%` statement coverage.
- **Alertmanager Parity Gate**: `deploy/kubernetes/alerts/alertmanager.yaml` and the `alertmanager.config` section in `deploy/kubernetes/helm/kube-prometheus-stack/values-base.yaml` must remain semantically identical.
- **Canonical Availability SLI Gate**: Canonical SLI (`deploy/slo/canonical_sli.promql`), Docker Compose Golden Signals (`deploy/docker-compose/prometheus/alerts.yml`), Kubernetes recording rules (`deploy/kubernetes/alerts/slo-alerts.yaml`), and Terraform SLO modules (`deploy/terraform/modules/grafana_provisioning/alerts.tf`) must use the exact same PromQL AST for HTTP error ratio (`status=~"5.."` over total `http_requests_total`).
- **OTel Spanmetrics Gate**: Always use `traces_spanmetrics_calls_total` and `traces_spanmetrics_duration_milliseconds_bucket` generated by the OpenTelemetry Collector `spanmetrics` connector and exposed on port `:8889`.
- **Mandatory End-to-End PR Protocol (Every PR)**: For every PR, run full code/security/lint review (`golangci-lint`, `-race`, `100.0%` coverage), `/impeccable` (`impeccable detect --json docs/index.html` = `[]`), synchronize all relative `.md` docs, `SECURITY.md`, `llms.txt` ↔ `docs/llms.txt`, `docs/CODEGRAPH.md`, `docs/index.html`, and `skills/*/SKILL.md`, apply SemVer bump when shipping features/fixes/dependency updates, verify Release/Pages/proxy after merge, sync companion docs & GitHub About metadata, and rebuild local path-agnostic `graphify-out/` knowledge graphs.
