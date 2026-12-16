# Research: atlas-vue navigation lists and dropdown

**Feature**: `152-atlas-vue-navigation` | **Spec**: [spec.md](./spec.md) (read-only)
| **Plan**: [plan.md](./plan.md)

All paths below are relative to `packages/libs/atlas-vue/` unless they start
at the repository root (`docs/`, `apps/`, `eslint.config.js`, `.github/`).

## Current state vs. the spec

The spec reads as greenfield, but both families already exist. This table is
the starting point for every decision below.

| Spec item                                           | What exists today                                                                                                                                                                                                              | Gap                                                                                                                 |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| `NavigationItem` (R-152-1)                          | `src/types/navigation.ts`: `{ name: string; href: string; active?; disabled? }`, exported from `@atlas-vue/types`                                                                                                              | Field is `name`, not `label`. `href` is required. No `key`, `badge`, `description` or `icon`. See R-1 and R-2       |
| `NavigationGroup` (R-152-1)                         | Missing                                                                                                                                                                                                                        | New type (R-1)                                                                                                      |
| `AtlasNavigation` (R-152-2)                         | Missing                                                                                                                                                                                                                        | New part, `Navigation/Navigation.vue` (R-4)                                                                         |
| `AtlasNavigationItems` (R-152-3, R-152-4)           | `Navigation/NavigationItems.vue`: `ul` default, `horizontal` default, `items` default `[]`, wraps in `li` for `ul`/`ol`, default slot replaces items, no landmark or role                                                      | Keys on `item.name`, renders `item.name`, ignores `icon` and `badge` (R-3, R-5)                                     |
| `AtlasNavigationItem` (R-152-5)                     | `Navigation/NavigationItem.vue` wraps `AtlasLink`: anchor default, `aria-current="page"` on `active`, slots `icon`/default/`trailing`, emits `select`                                                                          | No `icon` or `badge` rendering (R-5). Disabled `select` blocking is already in place (see below)                    |
| `AtlasDropdown` (R-152-6, R-152-7)                  | `Dropdowns/Dropdown.vue` composes `AtlasDisclosureRoot`/`Trigger`/`Content` and `AtlasNavigationItems`. `v-model:open`, `defaultOpen`, `disabled`, `text`, `items`, a `trigger` slot, and a default slot that receives `close` | Folder is `Dropdowns/` (R-6). It closes only on links in the generated list, not on links in the default slot (R-7) |
| Escape with focus return, outside press (R-152-7)   | `DisclosureRoot` uses `useControllable` and `useDismiss`. `useDismiss` handles Escape (restoring focus to the trigger) and outside `pointerdown`                                                                               | None. Covered by tests only                                                                                         |
| `aria-expanded`/`aria-controls` (R-152-6)           | `DisclosureTrigger.vue` sets both                                                                                                                                                                                              | None. Covered by tests only                                                                                         |
| AC-152-2: disabled emits no `select`, has no `href` | `Link.vue` drops `href` when disabled. `useDisabledControl` adds an `onClickCapture` that calls `preventDefault()` and `stopImmediatePropagation()` on a hard-disabled non-native control, so `select` never fires             | None. Covered by tests only                                                                                         |
| `navigation.css`, `dropdown.css` (Design)           | Rules live in `src/styles/atlas-vue.css` (`.atlas-dropdown*` at about lines 767–830, `.atlas-navigation-items` at about 2186)                                                                                                  | Move into the family folders (R-8)                                                                                  |
| `AtlasIcon` "exported by the Icon family" (Assumes) | Exported from `src/components/Icons/` (plural)                                                                                                                                                                                 | Met in substance. The folder name is not this spec's concern (R-6)                                                  |
| `LinkProps` "exported by the Link family" (Assumes) | `Link/index.ts` exports only `AtlasLink`. Feature 141's plan adds the `LinkProps` re-export                                                                                                                                    | Depends on 141 landing first. Import it from `@atlas-vue/types` meanwhile (R-2)                                     |
| Family `tests/` folders (Design)                    | Vitest collects only `src/tests/**/*.test.ts`                                                                                                                                                                                  | Same deviation as feature 141 (R-9)                                                                                 |
| jsdom 27 (Stack)                                    | Not installed. The package default is `environment: "node"`, and existing tests use SSR `renderToString`                                                                                                                       | Reuse feature 141's devDependency decision (R-9)                                                                    |

## R-1 `NavigationItem` and `NavigationGroup` shape, and the `name` → `label` migration

- **Decision**: Replace the existing interface with exactly the R-152-1
  shape. Add `NavigationGroup = { label?: string; items: NavigationItem[] }`.
  Then migrate every in-repo use of `item.name` and `{ name: … }` item literals
  to `label`, as a mechanical rename with no behaviour change. The migration
  covers:
  - `src/types/header.ts` (`HeaderProductItem`, `HeaderActionItem`),
    `src/types/sidebar.ts` (`SidebarItem`) and `src/types/navbar.ts`, which
    all extend or reference `NavigationItem`;
  - `src/components/Headers/HeaderItem.vue`, `HeaderItems.vue` and
    `HeaderLogin.vue`, and `src/components/Sidebar/SidebarContentGroup.vue`
    (keys and rendered text);
  - `apps/storybook-vue/src/stories/*` item literals (`Navbar`,
    `NavigationItems`, `NavigationItem`, `Dropdown`, `Disclosure`, `Header`);
  - `apps/admin-portal/src/tenants/TenantDashboard.vue`
    (`item.name === "Dashboard"`);
  - `docs/components/{Navigation,Dropdown,Navbar,Sidebar,Headers,Link}.md`
    examples.
- **Rationale**: R-152-1 fixes the shape, and spec 153 (app navigation)
  depends on it. 153's research explicitly rejects doing the rename inside 153
  because the type belongs to this concern. Consumers have to compile after
  the change, so the rename is part of delivering the contract. The rename
  only renames. Restructuring Header, Navbar or Sidebar belongs to 153.
- **`href` becomes optional**: `AtlasLink` already accepts `href?: string`.
  An item without `href` renders an `a` with no `href`, which is the same
  markup as a disabled item. This is documented in the contract.
- **Alternatives considered**:
  - Keep `name` as a deprecated alias. Rejected: R-152-1 states the exact
    type, and an alias adds a second spelling that every consumer would
    have to handle.
  - Leave the consumers broken for 153 to fix. Rejected: typecheck and build
    would fail on this feature's PR.

## R-2 Where the navigation types are declared

- **Decision**:
  - Keep the declarations of `NavigationItem`, `NavigationGroup` and the props
    types in `src/types/navigation.ts` (layer 0).
  - Create `src/components/Navigation/types.ts` as the family's type surface:
    it contains `export type { NavigationItem, NavigationGroup, … } from
"@atlas-vue/types"`. `Navigation/index.ts` re-exports `./types`.
  - The root entry exposes the types through both `export * from
"./components"` and `export * from "./types"`. Both resolve to the same
    declaration, so TypeScript reports no ambiguity. Feature 141 uses the same
    pattern for `LinkProps`.
- **Rationale**: `src/types/header.ts`, `navbar.ts`, `sidebar.ts` and
  `dropdown.ts` import `NavigationItem`. Declaring it inside a component
  family would make layer-0 `src/types` import from
  `@atlas-vue/components/Navigation`. That inverts the layering, and the
  lint's deep-path rule forbids `@atlas-vue/components/Navigation/types`
  anyway. The spec's file (`types.ts`) and its family-export goal are both
  met.
- **Alternatives considered**: Move the declarations into
  `Navigation/types.ts` and point `src/types/*` at the family entry.
  Rejected because of the layer inversion and the type-only import cycle
  (`types` → `components/Navigation` → `types`).
- **Follow-up for the spec owner**: The Design tree says `types.ts` holds
  the types. Here it re-exports them. Recorded in plan.md.

## R-3 List keys

- **Decision**: `:key="item.key ?? item.label"`. Document that `label` must
  be unique within one list unless `key` is given.
- **Rationale**: This keeps today's rule (`name` unique), with `key` as the
  explicit escape hatch that R-152-1 provides. Index-based keys would
  mis-patch DOM state when lists reorder.
- **Alternatives considered**: `key ?? index` (unstable on reorder) and a
  composite `index:label` (also unstable on reorder).

## R-4 `AtlasNavigation`

- **Decision**: Add the new SFC `Navigation/Navigation.vue`:
  - It renders `<nav class="atlas-navigation" :aria-label="label">` wrapping
    `<AtlasNavigationItems :items :orientation>`, and forwards the default
    slot.
  - `label: string` is required in `NavigationProps`: no `?` and no default.
  - `NavigationProps = { label: string; items?: NavigationItem[];
orientation?: "horizontal" | "vertical" }`.
  - It does not take `as`/`asChild`: the element is always `nav`, per D-152-2.
- **Type-check proof for "omitting `label` MUST fail type checking"**: add a
  fixture SFC under `src/tests/components/Navigation/fixtures/` that renders
  `<AtlasNavigation :items="[]" />` preceded by
  `<!-- @vue-expect-error label is required -->`. `vue-tsc --noEmit -p
tsconfig.test.json`, which `npm run typecheck` runs, then fails if the
  error ever disappears.
- **Alternatives considered**: `expectTypeOf` against `h()`. Rejected because
  `h()`'s overloads do not reliably enforce required props.

## R-5 Icon and badge rendering

- **Decision**: `AtlasNavigationItem` gains two optional props on top of the
  link props: `icon?: string` and `badge?: string | number`.
  - The `icon` slot falls back to `<AtlasIcon :name="icon" />` when `icon` is
    set (AtlasIcon is already `aria-hidden`).
  - The default slot is the label.
  - The `trailing` slot falls back to
    `<span class="atlas-navigation-badge">{{ badge }}</span>` when `badge` is
    set and not `""`. `0` is rendered.
  - `AtlasNavigationItems` passes `item.icon` and `item.badge` through.
  - `description` is data only. It is not rendered by this family.
- **Rationale**: R-152-5 places icon and badge rendering on
  `AtlasNavigationItem`. Putting the fallback there lets other surfaces
  (Header, Sidebar, under 153) reuse it without copying it. The lint allows
  `@atlas-vue/components/Icons` from any family.
- **Alternatives considered**: Render icon and badge only inside
  `AtlasNavigationItems`. Rejected because direct users of
  `AtlasNavigationItem` would have to rebuild them.

## R-6 Dropdown folder rename and lint boundaries

- **Decision**: Rename `src/components/Dropdowns/` to
  `src/components/Dropdown/`. Update everything that names the folder:
  - `src/components/index.ts` (`export * from "./Dropdown"`);
  - `eslint.config.js` at the repo root, in two places:
    - the `atlasFamilies` entry `"Dropdowns"`;
    - the "Layer-2 composites (D9)" override for
      `components/Dropdowns/**`. This override is what lets Dropdown import
      `@atlas-vue/components/Disclosure` and
      `@atlas-vue/components/Navigation`. Without it the base rule rejects
      both imports.
- **Rationale**: The spec's Design tree and "Delivers" name `Dropdown/`.
  Feature 141 did the same kind of rename (`Buttons/` → `Button/`).
- **Not done here**: `Icons/` → `Icon/`. The spec only _assumes_ the Icon
  family exists. Renaming it is another family's concern (G-8).

## R-7 Dropdown closes on any link activation

- **Decision**: Move the `closeOnLink` click listener from the generated
  `AtlasNavigationItems` to `AtlasDisclosureContent`. Activation of any
  `a[href]` inside the content then closes the dropdown, whether it comes
  from the generated list or from the default slot. Keep the
  `!event.defaultPrevented` guard: disabled items are blocked in capture
  (`preventDefault()` + `stopImmediatePropagation()`), so they do not close
  the dropdown.
- **Rationale**: R-152-7 says "activation of _any_ link". Keyboard Enter on
  an anchor fires `click`, so one listener covers mouse and keyboard.
- **Escape and outside press**: Both are already provided by
  `useDismiss` through `DisclosureRoot`. Escape returns focus to the trigger
  when focus was in the trigger, the content or `body`. No code change.

## R-8 CSS files

- **Decision**:
  - Move the standalone `.atlas-navigation-items` rule into
    `Navigation/navigation.css` and the `.atlas-dropdown*` block into
    `Dropdown/dropdown.css`, each inside `@layer components`.
  - Add `.atlas-navigation` (block, no list styling) and
    `.atlas-navigation-badge`.
  - `src/styles/atlas-vue.css` `@import`s both files, matching feature 141's
    approach. Rules scoped under other families (for example
    `.atlas-navbar-navigation .atlas-navigation-items` and
    `.atlas-sidebar-items .atlas-navigation-item`) stay with their owners.
- **Rationale**: This follows the family rule. Moving rules within the same
  layer keeps the cascade unchanged.

## R-9 Tests: location, DOM environment, accessibility

- **Decision**:
  - Put tests in `src/tests/components/Navigation/` and
    `src/tests/components/Dropdown/`, not in family `tests/` folders. Vitest
    only collects `src/tests/**`, and the package guide puts tests there.
  - Use jsdom per file (`// @vitest-environment jsdom`) and axe-core for
    AC-152-4. Both are exact-pinned devDependencies, decided by feature 141
    (R-5 there). If 141 has not landed, add them with the same pins and
    commit the lockfile (G-7).
  - Mount with `createApp` + `h`, as existing tests do.
- **Rationale**: AC-152-3 needs real focus and document events. SSR
  rendering cannot show them.
- **Follow-up for the spec owner**: same Design-tree deviation as feature 141.

## R-10 Locale

- **Decision**: No new `AtlasMessages` keys. `AtlasNavigation.label` is a
  required prop (D-152-3), and the dropdown trigger text is the `text` prop
  or the `trigger` slot. Neither component has built-in visible text, so
  `vue/no-bare-strings-in-template` stays satisfied.

## R-11 Where checks run (G-1)

- **Decision**: Every check runs on GitHub-hosted Actions. The `quality` job
  in `.github/workflows/ci.yml` already runs `npm run lint`,
  `test:lint-rules`, `format:check`, `typecheck`, `build`, `lint:package -w
atlas-vue` and `npm test`, Storybook included, on `ubuntu-latest`. If hosted
  Actions is unavailable, queue the checks or escalate. Do not use agent
  compute, the retired `atlas-sandbox` VM, or the shared GKE cluster.
- **Conflict**: `packages/libs/atlas-vue/AGENTS.md` says "CI is currently
  disabled; these local checks are the gate". This contradicts both G-1 and
  the current `ci.yml`. The constitution wins. Raise this with the owner, as
  feature 141 did.
- **Size caps**: The builder and flags size tests must still pass. Caps are
  never raised. If a test exceeds a cap, bring the exact byte counts to the
  owner.

## Open items for the spec owner

`spec.md` is not edited. These go to the owner:

1. R-2: `Navigation/types.ts` re-exports the declarations rather than
   holding them.
2. R-6: the "Icon family" lives in `Icons/`.
3. R-9: tests live in `src/tests/components/…`.
4. R-11: the package guide's "CI disabled" line contradicts G-1.
5. R-1: the `name` → `label` migration touches Header, Navbar and Sidebar
   files mechanically. 153 owns any further change there.
