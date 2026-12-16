# Implementation Plan: Repository foundation (SPEC-100)

**Branch**: `100-repository` | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/100-repository/spec.md`
(symlink to `specs/100-repository.md`)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

This plan creates the empty `atlas-workspace` repository: a fixed top-level
layout, a root `.gitignore` that keeps secrets and generated files out of Git
from the first commit, one root `AGENTS.md`, and an `agents/` folder that holds
only a `README.md`. No toolchain is configured.

The acceptance criteria are checked by two Bash scripts in `.github/scripts/`
and a pinned `gitleaks` scan. One GitHub-hosted workflow runs all of them.

## Technical Context

**Language/Version**: Bash 5 with Git, plus GitHub Actions YAML. The spec's
Stack (Nx 24, npm, Node 24, .NET 10) is the context for the rest of the
monorepo. It decides which build outputs are ignored and is **not** installed
here ([research R1](research.md#r1-what-the-stack-field-means-for-this-spec)).

**Primary Dependencies**: `git` and coreutils, `shellcheck` (already on the
runner image), `gitleaks` CLI (exact version plus SHA-256, fixed at
implementation), and `actions/checkout` (pinned to a full commit SHA).

**Storage**: N/A. Repository files only.

**Testing**: The acceptance-check scripts, the probe table in
[contracts/ignore-rules.md](contracts/ignore-rules.md), negative scenarios on a
throwaway branch ([quickstart.md](quickstart.md)), and `shellcheck` on the
scripts.

**Target Platform**: GitHub-hosted `ubuntu-24.04` Actions runners in the
private GitHub repository `atlas-workspace`.

**Project Type**: Repository scaffold. No application code.

**Performance Goals**: None set by the spec. The checks touch about 15 tracked
files and one short history, so they finish quickly. No target is enforced.

**Constraints**:

- Root entries are limited to the R-100-1 allowlist, with no toolchain config
  at the root (D-100-1).
- Checks run only on hosted Actions (G-1).
- No secrets in logs, so gitleaks runs with `--redact` (G-2).
- Tools and actions are pinned (G-7).
- No `!` rule except `!.env.example`.

**Scale/Scope**: Around 12 tracked files, 11 allowed root entries and 6 required
folders.

No NEEDS CLARIFICATION remains. One scope interpretation needs the spec owner's
confirmation: [research R3](research.md#r3-where-the-check-scripts-and-their-runner-live).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                             | Status | How the plan complies                                                                                                                                                                 |
| -------------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only               | PASS*  | All ACs run in `repository-checks.yml` on `ubuntu-24.04` hosted runners. No local, VM or cluster runs. *Depends on the R3 scope reading being confirmed                               |
| G-2 No secrets in Git            | PASS   | The `.gitignore` covers `.env`, keys, tfvars, state, plans and kubeconfigs. gitleaks scans full history with `--redact`. The negative test uses only a fake key on a throwaway branch |
| G-3 Fail closed                  | PASS   | Scripts exit non-zero on violations _and_ on environment errors (exit 2). A missing `.gitignore` or `AGENTS.md` is a failure, never a skip                                            |
| G-4 Additive cloud IAM           | N/A    | No cloud resources                                                                                                                                                                    |
| G-5 Approval gates               | PASS   | Nothing deploys. Repository creation and enabling Actions are owner actions                                                                                                           |
| G-6 One owner per contract       | PASS   | This spec owns the root layout, the root `.gitignore` and the root `AGENTS.md`. Project folders own their own toolchain config                                                        |
| G-7 Reproducible builds          | PASS   | Runner label, action SHA and gitleaks version and checksum are pinned. Lockfiles are explicitly _not_ ignored                                                                         |
| G-8 One spec, one concern        | PASS   | Repository layout only. The plan names artifacts, not other specs                                                                                                                     |
| Execution and merge requirements | PASS   | Checks run only on hosted runners. A green run is not merge authorisation                                                                                                             |

**Post-design re-check (after Phase 1)**: No new violations. The design adds
only `.github/scripts/` and `.github/workflows/`, both under an allowed root
entry. The G-1 condition is unchanged.

## Project Structure

### Documentation (this feature)

```text
.specify/features/100-repository/
├── spec.md              # symlink to the approved spec (read-only)
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── ignore-rules.md  # .gitignore patterns + probe table
│   └── checks.md        # check scripts, workflow, README/AGENTS.md content
└── tasks.md             # Phase 2 (/speckit-tasks, not created here)
```

### Source Code (repository root)

The target is the new `atlas-workspace` repository, not this working tree
([research R10](research.md#r10-repository-identity-versus-this-working-tree)).

```text
atlas-workspace/
├── AGENTS.md                          # repository rules for agents (R-100-4)
├── README.md                          # what Atlas is, layout, link to specs/README.md (R-100-5)
├── .gitignore                         # contracts/ignore-rules.md (R-100-3)
├── .github/
│   ├── scripts/
│   │   ├── check-ignore-rules.sh      # AC-100-1
│   │   └── check-layout.sh            # AC-100-2, AC-100-4
│   └── workflows/
│       └── repository-checks.yml      # runs AC-100-1..4 on hosted runners
├── .husky/.gitkeep                    # hook folder; hooks themselves are out of scope
├── agents/README.md                   # the only file in agents/ for now
├── docs/README.md
├── specs/                             # approved specs + specs/README.md (index)
├── infra/gcp/README.md
└── apps/
    ├── atlas-monorepo/README.md       # frontend (toolchain added by its own project)
    └── atlas-services/README.md       # services (toolchain added by its own project)
```

**Structure Decision**:

- Use the Design → Files tree from the spec as written.
- Add README placeholders so the required empty folders are tracked
  ([R6](research.md#r6-keeping-empty-top-level-folders-in-git)).
- Put the check scripts and workflow under `.github/`, because a root
  `scripts/` folder is forbidden by R-100-1
  ([R3](research.md#r3-where-the-check-scripts-and-their-runner-live)).
- `.vscode/` is allowed but not created.

## Complexity Tracking

No constitution violations to justify.

## Open item for the spec owner

- **R3 scope reading**: The spec lists "CI and deploy workflows" as out of
  scope, yet G-1 and R-100-6 require the ACs to run in Actions. This plan adds
  one workflow that only runs this spec's acceptance checks: no build, no
  secrets, read-only permissions. If that is not acceptable, the workflow moves
  to the spec that owns CI, and SPEC-100 acceptance waits for it.
