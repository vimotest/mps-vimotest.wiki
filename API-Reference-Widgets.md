# Widgets & Meta-DSL API Reference

Four modules define the widget vocabulary and its presentation inside MPS.

| Module | Kind | Role |
|---|---|---|
| `de.vimotest.widgetdsl` | Language | Meta-DSL for declaring abstract widget, feature, and command definitions |
| `de.vimotest.widgetdsl.widgets` | Solution | Non-generated catalog (`doNotGenerate = true`) defining ViMoTest's standard widgets, features, and commands |
| `de.vimotest.mpswidgets` | Language | MPS editor-language extension providing custom cell models and button helpers |
| `de.vimotest.mpswidgets.runtime` | Solution | Runtime Swing/AWT-backed MPS `EditorCell` implementations for projectional widget rendering |

---

## 1. Design Intent

1. **ViewModel authors** describe the state and commands of a logical widget. Test authors can invoke a widget command or check a supported feature. For example, the login model uses a `CheckBoxWidget` named `ShowPassword` with a `CheckCommand`. [Login ViewModel](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.examples.loginview.mps#L194-L204)
2. **Language maintainers** select the `de.vimotest.widgetdsl.widgets` catalog model in MPS. Its model actions include **Generate Widgets**, which scaffolds language definitions and helpers, and **Check Widgets**, which checks their consistency with the catalog. The generated structures include the following. [Action implementations and registration](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.plugin/models/de.vimotest.plugin.plugin.mps#L593-L861) · [Check Widgets implementation](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.plugin/models/de.vimotest.plugin.plugin.mps#L9532-L9619)
   - Concrete `ViewWidget` / `SubComponentViewWidget` concepts (e.g., `CheckBoxWidget`)
   - `ViewWidgetFeature` concepts and tooltip-mnemonic indicator editor components (e.g., `CheckedFeature`, `CheckedFeature_Indication_EC`)
   - `ViewWidgetCommand` concepts and `getFeatureToOperateOn` behavior (e.g., `CheckCommand`)
   - Testing assertion concepts (`<Widget>Check`, `I<Widget>CheckValue`, `<Feature>CheckValue`) and action concepts (`<Command>CommandAction`)
   - Bidirectional concept-mapping helpers (`WidgetConceptMappingHelper`, `CommandConceptMappingHelper`)
   - Supporting roots: feature/command editor components, `<Widget>_Behavior`, `<Widget>Check_Constraints`, `I<Widget>CheckValue_SubstituteMenu`, inspector and expectation-cell editor components (full list in [§2.1](#21-generated-roots-per-definition))

   Generation is create-only: a root is created only if no root of that name exists, and existing roots are never updated. The two mapping helpers are the exception; every run deletes and rebuilds them. The [Widget Meta-DSL](Widget-Meta-DSL) guide explains the pipeline and which parts stay manual.
3. **MPS editor authors** use custom cells to draw checkboxes, radio buttons, dropdowns and tables in the projectional editor. A checkbox click or Space keypress edits the model through its accessor. [Checkbox implementation](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.mpswidgets.runtime/models/de.vimotest.mpswidgets.runtime.mps#L1199-L1500) · [Keyboard handling](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.mpswidgets.runtime/models/de.vimotest.mpswidgets.runtime.mps#L1910-L1970)

### Architecture & Relationship Diagram

```mermaid
flowchart LR
    subgraph MetaDSL["Meta-DSL: de.vimotest.widgetdsl & de.vimotest.widgetdsl.widgets"]
        WD["WidgetDefinition\n(e.g. CheckBox, TableView)"]
        WSC["WidgetSubComponentDefinition\n(e.g. TableColumn, RadioButton)"]
        WFR["WidgetFeatureDefinitionRef\n(inherentFeature: boolean)"]
        WFD["WidgetFeatureDefinition\n(e.g. Checked, Text, Enabled)"]
        CDR["CommandDefinitionRef"]
        CD["CommandDefinition\n(e.g. Check, SelectRow, Load)"]

        WD -->|"subComponents [0..*]"| WSC
        WSC -.->|"extends"| WD
        WD -->|"features [0..*]"| WFR
        WFR -->|"widgetFeature [1]"| WFD
        WD -->|"commands [0..*]"| CDR
        CDR -->|"command [1]"| CD
        CDR -->|"operatesOnFeature [0..1]"| WFD
        CDR -->|"canExecuteByFeature [0..1]"| WFD
    end

    subgraph Plugin["de.vimotest.plugin"]
        GEN["MetaNodeGenerators &\nWidgetChecker"]
    end

    subgraph ViewModel["de.vimotest.viewmodel & de.vimotest.viewmodel.testing"]
        VW["ViewWidget / SubComponentViewWidget\n(e.g. CheckBoxWidget, TableColumnWidget)"]
        VWF["ViewWidgetFeature\n(e.g. CheckedFeature)"]
        VWC["ViewWidgetCommand\n(e.g. CheckCommand)"]
        VCHK["ViewWidgetCheck & I*CheckValue\n(e.g. CheckBoxCheck, CheckedCheckValue)"]
        VACT["ViewWidgetCommandAction\n(de.vimotest.viewmodel.testing)"]

        VW -->|"named feature child, e.g. checkedFeature [1]"| VWF
        VW -->|"named command child, e.g. checkCommand [0..1]"| VWC
        VCHK -.->|"verifies features via\nchecks [1..*]"| VWF
        VACT -->|"widget [0..1]"| VW
    end

    subgraph MPSWidgets["de.vimotest.mpswidgets & runtime"]
        CELLS["EditorCell_CheckBox / EditorCell_ComboBox\nEditorCell_RadioButton / EditorCell_CustomCellsTable"]
        CMCB["CellModel_CheckBox &\nButtonCellModelCreator"]
    end

    MetaDSL -->|"scaffolds & checks"| GEN
    GEN -->|"generates / validates"| ViewModel
    VW -->|"createEditorCell()"| CELLS
    VCHK -->|"applyOn*()"| CELLS
    CMCB -->|"editor definitions"| ViewModel
```

---

## 2. `de.vimotest.widgetdsl` Metamodel Reference

The language declares dependencies on `jetbrains.mps.lang.editor` and `de.vimotest.types`. Its concepts use MPS core supertypes. The module descriptor has an empty extended-languages list and registers no generator. The template model on disk contains an empty `main` mapping configuration. The typesystem aspect is also empty. [Module descriptor](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.widgetdsl/de.vimotest.widgetdsl.mpl) · [Concept declarations](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.widgetdsl/models/de.vimotest.widgetdsl.structure.mps#L67-L284) · [Template model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.widgetdsl/generator/templates/de.vimotest.widgetdsl.generator.templates%40generator.mps) · [Typesystem aspect](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.widgetdsl/models/de.vimotest.widgetdsl.typesystem.mps)

### Concept Summary

| Concept | Rootable | Alias | Virtual Package | Supertype / Interfaces |
|---|---|---|---|---|
| `WidgetDefinition` | Yes | `widget` | `widgets` | `BaseConcept`, `INamedConcept` |
| `WidgetSubComponentDefinition` | No | `sub component` | `widgets` | `WidgetDefinition` |
| `WidgetFeatureDefinition` | Yes | `feature` | `features` | `BaseConcept`, `INamedConcept` |
| `WidgetFeatureDefinitionRef` | No | `feature ref` | `features` | `BaseConcept` |
| `CommandDefinition` | Yes | `command` | `commands` | `BaseConcept`, `INamedConcept` |
| `CommandDefinitionRef` | No | `command ref` | `commands` | `BaseConcept` |

---

### `WidgetDefinition`
Rootable concept declaring a logical UI widget type (which maps to `<Name>Widget` in `de.vimotest.viewmodel` and `<Name>Check` / `I<Name>CheckValue` in `de.vimotest.viewmodel.testing`).

- **Extends**: `BaseConcept`
- **Implements**: `INamedConcept`
- **Properties**:
  - `name` (`string`, inherited from `INamedConcept`) — Canonical PascalCase widget name (e.g., `CheckBox`, `TableView`).
  - `shortName` (`string`) — Human-readable editor alias used for generated concept aliases (e.g., `"check " + shortName` for `<Widget>Check`).
  - `package` (`string`) — Virtual package path used when generating and checking target concepts (e.g., `"widgets.standard"`).
- **Children**:
  - `features` : `WidgetFeatureDefinitionRef` [`0..*`] (ordered) — Supported features of the widget.
  - `commands` : `CommandDefinitionRef` [`0..*`] (ordered) — Supported commands of the widget.
  - `subComponents` : `WidgetSubComponentDefinition` [`0..*`] (ordered) — Nested child widget definitions (e.g., columns or radio buttons).
- **Behavior (`WidgetDefinition__BehaviorDescriptor`)**:
  - Constructor (`___init___`): Initializes `package` to `"widgets"`.
  - `isSubComponent(): boolean`: Returns `true` if the node is an instance of `WidgetSubComponentDefinition`.
- **Editor (`WidgetDefinition_Editor` -> `WidgetDefinition_EC`)**:
  - Renders `widget <name>` followed by indented lines for `short name: <shortName>`, `package: <package>` (only shown when the node is the containing root), `features:`, `commands:`, and `sub components:` (only shown when the node is the containing root).

### `WidgetSubComponentDefinition`
Declares a child widget owned by a composite `WidgetDefinition` (maps to a `SubComponentViewWidget` subclass in `de.vimotest.viewmodel` and requires the parent widget to implement `IViewWidgetComposite` and its check to implement `IViewWidgetCheckComposite`).

- **Extends**: `WidgetDefinition`
- **Properties**:
  - Inherits `name`, `shortName`, `package`, and children `features`, `commands`, `subComponents` from `WidgetDefinition`.
  - `isMany` (`boolean`) — When `true`, the parent widget aggregates multiple instances (`[0..*]` / pluralized link name ending in `Widgets`, such as `tableColumnWidgets`, `treeColumnWidgets`, or `radioButtonWidgets`); when `false`, a singular subcomponent. Only `WidgetChecker` reads it. The generators create neither the parent link nor the sub-check link; both are maintained by hand.
  - `package` is not editable in the main editor (the `package:` line appears only on roots), so sub-components keep the constructor default `widgets`. `WidgetGenerator` generates sub-components like widgets: the concept extends `ViewWidget`, and `SubComponentViewWidget` must be set by hand.
- **Editor & Inspector**:
  - Main editor embeds `WidgetDefinition_EC` horizontally and appends a read-only `[*]` indicator when `isMany` is `true`.
  - Inspector editor exposes `isMany: <isMany>`.

### `WidgetFeatureDefinition`
Rootable concept declaring a reusable widget capability/property (maps to `<Name>Feature` in `de.vimotest.viewmodel` and `<Name>CheckValue` in `de.vimotest.viewmodel.testing`).

- **Extends**: `BaseConcept`
- **Implements**: `INamedConcept`
- **Properties**:
  - `name` (`string`, inherited from `INamedConcept`) — Feature name (e.g., `Checked`, `Visibility`).
  - `defaultSupported` (`boolean`) — Shown in the editor, but no generator or checker reads it. Per-widget default support is expressed with `WidgetFeatureDefinitionRef.inherentFeature`.
  - `shortName` (`string`) — Concept alias and tooltip text fragment (rendered in `<Name>Feature_Indication_EC` as `"supports " + shortName`).
  - `tooltipMnemonic` (`string`) — Compact 1–2 character badge displayed in the ViewModel feature-indication editor (e.g., `C`, `V`, `E`, `tc`).
  - `tooltipMnemonicColor` (`_Colors_Enum` from `jetbrains.mps.lang.editor`) — Background color of the mnemonic badge (default `none`). `WidgetFeatureGenerator` sets the foreground to `white` for `black`, `darkBlue`, `darkGray`, `darkGreen` and `darkMagenta`, and to `black` for all other values.
- **Editor (`WidgetFeatureDefinition_Editor`)**:
  - Renders `feature <name>` followed by indented lines for `default supported <defaultSupported>`, `short name <shortName>`, and `mnemonic <tooltipMnemonic> with color <tooltipMnemonicColor>`.

### `WidgetFeatureDefinitionRef`
Associates a `WidgetDefinition` with a `WidgetFeatureDefinition`.

- **Extends**: `BaseConcept`
- **Properties**:
  - `inherentFeature` (`boolean`) marks a feature that the widget supports by default. The widget behavior reports inherent support, and the scaffolded widget check initializes the corresponding check value. An individual feature can override inherent support, for example when a static label has no ViewModel text property. [Feature constraints](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.constraints.mps#L365-L430) · [Check initialization](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.plugin/models/de.vimotest.plugin.plugin.mps#L6170-L6260)
- **References**:
  - `widgetFeature` -> `WidgetFeatureDefinition` [`1`] — The referenced feature definition.
- **Editor & Inspector**:
  - Main editor renders `-> <widgetFeature.name>` plus `(inherent)` in gray italic when `inherentFeature` is `true`.
  - Inspector editor exposes `inherent feature: <inherentFeature>`.

### `CommandDefinition`
Rootable concept declaring a user interaction command (maps to `<Name>Command` in `de.vimotest.viewmodel` and `<Name>CommandAction` in `de.vimotest.viewmodel.testing`).

- **Extends**: `BaseConcept`
- **Implements**: `INamedConcept`
- **Properties**:
  - `name` (`string`, inherited from `INamedConcept`) — Command name (e.g., `Check`, `Click`, `FillText`).
  - `shortName` (`string`) — Alias used in editors and generated concepts (e.g., `"fill text"`).
- **Editor (`CommandDefinition_Editor`)**:
  - Renders `command <name>` and an indented line `short name <shortName>`.
- **Known defect**: `CommandGenerator` names a newly created command structure concept `<Name>Command_Behavior` instead of `<Name>Command`. Rename it by hand ([details](Widget-Meta-DSL#8-limitations-and-pitfalls)).

### `CommandDefinitionRef`
Associates a `WidgetDefinition` with a `CommandDefinition` and optionally links it to the widget features it modifies and depends on.

- **Extends**: `BaseConcept`
- **References**:
  - `command` -> `CommandDefinition` [`1`] — The supported command.
  - `operatesOnFeature` -> `WidgetFeatureDefinition` [`0..1`] — The widget feature mutated/targeted by the command (used by `CommandGenerator` to generate `getFeatureToOperateOn()` in `<Name>Command_Behavior` and feature-support guards in `<Name>CommandAction_Behavior.canReferenceWidget()`). The ViewModel checking rule `check_ViewWidgetCommand` uses `getFeatureToOperateOn()` to report *"Command X needs supported feature: Y"*. A command without any `operatesOnFeature` gets no `<Name>Command_Behavior`.
  - `canExecuteByFeature` -> `WidgetFeatureDefinition` [`0..1`] records the execution condition in the catalog. The standard widget commands all name `Enabled`. The plugin derives its generated target-feature lookup and action eligibility checks from `operatesOnFeature`. [Catalog reference scopes](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.widgetdsl/models/de.vimotest.widgetdsl.constraints.mps#L180-L225) · [Action generation](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.plugin/models/de.vimotest.plugin.plugin.mps#L12372-L12560)
- **Constraints (`CommandDefinitionRef_Constraints`)**:
  - Both `operatesOnFeature` and `canExecuteByFeature` scopes are restricted via `ListScope.forNamedElements(...)` to the `WidgetFeatureDefinition` targets declared in the enclosing parent `WidgetDefinition`'s `features` children.
- **Editor & Inspector**:
  - Main editor renders `-> <command.name>`, optionally followed inline by `operates on feature <operatesOnFeature.name>` (gray italic) and on a new indented line by `can execute by feature: <canExecuteByFeature.name>` (gray italic).
  - Inspector editor exposes `operates on: <operatesOnFeature>` and `can execute by: <canExecuteByFeature>`.

### 2.1 Generated Roots per Definition

Root names that **Generate Widgets** creates when missing. `<N>` = definition name, `<P>` = widget `package`. Model names are abbreviated: `vm` = `de.vimotest.viewmodel`, `vmt` = `de.vimotest.viewmodel.testing`. The [Widget Meta-DSL guide](Widget-Meta-DSL#43-what-is-generated) describes the generated contents.

| Definition | Root name | Kind | Model | Virtual package |
|---|---|---|---|---|
| Feature | `<N>Feature` | ConceptDeclaration (extends `ViewWidgetFeature`) | `vm.structure` | `features` |
| Feature | `<N>Feature_Indication_EC` | EditorComponentDeclaration | `vm.editor` | `features` |
| Feature | `<N>CheckValue` | ConceptDeclaration (extends `WidgetFeatureCheckValue`) | `vmt.structure` | `test.assert._checkvalues` |
| Feature | `<N>CheckValue_expectationCell_EC` | EditorComponentDeclaration | `vmt.editor` | `test.assert._checkvalues` |
| Widget / sub-component | `<N>Widget` | ConceptDeclaration (extends `ViewWidget`) | `vm.structure` | `<P>` |
| Widget / sub-component | `<N>Widget_Features_EC`, `<N>Widget_Commands_EC` | EditorComponentDeclaration | `vm.editor` | `<P>` |
| Widget / sub-component | `<N>Widget_Behavior` | ConceptBehavior | `vm.behavior` | `<P>` |
| Widget / sub-component | `I<N>CheckValue` | InterfaceConceptDeclaration (extends `IWidgetCheckValue`) | `vmt.structure` | `test.assert.<P>` |
| Widget / sub-component | `I<N>CheckValue_SubstituteMenu` | SubstituteMenu | `vmt.editor` | `test.assert.<P>` |
| Widget / sub-component | `I<N>CheckValue_Behavior` | ConceptBehavior (abstract `applyOn<N>`) | `vmt.behavior` | `test.assert.<P>` |
| Widget / sub-component | `<N>Check` | ConceptDeclaration (extends `ViewWidgetCheck`, `checks [1..*]`) | `vmt.structure` | `test.assert.<P>` |
| Widget / sub-component | `<N>Check_Constraints` | ConceptConstraints (`can be child`) | `vmt.constraints` | `test.assert.<P>` |
| Widget / sub-component | `<N>Check_Inspector_Checks_EC` | EditorComponentDeclaration | `vmt.editor` | `test.assert.<P>` |
| Widget / sub-component | `<N>Check_Behavior` | ConceptBehavior | `vmt.behavior` | `test.assert.<P>` |
| Command | `<N>Command` | ConceptDeclaration (extends `ViewWidgetCommand`) | `vm.structure` | `commands` |
| Command | `<N>Command_Behavior` (only with `operatesOnFeature`) | ConceptBehavior | `vm.behavior` | `commands` |
| Command | `<N>CommandAction` | ConceptDeclaration (extends `ViewWidgetCommandAction`) | `vmt.structure` | `test.actions` |
| Command | `<N>CommandAction_Behavior` | ConceptBehavior | `vmt.behavior` | `test.actions` |
| Whole catalog | `WidgetConceptMappingHelper`, `CommandConceptMappingHelper` | ClassConcept (rebuilt every run) | `vmt.behavior` | `util.widgets` |

Packages and aliases can be changed by hand after generation. For example, the command actions now live in `test.actions.base`.

---

## 3. Standard Widget Catalog (`de.vimotest.widgetdsl.widgets`)

The catalog model sets `doNotGenerate = true`. It declares 10 top-level widgets, three nested subcomponents, 13 features and six commands. [Standard widget catalog](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.widgetdsl.widgets/models/de.vimotest.widgetdsl.widgets.mps)

### Widget Features (`WidgetFeatureDefinition`)

*(All 13 standard features leave `defaultSupported` at its default `false` in the model; per-widget availability is declared via `WidgetFeatureDefinitionRef`.)*

| Name | `shortName` | `tooltipMnemonic` | `tooltipMnemonicColor` | Meaning / Role in ViewModels |
|---|---|---|---|---|
| `Checked` | `is checked` | `C` | `lightBlue` | Boolean or tri-state (`NullableBoolean`) check state of a toggleable control |
| `Visibility` | `visibility` | `V` | `lightGray` | Whether the widget or subcomponent is visible in the UI |
| `Enabled` | `enabled` | `E` | `darkGray` | Whether the widget or subcomponent is enabled/interactive |
| `Text` | `text` | `T` | *(unset / default)* | Displayed or editable text (`SingleOrMultiLineString`) |
| `ImageSource` | `image source` | `I` | `magenta` | Bound `ImageDefinition` (and optional `ClosedImageSet`) for an image widget |
| `SelectedRow` | `selected row` | `s` | `orange` | Currently selected row(s) in row-based containers (`ListView`, `TableView`, `TreeView`) |
| `WidgetListRows` | `widget rows` | `r` | `darkGray` | Row collection and row-handle metadata (`IRowBasedFeature`) for `ListView` |
| `WidgetTreeRows` | `widget rows` | `r` | `darkGray` | Hierarchical row collection and `TreeRowLevelCustomFeature` for `TreeView` |
| `WidgetTableRows` | `widget rows` | `r` | `darkGray` | Tabular row collection (`IRowBasedFeature`) for `TableView` |
| `ComboBoxEntries` | `entries` | `e` | `darkGray` | Available choice entries (`ComboBoxEntry*`, `isFixedEnumeration`, display-value config) |
| `SelectedEntry` | `selected choice` | `s` | `orange` | Currently selected choice entry in `ComboBox` or `RadioButtonGroup` |
| `ToolTip` | `tooltip` | `t` | `gray` | Optional tooltip text (`SingleOrMultiLineString`) |
| `TextColor` | `text color` | `tc` | `magenta` | Text color code (`defaultColorCode`) |

### Commands (`CommandDefinition`)

| Name | `shortName` | Meaning |
|---|---|---|
| `Check` | `check` | Toggles or sets the check state of a `CheckBox` |
| `Click` | `click` | Invokes a click action on a `Button` |
| `FillText` | `fill text` | Enters text into a `TextBox` or editable `ComboBox` |
| `Load` | `load view` | ViewModel-level command (`LoadCommand` / `LoadCommandAction`) to load/initialize a ViewModel; not attached to a specific widget via `CommandDefinitionRef`. `LoadCommand` extends `AbstractParameterizedCommand`, not `ViewWidgetCommand` |
| `SelectRow` | `select row` | Selects a row in a `ListView`, `TableView`, or `TreeView` |
| `SelectEntry` | `select entry` | Selects an entry in a `ComboBox` or `RadioButtonGroup` |

### Widget Definitions (`WidgetDefinition` & `WidgetSubComponentDefinition`)

| Widget | `shortName` | `package` | Inherent Features | Optional Features | Supported Commands (`operatesOn` / `canExecuteBy`) | SubComponents (`isMany`) |
|---|---|---|---|---|---|---|
| `CheckBox` | `checkbox` | `widgets.checkbox` | `Checked` | `Text`, `Visibility`, `Enabled` | `Check` (`Checked` / `Enabled`) | *None* |
| `Label` | `label` | `widgets.standard` | `Text` | `Enabled`, `Visibility`, `ToolTip`, `TextColor` | *None* | *None* |
| `TextBox` | `textbox` | `widgets.standard` | `Text` | `Visibility`, `Enabled` | `FillText` (`Text` / `Enabled`) | *None* |
| `Button` | `button` | `widgets.standard` | *None* | `Text`, `Enabled`, `Visibility` | `Click` (*none* / `Enabled`) | *None* |
| `Image` | `image` | `widgets.image` | `ImageSource` | `Enabled`, `Visibility` | *None* | *None* |
| `ComboBox` | `combobox` | `widgets.choices` | `ComboBoxEntries`, `SelectedEntry` | `Text`, `Visibility`, `Enabled` | `SelectEntry` (`SelectedEntry` / `Enabled`), `FillText` (`Text` / `Enabled`) | *None* |
| `RadioButtonGroup` | `radio button group` | `widgets.choices` | `SelectedEntry` | `Visibility`, `Enabled` | `SelectEntry` (`SelectedEntry` / `Enabled`) | `RadioButton` (`true`) |
| `ListView` | `list view` | `widgets.structures` | `WidgetListRows` | `SelectedRow`, `Visibility`, `Enabled` | `SelectRow` (`SelectedRow` / `Enabled`) | *None* |
| `TableView` | `table view` | `widgets.structures` | `WidgetTableRows` | `SelectedRow`, `Visibility`, `Enabled` | `SelectRow` (`SelectedRow` / `Enabled`) | `TableColumn` (`true`) |
| `TreeView` | `tree view` | `widgets.structures` | `WidgetTreeRows` | `SelectedRow`, `Visibility`, `Enabled` | `SelectRow` (`SelectedRow` / `Enabled`) | `TreeColumn` (`true`) |

#### SubComponent Details

| Parent Widget | SubComponent Name | `shortName` | `package` | `isMany` | Inherent Features | Optional Features | Commands |
|---|---|---|---|---|---|---|---|
| `RadioButtonGroup` | `RadioButton` | `radio button` | `widgets` | `true` | *None* | `Visibility`, `Enabled` | *None* |
| `TableView` | `TableColumn` | `table column` | `widgets` | `true` | *None* | `Text`, `Visibility`, `Enabled` | *None* |
| `TreeView` | `TreeColumn` | `tree column` | `widgets` | `true` | *None* | `Text`, `Visibility`, `Enabled` | *None* |

---

## 4. `de.vimotest.mpswidgets` & Runtime Reference

### Language `de.vimotest.mpswidgets`

The language extends `jetbrains.mps.lang.editor` and declares `de.vimotest.mpswidgets.runtime` as its runtime. [Language descriptor](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.mpswidgets/de.vimotest.mpswidgets.mpl#L159-L165)

#### Concepts (`2`)

1. **`CellModel_CheckBox`** (virtual package `checkbox`)
   - **Alias**: `checkbox`
   - **Short Description**: `checkbox <{property}>`
   - **Extends**: `jetbrains.mps.lang.editor.structure.CellModel_Property`
   - **Kind / Stub**: `ConceptKind.IMPLEMENTATION_WITH_STUB`, `StaticScope.GLOBAL`, stub concept `StubCellModel_CheckBox`.
   - The scope for `propertyDeclaration` offers Boolean properties of the concept edited by the enclosing `BaseEditorComponent`. [Checkbox reference scope](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.mpswidgets/models/de.vimotest.mpswidgets.constraints.mps#L130-L218)
   - **Editor**:
     - Main (`CellModel_CheckBox_EditorBuilder_a`): horizontal collection rendering `checkbox`, `_OpenTag`, `{ <propertyDeclaration.name> }` (with `CellModel_Property` styling), and `_CloseTag`.
     - Inspector (`CellModel_CheckBox_InspectorBuilder_a`): embeds `jetbrains.mps.lang.editor.editor._CellModel_Common`.
   - The `reduce_CellModel_CheckBox` template builds a `PropertyAccessor(node, property, false, false)` and returns `EditorCell_CheckBox.create(editorContext, propertyAccessor, node)`. Its mapping runs strictly together with the MPS editor generator mapping. [Reduction template](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.mpswidgets/generator/templates/de.vimotest.mpswidgets.generator.templates%40generator.mps) · [Mapping priority](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.mpswidgets/de.vimotest.mpswidgets.mpl#L78-L94)

2. **`StubCellModel_CheckBox`** (virtual package `checkbox`)
   - **Extends**: `CellModel_CheckBox`
   - **Implements**: `jetbrains.mps.lang.core.structure.IStubForAnotherConcept`
   - MPS declares the stub as a concrete concept extending the checkbox cell model. [Cell model and stub declarations](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.mpswidgets/models/de.vimotest.mpswidgets.structure.mps#L35-L52)
   - **Editor & Menu**: Displays `ImplementationRemovedInStubMessage` and declares an empty `StubCellModel_CheckBox_SubstituteMenu`.

#### Behavior Helper: `ButtonCellModelCreator`
Located in `de.vimotest.mpswidgets.behavior.ButtonCellModelCreator`:
- `public static EditorCell createButtonCellModel(EditorContext context, SNode node, String text, _FunctionTypes._void_P0_E0 actionLambda)`
  - Creates a read-only `EditorCell_Constant` styled with `FONT_SIZE = 10`, `BACKGROUND_COLOR = MPSColors.LIGHT_GRAY`, `DRAW_BORDER = true`, and 1-space horizontal padding (`PADDING_LEFT` / `PADDING_RIGHT`), with a `CellActionType.CLICK` handler that invokes `actionLambda`.
  - Used in `de.vimotest.viewmodel.testing` editors for inline `(+)` action buttons (e.g., adding rows, combo-box entries, or widget checks).

---

### Runtime Solution `de.vimotest.mpswidgets.runtime`

The runtime depends on `MPS.Editor`, `jetbrains.mps.lang.editor.table.runtime`, `jetbrains.mps.editor.runtime`, `jetbrains.mps.ide.platform` and `de.vimotest.types`. [Runtime descriptor](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.mpswidgets.runtime/de.vimotest.mpswidgets.runtime.msd#L13-L19) · [Runtime cell implementations](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.mpswidgets.runtime/models/de.vimotest.mpswidgets.runtime.mps)

#### Runtime Classes & Interfaces

| Type | Kind / Supertype | Purpose & Key API |
|---|---|---|
| `EditorCell_CheckBox` | `class extends EditorCell_Basic` | Custom 2-state or tri-state (`null`) checkbox cell rendered via `Graphics2D`. Factory: `EditorCell_CheckBox.create(EditorContext, ModelAccessor, SNode)` (registers clean property dependencies). Tri-state support is auto-detected via `modelAccessor.isValidText(null)`. Supports mouse click (`processMousePressed`), Space key (`doProcessKeyTyped`), `toggle()`, `setChecked(boolean)`, `setDrawOpaque(boolean)` (draws light-gray stroke for invisible-widget test previews), and EDT write-action commits for `TransactionalModelAccessor`. |
| `EditorCell_RadioButton` | `class extends EditorCell_Basic` | Custom circular radio button cell rendered via `Graphics2D` (`drawOval` / `fillOval`). Factory: `EditorCell_RadioButton.create(EditorContext, ModelAccessor, SNode, String mySymbolToSet)`. Checked state matches `mySymbolToSet.equals(modelAccessor.getText())`. Mouse press or Space key sets `isChecked = true` and commits `mySymbolToSet` to `modelAccessor` in EDT; supports `setDrawOpaque(boolean)` for visibility previews. |
| `EditorCell_ComboBox` | `class extends EditorCell_Collection` | Horizontal collection wrapping a `labelCell` (`EditorCell`, e.g., `EditorCell_Property` or `SelectedEntryFeature_selectedEntries_EC`) and an inner `DropDownButtonCell` (`EditorCell_Basic`). Draws a 1px bounding rectangle (`paintContent`) and a square dropdown button with a filled downward triangle (`GeneralPath`) that highlights on hover and opens MPS's substitute chooser (`activateNodeSubstituteChooser(unwrap(myLabelCell), true, false)`) on click. Provides `updateLabelCell(EditorCell)`, `openMenu()`, `getLabelCell()`, and `getButtonCell()`. |
| `EditorCell_CustomCellsTable` | `class extends EditorCell_Collection` | Vertical grid table cell adapted from MPS 2024.1 `EditorCell_Table` so cells are supplied as arbitrary `EditorCell`s via `CustomCellsTableModel.getCellAt(row, column, context)`. Supports `createTable(...)`, `updateTableModel(CustomCellsTableModel)`, `addTableRowModifier(ITableRowModifier)` (skips header row 0), gray grid-line rendering (`paintCell`), empty placeholders (`<<emptyTable>>`, `<<emptyRow>>`), row/column insert & delete actions, and column selection (`SelectColumnAction`). Used by `ListViewWidget`, `TableViewWidget`, and `TreeViewWidget` via `ColumnDefinitionsTableModel`. |
| `CustomCellsTableModel` | `interface` | Table model contract: `getColumnCount()`, `getRowCount()`, `getCellAt(int row, int column, EditorContext context)`, `getRowCellNodeOwner(int rowNumber)`, `insertRow(int)`, `deleteRow(int)`, `insertColumn(int)`, `deleteColumn(int)`, `createElement(int row, int column)`, `getMaxColumnWidth(int columnNumber)`. |
| `CustomCellsTableColumnSelection` | `class extends AbstractMultipleSelection` | Multi-cell column selection for `EditorCell_CustomCellsTable`. Supports `SELECT_UP` and `COPY` (to clipboard via `CopyPasteUtil`), disables `CUT`/`PASTE`, and serializes column number via `SelectionInfoImpl`. |
| `ITableRowModifier` | `interface` | Row post-processing callback (`void modifyRow(EditorCell_Collection rowCellCollection, int rowIndex)`) applied to data rows in `EditorCell_CustomCellsTable`. |
| `CustomCellsColumnNotFoundException` | `class extends Exception` *(package-private)* | Thrown by `EditorCell_CustomCellsTable.getColumnCells(int)` if a row does not contain a cell at the requested column index (`getIndex()`). |

`LabelWidget`, `TextBoxWidget`, `ButtonWidget` and `ImageWidget` use standard MPS editor cells. The image widget obtains its icon through `ImageDefinition.createSwingLabelWithImage()` and displays it in an `EditorCell_Image`. [Image widget and image loading](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.behavior.mps#L1672-L2018)
