# Contract: declaring message keys (per component family)

Each family owns its keys. The locale module owns none (R-114-6, D-114-1).

## Declaration

In one file, `messages.ts`, inside the family's folder:

```ts
export {};
declare module "@atlas-vue/locale" {
  interface AtlasMessages {
    "<family>.<camelCaseName>": never;
  }
}
```

The family's entry module (its `index.ts`, or the file that calls `t`) must
`import "./messages"`, so that the augmentation is reachable from the emitted
`.d.ts` files.

## Use

```ts
const { t } = useLocale();
t("<family>.<camelCaseName>", "English default", { name: value });
```

The English default is written at the call site (D-114-2). Every call site for a
key uses the same default text.

## Rules checked by `src/locale/tests/keys.test.ts`

1. The name matches `^[a-z][a-zA-Z0-9]*\.[a-z][a-zA-Z0-9]*$` (R-114-7).
2. The prefix before `.` is the family, and the family maps to its folder through
   `folderOf`.
3. Every declared key is used in that family's folder.
4. Every key used in a family's folder is declared in that family's folder.
5. No key is declared by more than one family.
6. Each key has exactly one default text across its call sites.
7. Files under `src/locale/` (outside `tests/`) declare no `AtlasMessages` members.

To add a new family, add its folder to `folderOf` in the same change.

## Current families and folders (migrated unchanged)

| Family     | Folder                     | Declaration file                      | Keys |
| ---------- | -------------------------- | ------------------------------------- | ---- |
| `builder`  | `src/builder/`             | `src/builder/messages.ts`             | 21   |
| `busy`     | `src/composables/useBusy*` | `src/composables/useBusy.messages.ts` | 1    |
| `checkbox` | `src/components/Checkbox/` | `…/Checkbox/messages.ts`              | 1    |
| `header`   | `src/components/Headers/`  | `…/Headers/messages.ts`               | 5    |
| `navbar`   | `src/components/Navbar/`   | `…/Navbar/messages.ts`                | 1    |
| `sidebar`  | `src/components/Sidebar/`  | `…/Sidebar/messages.ts`               | 3    |
| `toast`    | `src/components/Toast/`    | `…/Toast/messages.ts`                 | 2    |

Total: 34 keys. The 34 keys must be copied exactly from today's
`src/locale/types.ts` `atlasMessageKeys`. Some `builder` keys are used through
`i18nError(…)`, which the existing call-site regex already matches. Busy is a
composable, not a folder, so its `folderOf` entry becomes the prefix
`composables/useBusy`. That prefix matches both `useBusy.ts` and
`useBusy.messages.ts`.
