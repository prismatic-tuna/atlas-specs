# Contract: `atlas-vue` package exports

**Owner**: atlas-vue (G-6). **Consumers**: workspace apps and `apps/storybook-vue`.
The package is not published to a registry; it is consumed through the npm workspace.

## Package identity

```text
{
  "name": "atlas-vue",
  "type": "module",                 // ESM only (D-110-1)
  "sideEffects": ["**/*.css"],      // R-110-6: only CSS is side-effectful
  "peerDependencies": { "vue": "^3.5", "vue-router": "^5" },
  "peerDependenciesMeta": { "vue-router": { "optional": true } },
  "dependencies": {                 // exactly these three (R-110-2, D-110-2)
    "class-variance-authority": "…", "clsx": "…", "ts-pattern": "…"
  }
}
```

## Export map

Every JavaScript entry has the following shape, with `types` listed before `import`:

```jsonc
"./<name>": { "types": "./dist/src/<name>.d.ts", "import": "./dist/<name>.js" }
```

| Export              | `import`                                    | `types`                           | Status         |
| ------------------- | ------------------------------------------- | --------------------------------- | -------------- |
| `.`                 | `./dist/atlas-vue.js`                       | `./dist/src/index.d.ts`           | existing       |
| `./builder`         | `./dist/builder.js`                         | `./dist/src/builder.d.ts`         | existing       |
| `./flags`           | `./dist/flags.js`                           | `./dist/src/flags.d.ts`           | existing       |
| `./flags/router`    | `./dist/flags/router.js`                    | `./dist/src/flags/router.d.ts`    | existing       |
| `./flags/unleash`   | `./dist/flags/unleash.js`                   | `./dist/src/flags/unleash.d.ts`   | existing       |
| `./flags/flagsmith` | `./dist/flags/flagsmith.js`                 | `./dist/src/flags/flagsmith.d.ts` | existing       |
| `./policy`          | `./dist/policy.js`                          | `./dist/src/policy.d.ts`          | existing       |
| `./policy/router`   | `./dist/policy/router.js`                   | `./dist/src/policy/router.d.ts`   | existing       |
| `./router`          | `./dist/router.js`                          | `./dist/src/router.d.ts`          | existing       |
| `./testing`         | `./dist/testing.js`                         | `./dist/src/testing.d.ts`         | existing       |
| **`./css-target`**  | `./dist/css-target.js`                      | `./dist/src/css-target.d.ts`      | **new**        |
| `./style.css`       | `./dist/atlas-vue.css` (string export)      | n/a                               | existing asset |
| `./tailwind.css`    | `./src/styles/tailwind.css` (string export) | n/a                               | existing asset |

This feature does not change what the existing entries export; their content belongs to
the specs that own them.

## `atlas-vue/css-target`

```ts
/** Browser floor for JavaScript and CSS output of atlas-vue and every build that ships it. */
export declare const cssTarget: readonly [
  "chrome120",
  "edge120",
  "firefox115",
  "safari17",
];
```

Guarantees:

- The library's own build uses this exact module for `build.target` and
  `build.cssTarget` (R-110-5).
- The module has no side effects and no imports. Its budget is the smallest in the table.
- Changing the list changes output for every consumer and requires its own reviewed
  change.

Consumer usage (Vite): `build: { target: [...cssTarget], cssTarget: [...cssTarget] }`.

## Output guarantees

- Each entry is one ES module at `dist/<name>.js`. Shared code is in named chunks
  `dist/chunks/<name>-<hash>.js` and is never duplicated across chunks (R-110-3).
- No peer or runtime dependency code is bundled. They stay as bare `import` specifiers
  (R-110-3, AC-110-6).
- Relative specifiers in `.d.ts` files end in `.js` (or `/index.js`), and no
  `@atlas-vue/` alias is left in `dist/` (R-110-4).
- `publint` and `attw --profile esm-only` pass (AC-110-2).

## Adding an entry (Design: "three lines")

1. `package.json` → `exports["./<name>"] = { types, import }`
2. `vite.config.ts` → `build.lib.entry["<name>"] = resolve(…, "./src/<name>.ts")`
3. `src/tests/package/budgets.ts` → `"<name>": { raw, gzip, reason }`

`entries.test.ts` fails if any of the three is missing. The TSDoc lint picks the new
source up from `exports` with no extra edit.
