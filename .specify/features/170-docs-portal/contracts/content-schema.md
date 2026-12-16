# Contract: content module `stories.ts` (R-170-3, R-170-4)

Owner: `@atlas/docs-portal`. Internal to the app and not published to other projects (G-6).
Editors (people) are its consumers: they change the content by editing this file.

## Exports

```ts
export type Story = {
  title: string;
  summary: string;
  tickets: string[]; // each /^ATLAS-\d+$/, length ≥ 1
  status: "Shipped" | "Proposed";
  source: string; // "path/to/doc.md" or "a.md; b.md"
};

export type Section = {
  id: string; // unique, /^[a-z][a-z0-9-]*$/
  title: string;
  introduction: string;
  stories: Story[]; // length ≥ 1
};

export type Snapshot = {
  date: string; // YYYY-MM-DD
  issuesReviewed: number;
  issuesCited: number;
  issuesUncited: number;
};

export const sections: Section[];
export const snapshot: Snapshot;
```

`Story` and `Section` follow the spec exactly. `Snapshot` is additive (research R4).

## Validation

Field rules are in [data-model.md](../data-model.md#validation-summary-enforced-by-storiestestts).
The type checker (`npm run typecheck`) catches shape errors. `stories.test.ts` checks
the value-level rules (AC-170-2).

## Editorial rules (README, R-170-7 / R-170-9)

- Summaries are public-safe: no private conversations, operational details, credentials or internal hostnames.
- `Shipped` needs repository evidence (the `source` file describes the shipped capability). An issue title is not evidence.
- When the index is refreshed, update `snapshot`.
