---
applyTo: ".github/workflows/**"
---

# GitHub Actions Workflow Hardening Instructions

These rules apply to every workflow under `.github/workflows/**` and are verified by `./scripts/module_agent_review.sh`, OpenSSF Scorecard, CodeQL, and `yamllint`.

## Supply-Chain Pinning & Runtime

- Pin **every** `uses:` action reference to an immutable **40-character commit SHA** with a trailing `# vX.Y.Z` version comment (for example, `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1`).
- Set `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24: true` in workflow-level `env:` on every `.github/workflows/*.yml` file (enforced by `./scripts/module_agent_review.sh`).
- Pass `persist-credentials: false` on `actions/checkout` whenever git push is not required.
- Verify checksums (SHA-256) before executing any downloaded release binary.

## Least-Privilege Permissions & Concurrency

- Declare restrictive top-level `permissions:` (`contents: read` by default) and elevate permissions only on the specific job that needs them (such as `issues: write` or `pull-requests: write`).
- Define explicit `concurrency:` groups and `timeout-minutes:` on automation jobs to prevent runaway runs and race conditions.

## Fork-Safety & Script-Injection Prevention (CVE-2026-54316)

- **Never** interpolate untrusted GitHub contexts (`${{ github.event.* }}`, `${{ github.head_ref }}`, `${{ inputs.* }}`) directly inside `run:` shell or inline Python scripts. Always pass values through `env:` variables and validate inputs strictly before use.
- **Never** check out untrusted PR or fork head commits in privileged `issue_comment` or `pull_request_target` workflows. When read-only repository instructions are needed, check out trusted `main` only (`ref: main`, `persist-credentials: false`) and inspect PR metadata/diffs via read-only `gh api` calls.
- Gate maintainer-triggered comment workflows on both `author_association` (`OWNER`, `MEMBER`, `COLLABORATOR`) and live `gh api repos/${GITHUB_REPOSITORY}/collaborators/${ACTOR}/permission` verification (`admin` or `write`).
- Wrap untrusted PR titles, descriptions, comments, and diffs in explicit `<UNTRUSTED_PR_DATA>...</UNTRUSTED_PR_DATA>` delimiters when passing them to an LLM, and never allow AI workflows to approve or merge PRs.

## YAML & Shell Hygiene

- Ensure every workflow parses cleanly with `yaml.safe_load` and passes `python3 -m yamllint .` (2-space indentation, lines `<= 250` chars, zero trailing whitespace, single trailing newline).
- Keep shell blocks `set -euo pipefail` and Bash 3.2 compatible where shared with repository scripts.
