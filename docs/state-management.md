# State management in atlas-vue

This page explains how state moves through atlas-vue. It is for people who use the components and for people who change them. It describes the code on the `main` branch after the statechart change (`createMachine` and `useMachine` in `packages/libs/atlas-vue/src/composables/useMachine.ts`).

## Overview: four layers

State in atlas-vue lives in four places. Each one solves a different problem, and most components use only one or two.

```mermaid
flowchart TD
  parent["Parent component<br/>props and v-model"] -->|"open, v-model:open, default*"| controllable["useControllable<br/>controlled or uncontrolled value"]
  controllable -->|"current value"| root["Root component"]
  root -->|"model is the input"| machine["useMachine<br/>state machine for a process"]
  machine -->|"data-state, matches(), context"| root
  root -->|"createContext: provide"| parts["Parts: Trigger, Content, Close ..."]
  parts -->|"inject"| root
  machine -->|"entry and exit push or pop"| layers["useTopLayer<br/>document-level layer stack"]
  dismiss["useDismiss<br/>Escape and outside press"] -->|"only the top layer reacts"| layers
  layers -->|"isTop(layer)"| dismiss
```

**Props and v-model, through `useControllable`.** A component can be _controlled_ (the parent passes `open` or uses `v-model:open`) or _uncontrolled_ (the parent passes nothing and the component keeps its own state). `useControllable(model, initial)` returns a computed that reads `model.value ?? initial` and writes to the model. The `default*` prop (for example `defaultOpen`) is read **once**, when the component is set up; changing it later does nothing. See `DialogRoot.vue` and `DisclosureRoot.vue`.

**State machines, through `useMachine`.** When a component runs a _process_ with real rules about what can follow what (a dialog that must stay in step with the native `<dialog>`, a toast with a timer), the rules live in one table instead of scattered `watch` calls. Dialog, Header and Toast use it.

**Shared context, through `createContext`.** A compound component (a Root with Trigger, Content and so on) shares its state with its parts using Vue's provide and inject. `createContext("AtlasToastProvider")` returns `[inject, provide, injectOptional]`. The inject function throws a clear error when a part is used outside its Root.

**The layer stack, through `useTopLayer`.** One module-level list of open layers (dialogs, popovers, dismissable elements) shared by the whole document. `useDismiss` handles Escape and outside presses, and it only reacts when its layer is the top one, so Escape closes the front-most layer only. Dialog pushes and pops its element from its machine's entry and exit actions.

## The machine model

A machine is a plain object: states, the events each state accepts, and what happens on the way. `createMachine<Event>()(config)` returns the config with types attached, and `useMachine(config)` runs it inside the current Vue effect scope.

| Term         | Meaning                                                                                                                                                                                               |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| State        | A named node. A state is _atomic_, _compound_ (has `initial` and child `states`) or _parallel_ (`type: "parallel"`, every child region is active at once).                                            |
| Event        | An object with a `type`, sent with `send({ type: "OPEN" })`.                                                                                                                                          |
| Transition   | An entry in a state's `on` map: a target string, an object `{ target, guard, actions }`, or an array of them. The first one whose guard passes wins.                                                  |
| Guard        | `(context, event) => boolean`. A failing guard skips the transition.                                                                                                                                  |
| Action       | `(context, event)` returning a partial context update (or nothing). Actions belong to transitions.                                                                                                    |
| Entry / exit | `entry(context, event)` and `exit(context, event?)` on a state. They are for side effects (calling `showModal`, clearing a timer) and their return value is ignored.                                  |
| Context      | Typed data that lives next to the state, such as the time remaining. Updates are **immutable**: the partial is merged into a new object, and `context` is a readonly ref that changes by replacement. |

A target is a sibling of the source state, or a sibling of one of its ancestors, and can be dotted (`"open.paused"`). A target equal to the source is ignored; use a transition without `target` to run actions only.

**Nested states.** An event goes to the active leaf first. If the leaf has no matching transition, it _bubbles_ to the parent, and so on up. Leaving a state exits the child first; entering enters the parent first, then follows `initial` down to a leaf.

**Parallel states.** In a parallel state each region reacts to the event on its own. One event can move several regions. A transition selected by a descendant takes precedence over a transition selected on its ancestor, including the root. An ancestor transition is a fallback only when no descendant of that ancestor selects one.

**`data-state`.** `state` is the top-level value, and `attrs` is `{ "data-state": state }`, so a nested machine still shows `open` rather than `open.paused`. For a parallel root, `state` is the first region's top-level value (Toast lists `visibility` first, so `data-state` stays `open` or `closed`). `value` is the full tree, for example `{ open: "paused" }` or `{ visibility: "open", timer: "running" }`. `matches("open.paused")` and `matches({ open: "paused" })` both work for nested paths.

### Dialog

The native `<dialog>` is the thing being kept in step. The machine owns `showModal`, `close` and the layer stack.

```mermaid
stateDiagram-v2
  [*] --> closed
  closed --> open: OPEN
  open --> closed: CLOSE
  note right of open
    entry: showModal, push layer
    exit: pop layer, close
  end note
```

### Header menus

Only one menu can be open. The three v-models (`open`, `mobileOpen`, `mobileProductOpen`) are views of this state.

```mermaid
stateDiagram-v2
  [*] --> closed
  closed --> product: OPEN_PRODUCT
  closed --> menu: OPEN_MENU
  product --> closed: CLOSE_PRODUCT
  product --> menu: OPEN_MENU
  menu --> closed: CLOSE_MENU
  menu --> menuProduct: OPEN_MENU_PRODUCT
  menuProduct --> menu: CLOSE_MENU_PRODUCT
  menuProduct --> closed: CLOSE_MENU
```

### Toast

Two regions run side by side. `visibility` mirrors the `open` model. `timer` counts the remaining time down. Pausing (pointer over the region, focus inside it, window blurred) is derived input: `ToastRoot.vue` turns `regionPaused || !windowFocused` into `PAUSE` and `RESUME` events. The remaining time lives in context.

```mermaid
stateDiagram-v2
  state Toast {
    state visibility {
      [*] --> open
      open --> closed: CLOSE, EXPIRE
      closed --> open: OPEN
    }
    --
    state timer {
      [*] --> expired
      expired --> running: OPEN [not paused]
      expired --> paused: OPEN [paused]
      running --> paused: PAUSE
      paused --> running: RESUME
      running --> expired: EXPIRE, CLOSE
      paused --> expired: CLOSE
    }
  }
```

### One event, step by step

`send` queues the event. If a transition is already running, the event waits until it ends. For each active leaf the machine looks for a transition (leaf first, then parents) whose guard passes. A match runs exit, then the transition's actions, then entry, then `onTransition`.

```mermaid
sequenceDiagram
  participant C as Caller
  participant M as useMachine
  participant S as States
  C->>M: send(event)
  alt a transition is already running
    M-->>M: queue the event
  else idle
    M->>S: find a transition (leaf, then parents)
    S-->>M: first one whose guard passes
    M->>S: exit, child first
    M->>S: actions (context, event) update context
    M->>S: entry, parent first
    M-->>C: onTransition({ from, to, event, context })
    M->>M: send the next queued event
  end
```

## When to use which tool

- **A plain boolean plus `useControllable`** when one value is read and written and nothing else has to stay in step with it (Disclosure, Checkbox).
- **A machine** when a second writer touches the same truth: a native element that can change on its own, a parent that can refuse a change, two models that must stay exclusive, or timers and phases.
- **Context (`createContext`)** when parts of a compound component need to read or call something owned by their Root. Context is delivery, not logic; it carries state, it does not decide it.

The rule from ATLA-39: **the signal is two writers to the same truth, not the number of states.** A dialog has two states but three writers (the model, the layer stack and the native element), so it gets a machine. A Disclosure has one writer, so it does not.

## How to add a new machine

```ts
import { createMachine, useMachine } from "@atlas-vue/composables";

const stepper = createMachine<{ type: "NEXT" | "BACK" }>()({
  initial: "first",
  context: { visited: 1 },
  states: {
    first: {
      on: {
        NEXT: {
          target: "second",
          actions: (c) => ({ visited: c.visited + 1 }),
        },
      },
    },
    second: { on: { BACK: "first" } },
  },
});

const { state, context, send, attrs } = useMachine(stepper);
```

1. List the events as a union and pass it to `createMachine`.
2. Declare `context` only for data that changes with the state; its type is inferred.
3. Describe each state and the events it accepts. Put side effects in `entry`/`exit` and context changes in transition `actions`.
4. Call `useMachine` in the component's setup and keep the existing v-model as the _input_: forward model changes with a `watch` that sends events, and write the model back from entry actions when needed (Toast does this).
5. Bind `attrs` (or `state`) to `data-state`.

**Testing.** Machines run without a DOM. Create the machine inside `effectScope().run(() => useMachine(config))`, `send` events, and assert on `state`, `value`, `context` and `matches`. Stop the scope to check that exit actions clean up. See `useMachine.test.ts` for ordering, bubbling and parallel examples, and `useMachine.types.test.ts` for `expectTypeOf` checks. Behaviour that needs a real browser (the native dialog, pointer hover) belongs in a Storybook play function.

## Limits and future work

The helper is deliberately small (about 250 lines) and covers what Dialog, Header and Toast need. Not built:

- **History states** (return to the last active child).
- **Delayed transitions** (`after`). Toast starts its timer in a state's `entry` and sends `EXPIRE` itself.
- **Invoke and actors** (long-running or child machines).
- **Inspector** or devtools. The extension point is the `onTransition` option, which receives `{ from, to, event, context }` after each handled event.
- Targeting a state in another region, and transitions that enter a parallel state through a single region, are not supported.
