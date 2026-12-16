# Actors and permissions

These are observed caller categories. Role strings supplied in tenant memberships can vary. No fixed administrative hierarchy was established.

| Actor | Allowed behavior and limits | Evidence |
|---|---|---|
| Visitor or registration client | Can reach gateway health and public keys. Register has no handler-level role prerequisite, but the browser and mesh routes do not expose registration in the inspected configuration. | REQ-WIRE-002–003, REQ-AUTH-001, infra/gke/apps/mesh-policy.yaml:29–47 |
| Device-bound account holder | Login creates account session. Session restore, logout and refresh depend on proof and record state. Identity alone gives no tenant assignment. | REQ-AUTH-002–004 |
| Current member | Can select a returned membership. Exchange and tenant reads check authority independently. Flag reader checks a single matching assignment and equality of roles. | REQ-ACCESS-001–002, REQ-FLAGS-001, REQ-TENANT-002 |
| Trusted settings caller | Internal writer checks current permissions settings.flags.write or settings.appearance.write based on namespace, plus exact role set. A validator must exist. No mounted write service was confirmed. | apps/feature-flag-service/src/SettingsWriter.cs:33–62 and SettingsWriterRegistration.cs:11–21 |
| Provisioning worker or appearance operator | Lifecycle operations use state and version checks. CLI execution and database access are operational controls. No portal administrator entitlement can be inferred. | REQ-TENANT-001, REQ-TENANT-003 |
| Public media reader | Published referenced asset may be read without account authorization. | REQ-TENANT-004 |
| UI author and documentation reader | Local presentation, navigation and request utilities. No elevated service privilege. | DOM-UI, DOM-DOCS, REQ-WIRE-004 |
