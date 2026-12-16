# Feature visibility and route access

[UI library](README.md) / Feature visibility and route access

Use flags to decide which experience to show. Check policy before loading protected pages. The server independently authorizes every action. The built-in memory adapter is enough to exercise these rules offline.

[Feature flags](#feature-flags) · [Access policy](#access-policy) · [Route guards](#route-guards)

## Feature flags

Flag consumers must return safe fallback values until their provider has usable state.

- A flag adapter must implement `name`, `start(context)`, `setContext(context)`, `read(key) → { enabled, variant?, value? } | undefined`, `subscribe(listener) → unsubscribe` and optionally `stop()`. Context is `{ userId?, tenantId?, attributes? }`.
- `useFlags()` must return `flag(key)`, `all(...)`, `any(...)`, `not(...)`, and the reactive `ready`, `loading`, `error`, `context` and `setContext`. `flag(key)` must be a reactive boolean with `.variant` and `.payload(fallback)`, and every expression must support `.is(value)`.
- A flag must read `false`, and a payload its `fallback`, when the key is unknown, the service is not ready, `start` failed, `read` threw, or the payload type differs from the fallback's type. None of these may throw into the app.
- Before the adapter is ready, values from `bootstrap` must be used. Once ready, the adapter's values must replace them.
- If the adapter is not ready after `readyTimeout` (default 3,000 ms), `loading` must become `false` and defaults must apply until it is.
- `setContext` calls must run one at a time, in order. Until a call settles, reads must answer for the previous context. A failed call must keep the previous context and set `error`.
- Each problem must be reported once per key in development, prefixed `[atlas-flags:<adapter name>]`.
- `memoryFlags(initial)` must provide an in-memory adapter with `set(key, value)`, for tests and demos.
- The optional `atlas-vue/flags/unleash` and `atlas-vue/flags/flagsmith` adapters take a client object the app supplies. Test them with local doubles without importing external SDKs.
- `runFlagAdapterContract(makeAdapter, probeKeys)` must check safe fallback, bootstrap replacement and ordered context changes against any adapter and throw a message naming the broken rule.
- During server-side rendering the plugin must provide the store but not start the adapter.
- The flags entries must not import any component, and the root entry must not include flag code.

**Acceptance checks**

- Store tests cover bootstrap, ready, timeout, start failure, read errors, type mismatch and ordered context updates.
- Memory, Unleash and Flagsmith adapters pass `runFlagAdapterContract`.
- The root entry's output contains no flag code. Each flags entry stays within its size budget.
- When provider startup fails before the first evaluation, the flag reads false and its payload uses the supplied fallback.

## Access policy

Access decisions must deny on missing, invalid or indeterminate identity or policy input.

- An identity adapter must implement `read() → { authenticated, userId?, tenantId?, roles, permissions, claims? }`, and may provide `ready` (a promise) and `subscribe(listener)`.
- `policies({ identity, rules? })` must install the policy store. `rules` maps rule names to predicates `(identity, route?) → boolean`.
- A rule must be a name, a predicate, a node built with `all`, `any` or `not`, or an array (meaning all). A name with no rule defined must pass when the identity has that permission or role.
- Every check must deny when no policy is installed, the identity is not ready or its `ready` promise rejected, `read()` threw, a predicate threw or returned a non-boolean, or a rule is cyclic or nested more than 32 levels deep.
- Report `unauthenticated` for a signed-out user and `forbidden` with the failed rule otherwise.
- `useCan(rule)` must return a reactive boolean that updates when the identity changes. `usePolicy()` must return `can`, `check` (with reasons), `identity` and `ready`.
- Apps must be able to declare their rule names on `PolicyRegistry` so that an unknown name is a type error.
- `fromStore(get, ready?)` must adapt any getter. `jwtClaims(getToken, { roles?, permissions? })` must read roles and permissions from a JWT payload (claim names default to `roles` and `permissions`, space-separated strings or arrays), and must treat a missing, malformed or expired token as signed out. It must not verify the signature.
- Each problem must be reported once in development, prefixed `[atlas-vue/policy]`.
- The policy entry must not import any component, and the root entry must not include policy code.

**Acceptance checks**

- Each missing, failed, invalid or cyclic policy input produces the correct denial reason.
- `jwtClaims` handles valid, malformed, expired and missing tokens, and custom claim names.
- An unregistered rule name is a type error once `PolicyRegistry` is declared.
- The root entry's output contains no policy code. The policy entry stays within its size budget.
- When a predicate returns the string true instead of a boolean, access remains denied.

## Route guards

Guards must check route access before lazy loading and re-evaluate active access when identity changes.

- `atlasGuard(router, { gates, onDenied })` must return a Vue plugin. `gates` are factories `(app) => Gate`, so a gate can read the app's injected stores. `onDenied(to, denial)` returns a location to redirect to, or `false`/nothing to cancel.
- A `Gate` must have `option` (the rule name), `check(rule, to)` returning `"allow"`, `"wait"` or a `Denial` `{ reason, rule }`, `whenReady()` and `subscribe(onChange)` returning a stop function. After `whenReady()` resolves, `check` must not return `"wait"`.
- The guard must check rules from `meta` in `beforeEach` (before lazy chunks load) and rules from component options and `meta` in `beforeResolve`, across every matched record and every named view.
- When gates answer `"wait"`, the guard must await their `whenReady()` and check again. Still waiting, a failed wait or a gate that throws must deny as `forbidden`.
- For simultaneous denials, use the priority order `unauthenticated`, then `forbidden`, then `flag-off`.
- The guard must not redirect to the route it is denying, must not redirect again from a redirect target it just produced, and must cancel if `onDenied` throws.
- When any gate's `subscribe` fires, the guard must recheck the current route and replace it with the `onDenied` target if it is now denied. All hooks and subscriptions must stop when the app unmounts.
- `flagGate()` must read rule `flag` (a key or keys that must all be on). On the client it must wait while the flag store is loading. On the server it must not wait. A key that is off or unknown must deny as `flag-off`.
- `policyGate()` must read rule `policy`. It must wait on the client until identity is settled. On the server, or without a policy store, it must deny as `unauthenticated`. Otherwise the store's answer decides.
- Each gate entry must augment Vue's `ComponentCustomOptions` with its option (`flag?: string | readonly string[]`, `policy?: PolicyRule`), and the router entry must type `RouteMeta` the same way, so rules are type-checked.
- The navigation decision helper must return forbidden if the gate still returns wait after readiness settles.

**Acceptance checks**

- A denied `meta` rule redirects without loading the page chunk.
- Component-option rules on a named view are enforced.
- A route waiting on loading flags resolves after loading. A gate that never settles or throws denies as `forbidden`.
- `unauthenticated` wins over `forbidden`, which wins over `flag-off`.
- A redirect to a denied target cancels instead of looping.
- Turning a flag off or signing out while on a page redirects away.
- A wrong rule type in `meta` or a component option fails type checking.
- The router entry stays inside its size budget and contains no flag or policy code.
- When a route metadata rule denies access before resolution, the guard redirects before loading the protected chunk.
- Given a gate returning wait, when readiness settles and the gate still returns wait, decide returns forbidden.
