# Test Actions (When)

A **When** clause performs one action on the system under test: it triggers a widget command (click, check, fill text, select entry, select row), the same command on a widget inside a row of a list, table or tree, a parameterized ViewModel command such as `LoadViewModel`, or an operation of a dependency. Actions reference the commands that the ViewModel defines, so a scenario can only do what the ViewModel offers. This page describes each built-in action of `de.vimotest.viewmodel.testing`: editor syntax, how the target is referenced and scoped, arguments, and the generated call.

## Overview

All actions implement `ITestScenarioAction` (virtual package `test.actions.base`) and sit inside a `WhenDescriptionWithAction` wrapper ([scenario structure](ViewModel-Test-Scenario-DSL#given-when-and-then-parts)). Consecutive actions of one When/Then group are joined with `and` and executed in order.

```mermaid
flowchart TD
    I["ITestScenarioAction"]
    I -.-> VWCA["ViewWidgetCommandAction (abstract)<br/>widget → ViewWidget"]
    I -.-> RB["RowBasedViewWidgetCommandAction<br/>row action"]
    I -.-> OCA["OperationCallAction (abstract)"]
    VWCA --> Click["ClickCommandAction · click"]
    VWCA --> Check["CheckCommandAction · check"]
    VWCA --> Fill["FillTextCommandAction · fill text"]
    VWCA --> SelE["SelectEntryCommandAction · select entry"]
    VWCA --> SelR["SelectRowCommandAction · select row"]
    RB -->|nestedAction| VWCA
    OCA --> PCC["ParameterizedCommandCallAction · call command"]
    OCA --> DOC["DependencyOperationCallAction · call dependency operation"]
```

| Action | Editor syntax | Target | Generated call (Java, sandbox) |
|---|---|---|---|
| **click** | `click <widget>` | Button | `sut.okButtonClicked()` |
| **check** | `check <widget> [x]` / `uncheck <widget> [ ]` | Check box | `sut.myCheckBox1CheckBoxChecked(true)` |
| **fill text** | `fill text <widget> <text>` | Text box, combo box with text feature | `sut.myValueTextBoxTextFilled("Changed")` |
| **select entry** | `select entry <widget> <entry>` | Combo box, radio button group | `sut.myElementsComboBoxEntrySelected("C")` |
| **select row** | `select row <widget> <row handle>` / `select rows <widget> ⁅ … ⁆` | List, table, tree view | `sut.myListViewElementsListRowSelected(1)` |
| **row action** | `in <table widget> at <row handle> <widget action>` | Widget inside a row | `sut.textBoxesTextBoxTextFilled(0, "A")` |
| **call command** | `call command <Command>(<args>)` | Parameterized ViewModel command | `sut.myCommand("Foo", false, Arrays.asList("A", "B"), CommandEnum.Value1)` |
| **call dependency operation** | `call dependency <Dependency>.<Operation>(<args>)` | Operation of a dependency | `testEnvironment.getLogger().Log("my message")` |

The method names on the SUT (`okButtonClicked`, `myValueTextBoxTextFilled`, …) are those that the ViewModel generator gives the commands; see [Commands and Operations](Commands-and-Operations) and [Name Bindings](Name-Bindings) for how they are derived and renamed. With a separate controller ([Generation Config](Generation-Config)) the call goes to `sutViewController` instead of `sut`.

The deprecated **load view** action (`LoadCommandAction`) is not used anymore; use **call command** for load commands.

## Widget command actions

The five widget actions extend the abstract `ViewWidgetCommandAction` (virtual package `test.actions.base.base`), which has one reference `widget → ViewWidget`. Each action concept corresponds to exactly one widget command concept of the ViewModel language (`CommandConceptMappingHelper`):

| Action | Widget command | Widgets the action may reference (`canReferenceWidget`) |
|---|---|---|
| `ClickCommandAction` | `ClickCommand` | `ButtonWidget` |
| `CheckCommandAction` | `CheckCommand` | `CheckBoxWidget` whose checked feature is supported |
| `FillTextCommandAction` | `FillTextCommand` | `TextBoxWidget` or `ComboBoxWidget` whose text feature is supported |
| `SelectEntryCommandAction` | `SelectEntryCommand` | `ComboBoxWidget` or `RadioButtonGroupWidget` whose selected-entry feature is supported |
| `SelectRowCommandAction` | `SelectRowCommand` | `ListViewWidget`, `TableViewWidget`, `TreeViewWidget` whose selected-row feature is supported |

**How you enter them.** The completion in a When slot does not list action concepts but the **commands** of the target ViewModel: for every widget command in the ViewModel's state section that is not row-based it offers `<command display name> <widget name>` (for example `click Login`, `fill text Password`). Choosing an entry creates the matching action and sets `widget`. Row-based commands are offered by the row action (below).

**Scope.** Widgets are resolved in the scope of the suite's ViewModel and filtered by `canReferenceWidget`. The generated call targets the widget's command (`getCommand()` = the child of the widget whose concept matches the action), so the widget must define that command ([Widgets and Sub-Components](Widgets-and-Sub-Components)).

**Parameter objects.** If the [Generation Config](Generation-Config) enables parameter objects and the command has parameters, the generated When helper first creates the command's parameter object and passes it (sandbox `ParameterObjectCommand_ViewTests`):

```java
public void when_uncheck_MyFlag() {
  ParameterObjectCommand_ViewModel.CheckParams checkedParameters = new ParameterObjectCommand_ViewModel.CheckParams(false);
  this.sut.myFlagCheckBoxChecked(checkedParameters);
}
```

### Click

**click** (`ClickCommandAction`) has no arguments. `toText()`: `click <widget>`.

Sandbox `ClickCommand_ViewTests`:

```
scenario: Click Button

given no context

 when click Ok
```

```java
public void when_click_Ok() {
  this.sut.okButtonClicked();
}
```

### Check

**check** (`CheckCommandAction`) sets the checked state given by the property `checked` (the checkbox cell in the editor). The keyword changes with the value: `check … [x]` for `true`, `uncheck … [ ]` for `false`. `toText()`: `check <widget>` / `uncheck <widget>`.

Sandbox `CheckCommand_ViewTests`:

```
 when check MyCheckBox1 [x]
  and uncheck MyCheckBox2 [ ]
```

```java
public void when_check_MyCheckBox1() {
  this.sut.myCheckBox1CheckBoxChecked(true);
}
public void when_uncheck_MyCheckBox2() {
  this.sut.myCheckBox2CheckBoxChecked(false);
}
```

### Fill Text

**fill text** (`FillTextCommandAction`) enters the string property `text`. An empty text is shown as `<empty>` and means "clear the field". `toText()`: `fill '<text>' in <widget>` (text shortened to 19 characters plus `...`), or `clear text in <widget>`.

Sandbox `FillTextCommand_ViewTests` (a text box and a free-text combo box) and `LoginViewModelTests`:

```
when fill text MyValue Changed
when fill text MyFreeValue Changed
when fill text Password <empty>
```

```java
public void when_fill_Changed_in_MyValue() {
  this.sut.myValueTextBoxTextFilled("Changed");
}
public void when_fill_Changed_in_MyFreeValue() {
  this.sut.myFreeValueComboBoxTextFilled("Changed");
}
public void when_clear_text_in_Password() {
  this.sut.passwordTextBoxTextFilled("");
}
```

### Select Entry

**select entry** (`SelectEntryCommandAction`) selects the entry named by the property `selectedEntryName`. Code completion on the entry offers the predefined entries: for a combo box with a fixed enumeration its default entries; for a free combo box the entries expected by a `ComboBoxEntriesCheckValue` of the same widget in the scenario; for a radio button group its choices. `toText()`: `select entry '<entry>' in <widget>`.

The argument type depends on the widget: for a radio button group or a combo box with a **fixed enumeration**, the generator passes the generated enum literal; otherwise the entry name as a string.

Sandbox `SelectEntryCommand_ViewTests`:

```
scenario: Select Entry Combobox Call
   when select entry MyElements C
    and select entry MyOptionsWithFixedChoices Red

scenario: Select Entry RadioButton Call
   when select entry MyOptions B
```

```java
public void when_select_entry_C_in_MyElements() {
  this.sut.myElementsComboBoxEntrySelected("C");
}
public void when_select_entry_Red_in_MyOptionsWithFixedChoices() {
  this.sut.myOptionsWithFixedChoicesComboBoxEntrySelected(SelectEntryCommand_ViewModelMyOptionsWithFixedChoicesOption.Red);
}
public void when_select_entry_B_in_MyOptions() {
  this.sut.myOptionsRadioButtonGroupEntrySelected(SelectEntryCommand_ViewModelMyOptionsOption.B);
}
```

### Select Row

**select row** (`SelectRowCommandAction`, implements `IHasRowHandle`) selects a row of a list, table or tree view by **row handle**: either an index (`indexRowHandle`) or a string handle (`stringRowHandle`), depending on the row handle kind of the widget's rows feature ([Row and Tree Widgets](Row-and-Tree-Widgets)). Completion proposes the handles of the rows that a rows check of the same widget expects in the scenario's Then part.

If the widget's `SelectRowCommand` selects **multiple rows**, the keyword becomes `select rows` and the action holds a list `multipleRowHandles : RowHandleValue` instead (allowed only in that case). `toText()`: `select row <handle> in <widget>` / `select rows <h1>,<h2> in <widget>`.

Sandbox `SelectRowCommand_ViewTests`:

```
when select row MyListViewElements 1
when select row MyStringRowHandleListViewElements "ROW_B"
when select row MyTableViewElements 1
when select row MyTreeViewElements 1
when select rows MyStringHandleMultiSelectRowListViewElements ⁅ "ROW_A", "ROW_C" ⁆
```

```java
public void when_select_row_1_in_MyListViewElements() {
  this.sut.myListViewElementsListRowSelected(1);
}
public void when_select_row_ROW_B_in_MyStringRowHandleListViewElements() {
  this.sut.myStringRowHandleListViewElementsListRowSelected("ROW_B");
}
public void when_select_row_1_in_MyTreeViewElements() {
  this.sut.myTreeViewElementsTreeRowSelected(1);
}
public void when_select_rows_ROW_A_ROW_C_in_MyStringHandleMultiSelectRowListViewElements() {
  this.sut.myStringHandleMultiSelectRowListViewElementsListRowSelected(Arrays.asList("ROW_A", "ROW_C"));
}
```

## Row actions: acting on a widget inside a row

A list, table or tree view can contain widgets per row (cell widgets of its columns, for example a check box or a button in each row). Their commands are **row-based**. A **row action** (`RowBasedViewWidgetCommandAction`, alias `row action`, implements `IHasRowHandle`) wraps an ordinary widget action and adds the row:

| Feature | Kind | Meaning |
|---|---|---|
| `tabularWidget` | reference → `IRowBasedViewWidget` | The list, table or tree view; scope: all row-based widgets of the suite's ViewModel. |
| `indexRowHandle` / `stringRowHandle` | properties (from `IHasRowHandle`) | The row, by index or string handle; valid handles are proposed from the rows check of the same widget in the scenario. |
| `nestedAction` | child → `ViewWidgetCommandAction` [1] | Click, check, fill text, select entry or select row on a widget **inside** `tabularWidget` (scope: descendants of `tabularWidget`). |

Editor: `in <tabularWidget> at <row handle> <nested action>`. The completion in a When slot lists every row-based widget command as `<table>→<column header> <action alias> <widget>` and creates the row action with both references set. `toText()`: `<nested text> at <row handle>`.

Generated call: the same SUT method as for a top-level widget, with the row index as additional first argument.

Sandbox `RowBasedCommand_ViewTests`:

```
scenario: ListView RowBased Commands
   when in MyFlags at 0 check Checkboxes [x]
    and in MyFlags at 1 uncheck Checkboxes [ ]

scenario: TableView RowBased Commands
   when in MyComboBoxes at 0 select entry FreeTextComboBoxes MyText1
    and in MyComboBoxes at 1 select entry FreeTextComboBoxes MyText2
    and in MyComboBoxes at 0 select entry EntryComboBoxes B
    and in MyComboBoxes at 1 select entry EntryComboBoxes D

scenario: TreeView RowBased Commands
   when in MyStandardControls at 0 fill text TextBoxes A
    and in MyStandardControls at 1 fill text TextBoxes B
    and in MyStandardControls at 0 click Buttons
```

```java
public void when_check_Checkboxes_at_0() {
  this.sut.checkboxesCheckBoxChecked(0, true);
}
public void when_select_entry_MyText1_in_FreeTextComboBoxes_at_0() {
  this.sut.freeTextComboBoxesComboBoxEntrySelected(0, "MyText1");
}
public void when_fill_A_in_TextBoxes_at_0() {
  this.sut.textBoxesTextBoxTextFilled(0, "A");
}
public void when_click_Buttons_at_0() {
  this.sut.buttonsButtonClicked(0);
}
```

The definition side (rows features, columns, row handle kinds, sub-component rows) is described in [Row and Tree Widgets](Row-and-Tree-Widgets).

## Operation call actions

`OperationCallAction` (abstract, `test.actions.base.base`) is the base of the two actions that call an operation with positional arguments. Subconcepts implement `getTargetOperation()`, `getArguments()` and `createNewArguments()`; the base class provides `toText()` (the operation name) and `getParameterForArgumentExpression()`.

**Arguments** are an ALFI `PositionalTuple`, written as `(<arg>, <arg>, …)` after the operation name. Allowed argument expressions are restricted to:

- ALFI literals (string, boolean, integer, …),
- **sequence values** (`SequenceValuesExpression`, `["A", "B"]`) and **empty sequence** (`EmptySequenceExpression`),
- **enum value** (`EnumSymbolExpression`, shown as `→Value1`), scoped to the enum types used in the target command's parameters.

Checks: the number of arguments must match the operation's parameters ("Action should have N parameters"); the quick fix adds missing default arguments. Each argument's type must be comparable with the declared parameter type (`typeof_OperationCallAction_InferenceRule`).

### Call Command (parameterized ViewModel commands)

**call command** (`ParameterizedCommandCallAction`) invokes a command of the ViewModel that derives from `AbstractParameterizedCommand`, for example the load command or a generic ViewModel command ([Commands and Operations](Commands-and-Operations)). Reference: `targetCommand → AbstractParameterizedCommand`; child: `arguments : PositionalTuple [0..1]`.

Sandbox `GenericCommands_ViewTests` and `LoadCommand_ViewTests`:

```
when call command MyCommand("Foo", false, ["A", "B"], →Value1)
when call command LoadViewModel
when call command LoadViewWithName("Name")
```

```java
public void when_MyCommand() {
  this.sut.myCommand("Foo", false, Arrays.asList("A", "B"), CommandEnum.Value1);
}
public void when_LoadViewModel() {
  this.sut.loadViewModel();
}
public void when_LoadViewWithName() {
  this.sut.loadViewWithName("Name");
}
```

With parameter objects enabled (sandbox `ParameterObjectCommand_ViewTests`, `call command LoadViewModel("A", true, 42)`):

```java
public void when_LoadViewModel() {
  ParameterObjectCommand_ViewModel.LoadViewParams loadViewModelParameters = new ParameterObjectCommand_ViewModel.LoadViewParams("A", true, 42);
  this.sut.loadViewModel(loadViewModelParameters);
}
```

Note that the helper name contains only the command name, not the arguments: two calls of the same command with different arguments in one suite produce two helpers with a numeric suffix.

### Call Dependency Operation

**call dependency operation** (`DependencyOperationCallAction`) simulates something that the ViewModel's environment does: a message arriving on a bus, a view callback, another ViewModel calling a command. References: `targetDependency → IReferenceableDependency` (scope: the dependencies listed in the ViewModel's dependency section) and `targetOperation → IOperation` (scope: the operations of that dependency); child `arguments`. Editor: `call dependency <Dependency>.<Operation>(<args>)`.

The call goes through the Test Environment's dependency getter, so your environment decides which object receives it. If the dependency supports spying, the getter is typed with the generated spy class, which records the call and forwards it to a wrapped instance if one is set ([Dependencies and View Callbacks](Dependencies-and-View-Callbacks)).

Sandbox `SimpleDependency_ViewModelTests`, `ViewDependencyViewModelTests`, `ViewModelDependency_ViewModelTests`:

```
when call dependency MessageBus.OnMessage(0, ["A", "B"])
when call dependency Logger.Log("my message")
when call dependency ViewDependencyView.Refresh
when call dependency SimpleDependency_ViewModel.LoadViewModel("MyPath")
```

```java
public void when_OnMessage() {
  this.testEnvironment.getMessageBus().OnMessage(0, Arrays.asList("A", "B"));
}
public void when_Log() {
  this.testEnvironment.getLogger().Log("my message");
}
public void when_Refresh() {
  this.testEnvironment.getViewDependencyView().Refresh();
}
public void when_LoadViewModel() {
  this.testEnvironment.getSimpleDependency_ViewModel().loadViewModel("MyPath");
}
```

The corresponding Test Environment declares the getters (`SimpleDependency_ViewModelTestEnvironment`):

```java
public abstract MessageBus getMessageBus();
public abstract LoggerSpy getLogger();
```

The last example targets another ViewModel used as a dependency; its operation is a command, so the generated method name follows the command naming (`loadViewModel`).

## See also

- [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL) · [Test Contexts (Given)](Test-Contexts-Given) · [Test Assertions (Then)](Test-Assertions-Then)
- [Commands and Operations](Commands-and-Operations) (definition side) · [Row and Tree Widgets](Row-and-Tree-Widgets) · [Dependencies and View Callbacks](Dependencies-and-View-Callbacks)
- [Extension Points](Extension-Points#custom-when-action) · [Testing API](API-Reference-Testing#33-when--command-actions--dependency-calls-testactionsbase)
