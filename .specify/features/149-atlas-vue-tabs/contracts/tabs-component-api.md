# Contract: atlas-vue Tabs component API

Owner: `atlas-vue` (`packages/libs/atlas-vue`). Consumers import from the package root entry: `import { AtlasTabsRoot, AtlasTabsList, AtlasTabsTrigger, AtlasTabsContent } from "atlas-vue"`. Types are re-exported from the root entry and from `src/components/Tabs/index.ts` (`TabsRootProps`, `TabsListProps`, `TabsTriggerProps`, `TabsContentProps`).

All parts also accept the `AtlasPrimitive` props `as` and `asChild`.

## AtlasTabsRoot

| Prop                     | Type                         | Default              | Notes                                                            |
| ------------------------ | ---------------------------- | -------------------- | ---------------------------------------------------------------- |
| `modelValue` / `v-model` | `string \| undefined`        | —                    | Controlled value. Emits `update:modelValue`.                     |
| `defaultValue`           | `string`                     | —                    | Read once at setup                                               |
| `orientation`            | `"horizontal" \| "vertical"` | `"horizontal"`       |                                                                  |
| `activationMode`         | `"automatic" \| "manual"`    | `"automatic"`        |                                                                  |
| `dir`                    | `"ltr" \| "rtl"`             | computed `direction` |                                                                  |
| `baseId`                 | `string`                     | generated (`useId`)  | Prefix for all ids                                               |
| `unmountOnHide`          | `boolean`                    | `false`              | Removes the content of inactive panels. The panel element stays. |
| `as`                     | tag                          | `"div"`              |                                                                  |

**Slot** `default`: `{ value: string | undefined }`

**DOM**: `class="atlas-tabs-root"` and `data-orientation`

## AtlasTabsList

| Prop   | Type      | Default |
| ------ | --------- | ------- |
| `loop` | `boolean` | `true`  |
| `as`   | tag       | `"div"` |

**DOM**: `role="tablist"`, `aria-orientation`, `data-orientation`, `class="atlas-tabs-list"`. The consumer supplies the accessible name (`aria-label` or `aria-labelledby`).

## AtlasTabsTrigger

| Prop       | Type      | Default      |
| ---------- | --------- | ------------ |
| `value`    | `string`  | **required** |
| `disabled` | `boolean` | unset        |
| `as`       | tag       | `"button"`   |

**DOM**:

| Attribute          | Value                                                                      |
| ------------------ | -------------------------------------------------------------------------- |
| element            | `<button>`                                                                 |
| `id`               | `{baseId}-trigger-{key(value)}`                                            |
| `role`             | `tab`                                                                      |
| `aria-selected`    | `"true"` or `"false"`                                                      |
| `aria-controls`    | `{baseId}-content-{key(value)}`, present while a matching panel is mounted |
| `tabindex`         | `0` for the single tab stop, otherwise `-1`                                |
| `data-state`       | `active` or `inactive`                                                     |
| `data-orientation` | the root orientation                                                       |
| disabled state     | through `useDisabledControl` (the native `disabled` attribute on `button`) |
| `class`            | `atlas-tabs-trigger`                                                       |

**Keyboard** (on the focused trigger):

| Key                                                                                    | Result                                                                     |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| previous / next arrow (see the [data-model](../data-model.md#state-transitions) table) | Focus moves to the previous or next enabled trigger. With `loop` it wraps. |
| Home / End                                                                             | Focus moves to the first or last enabled trigger                           |
| Enter / Space                                                                          | Selects the trigger (native `button` click)                                |
| any focus move                                                                         | Also selects when `activationMode="automatic"`                             |

## AtlasTabsContent

| Prop         | Type      | Default      |
| ------------ | --------- | ------------ |
| `value`      | `string`  | **required** |
| `forceMount` | `boolean` | `false`      |
| `as`         | tag       | `"div"`      |

**DOM**:

| Attribute          | Value                                                    |
| ------------------ | -------------------------------------------------------- |
| `id`               | `{baseId}-content-{key(value)}`                          |
| `role`             | `tabpanel`                                               |
| `aria-labelledby`  | `{baseId}-trigger-{key(value)}`                          |
| `tabindex`         | `0`                                                      |
| `hidden`           | set when the panel is inactive and `forceMount` is false |
| `data-force-mount` | present when `forceMount` is true                        |
| `data-state`       | `active` or `inactive`                                   |
| `data-orientation` | the root orientation                                     |
| `class`            | `atlas-tabs-content`                                     |

**Content**: Mounted unless the panel is inactive, `unmountOnHide` is true and `forceMount` is false.

## Styling contract

- Rules live in `src/components/Tabs/tabs.css` inside `@layer components`. They ship in `atlas-vue/style.css` (built `dist/atlas-vue.css`).
- The public hooks are the classes `atlas-tabs-root`, `-list`, `-trigger` and `-content`, plus the attributes `data-state`, `data-orientation`, `data-disabled`/`disabled` and `data-force-mount`.
- Only logical inline properties are used (`logicalProperties` style test).

## Errors and warnings

| Condition                                                      | Behaviour                                                      |
| -------------------------------------------------------------- | -------------------------------------------------------------- |
| `List`, `Trigger` or `Content` is used outside `AtlasTabsRoot` | Throws `Use this part inside <AtlasTabsRoot>: context missing` |
| `Trigger` is used outside `AtlasTabsList`                      | Throws `Use this part inside <AtlasTabsList>: context missing` |
| `defaultValue` matches no trigger                              | Dev-only `console.warn`. Nothing is selected.                  |

## Compatibility

Everything above is already shipped, except two changes:

1. `forceMount` now keeps the content mounted when `unmountOnHide` is true. This is a bug fix towards R-149-5.
2. The props types are also exported from the family barrel. This is additive.

Neither change is breaking. The class names do not change.
