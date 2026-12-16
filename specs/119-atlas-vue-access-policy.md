# SPEC-119: atlas-vue access policy

| Field    | Value                                                                                                                                                            |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                            |
| Phase    | Monorepo                                                                                                                                                         |
| Assumes  | The `atlas-vue` package builds; `isDev()` from `@atlas-vue/utils`; `vue` available                                                                               |
| Delivers | Entry `atlas-vue/policy`: `policies`, `useCan`, `usePolicy`, `all`, `any`, `not`, `describePolicy`, `fromStore`, `jwtClaims`, and the `PolicyRegistry` interface |

## Context

A portal shows different things to different people: an "Invite user"
button only for admins, a billing page only for owners. The **access
policy** module answers "may the current user do this?" in the browser so
the UI can hide what the user can't use. It is a convenience for the
interface only: the server still checks every request.

The current user's identity comes from an **identity adapter**, a small
interface over wherever the app keeps it (a store, or a token). Rules are
named, typed and composable.

## Goals

- One way to ask "may the user do this?" anywhere in the UI.
- When in doubt, deny.
- Rule names checked by TypeScript.

## Out of scope

- Server-side authorisation.
- Route guards based on policy.
- Signing in or fetching the identity.

## Requirements

| ID       | Requirement                                                                                                                                                                                                                                                                                                                                     |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-119-1  | An identity adapter MUST implement `read() → { authenticated, userId?, tenantId?, roles, permissions, claims? }`, and MAY provide `ready` (a promise) and `subscribe(listener)`.                                                                                                                                                                |
| R-119-2  | `policies({ identity, rules? })` MUST install the policy store. `rules` maps rule names to predicates `(identity, route?) → boolean`.                                                                                                                                                                                                           |
| R-119-3  | A rule MUST be a name, a predicate, a node built with `all`, `any` or `not`, or an array (meaning all). A name with no rule defined MUST pass when the identity has that permission or role.                                                                                                                                                    |
| R-119-4  | Every check MUST deny when: no policy is installed, the identity is not ready or its `ready` promise rejected, `read()` threw, a predicate threw or returned a non-boolean, or a rule is cyclic or nested more than 32 levels deep.                                                                                                             |
| R-119-5  | A denial MUST report a reason: `unauthenticated` when the user is not signed in, otherwise `forbidden`, with the rule that failed.                                                                                                                                                                                                              |
| R-119-6  | `useCan(rule)` MUST return a reactive boolean that updates when the identity changes. `usePolicy()` MUST return `can`, `check` (with reasons), `identity` and `ready`.                                                                                                                                                                          |
| R-119-7  | Apps MUST be able to declare their rule names on `PolicyRegistry` so that an unknown name is a type error.                                                                                                                                                                                                                                      |
| R-119-8  | `fromStore(get, ready?)` MUST adapt any getter. `jwtClaims(getToken, { roles?, permissions? })` MUST read roles and permissions from a JWT payload (claim names default to `roles` and `permissions`; space-separated strings or arrays), and MUST treat a missing, malformed or expired token as signed out. It MUST NOT verify the signature. |
| R-119-9  | Each problem MUST be reported once in development, prefixed `[atlas-vue/policy]`.                                                                                                                                                                                                                                                               |
| R-119-10 | The policy entry MUST NOT import any component, and the root entry MUST NOT include policy code.                                                                                                                                                                                                                                                |

## Design

```ts
declare module "atlas-vue/policy" {
  interface PolicyRegistry {
    names: "billing.manage" | "users.invite";
  }
}

app.use(
  policies({
    identity: jwtClaims(() => session.token),
    rules: { "billing.manage": (id) => id.roles.includes("owner") },
  }),
);

const canInvite = useCan("users.invite");
const canBoth = useCan(all("users.invite", not("trial")));
```

> **D-119-1** Deny by default. _Reason:_ hiding a control by mistake costs a
> support question; showing one by mistake invites a call the server must
> refuse.

> **D-119-2** `jwtClaims` reads claims without verifying the signature.
> _Reason:_ the browser can't verify it safely and doesn't need to; the
> server checks every request.

## Acceptance criteria

| ID       | Check                                                                                          | How it runs                              |
| -------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------- |
| AC-119-1 | Every deny case in R-119-4 denies, with the right reason                                       | `npm test` in `packages/libs/atlas-vue/` |
| AC-119-2 | `jwtClaims` handles valid, malformed, expired and missing tokens, and custom claim names       | unit tests                               |
| AC-119-3 | An unregistered rule name is a type error once `PolicyRegistry` is declared                    | type tests                               |
| AC-119-4 | The root entry's output contains no policy code; the policy entry stays within its size budget | build output and size tests              |

## Risks

| Risk                                | Mitigation                                                           |
| ----------------------------------- | -------------------------------------------------------------------- |
| A team treats UI policy as security | The context and D-119-2 state it is not; the server enforces access. |
