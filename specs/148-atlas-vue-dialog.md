# SPEC-148: atlas-vue Dialog

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Assumes  | The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `createContext`, `useAtlasId`, `useControllable`, `useTopLayer`, `createMachine` and `useMachine` from `@atlas-vue/composables`; `useDisabledControl` exported by the Busy family |
| Delivers | `src/components/Dialog/`: `AtlasDialogRoot`, `AtlasDialogTrigger`, `AtlasDialogContent`, `AtlasDialogClose`; each family exported from the root entry                                                                                                                                                                                                                                                                                                                                                                                                                                       |

## Context

A **dialog** is a modal window: while it is open, the rest of the page is
inert and focus stays inside. It is built on the native `<dialog>` element
and `showModal()`, which give inertness, focus trapping, the top layer and
Escape handling from the browser. A dialog can also slide in from one edge
as a **drawer**.

## Goals

- A modal that uses the platform, not a JavaScript focus trap.
- Predictable open, closing and closed states, so exit animations finish
  before the element is removed.
- Focus returned to the trigger on close.

## Out of scope

- Non-modal anchored content.
- Alert-dialog confirmation helpers.

## Requirements

| ID      | Requirement                                                                                                                                                                                              |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-148-1 | `AtlasDialogRoot` MUST take `defaultOpen` (false, read once) and `contentId` (generated), and support `v-model:open`.                                                                                    |
| R-148-2 | `AtlasDialogTrigger` MUST render a `button` with `aria-haspopup="dialog"`, `aria-expanded` and `aria-controls`.                                                                                          |
| R-148-3 | `AtlasDialogContent` MUST render a native `dialog` (also when `as` or `asChild` is used) and open it with `showModal()`. A rendered element that is not a `dialog` MUST warn once in development.        |
| R-148-4 | Content MUST take `side` (`start` or `end`) to render a drawer from that inline edge. `left` and `right` MAY be accepted as deprecated aliases that warn once.                                           |
| R-148-5 | Escape and a press on the backdrop MUST request close; the request MUST go through the open model so a controlled parent can refuse it.                                                                  |
| R-148-6 | The open state MUST be a state machine (`closed`, `open`, `closing`): `data-state` reflects it and the element is closed with `close()` only after exit animations end, or at once under reduced motion. |
| R-148-7 | On close, focus MUST return to the trigger when focus was inside the dialog or on the document body; otherwise it MUST stay where the user moved it.                                                     |
| R-148-8 | `AtlasDialogClose` MUST render a `button` that closes the dialog, with `ignoreBusy` on by default.                                                                                                       |
| R-148-9 | Content MUST have an accessible name; without `aria-label` or `aria-labelledby` it MUST warn once in development.                                                                                        |

## Design

**Files**

```
src/components/Dialog/
├── index.ts    # exports parts, props types
├── DialogRoot.vue  DialogTrigger.vue  DialogContent.vue  DialogClose.vue
├── machine.ts  # closed, open, closing
├── dialog.css  # @layer components { .atlas-dialog { … } }
└── tests/
```

**States**

```mermaid
stateDiagram-v2
  [*] --> closed
  closed --> open: open
  open --> closing: request close
  closing --> closed: animation end
  closing --> open: open
```

**Usage**

```vue
<AtlasDialogRoot v-model:open="open">
  <AtlasDialogTrigger>Invite</AtlasDialogTrigger>
  <AtlasDialogContent aria-labelledby="invite-title" side="end">
    <h2 id="invite-title">Invite a teammate</h2>
    …
    <AtlasDialogClose>Cancel</AtlasDialogClose>
  </AtlasDialogContent>
</AtlasDialogRoot>
```

> **D-148-1** Native `<dialog>` with `showModal()`. _Reason:_ the browser
> provides inertness, focus containment, the top layer and Escape.
> Rejected: a `div` with a JavaScript focus trap.

> **D-148-2** Drawer sides are logical (`start`, `end`). _Reason:_ a drawer
> must open from the correct edge in right-to-left layouts.

## Acceptance criteria

| ID       | Check                                                                                                                    | How it runs                                  |
| -------- | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------- |
| AC-148-1 | Opening calls `showModal()`; Escape and a backdrop press close it unless a controlled parent refuses                     | `npm run test` in `packages/libs/atlas-vue/` |
| AC-148-2 | `data-state` passes through `closing` and the element closes after the animation; under reduced motion it closes at once | component tests                              |
| AC-148-3 | Focus returns to the trigger after close from inside the dialog                                                          | browser tests in `packages/libs/atlas-vue/`  |
| AC-148-4 | A non-`dialog` content element and a missing accessible name each warn once                                              | component tests                              |
| AC-148-5 | Accessibility checks pass for open dialog and open drawer                                                                | component tests with accessibility checks    |

## Risks

| Risk                                                          | Mitigation                                  |
| ------------------------------------------------------------- | ------------------------------------------- |
| An app replaces the element with `asChild` and loses modality | The non-`dialog` warning names the problem. |
