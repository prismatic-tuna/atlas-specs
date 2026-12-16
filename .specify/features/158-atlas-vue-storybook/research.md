# Research: atlas-vue Storybook

Planning read only files in the repository. No git, builds, tests or network
calls were run. Findings come from the current tree: `apps/storybook-vue/`,
`packages/libs/atlas-vue/`, the root `package.json`, `.github/workflows/ci.yml`
and `docs/components/`.

## R1 Workspace path

- **Decision**: Implement in `apps/storybook-vue/` (workspace `@atlas/storybook-vue`).
- **Rationale**: The spec's `apps/atlas-monorepo/storybook-vue/` puts the
  repository name in front of the app path. The root `package.json` workspaces
  are `apps/*` and `packages/*/*`, so `apps/atlas-monorepo/storybook-vue` would
  not be a workspace at all. The workspace already exists at
  `apps/storybook-vue/` under the required name. CI and docs commands use
  `-w @atlas/storybook-vue`, so they do not depend on the path.
- **Alternatives considered**: Moving the app to `apps/atlas-monorepo/storybook-vue/`.
  Rejected: it breaks the workspace glob and changes no behaviour.

## R2 CSS target entry (`atlas-vue/css-target`)

- **Decision**: `main.ts` imports `{ cssTarget }` from `atlas-vue/css-target`.
  The `atlas-vue` package must add `"./css-target"` to its `exports`, with the
  built JS and its `.d.ts`. This is an upstream prerequisite. Until it lands,
  the main.ts task is blocked. It must not fall back to a source path.
- **Rationale**: The spec's Assumes field lists this entry, and R-158-8 needs
  it. Today `packages/libs/atlas-vue/package.json` exports `.`, `./builder`,
  `./flags*`, `./policy*`, `./router`, `./testing`, `./style.css` and
  `./tailwind.css`, but not `./css-target`. `main.ts` currently imports
  `../../../packages/libs/atlas-vue/css-target`, which is library source.
  Under G-6 the library owns this value, so the export is added in the library.
- **Alternatives considered**:
  - Keep the relative import. Rejected: it breaks R-158-8, and the import check (R6) would fail it.
  - Copy the target list into Storybook. Rejected: it would drift from what apps receive, which defeats R-158-8.
  - Read Vite's `build.cssTarget` from the library's config file. Rejected: that is still library source.

## R3 How self-tests run inside `npm run test`

- **Decision**: `vitest.config.ts` defines two projects:
  - `storybook`: today's `storybookTest` plugin with browser mode (Playwright, Chromium, headless).
  - `self-tests`: `environment: "node"`, `include: ["scripts/self-tests/*.test.mjs"]`.

  Each self-test runs its check as a child process (`node:child_process`
  `spawnSync` with `process.execPath`). It asserts `status !== 0` and an exact
  message substring. It also runs the check against the real tree and asserts
  `status === 0`, so the check is proven in both directions.

- **Rationale**: R-158-10 requires these checks inside `npm run test`. A child
  process tests the real CLI, exit code and stderr. Importing a function would
  skip the exit code.
- **Alternatives considered**: Separate npm scripts such as `test:checks`.
  Rejected: R-158-10 says "inside `npm run test`". Node's `node --test` runner.
  Rejected: it adds a second runner and a second report.

## R4 Accessibility self-test (fixture with a known violation)

- **Decision**: `scripts/fixtures/a11y/` contains:
  - its own `.storybook-a11y/` config, which reuses the real `preview.ts` and sets `stories` to the fixture only;
  - `Violation.stories.ts`, an icon-only `AtlasButton` with no accessible name (axe rule `button-name`);
  - a `vitest.config.ts` that points `storybookTest` at that config dir.

  `a11y-violation.test.mjs` runs `vitest run --config scripts/fixtures/a11y/vitest.config.ts`
  as a child process. It asserts a non-zero exit and output that contains
  `button-name`. The fixture story imports `atlas-vue` by package name.

- **Rationale**: The only way to prove the real check fails a story is to run
  that check, meaning the a11y addon afterEach with `test: "error"`, as a
  separate run. Inside the main run, a failing story would fail the whole
  suite. This adds one extra browser start, which is the only exception to
  "one shared browser".
- **Alternatives considered**: Calling `axe-core` directly on fixture markup.
  Rejected: it proves axe works, not that Storybook's `a11y.test: "error"`
  wiring fails the run. Using `test: "todo"` in the fixture with an assertion
  on the result. Rejected: it does not show a failed result through the same
  path.

## R5 Story coverage check and family list

- **Decision**: `scripts/check-coverage.mjs` takes `--families <dir>`. By
  default this is the `dist/src/components/` folder of the resolved `atlas-vue`
  package, which holds per-family declaration folders. It also takes
  `--stories <dir>` (default `src/stories`) and `--map <file>` (default
  `story-families.json`). For each family folder it needs at least one mapped
  story file that exists. An unmapped family must have `<Family>.stories.ts`.
  The check fails if the family list is empty, and if the map names a family
  or story file that does not exist (G-3).
- **Map**: Folder names differ from story names in several places: `Buttons`→`Button`,
  `Dropdowns`→`Dropdown`, `Field`→`FormField`, `Headers`→`Header`, `Icons`→`Icon`,
  `Navigation`→`NavigationItem`,`NavigationItems`, `Input`→`Input`,`InputDateTime`,
  `Form`→`NativeForm`,`FormBuilder`. `Primitive` has no story file of the same
  name. The task must map it to `ControlSemantics` only if that file covers
  every state in `docs/components/Primitive.md`. Otherwise it adds
  `Primitive.stories.ts`.
- **State coverage**: R-158-6 asks that stories cover "each state its docs
  list". The docs pages (`docs/components/<Name>.md`) list states in prose, so
  this is checked in review against each docs page, not by a script.
- **Rationale**: Reading the published package's `dist` keeps the check on the
  public package shape (D-158-3). The `files` field ships `dist`, and the build
  emits `.d.ts` files per component folder. `npm run test` already needs
  `atlas-vue` built, because stories import it by name.
- **Alternatives considered**:
  - Listing `packages/libs/atlas-vue/src/components`. Rejected: it reads library source paths.
  - Parsing the root `index.ts` exports. Rejected: it gives component names, not families.
  - Pure name matching. Rejected: 8 families use different names.

## R6 Import check

- **Decision**: `scripts/check-imports.mjs` walks `--root` (default: `src/`
  and `.storybook/`, plus `vitest.config.ts`). It reads every
  `.ts`/`.mts`/`.mjs`/`.js` file and collects module specifiers with
  `ts.preProcessFile`, which covers static, dynamic and re-export forms. It
  fails on any of these:
  - a relative or absolute specifier that resolves into `packages/libs/atlas-vue/`;
  - `atlas-vue/<subpath>` where `./<subpath>` is not a key in the resolved
    `atlas-vue` `package.json` `exports`;
  - an `@atlas-vue/*` internal alias.

  It prints one line per violation with file, line and specifier. `scripts/`
  is excluded from the default root, so fixtures are only scanned when a
  self-test passes them.

- **Rationale**: This is exactly R-158-2 and R-158-8. `typescript` is already
  in the tree for `vue-tsc`, and it is added as a pinned devDependency. A
  lexer-based parse avoids regex false positives in comments and strings.
- **Alternatives considered**: ESLint `no-restricted-imports`. Rejected: lint
  is not part of `npm run test`, and it cannot read the `exports` map. Regex.
  Rejected: fragile. Vite resolve hooks. Rejected: they only see files that the
  build reaches.

## R7 Screenshot script config validation

- **Decision**: Move the row and viewport schemas into
  `scripts/screenshot-config.mjs`, using zod 4. The schemas cover:
  - `label` required;
  - `interaction` ∈ default|hover|focus|active;
  - `viewports` must be keys of `atlas-viewports.json`;
  - `padding` must be ≥ 0;
  - `.strict()`, so unknown keys fail.

  `screenshots.mjs` parses the arguments, the config and the viewports file
  before `chromium.launch`. On error it prints
  `screenshots: invalid config <path>: <zod issue path>: <message>` and exits
  with code 1.

  The self-test runs the script with `--config scripts/fixtures/screenshots/bad-config.json`
  and `--browser /nonexistent/chromium`. If the script reached the browser, it
  would print a launch error instead. Asserting the config message therefore
  proves the script failed before the browser started.

- **Rationale**: R-158-9 and R-158-10. zod is already in the Stack and
  devDependencies. The current hand-written check misses unknown keys and bad
  viewport names, and fails with an uncaught stack trace.
- **Alternatives considered**: JSON Schema with ajv. Rejected: it adds a
  dependency. Keeping the hand-written check. Rejected for the reasons above.

## R8 Pinned versions

- **Decision**: Set `storybook` and every `@storybook/*` and
  `eslint-plugin-storybook` package to the same exact version (currently 10.6.9
  for most). Today `storybook` is `^10.2.7`. Add `typescript` as a
  devDependency. Update the root `package-lock.json`. The lockfile installs
  Playwright Chromium to match `playwright` 1.65, and CI caches it by that
  version.
- **Rationale**: R-158-1 and G-7. Storybook requires its core and addons to
  share a version.
- **Alternatives considered**: Leaving caret ranges with the lockfile only.
  Rejected: mixed minor versions of core and addons are not supported.

## R9 Typecheck project

- **Decision**: Add `apps/storybook-vue/tsconfig.json`. It extends
  `@tsconfig/strictest`, as the library does, with `moduleResolution: "bundler"`,
  `types: ["vite/client", "@vitest/browser/providers/playwright"]` and
  `resolveJsonModule`. It includes `src`, `.storybook` and `vitest.config.ts`.
  It excludes `scripts/fixtures`, because those are meant to be bad input.
  `npm run typecheck` stays `vue-tsc --noEmit`.
- **Rationale**: AC-158-3. Right now there is no `tsconfig.json`, so vue-tsc
  has no project to check.
- **Alternatives considered**: Running `tsc` on the scripts too. Deferred: the
  scripts are `.mjs` and are covered by the self-tests.

## R10 Shared browser, locale, flags and policy (confirmations)

- One browser: the `storybook` project has a single Chromium instance, so every
  story file runs in it. Keep `vitest.setup.ts` `resetTopLayer()` so open
  layers do not leak between stories.
- Pseudo locale: `resolveStoryMessage` wraps every message the library
  resolves, so all library text is accented. Any text that does not go through
  the locale stays unaccented and stands out. This meets R-158-4 without a key
  list.
- `preview.ts` already installs `createAtlas` with the story locale,
  `storyFlags` (`memoryFlags`) and `storyPolicy.plugin`, provides `AtlasIconKey`
  backed by `@lucide/vue`, and imports `atlas-vue/style.css`. That meets
  R-158-3.
- Viewports: `atlas-viewports.json` is the single source. `preview.ts` and
  `screenshots.mjs` both import it. The sizes match R-158-5.

## R11 CI placement

- **Decision**: Use the existing `ci.yml` Node job, which already caches and
  installs Playwright Chromium before `npm test`. Root `npm test` runs
  `nx run-many --target=test`, which includes `@atlas/storybook-vue`. `build`
  and `typecheck` run through the root `nx run-many` targets. No workflow
  change is expected. If nx does not build `atlas-vue` before Storybook,
  tasks.md adds a `dependsOn: ["^build"]` target default.
- **Rationale**: G-1 (hosted runners only) without adding a new workflow.
