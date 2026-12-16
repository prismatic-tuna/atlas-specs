# Quickstart: validating the admin-portal shell and session

**Where checks run**: acceptance runs only on GitHub-hosted Actions (G-1), in the
`quality` job of `.github/workflows/ci.yml` on each pull request. Do not run these
checks on agent compute, the retired `atlas-sandbox` VM or the shared GKE cluster.
If hosted Actions is unavailable, queue the run or escalate.

## Prerequisites

- A PR branch with the changes under `apps/admin-portal/` (the spec's
  `apps/atlas-monorepo/admin-portal/` path is owner item O-1 in [plan.md](plan.md)).
- No new dependencies, so `package-lock.json` does not change (G-7).
- The `quality` job runs `npm ci`, then `npm run typecheck`, `npm run build` and
  `npm test` at the root. Nx includes the `admin-portal` project through
  `apps/admin-portal/project.json`. No workflow change is needed.

## Scenarios

| #   | Scenario                   | Command (as run by CI)                                                | Expected outcome                                                                                                                                                                                                                                              | Maps to                    |
| --- | -------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| 1   | Guard and `next`           | `npm test` → `admin-portal:test` (`src/tests/router/session.test.ts`) | Rows G1–G7 and the `nextPath` table in [router-session](contracts/router-session.md) hold, including U+007F/U+0085 rejection                                                                                                                                  | AC-160-1, R-160-4, R-160-5 |
| 2   | Restore before first route | `src/tests/startup.test.ts`                                           | A confirmed session opens the requested route without visiting Login; a rejected or unreachable restore lands on Login with `next`                                                                                                                            | R-160-3                    |
| 3   | Expiry                     | `src/tests/modules/account/useSessionExpiry.test.ts`                  | Poll on focus and each 60 s; warning at `expiresAt − 120 s` (at once if already inside); `clear(true)` at expiry                                                                                                                                              | AC-160-2, R-160-6          |
| 4   | 401 / stale 401 / 403      | `src/tests/stores/session.test.ts`                                    | Current 401 signs out with `expired`; a 401 from an older generation leaves the newer session; 403 keeps `authenticated` and sets `accessError = "forbidden"`                                                                                                 | AC-160-3, R-160-7          |
| 5   | Cross-tab                  | `src/tests/modules/account/sessionChannel.test.ts`                    | A `null` message on `atlas-portal-session` clears the other tab's account and routes it to Login without `next`                                                                                                                                               | AC-160-4, R-160-8          |
| 6   | Protected calls            | `src/tests/api/client.test.ts`                                        | Every call row in [api-client](contracts/api-client.md) carries `DPoP`, `X-Atlas-Request: 1` and a same-origin `/api` URL; `X-Tenant-ID` only on tenant calls; login body is an envelope and never contains the password; key-discovery failure sends nothing | AC-160-5, R-160-1          |
| 7   | Account view               | `src/tests/modules/account/AccountView.test.ts`                       | Name, email, roles and permissions from `/api/me` are shown with the "server checks every request" note                                                                                                                                                       | R-160-9                    |
| 8   | Dev server                 | `src/tests/vite-config.test.ts`                                       | Proxy `/api` → `http://127.0.0.1:3000`, no `rewrite`; `envDir` is the app directory                                                                                                                                                                           | R-160-10                   |
| 9   | No tenant data cache       | `src/tests/stores/session.test.ts` (storage case)                     | After sign-in and an account read, Web Storage holds only `active-tenant`; Cache Storage is unused                                                                                                                                                            | R-160-11                   |
| 10  | Type check                 | `npm run typecheck` → `admin-portal:typecheck`                        | Exit 0                                                                                                                                                                                                                                                        | AC-160-6                   |
| 11  | Build                      | `npm run build` → `admin-portal:build`                                | Exit 0; `apps/admin-portal/dist/` holds `index.html` and assets                                                                                                                                                                                               | AC-160-6                   |

In the CI log, look for the Nx task lines `admin-portal:test`,
`admin-portal:typecheck` and `admin-portal:build`.

## Manual check (supports review, not an acceptance criterion)

With the local stack from `apps/admin-portal/README.md` (gateway on port 3000,
AuthService with a local-only `DevSeed__Password`), a reviewer may confirm in a
browser: sign in, reload (no Login flash), open a second tab, sign out in one, and
see the other clear. This is optional and never a gate (G-1).

## Notes

- Passing these scenarios does not authorise a merge or a deploy (G-5). Merging needs
  explicit owner authorisation and all review gates.
- Owner items O-1 … O-5 in [plan.md](plan.md) are recorded in the PR body.
