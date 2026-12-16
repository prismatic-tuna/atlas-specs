# Research: utils, `@atlas/pure-utils`

Phase 0 output for [plan.md](./plan.md). Sources: the spec's Stack field and Design
section, plus a read-only survey of the repository as it stands. No network research,
builds or tests were run. Where something can only be confirmed by a build, it is
marked **verify in CI**.

## R0. Starting point: the package already exists

**Finding**: `packages/utils/pure-utils/` contains every file in the spec's Design
tree: `package.json`, `vite.config.ts`, both tsconfigs, `src/index.ts`, `branding.ts`,
`date-utils/`, `file-utils/`, `request/{index,transport,rest,rest-wire,graphql,secure,testing}.ts`
and `src/tests/`. `package.json` already declares `"type": "module"`,
`"sideEffects": false` and exactly the seven exports in R-120-1. Vite builds one ES
entry per export. `apps/api-gateway/src/tenant-config/appearance.ts` already imports
`sanitizeBranding` from `@atlas/pure-utils/branding` (D-120-2).

**Decision**: Treat this as a conformance plan. Fix only the gaps listed in R1–R11.
Keep working behaviour, public names and approved size caps.

**Rationale**: Rebuilding would throw away shipped, tested work that the portal and
gateway depend on.

**Alternatives considered**: A greenfield plan. Rejected because it conflicts with the
existing tree. Declaring the spec done with no work was also rejected, because the
gaps below are real.

**Path mapping**: the spec's `apps/atlas-monorepo/` is the repository root here.

## R1. RequestError closed set (R-120-3, AC-120-2)

**Finding**: `RequestErrorKind` = `network | timeout | aborted | http | graphql | decode | config`.
The spec requires exactly `network | timeout | http | parse | aborted | protocol`.
Current uses:

- `config`: no engine accepts the target, a request-setup throw, `next()` called
  twice with the same context, a retry loop exhausted without a result, a
  missing/invalid REST param, a body that can't be serialised, a bearer token over
  non-HTTPS, a mock reply that isn't found, an invalid gateway JWK or modulus, a
  non-object secure body, a non-HTTPS or credentialed secure URL, or a method that
  can't be encrypted.
- `decode`: a response body that won't parse or a decoder that throws (GraphQL,
  REST, secure key discovery).
- `graphql`: a 2xx GraphQL response that carries `errors`.

**Decision**: Change the type to the spec's six kinds and map:

| Old       | New        | Why                                                                                                                                                                 |
| --------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `decode`  | `parse`    | Same meaning: the payload could not be turned into the expected value.                                                                                              |
| `graphql` | `protocol` | The transport worked, but the application protocol reported failure. `errors` still carries the GraphQL errors.                                                     |
| `config`  | `protocol` | The request breaks the client's or transport's contract (no engine, bad params, insecure URL, invalid gateway key). It fails before or instead of a valid exchange. |

The client's catch-all, which wraps an unknown thrown value as `network`, stays
as it is. Inside `./request/secure`, crypto failures (`importKey`, `wrapKey`,
`sign` rejecting) are caught and rethrown as `protocol`, so a Web Crypto fault isn't
reported as a network fault. `isRetryable` is unchanged: it never retried
`config`/`graphql`/`decode`, and it doesn't retry `protocol`/`parse`.

**Rationale**: The spec fixes the closed set. Every current kind maps cleanly onto
it. No consumer in the repo branches on `config`, `decode` or `graphql`: the
admin-portal uses only `http`, `aborted`, `timeout` and `network`.

**Alternatives considered**: (a) Keep `config` as a seventh kind. Rejected because it
violates "closed set". (b) Map `config` to a thrown `TypeError` (programmer error).
Rejected because R-120-3 says requests fail _only_ with `RequestError`. (c) Add a
`reason` sub-code to tell old `config` cases apart. Deferred because no consumer
needs it, and `cause` already carries detail.

## R2. Versioning of the breaking kind change

**Finding**: The package version is `1.0.0` and it is not `private`.
`apps/admin-portal` depends on `^1.0.0` and `apps/api-gateway` on `1.0.0`.
`docs/request.md` (line 62 and the engine example around line 122) documents the
old kinds.

**Decision**: Bump to `2.0.0`. In the same change, update both dependents' ranges
and the lockfile, and update `docs/request.md` (the package guide requires docs in
the same PR).

**Rationale**: Removing union members from a public type is a semver-major change.
If the ranges were left at 1.x, npm workspaces would stop linking the local package.

**Alternatives considered**: Stay on 1.x because only in-repo consumers exist.
Rejected because the package is publishable and the engine contract is documented
as following semver.

## R3. Typed error when Web Crypto or IndexedDB is missing (R-120-2)

**Finding**: `deviceKey()` calls `indexedDB.open` and `crypto.subtle.*` directly.
Where they are missing it throws `ReferenceError`/`TypeError`. `dpop` and
`encryptBody` reach `crypto.subtle` only inside a request, so those failures already
surface as `RequestError` (today `network`, through the catch-all). Module load
touches no global, so importing the entry is safe everywhere.

**Decision**: Export
`class SecureTransportUnsupportedError extends Error { readonly missing: "webcrypto" | "indexeddb" }`
from `./request/secure`. `deviceKey()` checks `globalThis.crypto?.subtle` and
`globalThis.indexedDB` before doing anything and rejects with this error. Inside a
request, the secure middleware performs the same check and throws
`RequestError("protocol", { cause: new SecureTransportUnsupportedError(...) })`,
which keeps R-120-3 intact. See [contracts/secure-wire.md](./contracts/secure-wire.md).

**Rationale**: `deviceKey()` is setup, not a request, so a dedicated class lets
portals show an "unsupported browser" path. During a request, the single error model
still applies. This is fail-closed (G-3): nothing is ever sent unsigned or in
plaintext.

**Alternatives considered**: Use `RequestError("protocol")` from `deviceKey()` too.
Rejected because callers couldn't tell "unsupported environment" from other protocol
faults without inspecting `cause`.

## R4. Secure-transport tests in a browser-like environment (AC-120-3)

**Finding**: `deviceKey.test.ts` runs under `// @vitest-environment jsdom` with
`fake-indexeddb` and checks `extractable === false`. `secure.test.ts` runs in the
default Node environment. It covers proof binding, query stripping, envelope
round-trip, wrong-AAD rejection, 409 key rotation and no-plaintext-on-failure. No
test decrypts with a _different_ private key, and none asserts that two proofs for
the same request differ.

**Decision**: Add `// @vitest-environment jsdom` to `secure.test.ts`, with Web
Crypto from Node's `webcrypto` stubbed only where jsdom lacks it, and
`fake-indexeddb` for storage. Add these cases:

- unwrapping with a second RSA key fails;
- two sends of the same request produce different `jti` and signatures;
- a proof's `htm`/`htu`/`bh` change when the method, path or body changes;
- `deviceKey()` rejects with `SecureTransportUnsupportedError` (`missing` set
  correctly) when each global is removed;
- a request with the global removed fails as `protocol`.

**Rationale**: AC-120-3 names a browser-like environment and the four properties
explicitly.

**Alternatives considered**: Vitest browser mode with Playwright. Rejected because
the spec's Stack lists jsdom, and jsdom with fake-indexeddb is enough for the
properties above.

## R5. Import boundary: no Vue, no Node built-ins (R-120-2, AC-120-6)

**Finding**: In `eslint.config.js`, the `pure-utils/src/**` block bans only `../`.
The `pure-utils/src/request/**` block bans `vue`, `file-saver`, other pure-utils
folders and `../`. Nothing bans `vue` in the root/branding/date/file code, and
nothing bans `node:*` or bare built-ins (`fs`, `crypto`, …) anywhere. Tests
legitimately import `node:crypto`, `node:fs` and `node:zlib`.

**Decision**: Define a shared `pureUtilsBoundary` object in `eslint.config.js` and
apply it to `packages/utils/pure-utils/src/**/*.ts`, ignoring `src/tests/**`:

- `paths`: `vue`, plus every name in `module.builtinModules` (imported from
  `node:module` in the config file);
- `patterns`: `^vue/`, `^node:`, `^@vue/`.

The existing request block must **spread the same paths and patterns into its own
options**. In flat config, a later `no-restricted-imports` entry replaces an earlier
one instead of merging with it. If the request block didn't include them, it would
silently drop the Vue and Node ban for `src/request/**`. Also, the
`(^|/)\.\./` pattern in the general block must stay. Add
`src/tests/import-boundary.test.ts`, which uses `ESLint#lintText` with a
`filePath` inside `src/` and `src/request/`, to prove the rule fires for
`import "vue"`, `import "node:fs"` and `import "fs"`, and stays quiet for
`src/tests/`.

**Rationale**: This is a lint rule in the workspace, as AC-120-6 says ("lint rule").
Building the list from `builtinModules` covers bare and prefixed forms without
keeping a list by hand. The negative test stops the rule from silently
disappearing, which the replace-not-merge behaviour would otherwise make likely.

**Alternatives considered**: (a) A post-build scan of `dist/` for `vue`/`node:`
specifiers. Kept as a cheap extra assertion in `size.test.ts`, which already walks
the import graph, but not as the primary check. (b) `eslint-plugin-n`'s
`no-restricted-import`. Rejected because it adds a dependency for something core
ESLint can do.

## R6. JSDoc on public functions (R-120-8)

**Finding**: `eslint-rules/exported-jsdoc.js` is registered only for atlas-vue
barrels. It follows relative `export *` and `export { } from "./…"`. A **bare
package** re-export (`export { saveAs } from "file-saver"`) resolves against `src/`
and would be reported as `unresolved`. `now`, `utcNow`, `MIME_TYPE` and `saveAs` have
no JSDoc. Every request, branding and testing export already has JSDoc.

**Decision**: Register `atlas/exported-jsdoc` for the seven pure-utils entry files
(`src/index.ts`, `src/branding.ts`,
`src/request/{index,rest,graphql,secure,testing}.ts`). In
`file-utils/index.ts`, replace the bare re-export with
`import { saveAs as fileSaverSaveAs } from "file-saver";` followed by a documented
`export const saveAs: typeof fileSaverSaveAs = fileSaverSaveAs;`. Add JSDoc to
`now`, `utcNow`, `MIME_TYPE` and the new `formatDate`.

**Rationale**: Applying the existing rule rather than a new one is what R-120-8
asks for. The local binding keeps the public name and type identical.

**Alternatives considered**: Extending the rule to skip bare-package sources.
Rejected because it widens a shared rule for one call site.

## R7. Root entry: `formatDate` and the `file-saver` bundle shape

**Finding**: The spec's usage example imports `formatDate` from the root. It doesn't
exist. The root exports only `now`, `utcNow`, `saveAs` and `MIME_TYPE`. The Vite
config sets no `rollupOptions.external`. Whether `file-saver` is inlined into
`dist/index.js` can only be seen in a build (**verify in CI**). `file-saver` is
import-safe in Node: it assigns a no-op `saveAs` when there is no `window`. So
R-120-2's "available in both" holds for import. Calling `saveAs` is browser-only and
documented as such.

**Decision**: Add
`formatDate(value: Date | number | string, options?: Intl.DateTimeFormatOptions & { locale?: string }): string`
to `date-utils/`. It is a thin `Intl.DateTimeFormat` wrapper. Locale defaults to the
runtime default, and an invalid date throws `RangeError`. If the CI build shows
`file-saver` inlined, add `build.rollupOptions.external: ["file-saver"]`, since it is
a declared runtime dependency. Either way, the root budget (R8) is set from the
measured output.

**Rationale**: The spec's usage snippet is part of the approved Design. `Intl` exists
in every target, so no dependency is added.

**Alternatives considered**: Removing `formatDate` from the snippet. Not possible
because the spec is read-only, and the snippet defines the expected API.

## R8. Size budgets for every entry (R-120-7, AC-120-5)

**Finding**: `src/tests/request/size.test.ts` builds a list of seven entries but
budgets only six: its loop starts at index 1, so the root has no cap. The root is
instead **pinned by SHA-256**, plus "no request/branding code" assertions. The caps
for `request`, `rest`, `graphql` and `testing` are approved (D101 amendment). The
`secure` cap (6,300 / 2,695) is provisional (D125). The `branding` cap (3,903 /
1,624) is "proposed only". The package guide says only the package owner sets caps
(D59). Changing the root (R6, R7) will change its hash anyway.

**Decision**: Replace the root hash pin with a raw/gzip-9 cap. Keep the
no-request/no-branding assertions. Add an assertion that no entry's import graph
contains `vue` or `node:` specifiers (R5a). Loop over all seven entries. The new
root cap and the confirmation of the `secure` and `branding` caps come from measured
CI output and are **approved by the package owner before merge**. Until then the
test uses the measured value plus about 5%, marked provisional, which is the
existing convention. Keep the file path, because `test:size` points to it.

**Rationale**: R-120-7 says _each_ entry. A hash isn't a budget, and it breaks on any
change, including toolchain bumps (`.github/dependabot.yml` already holds `vite`
back for this reason).

**Alternatives considered**: Keep the hash and add a cap alongside it. Rejected
because it keeps the brittleness and adds nothing a cap plus the content assertions
don't already cover.

## R9. Package lint (AC-120-1)

**Finding**: atlas-vue has
`"lint:package": "publint && attw --pack . --profile esm-only …"`, and CI runs it
only with `-w atlas-vue`. pure-utils has no such script and no `publint`/`attw` dev
dependencies. Its export map pairs `import: ./dist/request.js` with
`types: ./dist/request/index.d.ts`. That is valid, since `tsc` emits under
`rootDir: src`, but attw should confirm it.

**Decision**: Add `"lint:package": "publint && attw --pack . --profile esm-only"`
and pin `publint` and `@arethetypeswrong/cli` to the versions already in the
lockfile for atlas-vue. Add the CI step
`npm run lint:package -w @atlas/pure-utils` after `npm run build` in the `quality`
job. AC-120-1's `npm run build && npm run lint:package` runs in CI only.

**Rationale**: Same tools and profile as the sibling package. One lockfile entry.

**Alternatives considered**: A root `lint:package` that runs across workspaces.
Rejected as outside this package's concern.

## R10. Branding conformance (R-120-5, AC-120-4)

**Finding**: `sanitizeBranding(input: unknown)` is pure. It drops non-objects,
unknown keys (`Object.hasOwn` against a frozen allow-list, so `__proto__` is
dropped too), non-strings, values over 64 characters and control/non-ASCII
whitespace. It accepts only strict hex/rgb/hsl/oklch colours that pass WCAG contrast
against fixed references. A `url(...)` value can never match the colour grammars.
Tests cover unknown tokens, `" ".repeat(65)` and `url(evil)`. There is no explicit
`javascript:` URL case, and no `expression(...)` or `var(--x)` case.

**Decision**: No logic change. Add test rows for `url(javascript:alert(1))`,
`javascript:alert(1)`, `expression(alert(1))`, `var(--x)`, a `__proto__` key, and a
65-character otherwise-valid colour string (oversized but syntactically
plausible).

**Rationale**: The behaviour already conforms. AC-120-4 names script URLs
explicitly, so the tests should too.

**Alternatives considered**: None needed.

## R11. Nx project name (AC-120-2)

**Finding**: pure-utils has no `project.json`, so Nx infers the project name from the
package name, `@atlas/pure-utils`. AC-120-2 runs `nx test pure-utils`. No Nx
command, project.json or script references the scoped project name. CI and scripts
use `npm -w @atlas/pure-utils`, which isn't affected.

**Decision**: Add `"nx": { "name": "pure-utils" }` to `package.json`.

**Rationale**: This makes the spec's command work as written, at no cost to npm
workspace commands.

**Alternatives considered**: Read the AC as `nx test @atlas/pure-utils`. Rejected
because the spec text is fixed, and the alias is cheap.

## R12. DPoP `htu`: "full URL" compared with the gateway's check (R-120-4)

**Finding**: The client signs `htu = url.origin + url.pathname`, without query or
fragment. `apps/api-gateway/docs/secure-transport.md` says that "the gateway verifies
`htu` as that origin plus the pathname, without the query", and
`apps/api-gateway/src/crypto/proof.ts` compares `htu !== uri`. RFC 9449 defines `htu`
the same way. An existing test asserts this ("signs the actual bodyless URL without
query or fragment").

**Decision**: Keep `htu` as the absolute URL without query and fragment. Read "full
URL" in R-120-4 as _absolute_ (scheme + host + path), not a relative path.
[contracts/secure-wire.md](./contracts/secure-wire.md) records this reading. The
method is bound by `htm`, the body by `bh` (SHA-256 of the exact sent envelope),
and freshness by `jti` (UUID v4) plus `iat`.

**Rationale**: G-6: the gateway owns the verifier contract. Adding the query would
make every request with a query string fail with 401. The spec's own Risk row
("secure transport drifts from the gateway's checks") favours this choice.

**Alternatives considered**: Sign with the query included. Rejected because it breaks
the gateway and deviates from RFC 9449. If the spec owner meant the query to be
bound, the gateway contract must change first, and that is outside this package.
Flagged for the spec owner, but this plan is not blocked.

## R13. Where checks run (G-1) and the stale package guide

**Finding**: `.github/workflows/ci.yml`'s `quality` job (`ubuntu-latest`,
`pull_request` + `push` to `main`) runs `npm ci`, `npm audit`, `lint`,
`test:lint-rules`, `format:check`, `typecheck`, `build`,
`lint:package -w atlas-vue` and `npm test`. `npm test` runs `nx run-many -t test`,
which runs pure-utils' `test` script (`npm run build && vitest run`). That includes
`size.test.ts`. `packages/utils/pure-utils/AGENTS.md` says "CI is currently disabled;
these local checks are the gate".

**Decision**: All acceptance runs in that hosted job (plus the new `lint:package`
step). Nothing runs on agent compute, `atlas-sandbox` or GKE. If hosted Actions is
unavailable, queue the run or escalate. The package guide's CI line is stale and
conflicts with G-1 and the root `AGENTS.md`. Its owner should correct it. This
feature does not depend on it.

**Rationale**: The constitution takes precedence over a package guide.

**Alternatives considered**: Follow the package guide's local-run instructions.
Rejected because that violates G-1.

## Summary of resolved unknowns

| Topic                | Resolution                                                                              |
| -------------------- | --------------------------------------------------------------------------------------- |
| Error kinds          | `decode`→`parse`; `graphql`, `config`→`protocol` (R1), with a major version bump (R2)   |
| Missing crypto/IDB   | `SecureTransportUnsupportedError` from `deviceKey()`; `protocol` inside requests (R3)   |
| Browser-like tests   | jsdom + fake-indexeddb for `secure.test.ts`, plus 4 new cases (R4)                      |
| Vue/Node ban         | Shared ESLint boundary, merged into the request block, plus a negative test (R5)        |
| JSDoc                | `exported-jsdoc` on the 7 entry files; `saveAs` becomes a documented local binding (R6) |
| `formatDate`         | `Intl.DateTimeFormat` wrapper; `file-saver` externalised if inlined (R7)                |
| Budgets              | All 7 entries capped; root hash pin replaced; new caps owner-approved (R8)              |
| Package lint         | `publint` + `attw --profile esm-only` script and CI step (R9)                           |
| Branding             | Logic conforms; add script-URL test rows (R10)                                          |
| `nx test pure-utils` | `nx.name` alias (R11)                                                                   |
| `htu`                | Origin + pathname, matching the gateway (R12)                                           |
| CI                   | Hosted `quality` job only (R13)                                                         |
