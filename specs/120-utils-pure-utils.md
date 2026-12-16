# SPEC-120: utils, `@atlas/pure-utils`

| Field    | Value                                            |
| -------- | ------------------------------------------------ |
| Status   | Draft                                            |
| Phase    | Monorepo                                         |
| Assumes  | The npm + Nx workspace at `apps/atlas-monorepo/` |
| Delivers | `apps/atlas-monorepo/packages/utils/pure-utils/` |

## Context

pure-utils is the framework-free layer: date and file helpers, tenant branding
sanitisation, and the typed request client that portals use to talk to the
gateway, including the secure transport (device key, DPoP proofs, encrypted
bodies). It has no Vue dependency, so it can be used by the library, the
portals and the gateway alike. It is built before atlas-vue because the
library's request and branding integrations depend on it.

## Goals

- A tree-shakeable ESM package with one entry point per concern.
- A request client whose transports (REST, GraphQL, secure) share one
  middleware and error model.
- Branding sanitisation that the browser and the gateway apply identically.

## Out of scope

- The gateway side of secure transport.
- Any Vue code.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                            |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-120-1 | The package MUST be ESM-only, `sideEffects: false`, with exports `.`, `./branding`, `./request`, `./request/rest`, `./request/graphql`, `./request/secure`, `./request/testing`.                                                                                       |
| R-120-2 | No entry point MAY import Vue, Node built-ins, or anything that is not available in both modern browsers and Node 24. `./request/secure` MAY require Web Crypto and IndexedDB and MUST fail with a typed error where they are missing.                                 |
| R-120-3 | Every request goes through the middleware chain `(ctx, next) => Promise<EngineResult>` and fails only with `RequestError`, whose `kind` is one of a closed set (network, timeout, http, parse, aborted, protocol).                                                     |
| R-120-4 | `./request/secure` MUST keep the device private key non-extractable in IndexedDB, sign a fresh ES256 DPoP proof per request bound to method, full URL and body hash, and encrypt bodies with a fresh AES-256-GCM key wrapped by the gateway's RSA-OAEP-256 public key. |
| R-120-5 | `./branding` MUST be a pure function that accepts untrusted input and returns only allow-listed fields and values; the same function is used by the api-gateway.                                                                                                       |
| R-120-6 | `./request/testing` MUST provide an in-memory engine so consumers can test without a network.                                                                                                                                                                          |
| R-120-7 | Each entry point MUST have a size budget enforced by a test.                                                                                                                                                                                                           |
| R-120-8 | Public functions MUST have JSDoc; the repository lint rule `exported-jsdoc` enforces it.                                                                                                                                                                               |

## Design

```
packages/utils/pure-utils/
├── package.json  vite.config.ts  tsconfig.json  tsconfig.build.json
└── src/
    ├── index.ts              # date-utils, file-utils
    ├── branding.ts
    ├── date-utils/  file-utils/
    ├── request/
    │   ├── index.ts          # descriptors, middleware, RequestError
    │   ├── transport.ts
    │   ├── rest.ts  rest-wire.ts
    │   ├── graphql.ts
    │   ├── secure.ts
    │   └── testing.ts
    └── tests/
```

> **D-120-1** One package with sub-path exports instead of several packages.
> _Reason:_ the pieces version together and share the error model; sub-paths
> keep bundles small. Rejected: `@atlas/request` as its own package (extra
> release overhead for no consumer benefit yet).

> **D-120-2** The gateway consumes `./branding` from this package, not a copy.
> _Reason:_ the browser and server must sanitise identically, so
> the function has one owner and one source.

> **D-120-3** `./request/graphql` is kept. _Reason:_ it is small, tested and
> isolated in its own entry point, so apps that don't import it pay nothing.

## Acceptance criteria

| ID       | Check                                                                                                                                                                   | How it runs                                                       |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| AC-120-1 | Build emits ESM and `.d.ts` for every export; `publint` and `attw --profile esm-only` pass                                                                              | `npm run build && npm run lint:package` in `apps/atlas-monorepo/` |
| AC-120-2 | Unit tests pass, including middleware order, every `RequestError` kind, and abort handling                                                                              | `nx test pure-utils`                                              |
| AC-120-3 | Secure transport tests prove: key is non-extractable, each proof is unique and bound to method, URL and body hash, envelopes decrypt only with the matching private key | `nx test pure-utils` (browser-like environment)                   |
| AC-120-4 | Branding tests reject script URLs, unknown fields and oversized values                                                                                                  | `nx test pure-utils`                                              |
| AC-120-5 | Size budgets hold for every entry point                                                                                                                                 | `npm run test:size`                                               |
| AC-120-6 | An import check confirms no entry point pulls in `vue` or `node:` modules                                                                                               | lint rule in `apps/atlas-monorepo/`                               |

## Risks

| Risk                                              | Mitigation                                                       |
| ------------------------------------------------- | ---------------------------------------------------------------- |
| Secure transport drifts from the gateway's checks | The gateway runs this exact client in its own integration tests. |
