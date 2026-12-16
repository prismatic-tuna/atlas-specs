---
description: "Task list for SPEC-120 conformance of @atlas/pure-utils"
---

# Tasks: utils, `@atlas/pure-utils`

**Input**: Design documents from `.specify/features/120-utils-pure-utils/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md) (read-only symlink), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/](./contracts/), [quickstart.md](./quickstart.md)

**Tests**: Included. The spec's acceptance criteria (AC-120-2 to AC-120-6) require specific tests, and [contracts/](./contracts/) lists them.

**Organization**: This is a conformance plan (research R0). The package already exists at `packages/utils/pure-utils/`, and only the gaps are tasked. The spec has no user-story section, so the stories below are derived from its requirements and acceptance criteria and are prioritised by how much depends on them.

**Execution rules (apply to every task)**:

- Builds, tests, lint, typecheck, size checks and `npm install`/`npm ci` run **only on GitHub-hosted Actions**, in the `quality` job of `.github/workflows/ci.yml` (G-1, root `AGENTS.md`). Do not run them on agent compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue the run or escalate.
- Where a task says "confirm it fails first", that means a hosted CI run on the task branch. It does not mean a local run.
- Never edit `spec.md`. Approved size caps are never raised. Provisional caps need the package owner's approval before merge. Nothing in this file grants merge authority.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: The user story the task belongs to (US1–US6)
- Paths are relative to the repository root. The spec's `apps/atlas-monorepo/` is the repository root (plan, "Path mapping"). `PU` below means `packages/utils/pure-utils`.

## User stories (derived from spec requirements)

| Story | Priority  | Title                                                                                   | Requirements / ACs                   |
| ----- | --------- | --------------------------------------------------------------------------------------- | ------------------------------------ |
| US1   | P1 🎯 MVP | Request client fails only with the closed `RequestError` set                            | R-120-3, R-120-6, AC-120-2           |
| US2   | P2        | Secure transport fails closed with a typed error and its security properties are proven | R-120-2 (secure), R-120-4, AC-120-3  |
| US3   | P3        | Branding sanitiser is proven to reject script URLs and oversized values                 | R-120-5, AC-120-4, D-120-2           |
| US4   | P4        | Root entry offers `formatDate`, and every public export has JSDoc                       | Spec usage, R-120-8                  |
| US5   | P5        | Lint enforces the import boundary (no Vue, no Node built-ins)                           | R-120-2, AC-120-6                    |
| US6   | P6        | Package shape is linted and every entry has a size budget                               | R-120-1, R-120-7, AC-120-1, AC-120-5 |

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Make the spec's commands (`nx test pure-utils`) resolve and record a baseline.

- [ ] T001 Add `"nx": { "name": "pure-utils" }` to `packages/utils/pure-utils/package.json`. Leave `"name": "@atlas/pure-utils"` and every `npm -w @atlas/pure-utils` call unchanged (research R11).
- [ ] T002 Push the task branch and, on the first hosted `quality` run, record the current `<entry>: <raw> raw / <gzip> gzip-9` lines printed by `packages/utils/pure-utils/src/tests/request/size.test.ts` in the PR description as the size baseline (research R8). Do not change any code in this task.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: None beyond Setup. The package, its build and its test harness already exist (research R0). Each story starts after Phase 1.

**Checkpoint**: Once T001 is done, user story work can begin. See "Dependencies" for the ordering between stories.

---

## Phase 3: User Story 1 - Closed `RequestError` set (Priority: P1) 🎯 MVP

**Goal**: Every rejection of `send()`, whatever the engine (REST, GraphQL, secure, mock), is a `RequestError` whose `kind` is one of `network | timeout | http | parse | aborted | protocol`. The middleware chain is unchanged. This is a breaking public-type change, so the package moves to `2.0.0` (research R1, R2; [contracts/request-api.md](./contracts/request-api.md)).

**Independent Test**: A hosted run of `nx test pure-utils` passes `src/tests/request/index.test.ts`, `index.test-d.ts` and `graphql.test.ts`. Each of the six kinds is produced and narrowed by `isRequestError`, and the type test proves the union is exactly six literals (quickstart scenarios 2–6).

### Tests for User Story 1 ⚠️ (write first; confirm they fail in hosted CI)

- [ ] T003 [P] [US1] In `packages/utils/pure-utils/src/tests/request/index.test-d.ts`, add a type test that `RequestErrorKind` equals exactly `"network" | "timeout" | "http" | "parse" | "aborted" | "protocol"`, and that `"config"`, `"decode"` and `"graphql"` are not assignable to it (`data-model.md` `RequestError.kind`).
- [ ] T004 [P] [US1] In `packages/utils/pure-utils/src/tests/request/index.test.ts`, change existing `config`/`decode` expectations to `protocol`/`parse`, then add the coverage required by [contracts/request-api.md](./contracts/request-api.md):
  - at least one test per kind, asserting `kind` and `isRequestError(e, kind)`, using the producers in `data-model.md` §1 "Kind semantics";
  - middleware order, including `{ for }` filtering and `default: true` engine placement (`data-model.md` `Middleware`, `Engine`);
  - abort before send, during middleware, during engine send, during the retry wait and through `abortOn` (all `aborted`);
  - caller abort compared with `timeout()` (caller abort wins → `aborted`);
  - `next(ctx)` reused → `protocol`;
  - an unknown non-`RequestError` thrown in a middleware → `network`;
  - `mockEngine` table and handler modes resolve, an unknown target → `protocol` with `engine: "mock"` (R-120-6).
- [ ] T005 [P] [US1] In `packages/utils/pure-utils/src/tests/request/graphql.test.ts`, change `graphql`/`decode` expectations: a 2xx response carrying `errors` → `protocol` with `errors` set (`data-model.md` `RequestError.errors`), and an unparseable body or throwing decoder → `parse`. If `src/tests/request/graphql.test-d.ts` names a removed kind, update it too.
- [ ] T006 [P] [US1] In `packages/utils/pure-utils/src/tests/request/secure.test.ts`, change only the existing kind assertions (`config` → `protocol`, `decode` → `parse`). New secure cases belong to US2.

### Implementation for User Story 1

- [ ] T007 [US1] In `packages/utils/pure-utils/src/request/index.ts`:
  - set `RequestErrorKind` to the six literals and keep the `RequestError` shape (`data-model.md` `RequestError.name`, `RequestError.kind`, `RequestError.engine`, `RequestError.status`, `RequestError.headers`, `RequestError.data`, `RequestError.errors`, `RequestError.cause`);
  - change every `config` producer to `protocol`: no engine accepts the target, a request-setup throw, `next()` reused (`data-model.md` `Middleware`), and retry exhausted without a result;
  - keep the catch-all invariant: non-`RequestError` values become `aborted` if the signal aborted, otherwise `network`;
  - keep `isRetryable` behaviour: never `protocol` or `parse`, and `http` only for 429/502/503/504;
  - leave the pipeline rules unchanged (`data-model.md` §2 `Engine`, `EngineResult`, `RequestContext`, `RequestClient`);
  - update the JSDoc on `RequestErrorKind`, `RequestError` and `isRequestError` to describe the new kinds.
- [ ] T008 [P] [US1] In `packages/utils/pure-utils/src/request/transport.ts`, change every `"config"` kind to `"protocol"` (depends on T007).
- [ ] T009 [P] [US1] In `packages/utils/pure-utils/src/request/rest.ts` and `packages/utils/pure-utils/src/request/rest-wire.ts`, change `"config"` → `"protocol"` (missing or invalid param, unserialisable body, bearer token over non-HTTPS) and `"decode"` → `"parse"` (depends on T007).
- [ ] T010 [P] [US1] In `packages/utils/pure-utils/src/request/graphql.ts`, change `"graphql"` → `"protocol"`, keeping `errors` populated (`data-model.md` `RequestError.errors`), and change `"decode"` → `"parse"` (depends on T007).
- [ ] T011 [P] [US1] In `packages/utils/pure-utils/src/request/testing.ts`, make an unknown table target reject with `RequestError("protocol", { engine: "mock" })` (`data-model.md` `RequestError.engine`; depends on T007).
- [ ] T012 [P] [US1] In `packages/utils/pure-utils/src/request/secure.ts` (depends on T007):
  - change `"config"` → `"protocol"` for an invalid gateway JWK or modulus (`data-model.md` `GatewayKey cache.kid`, `GatewayKey cache.key`), a non-object body, a non-HTTPS or credentialed URL, and a method that cannot be encrypted (`data-model.md` §6 `Encrypted body envelope`);
  - change `"decode"` → `"parse"` for key-discovery bodies;
  - catch `importKey`/`wrapKey`/`sign` rejections and rethrow them as `protocol`, with the original as `cause` (research R1).
- [ ] T013 [US1] Search `apps/admin-portal/`, `apps/api-gateway/` and `scripts/smoke-account.mjs` for `"config"`, `"decode"` or `"graphql"` used as a `RequestError` kind or `isRequestError` argument. Research R1 expects none. If any are found, map them as in T007–T012 in the same change.
- [ ] T014 [US1] Bump the version to `2.0.0` (research R2):
  - set `"version": "2.0.0"` in `packages/utils/pure-utils/package.json`;
  - set the `@atlas/pure-utils` range to `^2.0.0` in `apps/admin-portal/package.json` and to `2.0.0` in `apps/api-gateway/package.json`;
  - update the matching workspace entries in `package-lock.json`;
  - `npm ci` in the hosted `quality` job proves that the lockfile is consistent (G-7).
- [ ] T015 [US1] In `packages/utils/pure-utils/docs/request.md`, update the error-kind table (around line 62) and the engine example (around line 122) to the six kinds, and add a "v2 migration" note: `decode`→`parse`, `graphql`/`config`→`protocol`.

**Checkpoint**: US1 is shippable alone. The error model matches R-120-3, and dependents build against 2.0.0.

---

## Phase 4: User Story 2 - Secure transport: typed environment errors and proven properties (Priority: P2)

**Goal**: `./request/secure` throws a typed `SecureTransportUnsupportedError` when Web Crypto or IndexedDB is missing, and reports `protocol` inside a request. It never falls back to plaintext. Its key, proof and envelope properties are proven in jsdom with fake-indexeddb (research R3, R4, R12; [contracts/secure-wire.md](./contracts/secure-wire.md)).

**Independent Test**: A hosted run passes `src/tests/request/deviceKey.test.ts` and `src/tests/request/secure.test.ts`, the latter under `// @vitest-environment jsdom`, covering every row of "Required proofs" in [contracts/secure-wire.md](./contracts/secure-wire.md) (quickstart scenarios 7–10).

### Tests for User Story 2 ⚠️ (write first; confirm they fail in hosted CI)

- [ ] T016 [P] [US2] In `packages/utils/pure-utils/src/tests/request/deviceKey.test.ts`, add tests for:
  - with `globalThis.crypto.subtle` removed, `deviceKey()` rejects with `SecureTransportUnsupportedError` and `missing === "webcrypto"`;
  - with `globalThis.indexedDB` removed, it rejects with `missing === "indexeddb"`;
  - both the fresh and the reloaded key have `privateKey.extractable === false`, and `crypto.subtle.exportKey` rejects (`data-model.md` `DeviceKey.privateKey`);
  - concurrent first calls end with one stored record in `atlas-device-key`/`keys`/`"device"` (`data-model.md` `DeviceKey.publicJwk`).

  Restore the globals after each test.

- [ ] T017 [P] [US2] In `packages/utils/pure-utils/src/tests/request/secure.test.ts` (depends on T006, same file):
  - add `// @vitest-environment jsdom` at the top;
  - stub Node's `webcrypto` only where jsdom lacks `crypto.subtle`, and import `fake-indexeddb/auto`;
  - two identical sends give different `jti` and different signatures;
  - the signature verifies with `publicJwk`, and `htm`, `htu` (origin + pathname, no query or fragment) and `bh` (SHA-256 of the exact sent envelope) match; changing the method, the path or the body changes the matching claim (`data-model.md` §5 `DPoP proof.htm`, `DPoP proof.htu`, `DPoP proof.iat`, `DPoP proof.jti`, `DPoP proof.bh`);
  - the envelope unwraps and decrypts with the gateway test key but fails with a second RSA key and with the wrong AAD (`data-model.md` §6 `Encrypted body envelope.v`, `.kid`, `.B`, `.iv`, `.A`);
  - a request with `crypto.subtle` removed rejects as `protocol`, with `cause` an instance of `SecureTransportUnsupportedError`, and `fetch` is never called.

  Existing cases (query stripping, 409 rotation, no plaintext on failure) must keep passing under jsdom.

- [ ] T018 [P] [US2] In `packages/utils/pure-utils/src/tests/request/secure.test-d.ts`, add a type test that `SecureTransportUnsupportedError` is exported and that `missing` is exactly `"webcrypto" | "indexeddb"` (`data-model.md` `SecureTransportUnsupportedError.missing`).

### Implementation for User Story 2

- [ ] T019 [US2] In `packages/utils/pure-utils/src/request/secure.ts`, add and export `class SecureTransportUnsupportedError extends Error` with JSDoc, `name = "SecureTransportUnsupportedError"` and `readonly missing` (`data-model.md` `SecureTransportUnsupportedError.name`, `SecureTransportUnsupportedError.missing`). The class must touch no globals when the module loads (depends on T012).
- [ ] T020 [US2] In `packages/utils/pure-utils/src/request/secure.ts`, make `deviceKey()` check `globalThis.crypto?.subtle` and then `globalThis.indexedDB` before doing anything else, and reject with `SecureTransportUnsupportedError` for whichever is missing. Keep generation, the `add()` race handling and storage unchanged (`data-model.md` `DeviceKey.publicJwk`, `DeviceKey.privateKey`; depends on T019).
- [ ] T021 [US2] In `packages/utils/pure-utils/src/request/secure.ts`, make `dpop` and `encryptBody` check `globalThis.crypto?.subtle` before any work in a request. If it is missing, throw `RequestError("protocol", { cause: new SecureTransportUnsupportedError("webcrypto") })` before anything is sent (G-3; depends on T020).
- [ ] T022 [US2] Review `packages/utils/pure-utils/src/request/secure.ts` against [contracts/secure-wire.md](./contracts/secure-wire.md) without changing behaviour. Confirm that it emits:
  - the proof header with the device public key only, `htu` as origin + pathname (research R12), a fresh `jti` per attempt and `bh` over the exact sent bytes (`data-model.md` §5 `DPoP proof.Header`, `DPoP proof.htu`, `DPoP proof.jti`, `DPoP proof.bh`);
  - a fresh AES key and IV per attempt (`data-model.md` §6 `Encrypted body envelope.B`, `Encrypted body envelope.iv`);
  - the gateway-key cache rule (`data-model.md` §7 `GatewayKey cache.expires`).

  Fix only deviations, and record them in the PR. Do **not** add the query to `htu`.

- [ ] T023 [US2] In the secure section of `packages/utils/pure-utils/docs/request.md`, document `SecureTransportUnsupportedError` and the environment table from [contracts/secure-wire.md](./contracts/secure-wire.md), and add a note that `htu` excludes the query (research R12). Same file as T015; do T015 first.

**Checkpoint**: US1 and US2 both pass. The secure transport meets R-120-2 and R-120-4 and stays compatible with `apps/api-gateway/docs/secure-transport.md`.

---

## Phase 5: User Story 3 - Branding rejections proven (Priority: P3)

**Goal**: Tests prove that `sanitizeBranding` rejects script URLs, CSS functions, unknown or prototype keys and oversized values. The logic does not change (research R10; [contracts/branding.md](./contracts/branding.md)).

**Independent Test**: A hosted run passes `src/tests/branding.test.ts` with every value from "Required tests" in [contracts/branding.md](./contracts/branding.md) (quickstart scenario 11).

### Tests for User Story 3 ⚠️

- [ ] T024 [P] [US3] In `packages/utils/pure-utils/src/tests/branding.test.ts`, add table-driven cases:
  - **Rejected**: `url(javascript:alert(1))`, `javascript:alert(1)`, `expression(alert(1))`, `var(--x)`, `url(evil)`, `" ".repeat(65)`, a 65-character colour-like string, an unknown key and an own `__proto__` key (build it with `JSON.parse`). Each lands in `rejected` and not in `tokens` (`data-model.md` §8 `Branding.Input`, `Branding.Output`).
  - **Accepted**: one valid colour per token group at the contrast threshold (`data-model.md` §8 `Branding.brandingTokens`).
  - **Contract checks**: a non-object input (`null`, an array, a primitive) gives `{ tokens: {}, rejected: [] }`, and `input` is not mutated.

### Implementation for User Story 3

- [ ] T025 [US3] Change `packages/utils/pure-utils/src/branding.ts` only if T024 exposes a deviation from [contracts/branding.md](./contracts/branding.md). Keep it pure and deterministic, and keep the 7-token allow-list (`data-model.md` §8 `Branding.brandingTokens`). Any change must keep `apps/api-gateway/src/tenant-config/appearance.ts` working unchanged (D-120-2).

**Checkpoint**: Branding conforms to R-120-5. The gateway consumes the same function.

---

## Phase 6: User Story 4 - Root entry `formatDate` and JSDoc on every export (Priority: P4)

**Goal**: The spec's usage `import { formatDate } from "@atlas/pure-utils"` works, and `atlas/exported-jsdoc` passes for all seven entry files (research R6, R7; [contracts/package-exports.md](./contracts/package-exports.md)).

**Independent Test**: A hosted run passes `src/tests/date-utils.test.ts` (quickstart scenario 12), and `npm run lint` reports no `atlas/exported-jsdoc` errors for the seven entry files (scenario 15).

### Tests for User Story 4 ⚠️ (write first; confirm they fail in hosted CI)

- [ ] T026 [P] [US4] Create `packages/utils/pure-utils/src/tests/date-utils.test.ts`, importing from the root barrel `../index.js`:
  - `formatDate` formats a fixed `Date`, epoch number and ISO string the same way with `{ locale: "en-US", timeZone: "UTC" }`;
  - other options pass through to `Intl.DateTimeFormat`;
  - an invalid value (`"not a date"`, `NaN`) throws `RangeError`;
  - with no `locale`, the result equals `new Intl.DateTimeFormat(undefined, opts).format(...)`.

### Implementation for User Story 4

- [ ] T027 [P] [US4] In `packages/utils/pure-utils/src/date-utils/index.ts`, add `formatDate(value: Date | number | string, options?: Intl.DateTimeFormatOptions & { locale?: string }): string` with JSDoc, and add JSDoc to `now` and `utcNow`. The root barrel `src/index.ts` already uses `export *`, so it needs no change.
- [ ] T028 [P] [US4] In `packages/utils/pure-utils/src/file-utils/index.ts`, replace `export { saveAs } from "file-saver"` with `import { saveAs as fileSaverSaveAs } from "file-saver";` and a documented `export const saveAs: typeof fileSaverSaveAs = fileSaverSaveAs;`. The JSDoc must say `saveAs` is browser-only. Add JSDoc to `MIME_TYPE`.
- [ ] T029 [US4] In `eslint.config.js`, add a config block after the atlas-vue `exported-jsdoc` block (around line 748) whose `files` are the seven pure-utils entry files: `src/index.ts`, `src/branding.ts` and `src/request/{index,rest,graphql,secure,testing}.ts`. Use the same `plugins: { atlas: { rules: { "exported-jsdoc": exportedJsdoc } } }` and `"atlas/exported-jsdoc": "error"` (depends on T027, T028; same file as T032, so do this first).
- [ ] T030 [US4] If the hosted `npm run lint` from T029 reports missing JSDoc on any request, branding or testing export, add it in that source file under `packages/utils/pure-utils/src/`. Research R6 expects none.
- [ ] T031 [US4] Inspect the hosted build's `packages/utils/pure-utils/dist/index.js`. If `file-saver` is inlined, add `build.rollupOptions.external: ["file-saver"]` to `packages/utils/pure-utils/vite.config.ts`. Otherwise leave the file unchanged, and record which outcome applied in the PR (research R7).

**Checkpoint**: The root entry matches the export map in [contracts/package-exports.md](./contracts/package-exports.md), and R-120-8 is enforced by lint.

---

## Phase 7: User Story 5 - Import boundary enforced by lint (Priority: P5)

**Goal**: No shipped source under `packages/utils/pure-utils/src/` may import `vue`, `@vue/*` or any Node built-in, bare or `node:`. A test proves the rule fires, so it cannot silently disappear (research R5).

**Independent Test**: A hosted run passes `src/tests/import-boundary.test.ts`, and `npm run lint` is clean (quickstart scenario 14).

### Tests for User Story 5 ⚠️ (write first; confirm they fail in hosted CI)

- [ ] T032 [P] [US5] Create `packages/utils/pure-utils/src/tests/import-boundary.test.ts`:
  - use `new ESLint({ cwd: <repo root resolved from import.meta.url> })` and `lintText`;
  - lint `import "vue";`, `import "node:fs";` and `import "fs";` with `filePath` set to `packages/utils/pure-utils/src/sample.ts` and to `packages/utils/pure-utils/src/request/sample.ts`, and expect a `no-restricted-imports` error for each;
  - expect no `no-restricted-imports` error for the same text at `packages/utils/pure-utils/src/tests/sample.test.ts`;
  - expect `../x` and `file-saver` in `src/request/` to stay rejected, which proves the existing request bans survived.

### Implementation for User Story 5

- [ ] T033 [US5] In `eslint.config.js` (depends on T029, same file):
  - import `builtinModules` from `node:module`;
  - define a shared `pureUtilsBoundary` with `paths` = `vue` plus every `builtinModules` name, and `patterns` = `^vue/`, `^node:`, `^@vue/`;
  - apply it in the `packages/utils/pure-utils/src/**` block (around line 157) with `ignores: ["packages/utils/pure-utils/src/tests/**"]`, keeping the `(^|/)\.\./` pattern;
  - spread the same paths and patterns into the `src/request/**` block's `no-restricted-imports` options (around line 174), keeping its existing `file-saver`/`@atlas/pure-utils`/`@pure-utils/` pattern. Flat config replaces rule options rather than merging them.

**Checkpoint**: AC-120-6 is enforced in the workspace lint and protected by a negative test.

---

## Phase 8: User Story 6 - Package lint and size budgets for every entry (Priority: P6)

**Goal**: `publint` and `attw --profile esm-only` pass in hosted CI. All seven entry points have raw and gzip-9 byte caps. The root's SHA-256 pin is replaced by a cap, and no entry's graph contains `vue` or `node:` (research R8, R9; [contracts/package-exports.md](./contracts/package-exports.md)).

**Independent Test**: In a hosted `quality` run, `npm run lint:package -w @atlas/pure-utils` passes and `size.test.ts` (`npm run test:size`) passes for all seven entries (quickstart scenarios 1 and 13).

### Tests for User Story 6 ⚠️

- [ ] T034 [P] [US6] In `packages/utils/pure-utils/src/tests/request/size.test.ts`:
  - loop over all seven entries from index 0;
  - replace the root SHA-256 pin with a raw/gzip-9 cap, keeping the "no request or branding code in root" assertions;
  - add an assertion that no entry's import graph contains a `vue` or `node:` specifier;
  - keep the file path, because `test:size` points to it;
  - set caps per `data-model.md` §9 `Size budget entry.entry`, `Size budget entry.raw`, `Size budget entry.gzip` and `Size budget entry.status`, using the table in [contracts/package-exports.md](./contracts/package-exports.md);
  - leave the approved caps for request, rest, graphql and testing unchanged;
  - start root, secure and branding as provisional, each with a comment naming the pending owner approval.

### Implementation for User Story 6

- [ ] T035 [P] [US6] In `packages/utils/pure-utils/package.json`, add the script `"lint:package": "publint && attw --pack . --profile esm-only"`. Add `publint` and `@arethetypeswrong/cli` to `devDependencies` as exact versions: those that `package-lock.json` resolves for `packages/libs/atlas-vue` (`^0.3.25` and `^0.18.5` there). Update `package-lock.json` to match, so that no new resolution is introduced (G-7, research R9). Same file as T001 and T014; do those first.
- [ ] T036 [P] [US6] In `.github/workflows/ci.yml`, in the `quality` job, add a step `npm run lint:package -w @atlas/pure-utils` directly after `npm run build` and next to the existing atlas-vue `lint:package` step.
- [ ] T037 [US6] From a hosted `quality` run, after US1, US2 and US4 have landed on the branch, copy the size lines for all seven entries:
  - set the root cap to measured + about 5% in `packages/utils/pure-utils/src/tests/request/size.test.ts`, marked provisional;
  - if request, rest, graphql or testing breach an approved cap, do not raise it: report the exact bytes to the package owner and stop;
  - if `secure` or `branding` exceed their provisional or proposed caps, report the measured values for owner approval.
- [ ] T038 [US6] If `publint` or `attw` report problems in the T036 run, fix them in the `exports`/`files` fields of `packages/utils/pure-utils/package.json` or in `packages/utils/pure-utils/tsconfig.build.json`. Keep the seven subpaths and the ESM-only shape (R-120-1).

**Checkpoint**: AC-120-1 and AC-120-5 are green in hosted CI. Caps for root, secure and branding are awaiting owner approval.

---

## Phase 9: Polish & Cross-Cutting Concerns

**Purpose**: Documentation, full hosted validation, and open items for owners.

- [ ] T039 [P] In `packages/utils/pure-utils/README.md`, add `formatDate` to the root-entry export list (if the README lists exports) and note the 2.0.0 breaking kind change, linking to `docs/request.md`.
- [ ] T040 Run every scenario in [quickstart.md](./quickstart.md) (1–16) in one hosted `quality` run on the PR head, and link that run in the PR. Scenario 16 is `npm test -w @atlas/api-gateway` against 2.0.0. Report the paused `data-contracts` job status as it is.
- [ ] T041 In the PR description:
  - list the provisional size caps (root, secure, branding) with measured bytes, and request the package owner's approval;
  - flag the R-120-4 "full URL" reading (research R12) for the spec owner;
  - flag the stale "CI is currently disabled" line in `packages/utils/pure-utils/AGENTS.md` for its owner (research R13). Do not edit that file in this feature.
- [ ] T042 Confirm the merge gates before requesting merge:
  - the hosted run is green;
  - required reviews are present;
  - the owner has approved the caps.

  Do not merge without explicit user authorisation (root `AGENTS.md`, constitution "Atlas Execution and Merge Requirements").

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Empty. The existing package is the foundation.
- **User stories (Phases 3–8)**: Start after T001, subject to the story dependencies below.
- **Polish (Phase 9)**: After all stories.

### User Story Dependencies

```text
T001 ─┬─▶ US1 (P1) ──▶ US2 (P2) ──┐
      ├─▶ US3 (P3) ───────────────┤
      ├─▶ US4 (P4) ──▶ US5 (P5) ──┤   (US5 shares eslint.config.js with US4; T029 before T033)
      └─▶ US6 structure (T034–T036, T038)
                                   └─▶ T037 budgets (needs US1, US2, US4 code final) ──▶ Polish
```

- **US1**: Independent. It changes the public type that every request file uses.
- **US2**: Depends on US1. T012 already renames the kinds in `secure.ts`, and US2 relies on the `protocol` kind and the updated `secure.test.ts`.
- **US3**: Independent (tests only).
- **US4**: Independent. Its eslint block (T029) must land before US5's edit to the same file (T033).
- **US5**: Code-independent, but must be applied to `eslint.config.js` after T029.
- **US6**: T034–T036 and T038 are independent. The T037 cap values depend on the final code from US1, US2 and US4.

### Same-file ordering (not parallel)

| File                                                         | Order                            |
| ------------------------------------------------------------ | -------------------------------- |
| `packages/utils/pure-utils/package.json`                     | T001 → T014 → T035 → T038        |
| `packages/utils/pure-utils/src/request/secure.ts`            | T012 → T019 → T020 → T021 → T022 |
| `packages/utils/pure-utils/src/tests/request/secure.test.ts` | T006 → T017                      |
| `packages/utils/pure-utils/docs/request.md`                  | T015 → T023                      |
| `eslint.config.js`                                           | T029 → T033                      |
| `packages/utils/pure-utils/src/tests/request/size.test.ts`   | T034 → T037                      |
| `package-lock.json`                                          | T014 → T035                      |

### Within Each User Story

- Write the tests first and confirm in a hosted run that they fail. Then implement.
- In US1, `request/index.ts` (T007) comes before the per-engine renames (T008–T012).

---

## Parallel Examples

### User Story 1

```text
Task: "T003 Type test for the six-literal RequestErrorKind in src/tests/request/index.test-d.ts"
Task: "T004 Kind, order, abort and mock tests in src/tests/request/index.test.ts"
Task: "T005 GraphQL protocol/parse tests in src/tests/request/graphql.test.ts"
Task: "T006 Rename kind assertions in src/tests/request/secure.test.ts"
# after T007:
Task: "T008 transport.ts"  Task: "T009 rest.ts + rest-wire.ts"  Task: "T010 graphql.ts"
Task: "T011 testing.ts"    Task: "T012 secure.ts"
```

### User Story 2

```text
Task: "T016 Unsupported-env and non-extractable tests in deviceKey.test.ts"
Task: "T017 jsdom proofs in secure.test.ts"
Task: "T018 Type test in secure.test-d.ts"
```

### User Stories 3, 4 and 6 (independent of each other)

```text
Task: "T024 Branding rejection table in src/tests/branding.test.ts"
Task: "T026 formatDate tests in src/tests/date-utils.test.ts"
Task: "T027 formatDate + JSDoc in src/date-utils/index.ts"
Task: "T028 saveAs binding + JSDoc in src/file-utils/index.ts"
Task: "T034 Seven-entry budgets in src/tests/request/size.test.ts"
Task: "T036 lint:package step in .github/workflows/ci.yml"
```

---

## Implementation Strategy

### MVP first (User Story 1 only)

1. T001 (Nx name).
2. US1: T003–T015.
3. **Stop and validate** in a hosted run: the error model is closed, dependents are on 2.0.0, and `docs/request.md` is updated. This alone resolves the biggest conformance gap (R-120-3).

### Incremental delivery

1. US1 → US2. Secure transport is then typed and proven (R-120-2, R-120-4).
2. US3 and US4 in either order. Branding proof, `formatDate` and JSDoc.
3. US5, after T029. Import boundary.
4. US6. Package lint and budgets, with final measurement after US1, US2 and US4.
5. Polish. Full quickstart run and owner approvals.

Each increment is validated by a hosted `quality` run and must not break earlier stories.

---

## Notes

- `[P]` means different files and no dependency on an incomplete task. The same-file table above overrides `[P]`.
- Every constrained field in [data-model.md](./data-model.md) is cited by name in at least one implementing or test task above. The tasks do not restate those constraints; data-model.md is the source of truth.
- Do not edit `spec.md` (a read-only symlink to `specs/120-utils-pure-utils.md`) or `packages/utils/pure-utils/AGENTS.md`.
