# Quickstart / validation: Frontend toolchain

All steps run on a **GitHub-hosted Ubuntu runner** (G-1). The runner sets up
Node with `actions/setup-node` and `node-version-file: apps/atlas-monorepo/.nvmrc`.
Never run them on local compute, the shared GKE cluster or a retired VM.

## Prerequisites

- Checkout of the patch branch.
- Node 24, selected from `.nvmrc`.
- `HUSKY=0` is not needed. With `.git` present, `prepare` installs the hooks
  harmlessly.

## Steps and expected outcomes

| #   | Command (from repo root unless noted)                                                                                    | Expected                                                                                           | Proves                                                            |
| --- | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| 1   | `cd apps/atlas-monorepo && npm ci`                                                                                       | Exit 0. No `ERESOLVE`, no `typescript` peer warnings. `npm ls typescript` shows 6.0.x at the root. | R-105-1, G-7, research R-1                                        |
| 2   | `npm run lint && npm run format:check && npm run typecheck && npm run build && npm run test` (in `apps/atlas-monorepo/`) | Each exits 0. `typecheck` and `build` report no projects but still exit 0.                         | AC-105-1, R-105-3, research R-3                                   |
| 3   | `npm run test:lint-rules` (in `apps/atlas-monorepo/`)                                                                    | Exit 0. The self-test passes with zero rules.                                                      | AC-105-2, [eslint-rules-plugin](contracts/eslint-rules-plugin.md) |
| 4   | `npm run test:hooks` (in `apps/atlas-monorepo/`)                                                                         | Exit 0. Cases T-1 to T-5 pass.                                                                     | AC-105-3, [pre-commit-hook](contracts/pre-commit-hook.md)         |
| 5   | `node -e "process.exit(require('./package.json').workspaces.join()==='packages/*/*,*'?0:1)"` (in `apps/atlas-monorepo/`) | Exit 0                                                                                             | R-105-1                                                           |
| 6   | `test "$(cat apps/atlas-monorepo/.nvmrc)" = 24` and the `engines.node` range starts at 24                                | true                                                                                               | R-105-2                                                           |
| 7   | `npx nx show projects` (in `apps/atlas-monorepo/`)                                                                       | prints only `eslint-rules`                                                                         | research R-4                                                      |

## Negative checks (each must fail)

| #   | Mutation (on a throwaway branch)                                      | Expected failure                                                                   |
| --- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| N-1 | Add a badly formatted `.ts` file under `packages/libs/x/`             | `format:check` exits non-zero                                                      |
| N-2 | Add `tools/eslint-rules/foo.js` without exporting it or adding a test | `test:lint-rules` fails on the orphan or missing test                              |
| N-3 | Set `"strict": false` in `tsconfig.base.json`                         | Review/diff check flags it. A later project check also asserts `strict` (R-105-4). |
| N-4 | Change the root `typescript` to 7.x                                   | `npm ci` or `npm install` fails on the peer conflict (research R-1)                |

## If a step fails

- **Step 1 peer conflict.** Stop and escalate (plan › Open points 1). Do not
  add `legacy-peer-deps`.
- **Step 2, `typecheck` or `build` exits non-zero on "no projects".** Apply
  the fallback in research R-3 (`nx:noop` targets on `eslint-rules`), then
  re-run.
