# AuthService client interface

Defined by the gateway in `src/auth/auth-service.ts` (open item O-1). The
routes depend only on this interface; the network implementation is out of
scope. Tests use `src/auth/testing/auth-service-double.ts`. Entities:
[data-model.md](../data-model.md).

```ts
export interface ClientInfo {
  readonly ip: string;
  readonly userAgent: string;
}

export interface TokenGrant {
  readonly accessToken: string;
  readonly accessExpiresAt: number; // epoch ms
}

export interface RefreshGrant extends TokenGrant {
  readonly refreshToken: string;
  readonly refreshExpiresAt: number; // epoch ms
}

export interface LoginResult extends RefreshGrant {
  readonly user: User;
  readonly memberships: readonly Membership[];
  readonly defaultTenantId: string | null;
}

export interface Account {
  readonly user: User;
  readonly roles: readonly string[];
  readonly permissions: readonly string[];
}

export interface AuthServiceClient {
  login(input: {
    email: string;
    password: string;
    jkt: string;
    client: ClientInfo;
  }): Promise<LoginResult>;
  /** Rotates the refresh token. Not retried automatically. */
  refresh(input: { refreshToken: string; jkt: string }): Promise<RefreshGrant>;
  /** Exchanges a user access token for a tenant-scoped one. */
  exchangeToken(input: {
    accessToken: string;
    tenantId: string;
    jkt: string;
  }): Promise<TokenGrant>;
  /** Live membership list; fails rather than truncating. */
  listMemberships(input: {
    accessToken: string;
    jkt: string;
  }): Promise<readonly Membership[]>;
  /** Verified account for a tenant-scoped token. */
  getAccount(input: {
    accessToken: string;
    tenantId: string;
  }): Promise<Account>;
  /** Revokes the refresh-token family. Idempotent upstream. */
  logout(input: { refreshToken: string }): Promise<void>;
}

export type AuthServiceErrorKind =
  | "invalid_credentials"
  | "unauthenticated"
  | "permission_denied"
  | "locked"
  | "invalid_argument"
  | "resource_exhausted"
  | "unavailable"
  | "deadline"
  | "internal"
  | "unknown";

export class AuthServiceError extends Error {
  readonly kind: AuthServiceErrorKind; // message never contains tokens or credentials
}
```

Any non-`AuthServiceError` rejection from a client method is treated as
`unknown`. Mapping to REST: [errors.md](./errors.md).

## Test double requirements

`createAuthServiceDouble({ clock })` returns the interface plus test controls:

| Control                                                                          | Behaviour                                                                                                                                                                                                                           |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `addUser({ email, password, memberships, defaultTenantId, roles, permissions })` | registers an account; password generated per test run                                                                                                                                                                               |
| Refresh families                                                                 | each login starts a family with `refreshExpiresAt = now + 7 d`; `refresh` returns a new token and marks the old one used; presenting a used token revokes the family and returns `unauthenticated`; `reuseDetected` counter exposed |
| `failNext(method, kind, { afterSideEffect? })`                                   | next call rejects with `AuthServiceError(kind)`; with `afterSideEffect` the refresh rotates first, then fails (simulates an ambiguous outcome)                                                                                      |
| `delay(method, ms)`                                                              | holds calls to exercise concurrency                                                                                                                                                                                                 |
| `calls`                                                                          | per-method call log (arguments with tokens replaced by ids)                                                                                                                                                                         |
| `setMemberships(userId, list)`                                                   | changes live memberships                                                                                                                                                                                                            |
| `revoked`                                                                        | set of revoked families (for logout assertions)                                                                                                                                                                                     |
