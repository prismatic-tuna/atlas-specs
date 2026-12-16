# Shared Utilities Specification

## Purpose

Provide portable request and branding utilities without framework dependencies.

## Contract

### Rules 120

**Portable utilities in `@atlas/pure-utils`** · [Acceptance](#requirement-120-portable-utilities)

**Scope** — `apps/atlas-monorepo/packages/utils/pure-utils/`

**Prerequisites** — The npm + Nx workspace at `apps/atlas-monorepo/`

- **R-120-1** The package MUST be ESM-only, `sideEffects: false`, with exports `.`, `./branding`, `./request`, `./request/rest`, `./request/graphql`, `./request/secure`, `./request/testing`.
- **R-120-2** No entry point MAY import Vue, Node built-ins, or anything that is not available in both modern browsers and Node 24. `./request/secure` MAY require Web Crypto and IndexedDB and MUST fail with a typed error where they are missing.
- **R-120-3** Every request MUST go through the middleware chain `(ctx, next) => Promise<EngineResult>` and MUST fail only with `RequestError`, whose `kind` is one of `network`, `timeout`, `http`, `aborted`, `graphql`, `decode` or `config`. Preserve the public client discriminants. An unclaimed target is a configuration failure.
- **R-120-4** `./request/secure` MUST hold a non-extractable device key in IndexedDB, sign a fresh ES256 proof over method and external origin plus pathname, and include the hash of the exact transmitted bytes only for a request with a body. Encrypt each body with a fresh AES-256-GCM key wrapped with RSA-OAEP-256.
- **R-120-5** `./branding` MUST be a pure function that accepts untrusted input and returns only allow-listed fields and values; the same function is used by the api-gateway.
- **R-120-6** `./request/testing` MUST provide an in-memory engine so consumers can test without a network.
- **R-120-7** Each entry point MUST have a size budget enforced by a test.
- **R-120-8** Public functions MUST have JSDoc; the repository lint rule `exported-jsdoc` enforces it.
- **REQ-UI-006** The branding sanitizer SHALL exclude unsupported keys from accepted tokens and report them as rejected. It SHALL enforce the 64-character limit and minimum contrast ratios of 3 for border tokens and 4.5 for other supported tokens.
- **REQ-WIRE-001** The secure middleware SHALL attach device proof to the supported session request without fetching an encryption key for a bodyless GET. It SHALL limit envelopes to POST, PUT and PATCH and allow at most one active unknown-key refresh per options object for a sealed HTTP 409 unknown_kid response.
- **REQ-WIRE-004** For a successful GraphQL response with valid object data and nonempty valid errors, the engine SHALL raise a graphql request error in strict mode and return both data and errors in partial mode.

## Requirements

### Requirement: 120 Portable utilities

Portable clients MUST preserve typed request errors and keep cryptographic state inside the secure adapter.

Apply [the Portable utilities in `@atlas/pure-utils` rules](#rules-120).

#### Scenario: AC-120-1 — Utilities are packaged

- **WHEN** utilities are packaged
- **THEN** Build emits ESM and `.d.ts` for every export; `publint` and `attw --profile esm-only` pass.

_Verification_ — `npm run build && npm run lint:package` in `apps/atlas-monorepo/`

#### Scenario: AC-120-2 — The request engine executes middleware

- **WHEN** the request engine executes middleware
- **THEN** Unit tests pass, including middleware order, every `RequestError` kind, and abort handling.

_Verification_ — `nx test pure-utils`

#### Scenario: AC-120-3 — A client uses secure transport

- **WHEN** a client uses secure transport
- **THEN** Secure transport tests prove: key is non-extractable, each proof is unique and bound to method, origin and path, plus the body hash for sealed requests, envelopes decrypt only with the matching private key.

_Verification_ — `nx test pure-utils` (browser-like environment)

#### Scenario: AC-120-4 — Branding includes unsafe values

- **WHEN** branding includes unsafe values
- **THEN** Branding tests reject script URLs, unknown fields and oversized values.

_Verification_ — `nx test pure-utils`

#### Scenario: AC-120-5 — Entry sizes are measured

- **WHEN** entry sizes are measured
- **THEN** Size budgets hold for every entry point.

_Verification_ — `npm run test:size`

#### Scenario: AC-120-6 — Utility dependencies are resolved

- **WHEN** utility dependencies are resolved
- **THEN** An import check confirms no entry point pulls in `vue` or `node:` modules.

_Verification_ — lint rule in `apps/atlas-monorepo/`

#### Scenario: EX-120-1 — Repeated payload

- **WHEN** a caller sends the same protected body twice
- **THEN** each request has a distinct proof and encryption key while the device key stays non-extractable.

#### Scenario: REQ-UI-006 — Filter tenant palette values

- **GIVEN** an unsupported token key
- **WHEN** sanitizeBranding scans the input
- **THEN** the key is rejected and absent from tokens.

#### Scenario: REQ-WIRE-001 — Prepare device-bound requests

- **GIVEN** a valid device key and bodyless HTTPS session request
- **WHEN** the middleware prepares the request
- **THEN** a DPoP header is added and no gateway encryption key is fetched.

#### Scenario: REQ-WIRE-004 — Interpret GraphQL partial responses

- **GIVEN** a successful response containing object data and a valid nonempty errors list
- **WHEN** partial mode is disabled
- **THEN** the engine raises a graphql request error.

#### Scenario: AC-WIRE-PARTIAL — Partial mode requires data

- **GIVEN** partial GraphQL results are enabled
- **WHEN** a response contains only errors without data
- **THEN** the request still fails with kind `graphql`. With valid data and errors it returns both and applies any decoder to the data.

#### Scenario: AC-WIRE-CONFIG — Missing request engine

- **WHEN** no registered engine accepts the request target
- **THEN** the client returns a `config` failure without sending a network request.
