# Contract: public entries and `useFlags()`

## Entries (R-118-12)

| Specifier                   | Exports                                                                                                                 | Must not contain                                        |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| `atlas-vue`                 | Unchanged                                                                                                               | Any flag code (`atlas:flags` key, `flags.js` reference) |
| `atlas-vue/flags`           | `useFlags`, `memoryFlags`, `MemoryFlags`, `installFlags`, `defineFlagAdapter`, `ATLAS_FLAGS_KEY`, `describeFlag`, types | Component code, vendor SDK code                         |
| `atlas-vue/flags/unleash`   | `unleash`, `UnleashClient`, `UnleashOptions`                                                                            | Component code, `unleash-proxy-client`                  |
| `atlas-vue/flags/flagsmith` | `flagsmith`, `FlagsmithClient`, `FlagsmithOptions`                                                                      | Component code, `flagsmith`                             |
| `atlas-vue/testing`         | `runFlagAdapterContract` (and other existing test helpers)                                                              |                                                         |

`createAtlas({ flags })` accepts any `FlagsPlugin`. It imports only the type, so
the root entry stays free of flag code.

Size budgets: the existing caps in `src/tests/flags/bundleSize.test.ts`
(D62) stay the same. They are measured as the entry plus its exclusive chunks.

## `useFlags()` (R-118-2)

```ts
const {
  flag, // (key) => FlagLeaf: reactive boolean, .variant, .payload(fallback), .is(v)
  all,
  any, // (...exprs) => FlagExpr<boolean>
  not, // (expr) => FlagExpr<boolean>
  ready,
  loading,
  error,
  context, // readonly refs
  setContext, // (ctx) => Promise<void>; never rejects, failures land in `error`
} = useFlags();
```

- Without a flags plugin, every expression evaluates to its default: off, the
  fallback, or `undefined` for a variant.
- No expression or read throws into the app (R-118-3).
- `payload(fallback)` is typed from its fallback: `boolean`, `number` or `string`.

## Plugin installation

```ts
app.use(
  createAtlas({
    flags: unleash({ client }, { bootstrap, readyTimeout: 2000 }),
  }),
);
// or: app.use(unleash({ client }, setup))   // a FlagsPlugin is a Vue plugin
```

During SSR the plugin provides the store but does not subscribe to or start the
adapter (R-118-11).
