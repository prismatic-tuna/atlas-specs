# Contract: AuthService transport and production mode

Files: `apps/atlas-services/auth-service/src/auth-service/Program.cs`,
`apps/atlas-services/auth-service/src/auth-service/MeshTransport.cs`.
Options: data-model.md `AuthTransportOptions`.

## Configuration

| Key (env form)                     | Values                                  |
| ---------------------------------- | --------------------------------------- |
| `ASPNETCORE_ENVIRONMENT`           | `Development` or `Production`           |
| `AuthTransport__Mode`              | `Loopback` (Development only) or `Mesh` |
| `AuthTransport__AllowedPeers__<n>` | SPIFFE URIs                             |

## Startup (fail closed, before the host starts)

| Environment | Mode                                                                       | Result                                                                         |
| ----------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Development | unset or `Loopback`                                                        | Starts as today                                                                |
| Development | `Mesh` with ≥ 1 valid peer                                                 | Starts; interceptor on                                                         |
| Production  | `Mesh` with ≥ 1 valid peer, no `DevSeed:Password`, loopback-only listeners | Starts; interceptor on                                                         |
| Production  | anything else                                                              | `InvalidOperationException` naming the missing or invalid key, never its value |
| any other   | any                                                                        | `InvalidOperationException` (unchanged rule)                                   |
| any         | invalid `Mode`, or a peer not matching the SPIFFE pattern                  | `InvalidOperationException`                                                    |

The Kestrel listener stays `ListenLocalhost(5001)` with HTTP/2 only.

## Per-call rule (Mode `Mesh`)

A gRPC server interceptor runs before every AuthService handler:

- Reads `x-forwarded-client-cert`; takes the last comma-separated element and
  its `URI=` value (quoted or bare).
- Missing header, no `URI=`, or a URI not in `AllowedPeers` →
  `RpcException(StatusCode.PermissionDenied, "peer not allowed")`; the
  handler is not called; the log names the RPC, never the header.
- Otherwise the call proceeds unchanged; JWT checks inside handlers are
  unchanged (so `GetMe` without a token still returns `Unauthenticated`).
- `/healthz` is outside gRPC and is not affected.

## Tests (`tests/auth-service-tests/MeshTransportTests.cs`)

Each startup row above, plus: allowed peer passes; wrong URI, missing
header, malformed header → `PermissionDenied`; header with several elements
uses the last; `Loopback` mode ignores the header.
