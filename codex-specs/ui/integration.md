# Installing and testing the library

[UI library](README.md) / Installing and testing the library

Install only the features an application uses. Storybook is a separate consumer of the published interfaces and provides the browser checks for each family.

[App plugin](#app-plugin) · [Storybook](#storybook)

## App plugin

Plugin installation must isolate optional features and preserve their initialization order.

- `createAtlas(options = {})` must return a Vue plugin. `AtlasOptions` must be `{ locale?: LocaleOptions; builder?: BuilderRegistryOptions; flags?: FlagsPlugin; policy?: PolicyPlugin }`.
- Install the supplied plugins in the order `flags`, `policy`, `locale`, then `builder`.
- `createAtlas` must import flags and policy as types only, so the root entry contains no flag or policy code.
- `createAtlas()` with no options must install nothing and not fail.
- The plugin must read no browser API during install, so it works in server rendering.

**Acceptance checks**

- Each option installs its piece. Omitted options install nothing.
- Install order is flags, policy, locale, builder.
- The built root entry contains no flag or policy code.
- The plugin installs inside a server render.
- When only policy and builder options are supplied, policy installs before the builder and neither flags nor locale is installed.

## Storybook

Storybook must demonstrate the published library surface without relying on private files.

- The project must be the npm workspace `@atlas/storybook-vue` with scripts `dev` (port 6006), `build`, `test`, `typecheck` and `screenshots`, using the Vue 3 Vite framework and the docs, links, accessibility and Vitest addons, all pinned in the lockfile.
- Stories must import from `atlas-vue` and its public entries only, never from library source paths.
- `preview.ts` must install `createAtlas` with a story locale, in-memory flags and an in-memory policy, provide an icon resolver backed by an icon library, and import `atlas-vue/style.css`.
- The toolbar must offer direction (`ltr`, `rtl`) and messages (`en`, `pseudo`). The pseudo locale must accent every library message so text that bypasses the locale stands out.
- Viewports must include `atlasMobile` (360 × 800), `atlasTablet` (768 × 1024) and `atlasDesktop` (1280 × 800), defined once in `atlas-viewports.json` and read by both the preview and the screenshot script.
- Every component family must have a story file whose stories cover each state its docs list. Shared concerns (feature flags, policy, locale, native forms, nested layers, builders) must have their own story files.
- `npm run test` must run every story in headless Chromium through Vitest browser mode, and fail on a render error, a failed play function or an accessibility violation.
- The Vite build must use the same CSS target as the library, so stories show the CSS that apps receive.
- `npm run screenshots` must capture named stories and interaction states (default, hover, focus, active, or scripted steps) at the configured viewports at 2× scale into one labelled image or separate images, hiding story controls.

**Acceptance checks**

- Every story renders and passes its accessibility check in headless Chromium.
- Storybook builds to static files.
- Stories type-check.
- A story importing from `atlas-vue/src` fails the import check.
- Every family folder in `atlas-vue` has a matching story file.
- When a story imports a symbol from the library source tree, the import check fails even if the story renders.
