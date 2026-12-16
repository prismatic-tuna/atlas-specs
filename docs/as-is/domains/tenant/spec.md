# DOM-TENANT · Tenant operations and presentation

These observations describe code paths. Test references identify static coverage candidates. Production deployment and operator entitlement are unresolved.

```mermaid
stateDiagram-v2
  [*] --> Provisioning: start registration
  Provisioning --> Active: indexes and target schema ready
  Active --> Migrating: queue newer plan
  Migrating --> Migrating: checkpoint batch
  Migrating --> Active: complete plan and activate
```

## FEAT-TENANT-001 · Provision and migrate tenant data

```text
ID: REQ-TENANT-001
Title: Check tenant readiness and version before advancing work
Status: VERIFIED
Confidence: HIGH

Description:
  Purpose: Keep tenant storage compatible with the active manifest.
  Actors and permissions: Internal lifecycle caller with registry authority.
  Preconditions: Configured registry, manifest, clock and index provisioner.
  Trigger: ProvisionAsync, QueueMigrationAsync or due-work scan.
  Main flow: Start a registration, claim by version, provision indexes,
    activate when ready and confirm active schema and probe completion.
  Alternative: An already active matching tenant can return its version
    after authority and completed-probe checks. Due scans resume work.
  Failure: Stale expected version yields ConcurrencyConflict. Incompatible
    checkpoints yield Unavailable. A pending batch can need another scan.
  BR-TENANT-001: Only eligible active rows enter explicit migration.
  Validation: Check tenant ID, pinned plan, target and checkpoint coherence.
  Postcondition and state: Successful provisioning returns the active row
    version. Partial processing can persist a cursor or a released claim.
  Side effects: Index creation and data batches. A one-minute claim bounds
    ownership and the work token allows at most 30 seconds per attempt.

Acceptance Criteria:
  Given an active tenant and an obsolete registration version
  When the coordinator queues a migration with that version
  Then it returns ConcurrencyConflict before queueing.

Evidence:
  - File: packages/dotnet/Atlas.Data/TenantProvisioningCoordinator.cs
    Symbol: ProvisionAsync, QueueMigrationAsync, RunDueAsync, ProcessAsync
    Lines: 40-132, 170-244
Test: packages/dotnet/Atlas.Data.Contracts.Tests/TenantMigrationContract.cs
Related Requirements:
  - REQ-TENANT-002
  - REQ-FLAGS-001
Open Questions:
  - Which deployments enable discovery and who initiates explicit migrations?
```

## FEAT-TENANT-002 · Retrieve tenant appearance

```text
ID: REQ-TENANT-002
Title: Reauthorize tenant configuration before conditional delivery
Status: VERIFIED
Confidence: HIGH

Description:
  Purpose: Supply the selected tenant's locale, currency and branding.
  Actors and permissions: Signed-in member with a single matching assignment
    whose current role set equals the token roles.
  Preconditions: Mounted config route, tenant client and admitted tenant.
  Trigger: GET /api/tenant/config with x-tenant-id.
  Main flow: Authenticate, validate the selector, obtain an audience-scoped
    token, verify membership, read appearance and compare registry versions.
    Project the response, hash its bytes and recheck session activity.
  Alternative: Label falls back to tenant ID. Logo and time zone are optional.
  Failure: Invalid selector returns 403. Role mismatch causes permission
    denial. Inconsistent published logo references cause RPC unavailability.
  BR-TENANT-002: Evaluate cache conditions after checking the active session.
  Validation: Selector matches ^[a-z0-9-]{1,48}$. Logo URL must correspond
    to the publication index. Alt text excludes controls and is no
    more than 160 UTF-16 code units.
  Postcondition and state: JSON or a bodyless 304. No appearance mutation.
  Side effects and dependencies: Auth token handling, settings and registry
    reads, private revalidation headers and SHA-256 entity tag.

Acceptance Criteria:
  Given an authorized request and an unchanged configuration
  When If-None-Match carries the matching weak tag
  Then the gateway returns 304 with the current ETag.

Evidence:
  - File: apps/api-gateway/src/tenant-config/route.ts
    Symbol: registerTenantConfigRoute
    Lines: 15-65
  - File: apps/feature-flag-service/src/TenantConfigRead.cs
    Symbol: GetConfig
    Lines: 15-72
Test: apps/api-gateway/src/tests/tenant-config-contract.ts
Related Requirements:
  - REQ-TENANT-003
  - REQ-TENANT-004
Open Questions:
  - Which production host supplies the tenant client?
```

## FEAT-TENANT-003 · Seed appearance and manage publication

```text
ID: REQ-TENANT-003
Title: Protect appearance and logo writes with expected versions
Status: VERIFIED
Confidence: HIGH

Description:
  Purpose: Maintain branding and shared media references.
  Actors and permissions: CLI operator with storage access. Tenant admission
    is checked. No interactive role check appears in the entry point.
  Preconditions: Configured data host, valid tenant and command operands.
  Trigger: Seed, logo publish or logo unpublish invocation.
  Main flow: Validate seed through Node, admit tenant and insert a new
    document or replace the expected version while preserving prior logo.
  Alternative: Publishing checks media and config budget. Changing assets
    updates appearance, index and asset reference counts in one batch.
    Unpublishing can delete the last reference and corresponding asset.
  Failure: Usage or validation error exits 2. Failed admission or write
    exits 1. A stale version blocks the requested replacement.
  BR-TENANT-003: Only seed accepts new. Other versions must be positive.
  Validation: Seed must omit logo and additional fields and supply locale,
    currency and branding. Reject control characters or alt length over 160.
  Postcondition and state: Success exits 0. Appearance or publication state
    changes. Shared assets can survive a single tenant's unpublish.
  Side effects and dependencies: Node validation, media processing,
    tenant repository and publication batch. Separate from SettingsWriter.

Acceptance Criteria:
  Given a current appearance with a logo
  When a valid seed replacement succeeds against the current version
  Then the previously stored logo remains attached.

Evidence:
  - File: apps/feature-flag-service/ops/Program.cs
    Symbol: top-level command dispatch and WriteAsync
    Lines: 12-119
  - File: apps/feature-flag-service/ops/LogoPublication.cs
    Symbol: UpdateAsync
    Lines: 12-82
Test: apps/feature-flag-service/tests/LogoPublicationContract.cs
Related Requirements:
  - REQ-TENANT-004
  - REQ-FLAGS-002
Open Questions:
  - Who authorizes CLI use and records seed replacements outside this host?
  - Publication tests cover media behavior. Direct seed preservation coverage needs confirmation.
```

## FEAT-TENANT-004 · Serve published logos

```text
ID: REQ-TENANT-004
Title: Deliver valid referenced media by public asset ID
Status: VERIFIED
Confidence: HIGH

Description:
  Purpose: Render a published tenant logo via a reusable URL.
  Actors and permissions: Public HTTP reader. This handler takes no session.
  Preconditions: Mounted asset route and logo RPC client.
  Trigger: GET /api/tenant/assets/:assetId.
  Main flow: Validate key, fetch published bytes, check size, select MIME
    by extension and return the binary content with sandbox and nosniff.
  Alternative: A shared asset remains available while still referenced.
  Failure: Malformed key or missing or zero-reference asset yields 404.
    Unexpected RPC failure or invalid payload size yields 503.
  BR-TENANT-004: Only positive-length payloads up to 256 KiB are delivered.
  Validation: 64 lowercase hex digits and png, webp or svg extension.
  Postcondition and state: No storage write. A successful response permits
    public immutable caching for 31,536,000 seconds. Errors specify no-store.
  Side effects and dependencies: Asset repository read. Cached copies can
    outlive removal from origin.

Acceptance Criteria:
  Given a syntactically valid asset ID with zero references
  When a reader fetches it from the origin
  Then the gateway maps RPC NotFound to HTTP 404 with no-store.

Evidence:
  - File: apps/api-gateway/src/tenant-config/asset-key.ts
    Symbol: ASSET_KEY
    Lines: 1-2
  - File: apps/api-gateway/src/tenant-config/assets.ts
    Symbol: registerTenantAssetRoute
    Lines: 14-52
  - File: apps/feature-flag-service/src/TenantConfigRead.cs
    Symbol: GetPublishedLogo
    Lines: 75-84
Test: apps/api-gateway/src/tests/tenant-config-contract.ts
Related Requirements:
  - REQ-TENANT-002
  - REQ-TENANT-003
Open Questions:
  - What revocation timing do operators expect for already cached logos?
```
