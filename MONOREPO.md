# atlas-monorepo

This repository holds `atlas-vue`, an accessible Vue 3 component library. Components are styled by default through one stylesheet and CSS-variable tokens, and an optional Tailwind bridge maps those tokens to utilities.

**Status:** not published yet. `atlas-vue` is consumed from this repository, not from npm.

## Documentation

- [Messages and RTL](docs/i18n.md): translate library messages and configure right-to-left layouts.
- [Schema builders](docs/builders.md): configure the registry, render schema-driven UI and forms, and validate form submissions.
- [`docs/state-management.md`](docs/state-management.md): how state moves through the components, including the `useMachine` statechart helper.
- [Feature flags](docs/feature-flags.md): `useFlags()`, the Unleash and Flagsmith adapters, writing your own adapter, and testing with `memoryFlags`, and page gating.
- [Policy and route gating](docs/policy.md): `useCan()`, identity adapters, and the router guard with policy and flag gates.
- [Request client](packages/utils/pure-utils/docs/request.md)
- [Data layer](docs/data-layer.md): provider configuration, local secrets and contract tests.

## Repository layout

- `packages/libs/atlas-vue`: the component library (`atlas-vue`).
- `packages/utils/pure-utils`: shared utility functions (`@atlas/pure-utils`).
- `apps/storybook-vue`: the Storybook app for the library, with its stories and Vitest tests (`@atlas/storybook-vue`).
- `docs/state-management.md`: how state moves through the components, including the `useMachine` statechart helper.

## Requirements

- Node 24, the version CI uses
- npm, with the root `package-lock.json`

## Getting started

```bash
npm ci
```

## Commands

Run these from the repository root.

| Command                               | What it does                                 |
| ------------------------------------- | -------------------------------------------- |
| `npm run build`                       | Runs the `build` target of every package     |
| `npm test`                            | Runs the `test` target of every package      |
| `npm run typecheck`                   | Runs the `typecheck` target of every package |
| `npm run lint`                        | Runs ESLint over the repository              |
| `npm run format:check`                | Checks formatting with Prettier              |
| `npm run format`                      | Formats the repository with Prettier         |
| `npm run dev -w @atlas/storybook-vue` | Starts Storybook on port 6006                |

CI is currently disabled. Its dormant workflow is in `.github/workflows/ci.yml`.

## Run the account stack locally

For the implemented end-to-end flows and security model, see [Phase 1 account and authentication](docs/account-auth.md).
For optional local environment configuration, copy `.env.example` to `.env` and follow the [data layer guide](docs/data-layer.md). Leave unused names out rather than assigning empty values.
If `.env` sets `DevSeed__Password`, remove that entry for the prompts below, or enter the same value at both prompts: the AuthService wrapper gives the file precedence over the exported password.

From the repository root, install Node dependencies and the .NET 10 SDK, build the portal dependencies, and generate the development PEMs. You need Bash, curl, and OpenSSL.

```bash
npm ci
bash scripts/dotnet-install.sh
export PATH="$HOME/.dotnet:$PATH"
npx nx run-many -t build -p admin-portal --parallel=1
bash scripts/gen-dev-keys.sh
export Signing__CurrentPemPath="$PWD/.keys/auth-signing.pem"
export ATLAS_ENCRYPTION_KEY="$PWD/.keys/gateway-encryption.pem"
export ATLAS_ENCRYPTION_ACTIVATED_AT="$(date -u +%Y-%m-%dT%H:%M:%SZ)"
read -r -s -p "Local demo password (12–1024 characters): " DevSeed__Password
printf '\n'
export DevSeed__Password
npm run dev:account
```

Open <http://localhost:5173> and sign in as `demo@example.test` using the password you entered. The gateway listens on port 3000 (the portal proxies `/api` to `127.0.0.1:3000`), and AuthService uses loopback h2c on `127.0.0.1:5001`. Keep the gateway on a trusted local network while developing. In deployment, serve the portal and gateway on one HTTPS origin; h2c is local-only. The generated PEMs are for development only and live in gitignored `.keys/`. Restarting a service can still discard its in-memory sessions or devices.

In a second Bash terminal at the repository root, enter the same password:

```bash
read -r -s -p "Same local demo password: " DevSeed__Password
printf '\n'
export DevSeed__Password
npm run smoke:account
```

The smoke expects the running stack. It uses the real secure request client through the portal proxy; Node supplies WebCrypto and uses an in-memory IndexedDB implementation. It checks encrypted login, the session, Atlas Demo and Atlas Sandbox, replay rejection, non-member denial, refresh, logout, and uniform login errors. It prints step names and failure details, exits nonzero on failure, and does not drive the portal UI.

The default full run is the verification gate and waits about 10 minutes on purpose to exercise the gateway's normal token rotation. For a quick check without refresh, run `SMOKE_SKIP_REFRESH=1 npm run smoke:account`.

Run one smoke at a time on a disposable local stack: the intentional login failures count toward the gateway's shared AuthService login budget.

- **Health check fails:** Wait for all three services to finish starting. Check that the SDK is on `PATH`, the expected ports are free, and the portal hasn't picked a different port. AuthService health requires HTTP/2 prior knowledge, not an HTTP/1 browser request.
- **Nx hangs in a non-interactive terminal:** Try `NX_NATIVE_COMMAND_RUNNER=false npm run dev:account -- --outputStyle=stream`.
- **Login returns 401 or 429:** Make sure AuthService started in Development with the same `DevSeed__Password`. Stop repeated failed attempts and let the local lockout expire. **Login returns 403:** Use exactly `http://localhost:5173`, not `127.0.0.1:5173`; the gateway checks the origin.
- **503 `auth_unavailable`:** Check that AuthService is reachable from the gateway on `127.0.0.1:5001`. **503 `keys_unavailable`:** Check the gateway's key configuration and readable PEM path; an operator needs to fix discovery before retrying. For 409 `unknown_kid`, the secure client refetches once and sends a fresh envelope and proof. If it still fails, check gateway key deployment rather than retrying in a loop.
- **Device proof fails after local state was reset:** Sign in again to bind a fresh session. Device binding is always enforced.

## Using atlas-vue

Import components from the package root and import the stylesheet once in your app:

```ts
import { AtlasButton } from "atlas-vue";
import "atlas-vue/style.css";
```

Browser support follows evergreen browsers (D12). The shipped CSS is lowered to a Chrome/Edge 120, Firefox 115, and Safari 17 floor (D24).

Import `AtlasBuilder`, `AtlasFormBuilder`, and their schema helpers from `atlas-vue/builder`. Field arrays are opt-in through `formArray`, and multi-step forms use the separately imported `AtlasFormSteps` wrapper. These aren't exported from the package root and share `atlas-vue/style.css` with the other components. See the [builder guide](docs/builders.md) for examples.

The stylesheet declares no Tailwind theme variables (D30), so CSS import order does not matter. Atlas tokens (`--atlas-*`) have fixed values you can override. Shared scales (`--spacing`, `--text-*`, `--radius-*`, `--font-sans`) are read with a fallback. Atlas follows the app's value when the app's CSS defines the variable, and it never overwrites it. Tailwind v4 emits a theme variable only when something uses it, so a customised `--radius-md` that the app never uses (no `rounded-md`) is not in the app's CSS and atlas keeps its fallback. To make atlas pick up a value regardless of use, declare it with `@theme static` (or in a plain `:root` rule).

The header and navbar content width is capped at `--container-7xl` (Tailwind's container scale, fallback `80rem`).

Control outlines use `--atlas-color-border-control`, while decorative dividers use `--atlas-color-border-subtle`. Pill shapes share `--atlas-radius-pill`. The indicator's compact type uses `--atlas-text-2xs` and `--atlas-text-2xs--line-height`; the header also reads the shared `--radius-2xl` scale with a fallback.

If your app uses Tailwind, import the optional bridge after `tailwindcss`. It maps the atlas color tokens to utilities such as `bg-atlas-*` and `text-atlas-*`:

```css
@import "tailwindcss";
@import "atlas-vue/tailwind.css";
```

`atlas-vue/testing` exports test-only helpers, `resetTopLayer` and `setPositionEngine`. They are unstable and must not be called from application code.

## Components

Every component is exported with the `Atlas` prefix, for example `AtlasButton`, `AtlasDialogRoot`, and `AtlasToastProvider`. The components that exist today are:

- **Basics:** `AtlasAvatar`, `AtlasButton`, `AtlasIcon`, `AtlasIndicatorRoot`, `AtlasIndicator`, `AtlasLink`, `AtlasSkeleton`
- **Cards:** `AtlasCardRoot`, `AtlasCardHeader`, `AtlasCardContent`, `AtlasCardFooter`
- **Forms:** `AtlasForm`, `AtlasFormField`, `AtlasFieldRoot`, `AtlasFieldLabel`, `AtlasFieldDescription`, `AtlasFieldMessage`, `AtlasInput`, `AtlasTextarea`, `AtlasInputDate`, `AtlasInputTime`, `AtlasCheckbox`, `AtlasCheckboxGroupRoot`, `AtlasCheckboxGroupLabel`, `AtlasCheckboxGroupDescription`, `AtlasCheckboxGroupMessage`, `AtlasRadioGroupRoot`, `AtlasRadioGroupItem`, `AtlasRadioGroupLabel`, `AtlasRadioGroupDescription`, `AtlasRadioGroupMessage`, `AtlasSwitch`, `AtlasSelect`, `AtlasSelectGroup`, `AtlasSelectOption`, `AtlasFileUploadRoot`, `AtlasFileUploadDropzone`, `AtlasFileUploadTrigger`, `AtlasFileUploadList`, `AtlasFileUploadItem`
- **Overlays:** `AtlasDialogRoot`, `AtlasDialogTrigger`, `AtlasDialogContent`, `AtlasDialogClose`, `AtlasPopoverRoot`, `AtlasPopoverTrigger`, `AtlasPopoverContent`, `AtlasPopoverClose`, `AtlasTooltipProvider`, `AtlasTooltipRoot`, `AtlasTooltipTrigger`, `AtlasTooltipContent`, `AtlasToastProvider`, `AtlasToastViewport`, `AtlasToastRoot`, `AtlasToastTitle`, `AtlasToastDescription`, `AtlasToastAction`, `AtlasToastClose`, `AtlasDropdown`
- **Disclosure, tabs, and navigation:** `AtlasDisclosureRoot`, `AtlasDisclosureTrigger`, `AtlasDisclosureContent`, `AtlasTabsRoot`, `AtlasTabsList`, `AtlasTabsTrigger`, `AtlasTabsContent`, `AtlasNavbar`, `AtlasHeader`, `AtlasHeaderItem`, `AtlasHeaderItems`, `AtlasNavigationItem`, `AtlasNavigationItems`, `AtlasSidebar`
- **Busy:** `AtlasBusyScope`
- **Primitives:** `AtlasPrimitive`, `AtlasSlot`

## Icons

`AtlasIcon` takes a `name` and a `size` (`sm`, `md`, `lg`, `xl`). Without a custom resolver, `Menu`, `X`, and `ChevronDown` use built-in default glyphs. The built-in `image-off` name renders a placeholder without warning; any unknown name renders the same placeholder and warns once per name in dev. A custom `AtlasIconKey` resolver overrides every name and chooses its own fallback. If it returns no component, `AtlasIcon` warns once per name in dev. This example resolves names to Lucide icons and falls back to `HelpCircle` for an unknown name:

```ts
import { AtlasIconKey } from "atlas-vue";
import * as LucideIcons from "@lucide/vue";

const sizes = { sm: 16, md: 20, lg: 24, xl: 32 } as const;

app.provide(AtlasIconKey, ({ name }) => {
  const Icon = (LucideIcons[name as keyof typeof LucideIcons] ||
    LucideIcons.HelpCircle) as Component;
  return defineComponent({
    props: {
      size: { type: String as PropType<keyof typeof sizes>, default: "md" },
    },
    setup: (props) => () => h(Icon, { size: sizes[props.size] }),
  });
});
```

The full version is in `apps/storybook-vue/.storybook/preview.ts`.

## Busy scopes

`AtlasBusyScope` blocks the controls inside it while work is in flight, without disabling them, so the control that started the work keeps focus. A control is blocked with `aria-disabled="true"` and `data-busy`, never native `disabled`. Dialog close, Popover close, Toast action and close, and Tooltip trigger ignore the scope, so a user can always leave. `AtlasForm` is a scope itself and tracks the promise its `onSubmit` returns.

Mark the scope busy with the `busy` prop, or hand a promise to `track` from the default slot:

```vue
<AtlasBusyScope v-slot="{ busy, track }">
  <AtlasButton :loading="busy" @click="track(save())">Save</AtlasButton>
</AtlasBusyScope>
```

The slot also exposes `blocked` (this scope or a parent is busy). Scopes nest: a child never clears a parent's busy state. Other props are `announce` (polite status message, on by default), `busyLabel`, `doneLabel`, `showDelay` (150 ms) and `minDuration` (400 ms).

Style it with two attributes. `data-busy` is set immediately on the scope and every blocked control. `data-loading` is delayed by `showDelay` and held for `minDuration`, so use it for spinners and dimming. The only built-in busy style is `cursor: progress` on blocked controls.
