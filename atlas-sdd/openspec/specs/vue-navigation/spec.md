# Vue Navigation Specification

## Purpose

Keep navigation, selection and status cues accessible across layouts.

## Contract

### Rules 149

**Tabs** · [Acceptance](#requirement-149-tabs)

**Scope** — `src/components/Tabs/`: `AtlasTabsRoot`, `AtlasTabsList`, `AtlasTabsTrigger`, `AtlasTabsContent`; each family exported from the root entry

**Prerequisites** — The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `createContext`, `useAtlasId`, `useControllable`, `useCollection` and `useRovingFocus` from `@atlas-vue/composables`

- **R-149-1** `AtlasTabsRoot` MUST take `defaultValue`, `orientation` (`horizontal` default), `activationMode` (`automatic` default, or `manual`), `dir` (from the document when absent), `baseId` and `unmountOnHide` (false), and support `v-model`. Its slot MUST receive `value`.
- **R-149-2** `AtlasTabsList` MUST have `role="tablist"` and `aria-orientation`, and take `loop` (true).
- **R-149-3** `AtlasTabsTrigger` MUST require `value`, take `disabled`, render a `button` with `role="tab"`, `aria-selected`, `aria-controls` and `data-state="active"` or `"inactive"`. Only the selected tab MUST be in the tab order.
- **R-149-4** Arrow keys along the orientation (reversed for horizontal right-to-left), Home and End MUST move focus between enabled tabs, wrapping when `loop`. In `automatic` mode focus also selects; in `manual` mode Enter or Space selects.
- **R-149-5** `AtlasTabsContent` MUST require `value`, have `role="tabpanel"`, `aria-labelledby` its tab and `tabindex="0"`. Inactive panels MUST be `hidden`, or unmounted when `unmountOnHide` is true; `forceMount` MUST keep a panel mounted.
- **R-149-6** Ids MUST be derived from `baseId` and the value, so server and client render the same ids.

### Rules 151

**Indicator** · [Acceptance](#requirement-151-indicator)

**Scope** — `src/components/Indicator/`: `AtlasIndicatorRoot`, `AtlasIndicator`; each family exported from the root entry

**Prerequisites** — The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`

- **R-151-1** `AtlasIndicatorRoot` (default `span`) MUST position its child indicator relative to the host content it wraps.
- **R-151-2** `AtlasIndicator` (default `span`) MUST take `placement` (`top-start`, `top-end`, `bottom-start`, `bottom-end`; default `top-end`), `tone` (`neutral`, `primary`, `success`, `warning`, `danger`; default `danger`), `size` (`sm`, `md`, `lg`; default `md`), `overlap` (`rectangular`, `circular`; default `rectangular`), `count`, `max` (default 99), `showZero`, `processing` and `label`.
- **R-151-3** Slot content MUST render as a pill and win over `count`. A `count` above `max` MUST show `<max>+`. A zero count MUST render nothing unless `showZero`. With neither, it MUST render a dot.
- **R-151-4** Without `label`, the indicator MUST be `aria-hidden="true"`. With `label`, the visible content MUST be hidden from assistive technology and the label rendered as visually hidden text.
- **R-151-5** `processing` MUST show a pulse that stops under `prefers-reduced-motion: reduce`.
- **R-151-6** Logical placement MUST mirror in right-to-left layouts.

### Rules 152

**Navigation lists and dropdown** · [Acceptance](#requirement-152-navigation-lists-and-dropdown)

**Scope** — `src/components/Navigation/`: `AtlasNavigation`, `AtlasNavigationItems`, `AtlasNavigationItem`, the `NavigationItem` and `NavigationGroup` types; `src/components/Dropdown/`: `AtlasDropdown`; each family exported from the root entry

**Prerequisites** — The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `useControllable` and `useDismiss` from `@atlas-vue/composables`; `AtlasLink` and its `LinkProps` exported by the Link family; `AtlasIcon` exported by the Icon family

- **R-152-1** `NavigationItem` MUST be `{ label: string; href?: string; active?: boolean; disabled?: boolean; key?: string; badge?: string | number; description?: string; icon?: string }`, exported as a type from the root entry. `NavigationGroup` MUST be `{ label?: string; items: NavigationItem[] }`, exported the same way.
- **R-152-2** `AtlasNavigation` MUST render a `nav` named by its required `label` prop (as `aria-label`), containing an `AtlasNavigationItems` with the same `items`, `orientation` and default slot. Omitting `label` MUST fail type checking.
- **R-152-3** `AtlasNavigationItems` MUST take `orientation` (`horizontal` default), `items` (default `[]`) and primitive props (default `ul`). It MUST wrap each item in `li` when it renders a `ul` or `ol`, and the default slot MUST replace the generated items.
- **R-152-4** `AtlasNavigationItems` MUST NOT add a landmark, menu role or focus management; it is the building block for components that already render a landmark.
- **R-152-5** `AtlasNavigationItem` MUST take the link props (`href`, `active`, `disabled`, `as`, `asChild`), render an anchor by default, have slots `icon`, default and `trailing`, and emit `select(MouseEvent)` on an enabled click. `active` MUST set `aria-current="page"`. A given `icon` MUST render through `AtlasIcon` before the label and a given `badge` after it.
- **R-152-6** `AtlasDropdown` MUST take `text`, `items`, `defaultOpen` and `disabled`, support `v-model:open`, and render a trigger button with `aria-expanded` and `aria-controls` and a navigation list.
- **R-152-7** The dropdown MUST close on Escape (returning focus to the trigger), an outside press, and activation of any link. Its `trigger` slot MUST replace `text`, and its default slot MUST replace the list and receive `close`.

### Rules 153

**App navigation: Navbar, Header, Sidebar** · [Acceptance](#requirement-153-application-navigation)

**Scope** — `src/components/Navbar/`: `AtlasNavbar`; `src/components/Header/`: `AtlasHeader`; `src/components/Sidebar/`: `AtlasSidebar`; each family exported from the root entry

**Prerequisites** — The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `useControllable`, `useMachine` and `useTopLayer` from `@atlas-vue/composables`; `AtlasNavigationItems` and the `NavigationItem` and `NavigationGroup` types exported by the Navigation family; `AtlasIcon` exported by the Icon family

- **R-153-1** Content MUST be data: `items: NavigationItem[]` for a flat list, and `groups: NavigationGroup[]` for a grouped list. Each frame MUST accept both; `groups` wins when both are given.
- **R-153-2** Every frame MUST have the same slots with the same meaning: `brand` (logo and product name), `navigation` (replaces the rendered items or groups), `actions` (buttons such as sign-in) and `footer`. A frame MUST NOT take brand data as props.
- **R-153-3** Every frame MUST have the same narrow-screen model: `v-model:menuOpen` with `defaultMenuOpen` (false, read once), and labels `menuLabel` and `closeLabel` whose defaults come from locale keys `<family>.menuLabel` and `<family>.closeLabel`.
- **R-153-4** Below the `md` breakpoint, every frame MUST hide its navigation behind one toggle button (`aria-expanded`, `aria-controls`, labelled by `menuLabel`). The toggle MUST open a modal panel (native `dialog`) that holds `brand`, `navigation`, `actions` and `footer`, traps focus, closes on Escape, a close button (labelled by `closeLabel`) or link activation, and returns focus to the toggle. Its states MUST be a state machine.
- **R-153-5** Every frame MUST render one labelled `nav` landmark per surface, label group names as headings at `headingLevel` (2–6, default 2), and render a `NavigationItem`'s `badge` after its label.
- **R-153-6** Slot content MAY render twice (wide and narrow surfaces), so docs MUST warn against fixed ids in slots, and generated ids MUST differ per surface.
- **R-153-7** `AtlasNavbar` MUST lay out wide screens as one horizontal bar in a `header`: `brand`, `navigation`, `actions`.
- **R-153-8** `AtlasHeader` MUST lay out wide screens like the navbar and add a **product menu**: `products: NavigationGroup[]` shown behind a disclosure button labelled by `productLabel`, with `v-model:productsOpen` and `defaultProductsOpen`. Product items MAY carry `description` and `icon`. On narrow screens the products MUST appear as groups inside the same modal panel.
- **R-153-9** `AtlasSidebar` MUST lay out wide screens as a vertical `aside` with `brand` at the top, `navigation`, then `actions` and `footer` at the bottom.

|               | Navbar                                     | Header                            | Sidebar            |
| ------------- | ------------------------------------------ | --------------------------------- | ------------------ |
| Content props | `items` / `groups`                         | `items` / `groups`, `products`    | `items` / `groups` |
| Slots         | `brand`, `navigation`, `actions`, `footer` | same                              | same               |
| Narrow screen | toggle → modal panel                       | same                              | same               |
| Open model    | `v-model:menuOpen`                         | same, plus `v-model:productsOpen` | same               |
| Wide layout   | horizontal bar                             | horizontal bar + product menu     | vertical aside     |

## Requirements

### Requirement: 149 Tabs

Tab focus MUST follow orientation and direction while selection follows the configured activation mode.

Apply [the Tabs rules](#rules-149).

#### Scenario: AC-149-1 — Navigation keys move tab focus

- **WHEN** navigation keys move tab focus
- **THEN** Arrow, Home and End move focus and skip disabled tabs, including right-to-left and vertical.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-149-2 — Focus changes across activation modes

- **WHEN** focus changes across activation modes
- **THEN** Automatic mode selects on focus; manual mode selects only on Enter or Space.

_Verification_ — component tests

#### Scenario: AC-149-3 — A tab becomes selected

- **WHEN** a tab becomes selected
- **THEN** Only the selected tab has `tabindex="0"`; panels link to tabs by id.

_Verification_ — component tests

#### Scenario: AC-149-4 — Server markup hydrates

- **WHEN** server markup hydrates
- **THEN** Server-rendered and hydrated ids match.

_Verification_ — server-render test

#### Scenario: AC-149-5 — Tab layouts undergo accessibility review

- **WHEN** tab layouts undergo accessibility review
- **THEN** Accessibility checks pass for horizontal, vertical and disabled-tab states.

_Verification_ — component tests with accessibility checks

#### Scenario: EX-149-1 — Manual navigation

- **WHEN** a user arrows past a disabled tab in manual mode
- **THEN** focus moves to an enabled tab and the active panel stays unchanged until confirmation.

### Requirement: 151 Indicator

Indicators MUST apply content precedence consistently and respect reduced motion.

Apply [the Indicator rules](#rules-151).

#### Scenario: AC-151-1 — A count or slot changes

- **WHEN** a count or slot changes
- **THEN** Slot content wins. Otherwise counts above the limit show the maximum followed by +, zero hides unless requested, and absent content renders a dot.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-151-2 — The indicator lacks a label

- **WHEN** the indicator lacks a label
- **THEN** Without a label the indicator is `aria-hidden`; with one only the label is read.

_Verification_ — component tests

#### Scenario: AC-151-3 — The user requests reduced motion

- **WHEN** the user requests reduced motion
- **THEN** The pulse is off under reduced motion.

_Verification_ — style test

#### Scenario: AC-151-4 — Indicators undergo accessibility review

- **WHEN** indicators undergo accessibility review
- **THEN** Accessibility checks pass for each tone and placement.

_Verification_ — component tests with accessibility checks

#### Scenario: EX-151-1 — Slot takes precedence

- **WHEN** a slot is supplied with a count above the maximum
- **THEN** the slot renders as a pill without a competing truncated count.

### Requirement: 152 Navigation lists and dropdown

Navigation menus MUST preserve list semantics and block disabled selections.

Apply [the Navigation lists and dropdown rules](#rules-152).

#### Scenario: AC-152-1 — A navigation list renders

- **WHEN** a navigation list renders
- **THEN** `AtlasNavigation` renders `nav[aria-label] > ul > li > a`, with `aria-current` on the active item; `AtlasNavigationItems` renders no `nav`.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-152-2 — A disabled item is activated

- **WHEN** a disabled item is activated
- **THEN** A disabled item emits no `select` and has no `href`.

_Verification_ — component tests

#### Scenario: AC-152-3 — A dropdown receives Escape

- **WHEN** a dropdown receives Escape
- **THEN** The dropdown opens, closes on Escape with focus back on the trigger, on outside press, and on link activation.

_Verification_ — component tests

#### Scenario: AC-152-4 — Navigation undergoes accessibility review

- **WHEN** navigation undergoes accessibility review
- **THEN** Accessibility checks pass for both orientations and an open dropdown.

_Verification_ — component tests with accessibility checks

#### Scenario: EX-152-1 — Disabled menu choice

- **WHEN** a user activates a disabled entry inside a dropdown
- **THEN** the menu emits no selection event for that entry.

### Requirement: 153 Application navigation

All navigation frames MUST share the same data precedence and narrow-screen interaction model.

Apply [the App navigation: Navbar, Header, Sidebar rules](#rules-153).

#### Scenario: AC-153-1 — The viewport narrows to 360 pixels

- **WHEN** the viewport narrows to 360 pixels
- **THEN** At 360 px each frame shows its toggle; at 1280 px it shows the full layout.

_Verification_ — browser tests in `packages/libs/atlas-vue/`

#### Scenario: AC-153-2 — A narrow panel opens

- **WHEN** a narrow panel opens
- **THEN** Every frame's narrow panel traps focus, closes on Escape and returns focus to the toggle.

_Verification_ — browser tests

#### Scenario: AC-153-3 — A user follows a narrow menu link

- **WHEN** a user follows a narrow menu link
- **THEN** Activating a link in a narrow menu closes it.

_Verification_ — component tests

#### Scenario: AC-153-4 — The application overrides its locale

- **WHEN** the application overrides its locale
- **THEN** Locale overrides change the menu labels.

_Verification_ — component tests

#### Scenario: AC-153-5 — Layouts undergo accessibility review

- **WHEN** layouts undergo accessibility review
- **THEN** Accessibility checks pass at mobile and desktop widths, open and closed.

_Verification_ — component tests with accessibility checks

#### Scenario: AC-153-6 — The same interaction runs across frames

- **WHEN** the same interaction runs across frames
- **THEN** One shared test suite runs the contract (props, slots, `menuOpen`, narrow panel) against all three frames.

_Verification_ — component tests

#### Scenario: EX-153-1 — Conflicting inputs

- **WHEN** a frame receives both grouped and flat navigation
- **THEN** only the grouped data determines the visible entries.
