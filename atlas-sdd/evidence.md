# Evidence and regression map

Use this map to find prior tests, then re-run the relevant scenarios against the revision being reviewed. A test location is a starting point. It does not prove that the current implementation satisfies a rule.

For file-by-file provenance, rule changes and unresolved review findings, use the [consolidation review](review/README.md).

## Provenance

The [previous documentation tree](https://github.com/prismatic-tuna/atlas-specs/tree/f1012942581b86bbce4704dfa8528166e99abad8) contains the original evidence, plans, images and alternative designs. It was collected from [atlas-monorepo at ee5f804](https://github.com/prismatic-tuna/atlas-monorepo/tree/ee5f80433abf3c1a4f13f65569a9a7c1af1c2aba). The static product review inside that collection used [a5450f3](https://github.com/prismatic-tuna/atlas-monorepo/tree/a5450f3765ec9b7ad77e46a852a12a47a42aa769). These revisions serve different purposes.

| Input | Treatment in this SDD |
| --- | --- |
| Numbered drafts, capability rules and refinement cases | One owner for each feature group. Retain rule and acceptance IDs, including leading zeroes. The group 100 numbering gap is intentional. |
| Feature plans, analysis, tasks and contract notes | Use as design constraints and test inputs. A checked task is insufficient evidence of shipping. Reconstruct 215 from the [surviving records](https://github.com/prismatic-tuna/atlas-specs/tree/f1012942581b86bbce4704dfa8528166e99abad8/.specify/features/215-gke-service-deploy) pending confirmation. |
| Domain review and seven observed capability files | Preserve 27 external behaviors as examples under their target owners. The static review cited 39 of 394 source files directly. It did not certify runtime behavior. |
| Modernization proposal | Assign the nine checks to runtime profiles, gateway recovery, operator reconciliation and governance. Treat rollout as pending. |
| App guides, packages, visual boards, Storybook, operator procedures and reports | Carry observable outcomes into capability tests. Preserve source-specific screenshots, one-off run histories and procedural detail in the prior revision. The [contract fixtures](contracts/README.md) enable comparisons. |

## Regression cases

The initial R0 assessment found 19 related assertions and eight partial mappings. The linked tests point to the initial review revision. For each case, compare the specific assertion with the capability's expected outcome. A suite name alone cannot distinguish authorization, state change and presentation.

| Case | Behavior | Earlier test | Initial fit |
| --- | --- | --- | --- |
| [REQ-ACCESS-001](openspec/specs/api-gateway/spec.md) | Resolve a member’s tenant access | [auth.test.ts L881](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/api-gateway/src/tests/auth.test.ts#L881) | related assertion |
| [REQ-ACCESS-002](openspec/specs/admin-portal/spec.md) | Switch tenant context | [tenant-config-activation.test.ts L233](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/admin-portal/src/tests/tenant-config-activation.test.ts#L233) | related assertion |
| [REQ-AUTH-001](openspec/specs/authentication/spec.md) | Register an account | [AuthRpcTests.cs L796](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/auth-service/tests/auth-service-tests/AuthRpcTests.cs#L796) | related assertion |
| [REQ-AUTH-002](openspec/specs/api-gateway/spec.md) | Establish a device-bound session | [auth.test.ts L377](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/api-gateway/src/tests/auth.test.ts#L377) | related assertion |
| [REQ-AUTH-003](openspec/specs/api-gateway/spec.md) | Restore or end a session | [auth.test.ts L397](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/api-gateway/src/tests/auth.test.ts#L397) | related assertion |
| [REQ-AUTH-004](openspec/specs/authentication/spec.md) | Rotate a refresh credential | [AuthRpcTests.cs L850](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/auth-service/tests/auth-service-tests/AuthRpcTests.cs#L850) | related assertion |
| [REQ-AUTH-005](openspec/specs/authentication/spec.md) | ListDevices | [AuthRpcTests.cs L902](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/auth-service/tests/auth-service-tests/AuthRpcTests.cs#L902) | related assertion |
| [REQ-AUTH-006](openspec/specs/authentication/spec.md) | RevokeDevice | [AuthRpcTests.cs L913](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/auth-service/tests/auth-service-tests/AuthRpcTests.cs#L913) | related assertion |
| [REQ-AUTH-007](openspec/specs/authentication/spec.md) | GetJwks | [AuthRpcTests.cs L739](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/auth-service/tests/auth-service-tests/AuthRpcTests.cs#L739) | related assertion |
| [REQ-AUTH-008](openspec/specs/authentication/spec.md) | Auth service health | [SmokeTests.cs L15](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/auth-service/tests/auth-service-tests/SmokeTests.cs#L15) | related assertion |
| [REQ-DOCS-001](openspec/specs/docs-portal/spec.md) | Browse the product history | [router.test.ts L6](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/docs-portal/src/router.test.ts#L6) | related assertion |
| [REQ-FLAGS-001](openspec/specs/feature-flags/spec.md) | Resolve client-visible flags within an admitted tenant | [FlagEngineTests.cs L249](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/feature-flag-service/tests/FlagEngineTests.cs#L249) | partial |
| [REQ-FLAGS-002](openspec/specs/tenant-settings/spec.md) | Validate and audit internal tenant flag edits | [SettingsWriterTests.cs L101](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/feature-flag-service/tests/SettingsWriterTests.cs#L101) | partial |
| [REQ-TENANT-001](openspec/specs/service-foundations/spec.md) | Check tenant readiness and version before advancing work | [TenantMigrationContract.cs L47](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/packages/dotnet/Atlas.Data.Contracts.Tests/TenantMigrationContract.cs#L47) | partial |
| [REQ-TENANT-002](openspec/specs/api-gateway/spec.md) | Reauthorize tenant configuration before conditional delivery | [tenant-config-contract.ts L149](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/api-gateway/src/tests/tenant-config-contract.ts#L149) | partial |
| [REQ-TENANT-003](openspec/specs/tenant-settings/spec.md) | Protect appearance and logo writes with expected versions | [LogoPublicationContract.cs L71](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/feature-flag-service/tests/LogoPublicationContract.cs#L71) | partial |
| [REQ-TENANT-004](openspec/specs/api-gateway/spec.md) | Deliver valid referenced media by public asset ID | [tenant-config-contract.ts L75](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/api-gateway/src/tests/tenant-config-contract.ts#L75) | partial |
| [REQ-UI-001](openspec/specs/vue-builders/spec.md) | Validate form fields | [validate.test.ts L11](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/packages/libs/atlas-vue/src/tests/builder/validate.test.ts#L11) | related assertion |
| [REQ-UI-002](openspec/specs/vue-access/spec.md) | Decide guarded navigation | [router.test.ts L466](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/packages/libs/atlas-vue/src/tests/router/router.test.ts#L466) | partial |
| [REQ-UI-003](openspec/specs/vue-actions/spec.md) | Display a button with an icon | [Button.stories.ts L196](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/storybook-vue/src/stories/Button.stories.ts#L196) | related assertion |
| [REQ-UI-004](openspec/specs/vue-actions/spec.md) | Report busy state | [useBusy.test.ts L55](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/packages/libs/atlas-vue/src/tests/composables/useBusy.test.ts#L55) | partial |
| [REQ-UI-005](openspec/specs/vue-foundations/spec.md) | Resolve localized messages | [useLocale.test.ts L170](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/packages/libs/atlas-vue/src/tests/locale/useLocale.test.ts#L170) | related assertion |
| [REQ-UI-006](openspec/specs/shared-utilities/spec.md) | Filter tenant palette values | [branding.test.ts L56](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/packages/utils/pure-utils/src/tests/branding.test.ts#L56) | related assertion |
| [REQ-WIRE-001](openspec/specs/shared-utilities/spec.md) | Prepare device-bound requests | [secure.test.ts L241](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/packages/utils/pure-utils/src/tests/request/secure.test.ts#L241) | related assertion |
| [REQ-WIRE-002](openspec/specs/secure-transport/spec.md) | Discover gateway encryption keys | [crypto.test.ts L133](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/api-gateway/src/tests/crypto.test.ts#L133) | related assertion |
| [REQ-WIRE-003](openspec/specs/api-gateway/spec.md) | Report gateway liveness | [server.test.ts L6](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/apps/api-gateway/src/tests/server.test.ts#L6) | related assertion |
| [REQ-WIRE-004](openspec/specs/shared-utilities/spec.md) | Interpret GraphQL partial responses | [graphql.test.ts L135](https://github.com/prismatic-tuna/atlas-monorepo/blob/a5450f3765ec9b7ad77e46a852a12a47a42aa769/packages/utils/pure-utils/src/tests/request/graphql.test.ts#L135) | related assertion |

## Evidence still needed

- [PR 52 at 2f04bee](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49753806170) added checks for kill-switch precedence, stale writes, migration conflicts, conditional responses, logo preservation, zero-reference media, repeated navigation waits and rejected busy cycles. Data contracts, database-free gateway, feature build and targeted Vue suites passed according to the imported report. Lint failed in six files and the ordinary quality suite did not run. Individual case results remain unverified.
- The [December mesh smoke report](https://github.com/prismatic-tuna/atlas-specs/blob/f1012942581b86bbce4704dfa8528166e99abad8/infra/atlas-terraform/docs/gke-mtls-smoke-evidence-2026-12-12.md) records selected successful calls and denials. The standing G1–G10 infrastructure gates remained unrun in that report. Missing-JWT rejection does not prove a successful authenticated account read.
- Test provider parity with shared Memory fixtures and a disposable Mongo replica set. Test session locks against Memory and isolated Redis. Require a nonzero case count and zero skips for data contracts. Keep cluster checks inside the owner-approved deployment.
- For the UI, exercise keyboard, focus restoration, names and live-region behavior in a real browser. Include reduced motion, narrow viewports, RTL and a rejected asynchronous operation. A screenshot cannot verify an announcement.

For each release, attach a row like the following to the change review. Use one row per outcome and group by revision. Keep unrun, skipped, failed and passed distinct.

| Scenario | Application revision | Fixture and assertion | Executed / failed / skipped | Run evidence | Disposition and owner |
| --- | --- | --- | --- | --- | --- |
| AC-RUN3-3 (proposal) | Pending | Integrated fixture returns defaults, readiness 503, health 200 | 0 / 0 / 0 | None | Unrun · platform |
