# Cross-domain journeys

| Starting state and goal | Path | Alternate outcome or uncertainty |
|---|---|---|
| Visitor wants an account | Auth registration creates a user (AUTH-001). | No automatic enrollment. Public delivery of this RPC is unresolved. |
| Returning user wants the dashboard | WIRE-001–002 prepare login. AUTH-002 establishes the session. ACCESS-001 resolves tenants. ACCESS-002 switches the descriptor and TENANT-002 supplies appearance. | A missing membership can leave the user without a selected tenant. A superseded selection cannot commit stale route data. |
| Member wants the right features | FLAGS-001 evaluates for the admitted member, then the portal refreshes on visibility or timer events. | Selector mismatch, expired identity and unavailable dependencies take different failure paths. Client UI permission checks do not replace RPC admission. |
| User leaves or credentials age | AUTH-003 removes the session or AUTH-004 rotates on demand. A tab message requests state reconciliation. | Remote revocation may be delayed after local removal. No broadcast capability means no such notification. |
| Operator publishes tenant branding | TENANT-001 establishes storage readiness. TENANT-003 applies versioned data. TENANT-002 projects config. TENANT-004 reads published bytes. | Concurrent replacement can fail. An old asset may still be cached. The CLI is separate from FLAGS-002. |
| Developer assembles a form | UI-001 validates fields. UI-002 gates navigation. UI-003–006 cover rendering, feedback, localization and branding. | These are library capabilities. Composition into a single production screen is unverified. |
| Reader follows a deep link | DOCS-001 resolves the docs view and anchors. | A host must serve the SPA fallback for the browser router to run. |

Identifiers abbreviate the [requirement IDs](functional-requirements.md). See [sequence and state models](../architecture/data-flow.md).
