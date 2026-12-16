# SPEC-157: atlas-vue app plugin

| Field    | Value                                                                                                                                                                                                                                                                         |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                         |
| Phase    | Monorepo                                                                                                                                                                                                                                                                      |
| Assumes  | The `atlas-vue` package builds; `installLocale(app, options)` and `LocaleOptions` from `@atlas-vue/locale`; `installBuilder(app, options)` and `BuilderRegistryOptions` from `@atlas-vue/registry`; a flags plugin and a policy plugin, each a Vue plugin with `install(app)` |
| Delivers | `src/plugin.ts`: `createAtlas` and `AtlasOptions`, exported from the root entry                                                                                                                                                                                               |

## Context

An app can set up atlas-vue piece by piece: install the locale, the builder
registry, the flag store and the policy store, each with its own call.
`createAtlas` puts those into one `app.use(...)` call, so app setup reads as
one block and the order between pieces is fixed in one place.

Every piece stays optional. The plugin only installs what it is given, so
an app that passes no flags never loads flag code.

## Goals

- One call to set up an app.
- No piece loaded or installed unless the app asks for it.
- The same setup on the server and on the hydrating client.

## Out of scope

- What each piece does: locale, builder registry, flags and policy each
  define their own behaviour.
- Router guards: they need the router and are installed separately.

## Requirements

| ID      | Requirement                                                                                                                                                                              |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-157-1 | `createAtlas(options = {})` MUST return a Vue plugin. `AtlasOptions` MUST be `{ locale?: LocaleOptions; builder?: BuilderRegistryOptions; flags?: FlagsPlugin; policy?: PolicyPlugin }`. |
| R-157-2 | On install, the plugin MUST install, in this order and only when given: `flags`, `policy`, `locale`, `builder`.                                                                          |
| R-157-3 | `createAtlas` MUST import flags and policy as types only, so the root entry contains no flag or policy code.                                                                             |
| R-157-4 | `createAtlas()` with no options MUST install nothing and not fail.                                                                                                                       |
| R-157-5 | The plugin MUST read no browser API during install, so it works in server rendering.                                                                                                     |

## Design

```ts
import { createAtlas } from "atlas-vue";
import { unleash } from "atlas-vue/flags/unleash";
import { policies, jwtClaims } from "atlas-vue/policy";

app.use(
  createAtlas({
    locale: { messages: { "toast.closeLabel": "Fermer" } },
    builder: { components: registry },
    flags: unleash({ client }),
    policy: policies({ identity: jwtClaims(session) }),
  }),
);
```

> **D-157-1** Flags and policy are passed in as ready plugins, not as
> options. _Reason:_ the app picks the adapter (Unleash, Flagsmith, memory)
> and imports it from its own entry; the root entry then never pulls in
> adapter code.

> **D-157-2** Flags and policy install before locale and builder.
> _Reason:_ the stores must exist before any component or builder condition
> reads them during the first render.

## Acceptance criteria

| ID       | Check                                                           | How it runs                                  |
| -------- | --------------------------------------------------------------- | -------------------------------------------- |
| AC-157-1 | Each option installs its piece; omitted options install nothing | `npm run test` in `packages/libs/atlas-vue/` |
| AC-157-2 | Install order is flags, policy, locale, builder                 | unit test with spy plugins                   |
| AC-157-3 | The built root entry contains no flag or policy code            | bundle test after build                      |
| AC-157-4 | The plugin installs inside a server render                      | server-render test                           |

## Risks

| Risk                                                         | Mitigation                                                                                                |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| Apps install a piece both through `createAtlas` and directly | Docs show `createAtlas` as the one setup call; each piece's own installer is for apps that do not use it. |
