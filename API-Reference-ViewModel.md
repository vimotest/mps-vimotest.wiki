# `de.vimotest.viewmodel` API Reference

A ViMoTest `ViewModel` declares the state a view exposes, the commands a user or system can invoke, and the collaborators those commands can use. The generator produces an ALFI model for Java, C++ or C#. Application code supplies the command behavior. For example, the generated login API exposes `loginButtonClicked()` with an empty body. [Generated Java ViewModel](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModel.java#L30-L40)

---

## 1. Design Intent & Architecture

### 1.1 MVVM Abstraction & UI-Framework Independence

The state section contains widgets and typed fields. The command section owns load and generic commands. A widget owns its interaction commands, which the editor also displays in the command section. A supported feature exposes observable state. For example, `TextBoxWidget` inherently supports its text, while the login button explicitly enables its enabled-state feature. The generated API exposes `getUsernameTextBoxText()` and `getIsLoginButtonEnabled()`. [Login model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.examples.loginview.mps#L168-L231) · [Generated getters](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModel.java#L6-L29)

### 1.2 Generation configuration

A model can define one `GenerationConfig` root or reuse a configuration through one `GenerationConfigRef` root. The helper looks in the current model for these roots and follows the reference. The model checks report duplicates. With no configuration, the eight Boolean switches are off. [Configuration lookup](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.behavior.mps#L9399-L9687) · [Model checks](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.typesystem.mps)

| Flag | Generated effect when enabled |
|---|---|
| `separateControllerViewModel` | Keeps state and getters on the ViewModel and moves all commands to an abstract controller. Its default name appends `Controller` to the ViewModel name. The command section accepts custom type and file names. References to this ViewModel as a dependency resolve to the controller. With the switch off, the ViewModel owns both state and commands. |
| `generateAbstractViewModel` | Makes the ViewModel, generated row classes, commands and feature getters abstract. Omits feature backing fields and getter bodies. The separate typed-field reduction also omits its getter body but does not set that getter's abstract flag. |
| `useParameterObjects` | Groups a command's inputs into one `parameters` argument. The default type name is the capitalized operation name followed by `Parameters`. In the sandbox a custom binding gives the generated signature `loadViewModel(LoadViewParams parameters)`. [Parameter-object example](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/generationConfig/parameterObject/ParameterObjectCommand_ViewModel.java#L11-L33) |
| `capitalizeOperationNames` | Capitalizes generated command and getter names, for example `LoadViewModel` and `Get…`. The usual unbound names begin with lowercase `load` and `get`. |
| `generateTableUpdatingProperties` | Adds a Boolean updating flag for each row-based widget to the enclosing ViewModel. The default field name is `is<WidgetPrefix>UpdatingRowsFlag`. [Updating flag template](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/generator/templates/de.vimotest.viewmodel.generator.templates%40generator.mps#L3221-L3268) |
| `generateRowsAsReferenceLists` | Marks the local `actualRows` variable as a reference when a generated test reads rows for an assertion. The switch is consumed by the testing generator. [Row assertion template](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/generator/templates/de.vimotest.viewmodel.testing.generator.templates%40generator.mps#L9214-L9265) |
| `generateRecordAsEncapsulatedClass` | Generates a class with private fields and getters for a `RecordType`. Combo-box entry records also become classes, with value and display-value fields. Their class template generates no getters. With the switch off, both use ALFI data types. [Generated record](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/generationConfig/recordAsClass/MyRecordObject.java) · [Model generator](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/generator/templates/de.vimotest.viewmodel.generator.templates%40generator.mps) |
| `generateShortTestCaseNames` | Builds the test operation name from the scenario name. When the scenario has multiple When/Then blocks, the generator appends the zero-based block index before converting the name to an identifier. [Naming rule](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/generator/templates/de.vimotest.viewmodel.testing.generator.utils.mps#L390-L478) · [Generated login tests](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java#L17-L38) |

In the split-controller sample the model explicitly names the generated types `MyViewModel` and `MyViewController`. The former exposes `getIsMyFlagCheckBoxChecked()`. The latter declares `loadViewModel()` and `myFlagCheckBoxChecked(isChecked)`. [Source bindings](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.generationConfig.separateViewModelController.mps#L88-L113) · [ViewModel](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/generationConfig/separateViewModelController/MyViewModel.alf) · [Controller](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/generationConfig/separateViewModelController/MyViewController.alf)

### 1.3 Dependencies and callbacks

The optional `DependencySection` declares collaborators used by a ViewModel. Application or test-environment code wires them to the implementation.

- An inline or registered **`StandardDependency`** defines an interface. Each operation takes zero or more inputs. Zero results yield a void operation, one yields the declared result type, and the template creates a nested `<OperationName>Result` data type for multiple results. [Dependency generator](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/generator/templates/de.vimotest.viewmodel.generator.templates%40generator.mps#L5245-L5615)
- A **`ViewCallbackDependency`** describes calls back to the view. A section accepts one. Its name follows the enclosing ViewModel, dropping the final `Model`. The generated `ViewDependencyView` interface includes `Refresh()` and `ConfirmDeletion()`. [Callback interface](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/dependencies/ViewDependencyView.java)
- A **`DependencyRef`** selects a definition from a dependency registry or another ViewModel in the current or imported models. To share an inline service definition, move it to a registry. [Reference scope](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.constraints.mps#L1314-L1417)
- **`supportsSpying`** enables a generated spy for the dependency. In the sandbox the test environment exposes `MessageBus getMessageBus()` and `LoggerSpy getLogger()`. Its `BuildSut()` hook is where a test adapter can connect those objects to the system under test. [Environment contract](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/dependencies/SimpleDependency_ViewModelTestEnvironment.java#L6-L11) · [Generated adapter scaffold](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/dependencies/SimpleDependency_ViewModelTestEnvironmentImpl.java#L6-L22)

---

## 2. Concept Hierarchy Diagram

Arrows point from a supertype to a subtype. The diagram shows selected relationships. The tables below include each declaration's direct supertypes.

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

The structure declares 69 concepts, 23 interfaces and two enumerations. The tables give each declaration's exact alias and direct supertypes. Properties, children and references are listed below each group. [Language structure](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.structure.mps)

### 3.1 Root ViewModel & Sections (`viewmodel`, `viewmodel.commands`, `viewmodel.empty`, `viewmodel.util`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `ViewModel` | concept (rootable) | `viewmodel` | `viewmodel` | `BaseConcept` | `IValidViMoIdentifier`, `ICustomizableTypeInfo`, `ScopeProvider`, `IReferenceableDependency`, `IHasTraceabilityLinks` | Root definition of a screen's ViewModel state, commands, dependencies, and traceability links. |
| `ViewModelStateSection` | concept | `viewmodel` | `state` | `AbstractStructType` | *none* | Container for `ViewWidget`s and `FieldStructContent` data fields (`contents: IStructContent[0..*]`). |
| `ViewModelCommandSection` | concept | `viewmodel.commands` | `commands` | `BaseConcept` | `ICanHaveCustomTypeName`, `ICanHaveCustomFileName` | Container for top-level ViewModel commands (`LoadCommand`, `GenericViewModelCommand`). Supports custom controller class/file names when `separateControllerViewModel` is enabled. |
| `IViewModelCommandSectionContent` | interface | `viewmodel.commands` | *none* | *none* | *none* | Marker interface for elements allowed inside `ViewModelCommandSection.contents`. |
| `EmptyCommandSectionContent` | concept | `viewmodel.empty` | *none* | `BaseConcept` | `IViewModelCommandSectionContent` | Blank-line placeholder inside `ViewModelCommandSection` for projectional editing ergonomics. |
| `ILinkedViewModelTest` | interface | `viewmodel.util` | *none* | *none* | *none* | Implemented by `ViewModelFeatureTestSuite` in the testing language so a ViewModel can link to its test suites in the editor (`with test <Suite>`). Only suites in the same model whose `targetViewModel` is the ViewModel are listed. |

**Children, References & Properties (Group 3.1):**

- **`ViewModel`**
  - Properties: `baseName : string` (`name` is computed via constraint from `baseName`; see §4.2), `namespace : string` (custom namespace, from `ICustomizableTypeInfo`; lowered to the C++ namespace, see [Name Bindings](Name-Bindings)), `supportsSpying : boolean` (from `IReferenceableDependency`; used when another ViewModel references this one as a dependency)
  - Children: `commandSection -> ViewModelCommandSection [1]`, `stateSection -> ViewModelStateSection [1]`, `dependencySection -> DependencySection [0..1]` *(plus inherited `traceabilityLinks -> TraceabilityLink [0..*]`)*
  - References: *none*
- **`ViewModelStateSection`**: inherits `contents -> IStructContent [0..*]` from `de.vimotest.types.AbstractStructType`.
- **`ViewModelCommandSection`**: children `contents -> IViewModelCommandSectionContent [0..*]`; initialized (`__init__`) with a `LoadCommand` child.
- **`IViewModelCommandSectionContent`**, **`EmptyCommandSectionContent`**, **`ILinkedViewModelTest`**: no own properties, children, or references.

---

### 3.2 Widgets, Subcomponents, Columns & Image Registry (`widgets*`)

Usage guides with sandbox examples and generated code: [Widgets and Sub-Components](Widgets-and-Sub-Components) and [Row and Tree Widgets](Row-and-Tree-Widgets).

#### 3.2.1 Base Widget Abstractions (`widgets`, `widgets.util`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `ViewWidget` | abstract concept | `widgets` | *none* | `BaseConcept` | `IValidViMoIdentifier`, `IStructContent` | Base concept for all UI widgets inside `ViewModelStateSection`. |
| `SubComponentViewWidget` | abstract concept | `widgets.util` | *none* | `ViewWidget` | *none* | Base for widgets nested inside another composite widget (`RadioButtonWidget`, `TableColumnWidget`, `TreeColumnWidget`); controls parent-name prefixing during generation. |
| `IViewWidgetComposite` | interface | `widgets.util` | *none* | *none* | *none* | Implemented by widgets containing child `ViewWidget`s (`TableViewWidget`, `TreeViewWidget`, `RadioButtonGroupWidget`) so `reduce_ViewWidget` flattens/emits child widget properties. |

- **`ViewWidget`**, **`SubComponentViewWidget`**: no own properties, children, or references (inherit `name` via `IValidViMoIdentifier`). **`IViewWidgetComposite`** declares the behavior method `getChildWidgets()` and contributes no structural fields.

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

A new textbox, checkbox or button starts with its fill-text, check or click command respectively. The optional child cardinality means an author can remove that command. [Widget constructors](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.behavior.mps)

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
| `ComboBoxEntry` | concept | `widgets.choices` | `entry` | `BaseConcept` | `IChoiceEntry` | Static choice item inside `ComboBoxEntriesFeature.defaultEntries`. `name` is the displayed text; `value` reads and writes `name` unless the entries feature has `hasSeparateDisplayValue`, in which case `value` is the separate logical value (sandbox: name `Option 1`, value `Option1`). |
| `RadioButtonGroupWidget` | concept | `widgets.choices` | `radio button group` | `ViewWidget` | `IViewWidgetComposite`, `IProvideChoiceEntries`, `ICustomizableTypeInfo`, `IEnumDefinition` | Group of mutually exclusive `RadioButtonWidget`s; generates `<VM><Widget>Option` enum when `isFixedEnumeration = true`. |
| `RadioButtonWidget` | concept | `widgets.choices` | `radio button` | `SubComponentViewWidget` | `IChoiceEntry` | Individual radio button option inside a `RadioButtonGroupWidget`. |
| `IProvideChoiceEntries` | interface | `widgets.choices` | *none* | *none* | *none* | Unified interface for widgets supplying selectable `IChoiceEntry` items (`ComboBoxWidget`, `RadioButtonGroupWidget`). |
| `IChoiceEntry` | interface | `widgets.choices` | *none* | `INamedConcept` | *none* | Represents a selectable choice entry (`ComboBoxEntry`, `RadioButtonWidget`). |
| `IProvideComboBoxConfig` | interface | `widgets.choices` | *none* | *none* | *none* | Implemented by `ComboBoxEntriesFeature` to expose combo box enumeration/display-value configuration. |

A new combo box starts with a select-entry command. A new radio-button group starts with `isFixedEnumeration` enabled. [Widget behavior](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.behavior.mps)

**Members (Group 3.2.3):**

- **`ComboBoxWidget`**: property `namespace : string` (from `ICustomizableTypeInfo`); children `comboBoxEntriesFeature -> ComboBoxEntriesFeature [1]`, `selectedEntryFeature -> SelectedEntryFeature [1]`, `textFeature -> TextFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `selectEntryCommand -> SelectEntryCommand [0..1]`, `fillTextCommand -> FillTextCommand [0..1]`, `customEnumToStringOperationInfo -> EnumToStringOperationInfo [0..1]` (from `IEnumDefinition`; customizes the generated enum-to-string activity of a fixed-choice combo box).
- **`ComboBoxEntry`**: property `value : string`.
- **`RadioButtonGroupWidget`**: properties `isFixedEnumeration : boolean`, `namespace : string`; children `selectedEntryFeature -> SelectedEntryFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `selectEntryCommand -> SelectEntryCommand [0..1]`, `radioButtonWidgets -> RadioButtonWidget [0..*]`, `customEnumToStringOperationInfo -> EnumToStringOperationInfo [0..1]`.
- **`RadioButtonWidget`**: children `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`.
- **`IProvideChoiceEntries`** exposes `getChoiceEntries()`. **`IProvideComboBoxConfig`** exposes `isFixedEnumeration()` and `hasSeparateDisplayValue()`. These interfaces and **`IChoiceEntry`** contribute no structural fields.

#### 3.2.4 Structured Row & Column Widgets (`widgets.structures`, `widgets.structures.row`, `widgets.structures.column`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `ListViewWidget` | concept | `widgets.structures` | `list view` | `ViewWidget` | `IRowBasedViewWidget` | Single-column row-based list widget; generates `<VM><List>Row` class. |
| `TableViewWidget` | concept | `widgets.structures` | `table view` | `ViewWidget` | `IRowBasedViewWidget`, `IViewWidgetComposite` | Multi-column row-based table widget with `TableColumnWidget` children; generates `<VM><Table>Row` class. |
| `TreeViewWidget` | concept | `widgets.structures` | `tree view` | `ViewWidget` | `IRowBasedViewWidget`, `IViewWidgetComposite` | Hierarchical multi-column tree widget with `TreeColumnWidget` children and depth/parent row-level encoding. |
| `IRowBasedViewWidget` | interface | `widgets.structures.row` | *none* | `INamedConcept` | *none* | Common interface for row-based widgets (`ListViewWidget`, `TableViewWidget`, `TreeViewWidget`); carries extra typed row fields (`additionalFields`). |
| `ITableRow` | interface | `widgets.structures.row` | *none* | *none* | *none* | Supplies the cell widgets of a row through `getCellWidgets()`. |
| `ITreeRow` | interface | `widgets.structures.row` | *none* | `ITableRow` | *none* | Extends `ITableRow` with `getTreeRowDepth()`. |
| `ITableColumn` | interface | `widgets.structures.column` | *none* | *none* | *none* | Common interface for table/tree/list columns defining a column `header`. |
| `ColumnDefinition` | concept | `widgets.structures.column` | `column` | `BaseConcept` | `ITableColumn` | Column cell widget definition used directly in `ListViewWidget.columnFeature` (and legacy `columnDefinitions_old` / `columnsFeature_old`). Its concept documentation calls it nearly obsolete. `header` reads the cell widget's name; the cell widget must not be a row-based widget. |
| `TableColumnWidget` | concept | `widgets.structures.column` | `table column` | `SubComponentViewWidget` | `ITableColumn` | Named column widget for `TableViewWidget` with header `textFeature`, `visibilityFeature`, `enabledFeature`, and cell `widgetType`. |
| `TreeColumnWidget` | concept | `widgets.structures.column` | `tree column` | `TableColumnWidget` | *none* | Specialized column widget for `TreeViewWidget` inheriting all `TableColumnWidget` children/features. |

**Members (Group 3.2.4):**

- **`IRowBasedViewWidget`**: children `additionalFields -> FieldStructContent [0..*]`.
- **`ITableColumn`**: property `header : string`.
- **`ColumnDefinition`**: children `widgetType -> ViewWidget [1]`.
- **`ListViewWidget`**: children `widgetListRowsFeature -> WidgetListRowsFeature [1]`, `columnFeature -> ColumnDefinition [1]`, `selectedRowFeature -> SelectedRowFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `selectRowCommand -> SelectRowCommand [0..1]`.
- **`TableViewWidget`**: children `widgetTableRowsFeature -> WidgetTableRowsFeature [1]`, `tableColumnWidgets -> TableColumnWidget [0..*]`, `columnDefinitions_old -> ColumnDefinition [0..*]` *(deprecated)*, `selectedRowFeature -> SelectedRowFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `selectRowCommand -> SelectRowCommand [0..1]`.
- **`TreeViewWidget`**: children `widgetTreeRowsFeature -> WidgetTreeRowsFeature [1]`, `treeColumnWidgets -> TreeColumnWidget [0..*]`, `columnsFeature_old -> ColumnDefinition [0..*]` *(deprecated)*, `selectedRowFeature -> SelectedRowFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `selectRowCommand -> SelectRowCommand [0..1]`.
- **`TableColumnWidget`** declares the following children, which `TreeColumnWidget` inherits: `textFeature -> TextFeature [1]`, `visibilityFeature -> VisibilityFeature [1]`, `enabledFeature -> EnabledFeature [1]`, `widgetType -> ViewWidget [1]`.
- **`ITableRow`** and **`ITreeRow`** declare behavior methods only. **`IRowBasedViewWidget`** also exposes `getRowBasedFeature()` and `getFirstLabelColumn()`.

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
| `IRowBasedFeature` | interface | `features.rowbased` | *none* | `ICustomizableTypeInfo` | *none* | Shared contract for row-based features managing row handles and optional updating flags. |
| `IHasRowHandle` | interface | `features.rowbased` | *none* | *none* | *none* | Contract for nodes carrying either numeric (`indexRowHandle`) or string (`stringRowHandle`) row handle values. |
| `RowHandleValue` | concept | `features.rowbased` | `rowhandle` | `BaseConcept` | `IHasRowHandle` | Concrete node storing a row handle value. |
| `CustomFeature` | abstract concept | `widgets.util` | *none* | `FeatureBase` | *none* | Base for auxiliary generated properties attached to widgets or row classes (`RowHandleCustomFeature`, `UpdatingRowsFlagCustomFeature`, `TreeRowLevelCustomFeature`). |
| `RowHandleCustomFeature` | concept | `features.custom` | `row handle` | `CustomFeature` | *none* | Generates `RowIndex : Integer` or `RowHandle : String` on `<VM><Widget>Row` classes (skipped when `FirstLabelColumn`). |
| `UpdatingRowsFlagCustomFeature` | concept | `features.custom` | `updating rows flag` | `CustomFeature` | *none* | Generates `is<WidgetPrefix>UpdatingRowsFlag : Boolean` on the ViewModel when `generateTableUpdatingProperties = true`. |
| `TreeRowLevelCustomFeature` | concept | `features.custom` | `tree row level` | `CustomFeature` | *none* | Generates `RowDepth : Integer` (`ByDepth`), `ParentRowIndex : Integer`, or `ParentRowHandle : String` (`ByParentRowHandle`) on tree row classes. |

**Members (Group 3.3):**

- **`ViewWidgetFeature`** has Boolean properties `supported`, `inherentSupport` and `ignoreInherentSupport`. The widget determines inherent support. While it applies, `supported` reads as true. The **Ignore Inherent Feature Support** intention makes the stored support flag effective. [Support constraints](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.constraints.mps#L365-L430)
- **`CheckedFeature`**: properties `defaultIsChecked : NullableBoolean`, `supportsTriState : boolean`.
- **`TextFeature`**: property `old_defaultText : string` *(deprecated)*; child `defaultText -> SingleOrMultiLineString [1]`.
- **`ToolTipFeature`**: property `old_defaultToolTipText : string` *(deprecated)*; child `defaultToolTipText -> SingleOrMultiLineString [1]`.
- **`TextColorFeature`**: property `defaultColorCode : string`.
- **`ImageSourceFeature`**: child `defaultImage -> ImageDefinitionRef [1]`; reference `basedOnImageSet -> ClosedImageSet [0..1]`.
- **`SelectedRowFeature`**: property `supportMultipleSelectedRows : boolean`.
- **`SelectedEntryFeature`**: reference `defaultSelectedEntry -> ComboBoxEntry [0..1]`.
- **`ComboBoxEntriesFeature`**: properties `old_defaultText : string` *(deprecated)*, `isFixedEnumeration : boolean`, `hasSeparateDisplayValue : boolean`, `customSeparateLogicalValueName : string`, `customSeparateDisplayValueName : string`; children `defaultEntries -> ComboBoxEntry [0..*]`.
- **`IRowBasedFeature`**: properties `rowHandleKind : RowHandleKind` *(synced via constraint with `rowHandleFeature.kind`)*, `namespace : string` (from `ICustomizableTypeInfo`, for the generated row class); children `rowHandleFeature -> RowHandleCustomFeature [1]`, `updatingRowsFlagFeature -> UpdatingRowsFlagCustomFeature [1]`.
- **`WidgetTreeRowsFeature`**: child `treeRowLevelFeature -> TreeRowLevelCustomFeature [1]` *(plus inherited `IRowBasedFeature` members)*.
- **`IHasRowHandle`** / **`RowHandleValue`**: properties `indexRowHandle : integer`, `stringRowHandle : string`.
- **`RowHandleCustomFeature`**: property `kind : RowHandleKind`.
- **`TreeRowLevelCustomFeature`**: property `kind : TreeRowLevelKind`.
- **`VisibilityFeature`**, **`EnabledFeature`**, **`WidgetListRowsFeature`**, **`WidgetTableRowsFeature`**, **`UpdatingRowsFlagCustomFeature`**, **`FeatureBase`**, **`CustomFeature`**: no additional own members beyond inherited ones.

---

### 3.4 Commands, Operations & Parameters (`commands.base`, `commands`, `core`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `IOperation` | interface | `core` | *none* | `INamedConcept` | *none* | Common interface for callable operations (`ICommand`, `DependencyOperation`) scoping `OperationParameter` and `OperationResult`. |
| `OperationParameter` | concept | `core` | `parameter` | `FieldStructContent` | *none* | Typed input parameter on `AbstractParameterizedCommand` or `DependencyOperation` (must appear inside an `IOperation`). |
| `OperationResult` | concept | `core` | `result` | `FieldStructContent` | *none* | Typed return value slot on `DependencyOperation` (forbidden under `AbstractParameterizedCommand`; `name` fixed to `"_operationResult"`). |
| `ICommand` | interface | `viewmodel.commands` | *none* | `IOperation`, `IViewModelCommandSectionContent`, `ICanHaveCustomTypeName` | *none* | Unified command interface across top-level ViewModel commands and widget commands. |
| `AbstractParameterizedCommand` | abstract concept | `commands.base` | *none* | `AbstractNamedStructType` | `ICommand` | Base for ViewModel/Controller commands supporting typed `OperationParameter`s and optional `*Parameters` parameter objects. |
| `GenericViewModelCommand` | concept | `commands.base` | `generic command` | `AbstractParameterizedCommand` | *none* | User-defined ViewModel/Controller command with arbitrary parameters (`contents: OperationParameter[*]`). |
| `LoadCommand` | concept | `commands` | `load view model` | `AbstractParameterizedCommand` | *none* | Standard initialization command (`name = "LoadViewModel"`, auto-added to `ViewModelCommandSection` on creation). |
| `ViewWidgetCommand` | abstract concept | `commands.base` | *none* | `BaseConcept` | `ICommand`, `ICanHaveCustomOperationName` | Base for user-interaction commands nested on `ViewWidget`s. |
| `CheckCommand` | concept | `commands` | `check` | `ViewWidgetCommand` | *none* | Declares the input for a change to checkbox state (`CheckedFeature`), generating `<widget><TypeSuffix>Checked(isChecked)`, for example `showPasswordCheckBoxChecked(Boolean isChecked)`; the naming rule for all widget commands is in [Commands and Operations](Commands-and-Operations). |
| `ClickCommand` | concept | `commands` | `click` | `ViewWidgetCommand` | *none* | Declares a button-click command, generating `<Widget>Clicked()`. |
| `FillTextCommand` | concept | `commands` | `fill text` | `ViewWidgetCommand` | *none* | Declares text input on `TextBoxWidget` or editable `ComboBoxWidget` (`TextFeature`), generating `<Widget>TextFilled(text)`. |
| `SelectRowCommand` | concept | `commands` | `select row` | `ViewWidgetCommand` | *none* | Declares a selection command on a list, table or tree. The argument is a row handle or index. Multi-selection uses `rowHandles` or `rowIndices`. [Generated signatures](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/commands/SelectRowCommand_ViewModel.java#L73-L88) |
| `SelectEntryCommand` | concept | `commands` | `select entry` | `ViewWidgetCommand` | *none* | Declares a selection command on `ComboBoxWidget` or `RadioButtonGroupWidget` (`SelectedEntryFeature`), generating `<Widget>EntrySelected(…)`: `entryOption: <Option>` for a fixed-choice combo box, `entryName: String` otherwise; a radio button group generates `entryName` typed with its option enum. |

**Members (Group 3.4):**

- **`AbstractParameterizedCommand`** (`GenericViewModelCommand`, `LoadCommand`): property `hasParameters : boolean`; inherits `contents -> IStructContent [0..*]` from `AbstractStructType` (constrained to `OperationParameter` or `EmptyStructContent`).
- **`ViewWidgetCommand`** (`CheckCommand`, `ClickCommand`, `FillTextCommand`, `SelectRowCommand`, `SelectEntryCommand`): property `generateNoRowHandleParameter : boolean` (suppresses the row parameter on column-nested widget commands when row-level invocation is not desired). In the current generator the row parameter of such a command is always `rowIndex: Integer`, also for widgets with string row handles (sandbox `ListViews_ViewModel.MyButtons`); see [Row and Tree Widgets](Row-and-Tree-Widgets#row-based-widget-commands).
- **`OperationParameter`**, **`OperationResult`**: inherit `typeName` and `name` from `FieldStructContent` (`TypedElementDefinition`).
- **`IOperation`** exposes `getDefinedParameters()` and `getDefinedResults()` through behavior. `ICommand` supplies no results. Its `hasParameters()` determines eligibility for a generated parameter object.

---

### 3.5 Dependencies & Dependency Registries (`dependencies`, `dependencies.view`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `DependencyRegistry` | concept (rootable) | `dependencies` | `dependency registry` | `BaseConcept` | `IValidViMoIdentifier` | Root catalog of shared `IDependencyDefinition`s reusable across multiple ViewModels via `DependencyRef` (dropped during ALFI generation after its dependencies are mapped). |
| `DependencySection` | concept | `dependencies` | `dependencies` | `BaseConcept` | *none* | Optional section inside `ViewModel` holding inline `IDependencyDefinition`s and/or `DependencyRef`s. |
| `IDependencySectionContent` | interface | `dependencies` | *none* | *none* | *none* | Common type for dependency-section entries. `getDependency()` resolves an entry to its target. |
| `IReferenceableDependency` | interface | `dependencies` | *none* | `INamedConcept`, `ICustomizableTypeInfo` | *none* | Targetable by `DependencyRef`: implemented by `IDependencyDefinition` (`StandardDependency`, `ViewCallbackDependency`) and `ViewModel`. |
| `IDependencyDefinition` | interface | `dependencies` | *none* | `IValidViMoIdentifier`, `IDependencySectionContent`, `IReferenceableDependency` | *none* | Contract for declared dependency interfaces containing `DependencyOperation` methods; mapped to ALFI `<<interface>>` classes. |
| `StandardDependency` | concept | `dependencies` | `dependency` | `BaseConcept` | `IDependencyDefinition` | General service/repository/API dependency interface (`dependency Foo { ... }`). |
| `ViewCallbackDependency` | concept | `dependencies.view` | `view callback` | `BaseConcept` | `IDependencyDefinition` | View callback interface emitted from ViewModel/Controller back to the UI View (max 1 per `DependencySection`; auto-named `<X>View`). |
| `DependencyRef` | concept | `dependencies` | *none* | `BaseConcept` | `IDependencySectionContent` | Names a collaborator in the dependency section. The reference targets a registered dependency or another visible ViewModel. |
| `DependencyOperation` | concept | `dependencies` | `dependency operation` | `BaseConcept` | `IOperation` | Operation signature on an `IDependencyDefinition` with `parameters` and `result`s. |

**Members (Group 3.5):**

- **`DependencyRegistry`**: children `dependencies -> IDependencyDefinition [0..*]`.
- **`DependencySection`**: children `contents -> IDependencySectionContent [0..*]`.
- **`IReferenceableDependency`**: properties `supportsSpying : boolean`, `namespace : string` (from `ICustomizableTypeInfo`).
- **`IDependencyDefinition`** (`StandardDependency`, `ViewCallbackDependency`): children `operations -> DependencyOperation [0..*]`.
- **`DependencyRef`**: reference `ref -> IReferenceableDependency [1]`.
- **`DependencyOperation`**: children `parameters -> OperationParameter [0..*]`, `result -> OperationResult [0..*]`.
- **`IDependencySectionContent`** contributes no structural fields. Its behavior includes `getDependency()` and `isInRegistry()`.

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
| `ISingleOrMultiLineStringSupport` | interface | `util.values` | *none* | *none* | *none* | Implemented by text-bearing widgets (`LabelWidget`, `TextBoxWidget`, `ButtonWidget`, `CheckBoxWidget`, `ComboBoxWidget`) to gate multiline support (`supportsMultiLineString()`). Only `LabelWidget` and `TextBoxWidget` return `true`; button, checkbox and combo box text stays single-line. Strings outside such a widget (e.g. in test assertions) may always be multiline. See [Multiline strings](ViewModel-Description-DSL#multiline-strings). |
| `ICanHaveMultipleValues` | interface | `util.values` | *none* | *none* | *none* | Implemented by features that can lower to `[0..*]` multiplicity (`TextFeature`, `ToolTipFeature`, `SelectedRowFeature`, `ComboBoxEntriesFeature`, `WidgetListRowsFeature`, `WidgetTableRowsFeature`, `WidgetTreeRowsFeature`). |
| `IHasTraceabilityLinks` | interface | `core.traceability` | *none* | *none* | *none* | Attaches requirement traceability links (`TraceabilityLink[0..*]`). Implemented by `ViewModel` and, in the testing language, by `ViewModelFeatureTestSuite` and `ViewModelTestScenario`; see [Traceability Links](Traceability-Links). |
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

The enum declaration and the initial value assigned to a new model node can differ. [Row-handle constructor](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.behavior.mps#L9279-L9301) · [Row-based feature constructor](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.behavior.mps#L10540-L10563)

| Enumeration | `virtualPackage` | Default Literal | Literals (`name` -> `presentation`) | Usage |
|---|---|---|---|---|
| `RowHandleKind` | `features.rowbased` | `IndexRowHandle` | `IndexRowHandle` (`"index row handle"`), `StringRowHandle` (`"string row handle"`), `FirstLabelColumn` (`"use first label column as row handle"`) | New row-based features and row-handle nodes initialize to `StringRowHandle`. The selected kind configures how rows in `ListViewWidget`, `TableViewWidget`, and `TreeViewWidget` are identified in generated row classes (`RowIndex: Integer` vs `RowHandle: String` vs omitted when using first `LabelWidget` column) and `SelectRowCommand` parameters. |
| `TreeRowLevelKind` | `features.rowbased` | `ByDepth` | `ByDepth` (`"numeric depth"`), `ByParentRowHandle` (`"parent row handle"`) | Configures how `TreeViewWidget` hierarchy is encoded on generated row classes (`RowDepth: Integer` vs `ParentRowIndex: Integer` / `ParentRowHandle: String`). |

---

## 4. Projectional Editor Syntax, Rules & Code Generation

### 4.1 Projectional Editor Syntax

In the Login example the editor labels the state section **widgets** because it contains only widgets. Empty placeholder rows also qualify. Adding a typed data field changes that heading to **state**, the concept alias. Selecting a widget opens its inspector, where the model author can configure its supported features and commands. [State and command editors](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.editor.mps#L1248-L1453)

The **commands** section projects the following entries. The widget names in that list identify the widget that owns the command. The sample also links to its test suite from the ViewModel header. [Login model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.examples.loginview.mps#L168-L236) · [Generated Java operations](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModel.java#L31-L40)

| Command shown in MPS | Stored on | Generated Java operation |
|---|---|---|
| `load view model command LoadViewModel` | ViewModel command section | `loadViewModel()` |
| `fill text command Username` | `Username` textbox | `usernameTextBoxTextFilled(String text)` |
| `fill text command Password` | `Password` textbox | `passwordTextBoxTextFilled(String text)` |
| `check command ShowPassword` | `ShowPassword` checkbox | `showPasswordCheckBoxChecked(Boolean isChecked)` |
| `click command Login` | `Login` button | `loginButtonClicked()` |

The widget previews help edit the specification. A generated test can invoke a text-fill operation and then inspect a getter to check the application's response. The Java scaffold supplies the method signature and leaves its body empty. [Login test](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java#L17-L38) · [Command bodies](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModel.java#L31-L40)

Other editor forms include the following.

- **`StandardDependency`**: `dependency <name> { <operations...> }`
- **`DependencyRef`**: `ref <target>`
- **`ProjectConfig`**: `project config\n  issue tracker URL: <issueTrackerUrlPattern> use $requirementId as placeholder`
- **`GenerationConfigRef`**: `reuse <ref> from <modelName>[.<virtualPackage>]`
- **`ViewWidget`**: `<type alias + feature indicators> <name> <live Swing/MPS widget rendering>` (`ViewWidget_NodeFactory` copies `name` from `sampleNode` on concept substitution).
- **Bindings**: `@customPropertyName fieldName='<customFieldName>', getterName='<customGetterName>'` (`CustomPropertyNameBinding`) and `@customOperationName '<customName>'` (`CustomOperationNameBinding`) rendered directly above the attributed node.

### 4.2 Key Constraints & Reference Scopes

- **Computed ViewModel name.** An empty `baseName` stays empty. `Login`, `LoginView` and `LoginViewModel` all yield `LoginViewModel`. [Name constraint](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.constraints.mps)
- **Auto-computed `ViewCallbackDependency.name` & Uniqueness** (`ViewCallbackDependency_Constraints`): strips trailing `"Model"` if `ViewModel.name.endsWith("ViewModel")` (producing `<X>View`); `canBeChild` allows at most one `ViewCallbackDependency` per `DependencySection`.
- **Dependency Reference Scope** (`DependencyRef_Constraints`): resolves across all `DependencyRegistry.dependencies` and all other `ViewModel` roots (excluding the enclosing `ViewModel` itself) in the model and imported models.
- **ViewModel Member Scopes** (`ViewModel__BehaviorDescriptor.getScope`): scopes `ViewWidget` references to `stateSection.contents` and `AbstractParameterizedCommand` references to `commandSection.contents`.
- **Containment & Command Parameter/Result Guards**:
  - `ViewWidget_Constraints`: the parent or one of its ancestors must be a `ViewModelStateSection`. This admits nested column widgets and radio buttons as well as top-level widgets.
  - `AbstractParameterizedCommand` substitutes `GenericViewModelCommand` as its default concrete concept. Its `contents` link accepts operation parameters and empty struct placeholders.
  - `OperationParameter_Constraints`: must have an `IOperation` ancestor.
  - `OperationResult` requires an `IOperation` ancestor and rejects an `AbstractParameterizedCommand` as its direct parent. Its computed `name` is `_operationResult`.
- **Widget & Feature Consistency**:
  - `ComboBoxWidget_Constraints`: when `isFixedEnumeration = true`, `textFeature.supported` must be `false` and `fillTextCommand` cannot be attached.
  - `SelectedEntryFeature_Constraints`: the parent supplies the `defaultSelectedEntry` scope through `getChoiceEntries()`. The reference itself declares `ComboBoxEntry` as its target type.
  - `IRowBasedFeature_Constraints`: `rowHandleKind` delegates read/write directly to `rowHandleFeature.kind`.
  - `ImageDefinitionRef_Constraints`: if an enclosing `IDefinesImageSourceScope` returns a `ClosedImageSet`, `image` scope is restricted to that set; otherwise `ModelPlusImportedScope`.
  - `SingleOrMultiLineString_Constraints`: toggling `isMultiLine` converts `singleLineValue` line breaks into `jetbrains.mps.lang.text.Text` `Line`/`Word` nodes and vice versa.
  - `TraceabilityLink_Constraints`: uses the first `ProjectConfig` in the current or imported models. With a nonempty pattern and requirement ID, it substitutes the ID for `$requirementId`. Otherwise the URL is empty.

### 4.3 Typesystem Checks & Quick Fixes

The [model checks](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.typesystem.mps) report the following diagnostics.

- `check_ViewModel_NonTypesystemRule`: errors `"ViewModel names must be unique"` when `getFqName()` matches another ViewModel in the same model.
- `check_GenericViewModelCommand_NonTypesystemRule`: errors `"Command names must be unique"` for duplicate generic-command names in the enclosing ViewModel.
- `check_IDependency_NonTypesystemRule` & `check_DependencyOperation_NonTypesystemRule`: errors `"Duplicate name '<name>'"` for two dependency definitions with the same name and dependency namespace in the current or imported models. For operations, only sibling `DependencyOperation` names are compared.
- `check_ViewWidget_NonTypesystemRule`: warns `"Name should not end with '<suffix>' inherently defined by the widget type"` if a widget's `name` duplicates its type suffix (e.g., naming a `ButtonWidget` `"SaveButton"`).
- `check_ViewWidgetCommand_NonTypesystemRule`: errors `"Command <Cmd> needs supported feature: <Feature>"` if a command's target feature has `supported == false`.
- `check_RadioButtonGroupWidget_NonTypesystemRule`: errors `"Can only define custom EnumToString operation info, if isFixedEnumeration is set"`.
- `check_SingleOrMultiLineString_NonTypesystemRule`: requires `multiLineText != null` and empty `singleLineValue` when `isMultiLine = true`; warns `"Richtext is not supported"` on bold/italic/underlined/URL `Word` nodes with quick fix `fix_SimpleWord_QuickFix`.
- `check_CustomPropertyNameBinding_NonTypesystemRule`: errors `"customPropertyBinding must have custom field or getter name"` if both are blank.
- `check_GenerationConfigRef_NonTypesystemRule` & `check_NameBindingConfig_NonTypesystemRule`: error `"Only one GenerationConfig is supported per model"` when multiple `GenerationConfig` / `GenerationConfigRef` roots exist in a model.

### 4.4 Intentions

1. **`AddAllImagesFromFolderIntention`** (`ImageDefinitionRegistry`): batch-imports images from a selected folder into `images`.
2. **`IgnoreInherentFeatureSupport`** (`ViewWidgetFeature`): sets `ignoreInherentSupport = true` (one-way, applicable when `inherentSupport == true && !ignoreInherentSupport`) to allow disabling an inherently supported feature.
3. **`MoveStandardDependencyToRegistryIntention`** (`StandardDependency`): extracts an inline `StandardDependency` into a `DependencyRegistry` and replaces it with a `DependencyRef`. The intention is parameterized: it offers every existing registry plus `<NewRegistry>`.
4. **`OpenTraceabilityLinkInBrowser_Intention`** (`TraceabilityLink`): opens `requirementUrl` in the system browser.
5. **`ToggleCustomOperationNameBinding`** (`ICanHaveCustomOperationName`): attaches/removes `@customOperationName` (`CustomOperationNameBinding`).
6. **`ToggleCustomPropertyNameBinding`** (`ICanHaveCustomPropertyName`): adds or removes the `@customPropertyName` binding, which can supply a field name, a getter name, or both.

### 4.5 ALFI Code Generation & Preprocessing Role

1. **The test preprocessor** removes ignored suites and expands a data-driven scenario into a suite with one scenario per data row. It removes the original scenario before lowering. [Preprocessing generator](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.generation.preprocessing/generator/templates/de.vimotest.generation.preprocessing.generator.templates%40generator.mps)
2. **The ViewModel generator** maps the following elements to ALFI. [Generator mappings](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/generator/templates/de.vimotest.viewmodel.generator.templates%40generator.mps#L787-L981)
   - `ViewModel` -> `alfi.ClassDefinition` (`ViewModel_ClassDefinition`) + optional `alfi.ClassDefinition` `<Name>Controller` (`ViewModel_ViewController_ClassDefinition` when `separateControllerViewModel = true`).
   - A supported `ViewWidgetFeature` -> private field + getter `OperationDefinition` (field and getter body omitted when `generateAbstractViewModel = true`), with multiplicity `[0..1]` if `hasOptionalValue()` (e.g., `CheckedFeature` with `supportsTriState = true`) or `[0..*]` if `hasMultipleValues()`.
   - `IRowBasedViewWidget` -> `alfi.ClassDefinition` `<VM><Widget>Row` (`root_mapping_WidgetRow`), including flattened column widget features, `additionalFields`, `RowHandleCustomFeature` (`RowIndex`/`RowHandle` unless `FirstLabelColumn`), and for trees, `TreeRowLevelCustomFeature` (`RowDepth`/`ParentRowIndex`/`ParentRowHandle`).
   - `ComboBoxWidget` / `RadioButtonGroupWidget` (`isFixedEnumeration = true`) -> `alfi.EnumerationDefinition` (`<VM><Widget>Option`).
   - `ComboBoxEntriesFeature` (`hasSeparateDisplayValue = true`) -> `<VM><Combo>Entry` `DataTypeDefinition` or `ClassDefinition` (`generateRecordAsEncapsulatedClass = true`, without getters) with `Value` (enum or `String`, overridable via `customSeparateLogicalValueName`) and `DisplayValue` (`String`, overridable via `customSeparateDisplayValueName`).
   - `IDependencyDefinition` (`StandardDependency`, `ViewCallbackDependency`) -> `alfi.ClassDefinition` with `<<interface>>` stereotype (`map_ViewModelDependency`), plus `<Op>Result` `DataTypeDefinition` for multi-result `DependencyOperation`s.
   - `CustomTypeNameBinding` overrides the generated ALFI classifier/enum/parameter-object name (`ViewModelGeneratorNameHelper`), while `CustomFileNameBinding` and `ICanHaveCustomNamespace.namespace` / `getEffectiveNamespace()` lower to ALFI stereotypes `<<CustomCppFileNameWithoutExtension>>` and `<<CustomCppNamespace>>`. All temporary binding attributes (`CustomTypeNameBinding`, `CustomFileNameBinding`, `CustomPropertyNameBinding`, `CustomOperationNameBinding`) and config/registry roots (`GenerationConfig`, `GenerationConfigRef`, `ImageDefinitionRegistry`, `DependencyRegistry`) are dropped, and `AddAlfiNamespacesScript` runs `AlfNamespaceGenerator.generateMissingAlfNamespaces`.
