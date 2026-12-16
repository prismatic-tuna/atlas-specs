# Atlas · Specification-Driven Development

**Review draft · one target specification, organized by capability.** Atlas lets a person sign in on a bound device, select a tenant they belong to and use an account experience tailored to that tenant. Operators control presentation and feature rollout through separate, audited paths. The UI library and documentation portal are independent consumers of the platform's design conventions.

**Start with the [system boundaries](plan.md#boundaries)** for product flows, workload trust, certificate issuance and delivery. Use the [source review](review/README.md) to check coverage and see what still needs a decision.

**Planning a sprint?** Start with the [sprint forecast](plan.md#sprint-forecast), then open the [implementation map](implementation.md) for dependencies, owners and acceptance cases.

Start with the user outcome below. Read the owning capability's rules, then follow **Acceptance** to the examples. A requirement defines the behavior expected of a future release. A passing test on an identified revision is evidence of implementation. See [delivery and open decisions](plan.md) for what still blocks release.

| To change… | Start here | Check across the boundary |
| --- | --- | --- |
| Sign-in, session restore or logout | [Gateway](openspec/specs/api-gateway/spec.md#rules-220) | Browser proof → session cookie → Auth rotation and revocation |
| Tenant selection | [Tenant switch](openspec/specs/admin-portal/spec.md#rules-161) | Live membership → route commit → late data discarded |
| Flags and branding | [Evaluation](openspec/specs/feature-flags/spec.md#rules-260) or [settings](openspec/specs/tenant-settings/spec.md#rules-262) | Operator version → audited write → admitted read → safe presentation |
| A UI interaction | [Component family](openspec/specs/vue-foundations/spec.md#rules-116) | Public export → keyboard and accessible behavior → story and browser test |
| Service availability | [Runtime profiles](openspec/specs/runtime-profiles/spec.md) | Required dependencies → readiness → gated promotion |

## How to make a change

1. **Specify the observable difference.** Pick a capability and a stable ID. Describe the actor, preconditions, action and observable result. Include at least one failure case. For a defect already covered, cite the existing scenario and add the missing regression test.
2. **Propose a change before implementing it.** In `openspec/changes/<verb-object>/`, write `proposal.md` with motivation, owners, impact and exclusions. Use `specs/<capability>/spec.md` there for added, modified or removed requirements. For a modification, retain the exact requirement heading and its complete scenario set. Explain any retired ID and its replacement. Keep each rule and its tests together in review.
3. **Design the smallest safe change.** Record alternatives, contracts, failure behavior, rollout and reversal in `design.md` when boundaries or risk change. List ordered, independently verifiable steps in `tasks.md`. Agree any unresolved policy with its owner before implementation.
4. **Test first.** Demonstrate the failure on the application revision, implement there, then run the affected hosted checks. Attach the scenario ID, revision, fixture, test location, pass/fail/skip counts, run link and rollback result. A skipped or zero-case run cannot establish a pass.
5. **Close the change.** With owner review, apply the accepted delta once to the capability. Update the numbered contract and its scenarios together. Update this index and the affected comparison inputs with provenance. Keep the review and results in Git history and remove the temporary change directory. A merge grants no deployment authority.

**Worked proposal** · [Why](openspec/changes/define-readiness-response/proposal.md) · [Acceptance delta](openspec/changes/define-readiness-response/specs/runtime-profiles/spec.md) · [Design](openspec/changes/define-readiness-response/design.md) · [Tasks](openspec/changes/define-readiness-response/tasks.md). The proposed readiness JSON and its four scenarios remain outside the target until accepted.

## Capability index

The following files own target behavior. Application paths inside them describe the intended monorepo layout. This repository holds documentation only. An ID such as `R-161-2` is a rule in group 161. `AC-` and `EX-` identify acceptance cases. `REQ-` preserves a prior compatibility obligation and its matching regression example. Keep IDs stable across edits.

| Capability | Groups | Responsibility |
| --- | --- | --- |
| [Governance](openspec/specs/governance/spec.md) | G-1–11, MIG | Review, isolation and migration evidence |
| [Application repository](openspec/specs/repository/spec.md) | 100 | Layout, root policy and excluded files |
| [Delivery](openspec/specs/delivery/spec.md) | 010, 020, 030 | Hosted checks, image inputs, dependency updates |
| [Frontend workspace](openspec/specs/frontend-workspace/spec.md) | 105, 130 | Node 24, Nx, strict TypeScript, package direction |
| [Shared utilities](openspec/specs/shared-utilities/spec.md) | 120 | Portable ESM, secure requests, branding, GraphQL |
| [Service foundations](openspec/specs/service-foundations/spec.md) | 135 | .NET 10, provider parity, admission and write fencing |
| [Admin portal](openspec/specs/admin-portal/spec.md) | 160–163 | Account, tenant epoch, appearance, flag polling |
| [Documentation portal](openspec/specs/docs-portal/spec.md) | 170 | Public-safe product history and navigation |
| [API gateway](openspec/specs/api-gateway/spec.md) | 200, 220, 265, REV | HTTP, sessions, private projections, public assets, logout recovery |
| [Authentication](openspec/specs/authentication/spec.md) | 210 | Identity, devices, token families and signing keys |
| [Secure transport](openspec/specs/secure-transport/spec.md) | 225 | Proof, origin, replay prevention and envelopes |
| [Service RPC](openspec/specs/service-rpc/spec.md) | 230 | Versioned protobuf, token audiences and failure mapping |
| [Feature flags](openspec/specs/feature-flags/spec.md) | 260–261 | Precedence, rollout, membership and revision checks |
| [Tenant settings](openspec/specs/tenant-settings/spec.md) | 262–264, OPS | Read projections, media, audited changes, receipts |
| [Runtime profiles](openspec/specs/runtime-profiles/spec.md) | RUN | Account and integrated readiness |
| [Private deployment](openspec/specs/private-deployment/spec.md) | 215 | Reconstructed Development workload requirements |
| [Cloud platform](openspec/specs/cloud-platform/spec.md) | 240, 250 | GKE, deployment identity, mesh authorization |
| [Vue foundations](openspec/specs/vue-foundations/spec.md) | 110–117 | Exports, tokens, primitive, locale, behavior, families |
| [Vue access](openspec/specs/vue-access/spec.md) | 118, 119, 154 | Flag and policy adapters, navigation guards |
| [Vue actions](openspec/specs/vue-actions/spec.md) | 140–141 | Busy feedback, buttons and links |
| [Vue forms](openspec/specs/vue-forms/spec.md) | 142–145 | Field semantics, inputs, choices and upload |
| [Vue overlays](openspec/specs/vue-overlays/spec.md) | 146–148, 150 | Disclosure, popover, tooltip, dialog and toast |
| [Vue navigation](openspec/specs/vue-navigation/spec.md) | 149, 151–153 | Tabs, indicator, dropdowns and application navigation |
| [Vue builders](openspec/specs/vue-builders/spec.md) | 155–156 | Bounded schema rendering and typed forms |
| [Vue integration](openspec/specs/vue-integration/spec.md) | 157–158 | Plugin installation, Storybook and browser checks |

## Verification

Run from `atlas-sdd/` with OpenSpec 2.4.1 available. The first command checks the full specification set. The second isolates the example change.

```sh
openspec validate --all --strict --no-interactive
openspec validate define-readiness-response --type change --strict --no-interactive
```

Read the Markdown contracts as well as the parsed requirements. Structural validation cannot decide policy or test Atlas. Use the [regression map](evidence.md) and [compatibility fixtures](contracts/README.md) to select application tests. [License](LICENSE)
