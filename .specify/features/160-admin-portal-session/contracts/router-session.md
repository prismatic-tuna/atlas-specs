# Contract: router guard, `next` and start-up (R-160-3, R-160-4, R-160-5)

Owner: `@atlas/admin-portal` (`src/router/session.ts`, `src/router/index.ts`, `src/main.ts`).

## Exports (`src/router/session.ts`)

```ts
export function nextPath(router: Router, next: unknown): string;
export function installSessionGuard(
  router: Router,
  session: ReturnType<typeof useSessionStore>,
): () => void; // removes hooks and the watcher
```

## Routes (`src/router/index.ts`, shell part)

| Path          | Name        | Access                  |
| ------------- | ----------- | ----------------------- |
| `/`           | (redirect)  | → `/dashboard`          |
| `/dashboard`  | `Dashboard` | signed in (placeholder) |
| `/login`      | `Login`     | signed out only         |
| `/account`    | `Account`   | signed in               |
| anything else | `NotFound`  | signed in               |

## Guard rules

| #   | State                                                                   | Navigation                  | Result                                                                                                                     |
| --- | ----------------------------------------------------------------------- | --------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| G1  | signed out                                                              | to any route except `Login` | `{ name: "Login", query: { next: to.fullPath } }`, before any lazy chunk loads (`beforeEach`) and again in `beforeResolve` |
| G2  | signed in                                                               | to `Login`                  | `nextPath(router, to.query.next)`                                                                                          |
| G3  | signed out                                                              | to `Login`                  | allowed                                                                                                                    |
| G4  | signed in                                                               | to other routes             | allowed                                                                                                                    |
| G5  | becomes signed out, `expired = true`                                    | current route ≠ `Login`     | `replace({ name: "Login", query: { next: current.fullPath } })`                                                            |
| G6  | becomes signed out, `expired = false` (logout, other tab, failed login) | current route ≠ `Login`     | `replace({ name: "Login" })`, no `next`                                                                                    |
| G7  | signed out                                                              | lazy route load error       | `replace` to Login with `next`                                                                                             |

## `nextPath`

Returns the resolved `pathname + search + hash` if the value meets the
`NextTarget` rules in [data-model.md](../data-model.md); otherwise `/dashboard`.

| Input                                                             | Output                                   |
| ----------------------------------------------------------------- | ---------------------------------------- |
| `"/account?tab=roles#details"`                                    | same                                     |
| `"//example.test"`, `"/\\example.test"`, `"https://example.test"` | `/dashboard`                             |
| contains `\t`, `\n`, U+007F or U+0085                             | `/dashboard` (U+007F–U+009F after GAP-4) |
| `"/LoGiN"`, `"/section/../login"`                                 | `/dashboard`                             |
| non-string (array, `undefined`)                                   | `/dashboard`                             |

## Start-up order (`src/main.ts`, after GAP-6)

1. `app.use(pinia)`; `app.use(createAtlas(...))`
2. `installSessionGuard(router, session)`
3. `watchSessionChanges(() => session.clear(false))`
4. `await session.restore()`. Bounded by the 10 s session-call timeout; never throws to the caller
5. `app.use(router)`; `await router.isReady()`; on a router error while signed out, `replace({ name: "Login" })`
6. `app.mount("#app")`

The first route is therefore decided with the restored session (R-160-3). A failed
restore leaves the user signed out, so G1 lands the first route on Login.

## Verified by

`src/tests/router/session.test.ts` (G1–G7, `nextPath` table; GAP-4, GAP-5) and
`src/tests/startup.test.ts` (start-up order; GAP-6).
