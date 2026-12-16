# Quickstart: validate atlas-vue Toast

## Where this runs

Every command below runs on **GitHub-hosted Actions runners** only (constitution
G-1). Do not run them on local compute, a developer machine, the retired
`atlas-sandbox` VM, or the shared GKE cluster. If hosted Actions is unavailable,
queue or escalate.

## Prerequisites (check on the task branch before implementing)

- The family rules have landed: per-family `<family>.css`, `variants.ts`,
  `messages.ts`; `AtlasMessages`; the `domain-imports` lint rule.
- `jsdom` 27 and `axe-core` are pinned `atlas-vue` devDependencies, and the shared
  accessibility test helper exists.
- `AtlasIcon` is exported by the Icon family and supports `name="X"`.

If any is missing, stop and escalate (see [research.md](./research.md) R-0).

## Checks (hosted CI, from the repository root)

```sh
npm ci
npm run lint
npm run format:check
npm run test:lint-rules
npm run typecheck -w atlas-vue
npm run build -w atlas-vue
npm test -w atlas-vue
npm test -w atlas-vue -- src/tests/builder/bundleSize.test.ts src/tests/flags/bundleSize.test.ts
npm run lint:package -w atlas-vue
npm test -w @atlas/storybook-vue
```

Expected: all pass. Size tests must stay under the fixed caps; if not, report the
exact bytes to the owner and do not change the caps.

## Acceptance scenarios

Tests live in `packages/libs/atlas-vue/src/components/Toast/tests/` (see research
R-13 for the open owner question). DOM tests use `// @vitest-environment jsdom`.

| AC       | Scenario                                                                                        | Expected                                                              |
| -------- | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| AC-150-1 | Mount provider + viewport; call `toast({ title: "Saved" })`                                     | Returns a string id; one `li` with "Saved" appears.                   |
|          | `dismiss(id)`                                                                                   | Root goes `data-state="closing"` then is removed.                     |
|          | `max: 2`, call `toast()` three times                                                            | Two `li`s visible; after dismissing one, the third appears.           |
|          | Call `useToast()` without a provider                                                            | Throws "useToast() must be called inside <AtlasToastProvider>".       |
| AC-150-2 | Fake timers, `duration: 1000`; advance 1000 ms                                                  | Toast closes.                                                         |
|          | Advance 400 ms, `pointerenter` viewport, advance 5000 ms, `pointerleave`, advance 599 ms / 1 ms | Still open after 599 ms; closes after the last 1 ms.                  |
|          | Same with `focusin`/`focusout` on the viewport, and with `window` `blur`/`focus`                | Same remaining-time behaviour.                                        |
|          | `duration: Infinity`; advance 1 h                                                               | Still open.                                                           |
| AC-150-3 | `toast({ title: "Upload failed", variant: "danger" })`; run timers                              | Assertive region text = "Upload failed"; polite announcer unchanged.  |
|          | `variant: "success"` and `"neutral"`                                                            | Polite announcer gets the text; assertive region empty.               |
|          | Any variant                                                                                     | `document.activeElement` unchanged by the announcement.               |
| AC-150-4 | Type test: `<AtlasToastAction>` without `altText` under `// @ts-expect-error`                   | `npm run typecheck -w atlas-vue` passes (the error is expected).      |
| AC-150-5 | Accessibility helper on each variant, with and without an action, open state                    | No violations.                                                        |
| R-150-8  | Focus a toast, press Escape                                                                     | Toast closes. Close button has accessible name "Close" and an X icon. |
| R-150-7  | Action and Close inside a busy region                                                           | Still enabled (`ignoreBusy` default on).                              |

Contracts: [contracts/toast.md](./contracts/toast.md). States and transitions:
[data-model.md](./data-model.md).

## Manual check (Storybook; extra review aid, not an acceptance gate)

Acceptance comes only from the hosted-CI checks above (G-1).

1. Open the Toast story and trigger each variant.
2. With a screen reader, check that success is read politely, danger interrupts,
   and focus does not move.
3. Hover the viewport and confirm the countdown stops; move away and confirm it
   resumes.
4. Turn on reduced motion and confirm toasts appear and leave without animation.
