# Spec Delta

## MODIFIED Requirements

### Requirement: Tenant config read

Configuration reads MUST verify current membership, roles and stored appearance before returning tenant data.

The local rules R-262-1 through R-262-6 apply.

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

#### Scenario: Role removal

- **WHEN** the signed tenant still matches but the stored membership has fewer roles than the token
- **THEN** the service returns permission denied without exposing tenant settings.

### Requirement: Tenant appearance and logo operator tool

The operator tool MUST enforce versioned appearance updates and protect already published assets. Operator credentials MUST identify the actor. Each appearance mutation MUST include an audit record in the same transaction, including logo changes. An audit failure rolls back the entire write.

The local rules R-263-1 through R-263-9 apply.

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

#### Scenario: Concurrent editors

- **WHEN** two operators start from the same version and the first commits
- **THEN** the second write conflicts and cannot replace the first operator's branding.

#### Scenario: Logo audit write fails

- **WHEN** a replacement logo passes validation but its audit record cannot be persisted
- **THEN** the old logo, reference counts and appearance version remain unchanged.

#### Scenario: Removing a logo while over budget

- **WHEN** an authorized operator unpublishes a logo at the current version and the remaining projection still exceeds 4 KiB gzip
- **THEN** the size check alone cannot block removal. The version, audit and reference-count safeguards still apply.

### Requirement: Audited tenant settings writer

The audited writer MUST couple authorization and optimistic concurrency with an atomic audit record. It MUST use a separate write-capable identity. The read-only evaluation process MUST never acquire write privileges.

The local rules R-264-1 through R-264-9 apply.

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

#### Scenario: Lost acknowledgement

- **WHEN** the transaction commits but its response is lost and the bounded audit lookup finds the audit ID
- **THEN** the writer confirms the original transaction without issuing another replacement or duplicate audit record.

#### Scenario: Read-only evaluator

- **WHEN** a settings write is attempted with evaluation-only credentials
- **THEN** the operation is denied before mutation and the evaluator gains no additional privileges.
