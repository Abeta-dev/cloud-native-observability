---
applyTo: "**/*.go"
---

# Go Development Instructions (`cloud-native-observability`)

These rules apply to all Go code in this repository (including `deploy/docker-compose/demo-app`, Go `1.26.0`).

## Standard-Library Isolation & Dependencies

- Keep `deploy/docker-compose/demo-app` **100% pure Go standard library** with zero external `require` directives and no non-empty `go.sum`.
- Verify zero external dependencies with `./scripts/check_leaf_imports.sh`.

## Testing, Concurrency & Formatting

- Every change must pass `gofmt -l .` (clean), `go vet ./...`, and `go test -race -cover ./...` inside `deploy/docker-compose/demo-app`.
- Maintain **`100.0%` statement coverage** across `deploy/docker-compose/demo-app` — enforced by `./scripts/check_version.sh` and `./scripts/module_agent_review.sh`.
- Guard shared state with `sync.Mutex`, `sync/atomic`, or bounded channels; ensure background goroutines (such as circuit-breaker watchdogs) terminate cleanly on context cancellation with zero leaks or data races.
- Never silently swallow errors or leave untestable dead branches.

## Telemetry, OTLP & Cardinality Hygiene

- Export structured OTLP HTTP logs and trace spans to the OpenTelemetry Collector (`:4318`) with W3C `trace_id` / `span_id` correlation fields.
- Keep Prometheus `/metrics` labels strictly low-cardinality (normalized route templates, status classes, service names — never raw user IDs, request IDs, or unbounded URLs).
- Keep metric names synchronized with the exported catalog in `scripts/check_version.sh` and `docs/CODEGRAPH.md`.
- When adding, renaming, or moving symbols in `deploy/docker-compose/demo-app/main.go`, update `file:line` coordinates in `docs/CODEGRAPH.md`.

## Deprecation & Security Rules

- Any deprecated exported Go symbol must follow the strict `N + 2` minor-release format verified by `./scripts/check_deprecation.sh`:
  `// Deprecated: Since vX.Y.Z (remove in >= vA.B.C). Use <Replacement> instead.`
- Never hardcode credentials, tokens, private keys, or non-local connection strings in code or tests (`./scripts/check_secrets.sh`).
- Never embed machine-specific or home-directory filesystem paths (`./scripts/check_docs_guardrails.sh`).
