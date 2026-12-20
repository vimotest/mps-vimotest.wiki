# ViewModel Test Scenario DSL

<img width="406" alt="The test scenario step defines a Given context, a When command and a Then assertion on a widget feature." src="https://github.com/user-attachments/assets/e98e5371-7dbf-4596-8000-973ec5552368">

The language `de.vimotest.viewmodel.testing` describes the behavior of one ViewModel as executable Given/When/Then scenarios. A **feature test suite** targets a ViewModel; each **scenario** sets up the test data (Given), triggers widget commands, ViewModel commands or dependency operations (When) and checks widget state, ViewModel fields or recorded dependency calls (Then). The generator turns every When/Then group into an independent unit test for Java (JUnit), C++ (GoogleTest) and C# (MSTest), plus an abstract **Test Environment** class that you implement to construct the system under test.

This page is the overview: structure, naming, and what is generated. The building blocks have their own pages:

| Part | Page |
|---|---|
| Given: setup contexts (XML, string, path, data table, references, dependency stubs) | [Test Contexts (Given)](Test-Contexts-Given) |
| When: widget commands, row actions, ViewModel commands, dependency calls | [Test Actions (When)](Test-Actions-When) |
| Then: widget checks, field assertions, call verification | [Test Assertions (Then)](Test-Assertions-Then), [Pattern Language](Pattern-Language) |
| Example tables (one scenario, many rows) | [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios) |
| Adding your own contexts, actions, assertions | [Extension Points](Extension-Points) |
| Full concept list | [Testing API](API-Reference-Testing) |

## Structure of a test suite

```mermaid
flowchart TD
    Suite["feature test suite<br/>ViewModelFeatureTestSuite"] -->|tests 0..n| Scenario["test scenario<br/>ViewModelTestScenario"]
    Suite -. targetViewModel .-> VM["ViewModel"]
    Scenario -->|dataTable 0..1| Table["ScenarioDataTable"]
    Scenario -->|contextWithDescription 0..n| Given["GivenDescriptionWithContext"]
    Scenario -->|whenThenDescriptions 1..n| Group["ComposedWhenThenParts"]
    Given -->|context 1| Ctx["ITestScenarioContext"]
    Group -->|actionsWithDescription 0..n| When["WhenDescriptionWithAction"]
    Group -->|assertsWithDescription 0..n| Then["ThenDescriptionWithAssert"]
    When -->|action 1| Act["ITestScenarioAction"]
    Then -->|assert 1| Asr["ITestScenarioAssertion"]
```

### Feature test suite (`ViewModelFeatureTestSuite`)

A **feature test suite** is a root node (virtual package `test`). The editor shows it as `feature test suite <name> for viewmodel <ViewModel> { ... }`.

| Feature | Kind | Where edited | Meaning |
|---|---|---|---|
| `name` | property | header | Suite name; determines the test class name (see [Naming](#naming-of-generated-tests)). |
| `targetViewModel` | reference, 1 | header (`for viewmodel`) | The ViewModel under test. All widget, command and dependency references inside the suite are resolved against this ViewModel's scope. |
| `testEnvironmentClassName` | property | Inspector: `test setup class name` | Overrides the Test Environment class name. Default: `<ViewModel>TestEnvironment`; the implementation scaffold is always `<effective name>Impl`. |
| `ignore` | property | Inspector: checkbox `ignore` | The suite is removed during generation preprocessing; nothing is generated for it. |
| `namespace` | property | Inspector (namespace line) | Custom namespace, evaluated by the C++ backend only. See [Name Bindings](Name-Bindings). |
| `traceabilityLinks` | children 0..n | Inspector | Links to requirements. See [Traceability Links](Traceability-Links). |
| `tests` | children 0..n | body | The scenarios. |

The suite also implements `ICustomizableTypeInfo`, so a **Custom Type Name Binding** can set the generated test class name directly ([Name Bindings](Name-Bindings)).

Intentions on the ViewModel and the suite: **Create test for view model &lt;name&gt;** (on a ViewModel), **Add Further Test Suite**, **Split into New Test Suite** and **Move to Suite: &lt;name&gt;** (on a scenario).

### Test scenario (`ViewModelTestScenario`)

A **test scenario** has a `name`, optional traceability links, an optional example table, zero or more Given clauses and at least one When/Then group:

```
scenario: <name>
  given <context> and <context> ...
     when <action> and <action> ...
     then <assertion> and <assertion> ...
  -------------------------------------
     when ...
     then ...
```

A new scenario starts with one empty Given wrapper (behavior constructor). If the Given list is empty, the editor shows `given no context`. An empty action list shows `when do nothing`, an empty assertion list `then assert nothing`. The fully qualified scenario name `<suite>.<scenario>` must be unique within the model; the checker reports "Test Scenario names must be unique".

### Given, When and Then parts

Every clause is wrapped in a description part that derives from the abstract `TestDescriptionPart`:

| Wrapper | Holds | Content text (`contentToText()`) |
|---|---|---|
| `GivenDescriptionWithContext` | `context : ITestScenarioContext` | `"empty context"` for an Empty Context, otherwise the context's effective name |
| `WhenDescriptionWithAction` | `action : ITestScenarioAction` | `action.toText()`, e.g. `click Login` |
| `ThenDescriptionWithAssert` | `assert : ITestScenarioAssertion` | `assert.toText()`, e.g. `Login is enabled` |

You never create the wrappers yourself: the substitute menus of the three wrappers wrap the default completion menu of `ITestScenarioContext`, `ITestScenarioAction` and `ITestScenarioAssertion`. Typing in a Given, When or Then slot therefore offers the contexts, actions or assertions directly, and the wrapper is created around the chosen node.

### Free text before and after a clause

Each wrapper has three properties from `TestDescriptionPart`: `hasCustomSurroundingText` (Inspector checkbox **custom surrounding text**), `textBefore` and `textAfter`. When the checkbox is set, the two optional text cells appear before and after the clause in the editor, and `toText()` becomes `textBefore + " " + content + " " + textAfter` (each part trimmed). `toText()` is what the generator uses for:

- the names of the generated Given/When/Then helper methods (`given_…`, `when_…`, `then_…`),
- the long test case names (when short names are off),
- the scenario comment above each C++ and C# test case.

Concretely: a When clause `click Login` with `textBefore = "the user tries to"` produces the text `the user tries to click Login`, so its helper is named `when_the_user_tries_to_click_Login`. The sandbox models contain no clause with custom surrounding text; the naming follows from `TestScenarioGeneratorNameHelper.getWhenOperationName`, which converts `"when " + toText()` into a valid identifier.

### Automatic "and" chaining

Consecutive clauses in the same list are separated by the keyword `and`, which the editor inserts as a non-selectable separator cell (the Given list, the action list and the assertion list each have one). You never type `and` yourself; deleting the separator deletes the clause before it. The same joining happens in generated names: the Given, When and Then headlines are the clause texts joined with ` and `.

### Chunking: one Given, several When/Then groups

A scenario can contain several `ComposedWhenThenParts`. They share the scenario's Given clauses, and each group becomes a separate test case that repeats the Given setup and builds a fresh SUT. This is how a scenario documents several variations of the same starting state without copying the setup. Add a group with the intention **Add Further When/Then Part** (inserts a new group after the current one; a new group starts with one empty When and one empty Then wrapper). Groups are separated by a horizontal line in the editor.

## Example: LoginView

Sandbox model `de.vimotest.examples.loginview`, root `LoginViewModelTests` (as rendered by the editor):

```
feature test suite LoginViewModelTests for viewmodel LoginViewModel  {

  scenario: Load View on empty context

    given empty context

       when call command LoadViewModel
        and fill text Username User
        and fill text Password MyPass123
        and check ShowPassword [x]

       then Username  User  ⟶ shows text 'User'
        and Password  MyPass123  ⟶ shows text 'MyPass123'
        and Login   Login   ⟶ is enabled
    ------------------------------------------------------------
       when call command LoadViewModel
        and fill text Username User
        and fill text Password <empty>

       then Username  User  ⟶ shows text 'User'
        and Password  <empty>  ⟶ shows empty text
        and Login   Login   ⟶ is not enabled
  |

  scenario: Load View on Pre-filled User-Preferences

    given prefilledValues = <Prefs>
                              <User>Ada</User>
                              <Pw>Lovelace1</Pw>
                            </Prefs>

       when call command LoadViewModel

       then Username  Ada  ⟶ shows text 'Ada'
        and Password  ******  ⟶ shows text '******'
        and Login   Login   ⟶ is enabled
    ------------------------------------------------------------
       when call command LoadViewModel
        and check ShowPassword [x]

       then Username  Ada  ⟶ shows text 'Ada'
        and Password  Lovelace1  ⟶ shows text 'Lovelace1'
        and ShowPassword ⟦1⟧  ⟶ is checked
        and Login   Login   ⟶ is enabled
    ------------------------------------------------------------
       when call command LoadViewModel
        and fill text Password lovelace
        and click Login

       then Error  Needs uppercase letters  ⟶ shows text 'Needs uppercase letters'
  |
}
```

Two scenarios with two and three When/Then groups produce five test cases. The first scenario uses an explicit **empty context**; the second an XML element context named `prefilledValues` ([Test Contexts](Test-Contexts-Given)).

## What is generated

All of the following is **generated** (in `source_gen`) on every build. The only **manual** part is the implementation of the Test Environment.

```mermaid
flowchart LR
    Suite["feature test suite"] --> TC["Test class<br/>one test per When/Then group<br/>given_/when_/then_ helpers"]
    Suite --> TE["&lt;ViewModel&gt;TestEnvironment<br/>(abstract, generated)"]
    Suite --> TEI["&lt;ViewModel&gt;TestEnvironmentImpl<br/>(generated empty scaffold)"]
    TC -->|creates, Init(), Set…Context(), BuildSut()| TEI
    TEI -->|extends| TE
    User["your test environment<br/>(manual)"] -. replaces .-> TEI
```

### Test class and test cases

| Element | Java | C++ | C# |
|---|---|---|---|
| Test class | `<Class>_Test` (JUnit 5 `@Test`) | `class <Class> : public testing::Test`, cases as `TEST_F(<Class>, <Case>)` | `[TestClass] public class <Class>`, cases with `[TestMethod]` |
| Setup | `@BeforeEach setUp()` | `void SetUp() override` | `[TestInitialize] SetUp()` |
| Test case name | `test_<Case>` | `<Case>` | `<Case>` |
| Scenario comment | – | `/// Scenario: … given: … when: … then: …` | block comment with the same text |

Each test case calls, in this order: the Given helpers of the scenario, `BuildSut()`, the When helpers of its group, (with a separate controller: `RetrieveViewModel()`), then the Then helpers. `setUp()` creates a new `<…>TestEnvironmentImpl` and calls `Init()` before every case. Contexts are therefore applied **before** the SUT is built.

Generated Java for the first scenario (`LoginViewModelTests_Test.java`, excerpt):

```java
@Test
public void test_Load_View_on_empty_context_0_() throws Exception {
  this.given_empty_context();
  this.BuildSut();
  this.when_LoadViewModel();
  this.when_fill_User_in_Username();
  this.when_fill_MyPass123_in_Password();
  this.when_check_ShowPassword();
  this.then_Username_shows_text_User_();
  this.then_Password_shows_text_MyPass123_();
  this.then_Login_is_enabled();
}
@BeforeEach
public void setUp() {
  this.testEnvironment = new LoginViewModelTestEnvironmentImpl();
  this.testEnvironment.Init();
}
protected void BuildSut() {
  this.sut = this.testEnvironment.BuildSut();
}
public void given_prefilledValues() {
  this.testEnvironment.SetXmlElementContext(this.prefilledValues);
}
public void when_check_ShowPassword() {
  this.sut.showPasswordCheckBoxChecked(true);
}
```

The same case in C++ (`LoginViewModelTests.cpp`):

```cpp
/// Scenario: Load View on empty context
///   given: empty context
///    when: LoadViewModel and fill 'User' in  Username and fill 'MyPass123' in  Password and check ShowPassword
///    then: Username shows text 'User' and Password shows text 'MyPass123' and Login is enabled
TEST_F(LoginViewModelTests, Load_View_on_empty_context_0_)
{
  this->given_empty_context();
  this->BuildSut();
  this->when_LoadViewModel();
  ...
}
```

**Helper reuse.** Given, When and Then helpers are generated once per suite for structurally equal clauses (`TestPartNodeEqualityOptimizer`), so `when_LoadViewModel()` above is shared by all five cases. When two different clauses would get the same helper name, a sequence number is appended (`given_baseContext`, `given_baseContext_1`).

### Naming of generated tests

| Item | Rule |
|---|---|
| Test class | A Custom Type Name Binding on the suite wins. Otherwise, a suite name ending in `test` or `tests` (case-insensitive) is used as is; any other name becomes `<ViewModel>_<Suite>_Tests`. Java appends `_Test`. Example: `DataTableContext_ViewTests_Naming` → `DataTableContext_ViewModel_DataTableContext_ViewTests_Naming_Tests_Test`. |
| Test case, long form (default) | `<scenario>_given <Given headline> when <When headline> then <Then headline>`, converted to an identifier. Example: `test_SimpleStringContext_given_alice_bob_charlie_when_then_`. |
| Test case, short form | When the [Generation Config](Generation-Config) option `generateShortTestCaseNames` is set: the scenario name, plus ` [<index>]` if the scenario has two or more When/Then groups. Example: `Load_View_on_empty_context_0_`. |
| Helpers | `given_` / `when_` / `then_` + `toText()` of the clause, as identifier. |

### The Test Environment

The Test Environment is the bridge between the abstract scenario and your application. The generator emits:

- **`<ViewModel>TestEnvironment`** (abstract, generated): `Init()`, one `Set<ContextType>(…)` per distinct context type used by any suite of the same ViewModel in the model, `BuildSut()`, one getter per dependency of the ViewModel, and, if the [Generation Config](Generation-Config) separates controller and ViewModel, `BuildSutViewController()` and `GetViewModel()` instead of returning the ViewModel from `BuildSut()`.
- **`<ViewModel>TestEnvironmentImpl`** (generated scaffold): overrides everything with empty bodies; `BuildSut()` returns `null`/`nullptr`. It exists so that the generated tests compile.

Suites that share the effective environment name (same ViewModel, no custom `testEnvironmentClassName`) share one environment class; the sandbox suites `StringContext_ViewTests` and `StringContext2_ViewTests` both use `StringContext_ViewModelTestEnvironment`. Its virtual package is the common prefix of the suites' virtual packages.

**Manual part:** provide your own `<ViewModel>TestEnvironmentImpl` that builds the real ViewModel (with its dependencies) and interprets the context setters, and use it instead of the generated scaffold. [Sample TaskManager](Sample-TaskManager) excludes the generated `TaskListViewModelTestEnvironmentImpl.java` when copying the generated sources into the application.

Generated environment for LoginView (Java, C++ and C# side by side):

```java
public abstract class LoginViewModelTestEnvironment {
  public abstract void Init();
  public abstract void SetEmptyContext();
  public abstract void SetXmlElementContext(String xml);
  public abstract LoginViewModel BuildSut();
}
```

```cpp
class LoginViewModelTestEnvironment
{
public:
  virtual ~LoginViewModelTestEnvironment() = default;
  virtual void Init() = 0;
  virtual void SetEmptyContext() = 0;
  virtual void SetXmlElementContext(std::string xml) = 0;
  virtual std::shared_ptr<LoginViewModel> BuildSut() = 0;
};
```

```csharp
public abstract class LoginViewModelTestEnvironment
{
    public abstract void Init();
    public abstract void SetEmptyContext();
    public abstract void SetXmlElementContext(string xml);
    public abstract de.vimotest.examples.loginview.LoginViewModel BuildSut();
}
```

`SetEmptyContext()` is declared because the suite uses an Empty Context, but the generated Given helper for an Empty Context is empty and never calls it. The setters per context type are listed in [Test Contexts](Test-Contexts-Given#overview).

With a separate controller (sandbox model `de.vimotest.generationConfig.separateViewModelController`), actions go to the controller and assertions read the ViewModel:

```java
protected void BuildSut() {
  this.sutViewController = this.testEnvironment.BuildSutViewController();
}
protected void RetrieveViewModel() {
  this.sutViewModel = this.testEnvironment.GetViewModel();
}
public void when_uncheck_MyFlag() {
  this.sutViewController.myFlagCheckBoxChecked(false);
}
```

## Rules and checks

- A suite must reference a ViewModel; widget, command (`ICommand`, `AbstractParameterizedCommand`) and widget references are resolved in that ViewModel's scope.
- Fully qualified scenario names (`<suite>.<scenario>`) must be unique per model.
- Explicit context names must be unique within a scenario (warning "TestContext names have to be unique inside scenario").
- Suites marked `ignore` and scenarios with example tables are processed by the preprocessing generator before test generation ([Data-Driven Test Scenarios](Data-Driven-Test-Scenarios), [Devkits and GenPlans](Devkits-and-GenPlans)).

## See also

- [Test Contexts (Given)](Test-Contexts-Given) · [Test Actions (When)](Test-Actions-When) · [Test Assertions (Then)](Test-Assertions-Then)
- [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios) · [Extension Points](Extension-Points)
- [Generation Config](Generation-Config) · [Name Bindings](Name-Bindings) · [Testing API](API-Reference-Testing)
- [Sample Sandbox and GenConfigs](Sample-Sandbox-and-GenConfigs) · [Sample TaskManager](Sample-TaskManager)
