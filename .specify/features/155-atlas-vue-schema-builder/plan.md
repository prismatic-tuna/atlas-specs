# Implementation Plan: atlas-vue schema builder

**Branch**: `155-atlas-vue-schema-builder` | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/155-atlas-vue-schema-builder/spec.md`

**Note**: This plan was produced by `/speckit-plan`. Git was not run, so the
branch name is the feature directory name and was not read from a checkout.

## Summary

Add the public entry `atlas-vue/builder`. It renders a component tree from a
JSON-like schema whose nodes name **registry keys**, never component names.

- Props are filtered by a security policy that is active in every mode.
- State is bound by dot path and updated without mutation.
- Events call named actions owned by the app.
- `if` takes a small JSON condition language that fails closed.
- Work is bounded: 32 levels and 2,000 nodes for rendering; 16 levels and
  2,000 terms for conditions.

The implementation is a pure planner (`render.ts`) feeding an `h()` render
function in `AtlasBuilder.ts`. It is deterministic, so it is SSR-safe. A
separate internal `@atlas-vue/registry` module holds app and provided
registries. See [research.md](research.md) for each decision.

## Technical Context

**Language/Version**: TypeScript 7; Vue 3.5 (spec Stack)

**Primary Dependencies**: `vue` 3.5 (peer); `@atlas-vue/utils` (`warnOnce`, `isDev`). No new runtime dependencies.

**Storage**: N/A. The library does not fetch or store schemas (out of scope).

**Testing**: Vitest 5 for unit, component and SSR-hydration tests; `npm run typecheck` for type tests; the package's size test after the Vite 8 build

**Target Platform**: Browser and server rendering (Vue SSR + hydration)

**Project Type**: Library: a new public entry in the existing `atlas-vue` package

**Performance Goals**: Rendering ≤ 32 levels / 2,000 nodes; conditions ≤ 16 levels / 2,000 terms; the entry stays within its per-entry size budget. The budget value is resolved by research R1: it is measured in CI and set in the implementation PR, and the reviewer approves it.

**Constraints**: Deterministic output (no time, random values or `window` in planning); no runtime schema validation in `define*`; fail closed on all bad input; untrusted mode is the default (research R11); checks run only on GitHub-hosted Actions

**Scale/Scope**: 7 builder source files plus the `registry/` module; 3 contracts; 8 acceptance criteria

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                             | Status     | How the plan complies                                                                                                                                                                                          |
| -------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only               | PASS       | All checks in [quickstart.md](quickstart.md) run on GitHub-hosted Actions. Nothing relies on local compute, the retired VM or GKE.                                                                             |
| G-2 No secrets in Git            | PASS (N/A) | There are no credentials or config files.                                                                                                                                                                      |
| G-3 Fail closed                  | PASS       | Unknown or disallowed keys, malformed or over-bound conditions, rejected paths and unknown actions all render nothing or do nothing (D-155-3). Trust is opt-in: `untrusted` defaults to `true` (research R11). |
| G-4 Additive cloud IAM           | PASS (N/A) | There is no GCP change, so the infra repository policy is not triggered.                                                                                                                                               |
| G-5 Approval gates               | PASS       | This is a library change only. Merging does not deploy, and existing review and merge gates are kept.                                                                                                          |
| G-6 One owner per contract       | PASS       | The `atlas-vue` package owns `atlas-vue/builder` and its schema format. `@atlas-vue/registry` is internal.                                                                                                     |
| G-7 Reproducible builds          | PASS       | No new dependencies are planned. Any dev dependency added must be pinned, with the lockfile committed.                                                                                                         |
| G-8 One spec, one concern        | PASS       | The plan and its artifacts reference no other spec.                                                                                                                                                            |
| Execution and merge requirements | PASS       | The plan grants no merge authority.                                                                                                                                                                            |

**Post-design re-check (after Phase 1)**: PASS. The contracts add no
dependency, network access, infrastructure or deploy surface. The
fail-closed rules are explicit in [contracts/security-policy.md](contracts/security-policy.md)
and [contracts/schema-format.md](contracts/schema-format.md). There are no
violations, so Complexity Tracking is empty.

## Project Structure

### Documentation (this feature)

```text
.specify/features/155-atlas-vue-schema-builder/
├── spec.md              # symlink to the approved spec (read-only)
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── public-api.md
│   ├── schema-format.md
│   └── security-policy.md
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/src/
├── builder/
│   ├── index.ts         # entry atlas-vue/builder: AtlasBuilder, defineRegistry, defineSchema,
│   │                    #   provideAtlasBuilder (re-export), evaluateCondition, types
│   ├── AtlasBuilder.ts  # defineComponent + h() render, state/controlled logic, slots
│   ├── define.ts        # defineRegistry, defineSchema (identity) + SchemaFor/PropsOf types
│   ├── render.ts        # pure planner: resolution, if, policy, bind/on, traversal limits
│   ├── condition.ts     # tri-state evaluator with depth/term bounds
│   ├── policy.ts        # blocked names/prefixes, URL schemes, untrusted extras
│   └── path.ts          # parse/get/immutable set, proto-segment rejection
└── registry/            # alias @atlas-vue/registry
    └── index.ts         # installBuilder, provideAtlasBuilder, useBuilderRegistry
```

Tests sit alongside the source or in the package's existing test directory,
following its current convention:

- unit tests for `condition`, `policy`, `path` and `render`;
- component tests for `AtlasBuilder`;
- an SSR hydration test;
- a `.ts` type-test file covered by `npm run typecheck`.

Package wiring lives in the existing `atlas-vue` build and package config:

- the public entry `atlas-vue/builder`;
- the `@atlas-vue/registry` alias;
- the per-entry size budget.

**Structure Decision**: Use the spec's Design file layout unchanged, inside
the existing `packages/libs/atlas-vue` package. No new package is created.

## Implementation notes for /speckit-tasks

- Build the pure modules first (`path`, `policy`, `condition`), then the
  `render` planner, then `AtlasBuilder` and the registry. Do type tests and
  the SSR, size and entry wiring last.
- Builder-generated `onUpdate:*` and `on<Event>` listeners are added after
  the policy filter (research R6, R7). If they were added before, the `on`
  prefix rule would remove them.
- Make `untrusted` default to `true` (research R11). Test this default as its
  own case (quickstart scenario 5).
- Docs must state the following:
  - Register only components that escape their content.
  - `aria-*`, `data-*` and kebab-case props are always dropped (research R4).
  - Trusted mode requires `:untrusted="false"`.

## Open owner flags (resolved for planning, confirm in review)

1. Size budget number: measured in CI, then set and reviewed in the
   implementation PR (research R1).
2. The literal identifier rule drops `aria-*`, `data-*` and `xlink:href`
   (research R4).
3. `untrusted` defaults to `true`. The spec does not fix a default, so this
   follows its Goals and G-3 (research R11).

## Complexity Tracking

No constitution violations.
