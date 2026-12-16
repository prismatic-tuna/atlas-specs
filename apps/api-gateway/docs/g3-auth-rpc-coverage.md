# G3 Gateway → Auth coverage

The [G3 test](../src/tests/memberships.real.test.ts) uses the real
[Gateway `AuthClient`](../src/clients/auth.ts) and
[Auth service](../../auth-service/src/auth-service/AuthServiceImpl.cs) over
loopback HTTP/2 gRPC. It covers the ten provisional
[unary RPCs](../../../proto/atlas/auth/v1/auth.proto) in their normal
development transport. There are no mock RPC handlers, sidecars, or live
dependencies. This is application integration, not evidence that G3 passed
on GKE.

## Fixtures and execution

- The existing hosted [`CI / quality`](../../../.github/workflows/ci.yml)
  job runs `npm test`. The [Gateway `pretest` script](../package.json) builds
  Auth in Release mode before Vitest. This test has no environment-based skip.
  The separate `data-contracts` job is disabled; it is not required by this test.
- The child starts the [Development Auth host](../../auth-service/src/auth-service/Program.cs)
  on loopback port 5001 with the in-process Memory provider, a fresh scratch
  home/content root, and a narrow environment that does not inherit database,
  signing-key, or cloud configuration. The development seed supplies one
  synthetic account with two synthetic memberships; its password is random
  per process. Auth generates its signing key in memory, and the
  [existing device helper](../src/tests/secure-wire.ts) creates two fresh keys
  and signed proofs. No browser cookie or persistent session store is used.
- The two logins create independent refresh families. One is used for
  tenant/audience tests and then logged out; the other remains live after that
  logout, is rotated, and is deliberately invalidated by its own replay test.
  No state is shared with the existing Mongo case. The tests are serial in the
  same file because Auth's development listener has a fixed port.
- The [test-only fixture](../src/tests/memory-auth-fixture.ts) closes the
  channels and reaps the child before removing its uniquely allocated home,
  working directory and `TMPDIR`. [Scratch tests](../src/tests/fixture-scratch.test.ts)
  check `lstat` returns `ENOENT` after normal completion and injected failure,
  with a nested `.docker` directory and both external and dangling symlinks.
  The sibling control file is unchanged; a replaced scratch root is refused.
  This covers runner-local teardown of stopped fixture writers, not hostile
  concurrent changes by another process running as the runner user. Only the
  child's readiness marker is consumed; its output is not published.

### Fixture lifecycle evidence

The [lifecycle cases](../src/tests/memberships.real.test.ts) exercise success
and an injected interruption after the owned login. They verify two distinct
cleanup boundaries:

| Boundary                                        | What the tests observe                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Exact application cleanup while Auth is running | `Register` returns a new synthetic account; signed login returns the same subject and a bound family. That subject has no tenant assignments and cannot mint with the control's device. The scope logs out only its returned refresh family in `finally`. The old family cannot refresh; the unrelated seeded account still uses its original family to resolve both admitted demo tenant rows. The registered account can still log in, so logout did not delete it. The confirming login's family is also scoped and logged out. |
| Disposable process and store                    | Both normal and interrupted runs await child exit and confirm that the exact scratch root is gone. A fresh Memory host rejects the exact registered user's login with a fresh proof, and it rejects the original control family that was live at teardown. Its newly seeded control sees the expected demo tenants. This demonstrates process-local store isolation; it does not demonstrate deletion of individual persisted records.                                                                                             |

[Auth's public contract](../../../proto/atlas/auth/v1/auth.proto) does not
delete an account, assign or remove its tenant memberships, or create or
retire tenant registry/data. `Register` deliberately creates an unassigned
account; `RevokeDevice` needs a tenant-scoped account bearer, so this
newly registered account cannot revoke its own device through that method.
Where it is authorized, `RevokeDevice` sets a revoked status rather than
deleting the device, and previously minted access JWTs can remain valid to
expiry. [Logout](../../auth-service/src/auth-service/RefreshTokens.cs#L207)
records revocation for the family; success is not physical erasure of the
family or proof records. The same-store lifecycle assertion demonstrates
logical revocation on Memory, not Mongo durability or expiry.

The standard client-level test itself uses neither Mongo nor Redis. The
separate [joined Gateway HTTP lane](private-fixture-http.md) in the same
hosted job uses both. Demo registry rows are synthetic fixture data, not
provisioned tenants.

### Test-only runtime bindings

| Role    | Binding in this slice                                                                                                                                                                                                               | Evidence boundary                                                                                                                                                                                                            |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Gateway | Fastify injection with an explicit, fresh Memory session store and the fixture's real `AuthClient`; no Gateway listener, inherited store selection or optional service clients.                                                     | Standard `quality` signs and sends two encrypted logins, logs out only the owned session, observes that session gone in the store and at the HTTP route, and verifies the unrelated control's session response is unchanged. |
| Auth    | Real Release process on fixed runner loopback, with a minimal environment and an explicitly selected Memory provider in standard `quality`. The dormant persistence case uses explicit Mongo settings derived from the owned store. | No second host, TLS workload identity, sidecar, cluster route or production startup is exercised.                                                                                                                            |
| Mongo   | The opt-in persistence fixture resolves an exact container handle, verifies its ownership label and loopback publication, and supplies only that port, the fixed fixture database and replica set to Auth.                          | Not used by the client-level test. In the separate joined HTTP lane, typed seeding supplies the Mongo tenant rows; development seeding alone would not.                                                                      |
| Redis   | The opt-in persistence fixture resolves its own exact container handle the same way and opens the real adapter with only that loopback port and a key prefix tied to the fixture owner.                                             | Not used by the client-level test. The Redis reopen case is a store-adapter check, distinct from the joined Gateway HTTP run.                                                                                                |

The source/build inputs for this offline lane are the hosted checkout, the
checked-in [npm lockfile](../../../package-lock.json),
[Buf generation config](../../../buf.gen.yaml),
[RPC descriptor source](../../../proto/atlas/auth/v1/auth.proto) and the
Gateway `pretest` Release build of Auth; the workflow selects Node 24, not an
exact patch. The retained opt-in driver specifies pinned Mongo and Redis
image references; it does not establish deployable Gateway/Auth image
digests or provenance. These bindings do not populate the paired per-RPC mesh
slots of the [synthetic preflight](../src/tests/g1-g3-preflight.ts).
Missing or uncorrelated mesh evidence remains uncollected, and
`liveReady` remains false.

### Opt-in persistent-store fixtures

The earlier experiment jobs were single-use; they are not part of standard
CI. The reusable tests and
[hosted fixture driver](../../../scripts/g3-fixture-persistence-ci.sh) remain
for separately authorized verification on fresh GitHub-hosted runners. The
driver accepts the fixed modes `persistence` and `tenant`, creates
digest-pinned disposable stores published on runner loopback only, and
verifies removal by exact container handles. It does not accept external
datastore addresses. Do not dispatch a run or change `data-contracts` on the
strength of these instructions.

The [persistence case](../src/tests/g3-persistence.test.ts) starts and stops
two actual Auth processes against the same Mongo replica. It compares a
retained family, a deliberately revoked family for the same newly registered
account, and a separate registered control. It then verifies deleted and
retained session records by reopening the production Redis session-store
adapter. This is not a Redis server restart, a full Gateway HTTP restart,
physical deletion of Mongo records, or a live G3/G10 acceptance result.
The driver enables the otherwise skipped Vitest case only for the fresh
fixture it creates. The
[original persistence run](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49265933070/job/151571537076)
passed on its original revision.

The [tenant case](../../auth-service/tests/auth-service-tests/AuthRpcTests.TenantFixture.cs)
uses only Mongo, the typed
`TenantRegistration` and `MembershipDoc` repositories, and the real Auth
gRPC service with the generated .NET client on the ASP.NET test host. It
seeds exact synthetic rows without enabling the development account seed,
then retires the owned assignment and registry rows by ID and inserted
version. It checks application authorization after retirement and verifies
the control's rows and access while the store is still alive. The account,
device and family remain usable for non-tenant membership checks until store
teardown; tenant fence metadata is not individually removed. This case does
not provision tenant settings or test Gateway HTTP, mesh or deployment.
The driver compiles the tenant test only with `AtlasG3TenantFixture=true`
and filters to that case. The
[original tenant run](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49275521323/job/151604548766)
passed on its original revision. Ordinary `quality` does not rerun either
experiment.

The separate [sizing experiment](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49329824759/job/151795604106)
captured resource measurements for three rounds, but failed scratch cleanup.
Its job and harness are not retained as tests; this partial evidence does
not validate smaller requests, placement, or live readiness.

## Coverage and fixture matrix

The [Auth gRPC suite](../../auth-service/tests/auth-service-tests/AuthRpcTests.cs)
already checks finer application and storage behavior with the .NET client and
ASP.NET test host. The [existing Gateway tests](../src/tests/auth.test.ts)
use a synthetic gRPC server for HTTP routing, session and failure behavior;
the pre-existing Mongo case in the [real-service suite](../src/tests/memberships.real.test.ts)
also tests Gateway HTTP injection and real Auth for login, session,
membership, and account reads when its dependencies are supplied. Those
suites are unchanged. Here the new boundary is the actual Gateway client on
the wire, including method selection, serialized fields, bearer metadata,
and returned gRPC statuses.

| RPC                   | Existing reference                                                                                                                                                | New loopback assertion and fixture                                                                                                        | Later application evidence not provided here                                                                                                      |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Login`               | [Auth proof checks](../../auth-service/tests/auth-service-tests/AuthRpcTests.cs#L874); Mongo HTTP login                                                           | Two fresh signed device proofs with the synthetic seed succeed; repeat of the rotation family's login proof returns `UNAUTHENTICATED`.    | Gateway HTTP rejects missing/wrong-device or stale proof with its documented HTTP outcome, separately from Auth's decision.                       |
| `Logout`              | [Auth family lifecycle](../../auth-service/tests/auth-service-tests/AuthRpcTests.cs#L849); Gateway session tests                                                  | Logout succeeds; the logged-out family cannot exchange (`UNAUTHENTICATED`); the other family can still refresh.                           | HTTP cookie/session removal, delivery of upstream revocation, and persistence outage/fail-closed result.                                          |
| `Refresh`             | [Auth family lifecycle](../../auth-service/tests/auth-service-tests/AuthRpcTests.cs#L849)                                                                         | Independent family rotates to a usable credential; reuse of its old credential and subsequent use of its successor are `UNAUTHENTICATED`. | Expired family, inactive device, and Gateway session handling of ambiguous storage/transport failure.                                             |
| `ExchangeToken`       | [Auth tenant exchange](../../auth-service/tests/auth-service-tests/AuthRpcTests.cs#L722); Mongo HTTP account read                                                 | Bound device and member tenant allow account exchange. Wrong thumbprint is `UNAUTHENTICATED`; non-member tenant is `PERMISSION_DENIED`.   | Gateway's HTTP tenant pre-check vs. Auth's decision, and persistent-store failure.                                                                |
| `ExchangeFlagsToken`  | [Auth flags audience and contention](../../auth-service/tests/auth-service-tests/AuthRpcTests.cs#L766)                                                            | Flags audience issues a signed token; account audience request is `INVALID_ARGUMENT`; the flags token is rejected by account reads.       | Flags gateway route/target service consumption; read-only storage and contention behavior (including `ABORTED` → Gateway unavailable).            |
| `MintMembershipToken` | [Auth membership listing contract](../../auth-service/tests/auth-service-tests/AuthRpcTests.cs#L592); Mongo membership flow                                       | The active family and bound device yield a token usable for membership listing but not account reads.                                     | Invalid device/expired family at mint and independent verification of the token lifetime.                                                         |
| `GetJwks`             | [Auth smoke test](../../auth-service/tests/auth-service-tests/SmokeTests.cs#L22); historically sampled live success                                               | No bearer is sent, and the returned set verifies the flags signature, issuer and audience.                                                | A new live success correlated with both approved peers and effective admission; no key material retained.                                         |
| `GetMe`               | [Auth tenant-scoped reads](../../auth-service/tests/auth-service-tests/AuthRpcTests.cs#L722); Mongo HTTP account read; historically sampled missing-bearer denial | Tenant account token returns the caller. Missing, membership and flags bearers are `UNAUTHENTICATED`.                                     | Validly issued account token after membership removal (`PERMISSION_DENIED`); existing live positive procedure is separately opt-in.               |
| `ListMyMemberships`   | [Auth membership listing contract](../../auth-service/tests/auth-service-tests/AuthRpcTests.cs#L592); Mongo membership freshness test                             | User-only membership token returns both assigned tenants; a tenant account token is `UNAUTHENTICATED`.                                    | Fresh assignments through the live Gateway and admitted tenant registry, including removal and registry failure if approved.                      |
| `GetPermissions`      | [Auth tenant-scoped permissions](../../auth-service/tests/auth-service-tests/AuthRpcTests.cs#L755); Mongo HTTP account read invokes it                            | Tenant account token returns only the fixture role and permissions. Missing, membership and flags bearers are `UNAUTHENTICATED`.          | A previously valid tenant token after membership removal (`PERMISSION_DENIED`); distinct permission results for different live synthetic tenants. |

## Layer attribution and live evidence still needed

| Layer                           | Expected decision                                                                                                                                                                                              | Current limitation                                                                                                                                                                                                                                                                                                                        |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Edge/Gateway HTTP               | [Secure transport](secure-transport.md) requires fresh request-bound device proof and an active session where applicable; deny invalid proof/session (`401`) or unauthorized tenant (`403`) before forwarding. | The client-level test makes no Gateway HTTP requests. See the [joined HTTP matrix](private-fixture-http.md) for real Gateway and Redis evidence.                                                                                                                                                                                          |
| Gateway → Auth application gRPC | The actual Auth app decides each result in the matrix independently of mesh admission.                                                                                                                         | The client-level test uses Memory Auth. The separate joined HTTP fixture shows Mongo-backed account, tenant and logout behavior, not contention, outage, failover or the older provider-specific suites.                                                                                                                                  |
| Mesh transport and policy       | The [provisional policy](../../../infra/gke/apps/mesh-policy.yaml) expects the intended Gateway principal, destination, HTTP method, port and exact RPC path over STRICT mTLS; unintended traffic is denied.   | The loopback connection has no mesh. No effective policy, peer identity, live admission or denial is measured. The [historical smoke](../../../infra/atlas-terraform/docs/gke-cas-mtls-acceptance.md#3-gateevidence-matrix) is sampled evidence only. A gRPC status by itself does not attribute a denial to the mesh or the application. |

For a **separately approved** live run, record each selected case's timestamp,
synthetic case ID, source/policy/workload revisions, exact RPC, expected and
observed edge/mesh/app decision where applicable, joined peer/TLS metadata
and numeric status, ambiguity/loss, and fixture cleanup. Do not record payloads,
proofs, cookies, tokens, keys, raw logs, or real identities. Use the normal
approved path only. The standing [GetMe positive procedure](../../../infra/atlas-terraform/docs/gke-getme-evidence.md)
is scoped to a single case and requires separately approved observability;
there is no approved equivalent in this work for the other methods.

Before any live case, the [standing acceptance procedure](../../../infra/atlas-terraform/docs/gke-cas-mtls-acceptance.md)
requires separately named app, cluster, security, PKI and cost owners; a
fixture/data owner; approved case-specific traffic and state mutations;
isolated fixtures and verified removal; a bounded window, evidence custodian
and retention, spend, stop and recovery authority. In particular, keep
replay/rotation/logout cases on disposable families, never standing sessions.
Stop on unexpected authorization, evidence ambiguity or exposure, or
unverifiable cleanup. This test does not authorize those actions or close
G3/G10.
