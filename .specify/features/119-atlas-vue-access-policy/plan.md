# Implementation Plan: atlas-vue access policy

**Branch**: `119-atlas-vue-access-policy` | **Date**: 2026-12-14 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/119-atlas-vue-access-policy/spec.md` (symlink to `specs/119-atlas-vue-access-policy.md`)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

The `atlas-vue/policy` entry answers "may the current user do this?" in the
browser, deny by default, with typed rule names, composable rules (`all`,
`any`, `not`, arrays), identity adapters (`fromStore`, `jwtClaims`) and the
reactive composables `useCan` / `usePolicy`.

Most of this module **already exists** in
`packages/libs/atlas-vue/src/policy/` and is already wired as the
`./policy` package export, Vite lib entry and `@atlas-vue/policy` alias. This
plan is therefore a **gap closure** against the approved spec, not a
greenfield build (see [research.md §R1](./research.md#r1-existing-module-vs-spec)).
The material gaps are:

1. `jwtClaims` has no required `verified` option and is ready immediately
   (R-119-8, D-119-2). **This is a security-relevant gap**: today a token alone
   counts as signed in.
2. An expired token only becomes "signed out" when something else re-reads
   the identity; a cached `useCan` can stay `true` past `exp` (R-119-8).
3. The 32-level depth limit is off by one versus "more than 32 levels deep"
   (R-119-4).
4. Missing proof for AC-119-3 under real `PolicyRegistry` augmentation, for
   AC-119-4's "no component import" half (R-119-10), and for the boundary and
   `verified` cases of AC-119-1 / AC-119-2.
5. `docs/policy.md` documents the old `jwtClaims` signature.

## Technical Context

**Language/Version**: TypeScript 7 (strictest preset via `@tsconfig/strictest`), ES2020 target

**Primary Dependencies**: Vue 3.5 (peer), Vue Router 5 (optional peer, not used by this entry), Vite 8 library build; `isDev()` from `@atlas-vue/utils`

**Storage**: N/A (in-memory, per-app reactive store provided via `app.provide`)

**Testing**: Vitest 5 (`vitest run`), type tests (`*.test-d.ts` checked by `vue-tsc -p tsconfig.test.json`), a consumer type fixture checked against built `dist` types, bundle-size tests reading `dist/`

**Target Platform**: Modern browsers (the package's existing ES2020 / CSS floor); module must also import safely under SSR

**Project Type**: Library (sub-path entry `atlas-vue/policy` of the `atlas-vue` package in the monorepo)

**Performance Goals**: Synchronous checks with no I/O per check; reactive recompute only on identity change (version bump or reactive getter change)

**Constraints**: Fail closed on every error path (G-3, D-119-1); policy entry plus its exclusive chunks ≤ **4,420 B raw / 1,960 B gzip-9** (existing cap D74, `src/tests/policy/bundleSize.test.ts`; caps are owner-only, never raised by the implementer); root entry contains no policy code; no component imports; no `../` imports (use `@atlas-vue/*` aliases); JSDoc on every public export; no `any`

**Scale/Scope**: ~6 source files, ~350 LOC changed or added including tests; one breaking signature change (`jwtClaims`), whose only in-repo callers are tests and `docs/policy.md`

No item remains NEEDS CLARIFICATION; all are resolved in [research.md](./research.md).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                             | Applies  | Pre-design               | Post-design | Notes                                                                                                                                                                                                                                                                                                                                                         |
| -------------------------------- | -------- | ------------------------ | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only               | Yes      | PASS                     | PASS        | Acceptance runs in the GitHub-hosted `quality` job of `.github/workflows/ci.yml` (`ubuntu-latest`: typecheck, build, `lint:package`, `npm test`). The package guide's "CI is currently disabled; local checks are the gate" conflicts with G-1 and the root repository policy. This plan follows G-1 (see [research.md §R9](./research.md#r9-where-validation-runs)). |
| G-2 No secrets in Git            | Yes      | PASS                     | PASS        | Test JWTs are unsigned, synthetic fixtures built in-test; no real tokens or keys.                                                                                                                                                                                                                                                                             |
| G-3 Fail closed                  | **Core** | **FAIL (existing code)** | PASS        | `jwtClaims` treats an unverified token as signed in. The design closes this with `verified` gating readiness and reads ([R4](./research.md#r4-verified-semantics)), the expiry timer ([R5](./research.md#r5-expiry-follows-the-clock)) and the depth fix ([R6](./research.md#r6-depth-limit-counting)).                                                       |
| G-4 Additive cloud IAM           | No       | N/A                      | N/A         | No infrastructure. The infra repository policy is not triggered.                                                                                                                                                                                                                                                                                                      |
| G-5 Approval gates               | Yes      | PASS                     | PASS        | No deploy. The PR goes through the normal review and merge gates. This plan grants no merge authority.                                                                                                                                                                                                                                                        |
| G-6 One owner per contract       | Yes      | PASS                     | PASS        | `atlas-vue` owns the `atlas-vue/policy` contract ([contracts/policy-entry.md](./contracts/policy-entry.md)). The identity source (the server's `GET /api/me`) is consumed by apps, not by this library.                                                                                                                                                       |
| G-7 Reproducible builds          | Yes      | PASS                     | PASS        | No new dependencies. Lockfile unchanged.                                                                                                                                                                                                                                                                                                                      |
| G-8 One spec, one concern        | Yes      | PASS                     | PASS        | Plan artifacts reference only concrete files. `policy/router.ts` (route guards) is out of scope and left untouched.                                                                                                                                                                                                                                           |
| Execution and merge requirements | Yes      | PASS                     | PASS        | No checks run on local compute or the shared GKE cluster. The merge requires explicit owner authorisation.                                                                                                                                                                                                                                                    |

**Gate result**: PASS to proceed. The pre-design G-3 failure is in **existing
code**, and this feature exists to fix it. It is not a violation introduced
by the plan, so Complexity Tracking stays empty.

## Project Structure

### Documentation (this feature)

```text
.specify/features/119-atlas-vue-access-policy/
├── spec.md              # Symlink to specs/119-atlas-vue-access-policy.md (read-only)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   ├── policy-entry.md  # Public API of atlas-vue/policy
│   └── deny-matrix.md   # Every deny path → reason, rule, dev warning
└── tasks.md             # Phase 2 output (/speckit-tasks, not created here)
```

### Source Code (repository root)

The spec's Design tree names responsibilities. The existing files already
cover them under different names, and this plan keeps those names
([R2](./research.md#r2-file-layout)):

```text
packages/libs/atlas-vue/
├── package.json                      # ./policy export exists; typecheck script unchanged
├── vite.config.ts                    # policy entry exists; unchanged
├── src/
│   ├── policy.ts                     # entry atlas-vue/policy (re-exports @atlas-vue/policy); unchanged
│   ├── index.ts                      # root entry; must stay policy-free; unchanged
│   ├── policy/
│   │   ├── index.ts                  # barrel ("index.ts" in Design); export JwtClaimsOptions
│   │   ├── store.ts                  # policies, deny by default ("store.ts"); use shared warn
│   │   ├── expr.ts                   # all, any, not, describePolicy ("rules.ts"); depth fix
│   │   ├── adapters.ts               # fromStore, jwtClaims ("identity.ts"); verified + expiry timer
│   │   ├── types.ts                  # PolicyRegistry, Identity, … ("types.ts"); unchanged shape
│   │   ├── warn.ts                   # NEW: once-per-problem dev warning factory (moved from store.ts)
│   │   ├── usePolicy.ts              # useCan, usePolicy; unchanged
│   │   ├── key.ts                    # injection key; unchanged
│   │   └── router.ts                 # OUT OF SCOPE (route guards); untouched
│   └── tests/policy/                 # tests live here, not in policy/tests/ (package rule)
│       ├── policy.test.ts            # extend: verified, expiry timer, depth boundary, warn-once
│       ├── types.test-d.ts           # unchanged (generic PolicyRule<N> check)
│       ├── registry.test.ts          # NEW: compiles consumer fixture against dist (AC-119-3)
│       ├── fixtures/registry-consumer.ts   # NEW: augments "atlas-vue/policy"
│       └── bundleSize.test.ts        # extend: no component chunk in policy closure (R-119-10)
docs/policy.md                        # update jwtClaims signature, verified, expiry behaviour
```

**Structure Decision**: Single library package. Changes are confined to
`packages/libs/atlas-vue/src/policy/`, `packages/libs/atlas-vue/src/tests/policy/`
and `docs/policy.md`. No changes to the build config, package exports or the
root entry.

## Phase summaries

- **Phase 0** ([research.md](./research.md)): eleven decisions (R1–R11),
  covering the existing-code delta, file layout, test location, `verified`
  semantics, expiry, the depth off-by-one, the size budget, dev warnings,
  where validation runs, the registry type proof and the breaking change.
- **Phase 1**: [data-model.md](./data-model.md) (entities, validation, state
  machines), [contracts/policy-entry.md](./contracts/policy-entry.md),
  [contracts/deny-matrix.md](./contracts/deny-matrix.md) and
  [quickstart.md](./quickstart.md) (hosted-CI validation scenarios mapped to
  AC-119-1…4).

## Risks carried into tasks

| Risk                                                                                                                                                       | Mitigation                                                                                                                                                             |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The size cap has about 219 B raw / 95 B gzip of headroom (last measured 4,201 / 1,865), and `verified`, the expiry timer and the shared warn all add bytes | Keep the additions minimal ([R7](./research.md#r7-size-budget)). If CI exceeds the cap, stop and bring the exact bytes to the package owner. Never raise `POLICY_CAP`. |
| A `verified` getter that is not reactive never becomes ready, so every check denies forever                                                                | This failure is fail-closed by design. Document that `verified` must read reactive state, as `fromStore` getters already must.                                         |
| Augmenting `PolicyRegistry` through `"atlas-vue/policy"` (an `export *` re-export chain in `dist`) may not merge                                           | The consumer fixture proves it against built types ([R10](./research.md#r10-proving-ac-119-3)). If it fails, re-export `PolicyRegistry` by name from `src/policy.ts`.  |
| `jwtClaims` signature break for downstream apps                                                                                                            | Only in-repo callers are tests and docs. The migration is called out in `docs/policy.md` and the PR body ([R11](./research.md#r11-breaking-change)).                   |
| The package guide disagrees with the constitution on where checks run                                                                                      | Follow G-1 and the root repository policy, and flag the stale guide text to the owner. Do not edit the guide in this feature.                                                  |

## Complexity Tracking

> No unjustified violations. Table intentionally empty.

| Violation | Why Needed | Simpler Alternative Rejected Because |
| --------- | ---------- | ------------------------------------ |
