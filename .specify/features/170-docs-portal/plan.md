# Implementation Plan: docs-portal product story index

**Branch**: `claude/speckit-run-179692370012737` | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/170-docs-portal/spec.md` (symlink to `specs/170-docs-portal.md`)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

A static, public, single-page Vue 3 app that lists Atlas **product stories**, grouped into
sections and marked Shipped or Proposed. All content lives in one typed file
(`src/modules/docs/stories.ts`) that Vitest checks. There is no backend, sign-in or
tracker export (D-170-1), and no dependency on atlas-vue (D-170-2).

**The workspace already exists** at `apps/docs-portal/` and covers most of the spec:
the routes, the scroll behaviour, the typed content, the content tests and the page
structure. This plan treats the feature as a **conformance pass**. It keeps what meets
the spec and closes these gaps (details in [research.md](research.md)):

1. **Delivery path.** The spec says `apps/atlas-monorepo/docs-portal/`, but only
   `apps/docs-portal/` is matched by the root `workspaces` glob (`apps/*`), so only it
   meets R-170-1. The plan uses `apps/docs-portal/` (R1).
2. **AC-170-3 has no test.** No component or accessibility test exists yet. Add an
   axe-core check of the mounted `DocsView` in jsdom (R2).
3. **R-170-4 sources.** About ten stories give a `source` that is a ticket or backlog
   note (for example `"ATLAS-84 backlog"`) or a directory (`"docs/components/"`), not a
   repository document. Tighten the content test so each source must name an existing
   file, and fix the content to pass it (R3).
4. **Snapshot and coverage figures sit in `DocsView.vue`.** Move them into `stories.ts`
   so all content is in one typed file (R-170-3) and the README update steps touch one
   file (R4).
5. **R-170-5 numbered `h2`.** The section number is rendered outside the `h2`. Put it
   inside the heading text so assistive technology reads it (R5).
6. **README (R-170-9).** Point the snapshot step at `stories.ts`. Keep the existing
   curation wording, and make sure it says "read every issue" (R4).

## Technical Context

**Language/Version**: TypeScript 7 (strict), Vue 3.5 single-file components

**Primary Dependencies**: Runtime: `vue` ^3.5 and `vue-router` ^5 only (R-170-1). Dev: Vite 8, `@vitejs/plugin-vue`, `vue-tsc`, Vitest 5, jsdom 27, and **`axe-core`** (new, exact-pinned, dev only; see R2)

**Storage**: N/A. Content is a compile-time TypeScript module.

**Testing**: Vitest 5 with jsdom 27. Route tests, content tests, and a component test with an axe-core accessibility check.

**Target Platform**: Evergreen browsers, from 360 px wide. A static host serves `index.html` for application routes (spec "Assumes").

**Project Type**: Web application (static SPA) in an npm-workspaces + Nx monorepo

**Performance Goals**: "Single, fast page". No runtime fetches, one route, and a bundle of only Vue and Vue Router plus inlined content. No numeric budget is set (see R7).

**Constraints**: Public-safe content (R-170-7), WCAG 2.2 AA (R-170-8), status shown as text (R-170-6), checks only on GitHub-hosted Actions (G-1)

**Scale/Scope**: About 6 sections and about 24 stories in one view. Edited by hand by one editor role.

No `NEEDS CLARIFICATION` items remain. All unknowns are settled in [research.md](research.md). R1 and R3 also need the **spec owner** to follow up (see "Follow-ups for the spec owner").

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                             | Assessment                                                                                                                                                                                                                                                                                                               | Status |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------ |
| G-1 Hosted CI only               | Root `npm run typecheck`, `npm run build` and `npm test` (Nx `run-many`) already run in the `quality` job of `.github/workflows/ci.yml` on `ubuntu-latest`. Nx picks up `apps/docs-portal/project.json`. The new tests need no workflow change. The quickstart runs only in CI, not on agent compute or the GKE cluster. | PASS   |
| G-2 No secrets in Git            | No env files, keys or config secrets. Content is public by design.                                                                                                                                                                                                                                                       | PASS   |
| G-3 Fail closed                  | No access control. Unknown paths redirect to a public page, which grants nothing. Content tests fail the build on invalid content instead of rendering it.                                                                                                                                                               | PASS   |
| G-4 Additive cloud IAM           | No infrastructure change                                                                                                                                                                                                                                                                                                 | N/A    |
| G-5 Approval gates               | The plan adds no deploy step. Hosting is assumed and out of scope. Any later deploy uses the existing approval-gated path.                                                                                                                                                                                               | PASS   |
| G-6 One owner per contract       | `stories.ts` (the `Section`/`Story` schema) is owned by `@atlas/docs-portal` alone and is not exported to other projects                                                                                                                                                                                                 | PASS   |
| G-7 Reproducible builds          | The root `package-lock.json` is committed. The new `axe-core` dev dependency is **exact-pinned**, and the lockfile is regenerated in the same PR. Existing caret ranges match sibling apps and are pinned by the lockfile.                                                                                               | PASS   |
| G-8 One spec, one concern        | The plan touches only the docs-portal workspace and names no other specs                                                                                                                                                                                                                                                 | PASS   |
| Execution and merge requirements | The plan does not run checks locally or merge. Merging needs explicit owner authorisation.                                                                                                                                                                                                                               | PASS   |

**Post-design re-check (after Phase 1)**: The design does not change this assessment. The only new dependency is the dev-only `axe-core`, which leaves the R-170-1 runtime set unchanged. All rules still pass.

## Project Structure

### Documentation (this feature)

```text
.specify/features/170-docs-portal/
├── spec.md              # symlink → specs/170-docs-portal.md (read-only)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   ├── routes.md        # URL and scroll contract
│   ├── content-schema.md# stories.ts schema and validation rules
│   └── page-structure.md# rendered DOM / accessibility contract
└── tasks.md             # Phase 2 output (/speckit-tasks, not created here)
```

### Source Code (repository root)

```text
apps/docs-portal/                 # existing npm workspace @atlas/docs-portal
├── package.json                  # + axe-core (devDependency, exact pin)
├── project.json                  # unchanged (Nx project "docs-portal")
├── tsconfig.json                 # unchanged
├── vite.config.ts                # unchanged (jsdom test environment)
├── index.html                    # unchanged
├── README.md                     # update: snapshot lives in stories.ts
└── src/
    ├── main.ts  App.vue  router.ts  style.css   # unchanged except heading styles
    ├── router.test.ts            # extend: hash → {el, top:24}; else {top:0}
    └── modules/docs/
        ├── stories.ts            # + snapshot export; sources fixed to real files
        ├── stories.test.ts       # extend: ids are anchor-safe, sources exist on disk
        ├── DocsView.vue          # read snapshot from stories.ts; number inside h2
        └── DocsView.test.ts      # NEW: structure + axe-core accessibility check
```

**Structure Decision**: Use the existing single-app workspace `apps/docs-portal/`.
The spec's `apps/atlas-monorepo/docs-portal/` would not match the `apps/*` workspace
glob and would clash with the existing `@atlas/docs-portal` package name (R1).

## Follow-ups for the spec owner

These do not block planning, but they need a reviewed spec change.
`spec.md` is not edited here.

- **Delivers path**: change `apps/atlas-monorepo/docs-portal/` to `apps/docs-portal/` (R1).
- **Proposed stories without documents**: R-170-4 requires a repository document for every
  story. Several Proposed stories have only backlog tickets. Either add a short public
  doc for each, or drop the story until one exists. Relaxing R-170-4 is not proposed (R3).
- **R-170-8 coverage**: AC-170-3 (jsdom + axe) cannot check colour contrast or 360 px
  reflow. A browser-based check could be added as a separate acceptance criterion (R2).

## Complexity Tracking

No constitution violations. Not applicable.
