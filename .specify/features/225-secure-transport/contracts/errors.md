# Contract: Rejections (R-225-6)

Shape, always:

```json
{ "error": { "code": "<code>", "message": "<fixed text for that code>" } }
```

The message is a constant per code. It never contains input values, kids,
claim values or crypto error text. Checks run in pipeline order, and the
first failure wins.

| Code                    | Status | Raised when                                                                                 | AC-225-1 case       |
| ----------------------- | ------ | ------------------------------------------------------------------------------------------- | ------------------- |
| `origin_not_allowed`    | 403    | state-changing request with a missing `Origin`, `null`, or one not in the allowed list      | bad origin          |
| `csrf_header_missing`   | 403    | state-changing request without `X-Atlas-Request: 1`                                         | missing CSRF header |
| `proof_missing`         | 401    | no `DPoP` header, or more than one                                                          | missing proof       |
| `proof_invalid`         | 401    | malformed JWS, wrong `typ`/`alg`, bad or private `jwk`, bad signature, missing claims       | —                   |
| `proof_method_mismatch` | 401    | `htm` ≠ request method                                                                      | —                   |
| `proof_url_mismatch`    | 401    | `htu` ≠ allowed origin + request path                                                       | wrong URL           |
| `proof_expired`         | 401    | `iat` outside ±60 s                                                                         | —                   |
| `proof_body_mismatch`   | 401    | `bh` ≠ hash of raw body, or `bh` present/absent the wrong way                               | wrong body hash     |
| `proof_replayed`        | 401    | `jti` already claimed for this `jkt`                                                        | reused proof        |
| `envelope_required`     | 415    | body without the envelope content type (plaintext) or on a method other than POST/PUT/PATCH | plaintext body      |
| `unknown_kid`           | 409    | envelope `kid` is neither current nor previous                                              | wrong key           |
| `envelope_invalid`      | 400    | malformed envelope, unwrap or decrypt failure, non-object payload, `ts`/`nonce` mismatch    | —                   |
| `envelope_too_large`    | 413    | raw body over 64 KiB                                                                        | —                   |
| `transport_unavailable` | 503    | replay store unreachable (fail closed)                                                      | —                   |

The `401` responses do not set `WWW-Authenticate: DPoP error=…`. That header
would reveal more detail than the code (R-225-6).

⚠ `unknown_kid` in this shape doesn't trigger the shipped client's
retry-on-rotation path. See [research R6](../research.md#r6-rotation-and-unknown_kid).
