# Quickstart: validating Button and Link

## Where this runs

Every command below runs on **GitHub-hosted Actions runners** (constitution
G-1). If hosted Actions is unavailable, queue or escalate. Do not fall back to
local compute, the retired `atlas-sandbox` VM, or the shared GKE cluster.

## Prerequisites

- `jsdom` 27.x and `axe-core` are exact-pinned devDependencies of `atlas-vue`,
  and the lockfile is committed ([research.md](./research.md) R-5).
- The test files exist under `src/tests/components/Button/` and
  `src/tests/components/Link/` (research R-4). They opt into
  `// @vitest-environment jsdom`.

## Commands (run on hosted CI, from the repository root)

```sh
npm ci
npm run lint
npm run format:check
npm run test:lint-rules
npm run typecheck -w atlas-vue
npm run build -w atlas-vue
npm test -w atlas-vue
npm test -w atlas-vue -- src/tests/builder/bundleSize.test.ts src/tests/flags/bundleSize.test.ts
npm run lint:package -w atlas-vue
npm test -w @atlas/storybook-vue
```

Record each result and the tested head SHA in the PR body. If a size test
exceeds its cap, bring the exact bytes to the owner. Never raise a cap.

## Validation scenarios

| ID  | Scenario                                                                                                                                                                  | Expected                                                                                                                                                                                                                | Covers           |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| V-1 | Mount `AtlasButton` for each `intent` × `size`                                                                                                                            | Class and `data-intent` / `data-size` match ([B-1](./contracts/AtlasButton.md))                                                                                                                                         | AC-141-1         |
| V-2 | Fake timers: set `loading` at t=0 and click; read at t=149 and t=150; clear `loading` at t=200; read at t=549 and t=550. Separately, set and clear `loading` before t=150 | Click listener not called. `data-loading` absent at 149, present at 150, still present at 549, absent at 550 (shown time + `minDuration`). In the short run it never appears ([B-3 to B-6](./contracts/AtlasButton.md)) | AC-141-2         |
| V-3 | Button inside `AtlasBusyScope busy`, then with `ignoreBusy`                                                                                                               | Blocked, then clickable ([B-11](./contracts/AtlasButton.md))                                                                                                                                                            | AC-141-3         |
| V-4 | `AtlasLink disabled href="/x"`, click                                                                                                                                     | No `href`, `aria-disabled="true"`, `tabindex="-1"`, no `select`, `defaultPrevented` ([L-4, L-5](./contracts/AtlasLink.md))                                                                                              | AC-141-4         |
| V-5 | Run axe-core on the button (default, loading, disabled) and the link (default, active, disabled)                                                                          | No violations                                                                                                                                                                                                           | AC-141-5         |
| V-6 | Button `asChild` around `<a>` with `loading`                                                                                                                              | No `type`, no spinner element, `data-loading` after delay ([B-2, B-9](./contracts/AtlasButton.md))                                                                                                                      | R-141-1, R-141-3 |
| V-7 | Inspect the built stylesheet from `npm run build -w atlas-vue`                                                                                                            | Contains the `.atlas-button` and `.atlas-link` rules inside `@layer components`                                                                                                                                         | Research R-3     |
| V-8 | Import from the package root                                                                                                                                              | `AtlasButton`, `AtlasLink`, `ButtonVariants` and the props types resolve; typecheck passes                                                                                                                              | Spec "Delivers"  |
