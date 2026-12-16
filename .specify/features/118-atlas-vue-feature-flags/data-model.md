# Data model: atlas-vue feature flags

**Feature**: 118-atlas-vue-feature-flags | **Date**: 2026-12-11

All entities live in memory in the browser. Nothing is stored on disk. Source
of truth: `packages/libs/atlas-vue/src/flags/types.ts` and `store.ts`.

## FlagContext

The subject that flags are evaluated for (R-118-1).

| Field        | Type                                           | Rules                                         |
| ------------ | ---------------------------------------------- | --------------------------------------------- |
| `userId`     | `string?`                                      |                                               |
| `tenantId`   | `string?`                                      | Adapters map it to a vendor property or trait |
| `attributes` | `Record<string, string \| number \| boolean>?` | `undefined` values are dropped by adapters    |

## FlagSnapshot

What an adapter knows about one key. `read(key)` returns this, or `undefined`
for an unknown key.

| Field     | Type      | Rules                                                                                                                                                                                    |
| --------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled` | `boolean` | Only `=== true` counts as on                                                                                                                                                             |
| `variant` | `string?` | Set only when the vendor reports an enabled variant                                                                                                                                      |
| `value`   | `unknown` | The payload. `null` or `undefined` means the fallback is used. A payload whose `typeof` differs from the fallback's also means the fallback is used, with one warning (R-118-3, R-118-7) |

## FlagSetup

Options shared by every adapter factory.

| Field          | Type                           | Default | Rules                                                                              |
| -------------- | ------------------------------ | ------- | ---------------------------------------------------------------------------------- |
| `context`      | `FlagContext`                  | `{}`    | Initial context passed to `start`                                                  |
| `readyTimeout` | `number` (ms)                  | `3000`  | R-118-5                                                                            |
| `bootstrap`    | `Record<string, FlagSnapshot>` | none    | Answers reads while the adapter is not ready, and only then (R-118-4, research R3) |

## FlagAdapter

The interface that vendors implement. See [contracts/flag-adapter.md](contracts/flag-adapter.md).

## FlagStore

Wraps exactly one adapter per app. It is never exposed directly. Components
reach it through `useFlags()`.

| Field     | Type               | Meaning                                                                                              |
| --------- | ------------------ | ---------------------------------------------------------------------------------------------------- |
| `version` | `Ref<number>`      | Bumped on push, start settle and context settle. This is the only reactive dependency of expressions |
| `ready`   | `Ref<boolean>`     | The adapter's values are authoritative                                                               |
| `loading` | `Ref<boolean>`     | `true` until start settles or `readyTimeout` passes                                                  |
| `error`   | `Ref<unknown>`     | The last start or context failure. Cleared on success                                                |
| `context` | `Ref<FlagContext>` | The last **committed** context                                                                       |

### Read resolution (after the GAP-1 fix)

```text
ready?            → adapter.read(key)   (a throw is caught: undefined, one warning)
not ready         → bootstrap[key]      (if absent: undefined)
undefined         → flag = false, payload = fallback, variant = undefined
```

### State transitions

```text
            install (client)                 install (SSR)
                  │                               │
                  ▼                               ▼
  ┌──────── LOADING ────────┐              PROVIDED (never starts)
  │ ready=false loading=true│
  └─┬──────────┬──────────┬─┘
    │start ok  │timeout   │start fails
    ▼          ▼          ▼
  READY     WAITING     FAILED
  ready=T   loading=F   loading=F, error=cause
            ready=F     ready=F
    ▲          │start ok   │setContext ok
    └──────────┴───────────┘
```

- **READY → READY**: `setContext(next)` succeeds. `context` becomes `next` and `error` is cleared.
- **READY → READY (error)**: `setContext(next)` fails. `context` keeps its old value and `error` is set (R-118-6).
- Context calls are queued behind `start` and behind each other, and run in call order (R-118-6).
- **Any state → STOPPED**: the app unmounts. The listener is removed, `adapter.stop()` runs, and later results are ignored.

## FlagNode / FlagExpr

The expression tree behind `useFlags()` (R-118-2). Node kinds are `flag`,
`value` (payload with a default), `variant`, `is`, `all`, `any` and `not`.
Nodes are frozen. Each `FlagExpr` is a read-only `computed` that carries its
`node` and supports `.is(value)`. `FlagLeaf` adds `.payload(fallback)` and
`.variant`.

## Warning identity (R-118-7)

At most one warning per id per store, and only in development (`isDev()`). Each
warning starts with `[atlas-flags:<adapter name>]`.

| Id           | Problem                                     |
| ------------ | ------------------------------------------- |
| `read:<key>` | `read` threw                                |
| `type:<key>` | Payload type differs from the fallback type |
| `timeout`    | Not ready within `readyTimeout`             |
| `start`      | `start` rejected                            |
| `context`    | `setContext` rejected                       |
