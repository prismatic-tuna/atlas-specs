# Tenant data and isolation

[Interfaces](README.md) / Storage

North and South can both have a record called `appearance`. That name is meaningful only inside an admitted tenant database. A tenant ID from a request is never enough to open that database.

## What is stored

| Scope and owner | Collections | Identity and constraints |
| --- | --- | --- |
| Platform · Auth | `users`, `memberships` | One account and membership list per user ID. Unique normalized email key. |
| Platform · Auth | `devices`, `device_proofs` | Registrations by user and device thumbprint. Replay entries by thumbprint, indexed by expiry. |
| Platform · Auth | `refresh_families`, `refresh_logout_intents`, `auth_store_version` | Family ID, active and used hashes, state, logout and recovery times. Index recovery, expiry and next attempt. Keep a store version for compatible startup. |
| Platform · lifecycle | `tenants`, `tenant_activation_authority` | Registration by tenant ID, with state, schema, label, commercial plan, ownership and migration progress. One current activation plan. Index due work and state. |
| Platform · feature evaluation | `feature_flags` | One versioned `snapshot` containing all definitions. |
| Platform · publication | `published_tenant_logos`, `published_logo_assets` | Tenant to asset mapping, then content digest plus extension to bytes and reference count. Version deletes. |
| Tenant · lifecycle | `__atlas_tenant_probe` | A reserved collection for testing the target database before activation. |
| Tenant · settings | `tenant_settings` | Schema version and namespace-specific content. Separate `flags` and `appearance` records. Version changes and deletes. |
| Tenant · audit | `tenant_settings_audit` | Append-only events by ID with tenant, actor, namespace, path, old and new values, reason, time and outcome. |

The gateway separately owns sessions, proof replay checks and pending remote logout work. Auth’s logout intents cannot substitute for a durable gateway handoff. Restricted operation receipts must be committed with the [operator change](settings.md#changing-settings).

## Opening a tenant database

1. Verify the user, membership and requested operation. Check the tenant ID before accessing tenant storage.
2. Read the registration and activation authority for this request. Require an active tenant, a compatible schema and a successful probe for the current plan or a verified compatible release in its history.
3. Bind the tenant ID, registration version, schema and manifest to an immutable request scope. A handle opened for North cannot be reused for South. A write staged before admission remains invalid.
4. Allow the reader to inspect only its declared collections and indexes. Grant platform reads of memberships, registrations, activation authority, feature definitions and published logos and assets. Inside an admitted tenant allow only settings reads and index inspection. Refuse startup with a different plan or write privileges.

**Check both providers.** Run the same tests against memory and a disposable MongoDB replica set. Use identical settings IDs in two databases. A missing admission, changed tenant or incompatible release must expose no data and change neither version.

## Preventing writes after suspension

A document version answers “did someone edit this record?” The registration version answers “is this tenant still allowed to accept writes?” Check both in the committing transaction.

MongoDB updates the registry and all 16 tenant-local guard records together when the registration changes. Each tenant transaction conditionally updates one of those records at the admitted active version. The in-memory provider performs the check and publication under one lock.

A document version mismatch returns `ConcurrencyConflict`. A stale or missing tenant guard returns `Unavailable` and cancels every change, including audit and platform changes in the same batch. Reading a newer settings version cannot repair a suspended tenant.

**Test.** Admit a writer, suspend the tenant, then attempt its staged mutation. Neither data nor audit may change. Repeat for insertion, replacement, deletion and a batch that changes a shared logo.

## Provisioning and migration

Only the lifecycle coordinator may change registration state. Auth registers platform entities only. Keep reusable .NET data contracts independent of services. Business decisions remain with the owning service.

- **Provision.** Create a version-zero provisioning record only if absent. Claim it, verify the declared collections and indexes, and run an insert/delete probe. Commit the completed marker and activation together under the current claim. A repeat cannot reactivate a suspended tenant.
- **Adopt.** Verify existing databases against the versioned manifest and install missing guards before admitting writes. A failed probe leaves access closed. Drain old writers before relying on the new guards.
- **Migrate.** Check the expected registration version and eligible active state before queueing. Reject stale requests without starting work. Use forward-only, idempotent steps with up to 100 reads and 100 staged changes per batch. Keep external side effects out of migration callbacks. Deny normal admission during migration. Never silently downgrade a newer schema.
- **Resume.** Scan up to 32 due rows within 30 seconds. Claim work for at most one minute. Commit one bounded batch per tenant together with its progress cursor. A replacement worker can resume from that cursor only after acquiring ownership. An expired owner cannot complete a batch.
- **Activate.** Recheck the manifest, indexes, probe, ownership and schema before opening access. Drain outstanding work before changing the activation authority.

**Recovery test.** Interrupt migration after a committed batch. Resume with a different worker and let the first worker attempt another write. Only the new owner may progress. No partial batch or duplicate audit record survives.
