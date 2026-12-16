# Contract: i18n lint (R-116-7, AC-116-2)

## Existing rules (kept)

These rules are already configured in `eslint.config.js` for
`packages/libs/atlas-vue/src/**`:

| Rule                                                           | Rejects                                                                            |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `vue/no-bare-strings-in-template`                              | literal text in templates and in accessible-name attributes                        |
| `vue/no-restricted-syntax` (accessible-name selector)          | a quoted literal bound to `:aria-label`, `:title` and similar attributes           |
| `vue/no-restricted-syntax` / `no-restricted-syntax` (`T_CALL`) | a `t` call that isn't `t("<key>", "<default>"[, params])` with two string literals |
| `no-restricted-syntax` (label-like props)                      | label-like props or `??` fallbacks given a literal                                 |

**Added check**: the key's first segment must equal the family slug. In
`src/components/<Family>/**`, the first argument of `t()` must match
`^"<slug>\.[a-zA-Z0-9.]+"$`. This is implemented as an option of `atlas/i18n-exempt`
(`keyPrefix: "family"`), because the slug comes from the file path.

## New rule: `atlas/i18n-exempt`

**File**: `eslint-rules/i18n-exempt.js`. **Scope**: `packages/libs/atlas-vue/src/**/*.{ts,vue}`,
excluding `src/**/tests/**`.

**Guarded rules**: `vue/no-bare-strings-in-template`, `vue/no-restricted-syntax`,
`no-restricted-syntax`.

| Directive                                                                             | Description                                         | Result                 |
| ------------------------------------------------------------------------------------- | --------------------------------------------------- | ---------------------- |
| `eslint-disable-next-line <guarded>` / `eslint-disable-line <guarded>`                | `-- i18n-exempt: <reason ≥ 3 chars>`                | pass                   |
| same                                                                                  | missing, or without the `i18n-exempt:` prefix       | report `missingReason` |
| same                                                                                  | `-- i18n-exempt:` with an empty or too-short reason | report `missingReason` |
| `eslint-disable <guarded>` (block, file-wide)                                         | any                                                 | report `fileWide`      |
| HTML comment in a `.vue` template, `<!-- eslint-disable-next-line <guarded> -- … -->` | same rules as above                                 | as above               |
| directive that names no guarded rule                                                  | —                                                   | ignored                |

**Messages**

- `missingReason`: "An i18n exemption needs 'i18n-exempt: <reason>' on the same line."
- `fileWide`: "i18n rules can't be disabled for a whole file; exempt single lines with 'i18n-exempt: <reason>'."
- `keyPrefix`: "Message keys in {{family}} start with '{{slug}}.'."

`linterOptions.reportUnusedDisableDirectives` is set to `"error"` for `atlas-vue/src`.

## Test cases (`eslint-rules/i18n-exempt.test.js`)

These cases run against `src/components/Card/CardHeader.vue`.

| Input                                                                                                                           | Expected                                     |
| ------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| `<template><p>Billing</p></template>`                                                                                           | error from `vue/no-bare-strings-in-template` |
| `<!-- eslint-disable-next-line vue/no-bare-strings-in-template -- i18n-exempt: brand name -->` on the line above `<p>Atlas</p>` | no errors                                    |
| the same with `-- brand name` (no prefix)                                                                                       | `missingReason`                              |
| the same with `-- i18n-exempt:` (empty)                                                                                         | `missingReason`                              |
| `/* eslint-disable no-restricted-syntax */` in a `.ts` file                                                                     | `fileWide`                                   |
| `t("card.title", "Title")`                                                                                                      | pass                                         |
| `t("button.title", "Title")` in Card                                                                                            | `keyPrefix`                                  |
| `t(key, "Title")` / `t("card.title", label)`                                                                                    | `T_MESSAGE`                                  |
