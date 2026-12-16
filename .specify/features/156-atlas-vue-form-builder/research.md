# Research: atlas-vue schema form builder

The spec's Stack field and Design section leave no NEEDS CLARIFICATION items.
This file records the decisions behind the design points that the spec leaves to
the implementation. No network research was done. Everything comes from the spec,
the constitution and the package's own rules.

## 1. Whole-form validation contract

- **Decision**: Accept any value that implements Standard Schema v1
  (`~standard.validate(value) → { value } | { issues } | Promise<…>`). Infer the
  `@submit` output type from its `~standard.types.output`.
- **Rationale**: D-156-1. Zod, Valibot and ArkType all implement it, and the
  package gains no dependency because only the type definition ships.
- **Alternatives considered**: bundling Zod (adds weight and pins the version for apps);
  an adapter per library (more API, more code).

## 2. Layering and "first error per field wins"

- **Decision**: For each active field, run the built-in rules in a fixed order:
  `required`, `minLength`, `maxLength`, `min`, `max`, `pattern`. Stop at the first
  failure. If none fail and the schema is trusted, run the field's `validate`.
  Run the whole-form validator only when the targeted fields have no layer-1/2 error
  (submit or `validate()`). Map its issues to fields that do not already have an
  error. Issues with no field path go to the form-level error.
- **Rationale**: Cheap synchronous checks first. The app's validator is still the
  final authority on the output. One message per field keeps the UI and the
  announcements readable.
- **Alternatives considered**: collecting all errors per field (noisy for screen
  readers); validator first (wastes work and gives less specific messages).

## 3. Value representation

- **Decision**: Draft values keep each control's native shape. Text-like types are
  strings, including number inputs. `checkbox`/`switch` are booleans and
  `checkbox-group` is `string[]`. `min`/`max` parse the string numerically only
  for comparison.
- **Rationale**: D-156-4. Parsing belongs to the validator (e.g. `z.coerce.number()`).
- **Alternatives considered**: coercing by `props.type` (hides parse failures and
  duplicates the validator).

## 4. Active-field resolution (hidden / disabled)

- **Decision**: Evaluate the `visible`/`disabled`/`required` JSON conditions against
  the current draft. A field is inactive if it, or any enclosing section or array,
  is hidden or disabled. Inactive fields are skipped in validation and left out of
  `output` and of the value passed to the validator. `context.input` keeps the raw
  draft.
- **Rationale**: D-156-2 and R-156-6.
- **Alternatives considered**: submitting hidden values with a flag (contradicts D-156-2).

## 5. Untrusted schemas

- **Decision**: When the schema is untrusted (the existing `untrusted` builder prop),
  strip `validate` callbacks, `pattern` rules and function `rowKey`s before use.
  The check sits in one place (schema normalisation), so no later code path can
  see them.
- **Rationale**: R-156-14 and constitution G-3 (fail closed). `pattern` is dropped
  because of ReDoS risk.
- **Alternatives considered**: a regex timeout or safe-regex check (complex and still risky).

## 6. Opt-in arrays and steps (tree shaking)

- **Decision**: `FormBuilder.ts` never imports `formArray.ts` or `FormStepsWrapper.ts`.
  Array fields are resolved through the component registry under key `array`. If
  that key is missing, the field is skipped with a dev warning. `AtlasFormSteps`
  wraps a builder and drives it through the exposed API and a provide/inject
  context that only it creates. AC-8 checks this with a bundle test after build,
  against the package's fixed size caps.
- **Rationale**: D-156-3 and R-156-15.
- **Alternatives considered**: `defineAsyncComponent` dynamic import (still emits a
  chunk reference, so the bundle check would be ambiguous); a single entry with
  flags (not tree-shakeable).

## 7. Row identity

- **Decision**: A row's key comes from an immutable `rowKey` field value (or a
  trusted function), else from object identity, else from an array-scoped index.
  Operations are never predicted. Row actions resolve the row at run time, and an
  action whose row is gone does nothing.
- **Rationale**: R-156-12 and AC-5 (focus kept on move). Matches the package's
  documented form-array key rule.
- **Alternatives considered**: generated UUIDs stored in values (pollutes output).

## 8. Messages and locale

- **Decision**: Rule messages come from `useLocale` keys `builder.required`,
  `builder.minLength`, `builder.maxLength`, `builder.min`, `builder.max`,
  `builder.pattern`, with `{min}`/`{max}`-style substitution. Errors are stored as
  `{ key, params }` or as literal text (server/validator), and built-in messages
  are formatted at render time. That way a locale change updates the messages
  already on screen (R-156-4). Array, steps and busy strings also use `builder.*`
  keys (see the data model).
- **Rationale**: Messages formatted once would stay in the old language.
- **Alternatives considered**: re-running validation on a locale change (side effects, async).

## 9. Submit lifecycle

- **Decision**: A submit runs validation. On failure it focuses the first invalid
  control in DOM order (switching step first if needed) and stops. On success it
  calls `@submit(output, ctx)`. If the handler returns a promise, or validation was
  async, the form is busy (`aria-busy`, announced through the existing announcer)
  and any further submits are blocked until it settles. Returned `{ errors, formError }`
  and `ctx.setErrors` both go through the same path mapping (`contacts.1.email`).
- **Rationale**: R-156-7, R-156-8, R-156-9.
- **Alternatives considered**: queueing submits (surprising and risks duplicate writes).

## 10. Execution environment for the acceptance checks

- **Decision**: All ACs run through `npm` scripts in `packages/libs/atlas-vue` on
  GitHub-hosted Actions runners.
- **Rationale**: Constitution G-1 and the root `AGENTS.md`. The package guide says
  CI is disabled and local checks are the gate, which conflicts with G-1. The
  constitution governs, and the owner has to settle the conflict. If hosted runners
  are unavailable, queue or escalate.
- **Alternatives considered**: local or agent runs (forbidden by G-1).
