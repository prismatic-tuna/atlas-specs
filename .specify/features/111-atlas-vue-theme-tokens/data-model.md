# Data Model: atlas-vue theme tokens

There is no runtime data. The "entities" are CSS declarations and the external branding
contract they must satisfy.

## Token

A CSS custom property declared once in `src/styles/tokens.css`, inside
`@layer theme { :root, :host { … } }`.

| Field               | Rule                                                                                                                                                                   | Source               |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| `name`              | `--atlas-<category>-…`, matching the grammar below                                                                                                                     | R-111-1, research R5 |
| `category`          | One of `color`, `radius`, `text`, `z`                                                                                                                                  | R-111-1              |
| `role` (color only) | One of `bg-fill`, `bg-surface`, `bg-overlay`, `border`, `text`, `icon`, `shadow`                                                                                       | Design               |
| `variant` / `state` | Optional segments, e.g. `primary` / `default`, `hover`                                                                                                                 | R-111-1, R5          |
| `value`             | color: `oklch(…)` or `color-mix(…)` over `var(--atlas-…)`/`oklch()` operands. Exception: branding reference pairs, which are verbatim. radius/text: length. z: integer | R-111-3, R1          |
| `scope`             | Used by ≥ 2 component families, or a branding token or reference                                                                                                       | R-111-1, R-111-4     |

Name grammar (enforced by `tokenCrossCheck.test.ts`):

```text
--atlas-color-(bg-fill|bg-surface|bg-overlay|border|text|icon|shadow)(-[a-z0-9]+)*
--atlas-radius-[a-z0-9]+
--atlas-text-[a-z0-9]+  and  --atlas-text-[a-z0-9]+--line-height
--atlas-z-[a-z0-9]+
```

Validation:

- Each name is declared exactly once.
- No declaration in `tokens.css` sits outside `@layer theme` or outside `:root, :host`.
- No physical property appears (R-111-7).

## LineHeightPair

| Field        | Rule                                                                                                                |
| ------------ | ------------------------------------------------------------------------------------------------------------------- |
| `size`       | `--atlas-text-<size>`                                                                                               |
| `lineHeight` | `--atlas-text-<size>--line-height`. It MUST exist for every size, and every line-height MUST have a size (R-111-8). |

Initial set: `2xs` → `0.625rem` / `0.875rem` (research R2).

## BrandingToken (external, read-only)

Owned by `@atlas/pure-utils/branding` (`brandingTokens`). It is a map from token name to
type (`color`). Every key MUST be declared as a Token (R-111-4).

## BrandingReference (external, read-only)

Owned by `@atlas/pure-utils/branding` (`brandingReferences`). It is a map from token name
to literal value. Each pair MUST appear verbatim as `name: value;` (R-111-4). These are
the only allowed exceptions to the `oklch()` rule (research R1).

## BridgeAlias

A declaration inside `@theme inline { … }` in `src/styles/tailwind.css`.

| Field    | Rule                                                                                     |
| -------- | ---------------------------------------------------------------------------------------- |
| `name`   | `--color-atlas-X`, `--radius-atlas-X`, `--text-atlas-X` or `--text-atlas-X--line-height` |
| `value`  | Exactly `var(--atlas-<category>-X[--line-height])`. Never a literal (R-111-5).           |
| `target` | MUST be a Token declared in `tokens.css` (AC-111-4)                                      |

Relationships: BridgeAlias → Token (many-to-one, normally one-to-one). Token ← BrandingToken
and BrandingReference (each must resolve). z Tokens have no BridgeAlias (research R6).

## Moves out of the token set

| Declaration                                     | New home                                     | Reason                                       |
| ----------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| `--atlas-indicator-ring-width`                  | Indicator rules in `atlas-vue.css`           | Used by a single family (R-111-1)            |
| `--animate-atlas-pulse`, `--animate-atlas-spin` | Beside their `@keyframes` in `atlas-vue.css` | Not an `--atlas-*` token. Component concern. |
