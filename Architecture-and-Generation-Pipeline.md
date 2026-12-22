# Architecture and Generation Pipeline

This page explains how ViMoTest is put together and what happens between a model and the generated Java, C++ and C# code. It is for users who want to understand where generated code comes from and for language engineers who extend ViMoTest; the details of each part are on the linked topic pages.

## Overview: three building blocks on JetBrains MPS

![ViMoTest architecture: the ViewModel Description DSL (A) and the Test Scenario DSL (B) are transformed (C) into an ALFI model, which generates Java, C++, C# and ALF text](https://raw.githubusercontent.com/wiki/vimotest/mps-vimotest/images/architecture-pipeline.svg)

ViMoTest is a family of languages for the JetBrains MPS language workbench ([JetBrains MPS Platform](JetBrains-MPS-Platform)). MPS edits the abstract syntax tree directly through projectional editors instead of parsing text. This allows notations such as widget lists with feature markers or table-like row assertions, and it allows language composition: other languages can be embedded in ViMoTest models, for example a custom Given context ([Extension Points](Extension-Points)).

The architecture has three parts:

| Part | Language | What it covers |
|---|---|---|
| **A** ViewModel Description DSL | `de.vimotest.viewmodel` (+ `de.vimotest.types`) | The API of a ViewModel, the system under test: **view widgets** as framework-independent abstractions of GUI controls (checkbox, label, table, ...), their **features** (state such as visibility, text or rows; a checkbox supports `Checked` inherently, other features are switched on per widget), **commands** (widget commands such as check, fill text or select row, plus load and generic commands with own parameters) and **dependencies** (standard dependencies, view callbacks and other ViewModels, for example in master-detail designs). See [ViewModel Description DSL](ViewModel-Description-DSL). |
| **B** Test Scenario DSL | `de.vimotest.viewmodel.testing` | Feature test suites with Given–When–Then scenarios. **Given** sets up the context: empty, simple string, data path, XML element or XML file, data table (serialized as text, JSON or XML), context reference and dependency stub ([Test Contexts (Given)](Test-Contexts-Given)). **When** calls widget commands, ViewModel commands or dependency operations with concrete values ([Test Actions (When)](Test-Actions-When)). **Then** checks widget state, rows, fields and dependency calls; irrelevant columns and cells can be ignored to keep scenarios short ([Test Assertions (Then)](Test-Assertions-Then)). |
| **C** ViMoTest-to-ALFI transformation | generators of `de.vimotest.generation.preprocessing`, `de.vimotest.viewmodel`, `de.vimotest.viewmodel.testing` | Translates A and B into ALFI, an intermediate language based on UML ALF. Separate ALFI backends then produce Java, C++ and C#, so ViMoTest's own rules do not depend on the target language. The rest of this page describes this pipeline. |

CI generates the sandbox for all three targets and compiles the result; it does not run the generated tests ([Build and Headless Generation](Build-and-Headless-Generation#compiling-the-generated-sandbox-code)). The sandbox selects all three targets. The Task Manager sample selects Java and supplies a hand-written implementation of the generated contract. [Devkits and generation plans](Devkits-and-GenPlans) · [Task Manager example](Sample-TaskManager)

## 1. From a scenario to generated code

1. **Expand the test data.** The preprocessing generator drops ignored feature suites, then creates a suite of concrete scenarios for each scenario with an examples table. It substitutes the row values into the scenario, removes the original parameterized scenario and drops any resulting empty suite. The output still uses the ViewModel testing language. For example, the sandbox’s `DataDrivenTable` scenario has two rows, `Max_22` and `Alice_34`. The generated Java suite has two test methods, each with its own XML context, command argument and expected row values. [Preprocessing rules](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.generation.preprocessing/generator/templates/de.vimotest.generation.preprocessing.generator.templates@generator.mps#L264) · [Scenario and example rows](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L6910) · [Generated Java tests](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/DataDrivenViewModel_DataDrivenTests_DataDrivenTable_DataDriven_Tests_Test.java)
2. **Generate the ALFI model.** After the preprocessing checkpoint, the shared plan names `de.vimotest.types`, `de.vimotest.viewmodel` and `de.vimotest.viewmodel.testing` in one transform. The ViewModel mappings produce contracts for widgets, controllers and dependencies, plus supporting row types, enums and records. The testing generator resolves cross-suite context references before its main mappings run. Its main mappings run together with the ViewModel mappings and produce suites, test environments and dependency spies. This is where a modeled command call or assertion acquires its meaning for all targets. [Shared plan](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.genplan/models/de.vimotest.genplan.vimotestToAlfi@genplan.mps) · [ViewModel templates](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.viewmodel/generator/templates/de.vimotest.viewmodel.generator.templates@generator.mps) · [Testing templates](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.viewmodel.testing/generator/templates/de.vimotest.viewmodel.testing.generator.templates@generator.mps) · [Mapping priorities](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.viewmodel.testing/de.vimotest.viewmodel.testing.mpl#L82-L111)
3. **Select the output.** `ViMoTestGenPlanMain` includes the shared plan, forks the result to the three ALFI backends and continues on its original branch to produce ALF text. A single-target plan includes just its corresponding backend. The Java wrapper starts with the shared plan. The C++ and C# wrappers each declare a preprocessing transform and checkpoint of their own *before* including that shared plan. [Main plan](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.genplan/models/de.vimotest.genplan.main@genplan.mps) · [Declared steps for all five plans](Devkits-and-GenPlans#vimotest-generation-plans)

### Which XML contexts create a file?

The testing generator’s `map_XmlFileContext` root mapping creates an MPS `XmlFile` only when the context’s `generateAsFile` property is true. The generated test passes the filename to the environment. XML used inline travels through the ALFI model as a string. The sandbox shows all three cases. [Root mapping and condition](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.viewmodel.testing/generator/templates/de.vimotest.viewmodel.testing.generator.templates@generator.mps#L1139-L1155)

| Given context | What the generated test passes to the environment |
|---|---|
| `XmlElementContext` | `SetXmlElementContext` receives the serialized element. [Generated element-context helper](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/context/XmlElementContext_ViewTests.alf#L54-L64) |
| `XmlFileContext` with `generateAsFile` off | `SetXmlFileContext` receives the serialized document. [Generated inline-file helper](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/context/XmlFileContext_ViewTests.alf#L54-L59) |
| `XmlFileContext` with `generateAsFile` on | `SetXmlExternalFileContext` receives `"XmlFile_ExternalFile.xml"`. [Generated external-file helper](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/context/XmlFileContext_ViewTests.alf#L61-L65) · [Generated XML fixture](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/XmlFile_ExternalFile.xml) |

### Which languages own generators?

Four language descriptors register generators. Preprocessing, ViewModel and testing implement the model-to-code pipeline above. The fourth, `de.vimotest.mpswidgets`, generates MPS editor cell code for `CellModel_CheckBox` when building the editor. Three other template files each contain an empty `main` mapping configuration. Their language descriptors register no generator. This explains why the shared plan lists the types language while the ViewModel generator owns the enum and record mappings. [Editor cell mapping](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.mpswidgets/generator/templates/de.vimotest.mpswidgets.generator.templates@generator.mps#L178-L205) · [Coverage placeholder](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.coverage/generator/templates/de.vimotest.coverage.generator.templates@generator.mps) · [Types placeholder](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.types/generator/templates/de.vimotest.types.generator.templates@generator.mps) · [Widget DSL placeholder](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.widgetdsl/generator/templates/de.vimotest.widgetdsl.generator.templates@generator.mps)

The build loads the external ALFI, CppBaseLanguage and CsBaseLanguage plugins. The types language extends `alfi` and includes its standard model library as an accessory model. External requirements use a different integration point. A traceability link stores a `requirementUrl`, and the editor intention opens it in the browser. The core build and module descriptors have no dependency on `vimotest-requirements-dsl`. [Plugin dependencies](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/build.gradle#L6-L14) · [Types descriptor](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.types/de.vimotest.types.mpl) · [Traceability intention](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.intentions.mps#L1572)

## 2. Module relationships and generation flow

### Module relationships

Follow each arrow from the module that uses a language, runtime or plan to the module it uses. The widget catalog and its plugin support language development. Applications model their widgets and tests with the ViewModel and testing languages. Module names within ViMoTest share the prefix `de.vimotest.`. [Language descriptors](https://github.com/vimotest/mps-vimotest/tree/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages) · [Solution descriptors](https://github.com/vimotest/mps-vimotest/tree/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions) · [Widget catalog](API-Reference-Widgets)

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
    mpstest["mpstest"] -->|model-checks| sandbox
    mpstest -->|runs WidgetChecker from| plugin
```

### Outputs of the sandbox’s multi-target plan

The optional XML fixture branches off at the testing generator. The three target backends translate the ALFI model. Each backend first simplifies ALFI and applies its target mappings. Java also runs the MPS BaseLanguage unit-test and BaseLanguage transforms. [ALFI target plan details](Devkits-and-GenPlans#alfi-target-plans) · [Sandbox outputs](https://github.com/vimotest/mps-vimotest/tree/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox)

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

Besides the generators, ViMoTest contributes IDE actions, intentions, refactorings and editor gestures. This section lists where they come from; the full catalogs are on the topic pages.

### 3.1 `de.vimotest.plugin` (Widget Meta-DSL Tooling)

The widget catalog's model menu offers **Generate Widgets** and **Check Widgets** (action group `ViMoTestActions_ActionGroup`). They are language-development actions: `de.vimotest.plugin` is not packaged into the IDE plugin, so they are only available when the `mps-vimotest` repository is open in MPS. **Generate Widgets** runs six meta-node generators (`WidgetFeatureGenerator`, `WidgetGenerator`, `TestWidgetSupportGenerator`, `TestWidgetFeatureSupportGenerator`, `CommandGenerator`, `HelperClassesGenerator`) that write concepts and editor support into `de.vimotest.viewmodel` and `de.vimotest.viewmodel.testing`. **Check Widgets** runs `WidgetChecker.check()` on the model `de.vimotest.widgetdsl.widgets`. [Actions and model-menu registration](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.plugin/models/de.vimotest.plugin.plugin.mps#L594-L868)

Details: [Widget Meta-DSL](Widget-Meta-DSL) (every generated root, generated versus manual parts) · [Widget Checker](Language-Tests-and-Widget-Checker#widget-checker) · [Known Issues](Known-Issues#meta-dsl-plugin-generate-widgets).

### 3.2 Coverage Analysis & UI (`de.vimotest.coverage`)

The node action **Analyse ViewModel Coverage** (registered by `Coverage_ApplicationPlugin`) is available on every ViewModel. It collects the supported widget features and the widget commands, finds the feature checks and command actions of the linked test suites in the same model, and opens the result as a `ViewModelCoverageAnalysisResult` in a temporary model. The report marks each feature as well covered, partially covered or not covered and each command as covered or not. The language also contains the metric **Visible Lines of Code** (`VisualLinesOfCodeAnalyser`). Rules, report and examples: [Coverage Analysis](Coverage-Analysis) · [API Reference: Coverage](API-Reference-Coverage).

### 3.3 Testing Refactoring & Editor Intentions

- **Delete Widget** (`de.vimotest.viewmodel.testing`, inserted into the MPS refactoring menu) deletes widgets and removes the assertions, column checks and cell checks that refer to them in editable models.
- **Intentions**: 6 in `de.vimotest.viewmodel`, 19 in `de.vimotest.viewmodel.testing` and 4 in `de.vimotest.types`, for example toggling name bindings, moving a dependency into a registry, creating or splitting test suites, managing data tables and table check rows, and opening a traceability link in the browser.
- **Editor gestures**: for example, clicking a checkbox expectation or pressing Backspace on it cycles to the next value.

Full catalog with menu texts, quick fixes and model checks: [Editor Usability and Checks](Editor-Usability-and-Checks).

---

## 4. Language Test Suite (`de.vimotest.mpstest`)

The solution `de.vimotest.mpstest` contains five test roots in four MPS test models (six JUnit 5 test methods): editor completion, model checks of the whole sandbox, typesystem rules on command calls, and the consistency of the widget catalog with the languages. Gradle's `mpsTest` runs them inside MPS. Test cases and how to run them: [Language Tests and Widget Checker](Language-Tests-and-Widget-Checker).

---

## 5. Build, Packaging, and CI (`de.vimotest.build` & Gradle/GitHub Actions)

ViMoTest requires MPS 2026.2 (`build.gradle` selects `2026.2.1`) and the ALFI, CppBaseLanguage and CsBaseLanguage plugins `2026.2.0`. Gradle downloads them, then runs the Ant script generated from the build model `de.vimotest.build`: its `generate` target generates all modules headlessly, including the sandbox, and its `build` target assembles the installable plugin `mps-vimotest.zip` (plugin id `de.vimotest`, version `2025.3.2`; this plugin version is maintained in the build model and is independent of the MPS version). GitHub Actions run this chain on pushes to `main`, `feature/**`, `bugfix/**` and `demo/**` and on release tags, and then compile the generated sandbox code with Gradle, CMake and `dotnet`.

Details: [Build and Headless Generation](Build-and-Headless-Generation) (build model, Ant targets, artifact layout, Gradle tasks, sandbox build scripts, CI jobs) · [What the IDE plugin contains](Devkits-and-GenPlans#what-the-ide-plugin-contains) · [Integrating Generated Code](Integrating-Generated-Code).
