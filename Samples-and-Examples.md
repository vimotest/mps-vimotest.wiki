# Samples & Examples Overview

ViMoTest provides two primary sets of working examples across [`mps-vimotest-samples`](https://github.com/vimotest/mps-vimotest-samples) and the internal sandbox solution inside [`mps-vimotest`](https://github.com/vimotest/mps-vimotest):

| Sample / Model | Repository & Solution | Target Language(s) | What It Demonstrates | Detailed Guide |
|---|---|---|---|---|
| **Task Manager** (`de.vimotest.examples.taskview`) | `mps-vimotest-samples` (`de.vimotest.examples.taskmanager` + `taskmanager/`) | Java (JUnit 5 + JavaFX) | End-to-end MVVM desktop app: abstract ViewModel generation, `TableView` with 3 columns, `ImageDefinitionRegistry`, JSON `DataTableContext`s, 3 test suites (13 scenarios), and Gradle `copyGeneratedSources` integration into JavaFX. | [Sample-TaskManager](Sample-TaskManager) |
| **LoginView** (`de.vimotest.examples.loginview`) | `mps-vimotest` (`de.vimotest.sandbox`) | Java, C++, C#, ALF | Concise login form tutorial: `TextBox`, `CheckBox`, `Button`, `Label`, `EmptyContext`, `XmlElementContext`, traceability links (`ProjectConfig`), and `generateShortTestCaseNames`. | [Sample-Sandbox-and-GenConfigs](Sample-Sandbox-and-GenConfigs#1-loginview-example-de-vimotest-examples-loginview) |
| **Full Sandbox** (`de.vimotest.sandbox`) | `mps-vimotest` (`de.vimotest.sandbox`) | Java, C++, C#, ALF | Exhaustive feature matrix: all 10 widgets, low-level fields/records, row-based and generic commands, all 7 context types, data-driven `ScenarioDataTable`, dependency spying/stubbing/call verification, and custom name/file/namespace bindings. | [Sample-Sandbox-and-GenConfigs](Sample-Sandbox-and-GenConfigs#2-main-sandbox-de-vimotest-sandbox) |
| **Generation Config Examples** | `mps-vimotest` (`de.vimotest.sandbox`: 4 dedicated models) | Java, C++, C# | Isolated demonstrations of `capitalizeOperationNames`, `useParameterObjects`, `generateRecordAsEncapsulatedClass`, and `separateControllerViewModel`. | [Sample-Sandbox-and-GenConfigs](Sample-Sandbox-and-GenConfigs#3-generation-configuration-examples) |

---

## Multi-Target Build Verification

In `mps-vimotest`, all sandbox and generation-config models are automatically compiled and verified across all three target toolchains via Gradle (`packageGeneratedCode` + `buildJavaSandboxProject` / `buildCppSandboxProject` / `buildCsharpSandboxProject`) and GitHub Actions:

* **Java**: Gradle + JUnit 5 (`scripts/java/build.gradle`)
* **C++**: CMake + GoogleTest (`scripts/cpp/CMakeLists.txt`)
* **C#**: .NET 9 + MSTest (`scripts/csharp/Sandbox.sln`)

See [Sample-TaskManager](Sample-TaskManager) and [Sample-Sandbox-and-GenConfigs](Sample-Sandbox-and-GenConfigs) for complete model breakdowns and generated code snippets.
