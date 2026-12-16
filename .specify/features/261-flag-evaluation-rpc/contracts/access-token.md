# Access-token contract (consumer side)

AuthService owns the token format and the JWKS (G-6). This file states only
what this service **accepts**. Claim-level rules are in
[../data-model.md](../data-model.md#accesstokenclaims-validated-jwt).

## Header (R-261-1)

```text
authorization: Bearer <compact JWS>
```

- Exactly one `authorization` entry. Zero, two or more → `INVALID_TOKEN`.
- Scheme `Bearer` (case-insensitive), one space, a token of 1–8 192
  characters with no spaces and three base64url segments.
- A malformed header never triggers a `GetJwks` call.

## Key set (R-261-2, D-261-1)

- Fetched with `AuthService.GetJwks` on **every** call, deadline now + 2 s,
  bound to the caller's cancellation token, no retry.
- `jwks_json` must parse as a JWKS. Keep keys with `kty = RSA`, `use = sig`,
  `alg = RS256`, non-empty `kid`, `n`, `e`; drop the rest.
- RPC failure of any kind → `TRANSPORT_UNAVAILABLE`. Unparseable set or no
  usable key → `DEPENDENCY_UNAVAILABLE`.

## Token (R-261-3)

A token is accepted only if **all** hold:

1. `alg = RS256`; `kid` names a kept key; the signature verifies.
2. `iss = atlas-auth`.
3. The audience list is exactly `["atlas-feature-flag-service"]`.
4. `exp` present, `now < exp`, zero clock skew; `nbf` (if present) `≤ now`.
5. `iat` present, `iat ≤ now`, `exp − iat ≤ 600 s`.
6. `sub` 1–128 characters; `tenantId` valid; `roles` an array of non-empty strings.

## Status mapping

| Condition                                                                                                                                       | Status           |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| Signature verified, audience wrong (including two audiences or the `auth-service` audience)                                                     | `WRONG_AUDIENCE` |
| Signature verified, `exp ≤ now`                                                                                                                 | `EXPIRED_TOKEN`  |
| Bad signature, unknown `kid`, wrong `alg`, wrong issuer, missing/future `iat`, lifetime > 600 s, bad `sub`/`tenantId`/`roles`, unreadable token | `INVALID_TOKEN`  |

A token with a bad signature is always `INVALID_TOKEN`, whatever else is
wrong with it (research R-4).
