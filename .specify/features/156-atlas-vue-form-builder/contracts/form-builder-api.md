# Contract: `atlas-vue/builder` form builder API

Owner: `packages/libs/atlas-vue` (constitution G-6). Consumers import only from
the `atlas-vue/builder` entry. Every export needs JSDoc, and no export may use `any`.

## Exports added to `atlas-vue/builder`

| Export                  | Kind                                                                                                                                                                                                                                      | Module                       | Tree-shaking guarantee                                       |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------ |
| `AtlasFormBuilder`      | component                                                                                                                                                                                                                                 | `FormBuilder.ts`             | Must not pull in `formArray` or `AtlasFormSteps` (R-156-15). |
| `defineForm`            | function (identity, typed)                                                                                                                                                                                                                | `define.ts` / `formTypes.ts` | Pure.                                                        |
| `FormValues<S>`         | type                                                                                                                                                                                                                                      | `formTypes.ts`               | Type only.                                                   |
| `formArray`             | registry entry for key `array`                                                                                                                                                                                                            | `formArray.ts`               | Opt-in.                                                      |
| `AtlasFormSteps`        | component                                                                                                                                                                                                                                 | `FormStepsWrapper.ts`        | Opt-in.                                                      |
| supporting types        | `FormSchema`, `FormItem`, `FormFieldDef`, `FormSectionDef`, `FormArrayDef`, `FormSubmitContext`, `FormSubmitResult`, `FormBuilderExpose`, `FormBuilderProps`, `FormBuilderSlots`, `FieldRules`, `StandardSchemaV1`, `InferStandardOutput` |                              | Types only.                                                  |
| `builder.*` locale keys | locale messages                                                                                                                                                                                                                           | locale package               | —                                                            |

## `defineForm(schema)`

Returns `schema` unchanged, with literal types preserved. `FormValues<typeof schema>`
maps every field name, including fields nested in sections, to its preset value
type (see the data model). An array maps to `FormValues<row>[]`. An unknown type
maps to `unknown`.

## `<AtlasFormBuilder>`

### Props

| Prop                          | Type                     | Notes                                                           |
| ----------------------------- | ------------------------ | --------------------------------------------------------------- |
| `schema`                      | `FormSchema`             | Required.                                                       |
| `modelValue` / `v-model`      | `FormValues<S>`          | Controlled draft (R-156-3).                                     |
| `defaultValues`               | `Partial<FormValues<S>>` | Laid over the field defaults.                                   |
| `validator`                   | `StandardSchemaV1`       | Optional whole-form validator.                                  |
| `untrusted`                   | boolean                  | Ignores `validate`, `pattern` and function `rowKey` (R-156-14). |
| `components`, `allow`         | registry                 | Per-instance overrides; they win over the preset (R-156-2).     |
| other `AtlasForm` props/attrs |                          | Passed through, e.g. `aria-label`.                              |

### Events

| Event               | Payload                                                                                                                                                                                                                               |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `update:modelValue` | full draft                                                                                                                                                                                                                            |
| `submit`            | `(output, { input, event, formData, setErrors })`. `output` is the active values, or the validator's parsed output when there is a validator. May return `void`, `{ errors?, formError? }` or a promise of either (R-156-7, R-156-8). |

### Error paths

`errors` keys and Standard Schema issue paths use dot notation: `email`,
`contacts.1.email`. Issue path segments may be `PropertyKey` or `{ key }`. An
issue with an empty or unmatched path becomes the form-level error.

### Exposed via template ref (R-156-10)

```ts
validate(): Promise<{ ok: boolean; output: unknown }>
validateField(name: string): Promise<boolean>
reset(values?: Partial<FormValues<S>>): void
setErrors(fieldErrors: Record<string, string>, formError?: string): void
clearErrors(name?: string): void
append(name: string, row?: Record<string, unknown>): void   // no-op past max
remove(name: string, index: number): void                    // no-op at min
move(name: string, from: number, to: number): void
```

### Slots (R-156-11)

| Slot                   | Scope                                                                                     |
| ---------------------- | ----------------------------------------------------------------------------------------- |
| `header`, `footer`     | none                                                                                      |
| `actions`              | `{ busy, blocked, reset, values }`; replaces the default submit area                      |
| `field-<name>`         | control scope + `message`; replaces the whole field                                       |
| `control-<name>`       | `{ field, props, value, update, invalid, disabled, required }`; replaces only the control |
| `row-<name>`           | `{ index, key, remove, moveUp, moveDown, canRemove, canMoveUp, canMoveDown }`             |
| `array-actions-<name>` | `{ append, canAppend }`                                                                   |

### Rendered accessibility contract

- Each field is an `AtlasField` with a programmatic label, description and error
  (`aria-invalid`, `aria-describedby`).
- Sections render as `<fieldset>` + `<legend>`.
- While submitting, the form has `aria-busy="true"` and the busy state is announced.
- A form-level error renders in a live region.
- On a failed submit, focus goes to the first invalid control (R-156-9).

## `formArray` (R-156-12)

Register it with `provideAtlasBuilder({ components: { array: formArray } })` or
with the per-instance `components={ array: formArray }`. Without it, every
`type: "array"` field is skipped and a dev warning is logged. It renders Add,
Remove, Move up and Move down buttons with localized labels, and the buttons are
disabled at `min`/`max` and at the ends of the list.

## `<AtlasFormSteps>` (R-156-13)

Wraps one `AtlasFormBuilder`. Its props define the steps: ordered groups of field
names with step titles. It shows Back/Next and only shows Submit on the last step.
Next validates the current step's active fields, and errors on another step move
`current` to that step. It exposes the current step and `next()`/`back()`/`goTo(i)`
(`FormStepsExpose`).
