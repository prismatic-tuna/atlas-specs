# Quickstart: validating the static families (SPEC-117)

Use this guide to check that the feature works end to end. It's not an implementation guide. For behaviour details, see [contracts/components.md](./contracts/components.md) and [data-model.md](./data-model.md).

## Where this runs

**Only on GitHub-hosted Actions runners** (constitution G-1). Don't run these commands on local compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate. Record the tested head SHA and every result (including failures and missing prerequisites) in the PR body.

## Prerequisites

- `warnOnce` is exported from `@atlas-vue/utils` (research R-4). If it isn't, stop and escalate.
- `jsdom` 27.x and `axe-core` are pinned devDependencies of `atlas-vue`, and `package-lock.json` is committed (R-8).
- Playwright Chromium is available on the runner for the Storybook step.

## Check commands (repository root)

```sh
npm ci
npm run lint                    # includes domain-imports and exported-jsdoc rules
npm run format:check
npm run test:lint-rules
npm run typecheck -w atlas-vue
npm run build -w atlas-vue
npm test -w atlas-vue
npm test -w atlas-vue -- src/tests/builder/bundleSize.test.ts src/tests/flags/bundleSize.test.ts
npm run lint:package -w atlas-vue
npm test -w @atlas/storybook-vue
```

Each one should exit with 0. Report the bundle-size bytes exactly. If a cap is exceeded, take the numbers to the owner; never raise a cap.

## Acceptance scenarios

| AC       | Test location                                  | What passing looks like                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| -------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AC-117-1 | `src/tests/components/Icon/`                   | **With a resolver**, the resolved component renders with `atlas-icon`, `data-name`, `data-size` and `aria-hidden="true"`, and gets no `name`/`size` props. **Without a resolver**, `Menu`, `X`, `ChevronDown` and `image-off` each render their own SVG and nothing warns. **An unknown name**, such as `Settings`, renders the `image-off` SVG. `console.warn` is called once, with exactly `[AtlasIcon] no icon is registered for "Settings".`, even after two renders. When the resolver returns `undefined`, the result matches the no-resolver case. With dev mode off, nothing warns. |
| AC-117-2 | `src/tests/components/{Skeleton,Avatar,Card}/` | `as="span"` renders a `<span>` and `asChild` merges onto the child element, for Skeleton, Avatar and all four Card parts. Icon is exempt.                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| AC-117-3 | same folders, jsdom + axe-core                 | Running axe gives zero violations for: Icon (built-in, resolved, unknown); Skeleton; Avatar (`alt=""`, `alt="Ana Silva"`, slot content); Card (all parts, `as="footer"`); and an icon-only `ToastClose` that names itself.                                                                                                                                                                                                                                                                                                                                                                  |
| AC-117-4 | `src/tests/styles/`                            | In `Skeleton/skeleton.css`, `.atlas-skeleton` is inside `@layer components`, has a pulse `animation`, and sets `animation: none` under `@media (prefers-reduced-motion: reduce)`.                                                                                                                                                                                                                                                                                                                                                                                                           |
| R-117-7  | `src/tests/styles/`                            | The existing `branding`, `logicalProperties` and `themeOrder` tests also scan the four family CSS files. Every colour in them is a `var(--atlas-…)` token, and spacing and radius use theme variables with fallbacks.                                                                                                                                                                                                                                                                                                                                                                       |

## Smoke test of the build output

After `npm run build -w atlas-vue`:

- `dist/atlas-vue.css` contains the `.atlas-icon`, `.atlas-skeleton`, `.atlas-avatar` and `.atlas-card` rules.
- `dist/src/index.d.ts` exports `AtlasIcon`, `AtlasIconKey`, `AtlasIconResolver`, `AtlasSkeleton`, `AtlasAvatar`, `AvatarVariants`, `AtlasCardRoot`, `AtlasCardHeader`, `AtlasCardContent` and `AtlasCardFooter`.
- No file under `src/` imports `@atlas-vue/components/Icons`, `src/types/icon` or `src/types/avatar`.
