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
- **Condition**: HTTP 5xx error rate exceeds 1% (`> 0.01`) over a 5-minute rolling window (`rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.01`).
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
- **Condition**: P99 response duration exceeds 1.0 second over 5 minutes (`histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)) > 1.0`).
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
- **Condition**: Asynchronous worker pool queue depth exceeds 85% of capacity (`app_workerpool_queue_depth / app_workerpool_queue_capacity > 0.85`).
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
- **Severity**: `warning` (Slack Alert / Investigation)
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
- **Condition**: Outbound HTTP client 5xx or transport error rate exceeds `5%` (`> 0.05`) over 5 minutes for more than 2 minutes (`sum(rate(http_client_requests_total{status=~"5..|error"}[5m])) by (service, target) / sum(rate(http_client_requests_total[5m])) by (service, target) > 0.05`).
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
- **Condition**: Inbound HTTP `504 Gateway Timeout` rate exceeds `1%` (`> 0.01`) over 5 minutes for more than 2 minutes (`sum(rate(http_requests_total{status="504"}[5m])) by (service, instance) / sum(rate(http_requests_total[5m])) by (service, instance) > 0.01`).
- **Target SLA Impact**: Direct availability error budget burn; clients experiencing timed-out requests enforced by `ginmw.Timeout` or upstream ingress proxies.
- **Triage Steps**:
  1. Open [Microservice Golden Signals](http://localhost:3000/d/microservice-golden-signals) and [Microservice APM](http://localhost:3000/d/microservice-apm) to correlate P99 latency spikes with HTTP 504 counts.
  2. Inspect Tempo distributed traces for spans hitting the request timeout boundary (`context deadline exceeded`) to isolate slow SQL queries, lock contention, or stalled outbound HTTP calls.
  3. Query Loki logs for `{service="$service"} |= "504" or |= "deadline exceeded"` and click through via `trace_id`.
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
- **Condition**: Client-observed API 5xx error ratio exceeds `2%` (`0.02`) over 5 minutes (`sum(rate(rum_api_requests_total{status_class="5xx"}[5m])) by (service_name) / sum(rate(rum_api_requests_total[5m])) by (service_name) > 0.02`).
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
