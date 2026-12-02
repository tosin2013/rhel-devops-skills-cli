---
name: workshop-tester
description: Persona-driven AI-as-student module testing — reads a workshop module (AsciiDoc or markdown), infers the target audience, executes each student step as one or more typed personas, annotates findings with persona-specific clarity gaps, and produces a readiness declaration per audience type. Use when a developer asks to run through, test, or validate workshop exercises.
license: Apache-2.0
compatibility: Requires bash 4.4+, oc/kubectl, and access to a running workshop environment. Designed for RHEL 8/9 with Cursor and Claude Code.
metadata:
  related-skills: "student-readiness, showroom, agnosticd"
---

# Workshop Module Tester Skill

## When to Use

- Developer asks "run through this module against the environment"
- Testing or validating workshop exercises on a live deployment
- Verifying that module steps work before handing a lab to students
- Running a specific sub-module to check for instruction or infrastructure issues
- Re-testing after fixes to confirm issues are resolved
- Comparing test results across multiple test runs to track progress
- Invoking as a named persona: "workshop-tester as junior-sysadmin"
- Letting the skill infer the audience from workshop content when no persona is supplied

## Instructions

This skill defines a diagnostic process, not a tool wrapper. When activated, gather the required input, parse the target module for executable steps, run each step against the live environment, classify any failures, and produce a structured report.

- Read `references/REFERENCE.md` when you need AsciiDoc role conventions, Antora attribute substitution details, or the list of complementary RHDP Skills Marketplace tools

## Gotchas

- AsciiDoc `[source,bash,role=execute]` blocks are executable steps; `[source,bash]` without `role=execute` are display-only. Missing `role=execute` means the step won't be auto-executed.
- Step verification must happen AFTER the command completes, not immediately — some commands (e.g., `oc apply`) return before the resource is ready. Always allow settle time or poll for readiness before verifying.
- Failure classification matters: "Instruction Fix" means the lab content is wrong, "Infra Fix" means the deployment is broken, "Rethink" means the exercise design is flawed. Misclassifying wastes developer effort on the wrong fix.
- Multi-module workshops must be tested in order — later modules may depend on state created by earlier ones. Skipping ahead produces false failures.
- Do not retry a failed step more than once without investigating — repeated retries can leave the environment in a broken state (duplicate resources, partial deployments, exhausted quotas).

## Required Input

Before running tests, collect the following from the user:

| Input | Required | Example |
|-------|----------|---------|
| Module file path or Showroom content repo | Yes | `content/modules/ROOT/pages/module-02.adoc` |
| Access credentials | Yes | OCP token, SSH key, or AAP token |
| Workshop GUID | Yes | `abc123` |
| Which module(s) to test | Yes | `module-02` or `all` |
| OpenShift API URL | Yes (OCP) | `https://api.cluster.example.com:6443` |
| Bastion hostname | If RHEL VM or dedicated OCP | `bastion.abc123.example.com` |
| Persona | No — auto-detected | `junior-sysadmin` or custom inline description |

## Persona System

A persona defines who is taking the workshop and what they bring to and want from it. Each persona has four fields:

| Field | Meaning |
|---|---|
| `role` | Human label (e.g., "Junior Sysadmin") |
| `background` | Prior knowledge and tools they already know going in |
| `goals` | What they want to accomplish by finishing the workshop |
| `knowledge_gaps` | Things the workshop covers that they don't already know |

### Canonical Personas

| Name | Role | Typical Background |
|---|---|---|
| `junior-sysadmin` | Junior Sysadmin | 1–3 yrs Linux/bash, no containers or Kubernetes |
| `senior-sysadmin` | Senior Sysadmin | Deep RHEL/Ansible, some containers, new to RHDP tooling |
| `app-developer` | App Developer | Strong coding, container-aware, unfamiliar with RHEL-specific ops |
| `devops-engineer` | DevOps Engineer | CI/CD and some Kubernetes, new to AgnosticD/RHDP workflows |
| `workshop-instructor` | Workshop Instructor | Technical depth; testing whether students would follow the material |

### Invocation Syntax

```
workshop-tester as junior-sysadmin           # named canonical persona
workshop-tester as "field-engineer: ..."     # custom inline persona
workshop-tester                              # auto-detect from workshop content
```

Custom personas follow the same four-field structure — supply any or all fields; the skill fills gaps from context.

## Step Parsing

### Showroom AsciiDoc (primary format)

Showroom labs use AsciiDoc with special role attributes to distinguish executable steps from informational content.

**Executable steps** — extract these and run them:
```asciidoc
[source,bash,role="execute"]
----
oc new-project myapp
----
```

**Copy-paste text** — do NOT execute, but note for context:
```asciidoc
[source,yaml,role="copypaste"]
----
apiVersion: v1
kind: ConfigMap
...
----
```

**Verification sections** — execute after the preceding step and compare output:
```asciidoc
.Expected output
[source,text]
----
NAME    READY   STATUS    RESTARTS   AGE
myapp   1/1     Running   0          30s
----
```

### Standard Markdown

- Extract fenced code blocks tagged as `bash` or `shell` — these are executable
- Skip blocks tagged as `yaml`, `json`, `text`, or `output` — informational only
- Identify sections titled "Verify", "Expected output", or "Check" as verification steps

### Parsing Rules

1. Process the module top-to-bottom in document order
2. Track state: which project/namespace is active, what variables have been set
3. Substitute AsciiDoc attributes from `antora.yml` (e.g., `{openshift_cluster_ingress_domain}`) with actual values from the environment
4. If a step references a file from the `examples/` directory, verify the file exists before executing

## Execution Process

### 0. Persona Detection (skip if persona was supplied at invocation)

**0a — Infer persona scope from workshop content**

Read the module file(s) and `antora.yml` (if present) to determine which canonical personas are realistic audience members:

| Signal | Source | Effect |
|---|---|---|
| Stated prerequisites | Intro section or `antora.yml:prerequisites:` | Excludes personas who clearly exceed them |
| Assumed tooling familiarity | First few steps — does the lab explain `oc`, or assume it? | Sets the lower experience bound |
| Step complexity arc | How steep the progression is | Wide arc = wider persona range |
| Topic domain | Ansible-heavy, OCP-heavy, or hybrid | Shapes which personas are realistic |

**0b — Confirm persona scope with the user**

Report the inferred set and ask for confirmation before testing:

> "Based on the workshop content I'll annotate from these perspectives: `junior-sysadmin`, `senior-sysadmin`, `devops-engineer`. Does that match your intended audience? Add, remove, or substitute personas before we begin."

**0c — If content signals are ambiguous, interview the user**

Ask three targeted questions:
1. "Who is the intended audience for this workshop?"
2. "What prior knowledge should participants have coming in?"
3. "What should they be able to do after completing it?"

Propose a persona profile from the answers. User confirms or adjusts. Then proceed.

### 1. Pre-flight: Run Student Readiness Checks

Before testing any module steps, run the **student-readiness** skill to verify the environment is functional. If readiness checks fail, stop and report — there's no point testing module steps on a broken environment.

```
student-readiness PASS → proceed to module testing
student-readiness FAIL → stop, report readiness failure, suggest fixes
```

### 2. Execute Each Step

For each parsed executable step:

1. **Show** the step number, description, and command to the user
2. **Execute** the command against the live environment (via `oc`, `curl`, `ssh`, etc.)
3. **Capture** stdout, stderr, and exit code
4. **Verify** — if a verification section follows, execute it and compare actual vs. expected output
5. **Record** the result: PASS, FAIL, or SKIP
6. **Annotate** — for each confirmed persona in scope:
   - If FAIL: add a `[persona-name] perspective` note — what that persona would experience and why it is hard for them given their `knowledge_gaps`
   - If PASS but the step assumes knowledge in the persona's `knowledge_gaps`: add a `⚠ Clarity gap [persona-name]` note — the step technically works but would confuse this persona

### 3. Handle Failures

When a step fails:

1. **Classify** the failure (see Failure Classification below)
2. **Pause** and report the failure to the user
3. **Ask** whether to continue testing remaining steps or stop
4. If continuing, mark dependent steps as SKIP (steps that rely on the failed step's output)

## Failure Classification

When a step fails, analyze the error and categorize it:

| Category | Meaning | Examples | Action |
|----------|---------|----------|--------|
| **Instruction Fix** | The module text is wrong but the env is fine | Typo in command, wrong path, outdated CLI flag, missing `--namespace`, copy-paste error in expected output | Update the .adoc/.md file |
| **Infra / Deployment Fix** | The environment or deployment pipeline is misconfigured | Operator not installed, RBAC missing, route not created, resource quota hit, image pull error, Helm values wrong, ArgoCD Application stuck in OutOfSync/Degraded, ArgoCD can't reach Git repo, Helm template rendering error, sync wave ordering issue | Fix the AgnosticD config, workload variables, Helm values, or ArgoCD Application spec |
| **Rethink** | The exercise design itself is flawed | Step depends on output of a skipped step, assumes prior knowledge not covered, timing issue (resource not ready yet), concept doesn't work as described | Redesign the module flow or add prerequisites |

### Classification Heuristics

Use these patterns to guide classification:

- **Command not found** / syntax error → **Instruction Fix** (wrong command in the module)
- **Permission denied** / forbidden / unauthorized → **Infra / Deployment Fix** (RBAC not configured)
- **Resource not found** but command is valid → **Infra / Deployment Fix** (workload not deployed) or **Rethink** (wrong step order)
- **Timeout** / not ready → **Rethink** (add wait/retry instruction) or **Infra / Deployment Fix** (resource never deployed)
- **Output doesn't match expected** → **Instruction Fix** (outdated expected output) or **Rethink** (exercise assumption wrong)
- **ArgoCD Application Degraded/OutOfSync** → **Infra / Deployment Fix** (check ArgoCD app spec, Helm values, Git repo access)
- **Helm render error** / values mismatch → **Infra / Deployment Fix** (wrong values.yaml, missing chart dependency)
- **GitOps repo auth failure** / branch not found → **Infra / Deployment Fix** (ArgoCD repo credentials or target revision)

When classification is ambiguous, flag it with `[uncertain]` and explain the reasoning.

## Output Format

Present results as a structured report with persona context in the header and per-step annotations below each finding:

```
Module Test Report — module-02.adoc — GUID: abc123
Personas: junior-sysadmin | senior-sysadmin | devops-engineer
──────────────────────────────────────────────────────────────
 #  Step                    Status  Category        Notes
 1  oc login                PASS    —               —
 2  oc new-project myapp    PASS    —               ⚠ Clarity gap [junior-sysadmin]: "project" vs
                                                    "namespace" not explained; confusing for
                                                    someone new to OpenShift
 3  oc apply -f deploy.yml  FAIL    Instruction Fix File path wrong: deploy.yml not in examples/
                                                    [junior-sysadmin]: Error gives no hint about
                                                    examples/ convention; needs a directory note
                                                    [senior-sysadmin]: Would self-diagnose but
                                                    should not need to
 4  curl app route          SKIP    —               Skipped (depends on #3)
 5  oc get pods             FAIL    Infra/Deploy Fix Operator CSV pending: openshift-gitops
                                                    [junior-sysadmin]: CSV output is unreadable
                                                    without prior context — add "What you should see"
──────────────────────────────────────────────────────────────
 Result: 1 PASS, 1 PASS with clarity gap, 2 FAIL, 1 SKIP
 Breakdown: 1 Instruction Fix, 1 Infra/Deployment Fix, 0 Rethink

Readiness Declaration
 Ready for:     senior-sysadmin, devops-engineer
 Not yet ready: junior-sysadmin (1 Instruction Fix, 1 clarity gap)
```

Persona-specific annotations appear indented below the universal finding. Universal failures that affect all personas equally are noted once without persona labels.

## Post-Test Actions

After completing all steps:

1. **Summarize** findings: X/Y steps passed, with failure breakdown by category
2. **Suggest fixes** for each failure:
   - For **Instruction Fix**: specify the exact line and file to change (e.g., "change `deploy.yml` to `examples/deploy.yml` on line 47 of module-02.adoc")
   - For **Infra / Deployment Fix**: identify the config to change (e.g., "install the `openshift-gitops` operator" or "set `ingress.host` in Helm values for ArgoCD app `myapp`")
   - For **Rethink**: describe the design issue and suggest alternatives (e.g., "add a wait step after deployment before checking pods")
3. **Group** findings by category so the developer can tackle instruction fixes, infra/deployment fixes, and rethinks separately
4. **Declare readiness** per persona: "Ready for X, Y — not yet ready for Z (N clarity gaps, M failures)"
5. **Optionally commit** the test report to git as a tracking artifact
6. **Compare** against previous reports if re-running after fixes, showing which issues were resolved and whether readiness has expanded to new persona types

## Escalation

When test failures cannot be resolved through the classification heuristics:

1. **Infra / Deployment issues** → Use the **agnosticd** skill troubleshooting decision tree
2. **Showroom content/terminal issues** → Use the **showroom** skill troubleshooting decision tree
3. **Deep infrastructure validation** → Use `/health:deployment-validator` from the [RHDP Skills Marketplace](https://rhpds.github.io/rhdp-skills-marketplace/)
4. **Content quality issues** → Use `/showroom:verify-content` from the RHDP Skills Marketplace
5. **Grading automation** → After tests pass, use `/ftl:rhdp-lab-validator` to generate Solve/Validate button automation

## Best Practices

- When re-testing after fixes, run only the failed steps first, then do a full pass
- Save test reports to git so the team can track testing progress across environments
