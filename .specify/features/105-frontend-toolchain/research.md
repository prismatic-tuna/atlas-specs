# Research: Frontend toolchain

**Feature**: `105-frontend-toolchain` · **Date**: 2026-12-10 · **Spec**: [spec.md](spec.md)

Sources: the approved spec (Stack, Requirements, Design), the constitution,
the target layout in `specs/structure.md`, and the toolchain in the existing
`atlas-monorepo` (root `package.json`, `package-lock.json`, `eslint.config.js`,
`.husky/pre-commit`, `.prettierrc.json`). We only read local files. We ran no
network, install, build or test commands, so we could not check any version
against the registry. Where a decision depends on registry facts, the facts
come from the existing lockfile, and the validation step is named.

---

## R-1 TypeScript 7 vs typescript-eslint 8 (main risk)

**Finding.** In the existing lockfile, `@typescript-eslint/typescript-estree`
8.74.0 declares `peerDependencies.typescript: ">=4.8.4 <6.1.0"`. It accepts
TypeScript 7 only through an optional `@typescript/native` alias pinned to
`>=7.1.0-dev` / `>=7.1.0-beta` prereleases. `nx` 24.1.0 declares
`typescript: "^5.8.0 || ^6.0.0"`. The existing repo handles this by giving each
project its own `typescript@^7.0.2`. The root `typescript` comes in through
typescript-eslint's peer and resolved to 5.9.3.

**Decision.** Split the two roles and pin both exactly:

- **Compiler (TypeScript 7).** Every project that has TypeScript sources lists
  `typescript` 7.0.x as its own devDependency. Its `typecheck` and `build`
  targets run that compiler. This is the Stack's "TypeScript 7".
- **Parser/API (TypeScript 6.0.x).** The workspace root pins `typescript` to an
  exact 6.0.x version. typescript-eslint 8 uses it to parse, and Nx uses it.
  It is never used to type-check or emit.

**Rationale.** Without the split, `npm ci` fails on a peer conflict. If the root
copy came in implicitly as a peer, its version would drift between installs,
which breaks G-7. The existing repo has used this split in practice.

**Alternatives rejected.**

- Root `typescript@7` only: breaks the typescript-eslint and Nx peer ranges.
- `@typescript/native` alias: accepts only 7.1 prereleases, so we would pin a
  prerelease.
- typescript-eslint 9 or a non-TS parser: outside the Stack.

**Validation.** The first hosted `npm ci` (quickstart step 1) must finish with
no `ERESOLVE` or peer warnings for `typescript`. If it doesn't, stop and
escalate to the spec owner. Do not relax `legacy-peer-deps`. Doing so would
violate G-3 and G-7.

## R-2 Nx version

**Decision.** Pin `nx` exactly. Use 24.1.0, the version in the existing
lockfile, unless a newer 24.x is current when the work is done. Use no
`@nx/*` plugins. Targets come from each project's `package.json` scripts or
`project.json`.
**Rationale.** The spec names Nx (D-105-1) but gives it no version in Stack.
G-7 requires a pin. Without plugins, the only Nx-versioned package is `nx`
itself, so there is no plugin and core version skew.
**Alternatives rejected.** Inferred-target plugins (`@nx/vite/plugin`,
`@nx/eslint/plugin`): they add version-locked packages that aren't in the Stack
and that no empty workspace needs.

## R-3 Running scripts "through Nx" on an empty workspace (R-105-3)

**Decision.**

| Script            | Command                                                                              |
| ----------------- | ------------------------------------------------------------------------------------ |
| `lint`            | `nx run-many -t lint`                                                                |
| `typecheck`       | `nx run-many -t typecheck`                                                           |
| `build`           | `nx run-many -t build`                                                               |
| `test`            | `nx run-many -t test`                                                                |
| `format:check`    | `nx format:check` (Nx's built-in Prettier runner, which uses the workspace Prettier) |
| `test:lint-rules` | `nx run eslint-rules:test`                                                           |

`tools/eslint-rules` is the only Nx project at first. It is registered with a
`project.json`, not as an npm workspace. It has `lint` and `test` targets.

**Rationale.** Every script goes through Nx, as R-105-3 requires. `lint` and
`test` have at least one project from day one. `typecheck` and `build` have
none until packages arrive.

**Open validation.** We couldn't confirm offline that `nx run-many -t build`
exits 0 when no project defines the target. Quickstart step 2 checks it. If it
fails, give `eslint-rules` explicit no-op `typecheck` and `build` targets
(`nx:noop` executor). Do not make the scripts skip Nx.

## R-4 Workspace globs `packages/*/*` and `*` (R-105-1)

**Decision.** Use `"workspaces": ["packages/*/*", "*"]` exactly as specified.
**Rationale.** npm only matches a glob to folders that contain a
`package.json`. `packages/`, `tools/` and `node_modules/` have none, so `*`
picks up only apps. This matches `specs/structure.md`, where apps such as
`admin-portal/` sit directly under `apps/atlas-monorepo/`.
**Risk.** If someone adds a `package.json` to `tools/eslint-rules/`, the `*`
glob won't match it (it is two levels deep), so nothing changes. If someone
adds a `package.json` directly to `tools/`, it becomes an "app". The data model
records this as a rule.

## R-5 Node 24 pin (R-105-2, D-105-2)

**Decision.** Set `.nvmrc` to `24` and `engines.node` to `">=24.0.0 <25"`.
**Finding to report.** D-105-2's reason ("the current active LTS line") is out
of date on the plan date. Node's schedule moves even-numbered lines to Active
LTS each October, so on 2026-12-10 Node 26 is Active LTS and Node 24 is in
Maintenance LTS until about April 2028. R-105-2 is a MUST, so the plan pins
Node 24. The spec owner may want to update D-105-2's reason or the version.
The plan doesn't edit the spec.
**Fail-closed note (G-3).** npm only warns on `engines` unless
`engine-strict=true` is set. The Design tree has no `.npmrc`, so the plan adds
none. Hosted jobs choose Node through `actions/setup-node` with
`node-version-file: apps/atlas-monorepo/.nvmrc`. This is listed as an open
point.

## R-6 ESLint flat config without extra plugins

**Decision.** `eslint.config.js` (ESM) composes:

- `@eslint/js` `recommended`
- `typescript-eslint` `strict` (not type-checked, see R-1)
- `eslint-plugin-vue` `flat/essential`
- the local plugin from `tools/eslint-rules`, registered as `atlas`

Ignored: `dist`, `coverage`, `.nx`, `node_modules`.

**Rationale.** The `flat/essential` config has no formatting rules, so Prettier
and ESLint don't conflict and `eslint-config-prettier` isn't needed.
`eslint-config-prettier` isn't in the Stack, though the existing repo uses it.
Type-aware rules would tie linting to the TS 6 API reading TS 7 projects, so
they are left for package specs to opt into.
**Alternatives rejected.** `flat/recommended` with `eslint-config-prettier`: it
adds a dependency outside the Stack. Nx `enforce-module-boundaries`: package
boundaries are out of scope.
**Dependencies.** `@eslint/js` is not in the Stack line, but ESLint 10's flat
`recommended` set is published only as `@eslint/js`. Pin it to the ESLint 10
major.

## R-7 Custom rules folder with zero rules (R-105-5, AC-105-2)

**Finding.** The spec requires `tools/eslint-rules/` with its own tests but
names no rules. The existing repo's rules (`exported-jsdoc`, `domain-imports`)
resolve `@atlas-vue/*` paths and atlas-vue folders. They belong to the
component library, not to the toolchain.
**Decision.** Ship the plugin shell, `index.js` exporting
`{ meta, rules: {} }`, plus a self-test. The self-test proves that:

1. the plugin loads in the flat config
2. every exported rule has `meta.docs` and `meta.schema`
3. every exported rule has a matching `<rule>.test.js` that uses ESLint's
   `RuleTester`

Tests run on Vitest 5, which is in the Stack. The existing repo uses
`node:test`, but this plan doesn't. Later specs add rules by dropping in a
rule file and its test.
**Open point.** If the owner expects a specific rule here, the spec must name
it.

## R-8 Prettier

**Decision.** Port `.prettierrc.json` from the existing repo as is, minus the
`prettier-plugin-tailwindcss` option. It has no plugin entries, so nothing
changes there. `.prettierignore` covers `package-lock.json`, `dist/`,
`coverage/`, `.nx/`, `.env`, `.env.*`, and keeps `!.env.example`.

## R-9 Husky at the repo root, workspace in a subfolder (R-105-6)

**Decision.**

- `prepare` in `apps/atlas-monorepo/package.json` is
  `cd ../.. && husky .husky`. This sets `core.hooksPath` to `.husky/_` at the
  repo root. Husky 9 exits 0 without changes when `.git` is missing or
  `HUSKY=0` is set, which covers CI and Docker.
- `.husky/pre-commit` first lists staged paths under `apps/atlas-monorepo/`
  (`git diff --cached --name-only --diff-filter=ACMR -- apps/atlas-monorepo/`).
  It exits 0 right away if there are none. Otherwise it runs
  `npx --no-install lint-staged` from `apps/atlas-monorepo/`.
- The lint-staged config lives in the workspace `package.json`. Code files run
  `eslint --fix` and then `prettier --write`. Other formats run
  `prettier --write`. lint-staged re-stages the fixed files.

**Rationale.** AC-105-3 requires that lint-staged is not even started for
commits outside the workspace. Filtering inside lint-staged would still start
it. `--no-install` makes the hook fail if dependencies are missing, instead of
downloading at commit time (G-3).
**Alternatives rejected.** Putting `package.json` at the repo root to host
Husky: D-100-1 allows no root toolchain, and the spec puts the config in the
workspace.

## R-10 Hook test (AC-105-3)

**Decision.** Add `.husky/test-pre-commit.sh`, a Bash script with no
dependencies. It sits next to the hook it tests and is outside the hooks path
`.husky/_`, so Git never runs it. The script:

1. creates a temporary Git repo
2. copies in `.husky/pre-commit`
3. puts a stub `npx` on `PATH` that records each call
4. checks that a commit touching only `apps/atlas-services/` makes zero calls
5. checks that a commit touching `apps/atlas-monorepo/` makes one
   `lint-staged` call

The workspace exposes it as `npm run test:hooks`. It runs on hosted Actions
only (G-1).

## R-11 Hosted execution (G-1)

**Finding.** The spec delivers no workflow. `.github/workflows/` belongs to a
different owner (G-6).
**Decision.** This plan adds no workflow. The acceptance commands
(contracts/workspace-scripts.md) are what a hosted job runs. Acceptance waits
until that job exists. Nothing is run locally or on agent compute instead.

## R-12 Spec inconsistency: AC-105-1 command

**Finding.** AC-105-1's "How it runs" says
`npm run lint format:check typecheck build test`. `npm run` runs one script
and passes the other words to it as arguments, so that command runs only
`lint`, with stray arguments. The Design "Usage" block chains the scripts with
`&&`, which is correct.
**Decision.** The quickstart and contracts use the `&&` form. This is reported
to the spec owner. The spec is not edited.

---

All Technical Context items are resolved. No NEEDS CLARIFICATION remains.
R-1 and R-3 each have a named hosted validation step and a fail-closed
fallback.
