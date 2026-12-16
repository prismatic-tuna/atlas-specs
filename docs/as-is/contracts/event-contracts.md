# Event and background contracts

| Trigger | Producer → consumer | Payload, effect and failure boundary |
|---|---|---|
| Session change | apps/admin-portal/src/modules/account/sessionChannel.ts:3–14 → another listening tab | BroadcastChannel carries null. Notification triggers the supplied callback. Missing browser capability returns early. No retained session payload, replay or acknowledgement is defined. |
| Expiry or focus | apps/admin-portal/src/modules/account/useSessionExpiry.ts:24–39 → browser UI | Clock and focus drive warning and expiry checks. A suspended tab may process a timer late. |
| Visibility, focus or timer | apps/admin-portal/src/modules/flags/portal.ts:172,228–229 → flags reader | Refreshes client state. This is request-driven synchronization. |
| Failed local removal or upstream logout | apps/api-gateway/src/auth/revocations.ts:17–84 → pending Map | Retry timer is 15 s, with at most 128 pending object keys and a session expiry bound. Unauthenticated upstream revocation is terminal. Close clears timers. Process restart loses the queue. |
| Sweep mode | apps/auth-service/src/auth-service/Program.cs:25–35 → RefreshRecoveryWorker.cs:13 and AuthExpiryWorker.cs:71 | Independent ten-second periodic passes. The timer interval does not bound completion time. |
| Tenant due work | packages/dotnet/Atlas.Data/AtlasDataExtensions.cs:185–204,253–270 → TenantProvisioningCoordinator.RunDueAsync | Conditional on manifest, plan and worker flag. Polls every second. With discovery disabled it drains queued work. Failed passes log a warning. Registration in every executable is unproven. |
| Confirmed settings edit | apps/feature-flag-service/src/SettingsWriter.cs:33–115 → optional invalidation callback | Two-second cancellation token. Notification failure can leave committed data with stale readers. Runtime writer host unresolved. |

No broker-backed message schema, dead-letter queue or scheduler deployment was confirmed. Delivery semantics above apply only to the listed handlers.
