# Request client

The request client is framework-free and imported through subpaths, not the package root. Register an engine before sending a request.

## Quick start

```ts
import {
  abortOn,
  createRequest,
  retry,
  tenant,
  timeout,
} from "@atlas/pure-utils/request";
import { rest } from "@atlas/pure-utils/request/rest";

const tenantController = new AbortController();
const client = createRequest()
  .useEngine(rest())
  .use(abortOn(() => tenantController.signal))
  .use(retry({ attempts: 3 }))
  .use(timeout(5_000))
  .use(tenant(() => "tenant-1"));

const result = await client.send("GET /users/:id", {
  params: { id: "user/1" },
  query: { active: true },
});
```

Middleware runs in registration order. This order makes the timeout apply to each retry attempt, while the outer abort covers the whole request and prevents a late result after a tenant change. In an application, provide the current tenant's signal and abort it when the tenant changes; create a new controller for the next tenant.

A timeout aborts the attempt's signal and returns without waiting for downstream work to settle. A retry can overlap unfinished work if an engine, middleware or transport ignores that signal. Honor the signal in downstream code; even cooperative cancellation cannot undo work already accepted by the server.

## Engines

`rest({ baseUrl, fetch })` accepts `"METHOD /path"` targets. `baseUrl` can be a string or a function; `fetch` can be injected for tests. REST accepts `params`, `query`, `body`, `parse` (`json`, the default, `text`, `blob`, or `response`), and shared options. GET and HEAD reject a body. FormData, Blob and URLSearchParams pass through; other bodies are JSON serialized. A 204 or HEAD response has undefined data, except in `response` mode.

GraphQL uses code-generated typed documents with persisted hashes. See the [codegen example](codegen.example.md). Production sends the hash and variables, not query text. For development only, configure `persisted: false` and supply the generated hash-to-query map as `documents`. Import `persisted-documents.json` only in development so query text is not bundled into production.

```ts
import { createRequest } from "@atlas/pure-utils/request";
import { graphql } from "@atlas/pure-utils/request/graphql";
import { UserDocument } from "./gql/graphql.js";

const api = createRequest().useEngine(graphql({ url: "/graphql" }));
const user = await api.send(UserDocument, { variables: { id: "1" } });
```

The engine sets Content-Type and defaults Accept to `application/graphql-response+json, application/json` unless supplied by the caller. For an operation with no required variables, you can omit the options or the `variables` property.

## Middleware and forks

Clients are immutable: `use` and `useEngine` return new clients. The first engine whose `accepts` matches handles the target; `{ default: true }` puts an engine first. An unclaimed target fails with a `config` error. `use(middleware, { for: "rest" })` limits middleware to an engine kind.

Other built-ins include `headers`, `bearer` and `log`. `retry` defaults to one attempt, so set `attempts` to enable retries. It retries idempotent requests on network or timeout errors and HTTP 429, 502, 503 and 504, with jitter and Retry-After. Its per-client budget permits `3 + floor(requests / 10)` retries. `retry: false` disables it for a call; `unsafe: true` opts non-idempotent requests in. REST considers GET, HEAD, OPTIONS, PUT and DELETE idempotent; GraphQL only considers a single query operation idempotent.

A middleware may call `next` only once per context. For multiple attempts, call it with a fresh `ctx.fork()` for each attempt, as `retry` does. A fork copies headers and metadata, carries the existing signal and can add a signal or change the attempt number; nested metadata values are not deep-cloned.

## Errors and partial results

Failures are `RequestError`s with `kind` (`network`, `timeout`, `aborted`, `http`, `graphql`, `decode`, or `config`). `isRequestError(error, kind?)` narrows an unknown error. Depending on the failure, `status`, `headers`, `data`, `errors`, and `cause` carry details. Avoid logging sensitive response data.

GraphQL errors throw by default. Enable partial results on the engine with `graphql({ url: "/graphql", partial: true })`, on a document with `graphQLDocument(document, true)`, or per call with `partial: true`. The call overrides the document, which overrides the engine. With partial results enabled, a response containing data returns `{ data, errors }`; errors without data still throw. A decoder validates the data, not the wrapper.

## Security and validation

Both engines use `credentials: "same-origin"`: browser cookies are sent only to the same origin. Use a same-origin gateway and `tenant()` for `X-Tenant-ID`. `bearer()` is for Node callers only; do not put browser-accessible bearer tokens in client code.

The built-in engines require HTTPS for bearer requests except on HTTP loopback (`localhost`, `127.0.0.1`, and `[::1]`) for local development. Loopback is not encrypted; use development-only tokens there.

Remote data is untrusted. A REST generic such as `send<User>(...)` is an unchecked assertion, not validation. Prefer a `decode` function that checks its unknown input and returns the validated value; a thrown error becomes a `decode` error. GraphQL also accepts a decoder for returned data.

REST `:param` values are encoded as path segments: for example, `user/1` becomes `user%2F1`, so embedded `/`, `?`, and `#` cannot alter the path. Pass raw values in `params`, not pre-encoded strings. Missing parameters produce a `config` error.

### Secure REST transport

For a gateway implementing [Atlas secure transport v1](../../../../apps/api-gateway/docs/secure-transport.md), opt in on the built-in REST engine. Register `encryptBody` and `dpop` after any abort, retry, timeout, and tenant middleware:

```ts
import { createRequest, timeout } from "@atlas/pure-utils/request";
import { rest } from "@atlas/pure-utils/request/rest";
import { deviceKey, dpop, encryptBody } from "@atlas/pure-utils/request/secure";

const device = await deviceKey();
const api = createRequest()
  .useEngine(rest())
  .use(timeout(5_000))
  .use(encryptBody(), { for: "rest" })
  .use(dpop(device), { for: "rest" });
```

`deviceKey()` loads or creates an origin-local, non-extractable P-256 private key in IndexedDB. Its `publicJwk` is available for login; the middleware sends the matching proof in the `DPoP` header. Do not export or transmit the private key. Clearing site data removes the binding key, so the user will need to sign in again.

The middleware signs the final method and absolute URL without query or fragment. Bodyless requests get a proof without `bh` and do not fetch encryption keys. Bodies must be JSON objects on POST, PUT, or PATCH; the middleware sets the envelope content type and signs a hash of the exact serialized ciphertext envelope. The gateway key is fetched without credentials from `/api/crypto/keys` on the REST origin. The first key is used for new envelopes and cached for the discovery response's freshness window. An HTTP 409 with `{ "error": "unknown_kid" }` causes one uncached refetch and one retry with a fresh envelope and proof, including for non-idempotent requests. This retry is independent of the general retry policy; the gateway must return this error before processing the payload.

Use the same-origin HTTPS gateway and keep sensitive data out of URLs and query strings. Secure requests do not follow redirects. HTTP loopback is for development only. Outside a browser, supply an absolute REST base URL and a WebCrypto P-256 `DeviceKey` if IndexedDB isn't available. Use `encryptBody(fetcher)` to inject fetch for key discovery in tests. Device binding does not protect against scripts running in the live page; CSP and XSS defenses still apply.

## Writing an engine

An engine implements `Engine`: a unique `kind`, `accepts(target)`, and `send(ctx)` returning `{ data, status?, headers?, errors? }`. Optionally implement `idempotent(target)` for retry decisions. Provide a helper returning `Descriptor<Result, Options>` so `send` infers the result and options. Engines should honor the context's signal and headers, validate their input and normalize failures as `RequestError`. The engine contract follows semver; streaming is not part of this client.

```ts
import { createRequest, RequestError } from "@atlas/pure-utils/request";
import type { Descriptor, Engine } from "@atlas/pure-utils/request";

interface EchoTarget extends Descriptor<string, { prefix: string }> {
  readonly kind: "echo";
  readonly value: string;
}
const echo = (value: string): EchoTarget => ({ kind: "echo", value });
const engine: Engine = {
  kind: "echo",
  accepts: (target) =>
    typeof target === "object" &&
    target !== null &&
    "kind" in target &&
    target.kind === "echo",
  async send(ctx) {
    const target = ctx.target as EchoTarget;
    if (typeof ctx.options.prefix !== "string")
      throw new RequestError("config", { engine: "echo" });
    return { data: ctx.options.prefix + target.value };
  },
};
const value = await createRequest()
  .useEngine(engine)
  .send(echo("world"), { prefix: "hello " });
```
