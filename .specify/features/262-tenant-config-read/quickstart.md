# Quickstart: validating the tenant config read

Validation guide for [plan.md](plan.md). Under the Atlas constitution (G-1),
**every command below runs on a GitHub-hosted Actions runner**, never on local
compute, the retired `atlas-sandbox` VM or the shared GKE cluster. Each step
says what the CI job runs and what it must observe.

## Prerequisites (CI job)

- `ubuntu-latest` hosted runner with `actions/setup-dotnet` 10.0.x.
- No secrets and no database: this feature's tests use the Memory provider and
  generate RSA keys at runtime.
- The host's other test classes in the same project (loopback trust-boundary
  tests) have their own prerequisites (a disposable Mongo replica set and the
  gateway's Node toolchain); they are the host owner's concern (plan O-7).

## Scenario 1: Build with warnings as errors

```bash
cd apps/atlas-services/feature-flag-service
dotnet build
```

Expected: exit 0, no warnings. `TenantConfigRead` compiles against the
generated `TenantConfigService.TenantConfigServiceBase`.

## Scenario 2: Config read tests (AC-262-1 … AC-262-4)

```bash
cd apps/atlas-services/feature-flag-service
dotnet test --filter "FullyQualifiedName~TenantConfigReadTests"
```

Expected: all pass, none skipped. The suite must show:

| Area           | Must show                                                                                                                                                                                       | Criterion         |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| Token          | Missing header, bad signature, wrong issuer, wrong audience, expired → `UNAUTHENTICATED`; JWKS transport failure or empty JWKS → `UNAVAILABLE`                                                  | AC-262-1, R-262-1 |
| Membership     | No document, no entry, two entries, subset/superset/other roles → `PERMISSION_DENIED`; read failure or null entries → `UNAVAILABLE`                                                             | AC-262-1          |
| Admission      | Suspended and unprobed tenants → `UNAVAILABLE`                                                                                                                                                  | AC-262-1          |
| No early read  | Every case above records **zero** appearance reads                                                                                                                                              | AC-262-1          |
| Appearance     | Missing, read failure, schema 2, overrides present, no appearance, no branding, blank locale/currency, null branding value → `UNAVAILABLE`                                                      | AC-262-2, R-262-2 |
| Registry       | Missing row, read failure, version changed after admission → `UNAVAILABLE`                                                                                                                      | AC-262-2, R-262-3 |
| Logo           | Missing index row, index read failure, index id mismatch, unknown extension, upper-case hex, URL mismatch, alt empty / 161 chars / control char → `UNAVAILABLE`; alt of 1 and 160 chars succeed | AC-262-2, R-262-5 |
| Label          | Null and blank label → tenant id; set label → label; appearance extra `label` field ignored                                                                                                     | AC-262-3, R-262-4 |
| Full response  | All R-262-4 fields with and without `time_zone` and logo                                                                                                                                        | R-262-4           |
| Published logo | Published id → exact bytes without a token; malformed, unknown and zero-reference ids → `NOT_FOUND`; corrupted bytes → `UNAVAILABLE`; no tenant bound                                           | AC-262-4, R-262-6 |

## Scenario 3: Whole service test run

```bash
cd apps/atlas-services/feature-flag-service
dotnet test
```

Expected: exit 0 in the services CI job, with that job's Mongo and Node
prerequisites provided by its owner.

## Manual check (Development only, for reference)

With the host and AuthService running in Development as the service README
describes, call `TenantConfigService/GetConfig` with a flags-audience bearer
and compare the result with the success shape in
[contracts/tenant-config-rpc.md](contracts/tenant-config-rpc.md).
