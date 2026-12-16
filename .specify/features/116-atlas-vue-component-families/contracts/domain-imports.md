# Contract: `atlas/domain-imports` ESLint rule

**File**: `eslint-rules/domain-imports.js`. **Registered as** `atlas/domain-imports`,
with level `"error"`, for `packages/libs/atlas-vue/src/components/**/*.{ts,vue}`.

## Inputs

| Input          | Source                                                                                                                                                                                  |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| importing file | `context.filename`, normalised to POSIX                                                                                                                                                 |
| family         | the first path segment after `src/components/`. `Primitive` is not a family and keeps its existing config.                                                                              |
| in tests       | the path contains `/<Family>/tests/`                                                                                                                                                    |
| specifier      | `ImportDeclaration.source`, `ExportAllDeclaration.source`, `ExportNamedDeclaration.source`, and `ImportExpression.source` (a string literal, or a template literal with no expressions) |
| options        | `{ baseline: string }`, the path to `family-baseline.json`                                                                                                                              |

Dynamic specifiers that aren't literals are reported, because they can't be checked
(fail closed).

## Decision table

Rules are checked in order, and the first match wins.

| #   | Specifier                                                                                                                                   | Decision                                                           | Message ID       |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | ---------------- |
| 1   | contains a `..` segment                                                                                                                     | reject                                                             | `parentRelative` |
| 2   | `./…` with no `..`                                                                                                                          | allow (own folder)                                                 | —                |
| 3   | `vue`, or `class-variance-authority` from `variants.ts`                                                                                     | allow                                                              | —                |
| 4   | `@atlas-vue/primitive`, `@atlas-vue/utils`, `@atlas-vue/locale`, `@atlas-vue/composables`                                                   | allow                                                              | —                |
| 5   | `@atlas-vue/components/<Other>` with `<Other> ≠ family`, exactly                                                                            | allow (public `index.ts`)                                          | —                |
| 6   | `@atlas-vue/components/<Family>` (own entry)                                                                                                | reject                                                             | `ownEntry`       |
| 7   | `@atlas-vue/components/<X>/…` (deep path)                                                                                                   | reject                                                             | `internal`       |
| 8   | `@atlas-vue`, `atlas-vue`, `@atlas-vue/components` (root or barrel)                                                                         | reject                                                             | `rootEntry`      |
| 9   | `@atlas-vue/flags…`, `@atlas-vue/policy…`                                                                                                   | reject                                                             | `flagsPolicy`    |
| 10  | `@atlas-vue/testing-support` while in tests                                                                                                 | allow                                                              | —                |
| 11  | `@atlas-vue/types` while the family's baseline lists `types`                                                                                | allow (legacy)                                                     | —                |
| 12  | any other `@atlas-vue/*` or `atlas-vue/*`, including `types`, `registry`, `builder`, `router`, `plugin` and `testing-support` outside tests | reject                                                             | `notAllowed`     |
| 13  | a third-party package                                                                                                                       | not handled by this rule; the package's dependency list governs it | —                |

## Messages

| ID               | Text                                                                                                      |
| ---------------- | --------------------------------------------------------------------------------------------------------- |
| `parentRelative` | "Use an @atlas-vue/… alias, not a parent-relative path."                                                  |
| `ownEntry`       | "Inside a family, import sibling files with ./, not the family's own index.ts."                           |
| `internal`       | "Import another family only through its public index.ts (@atlas-vue/components/{{family}})."              |
| `rootEntry`      | "A family must not import the root entry or the components barrel."                                       |
| `flagsPolicy`    | "Families must not import the flags or policy modules."                                                   |
| `notAllowed`     | "A family may import only @atlas-vue/primitive, utils, locale, composables or another family's index.ts." |

## Config changes in `eslint.config.js`

- Remove the `atlasFamilies` array and the `...atlasFamilies.map(...)` block.
- Remove the `files: [atlasSrc + "/components/**/*.{vue,ts}"]` block that uses
  `atlasComponentImports`.
- Add the `atlas/domain-imports` block. All other blocks stay unchanged: Primitive,
  composables, locale, registry, plugin, builder, flags, policy, router and tests.

## Test cases (`eslint-rules/domain-imports.test.js`, AC-116-1)

Each case runs as both a static `import` and a dynamic `import()`, in both a `.ts` and a
`.vue` file under `src/components/Card/`.

| Specifier                                                                                                                                          | Expected                                      |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| `./CardRoot.vue`, `vue`, `@atlas-vue/primitive`, `@atlas-vue/utils`, `@atlas-vue/locale`, `@atlas-vue/composables`, `@atlas-vue/components/Button` | pass                                          |
| `@atlas-vue/components/Button/Button.vue`                                                                                                          | `internal`                                    |
| `@atlas-vue/components/Card`                                                                                                                       | `ownEntry`                                    |
| `@atlas-vue`, `atlas-vue`, `@atlas-vue/components`                                                                                                 | `rootEntry`                                   |
| `@atlas-vue/flags`, `@atlas-vue/policy`, `@atlas-vue/policy/router`                                                                                | `flagsPolicy`                                 |
| `../Button`, `./x/../y`                                                                                                                            | `parentRelative`                              |
| `@atlas-vue/types` for a family not in the baseline                                                                                                | `notAllowed`                                  |
| `@atlas-vue/types` for a baseline family listing `types`                                                                                           | pass                                          |
| `@atlas-vue/testing-support` in `Card/tests/a.test.ts` / in `Card/CardRoot.vue`                                                                    | pass / `notAllowed`                           |
| `import(someVar)`                                                                                                                                  | `notAllowed`                                  |
| A family folder that is in no list, such as a fixture `NewThing/`                                                                                  | rule applies with no config change (R-116-12) |
