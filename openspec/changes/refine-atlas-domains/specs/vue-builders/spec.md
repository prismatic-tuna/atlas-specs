# Spec Delta

## MODIFIED Requirements

### Requirement: Schema builder

Schema resolution MUST restrict lookup to authorized own keys and reject unsafe content.

The local rules R-155-1 through R-155-12 apply.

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

#### Scenario: Inherited component

- **WHEN** a schema names constructor and the registry only inherits that key
- **THEN** no component is resolved or instantiated.

### Requirement: Schema form builder

Generated forms MUST enforce validation and prevent concurrent submission while preserving controlled values.

The local rules R-156-1 through R-156-15 apply.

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

#### Scenario: Rapid resubmission

- **WHEN** the user submits twice before the first request settles
- **THEN** only one submit handler runs.
