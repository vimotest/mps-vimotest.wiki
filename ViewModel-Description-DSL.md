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
 
### RadioButton

![image](https://github.com/user-attachments/assets/5affa076-81c5-4e14-9541-af87e7c2003f)
 
**Features:**  
* RadioButtonChoices _(inherently supported)_  
* SelectedEntry _(inherently supported)_  
* Visibility  
* Enabled  
 
**Commands:**  
* SelectEntry  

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

### TreeView

![image](https://github.com/user-attachments/assets/a6415e56-5cd8-409e-8772-232cfa56adfd)
 
**Features:**  
* WidgetTreeRows _(inherently supported)_  
* SelectedRow  
* Visibility  
* Enabled  
 
**Commands:**  
* SelectRow  

## Primitive Fields

ViMoTest supports a fallback-mechanism to describe generic data if not supported by widget features.

<img width="251" alt="image" src="https://github.com/user-attachments/assets/20159456-4c2d-45f0-836f-69e477a81e72" />

In the contents part of a ViewModel, primitive fields can be defined with the types `int`, `string`, `bool`, or `list<>`.
For rows of a table widget, listview widget, or tree widget, the DSL also supports to add additional primitive fields.

(!) Currently, it is not supported to define own `struct` types to nest complex data. See https://github.com/vimotest/mps-vimotest/issues/11
