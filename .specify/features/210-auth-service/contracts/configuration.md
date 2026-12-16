# Configuration contract: environment variables and startup refusals

`Program.cs` reads these once at startup. Any refusal writes one line to
stderr and exits non-zero. The message names the setting and a fixed reason,
and never echoes a value (G-2, G-3).

ASP.NET Core maps `__` to `:`. For example, `Signing__CurrentPemPath` is read as
`Signing:CurrentPemPath`.

## Startup order

1. **Environment guard** (R-210-9). If `ASPNETCORE_ENVIRONMENT` is not
   `Development`, exit with code 2 and print:
   `AuthService refuses to start in '<env>': only Development is supported until a mutual-TLS production mode exists.`
   This includes when the variable is unset, because ASP.NET then defaults to
   `Production`. Nothing below runs.
2. Data registration: `AddAtlasPlatformData(configuration, typeof(MembershipDoc))`.
   The provider must be `Memory` or `Mongo`.
3. Mongo only: `MongoDatabaseRegistry.InitializeAsync` creates the indexes.
4. Store-version check (`auth_store_version/auth` must be `1`).
5. Signing keys are loaded and validated.
6. Password hasher warm-up (the dummy hash).
7. Development seed, when `DevSeed__Password` is set.
8. Listen on `127.0.0.1:5001` (HTTP/1.1) and map `GET /healthz`.

## Variables

| Variable                        | Type / format                                            | Default                                        | Refusal when                                                                                                          |
| ------------------------------- | -------------------------------------------------------- | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `ASPNETCORE_ENVIRONMENT`        | string                                                   | ASP.NET default (`Production`)                 | It is anything other than `Development`                                                                               |
| `ATLAS_DATA__PROVIDER`          | `Memory` \| `Mongo`                                      | `Memory` (Development only, from `Atlas.Data`) | Any other value                                                                                                       |
| `MONGODB_URI`                   | Mongo URI to a replica set                               | —                                              | Provider is `Mongo` and the URI is missing or unreachable at index initialisation                                     |
| `ATLAS_DATA__PLATFORM_DATABASE` | database name                                            | `Atlas.Data` default                           | —                                                                                                                     |
| `Signing__CurrentPemPath`       | absolute path to a private RSA-3072 PEM outside the repo | unset: key generated in memory at startup      | File unreadable, key not 3072-bit, or no private part                                                                 |
| `Signing__PreviousPemPath`      | absolute path to an RSA-3072 PEM (public is enough)      | unset                                          | Set without `Signing__PreviousUntil`, unreadable, or not 3072-bit                                                     |
| `Signing__PreviousUntil`        | ISO-8601 UTC timestamp                                   | unset                                          | Set without `Signing__PreviousPemPath`, or later than startup + 10 min. A past value silently drops the previous key. |
| `DevSeed__Password`             | string, 12–1 024 characters                              | unset: no seed                                 | Length out of range (the message never includes the value)                                                            |

There is no variable for the listen address. It is fixed to loopback until a
production transport exists.

## Test-only variable

| Variable               | Use                                                                                                                                                                                                                                            |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ATLAS_TEST_MONGO_URL` | URI of a **disposable** Mongo replica set. When it is set, the Mongo half of the storage suites runs. When it is unset, those tests skip, and in CI the zero-skip guard turns any skip into a failure (AC-210-2). `Program.cs` never reads it. |

## `.env.example`

Committed with each variable name above and empty values only (G-2). Real
`.env` files, `*.pem` and `.keys/` are git-ignored in
`apps/atlas-services/auth-service/.gitignore`.
