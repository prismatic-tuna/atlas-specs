# Data Model: atlas-vue Storybook

This feature has no persisted data. The entities below are the config files,
in-memory story state and check inputs the workspace defines. Their file
formats are in [contracts/](./contracts/).

## Viewport (`.storybook/atlas-viewports.json`)

| Field                            | Type                                             | Rule                                                    |
| -------------------------------- | ------------------------------------------------ | ------------------------------------------------------- |
| key                              | `atlasMobile` \| `atlasTablet` \| `atlasDesktop` | All three required (R-158-5); other keys allowed        |
| `name`                           | string                                           | Toolbar label                                           |
| `styles.width` / `styles.height` | `"<n>px"`                                        | 360×800, 768×1024, 1280×800 for the three required keys |
| `type`                           | `mobile` \| `tablet` \| `desktop`                | Storybook viewport type                                 |

Read by `preview.ts` (toolbar viewports) and `screenshots.mjs` (capture size, at 2× device scale). It is the only definition of these sizes.

## Story globals (toolbar)

| Global   | Values         | Default | Effect                                                                                 |
| -------- | -------------- | ------- | -------------------------------------------------------------------------------------- |
| `dir`    | `ltr`, `rtl`   | `ltr`   | Sets `document.documentElement.dir`                                                    |
| `locale` | `en`, `pseudo` | `en`    | Sets `storyLocale`. `pseudo` accents, pads and brackets every resolved library message |

Any unknown value falls back to `ltr` or `en`. These are display settings, not access grants.

## Story app context (installed once in `preview.ts`)

| Piece  | Source                                                                              | State                                                                                                              |
| ------ | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Locale | `storyLocale.ts` → `resolveStoryMessage(key, defaultMessage)`                       | `storyLocale` ref and a `seen` map (key → default message) for the I18n story                                      |
| Flags  | `storyFlags.ts` → `memoryFlags({...})` from `atlas-vue/flags`                       | One shared set. Stories call `storyFlags.set`                                                                      |
| Policy | `storyPolicy.ts` → `policies({ identity: fromStore(...) })` from `atlas-vue/policy` | `Identity` starts as `signedOut` (`authenticated: false`, no roles or permissions). Stories call `storyPolicy.set` |
| Icons  | `AtlasIconKey` → `@lucide/vue` by name                                              | Unknown names fall back to `HelpCircle`. Size `sm`/`md`/`lg`/`xl` → 16/20/24/32 px                                 |

**Identity state transitions:** `signedOut` → (story calls `set(identity)`) → signed-in identity → (`set(signedOut)`) → `signedOut`. Shared state is reset between stories by each story's setup or play, and open layers by `resetTopLayer()` in `vitest.setup.ts`.

## Story file

| Field       | Rule                                                                                                                                   |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Path        | `src/stories/<Name>.stories.ts` (the glob `../src/**/*.stories.@(js\|jsx\|mjs\|ts\|tsx)`)                                              |
| Imports     | `atlas-vue`, or `atlas-vue/<export key>`, `vue`, `storybook/*`, `@storybook/*`, `.storybook/*` helpers. Never library source (R-158-2) |
| Stories     | One named export per documented state in `docs/components/<Name>.md`. Interaction states use `play` functions                          |
| Test result | Fails on a render error, a play failure or an axe violation (`a11y.test: "error"`)                                                     |

## Family map (`story-families.json`)

| Field | Type                                                         | Rule                                                             |
| ----- | ------------------------------------------------------------ | ---------------------------------------------------------------- |
| key   | family folder name (e.g. `Buttons`)                          | Must exist in the `atlas-vue` `dist/src/components/` folder list |
| value | non-empty array of story file base names (e.g. `["Button"]`) | Each must exist as `src/stories/<value>.stories.ts`              |

A family with no entry must have `src/stories/<Family>.stories.ts`. The coverage check fails if the family list is empty.

## Screenshot row (`--config` JSON array)

| Field                                                | Type                                        | Required | Rule                                         |
| ---------------------------------------------------- | ------------------------------------------- | -------- | -------------------------------------------- |
| `label`                                              | string (non-empty)                          | yes      | Label text in the composite image            |
| `story`                                              | string                                      | no       | Story id. Default `--story`                  |
| `selector` / `captureSelector` / `click` / `waitFor` | CSS selector string                         | no       | Override the CLI defaults                    |
| `args`                                               | string `k:v;…`                              | no       | Storybook URL args                           |
| `interaction`                                        | `default` \| `hover` \| `focus` \| `active` | no       | Default `default`                            |
| `blur`                                               | boolean                                     | no       |                                              |
| `padding`                                            | number ≥ 0                                  | no       |                                              |
| `viewports`                                          | array of viewport keys                      | no       | Each must be a key in `atlas-viewports.json` |
| `before`                                             | string                                      | no       | Playwright locator expression on `trigger`   |

The row is strict: unknown keys are rejected. The array must be non-empty. Validation runs before the browser starts.

## Self-test case

| Field      | Value                                                                                                          |
| ---------- | -------------------------------------------------------------------------------------------------------------- |
| check      | `check-imports` \| `check-coverage` \| `screenshots` \| `a11y`                                                 |
| good input | Real tree or a valid config. Expects exit 0 (not run for a11y, because the main `storybook` project covers it) |
| bad input  | Fixture under `scripts/fixtures/<check>/`                                                                      |
| expected   | `status !== 0` **and** stderr or stdout contains the message from [contracts/cli.md](./contracts/cli.md)       |
