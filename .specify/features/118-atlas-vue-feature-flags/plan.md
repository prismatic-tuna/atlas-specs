# Implementation Plan: atlas-vue feature flags

**Branch**: `118-atlas-vue-feature-flags` | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/118-atlas-vue-feature-flags/spec.md`

**Note**: This plan was produced by `/speckit-plan`. Technical context comes from
the spec's Stack field and Design section.

## Summary

atlas-vue gives apps a vendor-neutral way to read feature flags. An app passes a
`FlagAdapter` that wraps its own Unleash or Flagsmith client, and components read
flags through `useFlags()` expressions. Every failure falls back to off or to the
payload fallback (D-118-1). The flags code ships as separate entries
(`atlas-vue/flags`, `/unleash`, `/flagsmith`), and `atlas-vue/testing` includes
a contract kit.

**Most of this already exists** in `packages/libs/atlas-vue/src/flags/`
(research R1). This plan keeps that code and closes four gaps against the spec
(see [Gap analysis](#gap-analysis)): pre-ready reads, contract-kit strictness,
proof that entries are isolated, and the scope of the size budgets.

## Technical Context

**Language/Version**: TypeScript 7, Vue 3.5 (Composition API, `computed`, `inject`/`provide`)

**Primary Dependencies**: `vue` (peer). `@atlas-vue/utils` (`isDev`). Vendor SDKs `unleash-proxy-client` 3.8.3 and `flagsmith` 10.0.0 are **devDependencies only**, used in tests (D-118-2).

**Storage**: N/A (in-memory store per app)

**Testing**: Vitest 5 (`environment: node`, `src/tests/**/*.test.ts`), plus bundle and size tests over `dist/`, and publint/attw. All run in the CI `quality` job.

**Target Platform**: Browser (client-side rendering) and Node SSR (store provided, adapter not started)

**Project Type**: Library (Vite 8 library build with multiple ES entries)

**Performance Goals**: Reads are synchronous cache lookups. Expressions re-evaluate only when the store's `version` changes.

**Constraints**: The root entry contains no flag code. Size budgets stay as they are (flags 3,700 B raw / 1,800 B gzip, Unleash 1,010 / 605, Flagsmith 1,360 / 770). No vendor code ships. Nothing throws into the app.

**Scale/Scope**: One adapter per app. Contract coverage for 3 adapters (memory, Unleash, Flagsmith).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Status | Evidence                                                                                                                                                          |
| -------------------------- | ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | PASS   | All checks run in the `quality` job of `.github/workflows/ci.yml` on `ubuntu-latest` ([quickstart](quickstart.md)). No local, VM or cluster step.                 |
| G-2 No secrets in Git      | PASS   | Tests use fake clients and mocked `fetch`. Examples hold no tokens. Adapter docs require frontend or client-side keys only.                                       |
| G-3 Fail closed            | PASS   | D-118-1 applies it directly. GAP-1 closes a pre-ready path that could turn a flag on.                                                                             |
| G-4 Additive cloud IAM     | N/A    | No infrastructure.                                                                                                                                                |
| G-5 Approval gates         | PASS   | Library change only. No deploy step.                                                                                                                              |
| G-6 One owner per contract | PASS   | atlas-vue owns `FlagAdapter` and the contract kit. Vendor APIs are consumed through structural client interfaces.                                                 |
| G-7 Reproducible builds    | PASS   | No new dependencies. Vendor SDKs are pinned exactly. The lockfile is already committed. The existing caret ranges on other tools are not touched by this feature. |
| G-8 One spec, one concern  | PASS   | Scope is flags only. `atlas-vue/flags/router` (route guards) is explicitly left out (research R6).                                                                |
| Execution & merge          | PASS   | No merge or deploy authority is assumed. Normal PR gates apply.                                                                                                   |

**Post-design re-check (after Phase 1)**: still PASS on every rule. The design
adds no dependencies, infrastructure or new entries. It only tightens existing
behaviour and tests.

## Gap analysis

Requirements already met by the existing code, with no change needed: R-118-1,
R-118-2, R-118-5 (timer), R-118-6 (queue), R-118-7, R-118-8, R-118-11, and the
"root entry" half of R-118-12.

| Gap       | Requirement                        | Current behaviour                                                                                                               | Planned change                                                                                        | Files                                                    |
| --------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| **GAP-1** | R-118-3, R-118-4, R-118-5, D-118-1 | Before ready, `read()` falls through to `adapter.read()` for keys not in bootstrap, so a warm vendor cache can turn a flag on   | While not ready, answer only from `bootstrap`. Once ready, answer only from the adapter (research R3) | `src/flags/store.ts`, `src/tests/flags/flags.test.ts`    |
| **GAP-2** | R-118-10                           | The contract passes vacuously when `probeKeys` is empty or `start` fails. Messages don't name the rule. There is no order check | Apply the checks and error format in [contracts/flag-adapter.md](contracts/flag-adapter.md)           | `src/flags/contract.ts`, `src/tests/flags/flags.test.ts` |
| **GAP-3** | R-118-9, R-118-12                  | No check that flags entries avoid component code or vendor SDK code                                                             | Add a source-graph check for components and a `dist` check for vendor imports (research R5)           | `src/tests/flags/bundleSize.test.ts`                     |
| **GAP-4** | AC-118-3                           | The Unleash and Flagsmith budgets measure only the entry file, although the test names say "and its exclusive chunks"           | Measure the entry plus the chunks that are not shared with the root or `flags.js`. Caps stay the same | `src/tests/flags/bundleSize.test.ts`                     |

Risk: GAP-4 may push an entry over its cap if shared code is now counted. If
that happens, either reduce the code or raise the budget through the D62
amendment process. Do not quietly change the measurement.

## Project Structure

### Documentation (this feature)

```text
.specify/features/118-atlas-vue-feature-flags/
├── spec.md              # symlink to specs/118-atlas-vue-feature-flags.md (approved; read-only)
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── flag-adapter.md      # FlagAdapter + runFlagAdapterContract
│   └── package-entries.md   # entries, useFlags(), installation
└── tasks.md             # Phase 2 (/speckit-tasks — not created here)
```

### Source Code

```text
packages/libs/atlas-vue/
├── package.json                 # exports: ./flags, ./flags/unleash, ./flags/flagsmith, ./testing
├── vite.config.ts               # lib entries flags, flags/unleash, flags/flagsmith, testing
├── src/
│   ├── flags.ts                 # entry atlas-vue/flags → re-exports flags/index.ts
│   ├── testing.ts               # entry atlas-vue/testing → runFlagAdapterContract
│   ├── plugin.ts                # createAtlas({ flags }) — type-only import of FlagsPlugin
│   ├── flags/
│   │   ├── index.ts             # useFlags, memoryFlags, installFlags, defineFlagAdapter, types
│   │   ├── types.ts
│   │   ├── store.ts             # GAP-1
│   │   ├── useFlags.ts
│   │   ├── expr.ts
│   │   ├── memory.ts
│   │   ├── contract.ts          # GAP-2
│   │   ├── unleash.ts           # entry atlas-vue/flags/unleash
│   │   ├── flagsmith.ts         # entry atlas-vue/flags/flagsmith
│   │   ├── adapters/{unleash,flagsmith}.ts
│   │   └── router.ts            # out of scope (route guards) — untouched
│   └── tests/flags/
│       ├── flags.test.ts        # GAP-1, GAP-2 cases
│       ├── unleash.test.ts
│       ├── flagsmith.test.ts
│       └── bundleSize.test.ts   # GAP-3, GAP-4
```

**Structure Decision**: Keep the existing layout. It differs from the spec's
Design tree only internally: adapters live in `adapters/`, the composable and
expressions are in separate modules, and tests live under `src/tests/flags/`
because of the Vitest include pattern. The public entries match **Delivers**
exactly (research R2).

## Complexity Tracking

No constitution violations to justify.
