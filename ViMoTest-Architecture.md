![image](https://github.com/user-attachments/assets/f418aa76-8be1-445e-a27b-91cdce53f472)

The architecture of ViMoTest is built upon the JetBrains MPS language workbench, which enables the creation of projectional, structured-code DSLs. MPS avoids traditional parsing by projecting the abstract syntax tree, offering notational freedom for defining logical GUI widgets and ViewModel interactions. Additionally, MPS supports language composition, allowing the seamless integration of custom DSLs into test scenarios for enhanced flexibility.

The ViMoTest architecture consists of three primary components:

## 1. ViewModel Description DSL (A)

This DSL is designed to define the API of the ViewModel, shaping the SUT (System Under Test) for test scenarios. It encompasses the following aspects:

* View Widgets: Logical abstractions of GUI components, independent of specific frameworks, e.g., CheckBox Widget, Label Widget, or Table Widget.
* Widget features describe state such as visibility, text or table rows. A checkbox supports `Checked` by default. Authors can enable optional features and use the editor intention to override inherent feature support. [ViewModel intentions](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.intentions.mps#L1238)
* View Commands: Supported user interactions, like Check Command, Fill Text Command, or Select Row Command. Alongside widget-specific commands, Generic Commands can be custom-defined with unique parameters.
* Dependencies: External collaborators declared via `IReferenceableDependency`, covering `StandardDependency` (custom application dependencies), `ViewCallbackDependency` (callbacks to a view interface), and other `ViewModel`s (e.g., in master-detail designs).

## 2. ViewModel Test Scenario DSL (B)

This DSL allows the specification of test scenarios for ViewModels based on three key elements:

* Context (Given): Describes initial test data or states. Supports various formats like tabular data, JSON, or XML. Custom sub-DSLs can be integrated via MPS’s language composition for domain-specific needs.
* Command Actions (When): Represents the execution of ViewModel commands with concrete parameter values, such as checking a checkbox or filling text. Structural commands like Select Row allow control over ViewModel states.
* Asserts (Then): Defines expectations for the ViewModel state. Test developers can specify checks like Enabled, Text, or Rows. To enhance focus, irrelevant data can be ignored, ensuring concise test scenarios.

## 3. ViMoTest to ALFI Transformation Rules (C)

This component bridges ViMoTest DSLs and target programming languages using ALFI (UML ALF as an Intermediate Language). Key features include:

* An intermediate level to decouple ViMoTest-specific transformations from target-specific rules.
* Current support for Java, C#, and C++ transformations via ALFI.
* A continuous integration pipeline ensures the generated Java, C#, and C++ code is compilable for various ViewModel descriptions and scenarios.

***
ViMoTest leverages the flexibility and extensibility of MPS to facilitate robust, framework-independent GUI testing through ViewModels while maintaining adaptability for diverse domains and languages.
