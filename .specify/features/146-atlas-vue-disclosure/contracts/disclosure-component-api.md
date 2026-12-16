# Contract: Disclosure component API

The public UI contract of the Disclosure family, exported from the `atlas-vue` root
entry. The owner is `packages/libs/atlas-vue/src/components/Disclosure/` with types in
`src/types/disclosure.ts` (G-6). State semantics are in
[../data-model.md](../data-model.md).

## Exports

| Export                                          | Kind                                                |
| ----------------------------------------------- | --------------------------------------------------- |
| `AtlasDisclosureRoot`                           | component                                           |
| `AtlasDisclosureTrigger`                        | component                                           |
| `AtlasDisclosureContent`                        | component                                           |
| `DisclosureRootProps`, `DisclosureContentProps` | types (also from `@atlas-vue/types`)                |
| `injectDisclosureRootContext`                   | composable, existing export, kept for compatibility |

Every export carries JSDoc.

## `AtlasDisclosureRoot`

| Prop / model     | Type                   | Default                    |
| ---------------- | ---------------------- | -------------------------- |
| `v-model:open`   | `boolean \| undefined` | `undefined` (uncontrolled) |
| `defaultOpen`    | `boolean`              | `false`, read once         |
| `disabled`       | `boolean \| undefined` | `undefined`                |
| `contentId`      | `string`               | generated                  |
| `as` / `asChild` | primitive              | `"div"` / `false`          |

- **Emits**: `update:open`
- **Default slot props**: `{ open: boolean, close: () => void }`
- **Rendered attributes**: `class="atlas-disclosure-root"`, `data-state="open|closed"`,
  and `data-disabled` when disabled
- **Not provided**: dismissal on outside click or Escape (D-146-2)

## `AtlasDisclosureTrigger`

| Prop             | Type      | Default              |
| ---------------- | --------- | -------------------- |
| `as` / `asChild` | primitive | `"button"` / `false` |

- **Rendered attributes**:
  - `class="atlas-disclosure-trigger"`
  - `aria-expanded="true|false"`
  - `aria-controls="<contentId>"`
  - `data-state`
  - `data-disabled` and native `disabled` when disabled; `aria-disabled` instead when
    rendered as a non-button
- **Behaviour**: Activation (click, or Enter/Space on the native button) toggles `open`
  unless disabled.

## `AtlasDisclosureContent`

| Prop             | Type      | Default           |
| ---------------- | --------- | ----------------- |
| `forceMount`     | `boolean` | `false`           |
| `as` / `asChild` | primitive | `"div"` / `false` |

- **Rendered attributes**:
  - `id="<contentId>"`, `class="atlas-disclosure-content"`
  - `data-state`
  - `data-disabled` when disabled
  - `data-force-mount` when `forceMount`
  - `hidden` when `forceMount` and closed
- **Mounting**: unmounted while closed unless `forceMount`.
- **Attribute passthrough**: `inheritAttrs: false`. Attributes go to the primitive.

## CSS hooks

`src/components/Disclosure/disclosure.css`, `@layer components`. Styling keys only on the
classes above and on `[data-state]`, `[data-disabled]` and `[data-force-mount]`.
Consumers that animate force-mounted content key on `data-state`. They MUST NOT rely on
the content staying visible while closed.

## Breaking change versus the current release

- `forceMount` no longer suppresses `hidden`.
- Closed, non-forced content is no longer in the DOM.
- Root no longer closes on outside click or Escape.

Record all three in `docs/components/Disclosure.md` change history.
