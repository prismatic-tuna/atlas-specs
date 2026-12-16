---
description: "Task list for admin-portal app shell and session"
---

# Tasks: admin-portal app shell and session

**Input**: Design documents from `.specify/features/160-admin-portal-session/`

**Prerequisites**: plan.md, spec.md (read-only symlink), research.md, data-model.md, contracts/api-client.md, contracts/router-session.md, contracts/session-channel.md, contracts/dev-server.md, quickstart.md

**Tests**: Included. The spec's acceptance criteria (AC-160-1 … AC-160-6) are defined as Vitest suites, a type check and a build. Write each new test first and confirm on hosted CI that it fails before you implement the change it covers.

**Organization**: The spec lists Goals but no prioritised user stories. The stories below come from the Goals and requirements and are ranked by what a signed-in user needs first. Most of the feature already exists (research.md, Finding 0), so many tasks say **verify**: read the existing code against the cited contract or field and change it only where it differs, with a failing test first.

**Execution rules (apply to every task)**:

- All paths are relative to the repository root. The app root is `apps/admin-portal/` (shortened to `portal/` below). The spec's `apps/atlas-monorepo/admin-portal/` is owner item O-1 (research.md R-1).
- Builds, tests and checks run **only** on the GitHub-hosted `quality` job (`.github/workflows/ci.yml`). Do not run them on local compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue the run or escalate (constitution G-1, root repository policy).
- Never edit `.specify/features/160-admin-portal-session/spec.md` (a read-only symlink).
- Do not change tenant switching, tenant presentation or flag-read behaviour (`portal/src/stores/tenant.ts`, `portal/src/api/tenant-*.ts`, `portal/src/api/flags.ts`, `portal/src/modules/flags/`, `portal/src/tenants/`), except the shared request-chain header in T018. Do not edit `@atlas/pure-utils` or the gateway (G-6).
- Never write credentials, passwords or `.env` files. Tests use placeholder values such as `demo@example.test` / `example`.
- Use the `@/` alias for imports. Add no dependencies.
- Merge requires explicit owner authorisation and all review gates. These tasks grant no merge authority.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: The user story the task belongs to (US1–US5)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the existing workspace and CI match the plan. No new project structure (plan.md, Structure Decision).

- [ ] T001 Verify `portal/package.json` (name `@atlas/admin-portal`; scripts `dev`, `build`, `typecheck` = `vue-tsc --noEmit`, `test` = `vitest run`; deps `vue`, `vue-router ^5`, `pinia ^3`, `atlas-vue`, `@atlas/pure-utils`; dev `vite 8.3.8`, `vitest ^5`, `jsdom ^27`, `typescript ^7`) and `portal/project.json` (Nx `admin-portal`) against plan.md Technical Context. Record any mismatch in the PR body; fix only these two files
- [ ] T002 [P] Verify that the `quality` job in `.github/workflows/ci.yml` runs on `ubuntu-latest`, is not disabled, and runs `npm run typecheck`, `npm run build` and `npm test` (research.md R-13). Read only. Escalate if it is disabled
- [ ] T003 [P] Record owner item O-1 (GAP-1) in the PR body: the spec's Delivers, Design tree and AC "How it runs" paths say `apps/atlas-monorepo/admin-portal/`, and the work is in `portal/` because only `apps/*` is a workspace (research.md R-1). Do not move the app

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The dev-server isolation and the session-state shape every story relies on

**⚠️ CRITICAL**: Finish this phase before any user story work

- [ ] T004 Create `portal/src/tests/vite-config.test.ts` (GAP-10). Import the default export of `portal/vite.config.ts` and assert the rows of `contracts/dev-server.md`: `server.proxy["/api"]` targets `http://127.0.0.1:3000` with no `rewrite` and no `changeOrigin`, and `envDir` resolves to the `portal/` directory and not to the repository root. It fails until T005
- [ ] T005 In `portal/vite.config.ts`, set `envDir: import.meta.dirname` (GAP-10, research.md R-11). Change nothing else. Makes T004 pass
- [ ] T006 Verify the `SessionState` fields in `portal/src/stores/session.ts` against `data-model.md` SessionState: `SessionState.authenticated`, `SessionState.expired`, `SessionState.expiresAt`, `SessionState.version`, `SessionState.generation`, `SessionState.verified`, `SessionState.memberships`, `SessionState.accessError` (values `forbidden` | `unavailable`), `SessionState.authPhase` (the six listed values), `SessionState.restoring` and `SessionState.restoreBlocked`. Check that `clear(expired)` advances the tenant epoch, resets the session fields, increments `generation` and sets `expired`. Record the result; fix only real deviations, with a failing test first in `portal/src/tests/stores/session.test.ts`

**Checkpoint**: Dev server and state shape match the design. Stories can start.

---

## Phase 3: User Story 1 - Sign in, restore on reload, and land on the right page (Priority: P1) 🎯 MVP

**Goal**: A reload restores the session before the first route is chosen; signed-out users go to Login with `next`, signed-in users leave Login, a session end goes to Login with `next` only on expiry, and `next` is always safe (R-160-3, R-160-4, R-160-5; GAP-4, GAP-5, GAP-6).

**Independent Test**: `src/tests/router/session.test.ts` and `src/tests/startup.test.ts` pass on the hosted `quality` job (quickstart.md scenarios 1–2, AC-160-1).

### Tests for User Story 1 ⚠️

> Write T007–T009 first and confirm on hosted CI that T007's new cases and T009 fail before T010 and T011.

- [ ] T007 [US1] Extend the `nextPath` table in `portal/src/tests/router/session.test.ts` with `"/a\u007Fb"`, `"/a\u0085b"` and `"/a\u009Fb"` (expect `/dashboard`) and a newline case, per the `nextPath` table in `contracts/router-session.md` and `data-model.md` NextTarget rule 2 (GAP-4). Keep the existing cases
- [ ] T008 [US1] In the same file, `portal/src/tests/router/session.test.ts`, add one test per guard row G1–G7 of `contracts/router-session.md` that has no test yet (GAP-5). At minimum: G1 signed-out navigation to `/account` ends at `{ name: "Login", query: { next: "/account" } }`; G2 a signed-in visit to `/login?next=/account` ends at `/account` and `/login?next=/login` ends at `/dashboard`; G5 `session.clear(true)` on `/account` replaces with Login and `next=/account` (`data-model.md` `SessionState.expired`); G6 `session.clear(false)` on `/account` replaces with Login and no `next`. Add `Dashboard` and `NotFound` routes to the test router as needed
- [ ] T009 [US1] Create `portal/src/tests/startup.test.ts` (GAP-6). With `@/api/client` mocked (pattern from `portal/src/tests/smoke.test.ts`), run the start-up sequence of `contracts/router-session.md` with the browser at `/account`: (a) `session()` resolves a confirmed `SessionSummary` (`data-model.md` `SessionSummary.authenticated`, `SessionSummary.expiresAt`, `SessionSummary.version`) and `me()` an account → the first resolved route is `/account` and `Login` is never navigated to; (b) `session()` rejects with a network error → the route is `Login` with `next=/account`; (c) `session()` returns `authenticated: false` → same as (b)

### Implementation for User Story 1

- [ ] T010 [US1] Close GAP-4 in `nextPath` in `portal/src/router/session.ts`: reject any code point in U+0000–U+001F or U+007F–U+009F (`data-model.md` NextTarget rule 2), replacing the `< 32` check. Keep every other rule. Makes T007 pass
- [ ] T011 [US1] Close GAP-6 in `portal/src/main.ts`: reorder start-up to the sequence in `contracts/router-session.md` (guard, channel watcher, `await session.restore()`, then `app.use(router)`, `await router.isReady()`, `app.mount("#app")`), as in the spec's Usage block. Keep the `router.isReady()` error fallback to Login and the post-restore `nextPath` replace only for a user who is on Login with `next`. If T009 needs it, move the sequence into an exported `start()` in `portal/src/main.ts` that the module calls once; choose the smaller change. Optionally add a static "Loading…" text inside `#app` in `portal/index.html` (research.md R-6). Makes T009 pass
- [ ] T012 [US1] Verify `installSessionGuard` in `portal/src/router/session.ts` against rows G1–G7 of `contracts/router-session.md` and the transitions table in `data-model.md` (`SessionState.expired` decides `next`). Fix only deviations found by T008
- [ ] T013 [P] [US1] Verify `portal/src/router/index.ts` routes against the Routes table in `contracts/router-session.md` (`/` → `/dashboard`, `Dashboard`, `Login`, `Account`, `NotFound`). Read only unless a route is missing
- [ ] T014 [P] [US1] Verify `portal/src/modules/account/LoginView.vue`: it uses `nextPath` for the destination, clears the password field on submit, shows "Email or password is incorrect." only for a 401, and does nothing while `data-model.md` `SessionState.authPhase` blocks sign-in. Read only unless a deviation is found

**Checkpoint**: AC-160-1 and R-160-3 pass on hosted CI. This is the MVP.

---

## Phase 4: User Story 2 - Every call is protected, and errors end the right sessions (Priority: P2)

**Goal**: Every portal call goes to same-origin `/api` with a 10 s timeout, `X-Atlas-Request: 1`, a device proof and `X-Tenant-ID` on tenant calls; login is always encrypted; a 401 ends only the current session; a 403 does not sign out (R-160-1, R-160-2, R-160-7; GAP-2, GAP-3, GAP-7).

**Independent Test**: `src/tests/api/client.test.ts` and `src/tests/stores/session.test.ts` pass on hosted CI (quickstart.md scenarios 4 and 6; AC-160-3, AC-160-5).

### Tests for User Story 2 ⚠️

- [ ] T015 [US2] Add a table-driven test to `portal/src/tests/api/client.test.ts` covering each row of the Calls table in `contracts/api-client.md` (`login`, `session`, `logout`, `me`, `tenantConfig`, `flags`) through the real `createPortalRequest` pipeline with a stubbed `fetch`. For each, assert: the URL is `${location.origin}/api/...`; `X-Atlas-Request` is `1`; a `DPoP` header is present and differs between calls; `X-Tenant-ID` is present only on `me`, `tenantConfig` and `flags`; no `Authorization` header (GAP-3). It fails until T018
- [ ] T016 [US2] In the same file, `portal/src/tests/api/client.test.ts`, add: (a) when `GET /api/crypto/keys` fails, `login` rejects and no request to `/api/auth/login` is sent; (b) the sent login body never contains the email or password text (AC-160-5). Extend the existing "sends credentials only in an encrypted, CSRF-protected login" test rather than duplicating it
- [ ] T017 [US2] In `portal/src/tests/stores/session.test.ts`, add (GAP-7): (a) a `me()` request started at `data-model.md` `SessionState.generation` N that rejects with 401 after `logout()` and a new `login()` leaves `authenticated` true and the new account intact; (b) the same for a stale `session()` poll 401; (c) a `me()` 403 on the current generation keeps `authenticated` true and sets `data-model.md` `SessionState.accessError` to `"forbidden"`; (d) a current 401 sets `SessionState.expired` (reuse "clears verified account data when the gateway returns 401" if it already proves this). Add a login-preparation timeout case if none exists: a stalled `getAccountApi()` rejects login after 10 s with fake timers (`contracts/api-client.md` Auth-write deadline)

### Implementation for User Story 2

- [ ] T018 [US2] Close GAP-2 in `portal/src/api/client.ts`: add `headers({ "X-Atlas-Request": "1" })` (from `@atlas/pure-utils/request`) to the `base` chain, the `write()` chain and the `flagsRequest` chain, so every row of `contracts/api-client.md` sends it. The explicit `headers: csrf` on login and logout may stay or go. Do not change timeouts, `cache`, `redirect`, abort or parsing behaviour. Makes T015 pass
- [ ] T019 [US2] Verify the error mapping in `portal/src/stores/session.ts` against the Error mapping table in `contracts/api-client.md` and the transitions in `data-model.md`: every 401 path (`readAccount`, `probeSession`, poll and account-phase paths) checks ownership of the current `SessionState.generation` before `clear(true)`, and 403 sets `SessionState.accessError` without clearing. Fix only deviations found by T017
- [ ] T020 [P] [US2] Verify that `portal/src/api/auth-deadline.ts` and `login`/`logout` in `portal/src/api/client.ts` match the Auth-write deadline table in `contracts/api-client.md`, and that a dispatched write with no answer leaves `data-model.md` `AuthWriteAttempt.responseStatus` unset so the store enters `uncertain-login` / `uncertain-logout`. Make no change; the header-wait exception is owner item O-2 (research.md R-4)
- [ ] T021 [P] [US2] Verify that `getAccountApi()` in `portal/src/api/client.ts` uses `deviceKey()` only, never exports or logs the key, and retries after a failed load (`data-model.md` `DeviceKey.privateKey`, `DeviceKey.publicJwk`; research.md R-5). Read only

**Checkpoint**: AC-160-3 and AC-160-5 pass on hosted CI.

---

## Phase 5: User Story 3 - Warned before expiry, signed out at expiry (Priority: P3)

**Goal**: The session is checked on focus and every minute, a warning shows two minutes before expiry, and expiry signs out (R-160-6).

**Independent Test**: `src/tests/modules/account/useSessionExpiry.test.ts` passes on hosted CI (quickstart.md scenario 3, AC-160-2).

- [ ] T022 [US3] In `portal/src/tests/modules/account/useSessionExpiry.test.ts`, add a case where `expiresAt` is already less than 120 s away when mounted: the warning shows at once, and expiry still calls `clear(true)` (`data-model.md` ExpirySchedule `warning`, `expiry`). Keep the existing test
- [ ] T023 [US3] Verify `portal/src/modules/account/useSessionExpiry.ts` and `poll()`/`expire()` in `portal/src/stores/session.ts` against `data-model.md` ExpirySchedule (`poll`, `warning`, `expiry`) and the `SessionSummary.expiresAt` / `SessionSummary.version` clear rules. Fix only deviations found by T022
- [ ] T024 [P] [US3] Verify that `portal/src/App.vue` mounts `useSessionExpiry()` only in the shell and shows "Your session expires soon." with `role="status"` while signed in. Read only

**Checkpoint**: AC-160-2 passes on hosted CI.

---

## Phase 6: User Story 4 - Tabs agree (Priority: P4)

**Goal**: Sign-in and sign-out are announced on `atlas-portal-session`, and other tabs clear their account display (R-160-8; GAP-8).

**Independent Test**: `src/tests/modules/account/sessionChannel.test.ts` passes on hosted CI (quickstart.md scenario 5, AC-160-4).

- [ ] T025 [US4] Add a test to `portal/src/tests/modules/account/sessionChannel.test.ts` (GAP-8): with a stubbed `BroadcastChannel`, a signed-in store and `installSessionGuard` on a memory router at `/account`, wire `watchSessionChanges(() => session.clear(false))` as `portal/src/main.ts` does, deliver a message, and assert `session.account` is undefined, `authenticated` is false and the route is `Login` with no `next` (`contracts/session-channel.md`; `data-model.md` `SessionChannelMessage.payload`, `SessionChannelMessage.channel`)
- [ ] T026 [US4] Verify `portal/src/modules/account/sessionChannel.ts` and the `announceSessionChange()` call sites in `portal/src/stores/session.ts` (after the login write returns; after a successful logout write) against `contracts/session-channel.md`. Fix only deviations

**Checkpoint**: AC-160-4 passes on hosted CI.

---

## Phase 7: User Story 5 - See who I am and what I may do (Priority: P5)

**Goal**: The account view shows verified identity, roles and permissions from `GET /api/me`, and says the server enforces access (R-160-9; GAP-9).

**Independent Test**: `src/tests/modules/account/AccountView.test.ts` passes on hosted CI (quickstart.md scenario 7).

- [ ] T027 [US5] Create `portal/src/tests/modules/account/AccountView.test.ts`. Mount `AccountView` with a Pinia store holding a verified account for the current tenant and assert it shows `data-model.md` `Account.user.displayName`, `Account.user.email`, `Account.roles`, `Account.permissions` (sorted; "None" when empty) and the sentence that the list is informational and the server checks every request. Assert nothing renders from an unverified account
- [ ] T028 [US5] In `portal/src/modules/account/AccountView.vue`, add a "Permissions" `dt`/`dd` pair after "Roles" and the informational sentence (research.md R-12). Show memberships using `data-model.md` `Membership.label` with `Membership.tenantId` as the fallback (already so; keep it). Do not gate any UI on permissions. Makes T027 pass

**Checkpoint**: R-160-9 has a passing test.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: The no-cache rule, docs, full hosted validation and owner items

- [ ] T029 Add a storage test to `portal/src/tests/stores/session.test.ts` (R-160-11, quickstart.md scenario 9): after a mocked sign-in and account read, `localStorage` and `sessionStorage` contain only the `active-tenant` key, and `caches` (if defined) is never opened. Do not change `portal/src/api/tenant-config.ts`; its in-memory config cache is owner item O-3 (research.md R-10)
- [ ] T030 [P] Update `portal/README.md`: `X-Atlas-Request` is sent on every call; the account view lists permissions and is not enforcement; start-up waits for the session before the first route; the portal reads no root `.env` (`envDir`). Keep the existing local-stack instructions, and never add a password value
- [ ] T031 [P] Check `docs/account-auth.md` for statements that contradict `contracts/api-client.md` or `contracts/router-session.md` after T011 and T018 (for example which calls carry `X-Atlas-Request`). Update only the contradicting sentences
- [ ] T032 Run quickstart.md scenarios 1–11 on the GitHub-hosted `quality` job for the PR head (AC-160-6: `admin-portal:typecheck`, `admin-portal:build`, `admin-portal:test`). Record each result and the tested head SHA in the PR body. If hosted Actions is unavailable, queue or escalate; do not run elsewhere
- [ ] T033 Record owner items O-1 … O-5 from plan.md in the PR body (path, auth-write header-wait timeout, config cache vs R-160-11, key discovery, Draft status). Wait for the automatic review of the current head and answer every finding. Do not merge without explicit owner authorisation

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies
- **Foundational (Phase 2)**: After Setup; blocks all stories
- **US1 (Phase 3)**: After Foundational. MVP
- **US2 (Phase 4)**: After Foundational. T017 needs the store only; T015 needs nothing from US1
- **US3 (Phase 5)**, **US4 (Phase 6)**, **US5 (Phase 7)**: After Foundational. Independent of each other. T025 uses `installSessionGuard`, so run it after T012
- **Polish (Phase 8)**: T030/T031 after T011, T018 and T028. T032 needs every earlier task. T033 last

### Same-file conflicts (not parallel)

- `portal/src/tests/router/session.test.ts`: T007, T008
- `portal/src/router/session.ts`: T010, T012
- `portal/src/tests/api/client.test.ts`: T015, T016
- `portal/src/api/client.ts`: T018, T020, T021 (T020/T021 are read-only)
- `portal/src/tests/stores/session.test.ts`: T006, T017, T029
- `portal/src/stores/session.ts`: T006, T019, T023, T026

### Within Each User Story

- Write the test and see it fail on hosted CI before the change it covers
- Leave each checkpoint green before the next priority

---

## Parallel Examples

### Setup

```text
Task: "T002 Verify the quality job in .github/workflows/ci.yml"
Task: "T003 Record owner item O-1 in the PR body"
```

### User Story 1

```text
# After T007–T009:
Task: "T013 Verify routes in portal/src/router/index.ts"
Task: "T014 Verify LoginView.vue"
```

### User Story 2

```text
Task: "T020 Verify the auth-write deadline"
Task: "T021 Verify getAccountApi device-key handling"
```

### Across stories (after Foundational)

```text
Task: "T022 useSessionExpiry early-warning test"
Task: "T027 AccountView test"
Task: "T015 per-call protection table test"
```

---

## Implementation Strategy

### MVP First (User Story 1 only)

1. Phase 1 Setup → Phase 2 Foundational (GAP-10)
2. Phase 3 US1: tests T007–T009, then T010 and T011
3. **Stop and validate**: router and start-up tests pass on the hosted `quality` job (AC-160-1, R-160-3)

### Incremental Delivery

1. US1: restore and guarded routes (MVP)
2. US2: protected calls and error handling (AC-160-3, AC-160-5)
3. US3: expiry (AC-160-2)
4. US4: tabs agree (AC-160-4)
5. US5: account view (R-160-9)
6. Polish: no-cache test, docs, hosted validation (AC-160-6), owner items

All stories can ship in one PR. Merge stays blocked on explicit owner authorisation.

---

## Notes

- A "Verify" task makes no change when the code already matches; record the result in the PR body
- Never edit `spec.md`; report spec problems to the owner (T003, T033)
- Never add a password, key or `.env` file to the repository or the PR
