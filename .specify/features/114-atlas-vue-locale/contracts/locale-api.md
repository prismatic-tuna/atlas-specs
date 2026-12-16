# Contract: `@atlas-vue/locale` public API

Owner: `atlas-vue` (`packages/libs/atlas-vue/src/locale/`). Inside the package,
code imports it through the alias `@atlas-vue/locale`. Outside the package, apps
use the subset re-exported from the root entry `atlas-vue`.

## Exports of `@atlas-vue/locale`

```ts
export interface AtlasMessages {} // empty; families augment
export type AtlasMessageKey = Extract<keyof AtlasMessages, string>;
export type MessageParams = Readonly<Record<string, string | number>>;
export interface LocaleOptions {
  messages?:
    | Partial<Record<AtlasMessageKey | (string & {}), string | undefined>>
    | undefined;
  resolveMessage?:
    | ((key: string, defaultMessage: string, params?: MessageParams) => string)
    | undefined;
}

export const ATLAS_LOCALE_KEY: InjectionKey<LocaleOptions>;
export function useLocale(): {
  t(
    key: AtlasMessageKey,
    defaultMessage: string,
    params?: MessageParams,
  ): string;
};
export function installLocale(app: App, options?: LocaleOptions): void;
export function provideAtlasLocale(options: LocaleOptions): void; // call inside setup()
```

**Removed** compared with the current code: `atlasMessageKeys` (research R7).

## Root entry `atlas-vue` (unchanged list)

`provideAtlasLocale`, `type AtlasMessageKey`, `type LocaleOptions`,
`type MessageParams`, and `createAtlas({ locale })`, which calls `installLocale`.
Adding `AtlasMessages` and `useLocale` to the root entry is **not** part of this
plan.

## `atlas-vue/testing` (breaking)

`atlasMessageKeys` is removed. It needs owner sign-off and a version bump (R7).

## Behaviour guarantees

| #   | Guarantee                                                                                                                                      | Req / AC          |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| B1  | With no provider, `t(k, d, p)` returns `interpolate(d, p)`                                                                                     | R-114-5           |
| B2  | `messages[k]`, when defined, replaces `d` before interpolation                                                                                 | R-114-1, R-114-3  |
| B3  | `{name}` is replaced only when `Object.hasOwn(params, name)`. Anything else, including inherited properties like `{toString}`, stays literally | R-114-2, AC-114-2 |
| B4  | `resolveMessage` receives `(key, interpolatedFallback, params)`. Its string result is final                                                    | R-114-3           |
| B5  | `provideAtlasLocale` applies on top of the parent's resolved text. Keys it does not set fall through to the parent                             | R-114-4, AC-114-1 |
| B6  | `t` with a key no family declared, or with no default, does not type-check                                                                     | R-114-6, AC-114-3 |
| B7  | `provideAtlasLocale` affects only descendants of the calling component, never siblings or the parent                                           | R-114-4           |
