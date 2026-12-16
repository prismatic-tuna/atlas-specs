# Data Model: docs-portal product story index

All data is static and compiled in from `apps/docs-portal/src/modules/docs/stories.ts`.
There is no persistence, API or state transition at runtime. The only "lifecycle" is
editorial: a story moves from Proposed to Shipped in a reviewed content PR.

## Entities

### Section (R-170-3)

| Field          | Type      | Rules                                                                                                                                                  |
| -------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`           | `string`  | Unique across `sections` (R-170-4). Anchor-safe: `^[a-z][a-z0-9-]*$`. Must not be `overview`, `about` or `content`, which the page itself uses as ids. |
| `title`        | `string`  | Non-empty. Rendered as the `h2` text after the section number.                                                                                         |
| `introduction` | `string`  | Non-empty. One or two sentences.                                                                                                                       |
| `stories`      | `Story[]` | At least one story                                                                                                                                     |

Order in the array is display order. The section number is `index + 1`, zero-padded to two digits.

### Story (R-170-3)

| Field     | Type                      | Rules                                                                                                                                          |
| --------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `title`   | `string`                  | Non-empty. Unique within its section, because it is used as the Vue `key`. Rendered as `h3`.                                                   |
| `summary` | `string`                  | Non-empty. Written as "As a …, I can …". Public-safe (R-170-7).                                                                                |
| `tickets` | `string[]`                | At least one entry. Each entry matches `^ATLAS-\d+$` (R-170-4). No duplicates within a story.                                                  |
| `status`  | `"Shipped" \| "Proposed"` | Rendered as visible text (R-170-6). `Shipped` requires repository evidence, not an issue title (R-170-7).                                      |
| `source`  | `string`                  | Non-empty. One or more repository-relative **file** paths joined by `"; "`. Each path must exist in the repository (R-170-4, see research R3). |

### Snapshot (new export, research R4)

| Field            | Type     | Rules                                                                                      |
| ---------------- | -------- | ------------------------------------------------------------------------------------------ |
| `date`           | `string` | ISO `YYYY-MM-DD`. A valid calendar date. Shown on the page as the snapshot date (R-170-5). |
| `issuesReviewed` | `number` | Integer ≥ 1                                                                                |
| `issuesCited`    | `number` | Must equal the number of distinct ticket ids across all stories                            |
| `issuesUncited`  | `number` | `issuesReviewed − issuesCited`                                                             |

The story count shown in "About this index" is derived (`sections.flatMap(s => s.stories).length`) and is not stored.

## Relationships

```text
sections: Section[] 1 ── * Story
snapshot: Snapshot  (one per module; describes the whole index)
Story.tickets  ──>  tracker issue ids (reference only, not resolved at runtime)
Story.source   ──>  repository files (checked at test time)
```

## Validation summary (enforced by `stories.test.ts`)

1. `sections.length ≥ 1`, and section ids are unique and anchor-safe.
2. Every section has at least one story, and every story has a non-empty title, summary and source.
3. Every ticket matches `^ATLAS-\d+$`, with at least one per story.
4. Every `source` path resolves to an existing file in the repository.
5. `snapshot.date` is a valid ISO date, and `snapshot.issuesCited` matches the distinct ticket count.

Public safety (R-170-7) is checked in review, not by tests (research R8).
