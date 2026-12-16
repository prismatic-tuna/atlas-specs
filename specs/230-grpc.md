# SPEC-230: gRPC contracts and service calls

| Field    | Value                                                                                                                            |
| -------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                            |
| Phase    | Services                                                                                                                         |
| Assumes  | The AuthService domain in `apps/atlas-services/auth-service/`; the gateway's AuthService client interface and REST error mapping |
| Delivers | `apps/atlas-services/proto/` (buf module), AuthService gRPC server, gateway AuthService client                                   |

## Context

Internal services talk gRPC over HTTP/2 using contracts in one buf module.
TypeScript code for the gateway is generated with buf; the .NET services
compile the same `.proto` files with Grpc.Tools. This spec gives the gateway's AuthService
interface a real network implementation.

## Goals

- One proto module with lint and breaking-change checks.
- The AuthService RPCs implemented and called by the gateway with deadlines,
  bulkheads and circuit breakers.

## Out of scope

- Transport encryption and service identity. Calls in this spec run
  plaintext HTTP/2 on loopback only.
- Implementing `featureflag.proto` (the contract file exists; no server yet).

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                            |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-230-1 | Protos MUST live at `proto/atlas/<domain>/v1/<domain>.proto` with `package atlas.<domain>.v1`; `buf.yaml` and `buf.gen.yaml` sit inside `proto/`.                                                                                                                      |
| R-230-2 | `buf lint` (STANDARD) and `buf breaking --against` the `main` branch (FILE level) MUST pass for every proto change.                                                                                                                                                    |
| R-230-3 | Generated TypeScript MUST be produced by `buf generate` into `api-gateway/src/gen/` and never committed; .NET MUST use `<Protobuf Include>` against the same files.                                                                                                    |
| R-230-4 | `atlas.auth.v1.AuthService` MUST provide: `Login`, `Refresh`, `ExchangeToken`, `ExchangeFlagsToken`, `MintMembershipToken`, `Logout`, `GetMe`, `ListMyMemberships`, `GetPermissions`, `GetJwks`, `ListDevices`, `RevokeDevice`. `Register` exists only in Development. |
| R-230-5 | Account RPCs (`GetMe`, `GetPermissions`, `ListDevices`, `RevokeDevice`) MUST require `authorization: Bearer <jwt>` metadata with the sole audience `auth-service`. `ListMyMemberships` MUST accept only a ≤60-second user-only token from `MintMembershipToken`.       |
| R-230-6 | The gateway MUST verify every access JWT against AuthService's JWKS and cache it per session, audience, token kind and tenant until expiry.                                                                                                                            |
| R-230-7 | Every gateway call MUST have a two-second deadline. Membership calls use their own eight-call pool and circuit; other calls share a 32-call pool, of which sign-in may use at most 16. A circuit opens for ten seconds after five consecutive failures.                |
| R-230-8 | gRPC status codes MUST map to REST statuses: `UNAVAILABLE` → 503, `DEADLINE_EXCEEDED` → 504, `INTERNAL` and unknown → 502; the gateway MUST NOT retry non-idempotent RPCs (Login, Refresh, Logout) automatically.                                                      |
| R-230-9 | The placeholder `PingService` MUST NOT be carried over.                                                                                                                                                                                                                |

## Design

```
apps/atlas-services/proto/
├── buf.yaml            # module root = proto/, lint STANDARD, breaking FILE
├── buf.gen.yaml        # ts-proto, outputServices=grpc-js → ../api-gateway/src/gen
└── atlas/
    ├── auth/v1/auth.proto
    └── featureflag/v1/featureflag.proto   # contract only; no server yet
```

> **D-230-1** gRPC for internal calls, REST at the edge. _Reason:_ typed,
> versioned contracts and HTTP/2 between services; browsers keep a simple,
> cacheable REST API. Rejected: REST between services (no shared schema).

> **D-230-2** Breaking-change check against `main`. _Reason:_ the gateway and
> AuthService deploy together today, but contracts must not break silently
> once they deploy independently.

> **D-230-3** .NET code is generated with Grpc.Tools, not buf. _Reason:_ it
> is the standard .NET path and needs no extra tooling; buf still lints and
> checks breaking changes for every `.proto` file.

## Acceptance criteria

| ID       | Check                                                                                                                                           | How it runs                                                                                 |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| AC-230-1 | `buf lint`, `buf breaking --against '.git#branch=main'` and `buf generate` succeed                                                              | run in `apps/atlas-services/proto/`                                                         |
| AC-230-2 | AuthService gRPC contract tests cover every RPC, including audience rejection and the membership-token rules                                    | `dotnet test` in `apps/atlas-services/`                                                     |
| AC-230-3 | Gateway integration test runs against a real AuthService container on loopback: login, me, refresh, logout                                      | integration test in `apps/atlas-services/api-gateway/` with AuthService running on loopback |
| AC-230-4 | Resilience tests: deadline exceeded, circuit open, bulkhead full — each produces the specified REST status and no retry of non-idempotent calls | gateway tests with a fault-injecting fake server                                            |

## Risks

| Risk                                    | Mitigation                                                                                   |
| --------------------------------------- | -------------------------------------------------------------------------------------------- |
| Generated code differs between machines | Pin `buf` and plugin versions; generate only to validate; generated code is never committed. |
