# Quickstart: validating the evaluation RPC

This is the validation guide for [plan.md](plan.md). Under the Atlas
constitution (G-1), **every command below runs on a GitHub-hosted Actions
runner**. None runs on agent compute, the retired `atlas-sandbox` VM or the
shared GKE cluster. Each step says what the CI job runs and what it must see.

## Prerequisites (CI job)

- An `ubuntu-latest` hosted runner with `actions/setup-dotnet` 10.0.x.
- A `mongo` service container initialised as single-node replica set `rs0`.
- `ATLAS_TEST_MONGO_URL=mongodb://127.0.0.1:27017/?replicaSet=rs0`, pointing
  at a disposable database only.
- Port 8080 free on the runner (one startup smoke test binds it).
- No secrets: tests generate RSA keys and tokens at runtime and use a fake
  AuthService.

## Scenario 1: Build and run all tests, zero skips (AC-261-6)

```bash
cd apps/atlas-services/feature-flag-service
dotnet restore --locked-mode
dotnet test --no-restore --logger "trx;LogFilePrefix=flags"
python3 ../building-blocks/tools/assert-dotnet-no-skips.py <trx files>
```

Expected: build without warnings, all tests pass, the guard reports zero
skipped tests. Membership and evaluation suites each show a `Memory` and a
`Mongo` test with the same name.

## Scenario 2: Token boundary (AC-261-1, AC-261-4)

`AccessTokenTests` must show:

| Case                                                                                                                               | Expected status                     | Extra assertion                 |
| ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- | ------------------------------- |
| No `authorization`; two headers; `Basic …`; `Bearer` with no token; non-JWS                                                        | `INVALID_TOKEN`                     | Fake AuthService call count = 0 |
| Token for `auth-service`; token with both audiences                                                                                | `WRONG_AUDIENCE`                    | —                               |
| Forged signature + wrong audience                                                                                                  | `INVALID_TOKEN`                     | —                               |
| `exp` in the past                                                                                                                  | `EXPIRED_TOKEN`                     | —                               |
| `exp − iat = 601 s`; `iat` in the future; wrong `iss`; HS256; unknown `kid`; `sub` of 129 chars; bad `tenantId`; `roles` with `""` | `INVALID_TOKEN`                     | —                               |
| AuthService `Unavailable`, `DeadlineExceeded`                                                                                      | `TRANSPORT_UNAVAILABLE`, never `OK` | Captured deadline ≤ now + 2 s   |
| JWKS with only `use = enc` / `alg = RS384` / EC keys; unparseable JSON                                                             | `DEPENDENCY_UNAVAILABLE`            | —                               |
| Valid token, second call after key rotation in the fake                                                                            | Second call uses the new key set    | Fake call count = 2             |

## Scenario 3: Identity boundary (AC-261-2)

`IdentityTests`: request `tenant_id` of another tenant, `x-tenant-id` or
`x-user-id` of another identity, two `x-tenant-id` headers, and any
`x-roles` header (including one matching the token) each return
`IDENTITY_MISMATCH`, and the membership repository is never read.

## Scenario 4: Live membership and admission (AC-261-3)

`MembershipAdmissionTests` (Memory and Mongo), each with a still-valid token:

| Stored state                                                           | Expected                                          |
| ---------------------------------------------------------------------- | ------------------------------------------------- |
| Membership removed after the token was minted                          | `MEMBERSHIP_DENIED`                               |
| Roles changed (added, removed)                                         | `MEMBERSHIP_DENIED`                               |
| Two entries for the tenant; no document                                | `MEMBERSHIP_DENIED`                               |
| Repository unavailable; document id ≠ `sub`                            | `DEPENDENCY_UNAVAILABLE`                          |
| Membership ok, tenant inactive / not in registry / incompatible schema | `TENANT_NOT_ADMITTED`                             |
| Membership denied                                                      | Admission spy never called; no tenant-scoped read |

## Scenario 5: Results (R-261-7, R-261-8)

`EvaluationResultTests` (Memory and Mongo):

- Valid snapshot → `OK`, only client-visible keys, non-empty `revision` and
  `cache_revision`.
- Snapshot missing or invalid → `EVALUATION_UNAVAILABLE`, only registered
  defaults, empty revisions.
- `GetRevision` → `OK` with the same `cache_revision` as `Evaluate`; it
  changes after the tenant's `flags` settings document changes; every failure
  status from Scenarios 2–4 also applies to `GetRevision`.

## Scenario 6: Startup and operations (AC-261-5, R-261-9, R-261-10)

`StartupTests` and `LoggingTests`:

| Case                                                                | Expected                                                             |
| ------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `ATLAS_DATA__TenantActivationPlan` unset                            | Startup fails naming the setting                                     |
| Configured plan ≠ shared policy plan                                | Startup fails                                                        |
| Stored authority plan ≠ configured                                  | `StartAsync` fails                                                   |
| Address missing outside Development                                 | Startup fails                                                        |
| Host resolves no writable tenant services; only read-only admission | Assertions pass                                                      |
| Real Kestrel on 8080, `GET /healthz` over HTTP/2                    | `200 Healthy`                                                        |
| Full call with a valid token at `Trace` log level                   | Captured logs contain no token, user id, tenant id, role or flag key |

## Manual run (Development, reference only)

```bash
cd apps/atlas-services
ASPNETCORE_ENVIRONMENT=Development \
ATLAS_DATA__TenantActivationPlan=<shared plan id> \
dotnet run --project feature-flag-service/src
grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d '{"tenant_id":"orca"}' \
  localhost:8080 atlas.featureflag.v1.FeatureFlagService/Evaluate
```

Settings reference: [contracts/configuration.md](contracts/configuration.md).
Status reference: [contracts/rpc.md](contracts/rpc.md).
