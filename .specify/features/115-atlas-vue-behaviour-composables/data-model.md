# Data model: atlas-vue behaviour composables

There is no persistent storage. The "entities" are the runtime state shapes the
composables hold and expose. The TypeScript signatures are in
[contracts/composables-api.md](./contracts/composables-api.md).

## Shared types (`types.ts`, R-115-15)

| Type             | Values                                   | Notes                                                               |
| ---------------- | ---------------------------------------- | ------------------------------------------------------------------- |
| `Side`           | `"top" \| "right" \| "bottom" \| "left"` | Physical side; mirrored for logical placement in right-to-left text |
| `Align`          | `"start" \| "center" \| "end"`           | `start` and `end` follow text direction on `top` and `bottom`       |
| `Orientation`    | `"horizontal" \| "vertical" \| "both"`   | Roving focus                                                        |
| `Direction`      | `"ltr" \| "rtl"`                         | Resolved from the option or `getComputedStyle(el).direction`        |
| `PositionEngine` | `"css" \| "js"`                          | Forced through `setPositionEngine`                                  |
| `MaybeGetter<T>` | `T \| Ref<T> \| (() => T)`               | Read with `toValue`                                                 |

## ContextTuple

`createContext<T>(providerName)` returns `[inject, provide, injectOptional]`.

- **key**: a fresh `InjectionKey<T>` (`Symbol(providerName)`), one per call.
- **Validation**: `inject()` with no provider throws
  `Error("Use this part inside <providerName>: context missing")`, with the
  provider name substituted. `injectOptional()` returns `undefined`.

## ControllableValue

Created by `useControllable` and `useControllableProp`.

| Field          | Meaning                                                                                                                                                                    |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `isControlled` | `true` when the external value (the model or the `get()` result) is not `undefined`                                                                                        |
| `local`        | The internal copy, seeded from `initial`                                                                                                                                   |
| `value`        | A writable computed. Reading returns the external value if controlled, else `local`. Writing sets `local` when uncontrolled, then **always** emits the new value (R-115-3) |

**Transition**: switching from controlled to uncontrolled at run time keeps the
last controlled value as `local`.

## CollectionItem

`{ id: string; element: HTMLElement; disabled: boolean }`

- `register(item)` adds the item and returns an unregister function. Ids are unique.
- `items({ enabled? })` returns the items sorted by
  `compareDocumentPosition` (document order). When `enabled` is true, disabled
  items are left out.

## RovingFocusState

| Field                        | Meaning                                |
| ---------------------------- | -------------------------------------- |
| `activeId`                   | The id of the item with `tabindex="0"` |
| `orientation`, `loop`, `dir` | Options                                |

The arrow, `Home` and `End` keys move to the next enabled item. At the ends,
focus wraps when `loop` is set and stays otherwise. In right-to-left text,
`ArrowLeft` and `ArrowRight` swap.

## PresenceState

States: `mounted-open → exiting → unmounted`, plus `unmounted → mounted-open`.

| From         | Event                                              | To           |
| ------------ | -------------------------------------------------- | ------------ |
| unmounted    | `open = true`                                      | mounted-open |
| mounted-open | `open = false` with no animation                   | unmounted    |
| mounted-open | `open = false` with an animation                   | exiting      |
| exiting      | `animationend` or `animationcancel` on the content | unmounted    |
| exiting      | `open = true`                                      | mounted-open |

`isPresent` is `true` in `mounted-open` and `exiting`.

## TopLayerStack <a id="topLayerStack"></a>

A module singleton: `Layer[]`, where `Layer = { id: symbol; element: HTMLElement | null }`.

- `register` pushes the layer and `unregister` removes it. Unregistering in the
  middle of the stack is allowed.
- `isTop(layer)` is true when the layer is last in the stack.
- `host` is the element of the last layer that has one, else `document.body`.
- `resetTopLayer()` empties the stack. It is for tests only.

## DismissOptions

`{ dismiss: () => void; focusOutside?: boolean }`

Dismissal triggers apply only while the layer is open **and** on top:

- `Escape`, unless the event was already handled (`defaultPrevented`)
- an outside `pointerdown`
- an outside `focusin`, only when `focusOutside` is set

## PositionRequest and PositionResult

**Request**: `{ getAnchor, getContent, side: MaybeGetter<Side>, align: MaybeGetter<Align>, offset?, dir?, open }`

**Result**: `{ side: Ref<Side>, align: Ref<Align>, engine: Ref<PositionEngine>, update(): void }`

- `side` is the side actually used, after any flip. It flips to the opposite
  side when the content does not fit there.
- The JS engine writes `--atlas-position-x` and `--atlas-position-y` (px) on
  the content.
- The CSS engine writes the anchor-positioning properties
  ([research.md § R-4](./research.md#r-4-position-engine-detection-and-the-javascript-fallback)).

## AnchoredLayer

Combines PresenceState and PositionResult.

`attrs` is a computed `{ "data-state": "open" | "closed", "data-side": Side, "data-align": Align }`.
`data-state` reflects `open`, not `isPresent`, so exit animations can target
`closed`.

## DelayedFlag

States: `idle`, `pending` (delay timer running), `shown`, `holding` (minimum
duration not yet over).

| From    | Event                                              | To      | Flag                |
| ------- | -------------------------------------------------- | ------- | ------------------- |
| idle    | source becomes true                                | pending | false               |
| pending | source becomes false                               | idle    | false (never shown) |
| pending | `delay` passes                                     | shown   | true                |
| shown   | source becomes false, `minDuration` already passed | idle    | false               |
| shown   | source becomes false, `minDuration` not yet passed | holding | true                |
| holding | `minDuration` reached                              | idle    | false               |
| holding | source becomes true                                | shown   | true                |

Defaults: `delay = 150`, `minDuration = 400`.

## Announcer

A page singleton: one live region element
(`role="status"`, `aria-live="polite"`, `aria-atomic="true"`, visually hidden),
attached to the top-layer `host`.

`announce(text)` clears the region, then writes the text on the next frame.

## Machine

- **Config**:
  - `{ id?, initial, context, states, on?, onTransition? }`
  - Each node is `{ type?: "parallel", initial?, states?, on?, entry?, exit? }`.
  - A transition is a `target` or `{ target?, guard?(ctx, ev), actions?: Array<(ctx, ev) => Partial<Ctx> | void> }`.
- **StateValue**: a `string` for a leaf, or `{ [region]: StateValue }` for
  nested and parallel nodes.
- **Runtime state**: `{ value: StateValue; context: Ctx }`, held in a
  `shallowRef`.
- **Rules**:
  - The deepest node with a matching transition whose guard passes wins.
  - Exit hooks run from the inside out, then the actions in order (their
    context updates merged), then entry hooks from the outside in, then
    `onTransition`.
  - An event with no matching transition changes nothing and does not call
    `onTransition`.
  - Event types are a union inferred from the config.

## RestoreNative

`restoreNativeChecked(input, checked)` and `restoreNativeValue(input, value)`
write the component's state back to the element when it differs. Call them after
`input` or `change` events, and after the browser restores form state on its own
(for example on back/forward navigation or form reset).
