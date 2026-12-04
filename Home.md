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

#### 1. Metamodel & API Reference
* **[Metamodel Quick Index](Metamodel-Quick-Index)** — Flat lookup table of every concept, interface, enum, alias, and supertype across all 7 languages plus the standard widget catalog.
* **[ViewModel DSL (`de.vimotest.viewmodel`)](API-Reference-ViewModel)** — Design intent, MVVM & Controller separation, `GenerationConfig`, dependency injection, all 92 concepts/interfaces, 2 enums, constraints, typesystem rules, and ALFI lowering.
* **[Types & Preprocessing (`de.vimotest.types` & `de.vimotest.generation.preprocessing`)](API-Reference-Types)** — All 35 concepts/interfaces and 1 enum, custom type/file/namespace bindings, ALFI/Java/C++/C# type mappings, and data-driven preprocessing.
* **[ViewModel Testing DSL (`de.vimotest.viewmodel.testing`)](API-Reference-Testing)** — BDD Given-When-Then specs, `TestEnvironment` bridge, all 97 concepts/interfaces and 1 enum, contexts, command actions, widget/field/dependency assertions, intentions, and test generation.
* **[Widgets & MPS Widgets (`de.vimotest.widgetdsl`, `widgets`, `de.vimotest.mpswidgets`)](API-Reference-Widgets)** — Widget meta-DSL, full catalog of all 10 standard widgets + 3 subcomponents + 13 features + 6 commands, and Swing/AWT runtime editor cells.
* **[Coverage DSL (`de.vimotest.coverage`)](API-Reference-Coverage)** — ViewModel test coverage analysis, VLLC metric, all 6 concepts, and MPS UI plugin integration.

#### 2. Conceptual Overviews, Pipeline & Tooling
* [ViMoTest Architecture](ViMoTest-Architecture) & [Architecture and Generation Pipeline](Architecture-and-Generation-Pipeline)
* [Devkits and Generation Plans](Devkits-and-GenPlans) — All 7 devkits and 5 generation plans (`main`, `vimotestToAlfi`, `vimotestToJava`, `vimotestToCpp`, `vimotestToCs`).
* [ViMoTest Workflow](ViMoTest-Workflow) & [JetBrains MPS Platform](https://github.com/vimotest/mps-vimotest/wiki/ViMoTest-Tool-Platform:-JetBrains-MPS)
* Introductory guides: [ViewModel Description DSL](ViewModel-Description-DSL) & [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL)

#### 3. Samples & Examples
* **[Samples & Examples Overview](Samples-and-Examples)**
* **[Task Manager Sample](Sample-TaskManager)** (`mps-vimotest-samples`: `TaskListViewModel`, 3 test suites, JavaFX desktop app integration)
* **[Sandbox, LoginView & Generation Configs](Sample-Sandbox-and-GenConfigs)** — login scenarios, widgets, commands, contexts, dependencies and four worked generation configuration examples.
