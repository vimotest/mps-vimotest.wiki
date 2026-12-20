# Samples & Examples Overview

This page helps new users pick a working example. ViMoTest has two sets: the Task Manager application in [`mps-vimotest-samples`](https://github.com/vimotest/mps-vimotest-samples) and the sandbox solution `de.vimotest.sandbox` inside [`mps-vimotest`](https://github.com/vimotest/mps-vimotest).

| Sample / Model | Repository & Solution | Target Language(s) | What It Demonstrates | Detailed Guide |
|---|---|---|---|---|
| **Task Manager** (`de.vimotest.examples.taskview`) | `mps-vimotest-samples` (`de.vimotest.examples.taskmanager` + `taskmanager/`) | Java (JUnit 5 + JavaFX) | End-to-end MVVM desktop app: abstract ViewModel generation, `TableView` with 3 columns, `ImageDefinitionRegistry`, JSON `DataTableContext`s, 3 test suites (10 scenarios / 13 test cases), and Gradle `copyGeneratedSources` integration into JavaFX. | [Sample-TaskManager](Sample-TaskManager) |
| **LoginView** (`de.vimotest.examples.loginview`) | `mps-vimotest` (`de.vimotest.sandbox`) | Java, C++, C#, ALF | Concise login form: `TextBox`, `CheckBox`, `Button`, `Label`, empty and XML element contexts, traceability links (`ProjectConfig`), and `generateShortTestCaseNames`. | [Sample-LoginView](Sample-LoginView) |
| **Full Sandbox** (`de.vimotest.sandbox`) | `mps-vimotest` (`de.vimotest.sandbox`) | Java, C++, C#, ALF | All ten widgets, fields and records, row-based and generic commands, context fixtures, table-driven scenarios, dependency spies and stubs, call checks, and custom names and namespaces. | [Sample-Sandbox-and-GenConfigs](Sample-Sandbox-and-GenConfigs#2-main-sandbox-devimotestsandbox) |
| **Generation Config Examples** | `mps-vimotest` (`de.vimotest.sandbox`, 4 dedicated models) | Java, C++, C#, ALF | Isolated demonstrations of `capitalizeOperationNames`, `useParameterObjects`, `generateRecordAsEncapsulatedClass`, and `separateControllerViewModel`. | [Sample-Sandbox-and-GenConfigs](Sample-Sandbox-and-GenConfigs#3-generation-configuration-examples) |

---

## Which languages can I use?

| Output | What the examples demonstrate |
|---|---|
| Java | ViMoTest generates Java classes and JUnit Jupiter tests. The sandbox CI job compiles the main sources with Gradle `assemble`. The Task Manager runs its generated tests against the hand-written ViewModel used by its JavaFX application. [Sandbox Java project](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/scripts/java/build.gradle) · [Task Manager walkthrough](Sample-TaskManager) |
| C++ | The sandbox CMake project uses C++17 and GoogleTest. It builds a library and the `sandbox_tests` executable from the generated `.cmake` fragments listed in its CMake file. [CMake project](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/scripts/cpp/CMakeLists.txt) |
| C# | The sandbox targets .NET 9 and references MSTest. CI builds the solution with `dotnet build`. [C# project](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/scripts/csharp/Sandbox.csproj) |
| ALF text | The multi-target plan `ViMoTestGenPlanMain` also emits readable `.alf` files. In LoginView, for example, the ALF test reads the same button state that the three target frameworks check. [Generated LoginView assertion](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModelTests.alf#L205-L207) · [Generation plans](Devkits-and-GenPlans#vimotest-generation-plans) |

What CI builds and what it does not run: [Build and Headless Generation](Build-and-Headless-Generation#ci-githubworkflows). How to wire the generated code into your own Java, C++ or C# build: [Integrating Generated Code](Integrating-Generated-Code).

For an example to run, start with the [Task Manager instructions](Sample-TaskManager#running-the-sample). To compare the same specification across outputs, use the [LoginView walkthrough](Sample-LoginView).
