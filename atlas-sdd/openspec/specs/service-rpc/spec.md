# Service RPC Specification

## Purpose

Keep versioned gRPC contracts compatible and contain upstream failures.

## Contract

### Rules 230

**gRPC contracts and service calls** · [Acceptance](#requirement-230-rpc-contracts)

**Scope** — `apps/atlas-services/proto/` (buf module), AuthService gRPC server, gateway AuthService client

**Prerequisites** — The AuthService domain in `apps/atlas-services/auth-service/`; the gateway's AuthService client interface and REST error mapping

- **R-230-1** Protos MUST live at `proto/atlas/<domain>/v1/<domain>.proto` with `package atlas.<domain>.v1`; `buf.yaml` and `buf.gen.yaml` sit inside `proto/`.
- **R-230-2** `buf lint` (STANDARD) and `buf breaking --against` the `main` branch (FILE level) MUST pass for every proto change.
- **R-230-3** Generated TypeScript MUST be produced by `buf generate` into `api-gateway/src/gen/` and never committed; .NET MUST use `<Protobuf Include>` against the same files.
- **R-230-4** `atlas.auth.v1.AuthService` MUST provide: `Login`, `Refresh`, `ExchangeToken`, `ExchangeFlagsToken`, `MintMembershipToken`, `Logout`, `GetMe`, `ListMyMemberships`, `GetPermissions`, `GetJwks`, `ListDevices`, `RevokeDevice`. `Register` exists only in Development.
- **R-230-5** Account RPCs (`GetMe`, `GetPermissions`, `ListDevices`, `RevokeDevice`) MUST require `authorization: Bearer <jwt>` metadata with the sole audience `auth-service`. `ListMyMemberships` MUST accept only a ≤60-second user-only token from `MintMembershipToken`.
- **R-230-6** The gateway MUST verify every access JWT against AuthService's JWKS and cache it per session, audience, token kind and tenant until expiry.
- **R-230-7** Gateway Auth RPCs MUST use a two-second deadline. Membership calls use a separate eight-call pool and circuit. Other Auth calls share 32 slots with a maximum of 16 for sign-in. Open a circuit for ten seconds after five consecutive failures. Evaluation and tenant read deadlines are 1.25 s and 2.5 s respectively.
- **R-230-8** The gateway MUST map deadline to 504, unavailable, open circuit or full pool to 503 and internal or unknown failures to 502. It MUST NOT transparently retry Login, Refresh or Logout. After local logout commits, expiry-bounded background revocation is separate from request retries.
- **R-230-9** The target MUST omit the placeholder PingService. Before removal, identify deployed consumers and migrate them or obtain owner confirmation that none remain.

## Requirements

### Requirement: 230 RPC contracts

Callers MUST enforce versioned contracts, bounded concurrency and deadlines without replaying non-idempotent operations.

Apply [the gRPC contracts and service calls rules](#rules-230).

#### Scenario: AC-230-1 — Contracts change against main

- **WHEN** contracts change against main
- **THEN** `buf lint`, `buf breaking --against '.git#branch=main'` and `buf generate` succeed.

_Verification_ — run in `apps/atlas-services/proto/`

#### Scenario: AC-230-2 — A caller invokes an authentication RPC

- **WHEN** a caller invokes an authentication RPC
- **THEN** AuthService gRPC contract tests cover every RPC, including audience rejection and the membership-token rules.

_Verification_ — `dotnet test` in `apps/atlas-services/`

#### Scenario: AC-230-3 — The gateway connects to an isolated authentication container

- **WHEN** the gateway connects to an isolated authentication container
- **THEN** Gateway integration test runs against a real AuthService container on loopback: login, me, refresh, logout.

_Verification_ — integration test in `apps/atlas-services/api-gateway/` with AuthService running on loopback

#### Scenario: AC-230-4 — An upstream resilience limit is reached

- **WHEN** an upstream resilience limit is reached
- **THEN** Deadline expiry, an open circuit and a full bulkhead each produce the specified REST status without retrying non-idempotent calls.

_Verification_ — gateway tests with a fault-injecting fake server

#### Scenario: EX-230-1 — Ambiguous refresh

- **WHEN** the refresh RPC exceeds its deadline after transmission
- **THEN** the gateway returns 504 and issues no automatic retry.
