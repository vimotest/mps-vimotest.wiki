# Glossary

Short definitions of the ViMoTest terms and the JetBrains MPS terms used throughout this wiki, for readers who meet a word they do not know. Each entry links to the page that explains it; entries marked *(MPS)* are general MPS terms.

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [F](#f) · [G](#g) · [I](#i) · [L](#l) · [M](#m) · [N](#n) · [P](#p) · [R](#r) · [S](#s) · [T](#t) · [V](#v) · [W](#w)

## A

**Action** — A step in the When part of a scenario that invokes a command, for example `fill text Username User` or `click Login`; dependency operations can be called the same way. → [Test Actions (When)](Test-Actions-When)

**ALF / ALFI** — ALFI is the intermediate language, based on the UML Action Language for Foundational UML (ALF), into which ViMoTest translates ViewModels and test suites; its backends then produce Java, C++ and C#. It is provided by the separate `alfi` plugin, and the sandbox also emits ALF text files for inspection. → [Architecture and Generation Pipeline](Architecture-and-Generation-Pipeline)

**Assertion** — A statement in the Then part of a scenario: a widget assertion with check values, a field assertion with a pattern, or the verification of a dependency call. → [Test Assertions (Then)](Test-Assertions-Then)

## B

**`BuildSut()`** — The Test Environment method that returns the ViewModel under test (the *system under test*); the generated tests call it after the Given contexts are set. → [The Test Environment](ViewModel-Test-Scenario-DSL#the-test-environment)

## C

**Check value** — One expected property inside a widget assertion, tied to one widget feature, for example `shows text 'User'` or `is enabled`. → [Feature-based check values](Test-Assertions-Then#feature-based-check-values)

**Chunking** — One Given part followed by several When/Then groups in one scenario; each group becomes its own test case. → [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL#chunking-one-given-several-whenthen-groups)

**Command** — Something a user or the system can invoke on a ViewModel: a widget command (click, check, fill text, select entry, select row), the `load view model` command or a generic command. Each becomes a method of the generated ViewModel, such as `loginButtonClicked()`. → [Commands and Operations](Commands-and-Operations)

**Concept** *(MPS)* — A language element, comparable to a grammar rule or a class, for example `ViewModel` or `FillTextCommandAction`. In the editor you see its alias (`viewmodel`, `fill text`). → [Metamodel Quick Index](Metamodel-Quick-Index)

**Coverage** — A report that shows which widgets, features and commands of a ViewModel the scenarios exercise; it is computed on demand in MPS and does not affect generated code. → [Coverage Analysis](Coverage-Analysis)

## D

**Data path context** — A Given context that passes a path or resource locator as a string to the Test Environment (`SetDataPathContext`). → [Test Contexts (Given)](Test-Contexts-Given#data-path-context)

**Data table** — Tabular test data. A *scenario data table* (examples table) runs one scenario once per row; a *data table context* passes a whole table as one Given context. → [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios)

**Dependency** — A collaborator of the ViewModel, such as a service or another ViewModel, modeled as an interface with typed operations; tests can stub its results and verify its calls. → [Dependencies and View Callbacks](Dependencies-and-View-Callbacks)

**Dependency registry** — A root that defines dependencies once, so that several ViewModels can refer to them with `ref`. → [Dependencies and View Callbacks](Dependencies-and-View-Callbacks#dependency-registry-and-references)

**Devkit** *(MPS)* — A bundle of languages and a default generation plan that a model imports as one unit. ViMoTest ships `de.vimotest.java.devkit`, `.cpp.devkit`, `.cs.devkit`, `.all.devkit` and `.core.devkit`. → [Devkits and Generation Plans](Devkits-and-GenPlans#which-devkit-should-i-import)

## F

**Feature** — A piece of observable widget state, such as text, enabled, visibility, checked or rows. Only supported features are generated and can be asserted; the editor marks them with letters under the widget. → [Widgets and Sub-Components](Widgets-and-Sub-Components#widgets-features-and-commands)

**Feature test suite** — The root that holds the scenarios for one ViewModel (`feature test suite LoginViewModelTests for viewmodel LoginViewModel`); it generates one test class per target. → [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL)

## G

**Generation config** — A root with eight switches that change the shape of the generated code for all ViewModels and suites of its model, such as *generate abstract ViewModel* or *generate short testcase names*. → [Generation Config](Generation-Config)

**Generation plan** *(MPS)* — The ordered list of generator steps that *Make* runs for a model. ViMoTest's plans (`ViMoTestGenPlanMain`, `ViMoTestToJavaGenPlan`, …) come from the devkit or the solution's generator facet. → [Devkits and Generation Plans](Devkits-and-GenPlans#how-a-plan-is-attached-to-a-model)

**Given / When / Then** — The three parts of a scenario: the starting context, the actions, and the expected outcome. → [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL#given-when-and-then-parts)

## I

**Inspector** *(MPS)* — A tool window that shows additional properties of the selected node, for example the supported features of a widget. → [JetBrains MPS Platform](JetBrains-MPS-Platform#inspector)

**Intention** *(MPS)* — A context action offered with Alt+Enter, for example *Create test for view model*. → [Editor Usability and Checks](Editor-Usability-and-Checks#2-intention-catalog)

## L

**Language** *(MPS)* — A DSL defined in MPS. ViMoTest's main languages are `de.vimotest.viewmodel`, `de.vimotest.viewmodel.testing` and `de.vimotest.types`. → [JetBrains MPS Platform](JetBrains-MPS-Platform#projects-solutions-models-and-roots)

**Load command** — The ViewModel-level command `load view model command LoadViewModel` that every new ViewModel starts with; it generates `loadViewModel()`. → [Commands and Operations](Commands-and-Operations#load-command)

## M

**Meta-DSL** — The Widget Meta-DSL (`de.vimotest.widgetdsl`), in which language developers declare the available widgets, features, commands and sub-components. → [Widget Meta-DSL](Widget-Meta-DSL)

**Model** *(MPS)* — A unit of a solution that contains roots. Its name is part of the generated Java package and the `source_gen` path. → [JetBrains MPS Platform](JetBrains-MPS-Platform#projects-solutions-models-and-roots)

**Model checker** *(MPS)* — The continuous analysis that marks errors and warnings in the editor and offers quick fixes. → [Editor Usability and Checks](Editor-Usability-and-Checks#6-model-checks-and-quick-fixes)

## N

**Name binding** — An annotation that overrides a generated name: type name, file name, property or getter name, or operation name. → [Name Bindings](Name-Bindings)

**Node attribute** *(MPS)* — Extra information attached to a node without changing its concept; ViMoTest's name bindings are node attributes, rendered as `@customTypeName '…'` above the node. → [Name Bindings](Name-Bindings#3-node-attributes)

## P

**Pattern** — The expected value of a typed field in a field assertion: a literal, a list of item patterns or a record of field patterns. → [Pattern Language](Pattern-Language)

**Preprocessing** — The first generation step: it drops ignored suites and expands scenarios with example tables into concrete scenarios. → [Architecture and Generation Pipeline](Architecture-and-Generation-Pipeline)

**Projectional editor** *(MPS)* — An editor that renders the model directly as text, tables or graphical cells instead of parsing a text file. → [JetBrains MPS Platform](JetBrains-MPS-Platform#projectional-editor)

## R

**Record type** — A user-defined structured type with named fields, used for typed ViewModel state that no widget covers. → [Type System](Type-System#record-types)

**Root** *(MPS)* — A top-level node with its own editor, such as a `viewmodel`, a `feature test suite` or a `generation config`. → [JetBrains MPS Platform](JetBrains-MPS-Platform#projects-solutions-models-and-roots)

**Row handle** — How a test addresses a row of a list, table or tree: by index, by a logical string handle or by the first label column. → [Row and Tree Widgets](Row-and-Tree-Widgets#row-handle-kind)

## S

**Scenario** — One specification example in a feature test suite, with a Given part and one or more When/Then groups. → [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL#test-scenario-viewmodeltestscenario)

**Solution** *(MPS)* — A module that contains models of your own, for example `de.vimotest.sandbox`; its generated code goes to its `source_gen` folder. → [JetBrains MPS Platform](JetBrains-MPS-Platform#projects-solutions-models-and-roots)

**`source_gen`** *(MPS)* — The folder of a solution into which *Make* writes the generated files; it is overwritten on every make. → [Getting Started](Getting-Started#7-make-and-find-the-generated-code)

**Spy** — A generated wrapper that records the calls to a dependency, so that a Then part can verify them (`verify called`). → [Dependencies and View Callbacks](Dependencies-and-View-Callbacks#call-tracking-spies)

**Sub-component** — A widget that only exists inside another widget, such as a radio button in a radio button group or a column in a table view. → [Widgets and Sub-Components](Widgets-and-Sub-Components)

## T

**Test context** — The Given part of a scenario: empty, simple string, data path, XML, data table, a reference to another context, or a dependency stub. Each kind becomes a setter of the Test Environment. → [Test Contexts (Given)](Test-Contexts-Given)

**Test Environment** — The bridge between generated tests and your application: an abstract class (generated) with context setters and `BuildSut()`, and an implementation (written by hand) that builds the real ViewModel. → [The Test Environment](ViewModel-Test-Scenario-DSL#the-test-environment)

**Traceability link** — A link from a ViewModel, suite or scenario to a requirement ID or URL. → [Traceability Links](Traceability-Links)

## V

**View callback** — A dependency through which the ViewModel calls back into its view, for example to show a dialog; the view implements it. → [Dependencies and View Callbacks](Dependencies-and-View-Callbacks#view-callbacks)

**ViewModel** — The framework-independent description of one screen: its state (widgets and typed fields), commands and dependencies. It generates a ViewModel class per target. → [ViewModel Description DSL](ViewModel-Description-DSL)

**Virtual package** *(MPS)* — A folder for roots inside a model; ViMoTest uses it as the namespace of the generated code. → [ViewModel Description DSL](ViewModel-Description-DSL#virtual-packages-and-namespaces)

## W

**Widget** — A UI control in a ViewModel's state section, such as `textbox`, `button`, `checkbox` or `table view`, with its features and commands. → [Widgets and Sub-Components](Widgets-and-Sub-Components)

## See also

- [Getting Started](Getting-Started) · [ViMoTest Workflow](ViMoTest-Workflow) · [JetBrains MPS Platform](JetBrains-MPS-Platform)
- [Metamodel Quick Index](Metamodel-Quick-Index): every concept with its alias
