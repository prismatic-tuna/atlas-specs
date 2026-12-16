# Data Model: atlas-vue busy and disabled state

**Feature**: `140-atlas-vue-busy-state` | **Spec**: [spec.md](./spec.md) | **Research**: [research.md](./research.md)

Everything here is reactive client state inside Vue. Nothing is persisted. The
"entities" are two injected contexts and the state each control derives from
them.

## BusyScope (context)

| Field              | Type                                             | Rule                                                                                                     |
| ------------------ | ------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| `busyProp`         | `boolean \| undefined`                           | The `busy` prop (R-140-1).                                                                               |
| `pending`          | `number` (read-only)                             | The number of tracked promises that have not settled yet. It never goes below 0.                         |
| `busy`             | `Readonly<Ref<boolean>>`                         | `busyProp \|\| pending > 0` (R-140-2).                                                                   |
| `blocked`          | `Readonly<Ref<boolean>>`                         | `busy \|\| parent?.blocked` (R-140-2).                                                                   |
| `loading`          | `Readonly<Ref<boolean>>`                         | `useDelayedFlag(busy, { delay: showDelay ?? 150, minDuration: minDuration ?? 400 })` (R-140-3, D-140-3). |
| `track`            | `<T extends PromiseLike<unknown>>(work: T) => T` | Counts `work` until it settles and returns the same object. After unmount it stops counting.             |
| `rejectedInPeriod` | `boolean` (internal)                             | Set when any tracked promise rejects. Reset when `busy` turns false.                                     |
| `announcedStart`   | `boolean` (internal)                             | Set when `busyLabel` is announced. Reset when `busy` turns false.                                        |

**Relationships.** A scope has at most one parent, the nearest ancestor
BusyScope, and any number of descendant controls. An `AtlasForm` also provides
a BusyScope, through `provideBusyScope`.

**State transitions** (one busy period):

```text
idle ──(busyProp=true or track())──▶ busy
busy ──(after showDelay)──▶ busy+loading     [announce busyLabel once, if announce]
busy ──(all settled, busyProp falsy)──▶ idle  [if announcedStart && !rejectedInPeriod && doneLabel: announce doneLabel]
loading stays on for ≥ minDuration once shown
```

If work ends before `showDelay`, `loading` never turns on and nothing is announced
(R-140-4).

**DOM projection** (R-140-3):

| Attribute      | Value                                  |
| -------------- | -------------------------------------- |
| `aria-busy`    | `true` while `busy`, otherwise absent  |
| `data-busy`    | `""` while `busy`, otherwise absent    |
| `data-loading` | `""` while `loading`, otherwise absent |
| `data-state`   | `"busy"` or `"idle"`                   |

## DisabledScope (context)

| Field      | Type                                     | Rule                                            |
| ---------- | ---------------------------------------- | ----------------------------------------------- |
| `own`      | `MaybeRefOrGetter<boolean \| undefined>` | The argument passed to `provideDisabledScope`.  |
| `disabled` | `Readonly<Ref<boolean>>`                 | `Boolean(own) \|\| parent?.disabled` (R-140-5). |

This context is separate from BusyScope (D-140-2). `AtlasForm` provides both.
A fieldset-like wrapper may provide only this one.

## ControlState (derived per control by `useDisabledControl`)

| Input        | Type                                                              |
| ------------ | ----------------------------------------------------------------- |
| `disabled`   | `MaybeRefOrGetter<boolean \| undefined>`, the control's own value |
| `as`         | `MaybeRefOrGetter<PrimitiveProps["as"]>`                          |
| `type`       | `MaybeRefOrGetter<string \| undefined>`                           |
| `required`   | `MaybeRefOrGetter<boolean \| undefined>`                          |
| `busy`       | `MaybeRefOrGetter<boolean \| undefined>`, the control's own work  |
| `ignoreBusy` | `MaybeRefOrGetter<boolean \| undefined>`                          |

| Derived field         | Rule                                                                                                                                                                    |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `renderedTag`, `kind` | Read from the rendered element on mount and on every update (R-140-9). `kind` is one of `click \| toggle \| radio \| text \| select \| range`. `color` maps to `range`. |
| `hard`                | `toValue(disabled) ?? disabledScope?.disabled ?? false`. An explicit `false` opts out (R-140-6).                                                                        |
| `soft`                | `!hard && (toValue(busy) \|\| (!toValue(ignoreBusy) && busyScope?.blocked))` (R-140-6).                                                                                 |

**Validation / invariants**

- `hard` and `soft` are never both true.
- A hard state on a native `button`, `fieldset`, `input`, `select` or `textarea`
  gives `disabled`. On any other element it gives `aria-disabled="true"` and
  `tabindex="-1"`. Both cases set `data-disabled` (R-140-7).
- A soft state gives `aria-disabled="true"` and `data-busy`. It never sets
  `disabled`, so focus and the form value are kept (R-140-8, D-140-1).
- The activation blocking matrix is in [research.md § R6](./research.md#r6-soft-state-input-matrix-r-140-8).
