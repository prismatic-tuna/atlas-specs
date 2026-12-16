# Contract: HTTP surface

Owner: `apps/atlas-services/api-gateway` (G-6). Consumer:
`@atlas/pure-utils/request/secure`.

## `GET /api/crypto/keys` (exempt from the transport pipeline, R-225-1)

Request: no credentials, no `DPoP`, no body.

Response `200`:

```http
Content-Type: application/json
Cache-Control: public, max-age=300
```

```json
{
  "keys": [
    {
      "kid": "<current>",
      "kty": "RSA",
      "alg": "RSA-OAEP-256",
      "use": "enc",
      "n": "<3072-bit modulus>",
      "e": "AQAB"
    },
    {
      "kid": "<previous>",
      "kty": "RSA",
      "alg": "RSA-OAEP-256",
      "use": "enc",
      "n": "…",
      "e": "AQAB"
    }
  ]
}
```

- `keys[0]` is always the current key. The previous key is listed only
  while it hasn't been retired.
- The response never contains private members (`d`, `p`, `q`, `dp`, `dq`,
  `qi`).
- Other methods on this path follow Fastify's default 404/405 handling.

## Every other `/api/*` route (R-225-2 to R-225-5)

Required request headers:

| Header            | When                     | Value                                                       |
| ----------------- | ------------------------ | ----------------------------------------------------------- |
| `DPoP`            | always                   | compact JWS, see [wire-protocol.md](wire-protocol.md#proof) |
| `Origin`          | POST, PUT, PATCH, DELETE | exactly one of `AUTH_ALLOWED_ORIGINS`                       |
| `X-Atlas-Request` | POST, PUT, PATCH, DELETE | `1`                                                         |
| `Content-Type`    | when there is a body     | `application/atlas-envelope+json`                           |

Body: absent, or an envelope (POST, PUT and PATCH only). See
[wire-protocol.md](wire-protocol.md#envelope).

Failures: [errors.md](errors.md).

## Route-facing contract (R-225-5)

```ts
declare module "fastify" {
  interface FastifyRequest {
    /** Set by the transport pipeline before any /api handler runs. */
    readonly secure: Readonly<{
      jkt: string;
      body: Readonly<Record<string, unknown>> | undefined;
    }>;
  }
}
```

Routes must read `request.secure` only. `request.body` is `undefined` inside
the `/api` scope.
