# Vue Builders Specification

## Purpose

Render typed forms and schemas within explicit trust and resource limits.

## Contract

### Rules 155

**Schema builder** · [Acceptance](#requirement-155-schema-builder)

**Scope** — Entry `atlas-vue/builder` with `AtlasBuilder`, `defineRegistry`, `defineSchema`, `provideAtlasBuilder`, the condition evaluator and types `BuilderNode`, `BuilderActions`, `Condition`; internal alias `@atlas-vue/registry` with `installBuilder` and `useBuilderRegistry`

**Prerequisites** — The `atlas-vue` package builds with a way to add a public entry and per-entry size budgets; `warnOnce` and `isDev` from `@atlas-vue/utils`

- **R-155-1** A node MUST be `{ type, key?, props?, children?, slots?, if?, bind?, on? }`. `children` fills the default slot; `slots` maps slot names to child arrays; strings in children render as text. A schema MAY be one node or an array.
- **R-155-2** `type` MUST resolve in this order: the `allow` list (a key outside it is skipped), the instance's `components`, the nearest `provideAtlasBuilder`, the app registry installed with `installBuilder`. An unknown key MUST skip the node, warn once in development, and render the `#fallback="{ node }"` slot when given.
- **R-155-3** Registry lookups MUST use own keys only, so `__proto__`, `constructor` and inherited names never resolve.
- **R-155-4** State MUST be controlled with `v-model:state` or seeded with `defaultState`. `bind: "a.b"` MUST bind `modelValue` to that path; `bind: { open: "a.b" }` MUST bind named models. Updates MUST write by path without mutating shared objects.
- **R-155-5** `on: { click: "save" }` MUST call the named action from `actions` with `{ state, update, args, node }`. An unknown action name MUST warn once and do nothing.
- **R-155-6** `if` MUST accept a boolean or a JSON condition: `eq`, `ne`, `in`, `gt`, `gte`, `lt`, `lte`, `filled`, `empty`, `all`, `any`, `not`. Ordered comparisons MUST be false for non-numbers. A malformed condition MUST be false. Trusted schemas MAY use a function of state.
- **R-155-7** Every mode MUST drop props named `innerHTML`, `outerHTML`, `srcdoc`, `is`, `key`, `constructor` or `prototype` (any case), any prop starting with `on` or `ref`, and any prop name that is not a plain identifier. URL props (`href`, `src`, `action`, `formaction`, `poster`, `ping`, `xlink:href`) MUST keep only `http`, `https`, `mailto` and `tel` URLs (relative URLs resolve as `https`). Paths containing `__proto__`, `prototype` or `constructor` MUST be rejected.
- **R-155-8** With `untrusted`, the builder MUST also strip `as`, `asChild`, `style` and function-valued props, and reject function conditions.
- **R-155-9** Traversal MUST be bounded: rendering at depth 32 and 2,000 nodes, conditions at depth 16 and 2,000 terms. A schema past a bound MUST stop rendering there and warn once; a condition past a bound MUST be false.
- **R-155-10** Keyed nodes MUST offer a `#node-<key>="{ node, state, update, children }"` slot that replaces that node, where `children()` renders its planned children.
- **R-155-11** `defineRegistry` and `defineSchema` MUST be identity functions that give TypeScript checking of node types and props against the registry; they MUST NOT validate at runtime.
- **R-155-12** Rendering MUST be deterministic for the same schema, state and registry, so server and client render the same output.

### Rules 156

**Schema form builder** · [Acceptance](#requirement-156-schema-form-builder)

**Scope** — In entry `atlas-vue/builder`: `AtlasFormBuilder`, `defineForm`, `FormValues`, `formArray`, `AtlasFormSteps`, and the `builder.*` locale keys

**Prerequisites** — The `atlas-vue` package builds; entry `atlas-vue/builder` with the component registry (`allow`, per-instance `components`, `provideAtlasBuilder`, app registry), JSON conditions and the schema safety rules; `AtlasForm`, `AtlasField`, `AtlasInput`, `AtlasInputTextarea`, `AtlasInputDate`, `AtlasInputTime`, `AtlasSelect`, `AtlasCheckbox`, `AtlasSwitch`, `AtlasRadioGroupRoot` and the checkbox group exported from the root entry; `useLocale` from `@atlas-vue/locale`; a Standard Schema type definition

- **R-156-1** A form schema MUST be `{ fields, validateOn?, submit? }`. A field MUST have `name`, `type`, `label` and MAY have `description`, `default`, `props`, `rules`, `validate` (trusted only), `visible`, `disabled` and `required` (boolean or condition). A `{ section, description?, fields, visible?, disabled? }` item MUST group fields in a `fieldset`; values stay keyed by field name.
- **R-156-2** The built-in preset MUST map `input`, `textarea`, `date`, `time`, `select`, `checkbox`, `switch`, `radio-group` and `checkbox-group` to the library's controls. Registry overrides MUST win over the preset.
- **R-156-3** Values MUST be controlled with `v-model` or seeded from field defaults (or the preset's empty value) with `defaultValues` on top.
- **R-156-4** Built-in rules MUST be `required`, `minLength`, `maxLength`, `min`, `max` and `pattern`, with messages from locale keys `builder.<rule>` and parameter substitution (`{min}`). A live locale change MUST update shown messages.
- **R-156-5** `validateOn` MUST be `submit` (default), `blur` or `change`. After a field shows an error, editing it MUST revalidate that field.
- **R-156-6** Hidden and disabled fields MUST be left out of validation and of the submitted values; the raw draft MUST stay available as `context.input`.
- **R-156-7** `@submit` MUST receive `(output, { input, event, formData, setErrors })`, where `output` is the active values or the validator's parsed output. A returned or validator promise MUST be tracked: busy, announced, and blocking a second submit.
- **R-156-8** A submit handler MAY return `{ errors, formError }` or call `setErrors`. Issue paths MUST map to fields (`contacts.1.email` for rows); an issue with no field MUST show at form level.
- **R-156-9** On a failed submit, focus MUST move to the first invalid control.
- **R-156-10** A template ref MUST expose `validate()`, `validateField(name)`, `reset(values?)`, `setErrors()`, `append`, `remove` and `move`.
- **R-156-11** Slots MUST be `header`, `footer`, `actions` (`busy`, `blocked`, `reset`, `values`), `field-<name>`, `control-<name>`, `row-<name>` and `array-actions-<name>`. `submit: false` MUST remove the default button.
- **R-156-12** `formArray` MUST be opt-in, registered under key `array`. Rows MUST be plain objects with Add, Remove, Move up and Move down controls; `min` seeds and limits removal, `max` limits adding; `rowKey` (a field name, or a function in trusted schemas) keeps rows stable. Without registration an array field MUST be skipped with a warning. Nested arrays MUST NOT be supported.
- **R-156-13** `AtlasFormSteps` MUST split a form into steps: Next validates the current step's active fields; the whole-form validator and `@submit` run on the last step only; an error for a field on another step MUST move to that step.
- **R-156-14** In untrusted schemas, field `validate` callbacks and `pattern` MUST be ignored; validation then comes only from built-in rules and the app's validator.
- **R-156-15** Importing `AtlasFormBuilder` alone MUST NOT include `formArray` or `AtlasFormSteps` code in the app bundle.
- **REQ-UI-001** The form builder SHALL report `builder.required` for an empty string in a required field.

## Requirements

### Requirement: 155 Schema builder

Schema resolution MUST restrict lookup to authorized own keys and reject unsafe content.

Apply [the Schema builder rules](#rules-155).

#### Scenario: AC-155-1 — A schema resolves a component

- **WHEN** a schema resolves a component
- **THEN** Resolution order and `allow` are honoured; prototype keys never resolve.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-155-2 — A binding references a nested path

- **WHEN** a binding references a nested path
- **THEN** `bind` reads and writes by path; `on` calls the named action.

_Verification_ — component tests

#### Scenario: AC-155-3 — A condition is evaluated

- **WHEN** a condition is evaluated
- **THEN** Each supported operator is exercised. Malformed conditions and ordered comparisons with nonnumeric operands evaluate to false.

_Verification_ — unit tests

#### Scenario: AC-155-4 — An untrusted schema supplies unsafe content

- **WHEN** an untrusted schema supplies unsafe content
- **THEN** Each blocked prop, URL scheme and path is removed in both modes; untrusted mode also strips `as`, `asChild`, `style` and functions.

_Verification_ — unit tests

#### Scenario: AC-155-5 — A schema exceeds its limits

- **WHEN** a schema exceeds its limits
- **THEN** A schema past depth or node limits stops rendering and warns.

_Verification_ — unit tests

#### Scenario: AC-155-6 — A typed schema declares an invalid prop

- **WHEN** a typed schema declares an invalid prop
- **THEN** A wrong prop type in `defineSchema` fails type checking.

_Verification_ — `npm run typecheck` in `packages/libs/atlas-vue/`

#### Scenario: AC-155-7 — Server-rendered content hydrates

- **WHEN** server-rendered content hydrates
- **THEN** Server-rendered output hydrates without mismatch.

_Verification_ — server-render test

#### Scenario: AC-155-8 — The builder entry is bundled

- **WHEN** the builder entry is bundled
- **THEN** The builder entry stays inside its size budget.

_Verification_ — size test after build

#### Scenario: EX-155-1 — Inherited component

- **WHEN** a schema names constructor and the registry only inherits that key
- **THEN** no component is resolved or instantiated.

### Requirement: 156 Schema form builder

Generated forms MUST enforce validation and prevent concurrent submission while preserving controlled values.

Apply [the Schema form builder rules](#rules-156).

#### Scenario: AC-156-1 — A field preset renders

- **WHEN** a field preset renders
- **THEN** Each preset type renders its control inside a labelled field.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-156-2 — Validation runs across rule sources

- **WHEN** validation runs across rule sources
- **THEN** Built-in rules, field callbacks and a Standard Schema validator combine, first error per field wins, with Zod, Valibot and ArkType fixtures.

_Verification_ — component tests

#### Scenario: AC-156-3 — Fields become hidden or disabled

- **WHEN** fields become hidden or disabled
- **THEN** Hidden and disabled fields are not validated or submitted.

_Verification_ — component tests

#### Scenario: AC-156-4 — The user submits twice

- **WHEN** the user submits twice
- **THEN** A pending submit blocks a second; returned server errors show on fields and at form level.

_Verification_ — component tests

#### Scenario: AC-156-5 — A user edits repeatable rows

- **WHEN** a user edits repeatable rows
- **THEN** Rows add, remove and move within `min`/`max` and keep focus with `rowKey`.

_Verification_ — component tests

#### Scenario: AC-156-6 — A user advances a step

- **WHEN** a user advances a step
- **THEN** Steps block Next on errors and jump to the step of a server error.

_Verification_ — component tests

#### Scenario: AC-156-7 — An untrusted schema requests callbacks

- **WHEN** an untrusted schema requests callbacks
- **THEN** Untrusted schemas ignore `validate` and `pattern`.

_Verification_ — unit tests

#### Scenario: AC-156-8 — A consumer imports only the form builder

- **WHEN** a consumer imports only the form builder
- **THEN** A bundle importing only `AtlasFormBuilder` has no array or steps code.

_Verification_ — bundle test after build

#### Scenario: AC-156-9 — Generated forms undergo accessibility review

- **WHEN** generated forms undergo accessibility review
- **THEN** Accessibility checks pass for a valid form, an invalid form, rows and steps.

_Verification_ — component tests with accessibility checks

#### Scenario: EX-156-1 — Rapid resubmission

- **WHEN** the user submits twice before the first request settles
- **THEN** only one submit handler runs.

#### Scenario: REQ-UI-001 — Validate form fields

- **GIVEN** a required field
- **WHEN** the input is an empty string
- **THEN** the result identifies builder.required.
