# Implementation Plan: atlas-vue behaviour composables

**Branch**: `claude/speckit-run-179692370012737` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/115-atlas-vue-behaviour-composables/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Deliver the generic behaviour composables of `atlas-vue` in
`packages/libs/atlas-vue/src/composables/`, exported through the alias
`@atlas-vue/composables`: context, ids, controllable state, collections, roving
focus, presence, a page-wide top-layer stack, dismissal, anchored positioning
(CSS anchor positioning first, JavaScript fallback second), anchored layers,
delayed flags, a polite announcer, a small typed state-chart runner, and
native-input restoration. Composables return state, refs and attributes only,
never markup, and import no component, locale message, style or feature module.

The folder already holds an earlier version of most of these files (see
[research.md § R-1](./research.md#r-1-existing-code-versus-the-design-layout)).
The work is therefore **reconcile and complete**: align file names and the
barrel to the Design, add what is missing (`usePresence` and `usePosition`
exports, `src/composables/tests/`), prove every requirement with tests, and add
the lint boundary with its negative test.

## Technical Context

**Language/Version**: TypeScript 7 (strict, no `any`), Vue 3.5 (Composition API, `useId()`)

**Primary Dependencies**: `vue` only. No new runtime dependency (D-115-2: built-in state-chart runner)

**Storage**: N/A (one module-level reactive top-layer stack per page; see [data-model.md](./data-model.md#topLayerStack))

**Testing**: Vitest 5 with jsdom 27 environment; fake timers for `useDelayedFlag`; Vitest type tests (`expectTypeOf`, typecheck mode) for the machine; ESLint rule tests for the import boundary

**Target Platform**: Evergreen browsers. CSS anchor positioning where `CSS.supports` reports it, JavaScript fallback elsewhere; SSR-safe ids via `useId()`

**Project Type**: Library (internal module of the `atlas-vue` package, built with Vite 8)

**Performance Goals**: No script work on scroll when the CSS engine is active (D-115-1). Composables are tree-shakable named exports and must not move the package's fixed bundle-size caps

**Constraints**: No rendering; no imports of components, locale messages, styles or feature modules (R-115-15); `Side` and `Align` types defined in this folder; JSDoc on every public export; `@atlas-vue/...` aliases instead of `../`; builds, tests and checks run only on GitHub-hosted Actions (G-1)

**Scale/Scope**: 17 public functions plus `setPositionEngine`, `resetTopLayer` and their public types; 14 implementation files; one test suite per composable

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Status                        | How the plan complies                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| -------------------------- | ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | PASS, with a flagged conflict | Every check in [quickstart.md](./quickstart.md) runs on GitHub-hosted Actions. The package guide (`packages/libs/atlas-vue/AGENTS.md`) says "CI is currently disabled; these local checks are the gate". That contradicts G-1 and the repository `AGENTS.md`, which win. If hosted Actions is unavailable, queue or escalate; do not fall back to local, agent or cluster compute ([research.md § R-13](./research.md#r-13-where-acceptance-checks-run)). |
| G-2 No secrets in Git      | N/A                           | No credentials or configuration involved.                                                                                                                                                                                                                                                                                                                                                                                                                 |
| G-3 Fail closed            | PASS                          | `inject()` outside its provider throws (R-115-1). `useAtlasId` outside a component setup throws instead of inventing an id. An unknown engine name for `setPositionEngine` is a type error. Unknown machine events are a type error at compile time; at run time they are ignored, as R-115-13 requires (a specified behaviour, not a silent default granting access).                                                                                    |
| G-4 Additive cloud IAM     | N/A                           | No infrastructure.                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| G-5 Approval gates         | N/A                           | Library code; no deployment. Existing review and merge gates stay in force.                                                                                                                                                                                                                                                                                                                                                                               |
| G-6 One owner per contract | PASS                          | `atlas-vue` owns these composables; consumers use only `@atlas-vue/composables` ([contracts/composables-api.md](./contracts/composables-api.md)).                                                                                                                                                                                                                                                                                                         |
| G-7 Reproducible builds    | PASS                          | No new dependency; versions come from the committed lockfile and pinned toolchain.                                                                                                                                                                                                                                                                                                                                                                        |
| G-8 One spec, one concern  | PASS                          | Plan artifacts name files and modules, never other specs. Family-specific composables found in the folder are out of scope and left to their owners ([research.md § R-2](./research.md#r-2-out-of-scope-composables-already-in-the-folder)).                                                                                                                                                                                                              |

**Post-design re-check (after Phase 1)**: PASS. The contracts add no dependency,
no rendering and no cross-module import; the lint boundary
([contracts/lint-boundary.md](./contracts/lint-boundary.md)) enforces R-115-15
mechanically. The two open conflicts with the package guide (CI and test folder)
are recorded below and do not require a constitution exception.

## Project Structure

### Documentation (this feature)

```text
.specify/features/115-atlas-vue-behaviour-composables/
├── spec.md              # Symlink to the approved spec (read-only)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   ├── composables-api.md   # Public TypeScript surface of @atlas-vue/composables
│   └── lint-boundary.md     # Import boundary rule and its negative test
└── tasks.md             # Phase 2 output (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
├── src/composables/
│   ├── index.ts              # barrel behind alias @atlas-vue/composables
│   ├── types.ts              # Side, Align, PositionEngine, shared public types (R-115-15)
│   ├── createContext.ts
│   ├── useAtlasId.ts
│   ├── useControllable.ts    # useControllable, useControllableProp
│   ├── useCollection.ts
│   ├── useRovingFocus.ts
│   ├── usePresence.ts
│   ├── useTopLayer.ts        # useTopLayer, resetTopLayer
│   ├── useDismiss.ts
│   ├── usePosition.ts        # usePosition, setPositionEngine
│   ├── useAnchoredLayer.ts
│   ├── useDelayedFlag.ts
│   ├── useAnnouncer.ts
│   ├── machine.ts            # createMachine, useMachine (renamed from useMachine.ts)
│   ├── restoreNative.ts      # restoreNativeChecked, restoreNativeValue (merged from two files)
│   └── tests/
│       ├── <composable>.test.ts   # one per composable
│       └── machine.test-d.ts      # type tests (AC-115-5)
├── vitest.config.ts          # include src/composables/tests/**; typecheck for *.test-d.ts
└── tsconfig.json             # alias @atlas-vue/composables (verify present)

eslint-rules/                 # repository lint rules (location per existing domain-imports rule)
└── <boundary rule test>      # AC-115-6 negative test
```

**Structure Decision**: Follow the spec's Design layout inside the existing
`atlas-vue` package. `types.ts` is added because R-115-15 requires shared types
such as `Side` and `Align` to be defined in this folder; it is internal plumbing,
re-exported through `index.ts`. Tests live in `src/composables/tests/` as the
Design states, which differs from the package guide's `src/tests`
([research.md § R-3](./research.md#r-3-test-location)).

## Open items for the owner

These do not block planning, but must be resolved before merge:

1. **Hosted CI availability** (G-1). The package guide says CI is disabled. Acceptance needs hosted Actions runs; if they are unavailable, the work is queued or escalated.
2. **Test folder**: spec Design (`src/composables/tests/`) versus package guide (`src/tests`). The plan follows the approved spec and configures Vitest to pick it up; confirm, or amend the spec.
3. **Family-specific composables** in `src/composables/` (`useBusy`, `useForm`, `useField`, `useDisabledControl`, `useToast`, `useHasText`, `useDescribedByParts`). If any of them breaks the new boundary rule, the rule is **not** weakened; the finding goes to the owner ([research.md § R-2](./research.md#r-2-out-of-scope-composables-already-in-the-folder)).

## Complexity Tracking

No constitution violations to justify.
