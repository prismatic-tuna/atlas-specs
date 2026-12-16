# Atlas.Data.InMemory

Opt-in tenant provisioning initializes the manifest collections and records and verifies unique and due-index definitions under the store lock. Undeclared indexes generate a warning; there is no physical index DDL. The shared migration worker commits tenant changes and registry progress atomically under the same lock.

`[DueIndex]` declares a non-unique index on an expiry or deadline and its document ID. The store builds the ordered index with each committed collection snapshot, so `FindDueAsync` can read a bounded due page without scanning the collection. The snapshot and its indexes are published together, including for batched writes. `DeleteAsync(id, expectedVersion)` checks the version under the write lock.

The tenant registry is platform-scoped in the same store. Repositories and units of work bind the tenant at construction and require a `ResolvedTenantScope` from `TenantRegistry` for tenant access. The write lock protects the Active registry-version check and publication together; the provider does not need physical stripes because commits already serialize under this lock. See the [data layer guide](../../../docs/data-layer.md) for the shared repository API and cutover limits.
