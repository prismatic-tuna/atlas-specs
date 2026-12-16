# SPEC-140: atlas-vue busy and disabled state

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Assumes  | The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` and `usePrimitiveElement` from `@atlas-vue/primitive`; `createContext`, `useDelayedFlag` and `useAnnouncer` from `@atlas-vue/composables` |
| Delivers | `src/components/Busy/`: `AtlasBusyScope`, `useBusyScope`, `useDisabledControl`, `provideDisabledScope`; each family exported from the root entry                                                                                                                                                                                                                                                                                                                                                                       |

## Context

Many controls must stop accepting input while work runs: a save button
while its request is in flight, every control in a form while it submits.
Two kinds of "not available" exist, and they behave differently:

- **Disabled** (hard): the control is off. Native controls get the
  `disabled` attribute, leave the tab order and are not submitted.
- **Busy** (soft): the control is waiting. It stays focusable and
  readable, keeps its value in the form, but ignores activation. It gets
  `aria-disabled="true"`.

A **busy scope** tracks promises and tells every control inside it that it
is busy. This spec owns both states, so every control family reads them the
same way through one composable.

## Goals

- One rule for disabled and busy that every control follows.
- Busy work announced to screen readers without flashing for short tasks.
- No family needs to know which ancestor made it busy or disabled.

## Out of scope

- Spinners and progress bars: the scope exposes state, it draws nothing.
- Forms and submission: a form uses this scope; it is not defined here.
- Individual controls: each control family calls `useDisabledControl`.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                                                                                                                |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-140-1 | `AtlasBusyScope` MUST take `busy`, `announce` (default on), `busyLabel` (default locale key `busy.loading`, "Loading"), `doneLabel` (default none), `showDelay` (default 150 ms) and `minDuration` (default 400 ms), and render through `AtlasPrimitive` (default `div`).                                                                                                  |
| R-140-2 | The scope MUST expose `{ busy, blocked, track }` to its default slot and to `useBusyScope()`. `busy` is this scope's own work; `blocked` is `busy` or any ancestor scope's `blocked`; `track(promise)` counts the promise until it settles and returns it unchanged.                                                                                                       |
| R-140-3 | The scope MUST set `aria-busy` and `data-busy` while busy, `data-state="busy"` or `"idle"`, and `data-loading` only after the delayed flag (`showDelay`, `minDuration`) turns on.                                                                                                                                                                                          |
| R-140-4 | When `announce` is on, the scope MUST announce `busyLabel` politely once the delayed flag turns on, and `doneLabel` (if given) when tracked work finishes without a rejection. Work shorter than `showDelay` MUST announce nothing.                                                                                                                                        |
| R-140-5 | `provideDisabledScope(disabled)` MUST let any ancestor (for example a form) mark descendants disabled. Nested scopes combine with OR.                                                                                                                                                                                                                                      |
| R-140-6 | `useDisabledControl(disabled, { as, type, required, busy, ignoreBusy })` MUST compute: **hard** = the control's own `disabled`, else the nearest disabled scope; **soft** = not hard, and either the control's own `busy` or (unless `ignoreBusy`) the busy scope's `blocked`. An explicit `disabled: false` MUST opt a control back in from an ancestor's disabled scope. |
| R-140-7 | For hard state, a native `button`, `fieldset`, `input`, `select` or `textarea` MUST get `disabled`; any other element MUST get `aria-disabled="true"` and `tabindex="-1"`. Both MUST set `data-disabled`.                                                                                                                                                                  |
| R-140-8 | For soft state, the control MUST keep focus and its form value, get `aria-disabled="true"` and `data-busy`, and ignore activation: click, Enter and Space on click-like controls; typing and paste on text controls; opening the picker on `select`, `range` and `color`; arrow keys on radios.                                                                            |
| R-140-9 | `useDisabledControl` MUST read the rendered element after mount and update, so its result is right when `as`, `asChild` or the child element changes.                                                                                                                                                                                                                      |

## Design

**Files**

```
src/components/Busy/
├── index.ts               # exports parts, props types
├── BusyScope.vue
├── useBusyScope.ts        # busy scope context
├── disabledScope.ts       # provideDisabledScope
├── useDisabledControl.ts  # hard and soft disabled state
├── busy.css               # @layer components { .atlas-busy { … } }
├── messages.ts            # keys busy.*
└── tests/
```

**Usage**

```vue
<AtlasBusyScope v-slot="{ blocked, track }" done-label="Saved">
  <AtlasButton @click="track(save())">Save</AtlasButton>
  <AtlasButton ignore-busy @click="cancel">Cancel</AtlasButton>
</AtlasBusyScope>
```

```ts
// Inside a control family
const { controlAttrs, onActivate, hard, soft } = useDisabledControl(
  () => props.disabled,
  {
    as: () => props.as,
    busy: () => props.loading,
    ignoreBusy: () => props.ignoreBusy,
  },
);
```

> **D-140-1** Busy controls use `aria-disabled`, not `disabled`. _Reason:_
> a natively disabled control loses focus mid-task, drops out of form data
> and hides its label from some screen readers. Rejected: native `disabled`
> for both states.

> **D-140-2** The disabled scope is a separate context from the busy scope.
> _Reason:_ a form provides both, but a fieldset-like wrapper may only
> disable; keeping them apart also means this family never imports a form
> family.

> **D-140-3** Busy is shown and announced only after a delay and kept for a
> minimum time. _Reason:_ fast work should not flash or chatter; slow work
> should not flicker.

## Acceptance criteria

| ID       | Check                                                                                                                                                | How it runs                                  |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| AC-140-1 | A tracked promise sets `busy` and `aria-busy`; a child scope reports `blocked` while its parent is busy                                              | `npm run test` in `packages/libs/atlas-vue/` |
| AC-140-2 | Work shorter than `showDelay` never sets `data-loading` or announces; longer work announces `busyLabel` once and `doneLabel` on success only         | component tests with fake timers             |
| AC-140-3 | A hard-disabled `button` gets `disabled`; a hard-disabled `a` gets `aria-disabled` and `tabindex="-1"`                                               | component tests                              |
| AC-140-4 | A soft-blocked button stays focusable and ignores click, Enter and Space; a soft-blocked text input ignores typing but keeps its value in `FormData` | component tests                              |
| AC-140-5 | `ignoreBusy` and `disabled: false` each opt a control out as described                                                                               | component tests                              |
| AC-140-6 | Accessibility checks pass for idle, busy and disabled states                                                                                         | component tests with accessibility checks    |

## Risks

| Risk                                                     | Mitigation                                                  |
| -------------------------------------------------------- | ----------------------------------------------------------- |
| A control family forgets to block activation while soft  | Every control family's tests include the soft-blocked case. |
| A cancel button is blocked by the scope it should cancel | `ignoreBusy` exists, and close/cancel parts default it on.  |
