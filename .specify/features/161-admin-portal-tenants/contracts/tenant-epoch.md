# Contract: tenant epoch (`src/api/tenant-epoch.ts`)

Owner: `@atlas/admin-portal`. The public surface is unchanged.

```ts
export function tenantEpoch(): number; // reactive read of the current epoch
export function advanceTenantEpoch(): void; // abort current controller, replace it, epoch++
export function tenantSignal(): AbortSignal; // signal of the current epoch
```

## Request integration (`src/api/client.ts`)

Every tenant-scoped request (`me`, `tenantConfig`, `flags`) applies
`abortOn(tenantSignal)` **before** `tenant(() => id)`. `abortOn` from
`@atlas/pure-utils/request`:

1. reads `tenantSignal()` once, when the request starts;
2. throws before sending if that signal is already aborted;
3. calls `throwIfAborted()` again **after** the transport returns, so a
   response that arrives after an epoch change rejects with
   `RequestError{ kind: "aborted" }` even if the transport ignored the abort.

## Guarantees

| #   | Guarantee                                                                                    | Req     |
| --- | -------------------------------------------------------------------------------------------- | ------- |
| E1  | `advanceTenantEpoch()` aborts every request started under the previous epoch.                | R-161-2 |
| E2  | A response from an older epoch never resolves to the caller, whatever the transport does.    | R-161-2 |
| E3  | Requests started after an advance use the new signal and are not affected by earlier aborts. | R-161-2 |

New tenant-scoped requests MUST use `abortOn(tenantSignal)`. A request
without it is a contract violation.
