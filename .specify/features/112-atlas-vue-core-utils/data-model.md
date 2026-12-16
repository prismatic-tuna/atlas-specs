# Data Model: atlas-vue core utilities

This module stores nothing permanently. The "entities" are the value types the helpers
accept and the single piece of in-memory state `warnOnce` keeps. Signatures are in
[contracts/utils-api.md](./contracts/utils-api.md).

## ClassValue (input to `cn`)

The `clsx` type, re-exported as is.

| Form                                            | Example                   | Contribution to output                      |
| ----------------------------------------------- | ------------------------- | ------------------------------------------- |
| string (non-empty)                              | `"atlas-button"`          | included as is                              |
| number (non-zero)                               | `1`                       | included as its string form                 |
| array (any nesting)                             | `["a", ["b", false]]`     | flattened, each element applied recursively |
| object                                          | `{ "is-busy": busy }`     | each key whose value is truthy              |
| falsy (`false`, `null`, `undefined`, `0`, `""`) | `isActive && "is-active"` | ignored                                     |

**Validation**: none beyond the type. Output is the parts that contribute, joined with
single spaces, and an empty string when nothing contributes (R-112-1).

## Environment mode (read by `isDev`)

Not stored. It is read on every call.

| Condition                                                    | `isDev()`                             |
| ------------------------------------------------------------ | ------------------------------------- |
| `process.env.NODE_ENV === "production"`                      | `false`                               |
| `process.env.NODE_ENV` is any other value, or unset          | `true`                                |
| `process` not defined (reading it throws)                    | `false`                               |
| `process` defined, `process.env` missing (reading it throws) | `false` (fails safe; see research R3) |

## Warning registry (state of `warnOnce`)

| Field    | Type          | Notes                                                                                         |
| -------- | ------------- | --------------------------------------------------------------------------------------------- |
| `warned` | `Set<string>` | Module-private. One set per loaded module instance. Never exported, never cleared at runtime. |

**Warning id**: a string chosen by the caller. It is unique per distinct warning
situation, e.g. `"<area>:<key>"` (`"icon:Menu"`). Two different messages that share an
id print only the first one.

**State transitions for one `id`**:

```text
            warnOnce(id, msg) & isDev()           warnOnce(id, *)
 [unseen] ─────────────────────────────▶ [warned] ───────────────▶ [warned]  (no output)
    │
    │ warnOnce(id, msg) & !isDev()
    └──────────────────────────────▶ [unseen]  (no output, id NOT recorded)
```

**Lifetime**: as long as the module instance lives (a page load, an SSR process, or a
test module graph). In SSR, ids warned once stay suppressed for every later request
in that process. That is acceptable for dev-only diagnostics.

## Warning message (convention, not enforced by the module)

| Part   | Rule                                                                                           |
| ------ | ---------------------------------------------------------------------------------------------- |
| Prefix | `[<ComponentTag>]`, followed by a space (R-112-5)                                              |
| Body   | Text owned by the component that calls it. The utils module defines none of it (out of scope). |
