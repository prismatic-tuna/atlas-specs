# Vue Access Specification

## Purpose

Control client visibility and routing without granting server permissions.

## Contract

### Rules 118

**Feature flags** · [Acceptance](#requirement-118-feature-flags)

**Scope** — Entries `atlas-vue/flags`, `atlas-vue/flags/unleash`, `atlas-vue/flags/flagsmith`; `runFlagAdapterContract` in `atlas-vue/testing`

**Prerequisites** — The `atlas-vue` package builds; `isDev()` from `@atlas-vue/utils`; `vue` available

- **R-118-1** A flag adapter MUST implement `name`, `start(context)`, `setContext(context)`, `read(key) → { enabled, variant?, value? } | undefined`, `subscribe(listener) → unsubscribe` and optionally `stop()`. Context is `{ userId?, tenantId?, attributes? }`.
- **R-118-2** `useFlags()` MUST return `flag(key)`, `all(...)`, `any(...)`, `not(...)`, and the reactive `ready`, `loading`, `error`, `context` and `setContext`. `flag(key)` MUST be a reactive boolean with `.variant` and `.payload(fallback)`, and every expression MUST support `.is(value)`.
- **R-118-3** A flag MUST read `false`, and a payload its `fallback`, when the key is unknown, the service is not ready, `start` failed, `read` threw, or the payload type differs from the fallback's type. None of these may throw into the app.
- **R-118-4** Before the adapter is ready, values from `bootstrap` MUST be used; once ready, the adapter's values MUST replace them.
- **R-118-5** If the adapter is not ready after `readyTimeout` (default 3,000 ms), `loading` MUST become `false` and defaults MUST apply until it is.
- **R-118-6** `setContext` calls MUST run one at a time, in order. Until a call settles, reads MUST answer for the previous context. A failed call MUST keep the previous context and set `error`.
- **R-118-7** Each problem MUST be reported once per key in development, prefixed `[atlas-flags:<adapter name>]`.
- **R-118-8** `memoryFlags(initial)` MUST provide an in-memory adapter with `set(key, value)`, for tests and demos.
- **R-118-9** `atlas-vue/flags/unleash` and `atlas-vue/flags/flagsmith` MUST adapt a client object the app creates, without importing the vendor SDKs, and pass the adapter contract.
- **R-118-10** `runFlagAdapterContract(makeAdapter, probeKeys)` MUST check R-118-3, R-118-4 and R-118-6 against any adapter and throw a message naming the broken rule.
- **R-118-11** During server-side rendering the plugin MUST provide the store but not start the adapter.
- **R-118-12** The flags entries MUST NOT import any component, and the root entry MUST NOT include flag code.

### Rules 119

**Access policy** · [Acceptance](#requirement-119-access-policy)

**Scope** — Entry `atlas-vue/policy`: `policies`, `useCan`, `usePolicy`, `all`, `any`, `not`, `describePolicy`, `fromStore`, `jwtClaims`, and the `PolicyRegistry` interface

**Prerequisites** — The `atlas-vue` package builds; `isDev()` from `@atlas-vue/utils`; `vue` available

- **R-119-1** An identity adapter MUST implement `read() → { authenticated, userId?, tenantId?, roles, permissions, claims? }`, and MAY provide `ready` (a promise) and `subscribe(listener)`.
- **R-119-2** `policies({ identity, rules? })` MUST install the policy store. `rules` maps rule names to predicates `(identity, route?) → boolean`.
- **R-119-3** A rule MUST be a name, a predicate, a node built with `all`, `any` or `not`, or an array (meaning all). A name with no rule defined MUST pass when the identity has that permission or role.
- **R-119-4** Every check MUST deny when: no policy is installed, the identity is not ready or its `ready` promise rejected, `read()` threw, a predicate threw or returned a non-boolean, or a rule is cyclic or nested more than 32 levels deep.
- **R-119-5** A denial MUST report a reason: `unauthenticated` when the user is not signed in, otherwise `forbidden`, with the rule that failed.
- **R-119-6** `useCan(rule)` MUST return a reactive boolean that updates when the identity changes. `usePolicy()` MUST return `can`, `check` (with reasons), `identity` and `ready`.
- **R-119-7** Apps MUST be able to declare their rule names on `PolicyRegistry` so that an unknown name is a type error.
- **R-119-8** `fromStore(get, ready?)` MUST adapt any getter. `jwtClaims(getToken, { roles?, permissions? })` MUST read roles and permissions from a JWT payload (claim names default to `roles` and `permissions`; space-separated strings or arrays), and MUST treat a missing, malformed or expired token as signed out. It MUST NOT verify the signature.
- **R-119-9** Each problem MUST be reported once in development, prefixed `[atlas-vue/policy]`.
- **R-119-10** The policy entry MUST NOT import any component, and the root entry MUST NOT include policy code.

### Rules 154

**Route guards** · [Acceptance](#requirement-154-route-guards)

**Scope** — Entries `atlas-vue/router` (`atlasGuard`, `Gate`, `GateFactory`, `Denial`, `DenyReason`), `atlas-vue/flags/router` (`flagGate`) and `atlas-vue/policy/router` (`policyGate`)

**Prerequisites** — The `atlas-vue` package builds with a way to add a public entry; `vue-router` 4 as an optional peer dependency; the flag store provided under `ATLAS_FLAGS_KEY` (with `loading`, `version` and `read(key)`); the policy store provided under `ATLAS_POLICY_KEY` (with `settled`, `version`, `identity()` and `check(rule, route)` returning allowed, `unauthenticated` or `forbidden`)

- **R-154-1** `atlasGuard(router, { gates, onDenied })` MUST return a Vue plugin. `gates` are factories `(app) => Gate`, so a gate can read the app's injected stores. `onDenied(to, denial)` returns a location to redirect to, or `false`/nothing to cancel.
- **R-154-2** A `Gate` MUST have `option` (the rule name), `check(rule, to)` returning `"allow"`, `"wait"` or a `Denial` `{ reason, rule }`, `whenReady()` and `subscribe(onChange)` returning a stop function. After `whenReady()` resolves, `check` MUST NOT return `"wait"`.
- **R-154-3** The guard MUST check rules from `meta` in `beforeEach` (before lazy chunks load) and rules from component options and `meta` in `beforeResolve`, across every matched record and every named view.
- **R-154-4** When gates answer `"wait"`, the guard MUST await their `whenReady()` and check again; still waiting, a failed wait or a gate that throws MUST deny as `forbidden`.
- **R-154-5** With several denials, the guard MUST report the most urgent: `unauthenticated`, then `forbidden`, then `flag-off`.
- **R-154-6** The guard MUST NOT redirect to the route it is denying, MUST NOT redirect again from a redirect target it just produced, and MUST cancel if `onDenied` throws.
- **R-154-7** When any gate's `subscribe` fires, the guard MUST recheck the current route and replace it with the `onDenied` target if it is now denied. All hooks and subscriptions MUST stop when the app unmounts.
- **R-154-8** `flagGate()` MUST read rule `flag` (a key or keys that must all be on). On the client it MUST wait while the flag store is loading; on the server it MUST NOT wait. A key that is off or unknown MUST deny as `flag-off`.
- **R-154-9** `policyGate()` MUST read rule `policy`. It MUST wait on the client until identity is settled; on the server, or without a policy store, it MUST deny as `unauthenticated`. Otherwise the store's answer decides.
- **R-154-10** Each gate entry MUST augment Vue's `ComponentCustomOptions` with its option (`flag?: string | readonly string[]`, `policy?: PolicyRule`), and the router entry MUST type `RouteMeta` the same way, so rules are type-checked.
- **REQ-UI-002** The navigation decision helper SHALL return forbidden if the gate still returns wait after readiness settles.

## Requirements

### Requirement: 118 Feature flags

Flag consumers MUST return safe fallback values until their provider has usable state.

Apply [the Feature flags rules](#rules-118).

#### Scenario: AC-118-1 — The flag store changes context

- **WHEN** the flag store changes context
- **THEN** Store tests cover bootstrap, ready, timeout, start failure, read errors, type mismatch and ordered context updates.

_Verification_ — `npm test` in `packages/libs/atlas-vue/`

#### Scenario: AC-118-2 — A provider runs the common contract

- **WHEN** a provider runs the common contract
- **THEN** Memory, Unleash and Flagsmith adapters pass `runFlagAdapterContract`.

_Verification_ — contract tests with fake clients

#### Scenario: AC-118-3 — An application imports the library root

- **WHEN** an application imports the library root
- **THEN** The root entry's output contains no flag code; each flags entry stays within its size budget.

_Verification_ — build output and size tests

#### Scenario: EX-118-1 — Rejected startup

- **WHEN** provider startup fails before the first evaluation
- **THEN** the flag reads false and its payload uses the supplied fallback.

### Requirement: 119 Access policy

Access decisions MUST deny on missing, invalid or indeterminate identity or policy input.

Apply [the Access policy rules](#rules-119).

#### Scenario: AC-119-1 — Access cannot be established

- **WHEN** access cannot be established
- **THEN** Every deny case in R-119-4 denies, with the right reason.

_Verification_ — `npm test` in `packages/libs/atlas-vue/`

#### Scenario: AC-119-2 — An identity adapter decodes claims

- **WHEN** an identity adapter decodes claims
- **THEN** `jwtClaims` handles valid, malformed, expired and missing tokens, and custom claim names.

_Verification_ — unit tests

#### Scenario: AC-119-3 — A typed policy references an unknown rule

- **WHEN** a typed policy references an unknown rule
- **THEN** An unregistered rule name is a type error once `PolicyRegistry` is declared.

_Verification_ — type tests

#### Scenario: AC-119-4 — A consumer bundles the root entry

- **WHEN** a consumer bundles the root entry
- **THEN** The root entry's output contains no policy code; the policy entry stays within its size budget.

_Verification_ — build output and size tests

#### Scenario: EX-119-1 — Truthy non-boolean

- **WHEN** a predicate returns the string true instead of a boolean
- **THEN** access remains denied.

### Requirement: 154 Route guards

Guards MUST check route access before lazy loading and re-evaluate active access when identity changes.

Apply [the Route guards rules](#rules-154).

#### Scenario: AC-154-1 — A route policy denies entry

- **WHEN** a route policy denies entry
- **THEN** A denied `meta` rule redirects without loading the page chunk.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-154-2 — A named view declares a guard

- **WHEN** a named view declares a guard
- **THEN** Component-option rules on a named view are enforced.

_Verification_ — router tests

#### Scenario: AC-154-3 — A required flag is loading

- **WHEN** a required flag is loading
- **THEN** A route waiting on loading flags resolves after loading; a gate that never settles or throws denies as `forbidden`.

_Verification_ — router tests

#### Scenario: AC-154-4 — Multiple denial reasons apply

- **WHEN** multiple denial reasons apply
- **THEN** `unauthenticated` wins over `forbidden`, which wins over `flag-off`.

_Verification_ — router tests

#### Scenario: AC-154-5 — A redirect target is also denied

- **WHEN** a redirect target is also denied
- **THEN** A redirect to a denied target cancels instead of looping.

_Verification_ — router tests

#### Scenario: AC-154-6 — Access changes on the active route

- **WHEN** access changes on the active route
- **THEN** Turning a flag off or signing out while on a page redirects away.

_Verification_ — router tests

#### Scenario: AC-154-7 — Guard metadata has an invalid type

- **WHEN** guard metadata has an invalid type
- **THEN** A wrong rule type in `meta` or a component option fails type checking.

_Verification_ — `npm run typecheck` in `packages/libs/atlas-vue/`

#### Scenario: AC-154-8 — The router entry is bundled

- **WHEN** the router entry is bundled
- **THEN** The router entry stays inside its size budget and contains no flag or policy code.

_Verification_ — size test after build

#### Scenario: EX-154-1 — Denied lazy route

- **WHEN** a route metadata rule denies access before resolution
- **THEN** the guard redirects before loading the protected chunk.

#### Scenario: REQ-UI-002 — Decide guarded navigation

- **GIVEN** a gate returning wait
- **WHEN** readiness settles and the gate still returns wait
- **THEN** decide returns forbidden.
