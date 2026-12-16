# Contract: tenant config reader

**File**: `apps/admin-portal/src/api/tenant-config.ts`
**Consumers**: `stores/tenant.ts` (`setTenant`)
**Consumes**: `GET /api/tenant/config` through `createPortalRequest().tenantConfig(id, etag?)` in `src/api/client.ts`

## HTTP (consumed)

| Request                                                                                          | Response                                                                                                                                                                |
| ------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /api/tenant/config`, `X-Tenant-ID: <id>`, device proof, `If-None-Match: <etag>` when cached | `200` with [TenantConfig](../data-model.md#tenantconfig-consumed-wire-document-srcapitenant-configts) body and `ETag`; `304` when unchanged; `401`; `403`; other errors |

The request uses `abortOn(tenantSignal)`, so a tenant switch aborts it and a
late response rejects with kind `aborted`.

## API

```ts
export interface TenantConfig {
  /* see data-model.md TenantConfig */
}

export function createTenantConfigReader(
  api: Pick<PortalRequest, "tenantConfig">,
): {
  read(tenantId: string, sessionVersion: string): Promise<TenantConfig>;
  clear(): void;
};
```

Guarantees (R-162-3):

1. `read` with an empty `tenantId` or `sessionVersion` throws and sends nothing.
2. A new `sessionVersion` clears every entry before the request.
3. The cached `etag` for that tenant, and only that tenant, is sent as `If-None-Match`.
4. Only the latest request per tenant in the current generation may write the cache or return a cached body on `304`. A superseded or post-`clear()` result rejects.
5. A body that fails `validConfig`, a missing `ETag` or a mismatched `tenantId` rejects and is not cached.
6. Any failure of the latest request in the current generation (other than a `304` answered from cache) deletes that tenant's entry and no other (GAP-1). Stale failures delete nothing.
7. Errors are rethrown unchanged so the caller can fence 401/403 (see [presentation-gate.md](presentation-gate.md)).
