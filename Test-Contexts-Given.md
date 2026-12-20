# Test Contexts (Given)

A **Given** clause describes the state the system under test starts from. In ViMoTest the scenario does not construct that state itself: each context is passed to a setter of the generated **Test Environment**, which your implementation interprets (for example by parsing the XML into a model, reading a resource path or preparing a dependency). This page describes the built-in contexts of `de.vimotest.viewmodel.testing`, their editor syntax and properties, and the exact setter signatures they produce in Java, C++ and C#.

## Overview

All contexts implement the interface `ITestScenarioContext` (virtual package `test.context`) and sit inside a `GivenDescriptionWithContext` wrapper ([scenario structure](ViewModel-Test-Scenario-DSL#given-when-and-then-parts)).

| Context (alias) | Concept | Editor syntax | Setter on the Test Environment | Argument |
|---|---|---|---|---|
| **empty context** | `EmptyContext` | `empty context` | `SetEmptyContext()` declared, **never called** | – |
| **simple string context** | `SimpleStringContext` | `[name =] <text>` | `SetSimpleStringContext(String stringValue)` | field holding the text |
| **data context path** | `DataPathContext` | `[name =] path: <path>` | `SetDataPathContext(String contextPath)` | string literal |
| **xml element context** | `XmlElementContext` | `[name =] <xml element>` | `SetXmlElementContext(String xml)` | field holding the XML |
| **xml file context**, inline | `XmlFileContext` (`generateAsFile = false`) | `xml file context` / `xml <name>.xml` / document | `SetXmlFileContext(String xmlFileContent)` | field holding the XML |
| **xml file context**, as file | `XmlFileContext` (`generateAsFile = true`) | same | `SetXmlExternalFileContext(String xmlFileName)` | file name literal; the file is generated |
| **data table context** | `DataTableContext` | `[name =]` table | `SetDataTableString` / `SetDataTableJson` / `SetDataTableXml` | field holding the serialized table |
| **context ref** | `ContextReference` | `ref <name> = <referenced context>` | setter of the referenced context | as for the referenced context |
| **dependency stub** | `DependencyStubContext` | `stub dependency operation <Dep>.<Op> → <result> := <value>` | `SetDependencyStubContext()` | none |

Rules that apply to every context:

- **Setter name.** `Set` + the *effective test context type name*. That is `customTestContextTypeName` if set, otherwise the context's `getTestContextType()`, which defaults to the concept name (`SimpleStringContext`, …) and is overridden by `XmlFileContext` (`XmlExternalFileContext` when generated as a file) and `DataTableContext` (`DataTableString`, `DataTableXml`, `DataTableJson`).
- **One setter per type.** The Test Environment declares one abstract setter per distinct effective type name used by any suite of the same ViewModel in the model. Two contexts with the same type share the setter.
- **Custom setter name.** `customTestContextTypeName` (Inspector: **custom test context name**) lets you split one context kind into several setters with domain names. The sandbox `DataTableContext_ViewTests` uses `IdAndName` and gets `SetIdAndName(String multiLineString)` next to `SetDataTableString`.
- **Order.** Given helpers run before `BuildSut()`, in the order of the Given clauses; several Given clauses are joined with `and`.

## Naming a context

Contexts that show a `name =` prefix (simple string, path, XML element, data table) have an optional `name` (from `INamedConcept`). The name cell is hidden while the name is empty; add it with the intention **Add Explicit Context Name** (sets the name to `name`) or in the Inspector (**context name**).

The **effective context name** is the explicit name, or else a name derived from the content (`representContentAsString()`, special characters replaced by `_`). It is used for the Given helper (`given_<name>`), for the generated field holding the content and for the long test case name.

| Context | Implicit name derived from | Sandbox example → helper |
|---|---|---|
| Simple string | the text | `Alice, Bob, Charlie` → `given_Alice_Bob_Charlie` |
| Data path | `"path: " + path` | `path: resource:/elements/myelement` → `given_path_resource_elements_myelement` |
| XML element | element and child names (closing tags removed) | `<MyXML><Inner/></MyXML>` → `given_MyXML_Inner` |
| Data table | `<header>: <cell>` pairs of all rows | `id 0 / name A` → `given_id_0_name_A` |
| XML file | always the XML file's name (`name` is derived from `xmlFile.name`) | `XmlFile_ExternalFile` |
| Context reference | the referenced context's effective name | `baseContext` |
| Dependency stub | falls back to the concept name | `given_DependencyStubContext` |

Explicit names must be unique within a scenario (checker warning "TestContext names have to be unique inside scenario"; Empty Context and Context Reference are exempt).

## Empty Context

**empty context** (`EmptyContext`, `test.context.other`) states explicitly that the scenario starts from the default state. It has no content.

```
scenario: Load View on empty context

  given empty context
```

Generated (LoginView, Java): the helper is empty; the Test Environment still declares `SetEmptyContext()`, which you must implement (typically empty) but which is never called.

```java
public void given_empty_context() {
}
```

An empty context differs from **no context**: if the Given list is empty, the editor shows `given no context` and the test case has no Given call at all (sandbox `ViewDependencyViewModelTests`, scenario "View Dependency Call (no parameters, no results)").

## Simple String Context

![The Given clause supplies Alice, Bob, Charlie as one string.](https://github.com/user-attachments/assets/000fb0f2-228e-48cb-b09d-29e1d976da10)

**simple string context** (`SimpleStringContext`) passes plain text. The child `value : SingleOrMultiLineString` holds a single-line or multi-line string (switch in the Inspector). The legacy property `old_value` is deprecated.

Sandbox `StringContext_ViewTests`:

```
scenario: SimpleStringContext

  given alice_bob_charlie = Alice, Bob, Charlie

scenario: SimpleStringContext (implicit name)

  given Alice, Bob, Charlie
```

Generated: one field per context and a Given helper.

```java
private String alice_bob_charlie = "Alice, Bob, Charlie";
public void given_alice_bob_charlie() {
  this.testEnvironment.SetSimpleStringContext(this.alice_bob_charlie);
}
```

```cpp
std::string alice_bob_charlie = std::string("Alice, Bob, Charlie");
```

```csharp
public abstract void SetSimpleStringContext(string stringValue);   // StringContext_ViewModelTestEnvironment
```

A multi-line value is emitted as a multi-line string literal.

## Data Path Context

**data context path** (`DataPathContext`) passes a path or resource locator as a string. Property: `path`. The string is passed as a literal; no field is generated.

Sandbox `DataPathContext_ViewTests`:

```
scenario: Data Path Context

  given my element = path: resource:/elements/myelement
```

```java
public void given_my_element() {
  this.testEnvironment.SetDataPathContext("resource:/elements/myelement");
}
```

```cpp
virtual void SetDataPathContext(std::string contextPath) = 0;   // DataPathContext_ViewModelTestEnvironment.h
```

The Test Environment decides what the path means (file, classpath resource, database key, …).

## XML Contexts

Two concepts in virtual package `test.context.xml` embed XML from the MPS XML language (`jetbrains.mps.core.xml`).

### XML Element Context (inline)

**xml element context** (`XmlElementContext`, child `xmlElement : XmlElement`) holds a single XML element that is edited directly in the scenario. The serialized element is stored in a field and passed as a string. Use it for small, scenario-specific data.

Sandbox `LoginViewModelTests`:

```
given prefilledValues = <Prefs>
                          <User>Ada</User>
                          <Pw>Lovelace1</Pw>
                        </Prefs>
```

```java
private String prefilledValues = "<Prefs>  \n  <User>Ada</User>\n  <Pw>Lovelace1</Pw>\n</Prefs>";
public void given_prefilledValues() {
  this.testEnvironment.SetXmlElementContext(this.prefilledValues);
}
```

```cpp
std::string prefilledValues = R"(<Prefs>
  <User>Ada</User>
  <Pw>Lovelace1</Pw>
</Prefs>)";
```

### XML File Context (inline content or separate file)

![The Given clause names XmlFile_ExternalFile.xml and shows its MyExternalXML root and Inner child.](https://github.com/user-attachments/assets/79af335f-f752-40ae-8bc0-fa79ccc88050)

**xml file context** (`XmlFileContext`, child `xmlFile : XmlFile`) holds a complete XML document with a file name (and optional prolog). Its `name` is always the XML file's name. Inspector properties:

| Property | Meaning |
|---|---|
| `generateAsFile` (**generate as file**) | `false`: the document is passed inline as a string, like an element context. `true`: the generator writes the document to a separate file and passes only the file name. |
| `virtualPackageOfFile` (**virtual package**) | Virtual package for the generated file root; empty = the suite's virtual package. |
| `customTestContextTypeName` | Custom setter name, as for all contexts. |

Only the **file** variant creates a file. The file name is `<xmlFile.name>.<fileExtension>` (`xml` if the XML file has no extension). The setter receives the bare file name, so your Test Environment must know where generated files are deployed.

Sandbox `XmlFileContext_ViewTests`:

```
scenario: XmlFile_NoExternalFile

  given xml file context
        xml XmlFile_NoExternalFile.xml

        <no prolog>
        <MyXML>
          <Inner></Inner>
        </MyXML>

scenario: XmlFile_ExternalFile          (generate as file = true)

  given xml file context
        xml XmlFile_ExternalFile.xml

        <no prolog>
        <MyExternalXML>
          <Inner></Inner>
        </MyExternalXML>
```

Generated Java:

```java
private String XmlFile_NoExternalFile = "<MyXML>  \n  <Inner></Inner>\n</MyXML>";
public void given_XmlFile_NoExternalFile() {
  this.testEnvironment.SetXmlFileContext(this.XmlFile_NoExternalFile);
}
public void given_XmlFile_ExternalFile() {
  this.testEnvironment.SetXmlExternalFileContext("XmlFile_ExternalFile.xml");
}
```

```java
public abstract class XmlFileContext_ViewModelTestEnvironment {
  public abstract void Init();
  public abstract void SetXmlFileContext(String xmlFileContent);
  public abstract void SetXmlExternalFileContext(String xmlFileName);
  public abstract XmlFileContext_ViewModel BuildSut();
}
```

The external document is generated as `source_gen/de/vimotest/sandbox/XmlFile_ExternalFile.xml`.

## Data Table Context

![The Given clause supplies a table with columns id and name and one row containing 0 and A.](https://github.com/user-attachments/assets/e6fd6f50-863f-47a3-b352-ffbad3610d67)

**data table context** (`DataTableContext`, `test.context.datatable`) passes a whole table (header row plus rows) as **one** fixture string. Its Inspector property `generationMode` (**generation to**) selects the serialization: multi-line pipe table (`SetDataTableString`), JSON (`SetDataTableJson`) or XML (`SetDataTableXml`). It is the Given-side counterpart of the scenario example table, which instead multiplies the scenario per row. Syntax, serialization formats, checks and intentions are described in [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios#3-data-table-context-a-whole-table-as-one-given).

## Context Reference

![One scenario defines a context named base. A second scenario references it.](https://github.com/user-attachments/assets/4e544cfe-2448-4cad-9cb1-b7d77ec26f82)

**context ref** (`ContextReference`, short description "reference a context to reuse") reuses a context defined in another scenario instead of copying it. Reference: `ref : ITestScenarioContext [1]`.

- **Scope:** every context in any suite **of the same model** that targets **the same ViewModel**, except other context references. The completion lists them by name and shows the scenario (and, for another suite, a shortened suite prefix) as description; give the target an explicit name.
- **Editor:** `ref <name> =` followed by the referenced context rendered read-only.
- **Behavior:** type, setter and effective name are those of the referenced context.
- **Generation:** a reference within the same suite uses the target's field. For a target in another suite, a pre-processing script (`script_resolveCrossSuiteContextReferences`) copies the target into the consuming suite once and redirects all references in that suite to the copy, so the generated test class contains its own field.

Sandbox `ContextReference_ViewTests` and `ContextReference_ViewTests_OtherSuite`:

```
feature test suite ContextReference_ViewTests for viewmodel ContextReference_ViewModel {
  scenario: String Context
    given baseContext = My Context
  scenario: Context Reference
    given ref baseContext = My Context
}

feature test suite ContextReference_ViewTests_OtherSuite for viewmodel ContextReference_ViewModel {
  scenario: 1st Context Reference from other suite
    given ref baseContext = My Context
  scenario: 2nd Context Reference from other suite
    given ref baseContext = My Context
}
```

Generated for the second suite (`ContextReference_ViewModel_ContextReference_ViewTests_OtherSuite_Tests_Test.java`): one field, two helpers calling the same setter.

```java
private String baseContext = "My Context";
public void given_baseContext() {
  this.testEnvironment.SetSimpleStringContext(this.baseContext);
}
public void given_baseContext_1() {
  this.testEnvironment.SetSimpleStringContext(this.baseContext);
}
```

A reference to a data table context is rendered with the table in a frame (sandbox `DataTableContext_ViewTests_Naming`):

```
given ref ⎡ data = id name  |⎤
          ⎣        0  A      ⎦
```

## Dependency Stub Context and Stub Values

**dependency stub** (`DependencyStubContext`, `test.context.dependencies`) describes which values an operation of a ViewModel dependency shall return during the test. It is the Given-side counterpart of the When action **call dependency operation** and the Then assertion **verify call**. Dependencies, operations and results are defined in the ViewModel ([Dependencies and View Callbacks](Dependencies-and-View-Callbacks)).

| Feature | Kind | Meaning |
|---|---|---|
| `targetDependency` | reference → `IReferenceableDependency` | A dependency of the suite's ViewModel that has at least one operation with results. |
| `targetOperation` | reference → `IOperation` | An operation of that dependency that defines results. |
| `stubValues` | children → **stub values** (`DependencyStubValues`) 0..n | One entry per stubbed result. |
| `customTestContextTypeName` | property | Custom setter name. |

**stub values** (`DependencyStubValues`) binds `result → OperationResult` of the target operation to `value : Expression` (an ALFI literal). Editor: `<result> := <value>`.

The completion offers **dependency stub** only if the suite's ViewModel has at least one dependency operation with results.

Sandbox `ViewDependencyViewModelTests`, scenario "View Dependency With Result":

```
given stub dependency operation ViewDependencyView.AskForEnum → _operationResult := "enumvalue"

   when call dependency ViewDependencyView.ConfirmDeletion
```

Generated (Java; C++ and C# are equivalent):

```java
public void given_DependencyStubContext() {
  this.testEnvironment.SetDependencyStubContext();
}
```

```java
public abstract class ViewDependencyViewModelTestEnvironment {
  public abstract void Init();
  public abstract void SetDependencyStubContext();
  public abstract ViewDependencyViewModel BuildSut();
  public abstract ViewDependencyView getViewDependencyView();
}
```

**Limitation:** the setter is parameterless and the stub values are **not** emitted into the generated code for any target. The modeled values document the intended stub; the Test Environment implementation must configure the dependency (for example the object returned by `getViewDependencyView()`) accordingly. Use `customTestContextTypeName` to get a distinct setter per stubbed situation, since all dependency stubs otherwise share `SetDependencyStubContext()`.

## See also

- [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL) (structure, Test Environment, naming)
- [Test Actions (When)](Test-Actions-When) · [Test Assertions (Then)](Test-Assertions-Then)
- [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios) · [Dependencies and View Callbacks](Dependencies-and-View-Callbacks)
- [Extension Points](Extension-Points#custom-given-context) (writing your own context) · [Testing API](API-Reference-Testing#32-given--contexts--dependency-stubs-testcontext)
