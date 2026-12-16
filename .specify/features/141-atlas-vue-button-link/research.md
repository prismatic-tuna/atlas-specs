# Research: atlas-vue actions: Button and Link

**Feature**: `141-atlas-vue-button-link` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

Technical context comes from the spec's **Stack** field and **Design** section.
I read the package (`packages/libs/atlas-vue/`) read-only so the plan describes
the real starting point. No git, build, test or network commands were run.

## Starting point (as found on disk)

| Spec expects                                     | Found                                                                            | Gap                                                    |
| ------------------------------------------------ | -------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `src/components/Button/`                         | `src/components/Buttons/` (`Button.vue`, `index.ts`)                             | Folder rename; add `button.css`, `variants.ts`         |
| `src/components/Link/`                           | `src/components/Link/` (`Link.vue`, `index.ts`)                                  | Add `link.css`                                         |
| `variants.ts` in family                          | `ButtonVariants` (cva) in `src/types/button.ts`                                  | Move into family                                       |
| `<family>.css` in `@layer components`            | `.atlas-button*` and `.atlas-link` rules inside `src/styles/atlas-vue.css`       | Move into family files                                 |
| `index.ts` exports parts, props types, variants  | Exports the component only; props types come from `@atlas-vue/types`             | Re-export props types (and variants) from family index |
| Family `tests/`                                  | No Button or Link tests; Vitest `include` is `src/tests/**/*.test.ts`            | See R-4                                                |
| `useDisabledControl` exported by the Busy family | Exported from `@atlas-vue/composables`; Busy index exports only `AtlasBusyScope` | See R-1                                                |
| jsdom 27                                         | Not a devDependency of `atlas-vue`; Vitest `environment: "node"`                 | See R-5                                                |

Both components already wire `useDisabledControl` and `useDelayedFlag` and
satisfy most of R-141-1 to R-141-7. This feature conforms them to the spec,
moves them to the family layout, and adds the missing tests.

## R-1 Where `useDisabledControl` is imported from

- **Decision**: Import `useDisabledControl` and `useDelayedFlag` from
  `@atlas-vue/composables`, as the components do today.
- **Rationale**: R-141-7 requires reading state _through_ `useDisabledControl`.
  It does not say where the function is exported from. Making the Busy family
  re-export it is a Busy-family change. Under G-8 (one spec, one concern),
  that belongs outside this feature.
- **Alternatives considered**: Add a re-export to `src/components/Busy/index.ts`.
  I rejected it because it is out of this spec's concern and a family part
  would then import another family (`domain-imports`).
- **Follow-up**: Report to the spec owner that the "Assumes" row does not match
  the current export location. I did not edit `spec.md`.

## R-2 Where `ButtonVariants` and the props types live

- **Decision**: Move the `cva(...)` definition to
  `src/components/Button/variants.ts`. In `src/types/button.ts`, replace
  `ButtonVariantProps` with plain literal unions `ButtonIntent`
  (`primary | secondary | outline | ghost`) and `ButtonSize`
  (`sm | md | lg | xl`). Type `variants.ts` against those unions with
  `satisfies`. Keep `BaseButtonProps` and `LinkProps` in `@atlas-vue/types`.
  `Button/index.ts` re-exports `BaseButtonProps`, `ButtonIntent`, `ButtonSize`
  and `ButtonVariants`. `Link/index.ts` re-exports `LinkProps`.
- **Rationale**: Keeping `cva` in `types` would mean `types` importing from
  `components`, which `domain-imports` forbids. With literal unions, `types`
  has no runtime code. The root entry still exposes `ButtonVariants` under the
  same name, now from `export * from "./components"`. `src/types/index.ts`
  stops exporting it, so the barrel has no duplicate.
- **Alternatives considered**:
  - Leave `cva` in `types`. Rejected because it contradicts the Design tree.
  - Define the props types inside the family. Rejected because
    `types/navigation.ts` already imports `LinkProps` from `types`, and moving
    it would invert that dependency.

## R-3 Family CSS

- **Decision**: Move the `.atlas-button`, `.atlas-button--*`,
  `.atlas-button-spinner*` and `.atlas-link` rules out of
  `src/styles/atlas-vue.css` into `Button/button.css` and `Link/link.css`.
  Wrap each file in `@layer components { … }`. `atlas-vue.css` pulls them in
  with `@import` after its `@layer` order statement, so the cascade order and
  the built stylesheet stay the same.
- **Rationale**: This matches the family rule and the Design tree. Keeping the
  layer name and order means consumers see no change in specificity.
- **Alternatives considered**: Import CSS from `Button.vue` or `index.ts`. I
  rejected it because it changes how consumers load styles and can split the
  stylesheet across chunks.
- **Note**: Button and Link are the first families with their own CSS file.
  The hosted CI build output must show that the stylesheet still contains both
  blocks (see [quickstart.md](./quickstart.md), V-7).

## R-4 Where tests live

- **Decision**: Put the tests in `src/tests/components/Button/` and
  `src/tests/components/Link/`. Do not create family `tests/` folders.
- **Rationale**: `vitest.config.ts` only collects `src/tests/**/*.test.ts`, and
  the package guide requires tests in `src/tests`. Family `tests/` folders
  would never run, so AC-141-1 to AC-141-5 could not pass.
- **Alternatives considered**: Widen the Vitest `include`. I rejected it
  because it breaks the package convention for one feature.
- **Follow-up**: This departs from the spec's Design tree. Record it for the
  spec owner; `spec.md` is unchanged.

## R-5 DOM environment and accessibility checks

- **Decision**:
  - Add `jsdom` `27.x` as an exact-pinned devDependency of `atlas-vue`, from
    the Stack field. Opt in per file with `// @vitest-environment jsdom`.
  - Mount with Vue's own `createApp` + `h`, as the existing tests do, so
    `@vue/test-utils` is not needed.
  - For AC-141-5, add `axe-core` as an exact-pinned devDependency and run it
    against the mounted element for the default, loading, disabled and active
    states.
  - Commit the lockfile change, as G-7 requires.
- **Rationale**: Click blocking, fake-timer behavior and focusability need a
  DOM, while the package default stays `node`. AC-141-5 says "accessibility
  checks" but names no tool. axe-core is the common engine and runs in jsdom.
- **Alternatives considered**:
  - Write ARIA assertions by hand only. Rejected because they are less thorough
    than a rules engine. They are still added for the specific attributes in
    R-141-2 and R-141-6.
  - Use `vitest-axe` or `jest-axe` wrappers. Rejected because they add an extra
    dependency with no benefit.
- **Approval**: These are devDependencies only. The runtime dependency rule
  (Vue, cva, clsx, ts-pattern) is unaffected. Adding packages still needs the
  normal review gate.

## R-6 Behavior gaps against the requirements

| Req           | Current                                                                                     | Change                                                                                                   |
| ------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| R-141-1       | `showDelay` and `minDuration` have no prop defaults; `useDelayedFlag` falls back to 150/400 | Declare `showDelay: 150` and `minDuration: 400` in `withDefaults` so the public defaults are explicit    |
| AC-141-1      | Class per intent and size, but no `data-*` for intent or size                               | Add `data-intent` and `data-size` on the root                                                            |
| R-141-6       | Disabled link: no `href`, `aria-disabled`, click blocked, but no `tabindex`                 | Set `tabindex="-1"` while disabled. Covers `as` and `asChild` targets that stay focusable without `href` |
| R-141-5       | Emits `select` on click; disabled clicks are stopped in capture by `useDisabledControl`     | Keep the behavior; prove it with tests                                                                   |
| R-141-2/3/4/7 | Already met                                                                                 | Tests only                                                                                               |

`AtlasLink` also has an `ignoreBusy` prop that the spec does not list. It is
additive and matches the Button opt-out, so I keep it and document it.

## R-7 Where checks run (G-1)

- **Decision**: Every check in [quickstart.md](./quickstart.md) runs on
  GitHub-hosted Actions runners. If hosted Actions is unavailable, queue the
  checks or escalate. Do not run them on agent compute, the retired
  `atlas-sandbox` VM, or the shared GKE cluster.
- **Conflict found**: `packages/libs/atlas-vue/AGENTS.md` says "CI is currently
  disabled; these local checks are the gate". That conflicts with constitution
  G-1 and the root `AGENTS.md`, and the constitution takes precedence. The
  command list from that guide is reused, but only on hosted runners. Raise the
  conflict with the owner.

## Open items

None of the items above blocks design. Three items go to the spec or package
owner: R-1 (export location), R-4 (tests location) and R-7 (package guide vs
G-1).
