# Data Model: atlas-vue locale

All entities are TypeScript types or in-memory Vue provide/inject values. Nothing
is persisted.

## AtlasMessages (interface, augmentable)

| Aspect                 | Value                                                                                                                                                                                                                                                                                                  |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Owner of the interface | `src/locale/types.ts`, declared **empty**                                                                                                                                                                                                                                                              |
| Owner of each member   | The component family that uses the key, in its own `messages.ts`                                                                                                                                                                                                                                       |
| Member shape           | `"<family>.<camelCaseName>": never`                                                                                                                                                                                                                                                                    |
| Rules                  | The locale module declares no members (R-114-6). Each key has exactly one declaring family. The name matches `^[a-z][a-zA-Z0-9]*\.[a-z][a-zA-Z0-9]*$`, and the prefix equals the family (R-114-7). Every declared key is used in its family's source, and every used key is declared there (AC-114-4). |

## AtlasMessageKey (derived type)

`Extract<keyof AtlasMessages, string>`. It is `never` when no family has declared
anything. It is the parameter type of `t`'s `key`.

## MessageParams

`Readonly<Record<string, string | number>>`. Only the object's own properties fill
placeholders (R-114-2). Values are turned into text with `String(value)`.

## LocaleOptions

| Field            | Type                                                                                  | Rule                                                                                                                                                                    |
| ---------------- | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `messages`       | `Partial<Record<AtlasMessageKey \| (string & {}), string \| undefined>> \| undefined` | A value of `undefined` means "not set" and falls through. A string value is a template: placeholders are filled from it.                                                |
| `resolveMessage` | `((key: string, fallback: string, params?: MessageParams) => string) \| undefined`    | Receives the already-resolved, already-interpolated fallback. Its return value is the final text. If it returns `undefined` or `null` at runtime, the fallback is used. |

Both fields are optional, and an empty object is valid (R-114-5).

## Locale scope (provide/inject node)

- Key: `ATLAS_LOCALE_KEY: InjectionKey<LocaleOptions>`.
- **App scope**: `installLocale(app, options)` calls `app.provide(key, options)`. The options object is stored as given.
- **Subtree scope**: `provideAtlasLocale(options)` reads the parent scope, or a frozen `{}` if there is none, and provides a composed `{ resolveMessage }`, so that:

```
childText(key, default, params) =
  child.resolveMessage?(key, F, params) ?? F
  where F = child.messages[key] !== undefined
              ? interpolate(child.messages[key], params)
              : parentText(key, default, params)
```

## Resolution order (one scope)

```
1. base  = messages[key] ?? defaultMessage           # app map beats call-site default
2. text  = interpolate(base, params)                 # own-property {name} only
3. final = resolveMessage?.(key, text, params) ?? text
```

With nesting, the outermost scope is resolved first. Each inner scope applies steps
1 to 3 with the outer result as its default. That is the order AC-114-1 checks:
default, then app messages, then `resolveMessage`, then nested providers.

## State transitions

There are none. Scopes are fixed when the provider runs. If the option objects are
reactive (for example a `reactive({ messages })`), `t` calls made inside computed or
render functions re-run when they change. This is existing behaviour, covered by
`useLocale.test.ts`.
