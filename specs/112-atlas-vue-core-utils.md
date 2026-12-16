# SPEC-112: atlas-vue core utilities

| Field    | Value                                                                                                 |
| -------- | ----------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                 |
| Phase    | Monorepo                                                                                              |
| Assumes  | The `atlas-vue` package builds, with `clsx` as a runtime dependency                                   |
| Delivers | `src/utils/` (`cn`, `isDev`, `warnOnce`), alias `@atlas-vue/utils`, `cn` exported from the root entry |

## Context

Every part of atlas-vue needs three small things: a way to join CSS class
names, a way to know whether the app runs in development, and a way to print
a helpful warning once without flooding the console. This spec defines those
three helpers and nothing else, so every other module can depend on them
without pulling in anything larger.

## Goals

- Three tiny, dependency-free helpers every module can use.
- Development warnings that cost nothing in production builds.

## Out of scope

- The text of any specific warning: each component owns its own messages.
- Logging or telemetry for production.

## Requirements

| ID      | Requirement                                                                                                                                                                                  |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-112-1 | `cn(...inputs)` MUST join class values (strings, arrays, objects of booleans) into one string, using `clsx` semantics.                                                                       |
| R-112-2 | `isDev()` MUST return `true` unless `process.env.NODE_ENV` is `"production"`, and MUST return `false`, not throw, where `process` does not exist.                                            |
| R-112-3 | `warnOnce(id, message)` MUST print `message` with `console.warn` the first time it is called with a given `id`, ignore later calls with that `id`, and do nothing when `isDev()` is `false`. |
| R-112-4 | The module MUST NOT import Vue or any other atlas-vue module, and MUST NOT mention any component by name.                                                                                    |
| R-112-5 | Every warning a component prints MUST start with its tag in brackets, for example `[AtlasIcon]`, so a reader can find its source.                                                            |

## Design

```ts
cn("atlas-button", isActive && "is-active", { "is-busy": busy }); // "atlas-button is-active"
if (isDev()) {
  /* dev-only checks */
}
warnOnce("icon:Menu", '[AtlasIcon] no icon is registered for "Menu".');
```

> **D-112-1** A generic `warnOnce` instead of a file of component warnings.
> _Reason:_ a shared warnings file makes the base module know every
> component; each component keeping its own text keeps the dependency one
> way.

## Acceptance criteria

| ID       | Check                                                                              | How it runs                              |
| -------- | ---------------------------------------------------------------------------------- | ---------------------------------------- |
| AC-112-1 | `cn` matches `clsx` output for strings, arrays, objects and falsy values           | unit tests in `packages/libs/atlas-vue/` |
| AC-112-2 | `isDev` returns `false` with `NODE_ENV=production` and when `process` is undefined | unit tests                               |
| AC-112-3 | `warnOnce` prints once per id in development and never in production               | unit tests with a spied `console.warn`   |
| AC-112-4 | Importing a Vue or `@atlas-vue/*` module from `src/utils/` fails lint              | lint negative test                       |

## Risks

| Risk                              | Mitigation                                                                             |
| --------------------------------- | -------------------------------------------------------------------------------------- |
| Warnings reach production bundles | `isDev()` guards every call; bundlers drop the branch when `NODE_ENV` is `production`. |
