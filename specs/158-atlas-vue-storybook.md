# SPEC-158: atlas-vue Storybook

| Field    | Value                                                                                                                                                                                                                                                                                           |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                           |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                        |
| Assumes  | An npm workspace with Node 24 and a lockfile; the `atlas-vue` package built from the same workspace, with `createAtlas`, `AtlasIconKey`, `atlas-vue/style.css`, `memoryFlags` from `atlas-vue/flags` and an in-memory identity for `atlas-vue/policy`; Chromium available to Playwright         |
| Delivers | `apps/atlas-monorepo/storybook-vue/`: `package.json`, `.storybook/` (`main.ts`, `preview.ts`, `preview.css`, `atlas-viewports.json`, `storyFlags.ts`, `storyLocale.ts`, `storyPolicy.ts`, `StoryControls.ts`, `vitest.setup.ts`), `vitest.config.ts`, `src/stories/`, `scripts/screenshots.mjs` |

## Context

Storybook is the workshop for atlas-vue: every component family has
stories that show each documented state, and those stories are also tests.
Each story is rendered in a real browser, checked for accessibility, and
can be captured as screenshots for the component docs.

The Storybook app is a consumer of the published package shape, so it
imports `atlas-vue` by package name, the way a real app does.

## Goals

- One story file per family covering every documented state.
- Every story run as a browser test with an accessibility check.
- Toolbar switches for text direction and message language.
- Repeatable screenshots at three fixed widths.

## Out of scope

- Publishing Storybook to a public host.
- Visual regression baselines.
- Component unit tests, which live in the library.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                   |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-158-1 | The project MUST be the npm workspace `@atlas/storybook-vue` with scripts `dev` (port 6006), `build`, `test`, `typecheck` and `screenshots`, using the Vue 3 Vite framework and the docs, links, accessibility and Vitest addons, all pinned in the lockfile. |
| R-158-2 | Stories MUST import from `atlas-vue` and its public entries only, never from library source paths.                                                                                                                                                            |
| R-158-3 | `preview.ts` MUST install `createAtlas` with a story locale, in-memory flags and an in-memory policy, provide an icon resolver backed by an icon library, and import `atlas-vue/style.css`.                                                                   |
| R-158-4 | The toolbar MUST offer direction (`ltr`, `rtl`) and messages (`en`, `pseudo`); the pseudo locale MUST accent every library message so text that bypasses the locale stands out.                                                                               |
| R-158-5 | Viewports MUST include `atlasMobile` (360 × 800), `atlasTablet` (768 × 1024) and `atlasDesktop` (1280 × 800), defined once in `atlas-viewports.json` and read by both the preview and the screenshot script.                                                  |
| R-158-6 | Every component family MUST have a story file whose stories cover each state its docs list. Shared concerns (feature flags, policy, locale, native forms, nested layers, builders) MUST have their own story files.                                           |
| R-158-7 | `npm run test` MUST run every story in headless Chromium through Vitest browser mode, and fail on a render error, a failed play function or an accessibility violation.                                                                                       |
| R-158-8 | The Vite build MUST use the same CSS target as the library, so stories show the CSS that apps receive.                                                                                                                                                        |
| R-158-9 | `npm run screenshots` MUST capture named stories and interaction states (default, hover, focus, active, or scripted steps) at the configured viewports at 2× scale into one labelled image or separate images, hiding story controls.                         |

## Design

```
storybook-vue/
├── .storybook/
│   ├── main.ts            # stories glob, addons, shared CSS target
│   ├── preview.ts         # createAtlas, icon resolver, toolbar, viewports
│   ├── atlas-viewports.json
│   ├── storyFlags.ts      # in-memory flags
│   ├── storyLocale.ts     # en + pseudo messages
│   └── storyPolicy.ts     # in-memory identity
├── src/stories/<Family>.stories.ts
├── scripts/screenshots.mjs
└── vitest.config.ts       # storybookTest + browser mode (chromium)
```

> **D-158-1** Stories are the browser tests. _Reason:_ one artefact shows
> and tests each state; a separate browser suite would drift from it.

> **D-158-2** Accessibility violations fail the test run. _Reason:_ the
> library promises WCAG 2.2 AA; a warning-only check is ignored.

> **D-158-3** Import by package name. _Reason:_ stories then prove the
> public entries work, not internal paths.

## Acceptance criteria

| ID       | Check                                                                       | How it runs                                                 |
| -------- | --------------------------------------------------------------------------- | ----------------------------------------------------------- |
| AC-158-1 | Every story renders and passes its accessibility check in headless Chromium | `npm run test` in `apps/atlas-monorepo/storybook-vue/`      |
| AC-158-2 | Storybook builds to static files                                            | `npm run build` in `apps/atlas-monorepo/storybook-vue/`     |
| AC-158-3 | Stories type-check                                                          | `npm run typecheck` in `apps/atlas-monorepo/storybook-vue/` |
| AC-158-4 | A story importing from `packages/libs/atlas-vue/src` fails the import check | import check script in `apps/atlas-monorepo/storybook-vue/` |
| AC-158-5 | Every family folder in `atlas-vue` has a matching story file                | story coverage check script                                 |

## Risks

| Risk                         | Mitigation                                                          |
| ---------------------------- | ------------------------------------------------------------------- |
| Browser tests are slow       | All stories share one headless browser instance.                    |
| Story states drift from docs | The coverage check and docs screenshots come from the same stories. |
