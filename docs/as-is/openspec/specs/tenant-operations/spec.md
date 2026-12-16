# Tenant operations and presentation

## Purpose

Describe migration admission, versioned appearance updates and delivery of tenant configuration and published logos.

## Requirements

### Requirement: REQ-TENANT-001 Check tenant readiness and version before advancing work

The coordinator SHALL admit explicit migration only for eligible active registrations and reject a stale expected registration version with ConcurrencyConflict before queueing.

[Evidence](#req-tenant-001)

#### Scenario: REQ-TENANT-001 Check tenant readiness and version before advancing work

- **GIVEN** an active tenant and an obsolete registration version
- **WHEN** the coordinator queues a migration with that version
- **THEN** it returns ConcurrencyConflict before queueing.

### Requirement: REQ-TENANT-002 Reauthorize tenant configuration before conditional delivery

The gateway SHALL check session activity before applying configuration cache conditions. A matching weak ETag for unchanged authorized content SHALL yield HTTP 304 with the current ETag.

[Evidence](#req-tenant-002)

#### Scenario: REQ-TENANT-002 Reauthorize tenant configuration before conditional delivery

- **GIVEN** an authorized request and an unchanged configuration
- **WHEN** If-None-Match carries the matching weak tag
- **THEN** the gateway returns 304 with the current ETag.

### Requirement: REQ-TENANT-003 Protect appearance and logo writes with expected versions

The appearance CLI SHALL preserve the stored logo during a successful version-matched seed replacement. Only seed SHALL accept the new-record version marker.

[Evidence](#req-tenant-003)

#### Scenario: REQ-TENANT-003 Protect appearance and logo writes with expected versions

- **GIVEN** a current appearance with a logo
- **WHEN** a valid seed replacement succeeds against the current version
- **THEN** the previously stored logo remains attached.

### Requirement: REQ-TENANT-004 Deliver valid referenced media by public asset ID

The origin SHALL deliver only referenced published assets with a positive payload size of at most 256 KiB. For an unreferenced asset it SHALL map NotFound to HTTP 404 with no-store.

[Evidence](#req-tenant-004)

#### Scenario: REQ-TENANT-004 Deliver valid referenced media by public asset ID

- **GIVEN** a syntactically valid asset ID with zero references
- **WHEN** a reader fetches it from the origin
- **THEN** the gateway maps RPC NotFound to HTTP 404 with no-store.

## Implementation evidence

### REQ-TENANT-001

[Supporting analysis](../../../domains/tenant/spec.md) · BR-TENANT-001 · source snapshot `a5450f3`

- [`packages/dotnet/Atlas.Data/TenantProvisioningCoordinator.cs`](../../../../../packages/dotnet/Atlas.Data/TenantProvisioningCoordinator.cs#L40) · `ProvisionAsync, QueueMigrationAsync, RunDueAsync, ProcessAsync` · lines 40-132, 170-244

### REQ-TENANT-002

[Supporting analysis](../../../domains/tenant/spec.md) · BR-TENANT-002 · source snapshot `a5450f3`

- [`apps/api-gateway/src/tenant-config/route.ts`](../../../../../apps/api-gateway/src/tenant-config/route.ts#L15) · `registerTenantConfigRoute` · lines 15-65
- [`apps/feature-flag-service/src/TenantConfigRead.cs`](../../../../../apps/feature-flag-service/src/TenantConfigRead.cs#L15) · `GetConfig` · lines 15-72

### REQ-TENANT-003

[Supporting analysis](../../../domains/tenant/spec.md) · BR-TENANT-003 · source snapshot `a5450f3`

- [`apps/feature-flag-service/ops/Program.cs`](../../../../../apps/feature-flag-service/ops/Program.cs#L12) · `top-level command dispatch and WriteAsync` · lines 12-119
- [`apps/feature-flag-service/ops/LogoPublication.cs`](../../../../../apps/feature-flag-service/ops/LogoPublication.cs#L12) · `UpdateAsync` · lines 12-82

### REQ-TENANT-004

[Supporting analysis](../../../domains/tenant/spec.md) · BR-TENANT-004 · source snapshot `a5450f3`

- [`apps/api-gateway/src/tenant-config/asset-key.ts`](../../../../../apps/api-gateway/src/tenant-config/asset-key.ts#L1) · `ASSET_KEY` · lines 1-2
- [`apps/api-gateway/src/tenant-config/assets.ts`](../../../../../apps/api-gateway/src/tenant-config/assets.ts#L14) · `registerTenantAssetRoute` · lines 14-52
- [`apps/feature-flag-service/src/TenantConfigRead.cs`](../../../../../apps/feature-flag-service/src/TenantConfigRead.cs#L75) · `GetPublishedLogo` · lines 75-84
