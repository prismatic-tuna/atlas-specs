# Library surface coverage at a5450f3

The denominator is public package entry points and component families in the two package manifests and source barrels. This is a static inventory. A story or test link establishes a related example, without asserting complete behavior coverage or successful execution. **Inventory** marks surfaces without their own formal criteria. A named requirement covers only the indicated slice.

## atlas-vue component families

Source paths below are relative to `packages/libs/atlas-vue/src/`. The root index re-exports `components/index.ts`. Each row cites a family under `components/<family>/index.ts` and the component names exported through that barrel. Prefix each name with Atlas. Story paths use `apps/storybook-vue/src/stories/<name>.stories.ts`. The last column distinguishes [documented behavior](../domains/ui/spec.md) from inventory.

| Family | Export names after Atlas | Related stories or test | Formal scope |
|---|---|---|---|
| Avatar | Avatar | Avatar, Indicator | Inventory |
| Buttons | Button | AtlasBuilder, Busy, Button, Checkbox | REQ-UI-003 WithIcon |
| Busy | BusyScope | AtlasBuilder, Busy, ControlSemantics, I18n | REQ-UI-004 scope logic |
| Checkbox | Checkbox, CheckboxGroupRoot, CheckboxGroupLabel, CheckboxGroupDescription, CheckboxGroupMessage | Busy, Checkbox, FormField, I18n | Inventory |
| Card | CardRoot, CardHeader, CardContent, CardFooter | AtlasBuilder, Card | Inventory |
| Dialog | DialogRoot, DialogTrigger, DialogContent, DialogClose | Busy, Dialog, NativeForm, NestedLayers | Inventory |
| Dropdowns | Dropdown | Dropdown, Navbar, NavigationItems | Inventory |
| Disclosure | DisclosureRoot, DisclosureTrigger, DisclosureContent | AtlasBuilder, ControlSemantics, Disclosure, NestedLayers | Inventory |
| Input | Input, Textarea, InputDate, InputTime | Busy, FormField, Input, InputDateTime | Inventory |
| Field | FieldRoot, FieldLabel, FieldDescription, FieldMessage, FormField | Busy, Checkbox, FileUpload, FormField | Inventory |
| FileUpload | FileUploadRoot, FileUploadDropzone, FileUploadTrigger, FileUploadList, FileUploadItem | FileUpload, FormBuilder | Inventory |
| Form | Form | Busy, Checkbox, FileUpload, InputDateTime | Inventory |
| Headers | Header, HeaderItem, HeaderItems | Header, I18n | Inventory |
| Navbar | Navbar | I18n, Navbar | Inventory |
| Navigation | NavigationItem, NavigationItems | ControlSemantics, Disclosure, Dropdown, Navbar | Inventory |
| RadioGroup | RadioGroupRoot, RadioGroupLabel, RadioGroupDescription, RadioGroupMessage, RadioGroupItem | Busy, NativeForm, RadioGroup | Inventory |
| Select | Select, SelectOption, SelectGroup | Busy, NativeForm, Select | Inventory |
| Sidebar | Sidebar | I18n, Sidebar | Inventory |
| Skeleton | Skeleton | Skeleton | Inventory |
| Switch | Switch | NativeForm, Switch | Inventory |
| Toast | ToastProvider, ToastViewport, ToastRoot, ToastTitle, ToastDescription, ToastAction, ToastClose | Busy, I18n, NativeForm, Toast | Inventory |
| Icons | Icon | Button, Icon, Navbar, NavigationItem | REQ-UI-003 embedded SVG only |
| Indicator | IndicatorRoot, Indicator | Indicator | Inventory |
| Link | Link | AtlasBuilder, Link, NativeForm | Inventory |
| Primitive | Primitive | tests/components/mergeSlotProps.test.ts (slot helper) | Inventory |
| Popover | PopoverRoot, PopoverTrigger, PopoverContent, PopoverClose | NativeForm, Popover | Inventory |
| Tabs | TabsRoot, TabsList, TabsTrigger, TabsContent | NativeForm, Tabs | Inventory |
| Tooltip | TooltipProvider, TooltipRoot, TooltipTrigger, TooltipContent | NativeForm, Tooltip | Inventory |

76 named component exports in 28 families. The Primitive barrel also exposes slot helpers internally. The root component index selects AtlasPrimitive alone. The table samples up to four direct story references per family.

## Vue package entries and adapter boundaries

The twelve export keys in `packages/libs/atlas-vue/package.json` group into the following rows. Paths remain relative to the Vue source root. Test paths below omit the common `tests/` prefix. External adapters accept client instances. Shipping these adapters does not establish a connection to either provider in a deployed Atlas application.

| Entry | Implementation evidence and behavior | Test evidence | Formal scope |
|---|---|---|---|
| . | index.ts, plugin.ts, locale/useLocale.ts, composables/. Root includes createAtlas, cn, provideAtlasLocale, provideAtlasBuilder, createMachine, provideField, useFieldControl, useBusy, useMachine and useToast. | plugin.test.ts, locale/useLocale.test.ts, composables/useMachine.test.ts | REQ-UI-005 covers message resolution. Plugin assembly and state machines remain inventory. |
| ./builder | builder/index.ts exports AtlasBuilder, AtlasFormBuilder, AtlasFormSteps, formArray, formPreset and schema, registry and form definition helpers. | builder/FormBuilder.test.ts, builder/AtlasBuilder.test.ts, builder/FormStepsWrapper.test.ts, registry/useRegistry.test.ts | REQ-UI-001 covers field validation only. |
| ./router | router/index.ts evaluates matching gate rules and handles pending decisions. | router/router.test.ts | REQ-UI-002 decision logic |
| ./flags, ./flags/router | flags/index.ts exposes the store, memoryFlags, useFlags and definition helpers. flags/router.ts waits for client readiness and checks requested flags. | flags/flags.test.ts, router/router.test.ts | Inventory. The generic guard decision does not specify provider semantics. |
| ./flags/unleash | flags/adapters/unleash.ts lines 63–137. The adapter starts the application client, tracks context changes, preserves a toggle snapshot during updates, attempts rollback on update failure and subscribes to update events. Reads expose optional variant payloads. | flags/unleash.test.ts | Inventory |
| ./flags/flagsmith | flags/adapters/flagsmith.ts lines 58–145. Initializes with evaluation context and bootstrap defaults, saves prior flags during context changes, attempts rollback on error, forwards change notifications and stops client listeners. | flags/flagsmith.test.ts | Inventory |
| ./policy, ./policy/router | policy/index.ts and policy/adapters.ts. fromStore wraps a reactive identity getter. jwtClaims decodes the payload and checks numeric expiry on read without signature verification. policy/router.ts bridges policy decisions to route gating. Server authorization remains independent. | policy/policy.test.ts, router/router.test.ts | Inventory |
| ./testing | testing.ts exposes resetTopLayer, setPositionEngine, runFlagAdapterContract and atlasMessageKeys for tests. | flags/unleash.test.ts, locale/useLocale.keys.test.ts | Inventory |
| ./style.css, ./tailwind.css | Manifest maps the compiled stylesheet and source styles/tailwind.css bridge separately. | styles/themeOrder.test.ts, styles/logicalProperties.test.ts, styles/branding.test.ts | Inventory. Palette input checks in REQ-UI-006 do not verify rendered contrast across themes. |

## @atlas/pure-utils

All seven package keys below come from `packages/utils/pure-utils/package.json`. Paths are relative to `packages/utils/pure-utils/src/`. Listed symbols are runtime exports. Type declarations are excluded from the symbol count. The request package also has internal transport.ts and rest-wire.ts files without separate public entry points.

| Entry and evidence | Runtime exports | Related tests under tests/ | Formal scope |
|---|---|---|---|
| . via index.ts, date-utils/index.ts and file-utils/index.ts | now returns a Date, utcNow formats UTC text, saveAs forwards file-saver and MIME_TYPE supplies file constants. | No dedicated date or file suite located | Inventory |
| ./branding via branding.ts | brandingTokens, brandingReferences, sanitizeBranding | branding.test.ts | REQ-UI-006 covers sanitization. |
| ./request via request/index.ts | RequestError, isRequestError, createRequest, headers, tenant, bearer, abortOn, timeout, log, retry | request/index.test.ts, request/index.test-d.ts | Inventory. Use in protected writes does not establish general retry or cancellation contracts. |
| ./request/rest via request/rest.ts | rest | request/index.test.ts lines 456 onward | Inventory. REQ-WIRE-001 concerns secure middleware only. |
| ./request/graphql via request/graphql.ts | graphQLDocument, graphql | request/graphql.test.ts, request/graphql.test-d.ts | REQ-WIRE-004 covers response and partial-error handling only. |
| ./request/secure via request/secure.ts | deviceKey, dpop, encryptBody | request/deviceKey.test.ts, request/secure.test.ts | REQ-WIRE-001 covers device-bound request preparation. REQ-WIRE-002 belongs to the gateway. |
| ./request/testing via request/testing.ts | mockEngine, recordRequests | request/index.test.ts lines 26–147 | Inventory |

For formal criteria see the [wire specification](../domains/wire/spec.md). The library package census cannot provide a denominator for user journeys or tested scenarios.
