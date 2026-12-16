# Access-token and JWKS contract

AuthService owns this format (G-6). Services that receive these tokens validate
them against AuthService's JWKS. How the JWKS is distributed belongs to the
later network contract. This feature exposes it through `AccessTokens.Jwks()`.

## JWT

| Part    | Field        | Value / rule                                                                                                              |
| ------- | ------------ | ------------------------------------------------------------------------------------------------------------------------- |
| header  | `alg`        | `RS256` (RSA-3072, PKCS#1 v1.5, SHA-256)                                                                                  |
| header  | `kid`        | RFC 7638 thumbprint of the signing key (base64url)                                                                        |
| header  | `typ`        | `JWT`                                                                                                                     |
| payload | `iss`        | `atlas-auth`                                                                                                              |
| payload | `aud`        | **exactly one** of `auth-service`, `atlas-feature-flag-service` (R-210-6, D-210-3). Serialised as a string, not an array. |
| payload | `sub`        | Account id                                                                                                                |
| payload | `tenantId`   | Tenant of the selected membership                                                                                         |
| payload | `roles`      | Roles of that membership (array)                                                                                          |
| payload | `cnf.jkt`    | Device thumbprint the token is bound to (D-210-1)                                                                         |
| payload | `jti`        | Random 128-bit hex                                                                                                        |
| payload | `iat`, `nbf` | Issue time (whole seconds)                                                                                                |
| payload | `exp`        | `iat + 600` (ten minutes)                                                                                                 |

## Validation rules (`AccessTokens.Validate(token, expectedAudience)`)

A token is valid only if **all** of these hold. Otherwise the result is
`Rejected`.

1. `alg` is `RS256`, and `kid` names a key in the JWKS **at validation time**.
2. The signature verifies with that key.
3. `iss` is `atlas-auth`.
4. The audience set is exactly `{expectedAudience}`. A token with two
   audiences, or with the other audience, is rejected.
5. `nbf ≤ now < exp`, with zero clock skew.
6. `sub`, `tenantId` and `cnf.jkt` are present and non-empty.

Callers that hold a device proof MUST also check that the proof's `jkt` equals
`cnf.jkt`. That is the network layer's job and is out of scope here.

## JWKS

```json
{
  "keys": [
    {
      "kty": "RSA",
      "kid": "<current>",
      "use": "sig",
      "alg": "RS256",
      "n": "…",
      "e": "AQAB"
    },
    {
      "kty": "RSA",
      "kid": "<previous>",
      "use": "sig",
      "alg": "RS256",
      "n": "…",
      "e": "AQAB"
    }
  ]
}
```

- The current key is always listed.
- The previous key is listed only while `now < Signing__PreviousUntil`, which
  is at most ten minutes after startup (R-210-7). After that it disappears, and
  tokens signed with it stop validating. Their own 10-minute lifetime has
  ended by then anyway, because a key is retired only after a restart.
- Private parameters (`d`, `p`, `q`, …) are never emitted.

## Rotation procedure (Development)

1. Generate a new RSA-3072 PEM outside the repository.
2. Restart with `Signing__CurrentPemPath=<new>`,
   `Signing__PreviousPemPath=<old>` (public PEM is enough) and
   `Signing__PreviousUntil=<startup + ≤ 10 min>`.
3. Tokens signed with the old key keep validating until `PreviousUntil`.
