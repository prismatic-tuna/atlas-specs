# Data Model: atlas-vue app plugin (`createAtlas`)

**Feature**: 157-atlas-vue-plugin | **Spec**: [spec.md](./spec.md) | **Research**: [research.md](./research.md)

This feature stores no data. Its "entities" are the TypeScript types and the
order of install steps.

## Entities

### AtlasOptions (owned by this feature, `src/plugin.ts`)

| Field     | Type                     | Required | Source of type                      | Notes                                               |
| --------- | ------------------------ | -------- | ----------------------------------- | --------------------------------------------------- |
| `locale`  | `LocaleOptions`          | no       | `@atlas-vue/locale`                 | Passed unchanged to `installLocale(app, locale)`.   |
| `builder` | `BuilderRegistryOptions` | no       | `@atlas-vue/registry`               | Passed unchanged to `installBuilder(app, builder)`. |
| `flags`   | `FlagsPlugin`            | no       | flags module, **type-only import**  | A ready Vue plugin built by the app (D-157-1).      |
| `policy`  | `PolicyPlugin`           | no       | policy module, **type-only import** | A ready Vue plugin built by the app (D-157-1).      |

Validation rules:

- All fields are optional; `{}` and a missing argument are both valid (R-157-4).
- A field counts as "given" when it is not `undefined`.
- No runtime shape checks. TypeScript types are the contract; errors thrown by
  a piece's installer pass through unchanged (research R6, constitution G-3).
- `createAtlas` does not copy, merge or default any field's contents. Each
  piece owns its own option defaults (spec: Out of scope).

### Atlas plugin (return value of `createAtlas`)

| Member    | Type                 | Notes                                              |
| --------- | -------------------- | -------------------------------------------------- |
| `install` | `(app: App) => void` | Runs the install sequence below. No other members. |

Relationships: holds the `AtlasOptions` it was created with (closure). It does
not hold the `App`, so it keeps no state between installs.

### Referenced types (owned elsewhere, constitution G-6)

| Type                                       | Owner                 | Use here                |
| ------------------------------------------ | --------------------- | ----------------------- |
| `LocaleOptions`, `installLocale`           | `@atlas-vue/locale`   | type + value import     |
| `BuilderRegistryOptions`, `installBuilder` | `@atlas-vue/registry` | type + value import     |
| `FlagsPlugin`                              | flags module          | **type only** (R-157-3) |
| `PolicyPlugin`                             | policy module         | **type only** (R-157-3) |
| `App`, `Plugin`                            | `vue`                 | type only               |

## Install sequence (state transitions)

```text
start
  │
  ├─ flags given?   ── yes ─▶ app.use(flags)
  ├─ policy given?  ── yes ─▶ app.use(policy)
  ├─ locale given?  ── yes ─▶ installLocale(app, locale)
  ├─ builder given? ── yes ─▶ installBuilder(app, builder)
  ▼
done
```

- The order is fixed: flags → policy → locale → builder (R-157-2, D-157-2).
- A step that is not given is skipped; later steps still run.
- If a step throws, the sequence stops and the error goes to the caller (G-3).
- No step reads a browser API (R-157-5).
