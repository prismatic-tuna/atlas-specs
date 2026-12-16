# Tenant Settings Specification

## Purpose

Protect tenant configuration reads, appearance assets and audited writes.

## Contract

### Rules 262

**Tenant config read** · [Acceptance](#requirement-262-tenant-config-read)

**Scope** — `TenantConfigRead.cs` in `apps/atlas-services/feature-flag-service/src/` and its tests

**Prerequisites** — The feature-flag-service gRPC host with verified access tokens (issuer `atlas-auth`, audience `atlas-feature-flag-service`) and live membership checks; the contract `proto/atlas/featureflag/v1/featureflag.proto` with `TenantConfigService.GetConfig` and `GetPublishedLogo`; `Atlas.Data` tenant admission; per-tenant `tenant_settings` with an `appearance` document; platform collections `tenants`, `published_tenant_logos` and `published_logo_assets`

- **R-262-1** `GetConfig` MUST verify the access token, then require exactly one membership entry for the token's tenant with the token's exact roles (`PERMISSION_DENIED` otherwise), then admit the tenant, before reading tenant data. Token failures MUST map to `UNAUTHENTICATED`, dependency failures to `UNAVAILABLE`.
- **R-262-2** The `appearance` settings document MUST be schema 1 with branding present and no overrides; anything else MUST return `UNAVAILABLE`.
- **R-262-3** The registry row MUST exist, match the tenant id, and have the storage version that admission saw; otherwise `UNAVAILABLE`.
- **R-262-4** The response MUST carry `schema_version` 1, `tenant_id`, `label` (registry label, else the tenant id), `locale`, `currency`, optional `time_zone`, `branding` and, when a logo is published, `logo_url` and `logo_alt`.
- **R-262-5** A logo MUST be returned only when the tenant's published-logo row exists, its asset id has a known media type (`png`, `webp`, `svg`), the stored URL equals `/api/tenant/assets/<asset id>`, and `logo_alt` is 1–160 chars without control characters. A mismatch MUST return `UNAVAILABLE`, not a config without the logo.
- **R-262-6** `GetPublishedLogo(asset_id)` MUST return the bytes of a published asset, `NOT_FOUND` for an unknown or malformed id, and need no tenant data.

### Rules 263

**Tenant appearance and logo operator tool** · [Acceptance](#requirement-263-tenant-appearance-and-logo-operator-tool)

**Scope** — `ops/Program.cs`, `ops/LogoPublication.cs`, `ops/LogoMedia.cs`, `ops/ConfigBudget.cs`, `ops/validate-seed.ts`, `ops/check-config-budget.ts`, `ops/normalize-raster.mjs`, and their tests

**Prerequisites** — A .NET 10 console project at `apps/atlas-services/feature-flag-service/ops/`; `Atlas.Data` with operator write credentials and a tenant activation plan; per-tenant `tenant_settings`; platform collections `published_tenant_logos` and `published_logo_assets`; the `@atlas/pure-utils` branding validator and the tenant config projection (JSON with a 4 KiB gzip budget), built before the tool runs

- **R-263-1** `ops -- <TENANT_ID> new|<version> appearance.json` MUST accept only `locale`, `currency`, `branding` and optional `timeZone`, run the shared branding validator before opening the database, and reject any other field.
- **R-263-2** `new` MUST insert only if absent; a version MUST replace only the document at exactly that version. The tool MUST print the new version, and on conflict or an ambiguous outcome tell the operator to reread before retrying.
- **R-263-3** Replacing appearance MUST keep a previously published logo.
- **R-263-4** `ops -- logo publish <TENANT_ID> <APPEARANCE_VERSION> <file> <alt>` MUST check the actual media type, limit input to 256 KiB, re-encode PNG and WebP as a single frame of at most 1024×1024 without source metadata, and accept SVG only in a passive shape-only subset (no external resources, styles, scripts, embedded images, links or animation).
- **R-263-5** The asset id MUST be the SHA-256 of the bytes that will be served, plus the media extension.
- **R-263-6** Publish MUST, in one fenced transaction, update the appearance logo, the tenant's `published_tenant_logos` row and the reference count in `published_logo_assets`; replacing or removing the last reference MUST delete the old asset.
- **R-263-7** Except for logo unpublish, the tool MUST build the candidate tenant config with the gateway's projection and fail, changing nothing, if it exceeds the 4 KiB gzip budget.
- **R-263-8** `ops -- logo unpublish <TENANT_ID> <APPEARANCE_VERSION>` MUST always be available, even when a config is over budget.
- **R-263-9** The tool MUST use operator credentials and never the services' read-only credentials, and MUST NOT start tenant migration work.
- **R-263-10** The target operator path MUST verify an attributable actor and write a restricted receipt in the same transaction as the appearance, publication and reference changes. Preserve a stable operation ID before sending a command. Receipt lookup requires the same authorized actor and tenant.
- **REQ-TENANT-003** The appearance CLI SHALL preserve the stored logo during a successful version-matched seed replacement. Only seed SHALL accept the new-record version marker.

### Rules 264

**Audited tenant settings writer** · [Acceptance](#requirement-264-audited-tenant-settings-writer)

**Scope** — `SettingsWriter.cs`, `SettingsWriterRegistration.cs` (`AddAuditedSettingsWriter`), `FlagOverrideValidator.cs` and their tests

**Prerequisites** — The feature-flag-service project; `Atlas.Data` with tenant admission, `IUnitOfWork` and per-tenant `tenant_settings` (documents `flags` and `appearance`) with an audit collection; the platform `memberships` document with roles and permissions per tenant; a validated platform flag snapshot

- **R-264-1** `AddAuditedSettingsWriter` MUST refuse to register unless tenant lifecycle work is disabled (`ATLAS_DATA__RunTenantWork=false`).
- **R-264-2** A write MUST be `{ tenantSelector?, namespace, path, value?, reason, expectedVersion }` from a verified actor. Namespace `flags` MUST need permission `settings.flags.write`; `appearance` MUST need `settings.appearance.write`; any other namespace MUST be denied.
- **R-264-3** The actor's live membership MUST have exactly one entry for the tenant with the actor's exact roles and the required permission; a selector for another tenant MUST be denied.
- **R-264-4** `path` and `reason` (at most 512 chars) MUST be non-empty and `expectedVersion` positive, else `Invalid`. Exactly one validator MUST be registered for the namespace.
- **R-264-5** The flag override validator MUST read a valid platform snapshot, deny a path that is not a `tenantEditable` flag, reject a value invalid for the flag's type, and treat a missing value as removing the override.
- **R-264-6** The replacement and its audit record (audit id, actor, path, old value, new value, reason, time) MUST be committed in one transaction conditioned on `expectedVersion`; a version mismatch MUST return `Conflict`.
- **R-264-7** After an ambiguous commit, the writer MUST make one bounded read for the audit id, even if the request was cancelled. Unconfirmed MUST return `Unavailable` with the audit id; it MUST NOT be treated as a rollback.
- **R-264-8** After a confirmed commit, the writer MUST call the invalidation hook with a two-second deadline; a failed notice MUST be logged and MUST NOT fail the write. Readers MUST still honour their cache lifetime.
- **R-264-9** Results MUST be `Committed` (with audit id), `Conflict`, `Invalid`, `Denied` or `Unavailable`.
- **REQ-FLAGS-002** The internal settings writer SHALL restrict typed flag overrides to tenant-editable definitions and reject an otherwise valid authorized edit with a stale expected version as Conflict before replacement.

## Requirements

### Requirement: 262 Tenant config read

Configuration reads MUST verify current membership, roles and stored appearance before returning tenant data.

Apply [the Tenant config read rules](#rules-262).

#### Scenario: AC-262-1 — Membership or roles fail verification

- **WHEN** membership or roles fail verification
- **THEN** A non-member, wrong roles or a failed admission never reads appearance.

_Verification_ — `dotnet test` in `apps/atlas-services/feature-flag-service/`

#### Scenario: AC-262-2 — Stored presentation data is malformed

- **WHEN** stored presentation data is malformed
- **THEN** Each malformed appearance, registry or logo case returns `UNAVAILABLE`.

_Verification_ — config read tests

#### Scenario: AC-262-3 — The tenant lacks a display label

- **WHEN** the tenant lacks a display label
- **THEN** A missing label falls back to the tenant id.

_Verification_ — config read tests

#### Scenario: AC-262-4 — A client requests a published logo

- **WHEN** a client requests a published logo
- **THEN** `GetPublishedLogo` returns bytes for a published id and `NOT_FOUND` otherwise.

_Verification_ — config read tests

#### Scenario: EX-262-1 — Role removal

- **WHEN** the signed tenant still matches but the stored membership has fewer roles than the token
- **THEN** the service returns permission denied without exposing tenant settings.

### Requirement: 263 Tenant appearance and logo operator tool

The operator tool MUST enforce versioned appearance updates and protect already published assets. Operator credentials MUST identify the actor. Each appearance mutation MUST include an audit record in the same transaction, including logo changes. An audit failure rolls back the entire write.

Apply [the Tenant appearance and logo operator tool rules](#rules-263).

#### Scenario: AC-263-1 — An operator supplies invalid branding

- **WHEN** an operator supplies invalid branding
- **THEN** Unknown fields and invalid branding are rejected before any database access.

_Verification_ — `dotnet test` in `apps/atlas-services/feature-flag-service/`

#### Scenario: AC-263-2 — A write uses a stale version

- **WHEN** a write uses a stale version
- **THEN** A stale version fails with a conflict and changes nothing.

_Verification_ — ops tests against a disposable Mongo replica set

#### Scenario: AC-263-3 — An operator submits an invalid image

- **WHEN** an operator submits an invalid image
- **THEN** Files above 256 KiB and active SVGs are rejected. Published PNG and WebP images contain one frame, no source metadata and at most 1024 pixels per side.

_Verification_ — `node --test` for `normalize-raster` and ops tests

#### Scenario: AC-263-4 — A candidate exceeds the asset budget

- **WHEN** a candidate exceeds the asset budget
- **THEN** An over-budget candidate leaves appearance and the logo index unchanged.

_Verification_ — ops tests

#### Scenario: AC-263-5 — The last asset reference is replaced

- **WHEN** the last asset reference is replaced
- **THEN** Replacing the last reference deletes the old asset.

_Verification_ — ops tests

#### Scenario: EX-263-1 — Concurrent editors

- **WHEN** two operators start from the same version and the first commits
- **THEN** the second write conflicts and cannot replace the first operator's branding.

#### Scenario: EX-263-2 — Logo audit write fails

- **WHEN** a replacement logo passes validation but its audit record cannot be persisted
- **THEN** the old logo, reference counts and appearance version remain unchanged.

#### Scenario: EX-263-3 — Removing a logo while over budget

- **WHEN** an authorized operator unpublishes a logo at the current version and the remaining projection still exceeds 4 KiB gzip
- **THEN** the size check alone cannot block removal. The version, audit and reference-count safeguards still apply.

#### Scenario: REQ-TENANT-003 — Protect appearance and logo writes with expected versions

- **GIVEN** a current appearance with a logo
- **WHEN** a valid seed replacement succeeds against the current version
- **THEN** the previously stored logo remains attached.

### Requirement: 264 Audited tenant settings writer

The audited writer MUST couple authorization and optimistic concurrency with an atomic audit record. It MUST use a separate write-capable identity. The read-only evaluation process MUST never acquire write privileges.

Apply [the Audited tenant settings writer rules](#rules-264).

#### Scenario: AC-264-1 — Lifecycle work conflicts with writer registration

- **WHEN** lifecycle work conflicts with writer registration
- **THEN** Registration fails when tenant lifecycle work is enabled.

_Verification_ — `dotnet test` in `apps/atlas-services/feature-flag-service/`

#### Scenario: AC-264-2 — Actor permissions or roles fail verification

- **WHEN** actor permissions or roles fail verification
- **THEN** Missing permission, changed roles or another tenant are denied.

_Verification_ — writer tests

#### Scenario: AC-264-3 — A flag override violates its definition

- **WHEN** a flag override violates its definition
- **THEN** Non-editable flags and invalid values are denied or invalid.

_Verification_ — writer tests

#### Scenario: AC-264-4 — The expected version is stale

- **WHEN** the expected version is stale
- **THEN** A stale `expectedVersion` returns `Conflict` and writes no audit record.

_Verification_ — writer tests against a disposable Mongo replica set

#### Scenario: AC-264-5 — Transaction acknowledgement is ambiguous

- **WHEN** transaction acknowledgement is ambiguous
- **THEN** An ambiguous commit is confirmed by audit id; an unconfirmed one returns the id.

_Verification_ — writer tests with a faulting store

#### Scenario: AC-264-6 — Cache invalidation fails after commit

- **WHEN** cache invalidation fails after commit
- **THEN** A failing invalidation hook still returns `Committed`.

_Verification_ — writer tests

#### Scenario: EX-264-1 — Lost acknowledgement

- **WHEN** the transaction commits but its response is lost and the bounded audit lookup finds the audit ID
- **THEN** the writer confirms the original transaction without issuing another replacement or duplicate audit record.

#### Scenario: EX-264-2 — Read-only evaluator

- **WHEN** a settings write is attempted with evaluation-only credentials
- **THEN** the operation is denied before mutation and the evaluator gains no additional privileges.

#### Scenario: REQ-FLAGS-002 — Validate and audit internal tenant flag edits

- **GIVEN** an authorized actor, admitted tenant and otherwise valid edit
- **WHEN** the expected version differs from the stored version
- **THEN** the writer returns Conflict before issuing the replacement.

### Requirement: OPS-1 Attributable operations

The operator path SHALL verify actor authority and expected version and commit a restricted receipt with each successful mutation. The receipt SHALL identify operation, actor, tenant and resulting version.

#### Scenario: AC-OPS1-1 — Stale operator edit

- **GIVEN** an operator has authority but presents an obsolete version
- **WHEN** the operation is submitted
- **THEN** the current data remains unchanged and no success receipt is issued.

### Requirement: OPS-2 Uncertain commit

The operator path SHALL retain a stable operation identifier and reconcile an uncertain result before retrying.

#### Scenario: AC-OPS2-1 — Confirmation lost

- **GIVEN** the write and receipt committed but the response was lost
- **WHEN** the same actor checks the operation identifier
- **THEN** the stored outcome is returned without applying another write.
