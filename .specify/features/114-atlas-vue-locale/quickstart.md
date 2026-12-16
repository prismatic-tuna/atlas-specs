# Quickstart: validating atlas-vue locale

**Where this runs**: only in `.github/workflows/ci.yml` on GitHub-hosted Actions
runners (G-1). Do not run these checks on agent compute, the retired
`atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable,
queue the run or escalate. The commands below are the CI steps to expect or add,
not instructions for running locally.

## Prerequisites

- Hosted CI has installed the workspace from `package-lock.json` (`npm ci`). This
  change adds no dependency (research R8).
- The owner has signed off on removing `atlasMessageKeys` from `atlas-vue/testing`
  (research R7).

## Validation scenarios

| #   | Scenario                                              | CI command                                                                                                                                                                                                                      | Expected outcome                                                                                                                                                                                                                                             |
| --- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| V1  | Resolution order and scopes (AC-114-1, R-114-4/5)     | `npm test -w atlas-vue` → `src/locale/tests/useLocale.test.ts`                                                                                                                                                                  | No provider gives the default. App `messages` beat the default. `resolveMessage` receives the interpolated fallback and has the last word. A nested `provideAtlasLocale` overrides only its own keys and subtree, and other keys fall through to the parent. |
| V2  | Placeholders (AC-114-2)                               | same file                                                                                                                                                                                                                       | `{n}` is filled from own params. `{missing}` and inherited names such as `{toString}` stay as written. Numbers are turned into text.                                                                                                                         |
| V3  | Key typing (AC-114-3, R-114-6)                        | `npm run typecheck -w atlas-vue` → `src/locale/tests/useLocale.types.test.ts`                                                                                                                                                   | `t("unknown.key", "x")` is a type error (its `@ts-expect-error` is used). A declared key type-checks and returns `string`.                                                                                                                                   |
| V4  | Key coverage and naming (AC-114-4, R-114-6/7)         | `npm test -w atlas-vue` → `src/locale/tests/keys.test.ts`                                                                                                                                                                       | All 7 families pass: declared and used keys match, keys have the family prefix and camelCase names, each key has one default, no key belongs to two families, and `src/locale/` declares no key.                                                             |
| V5  | Consumer-visible types after build (research R3 risk) | `npm run build -w atlas-vue && npm run lint:package -w atlas-vue`, plus a step that type-checks a small file against `dist`, asserting that `AtlasMessageKey` from `atlas-vue` is not `never` and includes `"toast.closeLabel"` | The augmentations hold in `dist`. If not, apply the `dts-extensions.mjs` fallback from R3.                                                                                                                                                                   |
| V6  | Existing component tests still pass                   | `npm test -w atlas-vue` (all of `src/**/tests/**`)                                                                                                                                                                              | The Navbar, Sidebar, Header, Toast, Busy, Checkbox and builder tests are unchanged and green. The English defaults are unchanged.                                                                                                                            |
| V7  | Storybook consumer migrated (R7)                      | the storybook-vue job already in `ci.yml`                                                                                                                                                                                       | `I18n.stories.ts` no longer imports `atlasMessageKeys`, and its pseudo-locale story still sees every key it lists.                                                                                                                                           |

## Negative checks (should fail if reintroduced)

- Adding a member to `AtlasMessages` in `src/locale/types.ts` makes V4 fail
  (rule 7).
- Calling `t("toast.typo", "x")` in a component makes V3/typecheck fail.
- Declaring `"toast.unused": never` without using it makes V4 fail (rule 3).
- A key like `Toast.close_label` makes V4 fail (rule 1).

## References

- API and guarantees: [contracts/locale-api.md](./contracts/locale-api.md)
- Key declaration rules: [contracts/message-keys.md](./contracts/message-keys.md)
- Resolution model: [data-model.md](./data-model.md)
