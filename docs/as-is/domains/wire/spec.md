# DOM-WIRE · Current behavior

The portal composes REST middleware with a browser device key. Gateway discovery and liveness routes have no handler-level user role check. Proof preparation does not establish business authorization. The generic GraphQL utility has no local role check and its support for partial data does not imply that the portal uses it.

Evidence at a5450f3. VERIFIED means directly observed in source. Test paths identify related static evidence only. Actors and purposes describe likely use.

## FEAT-WIRE-001 · Prepare device-bound requests

- **Purpose and actors.** Browser clients send authenticated account traffic through the REST middleware.
- **Preconditions and trigger.** With IndexedDB and Web Crypto available, the client obtains a device key and composes encryptBody with dpop.
- **Main flow.** Reuse or create a P-256 device key. For a login write obtain the gateway key, encrypt the body, attach proof and reject redirects.
- **Alternative.** A bodyless GET signs the destination without key discovery. A sealed request may refresh once for an unknown key response.
- **Failure.** An unsupported URL or body configuration raises a configuration error. An aborted request cannot take the refresh branch.
- **Postconditions, state and side effects.** The browser stores device material, closes the database, caches gateway keys by origin and mutates outgoing headers and body.

```text
ID: REQ-WIRE-001
Title: Prepare device-bound requests
Status: VERIFIED
Confidence: HIGH

Description:
  BR-WIRE-001 — Only POST, PUT and PATCH can acquire an envelope. A sealed HTTP 409 unknown_kid permits one refresh per options object if still active.

Acceptance Criteria:
  Given a valid device key and bodyless HTTPS session request
  When the middleware prepares the request
  Then a DPoP header is added and no gateway encryption key is fetched.

Evidence:
  - File: packages/utils/pure-utils/src/request/secure.ts
    Symbol: deviceKey
    Lines: 49-70
  - File: packages/utils/pure-utils/src/request/secure.ts
    Symbol: dpop
    Lines: 118-176
  - File: packages/utils/pure-utils/src/request/secure.ts
    Symbol: unknownKid, encryptBody
    Lines: 300-382
  - File: apps/admin-portal/src/api/client.ts
    Symbol: createPortalRequest
    Lines: 45-108

Test: packages/utils/pure-utils/src/tests/request/secure.test.ts

Related Requirements:
  - REQ-WIRE-002

Open Questions:
  - How do managed browsers handle unavailable IndexedDB?
```

## FEAT-WIRE-002 · Discover gateway encryption keys

- **Purpose and actors.** Client applications retrieve public key metadata before protected writes.
- **Preconditions and trigger.** A gateway configured with an encryption keyring receives GET /api/crypto/keys.
- **Main flow.** Ask publicKeys for keys and cache lifetime. Send a keys object with a public revalidation header.
- **Alternative.** When no ring or auth configuration is supplied this route is absent.
- **Failure.** A key retrieval exception returns 503 keys_unavailable with no-store.
- **Postconditions, state and side effects.** Clients can cache a successful result. The route performs no account mutation.

```text
ID: REQ-WIRE-002
Title: Discover gateway encryption keys
Status: VERIFIED
Confidence: HIGH

Description:
  BR-WIRE-002 — Public discovery has no local authentication requirement and uses the lifetime returned by the ring.

Acceptance Criteria:
  Given a working keyring returning keys and maxAge
  When an anonymous GET requests the key collection
  Then the response includes keys and a public max-age matching maxAge with must-revalidate.

Evidence:
  - File: apps/api-gateway/src/server.ts
    Symbol: buildServer
    Lines: 10-47

Test: apps/api-gateway/src/tests/crypto.test.ts

Related Requirements:
  - REQ-WIRE-001

Open Questions:
  - Which deployed intermediaries honor revalidation?
```

## FEAT-WIRE-003 · Report gateway liveness

- **Purpose and actors.** Monitoring clients check whether the gateway can serve simple requests.
- **Preconditions and trigger.** A built Fastify server receives GET /healthz or a GraphQL health query on /graphql.
- **Main flow.** The REST handler returns status ok. Yoga resolves Query.health to ok.
- **Alternative.** Yoga accepts GET, POST and OPTIONS at the transport layer and forwards response headers, status and body.
- **Failure.** GraphQL errors are delegated to Yoga. Dependency failure alone has no explicit effect on either constant result.
- **Postconditions, state and side effects.** No session or database state changes in the handlers.

```text
ID: REQ-WIRE-003
Title: Report gateway liveness
Status: VERIFIED
Confidence: HIGH

Description:
  BR-WIRE-003 — These unauthenticated handlers report local liveness without testing upstream readiness.

Acceptance Criteria:
  Given a server built without auth or a keyring
  When GET /healthz and POST /graphql with { health } succeed
  Then both return 200 with status ok and data.health ok respectively.

Evidence:
  - File: apps/api-gateway/src/server.ts
    Symbol: buildServer
    Lines: 49-70

Test: apps/api-gateway/src/tests/server.test.ts

Related Requirements:
  - REQ-WIRE-004

Open Questions:
  - Where is dependency readiness measured separately?
```

## FEAT-WIRE-004 · Interpret GraphQL partial responses

- **Purpose and actors.** Application developers choose whether to consume usable data alongside resolver errors.
- **Preconditions and trigger.** The GraphQL engine receives an HTTP response for a prepared request.
- **Main flow.** Parse the response, check the object and error shapes, apply an optional decoder and return the result with status and headers.
- **Alternative.** Partial mode can retain valid object data alongside GraphQL errors.
- **Failure.** Non-success HTTP status produces an HTTP error. Invalid successful response shapes produce decode errors. Errors without data remain fatal.
- **Postconditions, state and side effects.** No persistence occurs in response parsing. The caller receives a result or typed exception.

```text
ID: REQ-WIRE-004
Title: Interpret GraphQL partial responses
Status: VERIFIED
Confidence: HIGH

Description:
  BR-WIRE-004 — With valid data and valid errors, partial mode returns both. Strict mode raises a graphql request error.

Acceptance Criteria:
  Given a successful response containing object data and a valid nonempty errors list
  When partial mode is disabled
  Then the engine raises a graphql request error.

Evidence:
  - File: packages/utils/pure-utils/src/request/graphql.ts
    Symbol: graphql
    Lines: 130-210

Test: packages/utils/pure-utils/src/tests/request/graphql.test.ts

Related Requirements:
  - REQ-WIRE-003

Open Questions:
  - Which consumers opt into partial mode?
```
