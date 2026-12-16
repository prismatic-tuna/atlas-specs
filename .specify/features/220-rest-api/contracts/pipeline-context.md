# Pipeline context contract (consumed)

The routes run only behind the gateway's request security pipeline (device
proof, origin/CSRF, envelope decryption), which is **not** built here. This
file states exactly what the routes consume, so the coupling is one adapter:
`src/auth/context.ts`.

```ts
/** What the pipeline exposes for a request that passed every check. */
export interface VerifiedContext {
  /** RFC 7638 SHA-256 thumbprint (base64url) of the device public key. */
  readonly jkt: string;
  /** Decrypted body (parsed JSON) for requests with a body; undefined otherwise. */
  readonly body: unknown;
}

/** Throws ApiError('internal_error') when the pipeline did not run. */
export function verifiedContext(request: FastifyRequest): VerifiedContext;

/** Called at plugin registration; throws if the pipeline is not registered in scope. */
export function assertPipelinePresent(app: FastifyInstance): void;
```

Assumed shape: the pipeline sets `request.atlas = { jkt, body }` and
decorates the instance with `hasRequestSecurityPipeline`. If the pipeline
uses other names, only `context.ts` changes.

Rules:

- The routes never read `request.body` or the raw `DPoP` header directly.
- `jkt` must be a 43-character base64url string; anything else → 500
  `internal_error` (the pipeline broke its contract — fail closed).
- Routes do not need, and do not receive, the device JWK or the proof
  (open item O-2).
- In tests, `src/auth/testing/pipeline-stub.ts` plays the pipeline: it sets the
  context from test-controlled values and records that it ran, so a test can
  assert no route handler runs without it (R-220-2).
