# Contract: Field family

Public entry: `packages/libs/atlas-vue/src/components/Field/index.ts`, re-exported
from the package root entry (`atlas-vue`).

## Exports

| Export                                                                 | Kind                      | JSDoc summary                                                                      |
| ---------------------------------------------------------------------- | ------------------------- | ---------------------------------------------------------------------------------- |
| `AtlasFieldRoot`                                                       | component                 | Provides the control id, state and part ids to a field's parts and control.        |
| `AtlasFieldLabel`                                                      | component                 | Labels the field's control.                                                        |
| `AtlasFieldDescription`                                                | component                 | Help text linked to the control while it has text.                                 |
| `AtlasFieldMessage`                                                    | component                 | Message linked to the control while it has text.                                   |
| `AtlasField`                                                           | component                 | Composes the parts from props and slots around a control.                          |
| `useFieldControl`                                                      | function                  | Returns a control's merged id, ARIA attributes and state.                          |
| `FieldRootProps`, `FieldLabelProps`, `FieldProps`, `FieldControlProps` | types                     | Props types.                                                                       |
| `AtlasFormField`                                                       | component, **deprecated** | Alias of `AtlasField` for one minor release (research R-11). Not part of SPEC-142. |

## `AtlasFieldRoot` (R-142-5)

| Prop             | Type                   | Default                                  |
| ---------------- | ---------------------- | ---------------------------------------- |
| `as` / `asChild` | Primitive              | `"div"` / `false`                        |
| `controlId`      | `string \| undefined`  | generated (`useAtlasId`)                 |
| `disabled`       | `boolean \| undefined` | `undefined` (inherit the disabled scope) |
| `invalid`        | `boolean`              | `false`                                  |
| `required`       | `boolean`              | `false`                                  |

Renders `class="atlas-field"`, `data-invalid` and `data-disabled`. Field parts used
outside a root throw an error.

## Parts (R-142-6, D-142-2)

| Part                    | Default tag | Rendered when it has text                                          | Rendered when empty                   |
| ----------------------- | ----------- | ------------------------------------------------------------------ | ------------------------------------- |
| `AtlasFieldLabel`       | `label`     | `id` = label id, `for` = effective control id. Registers `labelId` | No `id`. `labelId` is `undefined`     |
| `AtlasFieldDescription` | `p`         | `id` = description id. Joins `aria-describedby`                    | No `id`. Not referenced               |
| `AtlasFieldMessage`     | `p`         | `id` = message id. Joins `aria-describedby`. `aria-live="polite"`  | No `id`. `data-empty`. Not referenced |

"Has text" is decided at render time from the slot's vnodes. Whitespace-only
text and comments are empty. Element and component children count as content.
A part that goes from empty to filled, or back, links or unlinks itself with
no app code.

## `AtlasField` (R-142-8)

Props: all `AtlasFieldRoot` props plus `label?`, `description?` and `message?` (strings).
Slots: `default` (the control), and `label`, `description` and `message`, which override the
same-named props. Render order: label, control, description, message. The message is
always mounted so that it can announce. The label and description are mounted only
when the prop or slot is given.

## `useFieldControl(props)` (R-142-7)

```ts
function useFieldControl(props: {
  id?: string;
  disabled?: boolean;
  invalid?: boolean;
  required?: boolean;
  "aria-describedby"?: string;
  as?: PrimitiveProps["as"];
}): {
  primitiveElement: Ref; // bind as the control element's ref
  controlAttrs: ComputedRef<{
    id: string | undefined;
    "aria-describedby": string | undefined; // own value, then description, then message
    "aria-invalid": true | undefined;
    "data-invalid": "" | undefined;
    disabled?: true;
    required?: true;
    "aria-required"?: true;
    "aria-disabled"?: true;
    // plus busy/disabled guards from useDisabledControl
  }>;
  disabled: ComputedRef<boolean>;
  invalid: ComputedRef<boolean>;
  required: ComputedRef<boolean>;
  describedBy: ComputedRef<string | undefined>;
  labelId: ComputedRef<string | undefined>;
};
```

Precedence for each flag is the control prop, then the field, then the disabled scope (for
`disabled`), then `false`. A control prop that is `undefined` falls through. An
explicit `false` wins. A control's own `id` becomes the field's effective
control id, so the label's `for` follows it.

These control families consume it: Input, Textarea, Checkbox, Select, Switch and FileUpload.

## Acceptance mapping

| AC       | Covered by                                                                         |
| -------- | ---------------------------------------------------------------------------------- |
| AC-142-3 | Label `for` and `id`, `aria-describedby` order, an empty message is not referenced |
| AC-142-4 | Form `disabled` → control disabled. Control `disabled: false` → enabled            |
| AC-142-5 | axe on valid, invalid, required and disabled fields                                |
