# Data Model: atlas-vue Disclosure

There is no persisted data. The "entities" are the component parts, their props, and
the shared root context. Public shapes are in
[contracts/disclosure-component-api.md](contracts/disclosure-component-api.md).

## Entities

### DisclosureRoot (state owner)

| Field            | Type                   | Source                                                        | Rules                                                                            |
| ---------------- | ---------------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `open`           | `boolean`              | `v-model:open`, else internal state seeded from `defaultOpen` | Controlled when the model is defined; uncontrolled otherwise (`useControllable`) |
| `defaultOpen`    | `boolean`              | prop, default `false`                                         | Read once at setup. Later changes are ignored (R-146-1)                          |
| `disabled`       | `boolean \| undefined` | prop                                                          | Truthy blocks every toggle (R-146-4)                                             |
| `contentId`      | `string`               | prop, else `useAtlasId("disclosure-content")`                 | Stable for the Root's lifetime; reactive to the prop                             |
| `as` / `asChild` | primitive props        | prop, `as` default `div`                                      | Passed to `AtlasPrimitive`                                                       |

### DisclosureRootContext (shared, provided by Root)

| Member                      | Type                                  | Notes                                                                                                |
| --------------------------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `open`                      | `Ref<boolean>`                        | Read by Trigger and Content                                                                          |
| `disabled`                  | `Readonly<Ref<boolean \| undefined>>` |                                                                                                      |
| `contentId`                 | `Readonly<Ref<string>>`               | Trigger `aria-controls`, Content `id`                                                                |
| `toggle()`                  | `() => void`                          | No-op when disabled                                                                                  |
| `close()`                   | `() => void`                          | Exposed as a Root slot prop, so consumers can close programmatically                                 |
| `triggerRef` / `contentRef` | element refs                          | Kept only if still used after `useDismiss` is removed (research R3). Otherwise removed from the type |

Injecting the context outside a Root MUST throw (G-3).

### DisclosureTrigger

Primitive props only (`as` default `button`, `asChild`). It holds no state of its own.

### DisclosureContent

| Field            | Type            | Default     | Rules                                   |
| ---------------- | --------------- | ----------- | --------------------------------------- |
| `forceMount`     | `boolean`       | `false`     | See the rendering table below (R-146-3) |
| `as` / `asChild` | primitive props | `as: "div"` |                                         |

## State and rendered output

`open` × `disabled` × `forceMount`. The Root always renders with `data-state` and
`data-disabled` (when disabled).

| open  | forceMount | Content in DOM | Content `hidden` | Content `data-force-mount` | `data-state` (all parts) |
| ----- | ---------- | -------------- | ---------------- | -------------------------- | ------------------------ |
| false | false      | **no**         | n/a              | n/a                        | `closed`                 |
| true  | false      | yes            | absent           | absent                     | `open`                   |
| false | true       | yes            | **present**      | `""`                       | `closed`                 |
| true  | true       | yes            | absent           | `""`                       | `open`                   |

Trigger in every state:

- `aria-expanded` = `open`.
- `aria-controls` = `contentId`, even while the content is unmounted.
- Native `button` by default.

When `disabled` is truthy:

- `data-disabled=""` is set on Root, Trigger and Content (when mounted).
- The trigger gets native `disabled`, or `aria-disabled="true"` for a non-button `as`.

## Transitions

```
closed ──trigger activation (not disabled)──▶ open
open   ──trigger activation (not disabled)──▶ closed
any    ──v-model:open written by parent─────▶ that value (controlled)
any    ──trigger activation while disabled──▶ unchanged
any    ──outside click / Escape─────────────▶ unchanged   (D-146-2)
```

When `v-model:open` is bound, each toggle emits `update:open`, and the rendered state
follows the parent's value.
