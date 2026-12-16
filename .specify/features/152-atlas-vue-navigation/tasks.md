---
description: "Task list for 152-atlas-vue-navigation"
---

# Tasks: atlas-vue navigation lists and dropdown

**Input**: Design documents from `.specify/features/152-atlas-vue-navigation/`
(`spec.md` is a read-only symlink to `specs/152-atlas-vue-navigation.md`)

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/Navigation.md, contracts/Dropdown.md, quickstart.md

**Tests**: Included. The spec's acceptance criteria (AC-152-1 to AC-152-4) are
defined as component tests and accessibility checks, and R-152-2 requires a
type-check failure for a missing `label` (research R-4, R-9).

**Where checks run**: Only on GitHub-hosted Actions (constitution G-1, research
R-11). No task in this file runs builds, tests or checks on local compute, the
retired `atlas-sandbox` VM, or the shared GKE cluster. "Verify" steps are
verified by the hosted `quality` job on the PR.

**Organization**: `spec.md` has no explicit user-story section. The stories
below are derived from its Goals and requirements, in priority order:

| Story                                                                                       | Priority | Source                                                |
| ------------------------------------------------------------------------------------------- | -------- | ----------------------------------------------------- |
| US1 Labelled navigation landmark (`AtlasNavigation`)                                        | P1       | Goal 2, R-152-2, AC-152-1, AC-152-4, D-152-2, D-152-3 |
| US2 Bare list and item rendering for frames (`AtlasNavigationItems`, `AtlasNavigationItem`) | P2       | Goal 3, R-152-3, R-152-4, R-152-5, AC-152-1, AC-152-2 |
| US3 Dropdown of links (`AtlasDropdown`)                                                     | P3       | Goal 4, R-152-6, R-152-7, AC-152-3, AC-152-4, D-152-1 |

Goal 1 (one shared `NavigationItem` type, R-152-1) blocks every story and the
existing consumers, so it is in Phase 2 (Foundational).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)

## Path Conventions

- `PKG` = `packages/libs/atlas-vue/` (library package). Paths starting with
  `apps/`, `docs/` or `eslint.config.js` are relative to the repository root.
- Imports use `@atlas-vue/...` aliases only: no `../` imports, no deep family
  paths. Every public export has JSDoc. No `any`. No bare strings in templates.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Test tooling and folders used by every story

- [ ] T001 Check `packages/libs/atlas-vue/package.json` devDependencies for `jsdom` and `axe-core`. If feature 141 has already added them, change nothing. Otherwise add both with feature 141's exact pins (no `^`/`~`) and commit the updated root `package-lock.json` (G-7, research R-9). Runtime `dependencies` stay unchanged
- [ ] T002 [P] Create the test folders `packages/libs/atlas-vue/src/tests/components/Navigation/`, `packages/libs/atlas-vue/src/tests/components/Navigation/fixtures/` and `packages/libs/atlas-vue/src/tests/components/Dropdown/` (Vitest collects only `src/tests/**`, research R-9)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Deliver the R-152-1 type contract and migrate every in-repo consumer
from `name` to `label` so the package and apps compile (research R-1, R-2).

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.
The rename is mechanical only: no behaviour or markup changes in Header,
Navbar or Sidebar (G-8).

- [ ] T003 Replace the `NavigationItem` interface in `packages/libs/atlas-vue/src/types/navigation.ts` with the R-152-1 shape, implementing `data-model.md` `NavigationItem.label`, `NavigationItem.href` (now optional), `NavigationItem.active`, `NavigationItem.disabled`, `NavigationItem.key`, `NavigationItem.badge`, `NavigationItem.description` and `NavigationItem.icon`. Rewrite its JSDoc so it describes `label` (not `name`) and per-field docs; no deprecated `name` alias (research R-1)
- [ ] T004 Add the exported `NavigationGroup` interface with JSDoc in `packages/libs/atlas-vue/src/types/navigation.ts`, implementing `data-model.md` `NavigationGroup.label` and `NavigationGroup.items` (depends on T003)
- [ ] T005 Export `NavigationGroup` alongside `NavigationItem` from `packages/libs/atlas-vue/src/types/index.ts` (depends on T004)
- [ ] T006 [P] Update `packages/libs/atlas-vue/src/types/header.ts` (`HeaderProductItem`, `HeaderActionItem`, `loginItem`), `packages/libs/atlas-vue/src/types/sidebar.ts` (`SidebarItem`) and `packages/libs/atlas-vue/src/types/navbar.ts` so they follow the new `NavigationItem` (`data-model.md` `NavigationItem.label`, `NavigationItem.href`): fix any JSDoc that mentions `name` and any field that re-declares `href` as required; no other change (depends on T003)
- [ ] T007 [P] Rename `item.name`/`action.name` to `item.label`/`action.label` (keys and rendered text only) in `packages/libs/atlas-vue/src/components/Headers/HeaderItem.vue`, `packages/libs/atlas-vue/src/components/Headers/HeaderItems.vue` and `packages/libs/atlas-vue/src/components/Headers/HeaderLogin.vue` (depends on T003)
- [ ] T008 [P] Rename `item.name` to `item.label` (key and rendered text only) in `packages/libs/atlas-vue/src/components/Sidebar/SidebarContentGroup.vue` (depends on T003)
- [ ] T009 [P] Rename `item.name` to `item.label` (the `:key` and the rendered text) in `packages/libs/atlas-vue/src/components/Navigation/NavigationItems.vue` as a pure rename; the `key ?? label` and icon/badge changes come in US2 (depends on T003)
- [ ] T010 [P] Rename `name:` to `label:` in navigation item literals only (not unrelated `name` uses such as args, story names or form fields) in `apps/storybook-vue/src/stories/Navbar.stories.ts`, `NavigationItems.stories.ts`, `NavigationItem.stories.ts`, `Dropdown.stories.ts`, `Disclosure.stories.ts`, `Header.stories.ts` and `Sidebar.stories.ts` under `apps/storybook-vue/src/stories/`, plus any other story that builds `NavigationItem`, `SidebarItem` or Header item literals (depends on T003)
- [ ] T011 [P] Change `item.name === "Dashboard"` (and any other `NavigationItem` `name` use) to `label` in `apps/admin-portal/src/tenants/TenantDashboard.vue` (depends on T003)
- [ ] T012 [P] Rename `name` → `label` in item examples in `docs/components/Navbar.md`, `docs/components/Sidebar.md`, `docs/components/Headers.md` and `docs/components/Link.md` (and in any README that shows a navigation item literal; none was found at planning time)
- [ ] T013 [P] Create `packages/libs/atlas-vue/src/components/Navigation/types.ts` with a JSDoc'd `export type { NavigationItem, NavigationGroup, NavigationItemsProps, NavigationItemProps } from "@atlas-vue/types"` (re-export only, no declarations, research R-2), and add `export type { … } from "./types"` with JSDoc to `packages/libs/atlas-vue/src/components/Navigation/index.ts` (depends on T004)
- [ ] T014 [P] Create `packages/libs/atlas-vue/src/components/Navigation/navigation.css` with an `@layer components` block and move the standalone `.atlas-navigation-items` rule (around line 2186) into it from `packages/libs/atlas-vue/src/styles/atlas-vue.css`; add the matching `@import` in `atlas-vue.css` following feature 141's approach. Leave rules scoped under other families (for example `.atlas-navbar-navigation .atlas-navigation-items`, `.atlas-sidebar-items .atlas-navigation-item`) in place (research R-8)

**Checkpoint**: The new type contract is in place, every consumer uses `label`,
and the package and apps type-check on the hosted runner.

---

## Phase 3: User Story 1 - Labelled navigation landmark (Priority: P1) 🎯 MVP

**Goal**: An app writes `<AtlasNavigation label="Main" :items>` and gets a named
`nav` landmark with the list inside, with no hand-written wrapper; leaving out
`label` is a type error (R-152-2, D-152-2, D-152-3).

**Independent Test**: Mount `<AtlasNavigation label="Main" :items="[{label:'Home',href:'/',active:true},{label:'Docs',href:'/docs'}]" />` and see `nav[aria-label="Main"] > ul > li > a` twice with `aria-current="page"` on the first link; axe reports zero violations for both orientations; the `MissingLabel.vue` fixture keeps `vue-tsc` green only because the expected error exists (quickstart scenarios 1 and 5).

### Tests for User Story 1 ⚠️

> Write these first and make sure they fail before the implementation lands.

- [ ] T015 [P] [US1] Write `packages/libs/atlas-vue/src/tests/components/Navigation/Navigation.test.ts` (`// @vitest-environment jsdom`, mount with `createApp` + `h`): `nav[aria-label="Main"] > ul > li > a` for each item, `aria-current="page"` and `data-active` on the active link, `data-orientation` forwarded (`horizontal` default, `vertical` when set), the default slot replaces the generated items, exactly one `nav`, and `as`/`asChild` are not props (contract Navigation.md, AC-152-1)
- [ ] T016 [P] [US1] Write `packages/libs/atlas-vue/src/tests/components/Navigation/Navigation.a11y.test.ts` (`// @vitest-environment jsdom`): run axe-core on a mounted `AtlasNavigation` with `orientation="horizontal"` and with `orientation="vertical"` and expect zero violations (AC-152-4)
- [ ] T017 [P] [US1] Create the type-check fixture `packages/libs/atlas-vue/src/tests/components/Navigation/fixtures/MissingLabel.vue` that renders `<AtlasNavigation :items="[]" />` immediately preceded by `<!-- @vue-expect-error label is required -->`, importing `AtlasNavigation` via an `@atlas-vue/...` alias; it is covered by `tsconfig.test.json`'s `src` include (research R-4, R-152-2)

### Implementation for User Story 1

- [ ] T018 [US1] Add the exported, JSDoc'd `NavigationProps` interface to `packages/libs/atlas-vue/src/types/navigation.ts`, implementing `data-model.md` `NavigationProps.label` (required: no `?`, no default), `NavigationProps.items` and `NavigationProps.orientation`; no `as`/`asChild`. Export it from `packages/libs/atlas-vue/src/types/index.ts`
- [ ] T019 [US1] Create `packages/libs/atlas-vue/src/components/Navigation/Navigation.vue` (`<script setup lang="ts">`, `defineOptions({ name: "AtlasNavigation" })`): render `<nav class="atlas-navigation" :aria-label="label">` wrapping `<AtlasNavigationItems :items :orientation>` and forward the default slot; props from `NavigationProps` with defaults per `data-model.md` `NavigationProps.items` and `NavigationProps.orientation`; no bare strings, no locale keys (research R-4, R-10) (depends on T018)
- [ ] T020 [US1] Add `NavigationProps` to the re-export list in `packages/libs/atlas-vue/src/components/Navigation/types.ts` (depends on T018)
- [ ] T021 [US1] Add `/** … */ export { default as AtlasNavigation } from "./Navigation.vue";` and `NavigationProps` to the type export in `packages/libs/atlas-vue/src/components/Navigation/index.ts`, matching contracts/Navigation.md "Public exports" (depends on T019, T020)
- [ ] T022 [P] [US1] Add the `.atlas-navigation` rule (block display, no list styling) inside `@layer components` in `packages/libs/atlas-vue/src/components/Navigation/navigation.css` (research R-8)
- [ ] T023 [US1] Confirm `packages/libs/atlas-vue/src/index.ts` exposes `AtlasNavigation`, `NavigationItem`, `NavigationGroup` and `NavigationProps` through its existing `export * from "./components"` and `export * from "./types"` with no duplicate-export ambiguity (both resolve to the same declaration, research R-2); edit only if an export is missing (depends on T021)

**Checkpoint**: US1 is complete and testable on its own: the MVP landmark
component works with the foundational type and list.

---

## Phase 4: User Story 2 - Bare list and item rendering for frames (Priority: P2)

**Goal**: Frames that already own a `nav` (and the dropdown) use
`AtlasNavigationItems` directly; items render icon, label and badge, key on
`key ?? label`, and disabled items are inert (R-152-3, R-152-4, R-152-5).

**Independent Test**: Mount `AtlasNavigationItems` alone: no `nav`, no `role`,
`li` wrappers under `ul`/`ol` only; an item with `icon` renders `AtlasIcon`
before the label and `badge: 0` renders after it; a `{ disabled: true, href: '/x' }`
item has no `href` and emits no `select` on click (quickstart scenarios 2 and 3).

### Tests for User Story 2 ⚠️

- [ ] T024 [P] [US2] Write `packages/libs/atlas-vue/src/tests/components/Navigation/NavigationItems.test.ts` (`// @vitest-environment jsdom`): bare list renders no `nav`, no `role`, no `tabindex`; `li` wrapping for `as="ul"`/`"ol"` and none for e.g. `as="div"`; default slot replaces generated items; two items with the same `label` but distinct `key` both render and patch correctly on reorder; attributes/listeners land on the root (contract Navigation.md, AC-152-1)
- [ ] T025 [P] [US2] Write `packages/libs/atlas-vue/src/tests/components/Navigation/NavigationItem.test.ts` (`// @vitest-environment jsdom`): renders an `a` by default; enabled click emits `select(MouseEvent)`; disabled item has no `href`, `aria-disabled="true"`, `data-disabled`, and `click()` emits no `select` (AC-152-2); `icon` renders `AtlasIcon` before the label and `badge` renders `span.atlas-navigation-badge` after it; `badge: 0` renders, `badge: ""` and no badge render nothing; `icon`/`trailing` slots override the fallbacks; `description` is not rendered (contract Navigation.md, R-152-5)

### Implementation for User Story 2

- [ ] T026 [US2] Change `NavigationItemProps` in `packages/libs/atlas-vue/src/types/navigation.ts` from `LinkProps` to `LinkProps` plus `icon` and `badge`, implementing `data-model.md` `NavigationItemProps.icon` and `NavigationItemProps.badge`, with JSDoc. Import `LinkProps` from `@atlas-vue/types` (feature 141's family re-export may not have landed, research R-2)
- [ ] T027 [US2] Add the `icon` and `badge` props to `packages/libs/atlas-vue/src/components/Navigation/NavigationItem.vue`: the `icon` slot falls back to `<AtlasIcon :name="icon" />` (imported from `@atlas-vue/components/Icons`) when `icon` is set; the default slot is the label; the `trailing` slot falls back to `<span class="atlas-navigation-badge">{{ badge }}</span>` following the render rule in `data-model.md` `NavigationItem.badge`. Keep the existing `AtlasLink` wrapping, `select` emit and disabled blocking (`useDisabledControl`) unchanged (research R-5) (depends on T026)
- [ ] T028 [US2] Update `packages/libs/atlas-vue/src/components/Navigation/NavigationItems.vue`: `:key="item.key ?? item.label"` (`data-model.md` `NavigationItem.key`, `NavigationItem.label`); pass `href`, `active`, `disabled`, `icon` and `badge` to `AtlasNavigationItem` (`data-model.md` `NavigationItem.href`, `NavigationItem.active`, `NavigationItem.disabled`, `NavigationItem.icon`, `NavigationItem.badge`); do not render `data-model.md` `NavigationItem.description`; add no `nav`, `role`, `tabindex` or key handlers (R-152-4, research R-3) (depends on T027)
- [ ] T029 [P] [US2] Add the `.atlas-navigation-badge` rule (and spacing for the leading icon if needed) inside `@layer components` in `packages/libs/atlas-vue/src/components/Navigation/navigation.css` (research R-8)

**Checkpoint**: US1 and US2 both work independently; the list and items are
ready to be reused by the dropdown and other frames.

---

## Phase 5: User Story 3 - Dropdown of links (Priority: P3)

**Goal**: `<AtlasDropdown text="Resources" :items>` shows a disclosure of links
(not an ARIA menu) that closes on Escape (focus back on the trigger), outside
press and activation of any link, including slot-provided links (R-152-6,
R-152-7, D-152-1).

**Independent Test**: Click the trigger (`aria-expanded` goes `false` → `true`,
`aria-controls` equals the content `id`); Escape closes it with focus on the
trigger; `pointerdown` on `body` closes it; clicking a generated link and a
slot-provided link each closes it; a disabled item keeps it open; axe passes
with it open (quickstart scenarios 4 and 5).

### Tests for User Story 3 ⚠️

- [ ] T030 [P] [US3] Write `packages/libs/atlas-vue/src/tests/components/Dropdown/Dropdown.test.ts` (`// @vitest-environment jsdom`) covering every row of contracts/Dropdown.md "Behavioural checks": `aria-expanded`/`aria-controls`; open on trigger click; Escape closes and `document.activeElement` is the trigger; `pointerdown` on `document.body` closes; generated-link click closes; default-slot link click closes; slot `close()` closes; disabled item click keeps it open; `disabled` trigger does not toggle; `v-model:open` is two-way; `defaultOpen` starts open; `trigger` slot replaces `text`; no `role="menu"` (AC-152-2, AC-152-3, R-152-6, R-152-7)
- [ ] T031 [P] [US3] Write `packages/libs/atlas-vue/src/tests/components/Dropdown/Dropdown.a11y.test.ts` (`// @vitest-environment jsdom`): run axe-core on an open `AtlasDropdown` with items and expect zero violations (AC-152-4)

### Implementation for User Story 3

- [ ] T032 [US3] Move `packages/libs/atlas-vue/src/components/Dropdowns/` to `packages/libs/atlas-vue/src/components/Dropdown/` (`Dropdown.vue`, `index.ts`) and change `export * from "./Dropdowns"` to `export * from "./Dropdown"` in `packages/libs/atlas-vue/src/components/index.ts` (research R-6)
- [ ] T033 [US3] Update `eslint.config.js` for the rename: the `atlasFamilies` entry `"Dropdowns"` (around line 22) → `"Dropdown"`, and the "Layer-2 composites (D9)" override (around lines 442–450): `files: [atlasSrc + "/components/Dropdown/**"]` and both `withOwnEntry("@atlas-vue/components/Dropdown")` calls, so Dropdown may still import `@atlas-vue/components/Disclosure` and `@atlas-vue/components/Navigation` (research R-6) (depends on T032)
- [ ] T034 [US3] In `packages/libs/atlas-vue/src/components/Dropdown/Dropdown.vue`, move the `closeOnLink` click listener from the generated `AtlasNavigationItems` to `AtlasDisclosureContent` so a click on any enabled `a[href]` inside the content (generated or default-slot) closes it; keep the `!event.defaultPrevented` guard so capture-blocked disabled items do not close it. Pass `orientation="vertical"` to the list and keep the `trigger` slot, default slot with `close`, `v-model:open` and `disabled` behaviour; Escape and outside press stay with `useDismiss` (no change) (research R-7) (depends on T032)
- [ ] T035 [US3] Confirm `DropdownProps` in `packages/libs/atlas-vue/src/types/dropdown.ts` matches `data-model.md` `DropdownProps.text`, `DropdownProps.items` (now the R-152-1 `NavigationItem`), `DropdownProps.defaultOpen`, `DropdownProps.disabled` and `DropdownProps.open`, with JSDoc on each field; edit only where it differs
- [ ] T036 [US3] Rewrite `packages/libs/atlas-vue/src/components/Dropdown/index.ts` to match contracts/Dropdown.md "Public exports": JSDoc'd `AtlasDropdown` export ("A disclosure of navigation links (not an ARIA menu).") and `export type { DropdownProps } from "@atlas-vue/types"` (depends on T032, T035)
- [ ] T037 [US3] Create `packages/libs/atlas-vue/src/components/Dropdown/dropdown.css` with an `@layer components` block, move the `.atlas-dropdown*` rules (around lines 767–830) into it from `packages/libs/atlas-vue/src/styles/atlas-vue.css`, and add the matching `@import` in `atlas-vue.css` (research R-8) (depends on T032)

**Checkpoint**: All three stories are independently functional.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Docs, sweeps and the hosted-CI gate

- [ ] T038 [P] Update `docs/components/Navigation.md`: `AtlasNavigation` (required `label`, `items`, `orientation`, default slot), the new `NavigationItem` fields and `NavigationGroup` (link to the types, do not restate `data-model.md` rules), `icon`/`badge` on `AtlasNavigationItem`, list keys from `key ?? label`, and the "item without `href` renders an `a` with no `href`" note (research R-1, R-3, R-5)
- [ ] T039 [P] Update `docs/components/Dropdown.md`: disclosure of links (not a menu), closes on Escape, outside press and any link in the content including slot links, `label` item literals
- [ ] T040 [P] Repo-wide text search (read-only) for leftovers and fix any found: `Dropdowns` (outside `node_modules`/`dist`), `NavigationItem` `name` fields, `item.name`/`action.name` in navigation consumers, and `../` imports in `packages/libs/atlas-vue/src/components/Navigation/` and `packages/libs/atlas-vue/src/components/Dropdown/`
- [ ] T041 Review every public export added or changed in `packages/libs/atlas-vue/src/components/Navigation/index.ts`, `packages/libs/atlas-vue/src/components/Dropdown/index.ts`, `packages/libs/atlas-vue/src/types/navigation.ts` and `packages/libs/atlas-vue/src/types/dropdown.ts` for JSDoc and no `any`, and the four SFCs for bare strings
- [ ] T042 Open or update the feature PR so the hosted `quality` job in `.github/workflows/ci.yml` runs quickstart.md steps 1–10; record the head SHA and every result in the PR body. Do not run them locally, on local compute, the retired `atlas-sandbox` VM or the shared GKE cluster; if hosted Actions is unavailable, queue or escalate (G-1, research R-11). If a bundle-size test exceeds its cap, report exact bytes to the owner and never raise the cap. Do not merge: merging needs explicit owner authorisation and all review gates
- [ ] T043 List the spec-owner follow-ups from plan.md "Spec deviations and owner follow-ups" in the PR body (R-2 `types.ts` re-exports, R-6 `Icons/` folder, R-9 test location, R-11 package-guide CI conflict, R-1 rename scope); `spec.md` is not edited

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Depends on Setup. BLOCKS all user stories (the type change breaks every consumer until T006–T012 land).
- **User Stories (Phase 3–5)**: Each depends only on Foundational.
- **Polish (Phase 6)**: Depends on the stories being delivered; T042 is the final gate.

### User Story Dependencies

- **US1 (P1)**: After Phase 2. No dependency on US2 or US3 (uses the list as migrated in T009).
- **US2 (P2)**: After Phase 2. Independent of US1; shares `src/types/navigation.ts` and `navigation.css` with US1, so do not edit those files in parallel across stories (T018 vs T026, T022 vs T029).
- **US3 (P3)**: After Phase 2. Uses `AtlasNavigationItems` from Phase 2; independent of US1. If US2 has landed, dropdown items also show icons and badges, but no US3 test depends on it.

### Within Each User Story

- Tests are written first and fail before implementation.
- Types (`src/types/*.ts`) → SFCs → family `types.ts`/`index.ts` → root-entry check.
- Same-file tasks are sequential: `src/types/navigation.ts` (T003 → T004 → T018 → T026), `Navigation/index.ts` (T013 → T021), `Navigation/types.ts` (T013 → T020), `NavigationItems.vue` (T009 → T028), `navigation.css` (T014 → T022 → T029), `atlas-vue.css` (T014 → T037).

### Parallel Opportunities

- Phase 2: after T003, T006–T012 all touch different files and run in parallel; T013 and T014 run in parallel after T004.
- US1: T015, T016, T017 in parallel; T022 in parallel with T018–T021.
- US2: T024, T025 in parallel; T029 in parallel with T026–T028.
- US3: T030, T031 in parallel; after T032, T033, T034, T035 and T037 touch different files.
- Polish: T038, T039, T040 in parallel.
- With several workers, US1, US2 and US3 can proceed in parallel after Phase 2, respecting the shared-file notes above.

---

## Parallel Example: User Story 1

```text
Task: "Navigation.test.ts in packages/libs/atlas-vue/src/tests/components/Navigation/"   (T015)
Task: "Navigation.a11y.test.ts in packages/libs/atlas-vue/src/tests/components/Navigation/"  (T016)
Task: "MissingLabel.vue fixture in packages/libs/atlas-vue/src/tests/components/Navigation/fixtures/"  (T017)
```

## Parallel Example: User Story 2

```text
Task: "NavigationItems.test.ts in packages/libs/atlas-vue/src/tests/components/Navigation/"  (T024)
Task: "NavigationItem.test.ts in packages/libs/atlas-vue/src/tests/components/Navigation/"   (T025)
Task: ".atlas-navigation-badge in packages/libs/atlas-vue/src/components/Navigation/navigation.css"  (T029)
```

## Parallel Example: User Story 3

```text
Task: "Dropdown.test.ts in packages/libs/atlas-vue/src/tests/components/Dropdown/"       (T030)
Task: "Dropdown.a11y.test.ts in packages/libs/atlas-vue/src/tests/components/Dropdown/"  (T031)
# after T032:
Task: "eslint.config.js rename entries"            (T033)
Task: "Dropdown.vue closeOnLink on content"        (T034)
Task: "dropdown.css move from atlas-vue.css"       (T037)
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1: Setup.
2. Phase 2: Foundational (type contract plus `name` → `label` migration; critical, blocks everything).
3. Phase 3: US1 (`AtlasNavigation`).
4. **STOP and VALIDATE** on the hosted `quality` job: Navigation tests, axe, and the `MissingLabel.vue` typecheck fixture.

### Incremental Delivery

1. Setup + Foundational → contract in place, consumers compile.
2. - US1 → labelled landmark (MVP).
3. - US2 → icon/badge rendering, stable keys, disabled coverage.
4. - US3 → `Dropdown/` rename, close on any link.
5. Polish → docs, sweeps, hosted CI results in the PR body.

All increments ship in the same feature PR (consumers must compile after the
type change). The PR is never merged without explicit owner authorisation and
all review gates.

---

## Notes

- [P] tasks = different files, no dependencies on incomplete tasks.
- Field constraints are canonical in `data-model.md`; tasks cite `Entity.field`
  rather than restating them.
- Spec deviations (R-2, R-6, R-9, R-11, R-1) are recorded in plan.md; `spec.md`
  is never edited.
- Feature 141 should land first (jsdom/axe pins, `LinkProps` family export);
  T001 and T026 cover the case where it has not.
