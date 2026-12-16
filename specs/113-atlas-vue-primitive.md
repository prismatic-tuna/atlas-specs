# SPEC-113: atlas-vue Primitive

| Field    | Value                                                                                                                                                                                            |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Status   | Draft                                                                                                                                                                                            |
| Phase    | Monorepo                                                                                                                                                                                         |
| Assumes  | The `atlas-vue` package builds; `isDev()` from `@atlas-vue/utils`; `ts-pattern` and `vue` available                                                                                              |
| Delivers | `src/components/Primitive/`: `AtlasPrimitive`, `AtlasSlot`, `mergeSlotProps`, `usePrimitiveElement`, `resolveElement`, `PrimitiveProps`, `AsTag`, `primitiveProps`; alias `@atlas-vue/primitive` |

## Context

Every atlas-vue component renders some HTML element: a button, a link, a
`div`. Users of the library often need to change which element is rendered:
make a "button" render as a router link, or put the button's behaviour onto
their own element. The **Primitive** is the one building block that makes
this possible. Every component renders through it, so this behaviour is
written and tested once.

Two ways to change the element:

- **`as`**: render a different tag or component, for example
  `<AtlasPrimitive as="a" href="/home">`.
- **`asChild`**: render no element of its own, and instead pass all its
  attributes and listeners onto its single child, for example
  `<AtlasPrimitive as-child class="x"><RouterLink to="/home" /></AtlasPrimitive>`.

## Goals

- One tested way for every component to support `as` and `asChild`.
- Attribute and event merging that behaves the same everywhere.
- A reliable way to reach the real DOM element behind any component.

## Out of scope

- Any styling, state or accessibility behaviour: components add those.
- Server-side rendering beyond producing valid markup.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                                                                           |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-113-1 | `AtlasPrimitive` MUST render the tag or component given by `as` (default `"div"`), passing through all attributes. It MUST NOT render children into void tags (`input`, `img`, `br`, `hr`, `area`, `base`, `col`, `embed`, `link`, `meta`, `source`, `track`, `wbr`).                                                                 |
| R-113-2 | With `asChild`, `AtlasPrimitive` MUST render its default slot through `AtlasSlot` instead of an element of its own.                                                                                                                                                                                                                   |
| R-113-3 | `AtlasSlot` MUST ignore comments, `null`, booleans and fragments when counting children. With exactly one non-text child, it MUST clone that child with the merged props. Otherwise it MUST render the children unchanged and, in development, warn `[AtlasPrimitiveSlot] asChild needs one element.` when it had attributes to pass. |
| R-113-4 | `mergeSlotProps(parent, child)` MUST merge `class` and `style` from both, let the child's other attributes win, and, for an event both handle, call the child's handler first and skip the parent's when the child called `preventDefault()`.                                                                                         |
| R-113-5 | `usePrimitiveElement()` MUST return a ref to bind on a Primitive and a computed `HTMLElement                                                                                                                                                                                                                                          | undefined` that follows nested components down to the first real element, including the first element of a multi-root component. It MUST stop after 50 nested components or 1,000 sibling nodes. |
| R-113-6 | `PrimitiveProps` (`as?`, `asChild?`) MUST be exported as an interface components extend in `defineProps`, and `primitiveProps` as a runtime props object. `AsTag` MUST accept HTML and SVG tag names with autocompletion, and any other string.                                                                                       |
| R-113-7 | The Primitive MUST NOT import any other component, composable, style or locale module.                                                                                                                                                                                                                                                |

## Design

```vue
<!-- Component author -->
<AtlasPrimitive
  :as="as"
  :as-child="asChild"
  class="atlas-button"
  @click="onClick"
>
  <slot />
</AtlasPrimitive>

<!-- Component user -->
<AtlasButton
  as-child
><RouterLink to="/settings">Settings</RouterLink></AtlasButton>
```

Event order with `asChild`: child handler → (stop if `defaultPrevented`) →
parent handler.

> **D-113-1** Child handlers run before the component's own. _Reason:_ the
> user's element can cancel the component's default behaviour with
> `preventDefault()`, as with native elements.

> **D-113-2** Fixed limits when walking the component tree. _Reason:_ a
> malformed or cyclic tree can never hang the page.

## Acceptance criteria

| ID       | Check                                                                                                                                                       | How it runs                                   |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| AC-113-1 | `as` renders the given tag or component; void tags render no children                                                                                       | component tests in `packages/libs/atlas-vue/` |
| AC-113-2 | `asChild` with one child merges class, style and attributes onto it; with two children or text only it renders them unchanged and warns once in development | component tests                               |
| AC-113-3 | Child handler runs first; a `preventDefault()` in it stops the parent handler                                                                               | `mergeSlotProps` tests                        |
| AC-113-4 | `usePrimitiveElement` finds the element through three nested components and inside a multi-root component                                                   | component tests                               |
| AC-113-5 | Importing anything but `@atlas-vue/utils`, `vue` and `ts-pattern` from `src/components/Primitive/` fails lint                                               | lint negative test                            |

## Risks

| Risk                         | Mitigation                                    |
| ---------------------------- | --------------------------------------------- |
| Merged listeners double-fire | AC-113-3 covers both orders and cancellation. |
