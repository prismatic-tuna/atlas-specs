# Contract: secure transport (client side)

Owner of this side: `@atlas/pure-utils/request/secure`. The verifier is
`apps/api-gateway`, whose published contract is
`apps/api-gateway/docs/secure-transport.md`. This file states what the client emits;
it must stay compatible with that document (G-6). Satisfies R-120-2, R-120-4 and
AC-120-3.

## API

```ts
/** The device's public JWK and its non-extractable signing key. */
export interface DeviceKey {
  readonly publicJwk: JsonWebKey;
  readonly privateKey: CryptoKey;
}

/** Thrown when the runtime lacks Web Crypto or IndexedDB. */
export class SecureTransportUnsupportedError extends Error {
  readonly missing: "webcrypto" | "indexeddb";
}

/** Load or create the origin's P-256 device key in IndexedDB. */
export function deviceKey(): Promise<DeviceKey>;

/** Sign each REST attempt after the final URL and body are prepared. */
export function dpop(key: DeviceKey): Middleware;

/** Encrypt POST, PUT and PATCH JSON objects when used with dpop on the REST engine. */
export function encryptBody(fetcher?: typeof fetch): Middleware;
```

Typical wiring: `createRequest().useEngine(rest(...)).use(encryptBody()).use(dpop(await deviceKey()))`.
Either order of the two middlewares is valid. Signing always happens at the wire
hook, after the final URL and body exist.

## Environment (R-120-2)

| Condition                           | `deviceKey()`                                                      | Inside a request                            |
| ----------------------------------- | ------------------------------------------------------------------ | ------------------------------------------- |
| `globalThis.crypto?.subtle` missing | rejects `SecureTransportUnsupportedError { missing: "webcrypto" }` | `RequestError("protocol")`, `cause` as left |
| `globalThis.indexedDB` missing      | rejects `SecureTransportUnsupportedError { missing: "indexeddb" }` | n/a (key already loaded)                    |

Importing the module never touches these globals.

## Device key

- ECDSA P-256, `extractable: false`, stored in IndexedDB `atlas-device-key` / `keys` /
  `"device"`.
- Concurrent first calls end with one stored key, and every caller gets that key.

## DPoP header (every attempt, including retries)

`DPoP: <base64url(header)>.<base64url(payload)>.<base64url(ES256 signature)>`

- header `{ "typ": "dpop+jwt", "alg": "ES256", "jwk": { kty, crv, x, y } }`
- payload `{ htm, htu, iat, jti, bh? }`:
  - `htm`: the request method;
  - `htu`: `origin + pathname` of the final URL. **No query, no fragment**,
    matching the gateway and RFC 9449 (see research R12);
  - `iat`: seconds;
  - `jti`: a fresh UUID for every proof;
  - `bh`: base64url SHA-256 of the exact bytes sent as the body. Absent when there
    is no body.

Preconditions, checked before anything is sent: the URL parses; there is no userinfo;
the scheme is `https:`, or `http:` only on localhost/127.0.0.1/[::1]; any body is a
string and is being encrypted. A failure gives `RequestError("protocol")`. The
request also gets `redirect: "error"`.

## Body envelope

For POST, PUT and PATCH with a JSON **object** body:

```json
{
  "v": 1,
  "kid": "<opaque>",
  "B": "<wrapped AES key>",
  "iv": "<12 bytes>",
  "A": "<ciphertext+tag>"
}
```

- A fresh AES-256-GCM key and IV for every attempt. The key is wrapped with the
  gateway's RSA-OAEP-256 public key (`kty: RSA`, `alg: RSA-OAEP-256`, `use: enc`,
  3072-bit, first key of `GET {origin}/api/crypto/keys`).
- AAD `"<METHOD> <pathname> <kid>"`. Plaintext = body plus `{ ts: iat, nonce: jti }`.
- `Content-Type: application/atlas-envelope+json`.
- If no envelope can be made, nothing is sent and plaintext never leaves the client.
- `409 {"error":"unknown_kid"}` → one forced key refresh and one retry.

## Required proofs (AC-120-3, jsdom + fake-indexeddb)

| Property                                          | Test                                                                                                                                                            |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Key is non-extractable                            | `deviceKey()` result, and the reloaded result, have `privateKey.extractable === false`; `exportKey` rejects                                                     |
| Proof unique per request                          | Two identical sends give different `jti` and signature                                                                                                          |
| Proof bound to method, URL, body                  | Verify the signature with `publicJwk`; `htm`/`htu`/`bh` equal the sent method, origin+path and SHA-256 of the sent body; changing any of them changes the claim |
| Envelope opens only with the matching private key | Unwrap and decrypt with the gateway test key succeeds; with a second RSA key, or the wrong AAD, it fails                                                        |
| Unsupported environment                           | Each missing global gives the typed error above                                                                                                                 |
