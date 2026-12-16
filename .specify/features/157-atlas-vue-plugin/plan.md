# Implementation Plan: atlas-vue app plugin (`createAtlas`)

**Branch**: `157-atlas-vue-plugin` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/157-atlas-vue-plugin/spec.md` (symlink to `specs/157-atlas-vue-plugin.md`)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Add `createAtlas(options = {})` to the `atlas-vue` root entry. It returns a Vue
plugin that, on install, sets up the app's atlas pieces in one fixed order:
flags → policy → locale → builder, each only when given. Flags and policy are
passed in as ready Vue plugins and imported in `plugin.ts` as types only, so
the root entry never contains flag or policy code. The plugin reads no browser
API, so the same setup works in server rendering and on the hydrating client.
See [research.md](./research.md) for the decisions behind this.

## Technical Context

**Language/Version**: TypeScript 7 (with `verbatimModuleSyntax`, research R4)

**Primary Dependencies**: Vue 3.5 (`App`, `Plugin`, `createSSRApp`, `vue/server-renderer`); `@atlas-vue/locale` (`installLocale`, `LocaleOptions`); `@atlas-vue/registry` (`installBuilder`, `BuilderRegistryOptions`); flags and policy modules (types `FlagsPlugin`, `PolicyPlugin`, type-only). Vue Router 5 is in the Stack but not used here (router guards are out of scope).

**Storage**: N/A

**Testing**: Vitest 5 (unit, order and server-render tests in the Node environment); a bundle test on the Vite 8 build output. All run via `npm run test` / the package build on GitHub-hosted Actions only.

**Target Platform**: Browser (hydrating client) and Node (server rendering)

**Project Type**: Library (part of the `atlas-vue` package in the monorepo)

**Performance Goals**: No extra cost: install is four guarded calls. Size goal is structural: zero flag/policy code in the root entry (AC-157-3).

**Constraints**: No browser API reads at import or install (R-157-5); type-only imports for flags/policy (R-157-3); no new dependencies (G-7).

**Scale/Scope**: Two source files (`src/plugin.ts` new, `src/index.ts` edited) plus tests; one new public value export.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                           | Status | How the plan complies                                                                                                                                                          |
| ------------------------------ | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| G-1 Hosted CI only             | PASS   | All checks (AC-157-1…4) run on GitHub-hosted Actions; no local, VM or cluster runs ([quickstart.md](./quickstart.md)). No commands were run while planning.                    |
| G-2 No secrets in Git          | PASS   | No credentials or config files. Tests use test-double flag/policy plugins, not real Unleash clients or sessions.                                                               |
| G-3 Fail closed                | PASS   | No try/catch; installer errors go to the caller and stop later installs (research R6). Omitting a piece installs nothing and grants nothing.                                   |
| G-4 Additive cloud IAM         | N/A    | No infrastructure change; `infra/atlas-terraform` rules are not triggered.                                                                                                     |
| G-5 Approval gates             | N/A    | Library code only; no deploy.                                                                                                                                                  |
| G-6 One owner per contract     | PASS   | `LocaleOptions`, `BuilderRegistryOptions`, `FlagsPlugin`, `PolicyPlugin` are imported from their owners, not redefined. `AtlasOptions`/`createAtlas` are owned by `atlas-vue`. |
| G-7 Reproducible builds        | PASS   | No new dependencies, no lockfile change; uses pinned Stack versions.                                                                                                           |
| G-8 One spec, one concern      | PASS   | Plan covers only the `createAtlas` plugin and names no other spec.                                                                                                             |
| Execution & merge requirements | PASS   | Checks on hosted Actions only. The plan grants no merge authority; merge needs explicit owner authorisation and all gates.                                                     |

**Pre-research gate**: PASS. **Post-design re-check**: PASS (the design adds no
dependency, infrastructure, secret or cross-spec reference).

## Project Structure

### Documentation (this feature)

```text
.specify/features/157-atlas-vue-plugin/
├── spec.md              # Symlink to specs/157-atlas-vue-plugin.md (approved; not edited)
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/
│   └── create-atlas.md  # Phase 1 output: public API contract
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
└── src/
    ├── plugin.ts        # NEW: createAtlas, AtlasOptions
    └── index.ts         # EDIT: export createAtlas and type AtlasOptions
```

Tests (unit, order, server-render, bundle) go in the package's existing test
layout; the exact file paths are set in tasks.md.

**Structure Decision**: Single library package, `packages/libs/atlas-vue/`, as
given in the spec's Design section. No new package or folder.

## Complexity Tracking

No constitution violations; nothing to justify.
