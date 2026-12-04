# Architecture and Generation Pipeline

ViMoTest generates ViewModel contracts and Given–When–Then tests from JetBrains MPS models. The same model can target Java, C++ and C# because ViMoTest translates its widget and testing concepts into ALFI before selecting a backend. The sandbox selects all three targets. The Task Manager sample selects Java and supplies a handwritten implementation of the generated contract. [Devkits and generation plans](Devkits-and-GenPlans) · [Task Manager example](Sample-TaskManager)

## 1. From a scenario to generated code

1. **Expand the test data.** The preprocessing generator drops ignored feature suites, then creates a suite of concrete scenarios for each scenario with an examples table. It substitutes the row values into the scenario, removes the original parameterized scenario and drops any resulting empty suite. The output still uses the ViewModel testing language. For example, the sandbox’s `DataDrivenTable` scenario has two rows, `Max_22` and `Alice_34`. The generated Java suite has two test methods, each with its own XML context, command argument and expected row values. [Preprocessing rules](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.generation.preprocessing/generator/templates/de.vimotest.generation.preprocessing.generator.templates@generator.mps#L264) · [Scenario and example rows](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L6910) · [Generated Java tests](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/DataDrivenViewModel_DataDrivenTests_DataDrivenTable_DataDriven_Tests_Test.java)
2. **Generate the ALFI model.** After the preprocessing checkpoint, the shared plan names `de.vimotest.types`, `de.vimotest.viewmodel` and `de.vimotest.viewmodel.testing` in one transform. The ViewModel mappings produce contracts for widgets, controllers and dependencies, plus supporting row types, enums and records. The testing generator resolves cross-suite context references before its main mappings run. Its main mappings run together with the ViewModel mappings and produce suites, test environments and dependency spies. This is where a modeled command call or assertion acquires its meaning for all targets. [Shared plan](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.genplan/models/de.vimotest.genplan.vimotestToAlfi@genplan.mps) · [ViewModel templates](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/generator/templates/de.vimotest.viewmodel.generator.templates@generator.mps) · [Testing templates](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/generator/templates/de.vimotest.viewmodel.testing.generator.templates@generator.mps) · [Mapping priorities](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/de.vimotest.viewmodel.testing.mpl#L82-L111)
3. **Select the output.** `ViMoTestGenPlanMain` includes the shared plan, forks the result to the three ALFI backends and continues on its original branch to produce ALF text. A single-target plan includes just its corresponding backend. The Java wrapper starts with the shared plan. The C++ and C# wrappers each declare a preprocessing transform and checkpoint of their own *before* including that shared plan. [Main plan](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.genplan/models/de.vimotest.genplan.main@genplan.mps) · [Declared steps for all five plans](Devkits-and-GenPlans#vimotest-generation-plans)

### Which XML contexts create a file?

The testing generator’s `map_XmlFileContext` root mapping creates an MPS `XmlFile` only when the context’s `generateAsFile` property is true. The generated test passes the filename to the environment. XML used inline travels through the ALFI model as a string. The sandbox shows all three cases. [Root mapping and condition](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/generator/templates/de.vimotest.viewmodel.testing.generator.templates@generator.mps#L1139-L1155)

| Given context | What the generated test passes to the environment |
|---|---|
| `XmlElementContext` | `SetXmlElementContext` receives the serialized element. [Generated element-context helper](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/context/XmlElementContext_ViewTests.alf#L54-L64) |
| `XmlFileContext` with `generateAsFile` off | `SetXmlFileContext` receives the serialized document. [Generated inline-file helper](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/context/XmlFileContext_ViewTests.alf#L54-L59) |
| `XmlFileContext` with `generateAsFile` on | `SetXmlExternalFileContext` receives `"XmlFile_ExternalFile.xml"`. [Generated external-file helper](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/context/XmlFileContext_ViewTests.alf#L61-L65) · [Generated XML fixture](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/XmlFile_ExternalFile.xml) |

### Which languages own generators?

Four language descriptors register generators. Preprocessing, ViewModel and testing implement the model-to-code pipeline above. The fourth, `de.vimotest.mpswidgets`, generates MPS editor cell code for `CellModel_CheckBox` when building the editor. Three other template files each contain an empty `main` mapping configuration. Their language descriptors register no generator. This explains why the shared plan lists the types language while the ViewModel generator owns the enum and record mappings. [Editor cell mapping](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.mpswidgets/generator/templates/de.vimotest.mpswidgets.generator.templates@generator.mps#L174-L201) · [Coverage placeholder](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.coverage/generator/templates/de.vimotest.coverage.generator.templates@generator.mps) · [Types placeholder](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.types/generator/templates/de.vimotest.types.generator.templates@generator.mps) · [Widget DSL placeholder](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.widgetdsl/generator/templates/de.vimotest.widgetdsl.generator.templates@generator.mps)

The build loads the external ALFI, CppBaseLanguage and CsBaseLanguage plugins. The types language extends `alfi` and includes its standard model library as an accessory model. External requirements use a different integration point. A traceability link stores a `requirementUrl`, and the editor intention opens it in the browser. The core build and module descriptors have no dependency on `vimotest-requirements-dsl`. [Plugin dependencies](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/build.gradle#L6-L14) · [Types descriptor](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.types/de.vimotest.types.mpl) · [Traceability intention](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.intentions.mps#L1572)

## 2. Module relationships and generation flow

### Module relationships

Follow each arrow from the module that uses a language, runtime or plan to the module it uses. The widget catalog and its plugin support language development. Applications model their widgets and tests with the ViewModel and testing languages. Module names within ViMoTest share the prefix `de.vimotest.`. [Language descriptors](https://github.com/vimotest/mps-vimotest/tree/70c86dea2b560dd1a8db4723e320837773bf8e80/languages) · [Solution descriptors](https://github.com/vimotest/mps-vimotest/tree/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions) · [Widget catalog](API-Reference-Widgets)

```mermaid
flowchart TD
    test["viewmodel.testing"] -->|extends| vm["viewmodel"]
    test -->|extends| types["types"]
    vm -->|extends| types
    types -->|extends| alfi["alfi"]
    vm -->|generates into| alfi
    test -->|generates into| alfi
    pre["generation.preprocessing"] -->|rewrites scenarios in| test
    coverage["coverage"] -->|analyzes| vm
    coverage -->|reads tests in| test
    vm -->|uses editor cells from| cells["mpswidgets"]
    test -->|uses editor cells from| cells
    cells -->|uses| runtime["mpswidgets.runtime"]
    catalog["widgetdsl.widgets"] -->|uses| dsl["widgetdsl"]
    dsl -->|uses| types
    plugin["plugin"] -->|reads| catalog
    plugin -->|generates concepts in| vm
    plugin -->|generates concepts in| test
    sandbox["sandbox"] -->|selects main plan in| plans["genplan"]
    plans -->|uses target plans from| alfiplans["alfi.genplan"]
```

### Outputs of the sandbox’s multi-target plan

The optional XML fixture branches off at the testing generator. The three target backends translate the ALFI model. Each backend first simplifies ALFI and applies its target mappings. Java also runs the MPS BaseLanguage unit-test and BaseLanguage transforms. [ALFI target plan details](Devkits-and-GenPlans#alfi-target-plans) · [Sandbox outputs](https://github.com/vimotest/mps-vimotest/tree/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox)

```mermaid
flowchart LR
    input["ViewModel and feature suites"] --> pre["Preprocess scenarios"]
    pre --> cp["Preprocessing checkpoint"]
    cp --> transform["ViewModel and testing mappings"]
    transform -->|external XML file context| xml["XML fixture"]
    transform --> alfi["ALFI model"]
    alfi -->|Java fork| java["Java contracts and JUnit tests (.java)"]
    alfi -->|C++ fork| cpp["C++ sources, headers and CMake fragments"]
    alfi -->|C# fork| cs["C# sources and MSBuild fragments (.props)"]
    alfi -->|main branch| alf["ALF text (.alf)"]
```

---

## 3. IDE Plugin (`de.vimotest.plugin`) and Language IDE Extensions

The plugin actions use the existing MPS model, node and refactoring menus. The testing editor also handles gestures on individual cells. For example, clicking a checkbox expectation or pressing Backspace on it cycles to the next value. [Checkbox cell actions](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/models/de.vimotest.viewmodel.testing.editor.mps#L5472-L5504) When MPS creates a widget from a named sample node, the ViewModel node factory copies that name onto the new widget. [Widget node factory](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.actions.mps#L74)

### 3.1 `de.vimotest.plugin` (Widget Meta-DSL Tooling)

The widget catalog’s model menu offers **Generate Widgets** and **Check Widgets**. These are language-development actions. Generation writes MPS language concepts and their editor support into the ViewModel and testing languages. [Actions and model-menu registration](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.plugin/models/de.vimotest.plugin.plugin.mps#L594-L868)

| Component | Type | Behavior |
|---|---|---|
| `ViMoTestActions_ActionGroup` | Action group | Adds **Generate Widgets** and **Check Widgets** at the model menu’s Make insertion point. The generation action sets `regenerate` to `false`, so its generators look up existing roots before creating missing declarations. [Generator setup](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.plugin/models/de.vimotest.plugin.plugin.mps#L3604) |
| `GenerateWidgets_Action` | Action (`"Generate Widgets"`) | Runs 6 meta-node generators (`MetaNodeGeneratorBase` / `TargetModelsOperatorBase` subclasses) against `de.vimotest.viewmodel` and `de.vimotest.viewmodel.testing` (`structure`, `editor`, `constraints`, `behavior` models):<br/>1. `WidgetFeatureGenerator`<br/>2. `WidgetGenerator`<br/>3. `TestWidgetSupportGenerator`<br/>4. `TestWidgetFeatureSupportGenerator`<br/>5. `CommandGenerator`<br/>6. `HelperClassesGenerator` |
| `CheckWidgets_Action` | Action (`"Check Widgets"`) | Executes `WidgetChecker.check()`, verifying structural consistency between `de.vimotest.widgetdsl.widgets` and generated concepts in `viewmodel` / `viewmodel.testing`: concept names & virtual packages, `ViewWidget` / `SubComponentViewWidget` inheritance, widget feature links, `IViewWidgetComposite` subcomponents, `IViewWidgetCheckComposite` subchecks, `CheckValue` interface implementations, and command links. |

### 3.2 Coverage Analysis & UI (`de.vimotest.coverage`)

`Coverage_ApplicationPlugin` registers `GenerateViewModelCoverageActionGroup_ActionGroup` into `NodeActions_ActionGroup`, providing:

- **`GenerateViewModelCoverageAction_Action` (`"Analyse ViewModel Coverage"`)**:
  - Applicable to any `de.vimotest.viewmodel.structure.ViewModel` node.
  - Invokes `ViewModelCoverageAnalyser.analyse(viewModel)` in a repository write action, creating an editable temporary model (`TemporaryModels.getInstance().createEditable(...)`) populated with a `ViewModelCoverageAnalysisResult` root node, and opens it in the MPS editor via `EditorNavigator.open(...)`.
  - Collects widget features marked as supported and the widget commands. The analyser looks for linked feature suites in the ViewModel’s own MPS model and records references to their feature checks and command actions. This report reads the scenario definitions directly, including checks in ignored suites. [Suite lookup](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.behavior.mps#L1133) · [Coverage collection](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.coverage/models/de.vimotest.coverage.plugin.mps#L1431)
- **Coverage Projectional Editor & Semantics**:
  - The report groups entries by widget. Feature entries display a colored badge and a summary from `WidgetFeatureCoverage.getCoverageInfo()`. [Coverage editors](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.coverage/models/de.vimotest.coverage.editor.mps#L381)
    - `WELL_COVERED` gives a dark green “covered by” badge. Examples include checks for both visible and invisible states, or two distinct text values. Combo-box entries need at least two different entry counts **and** two different entry names. List, table and tree rows use the same rule with row handles. [Quantity and value rules](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.coverage/models/de.vimotest.coverage.behavior.mps#L1882)
    - `PARTIAL` gives an orange “partially covered” badge. Its summary identifies the missing state, value variation or count variation.
    - `UNCOVERED` gives a red “not covered” badge when there are no check references. A string-value check can also receive this status when there are no values or its first distinct value is null.
  - A command has two states. Its badge is red until the analyser finds a command action for it, then turns green. [Coverage rules and editor examples](API-Reference-Coverage)
- **`VisualLinesOfCodeAnalyser`**:
  - Computes **Visible Lines of Code (VLLC)** from the authored test model. It counts headers and example rows, then adds Given statements, When actions and Then assertions, with a minimum of one for each section of a scenario. [Metric and worked example](API-Reference-Coverage#33-visible-lines-of-code-metric-visuallinesofcodeanalyser)

### 3.3 Testing Refactoring & Editor Intentions

- **Testing Plugin Action (`de.vimotest.viewmodel.testing`)**:
  - `Testing_ApplicationPlugin` inserts `ViMoTestTestingActionGroup_ActionGroup` into `jetbrains.mps.ide.platform.actions.NodeRefactoring_ActionGroup`.
  - **Delete Widget** accepts one or more widgets in a writable model. The refactoring searches for uses before deleting the selection. In editable models it removes assertions on a deleted widget, including the enclosing Then step when it owns the assertion. For a table or tree column, it also removes the column-check metadata and the associated cell and column checks. [Refactoring action](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/models/de.vimotest.viewmodel.testing.plugin.mps#L170) · [Cleanup rules](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/models/de.vimotest.viewmodel.testing.refactorings.mps#L219)
- **Editor Intentions**:
  - **`de.vimotest.viewmodel`** (6 intentions): `ToggleCustomOperationNameBinding`, `ToggleCustomPropertyNameBinding`, `AddAllImagesFromFolderIntention`, `MoveStandardDependencyToRegistryIntention`, `OpenTraceabilityLinkInBrowser_Intention`, `IgnoreInherentFeatureSupport`.
  - **`de.vimotest.viewmodel.testing`** (19 intentions): test suite creation/splitting (`CreateTestForViewModel_Intention`, `AddNewTestSuite_Intention`, `SplitIntoNewTestSuite_Intention`, `MoveIntoOtherTestSuite_Intention`), scenario/data-table management (`ViewModelTestScenario_addRemoveDataTable`, `AddRemoveScenarioExamplePlaceholder_Intention`, `IDataTable_DeleteColumn_Intention`, `DataTableRow_DeleteRow_Intention`, `DataTableRow_CloneRow_Intention`), table check row manipulation (`DuplicateTableCheckRow_Intention`, `DeleteTableCheckRow_Intention`, `MoveUpTableCheckRow_Intention`, `MoveDownTableCheckRow_Intention`), sequence conversions (`ConvertSequenceValuesToEmptySequence_Intention`, `ConvertEmptySequenceToSequenceValues_Intention`), `ITestScenarioContext_AddExplicitName`, `ComposedWhenThenParts_AddNext_Intention`, and ignore toggles (`WidgetCellCheck_ToggleIgnoreCellCheck_Intention`, `ColumnCheckInfo_ToggleIgnoreColumn_Intention`).
  - **`de.vimotest.types`** (4 intentions): `ToggleCustomTypeNameBinding`, `ToggleCustomFileNameBinding`, `IViMoFieldType_MakeList_Intention`, `IViMoFieldType_MakeOptional_Intention`.

---

## 4. Language Test Suite (`de.vimotest.mpstest`)

The `de.vimotest.mpstest` solution defines six JUnit 5 test cases across four MPS test models. Gradle’s `mpsTest` launches them inside MPS with the repository project open. [Test launcher and project configuration](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/build.xml#L6798-L6832)

| Model | Test Class | What It Verifies |
|---|---|---|
| `de.vimotest.mpstest.editor@tests` | `ViewWidgetAssertionTest_Test` (with `MyViewModel_ViewModel`) | Opens completion at the assertion in the fixture, expects three choices and checks that the current choice’s menu trace contains `MyLabel`. [Test model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.mpstest/models/de.vimotest.mpstest.editor@tests.mps#L144) |
| `de.vimotest.mpstest.modelchecks@tests` | `SandboxModelCheckerTests_Test` | Programmatically runs MPS's `ModelCheckerBuilder` (`TypesystemChecker`, `NonTypesystemChecker`, `ConstraintsChecker`, `RefScopeChecker`, `TargetConceptChecker2`, `StructureChecker`, `UsedLanguagesChecker`, `SuppressErrorsChecker`) across every model in `de.vimotest.sandbox`, asserting `MessageStatus.OK` (zero errors or warnings). [Test model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.mpstest/models/de.vimotest.mpstest.modelchecks@tests.mps#L214) |
| `de.vimotest.mpstest.node@tests` | `Typesystem_ViewWidgetCommandTests_Test`, `Typesystem_GenericCommandParameterTests_Test` | Checks three invalid model nodes. A widget command requires feature support, a load command expecting an integer receives a string, and a one-parameter load command receives two arguments. The widget and extra-argument cases expect diagnostics from specific rules. [Test model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.mpstest/models/de.vimotest.mpstest.node@tests.mps#L115) |
| `de.vimotest.mpstest.widgetchecks@tests` | `WidgetCheckerTests_Test` | Resolves the widget catalog and asserts that the same `WidgetChecker.check()` used by **Check Widgets** returns `true`. [Test model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.mpstest/models/de.vimotest.mpstest.widgetchecks@tests.mps#L94) |

---

## 5. Build, Packaging, and CI (`de.vimotest.build` & Gradle/GitHub Actions)

### 5.1 MPS Build Model & Ant Layout (`de.vimotest.build`)

The `de.vimotest.build` model defines the archive layout and plugin descriptor. Gradle invokes the generated Ant script checked in as `build.xml` at the repository root. The descriptor names the plugin `mps-vimotest`, declares version `2025.3.2`, and lists MPS, MPS core, editor tooltips, ALFI and the IntelliJ platform as dependencies. Gradle selects MPS `2026.2` for the build. [Build model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.build/models/de.vimotest.build.mps#L250) · [Ant plugin descriptor](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/build.xml#L43-L65)

- **User-facing plugin archive (`build/artifacts/mps-vimotest/mps-vimotest.zip`)**:
  - `mps-vimotest/lib/mps-vimotest.jar` (`META-INF/plugin.xml` registering `<mps.LanguageLibrary dir="/languages" />`).
  - `mps-vimotest/languages/mps-vimotest/` contains compiled and source JARs for the ViewModel, testing, coverage, preprocessing, types and MPS widget languages and the MPS widget runtime. The four languages with registered generators also ship generator JARs.
  - `mps-vimotest/languages/mps-build/`: compiled and `-src.jar` bundles for `de.vimotest.build` and `de.vimotest.genplan`.
  - `mps-vimotest/languages/mps-devkits/`: the 5 active devkits (`de.vimotest.core.devkit`, `de.vimotest.all.devkit`, `de.vimotest.java.devkit`, `de.vimotest.cpp.devkit`, `de.vimotest.cs.devkit`).
- **Internal test/dev artifacts (`build/artifacts/mps-vimotest/tests/`)**:
  - `de.vimotest.widgetdsl`, `de.vimotest.plugin`, `de.vimotest.sandbox`, and `de.vimotest.mpstest` are assembled separately into `tests/`, where the first three are passed as `<library>` entries and `de.vimotest.mpstest.jar` as `<testmodules>` in `test.runModuleTests`.

### 5.2 Gradle Integration (`build.gradle`)

- Targets `ext.mpsVersion = "2026.2"` and declares external plugin dependencies via `ext.customMpsPlugins` (`alfi`, `CppBaseLanguage`, `CsBaseLanguage`), each configurable via Gradle properties (`alfiPluginUrl`, `cppBaseLanguagePluginUrl`, `csBaseLanguagePluginUrl`) with GitHub Release `2026.2.0` URLs as fallbacks.
- Key Gradle tasks:
  - `prepareMps` (`buildOsSpecificBundle`): downloads MPS + JBR and unpacks plugin dependencies into `build/mps-bundle/dependencies`.
  - `mpsClean` (`mpsAntClean`, `mpsAntCleanSources`): cleans build artifacts and `source_gen`/`classes_gen`/`_gen.caches`.
  - `mpsBuild` (`mpsAntGenerate`, `mpsAntBuild`): generates and compiles all modules in topological chunks and assembles `mps-vimotest.zip` + `tests/`.
  - `mpsTest` runs the MPS tests and parses the `TEST-junit-*.xml` reports. The integration workflow supplies an X display for the editor test. [Ant wrapper and report parser](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/gradle/run-mps-ant.gradle#L112-L150) · [CI test step](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/.github/workflows/workflow-build.yaml#L26-L50)
  - `packageGeneratedCode` extracts Java, C++, C# and ALF sources from `de.vimotest.sandbox-src.jar` under `build/code-gen/sandbox/` and adds the sandbox build scripts. It moves Java files containing `org.junit.jupiter` into `src/test/java`. The copy filters omit generated XML fixtures and C# `.props` fragments. The three target builds consume this package in separate CI jobs. [Packaging filters and Java source sets](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/gradle/sandbox/package-generated-code.gradle)

### 5.3 CI/CD Workflows (`.github/workflows/`)

- **`workflow-build.yaml`** (called by `github-actions-integration.yaml` on `main`, `feature/**`, `bugfix/**`, `demo/**`, and by `github-actions-release.yaml` on `*.*.*` tags):
  1. **`build` job** (`ubuntu-latest`, JDK 21 Temurin): starts `Xvfb :1`, runs `prepareMps` → `mpsClean` → `mpsBuild` → `mpsTest`, uploads `mps-vimotest.zip` (`build-artifacts`), runs `packageGeneratedCode` (`vimotest-sandbox-code`), and bundles all dependencies + ViMoTest plugin into `vimotest-plugins-all`.
  2. **Parallel Target Verification Jobs** (each downloading `vimotest-sandbox-code`):
     - `buildAndTestSandboxJavaCode` runs Gradle `assemble` on the sandbox Java project. It compiles the main sources. The generated JUnit sources live in the separate test source set, outside this task. [Java task](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/gradle/sandbox/make-project-sandbox-java.gradle)
     - `buildCpp` uses CMake 3.29.x to configure and build the sandbox library and the `sandbox_tests` GoogleTest executable. The job ends after compilation and linking. [C++ task](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/gradle/sandbox/make-project-sandbox-cpp.gradle) · [CMake targets](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/scripts/cpp/CMakeLists.txt)
     - `buildCsharp` uses the .NET 9 SDK and runs `dotnet build Sandbox.sln`, which compiles the C# sources, including the generated MSTest classes. [C# task](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/gradle/sandbox/make-project-sandbox-csharp.gradle)
- **`github-actions-release.yaml`**: creates a draft prerelease on tag push and uploads `mps-vimotest.zip` and `vimotest-plugins-all.zip`.
- **`github-actions-mps-bundle.yaml` / `workflow-base-mps-bundle.yaml`**: manual `workflow_dispatch` matrix (`windows-x64`, `osx-x64`, `osx-aarch64`, `linux-x64`) producing standalone OS-specific MPS bundles with ViMoTest preinstalled in `plugins/`.

## What was verified for MPS 2026.2

The reference covers the seven language structures, the widget catalog, generators, generation plans, editor and test tooling, all six sandbox models, and the companion Task Manager. The source revisions are pinned so readers can open the files used for each example. [ViMoTest source](https://github.com/vimotest/mps-vimotest/tree/70c86dea2b560dd1a8db4723e320837773bf8e80) · [Samples source](https://github.com/vimotest/mps-vimotest-samples/tree/48d646f8a7d7de9493234b068cbc98e81a2d9324)

The review inspected the full model trees through the MPS MCP in both projects. The live core project exposes 64 persisted models. The source tree also contains three placeholder generator templates for coverage, types and the widget meta-DSL. The language reference includes these alongside the active generators. The review also compared all 90 sandbox roots, 29 widget catalog entries and five generation plans with their MPS editor projections. The companion project contains the Task Manager model and its build model. Its ViewModel and complex scenario are illustrated with projections from MPS 2026.2. [Metamodel index](Metamodel-Quick-Index) · [Task Manager projections](Sample-TaskManager)

The core CI run built the language, ran its MPS checks and passed the Java, C++ and C# sandbox build jobs. In the companion project, all **13 generated JUnit cases** also passed locally against the handwritten Task Manager implementation. [Core integration run](https://github.com/vimotest/mps-vimotest/actions/runs/43739688054) · [Target build commands](Samples-and-Examples#which-languages-can-i-use) · [Task Manager scenarios](Sample-TaskManager)
