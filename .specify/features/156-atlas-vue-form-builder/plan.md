# Implementation Plan: atlas-vue schema form builder

**Branch**: `156-atlas-vue-form-builder` (feature directory name; git was not queried) | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/156-atlas-vue-form-builder/spec.md` (symlink to `specs/156-atlas-vue-form-builder.md`)

**Note**: This plan was produced by `/speckit-plan`. The setup script was not run (its execution was not approved), so `plan.md` was written directly from `.specify/templates/plan-template.md`.

## Summary

Add a schema-driven form builder to the `atlas-vue/builder` entry. `AtlasFormBuilder`
renders a `defineForm` schema with the library's own form controls (preset types
mapped to `AtlasInput`, `AtlasSelect`, `AtlasCheckbox`, …), keeps draft values as
strings (D-156-4), validates in three layers (built-in rules → trusted per-field
`validate` → optional whole-form Standard Schema validator; first error per field
wins), drops hidden and disabled fields from validation and output (D-156-2), and
hands clean values to the app's `@submit`. Repeating rows (`formArray`) and
multi-step forms (`AtlasFormSteps`) are opt-in, separately importable modules so
that a bundle importing only `AtlasFormBuilder` contains neither (D-156-3, R-156-15).
No validation library becomes a dependency (D-156-1).

## Technical Context

**Language/Version**: TypeScript 7, Vue 3.5 (render-function components in `.ts` files, per the spec's file list)

**Primary Dependencies**: Vue 3.5, class-variance-authority 0.7, Tailwind CSS 4 (styling tokens/utilities); internal: `atlas-vue/builder` registry (`allow`, per-instance `components`, `provideAtlasBuilder`, app registry), JSON conditions, schema safety rules (`untrusted`), root-entry form controls, `useLocale` from `@atlas-vue/locale`, the Standard Schema v1 type definition. No validation library at runtime.

**Storage**: N/A (in-memory reactive form state only; sending data is the app's job)

**Testing**: Vitest 5 with jsdom 27 (unit and component tests), accessibility checks in component tests, type tests for `FormValues`, a bundle test run after the Vite 8 build; Zod, Valibot and ArkType as test-only fixtures

**Target Platform**: Browsers running Vue 3.5 apps (library consumed through the `atlas-vue/builder` entry)

**Project Type**: Library (component package inside the monorepo: `packages/libs/atlas-vue`)

**Performance Goals**: Bundle size, not throughput: the builder and the no-array consumer bundles must stay within the package's fixed size caps (see Constraints)

**Constraints**:

- R-156-15 / D-156-3: `formArray.ts` and `FormStepsWrapper.ts` must be unreachable from `FormBuilder.ts`; arrays reach the builder only through registry key `array`.
- Package size caps (raw / gzip, owner-fixed, never raised by an agent): builder plus exclusive chunks 27,860 / 10,690 B; no-array consumer, one field 56,990 / 17,110 B; nine fields 57,380 / 17,200 B.
- Package rules: `@atlas-vue/...` aliases only (no `../` imports), JSDoc on every public export, no `any`, tests under `src/tests`, docs updated in the same PR (`docs/builders.md`, `docs/i18n.md`).
- Untrusted schemas must never execute callbacks or compile `pattern` regexes (R-156-14).
- Builds, tests and checks run only on GitHub-hosted Actions (constitution G-1).

**Scale/Scope**: 6 source files in `packages/libs/atlas-vue/src/builder/`, 15 requirements, 9 acceptance checks, 9 preset field types, 6 built-in rules, 1 new locale-key namespace (`builder.*`).

No NEEDS CLARIFICATION items remain; the open design points are resolved in [research.md](./research.md).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                           | Applies? | Status           | Notes                                                                                                                                                                                                                                                                                                                                                             |
| ------------------------------ | -------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only             | Yes      | PASS (with note) | Every AC is executed by `npm` scripts on GitHub-hosted Actions. `packages/libs/atlas-vue/AGENTS.md` says "CI is currently disabled; these local checks are the gate"; that conflicts with G-1 and the root `AGENTS.md`. This plan follows G-1: if hosted Actions is unavailable, queue or escalate; do not run checks on agent compute or the shared GKE cluster. |
| G-2 No secrets in Git          | Marginal | PASS             | No credentials involved.                                                                                                                                                                                                                                                                                                                                          |
| G-3 Fail closed                | Yes      | PASS             | Untrusted schemas drop `validate` and `pattern`; an unregistered array type is skipped with a warning (never rendered as an arbitrary component); unknown field types follow the registry's `allow` rules.                                                                                                                                                        |
| G-4 Additive cloud IAM         | No       | N/A              | No infrastructure.                                                                                                                                                                                                                                                                                                                                                |
| G-5 Approval gates             | Yes      | PASS             | Library change; no deploy. Merge needs explicit owner authorisation.                                                                                                                                                                                                                                                                                              |
| G-6 One owner per contract     | Yes      | PASS             | `atlas-vue` owns the builder API ([contracts/](./contracts/)); Standard Schema is consumed as a published type contract, not redefined.                                                                                                                                                                                                                           |
| G-7 Reproducible builds        | Yes      | PASS             | Test-only fixtures (Zod, Valibot, ArkType) are pinned dev dependencies with the lockfile committed.                                                                                                                                                                                                                                                               |
| G-8 One spec, one concern      | Yes      | PASS             | Plan names artifacts only; no references to other specs.                                                                                                                                                                                                                                                                                                          |
| Execution & merge requirements | Yes      | PASS             | Same as G-1 / G-5.                                                                                                                                                                                                                                                                                                                                                |

**Result**: PASS. No violations; Complexity Tracking is empty.

**Post-design re-check (after Phase 1)**: PASS. The data model and contracts add no runtime dependency, keep arrays/steps behind separate imports, and keep the trust gate fail-closed. The G-1 conflict with the package guide is still open and has to be settled by the owner. It does not block this plan.

## Project Structure

### Documentation (this feature)

```text
.specify/features/156-atlas-vue-form-builder/
├── spec.md              # symlink to specs/156-atlas-vue-form-builder.md (read-only)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   └── form-builder-api.md   # Public API of the builder entry additions
└── tasks.md             # Phase 2 output (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
├── src/
│   ├── builder.ts                  # `atlas-vue/builder` entry → re-exports builder/index.ts
│   ├── builder/
│   │   ├── index.ts                # public exports (adds the feature's exports)
│   │   ├── FormBuilder.ts          # AtlasFormBuilder: state, render, submit, expose
│   │   ├── formPreset.ts           # 9 built-in field types → root-entry controls
│   │   ├── validate.ts             # built-in rules, rule messages, Standard Schema runner
│   │   ├── formArray.ts            # opt-in `array` registry entry
│   │   ├── FormStepsWrapper.ts     # AtlasFormSteps (opt-in)
│   │   ├── formTypes.ts            # defineForm types, FormValues, props/slots/expose types
│   │   └── (existing) define.ts, condition.ts, path.ts, policy.ts, render.ts, types.ts
│   ├── locale/                     # adds `builder.*` keys
│   └── tests/builder/
│       ├── FormBuilder.test.ts     # AC-1/2/3/4/9
│       ├── validate.test.ts        # AC-2, AC-7
│       ├── formArray.test.ts       # AC-5, AC-9
│       ├── FormStepsWrapper.test.ts# AC-6, AC-9
│       ├── builder.types.test.ts   # FormValues typing
│       └── bundleSize.test.ts      # AC-8
docs/builders.md, docs/i18n.md      # updated with the same change
```

These files are already in the working tree (`formStepsState.ts` and
`arrayTypes.ts` are there as helpers too). Implementation means checking them
against the spec and closing any gaps. It does not mean writing them from scratch.

**Structure Decision**: Single library package, `packages/libs/atlas-vue`, using the file layout from the spec's Design section. Tests go in `src/tests/builder/`, as the package rules require.

## Complexity Tracking

No constitution violations to justify.
