# Contract: Navigation family

**Folder**: `packages/libs/atlas-vue/src/components/Navigation/`
**Owner**: `atlas-vue` (G-6). Types: [data-model.md](../data-model.md).

## Public exports (`Navigation/index.ts`, re-exported by the root entry)

Every line carries JSDoc (`eslint-rules/exported-jsdoc.js`).

```ts
export { default as AtlasNavigation } from "./Navigation.vue";
export { default as AtlasNavigationItems } from "./NavigationItems.vue";
export { default as AtlasNavigationItem } from "./NavigationItem.vue";
export type {
  NavigationItem,
  NavigationGroup,
  NavigationProps,
  NavigationItemsProps,
  NavigationItemProps,
} from "./types"; // types.ts re-exports from @atlas-vue/types (research R-2)
```

## `AtlasNavigation`

- **Renders**: `nav.atlas-navigation[aria-label=label] > AtlasNavigationItems`.
- **Props**: `label` (required), `items`, `orientation`.
- **Slots**: `default` is forwarded to `AtlasNavigationItems` and replaces
  the generated items.
- **Guarantees**:
  - There is exactly one landmark.
  - Leaving out `label` is a compile-time error.
  - `as`/`asChild` are not accepted.

## `AtlasNavigationItems`

- **Renders**: an `AtlasPrimitive` (default `ul`) with
  `.atlas-navigation-items[data-orientation]`.
- **Props**: `items`, `orientation`, `as`, `asChild`.
- **Item rendering**:
  - When the root is `ul` or `ol`, each item is wrapped in an `li`. Under any
    other root, items render directly.
  - Each item is keyed by `item.key ?? item.label`.
  - The label, icon, badge, `href`, `active` and `disabled` are passed to
    `AtlasNavigationItem`.
- **Slots**: `default` replaces all generated items.
- **Never adds**: `nav`, `role`, `tabindex` or keyboard handlers (R-152-4).
- **Forwards**: attributes and listeners from the parent (for example
  `@click`) land on the root.

## `AtlasNavigationItem`

- **Renders**: `AtlasLink` (an `a` by default) with `.atlas-navigation-item`.
- **Props**: `LinkProps` plus `icon` and `badge`.
- **Content order**: `icon` slot (fallback `AtlasIcon[name=icon]`), then the
  default slot (the label), then the `trailing` slot (fallback
  `span.atlas-navigation-badge`).
- **Events**: `select(event: MouseEvent)`, emitted only on an enabled click.
- **States**:
  - `active` sets `aria-current="page"` and `data-active`.
  - `disabled` removes `href` and sets `aria-disabled="true"` and
    `data-disabled`. No `select` is emitted and the default is prevented.

## Behavioural checks (map to acceptance criteria)

| Check                                                                                                   | AC       |
| ------------------------------------------------------------------------------------------------------- | -------- |
| `AtlasNavigation` renders `nav[aria-label] > ul > li > a`, and the active `a` has `aria-current="page"` | AC-152-1 |
| `AtlasNavigationItems` alone renders no `nav` and no `role`                                             | AC-152-1 |
| A disabled item has no `href`, and clicking it emits no `select`                                        | AC-152-2 |
| axe passes for `horizontal` and `vertical`                                                              | AC-152-4 |
| `<AtlasNavigation :items>` without `label` fails `vue-tsc` (`@vue-expect-error` fixture)                | R-152-2  |
| An icon renders before the label and a badge after it, and `badge: 0` renders                           | R-152-5  |
