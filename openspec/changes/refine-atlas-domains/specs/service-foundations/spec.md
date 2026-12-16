# Spec Delta

## MODIFIED Requirements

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
