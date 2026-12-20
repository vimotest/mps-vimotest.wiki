# Name Bindings

Name bindings let you override the names that the ViMoTest generators derive from a model: class and type names, operation names, field and getter names, the C++ namespace and the C++ file base name. They exist so that generated ViewModels, row classes, enums, records, dependencies and test suites can match the naming conventions of an existing production code base. Bindings are node attributes (annotations) that you attach with intentions, plus a `namespace` property on selected concepts. This page describes the interfaces that enable them, the attributes, the precedence against the default naming rules, and what changes in the generated Java, C++ and C#.

**Contents**

- [1. Overview](#1-overview)
- [2. Capability Interfaces](#2-capability-interfaces)
- [3. Node Attributes](#3-node-attributes)
- [4. What the Bindings Control](#4-what-the-bindings-control)
- [5. Use Cases](#5-use-cases)
- [6. Sandbox Examples (`de.vimotest.sandbox`, virtual package `bindings`)](#6-sandbox-examples-devimotestsandbox-virtual-package-bindings)
- [See also](#see-also)

## 1. Overview

There are two kinds of binding:

| Kind | Concepts | Where declared |
|---|---|---|
| Node attributes (annotations shown as `@...` above the annotated node) | **Custom Type Name Binding** (`CustomTypeNameBinding`), **Custom File Name Binding** (`CustomFileNameBinding`) | `de.vimotest.types`, virtual package `bindings` |
| | **Custom Property Name Binding** (`CustomPropertyNameBinding`), **Custom Operation Name Binding** (`CustomOperationNameBinding`) | `de.vimotest.viewmodel`, virtual package `bindings` |
| Properties | `namespace` (from `ICanHaveCustomNamespace`) | `de.vimotest.types`, virtual package `bindings` |
| | `customOperationName` on **enum to string operation info** (`EnumToStringOperationInfo`) | `de.vimotest.types` |

A binding never suppresses generation: the annotated element is still generated, only under the bound name, namespace or file name.

Which binding is allowed on which node is controlled by capability interfaces. Each attribute declares the interface it attaches to (MPS attribute info, "attributed concepts"), and the interfaces provide behavior methods that switch the capability on or off per node.

## 2. Capability Interfaces

### 2.1 Hierarchy and implementers

```mermaid
classDiagram
    direction LR
    class ICanHaveCustomTypeName {
        <<interface>>
        isCustomTypeNameSupported() bool
        getCustomTypeNameDisplayName() string
    }
    class ICanHaveCustomFileName {
        <<interface>>
        isCustomFileNameSupported() bool
    }
    class ICanHaveCustomNamespace {
        <<interface>>
        namespace : string
        getEffectiveNamespace() string
        hasCustomNamespace() bool
        getEffectiveVirtualPackage() string
        isCustomNamespaceSupported() bool
    }
    class ICustomizableTypeInfo {
        <<interface>>
        isAnyCustomTypeInfoGenerallySupported() bool
    }
    class ICanHaveCustomPropertyName {
        <<interface>>
    }
    class ICanHaveCustomOperationName {
        <<interface>>
    }
    ICanHaveCustomTypeName <|-- ICustomizableTypeInfo
    ICanHaveCustomFileName <|-- ICustomizableTypeInfo
    ICanHaveCustomNamespace <|-- ICustomizableTypeInfo

    ICustomizableTypeInfo <|.. EnumType
    ICustomizableTypeInfo <|.. RecordType
    ICustomizableTypeInfo <|.. ViewModel
    ICustomizableTypeInfo <|.. IReferenceableDependency
    IReferenceableDependency <|.. StandardDependency
    IReferenceableDependency <|.. ViewCallbackDependency
    ICustomizableTypeInfo <|.. IRowBasedFeature
    IRowBasedFeature <|.. WidgetListRowsFeature
    IRowBasedFeature <|.. WidgetTableRowsFeature
    IRowBasedFeature <|.. WidgetTreeRowsFeature
    ICustomizableTypeInfo <|.. ComboBoxWidget
    ICustomizableTypeInfo <|.. ComboBoxEntriesFeature
    ICustomizableTypeInfo <|.. RadioButtonGroupWidget
    ICustomizableTypeInfo <|.. ViewModelFeatureTestSuite

    ICanHaveCustomFileName <|.. EnumToStringOperationInfo
    ICanHaveCustomNamespace <|.. EnumToStringOperationInfo
    ICanHaveCustomTypeName <|.. ViewModelCommandSection
    ICanHaveCustomFileName <|.. ViewModelCommandSection
    ICanHaveCustomTypeName <|.. ICommand

    ICanHaveCustomOperationName <|.. ViewWidgetCommand
    ICanHaveCustomPropertyName <|.. FeatureBase
```

`ICommand` is implemented by all commands (`ViewWidgetCommand` subconcepts such as `ClickCommand`, `CheckCommand`, `FillTextCommand`, `SelectEntryCommand`, `SelectRowCommand`, and the `AbstractParameterizedCommand` subconcepts `LoadCommand` and `GenericViewModelCommand`). `FeatureBase` is the base of every widget feature (`ViewWidgetFeature` subconcepts such as `TextFeature`, `EnabledFeature`, `VisibilityFeature`, `CheckedFeature`, `ToolTipFeature`, `TextColorFeature`, `ImageSourceFeature`, `SelectedEntryFeature`, `SelectedRowFeature`, `ComboBoxEntriesFeature` and the three rows features) and of the `CustomFeature` helpers `RowHandleCustomFeature`, `TreeRowLevelCustomFeature` and `UpdatingRowsFlagCustomFeature`.

### 2.2 Interface reference

| Interface | Language | Declares | Default behavior | Overrides |
|---|---|---|---|---|
| `ICanHaveCustomTypeName` | `de.vimotest.types` | `isCustomTypeNameSupported()`, `getCustomTypeNameDisplayName()` | `true`; display name `null` (intention says "Custom Type Name") | `ICommand`: supported only if `GenerationConfig.useParameterObjects` is on **and** the command has parameters; display name "Custom ParameterObject Type Name". `ViewModelCommandSection`: supported only if `GenerationConfig.separateControllerViewModel` is on. |
| `ICanHaveCustomFileName` | `de.vimotest.types` | `isCustomFileNameSupported()` | `true` | `ViewModelCommandSection`: only with `separateControllerViewModel`. |
| `ICanHaveCustomNamespace` | `de.vimotest.types` | property `namespace : string`; `getEffectiveNamespace()`, `hasCustomNamespace()`, private `getParentNamespace()`, `getEffectiveVirtualPackage()`, `isCustomNamespaceSupported()` | supported `true` | see 2.3 |
| `ICustomizableTypeInfo` | `de.vimotest.types` | `isAnyCustomTypeInfoGenerallySupported()`; implements the three `is...Supported()` methods by delegating to it. Doc: "Base interface for customizable typename, filename and namespace". | `true` | `ComboBoxWidget`: only if its entries feature is a fixed enumeration (`isFixedEnumeration`). `ComboBoxEntriesFeature`: only if `hasSeparateDisplayValue` is set. |
| `ICanHaveCustomPropertyName` | `de.vimotest.viewmodel` | nothing (marker) | always applicable | none |
| `ICanHaveCustomOperationName` | `de.vimotest.viewmodel` | nothing (marker) | always applicable | none |

The `is...Supported()` methods are enforced in three places: the `canBeChild` constraints of **Custom Type Name Binding** and **Custom File Name Binding** (the parent must report support), the `isApplicable` of the toggle intentions, and the generator conditions that read the file-name attribute. For example, a **Custom Type Name Binding** on a `ComboBoxWidget` without a fixed enumeration is rejected by the constraint, because no enum is generated for it.

### 2.3 Namespace resolution (`ICanHaveCustomNamespace`)

```
getEffectiveNamespace():
  own namespace                                          if not empty
  else namespace of the nearest ancestor implementing
       ICanHaveCustomNamespace                           if not empty
  else getEffectiveVirtualPackage()   (own virtualPackage, else the containing root's virtualPackage)

hasCustomNamespace():  own namespace not empty  OR  nearest ancestor's namespace not empty
```

Only the nearest `ICanHaveCustomNamespace` ancestor is consulted, not the whole chain. Concretely: a rows feature inside `NameBinding_ViewModel` (which has `namespace = "mybindings"`) has no namespace of its own, so its row class inherits `mybindings`; an **enum to string operation info** without its own namespace inherits the namespace of its enum.

## 3. Node Attributes

All four attributes extend `NodeAttribute` and render above the annotated node. The toggle intentions add or remove a single attribute of each kind.

| Attribute (concept) | Attribute role | Attaches to | Properties | Editor rendering | Intention (toggle) |
|---|---|---|---|---|---|
| **Custom Type Name Binding** (`CustomTypeNameBinding`) | `customTypeName` | `ICanHaveCustomTypeName` with `isCustomTypeNameSupported()` | `customName : string`; `old_customFileName : string` (deprecated, "Use CustomFileNameBinding") | `@customTypeName '<customName>'`, followed by `(<display name>)` when the node supplies one, e.g. `(Custom ParameterObject Type Name)` on commands | `ToggleCustomTypeNameBinding`: "Add/Remove Custom Type Name" (or the display name) |
| **Custom File Name Binding** (`CustomFileNameBinding`) | `customFileName` | `ICanHaveCustomFileName` with `isCustomFileNameSupported()` | `customBaseFileName : string`, doc: "Defines a custom file base-name (without extension) for target languages where file names can be different to type names (e.g., C++)" | `@customFileName '<customBaseFileName>'` | `ToggleCustomFileNameBinding`: "Add/Remove Custom File Name" |
| **Custom Property Name Binding** (`CustomPropertyNameBinding`) | `customPropertyName` | `ICanHaveCustomPropertyName` (all widget features) | `customFieldName : string`, `customGetterName : string` | `@customPropertyName fieldName='<customFieldName>', getterName='<customGetterName>'`; an empty getter shows `get<FieldName>` | `ToggleCustomPropertyNameBinding`: "Add/Remove Custom Property Name" (also available from child nodes) |
| **Custom Operation Name Binding** (`CustomOperationNameBinding`) | `customOperationName` | `ICanHaveCustomOperationName` (`ViewWidgetCommand` subconcepts) | `customName : string` | `@customOperationName '<customName>'` | `ToggleCustomOperationNameBinding`: "Add/Remove Custom Operation Name" |

**Attaching a binding (manual):** place the cursor on the node (ViewModel name, enum, record, rows feature, command, feature) and press <kbd>Alt</kbd>+<kbd>Enter</kbd>, then choose "Add Custom Type Name", "Add Custom File Name", "Add Custom Property Name" or "Add Custom Operation Name". The same intention reads "Remove ..." when the attribute is present. Intentions offered on sandbox nodes:

| Sandbox node | Offered binding intentions |
|---|---|
| `CustomTypeInfoEnum` (Enum Type) | Add Custom File Name, Add Custom Type Name |
| `NameBinding_ViewModel` (ViewModel) | Add Custom File Name, Add Custom Type Name |
| `FileNameBinding_ViewModel` (ViewModel, both attributes set) | Remove Custom File Name, Remove Custom Type Name |
| tree rows feature of `MyElements` in `NameBinding_ViewModel` | Add Custom File Name, Remove Custom Property Name, Remove Custom Type Name |
| `click command Ok` in `NameBinding_ViewModel` | Remove Custom Operation Name |
| `load view model command LoadViewModel` (no parameters, no parameter objects) | none |
| `commands` section (no `separateControllerViewModel`) | none |

**Checks:** the non-typesystem rule `check_CustomPropertyNameBinding` reports "customPropertyBinding must have custom field or getter name" when both properties are empty. The other attributes have no checks beyond the `canBeChild` constraints of section 2.2.

**The `namespace` property** is edited in the Inspector of ViewModels, Enum Types, Standard/View Callback Dependencies, Combo Box and Radio Button Group widgets, Combo Box entries features, rows features and test suites, in the line `virtual package: <virtualPackage> namespace: <namespace>` (the empty namespace shows `<virtualPackage>`). The cell is only shown when `isCustomNamespaceSupported()` is true. Record Types implement the interface, but the Record Type Inspector has no namespace cell.

**Custom enum-to-string operation:** every enum definition (`IEnumDefinition`: Enum Type, Combo Box, Radio Button Group) has an optional child `customEnumToStringOperationInfo : EnumToStringOperationInfo [0..1]`, added in the Inspector under "define custom EnumToString operation info". It carries `customOperationName`, its own `virtual package` and `namespace`, and accepts a **Custom File Name Binding**.

## 4. What the Bindings Control

The names are computed in `ViewModelGeneratorNameHelper` (`de.vimotest.viewmodel` generator) and `TestScenarioGeneratorNameHelper` (`de.vimotest.viewmodel.testing` generator). A binding value is used **verbatim**: it is neither converted to a valid identifier nor capitalized according to the GenerationConfig. Without a binding the generator derives the name as shown.

### 4.1 Type and operation names

| Generated element | Binding read | Default name (no binding) |
|---|---|---|
| ViewModel class | `@customTypeName` on the ViewModel | ViewModel `name` as identifier |
| View controller class (only with `separateControllerViewModel`) | `@customTypeName` on the `commands` section | ViewModel name + `Controller` |
| Row class of a list/table/tree | `@customTypeName` on the rows feature | *ViewModel class name* + capitalized widget name + `Row` |
| Radio button group enum | `@customTypeName` on the widget | *ViewModel class name* + capitalized widget name + `Option` |
| Combo box enum (fixed enumeration) | `@customTypeName` on the Combo Box | *ViewModel class name* + capitalized widget name + `Option` |
| Combo box entry record (separate display value) | `@customTypeName` on the entries feature | *ViewModel class name* + capitalized combo box name + `Entry` |
| Enum Type / Record Type | `@customTypeName` on the type | type `name` as identifier |
| Dependency class (also in test code) | `@customTypeName` on the dependency | dependency `name` as identifier |
| Parameter object class (only with `useParameterObjects`) | `@customTypeName` on the command | capitalized operation name + `Parameters` |
| Widget command operation | `@customOperationName` on the command | widget prefix + command operation name, capitalized per `capitalizeOperationNames` |
| Enum-to-string operation | `customOperationName` on the enum to string operation info | `convert` + enum name + `ToString`, capitalized per `capitalizeOperationNames` |
| Test suite class | `@customTypeName` on the test suite | suite name if it ends with `Test`/`Tests`, else *ViewModel name* `_` suite name `_Tests` |

Because derived names start with the *ViewModel class name*, a **Custom Type Name Binding** on the ViewModel also renames its row, option and entry types unless those have their own binding (see `ViMoTestFileNameBindingMyElementsRow` in section 6.2).

### 4.2 Field and accessor names (`@customPropertyName`)

| Generated element | Rule |
|---|---|
| Field | `customFieldName` if not empty; else widget prefix + capitalized feature name, with an `is` prefix for boolean features and an `s` suffix for multi-row selection |
| Getter | `customGetterName` if not empty (verbatim); else the getter derived from `customFieldName` if set; else the getter derived from the default field name. Derived getters are capitalized per `capitalizeOperationNames`. |

ViMoTest generates no setters, so a property name binding affects only the field and its getter.

The same rules apply to the custom row features (row handle, tree row level, updating-rows flag), whose default names have no widget prefix where the feature does not need one.

### 4.3 Namespaces and files (C++ only)

The generator turns namespace and file-name bindings into two ALFI stereotypes, which only the C++ backend evaluates:

| Stereotype | Emitted when | Value |
|---|---|---|
| `<<CustomCppNamespace>>` | see "Namespace source" below | the namespace |
| `<<CustomCppFileNameWithoutExtension>>` | a **Custom File Name Binding** is present (and, for ViewModel, command section and test suite, `isCustomFileNameSupported()`) | `customBaseFileName` |

| Template | Namespace source | File-name binding taken from |
|---|---|---|
| `root_mapping_ViewModel` | ViewModel's own `namespace` (if set) | ViewModel |
| `root_mapping_ViewController` | ViewModel's own `namespace` | `commands` section |
| `map_ViewModelDependency` (viewmodel and testing generator) | dependency's own `namespace` | dependency |
| `map_ViewModelFeatureTestSuite`, `root_mapping_TestEnvironment`, `root_mapping_TestEnvironmentImpl` | test suite's own `namespace` | test suite (suite class only) |
| `map_IRowBasedViewWidget` (row class) | `getEffectiveNamespace()` of the rows feature, if `hasCustomNamespace()` | rows feature |
| `root_mapping_RadioButtonGroupEnum`, `root_mapping_ComboBox_Enum` | `getEffectiveNamespace()` of the widget | widget |
| `root_mapping_ComboBoxEntriesFeature_Record_Class` / `_DataType` | `getEffectiveNamespace()` of the entries feature | entries feature |
| `map_CustomEnumType` (enum) | `getEffectiveNamespace()` of the enum | enum |
| `map_CustomEnumType` (enum-to-string activity) | `getEffectiveNamespace()` of the enum to string operation info | enum to string operation info |
| `root_mapping_RecordType_DataType` / `_Class` | `getEffectiveNamespace()` of the record | record |

Precedence per target:

| Target | Type/operation/field names | Namespace | File name |
|---|---|---|---|
| Java | binding, else default (4.1/4.2) | `namespace` ignored; package = model name + virtual package | `<TypeName>.java`; `@customFileName` ignored |
| C# | binding, else default | `namespace` ignored; namespace = virtual package | `<TypeName>.cs`; `@customFileName` ignored |
| C++ | binding, else default | `namespace` (own, or inherited per 2.3), else virtual package | `<customBaseFileName>.h/.cpp` (`.hpp` for header-only enum-to-string), else type name; the ALFI C++ backend derives each `#include` from the name of the referenced file, so other generated files include the custom name |
| ALF (`.alf` text output) | binding, else default | virtual package (stereotypes are not printed) | type name |

The GenerationConfig options that interact with bindings are `capitalizeOperationNames` (default names only), `useParameterObjects` (enables the type name binding on commands) and `separateControllerViewModel` (enables type and file name bindings on the `commands` section); see [Generation Config](Generation-Config).

## 5. Use Cases

| Goal | What to do |
|---|---|
| Generated ViewModel must implement or replace an existing class name | `@customTypeName` on the ViewModel; row/option/entry types follow unless they have their own binding |
| Row class must match an existing DTO name | `@customTypeName` on the rows feature (`MyCustomRow` in the sandbox) |
| Fields and getters must follow a member naming convention (`mText`, `GetRowText`) | `@customPropertyName` on each feature |
| Command handler must keep an existing method name | `@customOperationName` on the command (`OkClicked`) |
| C++ code must live in an existing namespace | set `namespace` on the ViewModel, type, dependency or test suite; nested rows features and enum-to-string operations inherit it |
| C++ header name differs from the class name | `@customFileName` (`CustomFileNameBinding.h` containing `class ViMoTestFileNameBinding`) |
| Enum-to-string helper must match an existing function and header | `customOperationName`, `namespace` and `@customFileName` on the enum's enum to string operation info |

Bindings rename the generated code; they do not stop it from being generated. To use a hand-written production type instead of the generated one, the bound name, namespace and file name must match the production type, and the generated duplicate has to be left out when the code is integrated.

## 6. Sandbox Examples (`de.vimotest.sandbox`, virtual package `bindings`)

### 6.1 `NameBinding_ViewModel`: type, property and operation names plus namespace

Editor (the widget table shows feature flags; the annotations are on the feature nodes):

```
viewmodel NameBinding_ViewModel {
  widgets {
    label Empty  <empty>
     T  E
    tree view MyElements    Value
     r                      ▶  <empty>

    button Ok   OK
  }

  commands {
    load view model command LoadViewModel
    @customOperationName 'OkClicked'
    click command Ok
  }

  <no dependencySection>
}
```

The ViewModel has `namespace = "mybindings"` (Inspector). Annotations on its feature nodes:

```
@customPropertyName fieldName='mText', getterName='getCustomText'
text always supported
```

```
@customTypeName 'MyCustomRow'
@customPropertyName fieldName='rows', getterName='get<FieldName>'
widget rows always supported
  @customPropertyName fieldName='handle', getterName='get<FieldName>'
  rowhandle kind: index row handle
  @customPropertyName fieldName='level', getterName='get<FieldName>'
  tree row level kind: numeric depth
```

Further bindings: `mEnabled`/`getCustomEnabled` on the label's enabled feature, `updatingFlag` on the rows feature's updating-rows flag, and `RowText`/`GetRowText` on the text feature of the tree column `Value`.

Generated C++ (`bindings/NameBinding_ViewModel.h`, `bindings/MyCustomRow.h`): the `namespace` is applied to the ViewModel and inherited by the row class; field, getter and operation names come from the bindings.

```cpp
#include "MyCustomRow.h"
namespace mybindings
{
  class NameBinding_ViewModel
  {
  public:
    virtual std::string getCustomText();
    virtual bool getCustomEnabled();
    virtual std::vector<std::shared_ptr<MyCustomRow>> getRows();
    virtual void loadViewModel();
    virtual void OkClicked();
  private:
    std::string mText;
    bool mEnabled;
    std::vector<std::shared_ptr<MyCustomRow>> rows;
  };
}
```

```cpp
namespace mybindings
{
  class MyCustomRow
  {
  public:
    virtual std::string GetRowText();
    virtual int getHandle();
    virtual int getLevel();
  private:
    std::string RowText;
    int handle;
    int level;
  };
}
```

Generated Java (`NameBinding_ViewModel.java`): same member names, package from the virtual package, `mybindings` is not used.

```java
package de.vimotest.sandbox.bindings;

public class NameBinding_ViewModel {
  private String mText;
  public String getCustomText() { ... }
  private Boolean mEnabled;
  public Boolean getCustomEnabled() { ... }
  private List<MyCustomRow> rows = new LinkedList<>();
  public List<MyCustomRow> getRows() { ... }
  public void loadViewModel() { ... }
  public void OkClicked() { ... }
}
```

C# (`NameBinding_ViewModel.cs`) uses `namespace bindings` and `System.Collections.Generic.List<bindings.MyCustomRow> rows`. The `updatingFlag` binding has no visible effect here because no updating-rows flag member is generated for this ViewModel.

### 6.2 `FileNameBinding_ViewModel`: type name and C++ file name

```
@customFileName 'CustomFileNameBinding'
@customTypeName 'ViMoTestFileNameBinding'
viewmodel FileNameBinding_ViewModel {
  widgets {
    table view MyElements    columnCell
     r                       <empty>

  }

  commands {
    load view model command LoadViewModel
  }

  <no dependencySection>
}
```

| Target | Generated files | Class |
|---|---|---|
| C++ | `bindings/CustomFileNameBinding.h`, `bindings/CustomFileNameBinding.cpp` (`#include "CustomFileNameBinding.h"`) | `bindings::ViMoTestFileNameBinding` |
| Java | `bindings/ViMoTestFileNameBinding.java` | `de.vimotest.sandbox.bindings.ViMoTestFileNameBinding` |
| C# | `bindings/ViMoTestFileNameBinding.cs` | `bindings.ViMoTestFileNameBinding` |

The row class takes the ViewModel's custom type name as prefix, while the file name binding applies only to the ViewModel itself: `ViMoTestFileNameBindingMyElementsRow.h/.cpp/.java/.cs`.

```cpp
#pragma once

#include <vector>
#include <memory>
#include "ViMoTestFileNameBindingMyElementsRow.h"

namespace bindings
{
  class ViMoTestFileNameBinding
  {
  public:
    virtual std::vector<std::shared_ptr<ViMoTestFileNameBindingMyElementsRow>> getMyElementsTableRows();
    virtual void loadViewModel();
  private:
    std::vector<std::shared_ptr<ViMoTestFileNameBindingMyElementsRow>> MyElementsTableRows;
  };
}
```

### 6.3 `CustomTypeInfoEnum`: custom enum-to-string operation

Editor of the enum and of its enum to string operation info (Inspector):

```
enum type CustomTypeInfoEnum
  symbol SymbolA
  symbol SymbolB
```

```
@customFileName 'MyCustomTypeInfoEnumValuesFile'
customOperationName: ConvertMyEnumToStr
virtual package: bindings.enumtostring
namespace: customtypeinfo_namespace
```

Generated C++ `bindings/enumtostring/MyCustomTypeInfoEnumValuesFile.hpp` (header-only; the enum itself stays in `bindings/CustomTypeInfoEnum.h`, namespace `bindings`):

```cpp
#pragma once

#include <string>
#include "bindings/CustomTypeInfoEnum.h"

namespace customtypeinfo_namespace
{
  std::string ConvertMyEnumToStr(bindings::CustomTypeInfoEnum symbol)
  {
    if (symbol == bindings::CustomTypeInfoEnum::SymbolA)
    {
      return std::string("SymbolA");
    }
    ...
    return std::string("?");
  }
}
```

Java `bindings/enumtostring/ConvertMyEnumToStr.java` declares `public class ConvertMyEnumToStr` with `public static String ConvertMyEnumToStr(CustomTypeInfoEnum symbol)` in package `de.vimotest.sandbox.bindings.enumtostring`; C# `ConvertMyEnumToStr.cs` declares `namespace bindings.enumtostring { public class ConvertMyEnumToStr { public static string Execute(...) } }`. For comparison, the unbound enum `MyEnum` in package `dependencies` yields the default `convertMyEnumToString` in `dependencies/convertMyEnumToString.hpp`, namespace `dependencies`.

## See also

- [Type System](Type-System): Enum Types, Record Types and their generation
- [Generation Config](Generation-Config): `capitalizeOperationNames`, `useParameterObjects`, `separateControllerViewModel`
- [API Reference: Types](API-Reference-Types#25-custom-target-bindings-bindings)
- [Row and Tree Widgets](Row-and-Tree-Widgets): rows features, row handles and row classes
- [Dependencies and View Callbacks](Dependencies-and-View-Callbacks)
- [Sample: Sandbox and GenConfigs](Sample-Sandbox-and-GenConfigs)
