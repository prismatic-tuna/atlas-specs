# Configuration contract

Read once at startup by `Program.CreateApp`. Any refusal stops startup with
a non-zero exit and a message that names the setting, never its value.

## Settings

| Key (env form)                     | Rule                                                                                      | Default                                                         |
| ---------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| `ASPNETCORE_ENVIRONMENT`           | Any. Only `Development` changes defaults below.                                           | `Production`                                                    |
| `ATLAS_DATA__PROVIDER`             | `Memory` or `Mongo` (`Atlas.Data`)                                                        | `Memory` in Development/Test only                               |
| `ATLAS_DATA__TenantActivationPlan` | **Required**; must equal `TenantSettingsPolicy.Plan.GetId(TenantSettingsPolicy.Manifest)` | none                                                            |
| `FeatureFlags__AuthServiceAddress` | Absolute `http` URI, no path, query or userinfo                                           | `http://127.0.0.1:5001` in Development only; required otherwise |
| Mongo connection settings          | As defined by `Atlas.Data.MongoDb`                                                        | none                                                            |

Kestrel endpoint configuration from settings is ignored: the listener is
fixed at `0.0.0.0:8080`, HTTP/2 only.

## Startup refusals (AC-261-5, R-261-9)

In order, each stops startup:

1. `ATLAS_DATA__TenantActivationPlan` unset → `Tenant activation plan is required.`
2. Configured plan ≠ shared policy plan → `Configured tenant activation plan does not match the shared tenant settings policy.`
3. Stored `tenant_activation_authority/current` plan ≠ configured, or unreadable → `Tenant settings policy does not match the active tenant database policy.` (shared `VerifyPolicy`)
4. `FeatureFlags__AuthServiceAddress` missing (outside Development) or invalid → `FeatureFlags:AuthServiceAddress must be an absolute http URI.`
5. Unknown data provider → `Atlas.Data` validation message.

## Port and health (R-261-10)

| Endpoint            | Protocol       | Behaviour                           |
| ------------------- | -------------- | ----------------------------------- |
| `0.0.0.0:8080` gRPC | h2c            | `FeatureFlagService` only           |
| `GET /healthz`      | h2c, same port | `200 Healthy`; no dependency checks |

HTTP/1.1 is not served (open item O-2).

## Data access (R-261-9)

The service registers storage only through `AddTenantSettingsReader`
(read-only admission). It issues no writes and runs no tenant work. The
database role it is deployed with must grant exactly:

| Database             | Collection                    | Actions               |
| -------------------- | ----------------------------- | --------------------- |
| platform             | `memberships`                 | `find`                |
| platform             | `tenants`                     | `find`                |
| platform             | `tenant_activation_authority` | `find`                |
| platform             | `feature_flags`               | `find`                |
| each admitted tenant | `tenant_settings`             | `find`, `listIndexes` |

Creating the role is a deployment task (open item O-3).

## Mesh prerequisites (open item O-1)

Before traffic is routed, the mesh must allow: the gateway workload → this
service on `/atlas.featureflag.v1.FeatureFlagService/Evaluate` and
`/GetRevision`; this workload → AuthService on
`/atlas.auth.v1.AuthService/GetJwks`. Without them every call fails closed.

## Logging

Never logged: the `authorization` header or token, `x-*` header values, `sub`,
tenant id, roles, membership entries, flag keys or values. Logged: a fixed
event id per terminal status, at `Debug` for caller-caused statuses and
`Warning` for `TRANSPORT_UNAVAILABLE`, `DEPENDENCY_UNAVAILABLE`,
registry-unavailable admission failures and `EVALUATION_UNAVAILABLE`.

## Test-only variable

| Variable               | Use                                                                                    |
| ---------------------- | -------------------------------------------------------------------------------------- |
| `ATLAS_TEST_MONGO_URL` | Mongo replica set for the Mongo half of the suites (AC-261-6). Never read by the host. |
