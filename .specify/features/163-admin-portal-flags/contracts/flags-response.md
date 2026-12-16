# Contract: `GET /api/flags` (as consumed) and `parseFlags`

**Files**: `apps/admin-portal/src/api/flags.ts`, `apps/admin-portal/src/api/client.ts` (`flagsRequest`)
**Owner of the wire contract**: the gateway (consumed as published, constitution G-6)
**Consumers**: `modules/flags/reader.ts` through `portal.ts`

## Request

| Property      | Value                                                                                  | Requirement      |
| ------------- | -------------------------------------------------------------------------------------- | ---------------- |
| Method, URL   | `GET /api/flags` (same origin)                                                         | —                |
| Body          | none                                                                                   | —                |
| `X-Tenant-ID` | the owner's confirmed `tenantId` (data-model.md FlagOwner.tenantId)                    | R-163-3          |
| `DPoP`        | fresh device proof per request; no `Authorization`                                     | R-163-3          |
| `cache`       | `"no-store"`                                                                           | R-163-3          |
| `redirect`    | `"error"`                                                                              | R-163-3          |
| Signals       | reader signal, tenant epoch (`abortOn(tenantSignal)`), hidden-page abort, 10 s timeout | R-163-4, R-163-5 |

If the page is hidden when the transport is about to call `fetch`, the request
rejects with `RequestError` kind `aborted` and `fetch` is never called.

## Response handling

| Response                             | Result                                          |
| ------------------------------------ | ----------------------------------------------- |
| 200 with a valid body                | `FlagsResponse`                                 |
| 200 with an invalid body             | throws `Error` → availability failure (D-163-2) |
| 401, 403                             | `RequestError` kind `http` → denial (R-163-8)   |
| other status, network error, timeout | throws → availability failure                   |

## `parseFlags(body: unknown): FlagsResponse`

```ts
type FlagsResponse = { flags: Map<string, FlagSnapshot>; degraded: boolean };
```

Accepts only bodies that satisfy every constraint of data-model.md "Flags
response body", "Flag key" and "FlagSnapshot"; otherwise throws. It never
returns a partial result. `variant` is omitted from a snapshot when absent.
