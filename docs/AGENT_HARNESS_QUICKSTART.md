# Agent Harness Quickstart — rhel-devops-skills-cli

A short orientation for a new human contributor or agent starting work on this
repository. Read this file first, then `AGENTS.md`, then the relevant skill(s).

---

## Recommended Read Order

1. **This file** — orientation and navigation map
2. **`AGENTS.md`** (repo root) — project description, entry points, approval
   gates, maintainer rules, known drift
3. **`skills/<name>/SKILL.md`** — the skill relevant to your task (see index below)
4. **`CONTRIBUTING.md`** — contribution process and code style
5. **`docs/adrs/`** — architecture decisions (21 ADRs) explaining why things are structured as they are

---

## What This Repo Does

This is a Bash CLI installer. Its job is to fetch documentation from upstream
DevOps tool repositories, assemble it into `SKILL.md` packages, and copy those
packages into whichever AI IDE paths are present on the user's machine.

> Entry point: `install.sh`. Source of truth for all CLI commands: `install.sh:usage()`.

The repo itself ships 17 skill packages under `skills/`. When a user runs
`./install.sh install`, those packages land in `~/.claude/skills/`,
`~/.cursor/skills/`, and/or `~/.agents/skills/` on their machine — not inside
this repo.

---

## Project Entry Points

| What you want | Command | Notes |
|---|---|---|
| See all CLI options | `bash install.sh help` | Safe, read-only |
| See all 17 available skills | `bash install.sh available` | Safe, read-only |
| Run the test suite | `bash tests/run-all.sh` | Safe, read-only |
| Lint shell scripts | `shellcheck -x install.sh` | Safe, read-only |
| Lint library modules | `shellcheck -x --severity=warning lib/*.sh` | Safe, read-only |

**Approval required** before running `install`, `uninstall`, `update`,
`upgrade-installer`, `scaffold`, or any git push/tag operation. See
`AGENTS.md` → "Approval-Gated Paths" for the full list.

---

## Skill Packages in This Repo

All 17 skills live under `skills/`. Their `SKILL.md` files are the agent skill
definitions; `config.sh` contains the upstream source; `references/` holds
fetched docs.

| Skill directory | Description |
|---|---|
| `skills/agnosticd/` | AgnosticD v2 — Ansible Agnostic Deployer (AWS/Azure/OSP/OCP) |
| `skills/field-sourced-content/` | RHDP Field-Sourced Content Template (GitOps/Helm/Ansible) |
| `skills/patternizer/` | Bootstrap Helm repos into Validated Patterns |
| `skills/showroom/` | RHDP Showroom lab guide and terminal system |
| `skills/student-readiness/` | Verify workshop environments are student-ready |
| `skills/workshop-tester/` | AI-as-student module testing with pass/fail classification |
| `skills/agnosticd-refactor/` | Audit and improve AgnosticD v2 configs against RHDP standards |
| `skills/vp-refactor/` | Audit and improve Validated Pattern repos for tier submission |
| `skills/skill-researcher/` | Resolve open (RESEARCH NEEDED) questions and write findings back |
| `skills/agnosticd-deploy-test/` | End-to-end AgnosticD deployment validation |
| `skills/vp-deploy-test/` | End-to-end Validated Pattern deployment validation |
| `skills/vp-deploy-validator/` | Health check a running Validated Pattern without reinstalling |
| `skills/agnosticd-hub-student/` | Hub+student cluster topology — Showroom hub + per-student SNO |
| `skills/vp-submission/` | VP tier requirements audit and submission guidance |
| `skills/project-onboard/` | Onboard a project from its `onboard.yml` manifest |
| `skills/rhel-devops-auditor/` | RHEL DevOps standards audit with PASS/WARN/FAIL reports |
| `skills/static-validation/` | Offline Helm/Kustomize/AgnosticD lint, schema, policy, secrets scan |

Full descriptions and cross-skill links: `AGENTS.md` → "Skill Index".

The authoritative list of registered skills is `lib/common.sh:ALL_SKILLS`.
A skill directory not in that array is invisible to the installer and verifier.

---

## Key Library Files

| File | Role |
|---|---|
| `lib/common.sh` | Constants, IDE detection, platform detection, skill registry for `ALL_SKILLS` |
| `lib/registry.sh` | JSON registry CRUD (jq with python3 fallback) |
| `lib/fetch-docs.sh` | Clone upstream repos, copy reference docs, check upstream commit hashes |
| `lib/upgrade.sh` | GitHub Releases API check, installer self-upgrade |
| `lib/validate.sh` | Frontmatter validation against agentskills.io spec |
| `lib/scaffold.sh` | Generate project files from `templates/` and skill-local templates |

---

## CI Pipelines

| Workflow | Trigger | What it does |
|---|---|---|
| `.github/workflows/test.yml` | push/PR to `main` (not `docs/**` or `*.md`) | `bash tests/run-all.sh` on ubuntu + macos; ShellCheck on `install.sh` and `lib/*.sh` |
| `.github/workflows/release.yml` | tag push `v*` | Runs tests, creates `.tar.gz` archive, publishes GitHub Release |
| `.github/workflows/deploy-docs.yml` | push to `main` touching `docs/**` | Jekyll build → GitHub Pages |

---

## Known Drift to Be Aware Of

Before acting on any file, check `AGENTS.md` → "Known Drift". Key items:

- `tests/test-scaffold.sh` exists but is **not in `tests/run-all.sh:suites=()`** — scaffold is not tested in CI.
- `static-validation/SKILL.md` body is 545 lines and will trigger a warning from `lib/validate.sh` (threshold: 500 lines).
- `README.md` skill table still lists `onboard`; the installed name is `project-onboard` (`lib/common.sh:ALL_SKILLS`).

> Do not silently correct drift. Flag it and confirm with the maintainer first.

---

## Where Procedure Lives

This quickstart and `AGENTS.md` are orientation only. Step-by-step procedures
are in the skill files:

- Maintainer contribution checklist → `CONTRIBUTING.md`
- Architecture decisions → `docs/adrs/`
- Skill-specific agent instructions → `skills/<name>/SKILL.md`

If you are adding a new skill, follow `CONTRIBUTING.md` "Skill Contribution
Process" and wire the new test file into `tests/run-all.sh:suites=()` before
submitting a PR.
