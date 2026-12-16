---
description: "Task list for atlas-vue Tabs (SPEC-149)"
---

# Tasks: atlas-vue Tabs

**Input**: Design documents from `.specify/features/149-atlas-vue-tabs/` (plan.md, spec.md → `specs/149-atlas-vue-tabs.md`, research.md, data-model.md, contracts/tabs-component-api.md, quickstart.md)

**Prerequisites**: plan.md (required), spec.md (required), research.md, data-model.md, contracts/

**Tests**: Included. The spec's acceptance criteria (AC-149-1 … AC-149-5) require component, server-render and accessibility tests.

**Organization**: The spec has no "User Stories" section. The stories below are derived from its Goals, Requirements and Acceptance criteria, in the priority order the spec implies. Each story maps to explicit spec IDs.

**Starting point**: Most of the Tabs family already exists (research R0). These tasks close the gaps listed in plan.md. Do not rewrite existing parts unless a new test proves a gap.

**Where checks run**: Do not run builds, tests or lint locally, on agent compute, on the retired `atlas-sandbox` VM or against the shared GKE cluster. Every "verify" step means reading the result of the hosted `quality` job in `.github/workflows/ci.yml` on the PR (constitution G-1, research R11, quickstart.md). If hosted Actions is unavailable, queue or escalate.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1 … US4)
- Paths are relative to the repository root. `PKG` = `packages/libs/atlas-vue`

## Path Conventions

- Library source: `packages/libs/atlas-vue/src/`
- Tests: `packages/libs/atlas-vue/src/tests/tabs/` (not `src/components/Tabs/tests/`; see plan.md Structure Decision and research R6)
- Docs: `docs/components/Tabs.md`
- Imports use `@atlas-vue/...` aliases only, never `../` (`domain-imports` lint). Every public export needs JSDoc. No `any`.

## Derived user stories

| Story | Priority  | Title                                                        | Spec refs                                              |
| ----- | --------- | ------------------------------------------------------------ | ------------------------------------------------------ |
| US1   | P1 🎯 MVP | Linked tabs and panels with correct semantics and visibility | R-149-1, R-149-2, R-149-3, R-149-5, AC-149-3, D-149-1  |
| US2   | P2        | Keyboard navigation and activation modes                     | R-149-4, R-149-2 (`loop`), AC-149-1, AC-149-2, D-149-2 |
| US3   | P3        | Server-render and hydration-stable ids                       | R-149-6, AC-149-4                                      |
| US4   | P4        | Automated accessibility checks                               | AC-149-5                                               |

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Declare the test tooling the component tests need

- [ ] T001 Add `jsdom` `27.4.0` and `axe-core` `4.14.1` as exact-pinned (no `^`/`~`) `devDependencies` in packages/libs/atlas-vue/package.json, and update the root package-lock.json so both resolve to the versions already in the lockfile; commit the lockfile (G-7, research R7/R8). The hosted `npm ci` step validates that the lockfile matches

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: A shared jsdom mount helper and the public type exports that every story's tests use

**⚠️ CRITICAL**: No user story test can be written until this phase is complete

- [ ] T002 Create the shared jsdom mount helper packages/libs/atlas-vue/src/tests/tabs/renderTabs.ts (not a `*.test.ts` file). It mounts `AtlasTabsRoot`/`AtlasTabsList`/`AtlasTabsTrigger`/`AtlasTabsContent` with `createApp` + `h` (no `@vue/test-utils`, research R7) into a container appended to `document.body`, accepts root props (`modelValue`, `defaultValue`, `orientation`, `activationMode`, `dir`, `baseId`, `unmountOnHide`), list props (`loop`, `aria-label`) and an array of tab descriptors (`value`, `disabled`, `forceMount`, label, panel content), wires `v-model` to a returned ref and `update:modelValue` spy, and returns helpers: `triggers()`, `panels()`, `list()`, `focused()`, `press(key, opts)` (dispatches a bubbling, cancelable `keydown` on `document.activeElement`), `unmount()`. Import parts via `@atlas-vue/components/Tabs`
- [ ] T003 [P] Re-export the props types (`export type { TabsRootProps, TabsListProps, TabsTriggerProps, TabsContentProps }`) from packages/libs/atlas-vue/src/components/Tabs/index.ts, with JSDoc, keeping existing part and `injectTabsRootContext` exports unchanged (contract "Compatibility" item 2; types come from packages/libs/atlas-vue/src/types/tabs.ts). Confirm the package root entry still re-exports the four parts and the props types (the types are already listed in packages/libs/atlas-vue/src/types/index.ts); add nothing if they are already exported

**Checkpoint**: Foundation ready — user story phases can begin in parallel

---

## Phase 3: User Story 1 — Linked tabs and panels with correct semantics and visibility (Priority: P1) 🎯 MVP

**Goal**: A consumer can render a tab list whose triggers and panels carry full WAI-ARIA tabs semantics, with exactly one tab stop, linked ids, and the panel visibility rules of R-149-5 — including the `forceMount` fix.

**Independent Test**: Mount 3 tabs with `defaultValue`, then with `v-model`; assert roles, `aria-*`, `data-state`, tab order, trigger↔panel links, and the full panel-visibility matrix. Passes without any keyboard or SSR work.

### Tests for User Story 1 ⚠️

> Write these first; `tabsPanels.test.ts` must fail on the `forceMount` + `unmountOnHide` row before T007.

- [ ] T004 [P] [US1] Write packages/libs/atlas-vue/src/tests/tabs/tabsSemantics.test.ts (`// @vitest-environment jsdom`, uses `renderTabs.ts`) covering quickstart scenarios 7 and 8: root has `class="atlas-tabs-root"` and `data-orientation`, and its default slot receives `value` (R-149-1); list has `role="tablist"`, `aria-orientation` for both orientations (R-149-2); each trigger is a `<button>` with `role="tab"`, `aria-selected`, `data-state="active"|"inactive"` and `tabindex` where exactly one trigger has `tabindex="0"` and it is the selected one (R-149-3, AC-149-3); a disabled selected trigger falls back per the tab-stop rule in data-model.md "Validation rules"; `trigger.getAttribute("aria-controls") === panel.id` and `panel.getAttribute("aria-labelledby") === trigger.id`; panel has `role="tabpanel"` and `tabindex="0"` (R-149-5). Cite data-model.md `Trigger.id`, `Trigger.element` (must be the rendered `button`), `Trigger.disabled` and `Panel.value` for the pairing assertions
- [ ] T005 [P] [US1] Write packages/libs/atlas-vue/src/tests/tabs/tabsSelection.test.ts (`// @vitest-environment jsdom`, uses `renderTabs.ts`): clicking an enabled trigger selects it and emits `update:modelValue`; clicking a disabled trigger changes nothing; `v-model` wins over `defaultValue`; `defaultValue` is read once (changing it after mount has no effect); an unmatched `defaultValue` triggers one dev `console.warn` and leaves nothing selected (contract "Errors and warnings"); parts used outside `AtlasTabsRoot`/`AtlasTabsList` throw the exact messages in contracts/tabs-component-api.md. Cite data-model.md `TabsRootContext.value` (state transition table "Selection") and `Trigger.disabled`
- [ ] T006 [P] [US1] Write packages/libs/atlas-vue/src/tests/tabs/tabsPanels.test.ts (`// @vitest-environment jsdom`) as a table-driven test of every row of the "Panel visibility" table in data-model.md (selected × `forceMount` × `unmountOnHide` → `hidden` attribute, `data-force-mount`, content mounted), plus: the panel element itself always stays in the DOM under `unmountOnHide` (research R2); inactive panel content and its input state survive switching tabs when `unmountOnHide` is false (D-149-1); `aria-controls` is present on a trigger only while a panel with that value is mounted. Cite data-model.md `Panel.forceMount`, `TabsRootContext.unmountOnHide` and `TabsRootContext.panel registry`

### Implementation for User Story 1

- [ ] T007 [US1] Fix packages/libs/atlas-vue/src/components/Tabs/TabsContent.vue so the default slot renders when `selected || forceMount || !unmountOnHide` (research R1, contract "Compatibility" item 1), keeping the panel element, `hidden`, `data-force-mount`, `data-state`, `data-orientation`, ids and registration behaviour unchanged. Implements data-model.md `Panel.forceMount` (task-specific narrowing: this now overrides `TabsRootContext.unmountOnHide` for content mounting)
- [ ] T008 [US1] Update the JSDoc for `unmountOnHide` (on `TabsRootProps`) and `forceMount` (on `TabsContentProps`) in packages/libs/atlas-vue/src/types/tabs.ts to state that `unmountOnHide` removes only panel content (the panel element stays, research R2) and that `forceMount` keeps both the panel visible and its content mounted even when `unmountOnHide` is true. Documents data-model.md `TabsRootContext.unmountOnHide` and `Panel.forceMount`
- [ ] T009 [US1] Only if T004–T006 expose a gap other than T007's: make the minimal fix in the matching part (packages/libs/atlas-vue/src/components/Tabs/TabsRoot.vue, TabsList.vue or TabsTrigger.vue) honouring data-model.md `TabsRootContext.value`, `TabsRootContext.orientation`, `TabsRootContext.baseId`, `TabsRootContext.collection`, `Trigger.id` and `Trigger.disabled`; otherwise record "no change needed" in the PR body

**Checkpoint**: US1 is fully functional and independently testable (verified by the hosted `quality` run)

---

## Phase 4: User Story 2 — Keyboard navigation and activation modes (Priority: P2)

**Goal**: Arrow keys along the orientation (reversed for horizontal RTL), Home and End move real focus (roving focus, D-149-2) between enabled tabs, wrapping when `loop`; automatic mode selects on focus, manual mode selects only on Enter or Space.

**Independent Test**: Using `renderTabs.ts`, run quickstart scenarios 1–6 in jsdom and assert `document.activeElement` and the `v-model` value after each key.

### Tests for User Story 2 ⚠️

- [ ] T010 [P] [US2] Write packages/libs/atlas-vue/src/tests/tabs/tabsKeyboard.test.ts (`// @vitest-environment jsdom`) for quickstart scenarios 1–4 (AC-149-1): 4 horizontal LTR tabs with the 3rd disabled — ArrowRight/ArrowRight/Home/End/ArrowLeft focus sequence skips the disabled tab and wraps; the same with `dir="rtl"` prop and again with `document.documentElement.dir = "rtl"` and no prop (research R10 — if jsdom does not derive computed `direction` from `dir`, fall back to the explicit prop and record the limitation in a code comment; reset `dir` in `afterEach`); vertical orientation uses ArrowDown/ArrowUp and ignores ArrowLeft/ArrowRight; `loop=false` stops at both ends; navigation keys with a modifier (Ctrl/Alt/Meta/Shift) or with `defaultPrevented` are ignored; after each move only the focused trigger has `tabindex="0"`. Cite data-model.md `TabsRootContext.orientation`, `TabsRootContext.dir`, `TabsRootContext.collection` (document-order, not registration-order — include a case that inserts a trigger before an existing one after mount) and `Trigger.disabled`, and the "Focus movement" table
- [ ] T011 [P] [US2] Write packages/libs/atlas-vue/src/tests/tabs/tabsActivation.test.ts (`// @vitest-environment jsdom`) for quickstart scenarios 5–6 (AC-149-2): in automatic mode an arrow key moves focus and updates `v-model`/emits `update:modelValue` and switches the visible panel; in manual mode an arrow key moves focus but leaves the value unchanged, then Enter selects, and separately Space selects. Because jsdom does not synthesise `click` from key events, send `keydown` (and assert it is not `defaultPrevented` by the tabs) followed by `click` on the focused `<button>` (research R4); assert the trigger tag is `BUTTON`. Cite data-model.md `TabsRootContext.activationMode` and `TabsRootContext.value` ("Selection" transitions)

### Implementation for User Story 2

- [ ] T012 [US2] Only if T010–T011 expose a gap: make the minimal fix in packages/libs/atlas-vue/src/components/Tabs/TabsList.vue or packages/libs/atlas-vue/src/components/Tabs/TabsTrigger.vue (roving focus via `useRovingFocus`, `getFocusIntent`, `getNextIndex`; selection via `ctx.select`), honouring data-model.md `TabsRootContext.orientation`, `TabsRootContext.activationMode`, `TabsRootContext.dir` and `Trigger.disabled`. Do not add an Enter/Space `keydown` handler (research R4). Do not edit `@atlas-vue/composables` unless the gap is in a composable, and then add a focused test for that composable under packages/libs/atlas-vue/src/tests/. Otherwise record "no change needed" in the PR body

**Checkpoint**: US1 and US2 both work independently

---

## Phase 5: User Story 3 — Server-render and hydration-stable ids (Priority: P3)

**Goal**: Trigger and panel ids are derived from `baseId` and the value, identical on server and client, with no hydration mismatch.

**Independent Test**: `renderToString` then `createSSRApp(...).mount(container)` in jsdom, with and without `baseId`; no mismatch warning, unchanged ids, `aria-controls` present after `nextTick`.

### Tests for User Story 3 ⚠️

- [ ] T013 [P] [US3] Write packages/libs/atlas-vue/src/tests/tabs/tabsHydration.test.ts (`// @vitest-environment jsdom`) per research R9 and quickstart scenario 10 (AC-149-4): render the tree with `renderToString` from `vue/server-renderer`, inject the HTML into a container, hydrate with `createSSRApp(...).mount(container)` with a spy on `console.warn` (and `console.error`), assert no hydration-mismatch message, assert every trigger `id` and panel `id`/`aria-labelledby` equal their server values, then `await nextTick()` and assert each trigger's `aria-controls` equals its panel id (server HTML has none — that is a post-mount update, not a mismatch). Run once with `baseId="acct"` (assert ids equal `acct-trigger-<key>`/`acct-content-<key>` per data-model.md "Derived ids") and once without `baseId`. Include at least one value with characters outside `[A-Za-z0-9-]`. Cite data-model.md `TabsRootContext.baseId`, `Trigger.id` and `Panel.value`
- [ ] T014 [US3] Keep packages/libs/atlas-vue/src/tests/tabs/tabsIds.test.ts unchanged unless T003 changes the import path it uses; if it does, update only the import

### Implementation for User Story 3

- [ ] T015 [US3] Only if T013 exposes a mismatch: fix id derivation in packages/libs/atlas-vue/src/components/Tabs/context.ts or the relevant part so ids stay pure functions of data-model.md `TabsRootContext.baseId` and `Trigger.id`/`Panel.value` (R-149-6), keeping `key(v)` injective; otherwise record "no change needed" in the PR body

**Checkpoint**: US1–US3 work independently

---

## Phase 6: User Story 4 — Automated accessibility checks (Priority: P4)

**Goal**: Accessibility checks pass for horizontal, vertical and disabled-tab states.

**Independent Test**: axe-core on the mounted jsdom DOM reports zero violations for the three states.

### Tests for User Story 4 ⚠️

- [ ] T016 [P] [US4] Write packages/libs/atlas-vue/src/tests/tabs/tabsAccessibility.test.ts (`// @vitest-environment jsdom`) per research R8 and quickstart scenario 12 (AC-149-5): import `axe-core` directly (no `vitest-axe`/`jest-axe`), mount with `renderTabs.ts` and an `aria-label` on the list, run `axe.run(container)` for (a) horizontal, (b) vertical and (c) a disabled tab, and assert `violations` is empty. Disable only layout-dependent rules (e.g. `color-contrast`) by name with a comment explaining why. Also assert the tabs-pattern ARIA that axe does not cover (single `tabindex="0"`, `aria-selected`, trigger↔panel links). Cite data-model.md `TabsRootContext.orientation` and `Trigger.disabled`

### Implementation for User Story 4

- [ ] T017 [US4] Only if T016 reports a violation: fix the markup in the affected part under packages/libs/atlas-vue/src/components/Tabs/ without disabling the rule; otherwise record "no change needed" in the PR body

**Checkpoint**: All acceptance criteria have tests

---

## Phase 7: Polish & Cross-Cutting Concerns (family stylesheet, docs, CI)

**Purpose**: Meet the Design's family-folder rule (`tabs.css`), keep style tests covering it, update docs, and validate on hosted CI

- [ ] T018 Create packages/libs/atlas-vue/src/components/Tabs/tabs.css containing `@layer components { … }` with the `.atlas-tabs-root`, `.atlas-tabs-list`, `.atlas-tabs-trigger` and `.atlas-tabs-content` rules moved verbatim from packages/libs/atlas-vue/src/styles/atlas-vue.css (about lines 361–460). Keep all class names and attribute selectors (`data-state`, `data-orientation`, `data-disabled`/`disabled`, `data-force-mount`) unchanged; logical inline properties only (research R3, contract "Styling contract")
- [ ] T019 Remove the moved `.atlas-tabs-*` rules from packages/libs/atlas-vue/src/styles/atlas-vue.css and add a CSS `@import` of the family file (via the path form the build resolves) directly after the `@layer` order statement, so `vite.config.ts` keeps a single CSS entry and `dist/atlas-vue.css` still contains the tab rules. Do not add `import "./tabs.css"` to `Tabs/index.ts` (research R3 alternative (a)) (depends on T018)
- [ ] T020 [P] Extend packages/libs/atlas-vue/src/tests/styles/logicalProperties.test.ts and packages/libs/atlas-vue/src/tests/styles/branding.test.ts to scan `src/components/**/*.css` in addition to `src/styles/atlas-vue.css` (quickstart scenario 13) (depends on T018)
- [ ] T021 [P] Update packages/libs/atlas-vue/src/tests/styles/themeOrder.test.ts only if the new `@import` breaks its string compilation: fix the harness (e.g. a `base`/loader option), never the CSS order or any cap (research R3 risk) (depends on T019)
- [ ] T022 [P] Update docs/components/Tabs.md: name `packages/libs/atlas-vue/src/components/Tabs/tabs.css` as the source of the tab styles (replacing `styles/atlas-vue.css`), document that `forceMount` keeps content mounted even with `unmountOnHide` (and that `unmountOnHide` removes content, not the panel element), note that the props types are exported from the family barrel, and keep the "use links, not tabs, for routes" guidance (spec Risks)
- [ ] T023 Open the PR from the task branch and let the hosted `quality` job in .github/workflows/ci.yml run (`npm ci`, lint, `test:lint-rules`, `format:check`, typecheck, build, `lint:package -w atlas-vue`, `npm test`). Check every quickstart.md scenario 1–14 against the job log, including both bundle-size tests (`src/tests/builder/bundleSize.test.ts`, `src/tests/flags/bundleSize.test.ts`) — if a cap is exceeded, report exact bytes to the owner and never raise it. Record the run URL and head SHA in the PR body. Do not run any of these checks locally, on agent compute, the `atlas-sandbox` VM or the shared GKE cluster; if hosted Actions is unavailable, queue or escalate
- [ ] T024 Wait for CodeRabbit's review of the final head and address every finding; flag to the package owner that packages/libs/atlas-vue/AGENTS.md ("CI is currently disabled") conflicts with G-1 (research R11) and that research R2's reading of "unmounted" needs reviewer confirmation. Do not merge: merging requires explicit owner authorisation and all gates passing

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies
- **Foundational (Phase 2)**: Depends on T001 (jsdom must be declared for `renderTabs.ts`) — BLOCKS all user story tests
- **User Stories (Phases 3–6)**: Each depends only on Phase 2. They can proceed in parallel or in priority order P1 → P2 → P3 → P4
- **Polish (Phase 7)**: T018–T022 depend only on Phase 1 and can run alongside the stories; T023–T024 depend on all desired stories and T018–T022

### User Story Dependencies

- **US1 (P1)**: After Phase 2. No dependency on other stories
- **US2 (P2)**: After Phase 2. Independent of US1 (the existing parts already render the semantics it relies on)
- **US3 (P3)**: After Phase 2. Independent; T013's `aria-controls` assertion relies on existing panel registration, not on T007
- **US4 (P4)**: After Phase 2. Independent; T016 (c) uses a disabled tab, not `forceMount`

### Within Each User Story

- Tests first; they must fail where a gap exists (notably T006 before T007)
- "Only if a gap" implementation tasks (T009, T012, T015, T017) follow their tests and may close with "no change needed"
- Story complete (green on hosted CI) before marking its checkpoint

### Dependency graph

```text
T001 ─▶ T002 ─┬─▶ US1: T004,T005,T006 ─▶ T007 ─▶ T008 ─▶ T009
T003 ─────────┤
              ├─▶ US2: T010,T011 ─▶ T012
              ├─▶ US3: T013,T014 ─▶ T015
              └─▶ US4: T016 ─▶ T017
T018 ─▶ T019 ─▶ T021
T018 ─▶ T020
T022 (any time)
all of the above ─▶ T023 ─▶ T024
```

### Parallel Opportunities

- T002 and T003 (different files) after T001
- All story test files T004/T005/T006, T010, T011, T013, T016 are separate files and can be written in parallel once Phase 2 is done
- T018 → (T019, T020) and T022 can run alongside any story phase
- Different workers can take US1, US2, US3 and US4 in parallel

---

## Parallel Example: User Story 1

```bash
# Write all US1 tests together:
Task: "tabsSemantics.test.ts — roles, aria-*, single tab stop, id links"
Task: "tabsSelection.test.ts — click/v-model/defaultValue/errors"
Task: "tabsPanels.test.ts — panel visibility matrix incl. forceMount + unmountOnHide"
# Then, in order:
Task: "Fix forceMount gate in TabsContent.vue"
Task: "Update unmountOnHide/forceMount JSDoc in types/tabs.ts"
```

## Parallel Example: User Stories 2–4 (after Phase 2)

```bash
Task: "tabsKeyboard.test.ts (US2)"
Task: "tabsActivation.test.ts (US2)"
Task: "tabsHydration.test.ts (US3)"
Task: "tabsAccessibility.test.ts (US4)"
Task: "tabs.css move (Polish T018)"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1: T001
2. Phase 2: T002, T003
3. Phase 3: T004–T009 (closes the R-149-5 `forceMount` bug)
4. **STOP and VALIDATE** on the hosted `quality` job (never locally)

### Incremental Delivery

1. Setup + Foundational → foundation ready
2. US1 → semantics and panels proven (MVP)
3. US2 → keyboard model and activation proven (AC-149-1/2)
4. US3 → SSR/hydration ids proven (AC-149-4)
5. US4 → accessibility checks (AC-149-5)
6. Polish → `tabs.css`, style-test coverage, docs, final hosted CI, review

All of this fits one PR. Merging needs explicit owner authorisation and every gate passing; these tasks grant no merge authority.

---

## Notes

- [P] tasks = different files, no dependencies on incomplete tasks
- Constrained fields from data-model.md are cited by `Entity.field` in the implementing or verifying tasks: `TabsRootContext.value` (T005, T009, T011), `.orientation` (T009, T010, T012, T016), `.activationMode` (T011, T012), `.dir` (T010, T012), `.unmountOnHide` (T006, T007, T008), `.baseId` (T009, T013, T015), `.collection` (T009, T010), `.panel registry` (T006); `Trigger.id` (T004, T009, T013, T015), `Trigger.element` (T004), `Trigger.disabled` (T004, T005, T009, T010, T012, T016); `Panel.value` (T004, T013, T015), `Panel.forceMount` (T006, T007, T008)
- Never edit `spec.md` (symlink to the approved `specs/149-atlas-vue-tabs.md`)
- Allowed runtime dependencies stay Vue, class-variance-authority, clsx and ts-pattern; no Reka UI code; no `variants.ts` or `messages.ts` for Tabs (research R5)
