---
description: "Task list for SPEC-111 atlas-vue theme tokens"
---

# Tasks: atlas-vue theme tokens

**Input**: Design documents from `.specify/features/111-atlas-vue-theme-tokens/`
(`spec.md` is a read-only symlink to `specs/111-atlas-vue-theme-tokens.md`; never edit it)

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/tokens-css.md,
contracts/tailwind-bridge.md, quickstart.md

**Tests**: Included. The spec's acceptance criteria AC-111-1…AC-111-4 each name an
automated test, so test tasks are part of every story and are written (or repointed)
before the implementation they cover.

**Organization**: The spec has no formal user stories. The stories below are derived from
its three Goals, in the order the Goals are listed, and each maps to specific
requirements and acceptance criteria.

**Where checks run (constitution G-1, root `AGENTS.md`)**: every "run" or "verify" step
below means a GitHub-hosted Actions job on the PR head. Never run builds, tests or checks
on a developer machine, agent compute, the retired `atlas-sandbox` VM or the shared GKE
cluster. If hosted Actions is unavailable, queue or escalate. The line in
`packages/libs/atlas-vue/AGENTS.md` saying "CI is currently disabled; these local checks
are the gate" is superseded (research R9); do not follow it and do not fix it here.

**Open owner decisions**: research R1 (`#fff` branding-reference exemption from `oklch()`)
and R2 (2xs line-height `0.875rem`) were flagged in plan.md for owner confirmation before
this step and are **not yet recorded as confirmed**. The tasks that implement them (T012,
T013) are isolated so either can be reverted alone. Do not merge until the owner has
confirmed both (T026).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: User story the task belongs to (US1, US2, US3)
- Paths are relative to the repository root. `PKG` = `packages/libs/atlas-vue`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the baseline the plan relies on. No new dependencies (G-7).

- [ ] T001 Confirm, by reading only, that `tailwindcss`, `@tailwindcss/vite`, `@tailwindcss/node` and `@atlas/pure-utils` are already declared in `packages/libs/atlas-vue/package.json`, and that `brandingTokens` and `brandingReferences` are exported from `packages/utils/pure-utils/src/branding.ts`; if any is missing, stop and escalate instead of adding a dependency or touching the lockfile
- [ ] T002 Record the current token inventory from the `@layer theme { :root, :host { … } }` block in `packages/libs/atlas-vue/src/styles/atlas-vue.css` (lines 1–89 today: ~60 `--atlas-color-*`, `--atlas-radius-pill`, `--atlas-text-2xs` + line-height, `--atlas-indicator-ring-width`, `--animate-atlas-pulse`, `--animate-atlas-spin`) as the checklist for the move in T003–T005, so no declaration is lost

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Pure, value-preserving refactor: tokens move into `tokens.css` and are still
shipped in `atlas-vue/style.css`. No token value changes in this phase.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T003 Create `packages/libs/atlas-vue/src/styles/tokens.css` whose first statement is `@layer theme, base, components, utilities;`, followed by a single `@layer theme { :root, :host { … } }` block containing every `--atlas-color-*`, `--atlas-radius-*` and `--atlas-text-*` declaration from T002, copied verbatim (research R3, R4; data-model.md `Token.scope`; contracts/tokens-css.md guarantees 1–2)
- [ ] T004 In `packages/libs/atlas-vue/src/styles/atlas-vue.css`, move `--atlas-indicator-ring-width: 2px` out of the theme block onto the Indicator family's own rule (the block that reads it, around line 2521) as a family-scoped custom property, and move `--animate-atlas-pulse` / `--animate-atlas-spin` into a `@layer theme { :root, :host { … } }` block placed directly above `@keyframes atlas-pulse` / `@keyframes atlas-spin`, keeping their values and layer unchanged (research R4; data-model.md "Moves out of the token set")
- [ ] T005 In `packages/libs/atlas-vue/src/styles/atlas-vue.css`, delete the leading `@layer theme, base, components, utilities;` statement and the original token theme block, and make `@import "./tokens.css";` the first line, keeping `@reference "tailwindcss/theme.css";` and all component layers as they are; leave `package.json` exports, `vite.config.ts` and `files` unchanged (depends on T003, T004; research R3)
- [ ] T006 [P] Repoint the CSS input of `packages/libs/atlas-vue/src/tests/styles/branding.test.ts` from `atlas-vue.css` to `tokens.css` with no other behaviour change, reading via `readFileSync` with no existence guard (research R8)
- [ ] T007 [P] Repoint `packages/libs/atlas-vue/src/tests/styles/logicalProperties.test.ts` so it scans `tokens.css` in addition to `atlas-vue.css`, keeping the existing positioning-engine exemption for `atlas-vue.css` only
- [ ] T008 [P] Update `packages/libs/atlas-vue/src/tests/styles/themeOrder.test.ts` so its existing "declares no Tailwind theme variables" check and `--spacing` order cases compile `atlas-vue.css` (which now inlines `tokens.css`) through `@tailwindcss/node` (research R7)
- [ ] T009 Verify the refactor on hosted Actions: the three tests in `packages/libs/atlas-vue/src/tests/styles/` pass and `npm run build -w atlas-vue` produces `dist/atlas-vue.css` that begins with the layer statement and contains `--atlas-color-bg-fill-primary-default` inside `@layer theme` (quickstart scenario 5)

**Checkpoint**: Tokens live in `tokens.css`, `atlas-vue/style.css` output is equivalent,
existing tests green. User stories can now begin.

---

## Phase 3: User Story 1 - One standards-conformant token set every component reads (Priority: P1) 🎯 MVP

**Goal**: `tokens.css` is the single, well-formed source of `--atlas-*` tokens: correct
naming and categories, `oklch()` colours, paired line-heights, logical properties only,
and the missing `--atlas-z-popover` declared (Goal 1; R-111-1, R-111-2, R-111-3, R-111-7,
R-111-8; AC-111-3; token-side checks of quickstart scenario 4).

**Independent Test**: On hosted Actions, `logicalProperties.test.ts` and the token-side
`describe` of `tokenCrossCheck.test.ts` pass, and deliberately adding a `#000` colour, a
`--atlas-foo-bar` name, or a size without a line-height to `tokens.css` makes them fail.

### Tests for User Story 1 ⚠️

> Write these first and confirm on hosted Actions that they FAIL against the Phase 2 state
> (non-`oklch()` colours, missing `--atlas-z-popover`) before T012–T014.

- [ ] T010 [US1] Create `packages/libs/atlas-vue/src/tests/styles/tokenCrossCheck.test.ts` with a "tokens.css" `describe` that parses `tokens.css` (via `readFileSync`, no existence guard) and has one `it` per rule: (a) every declaration sits inside `@layer theme` on `:root, :host` (contracts/tokens-css.md guarantee 2); (b) every name matches the grammar for data-model.md `Token.name`, `Token.category`, `Token.role`, `Token.variant` and `Token.state`; (c) each name is declared exactly once (data-model.md `Token.name`); (d) values satisfy data-model.md `Token.value`, with the colour exemption set derived at run time from `brandingReferences` (data-model.md `BrandingReference`) rather than hard-coded; (e) size/line-height pairing in both directions per data-model.md `LineHeightPair.size` and `LineHeightPair.lineHeight`; (f) no `!important` (D-111-2); (g) no Tailwind theme variables per contracts/tokens-css.md guarantee 7. An empty or token-less `tokens.css` MUST fail, not pass (G-3)
- [ ] T011 [P] [US1] Assert in `packages/libs/atlas-vue/src/tests/styles/logicalProperties.test.ts` that no physical property (`left`, `right`, `margin-left`, `padding-right`, `border-left*`, `inset-left`, …) appears in `tokens.css`, with no exemption for that file (R-111-7, AC-111-3)

### Implementation for User Story 1

- [ ] T012 [US1] In `packages/libs/atlas-vue/src/styles/tokens.css`, convert every colour value to `oklch()` or `color-mix()` over `oklch()`/`var(--atlas-…)` operands per data-model.md `Token.value`: `--atlas-color-icon-inverse-default` → `oklch(100% 0 0)`, and the four `color-mix(in oklab, #fff|#000 N%, transparent)` mixes (surface-inverse-hover, border-inverse-secondary, shadow-tertiary, shadow-secondary) → equivalent `oklch(… / N%)` values; keep the two `brandingReferences` pairs (`--atlas-color-text-inverse-default: #fff;`, `--atlas-color-bg-surface-primary-default: #fff;`) verbatim per data-model.md `BrandingReference`. **Pending owner confirmation of research R1**; keep this change self-contained so the exemption can be reverted in one edit
- [ ] T013 [US1] In `packages/libs/atlas-vue/src/styles/tokens.css`, set `--atlas-text-2xs--line-height` to the spec Design value `0.875rem` (data-model.md `LineHeightPair.lineHeight`; research R2). **Pending owner confirmation of R2**: this visibly tightens the Indicator badge text; keep it a single-line change so it can be reverted alone (depends on T012, same file)
- [ ] T014 [US1] In `packages/libs/atlas-vue/src/styles/tokens.css`, declare `--atlas-z-popover: 50;` (data-model.md `Token.category`, `Token.value`, `Token.scope`; research R4). Leave the existing `var(--atlas-z-popover, 50)` fallback in `atlas-vue.css` untouched, since component styles are out of scope (depends on T013, same file)
- [ ] T015 [US1] Verify on hosted Actions that `packages/libs/atlas-vue/src/tests/styles/tokenCrossCheck.test.ts` (tokens.css `describe`) and `logicalProperties.test.ts` pass, and that `branding.test.ts` still passes after the colour conversion (quickstart scenarios 3–4)

**Checkpoint**: `tokens.css` is conformant on its own. This is the MVP.

---

## Phase 4: User Story 2 - Tenants rebrand by overriding tokens, never component CSS (Priority: P2)

**Goal**: Every branding token and reference that tenant branding overrides is provably
declared in the shipped CSS, and overrides need no `!important` (Goal 2; R-111-2,
R-111-4; AC-111-1; contracts/tokens-css.md guarantee 4 and "Overriding").

**Independent Test**: On hosted Actions, `branding.test.ts` passes, and removing any
`brandingTokens` key or altering any `brandingReferences` value in `tokens.css` makes it
fail. Depends only on Phase 2 (all branding tokens arrive with the move in T003).

### Tests for User Story 2 ⚠️

- [ ] T016 [US2] Rework `packages/libs/atlas-vue/src/tests/styles/branding.test.ts` to compile `tokens.css` with `@tailwindcss/node` and assert on the compiled output (research R8): every key of `brandingTokens` is declared (data-model.md `BrandingToken`), and every `brandingReferences` pair appears verbatim as `name: value;` (data-model.md `BrandingReference`); an empty `brandingTokens` or `brandingReferences`, or an empty compile output, MUST fail (G-3)
- [ ] T017 [US2] Add a case to `packages/libs/atlas-vue/src/tests/styles/branding.test.ts` asserting that in the compiled output all branding declarations sit inside `@layer theme` and that the layer-order statement `@layer theme, base, components, utilities;` precedes them, so a tenant rule in `@layer base` or unlayered wins without `!important` (R-111-2, D-111-2; contracts/tokens-css.md guarantees 1–2)

### Implementation for User Story 2

- [ ] T018 [US2] If T016/T017 report any missing `brandingTokens` key or non-verbatim `brandingReferences` pair, declare or correct it in `packages/libs/atlas-vue/src/styles/tokens.css` (data-model.md `BrandingToken`, `BrandingReference`, `Token.name`); never rename an existing token and never edit `packages/utils/pure-utils/src/branding.ts` (G-6, research R5). If nothing is missing, mark done with no change
- [ ] T019 [US2] Verify on hosted Actions that `packages/libs/atlas-vue/src/tests/styles/branding.test.ts` passes (quickstart scenario 1)

**Checkpoint**: Tenant branding contract is enforced by AC-111-1.

---

## Phase 5: User Story 3 - Tailwind v4 apps get matching utilities without duplicated values (Priority: P3)

**Goal**: `tailwind.css` is a values-free `@theme inline` bridge covering every bridgeable
token (colour, radius, text + line-height), every alias resolves to a declared token, and
neither stylesheet changes an app's own Tailwind theme in either import order (Goal 3;
R-111-5, R-111-6; AC-111-2, AC-111-4; contracts/tailwind-bridge.md).

**Independent Test**: On hosted Actions, `themeOrder.test.ts` and the bridge `describe` of
`tokenCrossCheck.test.ts` pass; an app theme with `--spacing: 0.3rem` keeps `0.3rem` in
both orders; `bg-atlas-bg-fill-primary-default`, `rounded-atlas-pill` and `text-atlas-2xs`
compile to `var(--atlas-…)`.

### Tests for User Story 3 ⚠️

> Write these first and confirm they FAIL (radius/text aliases missing) before T023.

- [ ] T020 [US3] Add a "tailwind.css bridge" `describe` to `packages/libs/atlas-vue/src/tests/styles/tokenCrossCheck.test.ts` with one `it` per rule: (a) the file is a single `@theme inline { … }` block with no other rules (contracts/tailwind-bridge.md guarantee 1); (b) names follow data-model.md `BridgeAlias.name`; (c) every value follows data-model.md `BridgeAlias.value`, i.e. no literal ever; (d) every alias target is declared in `tokens.css` per data-model.md `BridgeAlias.target` (AC-111-4); (e) every `color`, `radius` and `text` token in `tokens.css` has an alias and no `--atlas-z-*` token does (research R6); (f) compiling a probe that uses `bg-atlas-bg-fill-primary-default`, `rounded-atlas-pill` and `text-atlas-2xs` with `@tailwindcss/node` emits `var(--atlas-…)` values. An empty bridge MUST fail (G-3) (depends on T010, same file)
- [ ] T021 [P] [US3] Extend `packages/libs/atlas-vue/src/tests/styles/themeOrder.test.ts` with cases that compile an app theme containing `--spacing: 0.3rem` together with `@import "atlas-vue/tailwind.css"` (via `base`) and, separately, with atlas-vue's `style.css` source, each in both import orders, asserting `0.3rem` is the only `--spacing` value (R-111-6, AC-111-2; research R7)
- [ ] T022 [P] [US3] Extend `packages/libs/atlas-vue/src/tests/styles/logicalProperties.test.ts` to also scan `tailwind.css` with no exemption (R-111-7; quickstart scenario 3)

### Implementation for User Story 3

- [ ] T023 [US3] Extend the `@theme inline` block in `packages/libs/atlas-vue/src/styles/tailwind.css` so it aliases every `--atlas-color-X` as `--color-atlas-X`, every `--atlas-radius-X` as `--radius-atlas-X`, and every `--atlas-text-X` / `--atlas-text-X--line-height` as `--text-atlas-X` / `--text-atlas-X--line-height`, each conforming to data-model.md `BridgeAlias.name`, `BridgeAlias.value` and `BridgeAlias.target`; add no `--atlas-z-*` aliases and no literal values (R-111-5; research R6). Note: `--atlas-z-popover` (T014) is intentionally unbridged; apps use `z-(--atlas-z-popover)`
- [ ] T024 [US3] Verify on hosted Actions that `packages/libs/atlas-vue/src/tests/styles/themeOrder.test.ts`, `tokenCrossCheck.test.ts` and `logicalProperties.test.ts` pass (quickstart scenarios 2–4)

**Checkpoint**: All three stories are independently verified.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Release-level verification and review hand-off

- [ ] T025 Verify on hosted Actions, from the repo root, quickstart scenarios 5–7: `npm run build -w atlas-vue` (layer statement first in `packages/libs/atlas-vue/dist/atlas-vue.css`, tokens inside `@layer theme`), `npm run lint:package -w atlas-vue` (exports unchanged), and the full "Build and test" gate list in `packages/libs/atlas-vue/AGENTS.md` (bundle-size caps unchanged since no JS changed). Confirm by reading that `packages/libs/atlas-vue/package.json` and `vite.config.ts` are unchanged
- [ ] T026 Draft the PR description for `packages/libs/atlas-vue/src/styles/tokens.css` and related changes so it calls out for explicit owner decision: (1) the `#fff` branding-reference exemption (research R1, T012), (2) the 2xs line-height change `1rem` → `0.875rem` visible in the Indicator badge (research R2, T013), (3) the newly declared `--atlas-z-popover: 50` (T014), (4) the three declarations moved out of the token set (T004), (5) the stale "CI is currently disabled" line in `packages/libs/atlas-vue/AGENTS.md` as a separate follow-up. The PR must not be merged until the owner confirms (1) and (2), gives explicit merge authorisation, and all review, spend and deployment gates pass (G-5); a merged PR is not approval to deploy

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies
- **Foundational (Phase 2)**: Depends on Setup; BLOCKS all user stories
- **US1 (Phase 3)**, **US2 (Phase 4)**, **US3 (Phase 5)**: Each depends only on Phase 2
- **Polish (Phase 6)**: Depends on all three stories

### User Story Dependencies

- **US1 (P1)**: After Phase 2. No dependency on other stories.
- **US2 (P2)**: After Phase 2. Independently testable: branding tokens arrive with the T003
  move. Shares `tokens.css` with US1; T018 (if it changes anything) must not be edited
  concurrently with T012–T014. US1's colour conversion (T012) must preserve the
  `brandingReferences` pairs, which T016 then enforces.
- **US3 (P3)**: After Phase 2. T020 shares `tokenCrossCheck.test.ts` with T010 (US1), so
  T020 runs after T010. The T020(e) coverage check reads whatever tokens exist, so it does
  not need T012–T014.

### Within Each Story

- Tests are written first and confirmed failing on hosted Actions, then implementation.
- Tasks touching the same file run sequentially: `tokens.css` (T003 → T012 → T013 → T014 → T018),
  `atlas-vue.css` (T004 → T005), `tokenCrossCheck.test.ts` (T010 → T020),
  `logicalProperties.test.ts` (T007 → T011 → T022), `branding.test.ts` (T006 → T016 → T017),
  `themeOrder.test.ts` (T008 → T021).

### Parallel Opportunities

- Phase 2: T006, T007 and T008 run in parallel (three different test files), alongside T003.
- US1: T011 runs in parallel with T010.
- US3: T021 and T022 run in parallel with each other and, once T010 exists, with T020.
- Across stories after Phase 2: US2's test work (T016–T017) can proceed in parallel with
  US1's tests (T010–T011) and US3's T021.

---

## Parallel Example: Phase 2 and User Story 3

```bash
# Phase 2, after T003 is in place:
Task: "T006 Repoint branding.test.ts to tokens.css"
Task: "T007 Add tokens.css to logicalProperties.test.ts scan"
Task: "T008 Compile atlas-vue.css in themeOrder.test.ts"

# User Story 3 tests:
Task: "T021 --spacing: 0.3rem both-order cases in themeOrder.test.ts"
Task: "T022 Scan tailwind.css in logicalProperties.test.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1: Setup (T001–T002)
2. Phase 2: Foundational move (T003–T009), verified on hosted Actions
3. Phase 3: US1 (T010–T015)
4. **STOP and VALIDATE** on hosted Actions; owner reviews R1/R2

### Incremental Delivery

1. Setup + Foundational → value-preserving refactor, existing tests green
2. US1 → conformant `tokens.css` (MVP)
3. US2 → branding contract enforced (AC-111-1)
4. US3 → full Tailwind bridge and theme-order guarantees (AC-111-2, AC-111-4)
5. Polish → build, package lint, full gate list, PR hand-off for owner decisions

---

## Notes

- Never edit `.specify/features/111-atlas-vue-theme-tokens/spec.md` (read-only symlink).
- Component styles, keyframes and dark mode are out of scope (G-8); T004 only relocates
  declarations and does not redesign them.
- Tests fail closed: missing files, empty inputs and unresolved references are failures (G-3).
- No dependency, lockfile, export-map or Vite-config changes (G-7, research R3).
- This task list grants no merge or deploy authority.
