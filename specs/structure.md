# Target repository structure

Status: **Draft for review** · Last updated: 2026-12-09

This is the agreed layout for the rebuilt Atlas workspace. Every spec in this
folder delivers into it. To change it, edit the tree with the offline editor
([structure.html](structure.html): open it in a browser, use **Copy tree**),
then paste the result here in the same PR as the spec change that needs it.

```
atlas-workspace/
├── .github/                                    # SPEC-010 (workflows), SPEC-030 (dependabot)
│   └── workflows/
├── .husky/                                     # SPEC-105
├── .vscode/
├── agents/
│   └── README.md
├── docs/
├── specs/
│   ├── README.md                               # index, build order, global rules
│   ├── 000-template.md
│   ├── structure.md
│   ├── structure.html
│   ├── 010-github-workflows.md
│   ├── 020-docker.md
│   ├── 030-dependency-updates.md
│   ├── 100-repository.md
│   ├── 105-frontend-toolchain.md
│   ├── 110-atlas-vue-package.md
│   ├── 111-atlas-vue-theme-tokens.md
│   ├── 112-atlas-vue-core-utils.md
│   ├── 113-atlas-vue-primitive.md
│   ├── 114-atlas-vue-locale.md
│   ├── 115-atlas-vue-behaviour-composables.md
│   ├── 116-atlas-vue-component-families.md
│   ├── 117-atlas-vue-static-families.md
│   ├── 118-atlas-vue-feature-flags.md
│   ├── 119-atlas-vue-access-policy.md
│   ├── 120-utils-pure-utils.md
│   ├── 130-npm-packages.md
│   ├── 135-dotnet-building-blocks.md
│   ├── 140-atlas-vue-busy-state.md
│   ├── 141-atlas-vue-button-link.md
│   ├── 142-atlas-vue-form-field.md
│   ├── 143-atlas-vue-text-inputs.md
│   ├── 144-atlas-vue-choice-controls.md
│   ├── 145-atlas-vue-file-upload.md
│   ├── 146-atlas-vue-disclosure.md
│   ├── 147-atlas-vue-popover-tooltip.md
│   ├── 148-atlas-vue-dialog.md
│   ├── 149-atlas-vue-tabs.md
│   ├── 150-atlas-vue-toast.md
│   ├── 151-atlas-vue-indicator.md
│   ├── 152-atlas-vue-navigation.md
│   ├── 153-atlas-vue-app-navigation.md
│   ├── 154-atlas-vue-route-guards.md
│   ├── 155-atlas-vue-schema-builder.md
│   ├── 156-atlas-vue-form-builder.md
│   ├── 157-atlas-vue-plugin.md
│   ├── 158-atlas-vue-storybook.md
│   ├── 160-admin-portal-session.md
│   ├── 161-admin-portal-tenants.md
│   ├── 162-admin-portal-tenant-presentation.md
│   ├── 163-admin-portal-flags.md
│   ├── 170-docs-portal.md
│   ├── 200-api-gateway.md
│   ├── 210-auth-service.md
│   ├── 220-rest-api.md
│   ├── 225-secure-transport.md
│   ├── 230-grpc.md
│   ├── 240-gke-platform.md
│   ├── 250-mtls.md
│   ├── 260-flag-evaluation.md
│   ├── 261-flag-evaluation-rpc.md
│   ├── 262-tenant-config-read.md
│   ├── 263-appearance-ops-tool.md
│   ├── 264-tenant-settings-writer.md
│   └── 265-gateway-flags-config-routes.md
├── infra/
│   ├── .env
│   ├── .env.example
│   └── gcp/
│       ├── bootstrap-ci.sh                     # SPEC-240: CI identities, after GitHub environments are verified
│       ├── cloudbuild/
│       │   └── build.yaml                      # SPEC-020: release image build
│       ├── terraform/                          # SPEC-240, SPEC-250 (cas.tf); keeps its own AGENTS.md
│       └── gke/                                # Google Kubernetes Engine only
│           ├── README.md
│           ├── manifests/                      # SPEC-240
│           │   ├── namespace.yaml
│           │   ├── api-gateway.yaml
│           │   └── auth-service.yaml
│           ├── mesh/                           # SPEC-250
│           │   ├── cas-issuer.yaml
│           │   ├── istio-system-quota.yaml
│           │   └── mesh-policy.yaml
│           ├── install-mesh.sh                 # SPEC-250
│           ├── deploy.sh                       # SPEC-240
│           └── verify.sh                       # SPEC-250
├── apps/
│   ├── atlas-services/
│   │   ├── proto/                              # SPEC-230
│   │   │   ├── buf.yaml
│   │   │   ├── buf.gen.yaml
│   │   │   └── atlas/
│   │   │       ├── auth/
│   │   │       │   └── v1/
│   │   │       │       └── auth.proto
│   │   │       └── featureflag/
│   │   │           └── v1/
│   │   │               └── featureflag.proto
│   │   ├── building-blocks/                    # .NET, SPEC-135
│   │   │   ├── Atlas.Auth.Contracts/           # transitional, see SPEC-135
│   │   │   ├── Atlas.TenantSettings.Contracts/ # transitional, see SPEC-135
│   │   │   ├── Atlas.Data/
│   │   │   ├── Atlas.Data.Abstractions/
│   │   │   ├── Atlas.Data.InMemory/
│   │   │   ├── Atlas.Data.MongoDb/
│   │   │   ├── Atlas.Data.Tests/
│   │   │   └── Atlas.Data.Contracts.Tests/
│   │   ├── api-gateway/                        # Node.js, SPEC-200, SPEC-220, SPEC-225, SPEC-265
│   │   │   ├── Dockerfile
│   │   │   ├── package.json
│   │   │   └── package-lock.json
│   │   ├── auth-service/                       # .NET, SPEC-210
│   │   │   └── Dockerfile
│   │   ├── feature-flag-service/               # .NET
│   │   │   ├── Dockerfile
│   │   │   ├── src/                            # SPEC-260, SPEC-261, SPEC-262, SPEC-264
│   │   │   ├── ops/                            # SPEC-263
│   │   │   └── tests/
│   │   ├── scripts/
│   │   └── docker-compose.yml
│   └── atlas-monorepo/                         # SPEC-105, SPEC-130
│       ├── admin-portal/                       # SPEC-160 to SPEC-163
│       │   ├── Dockerfile
│       │   └── nginx.conf.template
│       ├── docs-portal/                        # SPEC-170
│       │   ├── Dockerfile
│       │   └── nginx.conf.template
│       ├── storybook-vue/                      # SPEC-158
│       ├── packages/
│       │   ├── libs/
│       │   │   └── atlas-vue/                  # SPEC-110 to SPEC-119, SPEC-140 to SPEC-157
│       │   └── utils/
│       │       └── pure-utils/                 # SPEC-120
│       ├── tools/
│       │   └── eslint-rules/
│       ├── .env
│       ├── .env.example
│       ├── .prettierignore
│       ├── .prettierrc.json
│       ├── LICENSE
│       ├── README.md
│       ├── eslint.config.js
│       ├── nx.json
│       ├── package.json
│       ├── package-lock.json
│       └── docker-compose.yml
├── AGENTS.md                                   # agent rules (SPEC-100)
├── .gitignore
└── README.md
```

## Changes from the layout drafts

These follow from decisions in the specs and differ from the last tree drawn
during design discussion:

| Change                                                                           | Reason                                                                                         |
| -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `specs/` added at the root                                                       | This folder.                                                                                   |
| `AGENTS.md` moved from `agents/` to the root                                     | Agent tools load rules only from the root (R-100-4, D-100-2).                                  |
| `agents/` holds only `README.md` for now                                         | Kept clean; files are added only when the root `AGENTS.md` links to them (R-100-4).            |
| `proto/atlas/gateway/v1/gateway.proto` not listed                                | No gateway gRPC service is specified yet; add it with the spec that needs it.                  |
| `proto/placeholder/v1/ping.proto` removed                                        | The placeholder service is not carried over (R-230-9).                                         |
| `.env` files are never committed                                                 | Only `.env.example` is tracked (G-2, R-100-3).                                                 |
| No Docker ignore file at the root                                                | No image builds from the root; each image's build rules live beside its Dockerfile (SPEC-020). |
| `feature-flag-service/Dockerfile` listed                                         | Every deployable has one Dockerfile beside its code (SPEC-020).                                |
| Mesh policy moved from `manifests/` to `mesh/`; one manifest per workload        | Workloads are SPEC-240, mesh policy is SPEC-250 (G-8).                                         |
| Owning spec noted on `.github/` and `infra/gcp/` entries                         | One spec per concern (G-8).                                                                    |
| Every spec file listed under `specs/`; owning specs noted on each project folder | The tree shows where each spec delivers.                                                       |
