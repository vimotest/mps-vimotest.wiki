# API Reference: `de.vimotest.viewmodel.testing`

**Extended Languages**: `de.vimotest.viewmodel`, `de.vimotest.types`

**Language Version**: `1`

**Elements**: 77 concepts, 20 interfaces and 1 enumeration. [Language descriptor](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/de.vimotest.viewmodel.testing.mpl#L222-L225) · [Structure model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/models/de.vimotest.viewmodel.testing.structure.mps)

---

## 1. Design Intent

`de.vimotest.viewmodel.testing` defines a projectional **Behavior-Driven Development (BDD)** specification language for testing `ViewModel` definitions from `de.vimotest.viewmodel`.

1. **BDD Given–When–Then Executable Specifications**:
   - A `ViewModelFeatureTestSuite` targets a single `ViewModel` and organizes `ViewModelTestScenario` nodes.
   - A scenario has zero or more Given clauses and one or more When/Then groups. Each group generates an independent test case that repeats the scenario setup, builds the SUT, runs that group's actions and checks its assertions. An optional `ScenarioDataTable` repeats this for each example row. [Scenario structure](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/models/de.vimotest.viewmodel.testing.structure.mps#L177-L210) · [Independent LoginView cases](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java#L15-L70)
   - Optional natural-language framing (`hasCustomSurroundingText`, `textBefore`, `textAfter` on `TestDescriptionPart`) is combined with structural content descriptions (`toText()` / `contentToText()`) to derive readable test names and BDD helper operation names.

2. **The `TestEnvironment` Bridge**:
   - Test suites decouple abstract test specifications from concrete SUT construction and external environment wiring via two generated ALFI classes per ViewModel (or per custom `testEnvironmentClassName`):
     - **`TestEnvironment`** defines `Init()`, SUT construction, context setters and dependency accessors. The signatures depend on the modeled setup. For example, an XML element uses `SetXmlElementContext(String xml)`, a dependency stub uses a parameterless hook, and `EmptyContext` declares `SetEmptyContext()`, which the generated Given helper never calls. [XML environment](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/datadriven/DataDrivenViewModelTestEnvironment.java) · [Dependency environment](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/dependencies/ViewDependencyViewModelTestEnvironment.java) · [Empty-context helper](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java#L83-L87)
     - **`TestEnvironmentImpl`** (concrete implementation stub): extends `TestEnvironment` with overridable concrete implementations used by `BeforeTest` in the generated test suite.
   - When `GenerationConfigHelper.separateControllerViewModel(...)` is active, the generated test suite manages both `sutViewController` and `sutViewModel` (via `RetrieveViewModel` calling `testEnvironment.GetViewModel()`).

3. **GUI-Framework Decoupling & Interactive Projectional Previews**:
   - Specifications reference logical `ViewWidget`s, `ViewWidgetFeature`s, `ICommand`s, `FieldStructContent`s, and `IReferenceableDependency` operations rather than Swing, Qt, WPF, or Web toolkit APIs.
   - In the MPS editor, widget checks render live visual widget cells (`ViewWidgetCheck.createEditorCellForCheck` + `applyOnWidget`, `CellWidgetTestHelper`, `ListViewWidgetCheckTableModel`, `TableViewWidgetCheckTableModel`, `TreeViewWidgetCheckTableModel`) so test authors inspect and edit expected UI states visually while generating pure target-language unit tests (Java/JUnit, C++, C#) through **ALFI**.

---

## 2. Concept Hierarchy

```mermaid
flowchart TD
    BaseConcept["BaseConcept (lang.core)"]
    Expression["Expression (alfi)"]
    PropertyAttribute["PropertyAttribute (lang.core)"]

    %% Top-level test structure
    BaseConcept --> ViewModelFeatureTestSuite["ViewModelFeatureTestSuite (rootable)"]
    BaseConcept --> ViewModelTestScenario
    BaseConcept --> ComposedWhenThenParts
    BaseConcept --> TestDescriptionPart["TestDescriptionPart (abstract)"]
    TestDescriptionPart --> GivenDescriptionWithContext
    TestDescriptionPart --> WhenDescriptionWithAction
    TestDescriptionPart --> ThenDescriptionWithAssert

    %% Data-driven
    BaseConcept --> ScenarioDataTable
    BaseConcept --> DataTableRow
    BaseConcept --> DataPlaceholder
    PropertyAttribute --> ScenarioExamplePlaceholderAttribute
    IDataTable["IDataTable (interface)"] -.-> ScenarioDataTable
    IDataTable -.-> DataTableContext

    %% Contexts
    ITestScenarioContext["ITestScenarioContext (interface)"]
    BaseConcept --> EmptyContext
    BaseConcept --> SimpleStringContext
    BaseConcept --> DataPathContext
    BaseConcept --> ContextReference
    BaseConcept --> DataTableContext
    BaseConcept --> XmlElementContext
    BaseConcept --> XmlFileContext
    BaseConcept --> DependencyStubContext
    BaseConcept --> DependencyStubValues
    ITestScenarioContext -.-> EmptyContext
    ITestScenarioContext -.-> SimpleStringContext
    ITestScenarioContext -.-> DataPathContext
    ITestScenarioContext -.-> ContextReference
    ITestScenarioContext -.-> DataTableContext
    ITestScenarioContext -.-> XmlElementContext
    ITestScenarioContext -.-> XmlFileContext
    ITestScenarioContext -.-> DependencyStubContext

    %% Actions
    ITestScenarioAction["ITestScenarioAction (interface)"]
    BaseConcept --> ViewWidgetCommandAction["ViewWidgetCommandAction (abstract)"]
    BaseConcept --> OperationCallAction["OperationCallAction (abstract)"]
    BaseConcept --> RowBasedViewWidgetCommandAction
    ITestScenarioAction -.-> ViewWidgetCommandAction
    ITestScenarioAction -.-> OperationCallAction
    ITestScenarioAction -.-> RowBasedViewWidgetCommandAction

    ViewWidgetCommandAction --> ClickCommandAction
    ViewWidgetCommandAction --> CheckCommandAction
    ViewWidgetCommandAction --> FillTextCommandAction
    ViewWidgetCommandAction --> SelectEntryCommandAction
    ViewWidgetCommandAction --> SelectRowCommandAction
    ViewWidgetCommandAction --> LoadCommandAction["LoadCommandAction (deprecated)"]

    OperationCallAction --> ParameterizedCommandCallAction
    OperationCallAction --> DependencyOperationCallAction

    %% Assertions & Checks
    ITestScenarioAssertion["ITestScenarioAssertion (interface)"]
    BaseConcept --> ViewWidgetAssertion
    BaseConcept --> ViewModelFieldAssertion
    BaseConcept --> DependencyCallAssertion
    BaseConcept --> DependencyCallArgumentExpectation
    ITestScenarioAssertion -.-> ViewWidgetAssertion
    ITestScenarioAssertion -.-> ViewModelFieldAssertion
    ITestScenarioAssertion -.-> DependencyCallAssertion

    BaseConcept --> ViewWidgetCheck["ViewWidgetCheck (abstract)"]
    ViewWidgetCheck --> ButtonCheck
    ViewWidgetCheck --> LabelCheck
    ViewWidgetCheck --> TextBoxCheck
    ViewWidgetCheck --> CheckBoxCheck
    ViewWidgetCheck --> ImageCheck
    ViewWidgetCheck --> ComboBoxCheck
    ViewWidgetCheck --> RadioButtonCheck
    ViewWidgetCheck --> RadioButtonGroupCheck
    ViewWidgetCheck --> ListViewCheck
    ViewWidgetCheck --> TableViewCheck
    ViewWidgetCheck --> TreeViewCheck
    ViewWidgetCheck --> TableColumnCheck
    ViewWidgetCheck --> TreeColumnCheck

    BaseConcept --> WidgetCellCheck
    BaseConcept --> CheckRowBase["CheckRowBase (abstract)"]
    CheckRowBase --> ListCheckRow
    CheckRowBase --> TableCheckRow
    CheckRowBase --> TreeCheckRow
    BaseConcept --> ColumnCheckInfo

    %% Check values
    IWidgetCheckValue["IWidgetCheckValue (interface)"]
    BaseConcept --> WidgetFeatureCheckValue["WidgetFeatureCheckValue (abstract)"]
    IWidgetCheckValue -.-> WidgetFeatureCheckValue
    WidgetFeatureCheckValue --> EnabledCheckValue
    WidgetFeatureCheckValue --> VisibilityCheckValue
    WidgetFeatureCheckValue --> CheckedCheckValue
    WidgetFeatureCheckValue --> TextCheckValue
    WidgetFeatureCheckValue --> ToolTipCheckValue
    WidgetFeatureCheckValue --> TextColorCheckValue
    WidgetFeatureCheckValue --> ImageSourceCheckValue
    WidgetFeatureCheckValue --> ComboBoxEntriesCheckValue
    WidgetFeatureCheckValue --> SelectedEntryCheckValue
    WidgetFeatureCheckValue --> SelectedRowCheckValue
    WidgetFeatureCheckValue --> WidgetListRowsCheckValue
    WidgetFeatureCheckValue --> WidgetTableRowsCheckValue
    WidgetFeatureCheckValue --> WidgetTreeRowsCheckValue

    %% Field patterns & expressions
    BaseConcept --> AbstractPattern["AbstractPattern (abstract)"]
    AbstractPattern --> ExpressionPattern
    AbstractPattern --> FieldPattern
    AbstractPattern --> ListPattern
    AbstractPattern --> RecordPattern

    Expression --> EmptySequenceExpression
    Expression --> SequenceValuesExpression
    Expression --> EnumSymbolExpression
```

---

## 3. Complete Concept, Interface & Enumeration Reference

### 3.1 Test Suites, Scenarios & BDD Descriptions (`test`, `test.description`, `test.datadriven`)

| Name | Kind | Alias | Virtual Package | Extends / Implements |
|---|---|---|---|---|
| `ViewModelFeatureTestSuite` | concept (rootable) | `feature test suite` | `test` | Extends `BaseConcept`; Implements `IValidViMoIdentifier`, `ICustomizableTypeInfo`, `ILinkedViewModelTest`, `ScopeProvider`, `IHasTraceabilityLinks` |
| `ViewModelTestScenario` | concept | `test scenario` | `test` | Extends `BaseConcept`; Implements `INamedConcept`, `IHasTraceabilityLinks` |
| `ComposedWhenThenParts` | concept | — | `test.description` | Extends `BaseConcept` |
| `TestDescriptionPart` | concept (abstract) | — | `test.description` | Extends `BaseConcept` |
| `GivenDescriptionWithContext` | concept | — | `test.description` | Extends `TestDescriptionPart` |
| `WhenDescriptionWithAction` | concept | — | `test.description` | Extends `TestDescriptionPart` |
| `ThenDescriptionWithAssert` | concept | — | `test.description` | Extends `TestDescriptionPart` |
| `IDataTable` | interface | — | `test.context.datatable` | — |
| `ScenarioDataTable` | concept | `data table` | `test.datadriven` | Extends `BaseConcept`; Implements `IDataTable` |
| `DataTableRow` | concept | `data table row` | `test.context.datatable` | Extends `BaseConcept` |
| `DataPlaceholder` | concept | — | `test.datadriven` | Extends `BaseConcept` |
| `ScenarioExamplePlaceholderAttribute` | concept | `scenario example value placeholder` | `test.datadriven` | Extends `PropertyAttribute` |

- **`ViewModelFeatureTestSuite`**
  - **Properties**: `testEnvironmentClassName : string`, `ignore : boolean`, `namespace : string` (C++ only, see [Name Bindings](Name-Bindings))
  - **Children**: `tests : ViewModelTestScenario [0..*]`, `traceabilityLinks : TraceabilityLink [0..*]` ([Traceability Links](Traceability-Links))
  - **References**: `targetViewModel -> ViewModel [1]`
  - **Intent**: Binds a suite to its target ViewModel and scopes widget and command references. The environment defaults to `<ViewModel.name>TestEnvironment`. Set `testEnvironmentClassName` to override that name. The implementation uses the effective name plus `Impl`. Preprocessing removes a suite marked `ignore` before generating test cases. [Environment naming](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/models/de.vimotest.viewmodel.testing.behavior.mps#L666-L728) · [Ignore handling](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.generation.preprocessing/generator/templates/de.vimotest.generation.preprocessing.generator.templates@generator.mps#L819-L872)

- **`ViewModelTestScenario`**
  - **Properties**: *(inherits `name : string` from `INamedConcept`)*
  - **Children**: `dataTable : ScenarioDataTable [0..1]`, `contextWithDescription : GivenDescriptionWithContext [0..*]`, `whenThenDescriptions : ComposedWhenThenParts [1..*]`, `traceabilityLinks : TraceabilityLink [0..*]`
  - **Intent**: Named BDD scenario with optional Given setup. The constructor inserts a Given wrapper that the author can remove. In a suite, `getFqName()` returns `<SuiteFqName>.<ScenarioName>`. With short names enabled, multiple groups get zero-based suffixes, as in the Java methods `test_Load_View_on_empty_context_0_()` and `test_Load_View_on_empty_context_1_()`. [Scenario behavior](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/models/de.vimotest.viewmodel.testing.behavior.mps#L16036-L16115) · [Generated names](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java#L15-L38)

- **`ComposedWhenThenParts`**
  - **Children**: `actionsWithDescription : WhenDescriptionWithAction [0..*]`, `assertsWithDescription : ThenDescriptionWithAssert [0..*]`
  - **Intent**: Groups ordered When actions followed by ordered Then assertions into one case. A new group starts with a When wrapper and a Then wrapper. Either list may be empty. [Group structure](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/models/de.vimotest.viewmodel.testing.structure.mps#L1102-L1121)

- **`TestDescriptionPart`** *(abstract)*
  - **Properties**: `hasCustomSurroundingText : boolean`, `textBefore : string`, `textAfter : string`
  - **Intent**: Base class for `Given`/`When`/`Then` description wrappers. `toText()` prepends `textBefore` and appends `textAfter` around `contentToText()` when `hasCustomSurroundingText` is `true`.

- **`GivenDescriptionWithContext`**
  - **Children**: `context : ITestScenarioContext [1]`
  - **Intent**: Wraps a single `Given` setup context. `contentToText()` returns `"empty context"` for `EmptyContext` or `context.getEffectiveContextName()`.

- **`WhenDescriptionWithAction`**
  - **Children**: `action : ITestScenarioAction [1]`
  - **Intent**: Wraps a single `When` action. `contentToText()` delegates to `action.toText()`.

- **`ThenDescriptionWithAssert`**
  - **Children**: `assert : ITestScenarioAssertion [1]`
  - **Intent**: Wraps a single `Then` assertion. `contentToText()` delegates to `assert.toText()`.

- **`IDataTable`** *(interface)*
  - **Intent**: Common contract for tabular string data (`ScenarioDataTable` and `DataTableContext`), exposing `getHeadersRow()` and `getRows()`. Backed in the editor by `DataTableTableModel`.

- **`ScenarioDataTable`**
  - **Children**: `headersRow : DataTableRow [1]`, `rows : DataTableRow [1..*]`
  - **Intent**: Gherkin-style `Examples` table attached to a `ViewModelTestScenario`. Each column header in `headersRow` can be referenced by `ScenarioExamplePlaceholderAttribute` to parameterize test scenario properties across every row in `rows`.

- **`DataTableRow`**
  - **Children**: `values : StringValue [1..*]`
  - **Intent**: A single row (or header row) of `StringValue` cells in an `IDataTable`.

- **`DataPlaceholder`**
  - **Intent**: Empty concept in `test.datadriven`. It has no instances and the generators do not use it; scenario placeholders are the `ScenarioExamplePlaceholderAttribute` described in [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios).

- **`ScenarioExamplePlaceholderAttribute`**
  - **References**: `exampleTableColumnHeader -> StringValue [1]`
  - **Intent**: Binds a modeled property to a column in `dataTable.headersRow`. During preprocessing, `DataDrivenPlaceholderReplacer.replacePlaceholders(...)` copies each Given and When/Then group and sets marked properties from the corresponding cells in the current example row. [Expansion and substitution](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.generation.preprocessing/generator/templates/de.vimotest.generation.preprocessing.generator.templates@generator.mps#L356-L449) · [Property replacement](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/generator/templates/de.vimotest.viewmodel.testing.generator.utils.mps#L4629-L4748)

#### Enumeration: `DataTableGenerationMode`

| Literal | Presentation | Default | Description |
|---|---|---|---|
| `MultiLineString` | `multiLineString` | Yes | Serializes `DataTableContext` as pipe-delimited Markdown/Gherkin lines (`\| a \| b \|`). |
| `XML` | `xml` | No | Emits `Data` and `DataRow` elements with one child per column. The generated fixture also contains the pipe-delimited row as text in `DataRow`. |
| `JSON` | `json` | No | Emits an array of objects with unquoted column names, e.g. `[ { id:"0", name:"A" } ]`. A strict JSON parser requires quoted keys. |

These settings control the string passed to a Given fixture setter. To generate a case per row, use the scenario's `ScenarioDataTable`. [Generated fixture strings and setters](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/DataTableContext_ViewTests_Test.java) · [Generated example-row cases](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/DataDrivenViewModel_DataDrivenTests_DataDrivenTable_DataDriven_Tests_Test.java#L18-L34)

---

### 3.2 Given / Contexts & Dependency Stubs (`test.context*`)

| Name | Kind | Alias | Virtual Package | Extends / Implements |
|---|---|---|---|---|
| `ITestScenarioContext` | interface | — | `test.context` | Extends/Implements `INamedConcept`, `ISmartReferent` |
| `EmptyContext` | concept | `empty context` | `test.context.other` | Extends `BaseConcept`; Implements `ITestScenarioContext` |
| `SimpleStringContext` | concept | `simple string context` | `test.context.other` | Extends `BaseConcept`; Implements `ITestScenarioContext` |
| `DataPathContext` | concept | `data context path` | `test.context.other` | Extends `BaseConcept`; Implements `ITestScenarioContext` |
| `ContextReference` | concept | `context ref` | `test.context.other` | Extends `BaseConcept`; Implements `ITestScenarioContext` |
| `DataTableContext` | concept | `data table context` | `test.context.datatable` | Extends `BaseConcept`; Implements `ITestScenarioContext`, `IDataTable` |
| `XmlElementContext` | concept | `xml element context` | `test.context.xml` | Extends `BaseConcept`; Implements `ITestScenarioContext` |
| `XmlFileContext` | concept | `xml file context` | `test.context.xml` | Extends `BaseConcept`; Implements `ITestScenarioContext` |
| `DependencyStubContext` | concept | `dependency stub` | `test.context.dependencies` | Extends `BaseConcept`; Implements `ITestScenarioContext`, `ScopeProvider` |
| `DependencyStubValues` | concept | `stub values` | `test.context.dependencies` | Extends `BaseConcept` |

- **`ITestScenarioContext`** *(interface)*
  - **Properties**: `customTestContextTypeName : string` (plus `name : string` from `INamedConcept`)
  - **Intent**: Common contract for all `Given` context nodes. Defines `getTestContextType()` (used to generate distinct `Set<Type>(...)` methods on `TestEnvironment`), `getEffectiveTestContextTypeName()` (overrides type name if `customTestContextTypeName` is non-empty), `getEffectiveContextName()`, `representContentAsString()`, `getDescriptionText(reference)`, and `getSemanticStatementCount()`.

- **`EmptyContext`**
  - **Intent**: Explicit no-op context representing a clean/default initial state. Its Given helper is empty and does not invoke a setter, but the Test Environment still declares an abstract `SetEmptyContext()` that implementations must provide. [Given contexts](Test-Contexts-Given#empty-context)

- **`SimpleStringContext`**
  - **Properties**: `old_value : string` *(legacy)*
  - **Children**: `value : SingleOrMultiLineString [1]`
  - **Intent**: Passes a single-line or multi-line string literal to `testEnvironment.SetSimpleStringContext(...)` (or custom context type).

- **`DataPathContext`**
  - **Properties**: `path : string`
  - **Intent**: Passes a string path (e.g., fixture file or resource path) to `testEnvironment.SetDataPathContext(...)`. `representContentAsString()` returns `"path: " + path`.

- **`ContextReference`**
  - **Short Description**: `reference a context to reuse`
  - **References**: `ref -> ITestScenarioContext [1]`
  - **Intent**: Reuses a concrete context in the same suite or another suite in the same MPS model targeting the same ViewModel. A local reference uses its target directly. For a cross-suite target, the testing generator copies that target into the consuming suite once and points any further references in that suite to the local copy. [Suite lookup](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/models/de.vimotest.viewmodel.testing.behavior.mps#L731-L771) · [Reference scope](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/models/de.vimotest.viewmodel.testing.constraints.mps#L1150-L1237) · [Cross-suite copy](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/generator/templates/de.vimotest.viewmodel.testing.generator.templates@generator.mps#L15333-L15566)

- **`DataTableContext`**
  - **Properties**: `generationMode : DataTableGenerationMode`
  - **Children**: `headersRow : DataTableRow [1]`, `rows : DataTableRow [1..*]`
  - **Intent**: Tabular test input serialized via `DataTableContextSerializer` according to `generationMode` into `DataTableString`, `DataTableXml`, or `DataTableJson` context types.

- **`XmlElementContext`**
  - **Children**: `xmlElement : XmlElement [1]`
  - **Intent**: Inline `jetbrains.mps.core.xml` `XmlElement` context serialized to string and passed to `TestEnvironment`.

- **`XmlFileContext`**
  - **Properties**: `generateAsFile : boolean`, `virtualPackageOfFile : string`
  - **Children**: `xmlFile : XmlFile [1]`
  - **Intent**: Full `XmlFile` context. When `generateAsFile == true`, `map_XmlFileContext` emits the standalone XML file `<xmlFile.name>.<fileExtension, default xml>`, `getTestContextType()` returns `"XmlExternalFileContext"` and the Given helper passes only the file name (`SetXmlExternalFileContext(String xmlFileName)`); otherwise the document is passed inline (`SetXmlFileContext(String xmlFileContent)`). `virtualPackageOfFile` sets the virtual package of the file root (empty = the suite's virtual package). `name` is derived from `xmlFile.name`.

- **`DependencyStubContext`**
  - **Children**: `stubValues : DependencyStubValues [0..*]`
  - **References**: `targetDependency -> IReferenceableDependency [1]`, `targetOperation -> IOperation [1]`
  - **Intent**: Models desired results for a dependency operation. Scope: dependencies of the target ViewModel that have an operation with results, and only such operations; the completion offers the concept only if such an operation exists. The generated suite (Java, C++ and C#) invokes a parameterless environment hook, `SetDependencyStubContext()` by default; the `stubValues` are not emitted into generated code. Application test setup supplies the stub behavior. [Dependency stubs](Test-Contexts-Given#dependency-stub-context-and-stub-values) [Modeled operation and values](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/models/de.vimotest.viewmodel.testing.structure.mps#L1760-L1811) · [Generated hook and call](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/ViewDependencyViewModelTests_Test.java#L37-L47)

- **`DependencyStubValues`**
  - **Children**: `value : Expression [0..1]`
  - **References**: `result -> OperationResult [1]`
  - **Intent**: Binds a specific `OperationResult` of the stubbed operation to an expected ALFI `Expression` value.

---

### 3.3 When / Command Actions & Dependency Calls (`test.actions.base*`)

| Name | Kind | Alias | Virtual Package | Extends / Implements |
|---|---|---|---|---|
| `ITestScenarioAction` | interface | — | `test.actions.base` | — |
| `ViewWidgetCommandAction` | concept (abstract) | — | `test.actions.base.base` | Extends `BaseConcept`; Implements `ITestScenarioAction`, `ScopeProvider` |
| `OperationCallAction` | concept (abstract) | — | `test.actions.base.base` | Extends `BaseConcept`; Implements `ITestScenarioAction`, `ScopeProvider` |
| `RowBasedViewWidgetCommandAction` | concept | `row action` | `test.actions.base.base` | Extends `BaseConcept`; Implements `ITestScenarioAction`, `IHasRowHandle`, `ScopeProvider` |
| `ClickCommandAction` | concept | `click` | `test.actions.base` | Extends `ViewWidgetCommandAction` |
| `CheckCommandAction` | concept | `check` | `test.actions.base` | Extends `ViewWidgetCommandAction` |
| `FillTextCommandAction` | concept | `fill text` | `test.actions.base` | Extends `ViewWidgetCommandAction` |
| `SelectEntryCommandAction` | concept | `select entry` | `test.actions.base` | Extends `ViewWidgetCommandAction` |
| `SelectRowCommandAction` | concept | `select row` | `test.actions.base` | Extends `ViewWidgetCommandAction`; Implements `IHasRowHandle` |
| `LoadCommandAction` | concept *(DEPRECATED)* | `load view` | `test.actions.base` | Extends `ViewWidgetCommandAction` |
| `ParameterizedCommandCallAction` | concept | `call command` | `test.actions.base` | Extends `OperationCallAction` |
| `DependencyOperationCallAction` | concept | `call dependency operation` | `test.actions.base` | Extends `OperationCallAction` |

- **`ITestScenarioAction`** *(interface)*
  - **Intent**: Common interface for all `When` actions, exposing `toText()`.

- **`ViewWidgetCommandAction`** *(abstract)*
  - **References**: `widget -> ViewWidget [0..1]`
  - **Intent**: Base class for UI-abstracted actions targeting a `ViewWidget`. `getCommand()` maps the action concept via `CommandConceptMappingHelper` to the widget's corresponding `ViewWidgetCommand` child (`ClickCommand`, `CheckCommand`, `FillTextCommand`, `SelectEntryCommand`, `SelectRowCommand`). Filters widget scope via `canReferenceWidget(widget)`.

- **`OperationCallAction`** *(abstract)*
  - **Intent**: Base class for invoking parameterized operations (`getTargetOperation()`, `getArguments()`, `createNewArguments()`, `getParameterForArgumentExpression()`). Provides shared typechecking (`typeof_OperationCallAction_InferenceRule`) and argument-count validation (`check_OperationCallAction_NonTypesystemRule`).

- **`RowBasedViewWidgetCommandAction`**
  - **Children**: `nestedAction : ViewWidgetCommandAction [1]`
  - **References**: `tabularWidget -> IRowBasedViewWidget [0..1]`
  - **Intent**: Executes a `nestedAction` against a cell widget inside a specific row of a `ListViewWidget`, `TableViewWidget`, or `TreeViewWidget` identified by `IHasRowHandle` (index or string row handle). Scopes `ViewWidget` to descendants of `tabularWidget`.

- **`ClickCommandAction`**
  - **Intent**: Triggers a `ClickCommand` on the referenced `widget` (e.g., `ButtonWidget`).

- **`CheckCommandAction`**
  - **Properties**: `checked : boolean`
  - **Intent**: Triggers a `CheckCommand` on a `CheckBoxWidget` whose checked feature is supported, with the target `checked` state (`check …` / `uncheck …`).

- **`FillTextCommandAction`**
  - **Properties**: `text : string`
  - **Intent**: Triggers a `FillTextCommand` on a `TextBoxWidget` or `ComboBoxWidget` whose text feature is supported, with `text` (an empty text clears the field).

- **`SelectEntryCommandAction`**
  - **Properties**: `selectedEntryName : string`
  - **Intent**: Triggers a `SelectEntryCommand` on a choice widget (`ComboBoxWidget`, `RadioButtonGroupWidget`) selecting `selectedEntryName`.

- **`SelectRowCommandAction`**
  - **Children**: `multipleRowHandles : RowHandleValue [0..*]`
  - **Intent**: Triggers a `SelectRowCommand` on a `ListViewWidget`, `TableViewWidget`, or `TreeViewWidget` whose `selectedRowFeature` is supported. Supports single selection (via `IHasRowHandle` properties) or multi-row selection (`multipleRowHandles` when `SelectRowCommand.isSelectMultipleRows()` is `true`).

- **`LoadCommandAction`** *(DEPRECATED)*
  - **Intent**: Deprecated predecessor for `LoadViewModel` commands; `ParameterizedCommandCallAction` is used instead.

- **`ParameterizedCommandCallAction`**
  - **Children**: `arguments : PositionalTuple [0..1]`
  - **References**: `targetCommand -> AbstractParameterizedCommand [1]`
  - **Intent**: Invokes an `AbstractParameterizedCommand` on the `ViewModel` (such as a `LoadViewModel` command) with positional ALFI arguments. Scopes `EnumSymbol`s from `EnumTypeReference`s of the target command and ALFI primitive/sequence/enum expressions in `arguments`.

- **`DependencyOperationCallAction`**
  - **Children**: `arguments : PositionalTuple [0..1]`
  - **References**: `targetDependency -> IReferenceableDependency [1]`, `targetOperation -> IOperation [1]`
  - **Intent**: Invokes an `IOperation` on a `ViewModel` dependency (e.g., triggering an async callback or external event during a `When` step) via `testEnvironment.get<Dependency>()`.

---

### 3.4 Then / Assertions Core & Widget Checks (`test.assert`, `test.assert.util`, `test.assert.widgets.*`)

#### Core Assertion & Composite Interfaces

| Name | Kind | Alias | Virtual Package | Extends / Implements |
|---|---|---|---|---|
| `ITestScenarioAssertion` | interface | — | `test.assert` | — |
| `IProvideWidget` | interface | — | `test.assert` | — |
| `IViewWidgetCheckComposite` | interface | — | `test.assert.util` | — |
| `ViewWidgetAssertion` | concept | `assert` | `test.assert` | Extends `BaseConcept`; Implements `ITestScenarioAssertion`, `IProvideWidget` |
| `ViewWidgetCheck` | concept (abstract) | — | `test.assert` | Extends `BaseConcept` |

- **`ITestScenarioAssertion`** *(interface)*: Contract for all `Then` assertions (`toText()`, `getEffectiveTestAssertionTypeName()`, `getSemanticStatementCount()`). `getEffectiveTestAssertionTypeName()` (default: concept name) keys the intentionally empty generator hook `switch_TestAssertion_TestEnvironment_additionalOperation`, through which custom assertions can add operations to the Test Environment. [Extension Points](Extension-Points#custom-then-assertion)
- **`IProvideWidget`** *(interface)*: Implemented by `ViewWidgetAssertion` and `WidgetCellCheck` to expose `getWidget()` / `getWidgetConcept()` to nested `ViewWidgetCheck`s.
- **`IViewWidgetCheckComposite`** *(interface)*: Implemented by `RadioButtonGroupCheck`, `TableViewCheck`, and `TreeViewCheck` to expose child checks (`getChildChecks()`, `getViewWidgetForChildCheck()`, `getChildCheckWidgetConcepts()`).
- **`ViewWidgetAssertion`**
  - **Properties**: `descriptionLabel : string`
  - **Children**: `check : ViewWidgetCheck [0..1]`
  - **References**: `widget -> ViewWidget [0..1]`
  - **Intent**: Top-level widget assertion in a `Then` clause. Selecting `widget` automatically instantiates and initializes the matching `ViewWidgetCheck` subconcept via `WidgetConceptMappingHelper.getCheckConceptForWidgetConcept(...)`. `getSemanticStatementCount()` counts `1 +` all nested `CheckRowBase` nodes.
- **`ViewWidgetCheck`** *(abstract)*
  - **Intent**: Abstract base for all widget-specific check blocks. Resolves the target `ViewWidget` (`getWidgetToCheck()`), checks feature support (`isFeatureSupported`), computes unused check value concepts (`getUnusedCheckValueConcepts`), and renders/applies visual widget editor cells (`createEditorCellForCheck`, `applyOnWidget`).

#### Widget Check Concepts & Check Value Marker Interfaces

| Check Concept | Alias | Virtual Package | Extends / Implements | Children | Check Value Interface |
|---|---|---|---|---|---|
| `ButtonCheck` | `check button` | `test.assert.widgets.standard` | `ViewWidgetCheck` | `checks : IButtonCheckValue [0..*]` | `IButtonCheckValue` *(extends `IWidgetCheckValue`)* |
| `LabelCheck` | `check label` | `test.assert.widgets.standard` | `ViewWidgetCheck` | `checks : ILabelCheckValue [1..*]` | `ILabelCheckValue` *(extends `IWidgetCheckValue`)* |
| `TextBoxCheck` | `check textbox` | `test.assert.widgets.standard` | `ViewWidgetCheck` | `checks : ITextBoxCheckValue [1..*]` | `ITextBoxCheckValue` *(extends `IWidgetCheckValue`)* |
| `CheckBoxCheck` | `check checkbox` | `test.assert.widgets.checkbox` | `ViewWidgetCheck` | `checks : ICheckBoxCheckValue [1..*]` | `ICheckBoxCheckValue` *(extends `IWidgetCheckValue`)* |
| `ImageCheck` | `check image` | `test.assert.widgets.image` | `ViewWidgetCheck`; Implements `IDefinesImageSourceScope` | `checks : IImageCheckValue [1..*]` | `IImageCheckValue` *(extends `IWidgetCheckValue`)* |
| `ComboBoxCheck` | `check combobox` | `test.assert.widgets.choices` | `ViewWidgetCheck`; Implements `IProvideChoiceEntries` | `checks : IComboBoxCheckValue [1..*]` | `IComboBoxCheckValue` *(extends `IWidgetCheckValue`)* |
| `RadioButtonCheck` | `check radio button` | `test.assert.widgets.choices` | `ViewWidgetCheck` | `checks : IRadioButtonCheckValue [0..*]` | `IRadioButtonCheckValue` *(extends `IWidgetCheckValue`)* |
| `RadioButtonGroupCheck` | `check radio button group` | `test.assert.widgets.choices` | `ViewWidgetCheck`; Implements `IViewWidgetCheckComposite`, `IProvideChoiceEntries` | `checks : IRadioButtonGroupCheckValue [1..*]`, `radioButtonChecks : RadioButtonCheck [0..*]` | `IRadioButtonGroupCheckValue` *(extends `IWidgetCheckValue`)* |
| `ListViewCheck` | `check list view` | `test.assert.widgets.structures.listview` | `ViewWidgetCheck` | `checks : IListViewCheckValue [1..*]` | `IListViewCheckValue` *(extends `IWidgetCheckValue`)* |
| `TableViewCheck` | `check table view` | `test.assert.widgets.structures.tableview` | `ViewWidgetCheck`; Implements `IViewWidgetCheckComposite` | `checks : ITableViewCheckValue [1..*]`, `tableColumnChecks : TableColumnCheck [0..*]` | `ITableViewCheckValue` *(extends `IWidgetCheckValue`)* |
| `TreeViewCheck` | `check tree view` | `test.assert.widgets.structures.treeview` | `ViewWidgetCheck`; Implements `IViewWidgetCheckComposite` | `checks : ITreeViewCheckValue [1..*]`, `treeColumnChecks : TreeColumnCheck [0..*]` | `ITreeViewCheckValue` *(extends `IWidgetCheckValue`)* |
| `TableColumnCheck` | `check table column` | `test.assert.widgets.structures.column` | `ViewWidgetCheck` | `checks : ITableColumnCheckValue [0..*]` | `ITableColumnCheckValue` *(extends `IWidgetCheckValue`)* |
| `TreeColumnCheck` | `check tree column` | `test.assert.widgets.structures.column` | `ViewWidgetCheck` | `checks : ITreeColumnCheckValue [0..*]` | `ITreeColumnCheckValue` *(extends `IWidgetCheckValue`)* |

*(Note: All 13 `*CheckValue` interfaces — `IButtonCheckValue`, `ILabelCheckValue`, `ITextBoxCheckValue`, `ICheckBoxCheckValue`, `IImageCheckValue`, `IComboBoxCheckValue`, `IRadioButtonCheckValue`, `IRadioButtonGroupCheckValue`, `IListViewCheckValue`, `ITableViewCheckValue`, `ITreeViewCheckValue`, `ITableColumnCheckValue`, `ITreeColumnCheckValue` — reside in their respective widget virtual packages and extend `IWidgetCheckValue`.)*

#### Structural Row & Cell Check Concepts (`test.assert.widgets.structures*`)

| Name | Kind | Alias | Short Description | Virtual Package | Extends / Implements |
|---|---|---|---|---|---|
| `WidgetCellCheck` | concept | `cell check` | `A wrapper around a cell widget check` | `test.assert.widgets.structures` | `BaseConcept`; Implements `IProvideWidget` |
| `CheckRowBase` | concept (abstract) | — | — | `test.assert.widgets.structures.base` | `BaseConcept`; Implements `IHasRowHandle` |
| `ListCheckRow` | concept | `row check` | `A wrapper around a cell widget check` | `test.assert.widgets.structures.listview` | `CheckRowBase` |
| `TableCheckRow` | concept | `row check` | `A wrapper around cell widget checks` | `test.assert.widgets.structures.tableview` | `CheckRowBase`; Implements `ITableRow` |
| `TreeCheckRow` | concept | `row check` | `A wrapper around cell widget checks` | `test.assert.widgets.structures.treeview` | `CheckRowBase`; Implements `ITreeRow` |

- **`WidgetCellCheck`**
  - **Properties**: `ignoreCellCheck : boolean`
  - **Children**: `nestedCheck : ViewWidgetCheck [1]`
  - **References**: `cachedWidgetToCheck -> ViewWidget [0..1]`
  - **Intent**: Wraps a `ViewWidgetCheck` for an individual cell inside a list/table/tree row. Supports skipping assertion on a specific cell (`ignoreCellCheck = true` or column-level `ColumnCheckInfo.ignoreChecksOnColumn`, rendered as `"."` in the table editor).

- **`CheckRowBase`** *(abstract)*
  - **Children**: `additionalFieldAssertions : ViewModelFieldAssertion [0..*]`
  - **Intent**: Base class for expected row nodes in `ListView`/`TableView`/`TreeView` assertions. Exposes `IHasRowHandle` (row index / string row handle) and allows per-row `ViewModelFieldAssertion`s against `IRowBasedViewWidget.additionalFields`.

- **`ListCheckRow`**
  - **Children**: `cellCheck : WidgetCellCheck [1]` *(plus inherited `additionalFieldAssertions`)*
  - **Intent**: Single-column row assertion inside `WidgetListRowsCheckValue`. Its `indexRowHandle` constraint computes `SNodeOperations.getIndexInParent(node)`.

- **`TableCheckRow`**
  - **Children**: `cellChecks : WidgetCellCheck [0..*]` *(plus inherited `additionalFieldAssertions`)*
  - **Intent**: Multi-column row assertion inside `WidgetTableRowsCheckValue`, with one `WidgetCellCheck` per `TableColumnWidget`. Its `indexRowHandle` constraint computes `SNodeOperations.getIndexInParent(node)`.

- **`TreeCheckRow`**
  - **Properties**: `expectedDepth : integer`
  - **Children**: `cellChecks : WidgetCellCheck [0..*]` *(plus inherited `additionalFieldAssertions`)*
  - **Intent**: Hierarchical row assertion inside `WidgetTreeRowsCheckValue`. `expectedDepth` specifies the tree nesting level (checked alongside cell widgets and `additionalFieldAssertions`). Its `indexRowHandle` constraint computes `SNodeOperations.getIndexInParent(node)`.

---

### 3.5 Widget Feature Check Values (`test.assert._checkvalues`)

| Name | Kind | Alias | Extends / Implements | Properties / Children / References |
|---|---|---|---|---|
| `IWidgetCheckValue` | interface | — | — | Marker/behavior interface for widget feature check values |
| `WidgetFeatureCheckValue` | concept (abstract) | — | `BaseConcept`; Implements `IWidgetCheckValue` | Abstract base (`getFeatureToCheck()`, `getThenDescriptionText()`, `supportMultipleOccurencesInCheck()`) |
| `EnabledCheckValue` | concept | `enabled` | `WidgetFeatureCheckValue`; Implements all 13 `*CheckValue` interfaces (`IButtonCheckValue`..`ITreeColumnCheckValue`) | **Properties**: `expectedIsEnabled : boolean` |
| `VisibilityCheckValue` | concept | `visibility` | `WidgetFeatureCheckValue`; Implements all 13 `*CheckValue` interfaces | **Properties**: `expectedIsVisible : boolean` |
| `CheckedCheckValue` | concept | `is checked` | `WidgetFeatureCheckValue`; Implements `ICheckBoxCheckValue` | **Properties**: `expectedIsChecked : NullableBoolean` (supports binary and tri-state) |
| `TextCheckValue` | concept | `text` | `WidgetFeatureCheckValue`; Implements `ILabelCheckValue`, `ITextBoxCheckValue`, `ICheckBoxCheckValue`, `IComboBoxCheckValue`, `IButtonCheckValue`, `ITableColumnCheckValue`, `ITreeColumnCheckValue`, `ISingleOrMultiLineStringSupport` | **Properties**: `old_expectedText : string`; **Children**: `expectedText : SingleOrMultiLineString [1]` |
| `ToolTipCheckValue` | concept | `tooltip` | `WidgetFeatureCheckValue`; Implements `ILabelCheckValue`, `ISingleOrMultiLineStringSupport` | **Properties**: `old_expectedToolTipText : string`; **Children**: `expectedToolTipText : SingleOrMultiLineString [1]` |
| `TextColorCheckValue` | concept | `text color` | `WidgetFeatureCheckValue`; Implements `ILabelCheckValue` | **Properties**: `expectedColorCode : string` |
| `ImageSourceCheckValue` | concept | `image source` | `WidgetFeatureCheckValue`; Implements `IImageCheckValue` | **Children**: `expectedImage : ImageDefinitionRef [1]` |
| `ComboBoxEntriesCheckValue` | concept | `entries` | `WidgetFeatureCheckValue`; Implements `IComboBoxCheckValue`, `IProvideChoiceEntries`, `IProvideComboBoxConfig` | **Children**: `entries : ComboBoxEntry [0..*]` |
| `SelectedEntryCheckValue` | concept | `selected choice` | `WidgetFeatureCheckValue`; Implements `IComboBoxCheckValue`, `IRadioButtonGroupCheckValue` | **Properties**: `selectedEntryName : string`; **References**: `selectedEntry -> IChoiceEntry [0..1]` |
| `SelectedRowCheckValue` | concept | `selected row` | `WidgetFeatureCheckValue`; Implements `IHasRowHandle`, `IListViewCheckValue`, `ITableViewCheckValue`, `ITreeViewCheckValue` | **Children**: `multipleRowHandles : RowHandleValue [0..*]` |
| `ColumnCheckInfo` | concept | `column check info` | `BaseConcept` | **Properties**: `ignoreChecksOnColumn : boolean`; **References**: `columnDefinition -> ITableColumn [0..1]` |
| `WidgetListRowsCheckValue` | concept | `widget rows` | `WidgetFeatureCheckValue`; Implements `IListViewCheckValue` | **Children**: `columnCheckInfo : ColumnCheckInfo [1]`, `rows : ListCheckRow [0..*]` |
| `WidgetTableRowsCheckValue` | concept | `widget rows` | `WidgetFeatureCheckValue`; Implements `ITableViewCheckValue` | **Children**: `columnCheckInfos : ColumnCheckInfo [0..*]`, `rows : TableCheckRow [0..*]` |
| `WidgetTreeRowsCheckValue` | concept | `hierarchic widget rows` | `WidgetFeatureCheckValue`; Implements `ITreeViewCheckValue` | **Children**: `columnCheckInfos : ColumnCheckInfo [0..*]`, `rows : TreeCheckRow [0..*]` |

---

### 3.6 Dependency Call Assertions (`test.assert.calls`)

| Name | Kind | Alias | Virtual Package | Extends / Implements |
|---|---|---|---|---|
| `DependencyCallAssertion` | concept | `verify call` | `test.assert.calls` | `BaseConcept`; Implements `ITestScenarioAssertion`, `ScopeProvider` |
| `DependencyCallArgumentExpectation` | concept | `verify argument` | `test.assert.calls` | `BaseConcept` |

- **`DependencyCallAssertion`**
  - **Properties**: `atLeastCount : integer` (default `1`), `atMostCount : integer` (default `1`), `isExpectRange : boolean`, `expectedIndex : integer`, `isSpecificIndex : boolean`
  - **Children**: `expectedValues : DependencyCallArgumentExpectation [0..*]`
  - **References**: `targetDependency -> IReferenceableDependency [1]`, `targetOperation -> IOperation [1]`
  - **Intent**: Checks calls recorded by a dependency spy. A scenario can assert the total count, an inclusive count range, or arguments at a specific call index. An omitted expected argument matches any value.
  - **Generated code limitation (Java, C++ and C#).** In the checked-in sample, the all-calls argument loop starts at zero and accesses `get(callInfoIndex - 1)`. The indexed example reads the third call with `get(3 - 1)` but its guard requires more than three calls. These cases can fail with the expected call history. [Generated dependency assertions](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/VerifyDependencyCallViewModelTests_Test.java#L50-L81)
- **`DependencyCallArgumentExpectation`**
  - **Children**: `expectedValue : Expression [0..1]` (omitted = "any" / wildcard via `isAny()`)
  - **References**: `actualParameter -> OperationParameter [1]`
  - **Intent**: Matches the argument passed to `actualParameter` at the corresponding parameter index against `expectedValue` (or accepts any value if `expectedValue` is `null`).

---

### 3.7 ViewModel Field Assertions & Structural Patterns (`test.assert.field`)

| Name | Kind | Alias | Virtual Package | Extends / Implements |
|---|---|---|---|---|
| `ViewModelFieldAssertion` | concept | `field assertion` | `test.assert.field` | `BaseConcept`; Implements `ITestScenarioAssertion`, `ScopeProvider` |
| `AbstractPattern` | concept (abstract) | — | `test.assert.field` | `BaseConcept` |
| `ExpressionPattern` | concept | `{literal}` | `test.assert.field` | `AbstractPattern` |
| `FieldPattern` | concept | `{field}` | `test.assert.field` | `AbstractPattern` |
| `ListPattern` | concept | `{list}` | `test.assert.field` | `AbstractPattern` |
| `RecordPattern` | concept | `{record}` | `test.assert.field` | `AbstractPattern`; Implements `ScopeProvider` |

- **`ViewModelFieldAssertion`**
  - **Children**: `fieldPattern : FieldPattern [1]`
  - **Intent**: Asserts on a `FieldStructContent` directly on the `ViewModel`'s `stateSection` (when used as a scenario `Then` assertion) or on `IRowBasedViewWidget.additionalFields` (when used inside `CheckRowBase.additionalFieldAssertions`).
- **`AbstractPattern`** *(abstract)*: Base class for recursive structural assertion patterns.
- **`ExpressionPattern`**
  - **Children**: `expectedValue : Expression [1]`
  - **Intent**: Leaf pattern asserting equality against an ALFI `Expression` (boolean, numeric, string, enum, sequence, etc.).
- **`FieldPattern`**
  - **Children**: `expectedPattern : AbstractPattern [0..1]`
  - **References**: `field -> FieldStructContent [1]`
  - **Intent**: Asserts on a named field (`field`). Setting `field` automatically initializes `expectedPattern` to a type-appropriate default (`ExpressionPattern`, `ListPattern`, or `RecordPattern`, unwrapping `OptionalType`). When `expectedPattern` is empty, the editor shows `<ignore>` and no assertion is generated for the field. To assert that an optional field is absent, use an `ExpressionPattern` with a `null` expression (`MyOptBool == null`). See [Pattern Language](Pattern-Language).
- **`ListPattern`**
  - **Children**: `items : AbstractPattern [0..*]`
  - **Intent**: Asserts element-by-element patterns, by position, against a `ListType` field. The list size is not checked, so additional actual items pass unnoticed.
- **`RecordPattern`**
  - **Children**: `fieldPatterns : FieldPattern [0..*]`
  - **Intent**: Nested structural assertion against a `RecordTypeUsage` field; scopes `FieldStructContent` to the record's fields.

---

### 3.8 Expressions & Utilities (`test.assert.util`)

| Name | Kind | Alias | Virtual Package | Extends / Implements |
|---|---|---|---|---|
| `EmptySequenceExpression` | concept | `empty sequence` | `test.assert.util` | `Expression` (ALFI) |
| `SequenceValuesExpression` | concept | `sequence values` | `test.assert.util` | `Expression` (ALFI) |
| `EnumSymbolExpression` | concept | `enum value` | `test.assert.util` | `Expression` (ALFI); Implements `ScopeProvider` |

- **`EmptySequenceExpression`**: ALFI `Expression` representing an empty collection/sequence literal (`[]`).
- **`SequenceValuesExpression`**: ALFI `Expression` containing `values : Expression [1..*]` (constrained to supported ALFI expressions via `AlfiExpressionScopingHelper.isSupportedExpressionConcept`).
- **`EnumSymbolExpression`**: ALFI `Expression` referencing `symbol -> EnumSymbol [0..1]` from `de.vimotest.types` enums (scoped to enum types used by the enclosing context/operation/pattern).

---

## 4. Constraints, Typesystem, Intentions, Refactorings & Code Generation

### 4.1 Key Constraints

1. **Widget-to-Check Matching (`canBeChild`)**:
   - Every concrete `ViewWidgetCheck` (`ButtonCheck`, `CheckBoxCheck`, `ComboBoxCheck`, `ImageCheck`, `LabelCheck`, `ListViewCheck`, `RadioButtonCheck`, `RadioButtonGroupCheck`, `TableColumnCheck`, `TableViewCheck`, `TextBoxCheck`, `TreeColumnCheck`, `TreeViewCheck`) restricts `canBeChild` so it can only appear when `ViewWidgetCheck.getWidgetConceptToCheckByParentNode(parentNode)` matches the corresponding `ViewWidget` concept (with `RadioButtonCheck` also permitted inside `RadioButtonGroupCheck`).
   - Selecting `ViewWidgetAssertion.widget` automatically creates and initializes the matching `ViewWidgetCheck` via `onReferenceSet`.
2. **Feature Support & Choice Constraints**:
   - `WidgetFeatureCheckValue.canBeChild`: verifies `ViewWidgetCheck.isFeatureSupported(checkValueConcept)` against the target widget's `ViewWidgetFeature.supported` flag.
   - `ComboBoxCheck.canBeParent`: forbids `ComboBoxEntriesCheckValue` when `isFixedEnumeration()` is `true`.
   - `SelectedRowCheckValue` & `SelectRowCommandAction` (`canBeParent`): `multipleRowHandles` is only allowed when `isSelectMultipleRows()` is `true`.
   - `SelectedEntryCheckValue`: synchronizes `selectedEntryName` and `selectedEntry` reference via `getScopeEntries`.
3. **Pattern & Expression Scoping**:
   - `FieldPattern`: `onReferenceSet` initializes `expectedPattern` to a type-matching pattern; `canBeParent` restricts `expectedPattern` to the type-compatible pattern concept (`ExpressionPattern`, `ListPattern`, or `RecordPattern`).
   - `ListPattern`: forbids `FieldPattern` as a direct child and restricts item patterns based on the enclosing `ListType.nestedType`.
   - `DependencyCallAssertion`, `DependencyOperationCallAction`, `ParameterizedCommandCallAction`, `SequenceValuesExpression`: restrict ALFI expressions via `AlfiExpressionScopingHelper.isSupportedExpressionConcept` (subconcepts of `LiteralExpression`, `SequenceValuesExpression`, `EmptySequenceExpression`, `EnumSymbolExpression`).
4. **Count, Index & Reference Scoping**:
   - `DependencyCallAssertion`: enforces `atLeastCount >= 0` and `atMostCount >= 0` (plus `atMostCount >= atLeastCount` when `isExpectRange` is `false`), and dynamically returns `1` for both counts (and `false` for `isExpectRange`) when `isSpecificIndex` is `true` (or `atLeastCount` for `atMostCount` when `isExpectRange` is `false`).
   - `ContextReference` scopes `ref` to non-reference contexts in suites within the same model that target the same ViewModel.
   - `ScenarioExamplePlaceholderAttribute`: scopes `exampleTableColumnHeader` to the parent scenario's `dataTable.headersRow.values`.
   - `ListCheckRow`, `TableCheckRow`, `TreeCheckRow`: dynamically compute `indexRowHandle` as `SNodeOperations.getIndexInParent(node)`.

### 4.2 Typesystem & Quick-Fixes

#### Inference Rules
- **`typeof_OperationCallAction_InferenceRule`** (on `OperationCallAction`): Creates comparable type equations (`createComparableEquation`) between each positional argument expression in `arguments` and the declared type (`typeName`) of the corresponding `FieldStructContent` parameter on `getTargetOperation()`.

#### Non-Typesystem Validation Rules & Quick-Fixes
1. **`check_ViewModelTestScenario_NonTypesystemRule`**: Enforces unique `ViewModelTestScenario` FQNs (`getFqName`) within a model.
2. **`check_ITestScenarioContext_NonTypesystemRule`**: Warns if named contexts (excluding `EmptyContext` and `ContextReference`) share a duplicate `name` within the same scenario.
3. **`check_OperationCallAction_NonTypesystemRule`** + **`fix_OperationCallAction_ArgumentsCount_QuickFix`**: Verifies argument count matches `IOperation.getDefinedParameters()`; quick-fix adds missing default arguments.
4. **`check_DependencyCallAssertion_NonTypesystemRule`** + **`fix_DependencyCallAssertion_ExpectedValuesCount_QuickFix`**: Verifies `expectedValues` count matches `targetOperation.getDefinedParameters()`; quick-fix populates missing `DependencyCallArgumentExpectation`s.
5. **`check_DependencyCallArgumentExpectation_NonTypesystemRule`** + **`fix_DependencyCallArgumentExpectation_actualParameter_QuickFix`**: Ensures `actualParameter` matches the parameter at `getIndexInParent(node)`; quick-fix re-binds `actualParameter`.
6. **`check_WidgetFeatureCheckValue_NonTypesystemRule`**: Prevents duplicate check value concepts on the same `ViewWidgetCheck` unless `supportMultipleOccurencesInCheck()` is `true`.
7. **`check_TextCheckValue_NonTypesystemRule`** / **`check_ToolTipCheckValue_NonTypesystemRule`**: Ensures `SingleOrMultiLineString.isMultiLine` matches `TextFeature.isMultiLine()` / `ToolTipFeature.isMultiLine()`.
8. **`check_ComboBoxCheck_NonTypesystemRule`** + **`fix_ComboBoxCheck_Remove_ComboBoxEntriesCheckValue_QuickFix`**: Errors if `ComboBoxEntriesCheckValue` is present on a fixed-enumeration `ComboBoxWidget`; quick-fix removes it.
9. **`check_SelectedEntryCheckValue_NonTypesystemRule`**: Errors if both a `selectedEntry` reference and a non-empty `TextCheckValue` (freetext) are specified together.
10. **`check_RadioButtonGroupCheck_NonTypesystemRule`** + **`fix_RadioButtonGroupCheck_RadioButtonChecksCount_QuickFix`**: Ensures `radioButtonChecks` count matches `RadioButtonGroupWidget.radioButtonWidgets`; quick-fix calls `adjustSubChecks()`.
11. **`check_IDataTable_NonTypesystemRule`** + **`fix_IDataTable_columns_QuickFix`**: Ensures every `DataTableRow` has the same number of cells as `headersRow`; quick-fix adds or removes trailing cells.
12. **`check_CheckRowBase_NonTypesystemRule`** + **`fix_CheckRowBase_clearStringRowHandleValue_QuickFix`** & **`fix_CheckRowBase_AddFieldAssertion_QuickFix`**:
    - Warns if `stringRowHandle` is set while the widget's `rowHandleKind` is anything other than the string row handle (index and first label column alike); quick-fix clears it.
    - Warns if `IRowBasedViewWidget.additionalFields` with presentation lacks a `ViewModelFieldAssertion`; quick-fix adds one.
13. **`check_ListCheckRow_NonTypesystemRule`**, **`check_TableCheckRow_NonTypesystemRule`**, **`check_TreeCheckRow_NonTypesystemRule`** + **`fix_inconsistentTableRow_QuickFix`**: Uses `CellCheckConsistencyHelper` to verify cell check count and widget types match the widget's columns; quick-fix inserts/removes `WidgetCellCheck`s.
14. **`check_WidgetListRowsCheckValue_NonTypesystemRule`**, **`check_WidgetTableRowsCheckValue_NonTypesystemRule`**, **`check_WidgetTreeRowsCheckValue_NonTypesystemRule`** + **`fix_inconsistentColumnCheckInfos_QuickFix`**: Uses `ColumnCheckInfoConsistencyHelper` to verify `ColumnCheckInfo` nodes match widget columns; quick-fix syncs them.

### 4.3 Intentions, Refactorings & Migrations

- **19 Editor Intentions**:
  - *ViewModel / Suite Management*: `CreateTestForViewModel_Intention` (creates a new `ViewModelFeatureTestSuite` from a `ViewModel`), `AddNewTestSuite_Intention` (creates another suite for the same ViewModel), `SplitIntoNewTestSuite_Intention` (moves a scenario to a new suite), `MoveIntoOtherTestSuite_Intention` (moves a scenario to an existing suite of the same ViewModel).
  - *Scenario & Data-Driven Testing*: `ComposedWhenThenParts_AddNext_Intention`, `ViewModelTestScenario_addRemoveDataTable`, `AddRemoveScenarioExamplePlaceholder_Intention` (attaches/removes `ScenarioExamplePlaceholderAttribute` on any selected property cell inside a data-table-driven scenario), `ITestScenarioContext_AddExplicitName`.
  - *Data Tables (`IDataTable` / `DataTableRow`)*: `IDataTable_DeleteColumn_Intention`, `DataTableRow_CloneRow_Intention`, `DataTableRow_DeleteRow_Intention` (both only for rows of a Given `DataTableContext`, not for a scenario's example table).
  - *Table Check Rows & Cells* (the four row intentions apply to `TableCheckRow` only, not to list or tree rows): `DuplicateTableCheckRow_Intention`, `DeleteTableCheckRow_Intention`, `MoveUpTableCheckRow_Intention`, `MoveDownTableCheckRow_Intention`, `WidgetCellCheck_ToggleIgnoreCellCheck_Intention`, `ColumnCheckInfo_ToggleIgnoreColumn_Intention`.
  - *Sequence Expressions*: `ConvertEmptySequenceToSequenceValues_Intention`, `ConvertSequenceValuesToEmptySequence_Intention`.
- **Refactoring & Plugin Action**:
  - `DeleteWidget` (exposed via `DeleteWidgetAction_Action` in `ViMoTestTestingActionGroup` for `ViewWidget` nodes): finds all usages across editable models and deletes corresponding `ViewWidgetAssertion` / `ThenDescriptionWithAssert`, `ColumnCheckInfo`, `WidgetCellCheck`, `TableColumnCheck`, `TreeColumnCheck`, and the widget itself.
- **Migration Script (`TableTreeViewWidget_ColumnDefinition_migrateTo_TableTreeColumnWidget`, language version `0 -> 1`)**:
  - Migrates legacy `ColumnDefinition` nodes on `TableViewWidget` / `TreeViewWidget` to `TableColumnWidget` / `TreeColumnWidget`, updates `ColumnCheckInfo.columnDefinition` references, and populates missing `TableColumnCheck` / `TreeColumnCheck` nodes.

### 4.4 ALFI Code Generation Pipeline

1. **Preprocess the scenarios.** The standard generation plan first applies `de.vimotest.generation.preprocessing`. It drops ignored suites, creates a suite for each scenario with an examples table and copies the scenario once per data row. It substitutes the row's values in the Given clauses and When/Then groups, then removes the original table-bearing scenarios and empty suites. The checked-in data-driven example generates two ordinary Java test methods, one each for Max and Alice. [Generation plan](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.genplan/models/de.vimotest.genplan.vimotestToAlfi@genplan.mps#L34-L69) · [Row expansion](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.generation.preprocessing/generator/templates/de.vimotest.generation.preprocessing.generator.templates@generator.mps#L355-L570) · [Removal scripts](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.generation.preprocessing/generator/templates/de.vimotest.generation.preprocessing.generator.templates@generator.mps#L697-L872) · [Generated tests](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/DataDrivenViewModel_DataDrivenTests_DataDrivenTable_DataDriven_Tests_Test.java#L18-L34)
2. **Generate the test suite.** The testing generator makes cross-suite contexts local and lowers tests to ALFI alongside the ViewModel mappings. A suite's `CustomTypeNameBinding` takes precedence. Otherwise a name ending in `test` or `tests` (case-insensitive) becomes the class name after conversion to a valid identifier. Other names use `<ViewModel>_<Suite>_Tests`. The Java backend gives its test class the additional `_Test` suffix. [Suite naming](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/generator/templates/de.vimotest.viewmodel.testing.generator.utils.mps#L863-L1032) · [Java class](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java#L12-L17)
3. **Generate one case per When/Then group.** Test case names are `<scenario>_given … when … then …` built from the clauses' `toText()`, or, with the Generation Config option `generateShortTestCaseNames`, the scenario name plus ` [<index>]` when the scenario has two or more groups. Each case gets a newly initialized environment, runs the shared Given setup, builds the SUT, runs the group's actions and checks its assertions. The suite can reuse identical Given, When and Then helpers. With a separate controller, `BuildSut()` obtains the controller from `BuildSutViewController()` and `RetrieveViewModel()` calls `GetViewModel()` after the actions. [LoginView case bodies](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java#L15-L88) · [Split-controller case](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/generationConfig/separateViewModelController/SeparateViewModelController_ViewTests_Test.java#L8-L35)
4. **Generate supporting types and fixtures.** Suites sharing an effective environment name use one abstract environment and implementation scaffold. Dependencies with `supportsSpying` can generate a spy that records arguments in `<Operation>CallInfos` collections. An `XmlFileContext` marked `generateAsFile` emits a file and passes its name to the environment. Context setters are declared once per distinct effective context type name across all suites of the same ViewModel in the model; contexts without a case in `switch_ITestScenarioContext_TestEnvironment_Parameters` (`EmptyContext`, `DependencyStubContext`, or a custom context) get a parameterless setter. [Environment generation key](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/generator/templates/de.vimotest.viewmodel.testing.generator.utils.mps#L3132-L3200) · [Generated logger spy](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/dependencies/LoggerSpy.java#L17-L78) · [Inline and external XML](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/XmlFileContext_ViewTests_Test.java#L35-L43)
