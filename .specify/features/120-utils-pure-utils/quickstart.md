# Quickstart: validating `@atlas/pure-utils`

All runs happen on **GitHub-hosted Actions** (G-1), in the `quality` job of
`.github/workflows/ci.yml`. Do not run these checks on agent compute, the retired
`atlas-sandbox` VM, or the shared GKE cluster. If hosted Actions is unavailable, queue
the run or escalate. The package guide's local-run instruction is stale (research
R13).

## Prerequisites

- `packages/utils/pure-utils/package.json` has version `2.0.0`,
  `"nx": { "name": "pure-utils" }`, a `lint:package` script, and pinned `publint` and
  `@arethetypeswrong/cli`. The lockfile is committed (G-7).
- `apps/admin-portal` and `apps/api-gateway` depend on `@atlas/pure-utils` 2.0.0.
- `eslint.config.js` contains the pure-utils import boundary and `exported-jsdoc`
  blocks ([contracts/package-exports.md](./contracts/package-exports.md)).
- The `quality` job has the step `npm run lint:package -w @atlas/pure-utils` after
  `npm run build`.

## How to run

Push the task branch and open or update the PR. The hosted `quality` job runs, in
order:

1. `npm ci`, `npm run lint`, `npm run test:lint-rules`, `npm run format:check`,
   `npm run typecheck`
2. `npm run build` (includes `@atlas/pure-utils`)
3. `npm run lint:package -w @atlas/pure-utils` (and the existing atlas-vue step)
4. `npm test`, which runs `nx run-many -t test`, including `pure-utils`. Its `test`
   script builds the package, then runs Vitest, including `size.test.ts`.

Read results from the run summary and logs. For the size budgets, copy the
`<entry>: <raw> raw / <gzip> gzip-9` lines from the log. The package owner needs
these to approve the provisional caps.

## Validation scenarios

| #   | Scenario                                                                                                  | Where                                                                   | Expected outcome                                                                                                             | Proves             |
| --- | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| 1   | Build and package lint                                                                                    | CI steps 2–3                                                            | `dist/` has `.js` + `.d.ts` for all 7 exports; `publint` and `attw --profile esm-only` report no problems                    | AC-120-1, R-120-1  |
| 2   | Middleware order, `{ for }` filter, default engine placement                                              | `src/tests/request/index.test.ts`                                       | Handlers run in registration order; engine is last                                                                           | AC-120-2           |
| 3   | One failure per error kind                                                                                | `index.test.ts`, `graphql.test.ts`, `secure.test.ts`                    | Each of `network`, `timeout`, `http`, `parse`, `aborted`, `protocol` is produced and narrowed by `isRequestError`            | AC-120-2, R-120-3  |
| 4   | Closed set at type level                                                                                  | `src/tests/request/index.test-d.ts`                                     | `RequestErrorKind` equals exactly the six literals                                                                           | R-120-3            |
| 5   | Abort handling (before send, mid-chain, during retry wait, `abortOn`, caller abort compared with timeout) | `index.test.ts`                                                         | Always `aborted`; caller abort beats timeout                                                                                 | AC-120-2           |
| 6   | Mock engine without network                                                                               | `index.test.ts`                                                         | Table and handler modes resolve; unknown target → `protocol`                                                                 | R-120-6            |
| 7   | Device key (jsdom + fake-indexeddb)                                                                       | `src/tests/request/deviceKey.test.ts`                                   | One key across concurrent callers and reloads; `extractable === false`                                                       | AC-120-3           |
| 8   | Unsupported environment                                                                                   | `deviceKey.test.ts`, `secure.test.ts`                                   | Missing crypto/IDB → `SecureTransportUnsupportedError` with the right `missing`; mid-request → `protocol`                    | R-120-2            |
| 9   | Proof uniqueness and binding                                                                              | `src/tests/request/secure.test.ts` (jsdom)                              | Distinct `jti`/signature per send; `htm`/`htu`/`bh` match the sent method, origin+path and body hash                         | AC-120-3, R-120-4  |
| 10  | Envelope confidentiality                                                                                  | `secure.test.ts`                                                        | Decrypts with the matching key and AAD; fails with another RSA key or AAD                                                    | AC-120-3           |
| 11  | Branding rejections                                                                                       | `src/tests/branding.test.ts`                                            | Script URLs, `expression()`, `var()`, unknown/`__proto__` keys and values over 64 characters land in `rejected`              | AC-120-4, R-120-5  |
| 12  | `formatDate`                                                                                              | `src/tests/date-utils.test.ts`                                          | Formats a fixed date for a fixed locale and time zone; an invalid date throws `RangeError`                                   | Spec usage         |
| 13  | Size budgets                                                                                              | `src/tests/request/size.test.ts` (`npm run test:size` is the same test) | All 7 entries are within their caps; root has no request or branding code; no `vue`/`node:` in any entry graph               | AC-120-5, R-120-7  |
| 14  | Import boundary                                                                                           | `npm run lint`, plus `src/tests/import-boundary.test.ts`                | Repo lint is clean; `vue`, `node:fs` and `fs` imports are rejected in `src/` and `src/request/`, and allowed in `src/tests/` | AC-120-6, R-120-2  |
| 15  | JSDoc                                                                                                     | `npm run lint`                                                          | `atlas/exported-jsdoc` reports nothing for the 7 entry files                                                                 | R-120-8            |
| 16  | Gateway compatibility                                                                                     | `npm test -w @atlas/api-gateway` (branding and secure-wire tests)       | Passes against 2.0.0                                                                                                         | D-120-2, spec Risk |

Scenario 16 runs in the `quality` job's `npm test`. The gateway's Redis/Mongo-backed
suites live in the paused `data-contracts` job. That job's status is outside this
feature; report it as-is.

## Done when

Every scenario above is green in one hosted run on the PR head. The package owner has
approved the provisional size caps (root, secure, branding). Existing review and merge
gates apply unchanged; this guide grants no merge authority.
