# Spec Delta

## MODIFIED Requirements

### Requirement: Flag model and evaluation

Flag evaluation MUST be deterministic for the admitted tenant. Degraded public defaults MUST NOT authorize access or carry a cache revision.

The local rules R-260-1 through R-260-12 apply.

#### Scenario: AC-260-1 — A snapshot violates its schema

- **WHEN** a snapshot violates its schema
- **THEN** Every invalid snapshot case in R-260-1 to R-260-3 is rejected and returns only defaults.

_Verification_ — `dotnet test` in `apps/atlas-services/feature-flag-service/`

#### Scenario: AC-260-2 — Several flag rules match

- **WHEN** several flag rules match
- **THEN** The kill switch wins first. An unknown plan disables the flag. Otherwise the first applicable editable override, plan rule or global default wins.

_Verification_ — engine tests

#### Scenario: AC-260-3 — A fixed subject enters a rollout

- **WHEN** a fixed subject enters a rollout
- **THEN** Fixed vectors for `BucketV1` match the documented algorithm.

_Verification_ — engine tests

#### Scenario: AC-260-4 — A cached snapshot expires

- **WHEN** a cached snapshot expires
- **THEN** An expired cached snapshot is not served after a failed read.

_Verification_ — engine tests with a fake clock

#### Scenario: AC-260-5 — The snapshot revision changes

- **WHEN** the snapshot revision changes
- **THEN** The cache revision changes when any of its four inputs changes.

_Verification_ — engine tests

#### Scenario: Degradation during protected access

- **WHEN** evaluation fails and a public default enables a visible feature for a user without permission
- **THEN** the user still cannot perform the protected operation and receives no usable evaluation revision.

### Requirement: Evaluation RPC

The evaluation service MUST authenticate its own audience and verify current membership before computing flags. Dependency failures and failed admission MUST NOT be converted into successful default responses.

The local rules R-261-1 through R-261-10 apply.

#### Scenario: AC-261-1 — A bearer token is invalid

- **WHEN** a bearer token is invalid
- **THEN** Missing, duplicate, malformed, wrong-audience, expired and over-long tokens return their statuses.

_Verification_ — `dotnet test` in `apps/atlas-services/feature-flag-service/`

#### Scenario: AC-261-2 — Caller headers contradict signed claims

- **WHEN** caller headers contradict signed claims
- **THEN** A mismatched tenant or user header, or any `x-roles` header, is rejected.

_Verification_ — trust-boundary tests

#### Scenario: AC-261-3 — Membership changes after token issuance

- **WHEN** membership changes after token issuance
- **THEN** Changed roles or a removed membership deny a still-valid token.

_Verification_ — trust-boundary tests

#### Scenario: AC-261-4 — The identity service is unavailable

- **WHEN** the identity service is unavailable
- **THEN** An AuthService outage returns `TRANSPORT_UNAVAILABLE`, never `OK`.

_Verification_ — trust-boundary tests

#### Scenario: AC-261-5 — The activation plan does not match

- **WHEN** the activation plan does not match
- **THEN** The service refuses to start with a mismatched activation plan.

_Verification_ — startup test

#### Scenario: AC-261-6 — Providers evaluate identical inputs

- **WHEN** providers evaluate identical inputs
- **THEN** Memory and Mongo contract cases both pass, with zero skipped tests.

_Verification_ — `dotnet test` with a disposable Mongo replica set

#### Scenario: Valid token after removal

- **WHEN** an unexpired correctly signed token arrives after membership revocation
- **THEN** the service denies the evaluation even if a previous result was cached.
