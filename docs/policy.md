# Policy and route gating

atlas-vue decides what a signed-in user may see through one small engine, `atlas-vue/policy`, and one route guard, `atlas-vue/router`, with a gate for policies (`atlas-vue/policy/router`) and one for feature flags (`atlas-vue/flags/router`). Components never import any of them, and an app that doesn't use them pays nothing.

> **Read this first: client policies are not security.**
>
> - **A policy only decides what the UI shows.** Anyone can read client code, and a denied page's JavaScript still ships in your bundle. Your server must enforce the same permission on every API endpoint.
> - **Roles and permissions must come from a server-issued token or session.** Never trust roles the client computed. `jwtClaims` decodes a token, it does not verify it.
> - **Client-only in v1.** Install the policy plugin and the guard in your client entry. Nothing waits on the server: an identity that hasn't settled there denies a policy route as unauthenticated, and the client checks again after hydration. Authorisation on the server belongs to your server framework's middleware.
> - **Everything fails closed.** Without the plugin, before the identity is known, or when a rule can't be evaluated, the answer is "denied".

## 1. Quick start

```ts
import { createApp } from "vue";
import { createAtlas } from "atlas-vue";
import { fromStore, policies } from "atlas-vue/policy";
import App from "./App.vue";
import { useAuthStore } from "./auth";

const auth = useAuthStore(pinia);

createApp(App)
  .use(
    createAtlas({
      policy: policies({ identity: fromStore(() => auth.identity) }),
    }),
  )
  .mount("#app");
```

```vue
<script setup lang="ts">
import { useCan } from "atlas-vue/policy";

const canExport = useCan("Reports.Export");
</script>

<template>
  <button v-if="canExport" type="button">Export</button>
</template>
```

`useCan(rule)` returns a `ComputedRef<boolean>`. It re-evaluates when the identity changes, so logging out hides the button with no extra code.

## 2. The identity

Policies are evaluated synchronously against an identity snapshot:

```ts
interface Identity {
  authenticated: boolean;
  userId?: string;
  tenantId?: string;
  roles: readonly string[];
  permissions: readonly string[];
  claims?: Readonly<Record<string, unknown>>;
}
```

An adapter supplies it: `{ read(): Identity; ready?: Promise<void>; subscribe?(listener): () => void }`.

- **`fromStore(getter, ready?)`** wraps any reactive getter (a Pinia getter, a `ref`). Vue tracks the getter, so it needs no `subscribe`.
- **`jwtClaims(token, { roles, permissions })`** reads roles and permissions from a JWT payload (`roles` and `permissions` by default; a string claim is split on spaces). A missing, malformed or expired token (`exp` at or before now) is unauthenticated. Expiry is checked when the identity is read again, so it follows the token getter, not the clock.
- **`ready`** resolves when the first identity is known. Until it settles, every check is denied and routes wait. **Your app owns the timeout:** if `ready` never settles, the first navigation waits forever, so reject it (for example with `Promise.race` and a timer) when your session lookup can hang. A rejected `ready` keeps every check denied, and routes with a policy are denied instead of waiting.
- **`subscribe`** is for adapters that change the identity without a reactive getter. Call the listener after a change and atlas re-evaluates. It is stopped when the app unmounts.

Async data (asking an API "can I?") loads into the identity before `ready` resolves. Checks themselves are never async.

## 3. Writing rules

| Rule                               | Meaning                                                                                                  |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `"Admin"`                          | A named rule if you registered one, otherwise a match in `permissions` or `roles`                        |
| `["Admin", "Reports.Edit"]`        | **All** of them. Adding an entry can only narrow access                                                  |
| `all(a, b)`, `any(a, b)`, `not(a)` | Builders from `atlas-vue/policy`. Plain data, so they work inside `defineOptions`                        |
| `(identity, route) => boolean`     | A synchronous predicate. A throw, a promise or a non-boolean denies the whole check, even inside `not()` |

```ts
import { all, any, not, policies } from "atlas-vue/policy";

policies({
  identity,
  rules: { "Reports.Edit": (id) => id.permissions.includes("reports:write") },
});

useCan(any("Admin", "Reports.Edit"));
useCan(all("Billing.View", not("Suspended")));
```

`describePolicy(rule)` prints a rule for debugging, for example `all("Billing.View", not("Suspended"))`. A cyclic or too deep array of rules is denied.

**Typed names.** Register your names once and a typo fails typecheck:

```ts
declare module "atlas-vue/policy" {
  interface PolicyRegistry {
    names: "Admin" | "Reports.Edit" | "Reports.Export";
  }
}
```

Apps that don't augment it keep plain `string`.

## 4. Below page level: `useCan` and `usePolicy`

`usePolicy()` returns `can(rule, route?)`, `check(rule, route?)`, `identity` and `ready` for scripts. `check` returns `{ allowed: true }` or `{ allowed: false, reason, rule }`, where `reason` is `"unauthenticated"` whenever the identity isn't authenticated and `"forbidden"` otherwise, and `rule` is the first node that denied.

Use `v-if` or `:disabled` with `useCan` for anything smaller than a page. There is no mixin, render wrapper or `v-can` directive: they would run for every component or flash the element before hiding it.

## 5. Route gating

Install the guard once, with the gates you need (`vue-router` ^5 is an optional peer):

```ts
import { atlasGuard } from "atlas-vue/router";
import { policyGate } from "atlas-vue/policy/router";
import { flagGate } from "atlas-vue/flags/router";

app.use(
  atlasGuard(router, {
    gates: [policyGate(), flagGate()],
    onDenied: (to, { reason }) =>
      reason === "unauthenticated"
        ? { name: "login", query: { next: to.fullPath } }
        : reason === "forbidden"
          ? { name: "forbidden" }
          : { name: "home" }, // "flag-off"
  }),
);
```

Declare a rule on the route or on the page:

```ts
{ path: "/reports", component: () => import("./Reports.vue"), meta: { policy: "Reports.View", flag: "new-reports" } }
```

```vue
<script setup lang="ts">
defineOptions({ policy: all("Billing.View", not("Suspended")) });
</script>
```

- **`meta` is checked before navigation and before any chunk loads**, so a denied user never downloads the page. Component options are read after lazy components resolve. Prefer `meta` for protected pages: an option inside the component ships in the bundle.
- If both are set, **both must pass**. Several keys (`policy` and `flag`) also mean all of them.
- Every matched record and named view is checked, so a rule on a layout or a side view applies.
- **`onDenied`** returns where to send the user. Returning `false`, nothing, or a location that doesn't resolve cancels the navigation, and a throwing `onDenied` or gate cancels it too.
- **Reason precedence:** `unauthenticated`, then `forbidden`, then `flag-off`. A guest is sent to login before being told a page doesn't exist.
- **Loops:** a denial never redirects to the location it came from, and a redirect target that is itself denied cancels the navigation instead of redirecting again. Don't put a policy on your login or forbidden pages.
- **Re-checking:** when the identity or a flag changes (logout, a role downgrade, a tenant switch, a kill switch), the current route is checked again and `onDenied` runs if it's now denied. A navigation that loses access while its chunk is loading is denied as well.
- **Waiting:** on the client the policy gate waits for the identity to settle and the flag gate waits until the flag store stops loading. Neither waits on the server: an unsettled identity denies a policy route as `unauthenticated`, and the flag gate evaluates defaults. Without the policy plugin every route with a policy is denied.
- Rules in `defineOptions({ policy })` need the `policy` option type, which comes with `atlas-vue/policy/router` (`flag` comes with `atlas-vue/flags/router`).

Flag pages and their `bootstrap` note are in the [feature flags guide](feature-flags.md#11-page-gating).

## 6. Fail-closed behaviour

| Situation                                                       | Result                                                                                  |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| No `policy` option on `createAtlas`                             | `useCan` is false, policy routes are denied as `unauthenticated`, one dev warning       |
| Identity not ready yet                                          | Checks are denied, routes wait                                                          |
| `ready` rejects                                                 | Checks stay denied, routes with a policy are denied instead of waiting, one dev warning |
| `read()` throws                                                 | Checks are denied, one dev warning                                                      |
| A predicate throws, returns a promise, or returns a non-boolean | The whole check is denied, even under `not()`                                           |
| A rejected async predicate                                      | Denied, and the rejection is handled so it doesn't surface as an unhandled one          |

No API throws during render or setup.

## 7. Testing

```ts
import { shallowRef } from "vue";
import { createAtlas } from "atlas-vue";
import { fromStore, policies, type Identity } from "atlas-vue/policy";

const identity = shallowRef<Identity>({
  authenticated: true,
  roles: ["Admin"],
  permissions: [],
});
const plugin = createAtlas({
  policy: policies({ identity: fromStore(() => identity.value) }),
});

identity.value = { authenticated: false, roles: [], permissions: [] };
```

Changing `identity` updates every `useCan` and re-checks the current route.

## 8. Size

Each entry is separate. Measured at gzip level 9: `atlas-vue/policy` with its exclusive chunks 4,201 B raw / 1,865 B gzip, `atlas-vue/router` 1,550 / 777, `atlas-vue/policy/router` 527 / 354, `atlas-vue/flags/router` 505 / 362. The size tests in `src/tests/policy/bundleSize.test.ts` and `src/tests/router/bundleSize.test.ts` hold the caps.
