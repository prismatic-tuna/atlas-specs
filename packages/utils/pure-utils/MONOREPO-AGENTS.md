# pure-utils agent guide

Use this guide when changing the framework-free utility package.

## Contents

- [Build and test](#build-and-test)
- [Where the docs live](#where-the-docs-live)
- [Core beliefs](#core-beliefs)
- [Pointers](#pointers)
- [Request boundaries](#request-boundaries)
- [Worked example: add a request engine](#worked-example-add-a-request-engine)

## Build and test

Run these from the repository root on the final PR head:

```sh
npm ci
npm run lint
npm run format:check
npm run typecheck -w @atlas/pure-utils
npm run build -w @atlas/pure-utils
npm test -w @atlas/pure-utils
npm run test:size -w @atlas/pure-utils
```

The size script builds and runs `src/tests/request/size.test.ts`. CI is
currently disabled; these local checks are the gate. Put every result and the
tested head SHA in the PR body, including failures or unavailable prerequisites.

## Where the docs live

- Request client API and examples: [docs/request.md](docs/request.md).
- Code-generation example: [docs/codegen.example.md](docs/codegen.example.md)
  and [docs/codegen.example.ts](docs/codegen.example.ts).
- Update the relevant documentation in the same PR as every behavior or API
  change (GUIDE 11; D58).

## Core beliefs

- The request client ships as `@atlas/pure-utils/request`, `/request/rest`,
  `/request/graphql`, and `/request/testing`; the root never re-exports it.
  Request code is framework-free and has no runtime dependencies. The package
  declares `sideEffects: false` (D101; `package.json`).
- Engines match by `accepts` in registration order; `{ default: true }` puts
  an engine first (D102, D103; `docs/request.md`).
- Use the single `RequestError` and its `kind` (D105; `src/request/index.ts`).
- Abort, timeout, and retry are middleware. Retry normally covers idempotent
  requests and uses a budget of `3 + floor(requests / 10)`; `unsafe: true`
  explicitly opts non-idempotent requests in (D104, D106; `docs/request.md`).
- Use same-origin cookie credentials by default, `tenant()` for `X-Tenant-ID`,
  and bearer only in Node (D107; `docs/request.md`).
- Keep caching out of core (D108).
- Caps are raw / gzip-9 bytes, unminified with no build-only minify step:
  - Request: 5,560 / 2,030.
  - REST: 3,290 / 1,445.
  - GraphQL: 3,110 / 1,255.
  - Testing: 659 / 414 (D101 amendment; `src/tests/request/size.test.ts`).
- Only Tuan changes fixed caps. Bring the exact bytes to the owner rather than
  raising a cap yourself (D59).
- Add JSDoc to every public export, avoid `any`, and put tests in `src/tests`
  (`eslint-rules/exported-jsdoc.js`).
- CodeRabbit's automatic review of the current head must finish; fix or answer
  every finding. Do not post commands to trigger its review (Tuan's review
  rule, 2026-11-29; no manual triggers since 2026-12-01).

## Pointers

Capy Drive, project location: `architecture/DECISIONS.md`,
`architecture/GUIDE.md`, `architecture/STYLE.md`, and
`proposals/REQUEST-CLIENT.md`.

## Request boundaries

- Do not import Vue into the framework-free request client (D101).
- Do not import other pure-utils folders from `src/request/` (D101).
- Do not add a cache to core (D108).
- Keep the root entry independent of the request client (D101).
- Keep request adapters in their separate exported subpaths (D101).

## Worked example: add a request engine

1. Implement `Engine` from `src/request/index.ts`, including `accepts` and
   `send`; return typed `Descriptor` helpers for the targets it handles.
2. Add runtime and type coverage under `src/tests/request/`, alongside
   `index.test.ts` and `index.test-d.ts`.
3. Add its bundle entry and approved cap to `src/tests/request/size.test.ts`
   if it ships as a new entry; ask Tuan for the cap rather than setting one.
4. Update [docs/request.md](docs/request.md) in the same PR, then run the
   checks above, including the size test.
