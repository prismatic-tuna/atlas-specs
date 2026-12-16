# Contract: tenant route modules (`src/tenants/`)

Owner: `@atlas/admin-portal`.

## Registry

```ts
// src/tenants/registry.ts
export const tenantRoutes = {
  orca: () => import("@/tenants/orca/orca.routes"),
} satisfies Record<string, () => Promise<{ routes: RouteRecordRaw[] }>>;

export function tenantRoute(
  id: string,
): () => Promise<{ routes: RouteRecordRaw[] }>;
export function isTenantId(
  value: string | null,
  memberships: Membership[],
): boolean;
```

- `tenantRoute(id)` returns `tenantRoutes[id]` only when
  `Object.hasOwn(tenantRoutes, id)`. Otherwise it returns the loader for
  `default.routes.ts`. An inherited name (`constructor`, `toString`,
  `__proto__`, `hasOwnProperty`, …) therefore always gets the default (R-161-3).
- `isTenantId` checks memberships, never registry keys. Having a module does
  not make a tenant valid.

## Module shape

```ts
// src/tenants/<id>/<id>.routes.ts  and  src/tenants/default.routes.ts
export const routes: RouteRecordRaw[];
```

Validation rules applied before commit are listed in
[data-model.md § Module route validation](../data-model.md#module-route-validation-applied-before-commit).
In short: the `Dashboard` record is rendered through `TenantDashboard.vue`,
other records are added to the router, and shell names and paths are reserved.

## Isolation

- Only `registry.ts` may import from `src/tenants/<id>/`. A tenant folder must
  not import another tenant's folder.
- This is enforced by a Vitest boundary test that reads every
  `src/**/*.{ts,vue}` file as raw text through `import.meta.glob` and fails on
  any `@/tenants/<id>/` import outside `registry.ts` and that tenant's own
  folder.

## Adding a tenant module

1. Create `src/tenants/<id>/<id>.routes.ts` exporting `routes`.
2. Add `<id>: () => import("@/tenants/<id>/<id>.routes")` to `tenantRoutes`.
3. Nothing else changes. A tenant without step 2 uses `default.routes.ts`.
