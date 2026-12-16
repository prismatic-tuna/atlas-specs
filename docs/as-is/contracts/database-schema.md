# Data architecture at a5450f3765ec9b7ad77e46a852a12a47a42aa769

[Entity inventory](entity-inventory.csv) covers all 15 C# records marked with Entity in application and shared production sources. Twelve use platform scope and three use tenant scope. It lists identifiers, field types, nullability, secondary keys, write policies, ownership by declaring module and source locations. Test models and the benchmark collection are excluded. Names denote logical collections. Live databases, indexes, migration execution and external writers were not inspected.

## Entity relationships

Lines describe application lookups or embedded references. No database-enforced foreign keys were identified. A reference can survive a failed lookup. Tenant settings are partitioned by database, so their Id is only meaningful with a tenant context.

```mermaid
erDiagram
  users ||--o| memberships : "user ID"
  memberships }o--o{ tenants : "embedded TenantId"
  users ||--o{ devices : UserId
  devices }o--o| device_proofs : Jkt
  devices ||--o{ refresh_families : "UserId and DeviceJkt"
  refresh_families ||--o| refresh_logout_intents : "family ID"
  tenant_activation_authority |o--o{ tenants : "plan check"
  tenants ||--o{ tenant_settings : "database scope"
  tenants ||--o{ tenant_settings_audit : TenantId
  tenants ||--o{ __atlas_tenant_probe : "transient provisioning check"
  tenant_settings ||--o{ tenant_settings_audit : Namespace
  feature_flags ||--o{ tenant_settings : "flag override keys"
  tenants ||--o| published_tenant_logos : "tenant ID"
  published_logo_assets ||--o{ published_tenant_logos : AssetId
  auth_store_version {
    string Id PK
    int Version
  }
```

Key evidence includes `apps/auth-service/src/auth-service/` Stores.cs:56–60, Devices.cs:38–81 and 137, RefreshTokens.cs:221–223, and `apps/feature-flag-service/src/TenantConfigRead.cs` lines 23–79. The version marker guards writes independently of entity IDs. Device proof buckets use JKT alone, unlike user-specific device rows. The flag relationship concerns the flags namespace only. It does not imply an override exists for each definition.

## Embedded types and constraints

Types below use CLR notation. JSON field aliases follow the attributes in the inventory's source files. A nullable field may be omitted depending on serializer attributes.

|Container|Embedded shape and constraints|
|---|---|
|Account.Password|PasswordHash has byte arrays Salt and Digest and integer MemoryKiB, Iterations and Parallelism. Account.EmailKey initializes from invariant lowercase Email and carries the unique attribute. See Passwords.cs:7 and Stores.cs:6–11 in Auth.|
|MembershipDoc.Memberships|Each TenantMembership has string TenantId and string arrays Roles and Permissions. The document key identifies the user. See Atlas.Auth.Contracts/V1/MembershipDoc.cs.|
|DeviceDoc and DeviceProofDoc|DeviceRegistration carries string Jkt, bool Revoked and DateTimeOffset CreatedAt and LastSeenAt. DeviceProofEntry contains string ProofId and DateTimeOffset ExpiresAt. The document expiry tracks the maximum reservation expiry. See Devices.cs:9–23,71.|
|RefreshFamilyDoc.Session|RefreshSession stores string UserId and DeviceJkt and DateTimeOffset ExpiresAt. Family states are Active, Processing, RevokePending and Revoked. Recovery and expiry have independent due keys. See RefreshTokens.cs:7–24.|
|TenantRegistration|State is Provisioning, Active, Migrating, Suspended or Deprovisioning. CommercialPlan is optional JSON. The internal intake guard is used to check authority during updates. It is outside the public document shape. See Atlas.Data.Abstractions/TenantRegistry.cs:3–55.|
|PlatformFlags.Definitions|FlagDefinition stores string Key and Type, required boolean TenantEditable and ClientVisible, JSON SafeDefault, FlagRule GlobalDefault, optional map of plan names to rules, optional string array Variants and boolean KillSwitch. Rule carries optional JSON Value and optional Rollout. Rollout contains integer Version, string SubjectKind and an array of string Variant and integer Weight pairs. Unmapped JSON members are rejected. See FlagEngine.cs:12–45.|
|TenantSettingsDocument|Id accepts flags or appearance. Current schema version is 1. Overrides map names to JSON values. TenantAppearance contains strings Locale and Currency, string map Branding, optional string TimeZone and optional TenantLogo with string Url and Alt. All three record levels accept extension data. See Atlas.TenantSettings.Contracts/V1/TenantSettingsDocument.cs.|
|PublishedLogoAsset|Validation requires positive references and 1–262144 bytes. The ID combines lowercase SHA-256 hex with png, webp or svg extension. See PublishedLogo.cs:9–35.|
|SettingsAuditEvent|Outcome is computed as success. Old and new values are nullable JSON. Insert-only policy protects the repository interface. It does not establish retention or tamper protection outside that interface. See SettingsAuditEvent.cs and Atlas.Data.Abstractions/EntityAttribute.cs:13–32.|

## MongoDB representation

Paths here are relative to `packages/dotnet/Atlas.Data.MongoDb/`. MongoSettings.cs validates platform database and tenant prefix names. MongoDatabaseRegistry.cs selects the database and reserves provider collections. MongoEntity.cs:23–108 requires a nonempty string Id and checks round-trip identity. The BSON envelope uses string primary key `_id`, long revision `_v` and a JSON **string** named `document`. Embedded fields in the CSV are logical payload fields, not separately queryable BSON fields.

- `unique.EmailKey` is an ascending unique key with simple collation. Each DueIndex creates an ascending compound key on `due.<property>` followed by `_id`. The first part stores a BSON date and remaining UTC ticks. Missing nullable dates have no projected date. These are scheduling indexes without TTL deletion.
- Registry work uses ascending `tenantWork.state` and `tenantWork.threshold`. Threshold is the schema version for active rows, otherwise retry UTC ticks or the maximum long. See MongoDatabaseRegistry.cs:281–297.
- Per database, `__atlas_versions` stores a counter keyed by the string _v and increments its long _v before applying non-delete writes. Gaps are possible after failed writes. Per tenant, `__atlas_tenant_fence` has 16 stripes keyed by integers 0–15 with epoch, active and a touch ObjectId on update. See MongoDatabaseRegistry.NextVersionAsync and MongoCommit.cs:9–10,37–47,92–99,149–165.
- Tenant provisioning creates or verifies manifest indexes outside the migration transaction. Request-time verification fails unavailable on incompatible definitions. Platform indexes are initialized for declared types. See README.md and MongoDatabaseRegistry.cs. Verification against a running cluster is outstanding.

## Transactions and lifecycle

1. **Admission and migration.** TenantRegistry.cs:166–199,240 rejects schema decreases, transitions out of deprovisioning and ordinary admission outside Active. Atlas.Data/TenantProvisioningCoordinator.cs and TenantMigrationPlan.cs coordinate claims, deadlines, progress and plan adoption. MongoCommit.cs:47–116 uses a transaction for registry changes, tenant writes and batches. Tenant writes touch one stripe matching the admitted epoch and active status. Registry changes update all stripes. Migration work can use inactive admission and commit progress alongside document changes. The provider README describes snapshot and majority semantics. An ordinary single non-registry platform write bypasses the batch transaction. In memory, Atlas.Data.InMemory/InMemoryStore.cs:165 onward serializes commits under a process lock. Process loss discards that store.
2. **Settings writes.** Atlas.TenantSettings.Contracts/V1/SettingsAuditCommit.cs requires fresh work bound to the same admitted scope. It replaces settings at the expected revision and inserts a success event in one commit. VersionedDelete requires an expected revision for deletes. In a separate operational path, apps/feature-flag-service/ops/LogoPublication.cs:9–82 batches appearance replacement, publication link changes, and asset reference updates or deletion at the last reference. This path does not stage a SettingsAuditEvent in that method. Audit completeness across writers remains open.
3. **Auth cleanup.** AuthStoreVersion.cs uses the auth marker at version 1. Program.cs:50–70 checks it, then verifies family and proof expiry unless compatible-writer mode is selected. Explicit backfill derives missing dates and exits. AuthExpiryWorker.cs:28–71,102–148 checks migration readiness and performs fenced versioned deletes. RefreshTokens.cs and RefreshRecoveryWorker.cs maintain separate logout intent and retry state. Atomicity across an entire login, Redis and the Auth database is unproven.
4. **Migration history.** The Auth migrations.lock is empty. MigrationLockTests.cs explicitly expects a platform-only host without a tenant plan or worker. The independent Atlas.Data.Tests/migrations.lock contains a test step from v2 to v3. That fixture is insufficient evidence of a deployed upgrade. Git history for both locks reaches the available initialization commit 20d25ef. Deployment ledgers, backfill completion, retention periods and physical tenant erasure remain unknown.

## Non-repository storage

Gateway `apps/api-gateway/src/auth/session-store.ts` defines RecordData with string version, userId and refreshToken, string device jkt and origin, login memberships, numeric refreshExpiresAt, nextRefreshAt, lastSeenAt and absoluteExpiresAt, and optional rotation with string owner and numeric deadline. Process caches hold access, permissions and pending exchanges. open-session-store.ts chooses memory or Redis. redis-session-store.ts uses Lua compare operations, proof sorted sets and expiry. Atomic script execution is local to Redis. Browser tenant selection checks session then local storage in `apps/admin-portal/src/stores/tenant.ts` lines 19–20,131–137. The shared request library opens IndexedDB atlas-device-key version 1 with a keys store for an origin-scoped P-256 device key in `packages/utils/pure-utils/src/request/secure.ts` lines 12–48. Use by every consuming browser application is unconfirmed.

The activation authority is optional during the plan comparison (packages/dotnet/Atlas.Data.Abstractions/TenantRegistry.cs:41–49). The tenant probe has a transient lifecycle. The adoption transaction inserts and deletes the probe alongside registration replacement (packages/dotnet/Atlas.Data/TenantProvisioningCoordinator.Adoption.cs:79–95). A successful probe does not imply a retained child record.
