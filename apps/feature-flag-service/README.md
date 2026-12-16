# Atlas.FeatureFlagService

The internal audited settings writer is opt-in via `AddAuditedSettingsWriter` on a writable host using the shared tenant settings policy. Set `ATLAS_DATA__RunTenantWork=false`; the writer rejects startup configuration that enables tenant lifecycle work. Use a dedicated Mongo role without tenant control-plane write privileges. The Development RPC host remains read-only and exposes no settings mutation. The trusted caller verifies the actor token before invoking the writer, which rechecks current membership and namespace permissions. Configure the real appearance validator before permitting that namespace.

A confirmed commit triggers the invalidation hook; readers must still honor their TTL if notification fails. The writer makes a bounded audit-ID confirmation read after an ambiguous acknowledgment, even if the request has been canceled. An unconfirmed result is not evidence of rollback; if the caller receives the audit ID it can reconcile in the admitted tenant, never by replaying the write. A process crash or response loss can prevent the caller from receiving the ID.

Run `ASPNETCORE_ENVIRONMENT=Development dotnet run --project apps/feature-flag-service/src`. The service binds only `localhost:5002` (h2c); it does not start outside Development. For each request it fetches Auth's public signing keys from `127.0.0.1:5001` over h2c with a two-second deadline, without a proxy, redirects, or non-loopback fallback. Neither listener is a production transport. Run only on a trusted development machine.

`atlas.featureflag.v1.FeatureFlagService/Evaluate` requires one `authorization: Bearer <token>` header with an Auth-issued `atlas-feature-flag-service` token. `tenant_id`, `x-tenant-id`, and `x-user-id`, if supplied, must match the signed identity; caller-provided `x-roles` is rejected. Current membership and roles are checked per request against Auth's platform membership document, then the verified tenant is admitted. Successful evaluation returns only client-visible values and the platform revision. Missing, unreadable, or invalid data returns `EVALUATION_UNAVAILABLE` with only code-registered public defaults and no revision. If no defaults are registered, the degraded result is empty and missing flags are disabled. Private definitions are never returned. Flags are not authorization decisions.

For a working two-process Development setup, Auth and Flags must use the same Mongo platform database. The tenant owner registers `TenantSettingsPolicy.AddTenantSettingsStorage` and follows the [data-layer plan activation runbook](../../docs/data-layer.md#tenant-provisioning). Use `TenantSettingsPolicy.Plan.GetId(TenantSettingsPolicy.Manifest)` for the registry authority and `ATLAS_DATA__TenantActivationPlan` on the owner, Flags, and Auth. Flags refuses startup if the configured or active registry plan differs. Auth stays platform-only; `ListMyMemberships` uses the same schema range and history without opening tenant databases. If plan or authority verification fails, the membership RPC fails closed without blocking unrelated Auth operations or startup. Auth deployments without a tenant activation plan retain manifest-only behavior. The shared v1 policy includes both settings and the audit collection; it has no previous releases.

Give Flags only collection-scoped `find` on `memberships`, `tenants`, `tenant_activation_authority`, and `feature_flags`, and `find`/`listIndexes` on `tenant_settings` in the admitted tenant databases. Memory processes do not share data; the Memory contract uses a shared fixture. No tenant settings, registry or flag writes are enabled in this host.

In Development, the gateway’s separate `GET /api/flags` route requires its existing session cookie, device proof, and `X-Tenant-ID`. It returns only `{ flags, degraded }` with `Cache-Control: private, no-store`. Cache entries expire after at most 15 seconds and never outlive the token or session. The gateway checks `GetRevision` with the same dedicated audience and live membership/admission gates before serving any hit, then rechecks the session version. The internal revision covers the platform, trusted registry and tenant override storage versions; it is never exposed over HTTP. A denied, timed-out, or unverifiable probe cannot serve a cached result. The gateway performs no RPC retries.

Deploy the revision-capable Flags service before enabling the gateway route. Disable or roll back the gateway route before rolling Flags back to a version without `GetRevision`. If rolling back past the restrictive-plan evaluator, also verify that every served tenant has a recognized trusted plan or prevent fallback to permissive rules before routing traffic.

The gateway uses separate Auth exchange and signing-key cache capacity for flag reads and never rotates or invalidates a browser session due to a flag token exchange. Deploy Auth with `ExchangeFlagsToken` before enabling the route; the gateway never falls back to the legacy exchange when the method is unavailable. Auth validates the dedicated flags audience with a read-only refresh-family lookup. Stop and drain flag traffic before reverting Auth.

The dedicated audience identifies the Flags workload, not a single RPC: the existing tenant-config read RPC on that workload intentionally accepts the same audience and independently checks live membership, roles and tenant admission. The gateway does not return either bearer to clients.

Every flag read checks the gateway session and current membership/admission. Independent Auth refresh-family or device revocation is checked when minting a bearer, not during evaluation of a previously issued bearer. If the gateway session and membership remain valid, expiry of that bearer (at most ten minutes from issue) bounds this residual window; the 15-second snapshot TTL is not a bearer-revocation guarantee. Do not use flags for access control. A full flags proof bucket rejects new proofs with a retryable 503; duplicates remain denied.

Before promoting a plan-bound Auth instance, call `ListMyMemberships` with a membership token for an eligible account and confirm that an expected active tenant with a completed compatible probe is listed. Host health or a successful login alone cannot establish that the instance accepts the deployed authority. If the active plan differs from the shared plan, complete the authority and probe migration before routing membership traffic.

## Ops seed

Use Atlas.Data's `IRepository<PlatformFlags>` from the trusted seeding/migration process to insert the `feature_flags` document with ID `snapshot`. Replace the whole document with the observed storage version and a new `revision` whenever definitions or rules change. This makes the revision and rules atomic. The service caches only validated platform snapshots for at most 15 seconds, never extends an expired snapshot on read failure, and reads tenant overrides on every evaluation. The application does not include an authoring endpoint.

The document has `id`, `schemaVersion` (1), `revision`, and `definitions`. A definition has `key`, `type` (`boolean` or `variant`), `globalDefault`, `tenantEditable`, and `clientVisible`; it may also have `plans`, `killSwitch`, and a `variants` array for variant flags. Keep a type-valid `safeDefault` in every v1 definition for older readers: use `false` for booleans and a permitted safe variant for variant flags. The current evaluator never uses those stored defaults. Before routing traffic to a rolled-back reader, restore and verify a compatible snapshot if the legacy values have changed. A rule is either `{ "value": true }` (or a permitted variant string), or `{ "rollout": { "version": 1, "subjectKind": "tenant", "weights": [{ "variant": "control", "weight": 10000 }] } }`. `subjectKind` can instead be `user`. Ordered positive integer weights must total 10,000; each variant can appear once. Variants are enabled flag values with a variant string. A malformed snapshot never supplies normal evaluated values.

A kill switch returns the code-owned safe default ahead of an editable tenant override, the trusted commercial plan's rule, and the global default. Unregistered flags have a disabled, variant-free kill-switch default. Explicit public defaults are registered in `FlagDefaults.BuiltIn` by code changes, not seeded by ops; no product-specific defaults are registered yet. V1 has no user overrides; user-weighted rollouts are not overrides. Ops may set `commercialPlan` on the platform tenant record with the registry storage version. Plan keys contain only lowercase ASCII letters, digits, and hyphens (1–64 characters). A tenant with a missing, invalid, or unrecognized plan gets disabled values, except any active kill switch still returns its code-owned default. Tenant overrides and global rules cannot reopen flags on that path. A plan is recognized when defined in at least one flag's `plans` map; flags without a rule for that recognized plan still use their global rule. Only ops controls platform and registry writes.

Before seeding commercial plans, drain older registry writers and revoke their write access. Keep them fenced during rollback: an older writer can successfully replace the registry row and drop `commercialPlan` even when its storage version matches. If those writers must return, retain the trusted plan inventory, stop them again, and reconcile the plans through the current registry writer before relying on plan-based flags. Rolling back a read-only consumer does not erase the plan.

V1 rollouts hash the flag key, tenant ID, subject kind and subject ID in order, with each UTF-8 byte string prefixed by its four-byte unsigned big-endian length. The first four SHA-256 bytes, interpreted unsigned big-endian, are scaled by `floor(value * 10000 / 2^32)`. The resulting bucket selects a half-open interval in weight order. A tenant rollout uses the tenant ID as subject ID; a user rollout uses the verified user ID.

## Tenant config

`atlas.featureflag.v1.TenantConfigService/GetConfig` uses the same signed tenant identity, live membership/roles and read-only admission. It reads `tenant_settings/appearance` only after admission; grant the reader `find` and `listIndexes` on the provisioned tenant collection. Labels come only from `platform.tenants` and fall back to the tenant ID.

From the repository root, seed appearance for an already provisioned schema-1 tenant using operator write credentials (not the service's credentials):

```sh
npm run build -w @atlas/pure-utils
dotnet run --project apps/feature-flag-service/ops -- TENANT_ID new appearance.json
```

The JSON accepts `locale`, `currency`, `branding` and optional `timeZone`. Labels, logos and other fields are rejected. The tool runs the shared branding validator before opening the database. Use `new` to insert only if absent, or replace it with the exact current document version for a fenced CAS update. An appearance seed update preserves a previously published logo. The tool prints the new version; on conflict or an ambiguous outcome, reread before retrying. It does not provision tenants or change registry labels. Set `ATLAS_DATA__TenantActivationPlan` to the shared plan ID as for the other hosts; the one-shot seeder does not start the migration worker.

## Public logos

Use the same operator settings and an already seeded appearance:

```sh
dotnet run --project apps/feature-flag-service/ops -- logo publish TENANT_ID APPEARANCE_VERSION logo.png 'Atlas'
dotnet run --project apps/feature-flag-service/ops -- logo unpublish TENANT_ID APPEARANCE_VERSION
```

Publish checks actual media and limits bytes to 256 KiB. It decodes and re-encodes PNG/WebP as a single frame at up to 1024×1024 without copying source metadata. SVGs must use a passive shape-only subset: no declarations with external resources, styles, scripts, embedded images, links, or animation. The asset key hashes the bytes actually served.

The fenced transaction updates appearance, the per-tenant `published_tenant_logos` row and the count on `published_logo_assets`. Replacing or removing the last reference deletes the old asset; unpublish before removing a tenant's settings. Readers need `find` only on those two platform collections. Never publish sensitive material: existing immutable caches cannot be revoked. Membership summaries do not consume the index in this slice.

Build `@atlas/pure-utils` before publishing. The operator command checks the candidate config with the gateway's JSON/gzip projection against the admitted registry version; a failed check leaves appearance and the index unchanged. Unpublish remains available if a later label change makes a config too large. Before rolling back to a reader that does not support logos, unpublish through the current operator command; do not remove index rows directly.

For the Memory and Mongo loopback contracts, build `@atlas/pure-utils`, run `npm run gen -w @atlas/api-gateway`, and run `ATLAS_TEST_MONGODB_URI=<disposable replica set URI> dotnet test apps/feature-flag-service`. The Mongo case is required, not skipped. Both cases exercise the actual gateway handler and config gRPC client.
