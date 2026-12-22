# ViMoTest

ViMoTest lets you write executable specifications for a GUI's ViewModel. Describe the state the view can display and the commands it can send, then specify examples in **Given, When, Then** form. The generated tests call the ViewModel directly. This wiki is for test authors, application developers who integrate the generated code, and language engineers who extend ViMoTest.

![ViMoTest combines three ideas: behavior-driven Given, When, Then scenarios, a ViewModel that holds the UI state, and projectional DSLs.](https://raw.githubusercontent.com/wiki/vimotest/mps-vimotest/images/vimotest-pillars.svg)

In the Task Manager example, **given** two saved tasks, **when** the view loads and the user clicks *Add New*, **then** the table contains three rows and selects the new task. The wiki shows the model in the MPS editor, the generated assertions and the JavaFX implementation they exercise. [Task Manager walkthrough](Sample-TaskManager)

![A Task Manager scenario sends commands to the ViewModel and checks its state. The view binds to the same ViewModel and is not needed to run the tests.](https://raw.githubusercontent.com/wiki/vimotest/mps-vimotest/images/vimotest-overview.svg)

New to ViMoTest? Start with [Getting Started](Getting-Started), which builds a first ViewModel test step by step, and read the [ViMoTest Workflow](ViMoTest-Workflow) for the overall picture. To run an example without MPS, go to [Try the workflow with Task Manager](ViMoTest-Workflow#try-the-workflow-with-task-manager). To look up a language element, use the [Metamodel Quick Index](Metamodel-Quick-Index). It covers **184 concepts, 54 interfaces and 4 enumerations** across seven languages.

## What is ViMoTest?

ViMoTest is built on three core principles:

1. **Behavior-driven Development (BDD)**  
   ViMoTest structures tests in the **Given, When, Then** format, so test cases serve as both **tests** and **specifications**.

2. **ViewModel Pattern**  
   Following the **Model-View-ViewModel (MVVM)** architecture, ViMoTest tests the **ViewModel layer**, which holds the information presented in the UI. Tests against the ViewModel are independent of the UI framework, run fast and break less often than GUI tests.

3. **Projectional Domain-Specific Languages (DSLs)**  
   ViMoTest's DSLs are built with JetBrains MPS. Its projectional editor shows widgets as visual cells, keeps the abstractions independent of a UI framework and lets languages be combined. See [JetBrains MPS Platform](JetBrains-MPS-Platform).

## High-Level Architecture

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

The sandbox generates Java, C++ and C# and emits ALF text for inspection. The companion Task Manager supplies a working JavaFX application and 13 executable JUnit tests. Details: [Architecture & Generation Pipeline](Architecture-and-Generation-Pipeline).

## Documentation Map

### Getting Started
* **[Getting Started](Getting-Started)** — Install ViMoTest, create a ViewModel and its first test, generate, implement the Test Environment and run the tests.
* [ViMoTest Workflow](ViMoTest-Workflow) — The end-to-end loop and which artifacts are generated or written by hand.
* [JetBrains MPS Platform](JetBrains-MPS-Platform) — The MPS features ViMoTest relies on and what a user needs to know about them.
* [Glossary](Glossary) — ViMoTest and MPS terms in one or two sentences each.

### Samples
* [Samples & Examples Overview](Samples-and-Examples) — Which sample shows what.
* [LoginView](Sample-LoginView) — The login form example used throughout this wiki, from model to generated code.
* [Task Manager (JavaFX App)](Sample-TaskManager) — `TaskListViewModel`, three test suites and a JavaFX desktop application that implements the generated contract.
* [Sandbox & Generation Configs](Sample-Sandbox-and-GenConfigs) — A guided tour of the sandbox packages and four worked generation configuration examples.

### Describing a ViewModel
* **[ViewModel Description DSL](ViewModel-Description-DSL)** — The three building blocks of a ViewModel: commands, state and dependencies.
* [Widgets & Sub-Components](Widgets-and-Sub-Components) — Every standard widget with its fields, features, commands, inline images and table column definitions.
* [Row-Based & Tree Widgets](Row-and-Tree-Widgets) — Row handle kinds (index, logical string handle, first label column) and tree row level kinds (depth, parent row handle).
* [Commands & Operations](Commands-and-Operations) — Widget commands, the Load command, generic commands and the `IOperation` abstraction they share with dependency operations.
* [Dependencies & View Callbacks](Dependencies-and-View-Callbacks) — Dependency definitions, operations, registries, references, inline dependency sections and callbacks into the view.
* [Type System](Type-System) — Built-in primitive and collection types, record types and enums for everything a widget does not cover.
* [Name Bindings](Name-Bindings) — Custom type names, namespaces, field names and file names for generated code.
* [Traceability Links](Traceability-Links) — Linking ViewModels, suites and scenarios to requirement IDs and URLs.

### Writing Test Scenarios
* **[ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL)** — Test suites, scenarios, Given / When / Then, free text, automatic *And* chaining and chunking.
* [Given: Test Contexts](Test-Contexts-Given) — XML, simple string, empty and data path contexts, context references and dependency stubs.
* [When: Test Actions](Test-Actions-When) — Widget command actions, parameterized command calls, dependency operation calls and row-based actions.
* [Then: Assertions](Test-Assertions-Then) — Widget assertions and check values, row and cell checks, and verification of dependency calls.
* [Pattern Language](Pattern-Language) — Patterns for asserting typed fields, records and collections.
* [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios) — Scenario data tables and the multi-line string, XML and JSON generation modes.
* [Coverage Analysis](Coverage-Analysis) — Which widgets, features and commands of a ViewModel the scenarios exercise.

### Generation & Build
* [Generation Config](Generation-Config) — Every generation switch, its default and its effect on the generated code.
* [Devkits & Generation Plans](Devkits-and-GenPlans) — Which devkit to import, plugin assembly and the five ViMoTest generation plans (`ViMoTestGenPlanMain`, `ViMoTestToAlfiGenPlan`, `ViMoTestToJavaGenPlan`, `ViMoTestToCppGenPlan`, `ViMoTestToCsGenPlan`).
* [Architecture & Generation Pipeline](Architecture-and-Generation-Pipeline) — Modules and the path from a scenario to target code.
* [Build & Headless Generation](Build-and-Headless-Generation) — Build model, Gradle tasks, generation outside the IDE and CI.
* [Integrating Generated Code](Integrating-Generated-Code) — Wiring the generated Java, C++ and C# files into your own build.

### Extending ViMoTest
* [Widget Meta-DSL](Widget-Meta-DSL) — Defining widgets, features, commands and sub-components, and what is generated from a definition versus maintained by hand.
* [Extension Points](Extension-Points) — The interfaces to implement for custom actions, assertions, contexts, commands and dependencies.
* [Language Tests & Widget Checker](Language-Tests-and-Widget-Checker) — The MPS test suite of the languages and the consistency checker for widget definitions.

### Tooling
* [MPS MCP Server](MPS-MCP-Server) — Reading and checking ViMoTest models from an AI assistant through the MCP server built into MPS.
* [Editor Usability & Checks](Editor-Usability-and-Checks) — Intentions, refactorings, completion scopes and the checks the editor reports.

### Reference
* [Metamodel Quick Index](Metamodel-Quick-Index) — Flat lookup table of every concept, interface, enum, alias and supertype, plus the standard widget catalog.
* [ViewModel DSL (`de.vimotest.viewmodel`)](API-Reference-ViewModel)
* [Test Scenario DSL (`de.vimotest.viewmodel.testing`)](API-Reference-Testing)
* [Types & Preprocessing (`de.vimotest.types`)](API-Reference-Types) — also covers `de.vimotest.generation.preprocessing`.
* [Widgets & Meta-DSL (`de.vimotest.widgetdsl`)](API-Reference-Widgets) — also covers the widget catalog and `de.vimotest.mpswidgets`.
* [Coverage DSL (`de.vimotest.coverage`)](API-Reference-Coverage)
* [Known Issues](Known-Issues) — Current limitations of the generators and tooling.
