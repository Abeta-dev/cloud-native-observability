# Site Reliability Engineering (SRE) SLO & Error Budget Framework

This document outlines the architectural mathematical framework used to define Service Level Indicators (SLIs), Service Level Objectives (SLOs), and Error Budget Burn Rate alerting across our microservices platform.

---

## 1. Fundamentals

- **SLI (Service Level Indicator)**: A quantifiable metric of service performance observed in real time (e.g., proportion of successful HTTP requests).
- **SLO (Service Level Objective)**: The target reliability reliability agreed upon by engineering and product (e.g., 99.9% successful requests over a rolling 30-day window).
- **SLA (Service Level Agreement)**: The contractual commitment with customers with financial penalties if breached.
- **Error Budget**: The allowable unreliability:
  $$\text{Error Budget} = 1 - \text{SLO}$$
  For a **99.9% SLO**, the monthly error budget is **0.1% (0.001)**. Over 30 days (43,200 minutes), this equals **43.2 minutes** of allowable downtime.

---

## 2. Why Simple Threshold Alerting Fails

| Anti-Pattern | Symptom | Impact |
|---|---|---|
| Alerting on raw error count (`errors > 10`) | Alerts fire on low-traffic hours with few errors | Alert fatigue |
| Alerting on single 5-minute rate | Temporary spikes page engineers even if system self-heals | Flapping & wake-up pages |
| Alerting on 30-day rolling rate | Slow reaction time (takes days to detect an outage) | SLA breach |

---

## 3. The Google SRE Multiwindow Multi-Burn-Rate Strategy

To achieve **high precision** (no false positives) and **high recall** (no missed outages) while reacting in time to prevent SLA breaches, we adopt Google's **Multiwindow Multi-Burn-Rate** alerting standard (Google SRE Book, Chapter 5).

### Burn Rate Definition

A **Burn Rate of 1.0** consumes exactly 100% of the monthly error budget over 30 days.
- **Burn Rate 14.4**: Consumes **100% of budget in 50 hours**, or **2% of budget in 1 hour**.
- **Burn Rate 6.0**: Consumes **100% of budget in 120 hours**, or **5% of budget in 6 hours**.
- **Burn Rate 1.0**: Consumes **100% of budget in 720 hours (30 days)**.

### The Multiwindow Matrix

To avoid false alarms from short temporary bursts, two sliding windows must simultaneously breach the threshold:

| Alert Name | Alert Tier | Short Window | Long Window | Burn Rate | % Budget Consumed | Notification Channel |
|---|---|:---:|:---:|:---:|:---:|:---:|
| `ServiceErrorBudgetBurnRateHigh1h` | **Critical Pager** | 5 minutes | 1 hour | **14.4x** | 2% in 1 hour | PagerDuty (Immediate Page) |
| `ServiceErrorBudgetBurnRateHigh6h` | **Critical Pager** | 30 minutes | 6 hours | **6.0x** | 5% in 6 hours | PagerDuty (Immediate Page) |
| `ServiceErrorBudgetBurnRateSlow3d` | **Warning Ticket** | 6 hours | 3 days | **1.0x** | 10% in 3 days | Slack / Jira Ticket |

---

## 4. PromQL Implementation

```promql
# Precomputed Recording Rule:
# record: job:http_requests:error_rate_1h
# expr: (sum(rate(http_requests_total{status=~"5.."}[1h])) by (service, namespace) or (0 * sum(rate(http_requests_total{status!=""}[1h])) by (service, namespace))) / (sum(rate(http_requests_total{status!=""}[1h])) by (service, namespace) > 0)

# Window 1: 14.4x burn rate over 1h AND 5m
(
  job:http_requests:error_rate_1h > (1 - 0.999) * 14.4
)
and
(
  job:http_requests:error_rate_5m > (1 - 0.999) * 14.4
)
```

The dual `and` clause guarantees that:
1. The 1-hour window confirms significant budget consumption.
2. The 5-minute window confirms that the incident is **still actively happening right now** (preventing pages for incidents that already resolved).

---

## 5. Canonical Availability SLI & 4xx vs. 5xx Harmonization

To guarantee complete consistency and prevent alert thrashing, our platform enforces **one canonical definition** for the Service Availability SLI across all three observability layers:

### Canonical Mathematical Definition

$$\text{SLI}_{\text{availability}} = 1 - \frac{\sum \text{rate}(http\_requests\_total\{status=\sim"5.."\}[\text{window}])}{\sum \text{rate}(http\_requests\_total[\text{window}])}$$

The corresponding Error Rate SLI evaluates:

$$\text{Error Rate} = \frac{\sum \text{rate}(http\_requests\_total\{status=\sim"5.."\}[\text{window}])}{\sum \text{rate}(http\_requests\_total[\text{window}])}$$

### Explicit Exclusion of 4xx Client Errors

4xx HTTP status codes (`400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `422 Unprocessable Entity`, etc.) represent **client-side faults**, such as malformed requests, invalid credentials, or endpoint probing by security scanners. Including 4xx errors in the service availability error budget introduces severe operational failures:
1. **False-Positive Paging**: Malicious vulnerability scanners or client-side typos immediately trigger critical on-call pages even though the service backend is 100% healthy.
2. **Artificial Budget Exhaustion**: High-volume public APIs would rapidly exhaust their monthly error budgets due to bad third-party client integrations.

Therefore, the Availability SLI strictly restricts the numerator to **HTTP 5xx server errors** (`status=~"5.."`), measuring genuine platform unreliability (`500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`). Abnormal HTTP `401`/`403` authorization-denied spikes (credential stuffing, RBAC probing, or JWT key drift) are instead monitored on a dedicated, volume-gated security alert track (`HighAuthDeniedBurst` in `deploy/docker-compose/prometheus/alerts-compliance-security.yml`) without consuming the platform availability error budget.

### Cross-Layer Harmonization Matrix

| Layer | Configuration Path | Rule / Panel Name | Metric Expression | Window |
|---|---|---|---|:---:|
| **Layer 1: Local Sandbox** | `deploy/docker-compose/prometheus/alerts.yml` | `HighErrorRate` | `(sum(rate(http_requests_total{status=~"5.."}[5m])) by (service, instance) / (sum(rate(http_requests_total{status!=""}[5m])) by (service, instance) > 0)) > 0.01 and sum(increase(http_requests_total{status!=""}[5m])) by (service, instance) >= 30` | 5m |
| **Layer 2: Production GitOps** | `deploy/kubernetes/alerts/slo-alerts.yaml` | `slo.availability.recording` & `burnrate` | `(sum(rate(http_requests_total{status=~"5.."}[5m])) by (service, namespace) or (0 * sum(rate(http_requests_total{status!=""}[5m])) by (service, namespace))) / (sum(rate(http_requests_total{status!=""}[5m])) by (service, namespace) > 0)` | 5m / 30m / 1h / 6h / 3d |
| **Layer 3: Observability as Code** | `deploy/terraform/modules/grafana_provisioning/alerts.tf` | `HighErrorRateP1` & Dashboard | `((sum(rate(http_requests_total{status=~"5.."}[5m])) by (service) or (0 * sum(rate(http_requests_total{status!=""}[5m])) by (service))) / (sum(rate(http_requests_total{status!=""}[5m])) by (service) > 0)) * 100` | 5m |

---

## 6. Volume-Gated Low-Traffic Burn-Rate Protection

Pure error-ratio alerting (`5xx / total > threshold`) works reliably on high-RPS services, but degrades sharply on low-traffic services, staging environments, or off-peak overnight windows. When a service receives only 4 requests in 5 minutes and 1 transient error occurs, the instantaneous error ratio spikes to `25%` (`250x` a 99.9% SLO error budget), waking on-call engineers for a single failed request.

### Dual Minimum-Sample Floor Pattern

To eliminate low-traffic false positives without sacrificing detection speed during real incidents, combine the error-ratio threshold with **two explicit sample floors**:

1. **Minimum Request Volume Floor**: Confirm sufficient traffic in the evaluation window (for example `sum by (service) (increase(http_requests_total{status!=""}[5m])) >= 30`).
2. **Minimum Error Count Floor**: Confirm the failure is repeatable rather than a single isolated fault (for example `sum by (service) (increase(http_requests_total{status=~"5.."}[5m])) >= 3`).

### PromQL Implementation (`deploy/docker-compose/prometheus/alerts-infra-runtime.yml`)

```promql
# Precomputed 5m recording rules (group: slo.low_traffic_guard)
# - job:http_requests:volume_5m      = sum by (service) (increase(http_requests_total{status!=""}[5m]))
# - job:http_requests:errors_5m      = sum by (service) (increase(http_requests_total{status=~"5.."}[5m]))
# - job:http_requests:error_ratio_5m = (sum by (service) (rate(http_requests_total{status=~"5.."}[5m]))
#                                       or (0 * sum by (service) (rate(http_requests_total{status!=""}[5m]))))
#                                      / (sum by (service) (rate(http_requests_total{status!=""}[5m])) > 0)

# Volume-gated alert (LowTrafficHighErrorBurst)
(job:http_requests:error_ratio_5m > 0.05)
and
(job:http_requests:volume_5m >= 30)
and
(job:http_requests:errors_5m >= 3)
```

| Scenario | 5m Volume | 5m 5xx Count | Error Ratio | Alert Outcome |
|---|:---:|:---:|:---:|---|
| Single transient fault during off-peak window | `10` | `5` | `50.0%` | **Suppressed** (`volume < 30`) |
| Isolated error under normal load | `100` | `1` | `1.0%` | **Suppressed** (`ratio <= 5%`, `errors < 3`) |
| Sustained error burst under active traffic | `100` | `10` | `10.0%` | **Fires** after `for: 2m` |

> **Canonical SLI Preservation**: The volume-gated guard complements the canonical multi-window burn-rate alerts without modifying `deploy/slo/canonical_sli.promql`. Both firing and low-traffic non-firing behaviors are verified via `promtool test rules` in `deploy/docker-compose/prometheus/alerts-infra-runtime-test.yaml`.

