# Research: atlas-vue component family contract

These findings come from reading the repository as it is now: `eslint.config.js`,
`eslint-rules/`, `packages/libs/atlas-vue/` and `.github/workflows/ci.yml`. No network
access, builds or tests were used.

## R1 Existing families vs the contract

**Findings**

- There are 27 family folders under `packages/libs/atlas-vue/src/components/`, not
  counting `Primitive`.
- Their types live in a shared `src/types/*.ts`, one file per family, imported through
  `@atlas-vue/types`. This breaks R-116-1.
- All family CSS is in the single file `src/styles/atlas-vue.css`, which has 2,565 lines
  and no `@import` lines. This breaks R-116-4 and R-116-12.
- Message keys are listed centrally in `src/locale/types.ts` (`atlasMessageKeys`). This
  breaks R-116-1 and R-116-7.
- Busy and field logic lives in `src/composables/useBusy.ts` and `useField.ts`. R-116-10
  wants it in the family folder.
- Family tests live in `src/tests/components/<Family>/`, not in
  `<Family>/tests/` as the Design section shows.

**Decision**: Add a closed, shrink-only **legacy baseline**
(`packages/libs/atlas-vue/scripts/family-baseline.json`).

- Each entry names a family and the check IDs it may still fail.
- `check-families` fails if:
  - a family **not** in the baseline fails any check
  - a baseline entry names a check the family now **passes**, so stale entries must be
    removed
  - the baseline names a folder that doesn't exist
- `domain-imports` reads the same file. It allows `@atlas-vue/types`, and the
  composables that hold family logic, only for baseline families that list the
  matching check.
- New families can't use the baseline. It is created once, in this feature's PR, and
  review rejects any later additions.

**Rationale**: This keeps `main` green, turns the contract on for every new family
straight away, and makes the remaining migration visible and measurable. It also
respects the spec's out-of-scope rule ("Any particular family").

**Alternatives considered**

- _Migrate all 27 families here._ Rejected because it is out of scope and breaks G-8.
- _Only check the families in a hand-kept "conforming" list._ Rejected because it
  breaks R-116-12, since adding a family would mean editing the list. It is also
  fail-open: a family that is forgotten gets no checks.
- _Warn instead of error for legacy families._ Rejected because warnings are not
  gates (G-3).

**Owner confirmation required.** This is blocking item 1 in [plan.md](plan.md).

## R2 Unmet assumptions

**Findings**

- `PrimitiveProps` is exported from `@atlas-vue/types` (`src/types/primitive.ts`). It is
  not exported from `@atlas-vue/primitive`.
- `@atlas-vue/utils` exports `cn`, `isDev` and four `warnIf*` helpers, but no `warnOnce`.
- `@atlas-vue/locale` exports `atlasMessageKeys` and `AtlasMessageKey`, but no
  augmentable `AtlasMessages` interface.

**Decision**: Treat all three as preconditions owned by the primitive, utils and locale
modules. This feature doesn't add them. The contract and the checks are written against
the assumed API. A precondition task in `tasks.md` will confirm each export exists
before the family-facing parts of the contract are turned on.

**Rationale**: Under G-6 and G-8, each module owns its own published contract.

**Alternatives considered**: Add the exports here. Rejected because that changes
contracts this feature doesn't own.

## R3 `domain-imports` as a rule, not configuration

**Findings**: The boundaries are currently enforced by about 20 `no-restricted-imports`
blocks plus a local `atlas-dynamic/imports` rule. They are generated from a hardcoded
`atlasFamilies` array that is already out of date: it is missing Navbar, Popover,
RadioGroup, Select, Sidebar, Switch, Tabs and Tooltip. The current allow-list
(`components/(Icons|Link)`, `types`) doesn't match R-116-9.

**Decision**: Write `eslint-rules/domain-imports.js` as a real rule, registered as
`atlas/domain-imports`.

- It works out the importing file's family from its path
  (`src/components/<Family>/…`).
- It checks `ImportDeclaration`, `ExportNamedDeclaration`/`ExportAllDeclaration` with a
  source, and `ImportExpression`, in both `.ts` and `.vue` files (the latter through the
  template visitor).
- It uses the R-116-9 allow-list ([contracts/domain-imports.md](contracts/domain-imports.md)).

The family-specific blocks and `atlasFamilies` are removed from `eslint.config.js`. The
non-family blocks (builder, flags, policy, router, plugin, locale, registry) stay as they
are.

**Rationale**: AC-116-1 names the rule. Working the family out from the path is the only
approach that meets R-116-12, because no list needs editing when a family is added. A
single rule also replaces the duplicated static and dynamic configuration.

**Alternatives considered**: Keep `no-restricted-imports` and generate `atlasFamilies`
with `fs.readdirSync` in the config. Rejected because it still needs one config block per
family, gives no named rule to test, and can't express "another family's `index.ts` is
allowed but its internals are not" cleanly.

## R4 Automated accessibility checker

**Findings**: `axe-core@4.14.1` and `jsdom@27.4.0` are in `package-lock.json`, pulled in
by other workspaces, but `atlas-vue` doesn't declare either. The package's Vitest
environment is `node`, and existing component tests use SSR `renderToString`.

**Decision**: Add both to `atlas-vue` as pinned devDependencies. Add
`src/tests/support/index.ts` with `expectAccessible(target, { rules? })`, which runs
`axe.run` limited to WCAG 2.0, 2.1 and 2.2 A/AA tags.

- Family tests use `// @vitest-environment jsdom`, mount each documented state, and call
  the helper.
- The `color-contrast` rule is turned off in the helper, because jsdom doesn't compute
  layout or colour. Contrast is covered by the token rule instead (R-116-4): colours
  come only from reviewed `--atlas-*` tokens.
- Keyboard operation and visible focus are asserted by explicit tests in each family,
  because axe can't check them.

**Rationale**: axe-core is the de facto engine and is already in the lockfile, so G-7
holds with no new transitive tree. jsdom 27 is the version the spec names.

**Alternatives considered**

- _`vitest-axe` or `jest-axe` wrappers._ Rejected because they add a dependency for a
  ten-line helper.
- _Playwright-based checks in Storybook._ Rejected because the spec scopes docs and
  stories out, and they need a browser.

**Note**: The spec's Stack field doesn't list axe-core, but R-116-8 requires "an
automated accessibility check". The spec owner should confirm the choice when reviewing
this plan.

## R5 Stylesheet parsing and the colour rule

**Findings**: Physical-property detection already exists as a regex test
(`src/tests/styles/logicalProperties.test.ts`). Regexes break on nesting and comments.
`postcss` is in the lockfile.

**Decision**: `check-families.mjs` parses each `<family>.css` with `postcss` and walks
the declarations.

- **Colour** (AC-116-3): fail on any literal colour token in a declaration value or
  custom-property definition. That covers hex values, named colours other than
  `transparent`, `currentColor` and `inherit`, and the functions `rgb()`, `hsl()`,
  `oklch()`, `oklab()`, `lab()`, `lch()`, `color()` and `color-mix()` with literal
  arguments. Colours are allowed only as `var(--atlas-*)` or a `color-mix()` whose
  colour arguments are all `var(--atlas-*)`.
- **Theme variables** (R-116-4): `var(--spacing…)`, `var(--radius-…)` and
  `var(--font-…)` must have a fallback.
- **Locally declared tokens**: a `--atlas-<family>-*` token used in the file must be
  declared in that same file.
- **Layer**: every rule must sit inside `@layer components`.
- **Class names**: must match `^atlas-<family>(-[a-z0-9]+)*(--[a-z0-9-]+)?$`, where
  `<family>` is the folder name in kebab-case.
- **Logical properties** (R-116-11): reuses the physical-property list from the existing
  test, moved into the script.

**Rationale**: A real parser is reliable on nested CSS and on Tailwind 4 at-rules.

**Alternatives considered**: Stylelint with custom plugins. Rejected because it adds a
tool and its plugin ecosystem for four checks.

## R6 Where family tests live

**Findings**: Vitest only includes `src/tests/**/*.test.ts`. `tsconfig.json` excludes
only `src/tests`. The package's `AGENTS.md` says "put tests in `src/tests`".

**Decision**: Follow the approved spec's Design (`<Family>/tests/`). Add
`src/components/*/tests/**/*.test.ts` to the Vitest `include` and to
`tsconfig.test.json`, and exclude `src/components/*/tests` in `tsconfig.json` so tests
never reach the build or declaration output. The existing `(^|/)tests(/|$)` import ban
keeps library code from importing tests.

A relative path from `<Family>/tests/` to `src/tests/support/` would need `../`, which
the lint bans. So the helper is exposed as the alias `@atlas-vue/testing-support`, which
maps to `./src/tests/support/index.ts`.

- The alias is added to `tsconfig.json` `paths`, because `vite.config.ts` builds its
  aliases from there.
- `domain-imports` rejects it in any file outside a `tests/` folder.

**Rationale**: The spec is approved, and the package guide must follow it ([R8](#r8-stale-package-guidance)).

**Alternatives considered**: Keep tests in `src/tests/components/<Family>/`. Rejected
because it contradicts the spec's Design tree, and AC-116-4 has to find each family's
tests by its folder.

## R7 Enforcing `i18n-exempt`

**Findings**: `vue/no-bare-strings-in-template`, `vue/no-restricted-syntax` and
`no-restricted-syntax` already reject bare strings and malformed `t` calls. The escape
hatch is a convention (`-- i18n-exempt: <reason>`) that nothing enforces. A plain
`eslint-disable-next-line vue/no-bare-strings-in-template` with no reason passes today.

**Decision**: Add `eslint-rules/i18n-exempt.js` (`atlas/i18n-exempt`).

- It scans `sourceCode.getAllComments()`, plus template HTML comments in `.vue` files
  through `vue-eslint-parser`'s token store.
- It reports every `eslint-disable`, `eslint-disable-line` or `eslint-disable-next-line`
  directive that names one of the i18n rules unless its description matches
  `/^i18n-exempt:\s*\S.{2,}/`.
- A file-wide disable (`/* eslint-disable … */` with no `-line` or `-next-line`) of an
  i18n rule is always reported.

The config also sets `linterOptions.reportUnusedDisableDirectives: "error"` for
`atlas-vue/src`, so exemptions that are no longer needed get removed.

**Rationale**: This meets AC-116-2 exactly. The same line with a reason passes; without
one it fails.

**Alternatives considered**: The `eslint-comments/require-description` plugin rule.
Rejected because it isn't installed and can't require the `i18n-exempt:` prefix.

## R8 Stale package guidance

**Findings**: `packages/libs/atlas-vue/AGENTS.md` says that CI is disabled and that local
checks are the gate. Neither is true: `ci.yml` runs `quality` on every PR. It also says
"put tests in `src/tests`".

**Decision**: As part of implementation, update the package guide's "Build and test",
"Core beliefs" and worked-example sections. They should point to hosted CI as the gate
(G-1), describe the `<Family>/tests/` layout, and add `check:families` to the check list.
No checks are run on agent compute.

**Rationale**: Under G-1 and the constitution's execution requirements, the hosted run is
the only acceptance.

## R9 Variants and data attributes

**Decision**

- R-116-5: the layout check requires a `variants.ts` that imports `cva` from
  `class-variance-authority` whenever a family's `index.ts` exports a `*Variants`
  symbol. Props types are `VariantProps<typeof xVariants>`, enforced by
  `vue-tsc --noEmit` through the type tests the family adds.
- R-116-6: the stylesheet check rejects modifier classes that encode state. It flags
  selectors containing `--(open|closed|active|inactive|disabled|checked|selected|busy|invalid)`
  and points to `[data-state]` or `[data-disabled]` instead.

**Rationale**: Each of these is a static rule that needs no runtime.
