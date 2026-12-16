# Implementation Plan: atlas-vue package shell

**Branch**: `110-atlas-vue-package` | **Date**: 2026-12-14 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/110-atlas-vue-package/spec.md`
(symlink to `specs/110-atlas-vue-package.md`; read-only)

**Note**: This plan was produced by `/speckit-plan` without running git, builds, tests or
network commands. Everything about the current code comes from reading it.
`node_modules/` is not installed, so versions come from `package-lock.json`.

## Summary

`packages/libs/atlas-vue/` already exists and later concerns have populated it, so this
feature brings its **shell** (package manifest, Vite/Vitest/TS config, declaration
pipeline, package checks) into line with R-110-1…R-110-11. It does not recreate an empty
package ([research R1](./research.md#r1-spec-text-vs-existing-package)). The work:

1. Publish the browser target list as the entry `atlas-vue/css-target` from
   `src/css-target.ts`, and use it for both JS and CSS output.
2. Derive build externals from `package.json`, which adds the missing `vue-router`, and
   add a build-time guard against bundled dependencies and duplicated modules.
3. Make `dts-extensions.mjs` fail on unresolved specifiers.
4. Pin every build and check tool to its exact locked version, and declare TypeScript
   7.0.2.
5. Put every entry's size budget in one table with a recorded reason, and keep exports,
   Vite entries and budgets in step with a test.
6. Derive the TSDoc lint file list from `exports`.

## Technical Context

**Language/Version**: TypeScript 7 (`7.0.2`, research R3) in strict mode
(`@tsconfig/strictest`), Vue 3.5 SFCs, Node 24 ESM scripts (`.mjs`).

**Primary Dependencies**: Vite 8 (`8.3.8`, library mode), `@vitejs/plugin-vue` 6.0.11,
vue-tsc 3 (`3.3.14`), `tsc-alias` 1.9.12, Tailwind CSS 4 (`4.3.5`, existing styles
build). Runtime: peer `vue ^3.5`, optional peer `vue-router`, deps `clsx`,
`class-variance-authority`, `ts-pattern`. This feature adds no new packages.

**Storage**: N/A

**Testing**: Vitest 5 (`5.1.2`), node environment. New package tests are in
`src/tests/package/`. Package checks: `publint` 0.3.25, `@arethetypeswrong/cli` 0.18.5
(`--profile esm-only`). Lint negatives are in `eslint-rules/domain-imports.test.js`
(`node --test`).

**Target Platform**: Browsers `chrome120`, `edge120`, `firefox115`, `safari17` (JS
and CSS). Build tooling runs on Node 24 on GitHub-hosted runners.

**Project Type**: Library (Vue 3 component library, consumed inside the npm workspace).

**Performance Goals**: Each entry stays within its size budget (raw and gzip-9). Apps pay
only for what they import (`sideEffects` limited to CSS, one file per entry, named shared
chunks).

**Constraints**: ESM only. No bundled peer or runtime dependencies. No `../` imports in
`src/`. Aliases are declared once, in `tsconfig.json`. Tools are pinned exactly. Raising
any cap requires owner approval (`packages/libs/atlas-vue/AGENTS.md`). Checks run only on
hosted Actions.

**Scale/Scope**: 11 JS entries (10 existing + `css-target`) and 2 CSS asset exports.
About 6 config/script files change, 4 package tests are added, 1 root lint config
changes, and 1 root re-export shim is added.

No NEEDS CLARIFICATION remains. Research resolved each open point, and three
interpretations wait for owner confirmation (see Complexity Tracking).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Applies | Status           | Notes                                                                                                                                                                                                                                                                                                                    |
| -------------------------- | ------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| G-1 Hosted CI only         | Yes     | PASS (with note) | Every check in [quickstart.md](./quickstart.md) runs on GitHub-hosted Actions. `packages/libs/atlas-vue/AGENTS.md` says local checks are the gate while CI is disabled. That conflicts with G-1 and the root `AGENTS.md`, and the constitution wins. If hosted Actions is unavailable, queue or escalate (research R12). |
| G-2 No secrets in Git      | No      | PASS             | Only config, scripts and tests change.                                                                                                                                                                                                                                                                                   |
| G-3 Fail closed            | Yes     | PASS             | A missing budget fails the test. An unresolved `.d.ts` specifier or a leftover alias fails the build. A bundled dependency or duplicated module fails the build. If TS 7 is incompatible, the work stops and escalates instead of silently downgrading.                                                                  |
| G-4 Additive cloud IAM     | No      | N/A              | No GCP change, so `infra/atlas-terraform/AGENTS.md` is not triggered.                                                                                                                                                                                                                                                    |
| G-5 Approval gates         | Yes     | PASS             | No deploy. Merge needs explicit owner authorisation and all gates. New budgets need owner approval.                                                                                                                                                                                                                      |
| G-6 One owner per contract | Yes     | PASS             | atlas-vue owns its export map and `css-target`. Storybook consumes it and keeps working through a shim until its own spec moves to `atlas-vue/css-target`.                                                                                                                                                               |
| G-7 Reproducible builds    | Yes     | PASS             | All tool devDependencies are pinned exactly to the versions already locked. The lockfile is updated and committed by the implementer.                                                                                                                                                                                    |
| G-8 One spec, one concern  | Yes     | PASS             | Shell only. Per-concern size tests, entry contents and the storybook import are left to their owning specs.                                                                                                                                                                                                              |
| Execution & merge reqs     | Yes     | PASS             | Same as G-1 and G-5.                                                                                                                                                                                                                                                                                                     |

**Gate result: PASS.**

**Post-design re-check: PASS.** The design adds no runtime dependencies, infrastructure,
secrets or cross-project contracts. The one root-level edit (`eslint.config.js` deriving
its JSDoc file list) only changes how atlas-vue's own lint target is selected.

## Project Structure

### Documentation (this feature)

```text
.specify/features/110-atlas-vue-package/
├── spec.md                      # Symlink to specs/110-atlas-vue-package.md (never edit)
├── plan.md                      # This file
├── research.md                  # Phase 0 output
├── data-model.md                # Phase 1 output
├── quickstart.md                # Phase 1 output
├── contracts/
│   ├── package-exports.md       # Export map, css-target API, add-an-entry rule
│   └── build-and-checks.md      # Scripts, vite/dts obligations, package tests
└── tasks.md                     # Phase 2 output (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
├── package.json                 # CHANGED: ./css-target export; exact tool pins; typescript 7.0.2
├── css-target.ts                # CHANGED: one-line re-export of ./src/css-target.js (transitional shim)
├── vite.config.ts               # CHANGED: target+cssTarget from src/css-target; css-target entry;
│                                #          externals derived from package.json; guard plugin
├── vitest.config.ts             # unchanged (mergeConfig of vite.config.ts)
├── tsconfig.json                # unchanged (single alias declaration)
├── tsconfig.build.json          # unchanged (src only, tests excluded)
├── scripts/
│   └── dts-extensions.mjs       # CHANGED: bare import "…"; fail on unresolved / leftover alias
└── src/
    ├── index.ts                 # unchanged (content owned by later specs)
    ├── css-target.ts            # NEW: TSDoc'd readonly cssTarget tuple (entry atlas-vue/css-target)
    └── tests/package/
        ├── budgets.ts           # NEW: entry → { raw, gzip, reason } (existing caps verbatim)
        ├── budget.ts            # NEW: pure budget checker + import walker (shared by tests)
        ├── budget.test.ts       # NEW: AC-110-5 (deliberately low budget fails)
        ├── entries.test.ts      # NEW: exports ↔ lib.entry ↔ budgets; deps; exact pins
        ├── entrySize.test.ts    # NEW: every entry within budget (needs dist/)
        └── dist.test.ts         # NEW: AC-110-1, AC-110-6, .d.ts .js extensions (needs dist/)

eslint.config.js                 # CHANGED: exported-jsdoc file list derived from atlas-vue exports
eslint-rules/domain-imports.test.js  # CHECKED: keeps the ../ negative case (AC-110-4)
package-lock.json                # CHANGED by npm install: atlas-vue specifiers only, versions unchanged except typescript
```

**Structure Decision**: This is a single library package at `packages/libs/atlas-vue/`.
The workspace root is the repository root, not `apps/atlas-monorepo/` as the spec's
_Assumes_ states (research R1). New tests go in `src/tests/package/` to match the
existing `src/tests/<concern>/` layout and the "tests in `src/tests`" house rule. The
root `css-target.ts` stays only as a re-export so
`apps/storybook-vue/.storybook/main.ts` keeps building (research R2).

## Phase 0 / Phase 1 outputs

- [research.md](./research.md): baseline gap table and decisions R1–R12.
- [data-model.md](./data-model.md): Entry, Asset export, Budget, CssTarget, Dependency
  policy, Path alias.
- [contracts/package-exports.md](./contracts/package-exports.md)
- [contracts/build-and-checks.md](./contracts/build-and-checks.md)
- [quickstart.md](./quickstart.md): hosted-CI validation scenarios 0–6 plus negative checks.

## Complexity Tracking

No constitution violations to justify.

| Spec tension                                                                                                                                   | Resolution                                                                                                         | Owner action            | See |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ----------------------- | --- |
| _Delivers_ says `src/index.ts` (empty) and path `apps/atlas-monorepo/…`, but the package exists and is populated at `packages/libs/atlas-vue/` | Conform the shell and keep the exports. Use the real path.                                                         | Confirm                 | R1  |
| Stack says TypeScript 7, but vue-tsc 3 compatibility with the native TS 7 could not be checked offline. atlas-vue uses hoisted 5.9.3 today     | Pin 7.0.2. First CI step is typecheck plus build. If that fails, stop and escalate. Do not downgrade silently      | Decide only if CI fails | R3  |
| R-110-1 "every public entry … `types` and `import`" vs. the CSS asset exports                                                                  | Apply it to JS entries. CSS stays as string exports, excluded from attw                                            | Confirm                 | R11 |
| AC-110-6 "`vue` does not appear inside any file" vs. required bare `vue` imports                                                               | Read it as "no Vue source bundled". Enforce it with the build guard and `dist.test.ts`                             | Confirm                 | R10 |
| R-110-9 requires budgets for `atlas-vue`, `testing`, `css-target`, which have no cap today                                                     | Propose measured size plus about 5% from the first hosted CI build, with a reason. The owner approves before merge | Approve numbers         | R8  |
| `packages/libs/atlas-vue/AGENTS.md` makes local checks the gate                                                                                | Constitution G-1 wins: hosted Actions only                                                                         | None                    | R12 |
