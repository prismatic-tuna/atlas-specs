---
description: "Task list for SPEC-116 atlas-vue component family contract"
---

# Tasks: atlas-vue component family contract

**Input**: Design documents from `.specify/features/116-atlas-vue-component-families/`

**Prerequisites**: plan.md, spec.md (symlink to the approved spec, read-only), research.md, data-model.md, contracts/ (`family-layout.md`, `domain-imports.md`, `i18n-lint.md`, `check-families.md`), quickstart.md

**Tests**: Included. The spec's acceptance criteria are themselves tests (AC-116-1 "`domain-imports` rule tests", AC-116-2 "i18n lint rule tests", AC-116-3/4 "stylesheet check" and "family layout check script"). Within each story, write the tests first and make sure they fail before implementing.

**User stories**: The spec has no prioritised user stories. Each story below maps to one acceptance criterion, in AC order: US1 = AC-116-1, US2 = AC-116-2, US3 = AC-116-3, US4 = AC-116-4.

**Field constraints**: `data-model.md` is the canonical source. Tasks cite it as `data-model.md` `Entity.field` and don't restate it.

**Where checks run**: Builds, tests, lint and `check:families` run only in the hosted `quality` job of `.github/workflows/ci.yml` (G-1, repository `AGENTS.md`). Never run them on agent compute, the retired `atlas-sandbox` VM, or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate. "Validate" in this file means reading the hosted job log on the feature PR.

**Merge**: Nothing in this file authorises a merge. A merge needs explicit owner authorisation and every gate, including the package's CodeRabbit review and the bundle size tests.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: The user story the task belongs to (US1–US4)
- Paths are relative to the repository root. `atlas-vue/` below means `packages/libs/atlas-vue/`.

---

## Phase 1: Setup (Gates and shared configuration)

**Purpose**: Clear the plan's blocking items, then make the package config ready for the new checks and test layout.

- [ ] T001 Get the spec owner's confirmation for plan.md blocking item 1 (closed, shrink-only legacy baseline) and for the axe-core 4.14.1 + jsdom 27.4.0 choice (research.md R4). Record both, with date and confirmer, under "Blocking items" in `.specify/features/116-atlas-vue-component-families/plan.md`. **STOP** if either is refused.
- [ ] T002 Check plan.md blocking item 2 by reading the published entries only. `PrimitiveProps` must be exported from `packages/libs/atlas-vue/src/components/Primitive/index.ts`, `warnOnce` from `packages/libs/atlas-vue/src/utils/index.ts`, and an augmentable `AtlasMessages` interface from `packages/libs/atlas-vue/src/locale/index.ts`. If any is missing, **STOP** and escalate to the owning module. Do not add them in this feature (G-6, G-8, research.md R2).
- [ ] T003 [P] In `packages/libs/atlas-vue/package.json`, add exact-pinned devDependencies `jsdom` 27.4.0, `axe-core` 4.14.1 and `postcss` (the exact version already in `package-lock.json`). Add the script `"check:families": "node --test scripts/*.test.mjs && node scripts/check-families.mjs"`. Update only the `atlas-vue` workspace entry in `package-lock.json`; it must add no new transitive packages (G-7). Hosted `npm ci` confirms it.
- [ ] T004 [P] In `packages/libs/atlas-vue/tsconfig.json`, add the path alias `"@atlas-vue/testing-support": ["./src/tests/support/index.ts"]` and add `src/components/*/tests` to `exclude` so tests never reach build or declaration output (research.md R6).
- [ ] T005 [P] In `packages/libs/atlas-vue/tsconfig.test.json`, add `src/components/*/tests` to `include` (research.md R6).
- [ ] T006 [P] In `packages/libs/atlas-vue/vitest.config.ts`, add the glob `src/components/*/tests/**/*.test.ts` to `include` next to the existing `src/tests/**/*.test.ts`. Use the glob only, with no family names (R-116-12). Confirm the alias from T004 resolves in Vitest the same way `vite.config.ts` derives aliases from tsconfig `paths`.

---

## Phase 2: Foundational (Blocking prerequisites)

**Purpose**: The legacy baseline, the `check-families` CLI skeleton (discovery, baseline validation, exit codes, output) and its CI wiring. US1 reads the baseline. US3 and US4 add checks to the skeleton.

**⚠️ CRITICAL**: No user story work starts until this phase is complete, and T001–T002 have passed.

- [ ] T007 [P] Create `packages/libs/atlas-vue/scripts/family-baseline.json` with the `$comment` from data-model.md and one entry for each of the 27 existing families under `atlas-vue/src/components/` (Avatar … Tooltip, not `Primitive`). Follow `data-model.md` `LegacyBaseline.keys` and `LegacyBaseline.values`. Seed each entry from research.md R1: `types`, `stylesheet`, `registration`, `tests` and `messages` where they apply, plus `logic` for Busy and Field. Seeded values are provisional: T032 makes them exact against `LegacyBaseline.staleness`. This is the only time families may be added to the file.
- [ ] T008 [P] Create `packages/libs/atlas-vue/scripts/check-families.test.mjs` (`node:test`). Add a helper that builds fixture trees in `os.tmpdir()` with `node:fs` and never reads the real `src/`. Add the foundation cases from contracts/check-families.md: baseline file missing → exit 2, invalid baseline JSON → exit 2, missing `src/components` → exit 2, `baseline-unknown-family`, `baseline-unknown-check`, and a `NewThing/` folder that is in no list is discovered and checked. Also cover `--json` output shape and the human output line format.
- [ ] T009 Create `packages/libs/atlas-vue/scripts/check-families.mjs` as a Node 24 ES module with exported pure functions and a CLI (`--root`, `--baseline`, `--json`), following contracts/check-families.md "CLI", "Exit codes", "Discovery" and "Baseline validation". Contents:
  - export the `CHECK_IDS` list
  - discover families from disk, excluding `Primitive` and `index.ts`, and derive name and slug per `data-model.md` `Family.name` and `Family.slug`. A folder name that breaks `Family.name` is a check failure, not a skip (G-3).
  - load and validate the baseline per `data-model.md` `LegacyBaseline.keys`, `LegacyBaseline.values` and `LegacyBaseline.absence`
  - run a check registry and apply baseline skips. A baselined check that passes is reported as `baseline-stale` (`data-model.md` `LegacyBaseline.staleness`).

  The registry starts empty; US3 and US4 add to it. Make T008 pass.

- [ ] T010 [P] In `.github/workflows/ci.yml`, add `npm run check:families -w atlas-vue` to the `quality` job right after `npm run lint`, on the existing GitHub-hosted runner. Add no new jobs or runners.

**Checkpoint**: On the feature PR, the hosted `quality` job runs `check:families`, the T008 tests pass, and the real tree exits 0.

---

## Phase 3: User Story 1 – Import boundaries are enforced by lint (AC-116-1) 🎯 MVP

**Goal**: A family that imports another family's internal file, the root entry, flags or policy fails lint, through one rule that finds the family from the file path. No family list remains in `eslint.config.js`.

**Independent Test**: On the hosted run, `npm run test:lint-rules` passes every case in contracts/domain-imports.md, and `npm run lint` reports no `atlas/domain-imports` errors on the tree. `eslint.config.js` no longer contains `atlasFamilies` (quickstart.md scenario 1).

### Tests for User Story 1

- [ ] T011 [P] [US1] Extend `eslint-rules/domain-imports.test.js` with every row of contracts/domain-imports.md "Test cases". Run each case as a static `import`, a re-export `export … from`, and a dynamic `import()`, in both a `.ts` and a `.vue` file under `src/components/Card/`. Include the cases for:
  - a baseline family and a non-baseline family, using a fixture baseline file
  - `@atlas-vue/testing-support` inside and outside `tests/`
  - `import(someVar)`
  - a `NewThing/` family with no config change
  - `class-variance-authority` from `variants.ts`, which passes, and from a `.vue` part, where the rule doesn't handle it (row 13)

### Implementation for User Story 1

- [ ] T012 [US1] Create `eslint-rules/domain-imports.js` (`atlas/domain-imports`) per contracts/domain-imports.md:
  - **Family**: work out the family from the POSIX-normalised `context.filename` per `data-model.md` `Family.name`. Skip `Primitive`.
  - **In tests**: detect it from the path.
  - **Specifiers**: collect them from `ImportDeclaration`, `ExportAllDeclaration`, `ExportNamedDeclaration` and `ImportExpression`, including `.vue` `<script>` blocks through `vue-eslint-parser`. A non-literal dynamic specifier reports `notAllowed`.
  - **Decision table**: apply rows 1–13 in order, first match wins, with the exact message IDs and texts.
  - **Row 3**: tie the `class-variance-authority` allowance to `variants.ts` per `data-model.md` `Family.variants`.
  - **Baseline option**: read the `{ baseline }` option once per lint run. Allow `@atlas-vue/types` only when the family's entry lists `types` (`data-model.md` `LegacyBaseline.values`). A missing or unreadable baseline file is a rule error, not an allow (G-3).

  Make T011 pass.

- [ ] T013 [US1] Edit `eslint.config.js`:
  - remove the `atlasFamilies` array, the `...atlasFamilies.map(...)` block and the `atlasComponentImports` block for `atlasSrc + "/components/**/*.{vue,ts}"`
  - register `domain-imports` in the local `atlas` plugin, set to `"error"` for `packages/libs/atlas-vue/src/components/**/*.{ts,vue}` with `{ baseline: "packages/libs/atlas-vue/scripts/family-baseline.json" }`
  - remove the family-specific uses of the local `atlas-dynamic/imports` rule that the new rule replaces

  Leave the Primitive, composables, locale, registry, plugin, builder, flags, policy, router and tests blocks unchanged (research.md R3).

**Checkpoint**: US1 passes its independent test on the hosted run.

---

## Phase 4: User Story 2 – Untranslated text fails lint unless exempted with a reason (AC-116-2)

**Goal**: A literal user-facing string in a template fails lint. The same line passes when it carries `i18n-exempt: <reason>`. Disabling the i18n rules without a reason, or for a whole file, fails.

**Independent Test**: On the hosted run, `npm run test:lint-rules` passes every case in contracts/i18n-lint.md, and `npm run lint` is clean on the tree (quickstart.md scenario 2).

### Tests for User Story 2

- [ ] T014 [P] [US2] Create `eslint-rules/i18n-exempt.test.js` with every row of contracts/i18n-lint.md "Test cases", run against `src/components/Card/CardHeader.vue` (plus a `.ts` file for the `fileWide` case). Use the same parser and rule config as `eslint.config.js` so the `vue/no-bare-strings-in-template` and `T_MESSAGE` rows check the real combined behaviour. Add cases for:
  - `eslint-disable-line`
  - a directive that names no guarded rule, which is ignored
  - an exempt directive that suppresses nothing, which fails through `reportUnusedDisableDirectives`

### Implementation for User Story 2

- [ ] T015 [US2] Create `eslint-rules/i18n-exempt.js` (`atlas/i18n-exempt`) per contracts/i18n-lint.md:
  - **Guarded rules**: `vue/no-bare-strings-in-template`, `vue/no-restricted-syntax`, `no-restricted-syntax`
  - **Directives**: scan `sourceCode.getAllComments()`, plus template HTML comments through the `vue-eslint-parser` token store
  - **Reasons**: report `missingReason` unless the description matches `/^i18n-exempt:\s*\S.{2,}/`
  - **File-wide disables**: report `fileWide` for any file-wide disable of a guarded rule
  - **`keyPrefix: "family"` option**: the first `t()` argument in `src/components/<Family>/**` must start with the family slug (`data-model.md` `Family.slug`, key form per `data-model.md` `MessageSet`).

  _Narrowing beyond the contract:_ skip `keyPrefix` for families whose baseline entry lists `messages`. Legacy keys are still central (research.md R1), and enforcing the prefix on them would break `main`. Make T014 pass.

- [ ] T016 [US2] Edit `eslint.config.js`. This file is also touched by T013, so do it after T013.
  - register `i18n-exempt` in the local `atlas` plugin at `"error"` for `packages/libs/atlas-vue/src/**/*.{ts,vue}`, ignoring `src/**/tests/**`
  - give `packages/libs/atlas-vue/src/components/**` the options `{ keyPrefix: "family", baseline: "packages/libs/atlas-vue/scripts/family-baseline.json" }`
  - set `linterOptions.reportUnusedDisableDirectives: "error"` for `packages/libs/atlas-vue/src/**`

  Keep the existing bare-string and `T_CALL` rules unchanged.

- [ ] T017 [US2] Find every existing disable directive for a guarded rule under `packages/libs/atlas-vue/src/**` (excluding tests) that the new rules would reject. Missing reasons, file-wide disables and unused directives are all rejected. Fix only the comments: add `-- i18n-exempt: <reason>` where the literal is genuinely exempt (a brand name, for example), or delete unused directives. If a fix needs real code changes (moving text into `t()`), don't make it. List it for the owner instead, because family migration is out of scope.

**Checkpoint**: US2 passes its independent test on the hosted run. US1 still passes.

---

## Phase 5: User Story 3 – Literal colours and other stylesheet violations fail the check (AC-116-3)

**Goal**: The `stylesheet` check rejects literal colours, plus the other R-116-4, R-116-6 and R-116-11 violations, in every family stylesheet that isn't baselined for `stylesheet`.

**Independent Test**: On the hosted run, the `check:families` `node --test` stylesheet fixtures behave as listed in contracts/check-families.md, and the real tree exits 0 (quickstart.md scenario 3).

### Tests for User Story 3

- [ ] T018 [P] [US3] Add the stylesheet fixtures from contracts/check-families.md "Tests" to `packages/libs/atlas-vue/scripts/check-families.test.mjs`. The required ones:
  - `#fff`, `oklch(50% 0.1 200)` and `red` fail
  - `var(--atlas-color-text-primary-default)` passes
  - `var(--spacing)` with no fallback fails
  - `.atlas-card--open` fails
  - `margin-left: 0` fails
  - a missing `card.css` fails
  - a rule outside `@layer components` fails

  Add these too:
  - `color-mix()` over `var(--atlas-*)` and the allowed keywords passes, and `color-mix()` with a literal colour fails
  - a class `.atlas-button` inside `card.css` fails
  - an undeclared `--atlas-card-gap` fails, and the same token declared in the file passes
  - an unparseable stylesheet exits 2

### Implementation for User Story 3

- [ ] T019 [US3] Implement the `stylesheet` check in `packages/libs/atlas-vue/scripts/check-families.mjs`. Parse with `postcss` and walk rules and declarations (research.md R5). Failures:
  - **File and layer**: a missing `<slug>.css` (`data-model.md` `Family.stylesheet`); rules outside the layer (`data-model.md` `Stylesheet.layer`)
  - **Class names**: classes that break `data-model.md` `Stylesheet.class selectors`
  - **Colours**: colour values that break `data-model.md` `Stylesheet.colour values`. That is canonical. contracts/check-families.md and research.md R5 are stricter about `color-mix()` keyword arguments, so follow data-model.md.
  - **Theme variables**: those with no fallback (`data-model.md` `Stylesheet.theme values`)
  - **Family tokens**: tokens used but not declared in the file (`data-model.md` `Stylesheet.family tokens`)
  - **State modifiers**: classes that encode state, using the research.md R9 list (`data-model.md` `Part.state`)
  - **Physical properties**: any physical property (`data-model.md` `Stylesheet.properties`). Export a `PHYSICAL_PROPERTIES` list ported from `packages/libs/atlas-vue/src/tests/styles/logicalProperties.test.ts` and leave that test as it is.

  A stylesheet that can't be parsed is exit 2 (G-3). Report `file:line` from postcss source positions. Make T018 pass.

**Checkpoint**: US3 passes its independent test on the hosted run.

---

## Phase 6: User Story 4 – Every family has an entry, a layered stylesheet and accessibility checks (AC-116-4)

**Goal**: `check-families` checks every discovered family against the layout contract: `entry`, `types`, `messages`, `variants`, `naming`, `primitive`, `logic`, `tests` and `registration`, plus `stylesheet` from US3. Family tests can call the axe-core helper for every documented state (R-116-8). The baseline is exact.

**Independent Test**: On the hosted run, the layout fixtures fail and pass as expected, every non-baseline family passes, no baseline entry is stale, and the `expectAccessible` self-test passes under jsdom (quickstart.md scenarios 4 and 5).

**Depends on**: US3 (T019), because AC-116-4's "stylesheet in `@layer components`" is the `stylesheet` check.

### Tests for User Story 4

- [ ] T020 [P] [US4] Create `packages/libs/atlas-vue/src/tests/support/expectAccessible.test.ts` (`// @vitest-environment jsdom`). An accessible labelled button passes. An unlabelled icon button fails with the rule ID in the error. A `rules` override is honoured.
- [ ] T021 [P] [US4] Add layout fixtures to `packages/libs/atlas-vue/scripts/check-families.test.mjs`. From contracts/check-families.md:
  - a conforming, registered `Card/` exits 0. Its root part uses the class required by `data-model.md` `Part.root class` and exposes state only as `data-*` per `data-model.md` `Part.state`.
  - a missing `index.ts` fails `entry`
  - tests that never call `expectAccessible` fail `tests`
  - `Card: ["tests"]` with passing tests reports `baseline-stale`

  Add one failing fixture per remaining check ID:
  - `types`: imports `@atlas-vue/types`, or `src/types/card.ts` exists
  - `messages`: `t(` with no `messages.ts`, a declared but unused key, or a key also in `src/locale/types.ts`
  - `variants`: `cardVariants` exported but no `cva`-based `variants.ts`
  - `naming`: an export name or `defineOptions({ name })` mismatch
  - `primitive`: a non-`AtlasPrimitive` root with no `@fixedElement`, plus a passing `@fixedElement <reason>` case
  - `logic`: a composable imported only by this family
  - `registration`: a missing or duplicated `export *` or `@import` line

### Implementation for User Story 4

- [ ] T022 [P] [US4] Create `packages/libs/atlas-vue/src/tests/support/index.ts` exporting `expectAccessible(target, { rules? })`:
  - run `axe.run` limited to the WCAG 2.0, 2.1 and 2.2 A/AA tags
  - turn `color-contrast` off, with a comment explaining why (research.md R4)
  - throw an error listing each violation's rule ID, impact and target

  It must be reachable only through the `@atlas-vue/testing-support` alias from T004. Make T020 pass.

- [ ] T023 [US4] Implement the `entry` check in `packages/libs/atlas-vue/scripts/check-families.mjs`, per `data-model.md` `Family.entry` and `data-model.md` `Family.parts`. `index.ts` must exist and export at least one `Atlas<Family>…` part.
- [ ] T024 [US4] Implement the `types` check in `packages/libs/atlas-vue/scripts/check-families.mjs` per contracts/check-families.md: any family file imports `@atlas-vue/types`, or `src/types/<slug>.ts` exists (`data-model.md` `Family.slug`).
- [ ] T025 [US4] Implement the `messages` check in `packages/libs/atlas-vue/scripts/check-families.mjs`, per `data-model.md` `Family.messages` and the declared/used key rule in `data-model.md` `MessageSet`. Read the declared keys from the `AtlasMessages` augmentation in `messages.ts`. The check also fails when a family key appears in `src/locale/types.ts`.
- [ ] T026 [US4] Implement the `variants` check in `packages/libs/atlas-vue/scripts/check-families.mjs`, per `data-model.md` `Family.variants` and `data-model.md` `VariantSet`. If `index.ts` exports `*Variants`, `variants.ts` must exist and import `cva` from `class-variance-authority`. `vue-tsc` enforces the props types.
- [ ] T027 [US4] Implement the `naming` check in `packages/libs/atlas-vue/scripts/check-families.mjs`, per `data-model.md` `Part.file`, `data-model.md` `Part.export name` and `data-model.md` `Part.defineOptions({ name })`. There must be at least one `.vue` part (`data-model.md` `Family.parts`).
- [ ] T028 [US4] Implement the `primitive` check in `packages/libs/atlas-vue/scripts/check-families.mjs`, per `data-model.md` `Part.root render` and `data-model.md` `Part.props`. Parse each `.vue` part's template root with `@vue/compiler-sfc` or `vue-eslint-parser`, whichever is already a dependency. Accept a `@fixedElement <reason>` JSDoc exemption.
- [ ] T029 [US4] Implement the `logic` check in `packages/libs/atlas-vue/scripts/check-families.mjs`, per `data-model.md` `Family.logic` and contracts/check-families.md. Count importers of each `src/composables/*` module across `src/components/**`, and fail a family that imports a composable used by no other family.
- [ ] T030 [US4] Implement the `tests` check in `packages/libs/atlas-vue/scripts/check-families.mjs`, per `data-model.md` `Family.tests`.
- [ ] T031 [US4] Implement the `registration` check in `packages/libs/atlas-vue/scripts/check-families.mjs`, per contracts/family-layout.md "Registration". `src/components/index.ts` must have exactly one `export * from "./<Family>";`. `src/styles/atlas-vue.css` must have exactly one `@import "../components/<Family>/<slug>.css" layer(components);`. An import pointing at a missing folder fails. Make all T021 cases pass.
- [ ] T032 [US4] Make `packages/libs/atlas-vue/scripts/family-baseline.json` exact, per `data-model.md` `LegacyBaseline.staleness`. Take the `--json` output of `check:families` from the hosted `quality` run on the feature PR. Trim every stale check, and add only missing check IDs for the 27 legacy families. Never add a family. Re-run on hosted CI until the real tree exits 0. Then confirm that T013's `domain-imports` baseline handling and T016's `keyPrefix` skip still agree with the final file.

**Checkpoint**: All four ACs pass on the hosted run. Each story can be shown on its own.

---

## Phase 7: Polish and cross-cutting concerns

- [ ] T033 [P] Update `packages/libs/atlas-vue/AGENTS.md` per research.md R8:
  - **Build and test, Core beliefs**: replace "CI is currently disabled; these local checks are the gate" with hosted CI as the gate (G-1)
  - **Tests**: describe the `<Family>/tests/` layout and the `@atlas-vue/testing-support` helper in place of "put tests in `src/tests`"
  - **Checks**: add `check:families` to the check list
  - **Worked example**: point it to contracts/family-layout.md
- [ ] T034 [P] Audit for R-116-12. Make sure no family name is hardcoded in `eslint.config.js`, `packages/libs/atlas-vue/scripts/check-families.mjs`, `packages/libs/atlas-vue/vitest.config.ts`, `packages/libs/atlas-vue/tsconfig.json` or `packages/libs/atlas-vue/tsconfig.test.json`. The only exceptions are `Primitive` and the baseline file.
- [ ] T035 Run quickstart.md scenario 6 on a **draft PR that will not be merged**. Do the Git/PR steps only if the user authorises them.
  - Add a throwaway `packages/libs/atlas-vue/src/components/Example/` that meets contracts/family-layout.md and data-model.md, including `data-model.md` `Part.root class` and `data-model.md` `Part.state`.
  - Add one line to `src/components/index.ts` and one `@import` to `src/styles/atlas-vue.css`.
  - Confirm on the hosted run that the diff touches only those three places and that `lint`, `check:families` and `test` pass.
  - Remove the `@import` and confirm `registration` fails.
  - Close the PR without merging.
- [ ] T036 Validate quickstart.md scenarios 1–5 and 7 from the hosted `quality` log on the feature PR. These are `test:lint-rules`, `lint`, `check:families`, `npm test -w atlas-vue`, `typecheck`, `build`, `lint:package` and the bundle size tests. If a size cap is exceeded, report the exact bytes to the owner and never raise the cap. Record the results in the PR description.
- [ ] T037 Hand off for review on the feature PR, including the CodeRabbit gate. Do not merge without explicit owner authorisation and all gates passing (repository `AGENTS.md`, constitution "Execution and merge requirements").

---

## Dependencies and execution order

### Phase dependencies

- **Setup (Phase 1)**: T001 and T002 are hard gates; stop if either fails. T003–T006 can start once both pass.
- **Foundational (Phase 2)**: Depends on Setup. It blocks every story.
- **US1 (Phase 3)**: Depends on Phase 2, because it reads T007's baseline. It doesn't depend on any other story.
- **US2 (Phase 4)**: Depends on Phase 2. It doesn't depend on any other story. **But** T016 edits `eslint.config.js` after T013, so US1 and US2 can't change that file at the same time.
- **US3 (Phase 5)**: Depends on Phase 2 (the T009 skeleton). It doesn't depend on US1 or US2.
- **US4 (Phase 6)**: Depends on Phase 2 and on US3 (T019). T032 also checks the result against T013 and T016, so it runs last.
- **Polish (Phase 7)**: Depends on all stories.

### Story completion order

```text
T001,T002 ─► Setup ─► Foundational ─┬─► US1 (AC-116-1) ─► US2 (AC-116-2)   [only eslint.config.js is shared]
                                    └─► US3 (AC-116-3) ─► US4 (AC-116-4) ─► T032 ─► Polish
```

### Within each story

- Write the tests first and confirm they fail on the hosted run before implementing.
- Every check in US3 and US4 lives in the single file `check-families.mjs`, so those implementation tasks run one after another.

---

## Parallel opportunities

- **Setup**: T003, T004, T005 and T006 (different files)
- **Foundational**: T007, T008 and T010 together, then T009
- **Across stories**: the US1/US2 track (`eslint-rules/`, `eslint.config.js`) and the US3/US4 track (`atlas-vue/scripts/`, `atlas-vue/src/tests/support/`) touch different files and can run at the same time
- **US1**: T011 alongside work outside `eslint-rules/domain-imports*`
- **US2**: T014 alongside US1's T012
- **US4**: T020, T021 and T022 together (three different files)
- **Polish**: T033 and T034

### Parallel example: US1 and US2

```text
Task: "T011 [US1] Extend eslint-rules/domain-imports.test.js with the AC-116-1 cases"
Task: "T014 [US2] Create eslint-rules/i18n-exempt.test.js with the AC-116-2 cases"
# then T012 and T015 in parallel (different rule files); then T013 → T016 in order (same config file)
```

### Parallel example: US3 and US4

```text
Task: "T018 [US3] Stylesheet fixtures in scripts/check-families.test.mjs"
Task: "T020 [US4] expectAccessible self-test in src/tests/support/expectAccessible.test.ts"
Task: "T022 [US4] expectAccessible helper in src/tests/support/index.ts"
# T021 also edits check-families.test.mjs, so run it after T018
```

---

## Implementation strategy

### MVP first (US1 only)

1. Clear gates T001–T002.
2. Phase 1, then Phase 2.
3. Phase 3 (US1): `domain-imports` replaces the stale hand-written family list. This is the smallest change with standalone value: it fixes enforcement that today misses 8 families (research.md R3).
4. **Stop and validate** on the hosted `quality` run.

### Incremental delivery

1. Setup and Foundational: the baseline and an empty `check:families` run in CI.
2. US1: import boundaries (AC-116-1)
3. US2: `i18n-exempt` (AC-116-2)
4. US3: stylesheet check (AC-116-3)
5. US4: layout check, accessibility helper and exact baseline (AC-116-4)
6. Polish: package guide, the R-116-12 audit, the throwaway-family scenario and review hand-off

Each increment keeps `main` green, because legacy families skip only the checks listed for them in the baseline.

---

## Notes

- `spec.md` is a read-only symlink to the approved spec. Never edit it.
- Don't migrate any existing family here (spec "Out of scope"). Fixes in T017 are limited to lint comments.
- The baseline can only shrink after T032. Review rejects any later additions.
- [P] = different files, no incomplete dependencies. [USn] = the acceptance criterion the task delivers.
