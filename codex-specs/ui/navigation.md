# Navigation and status indicators

[UI library](README.md) / Navigation and status indicators

A person switching tenants should be able to move through the same choices on a narrow screen or with a keyboard. Keep focus, selection and the current page distinct.

[Tabs](#tabs) · [Indicator](#indicator) · [Navigation lists and dropdown](#navigation-lists-and-dropdown) · [Navbar, Header and Sidebar](#navbar-header-and-sidebar)

## Tabs

Tab focus must follow orientation and direction while selection follows the configured activation mode.

- `AtlasTabsRoot` must take `defaultValue`, `orientation` (`horizontal` default), `activationMode` (`automatic` default, or `manual`), `dir` (from the document when absent), `baseId` and `unmountOnHide` (false), and support `v-model`. Its slot must receive `value`.
- `AtlasTabsList` must have `role="tablist"` and `aria-orientation`, and take `loop` (true).
- `AtlasTabsTrigger` must require `value`, take `disabled`, render a `button` with `role="tab"`, `aria-selected`, `aria-controls` and `data-state="active"` or `"inactive"`. Only the selected tab must be in the tab order.
- Arrow keys along the orientation (reversed for horizontal right-to-left), Home and End must move focus between enabled tabs, wrapping when `loop`. In `automatic` mode focus also selects. In `manual` mode Enter or Space selects.
- `AtlasTabsContent` must require `value`, have `role="tabpanel"`, `aria-labelledby` its tab and `tabindex="0"`. Inactive panels must be `hidden`, or unmounted when `unmountOnHide` is true. `forceMount` must keep a panel mounted.
- Ids must be derived from `baseId` and the value, so server and client render the same ids.

**Acceptance checks**

- Arrow, Home and End move focus and skip disabled tabs, including right-to-left and vertical.
- Automatic mode selects on focus. Manual mode selects only on Enter or Space.
- Only the selected tab has `tabindex="0"`. Panels link to tabs by id.
- Server-rendered and hydrated ids match.
- Accessibility checks pass for horizontal, vertical and disabled-tab states.
- When a user arrows past a disabled tab in manual mode, focus moves to an enabled tab and the active panel stays unchanged until confirmation.

## Indicator

Indicators must apply content precedence consistently and respect reduced motion.

- `AtlasIndicatorRoot` (default `span`) must position its child indicator relative to the host content it wraps.
- `AtlasIndicator` (default `span`) must take `placement` (`top-start`, `top-end`, `bottom-start`, `bottom-end`, default `top-end`), `tone` (`neutral`, `primary`, `success`, `warning`, `danger`, default `danger`), `size` (`sm`, `md`, `lg`, default `md`), `overlap` (`rectangular`, `circular`, default `rectangular`), `count`, `max` (default 99), `showZero`, `processing` and `label`.
- Slot content must render as a pill and win over `count`. A `count` above `max` must show `<max>+`. A zero count must render nothing unless `showZero`. With neither, it must render a dot.
- Without `label`, the indicator must be `aria-hidden="true"`. With `label`, the visible content must be hidden from assistive technology and the label rendered as visually hidden text.
- `processing` must show a pulse that stops under `prefers-reduced-motion: reduce`.
- Logical placement must mirror in right-to-left layouts.

**Acceptance checks**

- Slot content wins. Otherwise counts above the limit show the maximum followed by +, zero hides unless requested, and absent content renders a dot.
- Without a label the indicator is `aria-hidden`. With one only the label is read.
- The pulse is off under reduced motion.
- Accessibility checks pass for each tone and placement.
- When a slot is supplied with a count above the maximum, the slot renders as a pill without a competing truncated count.

## Navigation lists and dropdown

Navigation menus must preserve list semantics and block disabled selections.

- `NavigationItem` must be `{ label: string; href?: string; active?: boolean; disabled?: boolean; key?: string; badge?: string | number; description?: string; icon?: string }`, exported as a type from the root entry. `NavigationGroup` must be `{ label?: string; items: NavigationItem[] }`, exported the same way.
- `AtlasNavigation` must render a `nav` named by its required `label` prop (as `aria-label`), containing an `AtlasNavigationItems` with the same `items`, `orientation` and default slot. Omitting `label` must fail type checking.
- `AtlasNavigationItems` must take `orientation` (`horizontal` default), `items` (default `[]`) and primitive props (default `ul`). It must wrap each item in `li` when it renders a `ul` or `ol`, and the default slot must replace the generated items.
- `AtlasNavigationItems` must not add a landmark, menu role or focus management. It is the building block for components that already render a landmark.
- `AtlasNavigationItem` must take the link props (`href`, `active`, `disabled`, `as`, `asChild`), render an anchor by default, have slots `icon`, default and `trailing`, and emit `select(MouseEvent)` on an enabled click. `active` must set `aria-current="page"`. A given `icon` must render through `AtlasIcon` before the label and a given `badge` after it.
- `AtlasDropdown` must take `text`, `items`, `defaultOpen` and `disabled`, support `v-model:open`, and render a trigger button with `aria-expanded` and `aria-controls` and a navigation list.
- The dropdown must close on Escape (returning focus to the trigger), an outside press, and activation of any link. Its `trigger` slot must replace `text`, and its default slot must replace the list and receive `close`.

**Acceptance checks**

- `AtlasNavigation` renders `nav[aria-label] > ul > li > a`, with `aria-current` on the active item. `AtlasNavigationItems` renders no `nav`.
- A disabled item emits no `select` and has no `href`.
- The dropdown opens, closes on Escape with focus back on the trigger, on outside press, and on link activation.
- Accessibility checks pass for both orientations and an open dropdown.
- When a user activates a disabled entry inside a dropdown, the menu emits no selection event for that entry.

## Navbar, Header and Sidebar

All navigation frames must share the same data precedence and narrow-screen interaction model.

- Use `items: NavigationItem[]` for a flat list, and `groups: NavigationGroup[]` for a grouped list. Each frame must accept both. `groups` wins when both are given.
- Every frame must expose `brand` (logo and product name), `navigation` (replaces the rendered items or groups), `actions` (buttons such as sign-in) and `footer`. A frame must not take brand data as props.
- On narrow screens every frame must support `v-model:menuOpen` with `defaultMenuOpen` (false, read once), and labels `menuLabel` and `closeLabel` whose defaults come from locale keys `<family>.menuLabel` and `<family>.closeLabel`.
- Below the `md` breakpoint, every frame must hide its navigation behind one toggle button (`aria-expanded`, `aria-controls`, labelled by `menuLabel`). The toggle must open a modal panel (native `dialog`) that holds `brand`, `navigation`, `actions` and `footer`, traps focus, closes on Escape, a close button (labelled by `closeLabel`) or link activation, and returns focus to the toggle. Its states must be a state machine.
- Every frame must render one labelled `nav` landmark per surface, label group names as headings at `headingLevel` (2–6, default 2), and render a `NavigationItem`'s `badge` after its label.
- Slot content may render twice (wide and narrow surfaces), so docs must warn against fixed ids in slots, and generated ids must differ per surface.
- `AtlasNavbar` must lay out wide screens as one horizontal bar in a `header` containing `brand`, `navigation`, `actions`.
- `AtlasHeader` must lay out wide screens like the navbar and add a **product menu** using `products: NavigationGroup[]` shown behind a disclosure button labelled by `productLabel`, with `v-model:productsOpen` and `defaultProductsOpen`. Product items may carry `description` and `icon`. On narrow screens the products must appear as groups inside the same modal panel.
- `AtlasSidebar` must lay out wide screens as a vertical `aside` with `brand` at the top, `navigation`, then `actions` and `footer` at the bottom.

|               | Navbar                                     | Header                            | Sidebar            |
| ------------- | ------------------------------------------ | --------------------------------- | ------------------ |
| Content props | `items` / `groups`                         | `items` / `groups`, `products`    | `items` / `groups` |
| Slots         | `brand`, `navigation`, `actions`, `footer` | same                              | same               |
| Narrow screen | toggle → modal panel                       | same                              | same               |
| Open model    | `v-model:menuOpen`                         | same, plus `v-model:productsOpen` | same               |
| Wide layout   | horizontal bar                             | horizontal bar + product menu     | vertical aside     |

**Acceptance checks**

- At 360 px each frame shows its toggle. At 1280 px it shows the full layout.
- Every frame's narrow panel traps focus, closes on Escape and returns focus to the toggle.
- Activating a link in a narrow menu closes it.
- Locale overrides change the menu labels.
- Accessibility checks pass at mobile and desktop widths, open and closed.
- One shared test suite runs the contract (props, slots, `menuOpen`, narrow panel) against all three frames.
- When a frame receives both grouped and flat navigation, only the grouped data determines the visible entries.
