# Sample: Sandbox & Generation Configurations

This page is a guided tour of the sandbox solution `de.vimotest.sandbox` for users who look for a working example of a particular feature, and for integrators who want to see how a generation setting changes the generated API. Each section names the roots to open in MPS and the generated files to compare; the concepts themselves are explained on the linked topic pages.

The solution has six models with 90 top-level roots: `de.vimotest.examples.loginview` (4 roots, walkthrough on [Sample LoginView](Sample-LoginView)), the main model `de.vimotest.sandbox` (73 roots, [section 2](#2-main-sandbox-devimotestsandbox)) and four `de.vimotest.generationConfig.*` models (13 roots, [section 3](#3-generation-configuration-examples)). The solution's generator facet selects the generation plan `ViMoTestGenPlanMain`, so the checked-in `source_gen` folder contains ALF, Java, C++ and C# output for every model ([Devkits and GenPlans](Devkits-and-GenPlans#how-a-plan-is-attached-to-a-model)). How CI packages and compiles this output: [Build and Headless Generation](Build-and-Headless-Generation#compiling-the-generated-sandbox-code). [Model directory](https://github.com/vimotest/mps-vimotest/tree/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models) · [Generated sandbox output](https://github.com/vimotest/mps-vimotest/tree/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest)

**Contents:** [1. LoginView](#1-loginview-example-devimotestexamplesloginview) · [2. Main sandbox](#2-main-sandbox-devimotestsandbox) ([2.0 Organisation](#20-how-the-sandbox-is-organised), [2.1 widgetassertions](#21-widgetassertions--widget-state-and-typed-fields), [2.2 commands](#22-commands--invoking-an-action), [2.3 context](#23-context--preparing-test-data), [2.4 datadriven](#24-datadriven-datadrivenviewmodel--datadriventests), [2.5 dependencies](#25-dependencies-dependenciescalls-and-dependenciessubscope), [2.6 bindings](#26-bindings-namebinding_viewmodel-filenamebinding_viewmodel-customtypeinfoenum)) · [3. Generation configuration examples](#3-generation-configuration-examples) ([3.1](#31-capitalizedgettersetternames), [3.2](#32-parameterobject), [3.3](#33-recordasclass), [3.4](#34-separateviewmodelcontroller))

---

## 1. LoginView Example (`de.vimotest.examples.loginview`)

A login form with text boxes, a checkbox, a button and an error label, tested with an empty and an XML element context, a traceability link and short test names. The complete walkthrough from the editor to the Java, C++ and C# output is on [Sample LoginView](Sample-LoginView).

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

Each virtual package becomes its own package or namespace and output directory, so names such as `LoadViewModel` can repeat across examples; `Buttons_ViewModel` (`widgetassertions`), for example, generates `package de.vimotest.sandbox.widgetassertions;` in Java and `namespace widgetassertions` in C++ and C#. The rules are described in [ViewModel Description DSL](ViewModel-Description-DSL#virtual-packages-and-namespaces).

Every ViewModel has at least one feature test suite that names it in its header; the ViewModel header lists the linked suites of the same model ([Link to test suites](ViewModel-Description-DSL#link-to-test-suites)). Suites that target the same ViewModel share one Test Environment, for example `ContextReference_ViewTests` and `ContextReference_ViewTests_OtherSuite` both use `ContextReference_ViewModelTestEnvironment`. The same link drives [Coverage Analysis](Coverage-Analysis): right-click a ViewModel and choose **Analyse ViewModel Coverage**.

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

The text after a widget name (`test`, `Line1 / Line2`, `Info tooltip`, `StaticText`) is the feature's default value; what defaults are for and why they do not initialize generated fields is explained in [ViewModel Description DSL](ViewModel-Description-DSL#default-values).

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

`Logger` in `SimpleDependencies` and the ViewModel `SimpleDependency_ViewModel` support call tracking, so the generator emits `LoggerSpy` and `SimpleDependency_ViewModelSpy`; how spies record calls is described in [Dependencies and View Callbacks](Dependencies-and-View-Callbacks#call-tracking-spies). `VerifyDependencyCallViewModelTests` reads the recorded calls with `verify called`:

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

`ViewModelDependency_ViewModelTests` does the same for a ViewModel dependency, and `ViewDependencyViewModelTests` models a stub for a view callback. The generated verification and stub code has current limitations; see [Known Issues](Known-Issues#generated-tests).

In depth: [Dependencies and View Callbacks](Dependencies-and-View-Callbacks), [Test Assertions (Then)](Test-Assertions-Then#dependency-call-verification).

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

In the checked-in output the explicit namespaces reach only the C++ code (`namespace mybindings`, `namespace customtypeinfo_namespace`); Java, C# and ALF keep the virtual package. Namespace resolution and all binding effects: [Name Bindings](Name-Bindings).

---

## 3. Generation Configuration Examples

Each of the four models switches on one `GenerationConfig` setting next to a small ViewModel, so its output can be compared with the default output of the main sandbox. What each switch does and how switches combine is described in [Generation Config](Generation-Config#switch-reference). The configuration models set no virtual packages; each contains a `GenerationConfig` root and a ViewModel, the parameter-object and record models add one test suite, the record model also defines its record type, and the split-controller model has two suites for the same ViewModel.

| Model | Switch | Compare |
|---|---|---|
| `de.vimotest.generationConfig.capitalizedGetterSetterNames` | `capitalizeOperationNames` | `CapitalizedGetterNames_ViewModel` with any default ViewModel, e.g. `LoginViewModel` |
| `de.vimotest.generationConfig.parameterObject` | `useParameterObjects` | `ParameterObjectCommand_ViewModel` and its suite with `LoadCommand_ViewModel` / `CheckCommand_ViewModel` |
| `de.vimotest.generationConfig.recordAsClass` | `generateRecordAsEncapsulatedClass` | `MyRecordObject` with the default record `MyAdditions` (`widgetassertions`) |
| `de.vimotest.generationConfig.separateViewModelController` | `separateControllerViewModel` | `MyViewModel` + `MyViewController` and their Test Environment with any default ViewModel |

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

The C++ output of this model is generated but not compiled by the sandbox CMake project ([Known Issues](Known-Issues#c-output-of-recordasclass-is-not-compiled)).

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

## See also

- [Sample LoginView](Sample-LoginView), [Sample Task Manager](Sample-TaskManager)
- [Generation Config](Generation-Config), [Name Bindings](Name-Bindings), [Dependencies and View Callbacks](Dependencies-and-View-Callbacks)
- [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios), [Test Assertions (Then)](Test-Assertions-Then), [Row and Tree Widgets](Row-and-Tree-Widgets)
- [Build and Headless Generation](Build-and-Headless-Generation): sandbox build scripts and CI
- [Integrating Generated Code](Integrating-Generated-Code)
