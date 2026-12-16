# Data Model: feature-flag-service evaluation RPC

Phase 1 output for [plan.md](plan.md). This feature stores nothing. It reads
AuthService's key set and access tokens, the platform `memberships` document,
the tenant registry, and whatever the flag engine reads. The RPC behaviour is
in [contracts/rpc.md](contracts/rpc.md), the token rules in
[contracts/access-token.md](contracts/access-token.md) and settings in
[contracts/configuration.md](contracts/configuration.md). This file describes
the values, their validation rules and the per-call state machine.

## AuthorizationHeader (request metadata)

| Field    | Type     | Rule                                                                              |
| -------- | -------- | --------------------------------------------------------------------------------- |
| `Values` | string[] | `RequestHeaders.GetAll("authorization")`. Exactly one entry (R-261-1).            |
| `Scheme` | string   | `Bearer`, compared case-insensitively, followed by exactly one space.             |
| `Token`  | string   | 1–8 192 characters, no spaces, a readable compact JWS (three base64url segments). |

Any rule broken → `INVALID_TOKEN`, with no AuthService call.

## SigningKey (one JWKS entry, kept per call only)

| Field    | Type      | Rule                               |
| -------- | --------- | ---------------------------------- |
| `Kty`    | string    | Exactly `RSA`                      |
| `Use`    | string    | Exactly `sig` (absent → dropped)   |
| `Alg`    | string    | Exactly `RS256` (absent → dropped) |
| `Kid`    | string    | Non-empty                          |
| `N`, `E` | base64url | Non-empty                          |

**Set rules**: The whole `jwks_json` must parse as a JWKS. Keys failing any
rule are dropped, not errors. Zero remaining keys, or an unparseable set →
`DEPENDENCY_UNAVAILABLE`. The set is discarded at the end of the call
(D-261-1).

## AccessTokenClaims (validated JWT)

| Field      | Source  | Rule                                                                                                       |
| ---------- | ------- | ---------------------------------------------------------------------------------------------------------- |
| `alg`      | header  | `RS256` only                                                                                               |
| `kid`      | header  | Names a key in the filtered set                                                                            |
| `iss`      | payload | Exactly `atlas-auth`                                                                                       |
| `aud`      | payload | Exactly one value, `atlas-feature-flag-service` (string or one-element array). Otherwise `WRONG_AUDIENCE`. |
| `exp`      | payload | Required; `now < exp` with zero skew, otherwise `EXPIRED_TOKEN`                                            |
| `nbf`      | payload | If present, `nbf ≤ now`                                                                                    |
| `iat`      | payload | Required; `iat ≤ now`                                                                                      |
| lifetime   | derived | `exp − iat ≤ 600 s`                                                                                        |
| `sub`      | payload | 1–128 characters, not whitespace                                                                           |
| `tenantId` | payload | JSON string accepted by `TenantId.Validate`                                                                |
| `roles`    | payload | JSON array; every item a non-empty, non-whitespace string; may be empty (O-4)                              |

**Rules**: `WRONG_AUDIENCE` and `EXPIRED_TOKEN` are reported only when the
signature verified; every other failure is `INVALID_TOKEN` (research R-4).
Other claims (`jti`, `cnf`) are ignored.

## Identity (output of AccessTokens)

| Field      | Type     | Rule                              |
| ---------- | -------- | --------------------------------- |
| `TenantId` | string   | From `AccessTokenClaims.tenantId` |
| `UserId`   | string   | From `AccessTokenClaims.sub`      |
| `Roles`    | string[] | From `AccessTokenClaims.roles`    |

Immutable record. The only source of tenant and user for the rest of the call.

## CallerSelectors (request values that must match Identity)

| Field             | Source                                                       | Rule                                                      |
| ----------------- | ------------------------------------------------------------ | --------------------------------------------------------- |
| `RequestTenantId` | `EvaluateRequest.tenant_id` / `GetRevisionRequest.tenant_id` | Empty, or ordinal-equal to `Identity.TenantId`            |
| `HeaderTenantId`  | `x-tenant-id` metadata                                       | Absent, or exactly one value equal to `Identity.TenantId` |
| `HeaderUserId`    | `x-user-id` metadata                                         | Absent, or exactly one value equal to `Identity.UserId`   |
| `HeaderRoles`     | `x-roles` metadata                                           | Must be absent (any value, even empty, is refused)        |

Any rule broken → `IDENTITY_MISMATCH` (R-261-4).

## MembershipDoc (read, `memberships`, platform)

Owned by AuthService; read through `Atlas.Auth.Contracts.MembershipDoc`.

| Field                       | Type                 | Rule for this service                                                         |
| --------------------------- | -------------------- | ----------------------------------------------------------------------------- |
| `Id`                        | string               | Must equal `Identity.UserId`, else `DEPENDENCY_UNAVAILABLE`                   |
| `Memberships`               | `TenantMembership[]` | Non-null, no `null` entries, else `DEPENDENCY_UNAVAILABLE`                    |
| `Memberships[].TenantId`    | string               | Exactly one entry equal to `Identity.TenantId`, else `MEMBERSHIP_DENIED`      |
| `Memberships[].Roles`       | string[]             | Of that entry: same ordinal set as `Identity.Roles`, else `MEMBERSHIP_DENIED` |
| `Memberships[].Permissions` | string[]             | Ignored                                                                       |

**Read rules**: One `GetAsync(UserId)` per call, never cached. `NotFound` →
`MEMBERSHIP_DENIED`. Any other non-`Ok` → `DEPENDENCY_UNAVAILABLE` (R-261-5).

## VerifiedTenant (scoped `ITenantContext`)

| Field      | Type    | Rule                                                                                                           |
| ---------- | ------- | -------------------------------------------------------------------------------------------------------------- |
| `TenantId` | string? | `null` until membership passes; then bound once to `Identity.TenantId`. A second bind to a different id fails. |

Tenant-scoped repositories resolve through this context, so no tenant data is
reachable before the bind (R-261-6).

## TenantRegistration (read, `tenants`, platform)

Owned by `Atlas.Data`; read only.

| Field            | Rule for this service                               |
| ---------------- | --------------------------------------------------- |
| `Id`             | Must equal `Identity.TenantId`                      |
| version          | Must equal the admission result's `RegistryVersion` |
| `commercialPlan` | Passed to the engine unchanged                      |

Failure of admission or of either rule → `TENANT_NOT_ADMITTED`.

## EvaluationOutcome (response bodies)

| RPC           | Status                   | `flags`                                        | `revision`                    | `cache_revision`                  |
| ------------- | ------------------------ | ---------------------------------------------- | ----------------------------- | --------------------------------- |
| `Evaluate`    | `OK`                     | client-visible evaluated values                | snapshot revision (non-empty) | engine cache revision (non-empty) |
| `Evaluate`    | `EVALUATION_UNAVAILABLE` | registered public defaults only (may be empty) | empty                         | empty                             |
| `Evaluate`    | any other                | empty                                          | empty                         | empty                             |
| `GetRevision` | `OK`                     | —                                              | —                             | engine cache revision (non-empty) |
| `GetRevision` | any other                | —                                              | —                             | empty                             |

**Rule**: Private definitions (`clientVisible = false`) never appear
(R-261-7). `UNSPECIFIED` is never returned.

## AuthServiceOptions (configuration)

| Field          | Key                               | Rule                                                                                                                                               |
| -------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Address`      | `FeatureFlags:AuthServiceAddress` | Absolute `http` URI, no path/query/userinfo. Required outside Development; Development default `http://127.0.0.1:5001`. Invalid → startup refusal. |
| `JwksDeadline` | constant                          | 2 s (R-261-2); not configurable                                                                                                                    |

## Per-call state machine

```text
Received
  --header invalid--------------------------> INVALID_TOKEN
  --header ok--> KeysFetched
KeysFetched
  --RpcException---------------------------> TRANSPORT_UNAVAILABLE
  --unparseable / no usable key-----------> DEPENDENCY_UNAVAILABLE
  --keys--> TokenChecked
TokenChecked
  --signature ok, audience wrong----------> WRONG_AUDIENCE
  --signature ok, expired-----------------> EXPIRED_TOKEN
  --any other failure---------------------> INVALID_TOKEN
  --valid--> Identified
Identified
  --selector mismatch / x-roles-----------> IDENTITY_MISMATCH
  --ok--> MembershipChecked
MembershipChecked
  --not found / no single entry / roles≠--> MEMBERSHIP_DENIED
  --read failed / malformed---------------> DEPENDENCY_UNAVAILABLE
  --ok--> (bind VerifiedTenant) Admitted
Admitted
  --admission or registry row failed------> TENANT_NOT_ADMITTED
  --ok--> Evaluated
Evaluated
  --engine ok-----------------------------> OK (+ flags/revisions or cache revision)
  --engine unavailable--------------------> EVALUATION_UNAVAILABLE (defaults only)
```

Each terminal state is reached by exactly one step; no step after a terminal
state runs.
