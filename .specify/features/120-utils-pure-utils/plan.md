# Implementation Plan: utils, `@atlas/pure-utils`

**Branch**: `120-utils-pure-utils` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/120-utils-pure-utils/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

`@atlas/pure-utils` already exists at `packages/utils/pure-utils/`. It has all seven
sub-path exports, the middleware-based request client, REST, GraphQL and secure
transports, the in-memory test engine, branding sanitisation (already used by
`apps/api-gateway`), and a size test. This is a **conformance plan**: it measures the
package against R-120-1 to R-120-8 and AC-120-1 to AC-120-6, fixes only the gaps,
and leaves working behaviour alone (research R0).

The gaps are:

1. **Error model (R-120-3).** `RequestErrorKind` is
   `network | timeout | aborted | http | graphql | decode | config`. The spec's
   closed set is `network | timeout | http | parse | aborted | protocol`. Rename
   `decode` to `parse`, and fold `graphql` and `config` into `protocol`. This is a
   breaking public-type change, so the package version goes to `2.0.0` (R1, R2).
2. **Secure environment errors (R-120-2).** `deviceKey()` throws a raw
   `ReferenceError` when IndexedDB or Web Crypto is missing. Add the typed
   `SecureTransportUnsupportedError` (R3).
3. **Import boundary (R-120-2, AC-120-6).** Nothing stops `src/**` outside
   `request/` from importing `vue`, and nothing anywhere bans `node:*` or Node
   built-ins. Add a lint rule plus a negative test (R5).
4. **JSDoc (R-120-8).** `exported-jsdoc` runs only on atlas-vue barrels, and the
   root entry's `now`, `utcNow`, `MIME_TYPE` and `saveAs` have no JSDoc (R6).
5. **Root entry.** The spec's usage example imports `formatDate`, which does not
   exist yet (R7).
6. **Size budgets (R-120-7).** The root entry is hash-pinned rather than budgeted.
   The `secure` cap is provisional and the `branding` cap is only proposed (R8).
7. **Package lint (AC-120-1).** The package has no `lint:package` script
   (`publint` + `attw --profile esm-only`), and CI doesn't run one for it (R9).
8. **Test environment and coverage (AC-120-3, AC-120-4).** Secure transport tests
   run in the default Node environment rather than jsdom. A few required cases are
   missing: a wrong-key decrypt, proof uniqueness and explicit `javascript:` URLs
   (R4, R10).
9. **Nx project name (AC-120-2).** `nx test pure-utils` needs the Nx project to be
   called `pure-utils`. Today Nx infers `@atlas/pure-utils` (R11).

DPoP `htu` keeps its current form, origin plus pathname. Read literally, the spec's
"full URL" would conflict with the gateway's verifier and with RFC 9449 (R12).

## Technical Context

**Language/Version**: TypeScript 7 (`typescript ^7.0.2`, pinned in the package), ESM only, Node 24 (CI `setup-node` 24). Target lib is `ES2024` + `DOM`.

**Primary Dependencies**: Runtime: `file-saver` 2 (root entry only). Request code has no runtime dependencies. Build: Vite 8.3.8 library mode, plus `tsc -p tsconfig.build.json` for `.d.ts`. New dev dependencies (pinned, lockfile committed): `publint` 0.3 and `@arethetypeswrong/cli`, matching the versions atlas-vue already uses (R9).

**Storage**: IndexedDB database `atlas-device-key`, store `keys`, key `device`, holding the non-extractable P-256 device key (secure entry only). The gateway key cache is in memory, one per `encryptBody` instance. See [data-model.md](./data-model.md).

**Testing**: Vitest 5. Node environment for the core, REST, GraphQL, branding and size tests. jsdom 27 plus fake-indexeddb 6 for the secure transport (`// @vitest-environment jsdom`). Type tests are `*.test-d.ts`. The import-boundary negative test uses the ESLint Node API. Everything runs on GitHub-hosted Actions only (G-1).

**Target Platform**: Modern browsers (portals, through atlas-vue) and Node 24 (`apps/api-gateway`, scripts). `./request/secure` also needs Web Crypto and IndexedDB.

**Project Type**: Library (npm workspace package in the Nx monorepo).

**Performance Goals**: Per-entry byte budgets (raw and gzip-9, unminified). Approved caps: request 5,560 / 2,030, REST 3,290 / 1,445, GraphQL 3,110 / 1,255, testing 659 / 414. Root, secure and branding caps go to the package owner for approval (R8).

**Constraints**: `sideEffects: false`. No `vue`, no `node:*` or Node built-ins in any shipped entry. Request code must not import other pure-utils folders. The root entry must not pull in request or branding code. A fresh DPoP proof per request. A fresh AES-256-GCM key per body. Fail closed (G-3).

**Scale/Scope**: 7 entry points, about 1.8k source lines, about 1.8k test lines. Consumers: `apps/admin-portal`, `apps/api-gateway` (branding, plus secure-wire integration tests) and `scripts/smoke-account.mjs`.

**Path mapping**: the spec says the workspace is `apps/atlas-monorepo/`. In this repository the npm + Nx workspace root is the repository root, so `apps/atlas-monorepo/packages/utils/pure-utils/` maps to `packages/utils/pure-utils/`.

No item is left as NEEDS CLARIFICATION. Every unknown is resolved in [research.md](./research.md).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Applies?    | Assessment                                                                                                                                                                                                                                                                                                                                    | Status                 |
| -------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| G-1 Hosted CI only         | Yes         | Build, `lint:package`, unit, type, size and lint tests run in the `quality` job of `.github/workflows/ci.yml` on `ubuntu-latest`. The package guide's line "CI is currently disabled; these local checks are the gate" is stale and conflicts with G-1. This plan follows G-1 (R13).                                                          | PASS                   |
| G-2 No secrets in Git      | Yes, weakly | Test keys are generated at runtime. No fixtures hold private keys. Nothing secret is added.                                                                                                                                                                                                                                                   | PASS                   |
| G-3 Fail closed            | Yes         | Missing Web Crypto or IndexedDB → typed error, never a plaintext fallback. A bad gateway key, a non-HTTPS URL or an unsealable body → `protocol` error before anything is sent. Invalid branding input → dropped, never passed through.                                                                                                       | PASS                   |
| G-4 Additive cloud IAM     | No          | No infrastructure.                                                                                                                                                                                                                                                                                                                            | N/A                    |
| G-5 Approval gates         | Yes, weakly | Library change only, no deploy. The breaking version bump and new size caps go through normal review, and caps also need the package owner's approval (R8).                                                                                                                                                                                   | PASS                   |
| G-6 One owner per contract | Yes         | This package owns the request client API, the error model, the client side of the secure wire format and the branding sanitiser. The gateway imports `./branding` (D-120-2) and verifies proofs against its own published contract (`apps/api-gateway/docs/secure-transport.md`). This plan matches that contract and does not fork it (R12). | PASS                   |
| G-7 Reproducible builds    | Yes         | New dev tools are pinned and the lockfile change is committed. The `vite` pin (8.3.8) is unchanged.                                                                                                                                                                                                                                           | PASS (verify in tasks) |
| G-8 One spec, one concern  | Yes         | Scope is this package. Edits outside it are limited to wiring: the ESLint config, the CI step, and dependents' version ranges.                                                                                                                                                                                                                | PASS                   |
| Execution & merge          | Yes         | No agent-compute, `atlas-sandbox` or GKE checks. No merge authority is implied.                                                                                                                                                                                                                                                               | PASS                   |

**Post-design re-check (after Phase 1)**: PASS. The design adds one exported error
class, one exported function (`formatDate`), two pinned dev tools, a lint block and a
CI step. It adds no runtime dependency, service or infrastructure. The breaking kind
rename is handled by a major version bump and by updating dependents in the same
change (R2).

## Project Structure

### Documentation (this feature)

```text
.specify/features/120-utils-pure-utils/
├── spec.md              # Symlink to the approved spec (read-only)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   ├── package-exports.md   # Entry map, import boundary, size budgets, package lint
│   ├── request-api.md       # Middleware chain, engines, RequestError closed set
│   ├── secure-wire.md       # Device key, DPoP proof, body envelope, typed env errors
│   └── branding.md          # sanitizeBranding input/output contract
└── tasks.md             # Phase 2 output (/speckit-tasks; NOT created here)
```

### Source Code (repository root)

```text
packages/utils/pure-utils/
├── package.json            # version 2.0.0; nx.name "pure-utils"; lint:package; publint + attw devDeps
├── vite.config.ts          # unchanged entries (externals checked, R7)
├── tsconfig.json  tsconfig.build.json
├── docs/request.md         # error-kind table updated (protocol / parse)
└── src/
    ├── index.ts            # root: date-utils + file-utils (JSDoc via sources)
    ├── branding.ts         # unchanged logic
    ├── date-utils/index.ts # + formatDate; JSDoc on now/utcNow
    ├── file-utils/index.ts # JSDoc on saveAs re-export and MIME_TYPE
    ├── request/
    │   ├── index.ts        # RequestErrorKind closed set; config→protocol
    │   ├── transport.ts    # config→protocol
    │   ├── rest.ts  rest-wire.ts
    │   ├── graphql.ts      # graphql→protocol, decode→parse
    │   ├── secure.ts       # SecureTransportUnsupportedError; config→protocol, decode→parse
    │   └── testing.ts      # config→protocol
    └── tests/
        ├── branding.test.ts            # + javascript:/expression()/oversized cases
        ├── date-utils.test.ts          # new: formatDate
        ├── import-boundary.test.ts     # new: AC-120-6 negative lint test
        └── request/
            ├── index.test.ts           # every kind in the closed set, middleware order, abort
            ├── secure.test.ts          # jsdom; + wrong-key decrypt, proof uniqueness
            ├── deviceKey.test.ts       # + unsupported-environment cases
            └── size.test.ts            # budgets for all 7 entries (root hash pin → cap)

eslint.config.js            # pure-utils import boundary + exported-jsdoc on 7 entry files
.github/workflows/ci.yml    # quality: + npm run lint:package -w @atlas/pure-utils
apps/admin-portal/package.json, apps/api-gateway/package.json  # @atlas/pure-utils range → 2.0.0
```

**Structure Decision**: Keep the existing single-package layout. It already matches
the spec's Design section file for file. New tests go in `src/tests/`. Repository-level
changes are limited to lint and CI wiring and to dependents' version ranges.

## Complexity Tracking

No constitution violations. Section intentionally empty.
