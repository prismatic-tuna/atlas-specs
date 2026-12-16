# Contract: request client API and error model

Owner: `@atlas/pure-utils/request` (plus `/rest`, `/graphql`, `/testing`). Satisfies
R-120-3, R-120-6 and AC-120-2. The full API reference stays in
`packages/utils/pure-utils/docs/request.md`. This contract fixes only what this
feature changes or relies on.

## Composition

```ts
import { createRequest, retry, timeout } from "@atlas/pure-utils/request";
import { rest } from "@atlas/pure-utils/request/rest";

const api = createRequest()
  .useEngine(rest({ baseUrl: "/api" }))
  .use(timeout(10_000))
  .use(retry({ attempts: 3 }));
```

- `Middleware = (ctx: RequestContext, next: Next) => Promise<EngineResult>`.
- Middleware runs in registration order (outermost first). The engine is the final
  `next`.
- Built-in middleware: `headers`, `tenant`, `bearer` (Node only), `abortOn`,
  `timeout`, `log`, `retry`. REST, GraphQL and secure share this chain and this error
  model.

## Error model (changed)

```ts
export type RequestErrorKind =
  "network" | "timeout" | "http" | "parse" | "aborted" | "protocol";

export class RequestError extends Error {
  readonly kind: RequestErrorKind;
  readonly engine: string;
  readonly status?: number;
  readonly headers?: Headers;
  readonly data?: unknown;
  readonly errors?: readonly GraphQLErrorLike[];
}

export function isRequestError<K extends RequestErrorKind>(
  error: unknown,
  kind: K,
): error is RequestError & { kind: K };
```

| Removed (v1) | Replacement (v2)                 |
| ------------ | -------------------------------- |
| `"decode"`   | `"parse"`                        |
| `"graphql"`  | `"protocol"` (with `errors` set) |
| `"config"`   | `"protocol"`                     |

The guarantee: every rejection of `send()` is a `RequestError` with a kind from the set
above. See [data-model.md §1](../data-model.md#1-requesterror-r-120-3) for which kind
each failure produces.

Required test coverage (AC-120-2), in `src/tests/request/index.test.ts` and the
engine tests:

- middleware order, including `{ for }` filtering and `default: true` engine
  placement;
- at least one test per kind, asserting `kind` and `isRequestError(e, kind)`;
- abort before send, during middleware, during engine send, during the retry wait,
  and through `abortOn` (all `aborted`);
- `timeout` compared with caller abort (caller abort wins → `aborted`);
- a reused `next(ctx)` → `protocol`;
- a type test (`index.test-d.ts`) proving `RequestErrorKind` is exactly the six
  literals.

## Testing entry (R-120-6)

```ts
import { mockEngine, recordRequests } from "@atlas/pure-utils/request/testing";

mockEngine({ "GET /users": { data: [] } }); // reply table
mockEngine(async (ctx) => ({ data: ctx.target })); // handler
```

- No network and no globals. `requests` records every context the engine received.
- An unknown target in table mode → `RequestError("protocol", { engine: "mock" })`.
