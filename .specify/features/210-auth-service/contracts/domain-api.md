# Domain API contract (internal)

This is the in-process C# surface that the later network layer will call. All
types are `internal` to `Atlas.AuthService`, with `InternalsVisibleTo`
`Atlas.AuthService.Tests`. Every async member takes a `CancellationToken`
(omitted below). Results use `AuthResult` / `AuthResult<T>` with an
`AuthStatus` (see [../data-model.md](../data-model.md#authstatus-domain-result)).
No member throws for an expected failure. Unexpected exceptions propagate, and
the host treats them as `Unavailable`.

## Passwords.cs

| Member                                                                       | Result                                                               | Notes                                                                                                                           |
| ---------------------------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `Passwords.Hash(string password)`                                            | `PasswordHash`                                                       | Argon2id m = 64 MiB, t = 3, p = 4, 16-byte salt. Throws `ArgumentException` for an empty password or one over 1 024 characters. |
| `Passwords.VerifyAsync(string password, PasswordHash? hash)`                 | `AuthStatus` (`Ok` / `Rejected` / `Unavailable`)                     | A `null` hash verifies against the dummy. Runs through `HashLimiter` (2 concurrent, 5 s wait).                                  |
| `LoginThrottle.IsLocked(string email, string ip)`                            | bool                                                                 | Lazy expiry                                                                                                                     |
| `LoginThrottle.Failure(string email, string ip)` / `Success(string email)`   | void                                                                 | Bounded at 10 000 entries, evicting the oldest                                                                                  |
| `CredentialCheck.CheckAsync(string email, string password, string sourceIp)` | `AuthResult<Account>` (`Ok` / `Rejected` / `Locked` / `Unavailable`) | Order: lock check → lookup → verify → record (research R-3)                                                                     |

## Devices.cs

| Member                                                              | Result                                           | Notes                                                                                    |
| ------------------------------------------------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| `DeviceKey.TryParse(string jwk, out DeviceKey key)`                 | bool                                             | Public P-256 only; computes `Jkt`                                                        |
| `DeviceProofs.Verify(string jwk, string proof, ProofTarget target)` | `AuthResult<VerifiedDevice>` (`Ok` / `Rejected`) | Signature, key match, freshness ±30 s, `htm`/`htu`                                       |
| `DeviceStore.AcceptAsync(string userId, VerifiedDevice proof)`      | `AuthResult` (`Ok` / `Rejected` / `Unavailable`) | Replay reservation, then register or refresh the device. A revoked device is `Rejected`. |
| `DeviceStore.IsActiveAsync(string userId, string jkt)`              | `AuthResult<bool>`                               | `NotFound` → `false`                                                                     |
| `DeviceStore.ListAsync(string userId)`                              | `AuthResult<IReadOnlyList<DeviceRegistration>>`  | —                                                                                        |
| `DeviceStore.RevokeAsync(string userId, string jkt)`                | `AuthResult` (`Ok` / `NotFound` / `Unavailable`) | Retries on conflict. Also calls `RefreshTokenStore.RevokeDeviceAsync`.                   |

## RefreshTokens.cs

| Member                                                           | Result                                                                            | Notes                                                                                                  |
| ---------------------------------------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `RefreshTokenStore.IssueAsync(string userId, string deviceJkt)`  | `AuthResult<IssuedRefreshToken>`                                                  | `ExpiresAt = now + 7 d`                                                                                |
| `RefreshTokenStore.RotateAsync(string token, string deviceJkt)`  | `AuthResult<IssuedRefreshToken>` (`Ok` / `Rejected` / `Conflict` / `Unavailable`) | `deviceJkt` must equal the bound device. Reuse → family revoked + `Rejected`. The expiry is unchanged. |
| `RefreshTokenStore.ReadAsync(string token)`                      | `AuthResult<RefreshSession>`                                                      | Read-only check, used before minting access tokens                                                     |
| `RefreshTokenStore.RevokeAsync(string token)`                    | `AuthResult`                                                                      | Logout. Idempotent. An unknown token returns `Ok`.                                                     |
| `RefreshTokenStore.RevokeDeviceAsync(string userId, string jkt)` | `AuthResult`                                                                      | Revokes every active family bound to the device                                                        |

## SigningKeys.cs

| Member                                                                                     | Result                                | Notes                                                                     |
| ------------------------------------------------------------------------------------------ | ------------------------------------- | ------------------------------------------------------------------------- |
| `IKeyProvider.Sign(SecurityTokenDescriptor)`                                               | string                                | Always the current key                                                    |
| `IKeyProvider.PublicKeys()`                                                                | `IReadOnlyList<JsonWebKey>`           | Current, plus previous before retirement                                  |
| `AccessTokens.Issue(RefreshSession session, TenantMembership membership, string audience)` | `IssuedAccessToken(Value, ExpiresAt)` | Throws `ArgumentException` for an audience outside the two allowed values |
| `AccessTokens.ValidateAsync(string token, string expectedAudience)`                        | `AuthResult<AccessIdentity>`          | See [access-token.md](access-token.md)                                    |
| `AccessTokens.Jwks()`                                                                      | string (JSON)                         | —                                                                         |

## Memberships.cs

| Member                                                       | Result                                                                                     | Notes                                                                             |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| `MembershipReader.ListAsync(string userId)`                  | `AuthResult<IReadOnlyList<TenantMembership>>` (`Ok` / `ResourceExhausted` / `Unavailable`) | Fresh read. `NotFound` → empty `Ok`. More than 100 entries → `ResourceExhausted`. |
| `MembershipReader.FindAsync(string userId, string tenantId)` | `AuthResult<TenantMembership>` (`Ok` / `NotFound` / `ResourceExhausted` / `Unavailable`)   | Built on `ListAsync`, so the same limits apply                                    |

## Stores.cs / AuthFence.cs

| Member                                                                                | Result                               | Notes                              |
| ------------------------------------------------------------------------------------- | ------------------------------------ | ---------------------------------- |
| `UserStore.FindByEmailAsync` / `FindByIdAsync` / `TryAddAsync`                        | `AuthResult<Account>` / `AuthResult` | `DuplicateKey` → `Conflict`        |
| `AuthStatusMap.From(DataStatus)`                                                      | `AuthStatus`                         | research R-4                       |
| `AuthStoreVersion.CheckAsync(IRepository<AuthStoreVersion>)`                          | throws on mismatch or unavailable    | startup only                       |
| `AuthFence.ReplaceAsync<T>(T doc, long version)` / `CommitAsync(Action<IUnitOfWork>)` | `DataResult`                         | Commits together with a marker CAS |
