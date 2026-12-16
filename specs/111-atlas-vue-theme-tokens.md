# SPEC-111: atlas-vue theme tokens

| Field    | Value                                                                                                                        |
| -------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                        |
| Phase    | Monorepo                                                                                                                     |
| Assumes  | The `atlas-vue` package builds and ships CSS; `@atlas/pure-utils/branding` exports `brandingTokens` and `brandingReferences` |
| Delivers | `src/styles/tokens.css`, `src/styles/tailwind.css`, exports `./style.css` and `./tailwind.css`                               |

## Context

Every colour, radius, font size and spacing value an Atlas component uses
comes from a named design token: a CSS custom property such as
`--atlas-color-bg-fill-primary-default`. Tokens let a tenant rebrand the
portal by overriding a handful of values, and let apps that use Tailwind CSS
reach the same values through utility classes. This spec defines the tokens
only; component styles are not part of it.

## Goals

- One set of tokens that every component reads.
- Tenants rebrand by overriding tokens, never component CSS.
- Apps using Tailwind CSS v4 get matching utilities without duplicating
  values.

## Out of scope

- Styles for any component.
- Dark mode (no dark palette is defined yet).
- Choosing tenant brand values; tenants supply them at run time.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                               |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-111-1 | Tokens MUST be CSS custom properties named `--atlas-<category>-<role>-<variant>-<state>`, for example `--atlas-color-bg-fill-primary-hover`. Categories: `color`, `radius`, `text`, `z`. Tokens used by only one component family belong to that family, not here.        |
| R-111-2 | Tokens MUST be declared on `:root` and `:host` inside `@layer theme`, so app styles in later layers always win.                                                                                                                                                           |
| R-111-3 | Colour values MUST use `oklch()` (or `color-mix()` over tokens), so tints stay perceptually even when a brand colour changes.                                                                                                                                             |
| R-111-4 | Every token listed in `brandingTokens` MUST be declared, and every pair in `brandingReferences` MUST be declared exactly as given, so tenant branding can override them.                                                                                                  |
| R-111-5 | `tailwind.css` MUST map tokens into Tailwind's theme with `@theme inline` (for example `--color-atlas-bg-fill-primary-default: var(--atlas-color-bg-fill-primary-default)`), giving utilities such as `bg-atlas-bg-fill-primary-default`. It MUST NOT redefine any value. |
| R-111-6 | Importing atlas-vue's stylesheet MUST NOT change an app's own Tailwind theme values (for example its `--spacing`), whichever order the two are imported in.                                                                                                               |
| R-111-7 | Token CSS MUST use logical properties only (`margin-inline-start`, `inset-inline-end`), never `left` or `right`, so right-to-left languages work.                                                                                                                         |
| R-111-8 | Every font-size token MUST have a paired line-height token named `<size>--line-height`, following Tailwind's convention.                                                                                                                                                  |

## Design

```
@layer theme, base, components, utilities;

@layer theme {
  :root, :host {
    --atlas-color-bg-fill-primary-default: oklch(54.6% 0.245 262.881);
    --atlas-color-bg-fill-primary-hover:   oklch(48.8% 0.243 264.376);
    --atlas-color-text-primary-default:    oklch(21% 0.034 264.665);
    --atlas-radius-pill: 9999px;
    --atlas-text-2xs: 0.625rem;
    --atlas-text-2xs--line-height: 0.875rem;
    …
  }
}
```

Roles in use: `bg-fill` (solid fills: primary, secondary, accent, neutral,
success, warning, danger), `bg-surface` (backgrounds, including inverse
surfaces), `bg-overlay`, `border`, `text`, `icon`, `shadow`.

> **D-111-1** Plain CSS custom properties, with Tailwind as an optional
> bridge. _Reason:_ apps without Tailwind still get a themed library; apps
> with it get utilities that read the same values.

> **D-111-2** Tokens live in `@layer theme`. _Reason:_ layer order, not
> selector weight, decides precedence, so overrides never need `!important`.

## Acceptance criteria

| ID       | Check                                                                                                                | How it runs                               |
| -------- | -------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| AC-111-1 | Every branding token and reference is present in the built CSS                                                       | branding token test                       |
| AC-111-2 | Compiling an app theme with `--spacing: 0.3rem` together with atlas-vue's CSS, in both import orders, keeps `0.3rem` | theme order test with `@tailwindcss/node` |
| AC-111-3 | No physical property (`left`, `right`, `margin-left`, …) appears in token CSS                                        | logical properties test                   |
| AC-111-4 | Every token referenced by `tailwind.css` is declared in `tokens.css`                                                 | token cross-check test                    |

## Risks

| Risk                           | Mitigation                                                                                  |
| ------------------------------ | ------------------------------------------------------------------------------------------- |
| A tenant colour fails contrast | Branding values are validated where tenants set them; this library only exposes the tokens. |
