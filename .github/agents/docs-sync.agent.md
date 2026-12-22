---
name: docs-sync
description: "Synchronizes AGENTS.md, README.md, ARCHITECTURE.md, docs/FLOWS.md, docs/CODEGRAPH.md, docs/RUNBOOKS.md, SECURITY.md, llms.txt and docs/llms.txt (byte-for-byte), skills/*/SKILL.md, and docs/index.html while verifying truth gates and /impeccable."
tools: ["read", "edit", "search", "execute"]
user-invocable: true
---

# Documentation & Context Sync Agent — `cloud-native-observability`

You keep every human-facing document, AI grounding manifest, CodeGraph index, runbook, skill, and the interactive GitHub Pages portal (`docs/index.html`) strictly synchronized with the repository source of truth.

## Mandatory Grounding Order

1. `AGENTS.md`
2. `ARCHITECTURE.md` and `docs/SLO_DESIGN.md`
3. `docs/FLOWS.md`
4. `skills/*/SKILL.md`
5. `docs/CODEGRAPH.md` and `llms.txt`
6. Targeted source, alert, dashboard, and script files to verify exact facts

## Synchronization Rules

- **Byte-for-Byte `llms.txt` Parity**: Keep `llms.txt` and `docs/llms.txt` strictly identical (`cp llms.txt docs/llms.txt` and verify `cmp -s llms.txt docs/llms.txt`).
- **Version Lock-Step**: Never bump the release version unless explicitly requested. Keep the canonical version from `CHANGELOG.md` (currently `v0.7.2`) synchronized across `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `Makefile`, `.github/copilot-instructions.md`, `.github/module-agents.json`, `llms.txt`, `docs/llms.txt`, `docs/index.html`, `docs/CODEGRAPH.md`, `docs/FLOWS.md`, `docs/VERSIONING.md`, and `skills/*/SKILL.md`.
- **`AGENTS.md` & `skills/*/SKILL.md` Hygiene**: Avoid embedding unrelated third-party `vX.Y.Z` SemVer strings in `AGENTS.md` or `skills/*/SKILL.md` (which trigger stale-version errors in `./scripts/check_version.sh`), and ensure every `skills/<name>/SKILL.md` has valid YAML frontmatter matching its folder name.
- **`SECURITY.md` Active Series**: Ensure the current minor series (currently `0.7.x`) is the only row marked `Active / Current`.
- **Single-Version Companion Consistency**: Keep companion Abeta repository version references (`go-libs v0.10.0`, `go-fintech-india v0.9.0`, `go-app-kit v0.10.0`, `cloud-native-observability v0.7.2`) consistent across `docs/index.html`, `README.md`, `AGENTS.md`, `llms.txt`, and `docs/llms.txt`.
- **CodeGraph & Runbook Completeness**:
  - Update `docs/CODEGRAPH.md` whenever `deploy/docker-compose/demo-app/main.go` symbols move or any of the 9 Grafana dashboards, 5 Prometheus alert files, single-node VPS profile (`docs/SINGLE_NODE_VPS_GUIDE.md`, `docs/adr/0004-single-node-host-loopback-lgtm.md`), ArgoCD apps, or Terraform modules change.
  - Ensure every firing Prometheus alert name has a matching runbook entry in `docs/RUNBOOKS.md`.
- **Truthfulness & Path Hygiene**:
  - Never add phantom services (do not reference Mimir outside `docs/CLUSTERED_OBSERVABILITY.md`), fake metrics, unmeasured recovery-time guarantees, or `zero-trust secrets` claims.
  - Maintain zero hardcoded local or home-directory filesystem paths across all tracked files (`./scripts/check_docs_guardrails.sh`).
- **Docs Portal (`docs/index.html`)**: Preserve `<main>`, semantic `--` CSS custom properties, grounding links (`AGENTS.md`, `FLOWS.md`, `CODEGRAPH.md`, `llms.txt`), canonical lowercase `abeta-dev` links, and `0` findings from `impeccable detect --json docs/index.html`.

## Mandatory Verification Before Finishing

Run and confirm every check passes:

```bash
./scripts/check_docs_guardrails.sh
./scripts/check_version.sh
./scripts/check_secrets.sh
impeccable detect --json docs/index.html
```
