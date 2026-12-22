---
applyTo: "{README.md,AGENTS.md,ARCHITECTURE.md,CHANGELOG.md,SECURITY.md,CONTRIBUTING.md,llms.txt,docs/**,skills/**}"
---

# Documentation, `llms.txt`, Skills & Portal Instructions

These rules apply to all repository documentation, AI context manifests, skills, and the GitHub Pages portal (`docs/index.html`).

## Synchronization & Version Lock-Step

- Keep `llms.txt` and `docs/llms.txt` **byte-for-byte identical** (`cmp -s llms.txt docs/llms.txt`).
- Do **not** bump the repository version unless explicitly preparing a release. Keep canonical version references (`v0.7.2`) synchronized across `CHANGELOG.md`, `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `Makefile`, `.github/copilot-instructions.md`, `.github/module-agents.json`, `llms.txt`, `docs/llms.txt`, `docs/index.html`, `docs/CODEGRAPH.md`, `docs/FLOWS.md`, `docs/VERSIONING.md`, and `skills/*/SKILL.md`.
- In `AGENTS.md` and `skills/*/SKILL.md`, avoid embedding unrelated third-party `vX.Y.Z` SemVer strings that conflict with `./scripts/check_version.sh` version-parity scanning.
- Keep `SECURITY.md` aligned with the active minor release series (`0.7.x` marked `Active / Current`).
- Maintain single-version consistency when referencing companion Abeta repositories (`go-libs v0.10.0`, `go-fintech-india v0.9.0`, `go-app-kit v0.10.0`, `cloud-native-observability v0.7.2`) across `docs/index.html`, `README.md`, `AGENTS.md`, `llms.txt`, and `docs/llms.txt`.

## Truthfulness, Grounding & Path Hygiene

- Preserve the mandatory 6-step grounding order (`AGENTS.md` -> `ARCHITECTURE.md` -> `docs/FLOWS.md` -> `skills/<domain>/SKILL.md` -> `docs/CODEGRAPH.md` & `llms.txt` -> targeted source reads).
- Never introduce unverified claims, phantom services (do not claim Mimir in base documentation outside `docs/CLUSTERED_OBSERVABILITY.md`), fake metrics, unmeasured recovery-time guarantees, or `zero-trust secrets` superlatives.
- Keep every tracked document 100% **local-path-agnostic** (zero hardcoded macOS, Linux, or Windows user home-directory paths; enforced by `./scripts/check_docs_guardrails.sh`).
- Keep `docs/CODEGRAPH.md` updated whenever `demo-app` symbols, the 9 Grafana dashboards, the 5 Prometheus alert files, single-node VPS docs (`docs/SINGLE_NODE_VPS_GUIDE.md`, `docs/adr/0004-single-node-host-loopback-lgtm.md`), ArgoCD apps, or Terraform modules change.
- Ensure every `skills/<name>/SKILL.md` has valid YAML frontmatter (`name` matching folder name, non-empty `description`) and is listed in the `AGENTS.md` Skill Routing Table.

## Interactive Docs Portal (`docs/index.html`) & `/impeccable`

- Preserve the semantic `<main>` landmark, semantic CSS custom properties (`--*`), grounding links (`AGENTS.md`, `FLOWS.md`, `CODEGRAPH.md`, `llms.txt`), and canonical lowercase `abeta-dev` links.
- Run `impeccable detect --json docs/index.html` and confirm zero anti-patterns (`[]`).

## Required Verification

```bash
./scripts/check_docs_guardrails.sh
./scripts/check_version.sh
impeccable detect --json docs/index.html
```
