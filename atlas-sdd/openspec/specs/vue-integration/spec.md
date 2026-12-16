# Vue Integration Specification

## Purpose

Install optional Vue features and exercise their public APIs in Storybook.

## Contract

### Rules 157

**App plugin** · [Acceptance](#requirement-157-app-plugin)

**Scope** — `src/plugin.ts`: `createAtlas` and `AtlasOptions`, exported from the root entry

**Prerequisites** — The `atlas-vue` package builds; `installLocale(app, options)` and `LocaleOptions` from `@atlas-vue/locale`; `installBuilder(app, options)` and `BuilderRegistryOptions` from `@atlas-vue/registry`; a flags plugin and a policy plugin, each a Vue plugin with `install(app)`

- **R-157-1** `createAtlas(options = {})` MUST return a Vue plugin. `AtlasOptions` MUST be `{ locale?: LocaleOptions; builder?: BuilderRegistryOptions; flags?: FlagsPlugin; policy?: PolicyPlugin }`.
- **R-157-2** On install, the plugin MUST install, in this order and only when given: `flags`, `policy`, `locale`, `builder`.
- **R-157-3** `createAtlas` MUST import flags and policy as types only, so the root entry contains no flag or policy code.
- **R-157-4** `createAtlas()` with no options MUST install nothing and not fail.
- **R-157-5** The plugin MUST read no browser API during install, so it works in server rendering.

### Rules 158

**Storybook** · [Acceptance](#requirement-158-storybook)

**Scope** — `apps/atlas-monorepo/storybook-vue/`: `package.json`, `.storybook/` (`main.ts`, `preview.ts`, `preview.css`, `atlas-viewports.json`, `storyFlags.ts`, `storyLocale.ts`, `storyPolicy.ts`, `StoryControls.ts`, `vitest.setup.ts`), `vitest.config.ts`, `src/stories/`, `scripts/screenshots.mjs`

**Prerequisites** — An npm workspace with Node 24 and a lockfile; the `atlas-vue` package built from the same workspace, with `createAtlas`, `AtlasIconKey`, `atlas-vue/style.css`, `memoryFlags` from `atlas-vue/flags` and an in-memory identity for `atlas-vue/policy`; Chromium available to Playwright

- **R-158-1** The project MUST be the npm workspace `@atlas/storybook-vue` with scripts `dev` (port 6006), `build`, `test`, `typecheck` and `screenshots`, using the Vue 3 Vite framework and the docs, links, accessibility and Vitest addons, all pinned in the lockfile.
- **R-158-2** Stories MUST import from `atlas-vue` and its public entries only, never from library source paths.
- **R-158-3** `preview.ts` MUST install `createAtlas` with a story locale, in-memory flags and an in-memory policy, provide an icon resolver backed by an icon library, and import `atlas-vue/style.css`.
- **R-158-4** The toolbar MUST offer direction (`ltr`, `rtl`) and messages (`en`, `pseudo`); the pseudo locale MUST accent every library message so text that bypasses the locale stands out.
- **R-158-5** Viewports MUST include `atlasMobile` (360 × 800), `atlasTablet` (768 × 1024) and `atlasDesktop` (1280 × 800), defined once in `atlas-viewports.json` and read by both the preview and the screenshot script.
- **R-158-6** Every component family MUST have a story file whose stories cover each state its docs list. Shared concerns (feature flags, policy, locale, native forms, nested layers, builders) MUST have their own story files.
- **R-158-7** `npm run test` MUST run every story in headless Chromium through Vitest browser mode, and fail on a render error, a failed play function or an accessibility violation.
- **R-158-8** The Vite build MUST use the same CSS target as the library, so stories show the CSS that apps receive.
- **R-158-9** `npm run screenshots` MUST capture named stories and interaction states (default, hover, focus, active, or scripted steps) at the configured viewports at 2× scale into one labelled image or separate images, hiding story controls.

## Requirements

### Requirement: 157 App plugin

Plugin installation MUST isolate optional features and preserve their initialization order.

Apply [the App plugin rules](#rules-157).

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

#### Scenario: EX-157-1 — Partial installation

- **WHEN** only policy and builder options are supplied
- **THEN** policy installs before the builder and neither flags nor locale is installed.

### Requirement: 158 Storybook

Storybook MUST demonstrate the published library surface without relying on private files.

Apply [the Storybook rules](#rules-158).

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

#### Scenario: EX-158-1 — Private example import

- **WHEN** a story imports a symbol from the library source tree
- **THEN** the import check fails even if the story renders.
