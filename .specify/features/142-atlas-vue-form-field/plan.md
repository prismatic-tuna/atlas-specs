# Implementation Plan: atlas-vue Form and Field

**Branch**: `claude/speckit-run-179692370012737` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md) (SPEC-142)

**Input**: Feature specification from `.specify/features/142-atlas-vue-form-field/spec.md`

**Note**: This file is the output of the `/speckit-plan` command. The command's definition describes the workflow.

## Summary

Deliver the `Form` and `Field` families of `atlas-vue` as SPEC-142 defines
them. `AtlasForm` is a `form` that acts as a busy scope and a disabled scope.
It can track an asynchronous `onSubmit`. `AtlasFieldRoot` and its parts link a
control to its label, description and message without manual ids, and
`useFieldControl` gives every control family the merged id, ARIA attributes
and state.

**These families already exist in part** under
`packages/libs/atlas-vue/src/components/{Form,Field}/`. Their composables
live in the shared `src/composables/`. The work is therefore a
_conformance and relocation_ plan, not a greenfield build. The research
(R-1 to R-12) lists every gap between the code and the spec. These are the main ones:

| Gap                   | Current code                                                                                                     | Spec                                                                                                   |
| --------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Composite name        | `AtlasFormField` (`FormField.vue`)                                                                               | `AtlasField` (`Field.vue`), R-142-8                                                                    |
| Composable homes      | `useFieldControl` and the form context are in `src/composables/`                                                 | `Field/useFieldControl.ts`, `Form/useForm.ts`                                                          |
| `useForm()`           | Missing. The context carries only `disabled`                                                                     | `{ busy, blocked, track, disabled }`, R-142-4                                                          |
| Part registration     | The description registers on mount. The message reads DOM text after mount or update. The label always registers | All three register only while they render text, decided at render time (R-142-6, D-142-2)              |
| Control id precedence | The field id beats the control's `id`                                                                            | The control's own props win (R-142-7)                                                                  |
| Styles                | No `form.css` or `field.css`                                                                                     | `@layer components` sheets                                                                             |
| Tests                 | None for Form or Field                                                                                           | AC-142-1 to AC-142-5, including accessibility checks                                                   |
| Busy assumptions      | The Busy family exports only `AtlasBusyScope`. `provideDisabledScope` does not exist                             | The spec assumes `AtlasBusyScope`, `useBusyScope` and `provideDisabledScope` come from the Busy family |

## Technical Context

**Language/Version**: TypeScript 7, Vue 3.5 SFCs (`<script setup lang="ts">`)

**Primary Dependencies**: Vue 3.5, class-variance-authority 0.7 (only if a
`variants.ts` is needed; none is planned). Internal: `AtlasPrimitive`
(`@atlas-vue/primitive`), `createContext` and `useAtlasId`
(`@atlas-vue/composables`), `useLocale` (`@atlas-vue/locale`), and the Busy
family (`AtlasBusyScope`, `useBusyScope`, `provideDisabledScope`)

**Storage**: N/A

**Testing**: Vitest 5 on jsdom 27 with `@vue/test-utils`. Accessibility
checks use `axe-core`, pinned to an exact version as a dev dependency
(research R-9)

**Target Platform**: Evergreen browsers (ESM library built by Vite 8).
Requires `FormData(form, submitter)` and `SubmitEvent.submitter`

**Project Type**: Library (Vue component package `packages/libs/atlas-vue`)

**Performance Goals**: The fixed bundle-size caps in the package `AGENTS.md`
must not be exceeded. The "one field" and "nine fields" consumer caps cover
Field directly. A cap that is exceeded is reported to the owner and never raised.

**Constraints**: No new runtime dependencies. `@atlas-vue/*` aliases only, with
no `../` imports (`domain-imports` lint). JSDoc on every public export, and no `any`.
`aria-describedby` never references an empty or missing element. Docs are
updated in the same PR (`docs/components/`)

**Scale/Scope**: 2 families, 8 public exports (`AtlasForm`, `useForm`,
`AtlasFieldRoot`, `AtlasFieldLabel`, `AtlasFieldDescription`,
`AtlasFieldMessage`, `AtlasField`, `useFieldControl`) plus props types.
These control families consume `useFieldControl`: Input, Textarea, Checkbox,
Select, Switch and FileUpload. These also consume Form or Field:
`src/builder/FormBuilder.ts`, `apps/admin-portal` (`LoginView.vue`),
`apps/storybook-vue` stories and `docs/components/FormField.md`

All Technical Context unknowns are resolved in [research.md](./research.md).
**Two items need owner confirmation before implementation starts.** They are
listed under _Open items_ below.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-checked after Phase 1 design._

| Rule                       | Applies  | Pre-research | Post-design | Notes                                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------------------------- | -------- | ------------ | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | Yes      | PASS         | PASS        | Every build, test, lint and size check runs on GitHub-hosted Actions (`.github/workflows/ci.yml`). The package `AGENTS.md` says that "CI is currently disabled; these local checks are the gate". **That conflicts with G-1 and the root `AGENTS.md`. G-1 wins.** If hosted Actions is unavailable, queue or escalate. Do not run the checks locally, on agent compute or on GKE. See [quickstart.md](./quickstart.md). |
| G-2 No secrets in Git      | Marginal | PASS         | PASS        | No configuration or credentials are involved.                                                                                                                                                                                                                                                                                                                                                                           |
| G-3 Fail closed            | Yes      | PASS         | PASS        | A form that is `disabled`, `busy` or `blocked` refuses submission (R-142-3). Field parts outside a root throw through `createContext`, not silently. Missing Busy-family exports stop implementation; Form does not re-implement them (R-2).                                                                                                                                                                            |
| G-4 Additive cloud IAM     | No       | N/A          | N/A         | No cloud changes. No GCP change, so `infra/atlas-terraform/AGENTS.md` is not triggered.                                                                                                                                                                                                                                                                                                                                 |
| G-5 Approval gates         | Yes      | PASS         | PASS        | The plan grants no merge or deploy authority. The PR follows the existing review gates, including CodeRabbit on the current head.                                                                                                                                                                                                                                                                                       |
| G-6 One owner per contract | Yes      | PASS         | PASS        | Form owns `useForm`, Field owns `useFieldControl`, and Busy owns the busy and disabled scopes. Control families consume `useFieldControl` through the Field family's public entry (R-4).                                                                                                                                                                                                                                |
| G-7 Reproducible builds    | Yes      | PASS         | PASS        | `axe-core` is added as an exact-pinned dev dependency with the lockfile committed (R-9). No runtime dependency is added.                                                                                                                                                                                                                                                                                                |
| G-8 One spec, one concern  | Yes      | PASS         | PASS        | The plan covers only Form and Field. Busy-family gaps are reported to that family's owner and not built here (R-2). The spec is not edited.                                                                                                                                                                                                                                                                             |
| Atlas execution and merge  | Yes      | PASS         | PASS        | Checks run on hosted runners only. Merging needs explicit owner authorisation.                                                                                                                                                                                                                                                                                                                                          |

**Gate result: PASS, with no unjustified violations.** Complexity Tracking is empty.

### Open items (owner confirmation required, not gate failures)

1. **Busy-family exports (R-2).** The spec _Assumes_ that `useBusyScope` and
   `provideDisabledScope` are exported by the Busy family. Today
   `useBusyScope` is in `@atlas-vue/composables`, and `provideDisabledScope`
   does not exist. The disabled scope is `provideForm` and `injectFormOptional`, read by
   `useDisabledControl`. Implementation of the Form tasks waits until
   the Busy family provides these exports. This plan does not create them.
2. **Test location (R-10).** The spec's Design tree puts `tests/` inside each
   family folder. The package rule, enforced by lint per its `AGENTS.md`,
   requires tests under `src/tests/`. The plan uses
   `src/tests/components/{Form,Field}/` so the lint gate passes. The spec owner
   must confirm, or the lint rule must allow family `tests/` folders.

## Project Structure

### Documentation (this feature)

```text
.specify/features/142-atlas-vue-form-field/
├── spec.md              # Symlink to specs/142-atlas-vue-form-field.md (read-only)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   ├── form.md          # AtlasForm, useForm public contract
│   └── field.md         # Field parts, AtlasField, useFieldControl public contract
└── tasks.md             # Phase 2 output (/speckit-tasks, not created here)
```

### Source Code (repository)

```text
packages/libs/atlas-vue/
├── package.json                      # + axe-core (devDependency, exact pin)
└── src/
    ├── index.ts                      # root entry: Form and Field exports (incl. useForm, useFieldControl)
    ├── components/
    │   ├── index.ts                  # export * from "./Form", "./Field" (exists)
    │   ├── Form/
    │   │   ├── index.ts              # AtlasForm, useForm, FormProps, FormContext
    │   │   ├── Form.vue              # rework: busy scope + disabled scope via Busy family
    │   │   ├── useForm.ts            # NEW: form context (moved from composables/useForm.ts)
    │   │   └── form.css              # NEW: @layer components { .atlas-form { … } }
    │   └── Field/
    │       ├── index.ts              # AtlasFieldRoot/Label/Description/Message, AtlasField, useFieldControl, props types
    │       ├── FieldRoot.vue         # rework: id registry, control-id override
    │       ├── FieldLabel.vue        # rework: render-time registration
    │       ├── FieldDescription.vue  # rework: render-time registration
    │       ├── FieldMessage.vue      # rework: render-time registration
    │       ├── Field.vue             # RENAMED from FormField.vue → AtlasField
    │       ├── useFieldControl.ts    # NEW home (moved from composables/useField.ts)
    │       ├── context.ts            # field root context (exists; reshaped)
    │       └── field.css             # NEW: @layer components { .atlas-field { … } }
    ├── composables/
    │   ├── useField.ts               # REMOVED (or thin re-export, see research R-4)
    │   ├── useForm.ts                # REMOVED (or thin re-export, see research R-4)
    │   └── useDescribedByParts.ts    # unchanged (still used by Dialog etc.)
    ├── types/
    │   ├── form.ts                   # FormContext gains busy, blocked, track
    │   └── field.ts                  # FieldProps (renamed from FormFieldProps), registry types
    └── tests/components/
        ├── Form/                     # AC-142-1, -2, -4 (form half)
        └── Field/                    # AC-142-3, -4 (control half), -5
docs/components/
├── Form.md                           # NEW or updated
└── Field.md                          # replaces FormField.md
```

Consumers updated in the same PR: `src/components/{Input,Checkbox,Select,Switch,FileUpload}/*`
(import path of `useFieldControl`), `src/builder/FormBuilder.ts`,
`apps/admin-portal/src/modules/account/LoginView.vue`,
`apps/storybook-vue/src/stories/FormField.stories.ts` and `InputDateTime.stories.ts`.

**Structure Decision**: Keep the existing single library package and its
family-per-folder layout. Move each family's composable into its own folder,
as the spec's Design section requires. Keep tests in the package's enforced
`src/tests/components/` tree; this is open item 2.

## Phase outputs

- Phase 0: [research.md](./research.md). R-1 to R-12 have no NEEDS CLARIFICATION left. Two items are flagged for owner confirmation.
- Phase 1: [data-model.md](./data-model.md), [contracts/form.md](./contracts/form.md),
  [contracts/field.md](./contracts/field.md) and [quickstart.md](./quickstart.md).

## Complexity Tracking

No constitution violations need justification.
