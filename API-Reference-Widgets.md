# Widgets & Meta-DSL API Reference

This page documents ViMoTest's widget architecture across four modules in `mps-vimotest/languages/`:

| Module | Kind | UUID | Role |
|---|---|---|---|
| `de.vimotest.widgetdsl` | Language | `9a43c831-bbd9-4521-b233-9f7d6522a85c` | Meta-DSL for declaring abstract widget, feature, and command definitions |
| `de.vimotest.widgetdsl.widgets` | Solution | `f53d971e-2fbc-4c6a-85a7-f2a681f2712b` | Non-generated catalog (`doNotGenerate = true`) defining ViMoTest's standard widgets, features, and commands |
| `de.vimotest.mpswidgets` | Language | `779e9fc4-5168-49e7-b541-bfe5ba91a814` | MPS editor-language extension providing custom cell models and button helpers |
| `de.vimotest.mpswidgets.runtime` | Solution | `79d38a3b-c7d9-48fe-86ef-ab311632763c` | Runtime Swing/AWT-backed MPS `EditorCell` implementations for projectional widget rendering |

---

## 1. Design Intent

ViMoTest separates **what a UI widget logically represents** from both **concrete ViewModel AST nodes** and **target UI toolkits** (Swing, JavaFX, Qt, WinUI, etc.):

1. **UI-Framework-Independent ViewModels**: Following the Model-View-ViewModel (MVVM) pattern, ViMoTest models GUIs as abstract ViewModel data structures (`de.vimotest.viewmodel`) and Given/When/Then test specifications (`de.vimotest.viewmodel.testing`) rather than toolkit-specific controls. ViewModels compile into target-language code (such as Java and C++) without coupling View-Logic or tests to a concrete GUI framework.
2. **Declarative Meta-DSL (`de.vimotest.widgetdsl` + `de.vimotest.widgetdsl.widgets`)**: Instead of manually keeping widget concepts, feature concepts, command concepts, check concepts, and mapping helpers synchronized across `de.vimotest.viewmodel` and `de.vimotest.viewmodel.testing`, ViMoTest models widgets declaratively in the `0_metadsl` layer (`de.vimotest.widgetdsl.widgets`). The `de.vimotest.plugin` generators (`GenerateWidgets_Action`, `WidgetGenerator`, `WidgetFeatureGenerator`, `CommandGenerator`, `TestWidgetSupportGenerator`, `TestWidgetFeatureSupportGenerator`, `HelperClassesGenerator`) and consistency checker (`WidgetChecker` via `CheckWidgets_Action`) read this catalog to scaffold and validate:
   - Concrete `ViewWidget` / `SubComponentViewWidget` concepts (e.g., `CheckBoxWidget`)
   - `ViewWidgetFeature` concepts and tooltip-mnemonic indicator editor components (e.g., `CheckedFeature`, `CheckedFeature_Indication_EC`)
   - `ViewWidgetCommand` concepts and `getFeatureToOperateOn` behavior (e.g., `CheckCommand`)
   - Testing assertion concepts (`<Widget>Check`, `I<Widget>CheckValue`, `<Feature>CheckValue`) and action concepts (`<Command>CommandAction`)
   - Bidirectional concept-mapping helpers (`WidgetConceptMappingHelper`, `CommandConceptMappingHelper`)
3. **Rich Visual Projectional Editors (`de.vimotest.mpswidgets` + `de.vimotest.mpswidgets.runtime`)**: Inside JetBrains MPS, ViewModels and test assertions should look and behave like interactive UI mockups (clickable checkboxes, radio buttons, combo-box dropdowns, tables/trees, and action buttons). Because MPS's standard `jetbrains.mps.lang.editor` focuses on text and basic property cells, `de.vimotest.mpswidgets` extends `jetbrains.mps.lang.editor` and `de.vimotest.mpswidgets.runtime` supplies custom `EditorCell_Basic` / `EditorCell_Collection` implementations painted with Java2D (`Graphics2D`) and bound to MPS `ModelAccessor`s.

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

        VW -->|"features [1]"| VWF
        VW -->|"commands [0..1]"| VWC
        VCHK -.->|"verifies features via\nchecks [0..* / 1..*]"| VWF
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

- **Language UUID**: `9a43c831-bbd9-4521-b233-9f7d6522a85c`
- **Extended Languages**: `jetbrains.mps.lang.core`
- **Dependencies**: `jetbrains.mps.lang.editor`, `de.vimotest.types`
- **Generator**: `de.vimotest.widgetdsl.generator.templates@generator` contains an empty `MappingConfiguration` (`main`); code/concept generation is performed instead by `de.vimotest.plugin`.
- **Typesystem**: Empty `TypesystemDescriptor`.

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
  - `isMany` (`boolean`) — When `true`, the parent widget aggregates multiple instances (`[0..*]` / pluralized link name ending in `Widgets`, such as `tableColumnWidgets`, `treeColumnWidgets`, or `radioButtonWidgets`); when `false`, a singular subcomponent.
- **Editor & Inspector**:
  - Main editor embeds `WidgetDefinition_EC` horizontally and appends a read-only `[*]` indicator when `isMany` is `true`.
  - Inspector editor exposes `isMany: <isMany>`.

### `WidgetFeatureDefinition`
Rootable concept declaring a reusable widget capability/property (maps to `<Name>Feature` in `de.vimotest.viewmodel` and `<Name>CheckValue` in `de.vimotest.viewmodel.testing`).

- **Extends**: `BaseConcept`
- **Implements**: `INamedConcept`
- **Properties**:
  - `name` (`string`, inherited from `INamedConcept`) — Feature name (e.g., `Checked`, `Visibility`).
  - `defaultSupported` (`boolean`) — Indicates whether the feature is supported by default on widgets.
  - `shortName` (`string`) — Concept alias and tooltip text fragment (rendered in `<Name>Feature_Indication_EC` as `"supports " + shortName`).
  - `tooltipMnemonic` (`string`) — Compact 1–2 character badge displayed in the ViewModel feature-indication editor (e.g., `C`, `V`, `E`, `tc`).
  - `tooltipMnemonicColor` (`_Colors_Enum` from `jetbrains.mps.lang.editor`) — Background color of the mnemonic badge; `WidgetFeatureGenerator` selects `white` or `black` foreground automatically for readability.
- **Editor (`WidgetFeatureDefinition_Editor`)**:
  - Renders `feature <name>` followed by indented lines for `default supported <defaultSupported>`, `short name <shortName>`, and `mnemonic <tooltipMnemonic> with color <tooltipMnemonicColor>`.

### `WidgetFeatureDefinitionRef`
Associates a `WidgetDefinition` with a `WidgetFeatureDefinition`.

- **Extends**: `BaseConcept`
- **Properties**:
  - `inherentFeature` (`boolean`) — Marks whether the feature is an intrinsic, always-present property of the widget (causes `hasFeatureInherentSupport()` to return `true` in `de.vimotest.viewmodel` and auto-adds `<Feature>CheckValue` in `<Widget>Check`'s constructor in `de.vimotest.viewmodel.testing`).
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

### `CommandDefinitionRef`
Associates a `WidgetDefinition` with a `CommandDefinition` and optionally links it to the widget features it modifies and depends on.

- **Extends**: `BaseConcept`
- **References**:
  - `command` -> `CommandDefinition` [`1`] — The supported command.
  - `operatesOnFeature` -> `WidgetFeatureDefinition` [`0..1`] — The widget feature mutated/targeted by the command (used by `CommandGenerator` to generate `getFeatureToOperateOn()` on `<Name>Command` and feature-support guards in `<Name>CommandAction.canReferenceWidget()`).
  - `canExecuteByFeature` -> `WidgetFeatureDefinition` [`0..1`] — The widget feature governing whether the command can execute (e.g., `Enabled`).
- **Constraints (`CommandDefinitionRef_Constraints`)**:
  - Both `operatesOnFeature` and `canExecuteByFeature` scopes are restricted via `ListScope.forNamedElements(...)` to the `WidgetFeatureDefinition` targets declared in the enclosing parent `WidgetDefinition`'s `features` children.
- **Editor & Inspector**:
  - Main editor renders `-> <command.name>`, optionally followed inline by `operates on feature <operatesOnFeature.name>` (gray italic) and on a new indented line by `can execute by feature: <canExecuteByFeature.name>` (gray italic).
  - Inspector editor exposes `operates on: <operatesOnFeature>` and `can execute by: <canExecuteByFeature>`.

---

## 3. Standard Widget Catalog (`de.vimotest.widgetdsl.widgets`)

Model reference: `r:5ff2bc6a-6b5a-4857-b90b-1da477d1b173(de.vimotest.widgetdsl.widgets)` (`doNotGenerate = true`).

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
| `Load` | `load view` | ViewModel-level command (`LoadCommand` / `LoadCommandAction`) to load/initialize a ViewModel; not attached to a specific widget via `CommandDefinitionRef` |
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

- **Language UUID**: `779e9fc4-5168-49e7-b541-bfe5ba91a814`
- **Extended Languages**: `jetbrains.mps.lang.editor` (explicit in `.mpl`), `jetbrains.mps.lang.core` (supertype dependency in `StructureAspectDescriptor`)
- **Runtime Dependency**: `de.vimotest.mpswidgets.runtime`

#### Concepts (`2`)

1. **`CellModel_CheckBox`** (virtual package `checkbox`)
   - **Alias**: `checkbox`
   - **Short Description**: `checkbox <{property}>`
   - **Extends**: `jetbrains.mps.lang.editor.structure.CellModel_Property`
   - **Kind / Stub**: `ConceptKind.IMPLEMENTATION_WITH_STUB`, `StaticScope.GLOBAL`, stub concept `StubCellModel_CheckBox`.
   - **Constraints (`CellModel_CheckBox_Constraints`)**: Restricts `relationDeclaration` (inherited from `CellModel_WithRole`) to `PropertyDeclaration`s of the enclosing `BaseEditorComponent`'s edited concept whose `dataType` is `boolean`.
   - **Editor**:
     - Main (`CellModel_CheckBox_EditorBuilder_a`): horizontal collection rendering `checkbox`, `_OpenTag`, `{ <propertyDeclaration.name> }` (with `CellModel_Property` styling), and `_CloseTag`.
     - Inspector (`CellModel_CheckBox_InspectorBuilder_a`): embeds `jetbrains.mps.lang.editor.editor._CellModel_Common`.
   - **Generator (`reduce_CellModel_CheckBox`)**: Runs strictly together with `jetbrains.mps.lang.editor#1129914002149`. Generates a factory method creating a `PropertyAccessor(node, property, false, false)` and returning `EditorCell_CheckBox.create(editorContext, propertyAccessor, node)`, plus `template_cellSetupBlock` and `template_EditorCellModel_CommonMethods`.

2. **`StubCellModel_CheckBox`** (virtual package `checkbox`)
   - **Extends**: `CellModel_CheckBox`
   - **Implements**: `jetbrains.mps.lang.core.structure.IStubForAnotherConcept`
   - **Kind**: `ConceptKind.INTERFACE`, `StaticScope.GLOBAL`
   - **Editor & Menu**: Displays `ImplementationRemovedInStubMessage` and declares an empty `StubCellModel_CheckBox_SubstituteMenu`.

#### Behavior Helper: `ButtonCellModelCreator`
Located in `de.vimotest.mpswidgets.behavior.ButtonCellModelCreator`:
- `public static EditorCell createButtonCellModel(EditorContext context, SNode node, String text, _FunctionTypes._void_P0_E0 actionLambda)`
  - Creates a read-only `EditorCell_Constant` styled with `FONT_SIZE = 10`, `BACKGROUND_COLOR = MPSColors.LIGHT_GRAY`, `DRAW_BORDER = true`, and 1-space horizontal padding (`PADDING_LEFT` / `PADDING_RIGHT`), with a `CellActionType.CLICK` handler that invokes `actionLambda`.
  - Used in `de.vimotest.viewmodel.testing` editors for inline `(+)` action buttons (e.g., adding rows, combo-box entries, or widget checks).

---

### Runtime Solution `de.vimotest.mpswidgets.runtime`

- **Solution UUID**: `79d38a3b-c7d9-48fe-86ef-ab311632763c`
- **Dependencies**: `MPS.Editor`, `jetbrains.mps.lang.editor.table.runtime`, `jetbrains.mps.editor.runtime`, `jetbrains.mps.ide.platform`, `de.vimotest.types`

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

> **Note on other widgets**: `LabelWidget`, `TextBoxWidget`, `ButtonWidget`, and `ImageWidget` render using MPS's built-in `EditorCell_Collection`, `EditorCell_Property`, `EditorCell_Constant`, and `EditorCell_Image` (with `ImageDefinition__BehaviorDescriptor.createSwingLabelWithImage()` using `javax.swing.JLabel` / `ImageIcon` for image loading and scaling) rather than dedicated classes in `de.vimotest.mpswidgets.runtime`.
