# ViewModel Description DSL

<img width="406" alt="The ViewModel description step defines the widgets the view displays and the commands it can send." src="https://github.com/user-attachments/assets/fc5f6a9d-14dc-4848-9ac9-dba953e445be">

A ViMoTest `ViewModel` describes the state a scenario can observe and the commands it can invoke. The **widgets** section in the MPS editor shows the contents of the ViewModel's state. The **commands** section brings together ViewModel-level commands and commands associated with a widget. In the Login example it lists `load view model command LoadViewModel`, `fill text command Username`, `fill text command Password`, `check command ShowPassword` and `click command Login`. In the model each widget command belongs to its widget. ViewModel-level load and generic commands can declare parameters. A ViewModel also has an optional **dependencies** section. [ViewModel structure](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.structure.mps#L116-L151) · [Command definitions](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.structure.mps#L1033-L1141)

The login example gives the `Username` and `Password` textboxes a `FillText` command, the `ShowPassword` checkbox a `Check` command, and the `Login` button a `Click` command. It declares `LoadViewModel` once for the whole view. Given an empty context, when a scenario loads the view, fills the username and clears the password, it expects the login button to be disabled. [Login ViewModel](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.examples.loginview.mps#L168-L231) · [Generated scenario](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java#L30-L40)

Use **name bindings** when the target implementation has an existing API. For example, the sandbox binds a text feature to the field `mText` and getter `getCustomText`, and a button click to the operation `OkClicked`. [Binding examples](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L5238-L5340) · [Generated Java API](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/bindings/NameBinding_ViewModel.java#L5-L25)

## Supported Widget Types

The catalog lists the capabilities available to each widget type. Enable an optional feature when a particular widget exposes that state. An inherent feature starts supported. For a static label whose text has no corresponding ViewModel property, the **Ignore Inherent Feature Support** intention lets you override that default. [Widget catalog](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.widgetdsl.widgets/models/de.vimotest.widgetdsl.widgets.mps) · [MPS intention](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.intentions.mps#L1233-L1283)

### CheckBox

![Three checkbox declarations show a checked box with a label, an unlabeled box and a tri-state box.](https://github.com/user-attachments/assets/830b9cb7-f13b-405e-96ac-71891de4b328)
 
**Features:**  
* Checked _(inherently supported)_  
* Text  
* Visibility  
* Enabled  
 
**Commands:**  
* Check  
 
### Label

![Label examples show single-line and multiline text, tooltips and a custom text color.](https://github.com/user-attachments/assets/7e47cfcc-3884-429a-b62c-a60249a308a4)
 
**Features:**  
* Text _(inherently supported)_  
* Enabled  
* Visibility  
* ToolTip  
* TextColor  
 
 
### TextBox

![The MyValue text box displays My Text.](https://github.com/user-attachments/assets/4ddc9051-e170-46c1-87b7-0a0b34957599)
 
**Features:**  
* Text _(inherently supported)_  
* Visibility  
* Enabled  
 
**Commands:**  
* FillText  
 
### Image

![The Status image displays an information icon.](https://github.com/user-attachments/assets/90798998-bf3e-4c0e-9a27-5e04e3691104)

**Features:**  
* ImageSource _(inherently supported)_  
* Enabled  
* Visibility  
 
### ComboBox

![The MyOptions combo box shows A as the selected entry.](https://github.com/user-attachments/assets/1b2c0ee0-f356-4fa6-be0a-81ec5413ee13)
 
**Features:**  
* ComboBoxEntries _(inherently supported)_  
* SelectedEntry _(inherently supported)_  
* Text  
* Visibility  
* Enabled  
 
**Commands:**  
* SelectEntry  
* FillText  
 
### Button

![The Ok button displays OK.](https://github.com/user-attachments/assets/8079a204-06ec-4b4d-9aae-eab166082c33)
 
**Features:**  
* Text  
* Enabled  
* Visibility  
 
**Commands:**  
* Click  
 
### RadioButtonGroup

![The MyChoices radio group has three options with OptionB selected.](https://github.com/user-attachments/assets/5affa076-81c5-4e14-9541-af87e7c2003f)
 
**Features:**  
* SelectedEntry _(inherently supported)_  
* Visibility  
* Enabled  
 
**Commands:**  
* SelectEntry  

**Subcomponents:**  
* RadioButton (`Visibility`, `Enabled`)

### ListView

![The list example displays My Value and Inner Value.](https://github.com/user-attachments/assets/61e2d458-ada4-41fc-b250-9e8520c4f57b)
 
**Features:**  
* WidgetListRows _(inherently supported)_  
* SelectedRow  
* Visibility  
* Enabled  
 
**Commands:**  
* SelectRow  
 
### TableView

![The MyElements table shows a checkbox, a name, a description and an icon in one row.](https://github.com/user-attachments/assets/f0aa99ac-18a4-473f-b188-9c9dc78cb98a)
 
**Features:**  
* WidgetTableRows _(inherently supported)_  
* SelectedRow  
* Visibility  
* Enabled  
 
**Commands:**  
* SelectRow  

**Subcomponents:**  
* TableColumn (`Text`, `Visibility`, `Enabled`)

### TreeView

![The MyTreeViewElements tree shows an expandable row with a checkbox, a name, a description and an icon.](https://github.com/user-attachments/assets/a6415e56-5cd8-409e-8772-232cfa56adfd)
 
**Features:**  
* WidgetTreeRows _(inherently supported)_  
* SelectedRow  
* Visibility  
* Enabled  
 
**Commands:**  
* SelectRow  

**Subcomponents:**  
* TreeColumn (`Text`, `Visibility`, `Enabled`)

## Primitive Fields & Record Types

ViMoTest supports a fallback mechanism to describe generic data not covered by built-in widget features.

<img width="251" alt="LowLevelFields_View declares a Boolean, an integer, a string and a list of strings." src="https://github.com/user-attachments/assets/20159456-4c2d-45f0-836f-69e477a81e72" />

Use `bool`, `int` or `string` for scalar fields and `list<>`, `set<>`, `map<>` or `optional<>` for collections and optional values. Define a named `EnumType` for a domain-specific set of symbols, or a `RecordType` for a group of named fields. Fields can reference these definitions. [Type definitions](API-Reference-Types) · [Types language structure](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.types/models/de.vimotest.types.structure.mps)

ListView, TableView and TreeView also allow typed fields on each row. Use a row field for a value belonging to one item, such as a record carried alongside its visible columns. A scenario can assert individual record members with a record pattern. [Record patterns](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/models/de.vimotest.viewmodel.testing.structure.mps#L1680-L1699) · [Row fields](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.structure.mps#L827-L841)

## Dependencies

Use the dependencies section to declare a `StandardDependency` for an application collaborator or a `ViewCallbackDependency` for operations the ViewModel calls on its view. Give each dependency its operations and, where needed, typed parameters and results. For example, the sandbox generates a Java interface named `ViewDependencyView`. [Dependency and operation definitions](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.structure.mps#L1682-L1750) · [Callback operations](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.structure.mps#L1861-L1891) · [Generated callback interface](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/dependencies/ViewDependencyView.java)

To share a dependency, put its definition in a `DependencyRegistry` and add a `DependencyRef` in the ViewModel. A reference can also target another ViewModel directly. [Registry and reference definitions](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.structure.mps#L1748-L1840) · [ViewModel dependency interface](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.structure.mps#L138-L158)
