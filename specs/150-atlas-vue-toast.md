# SPEC-150: atlas-vue Toast

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Assumes  | The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `createContext`, `useControllable`, `useTopLayer`, `createMachine` and `useMachine` from `@atlas-vue/composables`; `AtlasIcon` exported by the Icon family |
| Delivers | `src/components/Toast/`: `AtlasToastProvider`, `AtlasToastViewport`, `AtlasToastRoot`, `AtlasToastTitle`, `AtlasToastDescription`, `AtlasToastAction`, `AtlasToastClose`, `useToast`; each family exported from the root entry                                                                                                                                                                                                                                                                                                                                       |

## Context

A **toast** is a short notification that appears in a corner, such as
"Settings saved", and goes away by itself. Toasts must be announced to
screen-reader users without moving their focus, must give everyone enough
time to read them, and must not hide an action that only exists in the
toast.

## Goals

- `useToast().toast({...})` from anywhere under a provider.
- Timers that pause while the user is reading or the window is in the
  background.
- Polite announcements, and assertive ones for errors.

## Out of scope

- Modal confirmations.
- Persistent notification centres or inboxes.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                    |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-150-1 | `AtlasToastProvider` MUST hold the queue and take `duration` (default 5000 ms; `Infinity` keeps toasts open), `max` (default 5 visible) and `label` (locale key `toast.label`, "Notifications").                                               |
| R-150-2 | `useToast()` MUST return `toast({ title, description, variant, duration, action })`, which returns an id, and `dismiss(id)`. `action` is `{ label, altText?, onClick? }`. Calling it outside a provider MUST throw a clear error.              |
| R-150-3 | `AtlasToastViewport` MUST render a labelled region in the top layer, list visible toasts (default `ol` of `li` roots), and expose `toasts` to its slot. Toasts beyond `max` MUST wait in the queue.                                            |
| R-150-4 | `AtlasToastRoot` MUST take `variant` (`neutral`, `success`, `danger`; default `neutral`), `defaultOpen` (true), `duration` and `v-model:open`, and use a state machine (`open`, `closing`, `closed`) so exit animations finish before removal. |
| R-150-5 | Timers MUST pause while the viewport is hovered or holds focus, and while the window is blurred, and resume with the remaining time.                                                                                                           |
| R-150-6 | Each toast's text MUST be announced: `danger` through an assertive live region the viewport renders, other variants politely. Announcement MUST NOT move focus.                                                                                |
| R-150-7 | `AtlasToastAction` MUST require `altText`, which starts with its visible label and tells screen-reader users how else to reach the action. Action and Close MUST default `ignoreBusy` on.                                                      |
| R-150-8 | `AtlasToastClose` MUST render a `button` labelled by `label` (locale key `toast.closeLabel`, "Close") with an X icon by default. Escape on a focused toast MUST dismiss it.                                                                    |

## Design

**Files**

```
src/components/Toast/
├── index.ts     # exports parts, props types, variants
├── ToastProvider.vue  ToastViewport.vue  ToastRoot.vue  ToastTitle.vue
├── ToastDescription.vue  ToastAction.vue  ToastClose.vue
├── useToast.ts  # toast(), dismiss()
├── machine.ts   # open, closing, closed
├── toast.css    # @layer components { .atlas-toast { … } }
├── variants.ts  # cva(…)
├── messages.ts  # keys toast.*
└── tests/
```

**Usage**

```vue
<!-- App shell -->
<AtlasToastProvider><RouterView /><AtlasToastViewport /></AtlasToastProvider>
```

```ts
const { toast } = useToast();
toast({ title: "Saved", variant: "success" });
toast({
  title: "Upload failed",
  variant: "danger",
  duration: Infinity,
  action: {
    label: "Retry",
    altText: "Retry from the uploads page",
    onClick: retry,
  },
});
```

> **D-150-1** Danger toasts are assertive; the rest are polite. _Reason:_
> an error must interrupt; a success message must not.

> **D-150-2** An action must have another route (`altText`). _Reason:_ a
> toast can vanish before a keyboard or screen-reader user reaches it.

> **D-150-3** The viewport owns its own assertive region. _Reason:_ the
> shared announcer is polite only, and errors from toasts are the only
> assertive messages the library makes.

## Acceptance criteria

| ID       | Check                                                                                      | How it runs                                       |
| -------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------- |
| AC-150-1 | `toast()` shows a toast and returns an id; `dismiss(id)` removes it; more than `max` queue | `npm run test` in `packages/libs/atlas-vue/`      |
| AC-150-2 | A toast closes after `duration`; hover, focus and window blur pause the timer              | component tests with fake timers                  |
| AC-150-3 | Danger text goes to the assertive region, other variants to the polite one                 | component tests                                   |
| AC-150-4 | An action without `altText` fails type checking                                            | `npm run typecheck` in `packages/libs/atlas-vue/` |
| AC-150-5 | Accessibility checks pass for each variant, with and without an action                     | component tests with accessibility checks         |

## Risks

| Risk                                           | Mitigation                                                 |
| ---------------------------------------------- | ---------------------------------------------------------- |
| Toasts overused for errors that need attention | Docs point blocking errors to inline messages or a dialog. |
