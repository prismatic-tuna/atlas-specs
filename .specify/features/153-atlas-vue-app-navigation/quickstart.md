# Quickstart: validating atlas-vue app navigation

**Feature**: `153-atlas-vue-app-navigation` | **Plan**: [plan.md](plan.md)

This guide proves the feature works end to end. It is a validation guide,
not an implementation guide.

## Where it runs

All builds, tests and checks run **only on GitHub-hosted Actions** (G-1 and
the root `AGENTS.md`). Nothing below runs on a developer machine, on agent
compute, on the shared GKE cluster or on `atlas-sandbox`. The
`packages/libs/atlas-vue/AGENTS.md` line "CI is currently disabled; these
local checks are the gate" is superseded (research R10). If hosted Actions is
unavailable, queue the run or escalate to the owner. Do not fall back.

The `quality` job in `.github/workflows/ci.yml` already runs on every
`pull_request` and `push` to `main`: `npm ci`, `npm run lint`,
`npm run test:lint-rules`, `npm run format:check`, `npm run typecheck`,
`npm run build`, `npm run lint:package -w atlas-vue`, Playwright Chromium
install, and `npm test`.

## Prerequisites (gate: research R1)

Before implementation starts, on the task branch's pinned commit, every row
of the [R0 table](research.md#r0-current-state-of-the-code-evidence-for-the-gates)
must be **Met**:

- Family contract present: the `domain-imports` lint rule exists,
  `AtlasMessages` is augmentable, family `tests/` folders are picked up by
  Vitest, and an accessibility-check helper is available.
- The Navigation family exports `NavigationItem` (with `label`, `badge`,
  `description`, `icon`) and `NavigationGroup` from the root entry.

If any row fails: stop and report. Do not build stand-ins.

## Validation scenarios

The hosted run is green only if every scenario below passes in the PR's
`quality` job on the final head. Record the head SHA and the job link in the
PR body.

| #   | Scenario                                                                                            | Proves              | Suite (in `packages/libs/atlas-vue/`)                                                             | Expected                                                                                                                                                                                                            |
| --- | --------------------------------------------------------------------------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| V1  | Mount each frame at 360×800 and at 1280×800 in Chromium                                             | AC-153-1            | `src/components/*/tests/*.browser.test.ts`                                                        | 360: toggle visible, wide `nav` not in the accessibility tree. 1280: full layout, toggle hidden. Sidebar is a vertical `aside`. Header shows the product button.                                                    |
| V2  | At 360, open the menu, press Tab / Shift+Tab repeatedly, press Escape                               | AC-153-2            | browser tests                                                                                     | Focus never leaves the `dialog`. Escape closes it. Focus is on the toggle. The same holds for the close button.                                                                                                     |
| V3  | Open the menu and click an enabled link, then a disabled item                                       | AC-153-3            | component tests (jsdom)                                                                           | The link closes the menu and emits `update:menuOpen(false)`. The disabled item leaves it open.                                                                                                                      |
| V4  | Install a locale overriding `<family>.menuLabel` and `.closeLabel`. Then pass props as well.        | AC-153-4            | component tests                                                                                   | Labels follow the locale. Props win over the locale.                                                                                                                                                                |
| V5  | Accessibility checks at 360 and 1280, menu open and closed (Header: products open and closed)       | AC-153-5            | component + browser tests with the a11y helper                                                    | No violations, including no duplicate ids and no unlabelled `nav`.                                                                                                                                                  |
| V6  | Run the shared contract suite against `AtlasNavbar`, `AtlasHeader`, `AtlasSidebar`                  | AC-153-6, R-153-1…6 | `src/tests/contracts/appFrame.test.ts`                                                            | Same results for all three: `groups` wins over `items`, four slots, `v-model:menuOpen` controlled and uncontrolled, `defaultMenuOpen` read once, labels, `headingLevel`, badge after label, per-surface ids differ. |
| V7  | Header product menu: toggle on wide, `v-model:productsOpen`, products as groups in the narrow panel | R-153-8             | Header component tests                                                                            | `aria-expanded` matches the state. Product `icon` and `description` are rendered. On narrow screens the products appear inside the same `dialog`.                                                                   |
| V8  | Root entry exports                                                                                  | Delivers            | package lint + typecheck                                                                          | `AtlasNavbar`, `AtlasHeader`, `AtlasSidebar` and their props types are exported. The removed exports are gone. Typecheck fails on a brand prop.                                                                     |
| V9  | Bundle-size tests (builder, flags)                                                                  | Package caps        | `src/tests/builder/bundleSize.test.ts`, `src/tests/flags/bundleSize.test.ts` (part of `npm test`) | Within caps. If over, report the exact bytes to the owner and never raise a cap.                                                                                                                                    |
| V10 | Storybook stories for the three frames, updated to the new API                                      | Docs and consumers  | `npm test -w @atlas/storybook-vue` (in `npm test`)                                                | Stories render and pass their checks.                                                                                                                                                                               |

## Manual review checklist (no execution)

- `docs/components/Navbar.md`, `Header.md` (renamed from `Headers.md`) and
  `Sidebar.md` describe the shared contract, have the "no fixed ids in slots"
  warning (R-153-6), and list the breaking changes.
- `docs/i18n.md` lists the new keys and removes the retired ones.
- The PR body lists the breaking changes, the head SHA and the hosted job
  results, including any failure.
- Review, CodeRabbit, spend and merge gates are unchanged. This feature grants
  no merge authority.

Contracts referenced: [contracts/app-frame-api.md](contracts/app-frame-api.md),
[contracts/narrow-menu.md](contracts/narrow-menu.md). Data shapes:
[data-model.md](data-model.md).
