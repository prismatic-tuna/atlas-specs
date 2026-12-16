# Quickstart: validating atlas-vue core utilities

All runs happen on **GitHub-hosted Actions** (G-1). Do not run these checks on
local compute, the retired `atlas-sandbox` VM, or the shared GKE cluster. If hosted
Actions is unavailable, queue the run or escalate.

## Prerequisites

- The `atlas-vue` package builds, and `clsx` (2.x, pinned) is a runtime dependency with the lockfile committed (G-7).
- The CI workflow for `packages/libs/atlas-vue` runs the package's `typecheck`, `lint` and `test` scripts.
- The implementation follows [contracts/utils-api.md](./contracts/utils-api.md) and [contracts/import-boundary.md](./contracts/import-boundary.md).

## How to run

Push the task branch and open or update the PR. The hosted workflow runs:

1. **Typecheck** for the package. Expect no errors, and `@atlas-vue/utils` resolves through tsconfig `paths`.
2. **Lint** for the package. Expect no errors in the repository's own files.
3. **Test** (Vitest) for the package. Expect every scenario below to pass.

Read results from the workflow run summary and logs. Do not re-run locally.

## Validation scenarios

| #   | Scenario                                                                                                                                                              | Test file                                 | Expected outcome                                                                                                        | Proves                           |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| 1   | `cn` compared with `clsx` on a table of inputs: strings, numbers, nested arrays, objects of booleans, `false`/`null`/`undefined`/`0`/`""`, and the spec usage example | `src/utils/tests/cn.test.ts`              | Output equals `clsx` for every row. The usage example gives `"atlas-button is-active"` when `isActive=true, busy=false` | AC-112-1                         |
| 2   | `isDev` with `NODE_ENV` stubbed to `production`, `development`, `test`, and unset; then with `process` stubbed to `undefined` (see research R7)                       | `src/utils/tests/isDev.test.ts`           | `false`, `true`, `true`, `true`; then `false` with no throw                                                             | AC-112-2                         |
| 3   | `warnOnce` in development: same id twice, then a second id, with `console.warn` spied. Use a fresh module per test (`vi.resetModules()`)                              | `src/utils/tests/warnOnce.test.ts`        | Spy called twice in total, once per id, each time with exactly the given message                                        | AC-112-3                         |
| 4   | `warnOnce` in production (`NODE_ENV=production`), then switch to development and call the same id                                                                     | `src/utils/tests/warnOnce.test.ts`        | No calls in production. One call after the switch, because the id was not recorded                                      | AC-112-3, data-model transitions |
| 5   | Lint negative test following the table in [contracts/import-boundary.md](./contracts/import-boundary.md)                                                              | `src/utils/tests/import-boundary.test.ts` | Every forbidden input errors, and the `clsx` input is clean                                                             | AC-112-4                         |
| 6   | Export surface: `@atlas-vue/utils` exposes `cn`, `isDev`, `warnOnce`; the root entry exposes `cn`                                                                     | `src/utils/tests/exports.test.ts`         | The named exports exist and are functions                                                                               | Spec "Delivers"                  |

### Optional hosted check: removal of production warnings

If the workflow already produces a production library or consumer bundle, add a step
that builds with `NODE_ENV=production` and searches the output for a sentinel warning
string. That sentinel comes from a test-only consumer fixture, not from `src/utils/`.
Expected: either the string is absent, or the bundle still contains it but it never
prints. Either way the result is recorded in the run summary. This is about bundle
size only, since correctness is covered by scenario 4 (research R8).

## Done when

- All of scenarios 1–6 pass in the hosted workflow run on the PR.
- Review confirms that no component name appears anywhere in `src/utils/` (R-112-4). Lint does not cover this.
