# Implementation map and sprint plan

[Atlas](README.md) / Delivery

The first milestone is a working account portal for a person who belongs to two tenants. The second adds personalized pages. The third lets an operator change those pages safely.

## Before the first sprint

Use a specific application revision. Run the account and integrated profiles described in the [architecture](architecture.md). For each demonstration below, record **passes**, **fails** or **unverified** with the revision and test result. Preserve working behavior, add missing tests and estimate only the remaining work. Inspect existing routes, data and consumers before changing a contract.

Use the same fixtures throughout. Give Maya access to North and South, give another user access only to North, and keep a third account without memberships. Give North and South different labels, roles and settings. Create a separate operator allowed to edit only South. Keep all fixtures synthetic.

## Delivery sequence

Each row is a proposed sprint goal for one cross-functional team. Start with a two-week planning window per sprint and re-estimate after the first demonstration. The order expresses dependencies. Set dates and split work after measuring the gaps and team capacity. A passing demonstration can shorten the plan.

| Sprint | Usable result | Lead and dependencies |
| --- | --- | --- |
| [1](#1-sign-in-and-sign-out) | A person can sign in, reload and sign out on one device. | Identity and gateway, with the portal developer |
| [2](#2-switch-between-tenants) | The account page follows the selected tenant safely. | Portal and data, after 1 |
| [3](#3-keep-sessions-safe-across-restarts) | The account service tolerates restarts and revocation failures. | Gateway and operations, after 1, can overlap 2 |
| [4](#4-show-tenant-branding) | A verified account can display its tenant’s appearance. | Reader and portal, after 2 |
| [5](#5-roll-out-a-feature) | Two tenants can see different features without changing permissions. | Reader and portal, reusing the secure reader connection from 4 |
| [6](#6-edit-settings-safely) | An operator can change and recover settings with an audit trail. | Tenant operations and data, after 4 and 5 |

Sprints 1–3 form the account milestone. Sprints 4–5 demonstrate the integrated profile with seeded data in development. Sprint 6 enables managed changes. Apply the [release checks](operations.md#release-and-recovery) to each milestone before promotion. No sprint automatically enables production traffic.

### What each milestone needs

| Milestone | Browser | Gateway and services | Storage and operations |
| --- | --- | --- | --- |
| Account | Login, restore, account, tenant switcher, sign-out | Device proof, Auth, session and membership routes | Tenant admission, Redis recovery, keys and service identity |
| Personalized portal | Theme, formatting, visible-tab feature polling | Reader tokens, configuration, asset and evaluation routes | Read-only data role, seeded settings and feature definitions |
| Managed settings | Existing portal shows the result | Restricted operator tool and audited writer | Version checks, transaction receipts, image references and recovery |

Keep unfinished routes disabled. Deliver the first working path with only the UI components it uses. Repository reorganization and infrastructure changes are work items only when a demonstration depends on them.

## 1. Sign in and sign out

1. Start Auth and the gateway with isolated stores. Validate configuration, provision separate test keys and establish [service identity](operations.md#service-identities). Add local health and account readiness checks.
2. Connect the [secure client](contracts/identity.md#protecting-a-request) to the real gateway. Verify the login proof, issue a session, fetch membership summaries and implement bodyless logout.
3. Build or verify the [login and restore screens](portal.md#opening-the-portal) using the shared input, form and busy button components. Cover an empty membership list.

**Demo.** Sign in, reload and sign out in a second tab. Both tabs clear the account. An intercepted cookie on a different device fails. Replaying a proof fails. Stopping Auth changes readiness while the local process remains live.

## 2. Switch between tenants

1. Establish [tenant admission](contracts/data.md#opening-a-tenant-database) with the same tests against memory and a MongoDB replica set. Exercise a suspended tenant and two databases with identical record IDs.
2. Connect live membership, tenant token exchange and `/api/me`. Deny the North-only user access to South before token exchange.
3. Integrate the [switcher and route loading](portal.md#switching-tenants). Use keyboard navigation and delay a response deliberately.

**Demo.** Switch North → South → North. Release the first request last. Only the final selection can update the page. Remove South membership and reload a tab that remembered South. No South data appears.

## 3. Keep sessions safe across restarts

1. Run the [session store contract](contracts/identity.md#refresh-and-logout) against Redis. Race two refreshes, replay a rotated credential and rotate signing keys.
2. Implement protected, durable revocation work together with session removal. Exercise capacity limits, expired claims, process crashes and store failover.
3. Rehearse certificate renewal, method denials, backup recovery and rollback with the account profile.

**Demo.** Interrupt Auth during logout and restart the gateway. The old session stays invalid. The replacement worker finishes the original revocation. Saturating storage cannot produce a false success. Release the account profile only after the account decisions below are closed.

## 4. Show tenant branding

1. Establish the reader’s read-only database role and narrowly scoped signing-key lookup. Test both denials and valid calls. Use seeded settings and a published test logo.
2. Implement [configuration and asset reads](contracts/settings.md#reading-appearance) before enabling the development portal option. Validate the private response, cache validator and public image independently.
3. Connect [formatting and themes](portal.md#appearance). Include right-to-left text, invalid colors and a stale conditional request.

**Demo.** North and South display distinct verified branding. Revoke access before revalidation and show that an old validator cannot recover private settings. Stop the reader. The page becomes neutral and sign-out still works.

## 5. Roll out a feature

1. Add the dedicated token exchange at Auth. Implement [evaluation and revision checks](contracts/settings.md#evaluating-features) on the reader. Verify the fixed rollout examples.
2. Connect gateway reads, then enable [visible-tab polling](portal.md#feature-updates) in development. Exercise integrated readiness using both reads.
3. Test role changes, an expired snapshot and the emergency switch. Compare the feature display with an independent server permission check.

**Demo.** Enable the dashboard for North alone. Change the effective rule while a cached result exists. The next eligible read reflects the change. A user without permission still cannot invoke a protected action. Reader loss fails integrated readiness.

## 6. Edit settings safely

1. Establish actor verification, namespace permissions and a restricted operation lookup. Keep writer and lifecycle credentials separate.
2. Implement [versioned writes and receipts](contracts/settings.md#changing-settings), then image publication and removal. Test the same mutation during tenant suspension.
3. Practice reconciliation after a lost response. Verify changes through the portal and recover the prior settings with a new audited edit.

**Demo.** Two operators edit version 7. Exactly one reaches version 8. Losing the winner’s response and looking up the operation returns the existing receipt. Removing a shared logo from one tenant leaves the other copy available.

## Independent deliverables

- **UI maintainers** deliver the [shared controls](ui/README.md) used by each sprint with their keyboard and browser tests. Navigation, overlays, file controls and schema builders can be verified independently. Publish the library only after all public exports, size budgets and consumer tests pass.
- **Documentation maintainers** can deliver the [story index](ui/README.md#public-story-index) separately. Mark a story shipped only after checking the running behavior against release evidence.

## Decisions before release

| Before | Owner | Decision and evidence |
| --- | --- | --- |
| Changing the HTTP error body | API and client maintainers | Identify consumers of string errors. Demonstrate a compatible rollout or version the endpoint before switching to structured errors. |
| Persistent account rollout | Identity and operations | Agree permission revocation latency, logout queue capacity, maximum pending age, encryption key custody, recovery targets and alert thresholds. Load-test those limits. |
| Any non-development deployment | Security and operations | Approve the issuer, authorized service identities, renewal and connection age limits. Demonstrate the [failure and rotation tests](operations.md#certificate-lifecycle). |
| Integrated rollout | Security and product | Approve reader access to Auth signing keys, portal enablement outside development and the fallback experience. Keep both portal options off outside development until the specification changes. |
| Operator access | Tenant operations | Approve actor verification, receipt retention and recovery access. Demonstrate that another actor cannot read the receipt. |

For each change, run the affected happy path and failure cases, record the exact build and review failures or skips. If an existing implementation already meets the goal, retain it and record the evidence.
