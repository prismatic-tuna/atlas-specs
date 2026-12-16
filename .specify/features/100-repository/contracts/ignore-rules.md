# Contract: root `.gitignore` (R-100-3, AC-100-1)

## Required patterns by category

| Category            | Patterns                                                                                                         |
| ------------------- | ---------------------------------------------------------------------------------------------------------------- |
| env                 | `.env`, `.env.*`, then `!.env.example` (the only negation)                                                       |
| build (Node/npm/Nx) | `node_modules/`, `dist/`, `coverage/`, `.nx/cache/`, `.nx/workspace-data/`                                       |
| build (.NET)        | `bin/`, `obj/`                                                                                                   |
| generated           | `**/src/gen/` (keep the `**/` prefix)                                                                            |
| keys                | `.keys/`, `*.pem`                                                                                                |
| kubeconfig          | `kubeconfig`, `*.kubeconfig`, `.kube/`                                                                           |
| terraform           | `.terraform/`, `*.tfstate`, `*.tfstate.*`, `*.tfplan`, `tfplan`, `*.tfvars`, `*.tfvars.json`, `*.tfvars.example` |

## Must stay tracked (never ignored)

`.env.example`, `apps/x/.env.example`, `.terraform.lock.hcl`,
`package-lock.json`, `packages.lock.json` (G-7 lockfiles).

## Probe table

The ignore check runs `git check-ignore --no-index -q <path>` for each path.
Exit code 0 means ignored, 1 means not ignored. The paths do not need to exist.

| Probe path                                     | Expected        | Source   |
| ---------------------------------------------- | --------------- | -------- |
| `.env`                                         | ignored         | AC-100-1 |
| `apps/x/.env.local`                            | ignored         | R-100-3  |
| `.keys/x.pem`                                  | ignored         | AC-100-1 |
| `infra/gcp/a.pem`                              | ignored         | R-100-3  |
| `apps/x/src/gen/a.ts`                          | ignored         | AC-100-1 |
| `terraform.tfstate`                            | ignored         | AC-100-1 |
| `infra/gcp/terraform/terraform.tfstate.backup` | ignored         | R-100-3  |
| `infra/gcp/terraform/.terraform/x`             | ignored         | R-100-3  |
| `infra/gcp/terraform/prod.tfvars`              | ignored         | R-100-3  |
| `infra/gcp/terraform/prod.tfvars.example`      | ignored         | R-100-3  |
| `infra/gcp/terraform/plan.tfplan`              | ignored         | R-100-3  |
| `kubeconfig`                                   | ignored         | R-100-3  |
| `apps/x/dist/main.js`                          | ignored         | R-100-3  |
| `apps/x/node_modules/a/index.js`               | ignored         | R-100-3  |
| `apps/atlas-services/Svc/bin/Debug/a.dll`      | ignored         | R-100-3  |
| `apps/atlas-services/Svc/obj/a.json`           | ignored         | R-100-3  |
| `.env.example`                                 | **not** ignored | AC-100-1 |
| `apps/x/.env.example`                          | **not** ignored | R-100-3  |
| `infra/gcp/terraform/.terraform.lock.hcl`      | **not** ignored | G-7      |
| `apps/atlas-monorepo/package-lock.json`        | **not** ignored | G-7      |

## Negation rule

Every line that starts with `!` after leading whitespace is trimmed must be
exactly `!.env.example`. Any other negation fails the check.
