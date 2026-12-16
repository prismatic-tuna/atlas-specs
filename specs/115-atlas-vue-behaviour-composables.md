# SPEC-115: atlas-vue behaviour composables

| Field    | Value                                                                                                                                                                                                                                                                                                                                                        |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                        |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                     |
| Assumes  | The `atlas-vue` package builds; `vue` available                                                                                                                                                                                                                                                                                                              |
| Delivers | `src/composables/`: `createContext`, `useAtlasId`, `useControllable`, `useControllableProp`, `useCollection`, `useRovingFocus`, `usePresence`, `useTopLayer`, `useDismiss`, `usePosition`, `useAnchoredLayer`, `useDelayedFlag`, `useAnnouncer`, `createMachine`, `useMachine`, `restoreNativeChecked`, `restoreNativeValue`; alias `@atlas-vue/composables` |

## Context

Interactive components share a small set of behaviours: open and close,
close on Escape or a click outside, move focus with the arrow keys, float a
panel next to its trigger, delay a spinner so it doesn't flicker, tell
screen-reader users that something changed. A Vue **composable** is a
function that packages one such behaviour so any component can reuse it.

This spec defines the generic composables, the ones that know nothing about
any particular component, form or text. They are what make the later
interactive components (menus, dialogs, tooltips, tabs) consistent.

## Goals

- Each behaviour written and tested once.
- Composables that know nothing about specific components.
- Behaviour that meets keyboard and screen-reader expectations.

## Out of scope

- Behaviour tied to one feature: busy state, form fields, disabled controls,
  toasts. Each belongs to its component family.
- Rendering: composables return state, refs and attributes, never markup.

## Requirements

| ID       | Requirement                                                                                                                                                                                                                                                                                                                                                                                                |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-115-1  | `createContext<T>(providerName)` MUST return `[inject, provide, injectOptional]` for a fresh injection key. `inject()` outside the provider MUST throw `Use this part inside <providerName>: context missing`.                                                                                                                                                                                             |
| R-115-2  | `useAtlasId(part)` MUST return `atlas-<part>-<id>`, using Vue's `useId()` so server and client ids match.                                                                                                                                                                                                                                                                                                  |
| R-115-3  | `useControllable(model, initial)` and `useControllableProp(get, initial, emit)` MUST support both controlled use (the parent owns the value) and uncontrolled use (the component keeps its own copy), and always emit changes.                                                                                                                                                                             |
| R-115-4  | `useCollection()` MUST let items register `{ id, element, disabled }` and return them in document order, optionally without disabled items.                                                                                                                                                                                                                                                                |
| R-115-5  | `useRovingFocus` MUST move focus between collection items with the arrow keys for the given orientation, swap left and right in right-to-left text, support `Home` and `End`, optionally wrap at the ends, and skip disabled items.                                                                                                                                                                        |
| R-115-6  | `usePresence(open, getContent)` MUST keep content mounted after `open` becomes `false` until its exit animation ends, and unmount at once when there is no animation.                                                                                                                                                                                                                                      |
| R-115-7  | `useTopLayer()` MUST keep one stack of open layers for the page, report which layer is on top, and give the topmost element as a host for portalled content. `resetTopLayer()` MUST clear it, for tests.                                                                                                                                                                                                   |
| R-115-8  | `useDismiss(open, getContent, getTrigger, { dismiss, focusOutside? })` MUST call `dismiss` on `Escape` (unless already handled), on a pointer press outside content and trigger, and, if `focusOutside`, on focus moving outside. Only the top layer MUST react.                                                                                                                                           |
| R-115-9  | `usePosition` MUST place floating content on a `side` (`top`, `right`, `bottom`, `left`) with an `align` (`start`, `center`, `end`), flip to the opposite side when there is no room, and honour right-to-left text. It MUST use CSS anchor positioning where the browser supports it and a JavaScript fallback otherwise, writing `--atlas-position-x` and `--atlas-position-y`. `setPositionEngine("css" | "js")` MUST force an engine, for tests. |
| R-115-10 | `useAnchoredLayer` MUST combine presence and position and return `data-state` (`open` or `closed`), `data-side` and `data-align` attributes for styling.                                                                                                                                                                                                                                                   |
| R-115-11 | `useDelayedFlag(source, { delay = 150, minDuration = 400 })` MUST become `true` only after `source` has been `true` for `delay` ms, and then stay `true` for at least `minDuration` ms.                                                                                                                                                                                                                    |
| R-115-12 | `useAnnouncer` MUST provide one polite live region (`role="status"`, `aria-live="polite"`) inside the top-layer host and announce given text to screen readers.                                                                                                                                                                                                                                            |
| R-115-13 | `createMachine` and `useMachine` MUST run a typed state chart: nested and parallel states, guarded transitions, actions that return context updates, `entry` and `exit` hooks, an `onTransition` callback, and a reactive state value. Events with no transition MUST be ignored.                                                                                                                          |
| R-115-14 | `restoreNativeChecked` and `restoreNativeValue` MUST put a native input's `checked` or `value` back to the component's state after the browser changed it on its own.                                                                                                                                                                                                                                      |
| R-115-15 | No composable MAY import a component, a locale message, a style, or a feature module. Types they need (such as `Side` and `Align`) MUST be defined here.                                                                                                                                                                                                                                                   |

## Design

```ts
const [injectTabs, provideTabs] = createContext<TabsContext>("AtlasTabsRoot");
const open = useControllableProp(
  () => props.open,
  false,
  (v) => emit("update:open", v),
);
useDismiss(
  open,
  () => content.value,
  () => trigger.value,
  { dismiss: () => (open.value = false) },
);
const { isPresent, attrs } = useAnchoredLayer({
  open,
  getAnchor,
  getContent,
  side: () => props.side,
  align: () => props.align,
});
```

> **D-115-1** CSS anchor positioning first, JavaScript fallback second.
> _Reason:_ the browser keeps a natively anchored panel in place while
> scrolling at no script cost; the fallback covers browsers without it.

> **D-115-2** A small built-in state-chart runner, no external library.
> _Reason:_ components need a few states each; a full state-machine library
> would outweigh every component that uses it.

> **D-115-3** One page-wide top-layer stack. _Reason:_ with nested popups,
> only the topmost may react to `Escape` or an outside click.

## Acceptance criteria

| ID       | Check                                                                                                                  | How it runs                              |
| -------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| AC-115-1 | Each composable has unit tests for the behaviour its requirement states                                                | `npm test` in `packages/libs/atlas-vue/` |
| AC-115-2 | With two layers open, `Escape` closes only the top one                                                                 | `useDismiss` test                        |
| AC-115-3 | Floating content flips side when the viewport is too small, in left-to-right and right-to-left text, with both engines | `usePosition` tests                      |
| AC-115-4 | A flag shorter than `delay` never shows; a shown flag stays for `minDuration`                                          | `useDelayedFlag` tests with fake timers  |
| AC-115-5 | Machine tests cover nested, parallel, guarded and ignored transitions, and type errors for unknown events              | `useMachine` tests and type tests        |
| AC-115-6 | Importing a component, locale or style module from `src/composables/` fails lint                                       | lint negative test                       |

## Risks

| Risk                                | Mitigation                                |
| ----------------------------------- | ----------------------------------------- |
| Positioning differs between engines | AC-115-3 runs every case on both engines. |
