# Independent static review of persisted data

Snapshot `a5450f3765ec9b7ad77e46a852a12a47a42aa769`. Compared [entity inventory](../contracts/entity-inventory.csv), [schema](../contracts/database-schema.md) and [flow diagrams](../architecture/data-flow.md) against production C# declarations and integration call sites. Re-enumerated Entity attributes in apps and packages excluding tests. Matched 15 of 15 declarations to distinct rows, 12 platform and 3 tenant. Compared collection constants, constructor and additional public serialized fields, logical types, nullable marks, unique and due attributes, scope and write policy. No missing or extra row found. This measures declared models only. It cannot establish deployment, stored values, live indexes or transaction outcomes.

## Cross-checks by logical collection

Source prefixes below are A = `apps/auth-service/src/auth-service/`, F = `apps/feature-flag-service/src/`, O = `apps/feature-flag-service/ops/`, D = `packages/dotnet/`. Declaration paths are recorded per row in the CSV. These are supplementary consumer checks.

| Collection | Observed use and limits | Consumer evidence |
|---|---|---|
| auth_store_version | Reads or creates marker at version 1 before expiry migration checks. Compatible-writers mode still checks the marker. | A Program.cs:56–69, AuthStoreVersion.cs:17–38 |
| users | Account insert and lowercase key lookup align with unique EmailKey. Presence of that physical index is unverified. | A Stores.cs:25–50 |
| memberships | User ID lookup returns assignments. Feature reads require exactly one matching tenant and the same role set. | A Stores.cs:56–60, F FlagEvaluation.cs:39–51 |
| devices | User plus thumbprint identifies a registration. Existing revoked entries block login. | A Devices.cs:38–49,79–90,137 |
| device_proofs | Thumbprint alone identifies the bucket. Proof reservation precedes a separate device write. A later failure may leave the reservation. | A Devices.cs:51–85 |
| refresh_families | Issuance inserts a digest and seven-day session expiry. Startup can backfill the dedicated expiry from the embedded session. | A RefreshTokens.cs:45–51, Program.cs:62–63 |
| refresh_logout_intents | Intent references a family by ID, with separate duplicate and read checks. No cross-document foreign key observed. | A RefreshTokens.cs:221–223,355 |
| feature_flags | Snapshot ID, schema 1, nonempty revision and bounded distinct definitions checked on read. Tenant override read is separate. | F FlagEngine.cs:60–75,119–167 |
| tenant_activation_authority | Shared current-plan lookup participates in admission changes. The authority argument can be null. | D Atlas.Data.Abstractions/TenantRegistry.cs:12–24,41–49, Atlas.Data/TenantMigrationPlan.cs:73–75 |
| tenants | Activation replaces a claimed registration at a registry version. Service reads compare admitted version and tenant ID. | D Atlas.Data/TenantProvisioningCoordinator.cs:263–268, F TenantConfigRead.cs:34–49 |
| __atlas_tenant_probe | Activation generates an ID and stages insert and delete with registry update. A successful activation need not leave a probe row. | D Atlas.Data/TenantProvisioningCoordinator.cs:263–268 and TenantProvisioningCoordinator.Adoption.cs:79–95 |
| tenant_settings | Flag and appearance use distinct IDs. Config reader checks schema, branding and absent overrides. | F FlagEngine.cs:134, TenantConfigRead.cs:37–43 |
| tenant_settings_audit | Successful edit stages replacement and event together. Ambiguous failure can trigger event-ID confirmation. No mapped writer endpoint established. | D Atlas.TenantSettings.Contracts/V1/SettingsAuditCommit.cs:8–21, F SettingsWriter.cs:85–117 and Program.cs:45–46 |
| published_tenant_logos | Publication changes link and appearance in one batch. Reader checks URL against the tenant publication link. | O LogoPublication.cs:49–82, F TenantConfigRead.cs:57–68 |
| published_logo_assets | Shared content ID, reference increment or decrement and last-reference deletion. Reader rejects invalid content and hides zero references. | O LogoPublication.cs:57–82, F TenantConfigRead.cs:75–86, D Atlas.TenantSettings.Contracts/V1/PublishedLogo.cs:12–35 |

## Corrections and integration limits

1. Interpret authority as an **optional shared check**. A mandatory authority-to-registration cardinality would overstate the implementation. A missing authority has a nullable plan ID in the comparison. Likewise the provisioning probe represents **transient work**. The activation path deletes the probe within the same unit.
2. Settings audit coverage applies to SettingsAuditCommit. LogoPublication updates appearance through its own batch without staging that event. No universal audit guarantee follows. SettingsWriterRegistration.cs defines an extension, while the reviewed feature host maps only read services. Writer reachability remains open.
3. The account sequence condenses a failure boundary. Gateway `apps/api-gateway/src/auth/memberships.ts:58–end` creates a session before reading membership summaries, then tries cleanup on failure. Device reservations, refresh issuance, session store and cookie delivery have no demonstrated common transaction.
4. Mongo projection and counter checks agree with the schema. See D Atlas.Data.MongoDb/MongoEntity.cs:46–103, MongoDatabaseRegistry.cs:322–329 and MongoCommit.cs:9,37–47,91–106,160–165. Revisions can advance before a commit. Due projections support scheduling and do not prove TTL removal.
5. Non-entity state has separate lifetimes. Gateway RecordData and process caches are distinct (`apps/api-gateway/src/auth/session-store.ts:11–39`). The Redis adapter consumes proofs through sorted-set and expiry operations and evaluates conditional writes (`redis-session-store.ts:30–31,60,97`). Browser tenant storage order and IndexedDB key persistence agree with `apps/admin-portal/src/stores/tenant.ts:19–20,131–137` and `packages/utils/pure-utils/src/request/secure.ts:12–26`. No persistence or recovery test was performed.
