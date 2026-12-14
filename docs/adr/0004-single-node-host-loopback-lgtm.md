# ADR 0004: Single-Node Host-Loopback VPS LGTM Profile & Auth-Proxy SSO

- **Status**: Accepted
- **Date**: 2026-12-14
- **Deciders**: SRE Architecture Team, Observability Platform Guild
- **Consulted**: Security Engineering, Infrastructure Operations

---

## Context and Problem Statement

While Kubernetes GitOps (`deploy/kubernetes/`) and Terraform IaC (`deploy/terraform/`) target multi-node cloud clusters, many production edge deployments, early-stage SaaS stacks, and dedicated bare-metal/VPS workloads run on a single `linux/arm64` or `linux/amd64` host (typically 4–16 GiB RAM).

Running the default local developer sandbox (`deploy/docker-compose/docker-compose.yml`) directly on a public VPS introduces four production hazards:
1. **Unintended Public Port Exposure**: Docker bridge port publishing (`"9090:9090"`, `"3000:3000"`) bypasses standard `ufw`/`INPUT` host firewall chains on Linux via Docker's `DOCKER-USER` NAT rules, risking public exposure of Prometheus, Loki, Tempo, and Grafana.
2. **Static Default Credentials**: The developer sandbox enables anonymous admin access and static `admin:admin` passwords, which are unacceptable on internet-facing hosts.
3. **Unbounded Memory & Disk Growth**: Without explicit container memory limits and TSDB/Loki/Tempo retention ceilings, telemetry backends can trigger host-level OOM kills that take down primary application services.
4. **Loopback Scraping Friction**: Hardened host applications bind `/metrics` exclusively to `127.0.0.1` so metrics cannot be scraped externally; a bridged Prometheus container cannot reach host `127.0.0.1` without workarounds (`host.docker.internal` or host gateway firewall openings).

## Decision Drivers

- **Defense-in-Depth Network Isolation**: Zero telemetry ports reachable on any non-loopback network interface.
- **Zero Static Grafana Passwords**: Authenticate operators exclusively through an upstream identity gateway (`forward_auth` / `auth_request`) with strict header stripping.
- **Deterministic Resource Footprint**: Cap the entire 7-service LGTM + OTel + `node-exporter` footprint to ~2 GiB RAM (`2,112 MiB`) and bounded disk retention.
- **Multi-Architecture Portability**: Identical Compose manifest across `linux/arm64` and `linux/amd64` Linux hosts.

## Considered Options

1. **Option 1: Docker Bridge Network with `127.0.0.1:<port>:<port>` Published Bindings**
   - Prevents public port exposure, but still prevents Prometheus from scraping host-loopback (`127.0.0.1`) systemd services without exposing metrics on `docker0` bridge IPs.
2. **Option 2: Private Mesh VPN Sidecar (WireGuard / Tailscale) per Telemetry Service**
   - Strong network boundary, but adds operational key management and extra sidecar RAM overhead on constrained single-node hosts.
3. **Option 3: `network_mode: host` with Strict `127.0.0.1` Listeners, Container Memory Caps, and Reverse-Proxy `forward_auth` Grafana Auth-Proxy SSO**
   - Eliminates `docker0` NAT exposure entirely, lets Prometheus scrape host-loopback services directly, enforces explicit RAM/retention bounds, and delegates Grafana authentication to an upstream reverse proxy with `X-WEBAUTH-*` header sanitization.

## Decision Outcome

**Chosen Option: Option 3 (`deploy/docker-compose/docker-compose.single-node.yml` + `deploy/docker-compose/single-node/`).**

### 1. Strict `127.0.0.1` Host-Loopback Topology & Port Allocation

Every container uses `network_mode: host` and explicitly binds to `127.0.0.1`:
- **OTel Collector**: `127.0.0.1:{4317,4318,8888,8889,13133}` (`memory_limiter` capped at `192 MiB` inside a `256 MiB` container limit).
- **Tempo**: `127.0.0.1:{3200,4320,4321,9095}` (`memberlist` pinned to `127.0.0.1:7946`, `usage_report.reporting_enabled: false`) — OTLP receivers relocated from `4317/4318` to `4320/4321` to prevent port collisions with OTel Collector on the shared host loopback interface.
- **Loki**: `127.0.0.1:{3100,9096}` (`memberlist` pinned to `127.0.0.1:7947`, `analytics.reporting_enabled: false`) with TSDB `v13`, structured metadata enabled, and `336h` (14d) compactor retention.
- **Prometheus**: `127.0.0.1:9090` with `15d` time retention and `2GB` TSDB size ceiling.
- **Alertmanager**: `127.0.0.1:9093` with `--cluster.listen-address=` (disabling unnecessary HA gossip socket on single-node hosts).
- **Grafana**: `127.0.0.1:3000` serving subpath `/obs/`.
- **Node Exporter**: `127.0.0.1:9100` with read-only host mounts (`/:/host:ro,rslave`) and `pid: host`.

### 2. Bounded 2,112 MiB (~2.06 GiB) Container Memory Budget & Least-Privilege Hardening

Each container drops all Linux capabilities (`cap_drop: ["ALL"]`), sets `security_opt: ["no-new-privileges:true"]` (plus `read_only: true` on stateless `otel-collector` and `node-exporter`), and enforces explicit CPU and memory caps under `deploy.resources.limits`:
- `prometheus`: `1.00` CPU / `512m`
- `loki`: `0.75` CPU / `384m`
- `tempo`: `0.75` CPU / `384m`
- `grafana`: `0.50` CPU / `384m`
- `otel-collector`: `0.50` CPU / `256m`
- `alertmanager`: `0.25` CPU / `128m`
- `node-exporter`: `0.25` CPU / `64m`

### 3. Reverse-Proxy `forward_auth` Grafana Auth-Proxy SSO

Grafana disables all built-in authentication (`GF_AUTH_DISABLE_LOGIN_FORM=true`, `GF_AUTH_BASIC_ENABLED=false`, `GF_AUTH_ANONYMOUS_ENABLED=false`, `GF_AUTH_PROXY_ENABLE_LOGIN_TOKEN=false`) and enables Auth-Proxy restricted strictly to loopback peers (`GF_AUTH_PROXY_ENABLED=true`, `GF_AUTH_PROXY_WHITELIST=127.0.0.1,::1`, `GF_AUTH_PROXY_HEADER_NAME=X-WEBAUTH-USER`, `GF_AUTH_PROXY_HEADER_PROPERTY=username`, `GF_AUTH_PROXY_HEADERS=Email:X-WEBAUTH-EMAIL Role:X-WEBAUTH-ROLE`). Operators MUST configure the fronting reverse proxy (Caddy/NGINX) to strip all client-supplied `X-WEBAUTH-*` headers before calling `forward_auth`.

## Consequences

### Positive
- **Zero Public Attack Surface**: Telemetry backends and metrics endpoints are unreachable from external networks regardless of container bridge NAT behavior.
- **Zero Static Credentials**: Eliminates leaked or brute-forced Grafana passwords by inheriting short-lived SSO sessions from the edge identity gateway.
- **Predictable Resource Utilization**: Hard memory ceilings (`~2.06 GiB`) and bounded TSDB/Loki/Tempo retention prevent telemetry spikes from starving primary host workloads.
- **Direct Host & Edge Observability**: Prometheus natively scrapes host-local services, `node-exporter`, and reverse-proxy metrics on `127.0.0.1`.

### Negative / Trade-offs
- **Single-Host Availability**: Single-node deployment does not survive full VPS hardware loss; high-availability multi-tenant clusters should use the Kubernetes GitOps stack (`deploy/kubernetes/` and `docs/CLUSTERED_OBSERVABILITY.md`).
- **Reverse-Proxy Coupling**: External Grafana access requires a properly configured fronting reverse proxy that enforces header stripping (`X-WEBAUTH-*`); misconfigured proxies without header stripping introduce authentication bypass risk.
- **Linux Host Networking Dependency**: `network_mode: host` with `/:/host:ro,rslave` targets Linux VPS hosts; local macOS/Windows development should continue using the bridged sandbox (`deploy/docker-compose/docker-compose.yml`).
