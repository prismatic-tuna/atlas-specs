# Research: atlas-vue app navigation (Navbar, Header, Sidebar)

**Feature**: `153-atlas-vue-app-navigation` | **Date**: 2026-12-11 | **Plan**: [plan.md](plan.md)

Technical context comes from the spec's **Stack** field and **Design** section.
The findings below come from reading the current repository (read-only: no
git, builds, tests or network). Each item follows the Decision / Rationale /
Alternatives format.

---

## R0. Current state of the code (evidence for the gates)

This was checked against `packages/libs/atlas-vue/` as it is today:

| Spec assumption (Assumes field)                                                                    | What the repository has today                                                                                                                                                                                                                               | Status                                                           |
| -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Family rules: `<family>.css` in `@layer components`, `messages.ts`, `variants.ts`, family `tests/` | No family has a `.css`, `messages.ts` or `variants.ts`. Styles live in `src/styles/atlas-vue.css`. Tests live in `src/tests/**`, and `vitest.config.ts` only includes `src/tests/**/*.test.ts`.                                                             | **Not met** (family contract not landed)                         |
| Locale keys declared on `AtlasMessages`                                                            | No `AtlasMessages` type. Keys are listed in a const array `atlasMessageKeys` in `src/locale/types.ts`.                                                                                                                                                      | **Not met**                                                      |
| `domain-imports` lint                                                                              | Only `eslint-rules/domain-imports.test.js` exists. The rule itself is missing.                                                                                                                                                                              | **Not met**                                                      |
| `NavigationItem` and `NavigationGroup` exported by the Navigation family                           | `NavigationItem` is `{ name, href, active?, disabled? }` in `src/types/navigation.ts`, exported from `@atlas-vue/types`. There is no `NavigationGroup`, no `label`, `badge`, `description`, `icon` or `key`. `Navigation/index.ts` exports components only. | **Not met** (navigation-lists contract not landed)               |
| `AtlasIcon` exported by the Icon family                                                            | Exported from `src/components/Icons/` (plural folder).                                                                                                                                                                                                      | Met (folder name may change when the static-families work lands) |
| `AtlasPrimitive`, `useControllable`, `useMachine`, `useTopLayer`                                   | All present behind `@atlas-vue/primitive` and `@atlas-vue/composables`.                                                                                                                                                                                     | Met                                                              |

The three frames **already exist** with different APIs. This is the drift the
spec's D-153-1 rejects:

| Today                                                          | Folder     | Content props                                               | Brand                                    | Open model                                                         | Locale keys                                                                                               |
| -------------------------------------------------------------- | ---------- | ----------------------------------------------------------- | ---------------------------------------- | ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| `AtlasNavbar`                                                  | `Navbar/`  | `items`                                                     | slot                                     | `v-model:mobileOpen`, `defaultMobileOpen`; disclosure, not a modal | `navbar.menuLabel`                                                                                        |
| `AtlasHeader` (+ public `AtlasHeaderItem`, `AtlasHeaderItems`) | `Headers/` | `navigation`, `productItems`, `productActions`, `loginItem` | props `brandName`, `logoHref`, `logoSrc` | `defaultOpen`, `defaultMobileOpen`, `defaultMobileProductOpen`     | `header.navLabel`, `header.menuLabel`, `header.dialogLabel`, `header.closeLabel`, `header.mobileNavLabel` |
| `AtlasSidebar`                                                 | `Sidebar/` | `groups` (`SidebarGroup`/`SidebarItem`)                     | slot (default slot replaces groups)      | `v-model:open`, `defaultOpen`                                      | `sidebar.label`, `sidebar.menuLabel`, `sidebar.closeLabel`                                                |

Consumers outside the package that will need updating in the same change:
`apps/storybook-vue/src/stories/{Navbar,Header,Sidebar,I18n}.stories.ts`,
`docs/components/{Navbar,Headers,Sidebar}.md`, `docs/i18n.md`, and the root
`README.md` (mentions the current APIs).

---

## R1. Prerequisite ordering (gate)

- **Decision**: Start implementation only after the component family contract
  work (layout rules, `AtlasMessages`, `domain-imports` rule, family `tests/`
  discovery, accessibility check helper) and the navigation-lists work
  (`NavigationItem` with `label`/`badge`/`description`/`icon`/`key`,
  `NavigationGroup`, exported from the Navigation family and the root entry)
  have merged. The spec index (`specs/README.md`) lists both as upstream of 153. The first implementation task re-runs the R0 table against the task
  branch's pinned commit, and stops if any row is still **Not met**.
- **Rationale**: G-3 (fail closed) and G-6 (one owner per contract).
  `NavigationItem`/`NavigationGroup`, the locale-key mechanism and the family
  layout each have another owner. If 153 built stand-ins, there would be two
  owners for one contract, and the real versions would have to be reconciled
  later.
- **Alternatives considered**: (a) Define `NavigationGroup` and rename
  `name`→`label` inside this feature. Rejected: that takes over another
  owner's contract and breaks the Dropdown and Navigation families, which are
  outside this concern (G-8). (b) Ship with the current `src/tests` and global
  CSS layout, then migrate later. Rejected: it contradicts the approved Design
  section and doubles the work.

## R2. Where each frame's code lives (one SFC per family)

- **Decision**: Follow the spec's Design file tree exactly. Each family has
  one SFC (`Navbar.vue`, `Header.vue`, `Sidebar.vue`), `index.ts`,
  `<family>.css`, `messages.ts` and `tests/`. Each SFC composes the shared
  composables (`useControllable`, `useMachine`, `useTopLayer`, `useAtlasId`)
  and the public `AtlasNavigationItems`/`AtlasIcon` parts. No cross-family
  internal module.
- **Rationale**: The spec fixes the file list. Package rules forbid reaching
  into another family's internals. Drift between the three copies is the
  risk the spec already names, and the shared contract suite (AC-153-6)
  covers it.
- **Alternatives considered**: (a) A shared internal `AppFrame` helper used by
  all three. Rejected: it is not in the Design, and either it crosses family
  boundaries or it adds a new public part. (b) A new composable in
  `@atlas-vue/composables`. Rejected: that widens a contract this spec does
  not own (G-6).

## R3. Folder migration: `Headers/` → `Header/`, removed exports

- **Decision**: Replace `src/components/Headers/` with
  `src/components/Header/`, which exports only `AtlasHeader` and its props
  type. Remove the public `AtlasHeaderItem` and `AtlasHeaderItems`, and the
  types `HeaderItemProps`, `HeaderItemsProps`, `HeaderProductItem`,
  `HeaderActionItem`, `SidebarItem`, `SidebarGroup`, and the old
  `NavbarProps`/`HeaderProps`/`SidebarProps` shapes from `src/types/`. The
  `Navbar/` and `Sidebar/` folders are rewritten in place. Update
  `src/components/index.ts`, stories and docs in the same change. Call out
  the breaking changes in the PR body.
- **Rationale**: The spec's Delivers field lists exactly
  `Navbar/`, `Header/` and `Sidebar/` with one public component each.
  D-153-1 explicitly rejects keeping each family's own names. Product items
  become `NavigationGroup`s (R-153-8), so the product item/action types are
  no longer needed.
- **Alternatives considered**: Keeping `AtlasHeaderItem(s)` as deprecated
  aliases. Rejected: it leaves a second API for the same thing, which is what
  D-153-1 removes. The npm-package versioning rules decide the version bump.
  This plan does not pick a version.

## R4. Wide versus narrow switching

- **Decision**: Render both surfaces. Switch them with CSS only, at the `md`
  breakpoint in each `<family>.css`, using
  `@media (width >= theme(--breakpoint-md, 48rem))`. Below `md` the wide
  surface is `display: none` and the toggle shows. At `md` and above the
  toggle is hidden. No `matchMedia` runs while the menu is closed. While the
  menu is open, one `matchMedia` listener (client only, added on entering
  `open` and removed on exit) sends `CLOSE` with reason `breakpoint` if the
  viewport widens past `md`.
- **Rationale**: Server rendering works and nothing jumps on hydration.
  `display: none` takes the hidden surface out of the accessibility tree, so
  only one `nav` per visible surface is exposed (R-153-5). This is also why
  slot content may render twice (R-153-6). The listener stops an open modal
  from covering a wide layout after a resize.
- **Alternatives considered**: Choosing one surface in JavaScript with
  `matchMedia`. Rejected: it breaks server rendering, causes a layout jump,
  and adds bytes against the fixed size caps.

## R5. Narrow menu: native `dialog`, state machine, focus

- **Decision**: Use a two-state machine (`closed` ⇄ `open`) built with
  `createMachine`/`useMachine`, kept in sync with `v-model:menuOpen` through
  `useControllable`. On entering `open`: register with `useTopLayer`, call
  `dialog.showModal()` (the native modal makes the page inert, which traps
  focus), and move focus to the close button. On exiting `open`:
  `dialog.close()`, pop the top layer, and return focus to the toggle. Escape
  arrives as the native `cancel` event. It is `preventDefault`ed and sent as
  `CLOSE` (reason `escape`), so the machine stays the single source of truth.
  Link activation inside the panel is caught by a delegated `click` on the
  panel's navigation region (`a[href]`, not `[aria-disabled="true"]`) and
  sends `CLOSE` (reason `link`). Panel contents are mounted only while the
  state is `open`. The `dialog` element itself is always rendered, so that
  `aria-controls` always points at an element. Full details are in
  [contracts/narrow-menu.md](contracts/narrow-menu.md).
- **Rationale**: R-153-4 requires a native `dialog`, a focus trap, Escape and
  close-button and link closing, focus return, and a state machine. Mounting
  panel contents lazily halves the duplicated slot content most of the time
  (R-153-6 risk).
- **Alternatives considered**: (a) Reusing the Dialog family's public parts.
  Rejected: Dialog is not in the spec's Assumes or upstream list, and its
  drawer styling and API would leak into the frame contract. (b) A
  hand-written focus trap. Rejected: native `showModal` already makes the
  rest of the page inert.

## R6. Header product menu

- **Decision**: On wide screens, a disclosure button (`aria-expanded`,
  `aria-controls`, labelled by `productLabel`) shows or hides a panel of
  product groups, kept in sync with `v-model:productsOpen` and
  `defaultProductsOpen` through `useControllable`. A simple controllable
  boolean is enough here. The spec requires a state machine only for the
  narrow menu. Only the button toggles it, matching the library's Disclosure
  pattern. The spec defines no dismissal rules for it, so none are added. On
  narrow screens, `products` render as extra groups (with headings at
  `headingLevel`) inside the same modal panel, after `navigation`.
  `productLabel` is a prop with locale fallback `header.productLabel`.
- **Rationale**: R-153-8. Adding outside-click or Escape dismissal would be
  behaviour the spec did not ask for.
- **Alternatives considered**: A popover or menu role. Rejected: these are
  links, so the WAI-ARIA disclosure-navigation pattern applies, not `menu`.

## R7. Ids per surface

- **Decision**: Each frame calls `useAtlasId` once for a base id and derives
  per-surface ids from it (`…-wide-nav`, `…-panel`, `…-panel-nav`,
  `…-products`, group heading ids `…-<surface>-g<n>`). No id is generated
  inside slot content. Docs warn against fixed ids in slots (R-153-6).
- **Rationale**: R-153-6 requires ids to differ per surface. Deriving them
  from one base keeps server rendering and hydration stable.
- **Alternatives considered**: Calling `useAtlasId` once per surface. That
  would work too, but it costs more calls and gives no benefit.

## R8. Locale keys

- **Decision**: Each family's `messages.ts` declares its keys on
  `AtlasMessages` through the family contract's module augmentation:
  `navbar.menuLabel`, `navbar.closeLabel`, `navbar.navLabel`;
  `header.menuLabel`, `header.closeLabel`, `header.navLabel`,
  `header.productLabel`; `sidebar.menuLabel`, `sidebar.closeLabel`,
  `sidebar.navLabel`. `*.navLabel` names the `nav` landmarks (R-153-5) and the
  `dialog`. Remove the retired keys `header.dialogLabel`,
  `header.mobileNavLabel` and `sidebar.label`. The `nav` label could not
  otherwise be overridden, so a key is required by R-116-7 (no literal text).
  Default English strings are listed in
  [contracts/app-frame-api.md](contracts/app-frame-api.md).
- **Rationale**: R-153-3 names `<family>.menuLabel`/`<family>.closeLabel`.
  The landmark name is built-in text too, so the same rule covers it.
- **Alternatives considered**: A required `label` prop for the landmark, like
  `AtlasNavigation`. Rejected: that adds a prop outside the shared contract
  table. A locale default plus an optional `navLabel` prop keeps the contract
  the same across all three frames.

## R9. Testing approach and tooling

- **Decision**:
  - **Component tests** (AC-153-3, -4, -5, -6): Vitest 5 + jsdom 27 (Stack),
    with the family contract's accessibility-check helper, in each family's
    `tests/`.
  - **Shared contract suite** (AC-153-6): one suite file, run with
    `describe.each([AtlasNavbar, AtlasHeader, AtlasSidebar])`. It covers
    props (`items`/`groups` precedence), the four slots, `menuOpen`
    (controlled and uncontrolled), the panel, and labels. It lives in
    `src/tests/contracts/appFrame.test.ts`, because it belongs to no single
    family.
  - **Browser tests** (AC-153-1, -2): jsdom cannot evaluate media queries or
    real `showModal` inertness. Use Vitest browser mode with
    `@vitest/browser-playwright` on Chromium, as a separate `browser` Vitest
    project in `packages/libs/atlas-vue/`, with files `*.browser.test.ts`.
    Viewports are 360×800 and 1280×800.
  - If the family-contract work already provides a browser project or an
    accessibility helper, reuse it. Otherwise add the smallest config and
    pin exact versions matching `apps/storybook-vue` (G-7, lockfile
    committed).
- **Rationale**: The ACs name browser tests for layout and focus behaviour.
  `apps/storybook-vue` already uses `@vitest/browser-playwright` ^5.1.2 with
  Chromium. The hosted CI `quality` job already installs Playwright Chromium
  before `npm test`, so no runner change is needed.
- **Alternatives considered**: Proving AC-153-1/-2 only through Storybook
  stories. Rejected: the spec says these tests live in
  `packages/libs/atlas-vue/`, and Storybook comes later in the order.

## R10. Where checks run (governance conflict)

- **Decision**: Every build, test and check runs only on GitHub-hosted
  Actions (`.github/workflows/ci.yml` → `quality` job: lint, lint-rule tests,
  format, typecheck, build, package lint, Playwright Chromium, `npm test`).
  No local or agent-compute runs, no shared GKE, no `atlas-sandbox`. If
  hosted Actions is unavailable, queue or escalate.
- **Rationale**: Constitution G-1 and the root `AGENTS.md`.
  `packages/libs/atlas-vue/AGENTS.md` says "CI is currently disabled; these
  local checks are the gate". That conflicts with both and is out of date:
  the `quality` job runs on `pull_request` and `push`, and only the unrelated
  `data-contracts` job is paused. The higher-precedence rules win. The stale
  line should be reported to the package owner. This feature does not edit
  it.
- **Alternatives considered**: Following the package guide's local-run
  instruction. Rejected: the constitution forbids it.

## R11. Bundle-size caps

- **Decision**: No change to caps. The size tests (builder and flags) run in
  hosted CI. If a cap is exceeded, report the exact bytes to the owner and
  never raise a cap.
- **Rationale**: Package rule D59. The frames are not part of the measured
  builder or flags consumers, so no growth is expected. The check still has
  to run.
- **Alternatives considered**: None.

---

All Technical Context items are resolved. No `NEEDS CLARIFICATION` remains.
R1 is a **sequencing gate**, not an open question.
