# Incident Response Runbooks

Standard Operating Procedures (SOPs) for on-call SRE and Platform Engineers responding to alerts triggered by the Cloud-Native Observability stack.

---

## 1. High Urgency SLO & Burn Rate Alerts

### `ServiceErrorBudgetBurnRateHigh1h`
- **Severity**: `critical` (Immediate Page)
- **Condition**: Service error budget is burning at 14.4x over 1 hour and 5 minutes (consuming 2% of the monthly error budget in 1 hour).
- **Target SLA Impact**: 99.9% Availability violation within hours if unmitigated.
- **Triage Steps**:
  1. Open the [Platform Overview Dashboard](http://localhost:3000/d/platform-overview) and [Microservice APM](http://localhost:3000/d/microservice-apm).
  2. Inspect the HTTP 5xx error rate spike in Grafana.
  3. Filter Loki logs using: `{app=~"$service"} |= "error" or |= "status=500"`.
  4. Find the `trace_id` in the log output and click through to Tempo to inspect the failing span.
  5. Check recent deployment revisions: `kubectl rollout history deployment/<service-name> -n <namespace>`.
- **Mitigation**:
  - If triggered by a recent deployment: `kubectl rollout undo deployment/<service-name> -n <namespace>`.
  - If downstream database / external API failure: check circuit breaker state (`app_circuit_breaker_state`). If open, verify dependent service health.
  - If traffic surge / DDoS: scale up replicas: `kubectl scale deployment/<service-name> --replicas=<N>` or verify Cloudflare/WAF rate limits.

---

### `ServiceErrorBudgetBurnRateHigh6h`
- **Severity**: `critical` (Immediate Page)
- **Condition**: Service error budget burning at 6x over 6 hours (consuming 5% of monthly budget in 6 hours).
- **Triage Steps**:
  1. Check for subtle memory leaks or degraded database connection pools.
  2. Inspect p95/p99 latency trends: increasing latency often cascades into HTTP 504 timeouts.
  3. Query Loki for recurring intermittent errors: `sum(count_over_time({app=~"$service"} |= "timeout" [30m]))`.
- **Mitigation**:
  - Restart failing pods gracefully: `kubectl rollout restart deployment/<service-name> -n <namespace>`.
  - Check worker pool queue drop metrics (`app_workerpool_tasks_dropped_total`).

---

### `ServiceErrorBudgetBurnRateSlow3d`
- **Severity**: `warning` (Ticket / Daily Standup Triage)
- **Condition**: Service error budget burning at 1x over 3 days (consuming 10% of monthly budget over 3 days).
- **Triage Steps**:
  1. Inspect error trends across deployments over the last 72 hours.
  2. Identify low-volume background errors or specific route edge cases failing consistently.
  3. Check third-party API error rates and partner status pages.
- **Mitigation**:
  - File prioritized engineering backlog bug for edge-case request failures.
  - Tune timeout parameters or enhance retry jitter for flaky dependencies.

---

## 2. Infrastructure & Kubernetes Alerts

### `KubeNodeNotReady`
- **Severity**: `critical`
- **Condition**: Kubernetes worker node condition `Ready == false` for >5 minutes.
- **Triage Steps**:
  1. Describe node: `kubectl describe node <node-name>`.
  2. Inspect Kubelet systemd logs on node: `journalctl -u kubelet -e`.
  3. Check AWS EC2 / GCP Compute instance health status (system status checks).
- **Mitigation**:
  - Cordon and drain the node: `kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data`.
  - Terminate or reboot instance to trigger Auto Scaling Group (ASG) replacement.

---

### `KubeNodeDiskPressure`
- **Severity**: `critical`
- **Condition**: Worker node disk usage >90%.
- **Triage Steps**:
  1. Identify large containers: `docker system df` or `crictl inspectp`.
  2. Check directory utilization: `df -h` and `du -sh /var/lib/containerd/*`.
- **Mitigation**:
  - Run container runtime prune: `crictl rmi --prune`.
  - Clean rotated host logs in `/var/log`.

---

### `KubeNodeMemoryPressure`
- **Severity**: `critical`
- **Condition**: Worker node reporting MemoryPressure condition (`kube_node_status_condition{condition="MemoryPressure",status="true"} == 1`).
- **Triage Steps**:
  1. Identify top memory-consuming pods on the node: `kubectl top pods -A --sort-by=memory`.
  2. Inspect node kernel logs for OOM killer activity: `dmesg -T | grep -i oom`.
- **Mitigation**:
  - Drain or evict non-critical workloads to free node memory headroom.
  - Check for memory leaks in applications without configured limits.

---

### `KubePodCrashLooping`
- **Severity**: `critical`
- **Condition**: Pod restarting >2 times per minute for 5 minutes.
- **Triage Steps**:
  1. Inspect termination exit code: `kubectl get pod <pod-name> -n <namespace> -o jsonpath='{.status.containerStatuses[0].lastState.terminated}'`.
  2. Check previous container logs: `kubectl logs <pod-name> -n <namespace> --previous --tail=100`.
  3. If exit code `137`: Container was killed by OOMKilled (Out of Memory).
- **Mitigation**:
  - If OOMKilled: Increase container memory limit in `values.yaml` or deployment manifest.
  - If exit code `1` or panic: Review recent code commits and roll back.

---

### `KubeDeploymentReplicasMismatch`
- **Severity**: `warning`
- **Condition**: Deployment available replicas mismatching desired replicas for >15 minutes (`kube_deployment_status_replicas_available != kube_deployment_spec_replicas`).
- **Triage Steps**:
  1. Describe failing deployment: `kubectl describe deployment <deployment-name> -n <namespace>`.
  2. Check ReplicaSet events for pending pods, insufficient cluster CPU/memory, or ImagePullBackOff.
- **Mitigation**:
  - Scale cluster node group if pods are unschedulable due to resource exhaustion.
  - Fix invalid image tags or image pull secrets.

---

## 3. Golden Signals & Microservice Alerts

### `ServiceDown`
- **Severity**: `critical` (Immediate Page)
- **Condition**: Service instance `up == 0` for >1 minute.
- **Target SLA Impact**: Complete instance outage; unserved user traffic.
- **Triage Steps**:
  1. Check container or pod status: `docker compose ps` or `kubectl get pods -n <namespace>`.
  2. Inspect container exit logs: `docker compose logs <service> --tail=100` or `kubectl logs <pod-name> -n <namespace> --previous`.
  3. Verify network connectivity, port accessibility, and target health check endpoints (`/-/healthy`, `/healthz`).
- **Mitigation**:
  - Restart the service instance: `docker compose restart <service>` or `kubectl rollout restart deployment/<service>`.
  - If container crashed due to OOM or unhandled exception, check memory headroom or roll back recent deployment.

<a id="high-error-rate"></a>
<a id="higherrorrate"></a>
### `HighErrorRate`
- **Severity**: `critical` (Immediate Page)
- **Condition**: HTTP 5xx error rate exceeds 1% (`> 0.01`) with at least `30` requests over a 5-minute rolling window (`(sum(rate(http_requests_total{status=~"5.."}[5m])) by (service, instance) / (sum(rate(http_requests_total{status!=""}[5m])) by (service, instance) > 0)) > 0.01 and sum(increase(http_requests_total{status!=""}[5m])) by (service, instance) >= 30`). Denominator filters `{status!=""}` to prevent 2x double-counting of unlabeled summary counters.
- **Target SLA Impact**: User request failure, degraded availability SLO.
- **Triage Steps**:
  1. Open [Microservice APM](http://localhost:3000/d/microservice-apm) in Grafana.
  2. Filter Loki logs for 5xx errors and trace back to failing endpoints or upstream services.
  3. Inspect circuit breaker status (`app_circuit_breaker_state`) and failure metrics (`app_circuit_breaker_failures_total`).
- **Mitigation**:
  - Roll back recent problematic releases or configuration changes.
  - If caused by downstream dependency failures, verify circuit breaker is isolating failures and fallback handlers are functioning.
  - Apply rate limiting or traffic shedding if under abnormal load.

---

### `HighLatencyP99`
- **Severity**: `warning` (Slack Alert / Investigation)
- **Condition**: P99 response duration exceeds 1.0 second over 5 minutes with at least `30` requests (`histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)) > 1.0 and sum(increase(http_request_duration_seconds_bucket{le="+Inf"}[5m])) by (service) >= 30`).
- **Target SLA Impact**: Slow user experience, potential client-side timeout cascades.
- **Triage Steps**:
  1. Inspect Tempo distributed traces for trace spans exceeding 1000ms.
  2. Check downstream database queries, lock contention, slow external API calls, or thread pool exhaustion.
  3. Verify host/container CPU utilization and CPU throttling (`container_cpu_cfs_throttled_periods_total`).
- **Mitigation**:
  - Scale horizontal service replicas: `kubectl scale deployment/<service> --replicas=<N>`.
  - Optimize slow database queries, add indexes, or increase connection pool limits.

---

### `WorkerpoolQueueNearFull`
- **Severity**: `warning` (Slack Alert)
- **Condition**: Asynchronous worker pool queue depth exceeds 85% of non-zero capacity (`app_workerpool_queue_depth / (app_workerpool_queue_capacity > 0) > 0.85`).
- **Target SLA Impact**: Asynchronous task processing lag and risk of task drops.
- **Triage Steps**:
  1. Check worker pool task velocities (submitted vs completed) on [Microservice APM](http://localhost:3000/d/microservice-apm).
  2. Verify if worker goroutines are blocked on long-running I/O, deadlocks, or downstream timeouts.
  3. Check if any tasks have been dropped: `increase(app_workerpool_tasks_dropped_total[5m])`.
- **Mitigation**:
  - Increase worker pool concurrency (`WORKER_POOL_SIZE`) or queue capacity (`WORKER_QUEUE_CAP`).
  - Scale microservice replicas horizontally to distribute background processing load.

---

<a id="circuit-breaker-open"></a>
<a id="circuitbreakeropen"></a>
### `CircuitBreakerOpen`
- **Severity**: `critical` (Immediate Page / Investigation)
- **Condition**: Outbound dependency circuit breaker has tripped to the OPEN state (`app_circuit_breaker_state == 2`).
- **Target SLA Impact**: Degraded application feature availability; fallback behavior or degraded responses served to clients.
- **Triage Steps**:
  1. Identify the failing downstream integration or external dependency on the [Microservice APM](http://localhost:3000/d/microservice-apm) dashboard.
  2. Inspect Tempo traces for recent consecutive failed outbound spans.
  3. Verify whether the downstream service is returning 5xx server errors, connection timeouts, or TLS handshaking failures.
  4. Query Loki logs for recent outbound invocation errors: `{app="demo-app"} |= "circuit_breaker"`.
- **Mitigation**:
  - Confirm whether the third-party or internal dependent service is experiencing a recognized outage.
  - Verify circuit breaker fallback response mechanisms are executing gracefully without crashing caller goroutines.
  - Once downstream health is restored, observe transition from OPEN to HALF-OPEN to CLOSED.

---

<a id="outboundhttpclienterrorratehigh"></a>
### `OutboundHTTPClientErrorRateHigh`
- **Severity**: `warning` (Slack Alert / Investigation)
- **Condition**: Outbound HTTP client 5xx or transport error rate exceeds `5%` (`> 0.05`) with at least `20` outbound requests over 5 minutes for more than 2 minutes (`(sum(rate(http_client_requests_total{status=~"5..|error"}[5m])) by (service, target) / (sum(rate(http_client_requests_total[5m])) by (service, target) > 0)) > 0.05 and sum(increase(http_client_requests_total[5m])) by (service, target) >= 20`).
- **Target SLA Impact**: Elevated upstream failure rate for calls to `target`; risk of cascading latency, circuit breaker trips, or partial feature degradation.
- **Triage Steps**:
  1. Identify the calling `service` and failing downstream `target` from alert labels.
  2. Inspect Tempo traces for outbound HTTP client spans targeting `target` (`http.status_code >= 500` or transport timeout errors).
  3. Query Loki logs for the calling `service` with `{service="$service"} |= "$target"` and inspect correlated `trace_id` entries.
  4. Verify downstream dependency health, DNS resolution, TLS certificate expiry, and connection pool saturation.
- **Mitigation**:
  - Confirm `go-libs/circuitbreaker` and `go-libs/retry` exponential backoff with jitter are active to prevent retry storms against the degraded dependency.
  - Check whether a recent timeout or payload contract change on `service` or `target` triggered the error surge; roll back if correlated.
  - Engage downstream service owners or switch to configured degraded fallback responses until dependency health recovers.

---

<a id="httprequesttimeoutspike"></a>
### `HTTPRequestTimeoutSpike`
- **Severity**: `critical` (Immediate Page)
- **Condition**: Inbound HTTP `504 Gateway Timeout` rate exceeds `1%` (`> 0.01`) with at least `50` inbound requests over 5 minutes for more than 2 minutes (`(sum(rate(http_requests_total{status="504"}[5m])) by (service, instance) / (sum(rate(http_requests_total{status!=""}[5m])) by (service, instance) > 0)) > 0.01 and sum(increase(http_requests_total{status!=""}[5m])) by (service, instance) >= 50`).
- **Target SLA Impact**: Direct availability error budget burn; clients experiencing timed-out requests when handlers breach `ginmw.Timeout` context deadlines or upstream ingress proxies time out.
- **Triage Steps**:
  1. Open [Microservice Golden Signals](http://localhost:3000/d/microservice-golden-signals) and [Microservice APM](http://localhost:3000/d/microservice-apm) to correlate P99 latency spikes with HTTP 504 counts.
  2. Inspect Tempo distributed traces for spans hitting the request timeout boundary (`context deadline exceeded`) to isolate slow SQL queries, lock contention, or stalled outbound HTTP calls.
  3. Query Loki logs for `{service="$service"} |~ "504|deadline exceeded"` and click through via `trace_id`.
  4. Check database connection pool saturation, worker pool queue depth (`app_workerpool_queue_depth`), and container CPU throttling.
- **Mitigation**:
  - Scale service replicas horizontally if CPU or goroutine scheduling saturation is observed: `kubectl scale deployment/<service-name> --replicas=<N>`.
  - Identify and mitigate slow downstream dependencies (verify `OutboundHTTPClientErrorRateHigh` and `CircuitBreakerOpen` alerts).
  - Roll back any recent deployment that introduced unindexed database queries, missing outbound client timeouts, or lock contention.

---

## 4. Frontend RUM & Runtime Error Alerts

<a id="frontendunhandlederrorburst"></a>
### `FrontendUnhandledErrorBurst`
- **Severity**: `warning` (Slack Alert / Investigation)
- **Condition**: Unhandled frontend JS error rate exceeds `0.5` errors/sec over 5 minutes (`sum(rate(rum_frontend_errors_total[5m])) by (service_name, error_kind) > 0.5`).
- **Target SLA Impact**: Degraded browser session stability and broken client workflows.
- **Triage Steps**:
  1. Open the [Frontend RUM & Runtime Errors](http://localhost:3000/d/frontend-rum-errors) dashboard in Grafana.
  2. Identify the dominant `error_kind` (`unhandled_exception`, `promise_rejection`, or `render_error`) and affected `service_name`.
  3. Query Loki for correlated browser error logs containing recent `service.version` tags.
- **Mitigation**:
  - Roll back the latest frontend bundle release if errors correlate with a recent deployment.
  - Verify CDN asset integrity and source-map availability for stack trace symbolication.

---

<a id="frontendmainthreadfreezespike"></a>
### `FrontendMainThreadFreezeSpike`
- **Severity**: `warning` (Slack Alert / Investigation)
- **Condition**: P95 browser main-thread freeze duration exceeds `1500ms` over 5 minutes (`histogram_quantile(0.95, sum(rate(rum_ui_freeze_duration_ms_bucket[5m])) by (le, service_name)) > 1500`).
- **Target SLA Impact**: Unresponsive user interface and elevated interaction-to-next-paint (INP) latency.
- **Triage Steps**:
  1. Inspect the `UI Main-Thread Freezes (> 1500ms)` panel on [Frontend RUM & Runtime Errors](http://localhost:3000/d/frontend-rum-errors).
  2. Check whether long-task spikes coincide with large JSON payload deserialization, synchronous state loops, or heavy client-side rendering.
- **Mitigation**:
  - Enable pagination or payload truncation at `api-gateway` to bound client-side deserialization size.
  - Offload heavy synchronous computations to Web Workers or revert the offending UI bundle release.

---

<a id="frontendapifivexxsurge"></a>
### `FrontendAPIFiveXXSurge`
- **Severity**: `critical` (Immediate Page)
- **Condition**: Client-observed API 5xx error ratio exceeds `2%` (`0.02`) with at least `20` requests over 5 minutes (`(sum(rate(rum_api_requests_total{status_class="5xx"}[5m])) by (service_name) / (sum(rate(rum_api_requests_total{status_class!=""}[5m])) by (service_name) > 0)) > 0.02 and sum(increase(rum_api_requests_total{status_class!=""}[5m])) by (service_name) >= 20`). Filters `{status_class!=""}` on denominator and volume floor to prevent 2x double-counting if an unlabeled total series is emitted.
- **Target SLA Impact**: End-user API calls failing across `frontend-web` despite potential edge or CDN caching.
- **Triage Steps**:
  1. Cross-check [Frontend RUM & Runtime Errors](http://localhost:3000/d/frontend-rum-errors) against [Microservice Golden Signals](http://localhost:3000/d/microservice-golden-signals) to determine if failures originate in `api-gateway` or upstream services.
  2. Inspect Tempo traces and Loki logs for matching 5xx status codes.
- **Mitigation**:
  - Follow the [`HighErrorRate`](#higherrorrate) mitigation steps for the failing backend service or `api-gateway`.
  - Verify edge proxy upstream health checks and recent API schema changes.

---

## 5. Transactional Outbox & CDC Alerts

<a id="transactionaloutboxbackloghigh"></a>
### `TransactionalOutboxBacklogHigh`
- **Severity**: `warning` (Slack Alert / Investigation)
- **Condition**: Pending transactional outbox events exceed `1000` for more than 5 minutes (`sum(outbox_pending_events) by (service_name) > 1000`).
- **Target SLA Impact**: Delayed asynchronous event propagation and eventual-consistency drift across downstream consumers.
- **Triage Steps**:
  1. Open the [Transactional Outbox & CDC Health](http://localhost:3000/d/outbox-cdc-health) dashboard in Grafana.
  2. Compare `Outbox Queue Depth` against `Worker Drain Rate` to determine whether producer volume spiked or `outbox-worker` throughput dropped.
  3. Inspect Loki logs for `service_name="outbox-worker"` to identify lock contention, database pool saturation, or downstream broker timeouts.
- **Mitigation**:
  - Scale `outbox-worker` replicas horizontally or increase batch polling concurrency.
  - Verify downstream message broker or webhook target availability.

---

<a id="transactionaloutboxdeadletterspike"></a>
### `TransactionalOutboxDeadLetterSpike`
- **Severity**: `critical` (Immediate Page)
- **Condition**: Dead-lettered outbox events exceed `5` in a 15-minute window (`sum(increase(outbox_dead_letter_total[15m])) by (service_name, event_type) > 5`).
- **Target SLA Impact**: Unprocessed state transitions requiring manual replay or schema remediation.
- **Triage Steps**:
  1. Inspect `Dead-Letter Events (15m Window)` on [Transactional Outbox & CDC Health](http://localhost:3000/d/outbox-cdc-health) to isolate the failing `event_type`.
  2. Query Loki logs for dead-letter transition entries and inspect the linked `trace_id` in Tempo.
- **Mitigation**:
  - Fix the downstream consumer contract mismatch or transient dependency failure.
  - Replay affected dead-letter rows after verifying idempotent consumer handling.

---

<a id="cdcreplicationlaghigh"></a>
### `CDCReplicationLagHigh`
- **Severity**: `critical` (Immediate Page)
- **Condition**: CDC replication lag exceeds `30` seconds for more than 5 minutes (`max(cdc_replication_lag_seconds) by (service_name, connector) > 30`).
- **Target SLA Impact**: Stale read projections, delayed audit pipelines, and PostgreSQL WAL disk accumulation risk.
- **Triage Steps**:
  1. Inspect `CDC Lag Seconds` on [Transactional Outbox & CDC Health](http://localhost:3000/d/outbox-cdc-health) to identify the lagging `connector`.
  2. Verify replication slot status (`pg_replication_slots`) and connector pod health (`kubectl get pods`).
- **Mitigation**:
  - Restart or scale the stalled CDC connector task and confirm WAL retention headroom on primary storage.
  - Check downstream sink backpressure (object storage, message broker, or analytical store).

---

## 6. Runtime, Database Pool, Storage & Host Infrastructure Alerts

<a id="lowtraffichigherrorburst"></a>
### `LowTrafficHighErrorBurst`
- **Severity**: `warning` (Slack Alert / Investigation)
- **Condition**: Volume-gated HTTP 5xx error ratio exceeds `5%` (`> 0.05`) over 5 minutes with at least `30` total requests and `3` HTTP 5xx responses for more than 2 minutes.
- **Target SLA Impact**: Active error burst on a moderate- or low-traffic service that has cleared noise-suppression floors.
- **Triage Steps**:
  1. Open [Microservice Golden Signals](http://localhost:3000/d/microservice-golden-signals) and [Logs Explorer](http://localhost:3000/d/logs-explorer) filtered to the affected `service`.
  2. Inspect Tempo traces for failing HTTP 5xx spans and check upstream dependencies or recent deployments.
- **Mitigation**:
  - Roll back any recently deployed revision correlated with the spike.
  - Verify downstream database, cache, and external API health.

---

<a id="hostcpuusagehigh"></a>
### `HostCPUUsageHigh`
- **Severity**: `warning` (Slack Alert / Capacity Investigation)
- **Condition**: Host CPU utilization exceeds `90%` (`100 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100 > 90`) for more than 5 minutes.
- **Target SLA Impact**: Increased request scheduling latency, tail-latency spikes, and potential health-check timeouts on single-node hosts.
- **Triage Steps**:
  1. Open the [VPS Host & Reverse-Proxy Edge](http://localhost:3000/d/vps-host-edge-proxy) dashboard and inspect `Host CPU Breakdown by Mode` (`user`, `system`, `iowait`).
  2. Run `top -b -n 1 | head -n 25` or `docker stats --no-stream` on the host to isolate the offending container or process.
- **Mitigation**:
  - Shed or rate-limit abnormal edge traffic at the reverse proxy if CPU saturation is load-driven.
  - Profile hot Go services via `pprof` or scale host compute capacity if baseline utilization remains elevated.

---

<a id="hostmemoryusagehigh"></a>
### `HostMemoryUsageHigh`
- **Severity**: `warning` (Slack Alert / Capacity Investigation)
- **Condition**: Host memory utilization exceeds `85%` (`100 * (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) > 85`) for more than 5 minutes.
- **Target SLA Impact**: Risk of kernel OOM killer terminating application or telemetry containers.
- **Triage Steps**:
  1. Open [VPS Host & Reverse-Proxy Edge](http://localhost:3000/d/vps-host-edge-proxy) and [Go Runtime, Workers, Cache & Circuit Breakers](http://localhost:3000/d/go-runtime-workers-cache).
  2. Check container RSS against configured memory caps (`docker stats --no-stream`) and inspect kernel OOM logs (`dmesg -T | grep -i oom`).
- **Mitigation**:
  - Enforce container memory caps (`deploy.resources.limits.memory`) and Go soft memory limits (`GOMEMLIMIT`).
  - Reduce Prometheus/Loki/Tempo ingestion cardinality or retention windows if telemetry backends consume excessive RAM.

---

<a id="hostdiskusagewarning"></a>
### `HostDiskUsageWarning`
- **Severity**: `warning` (Slack Alert / Maintenance)
- **Condition**: Host root filesystem utilization exceeds `80%` for more than 5 minutes.
- **Target SLA Impact**: Approaching disk pressure; WAL writes and container image pulls will fail if unchecked.
- **Triage Steps**:
  1. Inspect [VPS Host & Reverse-Proxy Edge](http://localhost:3000/d/vps-host-edge-proxy) for root filesystem headroom and growth trend.
  2. Identify largest directories via `df -h /` and `du -xh --max-depth=2 /var/lib/docker /var/log`.
- **Mitigation**:
  - Prune unused container images and build caches (`docker image prune -f`) and verify log rotation caps (`max-size`, `max-file`).
  - Verify Prometheus (`--storage.tsdb.retention.size`), Loki (`retention_period`), and Tempo (`block_retention`) caps are active.

---

<a id="hostdiskusagecritical"></a>
### `HostDiskUsageCritical`
- **Severity**: `critical` (Immediate Page)
- **Condition**: Host root filesystem utilization exceeds `90%` for more than 5 minutes.
- **Target SLA Impact**: Imminent disk exhaustion causing database write failures, WAL corruption risk, and container crashes.
- **Triage Steps**:
  1. Immediately inspect free space and open deleted files (`df -h /`, `lsof +L1`).
  2. Verify whether application logs, container overlayfs layers, or telemetry TSDB blocks caused the spike.
- **Mitigation**:
  - Free emergency disk space immediately by pruning unused images/containers and rotating oversized logs.
  - Expand the underlying block volume and resize the filesystem before clearing the incident.

---

<a id="hostdiskwillfillin14d"></a>
### `HostDiskWillFillIn14d`
- **Severity**: `warning` (Capacity Planning Ticket)
- **Condition**: Linear regression over the last 6 hours (`predict_linear(node_filesystem_avail_bytes[6h], 14 * 86400) <= 0`) predicts root filesystem exhaustion within 14 days while free space is already below `35%`.
- **Target SLA Impact**: Proactive capacity warning before reaching critical disk thresholds.
- **Triage Steps**:
  1. Open `Root Filesystem Available Headroom & 14-Day Forecast` on [VPS Host & Reverse-Proxy Edge](http://localhost:3000/d/vps-host-edge-proxy).
  2. Correlate disk consumption growth with Prometheus TSDB size, Loki chunks, Tempo blocks, or application storage growth.
- **Mitigation**:
  - Tune telemetry retention limits or schedule a maintenance window to expand the host volume.

---

<a id="gogoroutineleak"></a>
### `GoGoroutineLeak`
- **Severity**: `warning` (Slack Alert / Investigation)
- **Condition**: Active Go goroutines (`go_goroutines`) exceed `2000` for more than 5 minutes.
- **Target SLA Impact**: Unbounded goroutine growth increases heap allocation, GC pause duration, and eventual OOM crashes.
- **Triage Steps**:
  1. Open [Go Runtime, Workers, Cache & Circuit Breakers](http://localhost:3000/d/go-runtime-workers-cache) to correlate goroutine count with heap usage, worker queue depth, and GC pauses.
  2. Capture a goroutine profile (`curl http://127.0.0.1:6060/debug/pprof/goroutine?debug=2`) from the loopback admin endpoint to identify blocked channels, missing context timeouts, or unclosed HTTP response bodies.
- **Mitigation**:
  - Restart the leaking instance gracefully if memory headroom is tightening, then fix the missing context cancellation or unbounded spawn in code.

---

<a id="dbconnectionpoolsaturation"></a>
### `DBConnectionPoolSaturation`
- **Severity**: `warning` (Slack Alert / Investigation)
- **Condition**: Database connection pool utilization (`db_pool_checked_out / db_pool_max_open`) exceeds `85%` for more than 5 minutes.
- **Target SLA Impact**: Request queuing, elevated P95/P99 latency, and cascading HTTP 503/504 timeouts.
- **Triage Steps**:
  1. Open [Database Pool, Storage Capacity & Object Storage](http://localhost:3000/d/database-pool-storage) and compare `DB Pool Checked-Out vs Max Open Connections` with `DB Query Latency P95 by Operation`.
  2. Inspect database active queries and lock waits for slow unindexed scans or long-running transactions holding connections open.
- **Mitigation**:
  - Terminate or optimize long-running blocking queries and enforce strict per-query context timeouts.
  - Tune `MaxOpenConns`, `MaxIdleConns`, and connection pooler limits (e.g., PgBouncer) within database server connection caps.

---

<a id="dbstoragequotawarning"></a>
### `DBStorageQuotaWarning`
- **Severity**: `warning` (Slack Alert / Capacity Ticket)
- **Condition**: Database storage utilization (`db_storage_used_bytes / db_storage_quota_bytes`) exceeds `80%` for more than 10 minutes.
- **Target SLA Impact**: Approaching managed database storage ceiling; automated writes may throttle or fail once full.
- **Triage Steps**:
  1. Inspect `Database Storage Capacity & 14-Day Linear Forecast` on [Database Pool, Storage Capacity & Object Storage](http://localhost:3000/d/database-pool-storage).
  2. Audit largest tables/collections, dead tuples/bloat, and unpruned retention tables.
- **Mitigation**:
  - Run retention cleanup/archival jobs, execute vacuum/compaction where appropriate, or schedule a storage quota expansion.

---

<a id="dbstoragequotacritical"></a>
### `DBStorageQuotaCritical`
- **Severity**: `critical` (Immediate Page)
- **Condition**: Database storage utilization (`db_storage_used_bytes / db_storage_quota_bytes`) exceeds `90%` for more than 5 minutes.
- **Target SLA Impact**: Imminent database read-only transition or write rejections affecting core service availability.
- **Triage Steps**:
  1. Confirm growth velocity and remaining bytes on [Database Pool, Storage Capacity & Object Storage](http://localhost:3000/d/database-pool-storage).
  2. Identify runaway insert/audit/outbox tables consuming quota.
- **Mitigation**:
  - Immediately expand the database storage tier/quota and purge or archive stale non-critical records to restore safe headroom (< 75%).

---

## 7. Compliance, Security & Serverless Database Pool Alerts

<a id="highauthdeniedburst"></a>
### `HighAuthDeniedBurst`
- **Severity**: `warning` (Slack / Security On-Call Investigation)
- **Condition**: Volume-gated HTTP `401`/`403` responses exceed `50` in 5 minutes (`sum by (service) (rate(http_requests_total{status=~"401|403"}[5m])) * 300 > 50`) AND the denied-request ratio exceeds `20%` (`> 0.20`, filtering denominator `{status!=""}` to avoid 2x double-counting) for more than 5 minutes.
- **Target SLA / Security Impact**: Potential credential stuffing, brute-force RBAC probing, expired JWKS/JWT signing key rotation drift, or misconfigured authorization middleware rejecting legitimate client traffic.
- **Triage Steps**:
  1. Open [Microservice Golden Signals](http://localhost:3000/d/microservice-golden-signals) and [Logs Explorer](http://localhost:3000/d/logs-explorer) filtered to the alerting `service`.
  2. Query Loki for denied requests (`{service="$service"} |~ "status=(401|403)"`) to distinguish concentrated client IP / user-agent probing from broad multi-client token verification failures.
  3. Inspect JWKS cache refresh logs, OIDC issuer health, and recent auth/RBAC policy deployments.
- **Mitigation**:
  - If caused by external credential stuffing or endpoint probing: tighten edge WAF / reverse-proxy rate limiting and block offending IP ranges.
  - If caused by JWT key rotation or RBAC policy regression: restore valid JWKS key sets or roll back the auth/policy configuration release.

---

<a id="anomalousbulkexportburst"></a>
### `AnomalousBulkExportBurst`
- **Severity**: `warning` (Slack / Security Audit Investigation)
- **Condition**: Bulk audit export volume exceeds `25` requests within 15 minutes (`sum by (service) (increase(audit_export_requests_total[15m])) > 25`) for more than 5 minutes.
- **Target SLA / Security Impact**: Potential unauthorized mass data exfiltration via CSV, PDF, or bulk export endpoints, or a runaway client retry loop hammering export handlers.
- **Triage Steps**:
  1. Query Loki audit logs for the alerting `service` (`{service="$service"} |~ "audit_export|export"`) to identify the triggering actor/principal, target dataset, and export format.
  2. Correlate export timestamps in Tempo to check whether requests originate from a scheduled batch job or anomalous user sessions.
  3. Confirm whether export rate limits and row/size caps are active on the service.
- **Mitigation**:
  - If unauthorized exfiltration is suspected: revoke the compromised session/API token immediately and preserve immutable audit logs for incident forensics.
  - If caused by a misconfigured automation or client loop: throttle the caller or temporarily restrict bulk export endpoints via feature flag or ingress rate limit.

---

<a id="featureflagkillswitchactive"></a>
### `FeatureFlagKillSwitchActive`
- **Severity**: `warning` (Slack Alert / Release Verification)
- **Condition**: A critical feature flag (`feature_flag_critical == 1`) has remained globally disabled (`feature_flag_enabled == 0`) for more than 15 minutes (`max by (service, flag_key) (feature_flag_enabled == 0 and on(service, flag_key) feature_flag_critical == 1)`).
- **Target SLA / Security Impact**: Extended degradation of a critical user or platform capability after an emergency kill-switch activation or forgotten maintenance toggle.
- **Triage Steps**:
  1. Identify the disabled `flag_key` and `service` from alert labels and check the active incident channel or feature-flag audit trail for who toggled it and why.
  2. Verify whether the underlying fault that prompted the kill-switch has been resolved and confirm downstream dependency health on [Platform Overview](http://localhost:3000/d/platform-overview).
- **Mitigation**:
  - If the kill-switch was triggered intentionally during an ongoing incident: document the active mitigation in the incident timeline and silence the alert for the bounded maintenance window.
  - If the root cause is fixed or the flag was disabled accidentally: re-enable `flag_key` gradually (canary/percentage rollout) while monitoring error rates and latency.

---

<a id="longrunningimpersonationsession"></a>
### `LongRunningImpersonationSession`
- **Severity**: `critical` (Immediate Security Page)
- **Condition**: Maximum active privileged support impersonation session age exceeds `3600` seconds (`1` hour) for more than 5 minutes (`max by (service) (impersonation_session_age_seconds) > 3600`). Aggregated strictly by `service` — never attach unbounded `session_id` labels to Prometheus gauges.
- **Target SLA / Security Impact**: Security and compliance violation; privileged impersonation tokens must be short-lived and time-bounded to limit blast radius and maintain least-privilege audit controls.
- **Triage Steps**:
  1. Query Loki audit logs for `{service="$service"} |~ "impersonation"` to identify the exact `session_id`, operator ID, target account/tenant, session start time, and ticket justification.
  2. Check whether the session expiry sweeper or token TTL enforcement job is failing or stalled.
- **Mitigation**:
  - Force-revoke the overdue impersonation session immediately through the admin session revocation endpoint or token store.
  - Verify server-side hard TTL (`<= 3600s`) enforcement and alert the security team if an unauthorized or unrevoked session persisted past expiry.

---

<a id="serverlessdbpoolsaturationhigh"></a>
### `ServerlessDBPoolSaturationHigh`
- **Severity**: `warning` (Slack Alert / Capacity Investigation; inhibited by `ServerlessDBPoolWaitLatencyHigh` via `alert_group: serverless_db_pool`)
- **Condition**: Low-`MaxConns` (`1 < max_conns <= 10`) serverless or PgBouncer transaction-mode pool utilization exceeds `85%` (`(pgxpool_acquired_conns / (pgxpool_max_conns > 1)) > 0.85 and pgxpool_max_conns > 0 and pgxpool_max_conns <= 10`, with canonical `db_pool_checked_out` / `db_pool_max_open` fallback for parity with `database-pool-storage.json`) for more than 5 minutes. Explicitly guards `> 0` (preventing zero-capacity false fires) and `> 1` (preventing 1-connection pool false saturation).
- **Target SLA Impact**: Low-concurrency connection pools saturate quickly under modest request bursts; leaving less than 15% headroom risks immediate request queuing and HTTP 503/504 timeouts.
- **Triage Steps**:
  1. Open [Database Pool, Storage Capacity & Object Storage](http://localhost:3000/d/database-pool-storage) and inspect Tempo traces for slow SQL spans or transactions held open across external I/O calls.
  2. Verify active queries and `idle in transaction` sessions in PostgreSQL (`pg_stat_activity`) and check PgBouncer pool wait queues.
- **Mitigation**:
  - Shorten transaction scopes (never hold a DB connection open across outbound HTTP calls) and enforce strict per-query context deadlines.
  - Tune `MaxConns` per worker/function replica and horizontal concurrency limits within the upstream serverless/PgBouncer connection budget.

---

<a id="serverlessdbpoolwaitlatencyhigh"></a>
### `ServerlessDBPoolWaitLatencyHigh`
- **Severity**: `critical` (Immediate Page; inhibits `ServerlessDBPoolSaturationHigh` via `alert_group: serverless_db_pool`)
- **Condition**: Empty connection-pool acquire wait rate exceeds `1/sec` (`rate(pgxpool_empty_acquire_count_total[5m]) > 1`) while low-`MaxConns` (`0 < max_conns <= 10`) serverless pool utilization exceeds `80%` (`(pgxpool_acquired_conns / (pgxpool_max_conns > 0)) > 0.80 and pgxpool_max_conns > 0 and pgxpool_max_conns <= 10`, with canonical `db_pool_checked_out` / `db_pool_max_open` fallback) for more than 5 minutes.
- **Target SLA Impact**: Active connection-starvation queuing on serverless/transaction-mode database pools, directly driving tail-latency spikes (`HighLatencyP99`) and request timeouts (`HTTPRequestTimeoutSpike`).
- **Triage Steps**:
  1. Inspect Tempo traces for requests spending significant duration waiting to acquire a `pgxpool` connection before SQL execution begins.
  2. Check PostgreSQL lock contention (`pg_locks`, `pg_stat_activity` waiting queries) and upstream connection pooler saturation.
  3. Correlate with inbound traffic spikes or recent deployments introducing N+1 queries or missing indexes.
- **Mitigation**:
  - Terminate blocking long-running queries/locks and roll back any recent release introducing unindexed queries or leaked transactions.
  - Apply edge concurrency shedding/rate limiting or increase PgBouncer/serverless pool capacity to drain the acquire wait queue and restore headroom (< 70%).
