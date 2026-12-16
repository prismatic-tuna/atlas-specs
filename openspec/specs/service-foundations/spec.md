# Service Foundations Specification

## Purpose

Isolate shared .NET infrastructure and storage contracts from service decisions.

## Normative rules

### .NET building blocks

**Scope** — `apps/atlas-services/Directory.Build.props`, `apps/atlas-services/Atlas.Services.slnx`, `apps/atlas-services/building-blocks/`

**Prerequisites** — An `apps/atlas-services/` folder

- **R-135-1** Shared .NET code MUST be technical (data access, transport) or a published contract. Business logic MUST live in exactly one service.
- **R-135-2** Services MUST reference building blocks by relative `ProjectReference`; building blocks MUST NOT reference services.
- **R-135-3** `apps/atlas-services/Directory.Build.props` MUST set the target framework (.NET 10), nullable enabled and warnings as errors for every project.
- **R-135-4** `Atlas.Data` MUST keep its contract: Memory and Mongo providers behind `Atlas.Data.Abstractions`; tenant access only after admission; fail closed on a missing or invalid tenant.
- **R-135-5** `Atlas.Auth.Contracts` and `Atlas.TenantSettings.Contracts` MUST be marked transitional in their README, with the owning service and consumer migration path recorded for each.
- **R-135-6** The contract test suites MUST run against a disposable Mongo replica set and MUST report zero skipped tests.

## Requirements

### Requirement: .NET building blocks

Building blocks MUST contain technical capabilities or published contracts only. Domain behavior belongs to the owning service. AuthService owns Atlas.Auth.Contracts. The feature flag service owns Atlas.TenantSettings.Contracts. Shared copies MUST be removed once all consumers use the owner-published versions.

The local rules R-135-1 through R-135-6 apply.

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

#### Scenario: Contract migration

- **WHEN** an authentication contract moves into its owning project
- **THEN** consumers use the published contract and no shared block gains a reference to the service.
