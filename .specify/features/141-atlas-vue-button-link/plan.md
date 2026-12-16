# Implementation Plan: atlas-vue actions: Button and Link

**Branch**: `141-atlas-vue-button-link` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/141-atlas-vue-button-link/spec.md`
(a symlink to `specs/141-atlas-vue-button-link.md`; not edited)

**Note**: This plan was produced by `/speckit-plan`. `setup-plan.sh` needed
approval and was not run. Its only effect, creating this file from
`.specify/templates/plan-template.md`, was done by hand inside the feature
directory. `.specify/feature.json` was not written.

## Summary

Deliver `AtlasButton` (`src/components/Button/`) and `AtlasLink`
(`src/components/Link/`) in `packages/libs/atlas-vue` under the family rules,
and export both from the root entry.

Both components already exist (`Buttons/` and `Link/`) and already read
disabled and busy state through `useDisabledControl` and `useDelayedFlag`. The
work is to:

- rename `Buttons/` to `Button/`;
- move `ButtonVariants` and the Button and Link CSS into their family folders;
- re-export props types from each family index;
- close three small behavior gaps: explicit `showDelay`/`minDuration`
  defaults, `data-intent` and `data-size`, and `tabindex="-1"` on a disabled
  link;
- add jsdom and axe-core component tests for AC-141-1 to AC-141-5.

Details are in [research.md](./research.md).

## Technical Context

**Language/Version**: TypeScript 7, Vue 3.5 SFCs (`<script setup lang="ts">`)

**Primary Dependencies**: Vue 3.5, class-variance-authority 0.7, Tailwind CSS 4
(CSS-variable tokens, `@layer components`), Vite 8. Internal:
`@atlas-vue/primitive` (`AtlasPrimitive`), `@atlas-vue/composables`
(`useDisabledControl`, `useDelayedFlag`), `@atlas-vue/types`,
`@atlas-vue/utils` (`cn`)

**Storage**: N/A

**Testing**: Vitest 5 with jsdom 27 per file (`// @vitest-environment jsdom`),
fake timers, and axe-core for accessibility checks. Both are new exact-pinned
devDependencies (research R-5).

**Target Platform**: Modern browsers through the Vite 8 library build; SSR-safe
(no DOM access before mount)

**Project Type**: Library (Vue component package in a monorepo)

**Performance Goals**: The fixed bundle-size caps in `atlas-vue/AGENTS.md` must
still pass (builder and flags size tests). Caps are never raised.

**Constraints**:

- Runtime deps stay Vue, cva, clsx and ts-pattern.
- Imports use `@atlas-vue/...` aliases, with no `../` imports.
- Every public export has JSDoc, and `any` is not used.
- Checks run on GitHub-hosted Actions only.

**Scale/Scope**: 2 families, 2 components, about 10 source files touched, plus
2 test folders and 2 docs pages

No NEEDS CLARIFICATION remains. Every unknown is resolved in
[research.md](./research.md).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Status             | Notes                                                                                                                                                                                                                   |
| -------------------------- | ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | PASS               | All checks in [quickstart.md](./quickstart.md) run on GitHub-hosted runners. The package guide says "CI is disabled, local checks are the gate". That conflicts with G-1 and is escalated, not followed (research R-7). |
| G-2 No secrets in Git      | PASS               | No credentials or env files involved                                                                                                                                                                                    |
| G-3 Fail closed            | PASS               | Disabled and busy states block activation. An undefined `disabled` inherits from the form rather than defaulting to enabled                                                                                             |
| G-4 Additive cloud IAM     | N/A                | No GCP changes. `infra/atlas-terraform/AGENTS.md` is not triggered                                                                                                                                                      |
| G-5 Approval gates         | PASS               | The plan makes no deploy or merge. Normal review gates apply to the PR, including the CodeRabbit gate                                                                                                                   |
| G-6 One owner per contract | PASS               | `atlas-vue` owns the Button and Link contracts ([contracts/](./contracts/))                                                                                                                                             |
| G-7 Reproducible builds    | PASS (conditional) | New devDependencies are exact-pinned and the lockfile is committed                                                                                                                                                      |
| G-8 One spec, one concern  | PASS               | The Busy-family export change is left out of scope (research R-1). Design deviations go to the spec owner; the spec is unchanged                                                                                        |
| Execution & merge          | PASS               | No merge authority is assumed                                                                                                                                                                                           |

**Post-design re-check**: All gates still pass after Phase 1. The design adds
no services, storage or infra.

## Project Structure

### Documentation (this feature)

```text
.specify/features/141-atlas-vue-button-link/
├── spec.md              # symlink to specs/141-atlas-vue-button-link.md (read-only)
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── AtlasButton.md   # Phase 1
│   └── AtlasLink.md     # Phase 1
└── tasks.md             # Phase 2 (/speckit-tasks, not created here)
```

### Source Code (`packages/libs/atlas-vue/`)

```text
src/components/
├── Button/                 # renamed from Buttons/
│   ├── index.ts            # AtlasButton, ButtonVariants, props types (JSDoc)
│   ├── Button.vue          # + defaults 150/400, data-intent, data-size
│   ├── button.css          # @layer components { .atlas-button … } (moved)
│   └── variants.ts         # cva(…) moved from src/types/button.ts
├── Link/
│   ├── index.ts            # AtlasLink, LinkProps (JSDoc)
│   ├── Link.vue            # + tabindex="-1" when disabled
│   └── link.css            # @layer components { .atlas-link … } (moved)
└── index.ts                # export * from "./Button" (was "./Buttons")

src/types/button.ts         # ButtonIntent/ButtonSize unions; cva removed
src/types/index.ts          # stop exporting ButtonVariants
src/styles/atlas-vue.css    # rules removed; @import the two family files

src/tests/components/
├── Button/                 # Button.test.ts, Button.a11y.test.ts
└── Link/                   # Link.test.ts, Link.a11y.test.ts

package.json, package-lock.json   # jsdom, axe-core devDependencies (pinned)
docs/components/Button.md, Link.md  # updated in the same PR (repo root)
```

**Structure Decision**: This follows the spec's Design tree, with one
deviation: tests live in `src/tests/components/<Family>/`, not in family
`tests/` folders. Vitest only collects `src/tests/**`, and the package rule
requires tests there (research R-4).

## Spec deviations and owner follow-ups

These are recorded here because `spec.md` must not be edited.

1. **"Assumes" row**: `useDisabledControl` is exported from
   `@atlas-vue/composables`, not by the Busy family (R-1).
2. **Design tree**: tests go in `src/tests/components/…`, not family `tests/`
   (R-4).
3. **Package guide vs G-1**: `atlas-vue/AGENTS.md` treats local checks as the
   gate. This plan uses hosted Actions only (R-7).

## Complexity Tracking

No constitution violations need justification.
