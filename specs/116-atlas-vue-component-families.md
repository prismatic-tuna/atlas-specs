# SPEC-116: atlas-vue component family contract

| Field    | Value                                                                                                                                                                                |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Status   | Draft                                                                                                                                                                                |
| Phase    | Monorepo                                                                                                                                                                             |
| Assumes  | The `atlas-vue` package builds; `AtlasPrimitive` and `PrimitiveProps` from `@atlas-vue/primitive`; `useLocale` from `@atlas-vue/locale`; `cn` and `warnOnce` from `@atlas-vue/utils` |
| Delivers | The family layout and rules below, the `domain-imports` lint rule, and the per-family checks every component family must pass                                                        |

## Context

atlas-vue's components are grouped into **families**. A family is one
component, or a set of parts that work together. `Card`, for example, has
`AtlasCardRoot`, `AtlasCardHeader`, `AtlasCardContent` and `AtlasCardFooter`.
This spec fixes what every family must look like and what it may depend on,
so each one can be built, reviewed and removed on its own, without touching
the others.

## Goals

- Every family self-contained: its components, types, styles, text and
  feature logic live in its own folder.
- The same accessibility and theming guarantees for every family.
- A family can be added without editing any shared file except the export
  list.

## Out of scope

- Any particular family; each is delivered against this contract.
- Documentation pages and stories.

## Requirements

| ID       | Requirement                                                                                                                                                                                                                                                                                                                                                                                                  |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R-116-1  | A family MUST live in `src/components/<Family>/` with an `index.ts` that exports its public parts, props types and style variants. Nothing outside the folder may hold its types, CSS or messages.                                                                                                                                                                                                           |
| R-116-2  | Every part MUST render through `AtlasPrimitive` and accept `as` and `asChild`, unless its element is fixed for accessibility (for example an `svg` icon), which its docs must state.                                                                                                                                                                                                                         |
| R-116-3  | Public parts MUST be named `Atlas<Family><Part>` (`AtlasCardHeader`), or `Atlas<Family>` for a single part, and set the same `name` option.                                                                                                                                                                                                                                                                  |
| R-116-4  | Styles MUST live in `<Family>/<family>.css` inside `@layer components`, use class names `atlas-<family>[-<part>][--<modifier>]`, and take colours only from `--atlas-*` tokens. Spacing, radius and fonts MAY use Tailwind theme variables (`--spacing`, `--radius-lg`, `--font-sans`) with a fallback value, so they follow the app's theme. Tokens used by only this family MUST be declared in this file. |
| R-116-5  | Style variants MUST be defined with `class-variance-authority` in the family's folder, and their prop types derived from the variants.                                                                                                                                                                                                                                                                       |
| R-116-6  | State visible to styles MUST be exposed as `data-*` attributes (`data-state="open"`, `data-disabled`), not extra classes.                                                                                                                                                                                                                                                                                    |
| R-116-7  | User-facing text MUST come from `useLocale().t("<family>.<name>", default)`, and the family MUST declare its keys on `AtlasMessages`. Lint MUST reject a literal string in a template or `t` default outside that call; a line marked `i18n-exempt` with a reason is the only exception.                                                                                                                     |
| R-116-8  | Every family MUST meet WCAG 2.2 AA: correct role and accessible name, full keyboard operation, visible focus, and no information by colour alone. Component tests MUST run an automated accessibility check on every documented state.                                                                                                                                                                       |
| R-116-9  | A family MAY import `@atlas-vue/primitive`, `@atlas-vue/utils`, `@atlas-vue/locale`, `@atlas-vue/composables` and another family's public `index.ts`. It MUST NOT import another family's internal files, the root entry, or the flags or policy modules. The `domain-imports` lint rule MUST enforce this.                                                                                                  |
| R-116-10 | Feature logic used by one family (for example busy state for Busy, or field wiring for Field) MUST live in that family's folder and be exported from its `index.ts` if other families need it.                                                                                                                                                                                                               |
| R-116-11 | CSS MUST use logical properties only, so the family works right to left.                                                                                                                                                                                                                                                                                                                                     |
| R-116-12 | Adding a family MUST change only its own folder, `src/components/index.ts` (one export line) and the root stylesheet (one `@import` line).                                                                                                                                                                                                                                                                   |

## Design

**Files**: every family folder has this shape (Card shown). Each family spec shows its own folder in the same form, followed by **Usage**.

```
src/components/Card/
├── index.ts            # exports parts, props types, variants
├── CardRoot.vue  CardHeader.vue  CardContent.vue  CardFooter.vue
├── card.css            # @layer components { .atlas-card { … } }
├── variants.ts         # cva(…) when the family has variants
├── messages.ts         # declare module "@atlas-vue/locale" { … } when it has text
└── tests/
```

> **D-116-1** Each family owns its types, styles and text. _Reason:_ shared
> type, CSS and message files make every family depend on every other;
> keeping them in the folder lets a family be added, changed or dropped
> alone.

> **D-116-2** Families meet each other only through public `index.ts`
> files. _Reason:_ parts can then be refactored freely without breaking
> other families.

## Acceptance criteria

| ID       | Check                                                                                                       | How it runs                 |
| -------- | ----------------------------------------------------------------------------------------------------------- | --------------------------- |
| AC-116-1 | Importing another family's internal file, the root entry, flags or policy from a family fails lint          | `domain-imports` rule tests |
| AC-116-2 | A literal user-facing string in a template fails lint; the same line with `i18n-exempt` and a reason passes | i18n lint rule tests        |
| AC-116-3 | A literal colour in a family stylesheet fails the check                                                     | stylesheet check            |
| AC-116-4 | Every family has an `index.ts`, a stylesheet in `@layer components`, and accessibility checks in its tests  | family layout check script  |

## Risks

| Risk                             | Mitigation                                    |
| -------------------------------- | --------------------------------------------- |
| Families drift from the contract | AC-116-4 checks every family on every change. |
