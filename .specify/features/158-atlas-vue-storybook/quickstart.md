# Quickstart: validating the atlas-vue Storybook

Acceptance runs on GitHub-hosted Actions only (G-1). The existing `ci.yml` Node
job runs these commands after `npm ci` and the Playwright Chromium install.
Never run acceptance on local compute, the retired `atlas-sandbox` VM or the
shared GKE cluster.

## Prerequisites

- Node 24, and `npm ci` from the committed root `package-lock.json`.
- `atlas-vue` built in the workspace (`dist/`), and its `exports` include
  `./css-target` ([research R2](./research.md#r2-css-target-entry-atlas-vuecss-target)).
- Playwright Chromium installed for the locked `playwright` version.

## Scenarios

| #   | Proves                     | Command (workspace `@atlas/storybook-vue`)            | Expected                                                                                                                                        |
| --- | -------------------------- | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | AC-158-1, R-158-7          | `npm run test -w @atlas/storybook-vue`                | Exit 0. The `storybook` project reports every story file as passed in one Chromium instance. The `self-tests` project reports 4 files as passed |
| 2   | AC-158-2                   | `npm run build -w @atlas/storybook-vue`               | Exit 0, with `apps/storybook-vue/storybook-static/index.html` present                                                                           |
| 3   | AC-158-3                   | `npm run typecheck -w @atlas/storybook-vue`           | Exit 0                                                                                                                                          |
| 4   | AC-158-4, R-158-2, R-158-8 | covered by scenario 1 (`check-imports.test.mjs`)      | The fixture run fails with `imports library source`. The real tree passes, and `main.ts` uses `atlas-vue/css-target`                            |
| 5   | AC-158-5, R-158-6          | covered by scenario 1 (`check-coverage.test.mjs`)     | The `Orphan` fixture fails. The real family list passes                                                                                         |
| 6   | R-158-9, R-158-10          | covered by scenario 1 (`screenshots-config.test.mjs`) | `invalid config` without `browser launch failed`                                                                                                |
| 7   | D-158-2, R-158-10          | covered by scenario 1 (`a11y-violation.test.mjs`)     | The fixture run fails with `button-name`                                                                                                        |

Messages and exit codes are defined in [contracts/cli.md](./contracts/cli.md).

## Manual checks (developer, not acceptance)

- `npm run dev -w @atlas/storybook-vue` opens Storybook at http://localhost:6006.
  - Switch **Direction** to `rtl`: the layout mirrors.
  - Switch **Messages** to `pseudo`: every library string shows as `[Áççéñtéd ···]`. Plain text means a string bypasses the locale.
  - The viewport menu lists Mobile (360px), Tablet (768px) and Desktop (1280px).
- With dev running:
  `npm run screenshots -w @atlas/storybook-vue -- --url http://localhost:6006 --story components-button--default --config scripts/button-captures.json --output <dir> --name button-states`
  writes one labelled 2× PNG, with story controls hidden.

## Review checklist (not scripted)

- Each `src/stories/<Name>.stories.ts` has a story for every state listed in
  `docs/components/<Name>.md` (R-158-6, research R5).
