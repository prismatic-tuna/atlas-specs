# Implementation Plan: atlas-vue Primitive

**Branch**: `113-atlas-vue-primitive` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/113-atlas-vue-primitive/spec.md` (symlink to `specs/113-atlas-vue-primitive.md`, approved, read-only)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Deliver the Primitive building block of `atlas-vue` in
`packages/libs/atlas-vue/src/components/Primitive/`: `AtlasPrimitive` (renders
`as`, default `div`, no children for void tags), `AtlasSlot` (the `asChild` path:
clones one child with merged props, otherwise renders the children unchanged and
warns in development), `mergeSlotProps` (class/style merge, child attrs win, child
handler first, and `preventDefault()` skips the parent handler),
`usePrimitiveElement`/`resolveElement` (walks components down to the first real
element, with limits of 50 nested components and 1,000 sibling nodes), and
`PrimitiveProps`/`AsTag`/`primitiveProps`. All are exported through
`@atlas-vue/primitive`.

The work starts from existing code. The folder already has render-function `.ts`
versions of most deliverables (`Primitive.ts`, `Slot.ts`, `mergeSlotProps.ts`,
`usePrimitiveElement.ts`, `index.ts`). The work is to:

1. Convert the components to the `Primitive.vue` / `Slot.vue` files in the spec's
   Design.
2. Move the prop types from `src/types/primitive.ts` into `Primitive/types.ts` so
   the folder imports nothing outside the allowed set (R-113-7).
3. Make the lint boundary stricter and add a negative test (AC-113-5).
4. Add the missing component tests (AC-113-1, AC-113-2 and AC-113-4) and extend
   the existing `mergeSlotProps` tests (AC-113-3).

See [research.md](./research.md) for the reasoning behind each decision.

## Technical Context

**Language/Version**: TypeScript, using the version pinned in the repository
(`typescript` 5.9.3 in `package-lock.json`); Vue 3.5 SFCs (`vue` ^3.5.45). The spec's
Stack says "TypeScript 7". That upgrade belongs to the toolchain, not this spec, and
this plan does not do it. See research R1.

**Primary Dependencies**: `vue` ^3.5 (peer), `ts-pattern` ^5.9 (runtime), and
`isDev()` from `@atlas-vue/utils`. Nothing else.

**Storage**: N/A

**Testing**: Vitest 5 (`vitest` ^5.1.2) using the package's
`src/tests/**/*.test.ts` include. Component tests run in jsdom 27 (pinned at
27.4.0 in the lockfile) through a per-file `// @vitest-environment jsdom`
directive. Lint-rule tests use `node --test eslint-rules/*.test.js`
(`npm run test:lint-rules`).

**Target Platform**: Browsers (ESM library). Server-side rendering must only
produce valid markup.

**Project Type**: Library (one component folder inside the `atlas-vue` workspace
of the monorepo)

**Performance Goals**: The package's fixed bundle-size caps (builder plus
exclusive chunks: 27,860 / 10,690 bytes raw / gzip; no-array consumer: 56,990 /
17,110 and 57,380 / 17,200) must hold. Caps are never raised. If a cap is
exceeded, the exact bytes go to the owner.

**Constraints**: The tree walk stops after 50 nested components or 1,000 sibling
nodes (D-113-2). Imports are limited to `vue`, `ts-pattern`, `@atlas-vue/utils`
and files in the same folder (R-113-7). Imports use `@atlas-vue/...` aliases, never
`../`. Every public export has JSDoc, and `any` is not used.

**Scale/Scope**: About 6 source files and about 5 test files. Every atlas-vue
component family renders through this folder.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Status          | How this plan complies                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| -------------------------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | PASS (see note) | Lint, `test:lint-rules`, typecheck, build, `lint:package` and `npm test` (including the bundle-size tests) are accepted only from the GitHub-hosted `ci.yml` job on the PR. Nothing is accepted from agent compute, a developer machine, `atlas-sandbox` or GKE. **Note:** `packages/libs/atlas-vue/AGENTS.md` says "CI is currently disabled; these local checks are the gate". That conflicts with G-1 and the root `AGENTS.md`, and the constitution wins. If hosted Actions is unavailable, the work is queued or escalated. No checks are run locally. |
| G-2 No secrets in Git      | PASS            | No credentials or env files are involved.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| G-3 Fail closed            | PASS            | The tree walk returns `undefined` when it reaches a limit or finds no element. It never returns a guessed element. `AtlasSlot` renders children unchanged and warns instead of silently dropping attributes.                                                                                                                                                                                                                                                                                                                                                |
| G-4 Additive cloud IAM     | N/A             | No cloud changes.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| G-5 Approval gates         | PASS            | Nothing is deployed. Merging still needs explicit owner authorisation and the gates to pass.                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| G-6 One owner per contract | PASS            | `PrimitiveProps`, `AsTag` and `primitiveProps` move to the Primitive folder, which becomes their single owner. `src/types` re-exports them and no longer defines them (research R3).                                                                                                                                                                                                                                                                                                                                                                        |
| G-7 Reproducible builds    | PASS            | No new unpinned tools. `jsdom` is added to `atlas-vue` devDependencies at the version already in the lockfile, and the lockfile is updated in the same PR. The TS 7 bump is deliberately left out (R1).                                                                                                                                                                                                                                                                                                                                                     |
| G-8 One spec, one concern  | PASS            | This work covers only the Primitive. Toolchain upgrades and changes to other component families are out of scope.                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Atlas Execution and Merge  | PASS            | The same as G-1 and G-5.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |

**Post-design re-check (after Phase 1)**: PASS. The design adds no dependencies
outside the allowed set. The lint rule enforces R-113-7. Every check runs in hosted
CI. There are no violations, so Complexity Tracking is empty.

## Project Structure

### Documentation (this feature)

```text
.specify/features/113-atlas-vue-primitive/
├── spec.md              # Symlink to approved spec (read-only)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   └── primitive-api.md # Phase 1 output: public API contract of @atlas-vue/primitive
└── tasks.md             # Phase 2 output (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
├── package.json                         # + devDependency jsdom (version already in the lockfile)
├── src/
│   ├── components/Primitive/
│   │   ├── index.ts                     # @atlas-vue/primitive: the full public surface
│   │   ├── Primitive.vue                # replaces Primitive.ts
│   │   ├── Slot.vue                     # replaces Slot.ts
│   │   ├── mergeSlotProps.ts            # kept; behaviour checked against R-113-4
│   │   ├── usePrimitiveElement.ts       # kept; resolveElement + usePrimitiveElement
│   │   └── types.ts                     # NEW: PrimitiveProps, AsTag, primitiveProps (moved)
│   ├── types/
│   │   ├── primitive.ts                 # becomes a re-export of @atlas-vue/primitive types (R3)
│   │   └── index.ts                     # unchanged public names
│   └── tests/components/Primitive/      # spec's "tests/" (R4)
│       ├── Primitive.test.ts            # AC-113-1, AC-113-2 (jsdom)
│       ├── Slot.test.ts                 # AC-113-2, R-113-3 edge cases (jsdom)
│       ├── mergeSlotProps.test.ts       # AC-113-3 (moved from src/tests/components/)
│       └── usePrimitiveElement.test.ts  # AC-113-4 (jsdom)
eslint.config.js                         # stricter Primitive-only import rule (R5)
eslint-rules/domain-imports.test.js      # AC-113-5 negative cases
docs/components/Primitive.md             # updated in the same PR (package rule: docs change with the API)
```

**Structure Decision**: This is a single library folder inside the existing
`atlas-vue` workspace. The source layout follows the spec's Design tree exactly.
Tests go in `src/tests/components/Primitive/` instead of
`src/components/Primitive/tests/`. The Vitest include is `src/tests/**/*.test.ts`,
and the package rule says tests belong in `src/tests`. A `tests/` folder inside the
component would never run. See R4.

## Complexity Tracking

No constitution violations to justify.
