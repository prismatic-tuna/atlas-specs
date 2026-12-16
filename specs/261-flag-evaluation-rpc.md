# SPEC-261: feature-flag-service evaluation RPC

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Phase    | Services                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Assumes  | A .NET 10 gRPC service at `apps/atlas-services/feature-flag-service/src/`; the contract `proto/atlas/featureflag/v1/featureflag.proto` with `FeatureFlagService.Evaluate`, `FeatureFlagService.GetRevision` and `EvaluationStatus`; AuthService's `GetJwks` RPC; RS256 access tokens from issuer `atlas-auth` with audience `atlas-feature-flag-service`, claims `sub`, `tenantId`, `roles`, at most ten minutes long; the platform `memberships` document per user; tenant admission from `Atlas.Data`; a flag engine that evaluates a verified tenant and user |
| Delivers | `Program.cs`, `AccessTokens.cs`, `FlagEvaluation.cs` in the service; trust-boundary tests                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |

## Context

The flag service answers one question for one caller: "which flags apply to
me in this tenant?" The only caller is the API gateway, which exchanges the
user's session for a short-lived access token made for this service. The
service trusts nothing else the caller says: tenant and user come only from
the signed token, and current membership is checked live on every call,
because a token can outlive a removed membership.

## Goals

- Verify every call against AuthService's signing keys.
- Check live membership and roles before reading any tenant data.
- Return clear statuses, so the gateway can tell unauthenticated, denied
  and unavailable apart.

## Out of scope

- The evaluation rules.
- Mutual TLS between workloads, which the mesh provides.
- The public HTTP route.

## Requirements

| ID       | Requirement                                                                                                                                                                                                                                                                                                                                                                          |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R-261-1  | Every call MUST carry exactly one `authorization: Bearer <token>` header; anything else MUST return `INVALID_TOKEN`.                                                                                                                                                                                                                                                                 |
| R-261-2  | The service MUST fetch AuthService's JSON Web Key Set per request with a two-second deadline, keep only RSA `sig` RS256 keys, and return `TRANSPORT_UNAVAILABLE` when the RPC fails or `DEPENDENCY_UNAVAILABLE` when no usable key exists.                                                                                                                                           |
| R-261-3  | The token MUST validate with issuer `atlas-auth`, exactly the one audience `atlas-feature-flag-service`, RS256 only and zero clock skew. It MUST have an issue time not in the future, a lifetime of at most ten minutes, a `sub` of 1–128 chars, a valid `tenantId` and a `roles` array of non-empty strings. Failures map to `WRONG_AUDIENCE`, `EXPIRED_TOKEN` or `INVALID_TOKEN`. |
| R-261-4  | A request `tenant_id` and the `x-tenant-id` and `x-user-id` headers, if given, MUST equal the signed identity, else `IDENTITY_MISMATCH`. A caller-supplied `x-roles` header MUST be rejected.                                                                                                                                                                                        |
| R-261-5  | The user's platform `memberships` document MUST contain exactly one entry for the token's tenant with exactly the token's roles, else `MEMBERSHIP_DENIED`. An unreadable document MUST return `DEPENDENCY_UNAVAILABLE`.                                                                                                                                                              |
| R-261-6  | Only after membership passes MUST the tenant be admitted; a failed admission MUST return `TENANT_NOT_ADMITTED`.                                                                                                                                                                                                                                                                      |
| R-261-7  | `Evaluate` MUST return `OK` with client-visible values, the snapshot revision and the cache revision, or `EVALUATION_UNAVAILABLE` with only registered defaults and no revisions. Private definitions MUST never be returned.                                                                                                                                                        |
| R-261-8  | `GetRevision` MUST run the same checks and return only the cache revision, so a caller can test whether a cached result is still current.                                                                                                                                                                                                                                            |
| R-261-9  | The service MUST start only with a tenant activation plan that matches the active registry plan, and MUST hold read-only data access: `find` on `memberships`, `tenants`, `tenant_activation_authority` and `feature_flags`, and `find`/`listIndexes` on admitted tenants' `tenant_settings`.                                                                                        |
| R-261-10 | The service MUST serve gRPC on port 8080 and `GET /healthz`, and log no tokens, membership lists or flag values.                                                                                                                                                                                                                                                                     |

## Design

```mermaid
sequenceDiagram
  participant G as api-gateway
  participant F as feature-flag-service
  participant A as auth-service
  participant D as data
  G->>F: Evaluate (Bearer, flags audience)
  F->>A: GetJwks (2 s)
  F->>F: verify token, match identity
  F->>D: memberships[user]
  F->>D: admit tenant
  F->>D: snapshot, registry, overrides
  F-->>G: status, flags, revision, cache_revision
```

> **D-261-1** Keys are fetched per request. _Reason:_ a key rotation or
> revocation takes effect at once; the RPC is cheap inside the cluster.

> **D-261-2** Live membership on every call. _Reason:_ a removed member
> keeps a valid token for up to ten minutes; the membership read closes
> that gap for flag reads.

## Acceptance criteria

| ID       | Check                                                                                             | How it runs                                                  |
| -------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| AC-261-1 | Missing, duplicate, malformed, wrong-audience, expired and over-long tokens return their statuses | `dotnet test` in `apps/atlas-services/feature-flag-service/` |
| AC-261-2 | A mismatched tenant or user header, or any `x-roles` header, is rejected                          | trust-boundary tests                                         |
| AC-261-3 | Changed roles or a removed membership deny a still-valid token                                    | trust-boundary tests                                         |
| AC-261-4 | An AuthService outage returns `TRANSPORT_UNAVAILABLE`, never `OK`                                 | trust-boundary tests                                         |
| AC-261-5 | The service refuses to start with a mismatched activation plan                                    | startup test                                                 |
| AC-261-6 | Memory and Mongo contract cases both pass, with zero skipped tests                                | `dotnet test` with a disposable Mongo replica set            |

## Risks

| Risk                                        | Mitigation                                                             |
| ------------------------------------------- | ---------------------------------------------------------------------- |
| AuthService latency adds to every flag read | The two-second deadline bounds it; the gateway caches results briefly. |
