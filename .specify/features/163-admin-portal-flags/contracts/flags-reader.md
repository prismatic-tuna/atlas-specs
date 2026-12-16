# Contract: `createFlagsReader`

**File**: `apps/admin-portal/src/modules/flags/reader.ts`
**Consumers**: `modules/flags/portal.ts`; tests

```ts
type FlagOwner = { key: string; tenantId: string; expiresAt: number };

function createFlagsReader(options: {
  owner: () => FlagOwner | undefined;
  fetch: (tenantId: string, signal: AbortSignal) => Promise<FlagsResponse>;
  denied: (
    owner: FlagOwner,
    sessionConfirmed: boolean,
  ) => Promise<"confirmed" | "await-session" | "denied">;
  denialLatch?: { has(key): boolean; set(key): void; clear(key): void };
  recovered?: () => void;
  eligible?: ReadonlySet<string>; // retention classification; none in v1
  now?: () => number; // wall clock, for expiresAt
  elapsed?: () => number; // monotonic, for back-off and retention
}): {
  sync(): void; // re-read owner(); retire on change
  refresh(): Promise<void>; // one read if allowed
  read(key: string): FlagSnapshot | undefined;
  subscribe(listener: () => void): () => void;
  degraded(): boolean;
  pollDelay(): number | undefined; // 20 000 healthy; time to nextAttempt after failures; undefined when denied/no owner
  stop(): void;
};
```

## Guarantees

1. `read` answers only for the current owner, before `expiresAt`, and only while retained values are within their limit (R-163-5, R-163-6).
2. A changed owner key retires all state and aborts the pending read; a result for an old owner or a superseded request never publishes (R-163-5, AC-163-3).
3. A degraded 200 replaces all values (R-163-6).
4. An availability failure keeps only `eligible` keys of the same owner's last healthy snapshot, for ≤ 60 s from receipt and never past expiry; otherwise values clear (R-163-6, D-163-1).
5. After 1, 2, 3+ consecutive availability failures `refresh` does nothing until 20, 40, 60 s have passed; calling it early (focus) does not read (R-163-7).
6. An aborted read changes nothing and counts no failure (R-163-4).
7. 401/403 retires values and calls `denied` at most once per owner key; reads resume only after `"confirmed"` for the same owner (R-163-8).
8. `refresh` never calls `denied` except after a 401/403 or to finish a recheck that was waiting for a session check (R-163-8).
