# SPEC-152: atlas-vue navigation lists and dropdown

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Assumes  | The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `useControllable` and `useDismiss` from `@atlas-vue/composables`; `AtlasLink` and its `LinkProps` exported by the Link family; `AtlasIcon` exported by the Icon family |
| Delivers | `src/components/Navigation/`: `AtlasNavigation`, `AtlasNavigationItems`, `AtlasNavigationItem`, the `NavigationItem` and `NavigationGroup` types; `src/components/Dropdown/`: `AtlasDropdown`; each family exported from the root entry                                                                                                                                                                                                                                                                                                                                          |

## Context

Apps describe navigation as data, a list of `NavigationItem` objects
(label, href, active, disabled), and render it in several places: a top
bar, a side bar, a dropdown. This spec owns that data type, the neutral
component that renders it, and a small dropdown that shows a list behind
a trigger.

There are two levels:

- `AtlasNavigation` is what an app uses: a labelled `nav` landmark with
  its list inside. One component, no wrapper to remember.
- `AtlasNavigationItems` is the bare list inside it. Frames that already
  own a `nav` (a top bar, a side bar) and the dropdown use the list
  directly, so a page never gets a `nav` inside a `nav`.

## Goals

- One `NavigationItem` type shared by every navigation surface.
- A ready-made navigation landmark: `<AtlasNavigation label="Main">`, with
  no `nav` wrapper written by hand.
- A bare list for components that already provide the landmark.
- A dropdown that opens a short list of links and closes when one is
  chosen.

## Out of scope

- Site and app shells (top bars, side bars, headers).
- ARIA menus (`role="menu"`) for commands.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                                                                                                       |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-152-1 | `NavigationItem` MUST be `{ label: string; href?: string; active?: boolean; disabled?: boolean; key?: string; badge?: string \| number; description?: string; icon?: string }`, exported as a type from the root entry. `NavigationGroup` MUST be `{ label?: string; items: NavigationItem[] }`, exported the same way.                                           |
| R-152-2 | `AtlasNavigation` MUST render a `nav` named by its required `label` prop (as `aria-label`), containing an `AtlasNavigationItems` with the same `items`, `orientation` and default slot. Omitting `label` MUST fail type checking.                                                                                                                                 |
| R-152-3 | `AtlasNavigationItems` MUST take `orientation` (`horizontal` default), `items` (default `[]`) and primitive props (default `ul`). It MUST wrap each item in `li` when it renders a `ul` or `ol`, and the default slot MUST replace the generated items.                                                                                                           |
| R-152-4 | `AtlasNavigationItems` MUST NOT add a landmark, menu role or focus management; it is the building block for components that already render a landmark.                                                                                                                                                                                                            |
| R-152-5 | `AtlasNavigationItem` MUST take the link props (`href`, `active`, `disabled`, `as`, `asChild`), render an anchor by default, have slots `icon`, default and `trailing`, and emit `select(MouseEvent)` on an enabled click. `active` MUST set `aria-current="page"`. A given `icon` MUST render through `AtlasIcon` before the label and a given `badge` after it. |
| R-152-6 | `AtlasDropdown` MUST take `text`, `items`, `defaultOpen` and `disabled`, support `v-model:open`, and render a trigger button with `aria-expanded` and `aria-controls` and a navigation list.                                                                                                                                                                      |
| R-152-7 | The dropdown MUST close on Escape (returning focus to the trigger), an outside press, and activation of any link. Its `trigger` slot MUST replace `text`, and its default slot MUST replace the list and receive `close`.                                                                                                                                         |

## Design

**Files**

```
src/components/Navigation/
├── index.ts        # exports parts, props types
├── Navigation.vue  NavigationItems.vue  NavigationItem.vue
├── types.ts        # NavigationItem, NavigationGroup
├── navigation.css  # @layer components { .atlas-navigation { … } }
└── tests/

src/components/Dropdown/
├── index.ts      # exports parts, props types
├── Dropdown.vue
├── dropdown.css  # @layer components { .atlas-dropdown { … } }
└── tests/
```

**Usage**

```vue
<!-- In an app: one component, landmark included -->
<AtlasNavigation
  label="Main"
  :items="[
    { label: 'Home', href: '/', active: true },
    { label: 'Docs', href: '/docs' },
  ]"
/>

<!-- Inside a component that already renders the nav -->
<nav :aria-label="label"><AtlasNavigationItems :items="items" /></nav>

<AtlasDropdown text="Resources" :items="resources" />
```

> **D-152-1** The dropdown is a disclosure of links, not an ARIA menu.
> _Reason:_ links in a `role="menu"` lose their link semantics and require
> menu keyboard handling users do not expect for navigation.

> **D-152-2** Two levels: `AtlasNavigation` with the landmark, and
> `AtlasNavigationItems` without. _Reason:_ apps should not have to wrap a
> list in a `nav` by hand, and frames that already render a `nav` must not
> nest a second one. Rejected: a list that adds the landmark only when given
> a label, because a prop that quietly changes the element is easy to get
> wrong.

> **D-152-3** `label` is required on `AtlasNavigation`. _Reason:_ a page
> usually has several navigation landmarks, and screen-reader users tell
> them apart by name.

## Acceptance criteria

| ID       | Check                                                                                                                                      | How it runs                                  |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------- |
| AC-152-1 | `AtlasNavigation` renders `nav[aria-label] > ul > li > a`, with `aria-current` on the active item; `AtlasNavigationItems` renders no `nav` | `npm run test` in `packages/libs/atlas-vue/` |
| AC-152-2 | A disabled item emits no `select` and has no `href`                                                                                        | component tests                              |
| AC-152-3 | The dropdown opens, closes on Escape with focus back on the trigger, on outside press, and on link activation                              | component tests                              |
| AC-152-4 | Accessibility checks pass for both orientations and an open dropdown                                                                       | component tests with accessibility checks    |

## Risks

| Risk                                          | Mitigation                                                                           |
| --------------------------------------------- | ------------------------------------------------------------------------------------ |
| A page renders two unlabelled `nav` landmarks | `AtlasNavigation` requires `label`; accessibility checks flag unlabelled duplicates. |
