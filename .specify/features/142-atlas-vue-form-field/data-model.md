# Data Model: atlas-vue Form and Field (SPEC-142)

There is no persisted data. The entities below are runtime state and the
provide/inject contexts. Type names refer to `packages/libs/atlas-vue/src/types/`.

## FormState (inside `AtlasForm`)

| Field      | Type                                             | Source                           | Rule                                                                       |
| ---------- | ------------------------------------------------ | -------------------------------- | -------------------------------------------------------------------------- |
| `busy`     | `Readonly<Ref<boolean>>`                         | `useBusyScope`                   | `busy` prop is true **or** at least one tracked promise is pending         |
| `blocked`  | `Readonly<Ref<boolean>>`                         | `useBusyScope`                   | `busy`, or a parent busy scope is blocked                                  |
| `track`    | `<T extends PromiseLike<unknown>>(work: T) => T` | `useBusyScope`                   | Counts `work` until it settles. Does nothing after unmount                 |
| `disabled` | `Readonly<Ref<boolean>>`                         | `disabled` prop, default `false` | Provided as a disabled scope through `provideDisabledScope` (research R-2) |

**Context**: `FormContext = { busy, blocked, track, disabled }`, read by
`useForm()`. The default slot gets `{ busy, blocked, track }` (R-142-4).

### Submission state transitions

```
                 submit event
                      │
       blocked || disabled ? ──yes──► preventDefault, ignore        (R-142-3)
                      │ no
           onSubmit given ? ──no──► native submission proceeds      (R-142-2)
                      │ yes
              preventDefault
       result = onSubmit(event, new FormData(form, submitter))
                      │
       result is PromiseLike ? ──no──► idle
                      │ yes
              track(result) ──► busy=true ──settle──► busy=false
                                   │                      │
                     announce busyLabel after       announce doneLabel if set,
                     showDelay (≥ minDuration)      start was announced, fulfilled
```

## FieldRootState (inside `AtlasFieldRoot`)

| Field                        | Type                                                         | Rule                                                                                                        |
| ---------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| `controlId`                  | prop `string \| undefined`                                   | Root-level id override                                                                                      |
| `generatedId`                | `string`                                                     | `useAtlasId("field-control")`, stable per instance                                                          |
| `controlIdOverride`          | `Ref<string \| undefined>`                                   | Set by `useFieldControl` when the control passes its own `id`. Cleared on unmount                           |
| `id` (effective)             | `Readonly<Ref<string>>`                                      | `controlIdOverride ?? controlId ?? generatedId` (R-142-5, research R-7)                                     |
| `labelId`                    | `string`                                                     | Derived `${id}-label` unless the label passes its own `id`                                                  |
| `descriptionId`, `messageId` | `string`                                                     | Generated once per root                                                                                     |
| `registry`                   | `{ label: boolean; description: boolean; message: boolean }` | Each flag is true only while that part renders text (R-142-6)                                               |
| `describedBy`                | `Readonly<Ref<string \| undefined>>`                         | `[registry.description && descriptionId, registry.message && messageId]` joined with spaces, or `undefined` |
| `disabled`                   | `Readonly<Ref<boolean \| undefined>>`                        | Root prop. `undefined` means inherit                                                                        |
| `invalid`, `required`        | `Readonly<Ref<boolean>>`                                     | Root props, default `false`                                                                                 |

**Context** (`FieldContext`, consumed by `useFieldControl` and the parts):
`{ id, labelId, describedBy, disabled, invalid, required, setControlId, register }`.
`labelId` is `undefined` unless `registry.label` is true.

### Part registration transitions (each of label, description and message)

```
render ─► hasText(vnodes)?
            ├─ true  & registry[part] false ─► registry[part]=true  ─► control re-renders with id
            ├─ false & registry[part] true  ─► registry[part]=false ─► id removed from aria-describedby
            └─ unchanged                     ─► no write
unmount ─► registry[part]=false
```

`hasText`: Comment nodes are ignored. Text nodes count when `trim() !== ""`.
Fragment and array children are walked recursively. Element and component
vnodes count as content (research R-5).

## FieldControlBinding (returned by `useFieldControl(props)`)

Control inputs (`FieldControlProps`): `id?`, `disabled?`, `invalid?`,
`required?`, `"aria-describedby"?`, `as?`.

| Output             | Rule (control prop `undefined` means fall through)                                                                      |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| `id`               | `props.id ?? field.id` (and registers `props.id` with the root)                                                         |
| `aria-describedby` | `[props["aria-describedby"], field.describedBy]` joined, or `undefined` (R-142-7 order)                                 |
| `aria-invalid`     | `true` when `props.invalid ?? field.invalid ?? false`, else absent                                                      |
| `required`         | `props.required ?? field.required ?? false`. Native `required` on input, textarea and select, otherwise `aria-required` |
| `disabled`         | `props.disabled ?? field.disabled ?? disabledScope ?? false` (AC-142-4)                                                 |
| `labelId`          | `field.labelId` (for `aria-labelledby` on custom controls)                                                              |

Outside a field, the control's own props pass through unchanged, and the disabled
scope still applies.

## AtlasField composition (R-142-8)

| Prop                                                            | Slot override  | Renders                                                          |
| --------------------------------------------------------------- | -------------- | ---------------------------------------------------------------- |
| `label`                                                         | `#label`       | `AtlasFieldLabel` only when the prop or slot is given            |
| (none)                                                          | default        | The control                                                      |
| `description`                                                   | `#description` | `AtlasFieldDescription` only when the prop or slot is given      |
| `message`                                                       | `#message`     | `AtlasFieldMessage` always. Its emptiness check controls linking |
| `controlId`, `disabled`, `invalid`, `required`, `as`, `asChild` | (none)         | Forwarded to `AtlasFieldRoot`                                    |

## Relationships

```
AtlasBusyScope? (parent) ──blocks──► AtlasForm ──provides──► FormContext ◄── useForm()
                                        │ provides disabled scope
                                        ▼
                                   AtlasFieldRoot ──provides──► FieldContext ◄── useFieldControl() ◄── Input/Select/…
                                        ├── AtlasFieldLabel        (registers label)
                                        ├── AtlasFieldDescription  (registers description)
                                        └── AtlasFieldMessage      (registers message)
```

A field does not need a form (D-142-3). A form may hold content that is not a
field.
