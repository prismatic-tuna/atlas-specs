# Research: atlas-vue static families (SPEC-117)

Phase 0 output. Each entry resolves an unknown, or a gap between the approved spec and the code now in `packages/libs/atlas-vue`. Format: Decision, Rationale, Alternatives considered.

## Baseline: what already exists

| Family   | Current state                                                                                                                                                                                                                             | Gap against SPEC-117                                                                                                                                                                                                                                                                                                                                                               |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Icon     | `src/components/Icons/` holds `Icon.vue`, `DefaultIcon.vue` and `index.ts`. `AtlasIconKey` and `AtlasIconProps` are in `src/types/icon.ts`. CSS is in `styles/atlas-vue.css`. A test exists at `src/tests/components/Icons/Icon.test.ts`. | Folder name is wrong. There is no `iconKey.ts`, `builtins.ts`, `variants.ts` or `icon.css`. No `xl` size (type or CSS). The `name` and `size` props are forwarded to the resolved component. If the resolver returns nothing, nothing renders. The warning text differs from the spec and uses `warnIfUnknownIcon`, not `warnOnce`. `AtlasIconKey` isn't exported from the family. |
| Skeleton | `Skeleton.vue` and `index.ts`. CSS is in `styles/atlas-vue.css`, with the reduced-motion rule already present.                                                                                                                            | No `skeleton.css`. No tests (component, a11y or reduced-motion).                                                                                                                                                                                                                                                                                                                   |
| Avatar   | `Avatar.vue` and `index.ts`. Variants and props are in `src/types/avatar.ts`. CSS is in `styles/atlas-vue.css`. An SSR test exists.                                                                                                       | No `as` (AC-117-2). No `defineOptions` name. Size applies only to `<img>`, so slot content isn't fixed size. No `variants.ts` or `avatar.css`. No a11y test.                                                                                                                                                                                                                       |
| Card     | 4 parts with `as`/`asChild` and `index.ts`. CSS is in `styles/atlas-vue.css`.                                                                                                                                                             | No `card.css`. No tests.                                                                                                                                                                                                                                                                                                                                                           |

## R-1 Migrate the existing code; don't rewrite it

- **Decision**: Change the existing files in place. Rename `Icons/` to `Icon/`. Keep the public export names (`AtlasIcon`, `AtlasIconKey`, `AtlasIconProps`, `AtlasAvatar`, `AvatarProps`, `AvatarSize`, `AvatarVariants`, `AvatarVariantProps`, `AtlasSkeleton`, `AtlasCard*`).
- **Rationale**: The behaviour already mostly matches the spec. Keeping the names stops the root entry `src/index.ts` from breaking for consumers.
- **Alternatives**: A clean rewrite would cause needless churn and risk breaking Headers, Navbar, Sidebar and Toast. Keeping `Icons/` as an alias folder would give two owners of one contract and break the "one folder per family" rule.

## R-2 Family-owned types and variants

- **Decision**: Move `src/types/icon.ts` to `Icon/iconKey.ts`, which holds the props, `IconSize`, the `AtlasIconResolver` type and `AtlasIconKey`. Move `src/types/avatar.ts` to `Avatar/variants.ts` (cva and variant types) plus the `AvatarProps` in `Avatar/index.ts` or `Avatar.vue`. Remove those re-exports from `src/types/index.ts`. Root exports keep flowing through `src/components/index.ts`, so the public names don't change.
- **Rationale**: Per the family rules, a family exports its own parts, prop types and variants. Exporting the same names from both `types` and `components` would collide in `export *`.
- **Alternatives**: Leaving the types in `src/types` would split one family across two domains. Re-exporting from both places is an ambiguous `export *` and a TypeScript error.

## R-3 Icon resolver contract

- **Decision**:
  - The resolver signature is `(props: { name: string; size: IconSize }) => Component | null | undefined`, provided with `app.provide(AtlasIconKey, resolver)`.
  - `AtlasIcon` renders the returned component with `class` (the base class plus the size variant), `aria-hidden="true"`, `focusable="false"`, `data-name` and `data-size`. It does **not** forward `name` or `size` as props to that component.
  - With no resolver, a built-in renders. If a resolver is provided but returns nothing for a name, `AtlasIcon` falls back to the built-in lookup. A name with no built-in renders `image-off` and warns once.
- **Rationale**:
  - Icon libraries interpret `size` as a pixel number (`<Icon size="md">` would emit `width="md"`), so sizing belongs to `.atlas-icon` CSS.
  - The spec's usage `({ name }) => lucideIcons[name]` can return `undefined`. The spec's risk mitigation ("the development warning names the missing icon") only works if that case warns, rather than rendering nothing as the current code does.
- **Alternatives**: Forwarding the props would break lucide and similar libraries. Rendering nothing when the resolver misses hides missing icons in production UI.

## R-4 Development warning via `warnOnce`

- **Decision**: Emit exactly `[AtlasIcon] no icon is registered for "<name>".` through `warnOnce` from `@atlas-vue/utils`, keyed by name, in dev only. Remove `warnIfUnknownIcon` once nothing else uses it; its message carries extra text the spec doesn't allow.
- **Precondition**: When this was planned, `warnOnce` was **not** exported from `src/utils`. The spec lists it under _Assumes_, and it belongs to the utils concern. Implementation must verify it exists first. If it doesn't, stop and escalate; don't add it under this feature.
- **Alternatives**: Changing `warnIfUnknownIcon`'s message would keep a family-specific helper in utils and wouldn't match the spec's _Assumes_. Adding `warnOnce` here would breach G-6 and G-8.

## R-5 Built-in icons

- **Decision**: `Icon/builtins.ts` exports a read-only map `{ Menu, X, ChevronDown, "image-off" }` of small functional components that render `<svg viewBox="0 0 24 24" stroke="currentColor" …>` with `h()`. It replaces `DefaultIcon.vue`. A helper `resolveBuiltin(name)` returns the matching component, or `image-off` with an `unknown` flag.
- **Rationale**: Matches the spec's file layout. Keeps the warning decision in `Icon.vue` (one place) instead of in each glyph. Functional components cost the least for bundle size.
- **Alternatives**: Keeping `DefaultIcon.vue` with `v-if` branches puts the warning logic in the glyph and doesn't match the Design tree.

## R-6 Icon sizes and `as`/`asChild`

- **Decision**: `Icon/variants.ts` exports `iconVariants = cva("atlas-icon", { variants: { size: { sm, md, lg, xl } }, defaultVariants: { size: "md" } })`, mapping to `atlas-icon--{size}` classes. `icon.css` sets width and height to 4, 5, 6 and 8 spacing units. `data-size` stays as the spec requires. AC-117-2 exempts the icon's `svg`, so `AtlasIcon` takes no `as`. The existing `asChild` prop is dropped from the public contract; nothing in the package uses it.
- **Rationale**: The spec lists only `name` and `size`. `asChild` on a decorative glyph has no use case. An `xl` size is required and currently missing.
- **Alternatives**: Keeping `asChild` would be harmless but sits outside the contract, and it's untested for resolved third-party components.

## R-7 Avatar sizing, `as` and slot content

- **Decision**: `AtlasAvatar` takes `as` (default `div`) and `asChild`. Size is applied on the **root** through `AvatarVariants` (`atlas-avatar--{size}`) plus `data-size`. The root is round (`border-radius: var(--atlas-radius-pill)`), fixed size, and `overflow: hidden`, with a `--atlas-*` fallback background. The default `<img>` fills the root with `object-fit: cover`. Slot content replaces the image and gets the same box. Add `defineOptions({ name: "AtlasAvatar" })`.
- **Default tag**: Keep `div` (the current output) to avoid a breaking change. The current `display:flex; gap` root styling is replaced by the round, fixed-size box. Nothing in the package composes `AtlasAvatar`.
- **Rationale**: R-117-5 says "round image ... accept slot content in place of the image". A fixed size has to cover the slot case too. AC-117-2 requires `as`.
- **Alternatives**: Sizing only the `<img>` (current behaviour) leaves initials or slot fallbacks unsized.

## R-8 Test environment and accessibility checker

- **Decision**:
  - Keep the existing SSR tests (`environment: "node"`).
  - New mount, warning and a11y tests opt into jsdom with a `// @vitest-environment jsdom` per-file pragma. The global environment doesn't change.
  - AC-117-3 uses `axe-core` run against the jsdom-mounted DOM for every documented state: Icon (builtin, resolved, unknown), Skeleton, Avatar (decorative `alt=""`, named `alt`, slot), Card (all parts, `as="footer"`).
  - Add `jsdom` (27.x, the Stack version, already used in `packages/utils/pure-utils`) and `axe-core` as **pinned devDependencies** of `atlas-vue`, with the lockfile committed (G-7). Both already appear in `package-lock.json` transitively, so the lock change should be small.
- **Rationale**: The spec's Stack names jsdom 27. a11y checks need a DOM. Switching the environment per file leaves the existing tests unaffected.
- **Alternatives**:
  - `happy-dom` isn't in the Stack.
  - `vitest-axe` or `jest-axe` add wrapper dependencies; plain `axe-core` is enough.
  - Switching the whole suite to jsdom risks changing the existing SSR tests.

## R-9 Test location

- **Decision**: `src/tests/components/{Icon,Skeleton,Avatar,Card}/` and `src/tests/styles/`. Rename `src/tests/components/Icons/` to `Icon/`.
- **Rationale**: `vitest.config.ts` includes only `src/tests/**/*.test.ts`, and the package repository policy mandates `src/tests`. Logged as a deviation from the spec's Design tree in `plan.md`.
- **Alternatives**: Co-located `<family>/tests/` would need a config change and conflicts with package rules. That's for the spec owner to decide, not this plan.

## R-10 Per-family CSS files

- **Decision**: Each family owns `<family>.css`, wrapped in `@layer components { … }`, holding the rules moved verbatim from `styles/atlas-vue.css`, plus the R-6 and R-7 changes. `styles/atlas-vue.css` pulls them in with `@import "../components/<Family>/<family>.css";` placed before the layer blocks, so the single stylesheet entry (`atlas-vue-css-entry` in `vite.config.ts`) and the `./style.css` export don't change. Update the existing static style tests (`branding`, `logicalProperties`, `themeOrder`) to read the family CSS files as well, so the move doesn't hide them from those checks.
  - Colours: only `--atlas-*` tokens, as today. Card uses `--atlas-color-border-inverse-tertiary-default`, `--atlas-color-bg-surface-inverse-slate-default` and `--atlas-color-text-inverse-default`. Skeleton uses `--atlas-color-bg-surface-tertiary-default`.
  - Spacing and radius: `calc(var(--spacing, 0.25rem) * n)`, `var(--radius-*, fallback)` and `var(--atlas-radius-pill)`.
  - Skeleton keeps `animation: var(--animate-atlas-pulse)` with `@media (prefers-reduced-motion: reduce) { animation: none; }`.
- **Rationale**: The family rule requires `<family>.css` in `@layer components`. Importing from the main stylesheet keeps the build output and the package `exports` stable.
- **Alternatives**: `import "./icon.css"` from each family `index.ts` relies on `sideEffects` and on chunk CSS ordering, which could reorder layers and affect the bundle-size tests.

## R-11 Where checks run

- **Decision**: Typecheck, lint (including `domain-imports` and `exported-jsdoc`), format, build, unit/a11y/style tests, `lint:package`, both bundle-size tests and the Storybook test run on GitHub-hosted Actions only. If hosted Actions is unavailable, queue or escalate. Never fall back to local compute, the retired `atlas-sandbox` VM or the shared GKE cluster.
- **Rationale**: Constitution G-1 and the root repository policy take precedence over the package repository policy note that "CI is currently disabled; these local checks are the gate". That conflict is surfaced to the owner, not resolved here.

## R-12 Bundle size and docs

- **Decision**: Run both bundle-size tests and report the exact bytes. Never raise a cap; if one is exceeded, take the numbers to the owner. In the same PR, update `docs/components/Skeleton.md`, `Avatar.md` and `Card.md`, and rename `Icons.md` to `Icon.md` with resolver setup, built-in names and the warning. Update Storybook stories in `@atlas/storybook-vue` that import from `Icons`, if any.
- **Rationale**: These are package rules: docs change in the same PR, and caps are owner-only.

## Accessibility notes (R-117-3)

`AtlasIcon` is always `aria-hidden="true"` and `focusable="false"`, and never takes an accessible name. Tests assert that an icon-only control used inside this package (for example `ToastClose`) still gets its name from the control. The check only confirms the icon contributes no name; fixing those controls belongs to their own families.
