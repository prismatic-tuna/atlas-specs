---
description: "Task list for SPEC-113 atlas-vue Primitive"
---

# Tasks: atlas-vue Primitive

**Input**: Design documents from `.specify/features/113-atlas-vue-primitive/`

**Prerequisites**: plan.md, spec.md (symlink to the approved spec, read-only), research.md, data-model.md, contracts/primitive-api.md, quickstart.md

**Tests**: Requested. Every acceptance criterion in the spec (AC-113-1 … AC-113-5) names a component, unit or lint test, so each story writes its tests first.

**Organization**: The spec has no user-story section. The stories below come from the spec's Goals and acceptance criteria, in the order the spec lists them. Each story maps to specific requirements (R-…) and acceptance criteria (AC-…).

**Where checks run (G-1, research R9)**: Every lint, typecheck, build and test result is accepted only from the GitHub-hosted `ci.yml` job on the PR. Do not run checks on local compute, a developer machine, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate. A "Checkpoint" below means "green in a hosted run", not "green locally".

**Citations**: `data-model.md › Entity.field` points to the canonical constraint in [data-model.md](./data-model.md). Tasks do not restate those constraints.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an unfinished task)
- **[Story]**: The user story the task belongs to (US1–US4)

## Path Conventions

- Package root: `packages/libs/atlas-vue/` (shortened to `atlas-vue/` below only in prose; task paths are full)
- Primitive folder: `packages/libs/atlas-vue/src/components/Primitive/`
- Primitive tests: `packages/libs/atlas-vue/src/tests/components/Primitive/` (research R4: the Vitest include is `src/tests/**/*.test.ts`)
- Lint config and lint-rule tests live at the repository root: `eslint.config.js`, `eslint-rules/domain-imports.test.js`
- Imports use `@atlas-vue/...` aliases or same-folder `./` files, never `../`. Every public export has JSDoc. Do not use `any`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Test environment and test location for every story

- [ ] T001 Add `jsdom` to `devDependencies` in packages/libs/atlas-vue/package.json, pinned to the version already in the lockfile (27.4.0), and update package-lock.json in the same change so no other resolved version changes (research R10, G-7). Do not change the package's default Vitest environment.
- [ ] T002 [P] Move packages/libs/atlas-vue/src/tests/components/mergeSlotProps.test.ts to packages/libs/atlas-vue/src/tests/components/Primitive/mergeSlotProps.test.ts without changing its assertions, and fix its imports to use `@atlas-vue/primitive` (research R4)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Give the Primitive folder sole ownership of its prop contract, so no Primitive file imports `@atlas-vue/types` (R-113-6, R-113-7, G-6, research R3)

**⚠️ CRITICAL**: All user stories depend on this phase

- [ ] T003 Create packages/libs/atlas-vue/src/components/Primitive/types.ts by moving the definitions of `AsTag`, `PrimitiveProps` and `primitiveProps` out of packages/libs/atlas-vue/src/types/primitive.ts, following `data-model.md › PrimitiveProps.as` and `data-model.md › PrimitiveProps.asChild` and the signatures in contracts/primitive-api.md. `PrimitiveProps` must stay an `interface` and `AsTag` must keep the `({} & string)` branch. Add JSDoc to every export. Import only from `vue`.
- [ ] T004 Replace the definitions in packages/libs/atlas-vue/src/types/primitive.ts with type and value re-exports of `AsTag`, `PrimitiveProps` and `primitiveProps` from `@atlas-vue/primitive`, keeping the same exported names so packages/libs/atlas-vue/src/types/index.ts and the existing importers (`link.ts`, `navigation.ts`, `avatar.ts`, `radio-group.ts`, …) compile unchanged (depends on T003). If eslint.config.js does not allow `src/types/**` to import `@atlas-vue/primitive`, do not add a lint exception: instead point those type-only importers at `@atlas-vue/primitive` directly (research R3, open check).
- [ ] T005 Export `AsTag`, `PrimitiveProps` and `primitiveProps` from packages/libs/atlas-vue/src/components/Primitive/index.ts via `./types`, and change packages/libs/atlas-vue/src/components/Primitive/Primitive.ts to import `primitiveProps` from `./types` instead of `@atlas-vue/types` (depends on T003)

**Checkpoint**: The Primitive folder no longer imports `@atlas-vue/types`, and `src/types` still exposes the same names. Typecheck is confirmed in the hosted run.

---

## Phase 3: User Story 1 - Render a different element with `as` (Priority: P1) 🎯 MVP

**Goal**: A component author renders any tag or component through `AtlasPrimitive` (default `div`), with every attribute passed through and no children inside void tags (R-113-1, R-113-6).

**Independent Test**: `Primitive.test.ts` mounts `AtlasPrimitive` with no `as`, with `as="a"`, with `as` set to a component, and with each void tag, and checks the markup (AC-113-1; quickstart scenarios 1–3). Does not need US2–US4.

### Tests for User Story 1 ⚠️

> Write these first and make sure they fail before T007.

- [ ] T006 [US1] Create packages/libs/atlas-vue/src/tests/components/Primitive/Primitive.test.ts with a `// @vitest-environment jsdom` first line, covering: default render is a `<div>` with the passed attributes, listeners and slot content; `as="a" href="/x"` renders `<a href="/x">` with the slot; `as` set to a test component receives the attributes and the slot as a slot; and, for each tag in `data-model.md › Void tag set`, the element renders with its attributes and no children even when slot content is given (AC-113-1, contracts/primitive-api.md › Rendering contract)

### Implementation for User Story 1

- [ ] T007 [US1] Create packages/libs/atlas-vue/src/components/Primitive/Primitive.vue replacing Primitive.ts: `<script setup lang="ts">` with `defineOptions({ name: "AtlasPrimitive", inheritAttrs: false })`, props from `primitiveProps` in `./types` (`data-model.md › PrimitiveProps.as`, `data-model.md › PrimitiveProps.asChild`), and a template that renders `AtlasSlot` with `$attrs` and the default slot when `asChild` is true, a childless `<component :is="as" v-bind="$attrs" />` when `as` is a string in `data-model.md › Void tag set`, and otherwise `<component :is="as" v-bind="$attrs"><slot /></component>` (research R2). Until US2 lands, import `AtlasSlot` from the existing `./Slot` (Slot.ts). Keep the void-tag set as a module constant in this file. Import only `vue` and `./` files.
- [ ] T008 [US1] Delete packages/libs/atlas-vue/src/components/Primitive/Primitive.ts and change packages/libs/atlas-vue/src/components/Primitive/index.ts to export `AtlasPrimitive` as the default export of `./Primitive.vue`, with JSDoc (depends on T007)
- [ ] T009 [US1] Search packages/libs/atlas-vue/src/ for imports of `@atlas-vue/primitive/Primitive` or other direct paths to the deleted Primitive.ts and change them to the `@atlas-vue/primitive` entry point, so all component families still render through `AtlasPrimitive` (depends on T008)

**Checkpoint**: AC-113-1 is green in the hosted run, and the existing component suites still pass.

---

## Phase 4: User Story 2 - Pass the component's behaviour onto a child with `asChild` (Priority: P2)

**Goal**: With `asChild`, the component renders no element of its own. It clones its single child with merged class, style, attributes and listeners, where the child's handler runs first and can cancel the parent's with `preventDefault()` (R-113-2, R-113-3, R-113-4, D-113-1).

**Independent Test**: `Slot.test.ts`, the `asChild` cases in `Primitive.test.ts`, and `mergeSlotProps.test.ts` pass (AC-113-2, AC-113-3; quickstart scenarios 4–7). `mergeSlotProps.test.ts` needs only US2 code. The `Primitive.test.ts` cases also use US1's `Primitive.vue`.

### Tests for User Story 2 ⚠️

> Write these first and make sure they fail before T013–T015.

- [ ] T010 [P] [US2] Extend packages/libs/atlas-vue/src/tests/components/Primitive/mergeSlotProps.test.ts with the cases in research R7 for `data-model.md › Merged props.on[A-Z]*`: the child runs before the parent; the child calls `preventDefault()` and the parent is skipped; without `preventDefault()` the parent runs exactly once; a handler on only the parent side runs once; a handler on only the child side runs once; array handlers on either side; and a non-Event payload reaches both handlers. Add cases for `data-model.md › Merged props.class`, `data-model.md › Merged props.style` and `data-model.md › Merged props.Any other key` (AC-113-3 and the spec's Risk row)
- [ ] T011 [P] [US2] Create packages/libs/atlas-vue/src/tests/components/Primitive/Slot.test.ts with a `// @vitest-environment jsdom` first line, mounting `AtlasSlot` with attributes and covering each row of `data-model.md › Slot children.Normalised result`: one element child is cloned with the merged props; one element next to a `v-if` comment is cloned; a child nested in a Fragment is cloned; two element children, text only, element plus text, and an empty slot render unchanged. For the unchanged cases, spy on `console.warn` and check exactly one call with the exact text from contracts/primitive-api.md › Warning contract per mount in development, no call when `isDev()` is false (mock `@atlas-vue/utils`), and no call when there are no attributes (AC-113-2, R-113-3, research R6)
- [ ] T012 [US2] Add `asChild` cases to packages/libs/atlas-vue/src/tests/components/Primitive/Primitive.test.ts: `<AtlasPrimitive as-child class="x" style=… data-a="p"><a class="y" style=… data-a="c" /></AtlasPrimitive>` renders a single `<a>` with merged class and style and `data-a="c"`, and no wrapper element. Also check that `as` is ignored when `asChild` is true (AC-113-2, `data-model.md › PrimitiveProps.asChild`; depends on T006)

### Implementation for User Story 2

- [ ] T013 [P] [US2] Check packages/libs/atlas-vue/src/components/Primitive/mergeSlotProps.ts against `data-model.md › Merged props.class`, `data-model.md › Merged props.style`, `data-model.md › Merged props.on[A-Z]*` and `data-model.md › Merged props.Any other key`, and change it only where a T010 case fails. Keep the signature from contracts/primitive-api.md, keep removing the child's `ref` before merging (research R7), make sure a parent listener calling `preventDefault()` does not skip its sibling parent listeners, and keep JSDoc on the export. Import only `vue`.
- [ ] T014 [US2] Create packages/libs/atlas-vue/src/components/Primitive/Slot.vue replacing Slot.ts: a plain `<script lang="ts">` block (no `<template>`) whose default export is `defineComponent({ name: "AtlasPrimitiveSlot", inheritAttrs: false, setup })` returning a render function. It normalises the default slot as defined by `data-model.md › Slot children` (flatten Fragments, then drop comments, `null`, `undefined` and booleans), clones the one remaining non-Text node with `cloneVNode` and `mergeSlotProps(attrs, childPropsWithoutRef)` from `./mergeSlotProps`, and otherwise returns the children unchanged and, when `isDev()` from `@atlas-vue/utils` is true and `attrs` is non-empty, calls `console.warn` once per render with the text in contracts/primitive-api.md › Warning contract. No module-level "warned" flag (research R2, R6).
- [ ] T015 [US2] Delete packages/libs/atlas-vue/src/components/Primitive/Slot.ts, change packages/libs/atlas-vue/src/components/Primitive/index.ts to export `AtlasSlot` as the default export of `./Slot.vue` (JSDoc kept), and change the `AtlasSlot` import in packages/libs/atlas-vue/src/components/Primitive/Primitive.vue to `./Slot.vue` (depends on T008, T014)

**Checkpoint**: AC-113-2 and AC-113-3 are green in the hosted run.

---

## Phase 5: User Story 3 - Reach the real DOM element behind any component (Priority: P3)

**Goal**: `usePrimitiveElement()` returns a ref to bind on a Primitive and a computed `HTMLElement | undefined` that follows nested components and multi-root components down to the first real element, and never hangs on a malformed tree (R-113-5, D-113-2, G-3).

**Independent Test**: `usePrimitiveElement.test.ts` passes (AC-113-4; quickstart scenarios 8–10). Uses only `usePrimitiveElement.ts` and test-local components, so it does not depend on US1 or US2.

### Tests for User Story 3 ⚠️

> Write this first and make sure the new cases fail before T017, where they cover changed behaviour.

- [ ] T016 [US3] Create packages/libs/atlas-vue/src/tests/components/Primitive/usePrimitiveElement.test.ts with a `// @vitest-environment jsdom` first line, covering: three nested components ending in a `<button>` resolve `reactiveElement.value` to that button; a multi-root component (text, `<div>`, `<span>`) resolves to the `<div>`; `resolveElement` returns an `Element` input unchanged and returns `undefined` for `null` and `undefined`; nesting deeper than `data-model.md › Element resolution.MAX_DEPTH` returns `undefined`; a fragment with more text siblings than `data-model.md › Element resolution.MAX_STEPS` returns `undefined` and the test finishes (AC-113-4, D-113-2; quickstart scenarios 8–10). Also check that `getCurrentElement()` still returns the same element as `reactiveElement.value`.

### Implementation for User Story 3

- [ ] T017 [US3] Check packages/libs/atlas-vue/src/components/Primitive/usePrimitiveElement.ts against `data-model.md › Element resolution` (steps 1–7, `Element resolution.MAX_DEPTH`, `Element resolution.MAX_STEPS`) and the contracts/primitive-api.md signatures of `resolveElement` and `usePrimitiveElement`, and change it only where a T016 case fails. Return `primitiveElement`, `reactiveElement` (a `computed`) and the existing `getCurrentElement` (research R8). Every limit or no-match path returns `undefined`, never a guess (G-3). Keep JSDoc on each export and import only `vue`.
- [ ] T018 [US3] Make sure packages/libs/atlas-vue/src/components/Primitive/index.ts exports `usePrimitiveElement` and `resolveElement` from `./usePrimitiveElement` with JSDoc, so the export list matches contracts/primitive-api.md › Exports exactly (depends on T015)

**Checkpoint**: AC-113-4 is green in the hosted run.

---

## Phase 6: User Story 4 - Enforce the Primitive's dependency boundary (Priority: P4)

**Goal**: Lint rejects any import from `src/components/Primitive/` other than `vue`, `ts-pattern`, `@atlas-vue/utils` and same-folder `./` files (R-113-7).

**Independent Test**: `npm run test:lint-rules` passes with the new negative and positive cases, and `npm run lint` passes on the Primitive folder, both in the hosted run (AC-113-5; quickstart scenario 11). Only depends on Phase 2 having removed the `@atlas-vue/types` import.

### Tests for User Story 4 ⚠️

> Write this first and make sure the negative cases fail before T020.

- [ ] T019 [US4] Add cases to eslint-rules/domain-imports.test.js for a file under `packages/libs/atlas-vue/src/components/Primitive/`: imports of `@atlas-vue/composables`, `@atlas-vue/types`, `@atlas-vue/locale`, `@atlas-vue/components/Icons`, `@atlas-vue/components/Link`, `clsx`, `class-variance-authority`, `vue-router` and a `.css` file each produce a lint error; imports of `vue`, `ts-pattern`, `@atlas-vue/utils` and `./mergeSlotProps` produce none. Cover both `.ts` and `.vue` file paths (AC-113-5, research R5).

### Implementation for User Story 4

- [ ] T020 [US4] In eslint.config.js, replace the reuse of `atlasComponentImports` in the block for `atlasSrc + "/components/Primitive/**/*.{vue,ts}"` (currently around line 353) with a Primitive-only `no-restricted-imports` and `atlas-dynamic/imports` config that allows only the imports listed in contracts/primitive-api.md › Dependency contract, with a message that names R-113-7's allowed set. Do not change the rules for other component families (research R5).
- [ ] T021 [US4] Remove any remaining import in packages/libs/atlas-vue/src/components/Primitive/ (Primitive.vue, Slot.vue, mergeSlotProps.ts, usePrimitiveElement.ts, types.ts, index.ts) that the T020 rule rejects, moving any needed helper into the folder rather than adding an exception (depends on T020)

**Checkpoint**: AC-113-5 is green in the hosted run.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Docs, bundle caps and the hosted validation run

- [ ] T022 [P] Update docs/components/Primitive.md for the final public surface in contracts/primitive-api.md: the `.vue` components, `types.ts` as the owner of `PrimitiveProps`/`AsTag`/`primitiveProps`, the `asChild` event order (child → stop if `defaultPrevented` → parent), the development warning text, the tree-walk limits, and the import boundary
- [ ] T023 [P] Confirm that no source file under packages/libs/atlas-vue/src/ still imports the deleted `Primitive.ts` or `Slot.ts`, and that no `../` import or `any` was added under packages/libs/atlas-vue/src/components/Primitive/
- [ ] T024 Open the PR from the task branch with every change above and let the GitHub-hosted `ci.yml` job run `lint`, `test:lint-rules`, `format:check`, `typecheck`, `build`, `lint:package -w atlas-vue` and `npm test` (quickstart.md). Do not run these locally. If hosted Actions is unavailable, queue or escalate (G-1).
- [ ] T025 Check every row of quickstart.md › Scenarios against the hosted run from T024, including the bundle-size tests packages/libs/atlas-vue/src/tests/builder/bundleSize.test.ts and packages/libs/atlas-vue/src/tests/flags/bundleSize.test.ts. If a cap is exceeded, report the exact bytes to the owner and do not raise the cap (research R2 risk). Record the hosted run URL and head SHA in the PR body (research R9). Do not merge: merging needs explicit owner authorisation and all gates (G-5).

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies
- **Foundational (Phase 2)**: After Setup. Blocks every story.
- **US1 (Phase 3)**: After Phase 2
- **US2 (Phase 4)**: After Phase 2. T012 extends US1's test file (after T006), and T015 edits US1's `Primitive.vue` and `index.ts` (after T008).
- **US3 (Phase 5)**: After Phase 2. T016–T017 are independent of US1/US2. T018 edits `index.ts` (after T015).
- **US4 (Phase 6)**: After Phase 2. T021 is a final sweep and is easiest after US1–US3 have produced their final files.
- **Polish (Phase 7)**: After every story you plan to ship. T024 comes before T025.

### User Story Dependencies

- **US1 (P1)**: No dependency on other stories
- **US2 (P2)**: Tests and `mergeSlotProps.ts` are independent. Switching `Primitive.vue` to `Slot.vue` needs US1.
- **US3 (P3)**: Independent apart from the shared `index.ts` export (T018)
- **US4 (P4)**: The rule and tests (T019–T020) are independent. The sweep (T021) checks the other stories' files.

### Within Each User Story

- Tests first, and they must fail before implementation
- Components before the `index.ts` export switch
- Every story is complete only when its acceptance criteria are green in a hosted run

### Same-file edits (do not run these in parallel)

- `packages/libs/atlas-vue/src/components/Primitive/index.ts`: T005 → T008 → T015 → T018
- `packages/libs/atlas-vue/src/components/Primitive/Primitive.vue`: T007 → T015
- `packages/libs/atlas-vue/src/tests/components/Primitive/Primitive.test.ts`: T006 → T012
- `packages/libs/atlas-vue/src/tests/components/Primitive/mergeSlotProps.test.ts`: T002 → T010

### Parallel Opportunities

- T001 and T002 (Setup)
- After Phase 2, the test tasks of different stories can be written in parallel: T006, T010, T011, T016, T019
- T013 (`mergeSlotProps.ts`), T017 (`usePrimitiveElement.ts`) and T020 (`eslint.config.js`) touch different files and can run in parallel
- T022 and T023 (Polish)

---

## Parallel Example: User Story 2

```bash
# Tests for User Story 2, in parallel (different files):
Task: "Extend mergeSlotProps cases in packages/libs/atlas-vue/src/tests/components/Primitive/mergeSlotProps.test.ts"
Task: "Create packages/libs/atlas-vue/src/tests/components/Primitive/Slot.test.ts"

# Then, in parallel:
Task: "Check and fix packages/libs/atlas-vue/src/components/Primitive/mergeSlotProps.ts"
Task: "Create packages/libs/atlas-vue/src/components/Primitive/Slot.vue"
```

## Parallel Example: across stories after Phase 2

```bash
Task: "T006 Primitive.test.ts (US1)"
Task: "T016 usePrimitiveElement.test.ts (US3)"
Task: "T019 domain-imports.test.js cases (US4)"
```

---

## Implementation Strategy

### MVP First (User Story 1 only)

1. Phase 1: Setup
2. Phase 2: Foundational (types move)
3. Phase 3: US1 (`Primitive.vue`, `as` rendering)
4. **Stop and validate**: AC-113-1 green in a hosted run on the PR

### Incremental Delivery

1. Setup + Foundational → the Primitive owns its types
2. US1 → `as` works (AC-113-1)
3. US2 → `asChild` and merging work (AC-113-2, AC-113-3)
4. US3 → element resolution works (AC-113-4)
5. US4 → the import boundary is enforced (AC-113-5)
6. Polish → docs, bundle caps, one fully green hosted run recorded in the PR body

The spec is one concern and one PR (G-8). The increments are checkpoints on the same task branch, not separate releases.

---

## Notes

- [P] = different files, no dependency on an unfinished task
- spec.md is a read-only symlink to the approved spec. Do not edit it. Report Stack mismatches (TypeScript 7 vs 5.9.3, research R1) to the spec-index owner instead.
- Do not upgrade TypeScript or widen the Vitest include in this work (research R1, R4)
- Commit after each task or logical group. Merging needs explicit owner authorisation (G-5).
