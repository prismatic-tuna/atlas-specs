# Stored-documents contract

All collections are `Scope.Platform`, accessed through `IRepository<T>` from
`Atlas.Data`, and versioned for optimistic concurrency. Field definitions and
state rules are in [../data-model.md](../data-model.md).

## Owned by AuthService (G-6)

Other projects MUST NOT read or write these collections directly. They consume
AuthService's future network contract instead.

| Collection           | Entity             | Key                                 | Indexes                                               | Writers                                         |
| -------------------- | ------------------ | ----------------------------------- | ----------------------------------------------------- | ----------------------------------------------- |
| `users`              | `Account`          | `Id`                                | `[Unique] EmailKey`                                   | dev seed (this feature); account creation later |
| `devices`            | `DeviceDoc`        | `<userId>:<jkt>`                    | — (lookups by key; list by `UserId` uses `FindAsync`) | `DeviceStore`                                   |
| `device_proofs`      | `DeviceProofDoc`   | `jkt`                               | `[DueIndex] ExpiresAt`                                | `DeviceStore` (replay reservations)             |
| `refresh_families`   | `RefreshFamilyDoc` | family id (hex SHA-256 of 16 bytes) | `[DueIndex] ExpiresAt`                                | `RefreshTokenStore` through `AuthFence`         |
| `auth_store_version` | `AuthStoreVersion` | `auth`                              | —                                                     | startup check; fence CAS                        |

## Read through a shared contract

| Collection    | Entity                                  | Owner of the shape                    | AuthService access                                                            |
| ------------- | --------------------------------------- | ------------------------------------- | ----------------------------------------------------------------------------- |
| `memberships` | `Atlas.Auth.Contracts.V1.MembershipDoc` | `Atlas.Auth.Contracts` (transitional) | Read per request by `MembershipReader`. Written only by the Development seed. |

The JSON shape of `memberships` MUST stay byte-compatible with
`{"Id":"…","Memberships":[{"TenantId":"…","Roles":[…],"Permissions":[…]}]}`.
A test serialises a read document and compares it with this literal.

## Secrets never stored

- Raw refresh tokens: only SHA-256 hashes are stored.
- Plain passwords: only Argon2id hashes are stored.
- Signing private keys: in memory only. Mongo does not persist keys or lockout
  counters.

## Store-version rule

`auth_store_version/auth.Version` is `1`. Startup fails if it is different or
unreadable. Rotation and revocation of refresh families commit in one unit of
work together with a compare-and-swap of this marker (research R-8). Changing
any shape above requires a new version and a migration design.

## Index creation

On Mongo, `MongoDatabaseRegistry.InitializeAsync` creates the indexes at
startup before the store-version check. The service never creates indexes at
request time. On Memory, the indexes are enforced in-process.
