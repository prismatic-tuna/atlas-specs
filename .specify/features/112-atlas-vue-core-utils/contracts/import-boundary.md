# Contract: `src/utils/` import boundary

Enforces R-112-4 and is checked by AC-112-4. Research R5 explains the reasoning.

## Scope

All files matching `packages/libs/atlas-vue/src/utils/**`, including `tests/`.

## Rule

ESLint `no-restricted-imports` (or `@typescript-eslint/no-restricted-imports`, so that
`import type` is covered too), severity `error`:

| Specifier pattern                                    | Allowed? | Message intent                                   |
| ---------------------------------------------------- | -------- | ------------------------------------------------ |
| `clsx`                                               | yes      | sole runtime dependency                          |
| `./*` (inside `src/utils/`)                          | yes      | intra-module                                     |
| `vitest` (in `tests/` only)                          | yes      | test runner                                      |
| `eslint` (in `tests/import-boundary.test.ts` only)   | yes      | negative test harness                            |
| `vue`, `vue/*`, `@vue/*`                             | **no**   | utils must not depend on Vue                     |
| `@atlas-vue/*` (including `@atlas-vue/utils` itself) | **no**   | utils must not depend on other atlas-vue modules |
| `../*` that resolves outside `src/utils/`            | **no**   | no reaching into sibling modules                 |

`../*` imports from `tests/` into `src/utils/*.ts` are allowed. They stay inside
`src/utils/`.

## Negative test contract

`src/utils/tests/import-boundary.test.ts` lints in-memory source with
`filePath` set to a non-existent file under `src/utils/`:

| Input source                                 | Expected                   |
| -------------------------------------------- | -------------------------- |
| `import { ref } from "vue";`                 | ≥1 restricted-import error |
| `import type { Ref } from "vue";`            | ≥1 restricted-import error |
| `import { h } from "@vue/runtime-core";`     | ≥1 restricted-import error |
| `import { x } from "@atlas-vue/components";` | ≥1 restricted-import error |
| `import { x } from "../components/x";`       | ≥1 restricted-import error |
| `import { clsx } from "clsx";`               | 0 errors                   |

If the rule is removed or mis-scoped, the test fails. No file with a forbidden import
is ever committed.
