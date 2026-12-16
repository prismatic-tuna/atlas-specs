# Quickstart: validating the docs-portal story index

**Where checks run**: acceptance runs only on GitHub-hosted Actions (G-1), in the
`quality` job of `.github/workflows/ci.yml` on each pull request. Do not run these
checks on agent compute or against the shared GKE cluster. If hosted Actions is
unavailable, queue the run or escalate.

## Prerequisites

- A PR branch with the changes to `apps/docs-portal/` and an updated root `package-lock.json` (G-7).
- The CI `quality` job already does `npm ci`, then `npm run typecheck`, `npm run build` and `npm test` at the root. Nx includes the `docs-portal` project through `apps/docs-portal/project.json`. No workflow change is needed.

## Scenarios

| #   | Scenario                        | Command (as run by CI)                                             | Expected outcome                                                                                                                                                   | Maps to                   |
| --- | ------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------- |
| 1   | Root and unknown paths redirect | `npm test` → `docs-portal:test` (`src/router.test.ts`)             | `/` and `/missing` resolve to `/docs`. A hash gives `{el, top: 24}` and no hash gives `{top: 0}`. See [routes](contracts/routes.md).                               | AC-170-1, R-170-2         |
| 2   | Content is valid                | `npm test` → `src/modules/docs/stories.test.ts`                    | Section ids are unique and anchor-safe. Ticket ids match `ATLAS-<n>`. Every `source` file exists. Snapshot counts are consistent. See [data model](data-model.md). | AC-170-2, R-170-3/4       |
| 3   | Page structure and axe check    | `npm test` → `src/modules/docs/DocsView.test.ts`                   | Every row of the [page-structure contract](contracts/page-structure.md) holds, and axe-core reports 0 violations.                                                  | AC-170-3, R-170-5/6/8     |
| 4   | Type check                      | `npm run typecheck` → `docs-portal:typecheck` (`vue-tsc --noEmit`) | Exit 0                                                                                                                                                             | AC-170-4                  |
| 5   | Build                           | `npm run build` → `docs-portal:build` (`vite build`)               | Exit 0. `apps/docs-portal/dist/` holds `index.html` and assets.                                                                                                    | AC-170-4                  |
| 6   | Visual accessibility review     | Reviewer inspects the change in the PR                             | Contrast meets AA, there is no horizontal scroll at 360 px, focus is visible, and Shipped/Proposed are readable without colour                                     | R-170-8 (beyond AC-170-3) |
| 7   | Public-safety review            | Reviewer reads the `stories.ts` diff against the README checklist  | No private conversations, operational details, credentials or internal hostnames. Each Shipped story cites a repository document.                                  | R-170-7                   |

To check one project in CI logs, look for the Nx task lines `docs-portal:test`,
`docs-portal:typecheck` and `docs-portal:build`.

## Notes

- Scenarios 6 and 7 support the review. They are not acceptance criteria in the spec,
  so acceptance does not depend on any developer machine (G-1). Adding an automated
  browser check for scenario 6 is a spec-owner follow-up (see `plan.md`).
- Merging needs explicit owner authorisation and all review gates (see the constitution's
  Atlas Execution and Merge Requirements). Passing these scenarios does not authorise a merge
  or a deploy (G-5).
