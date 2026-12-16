# SPEC-156: atlas-vue schema form builder

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Assumes  | The `atlas-vue` package builds; entry `atlas-vue/builder` with the component registry (`allow`, per-instance `components`, `provideAtlasBuilder`, app registry), JSON conditions and the schema safety rules; `AtlasForm`, `AtlasField`, `AtlasInput`, `AtlasInputTextarea`, `AtlasInputDate`, `AtlasInputTime`, `AtlasSelect`, `AtlasCheckbox`, `AtlasSwitch`, `AtlasRadioGroupRoot` and the checkbox group exported from the root entry; `useLocale` from `@atlas-vue/locale`; a Standard Schema type definition |
| Delivers | In entry `atlas-vue/builder`: `AtlasFormBuilder`, `defineForm`, `FormValues`, `formArray`, `AtlasFormSteps`, and the `builder.*` locale keys                                                                                                                                                                                                                                                                                                                                                                       |

## Context

Many forms are lists of fields with labels, rules and a submit button. The
**form builder** renders such a form from a schema, validates it, and calls
the app's submit handler with clean values. It is built from the library's
own form controls, so a generated form looks and behaves exactly like a
hand-written one.

Validation has three layers, first error per field wins: built-in rules
(`required`, `minLength`, `pattern`…), per-field `validate` callbacks in
trusted schemas, and an optional whole-form validator in the Standard
Schema format, which Zod, Valibot and ArkType all implement.

## Goals

- A typed `defineForm` whose values type follows the schema.
- Conditional fields that are hidden, disabled or required by state.
- Server errors shown next to fields.
- Repeating rows and multi-step forms, loaded only when used.

## Out of scope

- Rendering non-form schemas.
- Sending data: the app's submit handler does that.
- A dependency on any validation library.

## Requirements

| ID       | Requirement                                                                                                                                                                                                                                                                                                                                                                              |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-156-1  | A form schema MUST be `{ fields, validateOn?, submit? }`. A field MUST have `name`, `type`, `label` and MAY have `description`, `default`, `props`, `rules`, `validate` (trusted only), `visible`, `disabled` and `required` (boolean or condition). A `{ section, description?, fields, visible?, disabled? }` item MUST group fields in a `fieldset`; values stay keyed by field name. |
| R-156-2  | The built-in preset MUST map `input`, `textarea`, `date`, `time`, `select`, `checkbox`, `switch`, `radio-group` and `checkbox-group` to the library's controls. Registry overrides MUST win over the preset.                                                                                                                                                                             |
| R-156-3  | Values MUST be controlled with `v-model` or seeded from field defaults (or the preset's empty value) with `defaultValues` on top.                                                                                                                                                                                                                                                        |
| R-156-4  | Built-in rules MUST be `required`, `minLength`, `maxLength`, `min`, `max` and `pattern`, with messages from locale keys `builder.<rule>` and parameter substitution (`{min}`). A live locale change MUST update shown messages.                                                                                                                                                          |
| R-156-5  | `validateOn` MUST be `submit` (default), `blur` or `change`. After a field shows an error, editing it MUST revalidate that field.                                                                                                                                                                                                                                                        |
| R-156-6  | Hidden and disabled fields MUST be left out of validation and of the submitted values; the raw draft MUST stay available as `context.input`.                                                                                                                                                                                                                                             |
| R-156-7  | `@submit` MUST receive `(output, { input, event, formData, setErrors })`, where `output` is the active values or the validator's parsed output. A returned or validator promise MUST be tracked: busy, announced, and blocking a second submit.                                                                                                                                          |
| R-156-8  | A submit handler MAY return `{ errors, formError }` or call `setErrors`. Issue paths MUST map to fields (`contacts.1.email` for rows); an issue with no field MUST show at form level.                                                                                                                                                                                                   |
| R-156-9  | On a failed submit, focus MUST move to the first invalid control.                                                                                                                                                                                                                                                                                                                        |
| R-156-10 | A template ref MUST expose `validate()`, `validateField(name)`, `reset(values?)`, `setErrors()`, `append`, `remove` and `move`.                                                                                                                                                                                                                                                          |
| R-156-11 | Slots MUST be `header`, `footer`, `actions` (`busy`, `blocked`, `reset`, `values`), `field-<name>`, `control-<name>`, `row-<name>` and `array-actions-<name>`. `submit: false` MUST remove the default button.                                                                                                                                                                           |
| R-156-12 | `formArray` MUST be opt-in, registered under key `array`. Rows MUST be plain objects with Add, Remove, Move up and Move down controls; `min` seeds and limits removal, `max` limits adding; `rowKey` (a field name, or a function in trusted schemas) keeps rows stable. Without registration an array field MUST be skipped with a warning. Nested arrays MUST NOT be supported.        |
| R-156-13 | `AtlasFormSteps` MUST split a form into steps: Next validates the current step's active fields; the whole-form validator and `@submit` run on the last step only; an error for a field on another step MUST move to that step.                                                                                                                                                           |
| R-156-14 | In untrusted schemas, field `validate` callbacks and `pattern` MUST be ignored; validation then comes only from built-in rules and the app's validator.                                                                                                                                                                                                                                  |
| R-156-15 | Importing `AtlasFormBuilder` alone MUST NOT include `formArray` or `AtlasFormSteps` code in the app bundle.                                                                                                                                                                                                                                                                              |

## Design

```ts
const schema = defineForm({
  fields: [
    {
      section: "Team",
      fields: [
        {
          name: "email",
          type: "input",
          label: "Work email",
          required: true,
          props: { type: "email" },
        },
        {
          name: "seats",
          type: "input",
          label: "Seats",
          default: "1",
          rules: { min: 1 },
          props: { type: "number" },
        },
      ],
    },
  ],
  submit: { label: "Save team" },
});
const validator = z.object({
  email: z.string().email(),
  seats: z.coerce.number().int().min(1),
});
```

```vue
<AtlasFormBuilder
  v-model="draft"
  :schema="schema"
  :validator="validator"
  aria-label="Team settings"
  @submit="save"
/>
```

> **D-156-1** Standard Schema, not a bundled validator. _Reason:_ apps pick
> their own library and version; atlas-vue adds no validation dependency.

> **D-156-2** Hidden fields are not submitted. _Reason:_ the user cannot see
> or correct them, so their values must not decide the outcome.

> **D-156-3** Arrays and steps are separate imports. _Reason:_ most forms
> need neither, so they do not pay for them.

> **D-156-4** Draft values stay strings, as native inputs give them.
> _Reason:_ parsing belongs to the validator, which returns typed output.

## Acceptance criteria

| ID       | Check                                                                                                                                       | How it runs                                  |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| AC-156-1 | Each preset type renders its control inside a labelled field                                                                                | `npm run test` in `packages/libs/atlas-vue/` |
| AC-156-2 | Built-in rules, field callbacks and a Standard Schema validator combine, first error per field wins, with Zod, Valibot and ArkType fixtures | component tests                              |
| AC-156-3 | Hidden and disabled fields are not validated or submitted                                                                                   | component tests                              |
| AC-156-4 | A pending submit blocks a second; returned server errors show on fields and at form level                                                   | component tests                              |
| AC-156-5 | Rows add, remove and move within `min`/`max` and keep focus with `rowKey`                                                                   | component tests                              |
| AC-156-6 | Steps block Next on errors and jump to the step of a server error                                                                           | component tests                              |
| AC-156-7 | Untrusted schemas ignore `validate` and `pattern`                                                                                           | unit tests                                   |
| AC-156-8 | A bundle importing only `AtlasFormBuilder` has no array or steps code                                                                       | bundle test after build                      |
| AC-156-9 | Accessibility checks pass for a valid form, an invalid form, rows and steps                                                                 | component tests with accessibility checks    |

## Risks

| Risk                                        | Mitigation                                      |
| ------------------------------------------- | ----------------------------------------------- |
| Client validation mistaken for security     | Docs require the same validation on the server. |
| Editable fields used as `rowKey` drop focus | Docs require an immutable id field.             |
