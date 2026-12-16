# Contract: workspace scripts (`apps/atlas-monorepo/package.json`)

**Consumers:** developers, the hosted CI job (not owned by this feature), and
later package specs, which add targets of these names to their own projects.

Every script runs with `apps/atlas-monorepo/` as the working directory.

| Script            | Command                                | Meaning                                                                                        | Empty-workspace result             |
| ----------------- | -------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------- |
| `lint`            | `nx run-many -t lint`                  | ESLint over every project that defines `lint`                                                  | exit 0 (lints `eslint-rules`)      |
| `format:check`    | `nx format:check`                      | Prettier check over the workspace, using `.prettierrc.json` and `.prettierignore`              | exit 0                             |
| `typecheck`       | `nx run-many -t typecheck`             | `tsc --noEmit` (TS 7) per project                                                              | exit 0, no projects (research R-3) |
| `build`           | `nx run-many -t build`                 | Vite or `tsc` build per project, outputs go to `{projectRoot}/dist`                            | exit 0, no projects (research R-3) |
| `test`            | `nx run-many -t test`                  | Vitest per project                                                                             | exit 0 (runs `eslint-rules` tests) |
| `test:lint-rules` | `nx run eslint-rules:test`             | custom-rule tests only                                                                         | exit 0 (AC-105-2)                  |
| `test:hooks`      | `bash ../../.husky/test-pre-commit.sh` | hook behaviour test                                                                            | exit 0 (AC-105-3)                  |
| `prepare`         | `cd ../.. && husky .husky`             | installs Git hooks at the repo root. Does nothing when there is no `.git` or `HUSKY=0` is set. | exit 0                             |

## Target-name contract for projects

A project added later joins a check by defining a target with one of these
exact names: `lint`, `typecheck`, `build`, `test`. It can define the target as
a `package.json` script or in `project.json`. Each target must exit non-zero
on failure. `build` writes only to `{projectRoot}/dist`.

## Acceptance invocation (AC-105-1)

```bash
cd apps/atlas-monorepo
npm ci
npm run lint && npm run format:check && npm run typecheck && npm run build && npm run test
```

The spec's literal `npm run lint format:check …` form is not used, because it
runs only `lint` (research R-12).

## Error semantics

- **Install.** `npm ci` must fail on a lockfile mismatch or a peer conflict.
  `legacy-peer-deps` is never set.
- **Scripts.** Any non-zero exit fails the chain. There are no
  `|| true` / `--passWithNoTests` escapes, except that Vitest's
  `passWithNoTests` is not needed because `eslint-rules` always has its
  self-test.
