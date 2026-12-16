# G4–G6 synthetic offline conformance

The existing GitHub-hosted `CI / quality` job runs the `g4-g6-offline:test` Nx
target through root `npm test`. It invokes Node's built-in test runner and has no
runtime dependencies. The prototype never collects evidence, runs a renderer,
opens a connection, or reads live state.

`validate` accepts compact JSON with two version-1 synthetic envelopes:
`assertions` (the model and mock render assertions) and `evidence` (normalized
records by gate). Each envelope carries a stable ID and a SHA-256 content digest
of its sorted-key JSON fields other than the digest itself. A digest detects
fixture changes; it does not authenticate the claims. The validator recognizes
only fictional aliases, typed fingerprint metadata, and bounded record shapes.
There are no endpoints, credentials, DER bytes, payloads, or raw log fields.

`PASS` means the synthetic records conform to the modeled requirements; `FAIL`
means a fixture contradicts them; `INCONCLUSIVE` means evidence is missing,
ambiguous, unsupported, or straddles a bound. A contradiction takes precedence
over missing evidence. Fixture ticks and bounds are not operational limits.

## Observer correlation

The optional `evidence.payload.observation` projects a single G5 or G6
retirement and successor. It adds a bounded, ordered Gateway decision trace to
the existing Auth transport and exact-RPC checks. A demand can end in a cache
hit, a coalesced fetch, or pre-dispatch circuit/admission suppression. None is
an RPC for that demand. The prototype credits one actual first dispatch and
result only when their opaque call key joins the exact successful Auth RPC on
the distinct, full, secure successor. Multiple distinct dispatches are
inconclusive in this single-candidate prototype.

Each plane declares an epoch, contiguous sequence coverage for its projected
records, and zero drops and duplicates. Gateway times are mapped into the
synthetic Auth time domain only inside an explicit continuous anchor bracket.
Elapsed times are intervals: transport age and idle, handshake duration,
old Auth close to successor accept, accept to dispatch, Gateway demand to
dispatch, and Gateway dispatch to result. Only cross-plane intervals use the
anchor's uncertainty; same-plane intervals use their local timestamps. The
contract measures a call on an already accepted successor, not a dispatch that
itself triggers connection establishment. No complete event within the
predeclared window is `INCONCLUSIVE`, with no retry or window extension.

`observer` is a synthetic verdict. Without an observation the original gate
verdicts are unchanged and `observer` is `INCONCLUSIVE`. When one is supplied,
its verdict also contributes to the combined offline verdict. `hookSupport`,
`sourceTranslation` and `runtime` are separately `INCONCLUSIVE` regardless of
fixture success.

## Source and hook limits

| Pinned assertion input                                                                                              | What the fixture actually checks                                                                                                       |
| ------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `infra/gke/install-mesh.sh` at `4aa8a1a2e6d8bf25f56c678efac68cbac3b727f7`                                           | File SHA-256 and declared Istio chart `1.32.1`; not a deployed version.                                                                |
| Istio `1.32.1`: `pilot/pkg/networking/core/cluster_traffic_policy.go`, `networking/v1alpha3/destination_rule.proto` | Mock `Tcp.MaxConnectionDuration` render targets the synthetic Gateway outbound cluster, not the Auth listener.                         |
| Istio `1.32.1`: `mesh/v1alpha1/proxy.proto`, `pilot/pkg/networking/core/connection_settings.go`                     | Mock `http_max_connection_duration` and `http_drain_timeout` assertions are separate from the synthetic Auth inbound listener binding. |
| Envoy `1.40`: HCM and HTTP/2 drain semantics                                                                        | Mock drain/GOAWAY is not transport close; a separate stream cap and both correlated endpoint closure witnesses are required.           |

The chart fixture checks the exact historical Git blob, not the PR's merge
checkout. Mock render assertions do **not** establish upstream translation,
selector support or effective configuration.

At Atlas `e00acde22ed462b818509b6104ea651474648ce6`, Gateway `TokenHandler`
(`loadJwks`, `verify`) and `AuthClient` (`getJwks`, `call`) contain the
cache/coalescing and pre-dispatch admission branches, but emit no correlated
observer records. The Auth Telemetry attachment and custom format are for
`GetMe`, not `GetJwks`; they emit no call or connection key.

Istio `1.32.1` pins proxy `b7ea0300a93b9ce64a083eb58f4074795e35ba46`
and Envoy `ff15c47777cf84374435b5631b1c1937a7e206f7`. Envoy's
`source/common/formatter/stream_info_formatter.cc` exposes `CONNECTION_ID`,
optional downstream timing points and `DOWNSTREAM_PEER_FINGERPRINT_256`.
These primitives are not a joined Auth connection observer, proof of the
local-leaf digest or full handshake mode, or a safe cross-plane call-key
propagation contract. The Auth close origin, peer terminal, GOAWAY/stream,
SDS adoption, and completeness witnesses remain unproven on the Atlas path.

Runtime acceptance still needs independently verified pinned translation and
selector binding, a reviewed `ConnectionEvidenceAdapter` that proves event
correlation, leaf provenance, timing and completeness, and evidence of an
enforceable stream cap and Auth-owned transport close. Limits and any isolated
runtime witness require separate review and approval.
