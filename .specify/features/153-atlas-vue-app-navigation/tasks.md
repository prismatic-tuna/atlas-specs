---
description: "Task list for atlas-vue app navigation: Navbar, Header, Sidebar"
---

# Tasks: atlas-vue app navigation: Navbar, Header, Sidebar

**Input**: Design documents from `.specify/features/153-atlas-vue-app-navigation/`

**Prerequisites**: plan.md, spec.md (read-only symlink), research.md, data-model.md, contracts/app-frame-api.md, contracts/narrow-menu.md, quickstart.md

**Tests**: Included. The spec's acceptance criteria AC-153-1…6 name browser tests, component tests, accessibility checks and a shared contract suite.

**Organization**: The spec lists requirements, not prioritized user stories. Its central decision (D-153-1) is one shared contract with three wide-screen layouts. So each story delivers one frame on that shared contract, and each story can be shipped and tested on its own:

- **US1 (P1, MVP)**: `AtlasNavbar` on the shared contract, including the narrow-screen modal menu (R-153-1…7).
- **US2 (P2)**: `AtlasSidebar` on the same contract, with a vertical `aside` layout (R-153-1…6, R-153-9).
- **US3 (P3)**: `AtlasHeader` on the same contract, plus the product menu and the `Headers/` → `Header/` move (R-153-1…6, R-153-8).

Sidebar comes before Header because it reuses the contract without adding anything. Header adds the product menu and the largest migration (folder move and removed exports).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: The user story the task belongs to (US1, US2, US3)
- All source paths are relative to the repository root. `PKG` = `packages/libs/atlas-vue`.

## Citation key for data-model.md

Field citations use `data-model.md` `Entity.field`. Entity names map to data-model.md sections as follows:

- `NavigationItem.*`, `NavigationGroup.*`: §1 (consumed, never redefined here)
- `FrameProps.*`: §3 "Shared frame props" (named `FrameProps` in contracts/app-frame-api.md; each family declares its own copy)
- `HeaderProps.*`: §3 "Header-only additions"
- `NarrowMenu.state`, `NarrowMenu.event`, `NarrowMenu.reason`: §4
- `ProductsDisclosure.open`: §5
- `Surface.*` (wide, toggle, panel ids and landmarks): §6
- `AtlasMessages.<key>`: §7

## Execution rules (apply to every task)

- Builds, tests, lint and typecheck run **only** in the `quality` job of `.github/workflows/ci.yml` on GitHub-hosted Actions (constitution G-1, research R10). Do not run them locally, on local compute, on the shared GKE cluster or on `atlas-sandbox`. If hosted Actions is unavailable, queue the run or escalate; do not fall back. The "local checks are the gate" line in repository policy is superseded; do not follow it and do not edit it here.
- Do not redefine `NavigationItem`, `NavigationGroup`, `AtlasMessages` or the family layout rules (G-6). No frame imports another frame family's files; use only `@atlas-vue/...` aliases and public Navigation/Icon exports.
- Every public export has JSDoc. No `any`. No literal user-facing text (locale keys only). State is exposed through `data-*`. Colours come only from `--atlas-*` tokens.
- Never raise a bundle-size cap (R11). Never edit `spec.md`. This task list grants no merge authority; review, CodeRabbit, spend and merge gates stay as they are.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the prerequisite gate and add the test tooling the acceptance criteria need.

- [ ] T001 Re-check every row of the R0 table in research.md against the task branch's pinned commit (read-only): the `domain-imports` rule in `eslint-rules/`, `AtlasMessages` augmentation in `PKG/src/locale/`, Vitest discovery of `PKG/src/components/*/tests/**`, the accessibility-check helper, and root-entry exports of `NavigationItem` (with `label`, `badge`, `description`, `icon`, `key`) and `NavigationGroup` from `PKG/src/components/Navigation/index.ts`. Record each row as Met or Not met, with file evidence, in `.specify/features/153-atlas-vue-app-navigation/gate.md`. **If any row is Not met, stop and report to the owner. Do not build stand-ins (G-3, R1).**
- [ ] T002 If T001 found that the upstream names or shapes differ from what this plan assumed (for example the helper's name, the `AtlasMessages` augmentation syntax, the Icon folder name), update `.specify/features/153-atlas-vue-app-navigation/contracts/app-frame-api.md` and `data-model.md` §1 to match, and log each change in `gate.md`. Do not touch `spec.md`.
- [ ] T003 Add a `browser` Vitest project for `*.browser.test.ts` files in `PKG/vitest.config.ts`, using `@vitest/browser-playwright` with Chromium and viewports 360×800 and 1280×800. Pin the exact versions `apps/storybook-vue/package.json` uses in `PKG/package.json`, and commit the updated `package-lock.json` (G-7, R9). Skip this task, and note that in `gate.md`, if the family-contract work already provides a browser project. Also make sure the jsdom project includes `src/components/*/tests/**/*.test.ts` and `src/tests/contracts/**/*.test.ts` and excludes `*.browser.test.ts`.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Shared test fixtures and the shared contract suite body that every frame story registers against (AC-153-6). No frame code here, because each family owns its own SFC (R2).

**⚠️ CRITICAL**: No user story work starts until T001 passes and this phase is done.

- [ ] T004 [P] Create the shared test fixtures in `PKG/src/tests/contracts/appFrameFixtures.ts`. Include: a `FrameUnderTest` descriptor `{ name, component, family: "navbar" | "header" | "sidebar", wideRoot: "header" | "aside" }`; sample `items`, `groups` (one labelled, one unlabelled per `data-model.md` `NavigationGroup.label`) and items with `badge`, `disabled` and `href` (`data-model.md` `NavigationItem.badge`, `NavigationItem.disabled`, `NavigationItem.href`); a `mountFrame` helper that installs a locale; a locale-override factory keyed by `<family>.menuLabel`/`.closeLabel`/`.navLabel`; and `HTMLDialogElement.showModal`/`close` stubs for jsdom, applied only if jsdom lacks them.
- [ ] T005 Write the shared jsdom contract suite body as an exported `runAppFrameContract(frame: FrameUnderTest)` in `PKG/src/tests/contracts/appFrameContract.ts`, using T004's fixtures. It must assert, for the given frame:
  - (a) content resolution per data-model.md §2: `groups` wins over `items`, `items` become one unlabelled group, and empty content with no `navigation` slot renders no `nav` (`data-model.md` `FrameProps.items`, `FrameProps.groups`).
  - (b) the `brand`/`navigation`/`actions`/`footer` slots render on the wide surface and in the open panel, in the §6 order, and the `navigation` slot replaces content on both surfaces.
  - (c) `v-model:menuOpen`, controlled and uncontrolled: `update:menuOpen` is emitted on entering and leaving `open`, and external `true`/`false` sends `OPEN`/`CLOSE{external}` (`data-model.md` `FrameProps.menuOpen`, `NarrowMenu.state`, `NarrowMenu.reason`).
  - (d) `defaultMenuOpen` is read once (`data-model.md` `FrameProps.defaultMenuOpen`; narrow-menu.md invariant 6).
  - (e) the toggle has `type=button`, `aria-expanded` equal to state, and `aria-controls` pointing at the always-present `dialog` (invariant 4). Panel contents are unmounted while closed. `data-state` is on the root and the panel.
  - (f) the close button closes the menu, and a `cancel` event is `preventDefault`ed and closes with reason `escape`.
  - (g) an enabled link closes the menu and a disabled item does not (AC-153-3, invariant 3).
  - (h) labels: the prop wins over the locale, the locale wins over the default, and changes apply right away (`data-model.md` `FrameProps.menuLabel`, `FrameProps.closeLabel`, `FrameProps.navLabel`; AC-153-4; invariant 7).
  - (i) group headings render at `headingLevel`, each group's list is `aria-labelledby` its heading, and out-of-range values are clamped with a dev-only `warnOnce` (`data-model.md` `FrameProps.headingLevel`).
  - (j) `badge` renders after the label (`data-model.md` `NavigationItem.badge`).
  - (k) there is one `nav[aria-label]` per surface, and generated ids never repeat across surfaces (`data-model.md` `Surface.*`; invariant 5).
  - (l) disposing the scope while open closes the dialog and pops the top layer.
  - (m) the accessibility-check helper passes with the menu open and with it closed (AC-153-5).
- [ ] T006 [P] Write the shared browser suite body as an exported `runAppFrameBrowserContract(frame: FrameUnderTest)` in `PKG/src/tests/contracts/appFrameBrowserContract.ts`. It must check:
  - at 360×800, the toggle is visible and the wide `nav` is not in the accessibility tree; at 1280×800, the toggle is hidden and the full layout shows (AC-153-1, V1).
  - at 360, after opening, repeated Tab and Shift+Tab keep focus inside the `dialog`; Escape closes it and focus returns to the toggle; the same holds for the close button (AC-153-2, V2, invariants 1–2).
  - widening past `md` while open closes the menu with reason `breakpoint` (`data-model.md` `NarrowMenu.reason`).
  - the accessibility helper passes at both widths, with the menu open and closed (AC-153-5, V5).

**Checkpoint**: The gate has passed and the shared suites exist. Frame stories can start, in parallel if staffed.

---

## Phase 3: User Story 1: AtlasNavbar on the shared contract (Priority: P1) 🎯 MVP

**Goal**: Rewrite `AtlasNavbar` in place so that it takes `items`/`groups`, the four slots and `v-model:menuOpen`, and opens a native-`dialog` modal panel driven by a state machine below `md`. On wide screens it is one horizontal `header` bar (R-153-1…7).

**Independent Test**: The shared contract suite and the browser suite pass for `AtlasNavbar` alone (V1–V6 with only the Navbar registered), plus the Navbar component tests, in the hosted `quality` job.

### Tests for User Story 1 ⚠️ (write first; they must fail before implementation)

- [ ] T007 [P] [US1] Create `PKG/src/tests/contracts/appFrame.test.ts` with `describe.each(frames)(…, runAppFrameContract)`, where `frames` starts as `[navbarFrame]` (`family: "navbar"`, `wideRoot: "header"`).
- [ ] T008 [P] [US1] Write Navbar-specific component tests in `PKG/src/components/Navbar/tests/Navbar.test.ts`: the wide order inside `header.atlas-navbar` is brand · `nav` · actions · footer (data-model.md §6); the `navbar.*` locale defaults come from `messages.ts` (`data-model.md` `AtlasMessages.navbar.menuLabel`, `AtlasMessages.navbar.closeLabel`, `AtlasMessages.navbar.navLabel`); there is no `mobileOpen`/`defaultMobileOpen` prop; link activation closes the menu (AC-153-3).
- [ ] T009 [P] [US1] Write `PKG/src/components/Navbar/tests/Navbar.browser.test.ts`. It calls `runAppFrameBrowserContract(navbarFrame)` and also asserts that at 1280 px the bar is one horizontal row (AC-153-1).

### Implementation for User Story 1

- [ ] T010 [P] [US1] Create `PKG/src/components/Navbar/messages.ts`. It declares `navbar.menuLabel`, `navbar.closeLabel` and `navbar.navLabel` on `AtlasMessages` with the defaults from `data-model.md` `AtlasMessages.navbar.menuLabel`, `AtlasMessages.navbar.closeLabel` and `AtlasMessages.navbar.navLabel`, using the augmentation syntax recorded in `gate.md`.
- [ ] T011 [P] [US1] Create `PKG/src/components/Navbar/navbar.css` inside `@layer components`. It defines `.atlas-navbar[-<part>][--<modifier>]` classes for the horizontal wide bar, the toggle, the panel and the close button. The wide surface is hidden and the toggle shown below `@media (width >= theme(--breakpoint-md, 48rem))` (R4). State selectors use only `data-state`. Colours use only `--atlas-*` tokens.
- [ ] T012 [US1] Rewrite `PKG/src/components/Navbar/Navbar.vue` (`<script setup lang="ts">`), wide surface and shared props:
  - Declare `NavbarProps` with `items`, `groups`, `menuOpen`, `defaultMenuOpen`, `menuLabel`, `closeLabel`, `navLabel` and `headingLevel` (`data-model.md` `FrameProps.items`, `FrameProps.groups`, `FrameProps.menuOpen`, `FrameProps.defaultMenuOpen`, `FrameProps.menuLabel`, `FrameProps.closeLabel`, `FrameProps.navLabel`, `FrameProps.headingLevel`). There are no brand props (R-153-2).
  - Declare typed emits and slots.
  - Implement content resolution (data-model.md §2) and render groups through the Navigation family's public `AtlasNavigationItems`, with headings at the clamped `headingLevel` (`data-model.md` `NavigationGroup.label`, `NavigationItem.badge`).
  - Derive all ids from one `useAtlasId` base (`data-model.md` `Surface.*`; R7).
  - Render the wide `header.atlas-navbar` with brand · `nav[aria-label=navLabel]` · actions · footer.
- [ ] T013 [US1] Add the narrow menu to `PKG/src/components/Navbar/Navbar.vue`, following contracts/narrow-menu.md:
  - Build a `createMachine`/`useMachine` `closed ⇄ open` machine kept in sync with `useControllable` (`data-model.md` `NarrowMenu.state`, `NarrowMenu.event`, `NarrowMenu.reason`).
  - The toggle `button` has `aria-expanded`/`aria-controls`.
  - The `dialog` is always rendered. Its contents (brand, `nav`, actions, footer, close button) mount only while `open`.
  - Entry effects: `useTopLayer().push`, `showModal()`, focus the close button, add the `md` `matchMedia` listener.
  - Exit effects: remove the listener, `close()`, pop the top layer, unmount contents, emit `update:menuOpen(false)`, and return focus to the toggle. For reason `external`, return focus only if focus was inside the panel.
  - The `cancel` event is `preventDefault`ed and sends `CLOSE{escape}`. A delegated click on an enabled `a[href]` sends `CLOSE{link}`.
  - `defaultMenuOpen` opens after mount, once (`data-model.md` `FrameProps.defaultMenuOpen`).
  - Disposing the scope runs the exit effects.
- [ ] T014 [US1] Rewrite `PKG/src/components/Navbar/index.ts` to export `AtlasNavbar` and the types `NavbarProps`, `NavbarEmits` and `NavbarSlots`, each with JSDoc. Import `navbar.css` and `messages.ts` the way the family contract requires. Confirm that `PKG/src/components/index.ts` still re-exports `./Navbar`.
- [ ] T015 [US1] Remove the old Navbar API:
  - Delete the old Navbar prop types from `PKG/src/types/navbar.ts`, and its re-export from `PKG/src/types/index.ts`.
  - Delete any file in `PKG/src/components/Navbar/` that is not in the plan's tree.
  - Delete `PKG/src/tests/components/Navbar/`.
  - Remove the old `.atlas-navbar` rules from `PKG/src/styles/atlas-vue.css`, if there are any.
- [ ] T016 [P] [US1] Update `apps/storybook-vue/src/stories/Navbar.stories.ts` to the new API: `items`/`groups`, the `brand`/`actions`/`footer` slots and `v-model:menuOpen`. Add stories for open and closed at narrow width, grouped content with badges, and the `navigation` slot override.
- [ ] T017 [P] [US1] Rewrite `docs/components/Navbar.md`. Describe the shared contract (props, emits, slots, locale keys from contracts/app-frame-api.md), add the "no fixed ids in slot content" warning (R-153-6) and list the breaking changes (`mobileOpen`, `defaultMobileOpen`). Add the `navbar.closeLabel`/`navbar.navLabel` keys to `docs/i18n.md`.

**Checkpoint**: `AtlasNavbar` is complete and passes the shared contract on its own. This is the MVP.

---

## Phase 4: User Story 2: AtlasSidebar on the shared contract (Priority: P2)

**Goal**: Rewrite `AtlasSidebar` in place on the same contract. Its wide layout is a vertical `aside`: brand at the top, then `navigation`, with actions and footer at the bottom (R-153-9). Retire `SidebarItem`/`SidebarGroup`, `v-model:open` and the `sidebar.label` key.

**Independent Test**: With only the Sidebar registered (or alongside the Navbar), the shared contract and browser suites pass, plus the Sidebar component tests, in the hosted `quality` job.

### Tests for User Story 2 ⚠️

- [ ] T018 [US2] Add `sidebarFrame` (`family: "sidebar"`, `wideRoot: "aside"`) to `frames` in `PKG/src/tests/contracts/appFrame.test.ts`.
- [ ] T019 [P] [US2] Write `PKG/src/components/Sidebar/tests/Sidebar.test.ts`. It checks:
  - the wide order inside `aside.atlas-sidebar` is brand at the top · `nav` · actions and footer at the bottom.
  - the `sidebar.*` defaults (`data-model.md` `AtlasMessages.sidebar.menuLabel`, `AtlasMessages.sidebar.closeLabel`, `AtlasMessages.sidebar.navLabel`).
  - the default slot no longer replaces groups, and there are no `open`/`defaultOpen` props.
  - link activation closes the menu (AC-153-3).
- [ ] T020 [P] [US2] Write `PKG/src/components/Sidebar/tests/Sidebar.browser.test.ts`. It calls `runAppFrameBrowserContract(sidebarFrame)` and also asserts that at 1280 px the sidebar is a vertical `aside` (AC-153-1).

### Implementation for User Story 2

- [ ] T021 [P] [US2] Create `PKG/src/components/Sidebar/messages.ts` declaring `sidebar.menuLabel`, `sidebar.closeLabel` and `sidebar.navLabel` on `AtlasMessages`, with defaults from `data-model.md` `AtlasMessages.sidebar.menuLabel`, `AtlasMessages.sidebar.closeLabel` and `AtlasMessages.sidebar.navLabel`.
- [ ] T022 [P] [US2] Create `PKG/src/components/Sidebar/sidebar.css` inside `@layer components`, with `.atlas-sidebar*` classes for the vertical wide layout, the toggle and the panel. Use the same `md` media query as T011, `data-state` selectors and `--atlas-*` tokens.
- [ ] T023 [US2] Rewrite `PKG/src/components/Sidebar/Sidebar.vue`, wide surface and shared props. Use the same prop set as T012 (`data-model.md` `FrameProps.items`, `FrameProps.groups`, `FrameProps.menuOpen`, `FrameProps.defaultMenuOpen`, `FrameProps.menuLabel`, `FrameProps.closeLabel`, `FrameProps.navLabel`, `FrameProps.headingLevel`), declared locally as `SidebarProps`. Use the same content resolution and id derivation (`data-model.md` `Surface.*`). Render the wide `aside.atlas-sidebar` with brand at the top · `nav[aria-label=navLabel]` · actions and footer at the bottom.
- [ ] T024 [US2] Add the narrow menu to `PKG/src/components/Sidebar/Sidebar.vue`, exactly as in T013 and contracts/narrow-menu.md (`data-model.md` `NarrowMenu.state`, `NarrowMenu.event`, `NarrowMenu.reason`, `FrameProps.defaultMenuOpen`). Do not import from `Navbar/`; repeating the code is intended (R2).
- [ ] T025 [US2] Rewrite `PKG/src/components/Sidebar/index.ts` to export `AtlasSidebar`, `SidebarProps`, `SidebarEmits` and `SidebarSlots` with JSDoc, plus the family-contract CSS and messages imports. Delete `PKG/src/components/Sidebar/SidebarContent*.vue` and any other file that is not in the plan's tree.
- [ ] T026 [US2] Remove the old Sidebar API:
  - Delete `SidebarItem`, `SidebarGroup` and the old `SidebarProps` from `PKG/src/types/sidebar.ts`, and their re-exports from `PKG/src/types/index.ts`.
  - Retire the `sidebar.label` key from `PKG/src/locale/types.ts` (`atlasMessageKeys`) and from the default English messages.
  - Delete `PKG/src/tests/components/Sidebar/`.
  - Remove the old `.atlas-sidebar` rules from `PKG/src/styles/atlas-vue.css`.
- [ ] T027 [P] [US2] Update `apps/storybook-vue/src/stories/Sidebar.stories.ts` to the new API. Replace any `sidebar.label` use in `apps/storybook-vue/src/stories/I18n.stories.ts` with `sidebar.navLabel`.
- [ ] T028 [P] [US2] Rewrite `docs/components/Sidebar.md`: the shared contract, the vertical layout, the R-153-6 id warning, and the breaking changes (`open`, `defaultOpen`, `SidebarItem`, `SidebarGroup`, `label`, default-slot override). In `docs/i18n.md`, add `sidebar.navLabel` and remove `sidebar.label`.

**Checkpoint**: Navbar and Sidebar both pass the shared contract on their own.

---

## Phase 5: User Story 3: AtlasHeader with product menu (Priority: P3)

**Goal**: Replace `src/components/Headers/` with `src/components/Header/`, which exports only `AtlasHeader`. Put it on the shared contract, and add the product menu: on wide screens a disclosure with `v-model:productsOpen`; on narrow screens the products appear as groups inside the same modal panel (R-153-8). Remove `AtlasHeaderItem(s)`, the brand props and the retired keys.

**Independent Test**: With the Header registered, the shared contract and browser suites pass, plus the Header component tests for V7, in the hosted `quality` job.

### Tests for User Story 3 ⚠️

- [ ] T029 [US3] Add `headerFrame` (`family: "header"`, `wideRoot: "header"`) to `frames` in `PKG/src/tests/contracts/appFrame.test.ts`.
- [ ] T030 [P] [US3] Write `PKG/src/components/Header/tests/Header.test.ts` (V7). It checks:
  - the product button's `aria-expanded`/`aria-controls`/`data-state` match the state, and the products panel is `hidden` when closed (`data-model.md` `ProductsDisclosure.open`).
  - controlled and uncontrolled `v-model:productsOpen`, and `defaultProductsOpen` read once (`data-model.md` `HeaderProps.productsOpen`, `HeaderProps.defaultProductsOpen`).
  - no product button when `products` is empty (`data-model.md` `HeaderProps.products`).
  - product items render `icon` through `AtlasIcon` before the label, plus the `description` (`data-model.md` `NavigationItem.icon`, `NavigationItem.description`).
  - in the open narrow panel, the products render after the navigation as groups with `-panel-p<n>` heading ids (`data-model.md` `Surface.*`).
  - the label and locale defaults (`data-model.md` `HeaderProps.productLabel`, `AtlasMessages.header.productLabel`).
  - the accessibility helper passes with the products open and closed (AC-153-5).
  - a product link closes the narrow menu (AC-153-3).
- [ ] T031 [P] [US3] Write `PKG/src/components/Header/tests/Header.browser.test.ts`. It calls `runAppFrameBrowserContract(headerFrame)`. It also asserts that at 1280 px the product button is visible, and that at 360 px the products are reachable only inside the `dialog` (AC-153-1, AC-153-2).

### Implementation for User Story 3

- [ ] T032 [P] [US3] Create `PKG/src/components/Header/messages.ts` declaring `header.menuLabel`, `header.closeLabel`, `header.navLabel` and `header.productLabel` on `AtlasMessages`, with defaults from `data-model.md` `AtlasMessages.header.menuLabel`, `AtlasMessages.header.closeLabel`, `AtlasMessages.header.navLabel` and `AtlasMessages.header.productLabel`.
- [ ] T033 [P] [US3] Create `PKG/src/components/Header/header.css` inside `@layer components`, with `.atlas-header*` classes for the wide bar, the product button and panel, product items (icon, label, description), the toggle and the narrow panel. Use the same `md` media query, `data-state` selectors and `--atlas-*` tokens.
- [ ] T034 [US3] Create `PKG/src/components/Header/Header.vue`, wide surface and shared props. Use the same prop set as T012, declared locally as `HeaderProps` (`data-model.md` `FrameProps.items`, `FrameProps.groups`, `FrameProps.menuOpen`, `FrameProps.defaultMenuOpen`, `FrameProps.menuLabel`, `FrameProps.closeLabel`, `FrameProps.navLabel`, `FrameProps.headingLevel`). Use the same content resolution and ids (`data-model.md` `Surface.*`). Render the wide `header.atlas-header` with brand · `nav` · actions · footer.
- [ ] T035 [US3] Add the product menu to `PKG/src/components/Header/Header.vue` (research R6):
  - Add the props `products`, `productLabel`, `productsOpen` and `defaultProductsOpen` (`data-model.md` `HeaderProps.products`, `HeaderProps.productLabel`, `HeaderProps.productsOpen`, `HeaderProps.defaultProductsOpen`) and keep them in sync with `useControllable` (`data-model.md` `ProductsDisclosure.open`).
  - Render a disclosure `button` between `nav` and actions, with the products panel `id` `<base>-products`.
  - Render product groups with headings at `headingLevel`, and items with `AtlasIcon` (`icon`), `label` and `description` (`data-model.md` `NavigationItem.icon`, `NavigationItem.description`).
  - Only the button toggles the disclosure; add no outside-click or Escape dismissal.
- [ ] T036 [US3] Add the narrow menu to `PKG/src/components/Header/Header.vue`, as in T013 and contracts/narrow-menu.md (`data-model.md` `NarrowMenu.state`, `NarrowMenu.event`, `NarrowMenu.reason`, `FrameProps.defaultMenuOpen`). Inside the panel, render `products` as groups after the navigation, whatever the value of `productsOpen` is. The delegated link-close handler also covers the products region.
- [ ] T037 [US3] Create `PKG/src/components/Header/index.ts` exporting `AtlasHeader`, `HeaderProps`, `HeaderEmits` and `HeaderSlots` with JSDoc, plus the CSS and messages imports. In `PKG/src/components/index.ts`, change `export * from "./Headers"` to `export * from "./Header"`. Delete the whole `PKG/src/components/Headers/` folder, including `AtlasHeaderItem` and `AtlasHeaderItems`.
- [ ] T038 [US3] Remove the old Header API:
  - Delete `HeaderItemProps`, `HeaderItemsProps`, `HeaderProductItem`, `HeaderActionItem` and the old `HeaderProps` from `PKG/src/types/header.ts`, and their re-exports from `PKG/src/types/index.ts`.
  - Retire `header.dialogLabel` and `header.mobileNavLabel` from `PKG/src/locale/types.ts` (`atlasMessageKeys`) and from the default English messages.
  - Delete `PKG/src/tests/components/Headers/`.
  - Remove the old `.atlas-header` rules from `PKG/src/styles/atlas-vue.css`.
- [ ] T039 [P] [US3] Update `apps/storybook-vue/src/stories/Header.stories.ts` to the new API: `items`, `products`, `productLabel`, the `brand`/`actions` slots, `v-model:menuOpen` and `v-model:productsOpen`. Replace the retired `header.*` keys in `apps/storybook-vue/src/stories/I18n.stories.ts`.
- [ ] T040 [P] [US3] Rename `docs/components/Headers.md` to `docs/components/Header.md` and rewrite it: the shared contract, the product menu, the R-153-6 id warning, and the breaking changes (`AtlasHeaderItem(s)`, `brandName`/`logoHref`/`logoSrc`, `navigation`/`productItems`/`productActions`/`loginItem`, `defaultOpen`/`defaultMobileOpen`/`defaultMobileProductOpen`). In `docs/i18n.md`, add `header.productLabel` and remove `header.dialogLabel`/`header.mobileNavLabel`. Fix any links to `Headers.md`.

**Checkpoint**: All three frames pass the same shared contract suite (AC-153-6).

---

## Phase 6: Polish & Cross-Cutting Concerns

- [ ] T041 [P] Add type-level checks in `PKG/src/tests/contracts/appFrameTypes.test.ts`: `// @ts-expect-error` for `brandName`, `logoSrc`, `mobileOpen`, `open` and `navigation` props on each frame, and for importing `AtlasHeaderItem`/`SidebarGroup` from the root entry (V8). Confirm that `PKG/tsconfig*.json` includes this file in `npm run typecheck`.
- [ ] T042 [P] Update the root `README.md` wherever it describes the old Navbar/Header/Sidebar APIs or the `Headers` folder.
- [ ] T043 Read through `PKG/src/components/{Navbar,Header,Sidebar}/` for: imports across frame families (`domain-imports`), literal user-facing text, missing JSDoc, `any`, colours not taken from `--atlas-*` tokens, and generated ids not derived from the single `useAtlasId` base. Fix any finding in the file where it occurs.
- [ ] T044 Draft the PR body in `.specify/features/153-atlas-vue-app-navigation/pr-notes.md`. Include: the full breaking-change list from contracts/app-frame-api.md "Removed"; the new and retired locale keys; the T001 gate evidence; a note that the repository policy line "CI is currently disabled; these local checks are the gate" is stale (reported to the owner, not edited); and placeholders for the head SHA and the hosted `quality` job link.
- [ ] T045 Run quickstart.md V1–V10 through the PR's `quality` job on GitHub-hosted Actions, with Git and PR handling done by the coordinator. On the final head, confirm that every scenario passes, including the bundle-size tests `PKG/src/tests/builder/bundleSize.test.ts` and `PKG/src/tests/flags/bundleSize.test.ts` (V9). If a size cap is exceeded, report the exact bytes to the owner and never raise the cap. Record the head SHA, the job link and any failures in `pr-notes.md`. If hosted Actions is unavailable, queue or escalate; do not fall back. Do not merge without explicit owner authorization and all gates passing.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 runs first and is a hard gate. If it fails, everything stops. T002 and T003 depend on T001.
- **Foundational (Phase 2)**: Depends on Phase 1. T005 depends on T004. T006 depends on T003 and T004. It blocks every story.
- **US1, US2, US3 (Phases 3–5)**: Each depends only on Phase 2. They touch different family folders, so they can run in parallel. Their shared-file edits must be made one at a time (see below).
- **Polish (Phase 6)**: Depends on every story being delivered. T045 runs last.

### User Story Dependencies

- **US1 (P1)**: Only Phase 2. It creates `appFrame.test.ts`.
- **US2 (P2)**: Only Phase 2, for the code. T018 edits `appFrame.test.ts`, so it runs after T007. If US2 starts before US1, T018 creates the file instead.
- **US3 (P3)**: Only Phase 2, for the code. T029 is under the same rule as T018.

### Shared files (edit one at a time across stories)

- `PKG/src/tests/contracts/appFrame.test.ts`: T007 → T018 → T029
- `PKG/src/types/index.ts`, `PKG/src/styles/atlas-vue.css`: T015, T026, T038
- `PKG/src/locale/types.ts`: T026, T038
- `docs/i18n.md`: T017, T028, T040
- `apps/storybook-vue/src/stories/I18n.stories.ts`: T027, T039

### Within Each Story

Tests (contract registration, component, browser) → `messages.ts` and `<family>.css` → SFC wide surface → SFC narrow menu (→ Header products) → `index.ts` → removal of the old API → stories and docs.

### Parallel Opportunities

- Phase 2: T004 and T006 can start together (T006 needs only T004's descriptor type, so write that first).
- In each story: the component test and the browser test ([P]), then `messages.ts` and `<family>.css` ([P]), then stories and docs ([P]).
- Across stories: once Phase 2 is done, US1, US2 and US3 can go to three workers. Each owns its own `src/components/<Family>/` folder.
- Polish: T041 and T042.

---

## Parallel Example: User Story 1

```text
# Tests first, together:
Task: "T008 Navbar component tests in packages/libs/atlas-vue/src/components/Navbar/tests/Navbar.test.ts"
Task: "T009 Navbar browser tests in packages/libs/atlas-vue/src/components/Navbar/tests/Navbar.browser.test.ts"

# Then the family's non-SFC files, together:
Task: "T010 navbar.* locale keys in packages/libs/atlas-vue/src/components/Navbar/messages.ts"
Task: "T011 Navbar styles in packages/libs/atlas-vue/src/components/Navbar/navbar.css"
```

## Parallel Example: User Story 2

```text
Task: "T019 Sidebar component tests in packages/libs/atlas-vue/src/components/Sidebar/tests/Sidebar.test.ts"
Task: "T020 Sidebar browser tests in packages/libs/atlas-vue/src/components/Sidebar/tests/Sidebar.browser.test.ts"
Task: "T021 sidebar.* locale keys in packages/libs/atlas-vue/src/components/Sidebar/messages.ts"
Task: "T022 Sidebar styles in packages/libs/atlas-vue/src/components/Sidebar/sidebar.css"
```

## Parallel Example: User Story 3

```text
Task: "T030 Header component tests (V7) in packages/libs/atlas-vue/src/components/Header/tests/Header.test.ts"
Task: "T031 Header browser tests in packages/libs/atlas-vue/src/components/Header/tests/Header.browser.test.ts"
Task: "T032 header.* locale keys in packages/libs/atlas-vue/src/components/Header/messages.ts"
Task: "T033 Header styles in packages/libs/atlas-vue/src/components/Header/header.css"
```

---

## Implementation Strategy

### MVP First (User Story 1 only)

1. T001 gate. If any R0 row is Not met, **stop and report**.
2. Phase 1 and Phase 2.
3. Phase 3 (US1, `AtlasNavbar`).
4. **Stop and validate**: the hosted `quality` job is green, with V1–V6 for the Navbar only.

### Incremental Delivery

1. Gate, setup and the shared suites.
2. US1 Navbar → hosted CI green (MVP).
3. US2 Sidebar → hosted CI green. The contract suite now covers two frames.
4. US3 Header → hosted CI green. The contract suite covers all three (AC-153-6 fully met).
5. Polish → V1–V10 on the final head → PR body complete. Merge only with explicit owner authorization and all gates passing.

### Parallel Team Strategy

After Phase 2, three workers each take one family folder (US1, US2, US3). One worker owns the shared-file edits listed above, so they happen one at a time.

---

## Notes

- [P] tasks touch different files and have no dependencies on incomplete tasks.
- The narrow-menu code is repeated in each SFC on purpose (R2). The shared contract suite keeps the copies in line.
- Each story removes its own old API in the same change, so the hosted CI stays green after every story.
