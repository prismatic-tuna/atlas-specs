# Schema-driven screens and forms

[UI library](README.md) / Schema-driven screens and forms

A schema can select registered controls and supply data. A schema from an untrusted source must never introduce executable code or read inherited properties.

[Schema builder](#schema-builder) · [Schema form builder](#schema-form-builder)

## Schema builder

Schema resolution must restrict lookup to authorized own keys and reject unsafe content.

- A node must be `{ type, key?, props?, children?, slots?, if?, bind?, on? }`. `children` fills the default slot. `slots` maps slot names to child arrays. Strings in children render as text. A schema may be one node or an array.
- Check `type` against the `allow` list first and skip disallowed keys. Search the instance’s `components`, then the nearest `provideAtlasBuilder`, then the app registry installed with `installBuilder`. An unknown key must skip the node, warn once in development, and render the `#fallback="{ node }"` slot when given.
- Registry lookups must use own keys only, so `__proto__`, `constructor` and inherited names never resolve.
- State must be controlled with `v-model:state` or seeded with `defaultState`. `bind: "a.b"` must bind `modelValue` to that path. `bind: { open: "a.b" }` must bind named models. Updates must write by path without mutating shared objects.
- `on: { click: "save" }` must call the named action from `actions` with `{ state, update, args, node }`. An unknown action name must warn once and do nothing.
- `if` must accept a boolean or a JSON condition using `eq`, `ne`, `in`, `gt`, `gte`, `lt`, `lte`, `filled`, `empty`, `all`, `any`, `not`. Ordered comparisons must be false for non-numbers. A malformed condition must be false. Trusted schemas may use a function of state.
- Every mode must drop props named `innerHTML`, `outerHTML`, `srcdoc`, `is`, `key`, `constructor` or `prototype` (any case), any prop starting with `on` or `ref`, and any prop name that is not a plain identifier. URL props (`href`, `src`, `action`, `formaction`, `poster`, `ping`, `xlink:href`) must keep only `http`, `https`, `mailto` and `tel` URLs (relative URLs resolve as `https`). Paths containing `__proto__`, `prototype` or `constructor` must be rejected.
- With `untrusted`, the builder must also strip `as`, `asChild`, `style` and function-valued props, and reject function conditions.
- Limit rendering to depth 32 and 2,000 nodes. Limit conditions to depth 16 and 2,000 terms. A schema past a bound must stop rendering there and warn once. A condition past a bound must be false.
- Keyed nodes must offer a `#node-<key>="{ node, state, update, children }"` slot that replaces that node, where `children()` renders its planned children.
- `defineRegistry` and `defineSchema` must be identity functions that give TypeScript checking of node types and props against the registry. They must not validate at runtime.
- Rendering must be deterministic for the same schema, state and registry, so server and client render the same output.

**Acceptance checks**

- Resolution order and `allow` are honoured. Prototype keys never resolve.
- `bind` reads and writes by path. `on` calls the named action.
- Each supported operator is exercised. Malformed conditions and ordered comparisons with nonnumeric operands evaluate to false.
- Each blocked prop, URL scheme and path is removed in both modes. Untrusted mode also strips `as`, `asChild`, `style` and functions.
- A schema past depth or node limits stops rendering and warns.
- A wrong prop type in `defineSchema` fails type checking.
- Server-rendered output hydrates without mismatch.
- The builder entry stays inside its size budget.
- When a schema names constructor and the registry only inherits that key, no component is resolved or instantiated.

## Schema form builder

Generated forms must enforce validation and prevent concurrent submission while preserving controlled values.

- A form schema must be `{ fields, validateOn?, submit? }`. A field must have `name`, `type`, `label` and may have `description`, `default`, `props`, `rules`, `validate` (trusted only), `visible`, `disabled` and `required` (boolean or condition). A `{ section, description?, fields, visible?, disabled? }` item must group fields in a `fieldset`. Values stay keyed by field name.
- The built-in preset must map `input`, `textarea`, `date`, `time`, `select`, `checkbox`, `switch`, `radio-group` and `checkbox-group` to the library's controls. Registry overrides must win over the preset.
- Values must be controlled with `v-model` or seeded from field defaults (or the preset's empty value) with `defaultValues` on top.
- Built-in rules must be `required`, `minLength`, `maxLength`, `min`, `max` and `pattern`, with messages from locale keys `builder.<rule>` and parameter substitution (`{min}`). A live locale change must update shown messages.
- `validateOn` must be `submit` (default), `blur` or `change`. After a field shows an error, editing it must revalidate that field.
- Hidden and disabled fields must be left out of validation and of the submitted values. The raw draft must stay available as `context.input`.
- `@submit` must receive `(output, { input, event, formData, setErrors })`, where `output` is the active values or the validator's parsed output. Track promises from validators and handlers. Announce the busy state and block a second submission.
- A submit handler may return `{ errors, formError }` or call `setErrors`. Issue paths must map to fields (`contacts.1.email` for rows). An issue with no field must show at form level.
- On a failed submit, focus must move to the first invalid control.
- A template ref must expose `validate()`, `validateField(name)`, `reset(values?)`, `setErrors()`, `append`, `remove` and `move`.
- Slots must be `header`, `footer`, `actions` (`busy`, `blocked`, `reset`, `values`), `field-<name>`, `control-<name>`, `row-<name>` and `array-actions-<name>`. `submit: false` must remove the default button.
- `formArray` must be opt-in, registered under key `array`. Rows must be plain objects with Add, Remove, Move up and Move down controls. `min` seeds and limits removal, `max` limits adding. `rowKey` (a field name, or a function in trusted schemas) keeps rows stable. Without registration an array field must be skipped with a warning. Nested arrays must not be supported.
- `AtlasFormSteps` must split a form into steps. Next validates the current step's active fields. The whole-form validator and `@submit` run on the last step only. An error for a field on another step must move to that step.
- In untrusted schemas, field `validate` callbacks and `pattern` must be ignored. Validation then comes only from built-in rules and the app's validator.
- Importing `AtlasFormBuilder` alone must not include `formArray` or `AtlasFormSteps` code in the app bundle.
- The form builder must report `builder.required` for an empty string in a required field.

**Acceptance checks**

- Each preset type renders its control inside a labelled field.
- Built-in rules, field callbacks and a Standard Schema validator combine, first error per field wins, with Zod, Valibot and ArkType fixtures.
- Hidden and disabled fields are not validated or submitted.
- A pending submit blocks a second. Returned server errors show on fields and at form level.
- Rows add, remove and move within `min`/`max` and keep focus with `rowKey`.
- Steps block Next on errors and jump to the step of a server error.
- Untrusted schemas ignore `validate` and `pattern`.
- A bundle importing only `AtlasFormBuilder` has no array or steps code.
- Accessibility checks pass for a valid form, an invalid form, rows and steps.
- When the user submits twice before the first request settles, only one submit handler runs.
- Given a required field, when the input is an empty string, the result identifies builder.required.
