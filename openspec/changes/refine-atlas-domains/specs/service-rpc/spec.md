# Spec Delta

## MODIFIED Requirements

### Requirement: gRPC contracts and service calls

Callers MUST enforce versioned contracts, bounded concurrency and deadlines without replaying non-idempotent operations.

The local rules R-230-1 through R-230-9 apply.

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

#### Scenario: Ambiguous refresh

- **WHEN** the refresh RPC exceeds its deadline after transmission
- **THEN** the gateway returns 504 and issues no automatic retry.
