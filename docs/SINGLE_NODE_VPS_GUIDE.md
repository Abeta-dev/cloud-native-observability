# Single-Node Host-Loopback VPS LGTM Guide

Production-hardened deployment blueprint for running the full **OpenTelemetry + LGTM** (`Loki`, `Grafana`, `Tempo`, `Prometheus`, `Alertmanager`, `node-exporter`) observability stack on a single `linux/arm64` or `linux/amd64` Virtual Private Server (VPS) with strict `127.0.0.1` host-loopback isolation and a bounded **~2.06 GiB (2,112 MiB)** container memory budget.

> **Compose Manifest**: [`deploy/docker-compose/docker-compose.single-node.yml`](../deploy/docker-compose/docker-compose.single-node.yml)
> **Architecture Decision Record**: [`docs/adr/0004-single-node-host-loopback-lgtm.md`](adr/0004-single-node-host-loopback-lgtm.md)

---

## 1. Architecture & Container Memory Budget

Every service runs with `network_mode: host` and binds exclusively to `127.0.0.1`. Zero telemetry ports are published on public interfaces (`0.0.0.0`), every container drops all Linux capabilities (`cap_drop: ["ALL"]`, `no-new-privileges:true`), disables phone-home usage reporting (Loki, Tempo, Grafana), pins internal gossip (`memberlist`) to `127.0.0.1`, and enforces explicit CPU & memory ceilings (`deploy.resources.limits`) to protect co-located application workloads from resource contention.

| Service | Multi-Arch Image (`arm64` / `amd64`) | Loopback Binding (`127.0.0.1`) | Retention / Storage Cap | Hard Memory Cap |
| :--- | :--- | :--- | :--- | :---: |
| **OTel Collector** | `otel/opentelemetry-collector-contrib:0.119.0` | `:4317` (gRPC), `:4318` (HTTP), `:8888`, `:8889`, `:8890`, `:13133` | Pass-through (`memory_limiter` `192 MiB`, `transform/pii_redaction`) | `256 MiB` |
| **Prometheus** | `prom/prometheus:v2.55.1` | `:9090` | `15d` / `2 GB` TSDB cap | `512 MiB` |
| **Loki** | `grafana/loki:3.4.2` | `:3100` (HTTP), `:9096` (gRPC) | `14d` (`336h`) TSDB `v13` | `384 MiB` |
| **Tempo** | `grafana/tempo:2.7.2` | `:3200` (HTTP), `:4320`/`:4321` (OTLP), `:9095` | `7d` (`168h`) local blocks | `384 MiB` |
| **Alertmanager** | `prom/alertmanager:v0.28.1` | `:9093` (gossip disabled) | Persistent volume | `128 MiB` |
| **Grafana** | `grafana/grafana:11.6.16` | `:3000` (subpath `/obs/`) | SQLite persistent volume | `384 MiB` |
| **Node Exporter** | `prom/node-exporter:v1.9.1` | `:9100` (read-only host mounts) | Stateless | `64 MiB` |
| **Total** | **7 Services** | **100% Loopback-Only** | **Bounded Local Disk** | **`2,112 MiB` (~2.06 GiB)** |

### Port Separation Under `network_mode: host`

Because all 7 containers share the host loopback namespace, Tempo's OTLP receivers are shifted to `127.0.0.1:4320` (gRPC) and `127.0.0.1:4321` (HTTP) in [`deploy/docker-compose/single-node/tempo-config.yml`](../deploy/docker-compose/single-node/tempo-config.yml), leaving canonical OTLP ports `127.0.0.1:4317` and `127.0.0.1:4318` dedicated to the OpenTelemetry Collector gateway ([`deploy/docker-compose/single-node/otel-collector-config.yml`](../deploy/docker-compose/single-node/otel-collector-config.yml)).

---

## 2. Security Model: Loopback-Only + Reverse-Proxy `forward_auth` SSO

1. **Zero Public Telemetry Ports**: Prometheus (`:9090`), Loki (`:3100`), Tempo (`:3200`), Alertmanager (`:9093`), OTel Collector (`:4317`/`:4318`/`:8889`/`:8890`), Node Exporter (`:9100`), reverse-proxy metrics (`:2019`), and Grafana (`:3000`) bind strictly to `127.0.0.1`. Host firewall rules only permit inbound `80`/`443` to the edge reverse proxy.
2. **Zero Static Grafana Passwords**: Grafana runs with Auth-Proxy SSO enabled, strict loopback peer whitelisting, and all local login paths disabled:
   - `GF_AUTH_PROXY_ENABLED=true`
   - `GF_AUTH_PROXY_HEADER_NAME=X-WEBAUTH-USER`
   - `GF_AUTH_PROXY_HEADER_PROPERTY=username`
   - `GF_AUTH_PROXY_WHITELIST=127.0.0.1,::1`
   - `GF_AUTH_PROXY_HEADERS=Email:X-WEBAUTH-EMAIL Role:X-WEBAUTH-ROLE`
   - `GF_AUTH_PROXY_ENABLE_LOGIN_TOKEN=false`
   - `GF_AUTH_DISABLE_LOGIN_FORM=true`
   - `GF_AUTH_BASIC_ENABLED=false`
   - `GF_AUTH_ANONYMOUS_ENABLED=false`
3. **Mandatory Client Header Stripping (`X-WEBAUTH-*`)**: Because Grafana trusts the identity headers injected by the reverse proxy, the reverse proxy **MUST** strip any client-supplied `X-WEBAUTH-*` headers on every inbound request before executing `forward_auth`. Failure to strip client headers allows identity spoofing.

### Reverse-Proxy Example: Caddy `forward_auth`

```caddyfile
{
    # Expose Caddy admin/Prometheus metrics strictly on loopback (scraped by Prometheus edge-proxy job)
    admin 127.0.0.1:2019
    metrics
}

obs.example.com {
    redir /obs /obs/ permanent

    handle /obs/* {
        # 1. Strip any client-supplied Grafana Auth-Proxy headers BEFORE auth verification
        request_header -X-WEBAUTH-USER
        request_header -X-WEBAUTH-EMAIL
        request_header -X-WEBAUTH-ROLE

        # 2. Verify operator session via identity gateway (returns 200 + trusted X-WEBAUTH-* headers)
        forward_auth http://127.0.0.1:8080 {
            uri /internal/auth/verify
            copy_headers X-WEBAUTH-USER X-WEBAUTH-EMAIL X-WEBAUTH-ROLE
        }

        # 3. Proxy authenticated traffic to loopback-only Grafana serving /obs/
        # Caddy preserves the original Host header by default (required for Grafana Live Origin checks)
        reverse_proxy http://127.0.0.1:3000
    }
}
```

### Reverse-Proxy Example: NGINX `auth_request`

```nginx
location = /obs {
    return 301 /obs/;
}

location /obs/ {
    # 1. Explicitly clear any client-supplied Auth-Proxy headers
    proxy_set_header X-WEBAUTH-USER "";
    proxy_set_header X-WEBAUTH-EMAIL "";
    proxy_set_header X-WEBAUTH-ROLE "";

    # 2. Subrequest to identity verification service
    auth_request /_auth_verify;
    auth_request_set $auth_user  $upstream_http_x_webauth_user;
    auth_request_set $auth_email $upstream_http_x_webauth_email;
    auth_request_set $auth_role  $upstream_http_x_webauth_role;

    # 3. Forward verified identity headers and WebSocket upgrades to loopback Grafana
    proxy_http_version 1.1;
    proxy_set_header X-WEBAUTH-USER    $auth_user;
    proxy_set_header X-WEBAUTH-EMAIL   $auth_email;
    proxy_set_header X-WEBAUTH-ROLE    $auth_role;
    proxy_set_header Host              $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Upgrade           $http_upgrade;
    proxy_set_header Connection        $http_connection;
    proxy_pass http://127.0.0.1:3000;
}

location = /_auth_verify {
    internal;
    proxy_pass http://127.0.0.1:8080/internal/auth/verify;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
    proxy_set_header X-Original-URI $request_uri;
}
```

---

## 3. Deployment & Operations

### Starting the Stack

```bash
export GRAFANA_DOMAIN="obs.example.com"
export GRAFANA_ROOT_URL="https://obs.example.com/obs/"

docker compose -f deploy/docker-compose/docker-compose.single-node.yml pull
docker compose -f deploy/docker-compose/docker-compose.single-node.yml up -d
```

### Pointing Host-Local Applications at Loopback OTLP

Configure co-located Go or polyglot services on the same host to emit OTLP traces and logs to loopback and expose `/metrics` on loopback only:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:4318
METRICS_LISTEN_ADDR=127.0.0.1:8080
```

### Loopback Health Checks & Hot Reloads

```bash
# Verify every loopback service endpoint on the VPS host
curl -fsS http://127.0.0.1:9090/-/healthy && echo " prometheus OK"
curl -fsS http://127.0.0.1:3100/ready && echo " loki OK"
curl -fsS http://127.0.0.1:3200/ready && echo " tempo OK"
curl -fsS http://127.0.0.1:9093/-/healthy && echo " alertmanager OK"
curl -fsS http://127.0.0.1:3000/obs/api/health && echo " grafana OK"
curl -fsS http://127.0.0.1:13133/ && echo " otel-collector OK"
curl -fsS http://127.0.0.1:9100/metrics | head -n 1 && echo " node-exporter OK"

# Hot-reload Prometheus or Alertmanager rules without restarting containers
curl -fsS -X POST http://127.0.0.1:9090/-/reload
curl -fsS -X POST http://127.0.0.1:9093/-/reload
```

### Provisioned Dashboards & Alert Suites

This single-node profile automatically provisions all 9 Grafana dashboards under `deploy/docker-compose/grafana/dashboards/`, including:
- **Go Runtime, Workers & Cache** (`go-runtime-workers-cache.json`)
- **Database Pool & Storage Capacity** (`database-pool-storage.json`)
- **VPS Host & Reverse-Proxy Edge** (`vps-host-edge-proxy.json`)

Prometheus evaluates all 5 alert rule suites (`alerts.yml`, `alerts-rum.yml`, `alerts-outbox-cdc.yml`, `alerts-infra-runtime.yml`, and `alerts-compliance-security.yml`) against the loopback scrape targets (`127.0.0.1:8080`, `127.0.0.1:9100`, `127.0.0.1:2019`, and the LGTM stack itself).
