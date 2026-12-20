# ViMoTest reference

ViMoTest lets you write executable specifications for a GUI's ViewModel. Describe the state the view can display and the commands it can send, then specify examples in **Given, When, Then** form. The generated tests call the ViewModel directly.

<img alt="ViMoTest combines Given–When–Then scenarios, ViewModel data binding and a projectional language in MPS." src="https://github.com/user-attachments/assets/abbd4a3f-937a-42a4-9a46-3cd9ac17fda2" width=50% height=50%>

In the Task Manager example, **given** two saved tasks, **when** the view loads and the user clicks *Add New*, **then** the table contains three rows and selects the new task. The wiki shows the model in the MPS editor, the generated assertions and the JavaFX implementation they exercise. [Task Manager walkthrough](Sample-TaskManager)

For a first read, follow the [workflow](ViMoTest-Workflow). To run the example, go straight to [Try the workflow with Task Manager](ViMoTest-Workflow#try-the-workflow-with-task-manager). To look up a language element, use the [Metamodel Quick Index](Metamodel-Quick-Index). It covers **184 concepts, 54 interfaces and 4 enumerations** across seven languages. The [widget catalog](API-Reference-Widgets) describes the ten standard widgets and their supported features and commands.

---

### What is ViMoTest?

ViMoTest is built on three core principles:

1. **Behavior-driven Development (BDD)**  
   ViMoTest uses BDD principles, structuring tests in the familiar format of **Given, When, Then**. This makes test cases easy to read and understand, serving as both **tests** and **specifications**.

2. **ViewModel Pattern**  
   Inspired by the **Model-View-ViewModel (MVVM)** architecture, ViMoTest focuses on testing the **ViewModel layer**, which abstracts the information presented in the UI.
   - **Why ViewModels?** Testing ViewModels isolates view logic from specific UI frameworks, ensuring framework independence, faster and more stable tests, and reduced maintenance costs.

3. **Projectional Domain-Specific Languages (DSLs)**  
   ViMoTest employs **projectional DSLs** in JetBrains MPS to represent GUI elements and interactions in a structured and intuitive way—with live visual widget cells, framework-independent abstractions, and language composition.

---

### High-Level Architecture

```mermaid
flowchart LR
    VM["ViewModel DSL<br/>(de.vimotest.viewmodel + types)"] --> TEST["Test Scenario DSL<br/>(de.vimotest.viewmodel.testing)"]
    WIDGETS["Widget Meta-DSL<br/>(de.vimotest.widgetdsl + widgets)"] -.->|scaffolds| VM
    TEST --> PRE["Preprocessing<br/>(data-driven expansion)"]
    PRE --> ALFI["ALFI Intermediate Model<br/>(mps-alfi)"]
    ALFI --> JAVA["Java + JUnit 5"]
    ALFI --> CPP["C++ + GoogleTest"]
    ALFI --> CS["C# + MSTest"]
    ALFI --> TEXT["ALF text"]
```

The sandbox generates Java, C++ and C# and emits ALF text for inspection. All three target build jobs passed for the MPS 2026.2 revision. The companion Task Manager supplies a working JavaFX application and 13 executable JUnit tests. [Sandbox build results](https://github.com/vimotest/mps-vimotest/actions/runs/43739688054) · [Task Manager test run](https://github.com/vimotest/mps-vimotest-samples/actions/runs/43753652868)

---

### Documentation Map

#### 1. Describing a ViewModel
* **[ViewModel Description DSL](ViewModel-Description-DSL)** — The three building blocks of a ViewModel: commands, state and dependencies.
* [Widgets & Sub-Components](Widgets-and-Sub-Components) — Every standard widget with its fields, features, commands, inline images and table column definitions.
* [Row-Based & Tree Widgets](Row-and-Tree-Widgets) — Row handle kinds (index, logical string handle, first label column) and tree row level kinds (depth, parent row handle).
* [Commands & Operations](Commands-and-Operations) — Widget commands, the Load command, generic commands and the `IOperation` abstraction they share with dependency operations.
* [Dependencies & View Callbacks](Dependencies-and-View-Callbacks) — Dependency definitions, operations, registries, references, inline dependency sections and callbacks into the view.
* [Type System](Type-System) — Built-in primitive and collection types, record types and enums for everything a widget does not cover.
* [Name Bindings](Name-Bindings) — Custom type names, namespaces, field names and file names for generated code.
* [Traceability Links](Traceability-Links) — Linking ViewModels, suites and scenarios to requirement IDs and URLs.

#### 2. Writing Test Scenarios
* **[ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL)** — Test suites, scenarios, Given / When / Then, free text, automatic *And* chaining and chunking.
* [Given: Test Contexts](Test-Contexts-Given) — XML, simple string, empty and datapath contexts, context references and dependency stubs.
* [When: Test Actions](Test-Actions-When) — Widget command actions, parameterized command calls, dependency operation calls and row-based actions.
* [Then: Assertions](Test-Assertions-Then) — Widget assertions and check values, row and cell checks, and verification of dependency calls.
* [Pattern Language](Pattern-Language) — Patterns for asserting typed fields, records and collections.
* [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios) — Scenario data tables and the multi-line string, XML and JSON generation modes.
* [Coverage Analysis](Coverage-Analysis) — Which widgets, features and commands of a ViewModel the scenarios exercise.
* [Editor Usability & Checks](Editor-Usability-and-Checks) — Intentions, refactorings, completion scopes and the checks the editor reports.

#### 3. Generation & Build
* [Generation Config](Generation-Config) — Every generation switch, its default and its effect on the generated code.
* [ViMoTest Architecture](ViMoTest-Architecture) & [Architecture and Generation Pipeline](Architecture-and-Generation-Pipeline) — Modules and the path from a scenario to target code.
* [Devkits and Generation Plans](Devkits-and-GenPlans) — Devkits, plugin assembly and the `main`, `vimotestToAlfi`, `vimotestToJava`, `vimotestToCpp` and `vimotestToCs` plans.
* [Build & Headless Generation](Build-and-Headless-Generation) — Build model, Gradle tasks, generation outside the IDE and CI.
* [ViMoTest Workflow](ViMoTest-Workflow) & [JetBrains MPS Platform](https://github.com/vimotest/mps-vimotest/wiki/ViMoTest-Tool-Platform:-JetBrains-MPS)

#### 4. Extending ViMoTest
* [Widget Meta-DSL](Widget-Meta-DSL) — Defining widgets, features, commands and sub-components, and what is generated from a definition versus maintained by hand.
* [Extension Points](Extension-Points) — The interfaces to implement for custom actions, assertions, contexts, commands and dependencies.
* [Language Tests & Widget Checker](Language-Tests-and-Widget-Checker) — The MPS test suite of the languages and the consistency checker for widget definitions.

#### 5. Metamodel & API Reference
* **[Metamodel Quick Index](Metamodel-Quick-Index)** — Flat lookup table of every concept, interface, enum, alias and supertype, plus the standard widget catalog.
* [ViewModel DSL (`de.vimotest.viewmodel`)](API-Reference-ViewModel)
* [Types & Preprocessing (`de.vimotest.types` & `de.vimotest.generation.preprocessing`)](API-Reference-Types)
* [ViewModel Testing DSL (`de.vimotest.viewmodel.testing`)](API-Reference-Testing)
* [Widgets & MPS Widgets (`de.vimotest.widgetdsl`, `widgets`, `de.vimotest.mpswidgets`)](API-Reference-Widgets)
* [Coverage DSL (`de.vimotest.coverage`)](API-Reference-Coverage)

#### 6. Samples & Examples
* **[Samples & Examples Overview](Samples-and-Examples)**
* **[Task Manager Sample](Sample-TaskManager)** (`mps-vimotest-samples`: `TaskListViewModel`, 3 test suites, JavaFX desktop app integration)
* **[Sandbox, LoginView & Generation Configs](Sample-Sandbox-and-GenConfigs)** — A guided tour of the sandbox packages, the login scenarios and four worked generation configuration examples.
