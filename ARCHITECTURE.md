# Enterprise Cloud-Native Observability Architecture

This document specifies the end-to-end architecture of the **Cloud-Native Observability Platform**, built on the **LGTM Stack** (Loki, Grafana, Tempo, Prometheus / Thanos) and **OpenTelemetry (OTel)**.

---

## 1. System Topology & Telemetry Pipelines

```mermaid
flowchart TD
    subgraph "Kubernetes Workloads / Microservices"
        App1["Go Microservice (go-libs)"]
        App2["API Gateway / Ingress"]
        Daemon["Kubelet / Node Exporter"]
    end

    subgraph "Collection & Ingestion Gateway"
        OTelCol["OpenTelemetry Collector Gateway\n(OTLP gRPC: 4317 / HTTP: 4318)"]
        PromOperator["Prometheus Operator\n(ServiceMonitor / PodMonitor)"]
    end

    subgraph "Distributed Storage Backends"
        Tempo["Grafana Tempo (Distributed)\nWAL + S3 / GCS Block Storage"]
        Loki["Grafana Loki (Scalable)\nTSDB Index + S3 / GCS Chunks"]
        Prometheus["Prometheus / Thanos\nTSDB + S3 / GCS Long-Term Storage"]
    end

    subgraph "Operations & Unified Visualization"
        AlertMgr["Alertmanager Cluster\n(PagerDuty / Slack Routing)"]
        Grafana["Grafana 11.6+ Unified UI\n(Trace-Log-Metric Correlations)"]
    end

    App1 -->|OTLP Spans & Logs| OTelCol
    App2 -->|OTLP Spans & Logs| OTelCol
    OTelCol -->|Spans| Tempo
    OTelCol -->|Span Metrics| Prometheus
    OTelCol -->|OTLP Logs| Loki

    Daemon -->|Host Metrics| PromOperator
    App1 -->|/metrics| PromOperator
    PromOperator -->|Scrape| Prometheus

    Prometheus -->|Alerts| AlertMgr
    AlertMgr -->|High Urgency Page| PagerDuty["PagerDuty"]
    AlertMgr -->|Warning Notification| Slack["Slack"]

    Tempo <-->|Trace-to-Logs Click-Through| Grafana
    Loki <-->|Logs-to-Traces Click-Through| Grafana
    Prometheus <-->|Metrics-to-Traces Correlation| Grafana
```

---

## 2. Ingestion Protocols & Data Pipelines

### Distributed Traces (OTel -> Tempo)
- **Protocol**: OpenTelemetry Protocol (OTLP) v1 over gRPC (`:4317`) and HTTP (`:4318`).
- **Processing**:
  1. `memory_limiter`: Drops or backpressures if memory utilization exceeds 75%.
  2. `k8sattributes`: Enriches spans with pod name, namespace, UID, and node.
  3. `transform/pii_redaction`: Scrubs sensitive span/span-event attribute keys (`authorization`, `cookie`, `password`, `token`, `secret`, `api_key`) and Bearer/credential value patterns before export.
  4. `batch`: Flushes spans in 1024-span batches every 1 second.
- **Storage**: Tempo writes to Write-Ahead Log (WAL) on local SSD, then compacts and flushes immutable blocks to S3/GCS.

### Structured Logs (OpenTelemetry Collector -> Loki)
- **Log Routing**: OpenTelemetry Collector receives OTLP logs via gRPC (`:4317`) and HTTP (`:4318`).
- **Parsing, Redaction & Enrichment**: Collector pipeline scrubs sensitive log attributes and Bearer/credential patterns via `transform/pii_redaction`, normalizes structured logs, extracts severity, attaches correlation IDs (`trace_id`, `span_id`) as structured metadata, and applies resource attributes (`service.name`, `environment`).
- **Index Architecture**: Loki TSDB index eliminates full-text inverted index bloat, indexing low-cardinality labels (`app`, `service`, `level`) while storing high-cardinality metadata in TSDB object storage with 24h periods.

### Metrics (Prometheus Operator)
- **Pull Model**: Prometheus Operator discovers pods and services via `ServiceMonitor` CRDs.
- **Long-Term Storage**: Thanos sidecar uploads immutable 2-hour TSDB blocks to S3/GCS for indefinite retention.

---

## 3. Unified Cross-Telemetry Correlation

The single greatest differentiator of this platform is **zero-context-switch correlation** in Grafana:

1. **Logs to Traces**:
   When reading a log stream in Loki, any detected `trace_id` regex pattern is rendered as an interactive link. Clicking it opens the exact trace waterfall in Tempo.
2. **Traces to Logs**:
   In Tempo, every span contains a `tracesToLogs` link that queries Loki for all log lines emitted by that container during the span's duration.
3. **Traces to Metrics**:
   Tempo's `serviceMap` automatically computes request rates, error rates, and duration (RED metrics) from spans and overlays them onto Prometheus dashboards.

---

## 4. GitOps Delivery with ArgoCD

All Kubernetes workloads in this repository are managed via the **App-of-Apps pattern**:
- Root application: [`deploy/kubernetes/argocd/app-of-apps.yaml`](deploy/kubernetes/argocd/app-of-apps.yaml)
- Declarative child applications (7, ordered by `argocd.argoproj.io/sync-wave`):
  - `observability-secrets` (Monitoring namespace, wave `-1`: bootstrap credentials, values ignored after first sync)
  - `kube-prometheus-stack` (Monitoring namespace, wave `0`)
  - `loki` (Logging namespace, wave `0`)
  - `tempo-distributed` (Tracing namespace, wave `0`)
  - `opentelemetry-collector` (OpenTelemetry namespace, wave `1`)
  - `observability-alerts` (Monitoring namespace, wave `1`: `PrometheusRule` CRDs)
  - `observability-network-policies` (Monitoring & OpenTelemetry namespaces, wave `2`: `NetworkPolicy` isolation)
- **Self-Healing**: Out-of-band drifts are automatically corrected by ArgoCD reconciliation loops.

---

## 5. Single-Node Host-Loopback VPS Topology

For dedicated single-host Linux VPS (`linux/arm64` & `linux/amd64`) workloads, [`deploy/docker-compose/docker-compose.single-node.yml`](deploy/docker-compose/docker-compose.single-node.yml) deploys all 7 LGTM + OTel + `node-exporter` services strictly on `127.0.0.1` (`network_mode: host`, `2,112 MiB` / `~2.06 GiB` container memory cap, dropped Linux capabilities, and bounded local TSDB/Loki/Tempo retention). External Grafana access is fronted exclusively through a reverse proxy (`forward_auth` / `auth_request`) that strips client-supplied `X-WEBAUTH-*` headers before forwarding to loopback Grafana (`GF_AUTH_PROXY_WHITELIST=127.0.0.1,::1`). See [`docs/SINGLE_NODE_VPS_GUIDE.md`](docs/SINGLE_NODE_VPS_GUIDE.md) and [`docs/adr/0004-single-node-host-loopback-lgtm.md`](docs/adr/0004-single-node-host-loopback-lgtm.md).

---

## 6. AI Agent Skills & Multi-Model Context Routing (`AGENTS.md` + `skills/`)

This repository provides vendor-neutral **Agent Skills (`SKILL.md`)** routed from [`AGENTS.md`](AGENTS.md) so AI agents load only the relevant operational context:
- [`skills/cloud-native-observability/SKILL.md`](skills/cloud-native-observability/SKILL.md) — Umbrella router and truth-gate invariants
- [`skills/cno-otel-lgtm-stack/SKILL.md`](skills/cno-otel-lgtm-stack/SKILL.md) — OTel Collector (`spanmetrics` connector), Prometheus, Loki TSDB `v13`, Tempo, and Grafana dashboards
- [`skills/cno-sre-slo-alerting/SKILL.md`](skills/cno-sre-slo-alerting/SKILL.md) — Google SRE multi-window burn-rate alerts, recording rules, Alertmanager parity, and PromQL AST equivalence
- [`skills/cno-gitops-terraform/SKILL.md`](skills/cno-gitops-terraform/SKILL.md) — Kubernetes Helm overlays, ArgoCD App-of-Apps, and Terraform Observability-as-Code

