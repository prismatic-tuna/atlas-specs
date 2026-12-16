---
description: "Task list for 105-frontend-toolchain"
---

# Tasks: Frontend toolchain

**Input**: Design documents from `.specify/features/105-frontend-toolchain/`

**Prerequisites**: plan.md, spec.md (symlink to `specs/105-frontend-toolchain.md`, read-only), research.md, data-model.md, contracts/, quickstart.md

**Tests**: The spec requires two kinds of test: the custom ESLint rules' tests (R-105-5, AC-105-2) and a hook test script (AC-105-3). Only those are included. Each one is written before the code it tests and must fail until that code exists.

**Organization**: The spec has no user stories. The three stories below come from its Goals, Requirements and Acceptance criteria, in priority order:

| Story                                                            | Priority | Covers                                                                |
| ---------------------------------------------------------------- | -------- | --------------------------------------------------------------------- |
| US1 Empty workspace installs, type-checks and builds             | P1 (MVP) | R-105-1, R-105-2, R-105-3 (`typecheck`, `build`), R-105-4             |
| US2 One lint/format config with a self-tested custom-rule plugin | P2       | R-105-3 (`lint`, `format:check`, `test`), R-105-5, AC-105-1, AC-105-2 |
| US3 Root pre-commit hook scoped to the workspace                 | P3       | R-105-6, AC-105-3                                                     |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: The user story the task belongs to (US1, US2, US3)
- Paths are relative to the repository root.

## Conventions for every task

- **Citations.** `data-model.md` `E-n.field` means the row or item named `field` in entity E-n of `data-model.md`. "E-n Rules" means the **Rules.** list under that entity. The data model is the source of truth for those values. Tasks don't repeat them.
- **Where checks run (G-1, repository policy).** Every `npm`, `npx`, `nx`, Node, ESLint, Vitest or hook-test command runs **only on a GitHub-hosted Actions runner**. Don't run them on local compute, the shared GKE cluster or the retired `atlas-sandbox` VM. This feature adds no workflow, because `.github/workflows/` has a different owner (research R-11). If no hosted job is available, queue the validation task or escalate it. Don't run it some other way.
- **Fail closed (G-3).** Never set `legacy-peer-deps`, `--force`, `|| true` or `--passWithNoTests`.
- **Scope.** Create only the files in plan.md › Project Structure › Source Code, plus any `<rule>.js` files that a later spec adds. Don't add toolchain files at the repo root other than inside `.husky/`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create the workspace folder skeleton and the static files that depend on nothing.

- [ ] T001 Create empty folders by adding `apps/atlas-monorepo/packages/libs/.gitkeep` and `apps/atlas-monorepo/packages/utils/.gitkeep`. Don't put a `package.json` anywhere under `packages/` (research R-4).
- [ ] T002 [P] Create `apps/atlas-monorepo/.nvmrc` as defined in `data-model.md` E-2 (Node pin). It must agree with `data-model.md` `E-1.engines.node`.
- [ ] T003 [P] Create `apps/atlas-monorepo/.env.example` as defined in `data-model.md` E-9: comments only, no variables, no values (G-2).

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The workspace manifest, Nx config and lockfile. Every story installs from these.

**⚠️ CRITICAL**: No user story can be validated until T006 has produced a committed lockfile.

- [ ] T004 Create `apps/atlas-monorepo/package.json` with these fields:
  - `data-model.md` `E-1.name`, `E-1.private`, `E-1.type`, `E-1.workspaces` and `E-1.engines.node`.
  - `data-model.md` `E-1.devDependencies`, using the exact-pin package set from plan.md › Primary Dependencies. This includes `@eslint/js` pinned to the ESLint 10 major (research R-6) and the root `typescript` pinned to an exact 6.0.x (research R-1). Take versions from the existing lockfile where research R-1/R-2 name them, otherwise use the newest release of the named major. Add no TypeScript 7 here: no project in this feature compiles TypeScript.
  - `data-model.md` `E-1.scripts`: all eight entries (`lint`, `format:check`, `typecheck`, `build`, `test`, `test:lint-rules`, `test:hooks`, `prepare`), with the exact commands in `contracts/workspace-scripts.md`.
  - Follow `data-model.md` E-1 Rules: no `dependencies`, no root TypeScript 7, no `@nx/*`.
  - Leave out the `lint-staged` block. T019 adds it.
- [ ] T005 [P] Create `apps/atlas-monorepo/nx.json` with `data-model.md` `E-3.namedInputs.default`, `E-3.namedInputs.sharedGlobals`, `E-3.namedInputs.production`, `E-3.targetDefaults.build`, `E-3.targetDefaults.typecheck` / `test` / `lint`, `E-3.plugins` and `E-3.defaultBase`. Add no `release` block (data-model.md E-3; versioning is out of scope).
- [ ] T006 Generate `apps/atlas-monorepo/package-lock.json` from T004's `package.json` (depends on T004). Run `npm install --package-lock-only --ignore-scripts` with Node 24 on a GitHub-hosted runner, then commit the output unedited. Don't write or edit it by hand. It must satisfy the lockfile item in `data-model.md` E-1 Rules. If resolution reports `ERESOLVE` or a `typescript` peer conflict, stop and escalate (plan.md › Open points 1). Don't relax peer resolution.

**Checkpoint**: The manifest, Nx config and lockfile are committed, and `npm ci` can run on a hosted runner.

---

## Phase 3: User Story 1 - Empty workspace installs, type-checks and builds (Priority: P1) 🎯 MVP

**Goal**: `apps/atlas-monorepo/` is an Nx npm workspace pinned to Node 24, with one strict `tsconfig.base.json`. It installs reproducibly, and its `typecheck` and `build` scripts go through Nx and pass with no projects.

**Independent Test**: On a hosted runner, run quickstart.md steps 1, 5 and 6, then `npm run typecheck && npm run build` in `apps/atlas-monorepo/`. Everything exits 0, and `npm ls typescript` shows 6.0.x at the root. This also settles the two main risks: the TypeScript peer split (research R-1) and empty `run-many` (research R-3).

### Implementation for User Story 1

- [ ] T007 [P] [US1] Create `apps/atlas-monorepo/tsconfig.base.json` with `data-model.md` `E-4.strict`, `E-4.noUncheckedIndexedAccess`, `E-4.noImplicitOverride`, `E-4.target` / `lib`, `E-4.module` / `moduleResolution`, `E-4.verbatimModuleSyntax`, `E-4.isolatedModules` and `E-4.skipLibCheck`. Follow `data-model.md` E-4 Rules: no `files`, `include` or `references`, and no options that TS 7 removed. Don't set `exactOptionalPropertyTypes`.
- [ ] T008 [US1] Validate US1 on a GitHub-hosted runner (depends on T002–T007). Use `actions/setup-node` with `node-version-file: apps/atlas-monorepo/.nvmrc`, then run quickstart.md steps 1, 5 and 6, plus `npm run typecheck` and `npm run build` in `apps/atlas-monorepo/`. Record each exit code in the PR description.
  - If `typecheck` or `build` exits non-zero because no project defines the target, record that. T015 then adds the research R-3 `nx:noop` fallback.
  - If step 1 shows a peer conflict, stop and escalate (quickstart.md › If a step fails).

**Checkpoint**: US1 is done. The empty workspace installs and type-checks and builds through Nx (or, for those two scripts, has a recorded R-3 fallback for T015 to apply).

---

## Phase 4: User Story 2 - One lint/format config with a self-tested custom-rule plugin (Priority: P2)

**Goal**: This story adds the flat ESLint config, the Prettier config, and the `tools/eslint-rules` Nx project, which is an empty `atlas` plugin with a self-test. With those in place, `lint`, `format:check`, `test` and `test:lint-rules` pass, and that completes AC-105-1 and AC-105-2.

**Independent Test**: On a hosted runner, run quickstart.md steps 2, 3 and 7 in `apps/atlas-monorepo/`. They exit 0, and `nx show projects` prints only `eslint-rules`. Negative check N-2 makes `test:lint-rules` fail.

### Tests for User Story 2 (required by R-105-5 / AC-105-2) ⚠️

> Write these first. `plugin.test.js` must fail until T011, T014 and T015 exist.

- [ ] T009 [P] [US2] Write the self-test `apps/atlas-monorepo/tools/eslint-rules/plugin.test.js` (`data-model.md` `E-7.plugin.test.js`). It is a Vitest file covering assertions 1–4 in `contracts/eslint-rules-plugin.md` › Self-test:
  - The default export's shape matches `data-model.md` `E-7.index.js`.
  - Every exported rule has the fields that `data-model.md` `E-7.<rule>.js` requires, and a sibling `<rule>.test.js` as `data-model.md` `E-7.<rule>.test.js` requires.
  - There are no orphan `*.js` files. The check skips `index.js`, `*.test.js` and `vitest.config.js`.
  - `eslint.config.js` loads through the ESLint Node API, and linting an empty TS snippet gives no config errors.
  - Use only `node:fs`, `node:path` and `eslint`. No network and no Git.
- [ ] T010 [P] [US2] Create `apps/atlas-monorepo/tools/eslint-rules/vitest.config.js` (ESM) with a Node environment that includes only `tools/eslint-rules/**/*.test.js`. Don't set `passWithNoTests` (contracts/workspace-scripts.md › Error semantics).

### Implementation for User Story 2

- [ ] T011 [P] [US2] Create `apps/atlas-monorepo/tools/eslint-rules/index.js`. It is the ESM plugin shell from `contracts/eslint-rules-plugin.md` › Module shape and must satisfy `data-model.md` `E-7.index.js`. Ship it with zero rules (research R-7). Don't port the atlas-vue rules.
- [ ] T012 [P] [US2] Create `apps/atlas-monorepo/.prettierrc.json` with every option in `data-model.md` E-6 (`E-6.semi`, `E-6.trailingComma`, `E-6.singleQuote`, `E-6.printWidth`, `E-6.tabWidth`, `E-6.endOfLine`, `E-6.arrowParens`, `E-6.vueIndentScriptAndStyle`, `E-6.overrides`). Add no Prettier plugins (research R-8).
- [ ] T013 [P] [US2] Create `apps/atlas-monorepo/.prettierignore` with the entries listed for `.prettierignore` in `data-model.md` E-6. `!.env.example` must come after `.env.*`.
- [ ] T014 [US2] Create `apps/atlas-monorepo/eslint.config.js` (depends on T011). It is an ESM flat config with the five ordered entries in `data-model.md` E-5, and it registers the T011 plugin as `atlas` with no `atlas/*` rules turned on. Follow the E-5 rule: no formatting rules, no type-checked typescript-eslint configs, no `eslint-config-prettier`, and no Nx module-boundary rule (research R-6).
- [ ] T015 [US2] Create `apps/atlas-monorepo/tools/eslint-rules/project.json` for the Nx project `eslint-rules` (depends on T010, T014). It must satisfy `data-model.md` `E-7.project.json`, with:
  - a `lint` target: `nx:run-commands` running `eslint tools/eslint-rules`, with `cwd` set to `{workspaceRoot}`
  - a `test` target: `nx:run-commands` running `vitest run --config tools/eslint-rules/vitest.config.js`, with `cwd` set to `{workspaceRoot}`
  - only if T008 recorded an empty-`run-many` failure: `typecheck` and `build` targets that use the `nx:noop` executor (research R-3)

  Don't add a `package.json` to `tools/eslint-rules/` (research R-4).

- [ ] T016 [US2] Validate US2 on a GitHub-hosted runner (depends on T009–T015). Run quickstart.md steps 2, 3 and 7 in `apps/atlas-monorepo/`, then negative check N-2 on a throwaway branch. Record each result in the PR description. If `format:check` needs a base ref on a fresh checkout, record that as a finding for the spec owner. Don't weaken the script.

**Checkpoint**: US1 and US2 both work. AC-105-1 and AC-105-2 pass on hosted CI.

---

## Phase 5: User Story 3 - Root pre-commit hook scoped to the workspace (Priority: P3)

**Goal**: A Husky 9 `pre-commit` at the repository root runs the workspace's `lint-staged` only when added, copied, modified or renamed files under `apps/atlas-monorepo/` are staged. Otherwise it exits 0 without starting `npx`.

**Independent Test**: On a hosted runner, `npm run test:hooks` in `apps/atlas-monorepo/` exits 0, with cases T-1 to T-5 from `contracts/pre-commit-hook.md` passing (quickstart.md step 4). The test needs no `node_modules`, so it doesn't depend on US2.

### Tests for User Story 3 (required by AC-105-3) ⚠️

> Write this first. It must fail until T018 exists.

- [ ] T017 [P] [US3] Write `.husky/test-pre-commit.sh`, a dependency-free Bash script (`set -euo pipefail`), following `contracts/pre-commit-hook.md` › Test and research R-10:
  - Create a temporary Git repo with `mktemp -d`, remove it in a `trap ... EXIT`, and set `user.name` and `user.email` locally in that repo.
  - Copy in the repo's `.husky/pre-commit`. Find the repo through the script's own location, not the cwd, because `test:hooks` calls it from `apps/atlas-monorepo/`.
  - Put a stub `npx` first on `PATH`. It appends its `pwd` and arguments to a log file and exits with a code chosen by the test.
  - Run the hook from the temp repo root for cases T-1 to T-5, and check the expected call count, the arguments, the cwd `apps/atlas-monorepo` and the hook's exit code.
  - Print one PASS or FAIL line per case. Exit non-zero if any case fails.
- [ ] T018 [P] [US3] Create `.husky/pre-commit`, implementing `data-model.md` E-8 (Hook) exactly as in `contracts/pre-commit-hook.md` › Behaviour steps 1–4:
  - POSIX `sh` only, with no Husky 8 `husky.sh` sourcing line.
  - Exit 0 before any `npx` call when the filtered `git diff --cached` list is empty.
  - Otherwise `cd apps/atlas-monorepo` and run `npx --no-install lint-staged`, passing its exit code through.
- [ ] T019 [US3] Add the `lint-staged` block to `apps/atlas-monorepo/package.json` as `data-model.md` `E-1.lint-staged`, with the exact glob-to-commands map in `contracts/pre-commit-hook.md` › lint-staged config (depends on T004). This adds no dependency, so `package-lock.json` doesn't change. If it does change, regenerate it with T006's method.
- [ ] T020 [US3] Validate US3 on a GitHub-hosted runner (depends on T017–T019). Run quickstart.md step 4 (`npm run test:hooks` in `apps/atlas-monorepo/`) and record the T-1 to T-5 results in the PR description.

**Checkpoint**: All three stories work on their own. AC-105-3 passes on hosted CI.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Checks that cover all stories, and the handoff to the spec owner.

- [ ] T021 [P] Review the files changed under `apps/atlas-monorepo/` and `.husky/` against plan.md › Project Structure › Source Code. Check:
  - no extra root toolchain files (D-100-1)
  - no `.env` file (G-2)
  - no `.npmrc` unless the spec owner approved `engine-strict` (plan.md › Open points 5)
  - every version in `apps/atlas-monorepo/package.json` is exact, as `data-model.md` `E-1.devDependencies` requires (G-7)
- [ ] T022 Run the whole of `.specify/features/105-frontend-toolchain/quickstart.md` on a GitHub-hosted runner: steps 1–7, plus negative checks N-1, N-3 and N-4 on throwaway branches. Record every outcome in the PR description. If a step fails, follow quickstart.md › If a step fails. Don't patch around it.
- [ ] T023 Copy plan.md › Open points 1–7 from `.specify/features/105-frontend-toolchain/plan.md` into the PR description, together with the results of T008, T016 and T020 and the unowned hosted-job dependency (G-1, research R-11). Mark the PR as needing explicit owner authorisation to merge. This task grants no merge authority.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: T004 and T005 can start right away. T006 depends on T004 and a hosted runner. Phase 2 blocks all story validation.
- **US1 (Phase 3)**: Depends on Phase 2.
- **US2 (Phase 4)**: Depends on Phase 2. T015's optional `nx:noop` targets depend on T008's result. Everything else in US2 is independent of US1.
- **US3 (Phase 5)**: Its files (T017, T018) depend on nothing. T019 edits `package.json`, so it comes after T004. T020 needs a hosted runner but not `npm ci` results from US1 or US2.
- **Polish (Phase 6)**: Depends on all three stories.

### User Story Dependencies

- **US1 (P1)**: Foundational only.
- **US2 (P2)**: Foundational only. It reads T008's R-3 outcome to decide whether to add `nx:noop` targets.
- **US3 (P3)**: T004 only (for `test:hooks` and the `lint-staged` block). It is independent of US1 and US2.

### Within Each Story

- Tests (T009, T010, T017) come before the code they test and must fail first.
- `index.js` (T011) comes before `eslint.config.js` (T014), and both come before `project.json` (T015).
- Hosted validation (T008, T016, T020) is the last task of each story.

### Parallel Opportunities

- Setup: T002 and T003 in parallel after T001.
- Foundational: T004 and T005 in parallel.
- US1: T007 can start in parallel with Phase 2.
- US2: T009, T010, T011, T012 and T013 in parallel (all different files).
- US3: T017 and T018 in parallel, and both in parallel with all of US1 and US2.
- Polish: T021 in parallel with T022.

---

## Parallel Example: User Story 2

```bash
# Tests first, together:
Task: "Write self-test in apps/atlas-monorepo/tools/eslint-rules/plugin.test.js"
Task: "Create apps/atlas-monorepo/tools/eslint-rules/vitest.config.js"

# Then the independent config files, together:
Task: "Create plugin shell apps/atlas-monorepo/tools/eslint-rules/index.js"
Task: "Create apps/atlas-monorepo/.prettierrc.json"
Task: "Create apps/atlas-monorepo/.prettierignore"
```

## Parallel Example: User Story 3

```bash
Task: "Write hook test .husky/test-pre-commit.sh"
Task: "Create hook .husky/pre-commit"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 (Setup), then Phase 2 (Foundational). T006 needs a hosted runner.
2. Phase 3 (US1): `tsconfig.base.json`, then hosted validation T008.
3. **Stop and validate.** T008 settles research R-1 (TypeScript peer split) and R-3 (empty `run-many`), the two biggest risks, before any lint work starts.

### Incremental Delivery

1. Setup + Foundational: the manifest and lockfile are committed.
2. US1: install, typecheck and build are green (the MVP).
3. US2: lint, format and test are green, so AC-105-1 and AC-105-2 are fully met.
4. US3: the commit hook works and AC-105-3 is met.
5. Polish: the full quickstart, negative checks and the handoff to the spec owner.

### Parallel Team Strategy

After Phase 2, one worker takes US1 and then US2, since US2 may need T008's result. A second worker takes US3 at the same time.

---

## Notes

- `spec.md` is the approved spec and is never edited. Spec issues (plan.md › Open points 1–7) go to the spec owner through T023.
- AC-105-1's literal `npm run lint format:check …` command is not used. The `&&` chain in `contracts/workspace-scripts.md` replaces it (research R-12).
- Commit after each task or logical group. Each checkpoint can be validated on its own.
