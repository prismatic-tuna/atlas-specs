---
description: "Task list for SPEC-151 atlas-vue Indicator"
---

# Tasks: atlas-vue Indicator

**Input**: Design documents from `.specify/features/151-atlas-vue-indicator/`

**Prerequisites**: plan.md, spec.md (symlink to `specs/151-atlas-vue-indicator.md`, read-only), research.md, data-model.md, contracts/indicator-api.md, quickstart.md

**Tests**: Included. The spec's acceptance criteria AC-151-1…4 are test checks
(component, style and accessibility tests), so test tasks are part of each story.

**Organization**: The spec has no prioritised user stories. The stories below
come from the spec's Goals and Requirements, ranked by how much each is needed
for the indicator to be useful:

| Story                                                                         | Priority  | Spec source                                  |
| ----------------------------------------------------------------------------- | --------- | -------------------------------------------- |
| US1 Show a dot, a capped count or custom text over a host                     | P1 🎯 MVP | Goal 1, R-151-1, R-151-2, R-151-3, AC-151-1  |
| US2 Read by screen readers only when labelled                                 | P2        | Goal 3, R-151-4, D-151-1, AC-151-2, AC-151-4 |
| US3 Place at any corner (RTL-aware) with a pulse that respects reduced motion | P3        | Goal 2, R-151-5, R-151-6, AC-151-3           |

**Starting point** (research.md): the family already exists in
`packages/libs/atlas-vue/src/components/Indicator/` and reading the code
suggests it already meets R-151-1…6. The work is mostly moving files into the
spec's family layout and adding the tests that prove the behaviour. Behaviour
tests may pass when first written. That is expected. Tests against the new
`indicator.css` will fail until it exists.

**Execution rule (all phases)**: Run every build, test, lint and typecheck on
GitHub-hosted Actions runners for the PR head (Constitution G-1, root
repository policy, research D8). Do not run them on local compute, the retired
`atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is
unavailable, queue the work or escalate. "Verify" in a task below means
"verify in hosted CI".

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)
- Paths are relative to the repository root. `atlas-vue/` below means
  `packages/libs/atlas-vue/`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Pinned test tooling for the accessibility checks (research D5, G-7)

- [ ] T001 Add exact-pinned devDependencies `"jsdom": "27.4.0"` and `"axe-core": "4.14.1"` (no `^`/`~`) to packages/libs/atlas-vue/package.json, keeping keys sorted as the file already does
- [ ] T002 Update package-lock.json at the repository root so the `packages/libs/atlas-vue` workspace entry lists the two new devDependencies; both versions are already resolved in the lockfile (research D5), so no new package entries should appear. Confirm in hosted CI that `npm ci` succeeds (it fails on an out-of-sync lockfile)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Move the props types and variants into the family folder so every
story's tests import them from one owner (research D2, contracts/indicator-api.md)

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T003 Create packages/libs/atlas-vue/src/components/Indicator/variants.ts by moving (not copying) `IndicatorVariants`, `IndicatorVariantProps`, `IndicatorRootProps` and `IndicatorProps` from packages/libs/atlas-vue/src/types/indicator.ts, with unchanged names, unions and defaults, and JSDoc on every export. The prop types implement `data-model.md` `AtlasIndicatorRoot.as`, `AtlasIndicatorRoot.asChild`, `AtlasIndicator.as`/`AtlasIndicator.asChild`, `AtlasIndicator.placement`, `AtlasIndicator.tone`, `AtlasIndicator.size`, `AtlasIndicator.overlap`, `AtlasIndicator.count`, `AtlasIndicator.max`, `AtlasIndicator.showZero`, `AtlasIndicator.processing` and `AtlasIndicator.label`; variant unions stay derived through `VariantProps<typeof IndicatorVariants>` (data-model.md, Validation rules). Use `@atlas-vue/...` aliases only (no `../`), no `any`
- [ ] T004 [P] Change the type import in packages/libs/atlas-vue/src/components/Indicator/IndicatorRoot.vue from `@atlas-vue/types` to `@atlas-vue/components/Indicator/variants` (depends on T003)
- [ ] T005 [P] Change the `IndicatorProps`/`IndicatorVariants` import in packages/libs/atlas-vue/src/components/Indicator/Indicator.vue from `@atlas-vue/types` to `@atlas-vue/components/Indicator/variants`; leave `withDefaults` values unchanged (depends on T003)
- [ ] T006 [P] Update packages/libs/atlas-vue/src/components/Indicator/index.ts to export `AtlasIndicatorRoot`, `AtlasIndicator`, `IndicatorVariants` and the types `IndicatorVariantProps`, `IndicatorRootProps`, `IndicatorProps`, each with JSDoc, matching the Exports table in contracts/indicator-api.md (depends on T003)
- [ ] T007 Delete packages/libs/atlas-vue/src/types/indicator.ts and remove the Indicator re-exports (currently lines 84–88) from packages/libs/atlas-vue/src/types/index.ts so the root entry exports each of the 6 names exactly once and TypeScript reports no TS2308 ambiguity (depends on T003–T006)
- [ ] T008 Verify in hosted CI that `npm run typecheck -w atlas-vue`, `npm run lint` (including `domain-imports` accepting `@atlas-vue/components/Indicator/variants`, the first family `variants.ts`) and `npm run lint:package -w atlas-vue` pass; if `domain-imports` rejects the path, stop and escalate per plan.md "Open items" rather than weakening the rule

**Checkpoint**: Family owns its variants and types; root entry exports match the contract

---

## Phase 3: User Story 1 - Show a dot, a capped count or custom text over a host (Priority: P1) 🎯 MVP

**Goal**: `AtlasIndicatorRoot` wraps a host and `AtlasIndicator` renders a
slot pill, a capped count pill, nothing for zero, or a dot, with the spec's
defaults (R-151-1, R-151-2, R-151-3).

**Independent Test**: `npm test -w atlas-vue -- src/tests/components/Indicator/Indicator.test.ts src/tests/components/Indicator/IndicatorRoot.test.ts` passes in hosted CI with the AC-151-1 scenarios in quickstart.md.

### Tests for User Story 1

> Follow the SSR `renderToString` pattern in packages/libs/atlas-vue/src/tests/components/Avatar/Avatar.test.ts (default `node` environment).

- [ ] T009 [P] [US1] Create packages/libs/atlas-vue/src/tests/components/Indicator/IndicatorRoot.test.ts covering R-151-1 and `data-model.md` `AtlasIndicatorRoot.as` and `AtlasIndicatorRoot.asChild`: default render is `<span class="atlas-indicator-root">` around its slot; `as="div"` renders a `div`; `asChild` merges onto the child element
- [ ] T010 [P] [US1] Create packages/libs/atlas-vue/src/tests/components/Indicator/Indicator.test.ts with the AC-151-1 display-state cases, in the order of the data-model.md "Derived display state" table and citing `data-model.md` `AtlasIndicator.count`, `AtlasIndicator.max`, `AtlasIndicator.showZero` and `AtlasIndicator` default slot: `count=5` → `5` pill; `count=99` → `99`; `count=120` → `99+`; `count=120,max=9` → `9+`; `count=0` → empty SSR output (no element); `count=0,showZero` → `0` pill; `count=0` with slot → slot pill; no props → `atlas-indicator--dot`; slot `New` with `count=3` → `New` with `atlas-indicator--pill`; negative/non-integer counts render as given (research.md, Edge cases)
- [ ] T011 [US1] In packages/libs/atlas-vue/src/tests/components/Indicator/Indicator.test.ts add R-151-2 default and variant-class cases citing `data-model.md` `AtlasIndicator.as`, `AtlasIndicator.placement`, `AtlasIndicator.tone`, `AtlasIndicator.size` and `AtlasIndicator.overlap`: no props → root `span` with `atlas-indicator--top-end`, `--danger`, `--md`, `--rectangular`; each union member of each variant yields its `atlas-indicator--{value}` class (contracts/indicator-api.md, Rendered DOM contract) (depends on T010)

### Implementation for User Story 1

- [ ] T012 [US1] Only if T009–T011 fail in hosted CI: fix packages/libs/atlas-vue/src/components/Indicator/Indicator.vue and/or packages/libs/atlas-vue/src/components/Indicator/IndicatorRoot.vue so the display-state order and defaults match `data-model.md` `AtlasIndicator.count`, `AtlasIndicator.max`, `AtlasIndicator.showZero`, `AtlasIndicator` default slot and the `AtlasIndicatorRoot` fields; do not change props, slots or class names in the contract

**Checkpoint**: US1 is functional and tested on its own (dot, counts, slot, defaults, root wrapper)

---

## Phase 4: User Story 2 - Read by screen readers only when labelled (Priority: P2)

**Goal**: Unlabelled indicators are `aria-hidden`; labelled ones hide the
visible content and expose only a visually hidden label; nothing is ever a
live region (R-151-4, D-151-1).

**Independent Test**: `npm test -w atlas-vue -- src/tests/components/Indicator/` passes in hosted CI, including the jsdom + axe run in `a11y.test.ts` with zero violations.

### Tests for User Story 2

- [ ] T013 [US2] In packages/libs/atlas-vue/src/tests/components/Indicator/Indicator.test.ts add AC-151-2 cases per the data-model.md "Accessibility state" table, citing `data-model.md` `AtlasIndicator.label`: no label → indicator root has `aria-hidden="true"`; `label=""` behaves exactly like no label; with label → no `aria-hidden` on the root, `.atlas-indicator-content` has `aria-hidden="true"`, and a `.atlas-sr-only` node holds the label text; labelled dot contains only the `.atlas-sr-only` node; no rendered state ever sets `role`, `aria-live` or `aria-atomic` (contracts/indicator-api.md, Behaviour guarantees) (depends on T011, same file)
- [ ] T014 [P] [US2] Create packages/libs/atlas-vue/src/tests/components/Indicator/a11y.test.ts with `// @vitest-environment jsdom` as its first line: mount with plain `createApp().mount()` (no `@vue/test-utils`/`vitest-axe`) an `AtlasIndicatorRoot` wrapping a `<button aria-label="Notifications">` plus an `AtlasIndicator`, for every `data-model.md` `AtlasIndicator.tone` × `AtlasIndicator.placement` combination (5 × 4), each both labelled and unlabelled per `AtlasIndicator.label`; run `axe.run` from `axe-core` and assert zero violations; note in a comment that `color-contrast` cannot run in jsdom and is a Storybook reviewer check (research D5) (depends on T001, T002)

### Implementation for User Story 2

- [ ] T015 [US2] Only if T013–T014 fail in hosted CI: fix the ARIA output in packages/libs/atlas-vue/src/components/Indicator/Indicator.vue to match the data-model.md "Accessibility state" table for `data-model.md` `AtlasIndicator.label`, keeping `.atlas-indicator-ping` always `aria-hidden="true"`; do not add live-region attributes

**Checkpoint**: US1 and US2 both pass independently

---

## Phase 5: User Story 3 - Place at any corner (RTL-aware) with a reduced-motion-safe pulse (Priority: P3)

**Goal**: The Indicator CSS lives in the family's `indicator.css` inside
`@layer components`, places the indicator with logical insets that mirror in
RTL, and stops the `processing` pulse under reduced motion (R-151-5, R-151-6,
research D3, D6).

**Independent Test**: `npm test -w atlas-vue -- src/tests/styles/indicator.test.ts src/tests/styles/logicalProperties.test.ts` passes in hosted CI, and `npm run build -w atlas-vue` output `dist/atlas-vue.css` still contains the `.atlas-indicator` rules inside `@layer components`.

### Tests for User Story 3

- [ ] T016 [P] [US3] Create packages/libs/atlas-vue/src/tests/styles/indicator.test.ts reading packages/libs/atlas-vue/src/components/Indicator/indicator.css (follow the file-reading pattern in packages/libs/atlas-vue/src/tests/styles/logicalProperties.test.ts): the file wraps its rules in `@layer components`; AC-151-3 — `.atlas-indicator-ping` has `display: none` under `@media (prefers-reduced-motion: reduce)`; R-151-6 — no physical `left`/`right` properties, positioning uses `inset-inline-*` and `top`/`bottom`, and each of the four `data-model.md` `AtlasIndicator.placement` classes has a `:dir(rtl)` translate flip; `.atlas-indicator-root` has `position: relative`; the `circular` value of `data-model.md` `AtlasIndicator.overlap` sets the 14% inset
- [ ] T017 [P] [US3] Extend packages/libs/atlas-vue/src/tests/styles/logicalProperties.test.ts so its physical-property scan also covers packages/libs/atlas-vue/src/components/Indicator/indicator.css (research D3 follow-up)
- [ ] T018 [US3] In packages/libs/atlas-vue/src/tests/components/Indicator/Indicator.test.ts add `data-model.md` `AtlasIndicator.processing` cases: `processing` sets `data-processing` and renders `.atlas-indicator-ping` with `aria-hidden="true"`; without it neither appears (depends on T013, same file — not parallel with T013)

### Implementation for User Story 3

- [ ] T019 [US3] Create packages/libs/atlas-vue/src/components/Indicator/indicator.css by moving (not copying) the Indicator `@layer components { … }` block from packages/libs/atlas-vue/src/styles/atlas-vue.css (around lines 2401–2559), still wrapped in `@layer components`, with no rule changes; keep the shared `@keyframes ping`, `--atlas-indicator-ring-width` and `.atlas-sr-only` in atlas-vue.css (research D3)
- [ ] T020 [US3] In packages/libs/atlas-vue/src/styles/atlas-vue.css replace the removed block with an `@import` of the family file placed so the layer order `theme, base, components, utilities` and the built `style.css`/`tailwind.css` output are unchanged; do not import the CSS from `Indicator/index.ts` (research D3) (depends on T019)
- [ ] T021 [US3] Verify in hosted CI that `npm run build -w atlas-vue` succeeds and `dist/atlas-vue.css` still contains the `.atlas-indicator` rules inside `@layer components`, and that T016–T018 pass (depends on T020)

**Checkpoint**: All three stories pass independently

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Docs, size caps, full validation and reporting

- [ ] T022 [P] Update docs/components/Indicator.md: state that the indicator is not a live region and never announces count changes, and link the live-region pattern documented in packages/libs/atlas-vue/src/composables/useHasText.ts (spec Risks, research D7); document that an empty `label` counts as no label (`data-model.md` `AtlasIndicator.label`)
- [ ] T023 Verify in hosted CI that the bundle-size tests `src/tests/builder/bundleSize.test.ts` and `src/tests/flags/bundleSize.test.ts` in packages/libs/atlas-vue pass under the existing caps; if a cap is exceeded, report the exact bytes to the owner and never raise the cap
- [ ] T024 Run the full command list in .specify/features/151-atlas-vue-indicator/quickstart.md on GitHub-hosted Actions for the PR head (including `npm test -w @atlas/storybook-vue`) and record the head SHA and every result, including failures, in the PR body
- [ ] T025 In the PR body, flag for the spec owner that tests live in packages/libs/atlas-vue/src/tests/ rather than the spec tree's `Indicator/tests/` (research D4), and list the Storybook reviewer check for `warning` tone and ring contrast in LTR and `dir="rtl"` (quickstart.md, Manual check). Do not edit spec.md. Do not merge: merging needs explicit owner authorisation, CodeRabbit review of the head, and the spend and size gates

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies. Only US2's `a11y.test.ts` (T014) needs it, so it can run alongside Phase 2
- **Foundational (Phase 2)**: Blocks all user stories (tests import the family's types and variants)
- **US1 (Phase 3)**: After Phase 2
- **US2 (Phase 4)**: After Phase 2 and Phase 1. T013 shares `Indicator.test.ts` with US1, so it goes after T011
- **US3 (Phase 5)**: After Phase 2. CSS tasks (T016, T017, T019–T021) are independent of US1/US2; T018 shares `Indicator.test.ts` and goes after T013
- **Polish (Phase 6)**: After the stories it validates; T022 can start any time

### User Story Dependencies

- **US1 (P1)**: No dependency on other stories
- **US2 (P2)**: No functional dependency on US1; only file sequencing in `Indicator.test.ts`
- **US3 (P3)**: No functional dependency on US1/US2; only file sequencing in `Indicator.test.ts`

### Shared-file sequence

`Indicator.test.ts`: T010 → T011 → T013 → T018 (never edit it in parallel)

### Within Each User Story

- Tests first, then the conditional fix task only if the hosted-CI run fails
- Move before import rewiring (T019 before T020; T003 before T004–T007)

### Parallel Opportunities

- T001/T002 can run alongside Phase 2
- T004, T005, T006 after T003
- T009 and T010 (US1)
- T014 alongside T013 (different files)
- T016, T017 and T019 (US3 CSS work) alongside all of US1/US2
- T022 at any time

---

## Parallel Example: User Story 1

```text
Task: "Create IndicatorRoot.test.ts in packages/libs/atlas-vue/src/tests/components/Indicator/"   (T009)
Task: "Create Indicator.test.ts display-state cases in packages/libs/atlas-vue/src/tests/components/Indicator/"   (T010)
```

## Parallel Example: User Story 2

```text
Task: "Add AC-151-2 label cases to Indicator.test.ts"   (T013)
Task: "Create a11y.test.ts with jsdom + axe for 5 tones × 4 placements"   (T014)
```

## Parallel Example: User Story 3

```text
Task: "Create src/tests/styles/indicator.test.ts"   (T016)
Task: "Extend src/tests/styles/logicalProperties.test.ts to scan indicator.css"   (T017)
Task: "Move the Indicator CSS block into Indicator/indicator.css"   (T019)
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 (Setup) and Phase 2 (Foundational: family owns variants/types)
2. Phase 3 (US1): render-rule and root tests
3. **STOP and VALIDATE** in hosted CI: typecheck, lint, US1 tests

### Incremental Delivery

1. Setup + Foundational → exports match contracts/indicator-api.md
2. US1 → AC-151-1 proven
3. US2 → AC-151-2 and AC-151-4 proven
4. US3 → CSS in family layout, AC-151-3 and R-151-6 proven
5. Polish → docs, size caps, full quickstart run, PR notes

All stages land in one PR for SPEC-151 (G-8). No stage is a deploy (G-5).

---

## Notes

- [P] tasks = different files, no dependencies on incomplete tasks
- Every check runs on GitHub-hosted Actions; queue or escalate if it is unavailable
- Never edit spec.md (it is a symlink to the approved spec)
- Commit after each task or logical group; merge only with explicit owner authorisation and all gates passing
