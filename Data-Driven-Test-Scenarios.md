# Data-Driven Test Scenarios

ViMoTest offers two independent ways to put tabular data into a test scenario. A **Scenario Data Table** (`ScenarioDataTable`) turns one scenario into a family of scenarios: every table row becomes its own scenario, and `{{ placeholders }}` in Given, When and Then are filled from that row before code generation. A **Data Table Context** (`DataTableContext`) is a Given clause that hands one whole table to the Test Environment as a single string, serialized as a pipe-delimited multi-line string, XML or JSON depending on its **Data Table Generation Mode**. This page describes both, what they generate for Java, C++ and C#, and what you have to implement by hand.

All concepts live in language `de.vimotest.viewmodel.testing`, virtual packages `test.datadriven` (scenario data table, placeholders) and `test.context.datatable` (rows, data table context, shared interface).

**Contents**

- [1. Concepts at a glance](#1-concepts-at-a-glance)
- [2. Scenario Data Table: one scenario, many rows](#2-scenario-data-table-one-scenario-many-rows)
- [3. Data Table Context: a whole table as one Given](#3-data-table-context-a-whole-table-as-one-given)
- [4. Choosing between the options](#4-choosing-between-the-options)
- [5. Editing, checks and intentions](#5-editing-checks-and-intentions)
- [6. Sandbox examples](#6-sandbox-examples)
- [See also](#see-also)

## 1. Concepts at a glance

| Editor presentation | Concept | Virtual package | Role |
|---|---|---|---|
| `Example Values` table above a scenario (alias `data table`) | `ScenarioDataTable` (implements `IDataTable`) | `test.datadriven` | Child `dataTable [0..1]` of `ViewModelTestScenario`. One header row, 1..n example rows. |
| `{{ Column }}` on a value (alias `scenario example value placeholder`) | `ScenarioExamplePlaceholderAttribute` (extends `PropertyAttribute`) | `test.datadriven` | Attached to any property of a node inside the scenario; reference `exampleTableColumnHeader -> StringValue [1]` points to a header cell. |
| Given `name = <table>` (alias `data table context`) | `DataTableContext` (implements `ITestScenarioContext`, `IDataTable`) | `test.context.datatable` | Given clause; property `generationMode : DataTableGenerationMode`. |
| a table line (alias `data table row`) | `DataTableRow` | `test.context.datatable` | Child `values : StringValue [1..n]` (from `de.vimotest.types`). Used as header row and as data row by both tables. |
| — | `IDataTable` (interface) | `test.context.datatable` | Common contract `getHeadersRow()` / `getRows()`; used by the table editor model, the column check and the column/row intentions. |
| — | `DataPlaceholder` | `test.datadriven` | Empty concept without properties or children; the generators do not use it. |

Both table concepts have the same shape: `headersRow : DataTableRow [1]` and `rows : DataTableRow [1..n]`. **Every cell is a string** (`StringValue.value`). Neither table has column types, so there is no type check for cell content (see [§5](#5-editing-checks-and-intentions)).

```mermaid
classDiagram
    class IDataTable { <<interface>> getHeadersRow() getRows() }
    class ScenarioDataTable
    class DataTableContext { generationMode : DataTableGenerationMode }
    class DataTableRow
    class StringValue { value : string }
    class ScenarioExamplePlaceholderAttribute
    class ViewModelTestScenario
    IDataTable <|.. ScenarioDataTable
    IDataTable <|.. DataTableContext
    ViewModelTestScenario *-- "0..1" ScenarioDataTable : dataTable
    ScenarioDataTable *-- "1" DataTableRow : headersRow
    ScenarioDataTable *-- "1..n" DataTableRow : rows
    DataTableContext *-- "1" DataTableRow : headersRow
    DataTableContext *-- "1..n" DataTableRow : rows
    DataTableRow *-- "1..n" StringValue : values
    ScenarioExamplePlaceholderAttribute --> StringValue : exampleTableColumnHeader
```

## 2. Scenario Data Table: one scenario, many rows

### 2.1 Modeling

Add the table with the intention **Add Data Table** on a scenario (it toggles to **Remove Data Table** once a table exists). The table is rendered as `Example Values` above the scenario's Given part. Then bind values in the scenario to columns: put the cursor into a property cell (a string literal, an XML attribute value, an expected label text, ...) and run **Add {{example placeholder}} to Value of `<property>`**. The value is then rendered as `{{ <Column> }}`; code completion on the placeholder offers exactly the header cells of the enclosing scenario's table (scope of `exampleTableColumnHeader`). The same intention removes the placeholder again. It is only offered inside a scenario that has a data table, and only on a property cell.

Sandbox model `de.vimotest.sandbox`, root `DataDrivenTests` (virtual package `datadriven`), targeting `DataDrivenViewModel` (a table view `Result` with label columns `Name`, `Id`, `Description` and a load command `LoadViewModel(string name)`):

```
feature test suite DataDrivenTests for viewmodel DataDrivenViewModel  {

  Example Values

   ID       Name  Age Description
   Max_22   Max   22  Max is 22 years old
   Alice_34 Alice 34  Alice is even older
  scenario: DataDrivenTable

    given <Person name="{{ Name }}" age="{{ Age }}"></Person>

     when call command LoadViewModel("{{ Name }}")

     then Result   Name           Id        Description           ⟶ has 1 rows
                    »  {{ Name }}  {{ ID }}  {{ Description }}
  |
}
```

Six placeholders are used here: two on XML attribute values of an `XmlElementContext` (Given), one on the string argument of a `ParameterizedCommandCallAction` (When) and three on expected label texts inside a `TableViewCheck` row (Then). A column may be referenced any number of times (`Name` is used three times); nothing requires every column to be referenced.

The value stored under a placeholder (in the sandbox e.g. `42` for `age`, `Descr` for the description) is hidden by the `{{ }}` rendering and never reaches the generated code: it is always overwritten by the row value.

### 2.2 How it is generated: expansion before code generation

Data-driven scenarios are not generated as parameterized tests of the target test framework. They are **expanded in a model-to-model preprocessing step** (`de.vimotest.generation.preprocessing`, the first step of `ViMoTestToAlfiGenPlan`, which every ViMoTest plan includes; see [Devkits-and-GenPlans](Devkits-and-GenPlans)) into ordinary scenarios, which the normal testing generator then turns into ordinary test methods.

For every scenario with a `dataTable` (each scenario is processed once per generation session):

1. A **new feature test suite** is created, named `<SuiteName> <ScenarioName> DataDriven`, with the same target ViewModel and the suite's virtual package. The scenario's own attributes (e.g. traceability or naming attributes) are moved to that suite.
2. For **each row**, a new scenario named `<ScenarioName>_<cell1>_<cell2>_..._<cellN>` (all cells of the row joined by `_`) is added.
3. Each Given clause and each When/Then group of the original scenario is copied into it; in the copy, every `ScenarioExamplePlaceholderAttribute` sets its property to the row's cell at the referenced column index and is removed (`DataDrivenPlaceholderReplacer.replacePlaceholders`).
4. After the mapping, all original scenarios that have a data table are deleted, and so are suites that became empty.

```mermaid
flowchart LR
    S["DataDrivenTests<br/>scenario DataDrivenTable<br/>+ Example Values (2 rows)"] -->|preprocessing| N["suite 'DataDrivenTests DataDrivenTable DataDriven'"]
    N --> R1["scenario DataDrivenTable_Max_22_Max_22_Max is 22 years old"]
    N --> R2["scenario DataDrivenTable_Alice_34_Alice_34_Alice is even older"]
    R1 --> T1["1 test case per When/Then group"]
    R2 --> T2["1 test case per When/Then group"]
```

Consequences:

- **Number of test cases = rows × When/Then groups.** Each expanded scenario still produces one independent test case per When/Then group (see [ViewModel-Test-Scenario-DSL](ViewModel-Test-Scenario-DSL)). The sandbox scenario has 2 rows and 1 group, so 2 tests.
- **Separate test class.** The expanded scenarios land in their own class, named by the normal suite naming rule. `DataDrivenTests DataDrivenTable DataDriven` does not end in `test`/`tests`, so the class is `<ViewModel>_<Suite>_Tests`: `DataDrivenViewModel_DataDrivenTests_DataDrivenTable_DataDriven_Tests` (Java adds `_Test`). Other scenarios without a table stay in the original suite's class; in the sandbox the original suite `DataDrivenTests` contains only the data-driven scenario, so it is removed and no `DataDrivenTests` class is generated.
- **Cells are substituted as text.** Every cell is a string and is written into the property as-is. That is natural for string properties (string literals, XML text, expected texts). For a non-string property the cell text must be a valid value of that property; nothing checks this in the editor.
- **Assertions see concrete values.** Because substitution happens before generation, an assertion that references a cell is generated like a hand-written assertion with that literal value.

Generated Java (`solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/DataDrivenViewModel_DataDrivenTests_DataDrivenTable_DataDriven_Tests_Test.java`, abridged):

```java
public class DataDrivenViewModel_DataDrivenTests_DataDrivenTable_DataDriven_Tests_Test {
  private String Person_name_Max_age_22 = "<Person name=\"Max\" age=\"22\"></Person>";
  private String Person_name_Alice_age_34 = "<Person name=\"Alice\" age=\"34\"></Person>";
  @Test
  public void test_DataDrivenTable_Max_22_Max_22_Max_is_22_years_old_given_Person_name_Max_age_22_and_ITestScenarioContext_when_LoadViewModel_then_Result_has_1_rows() throws Exception {
    this.given_Person_name_Max_age_22();
    this.given_ITestScenarioContext();
    this.BuildSut();
    this.when_LoadViewModel();
    this.then_Result_has_1_rows();
  }
  @Test
  public void test_DataDrivenTable_Alice_34_Alice_34_Alice_is_even_older_given_Person_name_Alice_age_34_and_ITestScenarioContext_when_LoadViewModel_then_Result_has_1_rows() throws Exception {
    this.given_Person_name_Alice_age_34();
    this.given_ITestScenarioContext();
    this.BuildSut();
    this.when_LoadViewModel_1();
    this.then_Result_has_1_rows_1();
  }
  public void given_Person_name_Max_age_22() {
    this.testEnvironment.SetXmlElementContext(this.Person_name_Max_age_22);
  }
  public void given_ITestScenarioContext() {
    this.testEnvironment.SetITestScenarioContext();
  }
  public void when_LoadViewModel() {
    this.sut.loadViewModel("Max");
  }
  public void when_LoadViewModel_1() {
    this.sut.loadViewModel("Alice");
  }
  public void then_Result_has_1_rows() {
    List<DataDrivenViewModelResultRow> actualRows = this.sut.getResultTableRows();
    Assert.assertEquals("Expected that table view Result has 1 rows, but has " + Integer.toString(actualRows.size()), Integer.valueOf(1), Integer.valueOf(actualRows.size()));
    DataDrivenViewModelResultRow row0 = actualRows.get(1 - 1);
    Assert.assertEquals("Expected that label Name has text <" + "Max" + ">, but was <" + row0.getNameLabelText() + ">", "Max", row0.getNameLabelText());
    Assert.assertEquals("Expected that label Id has text <" + "Max_22" + ">, but was <" + row0.getIdLabelText() + ">", "Max_22", row0.getIdLabelText());
    Assert.assertEquals("Expected that label Description has text <" + "Max is 22 years old" + ">, but was <" + row0.getDescriptionLabelText() + ">", "Max is 22 years old", row0.getDescriptionLabelText());
  }
  // then_Result_has_1_rows_1() checks "Alice", "Alice_34", "Alice is even older"
}
```

Helpers with identical content are shared between rows; helpers that differ get a numeric suffix (`when_LoadViewModel`, `when_LoadViewModel_1`). The C++ (GoogleTest `TEST_F`) and C# (MSTest `[TestMethod]`) suites `datadriven/DataDrivenViewModel_DataDrivenTests_DataDrivenTable_DataDriven_Tests.{cpp,cs}` contain the same two cases, without the `test_` prefix, e.g. `DataDrivenTable_Max_22_Max_22_Max_is_22_years_old_given_Person_name_Max_age_22_and_ITestScenarioContext_when_LoadViewModel_then_Result_has_1_rows`.

> **Current limitation: the extra `ITestScenarioContext` Given.** Every expanded scenario currently gets an additional empty Given, so each data-driven test calls `given_ITestScenarioContext()`, its name contains `..._and_ITestScenarioContext_...`, and the Test Environment gets the abstract method `SetITestScenarioContext()`. Implement that method as an empty method; see [Known Issues](Known-Issues).

### 2.3 Test case names

Test case names are built from the **expanded** scenario name, so the row cells always appear in them:

- **Default (long) names:** `<scenario name>_given <Given texts> when <When texts> then <Then texts>`, converted to a valid identifier (spaces and invalid characters become `_`, `__` collapses to `_`). Java prefixes `test_`. Example above.
- **[`generateShortTestCaseNames`](Generation-Config)** in the model's Generation Config: only the scenario name is used, plus ` [<group index>]` if the scenario has two or more When/Then groups. For the sandbox table this rule gives `DataDrivenTable_Max_22_Max_22_Max_is_22_years_old` (Java: `test_DataDrivenTable_Max_22_Max_22_Max_is_22_years_old`); with two groups the suffixes `_0_` and `_1_` are appended.

Because every cell is concatenated into the name, prefer short cell values or put a short identifying column first; long free-text cells (like `Description`) produce long method names.

## 3. Data Table Context: a whole table as one Given

### 3.1 Modeling

A `DataTableContext` is chosen like any other Given context (alias `data table context`). It shows an optional name (`name =`) followed by the table; the generation mode is set in the **Inspector** (`generation to: multiLineString | xml | json`), next to the optional custom context type name and the name. Sandbox root `DataTableContext_ViewTests` (virtual package `context`) uses the same two-column table four times:

```
  scenario: DataTable Context Custom Setter

    given dataTableCustomSetter =  id name   |
                                   0  A
  ...
  scenario: DataTable Context to JSON

    given dataTableToJson =  id name   |
                             0  A
```

| Context name | `generationMode` | `customTestContextTypeName` |
|---|---|---|
| `dataTableCustomSetter` | `MultiLineString` (default) | `IdAndName` |
| `dataTableToString` | `MultiLineString` (default) | — |
| `dataTableToJson` | `JSON` | — |
| `dataTableToXml` | `XML` | — |

### 3.2 Data Table Generation Mode

`DataTableGenerationMode` has three literals; the presentation (shown in the Inspector) is also the **parameter name** of the generated setter. The mode selects both the string format and the default context type, i.e. the setter name `Set<ContextType>`:

| Literal | Presentation / parameter | Default setter | Generated string for header `id, name` and row `0, A` |
|---|---|---|---|
| `MultiLineString` (default) | `multiLineString` | `SetDataTableString` | `\| id \| name \|`⏎`\| 0 \| A \|` |
| `XML` | `xml` | `SetDataTableXml` | see below |
| `JSON` | `json` | `SetDataTableJson` | `[ { id:"0", name:"A" } ]` |

Exact Java field values from `solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/DataTableContext_ViewTests_Test.java`:

```java
private String dataTableCustomSetter = "| id | name |\n| 0 | A |";
private String dataTableToString = "| id | name |\n| 0 | A |";
private String dataTableToJson = "[ { id:\"0\", name:\"A\" } ]";
private String dataTableToXml = "<Data>\n  <DataRow>\n    <id>0    </id>\n    <name>A    </name>\n| 0 | A |\n  </DataRow>\n</Data>";
```

The XML value as text:

```xml
<Data>
  <DataRow>
    <id>0    </id>
    <name>A    </name>
| 0 | A |
  </DataRow>
</Data>
```

Formatting rules (`DataTableContextSerializer`, applied identically for all targets):

- **MultiLineString:** one line per table row, header first; each line is `| ` + cells joined by ` | ` + ` |`. Lines are joined with `\n`; the result is trimmed (no trailing newline).
- **XML:** root `<Data>`, one `<DataRow>` per data row (the header row is not emitted as a row). Each cell becomes an element **named after its column header**; the cell text is followed by four spaces before the closing tag (`<id>0    </id>`, an empty cell gives `<id>    </id>`). After the cell elements, each `<DataRow>` additionally contains the row in pipe format (`| 0 | A |`) as mixed text content. Indentation is two spaces per level; the result is trimmed.
- **JSON:** an array with one object per data row; keys are the **unquoted** column headers, values are always **double-quoted strings** (`id:"0"`). Objects are separated by `,` plus a newline and two spaces of indentation (`[ { ... },`⏎`  { ... } ]`).
- **No escaping of cell or header content** is done by the serializer: no XML entity escaping, no JSON string escaping, no escaping of `|` inside cells. Headers are used verbatim as XML element names and JSON keys, so for XML/JSON use headers that are valid names, and avoid `<`, `&`, `"` and `|` in cells unless your parser tolerates them.
- **Target string literal:** the serialized text is then turned into a target-language string literal: double quotes are escaped for the target and lines are split on `\n`. Java uses `"...\n..."` with `\"`; C++ uses a raw string `R"(...)"` with real line breaks; C# uses a verbatim string `@"..."` with real line breaks and `""` for a quote:

```cpp
std::string dataTableToJson = R"([ { id:"0", name:"A" } ])";
```

```csharp
private string dataTableToJson = @"[ { id:""0"", name:""A"" } ]";
```

The resulting **runtime value is the same string in all three targets.** Note that the JSON value is not strict JSON (unquoted keys); a strict parser rejects it, a lenient one (e.g. Gson as used in the [Task Manager sample](Sample-TaskManager)) accepts it. The XML value is well-formed, but cell element texts currently carry trailing whitespace and every `<DataRow>` carries the extra pipe-format text, so trim element texts and ignore the `DataRow` text content (see [Known Issues](Known-Issues)).

### 3.3 What is generated into the Test Environment

Every distinct context type used in a suite yields one abstract setter on the Test Environment, taking the serialized string. A `customTestContextTypeName` replaces only the setter name (`SetIdAndName`); the parameter name still follows the generation mode.

| Target | Generated abstract setters (`DataTableContext_ViewModelTestEnvironment`) |
|---|---|
| Java | `public abstract void SetIdAndName(String multiLineString);` `public abstract void SetDataTableString(String multiLineString);` `public abstract void SetDataTableJson(String json);` `public abstract void SetDataTableXml(String xml);` |
| C++ (`.h`) | `virtual void SetIdAndName(std::string multiLineString) = 0;` `virtual void SetDataTableString(std::string multiLineString) = 0;` `virtual void SetDataTableJson(std::string json) = 0;` `virtual void SetDataTableXml(std::string xml) = 0;` |
| C# | `public abstract void SetIdAndName(string multiLineString);` `public abstract void SetDataTableString(string multiLineString);` `public abstract void SetDataTableJson(string json);` `public abstract void SetDataTableXml(string xml);` |

Each Given is a generated helper that passes the field to the setter, e.g. Java `this.testEnvironment.SetDataTableJson(this.dataTableToJson);`. The setter is called after `Init()` and before `BuildSut()`.

**Generated vs. manual:**

- *Generated:* the serialized string (as a field of the test class), the Given helper, the abstract setter in `<ViewModel>TestEnvironment`, and an empty scaffold `<ViewModel>TestEnvironmentImpl` whose setters do nothing and whose `BuildSut()` returns `null`/`nullptr`.
- *Manual:* the real Test Environment implementation. Each setter has to parse the string in the chosen format (split lines and `|` for `multiLineString`; an XML parser for `xml`, trimming element texts; a lenient JSON reader for `json`), turn the rows into your application's domain objects or test doubles, and keep them so that `BuildSut()` can construct the ViewModel on top of them. The Task Manager sample does exactly this with `SetDataTableJson` and Gson, see [Sample-TaskManager](Sample-TaskManager).

### 3.4 Naming and reuse

The context name becomes the field and helper name (`dataTableToJson` → field `dataTableToJson`, helper `given_dataTableToJson`). Without an explicit name the name is derived from the content (`<header>: <cell> ...` per cell), e.g. the unnamed table `id | 0, name | A` becomes `id_0_name_A`. Root `DataTableContext_ViewTests_Naming` shows the cases: two contexts `data` and `data1` with equal content stay separate fields; a `ref` (`ContextReference`) to `data` reuses the field `data` through its own helper `given_data_1`. In the Given headline (and so in long test names) a data table context appears by its effective name. The data-table context helpers follow the same rules as other contexts, see [Test-Contexts-Given](Test-Contexts-Given).

## 4. Choosing between the options

| You want to ... | Use |
|---|---|
| Run the same Given/When/Then with different values, one test per value set | **Scenario Data Table** with placeholders |
| Give the environment a set of records (e.g. the rows a repository returns) for one test | **Data Table Context** |
| Express nested or attribute-rich input | `XmlElementContext` / `XmlFileContext` ([Test-Contexts-Given](Test-Contexts-Given)) |
| Pass a short free-form value or a list | `SimpleStringContext` ([Test-Contexts-Given](Test-Contexts-Given)) |
| Keep large fixtures outside the test model | `XmlFileContext` with `generateAsFile`, or `DataPathContext` ([Test-Contexts-Given](Test-Contexts-Given)) |

Practical benefits of the two table forms:

- **Readable test data next to the scenario.** Inputs and expected values of every variant are visible in one table above the steps, instead of being spread over copied scenarios.
- **Row-wise parameterization without framework support.** The expansion produces plain test methods, so it works identically for JUnit, GoogleTest and MSTest, and each row passes or fails on its own, with the row values in the test name.
- **Inputs and expectations from the same row.** A placeholder may sit in a Given, a When argument and a Then expectation at once, so the expected result is kept in the same row as the input that produces it (`Max` → expected `Max is 22 years old`).
- **Structured data without external files.** A Data Table Context delivers flat records in a format your environment can parse with a standard library, with no fixture file to maintain or locate at runtime.

Limits to keep in mind: table data is flat strings only (no nesting, no typed columns); the serialized XML/JSON are not escaped and the JSON is not strict; and data-driven scenarios always get the extra `SetITestScenarioContext()` hook described in [§2.2](#22-how-it-is-generated-expansion-before-code-generation). For nested data use XML contexts.

## 5. Editing, checks and intentions

Both table kinds are edited as MPS tables backed by `DataTableTableModel`. Inserting a row adds one empty cell per header; inserting a column adds an empty header cell and an empty cell in every row; deleting a column removes the header cell and the corresponding cells.

| Kind | Name (as shown) | Applies to | Effect |
|---|---|---|---|
| Intention | **Add Data Table** / **Remove Data Table** (`ViewModelTestScenario_addRemoveDataTable`) | any scenario | Creates an empty `ScenarioDataTable` or deletes it. Deleting the table does not remove placeholders that still reference it. |
| Intention | **Add / Remove {{example placeholder}} to Value of `<property>`** (`AddRemoveScenarioExamplePlaceholder_Intention`) | a selected property cell inside a scenario that has a data table | Attaches or removes a `ScenarioExamplePlaceholderAttribute` on that property. |
| Intention | **Clone Row** (`DataTableRow_CloneRow_Intention`) | a data row of a Given **Data Table Context** (not offered in a scenario's `Example Values` table) | Inserts a copy of the row after it. |
| Intention | **Delete Row** (`DataTableRow_DeleteRow_Intention`) | a data row of a Given **Data Table Context** that is not the only one | Deletes the row (at least one row always remains). |
| Intention | **Delete Column '`<header>`'** / **Delete `<n>` Columns** (`IDataTable_DeleteColumn_Intention`) | selected cell(s) of either table | Deletes every column that contains a selected cell, header included. |
| Check | `check_IDataTable_NonTypesystemRule` | each data row of either table | Error *Row defines `<n>` values* when the row has a different number of cells than the header. Quick-fix `fix_IDataTable_columns`: adds a cell if the row is short, removes one if it is too long. |
| Scope | `ScenarioExamplePlaceholderAttribute` constraints | `exampleTableColumnHeader` | Only the header cells of the enclosing scenario's `dataTable`. |

There is no check on cell content or type and none that a placeholder's column is still present. See [Editor-Usability-and-Checks](Editor-Usability-and-Checks) for the checks of the testing language as a whole.

The VLLC metric of [Coverage-Analysis](Coverage-Analysis) counts each row of a scenario data table as one visible line.

## 6. Sandbox examples

All data table usages in the project are in model `de.vimotest.sandbox` (module `de.vimotest.sandbox`):

| Root (virtual package) | Content | Generated (`solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/`) |
|---|---|---|
| `DataDrivenTests` (`datadriven`) → `DataDrivenViewModel` | The only `ScenarioDataTable` (4 columns, 2 rows) and all 6 placeholders | `DataDrivenViewModel_DataDrivenTests_DataDrivenTable_DataDriven_Tests_Test.java`; `datadriven/DataDrivenViewModel_DataDrivenTests_DataDrivenTable_DataDriven_Tests.{cpp,cs,alf}`; environment `datadriven/DataDrivenViewModelTestEnvironment.{java,h,cs}` with `SetXmlElementContext(xml)` and `SetITestScenarioContext()` |
| `DataTableContext_ViewTests` (`context`) → `DataTableContext_ViewModel` | 4 `DataTableContext`s: custom setter, multi-line string, JSON, XML | `DataTableContext_ViewTests_Test.java`; `context/DataTableContext_ViewTests.{cpp,cs,alf}`; `context/DataTableContext_ViewModelTestEnvironment{,Impl}.*` |
| `DataTableContext_ViewTests_Naming` (`context`) → `DataTableContext_ViewModel` | 4 `DataTableContext`s (implicit name, two equal tables, duplicate name across scenarios) and a `ContextReference` to one | `DataTableContext_ViewModel_DataTableContext_ViewTests_Naming_Tests_Test.java`; `context/DataTableContext_ViewModel_DataTableContext_ViewTests_Naming_Tests.{cpp,cs,alf}` |

## See also

- [ViewModel-Test-Scenario-DSL](ViewModel-Test-Scenario-DSL): scenario structure, When/Then groups
- [Test-Contexts-Given](Test-Contexts-Given): all Given contexts and the Test Environment setters
- [Generation-Config](Generation-Config): `generateShortTestCaseNames`
- [Devkits-and-GenPlans](Devkits-and-GenPlans): where the preprocessing step runs
- [API-Reference-Testing](API-Reference-Testing): concept reference
- [Sample-Sandbox-and-GenConfigs](Sample-Sandbox-and-GenConfigs) and [Sample-TaskManager](Sample-TaskManager): worked examples
