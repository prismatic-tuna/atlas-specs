# Contract: rendered page structure and accessibility (R-170-5, R-170-6, R-170-8)

Owner: `@atlas/docs-portal` (`src/modules/docs/DocsView.vue`, `src/style.css`).
Consumers: readers, including assistive-technology users.

## Required DOM (at `/docs`)

| #   | Element            | Requirement                                                                                                                                                              |
| --- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | Skip link          | First focusable element: `<a href="#content">`. Visible on focus.                                                                                                        |
| 2   | Section navigation | `<nav aria-label="…">` with a non-empty label. One link per section to `#<section.id>`, plus links to `#about` (and `#overview`).                                        |
| 3   | Main               | `<main id="content" tabindex="-1">`. Exactly one per page.                                                                                                               |
| 4   | `h1`               | Exactly one per page                                                                                                                                                     |
| 5   | Snapshot date      | Visible text containing the formatted `snapshot.date`                                                                                                                    |
| 6   | Section            | `<section id="<section.id>">` per section, in array order                                                                                                                |
| 7   | Section `h2`       | Text starts with the two-digit number (`01`, `02`, …), followed by `section.title` (research R5)                                                                         |
| 8   | Story `h3`         | One per story, with text equal to `story.title`                                                                                                                          |
| 9   | Status             | Visible text node equal to `Shipped` or `Proposed` for each story. Colour may add to it but is never the only signal.                                                    |
| 10  | Tickets and source | Each ticket id and the source are visible text                                                                                                                           |
| 11  | About              | `<section id="about">` with `h2` "About this index". States how the content was curated and what it leaves out. Counts come from `snapshot` and the derived story count. |

Heading levels never skip (h1 → h2 → h3).

## Accessibility criteria

| Criterion                                                                                                    | How checked                                                               |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------- |
| axe-core rules tagged `wcag2a`, `wcag2aa`, `wcag21aa`, `wcag22aa`: zero violations (except `color-contrast`) | `DocsView.test.ts` in jsdom (AC-170-3)                                    |
| Contrast ≥ 4.5:1 for text and ≥ 3:1 for UI and focus indicators (1.4.3, 1.4.11)                              | Manual review in the PR (quickstart scenario 6). jsdom cannot compute it. |
| Reflow at 360 CSS px with no horizontal scroll (1.4.10)                                                      | Manual review in the PR (quickstart scenario 6)                           |
| Focus visible and not hidden by sticky elements (2.4.7, 2.4.11)                                              | Manual review. The 24 px scroll offset keeps anchored headings clear.     |
| Target size ≥ 24×24 px for nav links (2.5.8)                                                                 | Manual review                                                             |

## Verified by

`src/modules/docs/DocsView.test.ts` (rows 1–11 and the axe row), and the manual
checks listed above.
