# Data Model: atlas-vue schema form builder

All entities are in-memory TypeScript/Vue structures; there is no persistence.
Public type shapes are specified in [contracts/form-builder-api.md](./contracts/form-builder-api.md).

## Schema entities (authored by the app)

### FormSchema (R-156-1)

| Field        | Type                                  | Rules                                                                                                    |
| ------------ | ------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `fields`     | `FormItem[]`                          | Required. Field names MUST be unique across the whole form, sections included (values are flat by name). |
| `validateOn` | `"submit" \| "blur" \| "change"`      | Default `"submit"`.                                                                                      |
| `submit`     | `false \| { label?, intent?, size? }` | `false` removes the default button (R-156-11).                                                           |

`FormItem` = `FormField | FormSection | FormArray` (plus existing builder nodes).

### FormField

| Field                             | Type                   | Rules                                                                                               |
| --------------------------------- | ---------------------- | --------------------------------------------------------------------------------------------------- |
| `name`                            | string                 | Required; unique; must not contain `.` (dot is the path separator).                                 |
| `type`                            | string                 | Required; resolved through the registry, which overrides the preset (R-156-2).                      |
| `label`                           | string                 | Required by the spec, used as the labelled field's label (AC-1).                                    |
| `description`                     | string?                | Rendered as field description.                                                                      |
| `default`                         | unknown?               | Seeds the draft value; otherwise the preset's empty value.                                          |
| `props`                           | record?                | Passed to the control.                                                                              |
| `rules`                           | `FieldRules?`          | `required`, `minLength`, `maxLength`, `min`, `max`, `pattern`. `pattern` is ignored when untrusted. |
| `validate`                        | function?              | Trusted only; `(value, values) => string \| undefined \| Promise<…>`.                               |
| `visible`, `disabled`, `required` | `boolean \| Condition` | Evaluated against the draft.                                                                        |

### FormSection

`{ section, description?, fields, visible?, disabled? }` → rendered as `<fieldset>` with `<legend>`. A hidden or disabled section makes every descendant inactive. It contributes no key to values.

### FormArray (opt-in, R-156-12)

| Field                                             | Type                   | Rules                                                                                           |
| ------------------------------------------------- | ---------------------- | ----------------------------------------------------------------------------------------------- |
| `name`, `type: "array"`, `fields`                 |                        | `fields` MUST NOT contain another array (nested arrays are unsupported → skipped with warning). |
| `min`                                             | number?                | Seeds `min` rows when there is no value; Remove disabled at `min`.                              |
| `max`                                             | number?                | Add disabled at `max`.                                                                          |
| `rowKey`                                          | field name \| function | Function only in trusted schemas. Docs require an immutable id field.                           |
| `label`, `description`, `addLabel`, `removeLabel` | string?                | Labels; default to `builder.array.*` locale keys.                                               |
| `visible`, `disabled`                             | condition?             | Apply to the whole array.                                                                       |

Value: `Array<Record<fieldName, value>>`. Rows are plain objects.

## Runtime entities (owned by AtlasFormBuilder)

### Draft (`context.input`)

Flat record `name → value`, or `name → row[]` for arrays. Native shapes per
`FormFieldValues`: `input`/`textarea`/`date`/`time`/`select`/`radio-group` →
`string`; `checkbox`/`switch` → `boolean`; `checkbox-group` → `string[]`.
Initial value (R-156-3): the `modelValue` if it is bound, otherwise field default
(or preset empty value) with `defaultValues` laid over it.

### Active set

Derived from the draft and the conditions: the field paths that are visible and
not disabled. It drives validation (R-156-6) and the `output` projection.

### Field error map

`path → ErrorEntry`, where the path is `name` or `array.index.field`, and
`ErrorEntry = { kind: "rule", key, params } | { kind: "text", message }`.
Rule entries are formatted through the locale at render time (R-156-4).
The form-level error is a separate `ErrorEntry | undefined`.

### Touched / shown state

Per path. When an error is shown, the next edit to that field revalidates
it, whatever `validateOn` is (R-156-5).

### Submit state machine (R-156-7)

```
idle ──submit──▶ validating ──fail──▶ idle (focus first invalid, R-156-9)
                     │
                     └─ok──▶ submitting (busy, announced, further submits blocked)
                                  │
                                  ├─resolved with errors/formError ─▶ idle (errors mapped)
                                  └─resolved / rejected ───────────▶ idle
```

`blocked` (exposed to the `actions` slot) is true while `validating` (async) or `submitting`.

### Row identity (arrays)

`key = rowKey value ?? object identity ?? "<name>:<index>"`. Actions `remove`,
`moveUp` and `moveDown` look up the row by key when they run. If the row no
longer exists, they do nothing.

### Step state (AtlasFormSteps, R-156-13)

| Field     | Rule                                                                                                                                                 |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `steps`   | Ordered groups of field names.                                                                                                                       |
| `current` | Index. Next validates only the current step's active fields; Back does not validate.                                                                 |
| on submit | Whole-form validator and `@submit` run on the last step only.                                                                                        |
| on error  | When any error (validator or server) belongs to a field on another step, `current` moves to that step, then focus goes to the first invalid control. |

## Validation pipeline (per active field, first error wins)

1. Built-in rules in order: `required` → `minLength` → `maxLength` → `min` → `max` → `pattern` (pattern only when trusted).
2. Field `validate` (trusted only).
3. Whole-form Standard Schema validator. Its issues map by path. Issues for fields that already have an error are dropped, and issues with no field go to the form-level error.

## Locale keys added (`builder.*`)

`builder.required`, `builder.minLength` (`{min}`), `builder.maxLength` (`{max}`),
`builder.min` (`{min}`), `builder.max` (`{max}`), `builder.pattern`, `builder.submit`,
`builder.busy`, `builder.array.add`, `builder.array.remove`, `builder.array.moveUp`,
`builder.array.moveDown`, `builder.steps.next`, `builder.steps.back`,
`builder.steps.progress` (`{current}`, `{total}`). The exact list is final once
it is checked against the existing locale type at implementation time.
