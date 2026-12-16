# SPEC-153: atlas-vue app navigation: Navbar, Header, Sidebar

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Assumes  | The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `useControllable`, `useMachine` and `useTopLayer` from `@atlas-vue/composables`; `AtlasNavigationItems` and the `NavigationItem` and `NavigationGroup` types exported by the Navigation family; `AtlasIcon` exported by the Icon family |
| Delivers | `src/components/Navbar/`: `AtlasNavbar`; `src/components/Header/`: `AtlasHeader`; `src/components/Sidebar/`: `AtlasSidebar`; each family exported from the root entry                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

## Context

These three families are the frames around an app's pages:

- **Navbar**: a simple top bar with brand, links and actions.
- **Header**: a top bar that also has a **product menu** (links to the
  company's products, with descriptions and icons).
- **Sidebar**: a vertical bar with grouped links, for apps with many
  sections.

They do the same job in different places, so they share one contract: the
same content props, the same slots, and the same narrow-screen menu. They
differ only in how a wide screen lays them out.

## Goals

- **One contract for all three frames.** The same props, slots, events and
  narrow-screen behaviour, so learning one teaches the others.
- Content as data (`NavigationItem` lists) with slots to override any
  region.
- Accessible narrow-screen menus: labelled toggle, focus moved in and
  returned, Escape to close.
- Built-in text (menu labels) replaceable through the locale.

## Out of scope

- Routing and active-item detection: the app sets `active`.
- Page layout grids.

## Requirements

**Shared contract (all three frames)**

| ID      | Requirement                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-153-1 | Content MUST be data: `items: NavigationItem[]` for a flat list, and `groups: NavigationGroup[]` for a grouped list. Each frame MUST accept both; `groups` wins when both are given.                                                                                                                                                                                                                                                   |
| R-153-2 | Every frame MUST have the same slots with the same meaning: `brand` (logo and product name), `navigation` (replaces the rendered items or groups), `actions` (buttons such as sign-in) and `footer`. A frame MUST NOT take brand data as props.                                                                                                                                                                                        |
| R-153-3 | Every frame MUST have the same narrow-screen model: `v-model:menuOpen` with `defaultMenuOpen` (false, read once), and labels `menuLabel` and `closeLabel` whose defaults come from locale keys `<family>.menuLabel` and `<family>.closeLabel`.                                                                                                                                                                                         |
| R-153-4 | Below the `md` breakpoint, every frame MUST hide its navigation behind one toggle button (`aria-expanded`, `aria-controls`, labelled by `menuLabel`). The toggle MUST open a modal panel (native `dialog`) that holds `brand`, `navigation`, `actions` and `footer`, traps focus, closes on Escape, a close button (labelled by `closeLabel`) or link activation, and returns focus to the toggle. Its states MUST be a state machine. |
| R-153-5 | Every frame MUST render one labelled `nav` landmark per surface, label group names as headings at `headingLevel` (2–6, default 2), and render a `NavigationItem`'s `badge` after its label.                                                                                                                                                                                                                                            |
| R-153-6 | Slot content MAY render twice (wide and narrow surfaces), so docs MUST warn against fixed ids in slots, and generated ids MUST differ per surface.                                                                                                                                                                                                                                                                                     |

**What differs: only the wide-screen layout**

| ID      | Requirement                                                                                                                                                                                                                                                                                                                                                               |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-153-7 | `AtlasNavbar` MUST lay out wide screens as one horizontal bar in a `header`: `brand`, `navigation`, `actions`.                                                                                                                                                                                                                                                            |
| R-153-8 | `AtlasHeader` MUST lay out wide screens like the navbar and add a **product menu**: `products: NavigationGroup[]` shown behind a disclosure button labelled by `productLabel`, with `v-model:productsOpen` and `defaultProductsOpen`. Product items MAY carry `description` and `icon`. On narrow screens the products MUST appear as groups inside the same modal panel. |
| R-153-9 | `AtlasSidebar` MUST lay out wide screens as a vertical `aside` with `brand` at the top, `navigation`, then `actions` and `footer` at the bottom.                                                                                                                                                                                                                          |

## Design

**Files**

```
src/components/Navbar/
├── index.ts     # exports parts, props types
├── Navbar.vue
├── navbar.css   # @layer components { .atlas-navbar { … } }
├── messages.ts  # keys navbar.*
└── tests/

src/components/Header/
├── index.ts     # exports parts, props types
├── Header.vue
├── header.css   # @layer components { .atlas-header { … } }
├── messages.ts  # keys header.*
└── tests/

src/components/Sidebar/
├── index.ts     # exports parts, props types
├── Sidebar.vue
├── sidebar.css  # @layer components { .atlas-sidebar { … } }
├── messages.ts  # keys sidebar.*
└── tests/
```

**Usage**

All three take the same props and slots; only the wide-screen layout
differs:

```vue
<AtlasNavbar :items="links" v-model:menu-open="menu">
  <template #brand><a href="/"><img src="/logo.svg" alt="Atlas" /></a></template>
  <template #actions><AtlasButton>Sign in</AtlasButton></template>
</AtlasNavbar>

<AtlasHeader
  :items="links"
  :products="products"
  product-label="Products"
  v-model:menu-open="menu"
>
  <template #brand><a href="/"><img src="/logo.svg" alt="Atlas" /></a></template>
  <template #actions><AtlasButton>Sign in</AtlasButton></template>
</AtlasHeader>

<AtlasSidebar :groups="workspace" v-model:menu-open="menu">
  <template #brand><a href="/"><img src="/logo.svg" alt="Atlas" /></a></template>
  <template #footer><AtlasButton intent="ghost">Account</AtlasButton></template>
</AtlasSidebar>
```

```ts
const links: NavigationItem[] = [
  { label: "Docs", href: "/docs", active: true },
];
const workspace: NavigationGroup[] = [
  { label: "Workspace", items: [{ label: "Projects", href: "/p", badge: 3 }] },
];
```

|               | Navbar                                     | Header                            | Sidebar            |
| ------------- | ------------------------------------------ | --------------------------------- | ------------------ |
| Content props | `items` / `groups`                         | `items` / `groups`, `products`    | `items` / `groups` |
| Slots         | `brand`, `navigation`, `actions`, `footer` | same                              | same               |
| Narrow screen | toggle → modal panel                       | same                              | same               |
| Open model    | `v-model:menuOpen`                         | same, plus `v-model:productsOpen` | same               |
| Wide layout   | horizontal bar                             | horizontal bar + product menu     | vertical aside     |

> **D-153-1** One contract, three layouts. _Reason:_ the frames differ
> only in where things sit on a wide screen. Different prop names for the
> same thing (`items`, `groups`, `navigation`, `productItems`), brand as a
> slot in one and props in another, and `open` versus `mobileOpen` made each
> frame a new API to learn. Rejected: keeping each family's own names.

> **D-153-2** The same modal panel on narrow screens for all three.
> _Reason:_ one behaviour to build, test and learn; a modal panel also
> handles long lists. Rejected: an in-flow disclosure for the navbar only.

> **D-153-3** Brand is always a slot. _Reason:_ apps render their own logo
> component, link and alt text; props such as `brandName` and `logoSrc`
> covered only one layout.

> **D-153-4** Three families, one spec. _Reason:_ they share one concern,
> the app frame, and one contract; each is still its own folder.

## Acceptance criteria

| ID       | Check                                                                                                     | How it runs                                 |
| -------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| AC-153-1 | At 360 px each frame shows its toggle; at 1280 px it shows the full layout                                | browser tests in `packages/libs/atlas-vue/` |
| AC-153-2 | Every frame's narrow panel traps focus, closes on Escape and returns focus to the toggle                  | browser tests                               |
| AC-153-3 | Activating a link in a narrow menu closes it                                                              | component tests                             |
| AC-153-4 | Locale overrides change the menu labels                                                                   | component tests                             |
| AC-153-5 | Accessibility checks pass at mobile and desktop widths, open and closed                                   | component tests with accessibility checks   |
| AC-153-6 | One shared test suite runs the contract (props, slots, `menuOpen`, narrow panel) against all three frames | component tests                             |

## Risks

| Risk                                           | Mitigation                                                        |
| ---------------------------------------------- | ----------------------------------------------------------------- |
| Duplicate ids from slot content rendered twice | Docs warn, and accessibility checks catch duplicate ids.          |
| A frame drifts from the shared contract        | The shared contract test suite (AC-153-6) runs against all three. |
