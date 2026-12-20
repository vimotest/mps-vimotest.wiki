# Sample: Sandbox, LoginView & Generation Configurations

Open the **de.vimotest.sandbox** solution in MPS. Start with **de.vimotest.examples.loginview** for a complete scenario, open **de.vimotest.sandbox** for individual features, or choose one of the four **de.vimotest.generationConfig** models to see how a setting changes the generated API. The six models contain 90 top-level roots: 4 in LoginView, 73 in the main sandbox and 13 in the configuration models. [Model directory](https://github.com/vimotest/mps-vimotest/tree/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models)

The solution selects the generation plan `de.vimotest.genplan.main@genplan`. Inspect the checked-in ALF, Java, C++ and C# output alongside the models to follow a scenario from its definition to the target code. [Solution descriptor](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/de.vimotest.sandbox.msd#L4-L13) · [Generated sandbox output](https://github.com/vimotest/mps-vimotest/tree/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest)

---

## 1. LoginView Example (`de.vimotest.examples.loginview`)

The `de.vimotest.examples.loginview.mps` model demonstrates a realistic login form ViewModel tested with empty and XML-backed prefilled contexts, traceability links, and short test method names. Its two content roots sit in the virtual package `de.vimotest.examples.loginview`. The `GenerationConfig` and `ProjectConfig` roots sit in `de.vimotest.examples.loginview.config`.

How the editor shows the ViewModel (`LoginViewModel`):

```
viewmodel LoginViewModel with test LoginViewModelTests  {
  widgets {
    textbox Username  <empty>
     T
    textbox Password  <empty>
     T
    checkbox ShowPassword  ⟦1⟧
     C
    button Login   Login
     E
    label Error  <empty>
     T  V
  }

  commands {
    load view model command LoadViewModel
    fill text command Username
    fill text command Password
    check command ShowPassword
    click command Login
  }
  ...
}
```

In depth: [Generation Config](Generation-Config) (`generateShortTestCaseNames`), [Traceability Links](Traceability-Links), [Test Contexts (Given)](Test-Contexts-Given) (XML element context). [Login model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.examples.loginview.mps) · [Generated Java tests](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java)

### Model Configuration

* **`GenerationConfig`**: `generateShortTestCaseNames = true` — drops the whole given/when/then part from generated test method names, leaving the scenario name and a running index (e.g., `test_Load_View_on_empty_context_0_`).
* **`ProjectConfig`**: `issueTrackerUrlPattern = "https://github.com/vimotest/mps-vimotest/issues/$requirementId"`.
* **Traceability**: Scenario `Load View on empty context` links to `requirementId = "7"`.

### Modeled ViewModel (`LoginViewModel`, `baseName = "LoginView"`)
The ViewModel has a load command and five widgets. In the generated contract, each text box exposes its text, `ShowPassword` exposes its checked state, `Login` exposes its enabled state, and `Error` exposes its text and visibility. The prefilled context reaches the test environment through `SetXmlElementContext` before the suite builds the ViewModel. The generated Java empty-context helper has an empty body. [Login state and commands](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.examples.loginview.mps#L168-L234) · [Generated Java contract](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModel.java)

| Member | Widget or command | Generated Java operations |
|---|---|---|
| `LoadViewModel` | Load command | `loadViewModel()` |
| `Username` | Text box | `getUsernameTextBoxText()`, `usernameTextBoxTextFilled(text)` |
| `Password` | Text box | `getPasswordTextBoxText()`, `passwordTextBoxTextFilled(text)` |
| `ShowPassword` | Check box | `getIsShowPasswordCheckBoxChecked()`, `showPasswordCheckBoxChecked(isChecked)` |
| `Login` | Button with modeled text `Login` | `getIsLoginButtonEnabled()`, `loginButtonClicked()` |
| `Error` | Label | `getErrorLabelText()`, `getIsErrorLabelVisible()` |

### Modeled Test Scenarios (`LoginViewModelTests`)

1. **`Load View on empty context`** (Given: `EmptyContext`, linked to requirement `7`):
   * **Case 0**: `LoadViewModel` -> fill `"User"` in `Username` -> fill `"MyPass123"` in `Password` -> check `ShowPassword` => `Username` is `"User"`, `Password` is `"MyPass123"`, `Login` is enabled.
   * **Case 1**: `LoadViewModel` -> fill `"User"` in `Username` -> clear `Password` => `Username` is `"User"`, `Password` is `""`, `Login` is disabled.
2. **`Load View on Pre-filled User-Preferences`** (Given: `XmlElementContext` `prefilledValues`):
   ```xml
   <Prefs>
     <User>Ada</User>
     <Pw>Lovelace1</Pw>
   </Prefs>
   ```
   * **Case 0**: `LoadViewModel` => `Username` is `"Ada"`, `Password` is `"******"` (masked), `Login` is enabled.
   * **Case 1**: `LoadViewModel` -> check `ShowPassword` => `Username` is `"Ada"`, `Password` is `"Lovelace1"`, `ShowPassword` is checked, `Login` is enabled.
   * **Case 2**: `LoadViewModel` -> fill `"lovelace"` in `Password` -> click `Login` => `Error` shows `"Needs uppercase letters"`.

The five cases specify the expected behavior. Running them against an application requires a test environment that supplies its ViewModel. In the checked-in Java scaffold, `LoginViewModelTestEnvironmentImpl.BuildSut()` returns `null`. [Generated environment scaffold](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModelTestEnvironmentImpl.java)

### Generated Outputs Across Java, C++, and C#

| Artifact | Java (`JUnit 5` + `org.junit.Assert`) | C++ (`C++17` + `GoogleTest`) | C# (`MSTest`) |
|---|---|---|---|
| **ViewModel** | `LoginViewModel.java` (`Boolean`, `String`) | `LoginViewModel.h` / `.cpp` (`virtual` methods, `std::string`, `bool`, `namespace de::vimotest::examples::loginview`) | `LoginViewModel.cs` (`public virtual` methods, `string`, `bool`, `namespace de.vimotest.examples.loginview`) |
| **TestEnvironment** | `LoginViewModelTestEnvironment.java` (`abstract class`, `SetEmptyContext()`, `SetXmlElementContext(String xml)`) | `LoginViewModelTestEnvironment.h` (`= 0`, `std::shared_ptr<LoginViewModel> BuildSut()`) | `LoginViewModelTestEnvironment.cs` (`abstract class`) |
| **Test Suite** | `LoginViewModelTests_Test.java` (`@Test`, `@BeforeEach`, `Assert.assertEquals` / `assertTrue` / `assertFalse`) | `LoginViewModelTests.cpp` (`TEST_F`, raw string literal `R"(<Prefs>...)"`, `EXPECT_EQ` / `EXPECT_TRUE` / `EXPECT_FALSE`) | `LoginViewModelTests.cs` (`[TestClass]`, `[TestMethod]`, `[TestInitialize]`, verbatim string `@"<Prefs>..."`, `Assert.AreEqual` / `IsTrue` / `IsFalse`) |

To follow one expectation across targets, open `then_Login_is_enabled`. All four outputs read `getIsLoginButtonEnabled()`. ALF expresses the check with `AssertTrueWithMessage`, Java uses `Assert.assertTrue`, C++ uses `EXPECT_TRUE`, and C# uses `Assert.IsTrue`. [ALF](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModelTests.alf#L205-L207) · [Java](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java#L115-L117) · [C++](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModelTests.cpp#L169-L172) · [C#](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModelTests.cs#L185-L188)

The generator also writes separate CMake manifests for production and test files and three MSBuild manifests (`.sources.props`, `.tests.props` and `.all.props`). [Generated LoginView files](https://github.com/vimotest/mps-vimotest/tree/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview)

---

## 2. Main Sandbox (`de.vimotest.sandbox`)

The main model groups its 73 roots under six top-level virtual packages. Two nested packages under `dependencies` hold the call-verification and dependency-reuse examples. [Main sandbox model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps)

| Virtual package | Roots | Content |
|---|---|---|
| `widgetassertions` | 24 | 11 ViewModels, 11 suites, `Sandbox Images`, `MyAdditions` |
| `commands` | 17 | 8 ViewModels, 8 suites, `CommandEnum` |
| `context` | 15 | 6 ViewModels, 9 suites |
| `dependencies` | 8 | 3 ViewModels, 3 suites, `SimpleDependencies`, `MyEnum` |
| `dependencies.calls` | 2 | `VerifyDependencyCallViewModel` + suite |
| `dependencies.subscope` | 2 | `RepeatUsageDependency_ViewModel` + suite |
| `datadriven` | 2 | `DataDrivenViewModel` + suite |
| `bindings` | 3 | `NameBinding_ViewModel`, `FileNameBinding_ViewModel`, `CustomTypeInfoEnum` |

In total the model holds 33 ViewModels, 34 feature test suites, 3 enums, 1 record, 1 dependency registry and 1 image registry.

### 2.0 How the sandbox is organised

**Virtual packages.** Every root sets the MPS property `virtualPackage`, which groups roots into folders in the Logical View. For ViMoTest the virtual package also determines where code is generated and which package or namespace it gets, as this table of checked-in output shows:

| Root (virtual package) | Java | C++ | C# |
|---|---|---|---|
| `Buttons_ViewModel` (`widgetassertions`) | `package de.vimotest.sandbox.widgetassertions;` | `namespace widgetassertions` | `namespace widgetassertions` |
| `VerifyDependencyCallViewModel` (`dependencies.calls`) | `package de.vimotest.sandbox.dependencies.calls;` | `namespace dependencies::calls` | `namespace dependencies.calls` |

The Java package is the model name followed by the virtual package. C++ and C# use the virtual package alone, with `.` turned into nested namespaces. The files are written to the matching directories, for example `source_gen/de/vimotest/sandbox/dependencies/calls/`. The generated JUnit classes (`*_Test.java`) are the exception: they are placed in the model package `de.vimotest.sandbox` and import the ViewModel classes. The sandbox therefore uses one virtual package per feature area, so each area becomes its own namespace and output directory, and names such as `LoadViewModel` can repeat across examples without clashes. A root that sets an explicit **namespace** overrides the C++ namespace (see [2.6](#26-bindings-namebinding_viewmodel-filenamebinding_viewmodel-customtypeinfoenum)).

**Linking tests and ViewModels.** A feature test suite names its ViewModel in its header (`feature test suite <name> for viewmodel <ViewModel>`, reference `targetViewModel`). The link works in both directions in the editor:

- The ViewModel header lists every suite **in the same model** that targets it (`with test Buttons_ViewTests`). Each name is a navigable reference, and the icon after the list opens the first linked suite.
- The suite header's icon opens the target ViewModel.
- The intention **Create test for view model &lt;name&gt;** (on a ViewModel) creates an empty suite `<ViewModel name>Tests` and opens it. The suite goes into the virtual package of the most recently added linked suite. If there is none, it goes into a package matching `<ViewModel package>.?tests?`, or into the ViewModel's own package.
- The suite's `targetViewModel` sets the scope: widget and command references in the suite resolve against that ViewModel, and dependency calls, stubs and `verify call` against its `dependencies` section.
- The suite's test environment is named after the ViewModel (`<ViewModel name>TestEnvironment` plus `...Impl`) unless the suite sets `testEnvironmentClassName`. Suites targeting the same ViewModel therefore share one environment. `ContextReference_ViewTests` and `ContextReference_ViewTests_OtherSuite` both use `ContextReference_ViewModelTestEnvironment`.
- The same link drives [Coverage Analysis](Coverage-Analysis). Right-click a ViewModel in the Logical View and choose **Analyse ViewModel Coverage** to see which widget features and commands its linked suites exercise.

```
viewmodel Buttons_ViewModel with test Buttons_ViewTests  {
  ...
}
feature test suite Buttons_ViewTests for viewmodel Buttons_ViewModel  {
  ...
}
```

### 2.1 `widgetassertions` — widget state and typed fields

Each of the eleven ViewModels has a feature test suite. Select the roots by their shared stem in MPS. For example, `Buttons` identifies `Buttons_ViewModel` and `Buttons_ViewTests`. The two additional roots are the image registry `Sandbox Images` and the record `MyAdditions`. [Widget and image definitions](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L601-L1825) · [Collection assertions](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L2217-L3511)

| ViewModel and suite names | What the example checks |
|---|---|
| `Buttons_ViewModel` / `Buttons_ViewTests` | Button text, enabled, disabled and invisible states. |
| `CheckBoxes_ViewModel` / `CheckBoxes_ViewTest` | Checked state, label, enabled state, visibility and a tri-state checkbox. |
| `TextBoxes_ViewModel` / `TextBoxes_ViewTest` | Single-line text, multi-line text represented by a list of strings, disabled and invisible states. |
| `Labels_ViewModel` / `Labels_ViewTest` | Single- and multi-line text and tooltips, text color and visibility. `OnlyVisibility` switches off inherent text support. |
| `Images_ViewModel` / `Images_ViewTest` | Image names for the status image and the image restricted to the `updown` set. `Sandbox Images` defines twelve images and the closed sets `updown` and `forms`. |
| `ComboBoxes_ViewModel` / `ComboBoxes_ViewTest` | Entry lists and selections with free text, fixed choices and distinct display names and values. |
| `RadioButton_ViewModel` / `RadioButton_ViewTests` | Selected option and per-option enabled or visible state in a fixed group. |
| `ListViews_ViewModel` / `ListViews_ViewTest` | Label, image, checkbox and button rows, integer or string handles, single or multiple selection, ignored column or cell. |
| `TableViews_ViewModel` / `TableViews_ViewTest` | Column visibility and ignored columns, single or multiple selection, integer, string and first-label-column handles. |
| `TreeViews_ViewModel` / `TreeViews_ViewTest` | Hierarchy expressed by depth or parent handle, integer or string handles, column visibility and ignored columns. |
| `LowLevelFields_ViewModel` / `LowLevelFields_ViewTests` | Boolean, integer, string, optional Boolean, list and record fields, including extra fields on list, table and tree rows. `MyAdditions` contains `MyFlag`, `MyName` and the string list `Infos`. |

Excerpt (`Labels_ViewModel`). The letters under each widget are the supported features: `T` text (`T*` multi-line), `t` tooltip, `tc` text color, `E` enabled, `V` visibility:

```
viewmodel Labels_ViewModel with test Labels_ViewTest  {
  widgets {
    label Test  test
    T E V
    label MultiLine  Line1

    T*               Line2
    label WithToolTip  Info tooltip
    T t
    label WithTextColor  Info
    T tc
    label OnlyVisibility  StaticText
    V
  }
  ...
}
```

**Default values.** The text after a widget name (`test`, `Line1 / Line2`, `Info tooltip`, `StaticText`) is the feature's **default value**, such as `defaultText`, `defaultToolTipText`, `defaultColorCode`, `defaultIsChecked`, `defaultImage`, `defaultEntries` or `defaultSelectedEntry`. Defaults make the ViewModel description read like a mock-up of the view. They also feed the test editors: a button check without a text expectation shows the button's default text, as in `then Ok  Test  ⟶ ...` and `Login   Login   ⟶ is enabled`. For a **fixed-choice combo box** (`e-` in `ComboBoxes_ViewModel`), the default entries are the closed choice set. `MyOptionsWithFixedChoices` lists `Green`, `Yellow` and `Red`, which become the generated enum `ComboBoxes_ViewModelMyOptionsWithFixedChoicesOption` and the choices offered by `select entry`. Text and checked-state defaults do not initialize fields in the generated ViewModel. The generated `Labels_ViewModel` and `Buttons_ViewModel` classes contain neither `StaticText` nor `OK`, and `CheckCommand_ViewModel` does not initialize `MyCheckBox1` to `true` (`defaultIsChecked = TRUE`).

In depth: [Widgets and Sub-Components](Widgets-and-Sub-Components), [Row and Tree Widgets](Row-and-Tree-Widgets), [Test Assertions (Then)](Test-Assertions-Then), [Type System](Type-System) (fields and records).

### 2.2 `commands` — invoking an action

Each of the eight examples has a `<stem>_ViewModel` and a `<stem>_ViewTests` root. The remaining root, `CommandEnum`, declares `Value1` and `Value2` for the generic command. [Command definitions and suites](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L3703-L5237)

| Root stem | Call to look for |
|---|---|
| `LoadCommand` | Load with or without a parameter. |
| `ClickCommand`, `CheckCommand`, `FillTextCommand` | Click a button, check a checkbox or enter text in a text box or combo box. |
| `SelectEntryCommand` | Select a combo-box entry or a radio-button option. |
| `SelectRowCommand` | Select rows by index or string handle in a list, table or tree. The suite also covers multiple selection. |
| `RowBasedCommand` | Check a list-row checkbox, select a table-row combo-box entry, fill a tree-row text box or click its button. The ViewModel also declares a checkbox command that omits its row-handle parameter. |
| `GenericCommands` | Invoke `myCommand("Foo", false, Arrays.asList("A", "B"), CommandEnum.Value1)` in generated Java. |

Excerpt (`CheckCommand_ViewModel` and `CheckCommand_ViewTests`). The check commands belong to the checkboxes but are listed in the `commands` section:

```
viewmodel CheckCommand_ViewModel with test CheckCommand_ViewTests  {
  widgets {
    checkbox MyCheckBox1  ⟦1⟧
     C
    checkbox MyCheckBox2  ⟦2⟧
     C
  }

  commands {
    << ... >>
    check command MyCheckBox1
    check command MyCheckBox2
  }
  ...
}

feature test suite CheckCommand_ViewTests for viewmodel CheckCommand_ViewModel  {

  scenario: Check CheckBox

  given no context

   when check MyCheckBox1 [x]
    and uncheck MyCheckBox2 [ ]

   then assert nothing
}
```

In depth: [Commands and Operations](Commands-and-Operations), [Test Actions (When)](Test-Actions-When), [Row and Tree Widgets](Row-and-Tree-Widgets) (row-based commands).

### 2.3 `context` — preparing test data

Six ViewModels and nine suites cover the following inputs. The suites share a ViewModel where two examples exercise different uses of the same context. [String and XML file examples](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L5390-L5507) · [Data tables and second string suite](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L5615-L5745) · [Paths, XML elements, references and naming](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L6234-L6437)

| ViewModel | Suites | What to inspect |
|---|---|---|
| `StringContext_ViewModel` | `StringContext_ViewTests`, `StringContext2_ViewTests` | Explicitly and implicitly named `SimpleStringContext` inputs. The second suite passes `Alice, Bob, Charlie`. |
| `XmlElementContext_ViewModel` | `XmlElementContext_ViewTests` | XML with implicit or explicit context names, passed through `SetXmlElementContext`. |
| `XmlFileContext_ViewModel` | `XmlFileContext_ViewTests` | The inline example passes content to `SetXmlFileContext`. The external-file example passes a filename to `SetXmlExternalFileContext("XmlFile_ExternalFile.xml")`. |
| `DataPathContext_ViewModel` | `DataPathContext_ViewTests` | Explicit and implicit context names for `resource:/elements/myelement`. |
| `DataTableContext_ViewModel` | `DataTableContext_ViewTests`, `DataTableContext_ViewTests_Naming` | Pass the same two-column table to a custom setter (`SetIdAndName`) or the text, JSON or XML setter. The naming suite exercises implicit names, equal table contents, duplicate names and references. |
| `ContextReference_ViewModel` | `ContextReference_ViewTests`, `ContextReference_ViewTests_OtherSuite` | Reuse `baseContext` within a suite and from two scenarios in another suite. |

Excerpt (`StringContext_ViewTests`): an explicitly named and an implicitly named string context:

```
feature test suite StringContext_ViewTests for viewmodel StringContext_ViewModel  {

  scenario: SimpleStringContext

    given alice_bob_charlie = Alice, Bob, Charlie

     when do nothing

     then assert nothing

  scenario: SimpleStringContext (implicit name)

    given Alice, Bob, Charlie

     when do nothing

     then assert nothing
}
```

In depth: [Test Contexts (Given)](Test-Contexts-Given).

### 2.4 `datadriven` (`DataDrivenViewModel` + `DataDrivenTests`)
Uses a `ScenarioDataTable` (`ID`, `Name`, `Age`, `Description` with rows `Max_22` and `Alice_34`) bound via `ScenarioExamplePlaceholderAttribute` into:
* `XmlElementContext` (`<Person name="..." age="..."></Person>`)
* `LoadViewModel` argument (`name`)
* `TableViewCheck` cell expectations (`Name`, `Id`, `Description`)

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
}
```

For example, the `Alice_34` row supplies `<Person name="Alice" age="34"></Person>`, calls `loadViewModel("Alice")` and expects one result row with `Alice`, `Alice_34` and `Alice is even older`. The two example rows produce two tests. In depth: [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios). [Data-driven model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L6909-L7156) · [Generated Java tests](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/DataDrivenViewModel_DataDrivenTests_DataDrivenTable_DataDriven_Tests_Test.java)

### 2.5 `dependencies`, `dependencies.calls` and `dependencies.subscope`

The five ViewModels have five suites. Two further roots, the `SimpleDependencies` registry and the enum `MyEnum` (values `A` and `B`), supply shared declarations. [Dependency models and suites](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L6438-L6908)

| ViewModel / suite | What the scenario demonstrates |
|---|---|
| `SimpleDependency_ViewModel` / `SimpleDependency_ViewModelTests` | Call the locally declared `MessageBus.OnMessage` and the registry dependency `Logger.Log` through the test environment. `Logger` supports spying on `Log`, `LogMultiple` and `LogWithResult`. |
| `ViewModelDependency_ViewModel` / `ViewModelDependency_ViewModelTests` | Invoke `LoadViewModel` on a dependent `SimpleDependency_ViewModel` and verify a recorded call using its generated spy. |
| `ViewDependencyViewModel` / `ViewDependencyViewModelTests` | A view callback declares `Refresh`, `ConfirmDeletion`, `AskForEnum` and `GetSomeResultList`. One scenario invokes `Refresh`. Another models a stub for `AskForEnum`, then invokes `ConfirmDeletion`. Its generated Java test calls `SetDependencyStubContext()` and has no result assertion. |
| `VerifyDependencyCallViewModel` / `VerifyDependencyCallViewModelTests` | Four scenarios specify one `Logger.Log` call with any argument, one with `"my log"`, the argument at call index 3, or three to six calls with `"my log"`. |
| `RepeatUsageDependency_ViewModel` / `RepeatUsageDependency_ViewModelTests` | In the nested `subscope` package, call a locally declared `MessageBus` and reuse the parent package’s `Logger`. |

Excerpt (`SimpleDependency_ViewModel`): a locally declared dependency and a reference to the registry dependency `Logger`:

```
viewmodel SimpleDependency_ViewModel with test SimpleDependency_ViewModelTests  {
  state {
    bool MyBool
  }

  commands {
    load view model command LoadViewModel {
      string Path
    }
  }

  dependencies
    dependency MessageBus {
      operation OnMessage (
        int messageId,
        list<string> names )
      operation Foo ( bool bar ) → bool
    }
    ref Logger
}
```

**Call tracking (mocking and verification).** A dependency, and also a whole ViewModel used as a dependency, can be marked **supports call tracking (spy)** (property `supportsSpying` of `IReferenceableDependency`). The checkbox is shown in the inspector of a `dependency`, a `view callback` and a `viewmodel`, not in the main editor. In the sandbox two roots set it: the registry dependency `Logger` in `SimpleDependencies` and the ViewModel `SimpleDependency_ViewModel`.

For a spied dependency the generator emits an additional `<Name>Spy` class next to the dependency (`dependencies/LoggerSpy.{java,h,cpp,cs,alf}`, `dependencies/SimpleDependency_ViewModelSpy.*`). The spy implements or extends the original, records every call in a `<Operation>CallInfos` list with one `<Operation>CallInfo` per call, and forwards to an optional wrapped instance (`setWrapped`). The test environment then hands out the spy type, for example `public abstract SimpleDependency_ViewModelSpy getSimpleDependency_ViewModel();` in `ViewModelDependency_ViewModelTestEnvironment`. A **verify call** assertion (`DependencyCallAssertion`) reads these lists:

```
feature test suite VerifyDependencyCallViewModelTests for viewmodel VerifyDependencyCallViewModel  {

  scenario: Verify dependency call any
    given no context
     when do nothing
     then verify called Logger.Log ( string message == any ) [1 time]

  scenario: Verify dependency call at index 3
    given no context
     when do nothing
     then verify called Logger.Log ( string message == "my log" ) [3]

  scenario: Verify dependency call 3-6
    given no context
     when do nothing
     then verify called Logger.Log ( string message == "my log" ) [3..6 times]
}
```

```java
public void then_call_Logger_Log_any_() {
  LoggerSpy spy = this.testEnvironment.getLogger();
  Assert.assertEquals("Expected that Logger.Log was called exactly 1 times, but was " + Integer.toString(spy.LogCallInfos.size()), Integer.valueOf(1), Integer.valueOf(spy.LogCallInfos.size()));
}
```

`ViewModelDependency_ViewModelTests` shows the same for a ViewModel dependency: `when call dependency SimpleDependency_ViewModel.LoadViewModel("MyPath")` drives the dependent ViewModel, and `then verify called SimpleDependency_ViewModel.LoadViewModel ( string Path == "MyPath" ) [1 time]` checks the recorded call. Stubbing return values of a view callback (`DependencyStubContext`) is shown in `ViewDependencyViewModelTests`.

In depth: [Dependencies and View Callbacks](Dependencies-and-View-Callbacks), [Test Assertions (Then)](Test-Assertions-Then) (`verify call`).

### 2.6 `bindings` (`NameBinding_ViewModel`, `FileNameBinding_ViewModel`, `CustomTypeInfoEnum`)
These three roots customize generated identifiers, namespaces and filenames. [Name and filename examples](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L5238-L5389) · [Enum conversion binding](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L7157-L7174)

* **`NameBinding_ViewModel`**: Sets `namespace = "mybindings"`, `CustomPropertyNameBinding` (`mText`/`getCustomText`, `mEnabled`/`getCustomEnabled`, `rows`, `handle`, `updatingFlag`, `level`, `RowText`/`GetRowText`), `CustomTypeNameBinding` (`MyCustomRow`), and `CustomOperationNameBinding` (`OkClicked()`). The `updatingFlag` binding has no visible effect here, because the model has no generation config with `generateTableUpdatingProperties`.
* **`FileNameBinding_ViewModel`**: Uses `CustomFileNameBinding = "CustomFileNameBinding"` and `CustomTypeNameBinding = "ViMoTestFileNameBinding"`, generating `CustomFileNameBinding.h`/`.cpp` (with `class ViMoTestFileNameBinding`) in C++, and `ViMoTestFileNameBinding.java` / `ViMoTestFileNameBinding.cs` / `ViMoTestFileNameBinding.alf` in Java/C#/ALF.
* **`CustomTypeInfoEnum`**: Uses `EnumToStringOperationInfo` (`namespace = "customtypeinfo_namespace"`, `customOperationName = "ConvertMyEnumToStr"`, `CustomFileNameBinding = "MyCustomTypeInfoEnumValuesFile"`), generating `ConvertMyEnumToStr.java` and `MyCustomTypeInfoEnumValuesFile.hpp`.

Excerpt (`NameBinding_ViewModel`, editor view). Name bindings appear as annotations such as `@customOperationName`. The `namespace` is edited in the inspector, so it does not appear here:

```
viewmodel NameBinding_ViewModel {
  widgets {
    label Empty  <empty>
     T  E
    tree view MyElements    Value
    ...
    button Ok   OK
  }

  commands {
    load view model command LoadViewModel
    @customOperationName 'OkClicked'
    click command Ok
  }
}
```

**Namespaces.** `ViewModel`, `ViewModelFeatureTestSuite`, `RecordType`, `EnumType`, the dependency concepts (`StandardDependency`, `ViewCallbackDependency`), `ComboBoxWidget`, `RadioButtonGroupWidget`, the row features and `EnumToStringOperationInfo` implement `ICanHaveCustomNamespace`. The inspector shows `virtual package:` and `namespace:` together. An empty namespace displays the placeholder `<virtualPackage>`, because the effective namespace (`getEffectiveNamespace`) falls back to an enclosing node's namespace and then to the virtual package. In the checked-in sandbox output the explicit namespace only reaches the C++ code:

| Root | Setting | Java | C++ | C# | ALF |
|---|---|---|---|---|---|
| `NameBinding_ViewModel` | `namespace = mybindings`, virtual package `bindings` | `package de.vimotest.sandbox.bindings;` | `namespace mybindings` | `namespace bindings` | `namespace bindings ;` |
| `CustomTypeInfoEnum` (enum-to-string info) | `namespace = customtypeinfo_namespace` | `package de.vimotest.sandbox.bindings.enumtostring;` | `namespace customtypeinfo_namespace` (`MyCustomTypeInfoEnumValuesFile.hpp`) | `namespace bindings.enumtostring` | `namespace bindings:: enumtostring ;` |

In depth: [Name Bindings](Name-Bindings).

---

## 3. Generation Configuration Examples

This section walks through the four example models. The complete list of `GenerationConfig` switches and their effects is in [Generation Config](Generation-Config). The configuration models set no virtual packages.

Each dedicated model contains a `GenerationConfig` root and a ViewModel. The parameter-object and record models each add one test suite. The record model also defines its record type. The split-controller model has two suites for the same ViewModel.

| Model | `GenerationConfig` Flag | Without this setting | Configured Behavior |
|---|---|---|---|
| `de.vimotest.generationConfig.capitalizedGetterSetterNames` | `capitalizeOperationNames = true` | `get...()` (`camelCase`) | `Get...()` (`PascalCase`) across Java, C++, C# |
| `de.vimotest.generationConfig.parameterObject` | `useParameterObjects = true` | Individual command parameters | Nested parameter object class/struct per command (`LoadViewParams`, `CheckParams`) |
| `de.vimotest.generationConfig.recordAsClass` | `generateRecordAsEncapsulatedClass = true` | Public fields + constructors (`MyAdditions` struct/class) | Encapsulated `class` with `private` fields and `get...()` accessors (`MyRecordObject`) |
| `de.vimotest.generationConfig.separateViewModelController` | `separateControllerViewModel = true` | Combined ViewModel holding both state and commands | Separate classes for state (`MyViewModel`) and commands (`MyViewController`) |

### 3.1 `capitalizedGetterSetterNames`

Models `CapitalizedGetterNames_ViewModel` with checkbox `MyFlag` (custom visibility field `myVisibility`) and list `MyElements` (custom `myRows` and `myRowHandle`). [Capitalization model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.generationConfig.capitalizedGetterSetterNames.mps) · [Generated Java example](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/generationConfig/capitalizedGetterSetterNames/CapitalizedGetterNames_ViewModel.java)

```java
// Default (e.g. LoginViewModel.java)
public Boolean getIsShowPasswordCheckBoxChecked() { return this.isShowPasswordCheckBoxChecked; }

// With capitalizeOperationNames = true (CapitalizedGetterNames_ViewModel.java)
public Boolean GetIsMyFlagCheckBoxChecked() { return this.isMyFlagCheckBoxChecked; }
public Boolean GetMyVisibility() { return this.myVisibility; }
public List<CapitalizedGetterNames_ViewModelMyElementsRow> GetMyRows() { return this.myRows; }
```
The same `Get...()` naming applies in C++ (`virtual bool GetIsMyFlagCheckBoxChecked();`) and C# (`public virtual bool GetIsMyFlagCheckBoxChecked()`).

### 3.2 `parameterObject`

Models `ParameterObjectCommand_ViewModel` with a 3-parameter `LoadViewModel(Value1: String, Value2: Boolean, Value3: Int)` (annotated with `CustomTypeNameBinding = "LoadViewParams"`) and checkbox `MyFlag` check command (annotated with `"CheckParams"`). Its suite also unchecks `MyFlag` using `CheckParams(false)`. [Parameter-object model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.generationConfig.parameterObject.mps) · [Generated Java example](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/generationConfig/parameterObject/ParameterObjectCommand_ViewTests_Test.java)

* **Java (`ParameterObjectCommand_ViewModel.java`)**: Generates `public static class LoadViewParams` and `public static class CheckParams` with public fields and constructors, and methods `loadViewModel(LoadViewParams parameters)` / `myFlagCheckBoxChecked(CheckParams parameters)`.
* **C++ (`ParameterObjectCommand_ViewModel.h`)**: Generates nested `struct LoadViewParams { std::string Value1; bool Value2; int Value3; };` and `struct CheckParams { bool isChecked; };`.
* **C# (`ParameterObjectCommand_ViewModel.cs`)**: Generates nested `public struct LoadViewParams` and `public struct CheckParams`.
* **Generated Test (`ParameterObjectCommand_ViewTests_Test.java`)**:
  ```java
  public void when_LoadViewModel() {
    ParameterObjectCommand_ViewModel.LoadViewParams loadViewModelParameters =
        new ParameterObjectCommand_ViewModel.LoadViewParams("A", true, 42);
    this.sut.loadViewModel(loadViewModelParameters);
  }
  ```

### 3.3 `recordAsClass`

Models `RecordType MyRecordObject` (`Flag: Boolean`) used as field `Object` in `RecordAsClass_ViewModel`, with `generateRecordAsEncapsulatedClass` enabled. The unconfigured `MyAdditions` record in `widgetassertions` illustrates the default field access. Its suite `RecordAsClass_ViewTests` expects the nested `Flag` to be true. [Record model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.generationConfig.recordAsClass.mps) · [Generated Java example](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/generationConfig/recordAsClass/RecordAsClass_ViewTests_Test.java)

| Target | Default (`MyAdditions`) | `generateRecordAsEncapsulatedClass = true` (`MyRecordObject`) |
|---|---|---|
| **Java** | `public class MyAdditions` with `public Boolean MyFlag;`, `public String MyName;`, constructors | `public class MyRecordObject` with `private Boolean Flag;` and `public Boolean getFlag()` |
| **C++** | `struct MyAdditions { bool MyFlag; ... };` | `class MyRecordObject { public: virtual bool getFlag(); private: bool Flag; };` |
| **C#** | `public struct MyAdditions` with `public` fields + constructors | `public class MyRecordObject` with `private bool Flag;` and `public virtual bool getFlag()` |
| **Test Assertion** | `actualMyAdditions.MyFlag` (direct field access) | `actualMyRecordObject.getFlag()` (getter invocation) |

### 3.4 `separateViewModelController`

Models `SeparateViewModelController_ViewModel` with `CustomTypeNameBinding`: `"MyViewController"` on the `ViewModelCommandSection` and `"MyViewModel"` on the `ViewModel` itself, plus two test suites (`SeparateViewModelController_ViewTests` and `SeparateViewModelController_2_ViewTests`). Both suites load the controller and uncheck `MyFlag`. [Split-controller model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.generationConfig.separateViewModelController.mps) · [Generated Java example](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/generationConfig/separateViewModelController/SeparateViewModelController_ViewTests_Test.java)

* **Split Artifacts**:
  * `MyViewModel` (Java/C++/C#): State-only class (`getIsMyFlagCheckBoxChecked()`).
  * `MyViewController` (Java `abstract class`, C++ class with `virtual ~MyViewController() = default`, C# `abstract class`): Command-only class (`loadViewModel()`, `myFlagCheckBoxChecked(isChecked)`).
* **Test Environment (`SeparateViewModelController_ViewModelTestEnvironment`)**: Replaces single `BuildSut()` with:
  ```java
  public abstract MyViewController BuildSutViewController();
  public abstract MyViewModel GetViewModel();
  ```
* **Test Lifecycle (`SeparateViewModelController_ViewTests_Test.java`)**: Separates `sutViewController` (for `when_*` actions) and `sutViewModel` (populated via `this.RetrieveViewModel()` after `when_*` steps):
  ```java
  @Test
  public void test_MyTest_given_empty_context_when_LoadViewModel_and_uncheck_MyFlag_then_() throws Exception {
    this.given_empty_context();
    this.BuildSut();         // this.sutViewController = this.testEnvironment.BuildSutViewController();
    this.when_LoadViewModel();
    this.when_uncheck_MyFlag();
    this.RetrieveViewModel(); // this.sutViewModel = this.testEnvironment.GetViewModel();
  }
  ```

---

## 4. Multi-Target Verification Scripts (`scripts/java`, `scripts/cpp`, `scripts/csharp`)

After MPS builds the language and runs its checks, CI uploads the generated sources as the `vimotest-sandbox-code` artifact. Three downstream jobs download the artifact and build the target projects. [Workflow](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/.github/workflows/workflow-build.yaml)

### Packaging (`packageGeneratedCode`)
`packageGeneratedCode` reads `build/artifacts/mps-vimotest/tests/de.vimotest.sandbox-src.jar` and writes the following directories under `build/code-gen/sandbox/`. [Packaging script](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/gradle/sandbox/package-generated-code.gradle)

| Directory | Packaged contents |
|---|---|
| `java/` | The Java build script and generated `.java` files. Files containing `org.junit.jupiter` go under `src/test/java`. The other files stay under `src/main/java`. |
| `cpp/` | `CMakeLists.txt` alongside the generated `.cpp`, `.h`, `.hpp` and `.cmake` files. |
| `csharp/` | `Sandbox.csproj` and `Sandbox.sln` with the generated `.cs` files under `src/`. The SDK project picks up the sources from that directory. |
| `alf/` | Readable `.alf` files with intermediate directories collapsed. |

### Target Build Configurations

| Target | Gradle task | What CI builds |
|---|---|---|
| **Java** | `buildJavaSandboxProject` | Gradle `assemble` compiles the main sources and produces the JAR. CI uses JDK 21 with Java 8 source compatibility. The generated test sources belong to the separate Gradle test source set, configured with Jupiter and Vintage 5.7.0 and Platform Launcher 1.7.0. [Gradle task](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/gradle/sandbox/make-project-sandbox-java.gradle) · [Java project](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/scripts/java/build.gradle) |
| **C++** | `buildCppSandboxProject` | CMake configures and builds the C++17 library `sandbox_lib` and the GoogleTest 1.17.0 executable `sandbox_tests`. The project includes the main sandbox, LoginView, parameter-object and split-controller sources and tests, plus the capitalization example’s sources. The record-as-class model is outside this CMake build. [CMake project](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/scripts/cpp/CMakeLists.txt) |
| **C#** | `buildCsharpSandboxProject` | `dotnet build Sandbox.sln` compiles the generated classes and test suites together for .NET 9 with MSTest.TestFramework 3.6.0. [Gradle task](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/gradle/sandbox/make-project-sandbox-csharp.gradle) · [C# project](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/scripts/csharp/Sandbox.csproj) |

These target jobs stop after the builds. To see generated scenarios execute against an application, follow the [Task Manager walkthrough](Sample-TaskManager#running-the-sample).

## See also

- [Generation Config](Generation-Config), [Name Bindings](Name-Bindings), [Dependencies and View Callbacks](Dependencies-and-View-Callbacks)
- [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios), [Test Assertions (Then)](Test-Assertions-Then), [Row and Tree Widgets](Row-and-Tree-Widgets)
- [Coverage Analysis](Coverage-Analysis)
