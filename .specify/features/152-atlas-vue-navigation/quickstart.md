# Quickstart: validating atlas-vue navigation lists and dropdown

**Where these run**: Only on GitHub-hosted Actions runners (G-1), through the
`quality` job in `.github/workflows/ci.yml` on the feature PR. Do not run them
on agent compute, the retired `atlas-sandbox` VM, or the shared GKE cluster.
If hosted Actions is unavailable, queue the checks or escalate
([research R-11](./research.md#r-11-where-checks-run-g-1)).

## Prerequisites

- Feature 141's jsdom and axe-core devDependencies are present, or are added
  with the same exact pins and a committed lockfile
  ([research R-9](./research.md#r-9-tests-location-dom-environment-accessibility)).
- The PR contains the `eslint.config.js` update for the `Dropdowns/` →
  `Dropdown/` rename ([R-6](./research.md#r-6-dropdown-folder-rename-and-lint-boundaries)).

## Checks and expected outcomes

The commands are the ones from `packages/libs/atlas-vue/AGENTS.md`, executed
by the hosted job.

| Step | Command (hosted runner, repo root)                                                                 | Expected                                                                                                                                                        |
| ---- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | `npm ci`                                                                                           | Lockfile is consistent                                                                                                                                          |
| 2    | `npm run lint`                                                                                     | Clean. `domain-imports` accepts `Dropdown/` → `Disclosure`/`Navigation`. No bare strings                                                                        |
| 3    | `npm run test:lint-rules`                                                                          | Passes                                                                                                                                                          |
| 4    | `npm run format:check`                                                                             | Passes                                                                                                                                                          |
| 5    | `npm run typecheck -w atlas-vue`                                                                   | Passes. The `@vue-expect-error` fixture proves that a missing `label` is a type error. No stale `name` field remains in Header, Navbar or Sidebar types         |
| 6    | `npm run build -w atlas-vue`                                                                       | Passes. `dist/src/index.d.ts` exports `AtlasNavigation`, `AtlasNavigationItems`, `AtlasNavigationItem`, `AtlasDropdown`, `NavigationItem` and `NavigationGroup` |
| 7    | `npm test -w atlas-vue`                                                                            | `src/tests/components/Navigation/*` and `src/tests/components/Dropdown/*` pass (scenarios below)                                                                |
| 8    | `npm test -w atlas-vue -- src/tests/builder/bundleSize.test.ts src/tests/flags/bundleSize.test.ts` | Within the fixed caps. Never raise a cap. Report the exact bytes to the owner if a test fails                                                                   |
| 9    | `npm run lint:package -w atlas-vue`                                                                | publint and attw pass                                                                                                                                           |
| 10   | `npm test -w @atlas/storybook-vue`                                                                 | Stories pass with the migrated `label` item literals                                                                                                            |

## Scenarios (step 7)

The full assertions are in [contracts/Navigation.md](./contracts/Navigation.md)
and [contracts/Dropdown.md](./contracts/Dropdown.md).

1. **Landmark (AC-152-1)**: Mount `<AtlasNavigation label="Main"
:items="[{label:'Home',href:'/',active:true},{label:'Docs',href:'/docs'}]" />`.
   - Expect `nav[aria-label="Main"] > ul > li > a`, twice.
   - Expect the first `a` to have `aria-current="page"`.
2. **Bare list (AC-152-1)**: Mount `<AtlasNavigationItems :items>`. Expect no
   `nav` element and no `role` attribute.
3. **Disabled (AC-152-2)**: Mount an item with `{ disabled: true, href: '/x' }`.
   Expect no `href`, and expect `click()` to emit no `select`.
4. **Dropdown (AC-152-3)**:
   - Click the trigger. Expect `aria-expanded="true"`.
   - Press Escape. Expect it closed and focus on the trigger.
   - Reopen, then `pointerdown` on `body`. Expect it closed.
   - Reopen, then click a link. Expect it closed.
   - Repeat the link click with a slot-provided link.
5. **Accessibility (AC-152-4)**: Run axe on `AtlasNavigation` in each
   orientation and on an open `AtlasDropdown`. Expect zero violations.

## Done when

All ten steps are green on the final PR head, and the PR body records the head
SHA and every result. The PR also updates `docs/components/Navigation.md` and
`docs/components/Dropdown.md`. Merging still needs explicit owner
authorisation and every review gate, including the CodeRabbit review of the
head. This guide grants neither.
