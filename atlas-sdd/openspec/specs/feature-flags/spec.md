# Feature Flags Specification

## Purpose

Evaluate flags deterministically for a verified identity and admitted tenant.

## Contract

### Rules 260

**Flag model and evaluation** · [Acceptance](#requirement-260-flag-model-and-evaluation)

**Scope** — `FlagEngine.cs`, `FlagDefaults.cs`, `FlagSnapshotCache` and the `PlatformFlags` / `FlagDefinition` / `FlagRule` document types in the service; their unit tests

**Prerequisites** — A .NET 10 service project at `apps/atlas-services/feature-flag-service/src/`; `Atlas.Data.Abstractions` (`IRepository<T>`, versioned documents, Memory and Mongo providers, tenant access only after admission); a platform tenant registry row per tenant with an optional `commercialPlan` and a storage version; a per-tenant `tenant_settings` collection whose `flags` document holds `overrides`

- **R-260-1** The platform collection `feature_flags` MUST hold one document with id `snapshot`: `{ id, schemaVersion: 1, revision, definitions }`. A definition MUST have `key` (1–128 chars, unique), `type` (`boolean` or `variant`), `globalDefault` (a rule), `tenantEditable`, `clientVisible`, and MAY have `plans` (plan key → rule), `killSwitch` and, for variant flags, `variants` (1–128 chars each, unique). At most 256 definitions.
- **R-260-2** A rule MUST be either `{ value }` (a boolean for boolean flags, a listed variant for variant flags) or, for variant flags only, `{ rollout: { version: 1, subjectKind: "tenant" | "user", weights: [{ variant, weight }] } }` with positive integer weights totalling 10,000 and each variant at most once.
- **R-260-3** A snapshot that breaks any rule above MUST be rejected as a whole and never supply evaluated values.
- **R-260-4** The service MUST cache only validated snapshots, for at most 15 seconds, and MUST NOT extend an expired snapshot when a read fails. Tenant overrides MUST be read on every evaluation.
- **R-260-5** Only flags with `clientVisible` MUST be evaluated and returned.
- **R-260-6** Precedence per flag MUST be: (1) `killSwitch` → the code-registered safe default; (2) tenant has no recognised plan → disabled; (3) a valid tenant override, if `tenantEditable`; (4) the rule for the tenant's plan; (5) `globalDefault`.
- **R-260-7** A plan key MUST be 1–64 lowercase ASCII letters, digits or hyphens, and is recognised only when at least one definition's `plans` names it. A missing, invalid or unrecognised plan MUST give disabled values for every flag except active kill switches.
- **R-260-8** A tenant override MUST be a value valid for its flag's type. An invalid stored override, or a `flags` settings document of the wrong shape, MUST make the whole evaluation unavailable.
- **R-260-9** The v1 rollout bucket MUST be computed as: for the fields flag key, tenant id, subject kind, subject id, in order, append each UTF-8 byte string prefixed by its four-byte unsigned big-endian length; hash with SHA-256; read the first four bytes as an unsigned big-endian integer `v`; bucket = `floor(v * 10000 / 2^32)`. The bucket selects the variant whose half-open interval contains it, in weight order. Tenant rollouts use the tenant id as subject id; user rollouts the verified user id.
- **R-260-10** Safe defaults MUST be registered in code (`FlagDefaults`), never seeded. An unregistered flag's default MUST be disabled with no variant. When evaluation is unavailable, the result MUST be only the registered public defaults with no revision.
- **R-260-11** Every evaluation MUST also return a cache revision: SHA-256 over the snapshot revision and the storage versions of the snapshot, the tenant registry row and the tenant's `flags` settings document.
- **R-260-12** Each stored definition SHOULD keep a type-valid `safeDefault` for older readers; the evaluator MUST ignore it.
- **REQ-FLAGS-001** For a client-visible flag with valid inputs, evaluation SHALL apply the kill switch before any override. For a recognized plan without a kill switch, a valid tenant override SHALL take precedence over the plan rule and its global fallback.

### Rules 261

**Evaluation RPC** · [Acceptance](#requirement-261-evaluation-rpc)

**Scope** — `Program.cs`, `AccessTokens.cs`, `FlagEvaluation.cs` in the service; trust-boundary tests

**Prerequisites** — A .NET 10 gRPC service at `apps/atlas-services/feature-flag-service/src/`; the contract `proto/atlas/featureflag/v1/featureflag.proto` with `FeatureFlagService.Evaluate`, `FeatureFlagService.GetRevision` and `EvaluationStatus`; AuthService's `GetJwks` RPC; RS256 access tokens from issuer `atlas-auth` with audience `atlas-feature-flag-service`, claims `sub`, `tenantId`, `roles`, at most ten minutes long; the platform `memberships` document per user; tenant admission from `Atlas.Data`; a flag engine that evaluates a verified tenant and user

- **R-261-1** Every call MUST carry exactly one `authorization: Bearer <token>` header; anything else MUST return `INVALID_TOKEN`.
- **R-261-2** The service MUST fetch AuthService's JSON Web Key Set per request with a two-second deadline, keep only RSA `sig` RS256 keys, and return `TRANSPORT_UNAVAILABLE` when the RPC fails or `DEPENDENCY_UNAVAILABLE` when no usable key exists.
- **R-261-3** The token MUST validate with issuer `atlas-auth`, exactly the one audience `atlas-feature-flag-service`, RS256 only and zero clock skew. It MUST have an issue time not in the future, a lifetime of at most ten minutes, a `sub` of 1–128 chars, a valid `tenantId` and a `roles` array of non-empty strings. Failures map to `WRONG_AUDIENCE`, `EXPIRED_TOKEN` or `INVALID_TOKEN`.
- **R-261-4** A request `tenant_id` and the `x-tenant-id` and `x-user-id` headers, if given, MUST equal the signed identity, else `IDENTITY_MISMATCH`. A caller-supplied `x-roles` header MUST be rejected.
- **R-261-5** The user's platform `memberships` document MUST contain exactly one entry for the token's tenant with exactly the token's roles, else `MEMBERSHIP_DENIED`. An unreadable document MUST return `DEPENDENCY_UNAVAILABLE`.
- **R-261-6** Only after membership passes MUST the tenant be admitted; a failed admission MUST return `TENANT_NOT_ADMITTED`.
- **R-261-7** `Evaluate` MUST return `OK` with client-visible values, the snapshot revision and the cache revision, or `EVALUATION_UNAVAILABLE` with only registered defaults and no revisions. Private definitions MUST never be returned.
- **R-261-8** `GetRevision` MUST run the same checks and return only the cache revision, so a caller can test whether a cached result is still current.
- **R-261-9** The reader MUST start only with a matching active tenant plan and read-only access. Allow platform reads of `memberships`, `tenants`, `tenant_activation_authority`, `feature_flags`, `published_tenant_logos` and `published_logo_assets`. Restrict tenant reads and index inspection to `tenant_settings` after admission. Never grant lifecycle or settings writes.
- **R-261-10** The service MUST serve gRPC on port 8080 and `GET /healthz`, and log no tokens, membership lists or flag values.

## Requirements

### Requirement: 260 Flag model and evaluation

Flag evaluation MUST be deterministic for the admitted tenant. Degraded public defaults MUST NOT authorize access or carry a cache revision.

Apply [the Flag model and evaluation rules](#rules-260).

#### Scenario: AC-260-1 — A snapshot violates its schema

- **WHEN** a snapshot violates its schema
- **THEN** Every invalid snapshot case in R-260-1 to R-260-3 is rejected and returns only defaults.

_Verification_ — `dotnet test` in `apps/atlas-services/feature-flag-service/`

#### Scenario: AC-260-2 — Several flag rules match

- **WHEN** several flag rules match
- **THEN** The kill switch wins first. An unknown plan disables the flag. Otherwise the first applicable editable override, plan rule or global default wins.

_Verification_ — engine tests

#### Scenario: AC-260-3 — A fixed subject enters a rollout

- **WHEN** a fixed subject enters a rollout
- **THEN** Fixed vectors for `BucketV1` match the documented algorithm.

_Verification_ — engine tests

#### Scenario: AC-260-4 — A cached snapshot expires

- **WHEN** a cached snapshot expires
- **THEN** An expired cached snapshot is not served after a failed read.

_Verification_ — engine tests with a fake clock

#### Scenario: AC-260-5 — The snapshot revision changes

- **WHEN** the snapshot revision changes
- **THEN** The cache revision changes when any of its four inputs changes.

_Verification_ — engine tests

#### Scenario: EX-260-1 — Degradation during protected access

- **WHEN** evaluation fails and a public default enables a visible feature for a user without permission
- **THEN** the user still cannot perform the protected operation and receives no usable evaluation revision.

#### Scenario: REQ-FLAGS-001 — Resolve client-visible flags within an admitted tenant

- **GIVEN** valid inputs, a recognized plan and a client-visible killed flag
- **WHEN** an admitted member requests flags with a valid override present
- **THEN** evaluation selects the configured safe default before the override.

### Requirement: 261 Evaluation RPC

The evaluation service MUST authenticate its own audience and verify current membership before computing flags. Dependency failures and failed admission MUST NOT be converted into successful default responses.

Apply [the Evaluation RPC rules](#rules-261).

#### Scenario: AC-261-1 — A bearer token is invalid

- **WHEN** a bearer token is invalid
- **THEN** Missing, duplicate, malformed, wrong-audience, expired and over-long tokens return their statuses.

_Verification_ — `dotnet test` in `apps/atlas-services/feature-flag-service/`

#### Scenario: AC-261-2 — Caller headers contradict signed claims

- **WHEN** caller headers contradict signed claims
- **THEN** A mismatched tenant or user header, or any `x-roles` header, is rejected.

_Verification_ — trust-boundary tests

#### Scenario: AC-261-3 — Membership changes after token issuance

- **WHEN** membership changes after token issuance
- **THEN** Changed roles or a removed membership deny a still-valid token.

_Verification_ — trust-boundary tests

#### Scenario: AC-261-4 — The identity service is unavailable

- **WHEN** the identity service is unavailable
- **THEN** An AuthService outage returns `TRANSPORT_UNAVAILABLE`, never `OK`.

_Verification_ — trust-boundary tests

#### Scenario: AC-261-5 — The activation plan does not match

- **WHEN** the activation plan does not match
- **THEN** The service refuses to start with a mismatched activation plan.

_Verification_ — startup test

#### Scenario: AC-261-6 — Providers evaluate identical inputs

- **WHEN** providers evaluate identical inputs
- **THEN** Memory and Mongo contract cases both pass, with zero skipped tests.

_Verification_ — `dotnet test` with a disposable Mongo replica set

#### Scenario: EX-261-1 — Valid token after removal

- **WHEN** an unexpired correctly signed token arrives after membership revocation
- **THEN** the service denies the evaluation even if a previous result was cached.
