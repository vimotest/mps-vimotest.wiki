# `de.vimotest.viewmodel` API Reference

**Language ID / Purpose:** `de.vimotest.viewmodel` is the core ViMoTest domain language for specifying UI-framework-independent ViewModels, widgets, widget features, user/system commands, injected dependencies, and code-generation configuration. It lowers via MPS generators to **ALFI** (`alfi`), which in turn targets C++, Java, and C#.

> **Schema Note:** Across `de.vimotest.viewmodel`, MPS `shortDescription` metadata is currently unset (`—`) on all 92 concepts/interfaces and 2 enumerations; the **Intent / Purpose** column and descriptions below are derived directly from structure definitions, behavior descriptors, constraints, editor layouts, and generator templates.

---

## 1. Design Intent & Architecture

### 1.1 MVVM Abstraction & UI-Framework Independence
`de.vimotest.viewmodel` models the **presentation state and command surface** of a UI screen without tying it to Qt, WPF, Swing, WinForms, or any specific UI toolkit:
- **`ViewModel`** separates state (`ViewModelStateSection` containing `ViewWidget`s and `FieldStructContent` data fields) from actions (`ViewModelCommandSection` containing `LoadCommand` and `GenericViewModelCommand`s, plus per-widget `ViewWidgetCommand`s nested directly inside widgets).
- Widgets expose orthogonal **`ViewWidgetFeature`** capabilities (`TextFeature`, `EnabledFeature`, `VisibilityFeature`, `CheckedFeature`, `ToolTipFeature`, `TextColorFeature`, `ImageSourceFeature`, `SelectedRowFeature`, `SelectedEntryFeature`, `ComboBoxEntriesFeature`, `WidgetListRowsFeature`, `WidgetTableRowsFeature`, `WidgetTreeRowsFeature`), each with a `supported` flag and optional `inherentSupport` / `ignoreInherentSupport` defaults.
- Lowering targets **ALFI** (`alfi.ClassDefinition`, `alfi.DataTypeDefinition`, `alfi.EnumerationDefinition`, `alfi.OperationDefinition`, `alfi.AttributeDefinition`), keeping ViewModels portable across C++, Java, and C#.

### 1.2 ViewModel vs. Controller Separation & Generation Configuration
Code generation shape is governed per-model by a `GenerationConfig` root (or cross-model `GenerationConfigRef`, max 1 effective config per model checked by `GenerationConfigHelper.getGenerationConfig`):

| Flag (`GenerationConfig`) | Effect in `de.vimotest.viewmodel.generator` |
|---|---|
| `separateControllerViewModel` | `false`: commands live on `<ViewModel>` (`ViewModel_ClassDefinition`), which is registered as `IReferenceableDependency_ClassDefinition`. `true`: `<ViewModel>` holds state/getters only, and a separate `<ViewModel>Controller` (`ViewModel_ViewController_ClassDefinition`) owns all commands and registers as `IReferenceableDependency_ClassDefinition`. Also enables `CustomTypeNameBinding` / `CustomFileNameBinding` on `ViewModelCommandSection`. |
| `generateAbstractViewModel` | Sets `isAbstract = true` on `ViewModel_ClassDefinition`, `IRowBasedViewWidget_ClassDefinition`, `ICommand_OperationDefinition`, and feature/custom-feature getter `OperationDefinition`s (`reduce_ViewWidgetFeature`, `reduce_CustomFeature`); suppresses private backing `AttributeDefinition`s and getter return bodies (including `reduce_FieldStructContent_toProperty`, whose `getField` operation remains non-abstract). |
| `useParameterObjects` | When enabled, parameterized `ICommand` operations generate an `alfi.DataTypeDefinition` (`<OperationName>Parameters` via `ICommand_ParameterObject_DataTypeDefinition`) and take a single `parameters` input parameter instead of flat arguments. |
| `capitalizeOperationNames` | Capitalizes generated operation and getter names (`Get...` vs `get...`, `LoadViewModel` vs `loadViewModel`). |
| `generateTableUpdatingProperties` | Generates a boolean `UpdatingRowsFlagCustomFeature` (`is<WidgetPrefix>UpdatingRowsFlag` + getter) on `IRowBasedViewWidget`s inside the ViewModel. |
| `generateRowsAsReferenceLists` | Flag exposed via `GenerationConfigHelper.generateRowsAsReferenceLists` for row list generation semantics. |
| `generateRecordAsEncapsulatedClass` | `false`: lowers `RecordType` (`root_mapping_RecordType_DataType`) and `ComboBoxEntriesFeature` entry records (`root_mapping_ComboBoxEntriesFeature_Record_DataType`) to `alfi.DataTypeDefinition` with public fields and no getters. `true`: lowers `RecordType` (`root_mapping_RecordType_Class`) to `alfi.ClassDefinition` with private fields and public getter operations, and `ComboBoxEntriesFeature` (`root_mapping_ComboBoxEntriesFeature_Record_Class`) to `alfi.ClassDefinition` with `Value`/`DisplayValue` fields (no getters). |
| `generateShortTestCaseNames` | Flag exposed via `GenerationConfigHelper.generateShortTestCaseNames` for downstream test generation. |

### 1.3 Dependency Injection (`IReferenceableDependency`)
`ViewModel` dependencies are declared in `ViewModel.dependencySection` (`DependencySection`) using `IDependencySectionContent` elements:
- **`StandardDependency`** (inline in `DependencySection` or centralized in a `DependencyRegistry` root): defines an injected service/collaborator interface (`<<interface>>` stereotype in ALFI via `map_ViewModelDependency`) with `DependencyOperation` methods (0..* `OperationParameter`s and 0..* `OperationResult`s; >1 result generates a `<OpName>Result` `alfi.DataTypeDefinition`).
- **`ViewCallbackDependency`** (at most 1 per `DependencySection`): models the callback interface from the ViewModel/Controller back to its View; its `name` is auto-derived by stripping `"Model"` if the enclosing `ViewModel.name` ends with `"ViewModel"` (e.g., `LoginViewModel` -> `LoginView`).
- **`ViewModel` as `IReferenceableDependency`**: `ViewModel` itself implements `IReferenceableDependency`. Other ViewModels (excluding self) can inject either the ViewModel class (`separateControllerViewModel = false`) or its Controller (`separateControllerViewModel = true`) via `DependencyRef`.
- **`IReferenceableDependency.supportsSpying`**: marks whether test doubles/spies are supported for that dependency.

---

## 2. Concept Hierarchy Diagram

```mermaid
flowchart TD
  subgraph Core["Core & Root Elements"]
    IVVI["de.vimotest.types.IValidViMoIdentifier"]
    ICTI["de.vimotest.types.ICustomizableTypeInfo"]
    ISC["de.vimotest.types.IStructContent"]
    AST["de.vimotest.types.AbstractStructType"]
    ANST["de.vimotest.types.AbstractNamedStructType"]
    FSC["de.vimotest.types.FieldStructContent"]

    VM["ViewModel (root)"]
    VMSS["ViewModelStateSection"]
    VMCS["ViewModelCommandSection"]
    PC["ProjectConfig (root)"]
    TL["TraceabilityLink"]
    IHTL["IHasTraceabilityLinks"]
    GC["GenerationConfig (root)"]
    GCR["GenerationConfigRef (root)"]
  end

  subgraph Widgets["Widgets & Columns"]
    VW["ViewWidget (abstract)"]
    SCVW["SubComponentViewWidget (abstract)"]
    IVWC["IViewWidgetComposite"]
    LW["LabelWidget"]
    TBW["TextBoxWidget"]
    BW["ButtonWidget"]
    CBW["CheckBoxWidget"]
    IW["ImageWidget"]
    CBXW["ComboBoxWidget"]
    RBGW["RadioButtonGroupWidget"]
    RBW["RadioButtonWidget"]
    LVW["ListViewWidget"]
    TVW["TableViewWidget"]
    TRVW["TreeViewWidget"]
    TCW["TableColumnWidget"]
    TRCW["TreeColumnWidget"]
    CD["ColumnDefinition"]
    IRBVW["IRowBasedViewWidget"]
  end

  subgraph Features["Widget Features"]
    FB["FeatureBase (abstract)"]
    VWF["ViewWidgetFeature (abstract)"]
    CF["CustomFeature (abstract)"]
    CHF["CheckedFeature"]
    VF["VisibilityFeature"]
    EF["EnabledFeature"]
    TF["TextFeature"]
    TTF["ToolTipFeature"]
    TCF["TextColorFeature"]
    ISF["ImageSourceFeature"]
    SRF["SelectedRowFeature"]
    SEF["SelectedEntryFeature"]
    CBEF["ComboBoxEntriesFeature"]
    WLRF["WidgetListRowsFeature"]
    WTRF["WidgetTableRowsFeature"]
    WTRRF["WidgetTreeRowsFeature"]
    IRBF["IRowBasedFeature"]
    RHCF["RowHandleCustomFeature"]
    URFCF["UpdatingRowsFlagCustomFeature"]
    TRLCF["TreeRowLevelCustomFeature"]
  end

  subgraph Commands["Commands & Operations"]
    IO["IOperation"]
    IC["ICommand"]
    APC["AbstractParameterizedCommand (abstract)"]
    GVMC["GenericViewModelCommand"]
    LC["LoadCommand"]
    VWC["ViewWidgetCommand (abstract)"]
    CHC["CheckCommand"]
    CLC["ClickCommand"]
    FTC["FillTextCommand"]
    SRC["SelectRowCommand"]
    SEC["SelectEntryCommand"]
    OP["OperationParameter"]
    OR["OperationResult"]
  end

  subgraph Deps["Dependencies"]
    IRD["IReferenceableDependency"]
    IDD["IDependencyDefinition"]
    IDSC["IDependencySectionContent"]
    DR["DependencyRegistry (root)"]
    DS["DependencySection"]
    DRef["DependencyRef"]
    DOp["DependencyOperation"]
    SD["StandardDependency"]
    VCD["ViewCallbackDependency"]
  end

  AST --> VMSS
  IVVI --> VM
  ICTI --> VM
  IRD --> VM
  IHTL --> VM

  ISC --> VW
  IVVI --> VW
  VW --> LW
  VW --> TBW
  VW --> BW
  VW --> CBW
  VW --> IW
  VW --> CBXW
  VW --> RBGW
  VW --> LVW
  VW --> TVW
  VW --> TRVW
  VW --> SCVW
  SCVW --> RBW
  SCVW --> TCW
  TCW --> TRCW
  IVWC --> TVW
  IVWC --> TRVW
  IVWC --> RBGW
  IRBVW --> LVW
  IRBVW --> TVW
  IRBVW --> TRVW

  FB --> VWF
  FB --> CF
  VWF --> CHF
  VWF --> VF
  VWF --> EF
  VWF --> TF
  VWF --> TTF
  VWF --> TCF
  VWF --> ISF
  VWF --> SRF
  VWF --> SEF
  VWF --> CBEF
  VWF --> WLRF
  VWF --> WTRF
  VWF --> WTRRF
  IRBF --> WLRF
  IRBF --> WTRF
  IRBF --> WTRRF
  CF --> RHCF
  CF --> URFCF
  CF --> TRLCF

  IO --> IC
  IO --> DOp
  ANST --> APC
  IC --> APC
  APC --> GVMC
  APC --> LC
  IC --> VWC
  VWC --> CHC
  VWC --> CLC
  VWC --> FTC
  VWC --> SRC
  VWC --> SEC
  FSC --> OP
  FSC --> OR

  IRD --> IDD
  IDSC --> IDD
  IDD --> SD
  IDD --> VCD
  IDSC --> DRef

  AST --> ANST
  IVVI --> ANST
  ISC --> FSC
  IVVI --> DR
  IVVI --> IDD
  ICTI --> CBXW
  ICTI --> RBGW
  ICTI --> CBEF
  ICTI --> IRBF
  ICTI --> IRD
```

---

## 3. Complete Concept, Interface & Enumeration Reference

All **92 concepts/interfaces** and **2 enumerations** in `de.vimotest.viewmodel` are documented below, grouped by `virtualPackage` / architectural role. *(Column `Short Desc.` is `—` for all entries as none are defined in structure metadata.)*

### 3.1 Root ViewModel & Sections (`viewmodel`, `viewmodel.commands`, `viewmodel.empty`, `viewmodel.util`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `ViewModel` | concept (rootable) | `viewmodel` | `viewmodel` | `BaseConcept` | `IValidViMoIdentifier`, `ICustomizableTypeInfo`, `ScopeProvider`, `IReferenceableDependency`, `IHasTraceabilityLinks` | Root definition of a screen's ViewModel state, commands, dependencies, and traceability links. |
| `ViewModelStateSection` | concept | `viewmodel` | `state` | `AbstractStructType` | *none* | Container for `ViewWidget`s and `FieldStructContent` data fields (`contents: IStructContent[0..*]`). |
| `ViewModelCommandSection` | concept | `viewmodel.commands` | `commands` | `BaseConcept` | `ICanHaveCustomTypeName`, `ICanHaveCustomFileName` | Container for top-level ViewModel commands (`LoadCommand`, `GenericViewModelCommand`). Supports custom controller class/file names when `separateControllerViewModel` is enabled. |
| `IViewModelCommandSectionContent` | interface | `viewmodel.commands` | *none* | *none* | *none* | Marker interface for elements allowed inside `ViewModelCommandSection.contents`. |
| `EmptyCommandSectionContent` | concept | `viewmodel.empty` | *none* | `BaseConcept` | `IViewModelCommandSectionContent` | Blank-line placeholder inside `ViewModelCommandSection` for projectional editing ergonomics. |
| `ILinkedViewModelTest` | interface | `viewmodel.util` | *none* | *none* | *none* | Implemented by test suites/scenarios in downstream languages so `ViewModel` can display and navigate to linked tests in the editor. |

**Children, References & Properties (Group 3.1):**
- **`ViewModel`**
  - Properties: `baseName : string` (`name` is computed via constraint from `baseName`; see §4.2)
  - Children: `commandSection -> ViewModelCommandSection [1]`, `stateSection -> ViewModelStateSection [1]`, `dependencySection -> DependencySection [0..1]` *(plus inherited `traceabilityLinks -> TraceabilityLink [0..*]`)*
  - References: *none*
- **`ViewModelStateSection`**: inherits `contents -> IStructContent [0..*]` from `de.vimotest.types.AbstractStructType`.
- **`ViewModelCommandSection`**: children `contents -> IViewModelCommandSectionContent [0..*]`; initialized (`__init__`) with a `LoadCommand` child.
- **`IViewModelCommandSectionContent`**, **`EmptyCommandSectionContent`**, **`ILinkedViewModelTest`**: no own properties, children, or references.

---

### 3.2 Widgets, Subcomponents, Columns & Image Registry (`widgets*`)

#### 3.2.1 Base Widget Abstractions (`widgets`, `widgets.util`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `ViewWidget` | abstract concept | `widgets` | *none* | `BaseConcept` | `IValidViMoIdentifier`, `IStructContent` | Base concept for all UI widgets inside `ViewModelStateSection`. |
| `SubComponentViewWidget` | abstract concept | `widgets.util` | *none* | `ViewWidget` | *none* | Base for widgets nested inside another composite widget (`RadioButtonWidget`, `TableColumnWidget`, `TreeColumnWidget`); controls parent-name prefixing during generation. |
| `IViewWidgetComposite` | interface | `widgets.util` | *none* | *none* | *none* | Implemented by widgets containing child `ViewWidget`s (`TableViewWidget`, `TreeViewWidget`, `RadioButtonGroupWidget`) so `reduce_ViewWidget` flattens/emits child widget properties. |

- **`ViewWidget`**, **`SubComponentViewWidget`**: no own properties, children, or references (inherit `name` via `IValidViMoIdentifier`). **`IViewWidgetComposite`**: marker interface with no own members or superinterfaces.

#### 3.2.2 Standard, CheckBox & Image Widgets (`widgets.standard`, `widgets.checkbox`, `widgets.image`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `LabelWidget` | concept | `widgets.standard` | `label` | `ViewWidget` | `ISingleOrMultiLineStringSupport` | Read-only text label (also used as first-column row handle when `FirstLabelColumn` is selected). |
| `TextBoxWidget` | concept | `widgets.standard` | `textbox` | `ViewWidget` | `ISingleOrMultiLineStringSupport` | Editable text input widget with optional `FillTextCommand`. |
| `ButtonWidget` | concept | `widgets.standard` | `button` | `ViewWidget` | `ISingleOrMultiLineStringSupport` | Action button widget with optional `ClickCommand`. |
| `CheckBoxWidget` | concept | `widgets.checkbox` | `checkbox` | `ViewWidget` | `ISingleOrMultiLineStringSupport` | Boolean/tri-state checkbox with optional `CheckCommand`. |
| `ImageWidget` | concept | `widgets.image` | `image` | `ViewWidget` | `IDefinesImageSourceScope` | Displays an image sourced from `ImageDefinition` (optionally restricted to a `ClosedImageSet`). |
| `ImageDefinitionRegistry` | concept (rootable) | `widgets.image` | `image registry` | `BaseConcept` | `IValidViMoIdentifier` | Root catalog of reusable `ImageDefinition` assets and named `ClosedImageSet` groups (dropped during ALFI generation). |
| `ImageDefinition` | concept | `widgets.image` | `image` | `BaseConcept` | `INamedConcept` | Metadata for a single image asset (name, generated name, dimensions, file paths for enabled/disabled rendering in the MPS editor). |
| `ImageDefinitionRef` | concept | `widgets.image` | `image ref` | `BaseConcept` | *none* | Reference wrapper pointing to an `ImageDefinition`. |
| `ClosedImageSet` | concept | `widgets.image` | `closed set of images` | `BaseConcept` | `INamedConcept` | Named subset of `ImageDefinitionRef`s constraining allowed images for an `ImageWidget`. |
| `IDefinesImageSourceScope` | interface | `widgets.image` | *none* | *none* | *none* | Implemented by widgets/containers that scope `ImageDefinitionRef` choices via `getClosedImageSet()`. |

**Members (Group 3.2.2):**
- **`LabelWidget`**: children `textFeature -> TextFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `toolTipFeature -> ToolTipFeature [1]`, `textColorFeature -> TextColorFeature [1]`.
- **`TextBoxWidget`**: children `textFeature -> TextFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `fillTextCommand -> FillTextCommand [0..1]`.
- **`ButtonWidget`**: children `textFeature -> TextFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `clickCommand -> ClickCommand [0..1]`.
- **`CheckBoxWidget`**: children `checkedFeature -> CheckedFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `textFeature -> TextFeature [1]`, `checkCommand -> CheckCommand [0..1]`.
- **`ImageWidget`**: children `imageSourceFeature -> ImageSourceFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`.
- **`ImageDefinitionRegistry`**: children `images -> ImageDefinition [0..*]`, `closedSets -> ClosedImageSet [0..*]`.
- **`ImageDefinition`**: properties `generatedName : string`, `width : integer`, `height : integer`, `sourcePath : string`, `disabledSourcePath : string`.
- **`ImageDefinitionRef`**: reference `image -> ImageDefinition [0..1]`.
- **`ClosedImageSet`**: children `imageRefs -> ImageDefinitionRef [0..*]`.
- **`IDefinesImageSourceScope`**: no properties/children/references.

#### 3.2.3 Choice Widgets (`widgets.choices`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `ComboBoxWidget` | concept | `widgets.choices` | `combobox` | `ViewWidget` | `ICustomizableTypeInfo`, `ISingleOrMultiLineStringSupport`, `IProvideChoiceEntries`, `IEnumDefinition` | Dropdown / combo box supporting fixed-enumeration or dynamic string/entry-record choices, optional editable `TextFeature`, `SelectEntryCommand`, and `FillTextCommand`. |
| `ComboBoxEntry` | concept | `widgets.choices` | `entry` | `BaseConcept` | `IChoiceEntry` | Static choice item inside `ComboBoxEntriesFeature.defaultEntries` (`name` mirrors `value`). |
| `RadioButtonGroupWidget` | concept | `widgets.choices` | `radio button group` | `ViewWidget` | `IViewWidgetComposite`, `IProvideChoiceEntries`, `ICustomizableTypeInfo`, `IEnumDefinition` | Group of mutually exclusive `RadioButtonWidget`s; generates `<VM><Widget>Option` enum when `isFixedEnumeration = true`. |
| `RadioButtonWidget` | concept | `widgets.choices` | `radio button` | `SubComponentViewWidget` | `IChoiceEntry` | Individual radio button option inside a `RadioButtonGroupWidget`. |
| `IProvideChoiceEntries` | interface | `widgets.choices` | *none* | *none* | *none* | Unified interface for widgets supplying selectable `IChoiceEntry` items (`ComboBoxWidget`, `RadioButtonGroupWidget`). |
| `IChoiceEntry` | interface | `widgets.choices` | *none* | *none* | `INamedConcept` | Represents a selectable choice entry (`ComboBoxEntry`, `RadioButtonWidget`). |
| `IProvideComboBoxConfig` | interface | `widgets.choices` | *none* | *none* | *none* | Implemented by `ComboBoxEntriesFeature` to expose combo box enumeration/display-value configuration. |

**Members (Group 3.2.3):**
- **`ComboBoxWidget`**: children `comboBoxEntriesFeature -> ComboBoxEntriesFeature [1]`, `selectedEntryFeature -> SelectedEntryFeature [1]`, `textFeature -> TextFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `selectEntryCommand -> SelectEntryCommand [0..1]`, `fillTextCommand -> FillTextCommand [0..1]`.
- **`ComboBoxEntry`**: property `value : string`.
- **`RadioButtonGroupWidget`**: property `isFixedEnumeration : boolean`; children `selectedEntryFeature -> SelectedEntryFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `selectEntryCommand -> SelectEntryCommand [0..1]`, `radioButtonWidgets -> RadioButtonWidget [0..*]`.
- **`RadioButtonWidget`**: children `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`.
- **`IProvideChoiceEntries`**, **`IChoiceEntry`**, **`IProvideComboBoxConfig`**: no own properties/children/references.

#### 3.2.4 Structured Row & Column Widgets (`widgets.structures`, `widgets.structures.row`, `widgets.structures.column`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `ListViewWidget` | concept | `widgets.structures` | `list view` | `ViewWidget` | `IRowBasedViewWidget` | Single-column row-based list widget; generates `<VM><List>Row` class. |
| `TableViewWidget` | concept | `widgets.structures` | `table view` | `ViewWidget` | `IRowBasedViewWidget`, `IViewWidgetComposite` | Multi-column row-based table widget with `TableColumnWidget` children; generates `<VM><Table>Row` class. |
| `TreeViewWidget` | concept | `widgets.structures` | `tree view` | `ViewWidget` | `IRowBasedViewWidget`, `IViewWidgetComposite` | Hierarchical multi-column tree widget with `TreeColumnWidget` children and depth/parent row-level encoding. |
| `IRowBasedViewWidget` | interface | `widgets.structures.row` | *none* | *none* | `INamedConcept` | Common interface for row-based widgets (`ListViewWidget`, `TableViewWidget`, `TreeViewWidget`); carries extra typed row fields (`additionalFields`). |
| `ITableRow` | interface | `widgets.structures.row` | *none* | *none* | *none* | Marker interface for table/list row instances (used in test/runtime layers). |
| `ITreeRow` | interface | `widgets.structures.row` | *none* | *none* | `ITableRow` | Marker interface extending `ITableRow` for tree row instances. |
| `ITableColumn` | interface | `widgets.structures.column` | *none* | *none* | *none* | Common interface for table/tree/list columns defining a column `header`. |
| `ColumnDefinition` | concept | `widgets.structures.column` | `column` | `BaseConcept` | `ITableColumn` | Column cell widget definition used directly in `ListViewWidget.columnFeature` (and legacy `columnDefinitions_old` / `columnsFeature_old`). |
| `TableColumnWidget` | concept | `widgets.structures.column` | `table column` | `SubComponentViewWidget` | `ITableColumn` | Named column widget for `TableViewWidget` with header `textFeature`, `visibilityFeature`, `enabledFeature`, and cell `widgetType`. |
| `TreeColumnWidget` | concept | `widgets.structures.column` | `tree column` | `TableColumnWidget` | *none* | Specialized column widget for `TreeViewWidget` inheriting all `TableColumnWidget` children/features. |

**Members (Group 3.2.4):**
- **`IRowBasedViewWidget`**: children `additionalFields -> FieldStructContent [0..*]`.
- **`ITableColumn`**: property `header : string`.
- **`ColumnDefinition`**: children `widgetType -> ViewWidget [1]`.
- **`ListViewWidget`**: children `widgetListRowsFeature -> WidgetListRowsFeature [1]`, `columnFeature -> ColumnDefinition [1]`, `selectedRowFeature -> SelectedRowFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `selectRowCommand -> SelectRowCommand [0..1]`.
- **`TableViewWidget`**: children `widgetTableRowsFeature -> WidgetTableRowsFeature [1]`, `tableColumnWidgets -> TableColumnWidget [0..*]`, `columnDefinitions_old -> ColumnDefinition [0..*]` *(deprecated)*, `selectedRowFeature -> SelectedRowFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `selectRowCommand -> SelectRowCommand [0..1]`.
- **`TreeViewWidget`**: children `widgetTreeRowsFeature -> WidgetTreeRowsFeature [1]`, `treeColumnWidgets -> TreeColumnWidget [0..*]`, `columnsFeature_old -> ColumnDefinition [0..*]` *(deprecated)*, `selectedRowFeature -> SelectedRowFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `selectRowCommand -> SelectRowCommand [0..1]`.
- **`TableColumnWidget`** & **`TreeColumnWidget`**: children `textFeature -> TextFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `widgetType -> ViewWidget [1]`.
- **`ITableRow`**, **`ITreeRow`**: no own properties/children/references.

---

### 3.3 Widget Features & Custom Row Features (`widgets.util`, `features`, `features.rowbased`, `features.custom`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `FeatureBase` | abstract concept | `widgets.util` | *none* | `BaseConcept` | `ICanHaveCustomPropertyName` | Common root for standard `ViewWidgetFeature`s and generated `CustomFeature`s allowing custom ALFI field/getter names. |
| `ViewWidgetFeature` | abstract concept | `widgets` | *none* | `FeatureBase` | *none* | Base for configurable widget capabilities (`supported`, `inherentSupport`, `ignoreInherentSupport`). |
| `CheckedFeature` | concept | `features` | `is checked` | `ViewWidgetFeature` | *none* | Boolean (or `optional<Boolean>` when `supportsTriState = true`) checked state for `CheckBoxWidget`. |
| `VisibilityFeature` | concept | `features` | `visibility` | `ViewWidgetFeature` | *none* | Boolean visibility state (`is<Widget>Visible`). |
| `EnabledFeature` | concept | `features` | `enabled` | `ViewWidgetFeature` | *none* | Boolean enabled state (`is<Widget>Enabled`). |
| `TextFeature` | concept | `features` | `text` | `ViewWidgetFeature` | `ICanHaveMultipleValues` | Single- or multi-line string state (`String` or `List<String>` when multiline). |
| `ToolTipFeature` | concept | `features` | `tooltip` | `ViewWidgetFeature` | `ICanHaveMultipleValues` | Single- or multi-line tooltip text (`String` or `List<String>` when multiline). |
| `TextColorFeature` | concept | `features` | `text color` | `ViewWidgetFeature` | *none* | Hex/string color code feature for `LabelWidget` (`defaultColorCode`). |
| `ImageSourceFeature` | concept | `features` | `image source` | `ViewWidgetFeature` | *none* | Image name property (`<Widget>Name` : `String`) referencing a default `ImageDefinitionRef` and optional `ClosedImageSet`. |
| `SelectedRowFeature` | concept | `features` | `selected row` | `ViewWidgetFeature` | `ICanHaveMultipleValues` | Selected row handle(s) for row-based widgets (`Integer` or `String` matching `rowHandleKind`; plural `s` suffix and `List<...>` if `supportMultipleSelectedRows = true`). |
| `SelectedEntryFeature` | concept | `features` | `selected choice` | `ViewWidgetFeature` | *none* | Selected choice for `ComboBoxWidget` / `RadioButtonGroupWidget` (enum option if fixed enum, or `String`). |
| `ComboBoxEntriesFeature` | concept | `features` | `entries` | `ViewWidgetFeature` | `ICanHaveMultipleValues`, `IProvideComboBoxConfig`, `ICustomizableTypeInfo` | List of combo box entries: `List<String>`, `List<<Enum>Option>`, or `List<<VM><Combo>Entry>` when `hasSeparateDisplayValue = true`. |
| `WidgetListRowsFeature` | concept | `features` | `widget rows` | `ViewWidgetFeature` | `IRowBasedFeature`, `ICanHaveMultipleValues` | Row collection feature (`List<<VM><Widget>Row>`) for `ListViewWidget`. |
| `WidgetTableRowsFeature` | concept | `features` | `widget rows` | `ViewWidgetFeature` | `IRowBasedFeature`, `ICanHaveMultipleValues` | Row collection feature (`List<<VM><Widget>Row>`) for `TableViewWidget`. |
| `WidgetTreeRowsFeature` | concept | `features` | `widget rows` | `ViewWidgetFeature` | `IRowBasedFeature`, `ICanHaveMultipleValues` | Row collection feature (`List<<VM><Widget>Row>`) for `TreeViewWidget`, including tree hierarchy representation (`treeRowLevelFeature`). |
| `IRowBasedFeature` | interface | `features.rowbased` | *none* | *none* | `ICustomizableTypeInfo` | Shared contract for row-based features managing row handles and optional updating flags. |
| `IHasRowHandle` | interface | `features.rowbased` | *none* | *none* | *none* | Contract for nodes carrying either numeric (`indexRowHandle`) or string (`stringRowHandle`) row handle values. |
| `RowHandleValue` | concept | `features.rowbased` | `rowhandle` | `BaseConcept` | `IHasRowHandle` | Concrete node storing a row handle value. |
| `CustomFeature` | abstract concept | `widgets.util` | *none* | `FeatureBase` | *none* | Base for auxiliary generated properties attached to widgets or row classes (`RowHandleCustomFeature`, `UpdatingRowsFlagCustomFeature`, `TreeRowLevelCustomFeature`). |
| `RowHandleCustomFeature` | concept | `features.custom` | `row handle` | `CustomFeature` | *none* | Generates `RowIndex : Integer` or `RowHandle : String` on `<VM><Widget>Row` classes (skipped when `FirstLabelColumn`). |
| `UpdatingRowsFlagCustomFeature` | concept | `features.custom` | `updating rows flag` | `CustomFeature` | *none* | Generates `isUpdating<Widget>Rows : Boolean` on the ViewModel when `generateTableUpdatingProperties = true`. |
| `TreeRowLevelCustomFeature` | concept | `features.custom` | `tree row level` | `CustomFeature` | *none* | Generates `RowDepth : Integer` (`ByDepth`), `ParentRowIndex : Integer`, or `ParentRowHandle : String` (`ByParentRowHandle`) on tree row classes. |

**Members (Group 3.3):**
- **`ViewWidgetFeature`**: properties `supported : boolean`, `inherentSupport : boolean`, `ignoreInherentSupport : boolean`.
- **`CheckedFeature`**: properties `defaultIsChecked : NullableBoolean`, `supportsTriState : boolean`.
- **`TextFeature`**: property `old_defaultText : string` *(deprecated)*; child `defaultText -> SingleOrMultiLineString [1]`.
- **`ToolTipFeature`**: property `old_defaultToolTipText : string` *(deprecated)*; child `defaultToolTipText -> SingleOrMultiLineString [1]`.
- **`TextColorFeature`**: property `defaultColorCode : string`.
- **`ImageSourceFeature`**: child `defaultImage -> ImageDefinitionRef [1]`; reference `basedOnImageSet -> ClosedImageSet [0..1]`.
- **`SelectedRowFeature`**: property `supportMultipleSelectedRows : boolean`.
- **`SelectedEntryFeature`**: reference `defaultSelectedEntry -> ComboBoxEntry [0..1]`.
- **`ComboBoxEntriesFeature`**: properties `old_defaultText : string` *(deprecated)*, `isFixedEnumeration : boolean`, `hasSeparateDisplayValue : boolean`, `customSeparateLogicalValueName : string`, `customSeparateDisplayValueName : string`; children `defaultEntries -> ComboBoxEntry [0..*]`.
- **`IRowBasedFeature`**: property `rowHandleKind : RowHandleKind` *(synced via constraint with `rowHandleFeature.kind`)*; children `rowHandleFeature -> RowHandleCustomFeature [1]`, `updatingRowsFlagFeature -> UpdatingRowsFlagCustomFeature [1]`.
- **`WidgetTreeRowsFeature`**: child `treeRowLevelFeature -> TreeRowLevelCustomFeature [1]` *(plus inherited `IRowBasedFeature` members)*.
- **`IHasRowHandle`** / **`RowHandleValue`**: properties `indexRowHandle : integer`, `stringRowHandle : string`.
- **`RowHandleCustomFeature`**: property `kind : RowHandleKind`.
- **`TreeRowLevelCustomFeature`**: property `kind : TreeRowLevelKind`.
- **`VisibilityFeature`**, **`EnabledFeature`**, **`WidgetListRowsFeature`**, **`WidgetTableRowsFeature`**, **`UpdatingRowsFlagCustomFeature`**, **`FeatureBase`**, **`CustomFeature`**: no additional own members beyond inherited ones.

---

### 3.4 Commands, Operations & Parameters (`commands.base`, `commands`, `core`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `IOperation` | interface | `core` | *none* | *none* | `INamedConcept` | Common interface for callable operations (`ICommand`, `DependencyOperation`) scoping `OperationParameter` and `OperationResult`. |
| `OperationParameter` | concept | `core` | `parameter` | `FieldStructContent` | *none* | Typed input parameter on `AbstractParameterizedCommand` or `DependencyOperation` (must appear inside an `IOperation`). |
| `OperationResult` | concept | `core` | `result` | `FieldStructContent` | *none* | Typed return value slot on `DependencyOperation` (forbidden under `AbstractParameterizedCommand`; `name` fixed to `"_operationResult"`). |
| `ICommand` | interface | `viewmodel.commands` | *none* | *none* | `IOperation`, `IViewModelCommandSectionContent`, `ICanHaveCustomTypeName` | Unified command interface across top-level ViewModel commands and widget commands. |
| `AbstractParameterizedCommand` | abstract concept | `commands.base` | *none* | `AbstractNamedStructType` | `ICommand` | Base for ViewModel/Controller commands supporting typed `OperationParameter`s and optional `*Parameters` parameter objects. |
| `GenericViewModelCommand` | concept | `commands.base` | `generic command` | `AbstractParameterizedCommand` | *none* | User-defined ViewModel/Controller command with arbitrary parameters (`contents: OperationParameter[*]`). |
| `LoadCommand` | concept | `commands` | `load view model` | `AbstractParameterizedCommand` | *none* | Standard initialization command (`name = "LoadViewModel"`, auto-added to `ViewModelCommandSection` on creation). |
| `ViewWidgetCommand` | abstract concept | `commands.base` | *none* | `BaseConcept` | `ICommand`, `ICanHaveCustomOperationName` | Base for user-interaction commands nested on `ViewWidget`s. |
| `CheckCommand` | concept | `commands` | `check` | `ViewWidgetCommand` | *none* | Toggles/sets a `CheckBoxWidget` (`CheckedFeature`), generating `<Widget>Checked(isChecked)`. |
| `ClickCommand` | concept | `commands` | `click` | `ViewWidgetCommand` | *none* | Clicks a `ButtonWidget`, generating `<Widget>Clicked()`. |
| `FillTextCommand` | concept | `commands` | `fill text` | `ViewWidgetCommand` | *none* | Fills text on `TextBoxWidget` or editable `ComboBoxWidget` (`TextFeature`), generating `<Widget>TextFilled(text)`. |
| `SelectRowCommand` | concept | `commands` | `select row` | `ViewWidgetCommand` | *none* | Selects a row on `ListViewWidget`, `TableViewWidget`, or `TreeViewWidget` (`SelectedRowFeature`), generating `<Widget>RowSelected(rowHandle / rowIndex)`. |
| `SelectEntryCommand` | concept | `commands` | `select entry` | `ViewWidgetCommand` | *none* | Selects an entry on `ComboBoxWidget` or `RadioButtonGroupWidget` (`SelectedEntryFeature`), generating `<Widget>EntrySelected(entryOption / entryName)`. |

**Members (Group 3.4):**
- **`AbstractParameterizedCommand`** (`GenericViewModelCommand`, `LoadCommand`): property `hasParameters : boolean`; inherits `contents -> IStructContent [0..*]` from `AbstractStructType` (constrained to `OperationParameter` or `EmptyStructContent`).
- **`ViewWidgetCommand`** (`CheckCommand`, `ClickCommand`, `FillTextCommand`, `SelectRowCommand`, `SelectEntryCommand`): property `generateNoRowHandleParameter : boolean` (suppresses the `rowHandle`/`rowIndex` parameter on column-nested widget commands when row-level invocation is not desired).
- **`OperationParameter`**, **`OperationResult`**: inherit `typeName` and `name` from `FieldStructContent` (`TypedElementDefinition`).
- **`IOperation`**, **`ICommand`**: no own members.

---

### 3.5 Dependencies & Dependency Registries (`dependencies`, `dependencies.view`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `DependencyRegistry` | concept (rootable) | `dependencies` | `dependency registry` | `BaseConcept` | `IValidViMoIdentifier` | Root catalog of shared `IDependencyDefinition`s reusable across multiple ViewModels via `DependencyRef` (dropped during ALFI generation after its dependencies are mapped). |
| `DependencySection` | concept | `dependencies` | `dependencies` | `BaseConcept` | *none* | Optional section inside `ViewModel` holding inline `IDependencyDefinition`s and/or `DependencyRef`s. |
| `IDependencySectionContent` | interface | `dependencies` | *none* | *none* | *none* | Marker interface for children of `DependencySection.contents`. |
| `IReferenceableDependency` | interface | `dependencies` | *none* | *none* | `INamedConcept`, `ICustomizableTypeInfo` | Targetable by `DependencyRef`: implemented by `IDependencyDefinition` (`StandardDependency`, `ViewCallbackDependency`) and `ViewModel`. |
| `IDependencyDefinition` | interface | `dependencies` | *none* | *none* | `IValidViMoIdentifier`, `IDependencySectionContent`, `IReferenceableDependency` | Contract for declared dependency interfaces containing `DependencyOperation` methods; mapped to ALFI `<<interface>>` classes. |
| `StandardDependency` | concept | `dependencies` | `dependency` | `BaseConcept` | `IDependencyDefinition` | General service/repository/API dependency interface (`dependency Foo { ... }`). |
| `ViewCallbackDependency` | concept | `dependencies.view` | `view callback` | `BaseConcept` | `IDependencyDefinition` | View callback interface emitted from ViewModel/Controller back to the UI View (max 1 per `DependencySection`; auto-named `<X>View`). |
| `DependencyRef` | concept | `dependencies` | *none* | `BaseConcept` | `IDependencySectionContent` | Injects an `IReferenceableDependency` from any `DependencyRegistry` or sibling `ViewModel` into `DependencySection`. |
| `DependencyOperation` | concept | `dependencies` | `dependency operation` | `BaseConcept` | `IOperation` | Operation signature on an `IDependencyDefinition` with `parameters` and `result`s. |

**Members (Group 3.5):**
- **`DependencyRegistry`**: children `dependencies -> IDependencyDefinition [0..*]`.
- **`DependencySection`**: children `contents -> IDependencySectionContent [0..*]`.
- **`IReferenceableDependency`**: property `supportsSpying : boolean`.
- **`IDependencyDefinition`** (`StandardDependency`, `ViewCallbackDependency`): children `operations -> DependencyOperation [0..*]`.
- **`DependencyRef`**: reference `ref -> IReferenceableDependency [1]`.
- **`DependencyOperation`**: children `parameters -> OperationParameter [0..*]`, `result -> OperationResult [0..*]`.
- **`IDependencySectionContent`**: no own members.

---

### 3.6 Generation Config, Bindings, Traceability & Value Utilities (`util`, `util.values`, `bindings`, `core.traceability`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `GenerationConfig` | concept (rootable) | `util` | `generation config` | `BaseConcept` | *none* | Model-wide code-generation switches controlling controller separation, abstract ViewModels, parameter objects, capitalization, encapsulation, and row/test naming (dropped in generator). |
| `GenerationConfigRef` | concept (rootable) | `util` | `generation config reference` | `BaseConcept` | *none* | Root pointer reusing a shared `GenerationConfig` from an imported model (`reuse <ref>`). At most 1 config/ref allowed per model. |
| `CustomPropertyNameBinding` | concept | `bindings` | *none* | `NodeAttribute` | *none* | NodeAttribute on `FeatureBase` overriding generated private field name (`customFieldName`) and/or getter name (`customGetterName`). |
| `ICanHaveCustomPropertyName` | interface | `bindings` | *none* | *none* | *none* | Implemented by `FeatureBase` to opt into `CustomPropertyNameBinding`. |
| `CustomOperationNameBinding` | concept | `bindings` | *none* | `NodeAttribute` | *none* | NodeAttribute on `ViewWidgetCommand` overriding generated command method name (`customName`). |
| `ICanHaveCustomOperationName` | interface | `bindings` | *none* | *none* | *none* | Implemented by `ViewWidgetCommand` to opt into `CustomOperationNameBinding`. |
| `SingleOrMultiLineString` | concept | `util.values` | `single/multiline string` | `BaseConcept` | *none* | String value supporting either single-line text or an embedded `jetbrains.mps.lang.text.Text` multiline block (when allowed by `ISingleOrMultiLineStringSupport`). |
| `ISingleOrMultiLineStringSupport` | interface | `util.values` | *none* | *none* | *none* | Implemented by text-bearing widgets (`LabelWidget`, `TextBoxWidget`, `ButtonWidget`, `CheckBoxWidget`, `ComboBoxWidget`) to gate multiline support (`supportsMultiLineString()`). |
| `ICanHaveMultipleValues` | interface | `util.values` | *none* | *none* | *none* | Implemented by features that can lower to `[0..*]` multiplicity (`TextFeature`, `ToolTipFeature`, `SelectedRowFeature`, `ComboBoxEntriesFeature`, `WidgetListRowsFeature`, `WidgetTableRowsFeature`, `WidgetTreeRowsFeature`). |
| `IHasTraceabilityLinks` | interface | `core.traceability` | *none* | *none* | *none* | Attaches requirement traceability links (`TraceabilityLink[0..*]`) to `ViewModel`. |
| `TraceabilityLink` | concept | `core.traceability` | `trace id` | `BaseConcept` | *none* | Requirement identifier (`requirementId`) whose `requirementUrl` can be computed from `ProjectConfig.issueTrackerUrlPattern` (`$requirementId` substitution). |
| `ProjectConfig` | concept (rootable) | `core.traceability` | `project config` | `BaseConcept` | *none* | Root configuration defining `issueTrackerUrlPattern` for `TraceabilityLink` browser navigation. |

**Members (Group 3.6):**
- **`GenerationConfig`**: properties `capitalizeOperationNames : boolean`, `useParameterObjects : boolean`, `separateControllerViewModel : boolean`, `generateAbstractViewModel : boolean`, `generateTableUpdatingProperties : boolean`, `generateRowsAsReferenceLists : boolean`, `generateRecordAsEncapsulatedClass : boolean`, `generateShortTestCaseNames : boolean`.
- **`GenerationConfigRef`**: reference `ref -> GenerationConfig [1]`.
- **`CustomPropertyNameBinding`**: properties `customFieldName : string`, `customGetterName : string`.
- **`CustomOperationNameBinding`**: property `customName : string`.
- **`SingleOrMultiLineString`**: properties `singleLineValue : string`, `isMultiLine : boolean`; child `multiLineText -> jetbrains.mps.lang.text.Text [0..1]`.
- **`TraceabilityLink`**: properties `requirementId : string`, `requirementUrl : string`.
- **`ProjectConfig`**: property `issueTrackerUrlPattern : string`.
- **`IHasTraceabilityLinks`**: children `traceabilityLinks -> TraceabilityLink [0..*]`.
- **`ICanHaveCustomPropertyName`**, **`ICanHaveCustomOperationName`**, **`ISingleOrMultiLineStringSupport`**, **`ICanHaveMultipleValues`**: no own members.

---

### 3.7 Enumerations (`RowHandleKind`, `TreeRowLevelKind`)

| Enumeration | `virtualPackage` | Default Literal | Literals (`name` -> `presentation`) | Usage |
|---|---|---|---|---|
| `RowHandleKind` | `features.rowbased` | `IndexRowHandle` | `IndexRowHandle` (`"index row handle"`), `StringRowHandle` (`"string row handle"`), `FirstLabelColumn` (`"use first label column as row handle"`) | Configures how rows in `ListViewWidget`, `TableViewWidget`, and `TreeViewWidget` are identified in generated row classes (`RowIndex: Integer` vs `RowHandle: String` vs omitted when using first `LabelWidget` column) and `SelectRowCommand` parameters. |
| `TreeRowLevelKind` | `features.rowbased` | `ByDepth` | `ByDepth` (`"numeric depth"`), `ByParentRowHandle` (`"parent row handle"`) | Configures how `TreeViewWidget` hierarchy is encoded on generated row classes (`RowDepth: Integer` vs `ParentRowIndex: Integer` / `ParentRowHandle: String`). |

---

## 4. Projectional Editor Syntax, Rules & Code Generation

### 4.1 Projectional Editor Syntax
In the MPS projectional editor, a `ViewModel` renders as structured keyword-and-brace sections with live UI widget previews (`ViewWidget_Rendering_EC`) and auto-appended `View` / `Model` suffix tokens when `baseName` does not already end with them, plus clickable links to `ILinkedViewModelTest`s (widget commands and full feature details are configured in `ViewWidget_Inspector_EC`):

```text
viewmodel LoginViewModel {
  state {
    textbox Username           // [live textbox preview]
    checkbox RememberMe        // [live checkbox preview]
    button Submit              // [live button preview]
    string errorMessage
  }

  commands {
    load view model command LoadViewModel
    generic command command resetForm
  }

  dependencies
    dependency AuthService {
      operation authenticate(string username, string password) → bool
    }
    view callback LoginView {
      operation closeDialog() →
    }
    ref SharedLogger
}
```

Key editor details:
- **`StandardDependency`**: `dependency <name> { <operations...> }`
- **`DependencyRef`**: `ref <target>`
- **`ProjectConfig`**: `project config\n  issue tracker URL: <issueTrackerUrlPattern> use $requirementId as placeholder`
- **`GenerationConfigRef`**: `reuse <ref> from <modelName>[.<virtualPackage>]`
- **`ViewWidget`**: `<type alias + feature indicators> <name> <live Swing/MPS widget rendering>` (`ViewWidget_NodeFactory` copies `name` from `sampleNode` on concept substitution).
- **Bindings**: `@customPropertyName fieldName='<customFieldName>', getterName='<customGetterName>'` (`CustomPropertyNameBinding`) and `@customOperationName '<customName>'` (`CustomOperationNameBinding`) rendered directly above the attributed node.

### 4.2 Key Constraints & Reference Scopes
- **Auto-computed `ViewModel.name`** (`ViewModel_Constraints`): if `baseName` ends with `"ViewModel"` -> `baseName`; if `"View"` -> `baseName + "Model"`; otherwise `baseName + "ViewModel"`.
- **Auto-computed `ViewCallbackDependency.name` & Uniqueness** (`ViewCallbackDependency_Constraints`): strips trailing `"Model"` if `ViewModel.name.endsWith("ViewModel")` (producing `<X>View`); `canBeChild` allows at most one `ViewCallbackDependency` per `DependencySection`.
- **Dependency Reference Scope** (`DependencyRef_Constraints`): resolves across all `DependencyRegistry.dependencies` and all other `ViewModel` roots (excluding the enclosing `ViewModel` itself) in the model and imported models.
- **ViewModel Member Scopes** (`ViewModel__BehaviorDescriptor.getScope`): scopes `ViewWidget` references to `stateSection.contents` and `AbstractParameterizedCommand` references to `commandSection.contents`.
- **Containment & Command Parameter/Result Guards**:
  - `ViewWidget_Constraints`: `ViewWidget` may only live inside a `ViewModelStateSection`.
  - `AbstractParameterizedCommand_Constraints`: `contents` may only contain `OperationParameter` or `EmptyStructContent` (default concrete concept: `GenericViewModelCommand`).
  - `OperationParameter_Constraints`: must have an `IOperation` ancestor.
  - `OperationResult_Constraints`: must have an `IOperation` ancestor and is forbidden under `AbstractParameterizedCommand`; its `name` is fixed to `"_operationResult"`.
- **Widget & Feature Consistency**:
  - `ComboBoxWidget_Constraints`: when `isFixedEnumeration = true`, `textFeature.supported` must be `false` and `fillTextCommand` cannot be attached.
  - `SelectedEntryFeature_Constraints`: `defaultSelectedEntry` scope comes from `IProvideChoiceEntries.getChoiceEntries()`.
  - `IRowBasedFeature_Constraints`: `rowHandleKind` delegates read/write directly to `rowHandleFeature.kind`.
  - `ImageDefinitionRef_Constraints`: if an enclosing `IDefinesImageSourceScope` returns a `ClosedImageSet`, `image` scope is restricted to that set; otherwise `ModelPlusImportedScope`.
  - `SingleOrMultiLineString_Constraints`: toggling `isMultiLine` converts `singleLineValue` line breaks into `jetbrains.mps.lang.text.Text` `Line`/`Word` nodes and vice versa.
  - `TraceabilityLink_Constraints`: substitutes `$requirementId` into `ProjectConfig.issueTrackerUrlPattern` when `requirementUrl` is queried.

### 4.3 Typesystem Checks & Quick Fixes
- `check_ViewModel_NonTypesystemRule`: errors `"ViewModel names must be unique"` on duplicate `ViewModel.name` in the model.
- `check_GenericViewModelCommand_NonTypesystemRule`: errors `"Command names must be unique"` within a `ViewModelCommandSection`.
- `check_IDependency_NonTypesystemRule` & `check_DependencyOperation_NonTypesystemRule`: errors `"Duplicate name '<name>'"` for duplicate sibling dependencies or dependency operations.
- `check_ViewWidget_NonTypesystemRule`: warns `"Name should not end with '<suffix>' inherently defined by the widget type"` if a widget's `name` duplicates its type suffix (e.g., naming a `ButtonWidget` `"SaveButton"`).
- `check_ViewWidgetCommand_NonTypesystemRule`: errors `"Command <Cmd> needs supported feature: <Feature>"` if a command's target feature has `supported == false`.
- `check_RadioButtonGroupWidget_NonTypesystemRule`: errors `"Can only define custom EnumToString operation info, if isFixedEnumeration is set"`.
- `check_SingleOrMultiLineString_NonTypesystemRule`: requires `multiLineText != null` and empty `singleLineValue` when `isMultiLine = true`; warns `"Richtext is not supported"` on bold/italic/underlined/URL `Word` nodes with quick fix `fix_SimpleWord_QuickFix`.
- `check_CustomPropertyNameBinding_NonTypesystemRule`: errors `"customPropertyBinding must have custom field or getter name"` if both are blank.
- `check_GenerationConfigRef_NonTypesystemRule` & `check_NameBindingConfig_NonTypesystemRule`: error `"Only one GenerationConfig is supported per model"` when multiple `GenerationConfig` / `GenerationConfigRef` roots exist in a model.

### 4.4 Intentions
1. **`AddAllImagesFromFolderIntention`** (`ImageDefinitionRegistry`): batch-imports images from a selected folder into `images`.
2. **`IgnoreInherentFeatureSupport`** (`ViewWidgetFeature`): sets `ignoreInherentSupport = true` (one-way, applicable when `inherentSupport == true && !ignoreInherentSupport`) to allow disabling an inherently supported feature.
3. **`MoveStandardDependencyToRegistryIntention`** (`StandardDependency`): extracts an inline `StandardDependency` into a `DependencyRegistry` and replaces it with a `DependencyRef`.
4. **`OpenTraceabilityLinkInBrowser_Intention`** (`TraceabilityLink`): opens `requirementUrl` in the system browser.
5. **`ToggleCustomOperationNameBinding`** (`ICanHaveCustomOperationName`): attaches/removes `@customOperationName` (`CustomOperationNameBinding`).
6. **`ToggleCustomPropertyNameBinding`** (`ICanHaveCustomPropertyName`): attaches/removes `@customFieldName`/`@customGetterName` (`CustomPropertyNameBinding`).

### 4.5 ALFI Code Generation & Preprocessing Role
1. **Preprocessing (`de.vimotest.generation.preprocessing`)**: runs *before* main generation on `de.vimotest.viewmodel.testing` models to drop ignored `ViewModelFeatureTestSuite` roots (`ignore == true`) and expand data-driven `ViewModelTestScenario`s (those with `dataTable`) into standalone test suites/scenarios, deleting the original data-driven templates before ViewModel-to-ALFI lowering.
2. **Main Lowering (`de.vimotest.viewmodel.generator`)** -> targets `alfi` & `jetbrains.mps.lang.core`:
   - `ViewModel` -> `alfi.ClassDefinition` (`ViewModel_ClassDefinition`) + optional `alfi.ClassDefinition` `<Name>Controller` (`ViewModel_ViewController_ClassDefinition` when `separateControllerViewModel = true`).
   - `ViewWidgetFeature` -> private field + getter `OperationDefinition` (field and getter body omitted when `generateAbstractViewModel = true`), with multiplicity `[0..1]` if `hasOptionalValue()` (e.g., `CheckedFeature` with `supportsTriState = true`) or `[0..*]` if `hasMultipleValues()`.
   - `IRowBasedViewWidget` -> `alfi.ClassDefinition` `<VM><Widget>Row` (`root_mapping_WidgetRow`), including flattened column widget features, `additionalFields`, `RowHandleCustomFeature` (`RowIndex`/`RowHandle` unless `FirstLabelColumn`), and `TreeRowLevelCustomFeature` (`RowDepth`/`ParentRowIndex`/`ParentRowHandle`).
   - `ComboBoxWidget` / `RadioButtonGroupWidget` (`isFixedEnumeration = true`) -> `alfi.EnumerationDefinition` (`<VM><Widget>Option`).
   - `ComboBoxEntriesFeature` (`hasSeparateDisplayValue = true`) -> `<VM><Combo>Entry` `DataTypeDefinition` or `ClassDefinition` (`generateRecordAsEncapsulatedClass = true`, without getters) with `Value` (enum or `String`, overridable via `customSeparateLogicalValueName`) and `DisplayValue` (`String`, overridable via `customSeparateDisplayValueName`).
   - `IDependencyDefinition` (`StandardDependency`, `ViewCallbackDependency`) -> `alfi.ClassDefinition` with `<<interface>>` stereotype (`map_ViewModelDependency`), plus `<Op>Result` `DataTypeDefinition` for multi-result `DependencyOperation`s.
   - `CustomTypeNameBinding` overrides the generated ALFI classifier/enum/parameter-object name (`ViewModelGeneratorNameHelper`), while `CustomFileNameBinding` and `ICanHaveCustomNamespace.namespace` / `getEffectiveNamespace()` lower to ALFI stereotypes `<<CustomCppFileNameWithoutExtension>>` and `<<CustomCppNamespace>>`. All temporary binding attributes (`CustomTypeNameBinding`, `CustomFileNameBinding`, `CustomPropertyNameBinding`, `CustomOperationNameBinding`) and config/registry roots (`GenerationConfig`, `GenerationConfigRef`, `ImageDefinitionRegistry`, `DependencyRegistry`) are dropped, and `AddAlfiNamespacesScript` runs `AlfNamespaceGenerator.generateMissingAlfNamespaces`.
