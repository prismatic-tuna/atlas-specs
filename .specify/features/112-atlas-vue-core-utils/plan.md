# Implementation Plan: atlas-vue core utilities

**Branch**: `112-atlas-vue-core-utils` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/112-atlas-vue-core-utils/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Add three small helpers to `packages/libs/atlas-vue/src/utils/`, available through
the alias `@atlas-vue/utils`:

- `cn(...inputs)`: joins class names. It passes its arguments straight to `clsx`.
- `isDev()`: returns `true` unless `NODE_ENV` is `"production"`, and returns `false`
  when there is no `process`. It reads `process.env.NODE_ENV` exactly as written, so
  bundlers can replace the expression with a constant.
- `warnOnce(id, message)`: does nothing in production. In development it calls
  `console.warn(message)` the first time it sees an `id`, using a module-level `Set`
  to remember ids.

The root entry also exports `cn`. The module imports nothing except `clsx`. An
ESLint `no-restricted-imports` rule scoped to `src/utils/**` enforces that. A
negative lint test proves the rule fires (see [research.md](./research.md) for the
reasons behind each choice).

## Technical Context

**Language/Version**: TypeScript 7 (from spec Stack), ES module output

**Primary Dependencies**: `clsx` 2 (runtime, the only import). `class-variance-authority` 0.7 and `ts-pattern` 5 are part of the package stack but this module does not use them (research R1).

**Storage**: N/A. The only state is an in-memory set of warned ids, one per module instance.

**Testing**: Vitest 5 unit tests in `packages/libs/atlas-vue/src/utils/tests/`. The lint negative test uses the ESLint Node API from Vitest (research R5). All of these run on GitHub-hosted Actions only.

**Target Platform**: Browsers through consumer bundlers (Vite/Rollup/esbuild/webpack), plus Node for SSR and tests. Code must work when `process` is missing.

**Project Type**: Library (internal module of the `atlas-vue` component library)

**Performance Goals**: `cn` adds nothing beyond `clsx`. In production, `warnOnce` does one cheap check and returns.

**Constraints**: No imports of Vue or `@atlas-vue/*`, and no component names in the module (R-112-4). Bundlers must be able to remove dev-only warning branches when `NODE_ENV=production` (spec Risks).

**Scale/Scope**: 3 exported functions, 1 exported type re-export (`ClassValue`), 4 source files plus tests. Every other atlas-vue module consumes it.

No item is left as NEEDS CLARIFICATION. Two assumptions about existing package tooling (ESLint flat config, alias files) are recorded in research R5/R6 and must be confirmed when the tasks run.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Applies?            | Assessment                                                                                                                                                                       | Status                 |
| -------------------------- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| G-1 Hosted CI only         | Yes                 | Unit tests, typecheck, lint and the lint negative test run only in the GitHub-hosted Actions workflow. [quickstart.md](./quickstart.md) describes CI jobs, not local or VM runs. | PASS                   |
| G-2 No secrets in Git      | No (nothing secret) | No config, credentials or `.env` involved.                                                                                                                                       | PASS                   |
| G-3 Fail closed            | Yes, weakly         | When `process` is missing, `isDev()` returns `false`. That turns diagnostics off and grants no access, so the failure direction is the safe one.                                 | PASS                   |
| G-4 Additive cloud IAM     | No                  | No infrastructure.                                                                                                                                                               | N/A                    |
| G-5 Approval gates         | No                  | Library code, no deploy. Merges follow the normal gates.                                                                                                                         | PASS                   |
| G-6 One owner per contract | Yes                 | `atlas-vue` owns the utils API. Consumers import it only through `@atlas-vue/utils` or the root entry (`cn`), as set out in [contracts/utils-api.md](./contracts/utils-api.md).  | PASS                   |
| G-7 Reproducible builds    | Yes                 | `clsx` must be pinned in `package.json`, and the lockfile change, if any, must be committed. No new tools.                                                                       | PASS (verify in tasks) |
| G-8 One spec, one concern  | Yes                 | The plan stays within the utils concern and names files, not other specs.                                                                                                        | PASS                   |
| Execution & merge          | Yes                 | No agent-compute or cluster checks. No merge authority is implied.                                                                                                               | PASS                   |

**Post-design re-check (after Phase 1)**: PASS. The design adds no dependency, service or infrastructure. The lint rule and the negative test add tooling configuration only, inside the existing package.

## Project Structure

### Documentation (this feature)

```text
.specify/features/112-atlas-vue-core-utils/
├── spec.md              # Symlink to the approved spec (read-only)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   ├── utils-api.md         # Public TypeScript API + warning message convention
│   └── import-boundary.md   # Lint-enforced dependency boundary for src/utils/
└── tasks.md             # Phase 2 output (/speckit-tasks; NOT created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
├── src/
│   ├── index.ts                 # root entry: adds `export { cn } from "./utils/cn"`
│   └── utils/
│       ├── index.ts             # barrel; alias @atlas-vue/utils
│       ├── cn.ts                # cn + ClassValue re-export
│       ├── isDev.ts
│       ├── warnOnce.ts
│       └── tests/
│           ├── cn.test.ts
│           ├── isDev.test.ts
│           ├── warnOnce.test.ts
│           ├── exports.test.ts          # barrel + root entry surface
│           └── import-boundary.test.ts  # AC-112-4 lint negative test
├── tsconfig.json                # paths: "@atlas-vue/utils" → src/utils/index.ts
├── vite.config.ts / vitest.config.ts  # resolve.alias for @atlas-vue/utils
└── eslint.config.*              # no-restricted-imports override for src/utils/**
```

**Structure Decision**: Use the single library package layout from the spec Design
section. Tests live in `src/utils/tests/`, as the spec says. Alias and lint changes go
into the package's existing config files. Research R5/R6 record the exact filenames as
assumptions to confirm.

## Complexity Tracking

No constitution violations. Section intentionally empty.
