# Implementation Plan: atlas-vue route guards

**Branch**: `154-atlas-vue-route-guards` | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/154-atlas-vue-route-guards/spec.md` (symlink to `specs/154-atlas-vue-route-guards.md`, read-only)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Deliver a generic route guard, `atlasGuard` in `atlas-vue/router`, that runs
pluggable **gates** on route `meta` (in `beforeEach`, before lazy chunks load)
and on component options (in `beforeResolve`). Deliver two gates, each in its
own entry: `flagGate` in `atlas-vue/flags/router` and `policyGate` in
`atlas-vue/policy/router`. The guard fails closed, reports the most urgent
denial, cannot loop, and rechecks the open page whenever a gate reports a change.

Research ([research.md](research.md), Finding 0) showed that the three entries,
their build wiring and most tests **already exist** in `packages/libs/atlas-vue`.
The approach is to verify the existing code against R-154-1 … R-154-10 and close
five gaps:

| Gap | Requirement                 | Change                                                                                                                            |
| --- | --------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| G-1 | R-154-10, AC-154-7          | Augment `vue-router`'s `RouteMeta` in the router entry (type-only `PolicyRule` import) and add `src/tests/router/types.test-d.ts` |
| G-2 | R-154-4, AC-154-3           | Treat a synchronous throw from `whenReady()` as a failed wait (deny `forbidden`) and add a test                                   |
| G-3 | AC-154-8                    | Get the owner to ratify the "Proposed D79" router size caps. Do not edit them (D59)                                               |
| G-4 | AC-154-8, D-154-2           | Add `vue-router` to `rollupOptions.external`                                                                                      |
| G-5 | Constitution G-1, docs rule | Update package `AGENTS.md` (hosted CI; add the router size test to the command list) and `docs/policy.md` §5 (typed `RouteMeta`)  |

## Technical Context

**Language/Version**: TypeScript 7 (`@tsconfig/strictest`), Vue 3.5 SFC/TS

**Primary Dependencies**: Vue 3.5 (peer); Vue Router 5 (optional peer `^5`, dev `^5.5.3`, types only in the router entry); the existing `atlas-vue/flags` store (`ATLAS_FLAGS_KEY`) and `atlas-vue/policy` store (`ATLAS_POLICY_KEY`)

**Storage**: N/A (in-memory guard state only; see [data-model.md](data-model.md))

**Testing**: Vitest 5 (`src/tests/router/*.test.ts`), `vue-tsc` type tests (`*.test-d.ts` through `tsconfig.test.json`), and the bundle-size test against `dist/`

**Target Platform**: Browsers (client navigation) and SSR in Node (no waiting on the server, D-154-3)

**Project Type**: Library: three public entries of the `atlas-vue` npm package, built by Vite 8 in library mode (ES only)

**Performance Goals**: No page chunk is loaded for a route denied by `meta` (AC-154-1). Rule checks are synchronous; the only async step is a gate's `whenReady()`

**Constraints**: The router entry must contain no flag or policy code (D-154-2). Size caps: `router.js` 1,600/800, `policy/router.js` 555/372, `flags/router.js` 530/380 bytes raw/gzip-9 (owner ratification pending, G-3). Fail closed (G-3). Checks run on hosted Actions only (G-1)

**Scale/Scope**: About 320 lines of source across three files, plus tests. Two gates; any number of matched records and named views per route

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Assessment                                                                                                                                                                                                                                                                                                                      | Status                                   |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| G-1 Hosted CI only         | Every acceptance check runs in the hosted `quality` job (`ci.yml`). The package `AGENTS.md` says "CI is currently disabled; local checks are the gate". That conflicts with G-1 and the root `AGENTS.md`, which win, so G-5 corrects it. If Actions is unavailable, queue or escalate; never run checks on agent compute or GKE | PASS                                     |
| G-2 No secrets in Git      | No credentials, config or env files are involved                                                                                                                                                                                                                                                                                | PASS                                     |
| G-3 Fail closed            | A missing store, an unsettled identity on the server, a throwing gate, a failed wait or a still-waiting gate all **deny**. An unknown flag key denies. G-2 closes the remaining synchronous-throw path                                                                                                                          | PASS (after G-2)                         |
| G-4 Additive cloud IAM     | No cloud resources                                                                                                                                                                                                                                                                                                              | N/A                                      |
| G-5 Approval gates         | This is a library change. No deploy                                                                                                                                                                                                                                                                                             | N/A                                      |
| G-6 One owner per contract | The guard consumes the flag and policy stores through their published injection keys and read APIs only. Each entry owns its own exports                                                                                                                                                                                        | PASS                                     |
| G-7 Reproducible builds    | Committed lockfile; `npm ci`; Vite pinned at `8.3.8`. No new dependencies                                                                                                                                                                                                                                                       | PASS                                     |
| G-8 One spec, one concern  | The spec covers only route gating; the plan touches only its three entries plus docs and config                                                                                                                                                                                                                                 | PASS                                     |
| Execution & merge          | Merge needs explicit owner authorisation and all gates (review, CodeRabbit on the current head, size caps). This plan grants no merge authority                                                                                                                                                                                 | PASS (merge blocked on G-3 ratification) |

**Gate result (pre-research)**: PASS. No violations, so Complexity Tracking stays empty.

**Gate result (post-design)**: PASS. The design adds only a type-only import
(erased at build, so D-154-2 holds), one config line and a try-wrap. It adds no
dependency, no cap change and no new entry.

### Spec issues found (spec not edited)

1. The **Assumes** field says "`vue-router` 4 as an optional peer", but
   **Stack** says Vue Router 5 and the package declares `^5`. The plan follows
   Stack, as the user instructed. The spec owner should fix Assumes.
2. **D-154-1** ("waiting that never settles denies") could be read as needing a
   guard timeout. The spec gives no duration, so the guard adds none: gates own
   their deadlines and both shipped gates settle (research R-4). The spec owner
   should confirm this, or supply a duration.
3. **AC-154-8** names "its size budget", but no budget is ratified. The test
   holds "Proposed D79" numbers. Only the owner may set caps (D59).

## Project Structure

### Documentation (this feature)

```text
.specify/features/154-atlas-vue-route-guards/
├── spec.md              # symlink → specs/154-atlas-vue-route-guards.md (read-only)
├── plan.md              # This file
├── research.md          # Phase 0: findings, decisions, gaps G-1…G-5
├── data-model.md        # Phase 1: types, guard state, transitions
├── quickstart.md        # Phase 1: hosted-CI validation guide
├── contracts/
│   ├── router-entry.md  # atlas-vue/router public API and guarantees
│   └── gate-entries.md  # atlas-vue/flags/router and atlas-vue/policy/router
└── tasks.md             # Phase 2 (/speckit-tasks, not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
├── package.json                     # exports ./router, ./flags/router, ./policy/router (exist); peer vue-router ^5
├── vite.config.ts                   # entries exist; G-4: add vue-router to external
├── AGENTS.md                        # G-5: hosted CI wording; add router bundleSize test to the command list
└── src/
    ├── router.ts                    # build entry; re-exports @atlas-vue/router (exists)
    ├── router/index.ts              # atlasGuard, Gate, GateFactory, Denial, DenyReason (exists)
    │                                #   G-1: RouteMeta augmentation; G-2: catch synchronous whenReady throw
    ├── flags/router.ts              # flagGate + ComponentCustomOptions.flag (exists)
    ├── policy/router.ts             # policyGate + ComponentCustomOptions.policy (exists)
    └── tests/router/
        ├── router.test.ts           # AC-154-1…6 (exists); G-2: add throwing-whenReady case
        ├── bundleSize.test.ts       # AC-154-8 (exists; caps await ratification)
        └── types.test-d.ts          # G-1: new, AC-154-7
docs/policy.md                       # G-5: §5 route gating, typed meta
```

**Structure Decision**: Keep the package's existing entry convention: a thin
`src/<entry>.ts` re-exports `src/<entry>/index.ts` through an `@atlas-vue/*`
alias. The gates stay next to the stores they read (`src/flags/`,
`src/policy/`), which keeps the router entry free of flag and policy code.
No new directories or entries are needed.

## Complexity Tracking

No constitution violations to justify.
