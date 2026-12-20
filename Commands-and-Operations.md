# Commands and Operations

A ViewModel's **commands** are the entry points that the View (or a test) calls: a click on a button, a text entered into a text box, the initial load of the view, or any other domain action. ViMoTest distinguishes three command families, **widget commands** owned by a widget, the **Load** command and **generic** ViewModel commands, which are all `ICommand`s. Together with the operations of dependencies they share the common interface `IOperation`, which is what tests, stubs and call verifications refer to. This page covers the definition side in the language `de.vimotest.viewmodel`. The test actions that invoke commands are documented in [Test Actions (When)](Test-Actions-When).

## The command section

Every ViewModel has exactly one command section, a **commands** block (`ViewModelCommandSection`, child `commandSection [1]`). Its stored children (`contents : IViewModelCommandSectionContent [0..*]`) are only the **Load** and **generic** commands. A new command section is created with one `load view model` command named `LoadViewModel`. That command can be renamed or deleted. In `CheckCommand_ViewModel` the section contains no load command.

Widget commands are *not* stored in the command section. They are children of their widget (for example `ButtonWidget.clickCommand`) and are added in the widget's Inspector. The command section editor collects every `ViewWidgetCommand` below the state section (`ViewModelCommandSection.collectWidgetCommands()`) and projects them after the stored commands. The **commands** block therefore lists every operation of the ViewModel in one place.

Sandbox model `de.vimotest.sandbox`, root `RowBasedCommand_ViewModel` (package `commands`):

```
commands {
  load view model command LoadViewModel
  rowbased check command MyFlags/Checkboxes
  rowbased select entry command MyComboBoxes/FreeTextComboBoxes
  rowbased select entry command MyComboBoxes/EntryComboBoxes
  rowbased fill text command MyStandardControls/TextBoxes
  rowbased click command MyStandardControls/Buttons
  rowbased check command RowBasedCommandWithNoRowHandleParameter/Checkboxes
  select row command RowBasedCommandWithNoRowHandleParameter
}
```

The editor renders entries as follows:

| Entry | Projection |
|---|---|
| Load or generic command | `<alias> command <name>`, followed by a `{ … }` parameter block when **has parameters** is set |
| Widget command | `<alias> command <widget>` |
| Widget command inside a list/table/tree column | `rowbased <alias> command <row widget>/<cell widget>` |
| Select-row command of a multi-selection widget | `select rows command <widget>` (the alias gets an `s` suffix) |

## Command hierarchy

All command concepts are in `de.vimotest.viewmodel` (virtual packages `core`, `viewmodel.commands`, `commands.base` and `commands`).

```mermaid
classDiagram
  direction TB
  class INamedConcept {
    <<interface>>
  }
  class IOperation {
    <<interface>>
    getDefinedParameters()
    getDefinedResults()
  }
  class ICommand {
    <<interface>>
    hasParameters()
  }
  class IViewModelCommandSectionContent {
    <<interface>>
  }
  class ICanHaveCustomTypeName {
    <<interface>>
  }
  class ICanHaveCustomOperationName {
    <<interface>>
  }
  class AbstractNamedStructType {
    <<abstract>>
    de.vimotest.types
  }
  class AbstractParameterizedCommand {
    <<abstract>>
    hasParameters boolean
    contents OperationParameter[0..*]
  }
  class GenericViewModelCommand {
    alias generic command
  }
  class LoadCommand {
    alias load view model
  }
  class ViewWidgetCommand {
    <<abstract>>
    generateNoRowHandleParameter boolean
  }
  class CheckCommand {
    alias check
  }
  class ClickCommand {
    alias click
  }
  class FillTextCommand {
    alias fill text
  }
  class SelectEntryCommand {
    alias select entry
  }
  class SelectRowCommand {
    alias select row
  }
  class DependencyOperation {
    alias dependency operation
    parameters OperationParameter[0..*]
    result OperationResult[0..*]
  }

  INamedConcept <|-- IOperation
  IOperation <|-- ICommand
  IViewModelCommandSectionContent <|-- ICommand
  ICanHaveCustomTypeName <|-- ICommand
  IOperation <|.. DependencyOperation
  AbstractNamedStructType <|-- AbstractParameterizedCommand
  ICommand <|.. AbstractParameterizedCommand
  AbstractParameterizedCommand <|-- GenericViewModelCommand
  AbstractParameterizedCommand <|-- LoadCommand
  ICommand <|.. ViewWidgetCommand
  ICanHaveCustomOperationName <|.. ViewWidgetCommand
  ViewWidgetCommand <|-- CheckCommand
  ViewWidgetCommand <|-- ClickCommand
  ViewWidgetCommand <|-- FillTextCommand
  ViewWidgetCommand <|-- SelectEntryCommand
  ViewWidgetCommand <|-- SelectRowCommand
```

The key points:

- **Load is not a widget command.** `LoadCommand` and `GenericViewModelCommand` are siblings. Both extend `AbstractParameterizedCommand`, which extends the types language's `AbstractNamedStructType` and implements `ICommand`. Load is a generic command with a fixed alias and the default name `LoadViewModel`. The ViewModel generator has no Load-specific rule. Load and generic commands are generated in the same way.
- **Widget commands** extend the abstract `ViewWidgetCommand` (`BaseConcept`, implements `ICommand` and `ICanHaveCustomOperationName`). Their parameters are implied by the command kind and the widget, not modeled as children.
- **Dependency operations** are not commands. `DependencyOperation` implements `IOperation` directly. See [Dependencies and View Callbacks](Dependencies-and-View-Callbacks).
- `ICommand` extends `IViewModelCommandSectionContent`. The command section also accepts `EmptyCommandSectionContent` placeholders.

## Widget commands

| Command (concept) | Alias | Offered by (child link) | Operates on feature | Generated parameters |
|---|---|---|---|---|
| **Check** (`CheckCommand`) | `check` | `CheckBoxWidget.checkCommand` | `CheckedFeature` | `isChecked : Boolean` |
| **Click** (`ClickCommand`) | `click` | `ButtonWidget.clickCommand` | none | none |
| **Fill Text** (`FillTextCommand`) | `fill text` | `TextBoxWidget.fillTextCommand`, `ComboBoxWidget.fillTextCommand` | `TextFeature` | `text : String` |
| **Select Entry** (`SelectEntryCommand`) | `select entry` | `ComboBoxWidget.selectEntryCommand`, `RadioButtonGroupWidget.selectEntryCommand` | `SelectedEntryFeature` (combo box) | free combo box: `entryName : String`; fixed-enumeration combo box: `entryOption : <VM><Widget>Option`; radio button group: `entryName : <VM><Widget>Option` |
| **Select Row** (`SelectRowCommand`) | `select row` | `ListViewWidget`, `TableViewWidget`, `TreeViewWidget` (`selectRowCommand`) | `SelectedRowFeature` | index handle: `rowIndex : Integer`; string handle: `rowHandle : String`; multi-selection: `rowIndices : List<Integer>` / `rowHandles : List<String>` |

Labels, images and radio buttons offer no command. Each widget holds at most one command of each kind (`[0..1]`).

**Required features.** The checker reports `Command <CommandConcept> needs supported feature: <FeatureConcept>` when the feature a command operates on is switched off, for example a Fill Text command on a combo box without text support. A fixed-enumeration combo box (`isFixedEnumeration = true`) cannot hold a Fill Text command. See [Widgets and Sub-Components](Widgets-and-Sub-Components).

**Row-based commands.** A widget command inside a column of a list, table or tree (`isRowBased()`: it has an `ITableColumn` ancestor) is shown with the `rowbased` prefix. The generated method receives the row as a leading parameter `rowIndex : Integer`. This holds for every row-handle kind: a widget with string row handles still gets `rowIndex`, for example `buttonsButtonClicked(Integer rowIndex)` in `ListViews_ViewModel`, whose `MyButtons` rows have a `String` row handle. This is a current limitation (see [Known Issues](Known-Issues) and [Row and Tree Widgets](Row-and-Tree-Widgets)). The Inspector property `@generateNoRowHandleParameter` removes that parameter. The flag can only be set when the enclosing row-based widget supports the selected-row feature. The method then works on the selected row. Its value reads as `false` in every other case.

Sandbox model `de.vimotest.sandbox`, root `SelectEntryCommand_ViewModel`:

```
commands {
  << ... >>
  select entry command MyElements
  select entry command MyOptionsWithFixedChoices
  select entry command MyOptions
}
```

### Generated method names

The operation name of a widget command is `<widget prefix><suffix>`:

- **Widget prefix.** The widget name, followed by the widget type suffix unless the name already ends with it, as a camel-case identifier. Examples are `Ok` + `Button` and `MyListViewElements` + `List`.
- **Suffix.** `Checked`, `Clicked`, `TextFilled`, `EntrySelected` or `RowSelected`.
- **Case.** The result is decapitalized by default and capitalized when `capitalizeOperationNames` is set in the [Generation Config](Generation-Config).
- **Override.** An `@customOperationName` binding (`CustomOperationNameBinding`) replaces the whole name verbatim. See [Name Bindings](Name-Bindings).

In the model the command's `name` is computed (read-only) as `<widget name> <suffix>`, for example `Ok Clicked`.

Generated signatures from `solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/commands/`:

| Model (`commands` package) | Java | C++ (`.h`) | C# |
|---|---|---|---|
| `click command Ok` | `void okButtonClicked()` | `virtual void okButtonClicked();` | `public virtual void okButtonClicked()` |
| `check command MyCheckBox1` | `void myCheckBox1CheckBoxChecked(Boolean isChecked)` | `virtual void myCheckBox1CheckBoxChecked(bool isChecked);` | `public virtual void myCheckBox1CheckBoxChecked(bool isChecked)` |
| `fill text command MyFreeValue` (combo box) | `void myFreeValueComboBoxTextFilled(String text)` | `virtual void myFreeValueComboBoxTextFilled(std::string text);` | `public virtual void myFreeValueComboBoxTextFilled(string text)` |
| `select entry command MyOptionsWithFixedChoices` | `void myOptionsWithFixedChoicesComboBoxEntrySelected(SelectEntryCommand_ViewModelMyOptionsWithFixedChoicesOption entryOption)` | same, `virtual` | same, `public virtual` |
| `select entry command MyOptions` (radio group) | `void myOptionsRadioButtonGroupEntrySelected(SelectEntryCommand_ViewModelMyOptionsOption entryName)` | same, `virtual` | same, `public virtual` |
| `select row command MyStringRowHandleTableViewElements` | `void myStringRowHandleTableViewElementsTableRowSelected(String rowHandle)` | `(std::string rowHandle)` | `(string rowHandle)` |
| `select rows command MyIndexBasedMultiSelectRowListViewElements` | `void …ListRowSelected(List<Integer> rowIndices)` | `(std::vector<int> rowIndices)` | `(System.Collections.Generic.List<int> rowIndices)` |
| `rowbased check command MyFlags/Checkboxes` | `void checkboxesCheckBoxChecked(Integer rowIndex, Boolean isChecked)` | `(int rowIndex, bool isChecked)` | `(int rowIndex, bool isChecked)` |
| `rowbased check command RowBasedCommandWithNoRowHandleParameter/Checkboxes` (`@generateNoRowHandleParameter`) | `void checkboxesCheckBoxChecked(Boolean isChecked)` | `(bool isChecked)` | `(bool isChecked)` |

## Load command

**Load View Model** (`LoadCommand`, alias `load view model`, virtual package `commands`) is the command the View calls when it is shown. It initializes the ViewModel state from its inputs. It extends `AbstractParameterizedCommand` and is generated like a generic command:

- Its constructor sets `name = "LoadViewModel"`. The name stays editable.
- Like every parameterized command it has the Inspector checkbox **has parameters** (`hasParameters`). When it is set, the editor shows a `{ … }` block with typed parameters (`OperationParameter`).
- A ViewModel can declare several Load commands.

Sandbox model `de.vimotest.sandbox`, root `LoadCommand_ViewModel`:

```
commands {
  load view model command LoadViewModel
  load view model command LoadViewWithName {
    string Name
  }
}
```

Generated (`LoadCommand_ViewModel.java` / `.h` / `.cs`):

```java
public class LoadCommand_ViewModel {
  public void loadViewModel() {
  }
  public void loadViewWithName(String Name) {
  }
}
```

```cpp
virtual void loadViewModel();
virtual void loadViewWithName(std::string Name);
```

In a test, a Load command is invoked with `call command LoadViewModel` or `call command LoadViewWithName("Name")` (sandbox suite `LoadCommand_ViewTests`). The string `load view` belongs to the deprecated test action `LoadCommandAction` and to the `Load` entry of the widget catalog, not to this concept; see [API Reference: Widgets](API-Reference-Widgets#commands-commanddefinition).

## Generic ViewModel commands

A **generic command** (`GenericViewModelCommand`, alias `generic command`) is any other domain action with a free name and an arbitrary list of typed parameters, for example `Save`, `Delete` or `ApplyFilter`. Parameter types are the field types of the [Type System](Type-System): primitives, `list<>`, `set<>`, `map<>`, `optional<>`, enums and records. Generic commands have no results (`OperationResult` is not allowed below an `AbstractParameterizedCommand`). Generic command names must be unique within the ViewModel (`Command names must be unique`). The check compares generic commands with each other only: two Load commands with the same name, or a Load and a generic command with the same name, are not reported. `GenericViewModelCommand` is also the default concrete concept for `AbstractParameterizedCommand`.

Sandbox model `de.vimotest.sandbox`, root `GenericCommands_ViewModel`:

```
commands {
  generic command command MyCommand {
    string Id
    bool MyFlag
    list<string> Names
    enum CommandEnum EnumValue
  }
}
```

Generated:

| Target | Signature |
|---|---|
| Java | `public void myCommand(String Id, Boolean MyFlag, List<String> Names, CommandEnum EnumValue)` |
| C++ | `virtual void myCommand(std::string Id, bool MyFlag, std::vector<std::string> Names, CommandEnum EnumValue);` |
| C# | `public virtual void myCommand(string Id, bool MyFlag, System.Collections.Generic.List<string> Names, commands.CommandEnum EnumValue)` |

The test call is `call command MyCommand("Foo", false, ["A", "B"], →Value1)` (suite `GenericCommands_ViewTests`).

## Effect of the generation config on commands

The generated command methods are empty. The application implements them, for example in a subclass. Three [Generation Config](Generation-Config) switches change the generated shape: `capitalizeOperationNames` (upper-case first letter, for example `OkButtonClicked`), `useParameterObjects` (one parameter object per command) and `separateControllerViewModel` (commands move to an abstract controller class). The [switch reference](Generation-Config#switch-reference) and its subsections give the rules and the sandbox output.

One rule matters when you model commands: `useParameterObjects` applies to **every** command, including a click command and a load or generic command without **has parameters**. Such a command gets an empty parameter type and a `parameters` argument, while the generated test calls it without an argument. This is a current limitation; see [Generation Config](Generation-Config#use-parameter-objects-for-command-parameters-useparameterobjects) and [Known Issues](Known-Issues).

## `IOperation`: the common operation contract

`IOperation` (interface, virtual package `core`, extends `INamedConcept`) unifies everything that can be called with arguments:

| Implementor | `getDefinedParameters()` | `getDefinedResults()` |
|---|---|---|
| `GenericViewModelCommand`, `LoadCommand` (via `AbstractParameterizedCommand`) | the `OperationParameter` children of `contents` | `null`, because commands define no results (`ICommand`) |
| `ViewWidgetCommand` subconcepts | `null`, because parameters are implied by the command kind and are not modeled as nodes | `null` |
| `DependencyOperation` | `parameters` | `result` |

The machinery built on `IOperation`:

- **Parameter and result declarations.** **Parameters** (`OperationParameter`, alias `parameter`) and **results** (`OperationResult`, alias `result`) are `FieldStructContent`s from the types language, with a name, a type and multiplicity flags. A parameter must have an `IOperation` ancestor. A result also needs one but is rejected directly below an `AbstractParameterizedCommand`. Its name is fixed to `_operationResult`.
- **Calls from tests.** The test language's `OperationCallAction` maps positional arguments to `IOperation.getDefinedParameters()`. This drives argument scoping and typing for `call command` (`ParameterizedCommandCallAction`, target `AbstractParameterizedCommand`) and `call dependency` (`DependencyOperationCallAction`, target `IOperation`).
- **Dependency operations of a ViewModel dependency.** `DependencyOperationCallAction`, `DependencyStubContext` (`stub dependency operation`) and `DependencyCallAssertion` (`verify called`) reference their operation as `IOperation`. The candidates come from `IReferenceableDependency.getOperations()`. For a dependency definition these are its `DependencyOperation`s. For a ViewModel used as a dependency these are the `ICommand`s stored in its command section, so its Load and generic commands. Widget commands are not offered. Example from suite `ViewModelDependency_ViewModelTests`: `when call dependency SimpleDependency_ViewModel.LoadViewModel("MyPath")`.
- **Call tracking.** Generated spies record one `<Operation>CallInfo` per call with one `<parameter>Value` field per defined parameter. See [Dependencies and View Callbacks](Dependencies-and-View-Callbacks#call-tracking-spies).

## See also

- [Test Actions (When)](Test-Actions-When): invoking widget, Load, generic and dependency operations
- [Dependencies and View Callbacks](Dependencies-and-View-Callbacks)
- [Generation Config](Generation-Config) · [Name Bindings](Name-Bindings)
- [Widgets and Sub-Components](Widgets-and-Sub-Components) · [Row and Tree Widgets](Row-and-Tree-Widgets)
- [API Reference: ViewModel](API-Reference-ViewModel)
