# Implementation Plan: atlas-vue Tabs

**Branch**: `149-atlas-vue-tabs` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md) (symlink to `specs/149-atlas-vue-tabs.md`, approved, read-only)

**Input**: Feature specification from `.specify/features/149-atlas-vue-tabs/spec.md`

**Note**: Branch is the feature directory name. No git command was run (per user instruction), and `setup-plan.sh` was not run because it needed approval; this file was created from `.specify/templates/plan-template.md` by hand.

## Summary

Deliver the `AtlasTabs` family (`Root`, `List`, `Trigger`, `Content`) in
`packages/libs/atlas-vue/src/components/Tabs/`. It follows the WAI-ARIA tabs
pattern: roving focus, automatic or manual activation, horizontal or vertical,
right-to-left aware, and ids derived from `baseId` and the tab value.

**Starting point.** Most of the family is already in the package. All four
`.vue` parts, `context.ts`, `index.ts`, `types/tabs.ts`, a server-render id test
(`src/tests/tabs/tabsIds.test.ts`), a `warnIfMissingTab` dev warning and
`docs/components/Tabs.md` exist, and the parts are exported from the root entry.
This plan closes the gaps between that code and the spec rather than building
the family again (see [research.md](./research.md) R0):

| Gap                                                                                                                           | Spec ref                              | Work                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `forceMount` does not keep content mounted when `unmountOnHide` is true (the slot is gated by `selected \|\| !unmountOnHide`) | R-149-5                               | Gate the slot by `selected \|\| forceMount \|\| !unmountOnHide`                                            |
| No `tabs.css` in the family folder. Tab rules live in `src/styles/atlas-vue.css` (lines ~361–460)                             | Design, Assumes                       | Move the `.atlas-tabs-*` rules into `Tabs/tabs.css` inside `@layer components`, and wire it into the build |
| `Tabs/index.ts` does not export the props types                                                                               | Design                                | Re-export `Tabs*Props` types from the family barrel                                                        |
| No keyboard, activation, tab-order, hydration or accessibility tests                                                          | AC-149-1…5                            | Add jsdom component tests, a hydration test and axe checks under `src/tests/tabs/`                         |
| `jsdom` and `axe-core` are not `atlas-vue` devDependencies (both are only in the lockfile through other workspaces)           | AC-149-1…5                            | Add both as exact-pinned devDependencies of `atlas-vue`                                                    |
| Docs name `styles/atlas-vue.css` as the source of the tab styles                                                              | Package rule (docs with every change) | Update `docs/components/Tabs.md`                                                                           |

## Technical Context

Taken from the spec's **Stack** field and **Design** section, and checked against `packages/libs/atlas-vue/`.

**Language/Version**: TypeScript 7 and Vue 3.5 SFCs (`<script setup lang="ts">`)

**Primary Dependencies**: Vue 3.5, class-variance-authority 0.7 (no variants are needed for Tabs, see research R5), Tailwind CSS 4 (theme tokens and `@layer components`), `@atlas-vue/primitive` (`AtlasPrimitive`, `resolveElement`), `@atlas-vue/composables` (`createContext`, `useAtlasId`, `useControllable`, `useCollection`, `useRovingFocus`, plus the existing `useDisabledControl`)

**Storage**: N/A (in-memory component state only)

**Testing**: Vitest 5 (`vitest.config.ts`: `environment: "node"`, `include: src/tests/**/*.test.ts`). Component tests opt into jsdom 27 per file. `vue/server-renderer` for server rendering. `axe-core` for accessibility checks. All checks run on GitHub-hosted Actions only (see Constitution Check G-1).

**Target Platform**: Browsers (ES modules) and Vue server rendering with hydration

**Project Type**: Library. One component family in the `atlas-vue` package (npm workspace `packages/libs/atlas-vue`)

**Performance Goals**: No runtime target. The fixed bundle-size caps in `packages/libs/atlas-vue/AGENTS.md` (D59) must hold. Only the owner may change them.

**Constraints**: Only the runtime dependencies Vue, class-variance-authority, clsx and ts-pattern are allowed. No Reka UI code. Use `@atlas-vue/...` aliases and no `../` imports (`domain-imports` lint). Every public export needs JSDoc and `any` is not allowed. Tests go in `src/tests`. Behaviour changes go into the docs in the same PR.

**Scale/Scope**: Four parts and one stylesheet. About 8 test files. Small edits to `index.ts`, `TabsContent.vue`, `styles/atlas-vue.css`, `package.json` and `docs/components/Tabs.md`.

No NEEDS CLARIFICATION remains. The unknowns are resolved in [research.md](./research.md).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

Source: `.specify/memory/constitution.md` v1.0.0.

| Rule                       | Applies | Pre-design | Post-design | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------------------- | ------- | ---------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | Yes     | PASS       | PASS        | Validation runs only in the `quality` job of `.github/workflows/ci.yml` (`ubuntu-latest`, hosted), which runs lint, typecheck, build, `lint:package` and `npm test` on `pull_request`. `packages/libs/atlas-vue/AGENTS.md` says "CI is currently disabled; these local checks are the gate". That conflicts with G-1 and the root `AGENTS.md`, and is out of date: the `quality` job is active. The plan follows G-1. No local, Capy, VM or GKE runs. See [quickstart.md](./quickstart.md). |
| G-2 No secrets in Git      | Yes     | PASS       | PASS        | No credentials or env files are involved                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| G-3 Fail closed            | Yes     | PASS       | PASS        | A missing root context throws through `createContext`. An unknown `defaultValue` warns in dev, and no tab is then selected. No access decisions are involved.                                                                                                                                                                                                                                                                                                                               |
| G-4 Additive cloud IAM     | No      | N/A        | N/A         | No infrastructure. No GCP change, so `infra/atlas-terraform/AGENTS.md` is not triggered.                                                                                                                                                                                                                                                                                                                                                                                                    |
| G-5 Approval gates         | Yes     | PASS       | PASS        | Library only, with no deploy. Review gates (CodeRabbit on the current head, owner review) and merge authorisation are kept. This plan grants no merge authority.                                                                                                                                                                                                                                                                                                                            |
| G-6 One owner per contract | Yes     | PASS       | PASS        | `atlas-vue` owns the Tabs API ([contracts/tabs-component-api.md](./contracts/tabs-component-api.md)). Consumers use the root entry.                                                                                                                                                                                                                                                                                                                                                         |
| G-7 Reproducible builds    | Yes     | PASS       | PASS        | New devDependencies are pinned exactly (`jsdom` 27.4.0, `axe-core` 4.14.1, both already in `package-lock.json`). The lockfile update is committed.                                                                                                                                                                                                                                                                                                                                          |
| G-8 One spec, one concern  | Yes     | PASS       | PASS        | Only the Tabs family. Plan artifacts do not reference other specs.                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Atlas Execution & Merge    | Yes     | PASS       | PASS        | Same as G-1 and G-5                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

**Gate result: PASS.** No violation needs justification.

## Project Structure

### Documentation (this feature)

```text
.specify/features/149-atlas-vue-tabs/
├── spec.md              # symlink → specs/149-atlas-vue-tabs.md (approved; never edited)
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   └── tabs-component-api.md   # Phase 1
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
├── package.json                         # + devDependencies: jsdom 27.4.0, axe-core 4.14.1 (exact)
├── src/
│   ├── components/Tabs/
│   │   ├── index.ts                     # parts + `export type { Tabs*Props }`; injectTabsRootContext
│   │   ├── context.ts                   # unchanged
│   │   ├── TabsRoot.vue                 # unchanged unless tests show gaps
│   │   ├── TabsList.vue                 # unchanged unless tests show gaps
│   │   ├── TabsTrigger.vue              # unchanged unless tests show gaps
│   │   ├── TabsContent.vue              # fix: forceMount keeps content mounted
│   │   └── tabs.css                     # NEW: @layer components { .atlas-tabs-* }
│   ├── styles/atlas-vue.css             # remove moved .atlas-tabs-* rules
│   ├── types/tabs.ts                    # JSDoc for unmountOnHide/forceMount interaction
│   └── tests/tabs/
│       ├── tabsIds.test.ts              # existing (R-149-6)
│       ├── tabsHydration.test.ts        # NEW AC-149-4
│       ├── tabsKeyboard.test.ts         # NEW AC-149-1
│       ├── tabsActivation.test.ts       # NEW AC-149-2
│       ├── tabsSemantics.test.ts        # NEW AC-149-3, R-149-2/3/5
│       ├── tabsPanels.test.ts           # NEW R-149-5 hidden/unmountOnHide/forceMount
│       ├── tabsAccessibility.test.ts    # NEW AC-149-5 (axe-core)
│       └── renderTabs.ts                # NEW shared jsdom mount helper (not a test file)
docs/components/Tabs.md                  # CSS source location, forceMount/unmountOnHide note
```

**Structure Decision**: The spec's Design draws `tests/` inside
`src/components/Tabs/`. Tests go in `src/tests/tabs/` instead because
`vitest.config.ts` only includes `src/tests/**/*.test.ts`, the package rule says
"put tests in `src/tests`", and the existing Tabs test is already there
(research R6). Every other file follows the Design tree.

## Complexity Tracking

No constitution violations. This section is not needed.
