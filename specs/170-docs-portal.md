# SPEC-170: docs-portal product story index

| Field    | Value                                                                                                                                                                                                                                         |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                         |
| Phase    | Monorepo                                                                                                                                                                                                                                      |
| Assumes  | A Vue 3 + Vite workspace with Vue Router, Vitest and jsdom; a web host that serves `index.html` for application routes                                                                                                                        |
| Delivers | `apps/atlas-monorepo/docs-portal/`: `package.json`, `project.json`, `vite.config.ts`, `index.html`, `src/main.ts`, `src/App.vue`, `src/router.ts`, `src/style.css`, `src/modules/docs/` (`DocsView.vue`, `stories.ts`) and tests, `README.md` |

## Context

The docs portal is a small public web page that explains what Atlas is
made of, as **product stories**: short "As a …, I can …" statements grouped
into sections, each marked Shipped or Proposed, with the ticket ids it came
from and the repository document that describes it.

The content is an editorial summary written by hand, not an export from
the issue tracker. It is static: no API, no sign-in, no data from the
running services.

## Goals

- A single, fast, accessible page that reads well on a phone.
- Content kept in one typed file that tests can check.
- Nothing private in a public app.

## Out of scope

- Component documentation and API reference.
- Search, sign-in or any backend.
- Generating content from the issue tracker.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                 |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-170-1 | The project MUST be the npm workspace `@atlas/docs-portal` with scripts `dev`, `build`, `preview`, `typecheck` and `test`, depending only on Vue and Vue Router at runtime.                                                                                 |
| R-170-2 | Routes MUST be `/docs` (the story index), with `/` and every unknown path redirecting to `/docs`. Hash links MUST scroll to their section with a 24 px offset; other navigations MUST scroll to the top.                                                    |
| R-170-3 | Content MUST live in `src/modules/docs/stories.ts` as typed `Section { id, title, introduction, stories }` and `Story { title, summary, tickets, status: "Shipped" \| "Proposed", source }`.                                                                |
| R-170-4 | Section ids MUST be unique and usable as anchors; every story MUST have at least one ticket id matching `ATLAS-<number>` and a non-empty `source` naming a repository document.                                                                             |
| R-170-5 | The page MUST have a skip link to the main content, a labelled section navigation, one `h1`, a numbered `h2` per section, an `h3` per story, a snapshot date, and an "About this index" section stating how the content was curated and what it leaves out. |
| R-170-6 | Status MUST be shown as text (Shipped or Proposed), not by colour alone.                                                                                                                                                                                    |
| R-170-7 | Content MUST be public-safe: no private conversations, operational details, credentials or internal hostnames. Issue titles alone MUST NOT count as proof that something shipped.                                                                           |
| R-170-8 | The page MUST meet WCAG 2.2 AA and work from 360 px wide.                                                                                                                                                                                                   |
| R-170-9 | `README.md` MUST describe how to update the index: read every issue including closed and child issues, check shipped status against repository evidence, group related capabilities, write public-safe summaries, and update the snapshot date.             |

## Design

```ts
export const sections: Section[] = [
  {
    id: "foundations",
    title: "Foundations",
    introduction: "The component library began with reusable navigation…",
    stories: [
      {
        title: "Navigation and composition",
        summary:
          "As a product developer, I can compose navigation, disclosure and layout from reusable parts.",
        tickets: ["ATLAS-1", "ATLAS-3"],
        status: "Shipped",
        source: "docs/components/Navigation.md",
      },
    ],
  },
];
```

> **D-170-1** Hand-written content in a typed file. _Reason:_ an editor
> decides what a capability is and whether it shipped; a tracker export
> would mix maintenance tickets with product stories.

> **D-170-2** No dependency on atlas-vue. _Reason:_ the page is plain and
> static, and stays buildable even when the library is mid-change.

## Acceptance criteria

| ID       | Check                                                                 | How it runs                                                                   |
| -------- | --------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| AC-170-1 | `/` and unknown paths redirect to `/docs`                             | `npm run test` in `apps/atlas-monorepo/docs-portal/`                          |
| AC-170-2 | Section ids are unique; every story has valid ticket ids and a source | content tests                                                                 |
| AC-170-3 | The page passes an automated accessibility check                      | component tests with accessibility checks                                     |
| AC-170-4 | The project type-checks and builds                                    | `npm run typecheck` and `npm run build` in `apps/atlas-monorepo/docs-portal/` |

## Risks

| Risk                                     | Mitigation                                                                      |
| ---------------------------------------- | ------------------------------------------------------------------------------- |
| Content goes stale                       | The snapshot date is shown on the page; the README describes the refresh steps. |
| Private details leak into public content | R-170-7, and review of every content change.                                    |
