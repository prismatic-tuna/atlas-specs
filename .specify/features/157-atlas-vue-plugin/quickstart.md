# Quickstart: validating `createAtlas`

**Feature**: 157-atlas-vue-plugin | **Contract**: [contracts/create-atlas.md](./contracts/create-atlas.md) | **Research**: [research.md](./research.md)

## Where this runs

All builds, tests and checks for this feature run on **GitHub-hosted Actions
runners only** (constitution G-1; repository repository policy). Do not run them on
local compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If
hosted Actions is not available, queue the run or escalate; do not fall back.

The commands below are the steps the hosted CI job runs. They are listed so
reviewers know what proves each acceptance criterion.

## Prerequisites

- The `atlas-vue` package builds (spec: Assumes).
- `@atlas-vue/locale` exports `installLocale` and `LocaleOptions`;
  `@atlas-vue/registry` exports `installBuilder` and `BuilderRegistryOptions`.
- The flags and policy modules export the `FlagsPlugin` and `PolicyPlugin`
  types.
- Dependencies installed from the committed lockfile (`npm ci`) (G-7).

## Scenarios

Run in `packages/libs/atlas-vue/` on the hosted runner.

| #   | Step                    | Command                                          | Expected result                                                                                                                                   | Proves                             |
| --- | ----------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| 1   | Type check              | the package's type-check script                  | Passes. `plugin.ts` imports flags and policy with `import type` only.                                                                             | R-157-1, R-157-3                   |
| 2   | Unit tests              | `npm run test`                                   | Each option installs only its piece; `createAtlas()` and `createAtlas({})` install nothing and do not throw; an installer error is not swallowed. | AC-157-1 (contract C1, C3, C4, C5) |
| 3   | Order test              | `npm run test` (same run)                        | Recorded order is `flags, policy, locale, builder`.                                                                                               | AC-157-2 (C2)                      |
| 4   | Server render           | `npm run test` (same run; Node environment)      | `createSSRApp` + `createAtlas({...})` + `renderToString` succeeds with no browser global read.                                                    | AC-157-4 (C6)                      |
| 5   | Build, then bundle test | the package's build script, then its bundle test | The built root entry and its static imports contain no flag or policy module or adapter code.                                                     | AC-157-3 (B1)                      |

## Manual smoke check (optional, in review)

Using the spec's **Usage** example as a guide, an app that calls
`app.use(createAtlas({ locale, builder }))` with no `flags` or `policy` should
render, and its built root chunk should not include any flag or policy code.

## Done when

All five scenarios pass in a GitHub-hosted Actions run linked from the PR. Merge
still requires explicit owner authorisation and all review, spend and
deployment gates (constitution: Atlas Execution and Merge Requirements).
