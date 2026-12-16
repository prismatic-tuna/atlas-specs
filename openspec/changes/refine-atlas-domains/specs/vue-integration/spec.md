# Spec Delta

## MODIFIED Requirements

### Requirement: App plugin

Plugin installation MUST isolate optional features and preserve their initialization order.

The local rules R-157-1 through R-157-5 apply.

#### Scenario: AC-157-1 — An app selects plugin options

- **WHEN** an app selects plugin options
- **THEN** Each option installs its piece; omitted options install nothing.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-157-2 — Multiple plugin features are enabled

- **WHEN** multiple plugin features are enabled
- **THEN** Install order is flags, policy, locale, builder.

_Verification_ — unit test with spy plugins

#### Scenario: AC-157-3 — The root entry is bundled

- **WHEN** the root entry is bundled
- **THEN** The built root entry contains no flag or policy code.

_Verification_ — bundle test after build

#### Scenario: AC-157-4 — A server-rendered app installs the plugin

- **WHEN** a server-rendered app installs the plugin
- **THEN** The plugin installs inside a server render.

_Verification_ — server-render test

#### Scenario: Partial installation

- **WHEN** only policy and builder options are supplied
- **THEN** policy installs before the builder and neither flags nor locale is installed.

### Requirement: Storybook

Storybook MUST demonstrate the published library surface without relying on private files.

The local rules R-158-1 through R-158-9 apply.

#### Scenario: AC-158-1 — Stories run in the browser

- **WHEN** stories run in the browser
- **THEN** Every story renders and passes its accessibility check in headless Chromium.

_Verification_ — `npm run test` in `apps/atlas-monorepo/storybook-vue/`

#### Scenario: AC-158-2 — The static site is built

- **WHEN** the static site is built
- **THEN** Storybook builds to static files.

_Verification_ — `npm run build` in `apps/atlas-monorepo/storybook-vue/`

#### Scenario: AC-158-3 — Story types are checked

- **WHEN** story types are checked
- **THEN** Stories type-check.

_Verification_ — `npm run typecheck` in `apps/atlas-monorepo/storybook-vue/`

#### Scenario: AC-158-4 — A story imports private source

- **WHEN** a story imports private source
- **THEN** A story importing from `packages/libs/atlas-vue/src` fails the import check.

_Verification_ — import check script in `apps/atlas-monorepo/storybook-vue/`

#### Scenario: AC-158-5 — A component family ships

- **WHEN** a component family ships
- **THEN** Every family folder in `atlas-vue` has a matching story file.

_Verification_ — story coverage check script

#### Scenario: Private example import

- **WHEN** a story imports a symbol from the library source tree
- **THEN** the import check fails even if the story renders.
