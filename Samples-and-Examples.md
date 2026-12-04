# Samples & Examples Overview

ViMoTest provides two primary sets of working examples across [`mps-vimotest-samples`](https://github.com/vimotest/mps-vimotest-samples) and the internal sandbox solution inside [`mps-vimotest`](https://github.com/vimotest/mps-vimotest):

| Sample / Model | Repository & Solution | Target Language(s) | What It Demonstrates | Detailed Guide |
|---|---|---|---|---|
| **Task Manager** (`de.vimotest.examples.taskview`) | `mps-vimotest-samples` (`de.vimotest.examples.taskmanager` + `taskmanager/`) | Java (JUnit 5 + JavaFX) | End-to-end MVVM desktop app: abstract ViewModel generation, `TableView` with 3 columns, `ImageDefinitionRegistry`, JSON `DataTableContext`s, 3 test suites (10 scenarios / 13 test cases), and Gradle `copyGeneratedSources` integration into JavaFX. | [Sample-TaskManager](Sample-TaskManager) |
| **LoginView** (`de.vimotest.examples.loginview`) | `mps-vimotest` (`de.vimotest.sandbox`) | Java, C++, C#, ALF | Concise login form tutorial: `TextBox`, `CheckBox`, `Button`, `Label`, `EmptyContext`, `XmlElementContext`, traceability links (`ProjectConfig`), and `generateShortTestCaseNames`. | [Sample-Sandbox-and-GenConfigs](Sample-Sandbox-and-GenConfigs#1-loginview-example-devimotestexamplesloginview) |
| **Full Sandbox** (`de.vimotest.sandbox`) | `mps-vimotest` (`de.vimotest.sandbox`) | Java, C++, C#, ALF | All ten widgets, fields and records, row-based and generic commands, context fixtures, table-driven scenarios, dependency spies and stubs, call checks, and custom names and namespaces. | [Sample-Sandbox-and-GenConfigs](Sample-Sandbox-and-GenConfigs#2-main-sandbox-devimotestsandbox) |
| **Generation Config Examples** | `mps-vimotest` (`de.vimotest.sandbox`, 4 dedicated models) | Java, C++, C#, ALF | Isolated demonstrations of `capitalizeOperationNames`, `useParameterObjects`, `generateRecordAsEncapsulatedClass`, and `separateControllerViewModel`. | [Sample-Sandbox-and-GenConfigs](Sample-Sandbox-and-GenConfigs#3-generation-configuration-examples) |

---

## Which languages can I use?

| Output | What the 2026.2 examples demonstrate |
|---|---|
| Java | ViMoTest generates Java classes and JUnit Jupiter tests. The sandbox job runs Gradle `assemble` to compile the main sources. The companion Task Manager runs its generated tests against the handwritten ViewModel used by its JavaFX application. [Sandbox Java build](https://github.com/vimotest/mps-vimotest/actions/runs/43739688054/job/132890758496) · [Task Manager build and tests](https://github.com/vimotest/mps-vimotest-samples/actions/runs/43753652868) |
| C++ | The sandbox CMake project uses C++17 and GoogleTest. It builds a library and the `sandbox_tests` executable from the source groups listed in its CMake file. [CMake project](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/scripts/cpp/CMakeLists.txt) · [C++ build](https://github.com/vimotest/mps-vimotest/actions/runs/43739688054/job/132890758462) |
| C# | The sandbox targets .NET 9 and references MSTest. CI builds the solution with `dotnet build`. [C# project](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/scripts/csharp/Sandbox.csproj) · [C# build](https://github.com/vimotest/mps-vimotest/actions/runs/43739688054/job/132890758550) |
| ALF text | The multi-target plan also emits readable `.alf` files. In LoginView, for example, the ALF test reads the same button state that the three target frameworks check. [Generated LoginView assertion](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModelTests.alf#L205-L207) · [Generation plans](Devkits-and-GenPlans) |

For an example to run, start with the [Task Manager instructions](Sample-TaskManager#running-the-sample). To compare the same specification across outputs, use the [LoginView sandbox](Sample-Sandbox-and-GenConfigs#1-loginview-example-devimotestexamplesloginview).
