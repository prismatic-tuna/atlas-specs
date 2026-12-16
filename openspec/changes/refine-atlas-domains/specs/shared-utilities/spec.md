# Spec Delta

## MODIFIED Requirements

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
