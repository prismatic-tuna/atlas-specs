# Contract: `check-families` script (AC-116-3, AC-116-4)

**File**: `packages/libs/atlas-vue/scripts/check-families.mjs`

**Invocation**: `npm run check:families -w atlas-vue`. This runs
`node --test scripts/*.test.mjs && node scripts/check-families.mjs`.

**Runs in**: the `quality` job of `.github/workflows/ci.yml`, after `npm run lint`, on
GitHub-hosted runners only.

## CLI

```text
node scripts/check-families.mjs [--root <package dir>] [--baseline <file>] [--json]
```

| Option       | Default                                                                                                                         |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| `--root`     | the package directory (the script's parent)                                                                                     |
| `--baseline` | `scripts/family-baseline.json`                                                                                                  |
| `--json`     | off. When on, the script prints `{ families: [{ name, failures: [{ check, file, line?, message }] }], baselineErrors: [...] }`. |

**Exit codes**

| Code | Meaning                                                                                                                                        |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `0`  | every family passes every check it isn't baselined for, and the baseline is exact                                                              |
| `1`  | one or more check failures, or a stale or unknown baseline entry                                                                               |
| `2`  | a setup error: the root or `src/components` is missing, the baseline is missing or invalid, or a stylesheet can't be parsed (fail closed, G-3) |

**Human output**: one line per failure, in the form `<Family> <check> <file>[:line] <message>`,
followed by a summary line.

## Discovery

Families are the directories directly in `<root>/src/components/`, apart from
`Primitive`. There is no hardcoded list (R-116-12).

## Check IDs

| ID             | Requirement                          | Fails when                                                                                                                                                                                                                                        |
| -------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `entry`        | R-116-1                              | `index.ts` is missing, or it doesn't export at least one `Atlas<Family>…` part                                                                                                                                                                    |
| `types`        | R-116-1                              | any file in the family imports `@atlas-vue/types`, or `src/types/<slug>.ts` exists                                                                                                                                                                |
| `stylesheet`   | R-116-4, R-116-6, R-116-11, AC-116-3 | `<slug>.css` is missing, has rules outside `@layer components`, a class not matching `atlas-<slug>…`, a literal colour, a theme variable with no fallback, an undeclared `--atlas-<slug>-*` token, a state modifier class, or a physical property |
| `messages`     | R-116-7                              | `t(` is used in the family but `messages.ts` is missing, or a key is declared in `messages.ts` but never used, or a family key also appears in `src/locale/types.ts`                                                                              |
| `variants`     | R-116-5                              | `index.ts` exports `*Variants` but `variants.ts` is missing or doesn't use `cva`                                                                                                                                                                  |
| `naming`       | R-116-3                              | an exported part name doesn't match `Atlas<Family>[<Part>]`, or doesn't match its `defineOptions({ name })`                                                                                                                                       |
| `primitive`    | R-116-2                              | a `.vue` part's template root is not `AtlasPrimitive` and its JSDoc has no `@fixedElement <reason>`                                                                                                                                               |
| `logic`        | R-116-10                             | the family imports a composable whose only consumers are this family. In practice this is `useBusy`, `useField` and similar, found by counting importers across `src/components/**`.                                                              |
| `tests`        | R-116-8, AC-116-4                    | `tests/` is missing, has no `*.test.ts`, or no test file calls `expectAccessible(`                                                                                                                                                                |
| `registration` | R-116-12                             | `src/components/index.ts` doesn't have exactly one `export * from "./<Family>";`, or `src/styles/atlas-vue.css` doesn't have exactly one `@import "../components/<Family>/<slug>.css" layer(components);`                                         |

Baselined families skip only the checks listed for them, and every other check still
applies.

## Baseline validation

These errors cause exit code `1`, or exit code `2` where noted:

- `baseline-missing` (exit `2`), or the baseline JSON is invalid (exit `2`)
- `baseline-unknown-family`: the key isn't a folder in `src/components/`
- `baseline-unknown-check`: the value isn't one of the check IDs above
- `baseline-stale`: a listed check now passes for that family

## Tests (`scripts/check-families.test.mjs`)

The tests use temporary fixture trees built with `node:fs` in `os.tmpdir()`. They never
read the real `src/` tree.

| Fixture                                                                                                                             | Expected                        |
| ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| a conforming `Card/` with `index.ts`, `card.css` in `@layer components`, a `tests/` file calling `expectAccessible`, and registered | exit 0                          |
| `card.css` containing `color: #fff` / `background: oklch(50% 0.1 200)` / `color: red`                                               | `stylesheet` failure (AC-116-3) |
| `card.css` containing `color: var(--atlas-color-text-primary-default)`                                                              | pass                            |
| `card.css` containing `padding: var(--spacing)` (no fallback)                                                                       | `stylesheet` failure            |
| `card.css` with `.atlas-card--open`                                                                                                 | `stylesheet` failure (R-116-6)  |
| `card.css` with `margin-left: 0`                                                                                                    | `stylesheet` failure (R-116-11) |
| `index.ts` missing                                                                                                                  | `entry` failure (AC-116-4)      |
| `card.css` missing, or with rules outside `@layer components`                                                                       | `stylesheet` failure (AC-116-4) |
| tests exist but never call `expectAccessible`                                                                                       | `tests` failure (AC-116-4)      |
| `NewThing/` folder that is in no list                                                                                               | it is discovered and checked    |
| baseline lists `Card: ["tests"]` and Card's tests pass                                                                              | `baseline-stale`                |
| baseline file missing                                                                                                               | exit 2                          |
