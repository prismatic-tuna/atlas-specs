# Research: atlas-vue access policy

All findings come from reading the repository as of 2026-12-14. Nothing was
built, run or fetched.

## R1 Existing module vs spec

**Decision**: Treat this feature as gap closure on the existing
`packages/libs/atlas-vue/src/policy/` module.

**Findings** (requirement → status in current code):

| Req                                                   | Status                                                    | Evidence                                                                             |
| ----------------------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| R-119-1 adapter shape                                 | Met                                                       | `policy/types.ts` `Identity`, `IdentityAdapter`                                      |
| R-119-2 `policies({ identity, rules? })`              | Met                                                       | `policy/store.ts` `policies`, `createPolicyStore`                                    |
| R-119-3 rule forms; unnamed name → permission or role | Met                                                       | `policy/expr.ts` `toNode`, `passes` (`hasOwnProperty` guard)                         |
| R-119-4 deny cases                                    | Mostly met; **depth off by one** (R6)                     | `store.ts` `snapshot`, `noPolicy`; `expr.ts` `run`, `MAX_DEPTH`                      |
| R-119-5 reasons                                       | Met                                                       | `expr.ts` `evaluate`, `denying`                                                      |
| R-119-6 `useCan`, `usePolicy`                         | Met                                                       | `policy/usePolicy.ts`                                                                |
| R-119-7 `PolicyRegistry`                              | Implemented; **not proven under augmentation** (R10)      | `types.ts` `AtlasPolicy`; `tests/policy/types.test-d.ts` checks only `PolicyRule<N>` |
| R-119-8 `fromStore`, `jwtClaims`                      | **Gap**: no `verified`; expiry only on re-read (R4, R5)   | `policy/adapters.ts`                                                                 |
| R-119-9 warn once, prefixed                           | Met in store; adapters have no warn path                  | `store.ts` `createWarn`                                                              |
| R-119-10 entry isolation                              | Root half tested; **"no component import" half untested** | `tests/policy/bundleSize.test.ts`                                                    |

**Rationale**: Rewriting working, tested code would add risk and size for no
gain.

**Alternatives considered**: Rebuilding the module from the Design tree.
Rejected: it duplicates existing behaviour and tests.

## R2 File layout

**Decision**: Keep the existing file names and map them to the Design tree:
`expr.ts` ↔ `rules.ts`, `adapters.ts` ↔ `identity.ts`. The extra files
`key.ts`, `usePolicy.ts` and the new `warn.ts` stay. `router.ts` is out of
scope and stays untouched.

**Rationale**: The Design tree describes responsibilities, and every one
already has a home. Renaming would touch `router.ts` (out of scope), tests
and `@atlas-vue/policy/*` deep imports, with no behavioural or size benefit.

**Alternatives considered**: Renaming to match the tree exactly. This is
cheap and acceptable if a reviewer prefers literal conformance; it needs no
other plan changes.

## R3 Test location

**Decision**: Tests stay in `src/tests/policy/`, not in `src/policy/tests/`.

**Rationale**: The package guide requires tests in `src/tests`, enforced by
lint. `tsconfig.json` excludes `src/tests` from the library program, and
`tsconfig.test.json` includes it. A `policy/tests/` folder would be compiled
into the library's declarations.

**Alternatives considered**: Following the Design tree literally. Rejected
because it breaks the package lint rule and the build's tsconfig split.

## R4 `verified` semantics

**Decision**: `jwtClaims(getToken, options)` takes a required
`options: JwtClaimsOptions = { verified: () => boolean; roles?: string; permissions?: string }`.

1. **Readiness**: the adapter exposes `ready: Promise<void>`, which resolves
   the first time `verified()` returns `true`. The adapter watches
   `verified()` with a Vue `watchEffect`, stopped once it resolves. While the
   promise is pending, the store's `ready` is `false`, so every check denies
   with reason `unauthenticated` (existing store behaviour).
2. **Reads**: `read()` also returns the signed-out identity whenever
   `verified()` is not exactly `true`. This covers a session the server later
   rejects (`verified` flips back to `false`). Gating both readiness and reads
   is belt and braces, consistent with G-3.
3. **Errors**: if `verified()` throws, it is treated as `false`, with one dev
   warning.
4. **Reactivity requirement**: `verified` (like `getToken`) must read reactive
   state, such as a ref or a Pinia store. A plain, non-reactive function never
   re-runs the watcher, so the identity never becomes ready. That outcome is
   fail-closed and is documented.
5. **No signature checks**: the adapter never verifies the JWT signature
   (D-119-2).

**Rationale**: R-119-1 fixes the adapter shape (`read`, `ready?`,
`subscribe?`), so readiness must be expressed through `ready`. A
`watchEffect` turns a reactive boolean into a one-shot promise without
polling.

**Known limitation**: once `ready` has resolved, `usePolicy().ready` stays
`true`, even if `verified` later becomes `false`. Checks still deny, because
`read()` returns signed-out. The spec's "until it does, the identity MUST NOT
be ready" covers the period before first acceptance.

**Alternatives considered**:

- A `ready` that can become false again. Rejected: it needs a change to the
  adapter and store contract beyond R-119-1.
- Polling `verified()` with a timer. Rejected: it wastes work and adds bytes.
- An optional `verified`. Rejected: R-119-8 makes it required.

## R5 Expiry follows the clock

**Decision**: `jwtClaims` provides `subscribe(listener)`. When `read()` sees
an authenticated token with a numeric `exp`, it arms one `setTimeout` (and
clears any previous one) that calls the listeners at `exp`. The delay is
clamped to the platform's maximum timer delay, 2³¹−1 ms; if the clamp fires
before `exp`, the timer re-arms on the next read. The store bumps `version`
on notify, so `useCan` recomputes and the expired token reads as signed out.

**Rationale**: `useCan` is a cached `computed`. Without a change signal, a
`true` result can outlive `exp`, which breaks "MUST treat an expired token as
signed out".

**Alternatives considered**:

- Documenting the limitation, as `docs/policy.md` does today. Rejected:
  it contradicts R-119-8.
- A global clock ref. Rejected: it adds bytes and needless recomputes.

## R6 Depth limit counting

**Decision**: Count the root node as level 1. A rule nested **33 or more**
levels deep denies (with `failed`). A rule exactly 32 levels deep is
evaluated normally. Today, `passes` checks `depth > MAX_DEPTH` with a 0-based
depth, and `toNode` checks `path.length > MAX_DEPTH`. Both allow 33 levels.
Change both to `>=`, or start counting at 1, and add boundary tests at 32 and
33 for both arrays and `all`/`any`/`not` nodes.

**Rationale**: R-119-4 says "nested more than 32 levels deep". The tests
must pin the boundary so it can't drift.

**Alternatives considered**: Reading "32 levels" as 32 edges. Rejected as
less natural, and the boundary tests make whichever reading is chosen
explicit.

## R7 Size budget

**Decision**: The size budget in AC-119-4 is the existing cap in
`src/tests/policy/bundleSize.test.ts`: **4,420 B raw / 1,960 B gzip
(level 9)** for `policy.js` plus chunks it does not share with the root
entry. The cap was last measured at 4,201 / 1,865 (D74), leaving about
219 B raw / 95 B gzip of headroom.

To stay inside it:

- Move `createWarn` to `warn.ts` and share it between the store and the
  adapters, rather than duplicating it.
- Reuse one frozen signed-out identity object in `adapters.ts`; today it
  builds three object literals.
- Keep the new warning messages short.

If CI reports the cap exceeded, stop and report the exact bytes to the
package owner. Never edit `POLICY_CAP`. The package guide (D59) says only
the owner changes caps.

**Alternatives considered**: Raising the cap. This is forbidden to
implementers.

## R8 Dev warnings

**Decision**: Use one `createWarn()` factory (in `warn.ts`) that returns a
`(id, message)` function. It deduplicates by `id` per store or adapter
instance, emits only when `isDev()` is true, and prefixes messages with
`[atlas-vue/policy] `. New warning IDs: `verified` (the `verified` getter
threw). Existing IDs are unchanged: `read`, `ready`, `missing`, `type:<name>`
and `throw:<name>`. The full list is in
[contracts/deny-matrix.md](./contracts/deny-matrix.md).

**Rationale**: R-119-9 requires each problem to be reported once in
development. Production stays silent and adds no bytes beyond the guarded
branch.

## R9 Where validation runs

**Decision**: All acceptance runs on the GitHub-hosted `quality` job in
`.github/workflows/ci.yml` (`runs-on: ubuntu-latest`, triggered on
`pull_request` and `push`). In order, it runs `npm ci`, `lint`,
`test:lint-rules`, `format:check`, `typecheck`, `build`,
`lint:package -w atlas-vue`, Playwright setup and `npm test`. Because the
build runs before `npm test`, the bundle-size and consumer-fixture tests can
read `dist/`. If hosted Actions is unavailable, queue or escalate. Do not
fall back to agent compute, a VM or the shared GKE cluster.

**Rationale**: Required by constitution G-1 and the root `AGENTS.md`. Only
the first CI job is disabled (`if: false`), so `quality` still runs.

**Conflict noted**: `packages/libs/atlas-vue/AGENTS.md` says "CI is currently
disabled; these local checks are the gate". That conflicts with G-1 and the
root AGENTS.md, and appears stale. This plan follows G-1. Editing that guide
is outside this feature, so the conflict is flagged for the owner instead.

## R10 Proving AC-119-3

**Decision**: Add a consumer fixture,
`src/tests/policy/fixtures/registry-consumer.ts`. It augments
`"atlas-vue/policy"` exactly as the spec's Usage shows and uses one
registered name and one misspelled name. A Vitest test,
`src/tests/policy/registry.test.ts`, compiles the fixture with the TypeScript
compiler API, resolving `atlas-vue/policy` through the package `exports` to
the built `dist` types. It asserts:

- no diagnostic on the registered name;
- exactly one "not assignable" diagnostic on the misspelled name;
- that `useCan`, `all`, `any` and `not` accept registered names.

The fixture must be excluded from `tsconfig.test.json`. Otherwise its
augmentation would be program-wide and break `types.test-d.ts`'s
unaugmented `plain: AtlasPolicy = "anything"` check.

**Rationale**: The existing type test checks `PolicyRule<Names>` directly. It
never exercises the augmentation path that real apps use. The published path
is `dist/src/policy.d.ts`, which is `export *` from `./policy/index.js`,
which re-exports `PolicyRegistry` from `./types.js`. Whether augmentation
merges through that chain can only be proven against the built output.

**Fallback**: If the merge fails, re-export the type by name from
`src/policy.ts` (`export type { PolicyRegistry } from "@atlas-vue/policy"`)
and re-run the test.

**Alternatives considered**:

- An in-program `declare module "@atlas-vue/policy"`. Rejected: it pollutes
  the whole test program and tests the alias, not the published specifier.
- `attw`. Rejected: it checks resolution, not augmentation.

## R11 Breaking change

**Decision**: Make the second argument of `jwtClaims` required, with a
required `verified` property. `JwtClaimNames` is replaced by
`JwtClaimsOptions` (claim names plus `verified`). Keep exporting
`JwtClaimNames` as a deprecated alias of `Pick<JwtClaimsOptions, "roles" | "permissions">`
**only if** the size budget allows. Type-only exports cost no runtime bytes,
so keep it.

**Callers in repo**:

- `src/tests/policy/policy.test.ts`: update to pass `verified`.
- `docs/policy.md` line 64: rewrite the bullet to cover `verified`, the
  readiness and expiry behaviour, and a migration note.
- Another spec's prose example calls `jwtClaims(session)`. Spec files are
  outside this feature's scope, so this is reported, not edited (G-8: only
  the spec index relates specs).

**Rationale**: D-119-2 makes "token alone counts as signed in" unsafe, so a
compile error for old callers is the intended outcome.
