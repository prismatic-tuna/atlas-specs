# Request handling and gateway health

## Purpose

Describe client proof preparation, encryption key discovery, local gateway health and GraphQL response handling.

## Requirements

### Requirement: REQ-WIRE-001 Prepare device-bound requests

The secure middleware SHALL attach device proof to the supported session request without fetching an encryption key for a bodyless GET. It SHALL limit envelopes to POST, PUT and PATCH and allow at most one active unknown-key refresh per options object for a sealed HTTP 409 unknown_kid response.

[Evidence](#req-wire-001)

#### Scenario: REQ-WIRE-001 Prepare device-bound requests

- **GIVEN** a valid device key and bodyless HTTPS session request
- **WHEN** the middleware prepares the request
- **THEN** a DPoP header is added and no gateway encryption key is fetched.

### Requirement: REQ-WIRE-002 Discover gateway encryption keys

The gateway SHALL expose the public encryption key collection without session authentication when a keyring is configured. Successful responses SHALL use the ring’s maxAge with public caching and must-revalidate.

[Evidence](#req-wire-002)

#### Scenario: REQ-WIRE-002 Discover gateway encryption keys

- **GIVEN** a working keyring returning keys and maxAge
- **WHEN** an anonymous GET requests the key collection
- **THEN** the response includes keys and a public max-age matching maxAge with must-revalidate.

### Requirement: REQ-WIRE-003 Report gateway liveness

The gateway SHALL expose local health through `GET /healthz` and the GraphQL health query independently of authentication and encryption configuration. Neither check SHALL require upstream readiness.

[Evidence](#req-wire-003)

#### Scenario: REQ-WIRE-003 Report gateway liveness

- **GIVEN** a server built without auth or a keyring
- **WHEN** GET /healthz and POST /graphql with { health } succeed
- **THEN** both return 200 with status ok and data.health ok respectively.

### Requirement: REQ-WIRE-004 Interpret GraphQL partial responses

For a successful GraphQL response with valid object data and nonempty valid errors, the engine SHALL raise a graphql request error in strict mode and return both data and errors in partial mode.

[Evidence](#req-wire-004)

#### Scenario: REQ-WIRE-004 Interpret GraphQL partial responses

- **GIVEN** a successful response containing object data and a valid nonempty errors list
- **WHEN** partial mode is disabled
- **THEN** the engine raises a graphql request error.

## Implementation evidence

### REQ-WIRE-001

[Supporting analysis](../../../domains/wire/spec.md) · BR-WIRE-001 · source snapshot `a5450f3`

- [`packages/utils/pure-utils/src/request/secure.ts`](../../../../../packages/utils/pure-utils/src/request/secure.ts#L49) · `deviceKey` · lines 49-70
- [`packages/utils/pure-utils/src/request/secure.ts`](../../../../../packages/utils/pure-utils/src/request/secure.ts#L118) · `dpop` · lines 118-176
- [`packages/utils/pure-utils/src/request/secure.ts`](../../../../../packages/utils/pure-utils/src/request/secure.ts#L300) · `unknownKid, encryptBody` · lines 300-382
- [`apps/admin-portal/src/api/client.ts`](../../../../../apps/admin-portal/src/api/client.ts#L45) · `createPortalRequest` · lines 45-108

### REQ-WIRE-002

[Supporting analysis](../../../domains/wire/spec.md) · BR-WIRE-002 · source snapshot `a5450f3`

- [`apps/api-gateway/src/server.ts`](../../../../../apps/api-gateway/src/server.ts#L10) · `buildServer` · lines 10-47

### REQ-WIRE-003

[Supporting analysis](../../../domains/wire/spec.md) · BR-WIRE-003 · source snapshot `a5450f3`

- [`apps/api-gateway/src/server.ts`](../../../../../apps/api-gateway/src/server.ts#L49) · `buildServer` · lines 49-70

### REQ-WIRE-004

[Supporting analysis](../../../domains/wire/spec.md) · BR-WIRE-004 · source snapshot `a5450f3`

- [`packages/utils/pure-utils/src/request/graphql.ts`](../../../../../packages/utils/pure-utils/src/request/graphql.ts#L130) · `graphql` · lines 130-210
