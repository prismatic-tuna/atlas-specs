# Data Model: atlas-vue Tabs

Phase 1 for [plan.md](./plan.md). Tabs keeps only in-memory component state. The "entities" below are the runtime state and the relationships between the parts. The type sources are `packages/libs/atlas-vue/src/types/tabs.ts` and `src/composables/*`.

## Entities

### TabsRoot state (`TabsRootContext`)

| Field            | Type                          | Source                                         | Rule                                                                                                                |
| ---------------- | ----------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `value`          | `Ref<string \| undefined>`    | `useControllable(defineModel(), defaultValue)` | `v-model` wins. Otherwise `defaultValue` is read once at setup (R-149-1). A dev warning fires if it matches no tab. |
| `orientation`    | `"horizontal" \| "vertical"`  | prop, default `horizontal`                     | Drives `aria-orientation` and the arrow keys                                                                        |
| `activationMode` | `"automatic" \| "manual"`     | prop, default `automatic`                      | See the state transitions below                                                                                     |
| `dir`            | `"ltr" \| "rtl" \| undefined` | prop                                           | When undefined, the trigger's computed `direction` is used (research R10)                                           |
| `unmountOnHide`  | `boolean`                     | prop, default `false`                          | Removes the content of inactive panels (research R2)                                                                |
| `baseId`         | `string`                      | prop, else `useAtlasId("tabs")`                | The prefix of every derived id (R-149-6)                                                                            |
| `collection`     | `useCollection()`             | internal                                       | The ordered registry of triggers                                                                                    |
| panel registry   | `Map<string, number>`         | internal (`registerContent`)                   | A reference count of mounted panels per value. It drives `hasContent`.                                              |

### Trigger (collection item)

| Field      | Type          | Rule                                                                      |
| ---------- | ------------- | ------------------------------------------------------------------------- |
| `id`       | `string`      | The trigger's `value`. It is required and should be unique within a root. |
| `element`  | `HTMLElement` | The rendered `button`                                                     |
| `disabled` | `boolean`     | Disabled triggers are skipped by roving focus and cannot be clicked       |

Items are ordered by document position (`compareDocumentPosition`), not by registration order.

### Panel (`TabsContent`)

| Field        | Type      | Rule                                                                                                        |
| ------------ | --------- | ----------------------------------------------------------------------------------------------------------- |
| `value`      | `string`  | Required. It pairs with the trigger that has the same `value`.                                              |
| `forceMount` | `boolean` | Default `false`. When true, the panel is never `hidden` and its content always stays mounted (research R1). |

## Relationships

```
TabsRoot 1 ──provides──▶ TabsRootContext
   │
   ├── TabsList 1 ──provides──▶ TabsListContext.itemProps (roving focus)
   │      └── TabsTrigger * ──registers──▶ collection
   └── TabsContent * ──registers──▶ panel registry
TabsTrigger(value=v) ◀──aria-controls / aria-labelledby──▶ TabsContent(value=v)
```

## Derived ids (R-149-6)

```
key(v)        = v with every char outside [A-Za-z0-9-] replaced by "_" + 4-hex code unit
triggerId(v)  = `${baseId}-trigger-${key(v)}`
contentId(v)  = `${baseId}-content-${key(v)}`
```

- The ids are pure functions of `baseId` and the value, so the server and the client agree.
- `key` is injective, so distinct values give distinct ids (already tested in `tabsIds.test.ts`).
- `aria-controls` on a trigger appears only while at least one panel with that value is mounted. `aria-labelledby` on a panel always points at `triggerId(v)`.

## Validation rules

| Rule                                                                                                                        | Source                              |
| --------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| A part used outside its provider throws `Use this part inside <AtlasTabsRoot>` (or `<AtlasTabsList>`)                       | `createContext`, G-3                |
| A `defaultValue` that matches no registered trigger only warns in dev, and leaves nothing selected                          | `warnIfMissingTab`                  |
| Only one trigger per root has `tabindex="0"`                                                                                | R-149-3, `useRovingFocus.tabStopId` |
| The tab stop falls back to: the focused trigger, then the selected trigger if it is enabled, then the first enabled trigger | `useRovingFocus`                    |

## State transitions

**Selection (`value`)**

| From | Event                                                                      | Mode      | To                                      |
| ---- | -------------------------------------------------------------------------- | --------- | --------------------------------------- |
| any  | click (pointer, or Enter or Space on the button) on an enabled trigger `v` | both      | `v`, and `update:modelValue` is emitted |
| any  | arrow, Home or End moves focus to an enabled trigger `v`                   | automatic | `v`                                     |
| any  | arrow, Home or End moves focus                                             | manual    | unchanged                               |
| any  | event on a disabled trigger                                                | both      | unchanged                               |

**Focus movement (in the List)**, where intents come from `getFocusIntent(key, orientation, dir)`:

| Key          | horizontal LTR | horizontal RTL | vertical   |
| ------------ | -------------- | -------------- | ---------- |
| previous     | ArrowLeft      | ArrowRight     | ArrowUp    |
| next         | ArrowRight     | ArrowLeft      | ArrowDown  |
| first / last | Home / End     | Home / End     | Home / End |

- The moves only visit enabled triggers.
- With `loop` true, moves wrap around. With `loop` false, they stop at the ends.
- Navigation keys pressed with a modifier, and keys whose event is already `defaultPrevented`, are ignored.

**Panel visibility**

| selected | forceMount | unmountOnHide | `hidden` attr           | content mounted |
| -------- | ---------- | ------------- | ----------------------- | --------------- |
| yes      | any        | any           | no                      | yes             |
| no       | false      | false         | yes                     | yes             |
| no       | false      | true          | yes                     | **no**          |
| no       | true       | any           | no (`data-force-mount`) | yes             |
