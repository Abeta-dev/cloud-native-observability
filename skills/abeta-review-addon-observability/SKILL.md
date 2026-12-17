---
name: abeta-review-addon-observability
description: Observability, PromQL, OTel Collector & IaC ruthless PR review addon skill for Abeta-dev/cloud-native-observability. Enforces PromQL division/scope/cardinality guards, Promtool firing & non-firing boundary coverage, Runbook parity, OTel PII redaction, and demo-app 100% stdlib coverage.
---

# Observability / PromQL Ruthless Review Addon (`abeta-review-addon-observability`)

Pair this addon with `skills/abeta-ruthless-pr-review/SKILL.md` for every PR in `Abeta-dev/cloud-native-observability`.

## Observability Ruthless Checklist

1. **PromQL Correctness, Scope & Cardinality Discipline**
   - Guard every division with `clamp_min(denominator, 1)` or `clamp_min(..., 1e-9)` so zero-capacity/idle pools never produce `NaN`/`Inf` or drop series.
   - Scope specialized alerts accurately (e.g., serverless DB pool alerts MUST include `and pgxpool_max_conns <= 10` so traditional 50–100 connection pools do not false-page).
   - Preserve actionable incident-response labels (`job`/`service`, `flag_key`, `session_id` for bounded active admin sessions) in `by (...)` aggregations AND surface them in `summary`/`description` annotations while rejecting unbounded user-ID/URL cardinality.
   - Gate noisy rate alerts with both absolute volume AND ratio thresholds (`and`) plus explicit `for:` windows.
2. **Promtool Boundary Test Completeness**
   - Every alert rule MUST have unit tests in `*-test.yaml` covering BOTH:
     - Firing cases (before `for:` = empty, after `for:` = exact labels & annotations), AND
     - Non-firing boundary cases (low traffic, healthy ratio, out-of-scope large pool `max_conns > 10`, zero denominator).
3. **Runbook, Compose, Kubernetes & Single-Node Parity**
   - Every `runbook_url` anchor MUST exist in `docs/RUNBOOKS.md` with matching PromQL condition, triage steps, and mitigation.
   - New rule files MUST be mounted and loaded in BOTH standard Docker Compose (`deploy/docker-compose/docker-compose.yml` + `prometheus/prometheus.yml`) AND single-node VPS profiles (`docker-compose.single-node.yml` + `single-node/prometheus.yml`).
   - Keep `deploy/kubernetes/alerts/` CRDs synced and Kubeconform-validated via `./scripts/test_alerts.sh`.
4. **OTel Edge Security & Zero-Dep Demo Footprint**
   - Verify OTel Collector RE2 PII redaction preserves privacy without breaking trace/log correlation; keep `demo-app` 100% Go standard library with `100.0%` statement coverage.
5. **Mandatory Verification Pointers**
   - `./scripts/test_alerts.sh`, `yamllint`, `./scripts/check_version.sh`, `./scripts/check_docs_guardrails.sh`, `./scripts/check_secrets.sh`, `./scripts/module_agent_review.sh`.
