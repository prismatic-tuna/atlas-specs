# Running Atlas

[Atlas](README.md) / Operations

An installation needs compute, private networking, storage, a trusted clock, protected secrets and a certificate authority. A team can operate all of these on its own servers. The same acceptance tests apply whether the services run as processes or containers.

## Example installation

On a private Linux network, serve the built Vue files from an HTTPS reverse proxy and forward `/api` to Fastify on the same origin. Run Auth and the reader as separate .NET processes on private addresses. Configure HTTP/2 for gRPC and bind the reader to port 8080 on its own address. Use a self-hosted CA to issue the three service identities. Keep MongoDB, Redis and diagnostics on private interfaces. A local runner can build and test the same artifacts.

This is one possible layout. Availability depends on the number of independent instances, storage replication and tested recovery times. A single-machine demonstration establishes functionality only.

## Starting the services

1. Provision separate identities for the gateway, Auth, tenant reader, writer and lifecycle coordinator. Give each only its own credentials and storage permissions. Set up the certificate chain and the call rules below before admitting traffic.
2. Start the stores. For persistence use a MongoDB replica set and Redis with persistence and recovery configured. Set the gateway session store, exact browser origins, upstream addresses and trust settings explicitly. Validate typed configuration at startup. On failure name the missing variable and omit its value.
3. Start Auth with its signing keys. Add the reader for the integrated profile with a matching activation plan and read-only credentials. Start the gateway with its own encryption keys. Make only the browser origin public.
4. Run the profile check using dedicated synthetic data. Admit traffic only to ready instances. Serve the matching portal build. Keep operator commands outside the public request path.

Outside development require explicit `ATLAS_SESSION_STORE`, `AUTH_ALLOWED_ORIGINS` and protected upstream connections. Require `rediss://` beyond loopback. A configured but unreachable Redis prevents gateway startup. Keep Auth’s development-only startup guard until the production identity and authorization checks can run and pass. Any missing protection must prevent production activation.

## Service identities

Mutual TLS (mTLS) makes both ends of each private service call prove their identity. A private certificate authority (CA) signs short-lived certificates for individual workloads. A self-managed CA is sufficient. Keep the root signing key isolated, restrict enrollment to the workload’s own identity and distribute only approved trust anchors.

Check the chain, validity period, intended client or server usage and exact subject alternative name against the configured peer. Use service TLS directly or an authenticated local proxy that cannot be bypassed. Deny plaintext on the network. Start with every caller and method denied.

| Caller | Destination | Permitted methods |
| --- | --- | --- |
| Gateway | `atlas.auth.v1.AuthService` | `Login`, `Logout`, `Refresh`, `ExchangeToken`, `ExchangeFlagsToken`, `MintMembershipToken`, `GetJwks`, `GetMe`, `ListMyMemberships`, `GetPermissions` |
| Gateway in integrated mode | `atlas.featureflag.v1.FeatureFlagService` | `Evaluate`, `GetRevision` |
| Gateway in integrated mode | `atlas.featureflag.v1.TenantConfigService` | `GetConfig`, `GetPublishedLogo` |
| Reader in integrated mode | `atlas.auth.v1.AuthService` | Only `GetJwks`, subject to explicit approval before enabling this path |

Match the exact gRPC path `/<fully-qualified-service>/<method>`. A method present in a schema gains no automatic network permission. Registration and device administration have no public gateway path. Keep integrated promotion blocked while the reader’s key lookup is denied.

**Acceptance.** Exercise each enabled method successfully with the intended workload. Repeat with the wrong identity, an unlisted method, an untrusted certificate and plaintext. All must fail at transport or policy level. Separately submit a protected call from the trusted gateway without a user token. Auth must reject it at the application layer.

## Certificate lifecycle

Use a 24-hour workload certificate lifetime as the baseline. Define the renewal window and maximum connection age before rollout. Neither a new file on disk nor a healthy issuer proves a service is using its new certificate.

| Exercise | Evidence required |
| --- | --- |
| Enrollment | Match each workload to its deployed build, issuer, subject, key usage, fingerprint, validity and trusted root. |
| Renewal | Observe both peers adopt new leaf fingerprints without restarting. A real HTTP/2 channel retires within the approved age and a new authenticated call succeeds. |
| Long-lived connection | Hold another channel open independently. Verify bounded retirement and a successor with the expected identity. |
| Issuer outage | Valid credentials can work until their limits. Reject expired trust and new connections lacking valid credentials. Recover through the approved issuer without plaintext fallback. |
| Root change | Distribute overlapping trust first, issue new leaves, test a small group and rehearse reversal. Stop the old signer, drain old connections, remove retired trust and verify old credentials fail. |

Keep these keys separate from browser device keys, gateway encryption keys and Auth token-signing keys. Rotate each on its own schedule. Never put private keys, credentials or production data in source control or build artifacts.

## Health and readiness

- **Liveness** answers whether the process can respond. Gateway `GET /healthz` returns 200 with `{"status":"ok"}` without contacting dependencies. The GraphQL health query is also local. Auth and the reader expose their own `/healthz` checks.
- **Account readiness** checks session storage and a synthetic sign-in and membership read. Identify the account profile and omitted reader functions. Clean up synthetic sessions. Separate the bounded synthetic check from ordinary customer traffic.
- **Integrated readiness** additionally requires an authorized configuration read and feature evaluation for the same synthetic tenant. Safe defaults alone cannot establish success.
- **Gateway `GET /readyz`** returns 200 when ready and 503 otherwise. Identify the active profile without exposing customer information. The exact payload format remains open. Restrict diagnostic access.

Stop the reader while both profiles run. Integrated readiness must fail. Account readiness and process liveness must continue. Stop the session store and verify both readiness checks fail while the gateway remains live.

## Release and recovery

Build from locked dependencies. Run lint, type checks, package checks, browser journeys, interface compatibility and both data providers’ contract tests. Build .NET with nullable checks and warnings as errors. Check resolved imports, including aliases, for forbidden dependencies between shared packages and services or between the tenant store and router. Record the build identity, results and rollback target. A skipped critical suite or a run with no cases leaves that capability unverified.

Run services without root privileges. Limit resources, network access and writable paths. Pin deployed artifacts by digest. Separate build, review and deployment permissions. Verify the deployment target and expected resource changes before applying a release. Stop on any unexplained replacement of persistent storage or service identities. Keep short-lived deployment credentials outside artifacts.

**Deploy in dependency order.** Introduce compatible Auth methods first, then reader methods, gateway routes and finally portal consumers. For feature evaluation this means `ExchangeFlagsToken` before `GetRevision` before the gateway cache. Promote a small group and check authentication, denials, readiness and latency before expanding.

**Recover.** Stop expansion on a failed check. Disable affected features and reverse the consumer order with compatible builds. Roll the proof-aware portal and gateway back as a compatible pair. Preserve revocation records, audit history and tenant isolation. For a forward-only schema change use a compatible repair or a rehearsed restore. Test recovery on a separate dataset, including session invalidation, asset counts and tenant access, before admitting traffic.

**Monitor.** Track readiness failures, certificate time remaining, call failures, oldest pending revocation, rejected stale selections, version conflicts and unconfirmed writes. Use bounded labels and opaque correlation IDs. Exclude credentials, cookies, proofs, request bodies, account identifiers, membership lists and flag values from structured logs. After a rehearsal remove test fixtures and reconcile remaining resources with the operator.
