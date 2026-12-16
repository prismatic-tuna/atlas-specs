# Contract: cross-tab session channel (R-160-8)

Owner: `@atlas/admin-portal` (`src/modules/account/sessionChannel.ts`).

```ts
export function watchSessionChanges(onChange: () => void): void;
export function announceSessionChange(): void;
```

| Property     | Rule                                                                                                                                             |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Channel name | `atlas-portal-session`                                                                                                                           |
| Message      | `null`. Never user, session, tenant or device data                                                                                               |
| Sent by      | `session.login()` after the login write returns; `session.finishLogout()` after the logout write succeeds                                        |
| Received     | `main.ts` passes `() => session.clear(false)`: the receiving tab clears its account display, and the guard (G6) moves it to Login without `next` |
| Same tab     | `BroadcastChannel` does not deliver to the sender, so a tab never clears itself                                                                  |
| No support   | If `BroadcastChannel` is missing, both functions do nothing. The tab still finds out on its next focus or 60 s poll                              |
| Resync       | A tab MAY reload to pick up the current browser session (spec R-160-8, Risks). It does not reload by itself                                      |

## Verified by

`src/tests/modules/account/sessionChannel.test.ts`: module behaviour (existing) and
the cross-tab clear through the store and guard (GAP-8).
