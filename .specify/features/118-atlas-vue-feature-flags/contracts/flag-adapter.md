# Contract: FlagAdapter and `runFlagAdapterContract`

The interface every flag service implements (R-118-1). The test kit published
from `atlas-vue/testing` checks it (R-118-10).

## Interface

```ts
interface FlagAdapter {
  readonly name: string; // used in "[atlas-flags:<name>]"
  start(context: FlagContext): Promise<void>; // called once; resolve = ready, reject = failed
  setContext(context: FlagContext): Promise<void>;
  read(key: string): FlagSnapshot | undefined; // synchronous cache read; undefined = unknown
  subscribe(listener: () => void): () => void; // returns unsubscribe
  stop?(): void; // called on app unmount
}
```

## Behaviour an adapter MUST provide

| #   | Rule                                                                                                                     | Spec             |
| --- | ------------------------------------------------------------------------------------------------------------------------ | ---------------- |
| A1  | `read` of an unknown key returns `undefined`                                                                             | R-118-3          |
| A2  | `read` of a known key returns a `FlagSnapshot` and does not throw. If it does throw, the store treats the key as unknown | R-118-3          |
| A3  | `start` settles: it resolves when values are loaded and rejects on failure                                               | R-118-4, R-118-5 |
| A4  | Until a `setContext` promise settles, `read` answers for the previous context                                            | R-118-6          |
| A5  | When `setContext` fails, the adapter keeps answering for the previous context and the promise rejects                    | R-118-6          |
| A6  | `subscribe` returns a function that stops further calls to the listener                                                  | R-118-1          |
| A7  | The adapter imports no vendor SDK. It wraps a client object that the app creates                                         | R-118-9, D-118-2 |

## `runFlagAdapterContract(makeAdapter, probeKeys)`

```ts
function runFlagAdapterContract(
  makeAdapter: () => FlagAdapter,
  probeKeys: readonly string[], // keys the fake client knows; MUST be non-empty
): Promise<void>; // resolves on pass; rejects with Error on first violation
```

**Error format**: `Flag adapter contract broken (<rule id>): <description>`. For
example: `Flag adapter contract broken (R-118-6): read answers for the previous
context until setContext settles`.

| Check                                                                            | Rule named |
| -------------------------------------------------------------------------------- | ---------- |
| `probeKeys` is non-empty                                                         | R-118-10   |
| `read("atlas-contract-missing") === undefined`                                   | R-118-3    |
| `read(key)` for each probe key does not throw                                    | R-118-3    |
| `subscribe` returns a function                                                   | R-118-1    |
| Bootstrap answers through the store before `start`                               | R-118-4    |
| `start` reaches ready (the contract needs a working client)                      | R-118-4    |
| Once ready, store reads equal `adapter.read` and bootstrap no longer answers     | R-118-4    |
| Probe reads are unchanged while `setContext` is pending                          | R-118-6    |
| `setContext` settles                                                             | R-118-6    |
| Two queued store `setContext` calls end with `store.context` equal to the second | R-118-6    |

The kit always unsubscribes and calls `stop()`, including after a failure.

## Vendor adapters

| Entry                       | Factory                                         | Wraps                                 | Tested against             |
| --------------------------- | ----------------------------------------------- | ------------------------------------- | -------------------------- |
| `atlas-vue/flags/unleash`   | `unleash({ client }, setup?)`                   | `UnleashClient` (structural subset)   | unleash-proxy-client 3.8.3 |
| `atlas-vue/flags/flagsmith` | `flagsmith({ client, ...initOptions }, setup?)` | `FlagsmithClient` (structural subset) | flagsmith 10.0.0           |

Atlas calls the client's `start` or `init`. The app must not call them first.
