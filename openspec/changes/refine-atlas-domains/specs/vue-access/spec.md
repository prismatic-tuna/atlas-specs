# Spec Delta

## MODIFIED Requirements

### Requirement: Feature flags

Flag consumers MUST return safe fallback values until their provider has usable state.

The local rules R-118-1 through R-118-12 apply.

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

#### Scenario: Rejected startup

- **WHEN** provider startup fails before the first evaluation
- **THEN** the flag reads false and its payload uses the supplied fallback.

### Requirement: Access policy

Access decisions MUST deny on missing, invalid or indeterminate identity or policy input.

The local rules R-119-1 through R-119-10 apply.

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

#### Scenario: Truthy non-boolean

- **WHEN** a predicate returns the string true instead of a boolean
- **THEN** access remains denied.

### Requirement: Route guards

Guards MUST check route access before lazy loading and re-evaluate active access when identity changes.

The local rules R-154-1 through R-154-10 apply.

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

#### Scenario: Denied lazy route

- **WHEN** a route metadata rule denies access before resolution
- **THEN** the guard redirects before loading the protected chunk.
