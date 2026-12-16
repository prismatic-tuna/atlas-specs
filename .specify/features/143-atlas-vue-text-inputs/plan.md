# Implementation Plan: atlas-vue text inputs

**Branch**: `143-atlas-vue-text-inputs` | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/143-atlas-vue-text-inputs/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Add the `Input` component family to `atlas-vue`: `AtlasInput`, `AtlasInputTextarea`,
`AtlasInputDate` and `AtlasInputTime`. Each one is a thin wrapper around a native
`input` or `textarea` element with Atlas styling. All four share the same base
props (`id`, `disabled`, `invalid`, `required`, `aria-describedby`) and combine
them with the surrounding field through `useFieldControl`. They follow busy and
disabled state through `useDisabledControl`. Each works either controlled
(`v-model`) or uncontrolled (`defaultValue`, read once; after that the element
owns the value). Date and time stay native (`type="date"` / `type="time"`) and
use ISO strings as values. The components declare no custom emits and no named
slots, so native events and attributes pass through to the element. See
[research.md](research.md) for the decisions behind this.

## Technical Context

**Language/Version**: TypeScript 7, Vue 3.5 single-file components (`<script setup lang="ts">`)

**Primary Dependencies**: Vue 3.5; Tailwind CSS 4 (`input.css` in `@layer components`); `@atlas-vue/primitive` (`AtlasPrimitive`); `@atlas-vue/composables` (`useControllable`); the Field family (`useFieldControl`); the Busy family (`useDisabledControl`); `useLocale` is not needed (the components render no text). class-variance-authority 0.7 is available, but this family has no `variants.ts` (see research R4).

**Storage**: N/A

**Testing**: Vitest 5 on jsdom 27, with component tests in `src/components/Input/tests/`, plus the package's existing accessibility-check helper for AC-143-4. Run with `npm run test` in `packages/libs/atlas-vue/`, on GitHub-hosted Actions only.

**Target Platform**: Evergreen browsers, through consuming Vite 8 apps. Library build with Vite 8.

**Project Type**: Library (Vue component package `atlas-vue` in the monorepo)

**Performance Goals**: No extra runtime cost beyond a native element. No added dependencies or bundle weight, and no custom picker (D-143-1).

**Constraints**: Native elements only. Values are strings (D-143-2). No custom emits and no named slots (R-143-6). A busy input stays focusable and stays in `FormData` (AC-143-3). Must pass the family rules and the `domain-imports` lint. No new dependencies (G-7).

**Scale/Scope**: One family folder, four components, one stylesheet, one test folder, and exports added to the package root entry.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Status     | How this plan complies                                                                                                                                                                                                                                                                                        |
| -------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | PASS       | All builds, tests, lint and accessibility checks run on GitHub-hosted Actions. Nothing in [quickstart.md](quickstart.md) is accepted from a developer machine, the shared cluster or a VM.                                                                                                                    |
| G-2 No secrets in Git      | PASS (N/A) | No credentials or environment files are involved.                                                                                                                                                                                                                                                             |
| G-3 Fail closed            | PASS       | No access decisions. Outside a field, the inputs use only their own props. They never guess at a field state they don't have.                                                                                                                                                                                 |
| G-4 Additive cloud IAM     | PASS (N/A) | No infrastructure changes.                                                                                                                                                                                                                                                                                    |
| G-5 Approval gates         | PASS (N/A) | No deployment. The library change ships only through normal PR review and existing gates.                                                                                                                                                                                                                     |
| G-6 One owner per contract | PASS       | Field merge rules belong to the Field family (`useFieldControl`). Disabled and busy semantics belong to the Busy family (`useDisabledControl`). Controllable state belongs to `@atlas-vue/composables`. This family uses them only through their published exports, which the `domain-imports` lint enforces. |
| G-7 Reproducible builds    | PASS       | No new dependencies, so the lockfile doesn't change. Tool versions stay as pinned in the Stack.                                                                                                                                                                                                               |
| G-8 One spec, one concern  | PASS       | This plan covers only native text inputs and names concrete artifacts, never other specs.                                                                                                                                                                                                                     |
| Atlas Execution and Merge  | PASS       | Checks run on hosted runners. Merging needs explicit owner authorisation, and this plan grants none.                                                                                                                                                                                                          |

**Post-design re-check (after Phase 1)**: PASS. The design adds no dependencies, no
cross-family internals and no infrastructure. The only point of interpretation,
v-model under "no emits" (research R1), is documented and doesn't affect any rule.

## Project Structure

### Documentation (this feature)

```text
.specify/features/143-atlas-vue-text-inputs/
├── spec.md              # Approved spec (symlink, read-only)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   └── input-components.md   # Phase 1 output: public component API
└── tasks.md             # Phase 2 output (/speckit-tasks, not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
└── src/
    ├── components/
    │   └── Input/
    │       ├── index.ts            # exports the four parts and their props types
    │       ├── Input.vue           # AtlasInput         → <input> (text-like types)
    │       ├── InputTextarea.vue   # AtlasInputTextarea → <textarea>
    │       ├── InputDate.vue       # AtlasInputDate     → <input type="date">
    │       ├── InputTime.vue       # AtlasInputTime     → <input type="time">
    │       ├── input.css           # @layer components { .atlas-input { … } }
    │       └── tests/
    │           ├── Input.test.ts
    │           ├── InputTextarea.test.ts
    │           ├── InputDate.test.ts
    │           ├── InputTime.test.ts
    │           └── a11y.test.ts    # AC-143-4 state matrix
    └── <root entry>                # adds the Input family exports
```

**Structure Decision**: One family folder, `src/components/Input/`, follows the
family rules and the spec's Design tree exactly. There is no `variants.ts`
because the family has no visual variants, and no `messages.ts` because it renders
no text (research R4). The test file names above are a suggestion; the
requirement is only that tests live in `tests/`.

## Complexity Tracking

No constitution violations, so nothing to justify.
