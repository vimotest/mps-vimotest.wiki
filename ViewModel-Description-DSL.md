### ViewModel Description DSL

<img width="406" alt="image" src="https://github.com/user-attachments/assets/fc5f6a9d-14dc-4848-9ac9-dba953e445be">

The **ViewModel Description DSL** provides a structured and domain-specific mechanism for modeling the data structure and state of a ViewModel in a GUI application. This DSL leverages the principles of model-driven software development (MDSD) to formalize and simplify the representation of ViewModel properties, commands, and their relationships. By capturing these elements at a high abstraction level, the DSL allows developers to describe the ViewModel data and behavioral interfaces of the ViewModel without direct dependency on the underlying GUI framework or widgets.

Key features include:
1. **State Representation**: The DSL supports the definition of logical widget with their features, encapsulating the ViewModel’s reactive state..
2. **Command Modeling**: Declarative constructs for representing user actions (commands) that trigger ViewModel behavior.
3. **Binding Information**: The DSL allows to specify name-bindings about how generated properties and commands map to pre-existing ViewModel implementations.

This DSL is pivotal for ViMoTest as it provides the API description for specifying test scenarios.

## Supported Widget Types

### CheckBox

![image](https://github.com/user-attachments/assets/830b9cb7-f13b-405e-96ac-71891de4b328)
 
**Features:**  
* Checked _(inherently supported)_  
* Text  
* Visibility  
* Enabled  
 
**Commands:**  
* Check  
 
### Label

![image](https://github.com/user-attachments/assets/7e47cfcc-3884-429a-b62c-a60249a308a4)
 
**Features:**  
* Text _(inherently supported)_  
* Enabled  
* Visibility  
* ToolTip  
* TextColor  
 
 
### TextBox

![image](https://github.com/user-attachments/assets/4ddc9051-e170-46c1-87b7-0a0b34957599)
 
**Features:**  
* Text _(inherently supported)_  
* Visibility  
* Enabled  
 
**Commands:**  
* FillText  
 
### Image

![image](https://github.com/user-attachments/assets/90798998-bf3e-4c0e-9a27-5e04e3691104)

**Features:**  
* ImageSource _(inherently supported)_  
* Enabled  
* Visibility  
 
### ComboBox

![image](https://github.com/user-attachments/assets/1b2c0ee0-f356-4fa6-be0a-81ec5413ee13)
 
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

![image](https://github.com/user-attachments/assets/8079a204-06ec-4b4d-9aae-eab166082c33)
 
**Features:**  
* Text  
* Enabled  
* Visibility  
 
**Commands:**  
* Click  
 
### RadioButtonGroup

![image](https://github.com/user-attachments/assets/5affa076-81c5-4e14-9541-af87e7c2003f)
 
**Features:**  
* SelectedEntry _(inherently supported)_  
* Visibility  
* Enabled  
 
**Commands:**  
* SelectEntry  

**Subcomponents:**  
* RadioButton (`Visibility`, `Enabled`)

### ListView

![image](https://github.com/user-attachments/assets/61e2d458-ada4-41fc-b250-9e8520c4f57b)
 
**Features:**  
* WidgetListRows _(inherently supported)_  
* SelectedRow  
* Visibility  
* Enabled  
 
**Commands:**  
* SelectRow  
 
### TableView

![image](https://github.com/user-attachments/assets/f0aa99ac-18a4-473f-b188-9c9dc78cb98a)
 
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

![image](https://github.com/user-attachments/assets/a6415e56-5cd8-409e-8772-232cfa56adfd)
 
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

<img width="251" alt="image" src="https://github.com/user-attachments/assets/20159456-4c2d-45f0-836f-69e477a81e72" />

In the contents part of a ViewModel, fields can be defined using the built-in types from `de.vimotest.types`: `bool`, `int`, `string`, `list<>`, `set<>`, `map<>`, `optional<>`, and `enum`.
For rows of a TableView, ListView, or TreeView widget, the DSL also supports adding additional typed fields.

For custom low-level structured data, ViMoTest supports defining **`record`** types with named fields. Record values can be used in ViewModel properties or row fields, and their individual fields can be asserted in test scenarios.

## Dependencies

A ViewModel can declare dependencies on external collaborators via `IReferenceableDependency`:

* **`ViewModel`**: References another ViewModel, supporting master-detail designs.
* **`StandardDependency`**: Models custom application dependencies (e.g., services or repositories) injected into the ViewModel.
* **`ViewCallbackDependency`**: Models callbacks from the ViewModel to a view interface (`IView`).
