# Transactional Outbox & CDC Observability

Guide for monitoring transactional outbox queues, worker drain throughput, dead-letter poison messages, and Change Data Capture (CDC) replication lag with Prometheus and Grafana.

---

## 1. Instrumentation & Metric Contract

Services implementing the transactional outbox pattern (for example `outbox-worker` backed by `go-app-kit/outbox` and PostgreSQL logical replication) expose Prometheus metrics on `/metrics` using low-cardinality labels (`service_name`, `event_type`, `connector`).

### Exported Prometheus Metrics
| Metric Name | Type | Labels | Description |
|---|---|---|---|
| `outbox_pending_events` | Gauge | `service_name` | Current count of unpublished rows waiting in the transactional outbox table. |
| `outbox_events_processed_total` | Counter | `service_name` | Cumulative count of outbox events successfully drained and acknowledged. |
| `outbox_dead_letter_total` | Counter | `service_name`, `event_type` | Cumulative count of outbox events moved to dead-letter status after exhausting retry backoff. |
| `cdc_replication_lag_seconds` | Gauge | `service_name`, `connector` | Current replication delay in seconds between WAL commit and downstream CDC consumer checkpoint. |

### Cardinality Guardrails
- Keep `event_type` bounded to canonical domain event names (e.g., `domain.event.dispatched`).
- Never emit entity IDs, partition keys, or payload hashes as metric labels; place correlation identifiers (`trace_id`, `outbox_id`) in structured Loki logs instead.

---

## 2. Dashboard Visualization (`outbox-cdc-health.json`)

The [`outbox-cdc-health.json`](../deploy/docker-compose/grafana/dashboards/outbox-cdc-health.json) Grafana dashboard (`uid: outbox-cdc-health`) provides four core operational panels:

1. **Outbox Queue Depth**: `sum(outbox_pending_events) by (service_name)` with warning threshold at `1000` events.
2. **Worker Drain Rate**: `sum(rate(outbox_events_processed_total[5m])) by (service_name)` measuring worker throughput in events/sec.
3. **Dead-Letter Events (15m Window)**: `sum(increase(outbox_dead_letter_total[15m])) by (service_name, event_type)` highlighting poison-pill bursts.
4. **CDC Lag Seconds**: `max(cdc_replication_lag_seconds) by (service_name, connector)` with critical threshold at `30s`.

---

## 3. Alerting Rules & SLO Thresholds

Alerting rules live in [`deploy/docker-compose/prometheus/alerts-outbox-cdc.yml`](../deploy/docker-compose/prometheus/alerts-outbox-cdc.yml) with unit tests in [`deploy/docker-compose/prometheus/alerts-outbox-cdc-test.yaml`](../deploy/docker-compose/prometheus/alerts-outbox-cdc-test.yaml):

| Alert | PromQL Condition | Window | Severity | Operational Meaning |
|---|---|---|---|---|
| `TransactionalOutboxBacklogHigh` | `sum(outbox_pending_events) by (service_name) > 1000` | `5m` | `warning` | Worker drain velocity is lagging behind producer write rate. |
| `TransactionalOutboxDeadLetterSpike` | `sum(increase(outbox_dead_letter_total[15m])) by (service_name, event_type) > 5` | Immediate | `critical` | Poison messages or downstream schema incompatibilities are failing retries. |
| `CDCReplicationLagHigh` | `max(cdc_replication_lag_seconds) by (service_name, connector) > 30` | `5m` | `critical` | WAL slot consumption or downstream sink delivery has stalled. |
