# SPEC-114: atlas-vue locale

| Field    | Value                                                                                                                                           |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                           |
| Phase    | Monorepo                                                                                                                                        |
| Assumes  | The `atlas-vue` package builds; `vue` available                                                                                                 |
| Delivers | `src/locale/`: `useLocale`, `installLocale`, `provideAtlasLocale`, `AtlasMessages`, `MessageParams`, `LocaleOptions`; alias `@atlas-vue/locale` |

## Context

atlas-vue components contain a little built-in text: a "Close" label on a
dialog button, "Loading" for screen readers, form validation messages. Apps
must be able to translate or reword every one of them. The locale module is
the mechanism: each component asks for its text by a key, with an English
default, and the app can supply its own messages or a translation function.
This spec defines that mechanism only; the keys belong to the components
that use them.

## Goals

- Every built-in string can be replaced by the app, per app or per part of
  the page.
- Works with any translation library, or none.
- No component needs to know about any other component's text.

## Out of scope

- Translating app content; the app's own i18n library does that.
- Date, number and plural formatting.
- The list of message keys; each component family declares its own.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                       |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-114-1 | `useLocale()` MUST return `t(key, defaultMessage, params?)`, which returns the app's message for `key` if one is set, otherwise `defaultMessage`.                                                                                                                 |
| R-114-2 | `{name}` placeholders MUST be replaced with `params[name]`; a placeholder with no matching param MUST be left as written. Only the params object's own properties count.                                                                                          |
| R-114-3 | Apps MUST be able to provide messages as a map (`messages`) and/or a function (`resolveMessage(key, fallback, params)`), which receives the already-resolved fallback and returns the final text.                                                                 |
| R-114-4 | `installLocale(app, options)` MUST set options for the whole app; `provideAtlasLocale(options)` MUST set them for one component subtree, falling back to the parent's options for keys it doesn't set.                                                            |
| R-114-5 | Without any options, `t` MUST return the English default, so the library works with no setup.                                                                                                                                                                     |
| R-114-6 | Message keys MUST be typed through an interface, `AtlasMessages`, that each component family extends by module augmentation (for example `"dialog.closeLabel": never`). `t` MUST reject a key no family declared. The locale module MUST NOT list any key itself. |
| R-114-7 | Key names MUST be `<family>.<camelCaseName>`, for example `toast.closeLabel`.                                                                                                                                                                                     |

## Design

```ts
// In a component family
declare module "@atlas-vue/locale" {
  interface AtlasMessages {
    "toast.closeLabel": never;
  }
}
const { t } = useLocale();
t("toast.closeLabel", "Close notification");

// In an app
installLocale(app, { messages: { "toast.closeLabel": "Fermer" } });
// or
installLocale(app, {
  resolveMessage: (key, fallback, params) => i18n.t(key, params) || fallback,
});
```

> **D-114-1** Keys are declared by the families, not listed centrally.
> _Reason:_ a central list makes the locale module depend on every
> component, and adding a component means editing a shared file.

> **D-114-2** Defaults live at the call site. _Reason:_ the English text is
> next to the code that shows it, and the library works with no
> configuration.

## Acceptance criteria

| ID       | Check                                                                                          | How it runs                              |
| -------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------- |
| AC-114-1 | Defaults, app messages, `resolveMessage` and nested `provideAtlasLocale` resolve in that order | unit tests in `packages/libs/atlas-vue/` |
| AC-114-2 | Placeholders fill from own params only; unknown placeholders stay                              | unit tests                               |
| AC-114-3 | `t("unknown.key", "x")` is a type error                                                        | type test                                |
| AC-114-4 | A component family's keys are all used in its source, and every key it uses is declared        | key coverage test per family             |

## Risks

| Risk                              | Mitigation                       |
| --------------------------------- | -------------------------------- |
| A family forgets to declare a key | The type check fails (AC-114-3). |
