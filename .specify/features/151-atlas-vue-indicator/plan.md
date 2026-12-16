# Implementation Plan: atlas-vue Indicator

**Branch**: `151-atlas-vue-indicator` (feature-dir identifier; git branch not inspected) | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/151-atlas-vue-indicator/spec.md` (symlink to `specs/151-atlas-vue-indicator.md`)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

The spec delivers `AtlasIndicatorRoot` and `AtlasIndicator`: a dot, a count
with a maximum, or custom text, placed at a logical corner of a host. It is
hidden from assistive technology unless the app gives it a label. The family
already exists in `packages/libs/atlas-vue/src/components/Indicator/`, and
reading the code suggests it meets R-151-1…6. What is missing is the
**spec's family layout** and **proof**:

1. Move variants and props types from `src/types/indicator.ts` into
   `Indicator/variants.ts`, and export them from the family `index.ts`.
2. Move the Indicator CSS from `src/styles/atlas-vue.css` into
   `Indicator/indicator.css` (`@layer components`), included through
   `@import`.
3. Add component, style and accessibility tests that cover AC-151-1…4.
4. Update `docs/components/Indicator.md` to say the indicator is not a live
   region.

The reasons for each decision are in [research.md](research.md).

## Technical Context

**Language/Version**: TypeScript 7, Vue 3.5 SFCs (`<script setup lang="ts">`)

**Primary Dependencies**: Vue 3.5, class-variance-authority 0.7, Tailwind CSS 4 (CSS-first, `@reference "tailwindcss/theme.css"`), Vite 8; `AtlasPrimitive` from `@atlas-vue/primitive`, `cn` from `@atlas-vue/utils`

**Storage**: N/A

**Testing**: Vitest 5 (`src/tests/**/*.test.ts`, default `node` env, SSR `renderToString`); jsdom 27 + axe-core 4.14.1 for accessibility checks (research D5)

**Target Platform**: Browsers per `css-target.ts` (Chrome/Edge 120, Firefox 115, Safari 17), all of which support `:dir()` and logical insets

**Project Type**: Library (Vue component library, `packages/libs/atlas-vue`)

**Performance Goals**: Stay within the fixed bundle-size caps (package guide D59). The change moves code and should not add runtime bytes.

**Constraints**: `domain-imports` lint (`@atlas-vue/...` aliases, no `../`); JSDoc on every public export; no `any`; no live-region behaviour; builds, tests and checks run only on GitHub-hosted Actions

**Scale/Scope**: 1 family, 2 parts, 6 public exports, about 4 test files, 1 doc page

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Status | How                                                                                                                                                                                                                                              |
| -------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| G-1 Hosted CI only         | PASS   | [quickstart.md](quickstart.md) runs everything on GitHub-hosted Actions. The package guide's "CI disabled; local checks are the gate" conflicts with this and is overridden (research D8). If Actions is unavailable, queue the work or escalate |
| G-2 No secrets in Git      | PASS   | No credentials, `.env` or config with secrets are involved                                                                                                                                                                                       |
| G-3 Fail closed            | N/A    | No configuration, tenant or identity paths. The unlabelled default is the more restrictive one (hidden)                                                                                                                                          |
| G-4 Additive cloud IAM     | N/A    | No GCP or infra change, so `infra/atlas-terraform/AGENTS.md` is not triggered                                                                                                                                                                    |
| G-5 Approval gates         | PASS   | Library change only, with no deploy. Merging is not deploy approval                                                                                                                                                                              |
| G-6 One owner per contract | PASS   | `atlas-vue` owns [contracts/indicator-api.md](contracts/indicator-api.md). Consumers use the root entry only                                                                                                                                     |
| G-7 Reproducible builds    | PASS   | New devDependencies pinned exactly (`jsdom@27.4.0`, `axe-core@4.14.1`) and lockfile committed                                                                                                                                                    |
| G-8 One spec, one concern  | PASS   | Indicator only. Artifacts name files, not other specs                                                                                                                                                                                            |
| Merge requirements         | PASS   | No merge authority is assumed. Requires explicit owner authorisation, CodeRabbit review of the head, and the spend and size gates                                                                                                                |

**Pre-design gate**: PASS. **Post-design re-check**: PASS. The design adds
only pinned dev tooling, moves files inside one package and adds no runtime
dependencies.

## Project Structure

### Documentation (this feature)

```text
.specify/features/151-atlas-vue-indicator/
├── spec.md              # symlink to approved spec (read-only)
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   └── indicator-api.md # Phase 1
└── tasks.md             # Phase 2 (/speckit-tasks, not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
├── package.json                         # + devDependencies jsdom, axe-core (pinned)
├── src/
│   ├── components/
│   │   ├── index.ts                     # already: export * from "./Indicator"
│   │   └── Indicator/
│   │       ├── index.ts                 # parts + props types + variants, with JSDoc
│   │       ├── IndicatorRoot.vue        # import types from ./variants via alias
│   │       ├── Indicator.vue            # import variants/types via alias
│   │       ├── indicator.css            # NEW: moved @layer components block
│   │       └── variants.ts              # NEW: moved from src/types/indicator.ts
│   ├── types/
│   │   ├── index.ts                     # remove Indicator re-exports (lines 84–88)
│   │   └── indicator.ts                 # DELETE
│   ├── styles/
│   │   └── atlas-vue.css                # replace Indicator block with @import; keep keyframes ping, tokens, .atlas-sr-only
│   └── tests/
│       ├── components/Indicator/
│       │   ├── Indicator.test.ts        # AC-151-1, AC-151-2
│       │   ├── IndicatorRoot.test.ts    # R-151-1
│       │   └── a11y.test.ts             # AC-151-4 (jsdom + axe)
│       └── styles/
│           ├── indicator.test.ts        # AC-151-3, R-151-6
│           └── logicalProperties.test.ts # extend to scan indicator.css
docs/components/Indicator.md             # not-a-live-region note, live-region pattern link
package-lock.json                        # updated for the new devDependencies
```

**Structure Decision**: Single-library change inside `packages/libs/atlas-vue`.
The tests go in `src/tests/…` rather than the spec tree's
`Indicator/tests/`, because Vitest only collects `src/tests/**`
(research D4). The spec owner should be told about this difference. The
spec itself is not edited.

## Complexity Tracking

No constitution violations. Deviations from the spec text that need
justification:

| Deviation                                                                | Why Needed                                                 | Simpler Alternative Rejected Because                       |
| ------------------------------------------------------------------------ | ---------------------------------------------------------- | ---------------------------------------------------------- |
| Tests in `src/tests/components/Indicator/` instead of `Indicator/tests/` | Vitest `include` and the package guide require `src/tests` | Widening `include` changes the convention for every family |
| New devDependencies `jsdom`, `axe-core`                                  | AC-151-4 needs automated accessibility checks              | SSR string asserts cannot evaluate ARIA rules              |

## Open items for review

- `domain-imports` lint must accept imports of
  `@atlas-vue/components/Indicator/variants` from the parts. Indicator is the
  first family with `variants.ts`. Confirm in CI.
- Tone contrast is not covered by axe in jsdom. It is a reviewer check in
  Storybook.
