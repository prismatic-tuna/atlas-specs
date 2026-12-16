# Contract: command line (`@atlas/storybook-vue`)

All commands run from `apps/storybook-vue/`, or from the root with
`-w @atlas/storybook-vue`. They run on GitHub-hosted Actions for acceptance
(G-1).

## npm scripts (R-158-1)

| Script        | Command                                            | Exit 0 means                                                                                                                                       |
| ------------- | -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dev`         | `storybook dev -p 6006`                            | Server running on port 6006                                                                                                                        |
| `build`       | `storybook build`                                  | Static files in `storybook-static/` (AC-158-2)                                                                                                     |
| `test`        | `vitest run` (projects `storybook` + `self-tests`) | Every story renders, every play function passes, no axe violation, every check passes on the real tree and fails on its fixture (AC-158-1, -4, -5) |
| `typecheck`   | `vue-tsc --noEmit`                                 | Stories and `.storybook/` type-check (AC-158-3)                                                                                                    |
| `screenshots` | `node scripts/screenshots.mjs …`                   | Images written                                                                                                                                     |

## `scripts/screenshots.mjs` (R-158-9)

```
node scripts/screenshots.mjs --url <storybook-url> --story <story-id> --output <dir> --name <base>
  [--selector <css>] [--states default,hover,focus,active] [--config <rows.json>]
  [--args k:v;…] [--click <css>] [--wait-for <css>] [--browser <chromium-path>] [--separate]
```

- **Required**: `--url`, `--story` and `--output`. `--story` may be omitted
  when every row in `--config` sets `story`.
- **Order**: Parse the arguments, load `atlas-viewports.json` and validate its
  schema, load and validate `--config`, and only then launch Chromium.
- **Output**: One labelled PNG per run, with rows × viewports, at device scale
  factor 2. With `--separate`, one PNG per row and viewport. `.story-controls`
  is hidden during capture and left out of inferred crop bounds.
- **Errors** (exit 1, one line on stderr, no stack trace):

| Case                            | Message prefix                                                   |
| ------------------------------- | ---------------------------------------------------------------- |
| Unknown or valueless flag       | `screenshots: invalid argument <flag>`                           |
| Missing required flag           | `screenshots: required: --url, --story and --output`             |
| Config fails its schema         | `screenshots: invalid config <path>: <issue path>: <message>`    |
| Viewports file fails its schema | `screenshots: invalid viewports <path>: <issue path>: <message>` |
| Browser launch fails            | `screenshots: browser launch failed: <message>`                  |

## `scripts/check-imports.mjs` (R-158-2, R-158-8, AC-158-4)

```
node scripts/check-imports.mjs [--root <path>]...   # default roots: src, .storybook, vitest.config.ts
```

- Exit 0 and `check-imports: ok (<n> files)` when no file violates the rules.
- Exit 1 and one line per violation:
  `check-imports: <file>:<line> imports library source "<specifier>"`.
  A violation is any specifier that resolves into `packages/libs/atlas-vue/`, an
  `@atlas-vue/*` alias, or `atlas-vue/<sub>` where `./<sub>` is not a key in
  the `exports` of `atlas-vue`.

## `scripts/check-coverage.mjs` (R-158-6, AC-158-5)

```
node scripts/check-coverage.mjs [--families <dir>] [--stories <dir>] [--map <file>]
# defaults: <resolved atlas-vue>/dist/src/components, src/stories, story-families.json
```

- Exit 0 and `check-coverage: ok (<n> families)`.
- Exit 1 and one of these lines for each problem:
  - `check-coverage: family "<Family>" has no story file`
  - `check-coverage: map names missing story "<Name>.stories.ts" for "<Family>"`
  - `check-coverage: map names unknown family "<Family>"`
  - `check-coverage: no families found in <dir>`

## Self-tests (R-158-10)

| Self-test                     | Bad input                                                                                              | Asserts                                                                                           |
| ----------------------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| `check-imports.test.mjs`      | `--root scripts/fixtures/imports` (`LibrarySource.stories.ts` imports `packages/libs/atlas-vue/src/…`) | status ≠ 0. Output contains `imports library source`. The real-tree run exits 0                   |
| `check-coverage.test.mjs`     | `--families scripts/fixtures/coverage/families` (`Orphan/`)                                            | status ≠ 0. Output contains `family "Orphan" has no story file`. The real-tree run exits 0        |
| `screenshots-config.test.mjs` | `--config scripts/fixtures/screenshots/bad-config.json --browser /nonexistent/chromium`                | status ≠ 0. Output contains `invalid config`. Output does **not** contain `browser launch failed` |
| `a11y-violation.test.mjs`     | `vitest run --config scripts/fixtures/a11y/vitest.config.ts`                                           | status ≠ 0. Output contains `button-name`                                                         |
