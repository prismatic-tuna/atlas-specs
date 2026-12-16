# Data model: atlas-vue navigation lists and dropdown

This library has no storage. Its "entities" are the public TypeScript types
and the state each component holds. All declarations live in
`packages/libs/atlas-vue/src/types/navigation.ts` and `src/types/dropdown.ts`,
and are re-exported by the families ([research R-2](./research.md#r-2-where-the-navigation-types-are-declared)).

## `NavigationItem` (R-152-1)

| Field         | Type               | Required | Rules                                                                                                    |
| ------------- | ------------------ | -------- | -------------------------------------------------------------------------------------------------------- |
| `label`       | `string`           | yes      | Visible text. Must be unique within one list unless `key` is set (R-3)                                   |
| `href`        | `string`           | no       | Link target. Removed from the DOM while `disabled`. An item with no `href` renders an `a` without `href` |
| `active`      | `boolean`          | no       | `true` → `aria-current="page"` and `data-active`                                                         |
| `disabled`    | `boolean`          | no       | `true` → no `href`, `aria-disabled="true"`, `data-disabled`, and no `select`                             |
| `key`         | `string`           | no       | Stable list key. Overrides `label` for `:key`                                                            |
| `badge`       | `string \| number` | no       | Rendered after the label. `""` and `undefined` render nothing, while `0` renders                         |
| `description` | `string`           | no       | Data only. Not rendered by this family                                                                   |
| `icon`        | `string`           | no       | An `AtlasIcon` name, rendered before the label                                                           |

Replaces the old `{ name: string; href: string; active?; disabled? }`. The
migration is in [research R-1](./research.md#r-1-navigationitem-and-navigationgroup-shape-and-the-name--label-migration).

## `NavigationGroup` (R-152-1)

| Field   | Type               | Required | Rules                                            |
| ------- | ------------------ | -------- | ------------------------------------------------ |
| `label` | `string`           | no       | Group heading. Consumers decide how to render it |
| `items` | `NavigationItem[]` | yes      | May be empty                                     |

This family only exports the type. No component in this feature renders
groups. The app-navigation surfaces consume it.

## Props types

### `NavigationProps` → `AtlasNavigation` (R-152-2)

| Prop          | Type                         | Default        | Notes                                                            |
| ------------- | ---------------------------- | -------------- | ---------------------------------------------------------------- |
| `label`       | `string`                     | **required**   | `aria-label` of the `nav`. Omitting it is a type error (D-152-3) |
| `items`       | `NavigationItem[]`           | `[]`           | Forwarded to `AtlasNavigationItems`                              |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | Forwarded                                                        |

### `NavigationItemsProps` → `AtlasNavigationItems` (R-152-3, R-152-4)

The existing type, unchanged apart from the new item type. It extends
`PrimitiveProps` (`as` defaults to `"ul"`, plus `asChild`) and adds
`orientation` (default `"horizontal"`) and `items` (default `[]`).

### `NavigationItemProps` → `AtlasNavigationItem` (R-152-5)

`LinkProps` (`href`, `active`, `disabled`, `as`, `asChild`, `ignoreBusy`),
plus:

| Prop    | Type               | Default | Notes                                   |
| ------- | ------------------ | ------- | --------------------------------------- |
| `icon`  | `string`           | —       | Fallback content of the `icon` slot     |
| `badge` | `string \| number` | —       | Fallback content of the `trailing` slot |

### `DropdownProps` → `AtlasDropdown` (R-152-6)

| Prop                    | Type                   | Default                    |
| ----------------------- | ---------------------- | -------------------------- |
| `text`                  | `string`               | —                          |
| `items`                 | `NavigationItem[]`     | `[]`                       |
| `defaultOpen`           | `boolean`              | `false`                    |
| `disabled`              | `boolean`              | —                          |
| `open` (`v-model:open`) | `boolean \| undefined` | `undefined` (uncontrolled) |

## Dropdown open state

The state is owned by `AtlasDisclosureRoot` through `useControllable`: it is
controlled when `v-model:open` is bound and uncontrolled otherwise, starting
from `defaultOpen`.

```text
closed ──trigger click (not disabled)──▶ open
open   ──trigger click──────────────────▶ closed
open   ──Escape─────────────────────────▶ closed, focus → trigger (R-152-7)
open   ──pointerdown outside content and trigger──▶ closed
open   ──click on enabled a[href] inside the content──▶ closed
open   ──slot calls close()─────────────▶ closed
open   ──click on disabled item─────────▶ open (blocked in capture)
```

The root exposes the state as `data-state="open|closed"`.

## DOM state attributes

| Element          | Attribute                                   | Source                 |
| ---------------- | ------------------------------------------- | ---------------------- |
| list root        | `data-orientation`                          | `orientation`          |
| item             | `aria-current="page"`, `data-active`        | `active`               |
| item             | `aria-disabled`, `data-disabled`, no `href` | `disabled`             |
| dropdown root    | `data-state`, `data-disabled`               | open state, `disabled` |
| dropdown trigger | `aria-expanded`, `aria-controls`            | open state, content id |
