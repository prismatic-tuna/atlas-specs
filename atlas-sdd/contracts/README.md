# Compatibility fixtures

These are comparison inputs for a change to Atlas. They describe earlier interfaces. The capability requirements define the intended behavior. Keep a difference visible until its consumer test passes and the owner accepts the migration.

| Fixture | Scope | How to use it |
| --- | --- | --- |
| [OpenAPI 3.1](openapi.yaml) | 12 gateway method/path pairs on 10 paths, observed at `a5450f3` | Compare operations, statuses, schemas, proof requirements and cache headers. The reference predates readiness and structured errors. |
| [Auth v1](auth.proto) | 13 unary methods including Development registration | Compare field numbers, message types, service names and call permissions. MintMembershipToken returns ExchangeTokenResponse. Presence in a descriptor grants no caller access. |
| [Flags and config v1](featureflag.proto) | Evaluate, GetRevision, GetConfig and GetPublishedLogo across two services | Exercise transport errors separately from application status. Neither service publishes a mutation RPC. |
| [Stored entities](entities.csv) | 12 platform and 3 tenant records from the static review | Compare scope, ID, write policy and declared indexes against both providers. Source paths and lines belong to the application snapshot. |

The descriptors come from the imported monorepo snapshot. Recheck them against the target application revision before generating clients. Preserve their package names under the application's versioned proto paths. The unhosted placeholder Ping has no fixture here. Consumer discovery remains a removal condition.

## Cases a schema cannot express

- Gateway health returns JSON status ok. Yoga owns GET, POST and OPTIONS handling for `/graphql`. Its only observed query field is `health: String!`. Do not infer a general business API from this transport. Auth has its own ASP.NET health endpoint.
- Login accepts only email (1–254 characters) and password (1–1024) plus transport time and nonce inside the encrypted envelope. Verify exact transmitted bytes. Invalid envelope, unknown key, saturated decryption and unavailable keys use 400, 409, 429 and 503 respectively. An encryption JWK cannot verify an access token.
- Test session absence, wrong binding, stale version, device revocation and expiry independently. A valid cookie alone cannot authorize a tenant read. A conditional config request must reauthorize before 304. Test weak, strong and wildcard validators and an empty response body.
- The observed error payload uses a string under `error`. The target uses an object with code and message. Record consumer support and agree cutover or versioning before changing the boundary. Never guess that both shapes work.
- A tenant settings key such as `flags` identifies a record only within its admitted tenant database. The registry version fences mutations. Mongo updates the registry and all 16 local fence stripes together. Reject stale epochs in the same transaction as the write. Test tenant isolation even when document IDs coincide.
- The observed refresh logout intents belong to Auth. Persistent gateway revocation work has separate ownership. A design for its storage, protected payload, capacity and key rotation must precede rollout. The entity inventory does not assert that such a queue exists.
