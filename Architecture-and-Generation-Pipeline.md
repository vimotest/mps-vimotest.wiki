# Architecture and Generation Pipeline

ViMoTest (`mps-vimotest`) is a modular suite of JetBrains MPS languages, solutions, devkits, and generation plans for modeling UI ViewModels and Behavior-Driven Development (BDD) test scenarios, and compiling them simultaneously into **Java**, **C++**, and **C#** implementations and test suites.

---

## 1. Design Intent: Why Lower Through `preprocessing` → `alfi` → Target Languages?

Instead of maintaining three separate, diverging MPS generators for Java (`BaseLanguage`), C++ (`CppBaseLanguage`), and C# (`CsBaseLanguage`), ViMoTest uses a **two-stage, single-frontend / multi-backend** lowering pipeline:

1. **Model-to-Model Preprocessing (`de.vimotest.generation.preprocessing`)**:
   - Before any ViewModel or test code is emitted, `de.vimotest.generation.preprocessing.generator` normalizes the user's test models *within* the `de.vimotest.viewmodel.testing` language itself:
     - `drop_ignoredSuites` (pre-mapping script) removes any `ViewModelFeatureTestSuite` marked `ignore`.
     - `root_DataDrivenViewModelTestScenario` expands every `ViewModelTestScenario` that defines a `dataTable` into concrete, flat scenarios (substituting placeholders per table row via `DataDrivenPlaceholderReplacer` and creating a `<Suite> <Scenario> DataDriven` suite).
     - `drop_scenarioWithDataTable` (post-mapping script) removes the original parameterized scenario nodes and any resulting empty suites.
   - Because preprocessing outputs plain `de.vimotest.viewmodel.testing` ASTs, downstream generators never have to duplicate data-driven expansion logic.

2. **Target-Agnostic Object-Oriented Lowering (`de.vimotest.*` → `alfi`)**:
   - `de.vimotest.viewmodel.generator` and `de.vimotest.viewmodel.testing.generator` execute together (`strictly_together` priority, preceded by `script_resolveCrossSuiteContextReferences`) to transform ViewModels, ViewControllers, Dependencies, Enums/Records, TestEnvironments, DependencySpies, and flat BDD scenarios into **ALF (`alfi`)** ASTs (`alfi.StandardModelLibrary` types, namespaces, classes, operations, and assertions) plus auxiliary XML files (`jetbrains.mps.core.xml` for `XmlFileContext` / `XmlElementContext`).
   - Using `alfi` (`mps-alfi`) as the canonical intermediate representation centralizes all MVVM semantics—widget feature bindings, command execution, dependency mocking/spying, row-handle lookup, and BDD test orchestration—in a single generator codebase.

3. **Multi-Target Forking in `mps-alfi` (`alfi` → Java / C++ / C#)**:
   - Once lowered to `alfi`, ViMoTest's generation plans delegate to `alfi.genplan`'s target-specific plans (`AlfiToJavaBaselanguage`, `AlfiToCppBaselanguage`, `AlfiToCsBaselanguage`) via MPS `Fork` or `IncludePlan` steps.
   - Each `alfi` branch simplifies the intermediate model (`alfi.simplifyAlfiLanguage`) and emits idiomatic target ASTs and build descriptors:
     - **Java**: `alfi.toJavaBaseLanguage` → `jetbrains.mps.baseLanguage` + `jetbrains.mps.baseLanguage.unitTest` (`.java` JUnit 5 tests and production classes).
     - **C++**: `alfi.toCppBaseLanguage` → `CppBaseLanguage` (`.cpp`, `.h`, `.hpp`, and `.cmake` source/test descriptors).
     - **C#**: `alfi.toCsBaseLanguage` → `CsBaseLanguage` (`.cs` and `.props` MSBuild fragments).
   - Finally, the `alfi` generator itself emits `.alf` textual representations in the main plan.

### Cross-Repository Integration (`mps-alfi` & `vimotest-requirements-dsl`)

- **`mps-alfi` (hard dependency)**: Declared in `build.gradle` (`alfiPluginUrl`), `de.vimotest.build` (`alfi.build`), and language/solution descriptors. `de.vimotest.types` directly extends `alfi` and uses `alfStandardModelLibrary` as an accessory model; `de.vimotest.viewmodel` and `de.vimotest.viewmodel.testing` depend on `alfi`, `alfi.StandardModelLibrary`, and `alfi.GeneratorUtils`; `de.vimotest.genplan` depends on `alfi.genplan`.
- **`vimotest-requirements-dsl` (no module dependency)**: `mps-vimotest` has no `.mpl`/`.msd`/Gradle dependency on `vimotest-requirements-dsl`. Traceability to external requirements is handled loosely via a `requirementUrl` string property on traceability nodes in `de.vimotest.viewmodel` and the `OpenTraceabilityLinkInBrowser_Intention` editor intention (which opens the URL using IntelliJ's `BrowserUtil.browse(...)`). Both repositories share only the `mps-gradle-scripts` build convention.

---

## 2. Architecture & Pipeline Diagrams

### (a) Module and Language Dependency Graph

```mermaid
flowchart TD
    subgraph ExternalPlugins["External MPS Plugins"]
        ALFI["alfi & alfi.StandardModelLibrary & alfi.genplan"]
        CPP["CppBaseLanguage"]
        CS["CsBaseLanguage"]
    end

    subgraph CoreLanguages["ViMoTest Core Languages"]
        TYPES["de.vimotest.types"]
        WIDGET_RT["de.vimotest.mpswidgets.runtime"]
        MPS_WIDGETS["de.vimotest.mpswidgets"]
        VM["de.vimotest.viewmodel"]
        VM_TEST["de.vimotest.viewmodel.testing"]
        COV["de.vimotest.coverage"]
        PREPROC["de.vimotest.generation.preprocessing"]
    end

    subgraph MetaWidgetTooling["Widget Meta-DSL & IDE Tooling (Test/Dev Scope)"]
        WIDGET_DSL["de.vimotest.widgetdsl"]
        WIDGETS_MODEL["de.vimotest.widgetdsl.widgets"]
        PLUGIN["de.vimotest.plugin"]
    end

    subgraph Solutions["Orchestration, Verification & Packaging Solutions"]
        GENPLAN["de.vimotest.genplan"]
        SANDBOX["de.vimotest.sandbox"]
        MPSTEST["de.vimotest.mpstest"]
        BUILD["de.vimotest.build"]
    end

    TYPES -->|extends| ALFI
    MPS_WIDGETS -->|runtime| WIDGET_RT
    WIDGET_RT --> TYPES

    VM -->|extends| TYPES
    VM --> MPS_WIDGETS
    VM --> WIDGET_RT
    VM -->|generate-into| ALFI

    VM_TEST -->|extends| VM
    VM_TEST -->|extends| TYPES
    VM_TEST --> MPS_WIDGETS
    VM_TEST --> WIDGET_RT
    VM_TEST --> ALFI

    COV --> VM
    COV --> VM_TEST

    PREPROC -->|generator depends on| VM_TEST

    WIDGET_DSL --> TYPES
    WIDGETS_MODEL -->|uses| WIDGET_DSL
    PLUGIN -->|operates on| WIDGETS_MODEL
    PLUGIN --> WIDGET_DSL
    PLUGIN -->|synthesizes nodes in| VM
    PLUGIN -->|synthesizes nodes in| VM_TEST

    GENPLAN --> ALFI
    SANDBOX -->|uses devkit + main genplan| GENPLAN
    MPSTEST --> PLUGIN
    MPSTEST --> SANDBOX
    MPSTEST --> VM_TEST

    BUILD -->|assembles plugin + tests| ALFI
    BUILD --> CPP
    BUILD --> CS
```

### (b) End-to-End Multi-Target Generation Pipeline

```mermaid
flowchart LR
    INPUT["ViMoTest Model<br/>(ViewModels + BDD Test Suites)"] --> PRE

    subgraph ViMoTestToAlfi["ViMoTestToAlfiGenPlan"]
        PRE["Transform:<br/>de.vimotest.generation.preprocessing<br/>(drop ignored suites, expand data tables)"]
        CP["Checkpoint:<br/>de.vimotest.generation.preprocessing.checkpoint"]
        CORE["Transform:<br/>de.vimotest.types<br/>de.vimotest.viewmodel<br/>de.vimotest.viewmodel.testing"]
        PRE --> CP --> CORE
    end

    CORE -->|"ALF AST + XML fixtures"| FORK_JAVA["Fork: AlfiToJavaBaselanguage"]
    CORE -->|"ALF AST + XML fixtures"| FORK_CPP["Fork: AlfiToCppBaselanguage"]
    CORE -->|"ALF AST + XML fixtures"| FORK_CS["Fork: AlfiToCsBaselanguage"]
    CORE -->|"main branch continuation"| ALFI_TEXT["Transform: alfi<br/>-> *.alf files"]

    subgraph JavaBranch["Java Target"]
        FORK_JAVA --> J_SIMP["alfi.simplifyAlfiLanguage<br/>+ alfi.toJavaBaseLanguage"]
        J_SIMP --> J_BASE["jetbrains.mps.baseLanguage.unitTest<br/>+ jetbrains.mps.baseLanguage"]
        J_BASE --> J_OUT["*.java (JUnit 5 + ViewModels)"]
    end

    subgraph CppBranch["C++ Target"]
        FORK_CPP --> C_SIMP["alfi.simplifyAlfiLanguage<br/>+ alfi.toCppBaseLanguage"]
        C_SIMP --> C_OUT["*.cpp, *.h, *.hpp, *.cmake<br/>(CppBaseLanguage)"]
    end

    subgraph CsBranch["C# Target"]
        FORK_CS --> S_SIMP["alfi.simplifyAlfiLanguage<br/>+ alfi.toCsBaseLanguage"]
        S_SIMP --> S_OUT["*.cs, *.props<br/>(CsBaseLanguage)"]
    end
```

---

## 3. IDE Plugin (`de.vimotest.plugin`) and Language IDE Extensions

> **Note on Keymaps and Tool Windows:** Neither `de.vimotest.plugin` nor the ViMoTest language plugin aspects declare custom MPS keymaps (`KeymapChanges`) or custom MPS tool windows (`ToolDeclaration`). All IDE functionality is delivered through MPS action groups, context-menu actions, refactorings, intentions, and temporary-model projectional editors.

### 3.1 `de.vimotest.plugin` (Widget Meta-DSL Tooling)

`de.vimotest.plugin` (`Plugin_ApplicationPlugin`, plugin ID `de.vimotest.plugin`) registers `ViMoTestActions_ActionGroup` into MPS's `ModelActions_ActionGroup` (at `LABEL_ID_make`). Its actions are enabled exclusively when the selected model is `de.vimotest.widgetdsl.widgets` (`r:5ff2bc6a-6b5a-4857-b90b-1da477d1b173(de.vimotest.widgetdsl.widgets)`):

| Component | Type | Behavior |
|---|---|---|
| `ViMoTestActions_ActionGroup` | Action Group | Inserted into `ModelActions_ActionGroup`; exposes `GenerateWidgets_Action` (with `regenerate = false`) and `CheckWidgets_Action`. |
| `GenerateWidgets_Action` | Action (`"Generate Widgets"`) | Runs 6 meta-node generators (`MetaNodeGeneratorBase` / `TargetModelsOperatorBase` subclasses) against `de.vimotest.viewmodel` and `de.vimotest.viewmodel.testing` (`structure`, `editor`, `constraints`, `behavior` models):<br/>1. `WidgetFeatureGenerator`<br/>2. `WidgetGenerator`<br/>3. `TestWidgetSupportGenerator`<br/>4. `TestWidgetFeatureSupportGenerator`<br/>5. `CommandGenerator`<br/>6. `HelperClassesGenerator` |
| `CheckWidgets_Action` | Action (`"Check Widgets"`) | Executes `WidgetChecker.check()`, verifying structural consistency between `de.vimotest.widgetdsl.widgets` and generated concepts in `viewmodel` / `viewmodel.testing`: concept names & virtual packages, `ViewWidget` / `SubComponentViewWidget` inheritance, widget feature links, `IViewWidgetComposite` subcomponents, `IViewWidgetCheckComposite` subchecks, `CheckValue` interface implementations, and command links. |

### 3.2 Coverage Analysis & UI (`de.vimotest.coverage`)

`Coverage_ApplicationPlugin` registers `GenerateViewModelCoverageActionGroup_ActionGroup` into `NodeActions_ActionGroup`, providing:

- **`GenerateViewModelCoverageAction_Action` (`"Analyse ViewModel Coverage"`)**:
  - Applicable to any `de.vimotest.viewmodel.structure.ViewModel` node.
  - Invokes `ViewModelCoverageAnalyser.analyse(viewModel)` in a repository write action, creating an editable temporary model (`TemporaryModels.getInstance().createEditable(...)`) populated with a `ViewModelCoverageAnalysisResult` root node, and opens it in the MPS editor via `EditorNavigator.open(...)`.
  - Collects all `ViewWidget` descendants, their supported `ViewWidgetFeature`s, and `ViewWidgetCommand`s, then cross-references every linked `ViewModelFeatureTestSuite` (`ViewModel__BehaviorDescriptor.getLinkedTests`) to attach `CoverageCheckValueRef` and `CoverageCommandActionRef` nodes.
- **Coverage Projectional Editor & Semantics**:
  - `ViewModelCoverageAnalysisResult_EditorBuilder_a` and `WidgetFeatureCoverage_EditorBuilder_a` render color-coded coverage badges driven by `WidgetFeatureCoverage__BehaviorDescriptor.getCoverageInfo(...)` and `CoverageInfo.CoverageStatus`:
    - `WELL_COVERED`: dark green badge (`"covered by"`) — e.g., both `visible`/`invisible`, both `enabled`/`disabled`, all `NullableBoolean` states (including `null` for tri-state checkboxes), or ≥2 distinct literal/count values.
    - `PARTIAL`: orange badge (`"partially covered"`) with a summary of missing states or single covered value.
    - `UNCOVERED`: red badge (`"not covered"`) when `checkValueRefs` is empty.
- **`VisualLinesOfCodeAnalyser`**:
  - Computes **Visible Lines of Code (VLLC)** for `ViewModelFeatureTestSuite` and `ViewModelTestScenario` nodes by summing suite/scenario headers, data table rows, and semantic statement counts for Given/When/Then steps.

### 3.3 Testing Refactoring & Editor Intentions

- **Testing Plugin Action (`de.vimotest.viewmodel.testing`)**:
  - `Testing_ApplicationPlugin` inserts `ViMoTestTestingActionGroup_ActionGroup` into `jetbrains.mps.ide.platform.actions.NodeRefactoring_ActionGroup`.
  - `DeleteWidgetAction_Action` dynamically labels `"Delete Widget '<alias> <name>'"` (or `"Delete <N> Widgets"`) and executes the `de.vimotest.viewmodel.testing.refactorings.DeleteWidget` refactoring on selected `ViewWidget` nodes.
- **Editor Intentions**:
  - **`de.vimotest.viewmodel`** (6 intentions): `ToggleCustomOperationNameBinding`, `ToggleCustomPropertyNameBinding`, `AddAllImagesFromFolderIntention`, `MoveStandardDependencyToRegistryIntention`, `OpenTraceabilityLinkInBrowser_Intention`, `IgnoreInherentFeatureSupport`.
  - **`de.vimotest.viewmodel.testing`** (19 intentions): test suite creation/splitting (`CreateTestForViewModel_Intention`, `AddNewTestSuite_Intention`, `SplitIntoNewTestSuite_Intention`, `MoveIntoOtherTestSuite_Intention`), scenario/data-table management (`ViewModelTestScenario_addRemoveDataTable`, `AddRemoveScenarioExamplePlaceholder_Intention`, `IDataTable_DeleteColumn_Intention`, `DataTableRow_DeleteRow_Intention`, `DataTableRow_CloneRow_Intention`), table check row manipulation (`DuplicateTableCheckRow_Intention`, `DeleteTableCheckRow_Intention`, `MoveUpTableCheckRow_Intention`, `MoveDownTableCheckRow_Intention`), sequence conversions (`ConvertSequenceValuesToEmptySequence_Intention`, `ConvertEmptySequenceToSequenceValues_Intention`), `ITestScenarioContext_AddExplicitName`, `ComposedWhenThenParts_AddNext_Intention`, and ignore toggles (`WidgetCellCheck_ToggleIgnoreCellCheck_Intention`, `ColumnCheckInfo_ToggleIgnoreColumn_Intention`).
  - **`de.vimotest.types`** (4 intentions): `ToggleCustomTypeNameBinding`, `ToggleCustomFileNameBinding`, `IViMoFieldType_MakeList_Intention`, `IViMoFieldType_MakeOptional_Intention`.

---

## 4. Language Test Suite (`de.vimotest.mpstest`)

The `de.vimotest.mpstest` solution (`uuid: 6fdc66a1-6b5a-46e2-92ac-801560a5e88a`) contains four MPS test models executed via JUnit 5 (`jetbrains.mps.lang.test.junit5`) during `mpsTest`:

| Model | Test Class | What It Verifies |
|---|---|---|
| `de.vimotest.mpstest.editor@tests` | `ViewWidgetAssertionTest_Test` (with `MyViewModel_ViewModel`) | Editor completion (`Complete_Action`) on widget assertions; asserts 3 substitute actions are offered and that `"MyLabel"` is present in the substitute menu trace. |
| `de.vimotest.mpstest.modelchecks@tests` | `SandboxModelCheckerTests_Test` | Programmatically runs MPS's `ModelCheckerBuilder` (`TypesystemChecker`, `NonTypesystemChecker`, `ConstraintsChecker`, `RefScopeChecker`, `TargetConceptChecker2`, `StructureChecker`, `UsedLanguagesChecker`, `SuppressErrorsChecker`) across every model in `de.vimotest.sandbox`, asserting `MessageStatus.OK` (zero errors or warnings). |
| `de.vimotest.mpstest.node@tests` | `Typesystem_ViewWidgetCommandTests_Test`, `Typesystem_GenericCommandParameterTests_Test` | Typesystem rule verification (`CheckExpectedRuleMessageRunnable` / `CheckAnyMessageRunnable`), asserting `MessageStatus.ERROR` when a widget command references an unsupported feature or when a generic command call supplies invalid/too many parameters. |
| `de.vimotest.mpstest.widgetchecks@tests` | `WidgetCheckerTests_Test` | Invokes `de.vimotest.plugin.plugin.WidgetChecker` on `de.vimotest.widgetdsl.widgets` and asserts `checker.check()` returns `true`, ensuring generated widget concepts in `viewmodel` and `viewmodel.testing` remain consistent with the widget meta-DSL. |

---

## 5. Build, Packaging, and CI (`de.vimotest.build` & Gradle/GitHub Actions)

### 5.1 MPS Build Model & Ant Layout (`de.vimotest.build`)

The `de.vimotest.build` solution (`models/de.vimotest.build.mps`) generates the Ant script `solutions/de.vimotest.build/source_gen/de/vimotest/build/mps-vimotest.xml`, which defines the plugin ID `de.vimotest` (`<name>mps-vimotest</name>`, `<version>2025.3.2</version>`) depending on `com.intellij.modules.mps`, `jetbrains.mps.core`, `jetbrains.mps.editor.tooltips`, `alfi`, and `com.intellij.modules.platform`.

- **User-facing plugin archive (`build/artifacts/mps-vimotest/mps-vimotest.zip`)**:
  - `mps-vimotest/lib/mps-vimotest.jar` (`META-INF/plugin.xml` registering `<mps.LanguageLibrary dir="/languages" />`).
  - `mps-vimotest/languages/mps-vimotest/`: compiled, generator, and `-src.jar` bundles for `de.vimotest.viewmodel`, `de.vimotest.viewmodel.testing`, `de.vimotest.coverage`, `de.vimotest.generation.preprocessing`, `de.vimotest.types`, `de.vimotest.mpswidgets`, and `de.vimotest.mpswidgets.runtime`.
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
  - `mpsTest` (`mpsAntCheck`, `parseTestReportAfterAntCheck`): runs `de.vimotest.mpstest` headless and parses `TEST-junit-*.xml`.
  - `packageGeneratedCode` + `buildJavaSandboxProject` / `buildCppSandboxProject` / `buildCsharpSandboxProject` (`gradle/sandbox/*.gradle`): extracts generated `.java`, `.cpp`/`.h`/`.hpp`/`.cmake`, `.cs`, and `.alf` files from `de.vimotest.sandbox-src.jar` into `build/code-gen/sandbox/{java,cpp,csharp,alf}`, combines them with `solutions/de.vimotest.sandbox/scripts/{java,cpp,csharp}`, and compiles all three target languages.

### 5.3 CI/CD Workflows (`.github/workflows/`)

- **`workflow-build.yaml`** (called by `github-actions-integration.yaml` on `main`, `feature/**`, `bugfix/**`, `demo/**`, and by `github-actions-release.yaml` on `*.*.*` tags):
  1. **`build` job** (`ubuntu-latest`, JDK 21 Temurin): starts `Xvfb :1`, runs `prepareMps` → `mpsClean` → `mpsBuild` → `mpsTest`, uploads `mps-vimotest.zip` (`build-artifacts`), runs `packageGeneratedCode` (`vimotest-sandbox-code`), and bundles all dependencies + ViMoTest plugin into `vimotest-plugins-all`.
  2. **Parallel Target Verification Jobs** (each downloading `vimotest-sandbox-code`):
     - `buildAndTestSandboxJavaCode`: `./gradlew buildJavaSandboxProject` (Gradle).
     - `buildCpp`: `./gradlew buildCppSandboxProject` (CMake 3.29.x).
     - `buildCsharp`: `./gradlew buildCsharpSandboxProject` (.NET 9.0.x `dotnet build Sandbox.sln`).
- **`github-actions-release.yaml`**: creates a draft prerelease on tag push and uploads `mps-vimotest.zip` and `vimotest-plugins-all.zip`.
- **`github-actions-mps-bundle.yaml` / `workflow-base-mps-bundle.yaml`**: manual `workflow_dispatch` matrix (`windows-x64`, `osx-x64`, `osx-aarch64`, `linux-x64`) producing standalone OS-specific MPS bundles with ViMoTest preinstalled in `plugins/`.
