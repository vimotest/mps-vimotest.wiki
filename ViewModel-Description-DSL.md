### ViewModel Description DSL

The **ViewModel Description DSL** provides a structured and domain-specific mechanism for modeling the data structure and state of a ViewModel in a GUI application. This DSL leverages the principles of model-driven software development (MDSD) to formalize and simplify the representation of ViewModel properties, commands, and their relationships. By capturing these elements at a high abstraction level, the DSL allows developers to describe the ViewModel data and behavioral interfaces of the ViewModel without direct dependency on the underlying GUI framework or widgets.

Key features include:
1. **State Representation**: The DSL supports the definition of logical widget with their features, encapsulating the ViewModel’s reactive state..
2. **Command Modeling**: Declarative constructs for representing user actions (commands) that trigger ViewModel behavior.
3. **Binding Information**: The DSL allows to specify name-bindings about how generated properties and commands map to pre-existing ViewModel implementations.

This DSL is pivotal for ViMoTest as it provides the API description for specifying test scenarios.

## Supported Widget Types
  ### CheckBox  
 
**Features:**  
* Checked _(inherently supported)_  
* Text  
* Visibility  
* Enabled  
 
**Commands:**  
* Check  
 
### Label  
 
**Features:**  
* Text _(inherently supported)_  
* Enabled  
* Visibility  
* ToolTip  
* TextColor  
 
 
### Image  
 
**Features:**  
* ImageSource _(inherently supported)_  
* Enabled  
* Visibility  

 
### ListView  
 
**Features:**  
* WidgetListRows _(inherently supported)_  
* SelectedRow  
* Visibility  
* Enabled  
 
**Commands:**  
* SelectRow  
 
### TreeView  
 
**Features:**  
* WidgetTreeRows _(inherently supported)_  
* SelectedRow  
* Visibility  
* Enabled  
 
**Commands:**  
* SelectRow  
 
### TableView  
 
**Features:**  
* WidgetTableRows _(inherently supported)_  
* SelectedRow  
* Visibility  
* Enabled  
 
**Commands:**  
* SelectRow  
 
### ComboBox  
 
**Features:**  
* ComboBoxEntries _(inherently supported)_  
* SelectedEntry _(inherently supported)_  
* Text  
* Visibility  
* Enabled  
 
**Commands:**  
* SelectEntry  
* FillText  
 
### TextBox  
 
**Features:**  
* Text _(inherently supported)_  
* Visibility  
* Enabled  
 
**Commands:**  
* FillText  
 
### Button  
 
**Features:**  
* Text  
* Enabled  
* Visibility  
 
**Commands:**  
* Click  
 
### RadioButton  
 
**Features:**  
* RadioButtonChoices _(inherently supported)_  
* SelectedEntry _(inherently supported)_  
* Visibility  
* Enabled  
 
**Commands:**  
* SelectEntry  
  