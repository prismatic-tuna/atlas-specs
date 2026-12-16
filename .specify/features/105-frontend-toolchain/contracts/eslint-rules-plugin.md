# Contract: custom ESLint rule plugin (`apps/atlas-monorepo/tools/eslint-rules/`)

**Consumers:** `apps/atlas-monorepo/eslint.config.js`, and later specs that add
rules.

## Module shape

```js
// tools/eslint-rules/index.js  (ESM default export)
export default {
  meta: { name: "atlas" },
  rules: {
    // "<rule-name>": <RuleModule>  — none at delivery
  },
};
```

`eslint.config.js` registers it as `plugins: { atlas }`. Rules are referenced
as `atlas/<rule-name>`.

## Rule module requirements

| Field                   | Requirement                                                                                                                |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| file                    | `tools/eslint-rules/<rule-name>.js`, kebab-case, one rule per file                                                         |
| `meta.type`             | `"problem"`, `"suggestion"` or `"layout"` (`layout` is discouraged, because Prettier owns formatting)                      |
| `meta.docs.description` | non-empty string                                                                                                           |
| `meta.schema`           | present (an array or an object). Use `[]` for rules with no options.                                                       |
| `meta.messages`         | used for every report (no inline `message` strings)                                                                        |
| test                    | `tools/eslint-rules/<rule-name>.test.js` using `RuleTester` under Vitest, with at least one `valid` and one `invalid` case |

## Self-test (`plugin.test.js`) assertions

1. `index.js` imports cleanly, and its default export has `meta.name === "atlas"`
   and an object `rules`.
2. For every key in `rules`:
   - the `meta` fields above are present
   - `<key>.test.js` exists in the folder
3. Every `*.js` file in the folder that isn't `index.js`, a test, or config is
   exported from `rules`, so there are no orphan rules.
4. `eslint.config.js` loads through ESLint's `loadESLint`/`ESLint`. Linting an
   empty TS snippet produces no config errors.

Assertion 4 uses the ESLint Node API in-process. It needs no network or Git.

## Run

`npm run test:lint-rules` runs `nx run eslint-rules:test`, which runs
`vitest run --config tools/eslint-rules/vitest.config.js`. Exit 0 is required
(AC-105-2).
