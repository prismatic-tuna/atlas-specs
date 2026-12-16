# HTTP and service contracts

[Atlas](../README.md) / Interfaces

The portal calls the gateway over HTTPS. The gateway converts the browser session into short-lived credentials for private services. Operators use a separate write path.

- [Identity and sessions](identity.md) describes device proofs, login, refresh and logout.
- [Tenant data](data.md) describes storage, authorization and migration.
- [Tenant settings and features](settings.md) describes private reads, public images and operator changes.

## Gateway routes

| Request | Required input | Successful response |
| --- | --- | --- |
| `GET /healthz` | None | 200 with local status `ok` |
| `GET /readyz` | Diagnostic access | 200 identifying the ready profile, or 503 if unavailable |
| `GET /api/crypto/keys` | None | 200 with current and overlapping public encryption keys |
| `POST /api/auth/login` | Proof, allowed origin, request marker, encrypted credentials | 200 with session cookie, user, memberships and default tenant ID |
| `GET /api/auth/session` | Proof when a cookie is present | 200 with authentication state and expiry, plus version and current memberships when signed in |
| `GET /api/me` | Bound session and tenant | 200 with user, memberships, tenant ID, roles and permissions |
| `POST /api/auth/logout` | Allowed origin, request marker, proof for a bound session, no body | 204 and expired cookie, no tenant required |
| `GET /api/tenant/config` | Bound session and tenant, optional validator | 200 with presentation or 304 after reauthorization |
| `GET /api/tenant/assets/{assetId}` | Published image digest with extension | 200 with image bytes |
| `GET /api/flags` | Bound session and tenant | 200 with public flags and a degraded marker |

A bound session requires both the opaque cookie and a fresh device proof. The portal sends `X-Atlas-Request: 1` on all protected requests. Tenant routes require `X-Tenant-ID` matching `^[a-z0-9-]{1,48}$`. Account responses use `Cache-Control: no-store`. The [settings contract](settings.md) specifies the different cache policies for settings, flags and images.

Yoga also handles GET, POST and OPTIONS on `/graphql`. The only query field is `health: String!`. A healthy response contains `{"data":{"health":"ok"}}`. This query and gateway liveness do not require configured encryption keys or a working upstream.

## Failures

REST errors use a stable code and a safe message, for example `{"error":{"code":"forbidden","message":"Access denied"}}`. Never expose raw exception details. Earlier clients may expect a string under `error`. Verify the [consumer migration](../plan.md#decisions-before-release) before changing a running endpoint.

| Status | Meaning for a caller |
| --- | --- |
| 400 | Invalid request or invalid encrypted body |
| 401 | Missing or invalid authentication on a protected operation |
| 403 | Rejected origin, missing or unauthorized tenant, or denied access |
| 404 | Unknown, malformed or unreferenced image |
| 409 | Unknown encryption key. Refresh discovery once with a fresh proof and envelope. |
| 429 | Request limit or decryption capacity reached |
| 502 | Internal, unexpected or invalid upstream response |
| 503 | Dependency unavailable, circuit open, full call pool or unsafe result |
| 504 | Upstream deadline exceeded |

The [evaluation rules](settings.md#evaluating-features) distinguish degraded success from authentication failure. An upstream transport failure and a service returning a denial are separate test cases.

## Private calls

Use [the caller allowlist](../operations.md#service-identities) in addition to token checks. Validate all access tokens against Auth’s public signing keys. Partition the gateway cache by session, audience, token kind and tenant. Never reuse a token past expiry.

| Call | Bound | Failure behavior |
| --- | --- | --- |
| Membership lookup | 2 seconds, independent pool of 8 calls | Reject an incomplete or unavailable list. |
| Other Auth methods | 2 seconds, 32 calls total with at most 16 sign-ins | Reject excess calls without queuing an unbounded backlog. |
| Evaluation and revision probe | 1.25 seconds | No implicit retry or unverified cache hit. |
| Configuration read | 2.5 seconds | Return unavailable on invalid data. |

Open the affected Auth circuit for 10 seconds after five consecutive failures. Keep membership’s circuit independent. Never automatically replay login, refresh or logout on transport failure. Confirmed local logout has its own recovery worker.

## Exact interfaces

The [OpenAPI document](openapi.yaml) describes the target gateway. The [Auth descriptor](auth.proto) and [reader descriptor](featureflag.proto) define v1 field numbers, messages and enums. The timestamp import is part of the standard Protocol Buffers library. `MintMembershipToken` returns `ExchangeTokenResponse`. Registration is development-only.

Build TypeScript and .NET clients from the same descriptors. Run Buf standard lint and file-level compatibility checks against the released descriptors. Preserve field numbers and package names. Verify consumer migration before removing a legacy method. Run the real browser client against the gateway and compare status, body, cookie and headers with the contract.
