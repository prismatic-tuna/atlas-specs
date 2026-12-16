# Contract: useTenantFormat

**File**: `apps/admin-portal/src/tenants/useTenantFormat.ts`
**Consumers**: tenant views (none yet), tests

```ts
export function useTenantFormat(): {
  number(value: number): string;
  currency(value: number): string;
  date(value: Date): string;
};
```

Guarantees (R-162-6):

1. Must be called where `useTenantStore()` is available (active Pinia).
2. `number` = `new Intl.NumberFormat(locale).format(value)`.
3. `currency` = `new Intl.NumberFormat(locale, { style: "currency", currency }).format(value)`.
4. `date` = `new Intl.DateTimeFormat(locale, { timeZone }).format(value)`.
5. `locale`, `currency`, `timeZone` are read from the store's gated `presentation` at each call, so output is neutral when presentation is neutral and follows tenant changes without re-creating the composable.
