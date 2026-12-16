# Quickstart: validating the auth-service skeleton

This is the validation guide for [plan.md](plan.md). Under the Atlas
constitution (G-1), **every command below runs on a GitHub-hosted Actions
runner**. None of them runs on agent compute, the retired `atlas-sandbox` VM or
the shared GKE cluster. Each step describes what the CI job runs and what it
must observe.

## Prerequisites (CI job)

- An `ubuntu-latest` hosted runner with `actions/setup-dotnet` 10.0.x.
- A `mongo` service container initialised as single-node replica set `rs0` on
  `127.0.0.1:27017`.
- `ATLAS_TEST_MONGO_URL=mongodb://127.0.0.1:27017/?replicaSet=rs0`. It must
  point at a disposable database, never a shared store.
- No secrets. Tests generate RSA and P-256 keys and passwords at runtime.

## Scenario 1: Build with warnings as errors (AC-210-1)

```bash
cd apps/atlas-services
dotnet restore Atlas.Services.slnx --locked-mode
dotnet build Atlas.Services.slnx --no-restore
```

Expected: exit 0. `Atlas.AuthService` and `Atlas.AuthService.Tests` appear in
the build output. Any warning fails the build (inherited
`TreatWarningsAsErrors`).

## Scenario 2: Domain tests on Memory and Mongo, zero skips (AC-210-2)

```bash
dotnet test Atlas.Services.slnx --no-build --logger "trx;LogFilePrefix=services"
python3 building-blocks/tools/assert-dotnet-no-skips.py <trx files>
```

Expected: all tests pass, and the guard reports zero skipped tests. Each row
below must have a Memory test and a Mongo test with the same name:

| Area                  | Must show                                                                                                                                                                                     | Requirement |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| Lockout               | The 5th failure locks the email and the IP. The lock lifts after 5 min (FakeTimeProvider). The 10 001st key evicts the oldest.                                                                | R-210-3     |
| Proof replay          | The same `jti` twice is rejected. A stale `iat` (±31 s) is rejected. A mismatched embedded `jwk` is rejected. A bad signature is rejected.                                                    | R-210-4     |
| Family rotation       | Rotating gives a new token, and the old one stops working.                                                                                                                                    | R-210-5     |
| Reuse revocation      | Presenting a rotated token revokes the family, so the newest token is also rejected.                                                                                                          | R-210-5     |
| Absolute expiry       | After several rotations, a token is rejected at issue + 7 d even though it was rotated recently.                                                                                              | R-210-5     |
| Key rotation and JWKS | JWKS holds 2 keys before `PreviousUntil` and 1 after. A token signed with the previous key validates before retirement and fails after. A `PreviousUntil` more than 10 min out fails startup. | R-210-7     |
| Access token          | `exp − iat = 600`. Single `aud`. `cnf.jkt` is present. The other audience is rejected.                                                                                                        | R-210-6     |
| Membership limits     | 100 entries → `Ok` with 100 entries. 101 → `ResourceExhausted`. Repository `Unavailable` → `Unavailable`. A second read after a write sees the new data (no cache).                           | R-210-8     |

Without `ATLAS_TEST_MONGO_URL`, the Mongo half is reported as skipped. CI must
set the variable, so the guard fails if it is missing.

## Scenario 3: Production refuses to start (AC-210-3)

This is covered by `StartupTests`:

| Case                                                                                           | Expected                                                                              |
| ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Run `dotnet Atlas.AuthService.dll` with `ASPNETCORE_ENVIRONMENT=Production` as a child process | Exit code ≠ 0. stderr contains `refuses to start in 'Production'` and no stack trace. |
| The same with the variable unset, and with `Staging`                                           | Exit code ≠ 0                                                                         |
| `WebApplicationFactory<Program>` with `UseEnvironment("Production")`                           | Throws with the same reason. No repository is ever resolved.                          |

## Scenario 4: Development host smoke (R-210-1, R-210-10, health)

Covered by `StartupTests` through `WebApplicationFactory` in `Development`:

- `GET /healthz` returns `200` with body `Healthy`.
- The host resolves no tenant migration, manifest, registry, admission or
  tenant-work services, and `migrations.lock` is empty.
- With `DevSeed__Password` set to a runtime-generated value of 16 characters,
  `demo@example.test` exists and its password verifies. Starting twice does not
  fail.
- `DevSeed__Password` of 11 characters fails startup, and the message does not
  contain the value.
- With no `DevSeed__Password`, no account exists.

## Manual run (Development only, for reference)

```bash
cd apps/atlas-services
ASPNETCORE_ENVIRONMENT=Development dotnet run --project auth-service/src/Atlas.AuthService
curl -fsS http://127.0.0.1:5001/healthz      # → Healthy
```

Configuration reference: [contracts/configuration.md](contracts/configuration.md).
