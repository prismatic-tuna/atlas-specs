# Service Foundations Specification

## Purpose

Isolate shared .NET infrastructure and storage contracts from service decisions.

## Contract

### Rules 135

**.NET building blocks** · [Acceptance](#requirement-135-service-building-blocks)

**Scope** — `apps/atlas-services/Directory.Build.props`, `apps/atlas-services/Atlas.Services.slnx`, `apps/atlas-services/building-blocks/`

**Prerequisites** — An `apps/atlas-services/` folder

- **R-135-1** Shared .NET code MUST be technical (data access, transport) or a published contract. Business logic MUST live in exactly one service.
- **R-135-2** Services MUST reference building blocks by relative `ProjectReference`; building blocks MUST NOT reference services.
- **R-135-3** `apps/atlas-services/Directory.Build.props` MUST set the target framework (.NET 10), nullable enabled and warnings as errors for every project.
- **R-135-4** `Atlas.Data` MUST keep its contract: Memory and Mongo providers behind `Atlas.Data.Abstractions`; tenant access only after admission; fail closed on a missing or invalid tenant.
- **R-135-5** `Atlas.Auth.Contracts` and `Atlas.TenantSettings.Contracts` MUST be marked transitional in their README, with the owning service and consumer migration path recorded for each.
- **R-135-6** The contract test suites MUST run against a disposable Mongo replica set and MUST report zero skipped tests.
- **R-135-7** After identity and membership verification, admission MUST bind immutable tenant ID, active registry version, compatible schema and manifest to the request. The lifecycle owner alone may activate or migrate. A stale handle MUST fail mutation with Unavailable even when acquired before suspension.
- **R-135-8** A migration MUST validate expected version before queueing, claim bounded work, persist progress and resume only under valid ownership. Deny admission during migration and after failed adoption. Verify manifests, indexes and probe results before opening access. Drain work before changing plan authority.
- **REQ-TENANT-001** The coordinator SHALL admit explicit migration only for eligible active registrations and reject a stale expected registration version with ConcurrencyConflict before queueing.

## Requirements

### Requirement: 135 Service building blocks

Building blocks MUST contain technical capabilities or published contracts only. Domain behavior belongs to the owning service. AuthService owns Atlas.Auth.Contracts. The feature flag service owns Atlas.TenantSettings.Contracts. Shared copies MUST be removed once all consumers use the owner-published versions.

Apply [the .NET building blocks rules](#rules-135).

#### Scenario: AC-135-1 — The services solution compiles

- **WHEN** the services solution compiles
- **THEN** The solution builds with warnings as errors.

_Verification_ — `dotnet build Atlas.Services.slnx` in `apps/atlas-services/`

#### Scenario: AC-135-2 — Contracts run against disposable storage

- **WHEN** contracts run against disposable storage
- **THEN** `Atlas.Data` and contracts tests pass on Memory and on a Mongo replica set; zero skips.

_Verification_ — `dotnet test` + `assert-dotnet-no-skips.py` with `ATLAS_TEST_MONGO_URL` set

#### Scenario: AC-135-3 — A shared block references a service

- **WHEN** a shared block references a service
- **THEN** A building block that references a service fails the build.

_Verification_ — reference-direction check script

#### Scenario: EX-135-1 — Contract migration

- **WHEN** an authentication contract moves into its owning project
- **THEN** consumers use the published contract and no shared block gains a reference to the service.

#### Scenario: REQ-TENANT-001 — Check tenant readiness and version before advancing work

- **GIVEN** an active tenant and an obsolete registration version
- **WHEN** the coordinator queues a migration with that version
- **THEN** it returns ConcurrencyConflict before queueing.

#### Scenario: AC-DATA-ISOLATE — Identical keys under two tenants

- **GIVEN** tenants A and B each store an appearance document under the same ID
- **WHEN** a handle for A is used with only B admitted
- **THEN** no data is returned, no write commits and neither tenant version changes.

#### Scenario: AC-DATA-FENCE — Suspension after admission

- **WHEN** an already admitted writer tries to commit after suspension
- **THEN** the provider returns Unavailable and neither business data nor audit changes.
