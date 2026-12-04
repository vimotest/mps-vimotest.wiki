### Welcome to the ViMoTest Wiki!

This repository hosts the implementation of **ViMoTest**, a novel and robust approach for automated testing that combines Behavior-driven Development (BDD), ViewModels, and Projectional Languages to make GUI testing faster, framework-independent, and more maintainable.

<img src="https://github.com/user-attachments/assets/abbd4a3f-937a-42a4-9a46-3cd9ac17fda2" width=50% height=50%>

ViMoTest is designed to address common challenges in GUI-based testing, such as fragility and dependency on specific UI frameworks. By leveraging a unique combination of methodologies, ViMoTest ensures tests are **executable specifications**, focusing on **robustness**, **speed**, and **clarity**.

> **Complete Self-Contained Metamodel Reference:** This wiki documents **all 7 ViMoTest MPS languages (238 concepts & interfaces, 4 enumerations)**, all **10 standard widgets**, all **7 devkits & 5 generation plans**, and all **samples**, so humans and AI coding agents can study and work with ViMoTest without needing a running JetBrains MPS instance or MPS MCP server. Start with the **[Metamodel Quick Index](Metamodel-Quick-Index)** or jump to any language reference below.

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
```

---

### Documentation Map

#### 1. Metamodel & API Reference (MPS-MCP-Free)
* **[Metamodel Quick Index](Metamodel-Quick-Index)** — Flat lookup table of every concept, interface, enum, alias, and supertype across all 7 languages plus the standard widget catalog.
* **[ViewModel DSL (`de.vimotest.viewmodel`)](API-Reference-ViewModel)** — Design intent, MVVM & Controller separation, `GenerationConfig`, dependency injection, all 92 concepts/interfaces, 2 enums, constraints, typesystem rules, and ALFI lowering.
* **[Types & Preprocessing (`de.vimotest.types` & `de.vimotest.generation.preprocessing`)](API-Reference-Types)** — All 35 concepts/interfaces and 1 enum, custom type/file/namespace bindings, ALFI/Java/C++/C# type mappings, and data-driven preprocessing.
* **[ViewModel Testing DSL (`de.vimotest.viewmodel.testing`)](API-Reference-Testing)** — BDD Given-When-Then specs, `TestEnvironment` bridge, all 97 concepts/interfaces and 1 enum, contexts, command actions, widget/field/dependency assertions, intentions, and test generation.
* **[Widgets & MPS Widgets (`de.vimotest.widgetdsl`, `widgets`, `de.vimotest.mpswidgets`)](API-Reference-Widgets)** — Widget meta-DSL, full catalog of all 10 standard widgets + 3 subcomponents + 13 features + 6 commands, and Swing/AWT runtime editor cells.
* **[Coverage DSL (`de.vimotest.coverage`)](API-Reference-Coverage)** — ViewModel test coverage analysis, VLLC metric, all 6 concepts, and MPS UI plugin integration.

#### 2. Conceptual Overviews, Pipeline & Tooling
* [ViMoTest Architecture](ViMoTest-Architecture) & [Architecture and Generation Pipeline](Architecture-and-Generation-Pipeline)
* [Devkits and Generation Plans](Devkits-and-GenPlans) — All 7 devkits and 5 generation plans (`main`, `vimotestToAlfi`, `vimotestToJava`, `vimotestToCpp`, `vimotestToCs`).
* [ViMoTest Workflow](ViMoTest-Workflow) & [JetBrains MPS Platform](ViMoTest-Tool-Platform:-JetBrains-MPS)
* Introductory guides: [ViewModel Description DSL](ViewModel-Description-DSL) & [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL)

#### 3. Samples & Examples
* **[Samples & Examples Overview](Samples-and-Examples)**
* **[Task Manager Sample](Sample-TaskManager)** (`mps-vimotest-samples`: `TaskListViewModel`, 3 test suites, JavaFX desktop app integration)
* **[Sandbox, LoginView & Generation Configs](Sample-Sandbox-and-GenConfigs)** (`de.vimotest.sandbox`: `LoginView`, full widget/command/context/dependency matrix, and all 4 `GenerationConfig` modes)
