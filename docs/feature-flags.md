# Feature flags

atlas-vue reads feature flags through one composable, `useFlags()`, from `atlas-vue/flags`. The flag engine is your choice: the Unleash and Flagsmith adapters ship in the package, `memoryFlags` covers tests and stories, and any other engine is one small adapter you write. Components never change when you switch engine.

> **Read this first: flags are not security.**
>
> - **Use client-side keys only.** In the browser use an Unleash _frontend_ token (Frontend API or Edge) or a Flagsmith _client-side_ environment key. Never ship a server or admin key. These keys are public by design.
> - **A flag only hides UI.** It is not authorisation. Your server must still enforce access, because anyone can read client code and flip a local value.
> - **Don't put secrets in flag payloads**, and keep the context you send minimal: ids and coarse attributes, no personal data such as an email address unless the engine is approved for it.

## 1. Quick start

The core needs no install. Pick the engine in `main.ts`, and use flags in any component:

```ts
import { createApp } from "vue";
import { createAtlas } from "atlas-vue";
import { memoryFlags } from "atlas-vue/flags";
import App from "./App.vue";

createApp(App)
  .use(createAtlas({ flags: memoryFlags({ "new-nav": true }) }))
  .mount("#app");
```

```vue
<script setup lang="ts">
import { useFlags } from "atlas-vue/flags";

const { flag, all, not } = useFlags();

const showBanner = all(flag("promo-banner"), not(flag("kill-switch")));
const message = flag("promo-banner").payload("Free shipping this week");
</script>

<template>
  <p v-if="showBanner" role="status">{{ message }}</p>
</template>
```

Without a `flags` option, `useFlags()` still works and every expression evaluates to its default, with no warning.

## 2. `useFlags()` and expressions

`useFlags()` returns builders that create **expressions**. An expression is a read-only ref, so it works directly in templates and inside other expressions. It also carries its tree as plain, serialisable data in `.node`. Call `useFlags()` in `setup`, as with any `inject`.

| Builder                            | Result                                               | Default when the engine has no answer |
| ---------------------------------- | ---------------------------------------------------- | ------------------------------------- |
| `flag("key")`                      | `boolean`, the flag's enabled state                  | `false`                               |
| `flag("key").payload(10)`          | the payload, typed by the default you pass           | the default                           |
| `flag("key").variant`              | `string \| undefined`                                | `undefined`                           |
| `expr.is("B")`                     | `boolean`, equality with a string, number or boolean | `false`                               |
| `all(a, b)`, `any(a, b)`, `not(a)` | `boolean`                                            | evaluated from the defaults           |

```ts
const { flag, all, any, not } = useFlags();

const isB = flag("checkout").variant.is("B");
const limit = flag("upload-limit").payload(10); // number
const showBeta = all(flag("beta"), not(flag("kill-switch")));
const promo = any(flag("promo-a"), flag("promo-b"));
```

The adapter only answers the leaves (`flag`, `payload`, `variant`). Atlas evaluates `all`, `any`, `not`, `is` and the payload type check itself, so they behave the same on every engine. The set of nodes is closed in v1. `describeFlag(expr.node)` prints a tree for debugging, for example `all(flag("beta"), not(flag("kill-switch")))`.

**Why `.payload` and not `.value`:** an expression is a ref, and a ref's `.value` is its own getter.

A payload of a different type than its default returns the default and warns once per key in development.

## 3. Engine state and context

`useFlags()` also returns `ready`, `loading`, `error`, `context` and `setContext(next)`.

```ts
const { ready, loading, error, setContext } = useFlags();

await setContext({
  userId: user.id,
  tenantId: user.tenantId,
  attributes: { plan: user.plan },
});
```

- `ready` becomes true when the first values have loaded. `loading` is true until ready, a failure, or `readyTimeout` (3000 ms by default).
- `setContext` returns the adapter's promise. While it is pending, the previous values stay in place, with no flash back to defaults.
- Set the starting context and other options with the second argument of the adapter factory: `{ context, readyTimeout, bootstrap }`.
- `bootstrap` is a map of key to `{ enabled, variant?, value? }`. It answers reads until the first load finishes, so the first paint can use server-known values and flags work offline.

Call `setContext` whenever the app changes session or tenant; the flag store does not watch application state. Context changes wait for startup and earlier changes, including provider rollback. `readyTimeout` ends the loading indicator; it does not cancel provider calls. Give the provider's transport a finite deadline so stalled calls can settle.

After a failed switch, Flagsmith and Unleash try to restore the last accepted context, but keep serving its saved flags even if rollback succeeds. To refresh those flags deliberately, call `await setContext(context.value)` in script, where `context` is the current context ref from `useFlags()`. This makes another provider request even though the context hasn't changed. A successful refresh or a successful switch shows the newly fetched flags, including any kill switch changed while the snapshot was pinned. Check `error` after awaiting the call; if it failed, the snapshot stays pinned.

The snapshot protects against late responses for the failed context until the next successful explicit refresh or switch. Once live reads resume, the adapters rely on the SDK to reject stale responses: SDK cache updates don't identify the request's tenant. Flagsmith can accept a late response for a different tenant with the same user ID, and Unleash relies on its transport honoring abort signals.

Context shape:

```ts
interface FlagContext {
  userId?: string;
  tenantId?: string;
  attributes?: Record<string, string | number | boolean>;
}
```

## 4. Unleash

Supported: **unleash-proxy-client 3.8.3** (see section 6).

```ts
import { UnleashClient } from "unleash-proxy-client";
import { createAtlas } from "atlas-vue";
import { unleash } from "atlas-vue/flags/unleash";

const client = new UnleashClient({
  url: "https://unleash.example.com/api/frontend",
  clientKey: import.meta.env.VITE_UNLEASH_FRONTEND_TOKEN,
  appName: "my-app",
});

app.use(createAtlas({ flags: unleash({ client }, { context: { userId } }) }));
```

You create the client, and Atlas starts it, sets its context and stops it when the app unmounts. **Don't call `client.start()` yourself.** Atlas imports nothing from `unleash-proxy-client`: the `unleash()` adapter is typed against the small `UnleashClient` interface exported from `atlas-vue/flags/unleash`, which the SDK's class of the same name satisfies, so your app owns the SDK version and its options (`refreshInterval`, `storageProvider`, and so on).

How it maps: `enabled` comes from the toggle state, `variant` from the variant name, and `value` from the variant payload (`number` parsed, `json` parsed, otherwise a string). `tenantId` and `attributes` go to Unleash `properties` as strings.

If a context switch fails, the adapter attempts to restore the last context it accepted, not the SDK's current context.

## 5. Flagsmith

Supported: **flagsmith 10.0.0** (see section 6).

```ts
import flagsmith from "flagsmith";
import { createAtlas } from "atlas-vue";
import { flagsmith as flagsmithFlags } from "atlas-vue/flags/flagsmith";

app.use(
  createAtlas({
    flags: flagsmithFlags(
      {
        client: flagsmith,
        environmentID: import.meta.env.VITE_FLAGSMITH_CLIENT_KEY,
      },
      { context: { userId } },
    ),
  }),
);
```

Pass your own client as `client`, plus the SDK's init options (`environmentID` or `evaluationContext`, `api`, `realtime`, and so on). **Atlas calls `client.init(...)`, so don't call it yourself.** `bootstrap` is passed to the SDK as `defaultFlags`.

How it maps: `enabled` and `value` come from the flag, and there is no variant (multivariate arrives as the value). Keys are lowercased with spaces turned into `_`, like the SDK does, so `flag("New Nav")` finds `new_nav`. `userId` is the identity, and `tenantId` and `attributes` are sent as transient traits (not stored in Flagsmith). With no `userId`, traits still apply to an anonymous identity.

## 6. Supported versions

The adapters import nothing from the SDKs. They are typed against minimal structural interfaces (`UnleashClient`, `FlagsmithClient`), and contract tests run against the real SDK classes with the network mocked.

| SDK                    | Tested version | Interface         |
| ---------------------- | -------------- | ----------------- |
| `unleash-proxy-client` | 3.8.3          | `UnleashClient`   |
| `flagsmith`            | 10.0.0         | `FlagsmithClient` |

The interfaces carry the same names as the SDK classes. A file that imports both our type and the SDK class aliases one of them, for example `import type { UnleashClient as AtlasUnleashClient } from "atlas-vue/flags/unleash"`. The class satisfies the interface, so you rarely need to import ours at all.

Both versions are pinned exactly as dev dependencies, used only by tests. Dependabot is set up to propose **major** versions of these two packages, unlike the rest of the repository, so a breaking SDK release opens a pull request whose CI shows whether the adapter still holds. That pull request is the reminder to update the adapter and this table.

## 7. Loading and failure behaviour

Nothing throws during render or setup.

| Situation                                    | Expressions evaluate to       | ready / loading / error   | Dev console         |
| -------------------------------------------- | ----------------------------- | ------------------------- | ------------------- |
| No `flags` option                            | defaults                      | false / false / undefined | silent              |
| Engine still loading                         | bootstrap value, else default | false / true / undefined  | silent              |
| `readyTimeout` passed                        | bootstrap or default          | false / false / undefined | one warning         |
| `start()` rejects (network, bad key)         | bootstrap or default          | false / false / the error | one warning         |
| Late success after timeout or error          | engine value, live            | true / false / undefined  | silent              |
| Flag missing in the engine                   | defaults                      | unchanged                 | silent              |
| Payload of a different type than its default | default                       | unchanged                 | one warning per key |
| `adapter.read` throws                        | defaults                      | unchanged                 | one warning         |
| Server render (no `window`)                  | defaults, adapter not started | false / true / undefined  | silent              |

**SSR and Nuxt:** flags are client-only in v1. The server renders defaults and the adapter starts on the client, so a layout that depends on a flag can flicker once. Gate on `ready` where that matters, or use `bootstrap`.

## 8. Write your own adapter

An adapter implements `FlagAdapter`: `name`, `start(context)`, `setContext(context)`, `read(key)`, `subscribe(listener)` and an optional `stop()`. `read` is the only leaf method, and it is synchronous and answers from the engine's local cache. `defineFlagAdapter` turns it into a factory:

```ts
import { defineFlagAdapter, type FlagAdapter } from "atlas-vue/flags";

export const myEngine = defineFlagAdapter((client: MyClient): FlagAdapter => ({
  name: "my-engine",
  start: (context) => client.connect(context),
  setContext: (context) => client.identify(context),
  read: (key) => {
    const flag = client.get(key);

    return (
      flag && { enabled: flag.on, variant: flag.variant, value: flag.payload }
    );
  },
  subscribe: (listener) => client.onChange(listener),
  stop: () => client.close(),
}));
```

**The context rule:** until the promise returned by `setContext` settles, `read` must keep answering for the previous context. Swap your cache only when the new values are in. Pushes for the previous context may still fire.

Check your adapter with `runFlagAdapterContract` from `atlas-vue/testing` (unstable, like the rest of that entry). Pass `probeKeys`, keys your adapter knows. An empty list checks nothing.

## 9. Testing

`memoryFlags(initial)` needs no engine and no network. `set` pushes a live update:

```ts
import { mount } from "@vue/test-utils";
import { nextTick } from "vue";
import { createAtlas } from "atlas-vue";
import { memoryFlags } from "atlas-vue/flags";

const flags = memoryFlags({
  "promo-banner": { enabled: true, value: "Hello" },
  "kill-switch": false,
});
const wrapper = mount(PromoBanner, {
  global: { plugins: [createAtlas({ flags })] },
});

flags.set("kill-switch", true);
await nextTick();
```

## 10. Flag-gated FormBuilder fields

There is no builder integration in v1. `AtlasFormBuilder` already re-reads `props.schema.fields`, so gate fields in your app with a computed schema:

```ts
const { flag } = useFlags();
const extraOn = flag("extra-field");
const schema = computed(() =>
  defineForm({ fields: extraOn.value ? [...base, extra] : base }),
);
```

## 11. Page gating

A flag can hide a whole page. Declare it on the route or on the page, and install the router guard with `flagGate()` (see [Policy and route gating](policy.md#5-route-gating)):

```ts
{ path: "/reports/v2", component: () => import("./ReportsV2.vue"), meta: { flag: "new-reports" } }
```

```vue
<script setup lang="ts">
defineOptions({ flag: ["new-reports", "reports-beta"] }); // all of them
</script>
```

- The rule is a key or an array of keys, and **all** of them must be on. `any`, `not` and variants stay in components, through `useFlags()`.
- Flags and policies are separate: a route with both `meta.flag` and `meta.policy` needs both to pass.
- On the client the gate waits until the flag store stops loading (ready, failed, or `readyTimeout`), then evaluates `bootstrap` and defaults. Off means denied with reason `"flag-off"`, so `onDenied` can send the user home or to a 404 rather than advertising an unreleased page. On the server it never waits, so it evaluates defaults.
- When a flag changes, the current page is checked again, so a kill switch closes a page the user is already on.
- Below page level nothing changes: use `useFlags()` with `v-if`.

**Release note:** when the engine is down, defaults apply and the page is off. Once a page is fully released, set its flag to `true` in `bootstrap` so it stays reachable.

## 12. Size

The entries are separate, so an app that doesn't import them pays nothing. Measured at gzip level 9: `atlas-vue/flags` plus its shared chunk 3,548 B raw / 1,730 B gzip, `flags/unleash` 921 / 537, `flags/flagsmith` 1,101 / 660, and the page gate `flags/router` 505 / 362. The size tests in `src/tests/flags/bundleSize.test.ts` hold the caps.
