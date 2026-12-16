# Contract: acceptance check scripts and workflow

All checks run only on GitHub-hosted Actions (G-1). The scripts are written in
Bash and use only `git` and coreutils ([research R2](../research.md#r2-language-for-the-acceptance-checks-ac-100-1--2--4)).

## `.github/scripts/check-ignore-rules.sh` (AC-100-1)

| Aspect     | Contract                                                                                                                                                                                        |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Invocation | `check-ignore-rules.sh [repo-root]`. The default is the current directory                                                                                                                       |
| Reads      | `<repo-root>/.gitignore`                                                                                                                                                                        |
| Behaviour  | Runs the probe table and the negation rule in [ignore-rules.md](ignore-rules.md)                                                                                                                |
| Exit       | `0` if every probe matches and there is no forbidden negation. `1` if any violation. `2` for a usage or environment error (not a git repo, no `.gitignore`)                                     |
| Output     | stderr gets one line per violation, e.g. `FAIL ignored-expected: terraform.tfstate` or `FAIL forbidden-negation: line 12`. stdout gets a final `OK ignore-rules` or `FAILED ignore-rules (<n>)` |

## `.github/scripts/check-layout.sh` (AC-100-2, AC-100-4)

| Aspect     | Contract                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Invocation | `check-layout.sh [repo-root]`                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Reads      | `git ls-files`, the root `AGENTS.md`                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Checks     | (1) Every root entry is in the allowlist ([data-model E1](../data-model.md#e1-rootentry)). (2) Every required root entry and R-100-2 folder exists with at least one tracked file. (3) Root `AGENTS.md` exists. (4) `agents/AGENTS.md` is absent. (5) Every file in `agents/` other than `README.md` is linked from the root `AGENTS.md`. (6) Every relative link in the root `AGENTS.md` resolves ([research R9](../research.md#r9-link-resolution-in-agentsmd-ac-100-4)) |
| Exit       | `0` pass, `1` violations, `2` usage or environment error                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Output     | stderr gets one line per violation, e.g. `FAIL root-entry-not-allowed: package.json`, `FAIL unlinked-agents-file: agents/x.md`, `FAIL forbidden-file: agents/AGENTS.md`, `FAIL missing-required: infra/gcp/`, `FAIL broken-link: docs/missing.md`. stdout gets `OK layout` or `FAILED layout (<n>)`                                                                                                                                                                        |

## `.github/workflows/repository-checks.yml` (AC-100-1 to AC-100-4)

| Aspect         | Contract                                                                                                                                                                                                                               |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Triggers       | `pull_request`; `push` to the default branch                                                                                                                                                                                           |
| Runner         | `ubuntu-24.04` (GitHub-hosted, pinned label)                                                                                                                                                                                           |
| Permissions    | `contents: read`. No secrets referenced                                                                                                                                                                                                |
| Steps          | `actions/checkout@<full-sha>` with `fetch-depth: 0` → `shellcheck .github/scripts/*.sh` → `check-ignore-rules.sh` → `check-layout.sh` → install pinned `gitleaks` (version + SHA-256 verified) → `gitleaks detect --source . --redact` |
| Pass condition | Every step exits 0                                                                                                                                                                                                                     |
| Required check | Becomes a required status check on the default branch once Actions is enabled (R-100-6). Setting this up is an owner action                                                                                                            |

Scope note: this workflow is only the acceptance harness for this spec. It is
not the application CI pipeline. See
[research R3](../research.md#r3-where-the-check-scripts-and-their-runner-live).

## Root `README.md` (R-100-5)

It must include: one paragraph on what Atlas is, the top-level layout tree
(same as spec Design → Files), and a relative link `specs/README.md`.

## Root `AGENTS.md` (R-100-4)

It must include:

- the hosted-Actions-only rule
- the no-secrets-in-Git rule
- the approval-gate and merge rules
- "a new top-level entry requires a spec change first; toolchain config lives in
  the project folder that uses it"

Every relative link it contains must resolve. At creation it links to
`specs/README.md` and to nothing in `agents/` except, optionally,
`agents/README.md`.
