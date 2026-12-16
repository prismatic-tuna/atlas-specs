# Contract: tenant store (`src/stores/tenant.ts`)

Owner: `@atlas/admin-portal`. Consumers are app code only (`session.ts`,
`App.vue`, `TenantSwitcher.vue`, `TenantDashboard.vue`, flags reader).

```ts
type TenantError = "tenant-not-member" | TenantRoutesInvalidError | unknown;

interface TenantStore {
  readonly currentTenantId: string; // "" until the first commit with no saved preference
  readonly descriptor?: {
    tenantId: string;
    generation: number;
    routes: RouteRecordRaw[];
  };
  readonly navItems: RouteRecordRaw[];
  readonly switching: boolean;
  readonly error?: TenantError;
  readonly failedTenantId?: string;

  /** Resolves true only when `id` was committed. */
  setTenant(id: string): Promise<boolean>;

  /** Runs synchronously inside a commit; returns an unsubscribe function. */
  onTenantSwitch(
    listener: (previousId: string, nextId: string) => void,
  ): () => void;

  // Existing presentation fields (committedConfig, presentation, config) are unchanged.
}
```

## Guarantees

| #   | Guarantee                                                                                                                                                                                                                    | Req              |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| S1  | `setTenant(x)` with `x` not in `session.memberships` resolves `false` and sets `error = "tenant-not-member"`. `currentTenantId`, `descriptor`, both storage keys and `tenantEpoch()` are unchanged.                          | R-161-1          |
| S2  | A valid call advances the epoch, which aborts in-flight requests. A commit advances it again.                                                                                                                                | R-161-2          |
| S3  | Between the call and its commit, `currentTenantId`, router routes, the current route and storage are unchanged.                                                                                                              | R-161-4, D-161-1 |
| S4  | If several calls overlap, only the latest can commit. Earlier calls resolve `false` and set no error.                                                                                                                        | R-161-4          |
| S5  | A failed or invalid route load resolves `false`, sets `error` and `failedTenantId`, and keeps the previous tenant and routes.                                                                                                | R-161-4          |
| S6  | A commit happens in one synchronous block: routes swapped, tenant set, preference saved, listeners run. It then performs `router.replace` to the current full path, or `/dashboard` if that path now resolves to `NotFound`. | R-161-4, R-161-5 |
| S7  | `currentTenantId` starts from `sessionStorage["active-tenant"]`, then `localStorage["active-tenant"]`, then `""`. Storage that throws counts as empty.                                                                       | R-161-5, G-3     |

## Breaking change

`setTenant(id, navigate?: boolean)` becomes `setTenant(id)`. The two callers
in `src/stores/session.ts` (`readAccount` and `selectTenant`) drop the
argument. See research R3.
