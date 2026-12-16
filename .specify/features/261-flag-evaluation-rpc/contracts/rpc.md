# RPC contract: `atlas.featureflag.v1.FeatureFlagService`

The wire schema is `apps/atlas-services/proto/atlas/featureflag/v1/featureflag.proto`
and is not changed here. This file fixes the **behaviour** this service owns
(G-6): the check order, the status for every outcome and what each response
may carry. Field rules are in [../data-model.md](../data-model.md).

## Transport

- gRPC over cleartext HTTP/2 (h2c) on port 8080; the mesh sidecar provides
  mTLS (spec Out of scope).
- Every checked outcome is gRPC status `OK` with an `EvaluationStatus` in the
  body. Only an unexpected exception becomes gRPC `INTERNAL` (fixed message,
  no detail). Caller cancellation is `CANCELLED`.
- No server-side retries. No caching of results, keys or memberships.

## Required metadata

| Key             | Rule                                                              | Failure status      |
| --------------- | ----------------------------------------------------------------- | ------------------- |
| `authorization` | Exactly one `Bearer <token>` ([access-token.md](access-token.md)) | `INVALID_TOKEN`     |
| `x-tenant-id`   | Optional; at most one; equals the token `tenantId`                | `IDENTITY_MISMATCH` |
| `x-user-id`     | Optional; at most one; equals the token `sub`                     | `IDENTITY_MISMATCH` |
| `x-roles`       | Must be absent                                                    | `IDENTITY_MISMATCH` |

## Check order (both RPCs)

| Step | Check                                              | Requirement       | Failure status                                                                  |
| ---- | -------------------------------------------------- | ----------------- | ------------------------------------------------------------------------------- |
| 1    | `authorization` header shape                       | R-261-1           | `INVALID_TOKEN`                                                                 |
| 2    | `AuthService.GetJwks`, 2 s deadline                | R-261-2           | `TRANSPORT_UNAVAILABLE` (RPC failed) / `DEPENDENCY_UNAVAILABLE` (no usable key) |
| 3    | Token validation                                   | R-261-3           | `WRONG_AUDIENCE` / `EXPIRED_TOKEN` / `INVALID_TOKEN`                            |
| 4    | `tenant_id`, `x-tenant-id`, `x-user-id`, `x-roles` | R-261-4           | `IDENTITY_MISMATCH`                                                             |
| 5    | Live `memberships/<sub>`                           | R-261-5           | `MEMBERSHIP_DENIED` / `DEPENDENCY_UNAVAILABLE`                                  |
| 6    | Bind tenant, admit, registry row version           | R-261-6           | `TENANT_NOT_ADMITTED`                                                           |
| 7    | Flag engine                                        | R-261-7 / R-261-8 | `EVALUATION_UNAVAILABLE` (Evaluate)                                             |

The first failing step decides the status. Steps 5–7 never run for a call
that failed steps 1–4; step 6 and every tenant-scoped read never run before
step 5 passes.

## `Evaluate(EvaluateRequest) → EvaluateResponse`

| `status`                                   | `flags`                                                              | `revision`        | `cache_revision`      |
| ------------------------------------------ | -------------------------------------------------------------------- | ----------------- | --------------------- |
| `EVALUATION_STATUS_OK`                     | Only `clientVisible` flags, evaluated for the signed tenant and user | Snapshot revision | Engine cache revision |
| `EVALUATION_STATUS_EVALUATION_UNAVAILABLE` | Only code-registered public defaults (may be empty)                  | `""`              | `""`                  |
| any failure in steps 1–6                   | empty                                                                | `""`              | `""`                  |

A `FlagValue` is `{ enabled, variant? }`. Private definitions never appear.

## `GetRevision(GetRevisionRequest) → GetRevisionResponse`

Runs steps 1–6 exactly as `Evaluate`, then asks the engine for the cache
revision only (R-261-8).

| `status`               | `cache_revision`                                                                                          |
| ---------------------- | --------------------------------------------------------------------------------------------------------- |
| `EVALUATION_STATUS_OK` | Engine cache revision; equal to the `cache_revision` an `Evaluate` would return for the same tenant state |
| any other              | `""`                                                                                                      |

A caller compares the value to the `cache_revision` it cached from
`Evaluate`; equal means its cached result is still current.

## Example

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d '{"tenant_id":"orca"}' \
  feature-flag-service:8080 atlas.featureflag.v1.FeatureFlagService/Evaluate
# → { "status": "EVALUATION_STATUS_OK", "flags": { "new-billing": { "enabled": true } },
#     "revision": "2026-12-09.1", "cacheRevision": "…" }
```

(`-plaintext` because the sidecar terminates mTLS; the spec's Usage omits it.)
