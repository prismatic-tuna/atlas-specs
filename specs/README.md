# Atlas specifications

Status: **Draft for review** · Owner: repository owner · Last updated: 2026-12-09

This folder is the standalone, spec-driven design for building the Atlas
workspace from an empty repository. Every patch is written down and agreed here
before any code is written. Code is then delivered one spec at a time, in the
order below, and each patch is accepted only when its acceptance criteria pass
on GitHub-hosted Actions.

**Every spec is standalone and covers exactly one technical concern.** It
can be read, reviewed and delivered without reading the others, and it never
mixes two technologies or contracts. **No spec refers to another spec.**
Where a spec needs something outside its concern, it names the concrete thing
(a path, package, endpoint or interface) in its _Assumes_ field, never the
spec that delivers it. Relationships between specs live only in this index:
the build order below is the single place that says which spec comes first.
GitHub workflows (010), Docker images (020) and dependency updates (030) are
each one spec, so no other spec describes them.

Specs describe only the target. They don't point to existing code, pull
requests or branches: a reader needs nothing but the spec. Where code is
ported from the existing `atlas-monorepo`, the implementer finds it there,
but the spec alone defines what "done" means.

## Build order

```mermaid
flowchart LR
  S100[100 Repository] --> S010[010 Workflows]
  S100 --> S020[020 Docker]
  S100 --> S030[030 Dependency updates]
  S100 --> S105[105 Frontend toolchain]
  S105 --> S120[120 pure-utils]
  S105 --> S110[110 atlas-vue package]
  S110 --> S111[111 theme tokens]
  S120 --> S111
  S110 --> S112[112 core utils]
  S112 --> S113[113 Primitive]
  S110 --> S114[114 locale]
  S110 --> S115[115 behaviour composables]
  S111 --> S116[116 family contract]
  S113 --> S116
  S114 --> S116
  S115 --> S116
  S116 --> S117[117 static families]
  S112 --> S118[118 feature flags]
  S112 --> S119[119 access policy]
  S116 --> S140[140 busy state]
  S140 --> S141[141 Button, Link]
  S140 --> S142[142 Form, Field]
  S142 --> S143[143 text inputs]
  S142 --> S144[144 choice controls]
  S142 --> S145[145 file upload]
  S116 --> S146[146 Disclosure]
  S140 --> S147[147 Popover, Tooltip]
  S140 --> S148[148 Dialog]
  S116 --> S149[149 Tabs]
  S117 --> S150[150 Toast]
  S116 --> S151[151 Indicator]
  S141 --> S152[152 navigation lists]
  S152 --> S153[153 app navigation]
  S118 --> S154[154 route guards]
  S119 --> S154
  S112 --> S155[155 schema builder]
  S155 --> S156[156 form builder]
  S143 --> S156
  S144 --> S156
  S114 --> S157[157 app plugin]
  S118 --> S157
  S119 --> S157
  S155 --> S157
  S157 --> S158[158 Storybook]
  S117 --> S130[130 npm packages]
  S120 --> S130
  S100 --> S135[135 .NET building blocks]
  S130 --> S200[200 api-gateway]
  S135 --> S210[210 auth-service]
  S200 --> S225[225 Secure transport]
  S120 --> S225
  S200 --> S220[220 REST API]
  S210 --> S220
  S225 --> S220
  S220 --> S230[230 gRPC]
  S100 --> S240[240 GKE platform]
  S230 --> S250[250 mTLS]
  S240 --> S250
  S135 --> S260[260 flag evaluation]
  S260 --> S261[261 flag RPC]
  S230 --> S261
  S261 --> S262[262 tenant config read]
  S262 --> S263[263 appearance ops tool]
  S120 --> S263
  S260 --> S264[264 settings writer]
  S261 --> S265[265 gateway flags + config]
  S262 --> S265
  S220 --> S265
  S117 --> S160[160 admin-portal session]
  S220 --> S160
  S160 --> S161[161 tenant switching]
  S161 --> S162[162 tenant presentation]
  S265 --> S162
  S161 --> S163[163 portal flags]
  S118 --> S163
  S265 --> S163
  S105 --> S170[170 docs-portal]
```

| Phase         | Spec                                                                            | Concern                                                               | Depends on         |
| ------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ------------------ |
| Cross-cutting | [010 GitHub workflows](010-github-workflows.md)                                 | Every `.github/workflows/` file: CI areas, `ci-pass`, deploy gate     | 100                |
| Cross-cutting | [020 Docker images](020-docker.md)                                              | Every Dockerfile, its build context and ignore rules                  | 100                |
| Cross-cutting | [030 Dependency updates](030-dependency-updates.md)                             | Dependabot                                                            | 100                |
| Monorepo      | [100 Repository foundation](100-repository.md)                                  | Root layout, ignore rules, agent rules                                | –                  |
| Monorepo      | [105 Frontend toolchain](105-frontend-toolchain.md)                             | npm + Nx workspace, TypeScript, ESLint, Prettier, Git hooks           | 100                |
| Monorepo      | [110 atlas-vue package shell](110-atlas-vue-package.md)                         | Build, entries, dependencies, package checks                          | 105                |
| Monorepo      | [111 atlas-vue theme tokens](111-atlas-vue-theme-tokens.md)                     | Design tokens and the Tailwind bridge                                 | 110, 120           |
| Monorepo      | [112 atlas-vue core utils](112-atlas-vue-core-utils.md)                         | `cn`, `isDev`, `warnOnce`                                             | 110                |
| Monorepo      | [113 atlas-vue Primitive](113-atlas-vue-primitive.md)                           | `as` / `asChild` rendering every component uses                       | 112                |
| Monorepo      | [114 atlas-vue locale](114-atlas-vue-locale.md)                                 | Replaceable built-in text                                             | 110                |
| Monorepo      | [115 atlas-vue behaviour composables](115-atlas-vue-behaviour-composables.md)   | Dismiss, focus, positioning, presence, state charts                   | 110                |
| Monorepo      | [116 atlas-vue component family contract](116-atlas-vue-component-families.md)  | Layout and rules every component family follows                       | 111, 113, 114, 115 |
| Monorepo      | [117 atlas-vue static families](117-atlas-vue-static-families.md)               | Icon (with icon resolver), Skeleton, Avatar, Card                     | 116                |
| Monorepo      | [118 atlas-vue feature flags](118-atlas-vue-feature-flags.md)                   | Flag adapter contract, store, Unleash, Flagsmith                      | 112                |
| Monorepo      | [119 atlas-vue access policy](119-atlas-vue-access-policy.md)                   | Identity adapter, rules, deny by default                              | 112                |
| Monorepo      | [140 atlas-vue busy and disabled state](140-atlas-vue-busy-state.md)            | Busy scope, disabled scope, `useDisabledControl`                      | 116                |
| Monorepo      | [141 atlas-vue Button and Link](141-atlas-vue-button-link.md)                   | Action controls                                                       | 140                |
| Monorepo      | [142 atlas-vue Form and Field](142-atlas-vue-form-field.md)                     | Tracked submit, label/description/message wiring                      | 140                |
| Monorepo      | [143 atlas-vue text inputs](143-atlas-vue-text-inputs.md)                       | Input, Textarea, date, time                                           | 142                |
| Monorepo      | [144 atlas-vue choice controls](144-atlas-vue-choice-controls.md)               | Checkbox, Switch, RadioGroup, Select                                  | 142                |
| Monorepo      | [145 atlas-vue file upload](145-atlas-vue-file-upload.md)                       | File picking, limits, list                                            | 142                |
| Monorepo      | [146 atlas-vue Disclosure](146-atlas-vue-disclosure.md)                         | Show/hide section                                                     | 116                |
| Monorepo      | [147 atlas-vue Popover and Tooltip](147-atlas-vue-popover-tooltip.md)           | Anchored overlays                                                     | 140                |
| Monorepo      | [148 atlas-vue Dialog](148-atlas-vue-dialog.md)                                 | Modal dialog and drawer                                               | 140                |
| Monorepo      | [149 atlas-vue Tabs](149-atlas-vue-tabs.md)                                     | Tab list and panels                                                   | 116                |
| Monorepo      | [150 atlas-vue Toast](150-atlas-vue-toast.md)                                   | Notification queue and announcements                                  | 117                |
| Monorepo      | [151 atlas-vue Indicator](151-atlas-vue-indicator.md)                           | Status dot and count                                                  | 116                |
| Monorepo      | [152 atlas-vue navigation lists](152-atlas-vue-navigation.md)                   | `NavigationItem`, item list, dropdown                                 | 141                |
| Monorepo      | [153 atlas-vue app navigation](153-atlas-vue-app-navigation.md)                 | Navbar, Header, Sidebar                                               | 152                |
| Monorepo      | [154 atlas-vue route guards](154-atlas-vue-route-guards.md)                     | Router gates for flags and policy                                     | 118, 119           |
| Monorepo      | [155 atlas-vue schema builder](155-atlas-vue-schema-builder.md)                 | Registry, schema rendering, schema safety                             | 112                |
| Monorepo      | [156 atlas-vue form builder](156-atlas-vue-form-builder.md)                     | Schema forms, validation, arrays, steps                               | 143, 144, 155      |
| Monorepo      | [157 atlas-vue app plugin](157-atlas-vue-plugin.md)                             | `createAtlas`                                                         | 114, 118, 119, 155 |
| Monorepo      | [158 atlas-vue Storybook](158-atlas-vue-storybook.md)                           | Stories as browser and accessibility tests                            | 157                |
| Monorepo      | [160 admin-portal shell and session](160-admin-portal-session.md)               | Sign-in, session lifetime, guarded routes, API client                 | 117, 220           |
| Monorepo      | [161 admin-portal tenants](161-admin-portal-tenants.md)                         | Tenant switching, tenant epoch, tenant route modules                  | 160                |
| Monorepo      | [162 admin-portal tenant presentation](162-admin-portal-tenant-presentation.md) | Branding, logo, locale formatting                                     | 161, 265           |
| Monorepo      | [163 admin-portal flag reader](163-admin-portal-flags.md)                       | Flag polling adapter for the portal                                   | 118, 161, 265      |
| Monorepo      | [170 docs-portal](170-docs-portal.md)                                           | Public product story index                                            | 105                |
| Monorepo      | [120 utils: pure-utils](120-utils-pure-utils.md)                                | Framework-free utilities and request client                           | 105                |
| Monorepo      | [130 npm package model](130-npm-packages.md)                                    | npm boundaries, versions, gateway tarball                             | 105, 117, 120      |
| Monorepo      | [135 .NET building blocks](135-dotnet-building-blocks.md)                       | Shared .NET data layer and contracts                                  | 100                |
| Services      | [200 api-gateway](200-api-gateway.md)                                           | Node BFF skeleton                                                     | 130                |
| Services      | [210 auth-service](210-auth-service.md)                                         | .NET identity service and data model                                  | 135                |
| Services      | [220 REST API](220-rest-api.md)                                                 | Account endpoints and sessions                                        | 200, 210, 225      |
| Services      | [225 Secure transport](225-secure-transport.md)                                 | Device proofs, origin checks, body encryption                         | 200, 120           |
| Services      | [230 gRPC](230-grpc.md)                                                         | Service contracts, codegen, gateway-to-auth calls                     | 220                |
| Services      | [240 GKE platform](240-gke-platform.md)                                         | Terraform, cluster, registry, CI identities, workloads                | 100                |
| Services      | [250 mTLS](250-mtls.md)                                                         | Mesh, CAS certificates, RPC authorisation                             | 230, 240           |
| Services      | [260 flag model and evaluation](260-flag-evaluation.md)                         | Flag snapshot, precedence, rollout hash                               | 135                |
| Services      | [261 flag evaluation RPC](261-flag-evaluation-rpc.md)                           | Token, membership and admission checks for `Evaluate` / `GetRevision` | 230, 260           |
| Services      | [262 tenant config read](262-tenant-config-read.md)                             | `GetConfig`, `GetPublishedLogo`                                       | 261                |
| Services      | [263 appearance operator tool](263-appearance-ops-tool.md)                      | Seeding appearance, publishing logos                                  | 120, 262           |
| Services      | [264 audited settings writer](264-tenant-settings-writer.md)                    | Authorised, audited tenant setting changes                            | 260                |
| Services      | [265 gateway flags and config routes](265-gateway-flags-config-routes.md)       | `/api/flags`, `/api/tenant/config`, `/api/tenant/assets`              | 220, 261, 262      |

Numbers group specs by phase; the arrows show the real order, and the
_Depends on_ column exists only here, never inside a spec. Workflows (010)
discover work by convention (each project's standard scripts and any
`check-*.sh`), so a new project needs no change to that spec beyond a CI area
row. `pure-utils` (120) comes before the atlas-vue theme (111), because the
theme exposes the branding tokens pure-utils defines. Feature flags (118) and
access policy (119) need no UI, so they can be built alongside 111–117.
The component families 140–153 each need only the family contract (116)
and the specs on their arrows, so independent families can be built in
parallel. Storybook (158) comes last because its stories cover every
family. The portals (160–170) sit in the frontend workspace, so they are
numbered with it, but the admin portal's later specs need the gateway
routes (265) first.

## Target layout

The full tree, with every file and the reasons for each change, is in
[structure.md](structure.md). To try changes, open
[structure.html](structure.html), an offline tree editor, in a browser. In
outline:

```
atlas-workspace/
├── .github/                     # workflows (SPEC-010), dependabot (SPEC-030)
├── AGENTS.md                    # agent rules
├── agents/                      # README.md only, for now
├── docs/                        # cross-cutting guides
├── specs/                       # this folder
├── infra/gcp/
│   ├── bootstrap-ci.sh
│   ├── cloudbuild/
│   ├── terraform/
│   └── gke/{manifests,mesh}/
└── apps/
    ├── atlas-services/
    │   ├── proto/               # buf module: atlas/<domain>/v1/*.proto
    │   ├── building-blocks/     # shared .NET libraries
    │   ├── api-gateway/         # Node.js, standalone npm project
    │   ├── auth-service/        # .NET
    │   ├── feature-flag-service/
    │   └── scripts/
    └── atlas-monorepo/          # frontend npm + Nx workspace
        ├── packages/libs/atlas-vue/
        ├── packages/utils/pure-utils/
        ├── admin-portal/  docs-portal/  storybook-vue/
        └── tools/eslint-rules/
```

## How a spec is written

Every spec follows [the template](000-template.md):

- **Requirements** use MUST, SHOULD and MAY and carry stable IDs
  (`R-<spec>-<n>`), so tests, reviews and PRs can cite them.
- **Acceptance criteria** (`AC-<spec>-<n>`) are checks a machine can run, each
  naming its command or test. A patch merges only when all of them pass.
- **Out of scope** is explicit. Anything not listed in a spec is not built in
  that patch.
- **One concern, standalone** (G-8). A spec covers one technical concern
  and can be read and delivered on its own. It never cites another spec or
  another spec's requirement IDs; its _Assumes_ field lists the concrete
  paths, packages and interfaces it needs.
- **Acceptance commands, not workflow jobs.** "How it runs" names the
  command and the folder, never a CI job.
- **No open questions.** Every choice is made in the spec and recorded as a
  decision (`D-<spec>-<n>`) with its reason. An Approved spec changes only
  through a new revision noted at the top.

## Rules that apply to every spec

- **G-1 Hosted CI only.** Builds, tests and checks run on GitHub-hosted
  Actions. No patch relies on a developer machine, a shared cluster or a VM
  for its acceptance.
- **G-2 No secrets in Git.** Credentials, keys, tfvars, state, plans,
  kubeconfigs and `.env` files stay out of Git, PRs, issues, logs and chat.
  Only `.env.example` files are committed.
- **G-3 Fail closed.** Missing configuration, unknown tenants, unverified
  identities and unavailable dependencies are errors, never silent defaults
  that grant access.
- **G-4 Additive cloud IAM.** Infrastructure uses additive IAM members only and
  never takes over Google-managed default identities.
- **G-5 Approval gates.** A merged PR is not approval to deploy. Live changes
  happen only through the approval-gated deploy (SPEC-010).
- **G-6 One owner per contract.** Every API, schema and stored document has one
  owning project. Others consume it through that project's published
  contract.
- **G-7 Reproducible builds.** Lockfiles are committed, tool versions are
  pinned, container images are deployed by digest.
- **G-8 One spec, one concern, no spec references.** Each spec is
  standalone and owns exactly one technical concern. It names concrete
  artifacts, never other specs. Only this index relates specs to each
  other.

## Status

| Spec                        | Status                                                                                                           |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| 010–265 (including 140–170) | Draft, awaiting owner review                                                                                     |
| Follow-up from 135          | Move `Atlas.Auth.Contracts` and `Atlas.TenantSettings.Contracts` to their owning services (R-135-5): not started |
