# Contract: `portalFlags`, `portalFlagsDegraded` and enabling

**Files**: `apps/admin-portal/src/modules/flags/portal.ts`, `apps/admin-portal/src/main.ts`
**Consumers**: `main.ts` → `createAtlas({ flags })`; pages through `useFlags()` and flag route rules; UI showing the degraded state

## Enabling (R-163-1)

```ts
const flags =
  import.meta.env.DEV && import.meta.env.VITE_PORTAL_FLAGS === "true"
    ? portalFlags({ session, tenant })
    : undefined;
app.use(createAtlas(flags ? { flags } : undefined));
```

- Off unless both conditions hold. Any other value of `VITE_PORTAL_FLAGS` is off.
- A production build MUST NOT contain the reader: `portalFlags` is declared `/* @__PURE__ */` so the unused module is dropped, and the build test (AC-163-5) checks that the marker `portal-bff` is absent from production output and present in a development-mode build with the flag on.

## `portalFlags({ session, tenant }): FlagsPlugin`

Built with `defineFlagAdapter`. The adapter:

| Member         | Behaviour                                                                                                                                                                                                                                               |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`         | `"portal-bff"`                                                                                                                                                                                                                                          |
| `start()`      | Takes over from any earlier reader on the same session, resets degraded to false, subscribes to owner, account, session and expiry changes, listens to `visibilitychange` and `focus`, then reads if visible. Resolves without waiting for values (O-4) |
| `read(key)`    | The reader's `read` (unknown → `undefined`, flag off)                                                                                                                                                                                                   |
| `subscribe`    | The reader's `subscribe`                                                                                                                                                                                                                                |
| `setContext()` | No-op; the owner comes from the session and tenant stores                                                                                                                                                                                               |
| `stop()`       | Aborts rechecks, stops timers and listeners, retires values, releases the session lease; degraded false if no reader remains                                                                                                                            |

Scheduling: a read only when `document.visibilityState === "visible"` and an
owner exists; next read after `pollDelay()` (20 s healthy); `focus` and becoming
visible read at once unless back-off forbids it (R-163-4, R-163-7).

Recheck: on denial, `session.revalidateFlagAccount(tenantId, sessionConfirmed, fence)`
performs at most one session probe and one account recheck for the owner;
the fence aborts it when the owner's account or session key changes, the
session expires or the reader stops (R-163-8).

Remount (R-163-10): a new reader for the same owner starts with no values,
degraded false, no pending read, probe or queued recovery from the old
reader. An unresolved denial latch for the same owner key persists (O-2).

## `portalFlagsDegraded(session): Readonly<Ref<boolean>>`

Read-only (`readonly(shallowRef)`), one per session object, available before
any mount. True while the current reader's last result was a degraded 200 or an
availability failure; false otherwise (R-163-9).

Flags grant nothing. Access is enforced by the server.
