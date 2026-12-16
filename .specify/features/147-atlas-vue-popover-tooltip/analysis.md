## Specification Analysis Report

**Feature:** `147-atlas-vue-popover-tooltip`. Read-only analysis; no files were changed. `.specify/extensions.yml` does not exist, so no hooks ran.

| ID  | Category           | Severity | Location(s)                                                     | Summary                                                                                                                                                                                                                                                                                                                                                                                                        | Recommendation                                                                                                                                            |
| --- | ------------------ | -------- | --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| U1  | Underspecification | MEDIUM   | data-model.md:L67; tasks.md:L128, L137; research.md:L24         | `TooltipRootContext.touchInteraction` has a rule for being set ("set by touch `pointerdown`") but none for being cleared. research R-3 says it clears on the next non-touch pointer or key event, but neither data-model.md nor T024/T025 says so. If it is built as written, one tap stops keyboard focus from ever opening the tooltip at once, which breaks R-147-6 on hybrid devices. No test covers this. | Add the clearing rule to data-model.md and T024. Add a T018 case: touch `pointerdown`, then a key event, then focus opens at once.                        |
| A1  | Ambiguity          | MEDIUM   | spec.md:L47; tasks.md:L137; research.md:L44-47                  | R-147-6 says "pressing the trigger MUST close it". T025 and research R-5 only handle `pointerdown`, so pressing Enter or Space on a trigger whose tooltip opened on focus leaves it open. Research calls this "fine either way", which leaves the spec's MUST unresolved.                                                                                                                                      | Decide whether a keyboard press counts as "pressing". Then add or exclude keyboard handling in T025 and a test in T019.                                   |
| A2  | Ambiguity          | MEDIUM   | data-model.md:L69; tasks.md:L145                                | `openReason` is `'hover' \| 'focus' \| null`. A tooltip opened through `v-model:open` or `defaultOpen` has `open=true` with `openReason=null`, and T026 has no `data-state` mapping for that case. Also, a hover that skips the delay (0 ms) still maps to `delayed-open`.                                                                                                                                     | Define `data-state` for a controlled open (for example `instant-open`) and for a hover open that skipped the delay. Update T026 and T020.                 |
| I1  | Inconsistency      | MEDIUM   | data-model.md:L86; tasks.md:L129                                | data-model.md calls `onTooltipClose()` on every move "out of `open` or `grace`" into `closed`. T024 says "into or out of `open`". If an implementer treats `grace` as its own state, grace → closed (the usual hover-out path) would never start the skip timer, and AC-147-3's skip-delay case would fail.                                                                                                    | Reword T024 to match data-model.md: "every move from `open` or `grace` into `closed`".                                                                    |
| I2  | Inconsistency      | MEDIUM   | spec.md:L5                                                      | The spec header says `Status \| Draft`. The user, plan.md and tasks.md all treat it as the approved spec.                                                                                                                                                                                                                                                                                                      | Confirm approval with the spec owner before running `/speckit-implement`. The status can only change outside this feature folder; spec.md was not edited. |
| C1  | Coverage           | MEDIUM   | spec.md:L42; tasks.md:L95-115                                   | R-147-1 applies to both roots. T005 tests `defaultOpen` (read once), `v-model:open` and the custom `contentId` for Popover. No Tooltip test (T018–T020) covers `defaultOpen`, two-way `v-model:open`, or a passed `contentId`.                                                                                                                                                                                 | Add these Tooltip root cases to T020.                                                                                                                     |
| A3  | Ambiguity          | LOW      | data-model.md:L11, L94; tasks.md:L141; contracts/tooltip.md:L97 | The `DataState` type includes `'open'`, which the tooltip never uses on its content. The values of the tooltip _trigger's_ `data-state` are not defined anywhere.                                                                                                                                                                                                                                              | Give the tooltip trigger's `data-state` explicit values and split `DataState` into a popover type and a tooltip type.                                     |
| C2  | Coverage           | LOW      | spec.md:L42, L116; tasks.md:L61, L116                           | The browser tests only check that `side` flips. Neither `align` (default `center`, resolved `data-align`) nor the measured-positioning fallback from spec Risks is tested.                                                                                                                                                                                                                                     | Add an `align` assertion to T008/T021. Optionally note that the composable's own tests cover the fallback.                                                |
| I3  | Inconsistency      | LOW      | tasks.md:L56, L93                                               | The "must fail before … land" notes give T011–T017 and T022–T029. US1 implementation starts at T009, and T017/T030 are CI checks rather than code that lands.                                                                                                                                                                                                                                                  | Use T009–T016 and T022–T029.                                                                                                                              |
| I4  | Inconsistency      | LOW      | tasks.md:L52, L163                                              | T031 puts a Tooltip-dependent case in `popover.test.ts`, so the Popover test file now needs Tooltip code. US1's independent test says "No Tooltip code is needed".                                                                                                                                                                                                                                             | Put the stacked-overlay case in its own file, for example `Popover/tests/popover.stacked.test.ts`.                                                        |

### Coverage Summary

| Requirement Key                                                             | Has Task? | Task IDs                                | Notes                                                                                 |
| --------------------------------------------------------------------------- | --------- | --------------------------------------- | ------------------------------------------------------------------------------------- |
| R-147-1 (roots/content props, top layer, flip)                              | Yes       | T005, T008–T012, T018, T021, T024, T026 | Tooltip root props untested (C1); `align` untested (C2)                               |
| R-147-2 (popover trigger ARIA, disabled)                                    | Yes       | T005, T011                              |                                                                                       |
| R-147-3 (dialog role, label, focus, shadow root)                            | Yes       | T005, T007, T012                        |                                                                                       |
| R-147-4 (popover dismissal, focus return, Close `ignoreBusy`, slot)         | Yes       | T005, T010, T012, T013, T031            |                                                                                       |
| R-147-5 (provider delays, skip delay, root override/disabled)               | Yes       | T018, T023, T024                        |                                                                                       |
| R-147-6 (tooltip open/close, grace, touch)                                  | Yes       | T018, T019, T024–T026                   | A1, U1, I1                                                                            |
| R-147-7 (tooltip role, nothing focusable, `aria-describedby`, `ignoreBusy`) | Yes       | T020, T025, T026                        |                                                                                       |
| AC-147-1                                                                    | Yes       | T005                                    |                                                                                       |
| AC-147-2                                                                    | Yes       | T007                                    |                                                                                       |
| AC-147-3                                                                    | Yes       | T018                                    |                                                                                       |
| AC-147-4                                                                    | Yes       | T019                                    |                                                                                       |
| AC-147-5                                                                    | Yes       | T003, T008, T021                        | Depends on T003's browser project (escalates instead of adding a dependency, per G-7) |
| AC-147-6                                                                    | Yes       | T006, T020                              |                                                                                       |

### Constrained-Field Coverage

| Field (`Entity.field`)                         | Canonical Location     | Implementing Task IDs   | Coverage / Consistency Notes                                    |
| ---------------------------------------------- | ---------------------- | ----------------------- | --------------------------------------------------------------- |
| `PopoverRootContext.open`                      | data-model.md:L19      | T009, T010              | Consistent                                                      |
| `PopoverRootContext.contentId`                 | data-model.md:L20      | T009, T010, T012        | Consistent                                                      |
| `PopoverRootContext.triggerId`                 | data-model.md:L21      | T009, T010, T011        | Consistent                                                      |
| `PopoverRootContext.triggerEl`                 | data-model.md:L22      | T009, T011              | Consistent                                                      |
| `PopoverRootContext.contentEl`                 | data-model.md:L23      | T009, T012              | Consistent                                                      |
| `PopoverRootContext.isContentMounted`          | data-model.md:L24      | T009, T011, T012        | Consistent (`isPresent \|\| forceMount`)                        |
| `PopoverRootContext.setOpen` (+ `CloseReason`) | data-model.md:L25-27   | T009, T010, T013        | Consistent (focus returns for `escape` and `close-button` only) |
| `TooltipProviderContext.delayDuration`         | data-model.md:L49      | T022, T023              | Consistent                                                      |
| `TooltipProviderContext.skipDelayDuration`     | data-model.md:L50      | T022, T023              | Consistent                                                      |
| `TooltipProviderContext.isOpenDelayed`         | data-model.md:L51      | T022, T023, T024        | Consistent                                                      |
| `TooltipProviderContext.onTooltipOpen`         | data-model.md:L52      | T022, T023              | Consistent                                                      |
| `TooltipProviderContext.onTooltipClose`        | data-model.md:L53, L86 | T022, T023              | Call site wording in T024 is ambiguous (I1)                     |
| `TooltipRootContext.open`                      | data-model.md:L61      | T022, T024, T025        | Consistent                                                      |
| `TooltipRootContext.contentId`                 | data-model.md:L62      | T022, T024              | Consistent                                                      |
| `TooltipRootContext.delayDuration`             | data-model.md:L63      | T022, T024              | Consistent                                                      |
| `TooltipRootContext.disabled`                  | data-model.md:L64      | T022, T024              | Consistent                                                      |
| `TooltipRootContext.triggerEl` / `contentEl`   | data-model.md:L65      | T022, T025 / T022, T026 | Consistent                                                      |
| `TooltipRootContext.openTimer` / `graceTimer`  | data-model.md:L66      | T024                    | Consistent (grace 150 ms)                                       |
| `TooltipRootContext.touchInteraction`          | data-model.md:L67      | T024, T025              | No clearing rule (U1)                                           |
| `TooltipRootContext.suppressUntilLeave`        | data-model.md:L68      | T024, T025              | Consistent                                                      |
| `TooltipRootContext.openReason`                | data-model.md:L69      | T022, T024, T026        | `null`-while-open case is undefined (A2)                        |
| Shared `Side` / `Align` / `DataState`          | data-model.md:L9-11    | T009, T012, T022, T026  | `DataState` is ambiguous for the tooltip (A3)                   |

Every data-model.md field is cited explicitly by at least one implementing task. No unresolved citations.

### Constitution Alignment Issues

None. The plan's G-1–G-8 check holds against the tasks:

- **Hosted CI only (G-1):** every check runs on GitHub-hosted Actions (T017, T030, T034).
- **No new dependencies (G-7):** T003 escalates instead of adding one, and T033 checks the lockfile.
- **Fail closed (G-3):** a missing provider or root throws an error (T005, T020, T022).
- **Imports (G-6):** composables and Busy are used only through their published exports (T033).
- **Merging:** nothing in the tasks authorizes a merge.

### Unmapped Tasks

None. T001–T004 are setup and assumption checks, T032 covers spec Risks and D-147-1/2, and T033–T034 are constitution and acceptance gates.

### Metrics

- Total requirements: 13 (7 R + 6 AC)
- Total tasks: 34
- Coverage: 100% (13/13)
- Ambiguity count: 3 (A1–A3)
- Duplication count: 0
- Critical issues: 0

### Next Actions

- There are no CRITICAL or HIGH issues, so `/speckit-implement` can go ahead. Resolve U1, A1, A2 and I1 first: each can cause a wrong tooltip behaviour that the current tests won't catch.
- Edit `tasks.md` by hand for U1 (T024 and T018), I1 (T024), C1 (T020), C2 (T008/T021), I3 and I4. Edit `data-model.md` for U1, A2 and A3.
- A1 needs a decision from the spec owner on how to read R-147-6 ("pressing the trigger"), and I2 needs the approval status confirmed. Both are outside this folder, and spec.md must not be edited here.
