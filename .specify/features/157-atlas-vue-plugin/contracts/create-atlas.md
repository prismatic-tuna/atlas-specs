# Contract: `createAtlas` public API

**Feature**: 157-atlas-vue-plugin | **Spec**: [../spec.md](../spec.md) | **Data model**: [../data-model.md](../data-model.md)

Public interface added to the `atlas-vue` root entry. This contract lists only
signatures and behaviour; the implementation belongs in tasks.

## Exports

From `packages/libs/atlas-vue/src/plugin.ts`, re-exported by
`packages/libs/atlas-vue/src/index.ts` (the root entry, `"atlas-vue"`):

```ts
export interface AtlasOptions {
  locale?: LocaleOptions; // from "@atlas-vue/locale"
  builder?: BuilderRegistryOptions; // from "@atlas-vue/registry"
  flags?: FlagsPlugin; // type-only import from the flags module
  policy?: PolicyPlugin; // type-only import from the policy module
}

export function createAtlas(options?: AtlasOptions): Plugin; // Plugin from "vue"
```

`AtlasOptions` is exported as a type. `createAtlas` is the only new value
export.

## Behaviour

| #   | Given                                    | When                            | Then                                                                                                                   | Spec             |
| --- | ---------------------------------------- | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------- |
| C1  | any `AtlasOptions`                       | `createAtlas(options)`          | returns a Vue plugin; nothing is installed yet                                                                         | R-157-1          |
| C2  | all four options                         | `app.use(createAtlas(options))` | calls `app.use(flags)`, `app.use(policy)`, `installLocale(app, locale)`, `installBuilder(app, builder)`, in that order | R-157-2, D-157-2 |
| C3  | some options left out                    | install                         | only the given pieces are installed; order of the rest is unchanged                                                    | R-157-2          |
| C4  | no argument, or `{}`                     | install                         | nothing is installed; no error                                                                                         | R-157-4          |
| C5  | a piece's installer throws               | install                         | the error goes to the caller unchanged; later pieces are not installed                                                 | constitution G-3 |
| C6  | server render (Node, no browser globals) | install, then `renderToString`  | no browser API is read; render succeeds                                                                                | R-157-5          |

## Bundle guarantee

| #   | Check                                                                                                                                                     | Spec              |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| B1  | The built root entry, and every module it statically imports, contains no module from the flags or policy source folders and no flag/policy adapter code. | R-157-3, AC-157-3 |

## Compatibility

- Additive change: no existing export is changed or removed.
- `installLocale` and `installBuilder` stay public for apps that do not use
  `createAtlas` (spec: Risks).
