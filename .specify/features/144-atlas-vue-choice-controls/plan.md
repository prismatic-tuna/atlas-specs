# Implementation Plan: atlas-vue choice controls (Checkbox, Switch, RadioGroup, Select)

**Branch**: `144-atlas-vue-choice-controls` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/144-atlas-vue-choice-controls/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Add four component families to the `atlas-vue` package: Checkbox (with
indeterminate state and a checkbox group), Switch, RadioGroup and Select. Every
control wraps a native element (`input type="checkbox"`, `input type="radio"`,
`select`) so that form submission, reset, autofill and the platform keyboard model
come from the browser (D-144-1). Groups render a `fieldset` + `legend` with
description and message parts. Each control merges `id`, `disabled`, `invalid`,
`required` and `aria-describedby` with the surrounding field through
`useFieldControl`, and follows hard/soft disabled state through
`useDisabledControl`. When soft disabled blocks a change, the control restores the
native `checked`/`value` with `restoreNativeChecked`/`restoreNativeValue`, so the
DOM always matches the model (R-144-2). Design decisions are in
[research.md](./research.md). The public surface is in [contracts/](./contracts/)
and state shapes are in [data-model.md](./data-model.md).

## Technical Context

**Language/Version**: TypeScript 7, Vue 3.5 single-file components (`<script setup lang="ts">`)

**Primary Dependencies**: Vue 3.5; class-variance-authority 0.7 (`variants.ts` where a family has visual variants); Tailwind CSS 4 (family CSS in `@layer components`); `AtlasPrimitive` from `@atlas-vue/primitive`; `useControllable`, `useCollection`, `restoreNativeChecked`, `restoreNativeValue` from `@atlas-vue/composables`; `useFieldControl` (Field family); `useDisabledControl` (Busy family); `useLocale().t` with keys declared on `AtlasMessages`. No new dependencies.

**Storage**: N/A (state lives in the component models and native form controls)

**Testing**: Vitest 5 on jsdom 27, run with `npm run test` in `packages/libs/atlas-vue/` **on GitHub-hosted Actions only**. Includes component tests and accessibility checks (see research R-9).

**Target Platform**: Evergreen browsers (consumer apps); jsdom 27 for tests. Build with Vite 8.

**Project Type**: Library (Vue component package inside the monorepo)

**Performance Goals**: No specific targets. Controls are thin wrappers over native elements and add no per-keystroke work beyond a collection lookup for radio arrow keys.

**Constraints**: Native elements only (no custom listbox or combobox popups). No validation beyond the required checkbox group (R-144-5). Follow the family folder rules and `domain-imports` lint. Text only through `useLocale().t`. Expose state through `data-*` attributes.

**Scale/Scope**: 4 families, 14 public components (`AtlasCheckbox`, `AtlasCheckboxGroupRoot/Label/Description/Message`, `AtlasSwitch`, `AtlasRadioGroupRoot/Item/Label/Description/Message`, `AtlasSelect`, `AtlasSelectOption`, `AtlasSelectGroup`), 1 locale key (`checkbox.requiredMessage`)

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                           | Status     | Notes                                                                                                                                                                                                                                                                                                                      |
| ------------------------------ | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only             | PASS       | All acceptance (AC-144-1…6) runs through `npm run test` on GitHub-hosted Actions. The quickstart sends every run to hosted CI. Nothing relies on local compute, a VM or the shared GKE cluster.                                                                                                                            |
| G-2 No secrets in Git          | PASS (N/A) | No credentials or env files are involved.                                                                                                                                                                                                                                                                                  |
| G-3 Fail closed                | PASS       | Group parts used outside their root (`AtlasRadioGroupItem`, `AtlasRadioGroupLabel`/`Description`/`Message`, `AtlasCheckboxGroup*` parts) throw a descriptive error instead of rendering silently without context (research R-8). The required message comes from a typed locale key, so a missing key fails type-checking. |
| G-4 Additive cloud IAM         | PASS (N/A) | No infrastructure changes.                                                                                                                                                                                                                                                                                                 |
| G-5 Approval gates             | PASS (N/A) | Library code only. No deploy. Merges follow the existing gates.                                                                                                                                                                                                                                                            |
| G-6 One owner per contract     | PASS       | `atlas-vue` owns the component API in [contracts/](./contracts/). Shared behaviour comes only through the published `@atlas-vue/primitive` and `@atlas-vue/composables` entries and the Field/Busy family exports. Nothing is copied.                                                                                      |
| G-7 Reproducible builds        | PASS       | No new dependencies, and the lockfile is unchanged. Tool versions are as pinned in the spec's Stack field.                                                                                                                                                                                                                 |
| G-8 One spec, one concern      | PASS       | The spec justifies the single concern "native choice control in a field + restore-on-block" (D-144-2). This plan names artifacts only and references no other spec.                                                                                                                                                        |
| Execution & merge requirements | PASS       | This plan grants no merge authority. Merges need explicit owner authorisation and all gates.                                                                                                                                                                                                                               |

**Gate result (pre-research)**: PASS. No violations, so Complexity Tracking is empty.

**Gate result (post-design re-check)**: PASS. The Phase 1 artifacts add no dependencies, no infrastructure and no cross-spec references. The fail-closed context errors (R-8) and the hosted-only validation path in quickstart.md keep G-1 and G-3 satisfied.

## Project Structure

### Documentation (this feature)

```text
.specify/features/144-atlas-vue-choice-controls/
├── spec.md              # Symlink to the approved spec (read-only)
├── plan.md              # This file (/speckit-plan output)
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
│   ├── checkbox.md
│   ├── switch.md
│   ├── radio-group.md
│   ├── select.md
│   └── exports.md
└── tasks.md             # Phase 2 output (/speckit-tasks, not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
└── src/
    ├── index.ts                      # root entry: add the four family exports
    └── components/
        ├── Checkbox/
        │   ├── index.ts              # parts + props types
        │   ├── Checkbox.vue
        │   ├── CheckboxGroupRoot.vue
        │   ├── CheckboxGroupLabel.vue
        │   ├── CheckboxGroupDescription.vue
        │   ├── CheckboxGroupMessage.vue
        │   ├── checkbox.css          # @layer components { .atlas-checkbox … }
        │   ├── messages.ts           # checkbox.requiredMessage (+ AtlasMessages augmentation)
        │   └── tests/
        ├── Switch/
        │   ├── index.ts
        │   ├── Switch.vue
        │   ├── switch.css            # @layer components { .atlas-switch … }
        │   └── tests/
        ├── RadioGroup/
        │   ├── index.ts
        │   ├── RadioGroupRoot.vue
        │   ├── RadioGroupItem.vue
        │   ├── RadioGroupLabel.vue
        │   ├── RadioGroupDescription.vue
        │   ├── RadioGroupMessage.vue
        │   ├── radio-group.css       # @layer components { .atlas-radio-group … }
        │   └── tests/
        └── Select/
            ├── index.ts
            ├── Select.vue
            ├── SelectOption.vue
            ├── SelectGroup.vue
            ├── select.css            # @layer components { .atlas-select … }
            └── tests/
```

**Structure Decision**: Use the four family folders from the spec's Design
section, inside the existing `atlas-vue` package
(`packages/libs/atlas-vue/src/components/`). Each family is self-contained and is
re-exported from the package root entry. Group context (provide/inject keys) is
private to each family and is not exported. `variants.ts` is added only if a
family gains a visual variant; none is required by the spec.

## Complexity Tracking

No constitution violations. Nothing to justify.
