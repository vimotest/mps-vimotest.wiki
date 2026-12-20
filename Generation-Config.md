# Generation Config

A **generation config** (`GenerationConfig`) is a root node that holds eight Boolean switches. They change the shape of the code that ViMoTest generates for the ViewModels and test suites in the same model: operation naming, command signatures, class splitting, abstract classes, record encapsulation, extra flag properties, C++ reference locals and test method names. A **generation config reference** (`GenerationConfigRef`) lets a model reuse a config that is defined in another model. A model without either root is generated with every switch off.

Both concepts belong to the language `de.vimotest.viewmodel` (virtual folder `util`). Neither one produces any code itself: the ViewModel generator drops both roots (`abandon roots` in the mapping configuration `main`) and only reads their values.

**Contents**

- [Creating a config](#creating-a-config)
- [Switch reference](#switch-reference)
- [The switches in detail](#the-switches-in-detail)
- [Lookup and scoping rules](#lookup-and-scoping-rules)
- [Interplay between switches](#interplay-between-switches)
- [See also](#see-also)

## Creating a config

Add a root of the concept **generation config** to the model that contains your ViewModels and test suites. The model needs the `de.vimotest.viewmodel` language, which the ViMoTest devkit provides (see [Devkits and GenPlans](Devkits-and-GenPlans)). The editor shows one checkbox per switch. Toggle a switch by clicking its checkbox (the `[x]`/`[ ]` cell). This is the config of the model `de.vimotest.generationConfig.parameterObject`, as the editor renders it:

```
name generation config:
  [ ] capitalize operations (command, getter methods)
  [x] use parameter objects for command parameters
  [ ] generate separated ViewModel controller (for commands)
  [ ] generate abstract ViewModel
  [ ] generate table updating flag property
  [ ] generate rows as reference lists (C++)
  [ ] generate records as encapsulated classes
  [ ] generate short testcase names
```

To share a config between several models, define it once and add a **generation config reference** root to each of the other models. Its editor reads `reuse <config> from <model>[.<virtual folder>]`. The part after `from` is read-only and shows the model, plus the virtual folder if the referenced config root has one. The model that holds the config must be imported, so the reference can resolve.

## Switch reference

All switches are `boolean` properties of `GenerationConfig`. If the property is not set, or no config exists, the switch is **off**.

| Editor label | Property | Default | Read by | Targets affected |
|---|---|---|---|---|
| capitalize operations (command, getter methods) | `capitalizeOperationNames` | off | ViewModel and testing generators (name helpers), editor | Java, C++, C# |
| use parameter objects for command parameters | `useParameterObjects` | off | ViewModel and testing generators, `ICommand` behavior | Java, C++, C# |
| generate separated ViewModel controller (for commands) | `separateControllerViewModel` | off | ViewModel and testing generators, `ViewModelCommandSection` behavior | Java, C++, C# |
| generate abstract ViewModel | `generateAbstractViewModel` | off | ViewModel generator | Java, C++, C# |
| generate table updating flag property | `generateTableUpdatingProperties` | off | ViewModel generator, editor | Java, C++, C# |
| generate rows as reference lists (C++) | `generateRowsAsReferenceLists` | off | testing generator only | effectively C++ only |
| generate records as encapsulated classes | `generateRecordAsEncapsulatedClass` | off | ViewModel and testing generators | Java, C++, C# |
| generate short testcase names | `generateShortTestCaseNames` | off | testing generator (name helper) | Java, C++, C# |

The ViMoTest generators produce ALF (ALFI) code, and ALFI turns it into Java, C++ and C#. Every switch therefore acts on the ALF model, and all three targets follow. `generateRowsAsReferenceLists` is the exception, because only the C++ output uses the flag it sets (see below).

Each switch has a short `doc` text in the language structure. These are the texts as written:

| Property | Concept documentation |
|---|---|
| `capitalizeOperationNames` | Controls if generated operation names are capitalized or decapitalized. This includes command and getter operations. |
| `useParameterObjects` | Controls if command parameters are composed into parameter objects |
| `separateControllerViewModel` | Controls if a separate controller class for commands is generated |
| `generateAbstractViewModel` | Controls if an abstract ViewModel class shall be generated, where only getters are declared |
| `generateTableUpdatingProperties` | Controls if table updating flags are generated |
| `generateRowsAsReferenceLists` | Controls if rows of ViewModels are generated as reference (only relevant in certain languages like C++ `vector<...>&`) |
| `generateRecordAsEncapsulatedClass` | Controls if records are generated as encapsulated classes (with getters/setters), instead of simple structures (public properties) |
| `generateShortTestCaseNames` | Controls if testcase names are only based on scenario names |

Two of these texts promise more than the generator does. `generateRecordAsEncapsulatedClass` produces getters only, without setters. `generateRowsAsReferenceLists` changes only a local variable in the generated tests, not the ViewModel. The subsections below give the details.

## The switches in detail

The [sandbox walkthrough](Sample-Sandbox-and-GenConfigs#3-generation-configuration-examples) tours four of the switches through their dedicated example models. The subsections below give the full rules for every switch. Paths to generated files are relative to `solutions/de.vimotest.sandbox/source_gen/de/vimotest/`.

### capitalize operations (`capitalizeOperationNames`)

**Effect.** The generator puts every generated operation name through one rule. With the switch on, the first letter is upper-case (`NameUtil.capitalize`). With it off, the first letter is **forced to lower case** (`NameUtil.decapitalize`), so a command named `LoadViewModel` becomes `loadViewModel()` by default. The rule covers:

- getters of widget features, custom features (row handle, updating flag, tree level), state fields and record fields, in the ViewModel class and in the row classes;
- widget command operations (`<widget><Command>`, for example `myFlagCheckBoxChecked`) and named commands such as `LoadViewModel`;
- the enum-to-string operation (`convert<Enum>ToString`);
- the dependency accessors of the generated test environment, for example `getLogger()`.

The rule does not touch names that you set explicitly. A custom operation name (`CustomOperationNameBinding`) and a custom getter name (`CustomPropertyNameBinding.customGetterName`) are used exactly as written. Attribute names are not affected either. The editor follows the switch: an empty custom getter name in a property name binding shows the placeholder `Get<FieldName>` when the switch is on and `get<FieldName>` when it is off.

**Example.** Model `de.vimotest.generationConfig.capitalizedGetterSetterNames`, root `CapitalizedGetterNames_ViewModel`. With the switch off (`examples/loginview/.../LoginViewModel.java`):

```java
public Boolean getIsShowPasswordCheckBoxChecked() { ... }
public void loadViewModel() { }
```

With the switch on (`generationConfig/capitalizedGetterSetterNames/CapitalizedGetterNames_ViewModel.java` and `.h`):

```java
public Boolean GetIsMyFlagCheckBoxChecked() { return this.isMyFlagCheckBoxChecked; }
public Boolean GetMyVisibility() { return this.myVisibility; }
public List<CapitalizedGetterNames_ViewModelMyElementsRow> GetMyRows() { return this.myRows; }
```

```cpp
virtual bool GetIsMyFlagCheckBoxChecked();
virtual std::vector<std::shared_ptr<CapitalizedGetterNames_ViewModelMyElementsRow>> GetMyRows();
```

The row class `CapitalizedGetterNames_ViewModelMyElementsRow` gets `GetHeaderLabelText()` and `GetMyRowHandle()`. Command operations follow the same rule: with the switch on, `LoadViewModel` stays `LoadViewModel()`. The example ViewModel declares no commands, so its output shows getters only.

### use parameter objects for command parameters (`useParameterObjects`)

**Effect.** Command inputs are grouped into one nested data type per command, and the operation takes a single argument named `parameters`. The default type name is the capitalized operation name plus `Parameters`, for example `LoadViewModelParameters`. A **custom type name** binding on the command overrides it; the editor shows that binding as `(Custom ParameterObject Type Name)`. The binding can only be placed on a command when this switch is on **and** the command has parameters. A constraint (`CustomTypeNameBinding` can-be-child) enforces this, and the toggle intention is not offered otherwise. The parameter object holds the command's declared parameters. For widget commands it holds the implicit value, such as `isChecked` for a check command. Generated tests build the object and pass it to the operation.

**Example.** Model `de.vimotest.generationConfig.parameterObject`, root `ParameterObjectCommand_ViewModel`:

```
commands {
  @customTypeName 'LoadViewParams' (Custom ParameterObject Type Name)
  load view model command LoadViewModel {
    string Value1
    bool Value2
    int Value3
  }
  @customTypeName 'CheckParams' (Custom ParameterObject Type Name)
  check command MyFlag
}
```

Without the switch a check command takes its value directly: `public void showPasswordCheckBoxChecked(Boolean isChecked)` (LoginView). With the switch on (`generationConfig/parameterObject/ParameterObjectCommand_ViewModel.java`):

```java
public static class LoadViewParams {
  public String Value1;
  public Boolean Value2;
  public Integer Value3;
  public LoadViewParams() { }
  public LoadViewParams(String Value1, Boolean Value2, Integer Value3) { ... }
}
public void loadViewModel(LoadViewParams parameters) { }
public static class CheckParams { public Boolean isChecked; ... }
public void myFlagCheckBoxChecked(CheckParams parameters) { }
```

C++ produces nested `struct LoadViewParams { std::string Value1; bool Value2; int Value3; };`, and C# produces nested `public struct LoadViewParams` with a constructor. The generated C++ test fills the struct with brace initialization (`ParameterObjectCommand_ViewTests.cpp`):

```cpp
ParameterObjectCommand_ViewModel::LoadViewParams loadViewModelParameters = { std::string("A"), true, 42 };
this->sut->loadViewModel(loadViewModelParameters);
```

**Commands without parameters.** The ViewModel generator applies the switch to **every** command. Its command template (`reduce_Base_Command`) tests only the switch, not whether the command has parameters. A click command, or a load or generic command without **has parameters**, therefore also gets a nested parameter type, with no fields, and the single `parameters` argument. Concretely: a click command on the button `Ok` produces an empty `OkButtonClickedParameters` type and `okButtonClicked(OkButtonClickedParameters parameters)`. The test generator builds a parameter object only when the command has parameters, so the generated test calls `okButtonClicked()` without an argument. This is a current limitation (see [Known Issues](Known-Issues)): under this switch, use only commands that have parameters, or give the hand-written ViewModel an overload without arguments. A custom type name cannot be set on such an empty type (see above).

### generate separated ViewModel controller (`separateControllerViewModel`)

**Effect.** One ViewModel produces two classes:

- The **ViewModel class** keeps the state: attributes and getters. Its command operations are omitted.
- An additional **controller class** (root rule `ViewModel --> root_mapping_ViewController`) is generated as `abstract class` and holds all command operations. Its default name is `<ViewModel name>Controller`. A **custom type name** and a **custom file name** binding on the `commands` section rename it. Both bindings are only allowed on the `commands` section while this switch is on.

When another ViewModel uses this ViewModel as a dependency, the dependency resolves to the controller class instead of the ViewModel class (mapping label `IReferenceableDependency_ClassDefinition`). The testing generator changes the test lifecycle to match:

| Default | With the switch |
|---|---|
| test environment declares `BuildSut()` returning the ViewModel | test environment declares `BuildSutViewController()` and `GetViewModel()` |
| field `sut` | fields `sutViewController` (receives the `when` actions) and `sutViewModel` (read by the `then` checks) |
| — | `RetrieveViewModel()` is called after the `when` steps and before the assertions |

**Example.** Model `de.vimotest.generationConfig.separateViewModelController`, root `SeparateViewModelController_ViewModel` (`@customTypeName 'MyViewModel'` on the ViewModel, `@customTypeName 'MyViewController'` on `commands`). Output in `generationConfig/separateViewModelController/`:

```java
public class MyViewModel {
  private Boolean isMyFlagCheckBoxChecked;
  public Boolean getIsMyFlagCheckBoxChecked() { return this.isMyFlagCheckBoxChecked; }
}
public abstract class MyViewController {
  public void loadViewModel() { }
  public void myFlagCheckBoxChecked(Boolean isChecked) { }
}
public abstract class SeparateViewModelController_ViewModelTestEnvironment {
  public abstract void Init();
  public abstract void SetEmptyContext();
  public abstract MyViewController BuildSutViewController();
  public abstract MyViewModel GetViewModel();
}
```

In C++ the controller is a plain class with `virtual ~MyViewController() = default;`. In C# it is a `public abstract class`. The generated test is shown in the [sandbox walkthrough](Sample-Sandbox-and-GenConfigs#34-separateviewmodelcontroller).

### generate abstract ViewModel (`generateAbstractViewModel`)

**Effect.** The ViewModel becomes a pure interface for a hand-written implementation:

- the ViewModel class and every generated row class are marked `abstract`;
- widget-feature getters and custom-feature getters (row handle, updating flag, tree level) become abstract, and their backing attributes and getter bodies are omitted;
- command operations become abstract;
- for state fields (`FieldStructContent`) the attribute and the getter body are omitted, but the template does not set the getter's abstract flag.

Data types are not affected: parameter objects and records generated as data types keep their attributes. ALFI renders abstract operations the same way as the generated test environments: `public abstract` in Java and C#, pure virtual (`= 0`) in C++.

**Example.** No sandbox model enables this switch. The TaskManager sample does (model `de.vimotest.examples.taskview`, see [Sample-TaskManager](Sample-TaskManager)). Its generated `TaskListViewModel.java`:

```java
public abstract class TaskListViewModel {
  public abstract List<TaskListViewModelTasksRow> getTasksTableRows();
  public abstract String getTasksTableSelectedRow();
  public abstract Boolean getIsAddNewTaskButtonEnabled();
  public abstract void loadViewModel();
  public abstract void tasksTableRowSelected(String rowHandle);
  public abstract void addNewTaskButtonClicked();
  ...
}
```

The row class `TaskListViewModelTasksRow` is likewise `abstract`, with abstract getters such as `getTaskNameLabelText()` and `getRowHandle()`. In that sample, the JavaFX application subclasses both classes by hand.

### generate table updating flag property (`generateTableUpdatingProperties`)

**Effect.** Every row-based widget (list view, table view, tree view) gets an extra Boolean **updating rows flag** (`UpdatingRowsFlagCustomFeature`, alias `updating rows flag`) on the **ViewModel class**; row classes do not get one. The flag is generated like any custom feature: a private attribute plus a getter, or only an abstract getter when `generateAbstractViewModel` is on. The default attribute name follows the boolean-feature naming rule, `is<widget name><widget type>UpdatingRowsFlag`, and the getter is `get…` of that name (or `Get…` when capitalized). A property name binding on the flag overrides the name.

Every row-based widget always contains the flag feature (cardinality 1), but the editor shows its slot only while this switch is on.

**Example.** No sandbox model enables the switch. The main sandbox model sets the custom field name `updatingFlag` on the updating flag of the tree view `MyElements` in `NameBinding_ViewModel`. Because the model has no config, the generated `NameBinding_ViewModel` contains no updating flag at all. That shows the switch, not the binding, decides whether the flag exists.

### generate rows as reference lists (C++) (`generateRowsAsReferenceLists`)

**Effect.** This switch is read only by the **testing** generator. Only the ViewModel generator decides what the getters return, and it never reads this switch, so the generated getters are unchanged. In the generated row assertion (`AssertWidgetListRowsCheckValue`), the switch sets the `isReference` flag of the local variable `actualRows`, which holds the result of the rows getter. ALFI renders a reference local as `auto&` in C++ and ignores the flag in Java (`List<…> actualRows`) and C# (`var actualRows`). The existing `auto& row0 = actualRows.at(0);` lines in the generated tests already show this rendering.

| Switch | C++ test code (`sandbox/commands/RowBasedCommand_ViewTests.cpp`) |
|---|---|
| off (sandbox) | `auto actualRows = this->sut->getMyFlagsListRows();` (copies the vector) |
| on | `actualRows` declared as a reference local (`auto&`) |

**Use it when** your hand-written C++ ViewModel returns its rows as `std::vector<…>&`, so the test binds to the ViewModel's list instead of copying it. In the C++ headers that ViMoTest generates, the getters return the vector by value, for example `virtual std::vector<std::shared_ptr<…Row>> getMyFlagsListRows();`. A non-const `auto&` cannot bind to such a return value, so you need your own getter signature to use this switch. No sandbox model enables it.

### generate records as encapsulated classes (`generateRecordAsEncapsulatedClass`)

**Effect.** Each **record type** (`RecordType`) becomes a class with private fields and public getters (root rule `RecordType --> root_mapping_RecordType_Class`) instead of a data type with public fields (`root_mapping_RecordType_DataType`). Contrary to the property's doc text, no setters and no constructors are generated. Generated test assertions call the getter (`actual….getFlag()`) instead of reading the field. The switch also turns the entry record of a combo box with separate display values (`ComboBoxEntriesFeature`, `hasSeparateDisplayValue`) into a class (`root_mapping_ComboBoxEntriesFeature_Record_Class`); see [API Reference ViewModel](API-Reference-ViewModel) for that template.

**Example.** Model `de.vimotest.generationConfig.recordAsClass`, root `MyRecordObject`:

```
record type MyRecordObject {
  bool Flag
}
```

| | Off (`MyAdditions` in the main sandbox) | On (`MyRecordObject`) |
|---|---|---|
| ALF | `datatype MyAdditions { public MyFlag : Boolean ; … }` | `class MyRecordObject { private Flag : Boolean ; public getFlag ( ) : Boolean { … } }` |
| Java | `public class MyAdditions` with public fields and two constructors | `public class MyRecordObject { private Boolean Flag; public Boolean getFlag() … }` |
| C++ | `struct MyAdditions { bool MyFlag; … };` | `class MyRecordObject { public: virtual bool getFlag(); private: bool Flag; };` |
| C# | `public struct MyAdditions` with public fields and constructors | `public class MyRecordObject { private bool Flag; public virtual bool getFlag() … }` |
| Java test | `actualMyAdditions.MyFlag` | `actualMyRecordObject.getFlag()` |
| C++ test | — | `actualMyRecordObject->getFlag()` (the ViewModel field is `std::shared_ptr<MyRecordObject>`) |

The getter name follows `capitalizeOperationNames`.

### generate short testcase names (`generateShortTestCaseNames`)

**Effect.** The name of each generated test method comes from the scenario name alone. By default the generator combines the scenario name with the given, when and then descriptions: `<scenario>_given <…> when <…> then <…>`. If a scenario has two or more when/then blocks, the short form appends the zero-based block index as ` [i]`. The result is turned into a valid identifier, and `__` is collapsed to `_`. Java test methods additionally carry the `test_` prefix.

The helper does not make the short names unique. Each test method gets a distinct name only if the scenario names in a suite differ.

**Example.** Model `de.vimotest.examples.loginview` has the switch on. Its scenario `Load View on empty context` has two when/then blocks:

| | Generated test method |
|---|---|
| On (LoginView, Java) | `test_Load_View_on_empty_context_0_()`, `test_Load_View_on_empty_context_1_()` |
| On (LoginView, C++) | `TEST_F(LoginViewModelTests, Load_View_on_empty_context_0_)` |
| On (LoginView, C#) | `public void Load_View_on_empty_context_0_()` |
| Off (main sandbox, `Buttons_ViewTests_Test.java`) | `test_Button_Enabled_given_empty_context_when_then_Ok_is_enabled_and_is_visible_and_shows_text_Test_()` |

For data-driven scenarios see [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios).

## Lookup and scoping rules

All switches are read through one helper, `GenerationConfigHelper` (behavior model of `de.vimotest.viewmodel`), which offers one static method per switch. Each method calls `getGenerationConfig(node)`, which works as follows:

1. It collects every `GenerationConfig` node in the **model of the node being generated or edited**.
2. It then collects every `GenerationConfigRef` node in that model and follows each one to its target config.
3. It returns the **first** node of both lists combined, local configs first.
4. If nothing is found, every switch reads as `false`.

The rules that follow from this:

- **Scope is the model.** A config affects the ViewModels, records and test suites of its own model only. Configs in other models are ignored, even imported ones, unless a `GenerationConfigRef` points at them. Virtual folders do not limit the scope.
- **One per model.** The checker reports the error *"Only one GenerationConfig is supported per model"* on every `GenerationConfig` and `GenerationConfigRef` root once a model has two or more of them in total.
- **Placement.** Both concepts are rootable and have no parent constraints. Place them as roots anywhere in the model; virtual folders are allowed.
- **Reference targets.** `GenerationConfigRef.ref` (cardinality 1) may point to any visible `GenerationConfig`, so import the model that defines it. Its editor shows `reuse … from <model>`.
- **Keep ViewModel and tests consistent.** Each generator reads the config of the model that holds the input node. Some test-side code depends on ViewModel-side output, so test suites and their ViewModels must see the same switch values. With `separateControllerViewModel`, for example, the test generator looks up the controller class that only exists if the ViewModel's model also has the switch. If ViewModels and tests live in separate models, share one config through a `GenerationConfigRef` in each model.

Concretely: suppose a model `app.views` defines a config with **use parameter objects** on, and a model `app.tests` holds the suites for those ViewModels without a config. The ViewModels get parameter-object signatures, but the tests are generated with plain arguments and do not match. Adding `reuse generation config from app.views` to `app.tests` aligns both.

## Interplay between switches

| Combination | Result |
|---|---|
| `capitalizeOperationNames` + any other switch | Capitalization applies to every operation the other switches generate: controller commands, record-class getters, updating-flag getters and abstract getters. |
| `separateControllerViewModel` + `generateAbstractViewModel` | The controller class is always `abstract`. With both switches its command operations become abstract as well, and the ViewModel class keeps only abstract getters. |
| `generateTableUpdatingProperties` + `generateAbstractViewModel` | The updating flag becomes an abstract getter without an attribute. |
| `useParameterObjects` + `generateAbstractViewModel` | Parameter objects remain concrete data types with public attributes; only the command operation becomes abstract. |
| `generateRecordAsEncapsulatedClass` + `generateAbstractViewModel` | Record classes go through the same field template as ViewModel state fields. Their attributes and getter bodies are omitted, but the record class itself is not marked abstract. Avoid this combination. |
| `useParameterObjects` / `separateControllerViewModel` + custom type names | The custom type name binding on a command or on the `commands` section is only allowed while the corresponding switch is on. Turning the switch off makes an existing binding invalid. |

## See also

- [Sandbox, LoginView & Generation Configs](Sample-Sandbox-and-GenConfigs#3-generation-configuration-examples): guided tour of the four example models
- [API Reference: ViewModel](API-Reference-ViewModel): `GenerationConfig`, `GenerationConfigRef` and the generator mapping
- [API Reference: Types](API-Reference-Types): record types and their generated forms
- [Name Bindings](Name-Bindings): custom type, operation, property and file names
- [Architecture and Generation Pipeline](Architecture-and-Generation-Pipeline): how the ALF output becomes Java, C++ and C#
- [Sample-TaskManager](Sample-TaskManager): an abstract ViewModel implemented by hand
