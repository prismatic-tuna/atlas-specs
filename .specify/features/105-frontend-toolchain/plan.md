# Implementation Plan: Frontend toolchain

**Branch**: `105-frontend-toolchain` (feature folder; branch not read, no git run) | **Date**: 2026-12-10 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/105-frontend-toolchain.md` (via `spec.md` symlink)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

This feature creates the frontend workspace at `apps/atlas-monorepo/` as an
empty npm and Nx workspace, plus the hook at the repo root:

- **Install.** Node 24 is pinned. `package-lock.json` is committed.
- **Scripts.** `lint`, `format:check`, `typecheck`, `build`, `test` and
  `test:lint-rules` all run through Nx and pass with no packages.
- **TypeScript.** One strict `tsconfig.base.json`.
- **Lint and format.** One flat ESLint config, one Prettier config, and a
  custom-rule plugin shell in `tools/eslint-rules/` with its own tests.
- **Hook.** A root Husky `pre-commit` starts `lint-staged` only when staged
  files are under `apps/atlas-monorepo/`.

TypeScript 7 does the type checking and emitting. typescript-eslint 8 and Nx
need a TypeScript JS API below 6.1, so the root pins an exact 6.0.x copy for
parsing only (research R-1).

## Technical Context

**Language/Version**: TypeScript 7.0.x is the compiler for project code. TypeScript 6.0.x is pinned at the workspace root as the parser/API for typescript-eslint and Nx (research R-1). Config files and custom rules are ESM JavaScript. The hook is POSIX `sh`. Node 24 (R-105-2, research R-5).

**Primary Dependencies**: These are exact pins in `apps/atlas-monorepo/package.json`:

| Group            | Packages                                                                    |
| ---------------- | --------------------------------------------------------------------------- |
| Workspace        | `nx` 24.x (research R-2)                                                    |
| Lint             | `eslint` 10, `@eslint/js` 10, `typescript-eslint` 8, `eslint-plugin-vue` 10 |
| Format and hooks | `prettier` 3, `husky` 9, `lint-staged` 17                                   |
| Build and test   | `vite` 8, `vitest` 5                                                        |
| TypeScript       | `typescript` 6.0.x at the root only                                         |

`vite` is installed for future projects' `build` targets. Nothing uses it yet.

**Storage**: N/A.

**Testing**: Vitest 5 for the `tools/eslint-rules` self-test and rule tests (AC-105-2). `.husky/test-pre-commit.sh` for the hook (AC-105-3). The AC-105-1 script chain runs on hosted Actions only (G-1).

**Target Platform**: Developer machines for the commit hook. GitHub-hosted Ubuntu runners with Node 24 for acceptance.

**Project Type**: Monorepo toolchain scaffold (no application code).

**Performance Goals**: The pre-commit hook does nothing measurable when no staged file is under `apps/atlas-monorepo/`. Otherwise it checks only staged files (spec Risks).

**Constraints**:

- No toolchain files at the repo root other than `.husky/` (D-100-1 layout).
- Exact versions plus a committed lockfile (G-7).
- No `legacy-peer-deps` and no network at commit time (G-3).
- No package-boundary rules (out of scope).

**Scale/Scope**: About 14 tracked files. One Nx project (`eslint-rules`).

All items resolved; no NEEDS CLARIFICATION remains (see [research.md](research.md)).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Pre-design             | Post-design            | Notes                                                                                                                                                                                                                                  |
| -------------------------- | ---------------------- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | ⚠ Pass with dependency | ⚠ Pass with dependency | The acceptance commands are designed for hosted Actions. This patch adds no workflow, because `.github/workflows/` has another owner. Acceptance waits for that job. Nothing runs locally or on agent compute instead (research R-11). |
| G-2 No secrets in Git      | Pass                   | Pass                   | Only `.env.example` is committed. `.prettierignore` and the data model keep `.env` out. The root `.gitignore` owner already ignores `.env`.                                                                                            |
| G-3 Fail closed            | Pass                   | Pass (1 open point)    | No `legacy-peer-deps`. The hook uses `npx --no-install` and fails if dependencies are missing. The open point is that `engines` only warns without `engine-strict` (research R-5).                                                     |
| G-4 Additive cloud IAM     | N/A                    | N/A                    | No cloud resources.                                                                                                                                                                                                                    |
| G-5 Approval gates         | Pass                   | Pass                   | Nothing is deployed.                                                                                                                                                                                                                   |
| G-6 One owner per contract | Pass                   | Pass                   | This feature owns the workspace root config, `tools/eslint-rules/` and `.husky/`. Its contracts are in [contracts/](contracts/).                                                                                                       |
| G-7 Reproducible builds    | Pass                   | Pass                   | The lockfile is committed. Tools are pinned exactly, including the root TypeScript 6.0.x copy that would otherwise drift as an implicit peer. Node is pinned by `.nvmrc` and `engines`.                                                |
| G-8 One spec, one concern  | Pass                   | Pass                   | Only the toolchain. No custom rules from component libraries are ported (research R-7).                                                                                                                                                |
| Execution & merge          | Pass                   | Pass                   | No merge authority assumed.                                                                                                                                                                                                            |

**Gate result**: PASS. There is one external dependency (hosted job) and one
fail-closed open point, both recorded below. No violations are unjustified.

## Project Structure

### Documentation (this feature)

```text
.specify/features/105-frontend-toolchain/
├── spec.md              # symlink → specs/105-frontend-toolchain.md (read-only)
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── workspace-scripts.md
│   ├── eslint-rules-plugin.md
│   └── pre-commit-hook.md
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code (repository root of `atlas-workspace`)

```text
atlas-workspace/
├── .husky/
│   ├── pre-commit                 # contracts/pre-commit-hook.md (R-105-6)
│   └── test-pre-commit.sh         # AC-105-3 (research R-10)
└── apps/
    └── atlas-monorepo/
        ├── package.json           # workspaces, scripts, engines, lint-staged (R-105-1/2/3/6)
        ├── package-lock.json      # committed (R-105-1, G-7)
        ├── nx.json                # targetDefaults, namedInputs (research R-2/R-3)
        ├── .nvmrc                 # "24" (R-105-2)
        ├── tsconfig.base.json     # strict (R-105-4)
        ├── eslint.config.js       # flat config (R-105-5, research R-6)
        ├── .prettierrc.json       # (R-105-5, research R-8)
        ├── .prettierignore
        ├── .env.example           # documented placeholder, no values (G-2)
        ├── tools/
        │   └── eslint-rules/
        │       ├── project.json   # Nx project "eslint-rules": lint, test
        │       ├── index.js       # plugin { meta, rules: {} }
        │       ├── vitest.config.js
        │       └── plugin.test.js # self-test (contracts/eslint-rules-plugin.md)
        └── packages/
            ├── libs/.gitkeep      # empty until packages are added
            └── utils/.gitkeep
```

**Structure Decision**: Everything is a single toolchain scaffold inside
`apps/atlas-monorepo/`, plus `.husky/` at the repo root. This matches the
Delivers field and `specs/structure.md`.

- `tools/eslint-rules` is an Nx project by way of `project.json`. It is not an
  npm workspace, so the `*` apps glob stays apps-only (research R-4).
- The hook test lives next to the hook so that the hook's owner owns it.

## Complexity Tracking

| Violation / dependency                                           | Why needed                                                                                       | Simpler alternative rejected because                                                                              |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| Two TypeScript versions: 7.0.x per project and 6.0.x at the root | typescript-eslint 8 accepts `typescript <6.1.0`, and Nx 24 accepts `^5.8 \|\| ^6` (research R-1) | With TS 7 alone, `npm ci` fails on peer conflicts. Leaving the root copy as an implicit peer lets it drift (G-7). |
| Acceptance needs a hosted job that this patch doesn't add        | G-1, plus `.github/workflows/` has another owner (G-6)                                           | Adding a workflow here breaks scope. Running checks locally breaks G-1.                                           |
| `.husky/test-pre-commit.sh` is not in the Design tree            | AC-105-3 requires a "hook test script"                                                           | Putting it in `tools/` would make it part of the lint-rules concern.                                              |
| `@eslint/js` is not in the Stack line                            | It is the package that ships ESLint 10's flat `recommended` (research R-6)                       | Writing the core rule list by hand would duplicate upstream.                                                      |

## Open points for the spec owner

1. **TS 7 vs typescript-eslint 8** (R-1). Confirm the split. Otherwise, change
   the Stack to a typescript-eslint line that accepts TS 7 stable.
2. **D-105-2 reason is stale** (R-5). Node 26 is Active LTS on 2026-12-10 and
   Node 24 is Maintenance. The plan keeps Node 24 because R-105-2 says MUST.
3. **AC-105-1 command is wrong** (R-12). `npm run a b c` runs only `a`. Use the
   `&&` chain from Design › Usage.
4. **No custom rules are named** (R-7). The plugin ships empty with a
   self-test. Name any rule that belongs here.
5. **`engine-strict`** (R-5). Decide whether to add `apps/atlas-monorepo/.npmrc`
   with `engine-strict=true` so a wrong Node version is an error, not a warning.
6. **Nx version** (R-2) is not in the Stack field. The plan pins `nx` 24.x
   exactly.
7. **Empty `run-many`** (R-3). If Nx exits non-zero for a target that no
   project defines, `eslint-rules` gets `nx:noop` targets for `typecheck` and
   `build`.
