# Contract: package exports

Each family's `index.ts` exports its parts and their props types. The
`atlas-vue` root entry re-exports all four families.

| Family     | Components                                                                                                                         | Types (props)                                                                                                   |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Checkbox   | `AtlasCheckbox`, `AtlasCheckboxGroupRoot`, `AtlasCheckboxGroupLabel`, `AtlasCheckboxGroupDescription`, `AtlasCheckboxGroupMessage` | `AtlasCheckboxProps`, `AtlasCheckboxGroupRootProps`, `AtlasCheckboxCheckedState` (`boolean \| "indeterminate"`) |
| Switch     | `AtlasSwitch`                                                                                                                      | `AtlasSwitchProps`                                                                                              |
| RadioGroup | `AtlasRadioGroupRoot`, `AtlasRadioGroupItem`, `AtlasRadioGroupLabel`, `AtlasRadioGroupDescription`, `AtlasRadioGroupMessage`       | `AtlasRadioGroupRootProps`, `AtlasRadioGroupItemProps`                                                          |
| Select     | `AtlasSelect`, `AtlasSelectOption`, `AtlasSelectGroup`                                                                             | `AtlasSelectProps`, `AtlasSelectOptionProps`, `AtlasSelectGroupProps`, `AtlasSelectOptionData`                  |

Not exported: the group provide/inject keys and the internal helpers.

CSS: each family's stylesheet defines its classes inside `@layer components`
(`.atlas-checkbox`, `.atlas-switch`, `.atlas-radio-group`, `.atlas-select`).

Imports follow the `domain-imports` lint. Shared behaviour comes only from
`@atlas-vue/primitive`, `@atlas-vue/composables` and the Field and Busy family
exports.
