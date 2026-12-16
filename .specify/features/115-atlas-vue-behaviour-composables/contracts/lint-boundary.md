# Contract: `src/composables/` import boundary

Enforces R-115-15 and proves AC-115-6.

## Rule

**Scope**: every file under `packages/libs/atlas-vue/src/composables/**`,
including tests.

**Forbidden import categories** (any one of them is a lint error):

| Category       | Matches (confirm against the package `tsconfig.json` paths)                                                                                        |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Component      | `@atlas-vue/components`, `@atlas-vue/components/**`, `*.vue`                                                                                       |
| Locale message | `@atlas-vue/locale`, `@atlas-vue/locale/**`                                                                                                        |
| Style          | `@atlas-vue/styles/**`, `*.css`                                                                                                                    |
| Feature module | `@atlas-vue/builder`, `@atlas-vue/flags`, `@atlas-vue/policy`, `@atlas-vue/router`, `@atlas-vue/registry`, `@atlas-vue/plugin`, and their subpaths |

**Allowed**: `vue`, other files in the same folder, and dependency-free
utilities (`@atlas-vue/utils/**`), provided those utilities do not themselves
import a forbidden category.

**Exemptions**: none. If an existing file in the folder breaks the rule, report
it to the owner; do not add an exemption
([research.md § R-2](../research.md#r-2-out-of-scope-composables-already-in-the-folder)).

## Negative test (AC-115-6)

This is a rule test, run by the repository's lint-rule test command, in the
same place as the existing domain-imports rule tests.

| Case             | File path                 | Code                                                           | Expected                         |
| ---------------- | ------------------------- | -------------------------------------------------------------- | -------------------------------- |
| component        | `src/composables/useX.ts` | `import Button from "@atlas-vue/components/Button/Button.vue"` | error                            |
| locale           | `src/composables/useX.ts` | `import { messages } from "@atlas-vue/locale"`                 | error                            |
| style            | `src/composables/useX.ts` | `import "@atlas-vue/styles/base.css"`                          | error                            |
| feature          | `src/composables/useX.ts` | `import { useFlags } from "@atlas-vue/flags"`                  | error                            |
| allowed: vue     | `src/composables/useX.ts` | `import { ref } from "vue"`                                    | valid                            |
| allowed: sibling | `src/composables/useX.ts` | `import { useTopLayer } from "./useTopLayer"`                  | valid                            |
| out of scope     | `src/components/X/X.vue`  | `import { messages } from "@atlas-vue/locale"`                 | valid (this rule does not apply) |
