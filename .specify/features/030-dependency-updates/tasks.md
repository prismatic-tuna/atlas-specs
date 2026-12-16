---
description: "Task list for 030-dependency-updates"
---

# Tasks: Dependency updates

**Input**: Design documents from `.specify/features/030-dependency-updates/`

**Prerequisites**: plan.md, spec.md (symlink to the approved `specs/030-dependency-updates.md`; read-only), research.md, data-model.md, contracts/, quickstart.md

**Tests**: The spec doesn't ask for unit tests or TDD, so there are no test-writing tasks. AC-030-2 asks for a coverage check script, which is implementation work (US2). Acceptance runs only on GitHub-hosted Actions (G-1) as described in `quickstart.md`. Don't run builds, tests or checks on agent compute, the retired `atlas-sandbox` VM, or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate.

**Organization**: The spec lists requirements (R-030-1 to R-030-4) and acceptance criteria rather than user stories. The stories below come from its two Goals and two acceptance criteria:

- **US1 (P1)**: Every pinned ecosystem has a valid Dependabot update source with the required update policy. Covers R-030-1 to R-030-4 and AC-030-1.
- **US2 (P2)**: Coverage stays complete as the repository grows, because a hosted CI check fails closed on gaps or policy drift. Covers AC-030-2, the Design "Usage" rule and G-3.

> **⚠️ BLOCKING GATE (research R1)**: None of the R-030-1 folders exist in this repository. T001 must be done, with the owner's confirmation recorded, before any task from T004 onward.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to (US1, US2)

## Path Conventions

This is repository configuration plus one CI script, at the repository root: `.github/dependabot.yml`, `.github/workflows/ci.yml`, `scripts/check-dependabot-coverage.mjs`, `package.json`, `package-lock.json`. See plan.md, "Project Structure".

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Clear the blocking gate and capture existing state that must carry forward

- [ ] T001 Get the spec owner to confirm the folder mapping in research.md R1, or to amend R-030-1 through the normal spec process. Record who confirmed it, the date and a link under "Owner action" in `.specify/features/030-dependency-updates/research.md`. Never edit `spec.md`. If the owner changes the paths, stop and re-run `/speckit-plan` and then `/speckit-tasks` instead of continuing.
- [ ] T002 [P] Read the existing `.github/dependabot.yml` and note exactly what must carry forward: the `vue` 3.5.46 and `vite` 8.4.0 specific-version `ignore` holds and their reason comments (research R3). Also list everything that will be removed: the npm and github-actions `version-update:semver-major` ignores, the `/packages/libs/atlas-vue` npm entry, and its `flagsmith`/`unleash-proxy-client` ignores.
- [ ] T003 [P] Read `.github/workflows/ci.yml` and find the job and step where the coverage check will go. It must be the hosted-runner job that sets up Node 24 and runs the npm dependency install. Also confirm the workflow reads no `secrets.*` (research R7, R8).

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Confirm that the confirmed folder mapping still matches the repository tree

**⚠️ CRITICAL**: Depends on T001. No user story work can begin until this phase is complete.

- [ ] T004 Take a read-only inventory of manifest folders, using the detection rules in `data-model.md` `ManifestFolder.path` and `ManifestFolder.ecosystem`. Include `*.csproj` folders, since they matter for NuGet stale matching. Compare the result with "Current resolved mapping" in `.specify/features/030-dependency-updates/data-model.md`. If any folder was added or removed, go back to the owner (T001) to confirm the change, update the mapping in data-model.md, and only then continue. Use file listing only: no git, builds or network.

**Checkpoint**: The mapping is confirmed and current, so US1 and US2 can start.

---

## Phase 3: User Story 1 - Every pinned ecosystem has an update source (Priority: P1) 🎯 MVP

**Goal**: Rewrite `.github/dependabot.yml` so that it has exactly one entry per ecosystem (npm, NuGet, Docker, GitHub Actions, Terraform) covering every confirmed folder. Each entry runs weekly, groups minor and patch updates, sends majors as separate PRs, caps open PRs at 5, and uses no registries or secrets. The file must match the required shape in `contracts/dependabot-config.md`.

**Independent Test**: Quickstart Scenario 1. On the implementing PR, GitHub's Dependabot config check passes with no schema, unknown-key or missing-directory errors (AC-030-1).

### Implementation for User Story 1

- [ ] T005 [US1] Start rewriting `.github/dependabot.yml` with `version: 2` and an `updates:` list. Leave out the top-level `registries:` block (`data-model.md` `UpdateEntry.registries`). Add a header comment saying that a new manifest folder must be added in the same PR (contract invariant 6) and that `scripts/check-dependabot-coverage.mjs` enforces this.
- [ ] T006 [US1] Add the npm entry to `.github/dependabot.yml`, using `package-ecosystem` (`data-model.md` `UpdateEntry.package-ecosystem`), `directory: /` (`UpdateEntry.directory / directories`), `schedule.interval` (`UpdateEntry.schedule.interval`), `open-pull-requests-limit` (`UpdateEntry.open-pull-requests-limit`) and `groups.minor-and-patch` (`UpdateEntry.groups.minor-and-patch.update-types`). For `ignore` (`UpdateEntry.ignore`), keep only the `vue` 3.5.46 and `vite` 8.4.0 holds and their reason comments, as captured in T002. Remove the blanket semver-major ignore.
- [ ] T007 [US1] Delete the second npm entry (`/packages/libs/atlas-vue`) and its `flagsmith`/`unleash-proxy-client` ignores from `.github/dependabot.yml`. This leaves exactly one npm entry (`data-model.md` `UpdateEntry.package-ecosystem`; research R3).
- [ ] T008 [US1] Add the NuGet entry to `.github/dependabot.yml`. Use `package-ecosystem: nuget` (`data-model.md` `UpdateEntry.package-ecosystem`) and a `directories:` list (`UpdateEntry.directory / directories`) with the confirmed NuGet paths from the data-model mapping, including the `/packages/dotnet/*` glob. Use the same policy fields as T006 (`UpdateEntry.schedule.interval`, `UpdateEntry.open-pull-requests-limit`, `UpdateEntry.groups.minor-and-patch.update-types`), and no `ignore`.
- [ ] T009 [US1] Add the Docker entry to `.github/dependabot.yml`. Use `package-ecosystem: docker` (`data-model.md` `UpdateEntry.package-ecosystem`) and a `directories:` list (`UpdateEntry.directory / directories`) with the confirmed Docker paths. Use the same policy fields (`UpdateEntry.schedule.interval`, `UpdateEntry.open-pull-requests-limit`, `UpdateEntry.groups.minor-and-patch.update-types`). Keep existing `@sha256:` digest pins in the Dockerfiles as they are (G-7).
- [ ] T010 [US1] Rewrite the GitHub Actions entry in `.github/dependabot.yml`: `package-ecosystem: github-actions` (`data-model.md` `UpdateEntry.package-ecosystem`) with `directory: /` (`UpdateEntry.directory / directories`). Change the schedule from `monthly` to weekly (`UpdateEntry.schedule.interval`). Add `open-pull-requests-limit` (`UpdateEntry.open-pull-requests-limit`) and the `minor-and-patch` group (`UpdateEntry.groups.minor-and-patch.update-types`). Remove the semver-major ignore (`UpdateEntry.ignore`).
- [ ] T011 [US1] Read `infra/atlas-terraform/AGENTS.md` first. Then add the Terraform entry to `.github/dependabot.yml`: `package-ecosystem: terraform` (`data-model.md` `UpdateEntry.package-ecosystem`), with the confirmed Terraform path as its `directory` (`UpdateEntry.directory / directories`). Use the same policy fields (`UpdateEntry.schedule.interval`, `UpdateEntry.open-pull-requests-limit`, `UpdateEntry.groups.minor-and-patch.update-types`). This task makes no GCP configuration change. Provider bumps are applied only through the approval-gated `GKE deploy` workflow (research R9).
- [ ] T012 [US1] Review `.github/dependabot.yml` against `contracts/dependabot-config.md` invariants 1–6 and every `UpdateEntry` field rule in `data-model.md`. Check that there are exactly five entries, that every entry has the `minor-and-patch` group and no other group, that no `ignore` uses `dependency-name: "*"` or `version-update:semver-major`, and that nothing references secrets. Fix any differences in the same file.
- [ ] T013 [US1] Validate AC-030-1 using quickstart Scenario 1 on the implementing PR. GitHub's Dependabot config check runs on GitHub's side, not on agent compute. If it fails because `directories` or a glob is rejected, apply the research R2/R5 fallback in `.github/dependabot.yml` and record the change in `.specify/features/030-dependency-updates/research.md`.

**Checkpoint**: US1 is done when AC-030-1 passes. This is the MVP: every ecosystem now has an update source with the required policy.

---

## Phase 4: User Story 2 - Coverage stays complete as the repository grows (Priority: P2)

**Goal**: Add `scripts/check-dependabot-coverage.mjs` (Node 24 ES module, `yaml` 2.9.1) following `contracts/coverage-check.md`, and run it as one step in the existing `ci.yml` job on hosted runners (AC-030-2, G-3).

**Independent Test**: Quickstart Scenarios 2 and 3. On the PR, the CI step exits 0 and prints one summary line per ecosystem. On a throwaway PR, an unlisted `Dockerfile` folder produces `UNCOVERED docker /<folder>` and a path that doesn't exist produces `STALE <ecosystem> <path>`, both with exit 1.

**Dependency note**: The check can be built in parallel with US1, but it passes only against the US1 config. Against the current config it fails closed with POLICY/UNCOVERED errors. Ship it in the same PR as US1, or after US1.

### Implementation for User Story 2

- [ ] T014 [P] [US2] Add `"yaml": "2.9.1"` (exact version) to the root `devDependencies` in `package.json`. Make the matching edit to the root package entry (`packages[""].devDependencies`) in `package-lock.json`. `node_modules/yaml` is already resolved at 2.9.1, so don't change its version or integrity; only adjust its dev/peer/optional flags if a direct dev dependency needs that. Don't run `npm install`. The hosted CI `npm ci` checks that the lockfile is in sync (research R8, G-7).
- [ ] T015 [US2] Create `scripts/check-dependabot-coverage.mjs` as a Node 24 ES module that imports `yaml`. Implement config loading as the coverage-check contract's Input and Exit 2 rules require: read `.github/dependabot.yml` relative to the repository root, and exit 2 with a message if the file is missing, isn't valid YAML, or isn't `version: 2` (G-3, fail closed).
- [ ] T016 [US2] In `scripts/check-dependabot-coverage.mjs`, build the list of manifest folders by walking the repository tree with `node:fs`. Follow `data-model.md` `ManifestFolder.path` for the exclusions and `ManifestFolder.ecosystem` for file-to-ecosystem detection. Collect `*.csproj` folders separately, since they only count as matches for NuGet stale checks (coverage-check contract, "Detection rules"). Normalize paths to the `/`-rooted form that Dependabot uses.
- [ ] T017 [US2] In `scripts/check-dependabot-coverage.mjs`, compare the config with the repository tree. Read each entry's `directory` or `directories` (`data-model.md` `UpdateEntry.directory / directories`) and match them, supporting a single-segment `*` glob such as `/packages/dotnet/*`, without adding dependencies. Report problems in the format `<kind> <ecosystem> <path>`:
  - `UNCOVERED` for each manifest folder that isn't matched by its ecosystem's entry
  - `STALE` for each listed path or glob that matches no manifest folder of that ecosystem, where `*.csproj` folders count only for NuGet
  - `DUPLICATE` for more than one entry per ecosystem (`UpdateEntry.package-ecosystem`), or a folder listed twice
- [ ] T018 [US2] In `scripts/check-dependabot-coverage.mjs`, add `POLICY` checks for each invariant in `contracts/dependabot-config.md`. Report a `POLICY` line when any of these is wrong:
  - `data-model.md` `UpdateEntry.schedule.interval`
  - `UpdateEntry.open-pull-requests-limit`
  - `UpdateEntry.groups.minor-and-patch.update-types` (the group is missing or wrong, or another group exists)
  - `UpdateEntry.ignore` (a semver-major ignore, or a `dependency-name: "*"` with `update-types`)
  - `UpdateEntry.registries` (the block is present)
  - an unknown `package-ecosystem` value (`UpdateEntry.package-ecosystem`)
- [ ] T019 [US2] Finish the output and exit codes in `scripts/check-dependabot-coverage.mjs`, following the coverage-check contract's Output section. Print every problem line in a stable sorted order and exit 1 if there are any. Otherwise, print one summary line for each of npm, nuget, docker, github-actions and terraform, and exit 0. Unexpected errors must exit non-zero and never count as a pass (G-3).
- [ ] T020 [US2] Add one step to the existing hosted-runner job in `.github/workflows/ci.yml` identified in T003. Put it after the npm dependency install so that `yaml` resolves, and have it run `node scripts/check-dependabot-coverage.mjs` from the repository root. Don't add secrets, `pull_request_target`, or a new workflow file (research R7, R8).
- [ ] T021 [US2] Validate AC-030-2 on GitHub-hosted Actions with quickstart Scenario 2 on the implementing PR. Then run Scenario 3 on a throwaway PR: an unlisted `Dockerfile` folder must report `UNCOVERED`, and a path that doesn't exist must report `STALE`. Close the throwaway PR without merging. Record the results in `.specify/features/030-dependency-updates/quickstart.md` under the matching scenarios.

**Checkpoint**: US1 and US2 both work. The config is valid and the coverage check enforces it on every PR.

---

## Phase 5: Polish & Cross-Cutting Concerns

**Purpose**: Gates, disclosures and post-merge verification that span both stories

- [ ] T022 [P] Do a read-only check that R-030-4 holds across `.github/workflows/*.yml`: no `pull_request_target` trigger, no auto-merge workflow, `ci.yml` reads no `secrets.*`, and `gke-deploy.yml` doesn't run on pull requests and stays gated by `gke-production`. If any of these fails, escalate to the owner rather than widening this feature's scope (research R7, G-8).
- [ ] T023 [P] Draft the implementing PR description in `.specify/features/030-dependency-updates/pr-description.md`. Include:
  - a link to the owner's R1 confirmation
  - the R3 consequence: majors such as vite 8, TypeScript 7 and Node 26 types will open PRs and may use up the npm limit of 5
  - the R2 decision on one entry per ecosystem
  - Terraform being added beyond the Stack field
  - the R6 gap: Terraform CLI, the .NET SDK, and the CI Node/.NET versions aren't covered
  - the "verify on first run" items
  - the statement that merged Terraform provider bumps are applied only through the approval-gated `GKE deploy`
- [ ] T024 Merge gate for the implementing PR, which changes `.github/dependabot.yml`, `.github/workflows/ci.yml`, `scripts/check-dependabot-coverage.mjs`, `package.json` and `package-lock.json`. Merge only with explicit owner authorization and after every review, spend and deployment gate passes. Never enable auto-merge, and never infer authorization from these tasks.
- [ ] T025 After the merge, verify the first scheduled run with quickstart Scenario 4. Check that the `minor-and-patch` PRs are split per ecosystem and per folder, that every major arrives as its own PR, that no ecosystem has more than 5 open PRs, and that `*.Dockerfile` and `.slnx` files are detected. If something fails, apply the research R2/R5 fallback in a follow-up PR to `.github/dependabot.yml`, and update the `data-model.md` mapping and `scripts/check-dependabot-coverage.mjs` to match.
- [ ] T026 After the merge, verify quickstart Scenario 5 on a real Dependabot PR. Check that no repository or environment secrets are exposed, that merging still needs the normal review, and that a Terraform provider bump runs `terraform-validate.yml` and isn't applied until `gke-production` is approved. Record the outcome in `.specify/features/030-dependency-updates/quickstart.md`.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 is a hard gate. T002 and T003 are read-only and can run alongside it.
- **Foundational (Phase 2)**: T004 depends on T001 and blocks both user stories.
- **US1 (Phase 3)**: Depends on T002 and T004.
- **US2 (Phase 4)**: Depends on T003 and T004. Its implementation (T014–T020) doesn't depend on US1, but its validation (T021) needs the US1 config.
- **Polish (Phase 5)**: T022 and T023 can start once US1 and US2 are drafted. T024 needs T013, T021, T022 and T023. T025 and T026 need the merge (T024).

### User Story Dependencies

- **US1 (P1)**: No dependency on US2.
- **US2 (P2)**: Code can be written alongside US1, but it passes only once US1's config is in place. Ship it in the same PR as US1, or after US1.

### Within Each User Story

- US1: T005 → T006 → T007 → T008 → T009 → T010 → T011 → T012 → T013. All edit one file, so they run in order.
- US2: T014 can run alongside T015–T019, which all edit one file and run in order. T020 follows T019, and T021 comes last.

### Parallel Opportunities

- T002 and T003 (different files, read-only)
- T014 alongside T015–T019 (`package.json`/`package-lock.json` vs. the script)
- US1 (`.github/dependabot.yml`) alongside US2 (`scripts/`, `ci.yml`, `package*.json`)
- T022 and T023

---

## Parallel Example: User Story 1

```bash
# All US1 tasks edit .github/dependabot.yml, so they run in order. US2 can run beside them:
Task: "T005–T012 Rewrite .github/dependabot.yml"                   # agent A
Task: "T014 Add yaml 2.9.1 devDependency in package.json/package-lock.json"  # agent B
```

## Parallel Example: User Story 2

```bash
Task: "T014 Add yaml 2.9.1 devDependency in package.json and package-lock.json"
Task: "T015–T019 Implement scripts/check-dependabot-coverage.mjs"
# then: T020 ci.yml step → T021 hosted validation
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1. T001's owner confirmation is mandatory.
2. Complete Phase 2 (T004).
3. Complete US1 (T005–T013).
4. **STOP and VALIDATE**: AC-030-1 passes on the PR (quickstart Scenario 1).

### Incremental Delivery

1. Setup + Foundational → mapping confirmed and current.
2. US1 → valid Dependabot config (MVP).
3. US2 → coverage check enforced on hosted CI. Preferably ship it in the same PR as US1, so the CI step never runs against the old config.
4. Polish → R-030-4 audit, PR disclosure, gated merge, first-run verification.

### Execution Constraints (from AGENTS.md and the constitution)

- Builds, tests and checks run only on GitHub-hosted Actions runners. If hosted Actions is unavailable, queue or escalate.
- No merge without explicit owner authorization and all gates passing. These tasks grant no merge authority.
- Never edit `spec.md`. Any change to the folders in R-030-1 goes through the spec owner.

---

## Notes

- [P] tasks touch different files and don't depend on incomplete tasks.
- `data-model.md` is the source of truth for field rules. Tasks cite `Entity.field` instead of repeating the rules.
- Commit after each logical group: the US1 config, the US2 script and CI step, then the PR text.
