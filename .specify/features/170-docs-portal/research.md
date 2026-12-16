# Research: docs-portal product story index

Phase 0 output. The technical context comes from the spec's **Stack** field and
**Design** section, checked against the existing `apps/docs-portal/` workspace. No
network lookups were made. The version facts come from the spec and from
`package.json` and `package-lock.json` in the repository.

## R1. Delivery path

- **Decision**: Deliver in `apps/docs-portal/`, the existing `@atlas/docs-portal` workspace.
- **Rationale**: R-170-1 requires an npm workspace. The root `package.json` declares
  `"workspaces": ["apps/*", "packages/*/*"]`. `apps/atlas-monorepo/docs-portal/` sits two
  levels deep, so it would not be a workspace. It would also duplicate the existing
  `@atlas/docs-portal` package name. `atlas-monorepo` is the repository's own name, so
  the spec path is almost certainly a typo.
- **Alternatives considered**: (a) Create `apps/atlas-monorepo/docs-portal/` and widen
  the workspace glob. Rejected: it changes root configuration for every project, which
  is outside this spec's single concern (G-8), and it leaves a duplicate app.
  (b) Stop until the spec is amended. Rejected for planning, because R-170-1 already
  decides the answer. Raised as a spec-owner follow-up in `plan.md`.

## R2. Accessibility check for AC-170-3

- **Decision**: Add `axe-core` as an **exact-pinned devDependency** of `@atlas/docs-portal`.
  In `DocsView.test.ts`, mount the app with Vue's own `createApp(App).use(router)` into
  a jsdom container. Navigate to `/docs`, run `axe.run(container)`, and assert there are
  zero violations for the `wcag2a`, `wcag2aa`, `wcag21aa` and `wcag22aa` tags.
  `color-contrast` is turned off in jsdom because jsdom has no layout or computed
  colour, so the rule cannot run reliably.
- **Rationale**: `axe-core` is already in `package-lock.json` as a transitive package,
  so the new dependency is small. It needs no extra test library. Mounting with
  `createApp` avoids adding `@vue/test-utils`. Being dev-only, it leaves the R-170-1
  runtime set (Vue and Vue Router) unchanged.
- **Alternatives considered**: `@vue/test-utils` + `vitest-axe`: two more dependencies
  for convenience only. A Playwright + `@axe-core/playwright` browser check: it would
  also cover contrast and 360 px reflow, but the AC asks for _component tests_, and it
  adds browser setup to this app. Kept as a spec-owner follow-up.
- **Known limit**: jsdom + axe does not prove colour contrast (1.4.3 / 1.4.11) or
  reflow at 360 px (1.4.10). Until a browser check exists, these are confirmed by a
  manual review in the PR, using the steps in `quickstart.md` (scenario 6).

## R3. Validating `source` against R-170-4

- **Decision**: Treat `source` as one or more repository-relative **file** paths,
  separated by `"; "`. In `stories.test.ts`, use Node `fs` to check that each path
  exists under the repository root (`../../` from the app) and is a file, not a
  directory. Ticket ids and backlog notes are not accepted as sources. Ticket ids
  belong in `tickets`.
- **Rationale**: R-170-4 says "a non-empty `source` naming a repository document". The
  current test checks only that the field is non-empty. About ten stories pass with
  values such as `"ATLAS-84 backlog"` or `"docs/components/"`. Checking for the file on
  disk also catches stale links when docs move.
- **Content consequence**: Proposed stories whose only evidence is a backlog ticket
  need either a public-safe repository document or removal. Which one is an editorial
  decision for the content owner, so it is raised in `plan.md`.
- **Alternatives considered**: A regex check only (`^[\w./-]+\.md$`). Rejected because
  it does not catch moved or deleted docs. Changing `source` to an array type.
  Rejected because R-170-3 fixes `source` as a single field. The `"; "` separator keeps
  it a string.

## R4. Where the snapshot date and coverage figures live

- **Decision**: Export `snapshot` from `stories.ts`. It holds `date` (ISO
  `YYYY-MM-DD`), `issuesReviewed`, `issuesCited` and `issuesUncited`. `DocsView.vue`
  formats the date and builds the "About this index" sentences from it. The README
  update steps point to `stories.ts` only.
- **Rationale**: R-170-3 puts content in `stories.ts`. Today the date ("5 December 2026")
  and the counts (231 / 161 / 70 / 24) are hard-coded in the template. The Risks table
  depends on the snapshot date being kept current, which is easier in one typed file.
  The story count can be computed, so it cannot drift.
- **Alternatives considered**: Leave them in `DocsView.vue`. Rejected: content split
  across two files, and counts that can silently disagree with the data.

## R5. Numbered `h2` per section (R-170-5)

- **Decision**: Put the section number inside the `h2`, as
  `<h2><span class="section-number">01</span> Foundations</h2>`. The current visual
  styling stays. The test asserts that each `h2` text starts with its two-digit number.
- **Rationale**: The number is now a sibling `span` outside the heading, so screen
  readers and the heading outline do not include it. `aria-hidden` is not used because
  the number is part of what the heading should say.

## R6. Routing and scroll (R-170-2)

- **Decision**: Keep the current router: `createWebHistory()`, `/` → `/docs`,
  `/:pathMatch(.*)*` → `/docs`, and `scrollBehavior` that returns `{ el: to.hash, top: 24 }`
  when a hash is present, otherwise `{ top: 0 }`. Extend `router.test.ts` to call
  `router.options.scrollBehavior` directly and check both return values. jsdom cannot
  measure real scrolling, so the test checks the function's result instead.
- **Rationale**: This already meets R-170-2. History mode depends on the host fallback
  that the spec assumes.
- **Alternatives considered**: Hash history. Rejected because it conflicts with
  in-page `#section` anchors.

## R7. Performance

- **Decision**: No numeric budget. "Fast" is met by design: one route, no fetches, no
  web fonts or images required, and only the Vue and Vue Router runtime dependencies.
  `vite build` output size is noted in the PR for review.
- **Rationale**: The spec sets no target. Inventing one would add scope.

## R8. Public-safety review (R-170-7)

- **Decision**: No automated scanner. Every content change goes through review against
  a checklist in the README: no private conversations, operational details,
  credentials, internal hostnames or private plan links. Shipped status must be
  backed by a repository document, not an issue title. R3's source check enforces the
  evidence part mechanically.
- **Alternatives considered**: A regex deny-list (hostnames, `@`, `key`). Rejected:
  noisy, easy to bypass, and it suggests coverage it does not have. The spec's
  mitigation is review.

## Toolchain best practices (from Stack)

- **Vue 3.5 / TS 7**: `<script setup lang="ts">`, strict `tsconfig`, `vue-tsc --noEmit`
  for `typecheck`. Annotate the content as `Section[]` rather than inferring it with
  `as const`, so that a mistyped field is reported at its location in `stories.ts`.
- **Vite 8**: The default `index.html` entry. No `base` override, because the host
  serves at the root.
- **Vitest 5 / jsdom 27**: The `test.environment: "jsdom"` setting already exists. The
  content test uses `node:fs` and `node:path`, which work in the jsdom environment.
  Each component test gets a fresh router through `router.push` plus `await router.isReady()`.
