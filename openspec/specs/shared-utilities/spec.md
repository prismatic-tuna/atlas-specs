# Shared Utilities Specification

## Purpose

Provide portable request and branding utilities without framework dependencies.

## Normative rules

### Portable utilities in `@atlas/pure-utils`

**Scope** — `apps/atlas-monorepo/packages/utils/pure-utils/`

**Prerequisites** — The npm + Nx workspace at `apps/atlas-monorepo/`

- **R-120-1** The package MUST be ESM-only, `sideEffects: false`, with exports `.`, `./branding`, `./request`, `./request/rest`, `./request/graphql`, `./request/secure`, `./request/testing`.
- **R-120-2** No entry point MAY import Vue, Node built-ins, or anything that is not available in both modern browsers and Node 24. `./request/secure` MAY require Web Crypto and IndexedDB and MUST fail with a typed error where they are missing.
- **R-120-3** Every request MUST go through the middleware chain `(ctx, next) => Promise<EngineResult>` and MUST fail only with `RequestError`, whose `kind` is one of a closed set (network, timeout, http, parse, aborted, protocol).
- **R-120-4** `./request/secure` MUST keep the device private key non-extractable in IndexedDB, sign a fresh ES256 DPoP proof per request bound to method, full URL and body hash, and encrypt bodies with a fresh AES-256-GCM key wrapped by the gateway's RSA-OAEP-256 public key.
- **R-120-5** `./branding` MUST be a pure function that accepts untrusted input and returns only allow-listed fields and values; the same function is used by the api-gateway.
- **R-120-6** `./request/testing` MUST provide an in-memory engine so consumers can test without a network.
- **R-120-7** Each entry point MUST have a size budget enforced by a test.
- **R-120-8** Public functions MUST have JSDoc; the repository lint rule `exported-jsdoc` enforces it.

## Requirements

### Requirement: Portable utilities in `@atlas/pure-utils`

Portable clients MUST preserve typed request errors and keep cryptographic state inside the secure adapter.

The local rules R-120-1 through R-120-8 apply.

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
- **THEN** Secure transport tests prove: key is non-extractable, each proof is unique and bound to method, URL and body hash, envelopes decrypt only with the matching private key.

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

#### Scenario: Repeated payload

- **WHEN** a caller sends the same protected body twice
- **THEN** each request has a distinct proof and encryption key while the device key stays non-extractable.
