---
description: "Task list for atlas-vue core utilities (cn, isDev, warnOnce)"
---

# Tasks: atlas-vue core utilities

**Input**: Design documents from `.specify/features/112-atlas-vue-core-utils/`

**Prerequisites**: plan.md, spec.md (read-only symlink), research.md, data-model.md, contracts/utils-api.md, contracts/import-boundary.md, quickstart.md

**Tests**: Included. The spec's acceptance criteria (AC-112-1 to AC-112-4) explicitly require unit tests and a lint negative test.

**User stories**: The spec has no numbered user stories. The stories below are derived from its Goals, Requirements and Acceptance criteria, ordered by how many other modules depend on them:

| Story                        | Priority | Scope                                    | Spec trace                                           |
| ---------------------------- | -------- | ---------------------------------------- | ---------------------------------------------------- |
| US1 Join class names         | P1 (MVP) | `cn`, `ClassValue`, barrel + root export | R-112-1, AC-112-1, Delivers                          |
| US2 Dev-only diagnostics     | P2       | `isDev`, `warnOnce`, warning convention  | R-112-2, R-112-3, R-112-5, AC-112-2, AC-112-3, Risks |
| US3 Enforced import boundary | P3       | ESLint rule + negative test              | R-112-4, AC-112-4                                    |

**Execution rule (G-1, repository policy)**: Every typecheck, lint, test and build in this list runs on GitHub-hosted Actions only. Do not run them on local compute, the retired `atlas-sandbox` VM, or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate. No task here grants merge authority.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)
- Paths are relative to the repository root; the package is `packages/libs/atlas-vue/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the tooling assumptions from research R5/R6 and prepare the module directory

- [ ] T001 Confirm the package tooling assumptions by reading (not running) `packages/libs/atlas-vue/`: the ESLint flat-config filename (`eslint.config.*`) and whether it uses typescript-eslint; which of `vite.config.ts` / `vitest.config.ts` defines `resolve.alias` for tests; that `src/index.ts` exists and whether it already re-exports types; the `clsx` version in `package.json`; the hosted CI workflow file under `.github/workflows/` that runs the package's `typecheck`, `lint` and `test` scripts. Record the findings under "Tooling findings" at the end of `.specify/features/112-atlas-vue-core-utils/tasks.md`. If the package does not use ESLint, record the linter and apply the same patterns with its restricted-import rule in T017 (research R5)
- [ ] T002 Ensure `clsx` 2.x is a pinned runtime dependency in `packages/libs/atlas-vue/package.json` (exact version, `dependencies`, not `devDependencies`) and commit any resulting lockfile change (G-7, research R1). Add no other dependency
- [ ] T003 Create `packages/libs/atlas-vue/src/utils/index.ts` containing only `export {};` as a placeholder barrel, and create the directory `packages/libs/atlas-vue/src/utils/tests/`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Make `@atlas-vue/utils` resolve identically in TypeScript and in Vitest (research R6)

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T004 [P] Add `"@atlas-vue/utils": ["./src/utils/index.ts"]` to `compilerOptions.paths` in `packages/libs/atlas-vue/tsconfig.json`, relative to the tsconfig and without relying on `baseUrl` (research R6, TypeScript 7 note)
- [ ] T005 [P] Add the matching `resolve.alias` entry `@atlas-vue/utils` → `src/utils/index.ts` in the Vite/Vitest config file(s) recorded by T001 (`packages/libs/atlas-vue/vite.config.ts` and/or `packages/libs/atlas-vue/vitest.config.ts`)

**Checkpoint**: The alias resolves in both typecheck and tests; user stories can begin

---

## Phase 3: User Story 1 - Join class names (Priority: P1) 🎯 MVP

**Goal**: Any atlas-vue module can call `cn(...)` and get exactly `clsx` output, through `@atlas-vue/utils` or the package root entry.

**Independent Test**: Hosted CI runs `src/utils/tests/cn.test.ts` (quickstart scenario 1); every row equals `clsx`, and the spec usage example yields `"atlas-button is-active"`.

### Tests for User Story 1 ⚠️

> Write these first and confirm in the hosted CI run that they fail before T007.

- [ ] T006 [P] [US1] Write `packages/libs/atlas-vue/src/utils/tests/cn.test.ts`: a table-driven test that asserts `cn(...row)` equals `clsx(...row)` for every input form of `data-model.md` `ClassValue` (string, number, nested arrays, objects of booleans, and each falsy value `false`/`null`/`undefined`/`0`/`""`), plus the empty-output case and the spec usage example with `isActive = true, busy = false` → `"atlas-button is-active"`. Import `cn` via `../cn` (contracts/utils-api.md C-1, AC-112-1)

### Implementation for User Story 1

- [ ] T007 [US1] Implement `packages/libs/atlas-vue/src/utils/cn.ts` as the wrapper in research R2: `export function cn(...inputs: ClassValue[]): string { return clsx(inputs); }` and `export type { ClassValue } from "clsx";`, re-exporting `data-model.md` `ClassValue` unchanged. The only import is `clsx` (C-5). Add the JSDoc from contracts/utils-api.md
- [ ] T008 [US1] Replace the placeholder in `packages/libs/atlas-vue/src/utils/index.ts` with `export { cn } from "./cn";` and `export type { ClassValue } from "./cn";`
- [ ] T009 [US1] Add `export { cn } from "./utils/cn";` to `packages/libs/atlas-vue/src/index.ts`. Also add `export type { ClassValue } from "./utils/cn";` only if T001 found that the root entry already re-exports types (contracts/utils-api.md Entry points). Do not export `isDev` or `warnOnce` from the root entry

**Checkpoint**: US1 is complete and testable on its own; it is the MVP

---

## Phase 4: User Story 2 - Development-only diagnostics (Priority: P2)

**Goal**: Modules can check `isDev()` and print a one-time `[Tag]`-prefixed warning with `warnOnce(id, message)` that is silent in production and never throws.

**Independent Test**: Hosted CI runs `src/utils/tests/isDev.test.ts` and `src/utils/tests/warnOnce.test.ts` (quickstart scenarios 2–4); all cases pass with a spied `console.warn`.

### Tests for User Story 2 ⚠️

> Write these first and confirm in the hosted CI run that they fail before T012/T013.

- [ ] T010 [P] [US2] Write `packages/libs/atlas-vue/src/utils/tests/isDev.test.ts` covering every row of the `data-model.md` `Environment mode` table, using the stubbing approach in research R7: `vi.stubEnv("NODE_ENV", …)` for `"production"` → `false`, `"development"` → `true`, `"test"` → `true`, unset → `true`, with `vi.unstubAllEnvs()` in `afterEach`; then `vi.stubGlobal("process", undefined)` → `false` without throwing, and `vi.stubGlobal("process", {})` (no `env`) → `false` without throwing. Call `isDev()` synchronously in each global-stub case and restore with `vi.unstubAllGlobals()` in a `finally` before any `await` (AC-112-2, C-3)
- [ ] T011 [P] [US2] Write `packages/libs/atlas-vue/src/utils/tests/warnOnce.test.ts`. Use `vi.resetModules()` plus a dynamic `import("../warnOnce")` per test for a fresh `data-model.md` `Warning registry.warned`, and spy on `console.warn`. Cases: (a) development, same id twice then a second id → spy called twice in total, once per id, each call with exactly one argument equal to the given message (C-4); (b) `NODE_ENV=production` → no calls, then switch to development and call the same id → exactly one call, proving the id was not recorded (data-model.md state transitions). Messages use only the placeholder tag `[Example]` for `data-model.md` `Warning message.Prefix`, never a component name (R-112-4, AC-112-3)

### Implementation for User Story 2

- [ ] T012 [P] [US2] Implement `packages/libs/atlas-vue/src/utils/isDev.ts` exactly as research R3: `try { return process.env.NODE_ENV !== "production"; } catch { return false; }`. Narrowing for bundler replacement (C-2): keep the literal `process.env.NODE_ENV` expression, with no optional chaining, no `globalThis.process` alias, no destructuring, no `typeof process` pre-check, and no cached module-level value. No imports
- [ ] T013 [US2] Implement `packages/libs/atlas-vue/src/utils/warnOnce.ts` per research R4: hold `data-model.md` `Warning registry.warned` as a module-level `const warned = new Set<string>()`; return if `!isDev()` (without recording the id), return if `warned.has(id)`, otherwise `warned.add(id)` then `console.warn(message)` with that single argument. Import only `isDev` from `./isDev`. Do not validate `data-model.md` `Warning message.Prefix` or `Warning message.Body`; both are caller-owned (research R4). Add the JSDoc from contracts/utils-api.md with the `if (isDev()) warnOnce("<area>:<key>", "[Example] …")` call-site pattern (research R8). Export no reset helper (depends on T012)
- [ ] T014 [US2] Add `export { isDev } from "./isDev";` and `export { warnOnce } from "./warnOnce";` to `packages/libs/atlas-vue/src/utils/index.ts` (depends on T012, T013; same file as T008)

**Checkpoint**: US1 and US2 both work independently

---

## Phase 5: User Story 3 - Enforced import boundary (Priority: P3)

**Goal**: Lint fails if anything in `src/utils/` imports Vue, any `@atlas-vue/*` module, or a path outside `src/utils/`.

**Independent Test**: Hosted CI runs `src/utils/tests/import-boundary.test.ts` (quickstart scenario 5); every forbidden input reports a restricted-import error and the `clsx` input is clean. Package lint passes on the repository's own files.

### Tests for User Story 3 ⚠️

> Write this first and confirm in the hosted CI run that it fails before T016.

- [ ] T015 [P] [US3] Write `packages/libs/atlas-vue/src/utils/tests/import-boundary.test.ts` using the ESLint Node API (`new ESLint().lintText(source, { filePath })`, research R5) with `filePath` set to the non-existent `packages/libs/atlas-vue/src/utils/__virtual__.ts`. Implement every row of the negative-test table in contracts/import-boundary.md: each forbidden source yields ≥1 message whose `ruleId` is `no-restricted-imports` or `@typescript-eslint/no-restricted-imports`; `import { clsx } from "clsx";` yields 0 errors. Add one positive case beyond the contract table: `import { cn } from "../cn";` linted with `filePath` `packages/libs/atlas-vue/src/utils/tests/__virtual__.test.ts` yields 0 errors (contract: `../*` from `tests/` stays inside `src/utils/`). Never write a file with a forbidden import to disk

### Implementation for User Story 3

- [ ] T016 [US3] Add the restricted-import override to the ESLint flat config recorded by T001 (`packages/libs/atlas-vue/eslint.config.*`), severity `error`, using `@typescript-eslint/no-restricted-imports` if typescript-eslint is present so `import type` is covered, otherwise `no-restricted-imports`. Forbid `vue`, `vue/*`, `@vue/*` and `@atlas-vue/*` (including `@atlas-vue/utils`) for `src/utils/**`. Narrowing of the contract's "`../*` that resolves outside `src/utils/`": use two file scopes so relative escapes are blocked by depth — `src/utils/*.ts` forbids `../*`; `src/utils/tests/**` forbids `../../*` and allows `../*`. Messages state the intent from the contract table (contracts/import-boundary.md)

**Checkpoint**: All three stories are independently functional

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Export-surface check, review, and hosted validation across all stories

- [ ] T017 Write `packages/libs/atlas-vue/src/utils/tests/exports.test.ts` (quickstart scenario 6): `@atlas-vue/utils` exposes `cn`, `isDev`, `warnOnce` as functions, and the root entry `packages/libs/atlas-vue/src/index.ts` exposes `cn`. **Design conflict to resolve in review**: the T016 rule forbids both `@atlas-vue/utils` and `../../index` inside `src/utils/tests/`. Default resolution: import each of the two with a single-line `// eslint-disable-next-line <rule> -- export-surface test only` comment, and import nothing else across the boundary. If the reviewer prefers, move this file outside `src/utils/` instead and record the deviation from plan.md (depends on T008, T009, T014, T016)
- [ ] T018 [P] Review every file in `packages/libs/atlas-vue/src/utils/` (source, tests, JSDoc) for component names (R-112-4; lint cannot check this) and confirm the only runtime import across the module is `clsx` (C-5); fix any finding in place
- [ ] T019 [P] Optional (research R8, quickstart "Optional hosted check"): only if the workflow recorded in T001 already produces a production library or consumer bundle, add a step to that `.github/workflows/` file that builds with `NODE_ENV=production` and searches for a sentinel warning string taken from a test-only consumer fixture outside `src/utils/`; record "absent" or "present but never printed" in the run summary. Skip and note it if no such bundle exists
- [ ] T020 Validate on GitHub-hosted Actions per `.specify/features/112-atlas-vue-core-utils/quickstart.md`: push the task branch, open or update the PR, and confirm typecheck, lint and test pass with scenarios 1–6 green, reading results from the workflow run. Do not re-run locally; queue or escalate if hosted Actions is unavailable. Do not merge without explicit owner authorization and all review, spend and deployment gates

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 first (its findings drive T005, T009, T016, T019); T002 and T003 after T001
- **Foundational (Phase 2)**: Depends on Setup; blocks all user stories
- **User Stories (Phases 3–5)**: Each depends only on Foundational
- **Polish (Phase 6)**: T017 needs US1, US2 and US3; T018 needs all source files; T020 is last

### User Story Dependencies

- **US1 (P1)**: After Phase 2. No dependency on other stories
- **US2 (P2)**: After Phase 2. No dependency on US1 (`warnOnce` imports only `./isDev`). T014 edits the same barrel as T008, so serialize those two edits
- **US3 (P3)**: After Phase 2. The rule and negative test do not need US1/US2 code. If US3 lands first, its rule will apply to later US1/US2 files, which is intended

### Within Each User Story

- Tests are written first and must fail in the hosted CI run before implementation
- `isDev.ts` (T012) before `warnOnce.ts` (T013); implementation before barrel exports

### Parallel Opportunities

- T004 ∥ T005 (different config files)
- After Phase 2, US1, US2 and US3 can proceed in parallel, except the shared barrel `src/utils/index.ts` (T008, T014)
- Within US2: T010 ∥ T011 ∥ T012
- T018 ∥ T019 in Polish

---

## Parallel Example: User Story 1

```text
Task: "T006 Write src/utils/tests/cn.test.ts (cn vs clsx table)"
# then, after the test fails in hosted CI:
Task: "T007 Implement src/utils/cn.ts"
```

## Parallel Example: User Story 2

```text
Task: "T010 Write src/utils/tests/isDev.test.ts"
Task: "T011 Write src/utils/tests/warnOnce.test.ts"
Task: "T012 Implement src/utils/isDev.ts"
# then T013 (warnOnce.ts), then T014 (barrel)
```

## Parallel Example: User Story 3

```text
Task: "T015 Write src/utils/tests/import-boundary.test.ts"
# then T016 (ESLint override)
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1: Setup (T001–T003)
2. Phase 2: Foundational (T004–T005)
3. Phase 3: US1 (T006–T009)
4. **STOP and VALIDATE** in the hosted CI run: quickstart scenario 1 passes and `cn` is importable from the root entry

### Incremental Delivery

1. Setup + Foundational → alias resolves
2. US1 → `cn` available (MVP)
3. US2 → `isDev` / `warnOnce` available
4. US3 → boundary enforced by lint
5. Polish → export surface, review, full quickstart validation on hosted Actions

---

## Notes

- Never edit `spec.md`; it is a symlink to the approved spec
- Utils source, tests and docs use only the placeholder tag `[Example]`
- Commit after each task or logical group; merges follow the normal gates only

## Tooling findings

_Filled in by T001._
