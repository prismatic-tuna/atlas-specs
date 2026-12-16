---
description: "Task list for SPEC-100 Repository foundation"
---

# Tasks: Repository foundation (SPEC-100)

**Input**: Design documents from `.specify/features/100-repository/`
(`spec.md` is a read-only symlink to `specs/100-repository.md`)

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/checks.md,
contracts/ignore-rules.md, quickstart.md

**Tests**: The spec does not ask for a separate test suite or TDD. Its acceptance
criteria are met by the check scripts and the workflow, which are deliverables
and appear as implementation tasks. Validation (quickstart Scenarios 1–3) is in
the final phase and runs **only on GitHub-hosted Actions** (G-1).

**Organization**: The spec has no user stories or P-priorities. The stories
below come from its Goals and Requirements, in the order the Goals list them.
Secrets must be blocked from the first commit, so the ignore rules come first.

| Story                           | Derived from                                          | Priority                      |
| ------------------------------- | ----------------------------------------------------- | ----------------------------- |
| US1 Secret-safe ignore rules    | Goal 2, R-100-3, AC-100-1                             | P1 (MVP)                      |
| US2 Repository rules for agents | Goal 3, R-100-4                                       | P2                            |
| US3 Agreed top-level layout     | Goal 1, R-100-1, R-100-2, R-100-5, AC-100-2, AC-100-4 | P3                            |
| US4 Hosted acceptance harness   | R-100-6, AC-100-3, G-1, research R3/R7/R8             | P4 (gated on the R3 decision) |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: The user story the task belongs to (US1–US4)

## Path Conventions

- All repository paths are relative to the root of the **new** private
  repository `atlas-workspace` (D-100-3, research R10). They are **not** paths in
  this `atlas-monorepo` working tree.
- Do not copy this working tree's root entries (`.specify/`, `.claude/`,
  `infra/atlas-terraform/`, etc.) into the target. Most are outside the R-100-1
  allowlist.
- Do not add toolchain config (`package.json`, `nx.json`, `*.sln`,
  `global.json`, `.editorconfig`, etc.) anywhere in this feature (D-100-1, research R1).
- Builds, tests and checks run only on GitHub-hosted Actions. Never use the
  retired `atlas-sandbox` VM, agent compute or the shared GKE cluster to accept
  this spec.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: The target repository exists and can run hosted Actions. T001 and
T002 are **owner actions** that touch outside systems. Agents may only prepare
them.

- [ ] T001 Owner action: create the private GitHub repository `atlas-workspace` with an empty default branch (D-100-3; quickstart.md Prerequisites 1). Record the repository URL and default branch name in the feature PR description, the PR opened in T018
- [ ] T002 Owner action: enable GitHub Actions on `atlas-workspace`. Under Settings → Actions → General, choose "Allow all actions" or an allowlist that includes `actions/checkout` (R-100-6; quickstart.md Prerequisites 2). Acceptance is blocked until this is done
- [ ] T003 Create a feature branch `100-repository` in a fresh clone of `atlas-workspace`, starting from the empty default branch. Confirm the tree is empty apart from `.git/`, so nothing from this `atlas-monorepo` working tree comes across (research R10)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The spec index. The root `README.md` (US3) and the root `AGENTS.md`
(US2) both link to it (research R10, Dependency).

**⚠️ CRITICAL**: Do not start US2 or US3 until this phase is complete.

- [ ] T004 Copy the spec index from this working tree's `specs/README.md` to `specs/README.md`, and the approved spec from `specs/100-repository.md` to `specs/100-repository.md`, without changing their content. Copy other spec files only if the owner names them. Do not copy `specs/build-order.txt`, `specs/structure.*` or other files unless the owner asks. Note any relative links in `specs/README.md` that point at spec files you did not copy, and list them in the PR description. AC-100-4 does not check these links, but reviewers should know about them

**Checkpoint**: `specs/README.md` exists, so links to it from `README.md` and `AGENTS.md` can resolve.

---

## Phase 3: User Story 1 - Secret-safe ignore rules (Priority: P1) 🎯 MVP

**Goal**: From the first commit, a root `.gitignore` keeps `.env` files, keys,
kubeconfigs, Terraform values, state and plans, build outputs and generated code
out of Git. The only re-included file is `.env.example`, and lockfiles stay
tracked.

**Independent Test**: In a hosted Actions job, or the US4 workflow,
`bash .github/scripts/check-ignore-rules.sh` prints `OK ignore-rules` and exits 0.
Every row of the probe table in contracts/ignore-rules.md gives the expected
result under `git check-ignore --no-index -q`.

### Implementation for User Story 1

- [ ] T005 [P] [US1] Create the root `.gitignore` with every pattern in contracts/ignore-rules.md → "Required patterns by category". Cite data-model.md `IgnoreRule.pattern` (gitignore(5) syntax), `IgnoreRule.category` (one comment heading per enum value, in the order `env`, `build`, `generated`, `keys`, `kubeconfig`, `terraform`) and `IgnoreRule.negated` (the only negation is `!.env.example`, placed after `.env` and `.env.*`). Keep the `**/` prefix on `**/src/gen/`. Do not add patterns for `.terraform.lock.hcl`, `package-lock.json` or `packages.lock.json` (research R4, G-7). Do not take patterns from GitHub's template `.gitignore` files
- [ ] T006 [P] [US1] Create `.github/scripts/check-ignore-rules.sh` (mode 100755, `#!/usr/bin/env bash`, `set -euo pipefail`, only `git` and coreutils, shellcheck-clean). It must follow contracts/checks.md → `check-ignore-rules.sh` exactly: invocation `[repo-root]`, exit codes 0/1/2, a `FAIL <code>: <detail>` line on stderr for each violation, and a final `OK ignore-rules` or `FAILED ignore-rules (<n>)` line on stdout. It must:
  - Run every row of the contracts/ignore-rules.md probe table with `git -C <repo-root> check-ignore --no-index -q <path>`. Use `FAIL ignored-expected: <path>` and `FAIL not-ignored-expected: <path>` (task-specific name for the second case, which the contract does not name).
  - Treat a `git check-ignore` exit code other than 0 or 1 (for example 128) as an environment error and exit 2. Do not count it as a probe result (G-3).
  - Enforce data-model.md `IgnoreRule.negated` using the research R5 test (leading whitespace trimmed, `!` prefix, must equal `!.env.example`). Report `FAIL forbidden-negation: line <n>`.
  - Exit 2 if `<repo-root>` is not a Git work tree or `.gitignore` is missing.
  - Emit output in the shape of data-model.md `CheckResult.check` (`ignore-rules`), `CheckResult.status` and `CheckResult.violations[]`. Never print file contents.

**Checkpoint**: US1 is complete and can be checked on its own on hosted Actions.

---

## Phase 4: User Story 2 - Repository rules for agents (Priority: P2)

**Goal**: One root `AGENTS.md` holds the repository rules where agent tools load
it. `agents/` holds only a `README.md` that explains the folder.

**Independent Test**: Review against the "Root `AGENTS.md`" section of
contracts/checks.md, and quickstart.md Scenario 3. Every relative link in
`AGENTS.md` points to a file in the branch. `agents/` contains only
`README.md`, and there is no `agents/AGENTS.md`. In US3, `check-layout.sh`
automates this check.

### Implementation for User Story 2

- [ ] T007 [P] [US2] Create the root `AGENTS.md` with the four rules required by contracts/checks.md → "Root `AGENTS.md`":
  - hosted-Actions-only
  - no secrets in Git
  - approval-gate and merge rules: a green run is not merge authorisation, and a merged PR is not deploy approval
  - "a new top-level entry requires a spec change first; toolchain config lives in the project folder that uses it"

  Cite data-model.md `AgentRulesFile.path` (exactly one root rules file) and `AgentRulesFile.links[]`. Its only relative links are `specs/README.md` and, if wanted, `agents/README.md`. Do not link to paths that exist only in this `atlas-monorepo` working tree, such as `agents/worker.md`, `infra/atlas-terraform/AGENTS.md` or `.agents/skills/…`. Those links would not resolve. Do not name other specs by number (G-8). Point to `specs/README.md` instead

- [ ] T008 [P] [US2] Create `agents/README.md`. It says what the folder is for, and that a file is added here only in the same change that links it from the root `AGENTS.md` (and is removed when that link is removed). Cite data-model.md `AgentsFolderEntry.path` and the E5 state rule. Do not create `agents/AGENTS.md`, and do not add any other file under `agents/`

**Checkpoint**: US2 is complete. Its files can be reviewed without US3.

---

## Phase 5: User Story 3 - Agreed top-level layout (Priority: P3)

**Goal**: The root holds only the R-100-1 allowlist. Every R-100-2 folder is
tracked. The root `README.md` explains Atlas and its layout. `check-layout.sh`
enforces AC-100-2 and AC-100-4.

**Independent Test**: In a hosted Actions job, or the US4 workflow,
`bash .github/scripts/check-layout.sh` prints `OK layout` and exits 0. A full
pass also needs US1's `.gitignore` and US2's `AGENTS.md` and
`agents/README.md`, because they are required root entries.

### Implementation for User Story 3

- [ ] T009 [P] [US3] Create placeholder READMEs for the data-model.md E2 `RequiredFolder` rows that have no other content: `docs/README.md`, `infra/gcp/README.md`, `apps/atlas-monorepo/README.md` (frontend; its toolchain is added later by its own project) and `apps/atlas-services/README.md` (services; its toolchain is added later by its own project). Each is a short statement of what the folder is for (research R6). Add no toolchain config
- [ ] T010 [P] [US3] Create an empty `.husky/.gitkeep` (research R6). Add no hook scripts, because hooks are out of scope
- [ ] T011 [P] [US3] Create the root `README.md` following contracts/checks.md → "Root `README.md`" (R-100-5). It needs one paragraph on what Atlas is, the top-level layout tree copied from spec.md → Design → Files, and a relative link to `specs/README.md`. Do **not** create `.github/README.md` (research R6)
- [ ] T012 [US3] Create `.github/scripts/check-layout.sh` (mode 100755, `#!/usr/bin/env bash`, `set -euo pipefail`, only `git` and coreutils, shellcheck-clean). It must follow contracts/checks.md → `check-layout.sh`: checks (1)–(6), exit codes 0/1/2, the listed `FAIL <code>: <detail>` lines on stderr, and `OK layout` or `FAILED layout (<n>)` on stdout. Implement these points:
  - **Root entries**: take them from `git ls-files` (first path segment, de-duplicated; untracked files and `.git` excluded). Check them against data-model.md `RootEntry.name`. A name not on the allowlist gives `FAIL root-entry-not-allowed: <name>`.
  - **Required entries**: enforce data-model.md `RootEntry.required` and `RootEntry.kind`. Each required file entry must be a tracked path equal to its name. Each required directory entry must have at least one tracked file under it. Report a failure of either as `FAIL missing-required: <name>` (task-specific: a kind mismatch reuses this code rather than adding a new one).
  - **Required folders**: every data-model.md `RequiredFolder` path must contain at least one tracked file. Otherwise report `FAIL missing-required: <path>/`.
  - **Root `AGENTS.md`**: enforce data-model.md `AgentRulesFile.path`. A missing file gives `FAIL missing-required: AGENTS.md`.
  - **`agents/` contents**: enforce data-model.md `AgentsFolderEntry.path`. A tracked `agents/AGENTS.md` gives `FAIL forbidden-file: agents/AGENTS.md`. Every other file under `agents/` except `README.md` must be a link target, or it gives `FAIL unlinked-agents-file: <path>`. Allow nested `AGENTS.md` files outside `agents/` (data-model.md E6 `NestedAgentRules`).
  - **Links**: enforce data-model.md `AgentRulesFile.links[]` using the research R9 parser. Read inline `[text](target)` links and reference definitions `[id]: target`. Skip targets with a URL scheme and targets that are only `#anchor`. Strip any `#fragment`, and resolve the rest relative to the repository root. Task-specific narrowing: a target resolves only if it is a tracked file, or a directory with tracked files. Otherwise report `FAIL broken-link: <target>`.
  - **Environment errors**: exit 2 if `<repo-root>` is not a Git work tree (G-3).
  - **Output**: use the shape of data-model.md `CheckResult.check` (`layout`), `CheckResult.status` and `CheckResult.violations[]`. Never print file contents.

**Checkpoint**: Once US1–US3 are done, the tree matches plan.md → Project Structure, apart from the workflow.

---

## Phase 6: User Story 4 - Hosted acceptance harness (Priority: P4)

**Goal**: One GitHub-hosted workflow runs AC-100-1 to AC-100-4 on every PR and
on every push to the default branch, with pinned tools and read-only permissions.

**Gate**: The spec lists "CI and deploy workflows" as out of scope. The plan's
reading, that this workflow is only an acceptance harness, is still waiting for
the spec owner's confirmation (plan.md → "Open item for the spec owner";
research R3). Do not start T014 until T013 records an approval. If the owner
rejects that reading, skip T014–T016. The scripts from US1 and US3 stay, the
workflow moves to whichever spec owns CI (the spec index tells you which), and
SPEC-100 acceptance waits for it.

**Independent Test**: On the PR, `repository-checks` finishes green and each step
prints the stdout listed in quickstart.md Scenario 1.

### Implementation for User Story 4

- [ ] T013 [US4] Record the spec owner's decision on the R3 scope reading (approved or rejected, who decided, and the date) under "Open item for the spec owner" in `.specify/features/100-repository/plan.md` in this working tree. Do not edit `spec.md`
- [ ] T014 [US4] Create `.github/workflows/repository-checks.yml` following contracts/checks.md → `repository-checks.yml` and research R8:
  - Triggers: `pull_request`, and `push` to the default branch.
  - `runs-on: ubuntu-24.04`. Never use `ubuntu-latest` or self-hosted runners.
  - `permissions: contents: read`, and no `secrets.*` references.
  - Check out with `actions/checkout` pinned to a full 40-character commit SHA (version tag in a comment), with `fetch-depth: 0`. Read the SHA from the upstream release when you implement. Do not invent it.
  - Then run `shellcheck .github/scripts/*.sh`, then `bash .github/scripts/check-ignore-rules.sh`, then `bash .github/scripts/check-layout.sh`.
- [ ] T015 [US4] Add the AC-100-3 steps to `.github/workflows/repository-checks.yml` (research R7):
  - Download one exact `gitleaks` release for linux x64.
  - Verify it with `sha256sum -c` against the SHA-256 in that release's checksums file. Write the version and hash into the workflow, taken from the upstream release when you implement; do not invent them. A checksum mismatch must fail the job (G-3).
  - Run `gitleaks detect --source . --redact`, or the full-history equivalent that the pinned version documents, always with `--redact`.
  - Use the default ruleset, and do not add a root `.gitleaks.toml`.
  - This step is data-model.md `CheckResult.check` value `secrets`.
- [ ] T016 [US4] Owner action: after the first green run, make `repository-checks` a required status check on the default branch of `atlas-workspace` (contracts/checks.md → Required check). Agents only prepare the request

**Checkpoint**: All four ACs run automatically on hosted Actions.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Final review and acceptance evidence. Everything here runs on
hosted Actions or in PR review, never locally.

- [ ] T017 Confirm that `git ls-files` on the branch matches plan.md → Project Structure: no `.github/README.md`, no `.vscode/`, no `.gitleaks.toml`, and no toolchain config at the root or in project folders. Confirm both scripts are tracked as mode 100755 (`git update-index --chmod=+x` if needed) in `.github/scripts/check-ignore-rules.sh` and `.github/scripts/check-layout.sh`
- [ ] T018 Open the feature PR on `atlas-workspace` from branch `100-repository`. In the PR description, list the delivered files, the T004 notes on `specs/README.md` links, the T013 R3 decision, and the pinned `actions/checkout` SHA and `gitleaks` version and hash from `.github/workflows/repository-checks.yml`
- [ ] T019 Run quickstart.md Scenario 1 by letting `repository-checks` run on the PR. Record the green run URL in the PR description
- [ ] T020 Run quickstart.md Scenario 2 on a throwaway branch of `atlas-workspace`. Push each negative change listed there and record the expected `FAIL …` line from each hosted run. For the gitleaks case, use only a fake but realistic-looking key and confirm the value is redacted in the log. Then delete the branch, and never open it for merge (G-2)
- [ ] T021 Work through the quickstart.md Scenario 3 manual review items for `README.md`, `agents/README.md`, and the absence of `.github/README.md`, as a checklist in the PR description
- [ ] T022 Stop before merge. Merge only with the owner's explicit authorisation and when every review, spend and deployment gate passes. A green run is not authorisation (constitution, Atlas Execution and Merge Requirements). Record the authorisation in the PR

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 → T002 → T003. These are owner actions and block everything.
- **Foundational (Phase 2)**: T004 depends on T003 and blocks US2 and US3. It does not block US1.
- **US1 (Phase 3)**: Depends only on T003.
- **US2 (Phase 4)**: Depends on T004.
- **US3 (Phase 5)**: Writing its files depends on T004. A passing `check-layout.sh` also needs US1 (T005) and US2 (T007, T008), because those files are required root entries.
- **US4 (Phase 6)**: Depends on T013 (owner approval of R3) and T002. Its workflow runs green only once US1–US3 are complete.
- **Polish (Phase 7)**: Depends on all the stories you include. T022 is always the last step.

### User Story Dependencies

```text
T001 → T002 → T003 ─┬─────────────→ US1 (T005, T006) ─────┐
                    └→ T004 ─┬────→ US2 (T007, T008) ─────┤
                             └────→ US3 (T009–T012) ──────┤
                     T013 (owner R3 decision) → US4 (T014 → T015 → T016*)
                                                          └→ Polish (T017–T022)
* T016 needs the first green run (T019)
```

### Within Each User Story

- US1: T005 and T006 are independent files.
- US2: T007 and T008 are independent files.
- US3: T009, T010 and T011 are independent. T012 can be written in parallel, but it only passes once all of them and US1/US2 exist.
- US4: T013 → T014 → T015. T014 and T015 edit the same file, so they run in order. T016 comes after the first green run.

### Parallel Opportunities

- After T003: US1 (T005, T006) can run alongside T004.
- After T004: T007, T008, T009, T010, T011 and T012 touch different files and can all run in parallel.
- T013 is an owner decision and can be requested at any time after T001.

---

## Parallel Example: User Story 1

```bash
Task: "Create the root .gitignore per contracts/ignore-rules.md"            # T005
Task: "Create .github/scripts/check-ignore-rules.sh per contracts/checks.md" # T006
```

## Parallel Example: User Story 2

```bash
Task: "Create root AGENTS.md per contracts/checks.md → Root AGENTS.md"  # T007
Task: "Create agents/README.md"                                           # T008
```

## Parallel Example: User Story 3

```bash
Task: "Create docs/, infra/gcp/, apps/* placeholder READMEs"  # T009
Task: "Create .husky/.gitkeep"                                # T010
Task: "Create root README.md"                                 # T011
Task: "Create .github/scripts/check-layout.sh"                # T012
```

## Parallel Example: User Story 4

No parallel tasks. T014 and T015 edit the same file, and T013 and T016 are owner steps.

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 (owner creates the repository and enables Actions), then T003.
2. US1: the `.gitignore` and its check, so secrets are blocked from the first commit.
3. **Stop and validate** on hosted Actions. This needs a runner, so either US4 must be approved or the check must wait for it. Do not validate locally.

### Incremental Delivery

1. Setup + Foundational → US1 → US2 → US3, all on one feature branch and in one PR. The spec delivers a single first commit layout.
2. Add US4 once the owner approves R3. Otherwise hand the workflow to the spec that owns CI.
3. Polish: Scenario 1 green, Scenario 2 failures seen, Scenario 3 reviewed. Then wait for explicit merge authorisation.

---

## Notes

- `spec.md` is a read-only symlink. Never edit it. T013 is the only task that writes inside this feature directory.
- Pinned values (the `actions/checkout` SHA, the `gitleaks` version and SHA-256) must come from the upstream release when you implement. Do not guess them.
- No secret values in logs, PRs or chat. The Scenario 2 key is fake, and the branch holding it is deleted.
