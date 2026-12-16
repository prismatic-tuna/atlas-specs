# SPEC-117: atlas-vue static families: Icon, Skeleton, Avatar, Card

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Assumes  | The `atlas-vue` package builds; `AtlasPrimitive` from `@atlas-vue/primitive`; `warnOnce` from `@atlas-vue/utils`; design tokens in the stylesheet; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint) |
| Delivers | `src/components/Icon/`: `AtlasIcon`, `AtlasIconKey`; `src/components/Skeleton/`: `AtlasSkeleton`; `src/components/Avatar/`: `AtlasAvatar`; `src/components/Card/`: `AtlasCardRoot`, `AtlasCardHeader`, `AtlasCardContent`, `AtlasCardFooter`; each family exported from the root entry                                                                                                                                                                                        |

## Context

These are the first four component families, chosen because they have no
interactive behaviour: no state, no keyboard handling, no text of their own.
They prove the package, theme, Primitive and family rules work end to end
before any interactive component is built.

- **Icon** shows a named icon. The app decides which icon set to use by
  providing an **icon resolver**; the library ships only a few built-in
  shapes.
- **Skeleton** is a grey placeholder shown while content loads.
- **Avatar** shows a user's picture at a fixed size.
- **Card** groups related content in a bordered box with optional header and
  footer.

## Goals

- Four families that follow every component family rule.
- An icon plug-in point so apps can use any icon library.

## Out of scope

- Interactive families (buttons, links, menus, dialogs, form controls).
- An icon set: apps bring their own.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                                                         |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-117-1 | `AtlasIcon` MUST take `name` (required) and `size` (`sm`, `md`, `lg`, `xl`; default `md`) and render the component returned by the app's icon resolver for those props, with `aria-hidden="true"`, `data-name` and `data-size`.                                                                                     |
| R-117-2 | The icon resolver MUST be provided by the app as `app.provide(AtlasIconKey, (props) => Component)`. Without one, a built-in icon MUST render for `Menu`, `X`, `ChevronDown` and `image-off`; any other name MUST render `image-off` and warn once in development: `[AtlasIcon] no icon is registered for "<name>".` |
| R-117-3 | Icons are decorative. A control that shows only an icon MUST get its accessible name from the control, never from the icon.                                                                                                                                                                                         |
| R-117-4 | `AtlasSkeleton` MUST render a placeholder (default `div`) with `aria-hidden="true"` and a pulse animation that stops when the user prefers reduced motion.                                                                                                                                                          |
| R-117-5 | `AtlasAvatar` MUST take `src`, `alt` (default `""`, meaning decorative) and `size` (`8`, `10`, `12`, `14`, `16`, `20`, in spacing units; default `8`), render a round image, and accept slot content in place of the image.                                                                                         |
| R-117-6 | `AtlasCardRoot`, `AtlasCardHeader`, `AtlasCardContent` and `AtlasCardFooter` MUST render a bordered, rounded container and its sections, default `div`, with `as` and `asChild` supported on every part.                                                                                                            |
| R-117-7 | All four families MUST take colours from `--atlas-*` tokens only; spacing and radius follow the app's Tailwind theme variables, with fallbacks.                                                                                                                                                                     |

## Design

**Files**

```
src/components/Icon/
├── index.ts     # exports parts, props types, variants
├── Icon.vue
├── iconKey.ts   # AtlasIconKey, the app's icon resolver
├── builtins.ts  # Menu, X, ChevronDown, image-off
├── icon.css     # @layer components { .atlas-icon { … } }
├── variants.ts  # cva(…)
└── tests/

src/components/Skeleton/
├── index.ts      # exports parts, props types
├── Skeleton.vue
├── skeleton.css  # @layer components { .atlas-skeleton { … } }
└── tests/

src/components/Avatar/
├── index.ts     # exports parts, props types, variants
├── Avatar.vue
├── avatar.css   # @layer components { .atlas-avatar { … } }
├── variants.ts  # cva(…)
└── tests/

src/components/Card/
├── index.ts  # exports parts, props types
├── CardRoot.vue  CardHeader.vue  CardContent.vue  CardFooter.vue
├── card.css  # @layer components { .atlas-card { … } }
└── tests/
```

**Usage**

```vue
<!-- App setup -->
app.provide(AtlasIconKey, ({ name }) => lucideIcons[name]);

<AtlasIcon name="Settings" size="lg" />
<AtlasSkeleton class="h-4 w-32" />
<AtlasAvatar src="/u/42.png" alt="Ana Silva" size="12" />
<AtlasCardRoot>
  <AtlasCardHeader>Billing</AtlasCardHeader>
  <AtlasCardContent>…</AtlasCardContent>
  <AtlasCardFooter as="footer">…</AtlasCardFooter>
</AtlasCardRoot>
```

> **D-117-1** Icons come from an app-provided resolver. _Reason:_ apps
> already use an icon set; bundling one would add weight and force a style.

> **D-117-2** Avatar `alt` defaults to empty. _Reason:_ avatars usually sit
> next to the person's name, so repeating it to screen readers is noise; the
> app sets `alt` when the image stands alone.

## Acceptance criteria

| ID       | Check                                                                                                                                              | How it runs                                   |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| AC-117-1 | With a resolver, `AtlasIcon` renders the resolved component; without one, built-in names render and unknown names render `image-off` and warn once | component tests in `packages/libs/atlas-vue/` |
| AC-117-2 | Every part supports `as` and `asChild` (except the icon's `svg`)                                                                                   | component tests                               |
| AC-117-3 | Automated accessibility checks pass for every documented state of all four families                                                                | component tests with accessibility checks     |
| AC-117-4 | Skeleton animation is off under `prefers-reduced-motion: reduce`                                                                                   | style test                                    |

## Risks

| Risk                                                | Mitigation                                      |
| --------------------------------------------------- | ----------------------------------------------- |
| Apps forget the resolver and ship placeholder icons | The development warning names the missing icon. |
