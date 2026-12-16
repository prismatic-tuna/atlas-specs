# Quickstart: validating atlas-vue access policy

This guide describes how to prove the feature works. It contains no
implementation code. The API is in
[contracts/policy-entry.md](./contracts/policy-entry.md), and every deny case
is in [contracts/deny-matrix.md](./contracts/deny-matrix.md).

## Where it runs

All of these checks run on **GitHub-hosted Actions**: the `quality` job in
`.github/workflows/ci.yml` (`ubuntu-latest`), which runs on `pull_request`
and `push`. Do not run them on local compute, a VM or the shared GKE cluster
(constitution G-1). If hosted Actions is unavailable, queue or escalate.

## Prerequisites

- A PR branch with the implementation.
- The `quality` job green on the PR's **final head SHA**, with that SHA
  recorded in the PR body.

## What the hosted job runs

These run from the repository root, in this order. The build must come
before the tests, because the size and registry tests read `dist/`.

```sh
npm ci
npm run lint
npm run test:lint-rules
npm run format:check
npm run typecheck            # includes vue-tsc -p tsconfig.test.json (types.test-d.ts)
npm run build                # produces packages/libs/atlas-vue/dist
npm run lint:package -w atlas-vue
npm test                     # includes atlas-vue's vitest run
```

## Scenarios

| AC       | Scenario                                                                                                         | Test file                                                                | Expected outcome                                                                                                                                                     |
| -------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AC-119-1 | Every deny row D1–D13 and D21 of the deny matrix                                                                 | `src/tests/policy/policy.test.ts`                                        | Each row is denied with the listed `reason` and `rule`. The dev warning prints once with the `[atlas-vue/policy]` prefix. Nothing prints with `isDev()` false.       |
| AC-119-1 | Depth boundary: 32 levels evaluate, 33 levels deny, for arrays and for `all`/`any`/`not`                         | `policy.test.ts`                                                         | 32 is allowed when the leaves pass. 33 is denied.                                                                                                                    |
| AC-119-2 | `jwtClaims` with valid, malformed, expired and missing tokens; custom claim names; string and array claim values | `policy.test.ts`                                                         | Valid → authenticated, with roles and permissions parsed. All the others → signed out.                                                                               |
| AC-119-2 | `verified` returns false, then true, then false                                                                  | `policy.test.ts`                                                         | `usePolicy().ready` is false and every check denies `unauthenticated` until `verified` first returns true. Then checks pass. After the flip back, checks deny again. |
| AC-119-2 | `verified` throws                                                                                                | `policy.test.ts`                                                         | Denies, and warns `verified` once.                                                                                                                                   |
| AC-119-2 | The token reaches `exp` while `useCan` is mounted (fake timers)                                                  | `policy.test.ts`                                                         | `useCan(...).value` goes from true to false at `exp` with no other trigger.                                                                                          |
| AC-119-3 | A consumer augments `PolicyRegistry` via `"atlas-vue/policy"`                                                    | `src/tests/policy/registry.test.ts` with `fixtures/registry-consumer.ts` | Registered names compile. A misspelled name yields exactly one assignability diagnostic.                                                                             |
| AC-119-3 | An unaugmented program still accepts any string                                                                  | `src/tests/policy/types.test-d.ts` (via `typecheck`)                     | No errors except the expected `@ts-expect-error`.                                                                                                                    |
| AC-119-4 | Size of `policy.js` plus its exclusive chunks                                                                    | `src/tests/policy/bundleSize.test.ts`                                    | ≤ 4,420 B raw and ≤ 1,960 B gzip-9. **If exceeded, report the exact bytes to the package owner. Do not change the cap.**                                             |
| AC-119-4 | Root entry isolation; no components in the policy closure                                                        | `bundleSize.test.ts`                                                     | `atlas-vue.js` contains neither `atlas:policy` nor `policy.js`. The policy import closure contains no `chunks/composables-*` file and no component module.           |
| n/a      | Documentation                                                                                                    | `docs/policy.md`                                                         | The `jwtClaims` bullet shows the `{ verified, roles?, permissions? }` signature, the readiness and expiry behaviour, and a migration note.                           |

## Done when

- [ ] The `quality` job is green on the final head, and its SHA is in the PR body.
- [ ] Every row of the deny matrix maps to a passing test.
- [ ] The size test is green with `POLICY_CAP` unchanged.
- [ ] `docs/policy.md` is updated in the same PR.
- [ ] All the existing review and merge gates have passed. A merge needs explicit owner authorisation.
