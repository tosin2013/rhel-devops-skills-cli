# AGENTS.md — rhel-devops-skills-cli

> Orientation for agents and humans working **on** this repository.
> This file describes the project, the entry points, and the rules.
> Procedure lives in the skills indexed below — this file points at them.

---

## What This Project Is

`rhel-devops-skills-cli` is a Bash CLI that packages and distributes AI agent
skills for RHEL DevOps tooling. The installer (`install.sh`) fetches
documentation from upstream repositories, assembles `SKILL.md` packages that
conform to the [Agent Skills open standard](https://agentskills.io/specification),
and copies them into whichever IDE paths are detected on the user's machine
(`~/.claude/skills/`, `~/.cursor/skills/`, `~/.agents/skills/`).

> Citation: `install.sh` header; `lib/common.sh:INSTALLER_REPO`; `README.md` lines 1–4.

The repo contains 17 skill packages under `skills/<name>/`. Each package has:

- `skills/<name>/SKILL.md` — the agent skill definition (YAML frontmatter + Markdown)
- `skills/<name>/config.sh` — upstream repo URL, branch, doc paths for fetching
- `skills/<name>/references/` — fetched upstream documentation
- `skills/<name>/rules/<name>.mdc` — optional Cursor IDE rules (8 of 17 skills)

> Citation: `CONTRIBUTING.md` "Skill Directory Layout"; `lib/common.sh:ALL_SKILLS`.

---

## Where to Start

All work on this repo flows through the following commands. **Read-only
commands may be run freely. Any command that writes to the host filesystem,
clones an upstream repository, or publishes anything requires explicit approval
— see [Approval-Gated Paths](#approval-gated-paths) below.**

| Command | Purpose | Citation |
|---|---|---|
| `bash install.sh help` | Print full CLI reference | `install.sh:usage()` |
| `bash install.sh available` | List all 17 skills and their upstream repos | `install.sh:do_available()` |
| `bash install.sh list` | Show what is installed on this host | `install.sh:do_list()` |
| `bash install.sh check-updates` | Compare stored doc hashes with upstream heads (read-only network) | `lib/fetch-docs.sh:check_all_updates()` |
| `bash install.sh verify --all` | Validate SKILL.md frontmatter and references/ for every installed skill | `lib/validate.sh:validate_all()` |
| `bash tests/run-all.sh` | Run the four active test suites | `tests/run-all.sh` |
| `shellcheck -x install.sh` | Lint the entry point | `.github/workflows/test.yml:shellcheck` |
| `shellcheck -x --severity=warning lib/*.sh` | Lint library modules | `.github/workflows/test.yml:shellcheck` |

The test suite runs on push/PR to `main` (excluding `docs/**` and `*.md` paths)
and on tag push for release. CI matrix: ubuntu-latest + macos-latest.

> Citation: `.github/workflows/test.yml`; `.github/workflows/release.yml`.

---

## Skill Index

The 17 skills in this repository are listed below. Each row gives the canonical
install path (relative to this repo root), the `name:` and `description:` fields
copied verbatim from the installed `SKILL.md`, and the type of skill.

Skills marked **upstream** clone a third-party repository to populate
`references/` at install time. Skills marked **self-contained** install directly
from local files; `config.sh` has no `UPSTREAM_REPO`.

| Path | name | description | Type |
|---|---|---|---|
| `skills/agnosticd/SKILL.md` | `agnosticd` | AI assistance for AgnosticD v2 — the Ansible Agnostic Deployer for provisioning infrastructure and deploying workloads on AWS, Azure, OpenStack, and OpenShift. Use when working with the agd CLI, catalog items, configs, or deployment workflows. | upstream |
| `skills/field-sourced-content/SKILL.md` | `field-sourced-content` | AI assistance for building RHDP Catalog Items using the Field-Sourced Content Template — a self-service GitOps platform with Helm and Ansible deployment patterns. Use when creating demos or labs for Red Hat Demo Platform. | upstream |
| `skills/patternizer/SKILL.md` | `patternizer` | AI assistance for Patternizer — a CLI tool that bootstraps Git repositories containing Helm charts into ready-to-use Validated Patterns for OpenShift. Use when initializing, upgrading, or working with Validated Patterns. | upstream |
| `skills/showroom/SKILL.md` | `showroom` | AI assistance for Showroom — the RHDP lab guide and terminal system. Use when creating Antora-based lab content, configuring Showroom deployment on OpenShift (terminal types, VNC, multi-user), or integrating Showroom with AgnosticD or Field-Sourced Content. | upstream |
| `skills/student-readiness/SKILL.md` | `student-readiness` | AI assistance for verifying that a deployed workshop or demo environment is ready for students. Use when a developer provides OpenShift credentials or bastion access and asks whether students can start the lab. Adapts to OCP, RHEL VM, AAP, and hybrid AgnosticD environments. | self-contained |
| `skills/workshop-tester/SKILL.md` | `workshop-tester` | AI-as-student module testing — reads a workshop module (AsciiDoc or markdown), executes each student step against a live environment, verifies expected outcomes, classifies failures, and produces a step-by-step pass/fail report. Use when a developer asks to run through, test, or validate workshop exercises. | self-contained |
| `skills/agnosticd-refactor/SKILL.md` | `agnosticd-refactor` | AI assistance for auditing and improving existing AgnosticD v2 configs and workload roles against RHDP best practices. Use when a developer has an existing deployment and wants to improve it, fix validation failures, or prepare it for RHDP submission — not when setting up from scratch. | self-contained |
| `skills/vp-refactor/SKILL.md` | `vp-refactor` | AI assistance for auditing and improving existing Validated Pattern repos against VP Operator requirements and Sandbox/Tested/Maintained tier criteria. Use when a developer has run `patternizer init` and needs to know what to fill in, or when preparing a pattern for tier submission — not when initializing from scratch. | self-contained |
| `skills/skill-researcher/SKILL.md` | `skill-researcher` | AI assistance for resolving open research questions in the skill catalog. Use when a user wants to answer a (RESEARCH NEEDED — RQ-N) question, fetch upstream documentation and write findings permanently into the affected skill files, or propagate research results across multiple skills at once. | self-contained |
| `skills/agnosticd-deploy-test/SKILL.md` | `agnosticd-deploy-test` | AI assistance for validating an AgnosticD v2 deployment end-to-end — verifying provisioning completed cleanly, all workloads are running, agnosticd_user_info data is flowing, and the stop/start/status lifecycle works. Use after agd provision completes, before running student-readiness checks. | self-contained |
| `skills/vp-deploy-test/SKILL.md` | `vp-deploy-test` | AI assistance for validating a Validated Pattern deployment end-to-end — verifying VP Operator installation, ArgoCD Application convergence, secrets delivery via Vault and ESO, and imperative job completion. Use after pattern.sh make install or VP Operator install, before running student-readiness checks. | self-contained |
| `skills/vp-deploy-validator/SKILL.md` | `vp-deploy-validator` | AI assistance for validating the health of an already-running Validated Pattern deployment — checking ArgoCD Application convergence, secrets delivery, and job completion without re-installing. Use when the pattern was deployed by automation or by someone else, or for a pre-demo confidence check on a live deployment. | self-contained |
| `skills/agnosticd-hub-student/SKILL.md` | `agnosticd-hub-student` | AI assistance for architecting, sizing, provisioning, and validating an AgnosticD deployment where Showroom runs on a dedicated hub cluster and students each get their own SNO or compact OpenShift cluster. Covers student count input (default 2), cloud provider quota pre-flight checks for AWS, GCP, and Azure, cross-cluster Showroom terminal configuration, per-student credential data pipeline, and independent hub/student lifecycle operations. | self-contained |
| `skills/vp-submission/SKILL.md` | `vp-submission` | AI assistance for auditing a Validated Pattern against VP tier requirements (Community/Sandbox, Tested, Maintained) and guiding submission to validatedpatterns/docs. Use after vp-deploy-validator reports HEALTHY and the pattern deploys fully without user interaction. | self-contained |
| `skills/project-onboard/SKILL.md` | `project-onboard` | Project onboarding assistant that reads onboard.yml manifests to install prerequisites, configure environments, and validate deployment readiness for AgnosticD workshops, demos, and validated patterns. Use when a user clones a project and asks for help setting up, getting started, or deploying for the first time. | self-contained |
| `skills/rhel-devops-auditor/SKILL.md` | `rhel-devops-auditor` | Audit projects against RHEL DevOps standards — AgnosticD configs, onboard.yml manifests, deployed environments, and project structure. Produces structured PASS/WARN/FAIL reports with prioritized remediation plans containing executable commands. A meta-auditor that dispatches to specific check modules and aggregates findings. | self-contained |
| `skills/static-validation/SKILL.md` | `static-validation` | Offline static validation for Helm, Kustomize, and AgnosticD repos — render manifests, validate against Kubernetes and OpenShift CRD schemas, enforce policies (no privileged pods, resource limits, pinned image tags), scan for committed secrets, and lint YAML/Helm/Ansible. Runs with no cluster credentials as the first rung of the evidence ladder. | self-contained |

> `lib/common.sh:ALL_SKILLS` is the authoritative array. Any skill present in
> `skills/` but absent from `ALL_SKILLS` will not be installed or verified.

---

## Approval-Gated Paths

The operations below mutate the host filesystem, clone external repositories,
or publish artifacts. **Do not invoke any of these without explicit human
approval.** Read-only commands (`help`, `available`, `list`, `check-updates`,
`verify`, `bash tests/run-all.sh`, `shellcheck`) need no approval.

| Operation | Command / Code path | Why gated |
|---|---|---|
| Install skill(s) to host IDE paths | `./install.sh install --skill NAME \| --all` | Writes to `~/.claude/skills/`, `~/.cursor/skills/`, and/or `~/.agents/skills/` |
| Uninstall skill(s) from host | `./install.sh uninstall --skill NAME \| --all` | Deletes files from host IDE paths; irreversible without reinstall |
| Update skill documentation | `./install.sh update --skill NAME \| --all` | Clones upstream repos (network) then overwrites installed `references/` |
| Upgrade the installer itself | `./install.sh upgrade-installer` | Overwrites `install.sh` and all files under `lib/` from GitHub; backs up first but destructive |
| Scaffold a new project | `./install.sh scaffold --type TYPE` | Writes `Makefile`, `bootstrap.sh`, `onboard.yml`, and deploy scripts to the output directory |
| Publish a GitHub Release | push tag `v*` | Triggers `.github/workflows/release.yml`; creates public release artifact |
| Deploy documentation site | push to `main` touching `docs/**` | Triggers `.github/workflows/deploy-docs.yml`; publishes to GitHub Pages |

> Citation: `lib/fetch-docs.sh:fetch_skill_docs()` (clone); `lib/upgrade.sh:upgrade_installer()`
> (overwrite); `lib/scaffold.sh:do_scaffold()` (file writes); `.github/workflows/release.yml`;
> `.github/workflows/deploy-docs.yml`.

---

## Maintainer Rules

These rules are verified against the current repo. Each is cited to its
authoritative source; do not apply a rule without first confirming the cited
file still contains it.

**Contribution process**
- New skills are requested via GitHub Issues using `.github/ISSUE_TEMPLATE/new-skill-request.yml`. A maintainer builds the skill; self-service skill PRs are not the primary path. — `CONTRIBUTING.md`; `docs/adrs/009-community-skill-contributions.md`
- Each PR covers one concern. — `CONTRIBUTING.md` "Pull Request Guidelines"
- Tests must pass before submitting: `bash tests/run-all.sh`. — `CONTRIBUTING.md`; `.github/workflows/test.yml`
- ShellCheck must be clean: `shellcheck -x install.sh`, `shellcheck -x --severity=warning lib/*.sh`. — `CONTRIBUTING.md`; `.github/workflows/test.yml:shellcheck`
- Architectural changes require a new ADR in `docs/adrs/`. — `CONTRIBUTING.md`; `docs/adrs/index.md`
- Cross-tool install must be verified to all three targets (`claude`, `cursor`, `agents`). — `CONTRIBUTING.md`

**Code style**
- Bash 4.4+ features are permitted (associative arrays, `${var,,}`, etc.). — `CONTRIBUTING.md`
- All scripts must begin with `set -euo pipefail`. — `CONTRIBUTING.md`; every file in `lib/`
- Internal functions are prefixed `_name()`; public functions are unprefixed. — `CONTRIBUTING.md`
- JSON operations use `jq` with `python3` as a fallback. — `CONTRIBUTING.md`; `lib/registry.sh`

**Adding a skill — required steps (from tree)**
1. Create `skills/<name>/config.sh`, `SKILL.md`, `references/REFERENCE.md`.
2. Add `<name>` to `lib/common.sh:ALL_SKILLS`. Without this, install and verify will not find the skill.
3. If Cursor rules are needed, add `skills/<name>/rules/<name>.mdc`.
4. Add the skill to `docs/skills/<name>.md` (Jekyll docs page).
5. Run `bash tests/run-all.sh` and ShellCheck. Wire any new test file into `tests/run-all.sh:suites=()`.

> Citations: `lib/common.sh:ALL_SKILLS`; `lib/common.sh:_load_skill_configs()`; `CONTRIBUTING.md`.

---

## Known Drift

These items were observed as inconsistencies between repo files at commit
`dcd6bc9` (2026-10-29). Items 1, 2, and 4 have since been resolved; the
remaining cautions are open. Each entry names the authoritative source for
resolution.

1. **`static-validation/SKILL.md` body exceeds the 500-line warning threshold.**
   `lib/validate.sh:_validate_skill_at_path()` warns when a SKILL.md body
   exceeds 500 lines. `skills/static-validation/SKILL.md` is 545 lines and will
   produce this warning on `verify`. Options: trim content, split into sections,
   or adjust the threshold in `lib/validate.sh`. Authoritative source:
   `lib/validate.sh`.

2. **No periodic CI job checks upstream doc drift.**
   `lib/fetch-docs.sh:check_all_updates()` and `./install.sh check-updates`
   compare stored commit hashes against upstream heads, but no scheduled CI
   workflow triggers this check. Drift is detected only on manual run.
   Authoritative source: `.github/workflows/` (no scheduled workflow present).

3. **`docs/skills/<name>.md` and `skills/<name>/SKILL.md` are independent files.**
   A skill content change does not automatically update the matching docs page,
   and vice versa. No CI job validates the relationship. This is accepted
   structural duplication — maintainers must keep both in sync manually.
   Authoritative source: `docs/skills/` vs. `skills/`.
