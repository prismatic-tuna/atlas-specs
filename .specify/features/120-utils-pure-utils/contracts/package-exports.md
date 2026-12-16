# Contract: package shape, import boundary, budgets

Owner: `@atlas/pure-utils` (`packages/utils/pure-utils/`). Satisfies R-120-1, R-120-2,
R-120-7, AC-120-1, AC-120-5 and AC-120-6.

## Manifest

- `"name": "@atlas/pure-utils"`, `"version": "2.0.0"`, `"type": "module"`,
  `"sideEffects": false`, `"files": ["dist"]`, `"nx": { "name": "pure-utils" }`.
- ESM only: no `require` condition and no CJS output.
- Runtime dependency: `file-saver` (root entry only).

## Export map

| Subpath             | JS                        | Types                       | Public surface                                                                                   |
| ------------------- | ------------------------- | --------------------------- | ------------------------------------------------------------------------------------------------ |
| `.`                 | `dist/index.js`           | `dist/index.d.ts`           | `formatDate`, `now`, `utcNow`, `saveAs`, `MIME_TYPE`                                             |
| `./branding`        | `dist/branding.js`        | `dist/branding.d.ts`        | `sanitizeBranding`, `brandingTokens`, `brandingReferences`, `BrandingToken`, `BrandingTokenType` |
| `./request`         | `dist/request.js`         | `dist/request/index.d.ts`   | See [request-api.md](./request-api.md)                                                           |
| `./request/rest`    | `dist/request/rest.js`    | `dist/request/rest.d.ts`    | `rest(...)` engine                                                                               |
| `./request/graphql` | `dist/request/graphql.js` | `dist/request/graphql.d.ts` | `graphql(...)` engine, document helpers                                                          |
| `./request/secure`  | `dist/request/secure.js`  | `dist/request/secure.d.ts`  | See [secure-wire.md](./secure-wire.md)                                                           |
| `./request/testing` | `dist/request/testing.js` | `dist/request/testing.d.ts` | `mockEngine`, `recordRequests`                                                                   |

`publint` and `attw --pack . --profile esm-only` (script `lint:package`) must report
no errors.

## `formatDate` (new)

```ts
/** Format a date with Intl.DateTimeFormat. */
export function formatDate(
  value: Date | number | string,
  options?: Intl.DateTimeFormatOptions & { locale?: string },
): string;
```

- `locale` defaults to the runtime default. The other options pass straight through
  to `Intl.DateTimeFormat`.
- A value that gives an invalid `Date` throws `RangeError`.

## Import boundary (lint-enforced)

Applies to `packages/utils/pure-utils/src/**/*.ts` **except** `src/tests/**`.

| Forbidden       | Form                                                                                 |
| --------------- | ------------------------------------------------------------------------------------ |
| Vue             | `vue`, `vue/*`, `@vue/*`                                                             |
| Node built-ins  | `node:*`, and every bare name in `module.builtinModules` (`fs`, `crypto`, `path`, …) |
| Parent-relative | `../`                                                                                |

Additionally, under `src/request/**`: no `file-saver`, no `@atlas/pure-utils*`, and no
`@pure-utils/*` outside `request/`. The request block must contain the full shared
list, because flat-config rule entries replace each other rather than merge.

Proof: `src/tests/import-boundary.test.ts` lints sample sources through the ESLint
API. It expects errors for `vue`, `node:fs` and `fs` in `src/` and in `src/request/`,
and no error for the same imports in `src/tests/`.

The root entry's built output must not contain request or branding code. No entry's
built import graph may contain a `vue` or `node:` specifier (asserted in
`size.test.ts`).

## Size budgets

Measured over `dist/` after `npm run build`: each entry file plus the chunks only it
reaches. Raw bytes and gzip level 9, with no extra minify step.

| Entry                | Raw cap        | gzip-9 cap     | Status                       |
| -------------------- | -------------- | -------------- | ---------------------------- |
| `index.js`           | measured + ~5% | measured + ~5% | provisional → owner approval |
| `request.js`         | 5,560          | 2,030          | approved                     |
| `request/rest.js`    | 3,290          | 1,445          | approved                     |
| `request/graphql.js` | 3,110          | 1,255          | approved                     |
| `request/testing.js` | 659            | 414            | approved                     |
| `request/secure.js`  | 6,300          | 2,695          | provisional → owner approval |
| `branding.js`        | 3,903          | 1,624          | proposed → owner approval    |

Approved caps are never raised in this feature. If a change breaches one, report the
exact bytes to the package owner.
