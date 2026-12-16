# Contract: presentation gate in the tenant store and App

**Files**: `apps/admin-portal/src/stores/tenant.ts`, `apps/admin-portal/src/App.vue`
**Consumers**: `App.vue`, `useTenantFormat`, tests

## `useTenantStore()` (Pinia id `"tenant"`), presentation surface

```ts
interface TenantPresentationState {
  readonly committedConfig?: TenantConfig; // set only by the switch commit
  readonly presentation: ReturnType<typeof tenantPresentation>; // gated, neutral on doubt
  setTenant(id: string, navigate?: boolean): Promise<void>; // also reads config when enabled
}
```

Guarantees:

1. When `enabled` is false (`DEV` false, or `VITE_TENANT_CONFIG` not exactly `"true"`), `setTenant` makes no config request and `presentation` is neutral (R-162-1).
2. When enabled, `setTenant` reads config for the target before the route commit and commits it with the tenant; a superseded, session-changed or revoked switch commits nothing.
3. `presentation` shows the committed config only under the conditions of `data-model.md` Presentation gate.presentation; otherwise neutral (R-162-2).
4. Config is cleared on session version change, sign-out or lost membership (sync watch).
5. A failure of the current read (`allowed()` true): 401 → `session.clear(true)`; 403 for `currentTenantId` → epoch advance, `verified` cleared, `accessError = "forbidden"`, descriptor and committed config cleared; any other failure → `error`/`failedTenantId`, source untouched. A stale failure changes nothing (R-162-4).

## `App.vue`

1. Before applying tokens, removes every `brandingTokens` key from the root element style, then sets `presentation.tokens`.
2. Sets `document.documentElement.lang`/`dir` from `presentation`; resets to `en`/`ltr` on cleanup.
3. Renders the logo `<img>` only when `presentation.logo` is set, with its `alt`.
4. Renders the `Account` link and `Sign out` button whenever the session is authenticated, regardless of config state (R-162-7).
