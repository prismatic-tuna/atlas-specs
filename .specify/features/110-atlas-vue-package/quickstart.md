# Quickstart: validate the atlas-vue package shell

**Feature**: `110-atlas-vue-package` | **Plan**: [plan.md](./plan.md)

## Where this runs

Every step below runs **on GitHub-hosted Actions runners** (G-1, root repository policy). Do
not run them on local compute, a developer machine as the acceptance gate, the retired
`atlas-sandbox` VM, or the shared GKE cluster. If hosted Actions is unavailable, queue or
escalate. Record the tested head SHA and every result in the PR body.

## Prerequisites

- Node 24, npm, and the committed `package-lock.json` (G-7).
- Workspace install from the repo root: `npm ci`.

## Scenarios

Run from the repository root.

| #   | Command                                                 | Expected                                                                                                                                                                        | Proves                             |
| --- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| 0   | `npm run typecheck -w atlas-vue`                        | exit 0 with `typescript` 7.0.2 resolved for atlas-vue. **If vue-tsc cannot run on TS 7, stop and escalate** ([research R3](./research.md#r3-typescript-7-with-vue-tsc-3-stack)) | Stack, AC-110-3                    |
| 1   | `npm run build -w atlas-vue`                            | exit 0. `dist/atlas-vue.js`, `dist/css-target.js`, `dist/src/index.d.ts`, `dist/src/css-target.d.ts` exist. The guard plugin reports no duplicated or bundled peer modules      | AC-110-1, R-110-3, R-110-5         |
| 2   | `npm test -w atlas-vue -- src/tests/package`            | all pass: `entries`, `budget`, `entrySize`, `dist`                                                                                                                              | R-110-1/2/9/11, AC-110-5, AC-110-6 |
| 3   | `npm test -w atlas-vue`                                 | the full suite passes, including the existing per-concern `bundleSize` tests (caps unchanged)                                                                                   | no regressions                     |
| 4   | `npm run lint:package -w atlas-vue`                     | `publint` reports no errors; `attw --profile esm-only` reports no problems for any entry, including `./css-target`                                                              | AC-110-2                           |
| 5   | `npm run lint` and `npm run test:lint-rules`            | exit 0. The `../` negative case in `eslint-rules/domain-imports.test.js` reports an error                                                                                       | AC-110-4, R-110-10                 |
| 6   | `npm run build -w @atlas/storybook-vue` (or its CI job) | still builds through the root `css-target.ts` re-export shim                                                                                                                    | no consumer break                  |

## Negative checks (expected to fail, then reverted; on a throwaway CI branch only)

| Change                                                                               | Expected failure                                                 |
| ------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| Add an `exports` key without a `lib.entry` or budget                                 | `entries.test.ts`                                                |
| Add `import x from "../utils"` in a file under `src/`                                | `npm run lint` (`no-restricted-imports`)                         |
| Temporarily delete `peerDependencies.vue`, so `vue` is no longer derived as external | build guard: bundled module from `node_modules/vue/` or `@vue/*` |
| Delete `dist/src/utils/index.d.ts` before running `dts-extensions.mjs`               | the script exits 1 and names the unresolved specifier            |
| Change `vue-tsc` to `^3.3.14`                                                        | `entries.test.ts` (exact pin)                                    |

AC-110-5 is covered permanently by `budget.test.ts`, so it needs no throwaway branch.

## References

- Export map and `css-target` API: [contracts/package-exports.md](./contracts/package-exports.md)
- Scripts, build guard, package tests: [contracts/build-and-checks.md](./contracts/build-and-checks.md)
- Entry, Budget, dependency records: [data-model.md](./data-model.md)
