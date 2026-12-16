# Private Gateway HTTP fixture caller

This test runs the **actual** `dist/main.js` startup, not Fastify injection,
and sends real HTTP requests through Gateway to Release AuthService. There
are two separate hosted PR lanes: the database-free lane uses Auth Memory
and Gateway in-process sessions; the existing private HTTP step uses
digest-pinned disposable stores with both Memory Auth + Redis and Mongo
Auth + Redis. These are service integration, **not managed-cloud E2E**.

```mermaid
flowchart LR
  CI["Automatic hosted PR CI"]
  subgraph dbfree["Database-free lane · loopback only, no store services"]
    BFC["Same private HTTP caller"]
    BFG["Real Gateway startup · memory sessions"]
    BFA["Release Auth Kestrel · Memory"]
    BFC <-->|"same eight HTTP cases"| BFG
    BFG <-->|"real gRPC"| BFA
  end
  subgraph private["Fresh loopback-only network namespace · no published ports"]
    C["Private caller · two synthetic identities over stdin"]
    G["Real Gateway startup · 127.0.0.1:3000 from caller"]
    A["Real Release Auth Kestrel · loopback h2c"]
    R["Pinned Redis · separate Memory and Mongo session prefixes"]
    B["Auth Memory · baseline"]
    M["Pinned Mongo · writable single-node replica · tmpfs"]
    T["Typed .NET fixture · seed and readback"]
    C <-->|"encrypted login and signed session/account/logout HTTP"| G
    G <-->|"Gateway AuthClient · real gRPC statuses"| A
    G <-->|"real Redis session store"| R
    A --- B
    A <-->|"accounts, proofs, refresh families and tenant data"| M
    T -.->|"seed control rows; verify persisted results"| M
  end
  CI --> BFC
  CI --> C
  CI --> L["Redacted artifact · checkout SHA, fixed case IDs and teardown"]
```

## Caller contract

[`gateway-fixture-caller.ts`](../src/tests/gateway-fixture-caller.ts) is a
standalone test entrypoint. It accepts no target or credentials in arguments.
The optional port override changes only the IPv4 loopback transport, not the
fixed browser Origin and proof binding. The only account input is a bounded JSON pair of pre-seeded
synthetic accounts on stdin (`owned` and `control` with `email` and `password`);
owned accounts must have fixture names under `example.test`, and the control
is the fixture-only demo account with `atlas-demo` membership. It only reaches
IPv4 loopback (port `3000` by default), rejects redirects, keeps cookies/proofs in process
memory and emits fixed labels. It does not bootstrap tenants, operate on a
remote target, or run cleanup outside its owned logout case.

For a future admitted fixture, the
[run-only driver](../../../infra/atlas-terraform/proposals/atlas12-first-window/run-only.md)
runs **this same caller** through an approved private forward to the Gateway
pod with pre-seeded test accounts. No cloud runner, credentials or Kubernetes
permissions are supplied here. Hosted
configuration uses the existing non-production loopback Auth transport and a
temporary encryption key. The Gateway's all-interface bind is confined to a
private namespace with only loopback. A future GKE lane still needs explicit
private admission, target/revision evidence, approved credential custody and
separately observed mesh/CAS results. Do not use a production service or assign
the hosted tests a managed-cloud verdict.

## Hosted case matrix

All three provider combinations must pass every caller case. The paths below
describe the existing Redis-enabled runs; in the database-free run Gateway
uses the same session operations with its in-process adapter. The artifact
records outcomes, not per-hop traces.

| Case                                                                           | Expected result                                                                                                                                                                                                                                                                                                                 | Path                                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `input`                                                                        | Accept only the bounded synthetic pair from stdin.                                                                                                                                                                                                                                                                              | Caller only.                                                                                                                                                                                                                                             |
| `health-and-graphql`, `public-encryption-key`                                  | Health, GraphQL health POST and RSA public envelope key succeed.                                                                                                                                                                                                                                                                | Gateway only. The HTTP envelope key is not Auth's JWKS.                                                                                                                                                                                                  |
| `missing-csrf-and-anonymous`                                                   | Missing CSRF headers give `403`; a request without a cookie gives `401`.                                                                                                                                                                                                                                                        | Gateway rejects locally; neither Auth nor Redis is needed for these requests.                                                                                                                                                                            |
| `two-device-bound-logins`                                                      | Each signed envelope creates a different cookie and a different synthetic subject.                                                                                                                                                                                                                                              | Gateway → Auth `Login`, membership mint/list and JWKS; Auth reads the account and writes proof, device and family state. Gateway creates the Redis sessions.                                                                                             |
| `login-proof-replay-and-wrong-device`                                          | Replayed owned login and control device on the owned cookie both give `401`.                                                                                                                                                                                                                                                    | The login replay reaches Auth's proof store; the wrong device is rejected at Gateway after Redis session lookup, before Auth.                                                                                                                            |
| `restore-and-tenant-authorization`                                             | Both sessions restore. The unassigned account gets `403`; the control gets its own subject, role and permission.                                                                                                                                                                                                                | Redis-backed session and proof binding; Auth membership mint/list, with the registry consulted for the control. Gateway's pre-check denies the unassigned account before tenant exchange. Control reaches `ExchangeToken`, `GetPermissions` and `GetMe`. |
| `owned-logout-preserves-control`                                               | `204` clears the owned cookie; its old cookie cannot restore or read an account. The control's session and tenant account response are unchanged.                                                                                                                                                                               | Gateway deletes the owned Redis session and calls Auth `Logout`. Follow-up requests with the removed cookie stop at Gateway after Redis lookup; the control still reaches Auth.                                                                          |
| `owned-redis-session-retired`                                                  | From an empty prefix to exactly one primary session, owned by the control.                                                                                                                                                                                                                                                      | Hosted Redis readback only; proof keys may remain until expiry or teardown.                                                                                                                                                                              |
| `mongo-tenant-seeded`, `mongo-owned-family-retired`, `mongo-control-preserved` | Control rows are seeded by typed repositories. Readback identifies the two families, finds the owned logout intent or its processed marker, and confirms the control family remains active with no logout intent. The control registry/membership versions and both accounts remain; the owned account still has no membership. | Hosted Mongo companion only. Confirms the persisted effect of the joined HTTP flow, not physical deletion or refusal of a separately presented old refresh credential.                                                                                   |
| `teardown`                                                                     | The exact two owned containers, their ephemeral storage and the scratch root are removed. Cleanup failure fails the step.                                                                                                                                                                                                       | Hosted runner only. Only the redacted artifact remains.                                                                                                                                                                                                  |

The automatic PR step in [standard CI](../../../.github/workflows/ci.yml) is
**Exercise private Gateway HTTP with Memory and Mongo Auth**. It runs after
ordinary tests, even if an ordinary test failed, without changing the failed
job verdict. It uses the standard Gateway build and the Release Auth built
with the companion. The Memory run uses the existing development seed. The
Mongo run registers both accounts
through real Auth RPC and seeds only the control's `atlas-demo` registry and
membership using the [existing typed tenant fixture](../../auth-service/tests/auth-service-tests/AuthRpcTests.TenantFixture.cs).
That setup is not a Gateway HTTP route and does not provision a tenant
database or enable Mongo development seeding. GitHub retains the
`gateway-http-evidence` artifact (checkout SHA, phase/case results and cleanup;
no service logs, credentials, request/response bodies or store contents).

The ten [client-level RPC cases](g3-auth-rpc-coverage.md) still run separately
in ordinary `quality` and in the database-free job; they are not ten HTTP
routes. In particular, `Refresh` rotation/reuse and `ExchangeFlagsToken` are
client-level here, not part of the joined HTTP matrix.

## Database-free receipts and exclusions

`CI / gateway-database-free` runs all Gateway Vitest files with no database
configuration and executes the Release Auth .NET contracts other than the
Mongo cases and `AuthFailoverTests`. Runtime tests use a fresh loopback-only
network namespace and scrubbed environment. The job starts no Redis or
Mongo container. `gateway-database-free-evidence` records the actual checkout,
the eight joined HTTP cases, separate Gateway/real Auth client and .NET
contract results, store exclusions and teardown; raw test output is not
published.

The memory session is retired through real HTTP and the control is preserved.
This is not Redis key/lock readback, Mongo seed/retirement or family disposition,
storage-outage/failover, or durability across restarts. Those checks have not
been removed from existing suites. The separate store restart and precise
tenant-row retirement experiments are not rerun here. The joined cases also do
not cover flags/tenant-settings service calls, workload trust, mesh/connection
lifecycle or exporter coverage. **Managed GKE, Istio and Google CAS are not
part of these hosted receipts.** See the
[separate managed-cloud review](https://github.com/prismatic-tuna/atlas-monorepo/pull/35)
for those boundaries.
