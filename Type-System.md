# Type System: Built-in and Fallback Types

The language `de.vimotest.types` defines the types available to ViMoTest: three primitives, the wrappers `optional<>`, `list<>`, `set<>` and `map<>`, and the user-defined **Enum Types** and **Record Types**. Widgets are the first-class way to model what a view shows. A typed field is the lower-level fallback for state that no widget describes, and it also types command parameters, dependency operations and the extra fields on rows. This page explains where types can be used, how each type is written, what it generates in ALFI, Java, C++ and C#, and how values of the type are written in test scenarios. The concept-by-concept lookup table is [API Reference: Types](API-Reference-Types).

**Contents**

- [Widgets first, typed fields as fallback](#widgets-first-typed-fields-as-fallback)
- [Where types are used](#where-types-are-used)
- [Built-in types](#built-in-types)
- [Record Types](#record-types)
- [Enums](#enums)
- [Names, namespaces and custom type info](#names-namespaces-and-custom-type-info)
- [Checks and editor support](#checks-and-editor-support)
- [See also](#see-also)

## Widgets first, typed fields as fallback

A ViewModel's `state` section holds two kinds of entries: widgets (`ViewWidget`) and **primitive fields** (`FieldStructContent`). Both implement `IStructContent`, so they share one list and one namespace.

| | Widget (e.g. `checkbox`, `text box`, `table view`) | Typed field (`bool MyBool`, `list<string> MyStrings`, …) |
|---|---|---|
| Semantics | UI-specific features (text, enabled, visibility, selected entry, rows …) and widget commands | A named value of one type, nothing else |
| Generated ViewModel API | Feature-specific getters and command operations | One private field plus one getter `get<Name>()` |
| Test support | Widget-specific checks and table editors | Generic field assertions with patterns (`MyInt == 42`, `[ … ]`, `{ … }`) |

Use a widget whenever one fits, because the test scenario then speaks the language of the UI. Use a typed field for state that has no visual widget counterpart, such as a computed value, a record that travels with the view, or a flag that a widget does not cover. [Widgets and Sub-Components](Widgets-and-Sub-Components) describes the widget catalog.

## Where types are used

The same field concept, `FieldStructContent` (alias **primitive field**, editor `<type> <name>`), is reused in every place that needs a typed, named value.

| Place | Concept | Language | Example in the sandbox |
|---|---|---|---|
| ViewModel `state` section | `FieldStructContent` in `ViewModelStateSection.contents` | `de.vimotest.viewmodel` | `LowLevelFields_ViewModel` |
| Extra fields on rows of list, table and tree views | `IRowBasedViewWidget.additionalFields` | `de.vimotest.viewmodel` | `CustomTableRowField` in `LowLevelFields_ViewModel` |
| Fields of a record | `RecordType.contents` | `de.vimotest.types` | `MyAdditions` |
| Parameters of generic and load commands | contents of `AbstractParameterizedCommand` (extends `AbstractNamedStructType`) | `de.vimotest.viewmodel` | `MyCommand` in `GenericCommands_ViewModel` |
| Dependency and view-callback operation parameters | `OperationParameter` (extends `FieldStructContent`) | `de.vimotest.viewmodel` | `Logger` in `SimpleDependencies` |
| Dependency and view-callback operation results | `OperationResult` (extends `FieldStructContent`) | `de.vimotest.viewmodel` | `ViewDependencyView` in `ViewDependencyViewModel` |

The type slot of a field (`typeName`) accepts every node that implements `IViMoFieldType`: the built-in types (`BuiltInType`), the type references `enum <EnumType>` and `record <RecordType>` (`FieldTypeReference`), and `dialog result` (`DialogResultEnum`).

The sandbox model `de.vimotest.sandbox`, root `LowLevelFields_ViewModel`, uses most of them in one `state` section (row-view widgets trimmed):

```
viewmodel LowLevelFields_ViewModel with test LowLevelFields_ViewTests  {
  state {
    bool MyBool
    int MyInt
    string MyString
    optional<bool> MyOptBool
    list<string> MyStrings
    record MyAdditions MyFieldAdditions
    list<record MyAdditions> MyFieldAdditionsList
    table view CustomTableRowField    Header   AdditionalElement* AdditionalCustomElements*
    ...
  }
  ...
}
```

The generator turns each field into a private attribute and a public getter. ALFI output (`widgetassertions/LowLevelFields_ViewModel.alf`, excerpt):

```
public class LowLevelFields_ViewModel {
  private MyBool : Boolean  ;
  public getMyBool (  ) : Boolean  { return this.MyBool; }
  private MyInt : Integer  ;
  private MyString : String  ;
  private MyOptBool : Boolean [ 0 .. 1 ]  ;
  private MyStrings : String [ * ]  ;
  private MyFieldAdditions : MyAdditions  ;
  private MyFieldAdditionsList : MyAdditions [ * ]  ;
  ...
}
```

The same declarations in the three targets (`LowLevelFields_ViewModel.java`, `.h`, `.cs`):

| Field | Java | C++ | C# |
|---|---|---|---|
| `bool MyBool` | `Boolean MyBool` | `bool MyBool` | `bool MyBool` |
| `int MyInt` | `Integer MyInt` | `int MyInt` | `int MyInt` |
| `string MyString` | `String MyString` | `std::string MyString` | `string MyString` |
| `optional<bool> MyOptBool` | `Boolean MyOptBool` | `std::optional<bool> MyOptBool` | `bool? MyOptBool` |
| `list<string> MyStrings` | `List<String> MyStrings = new LinkedList<>()` | `std::vector<std::string> MyStrings` | `System.Collections.Generic.List<string> MyStrings = new …List<string>()` |
| `record MyAdditions MyFieldAdditions` | `MyAdditions MyFieldAdditions` | `MyAdditions MyFieldAdditions` | `widgetassertions.MyAdditions MyFieldAdditions` |
| `list<record MyAdditions> MyFieldAdditionsList` | `List<MyAdditions>` | `std::vector<MyAdditions>` | `System.Collections.Generic.List<widgetassertions.MyAdditions>` |

## Built-in types

The concrete built-in types live in virtual package `struct.types.builtin`. They extend the abstract `BuiltInType` (virtual package `struct.types`), which extends ALFI `SyntaxElement` and implements ALFI `TypeName` and `IViMoFieldType`. The ViewModel generator maps them to ALFI type names in the template switch `switch_BuiltInType` (`de.vimotest.viewmodel.generator`, virtual folder `types`).

### Primitives: `bool`, `int`, `string`

ViMoTest has exactly three primitive types. There is no floating-point, date or character type.

| Editor | Concept | ALFI type | Java | C++ | C# | Test value (concept) |
|---|---|---|---|---|---|---|
| `bool` | `BoolType` | `Boolean` | `Boolean` | `bool` | `bool` | `true`, `false` (ALFI `BooleanLiteralExpression`) |
| `int` | `IntType` | `Integer` | `Integer` | `int` | `int` | `42` (ALFI `DecimalLiteralExpression`) |
| `string` | `StringType` | `String` | `String` | `std::string` | `string` | `"text"` (ALFI `StringLiteralExpression`) |

The typesystem gives each primitive the corresponding ALFI primitive type (`typeof_BoolType`, `typeof_IntType`, `typeof_StringType` in `de.vimotest.types.typesystem`). The test language uses those types to check that an expected value matches the field. Multiline string values in widget features are a ViewModel DSL topic; see [ViewModel Description DSL](ViewModel-Description-DSL). Among widgets, `LabelWidget` and `TextBoxWidget` enable multi-line strings (`supportsMultiLineString()`), and `ToolTipFeature` on `LabelWidget` as well as `TableColumnWidget` headers (which fall through to the default `true` in `SingleOrMultiLineString_Behavior.canSupportMultiLine()`) also allow them.

Scenario `Primitive Field Asserts` in root `LowLevelFields_ViewTests`:

```
  scenario: Primitive Field Asserts

    given no context

     when do nothing

     then MyBool == true
      and MyInt == 42
      and MyString == "text"
```

Generated C++ (`LowLevelFields_ViewTests.cpp`):

```cpp
  void LowLevelFields_ViewTests::then_MyInt_is_42()
  {
    EXPECT_EQ(42, this->sut->getMyInt()) << std::string("Expected field 'MyInt' has numeric value <42>, but it was <") + std::to_string(this->sut->getMyInt()) + std::string(">");
  }
```

Previously, the Java test of an `int` field compared the actual value with itself instead of with `42`. Fixed upstream in [vimotest/mps-alfi#18](https://github.com/vimotest/mps-alfi/issues/18) (`3ff1c2e`, `2026.2.1`) and regenerated in `mps-vimotest` `4008bf3` (`2026.2.1`), so the Java test now compares `Integer.valueOf(42)` with `this.sut.getMyInt()`; see [Known Issues](Known-Issues#java-integer-assertions-compare-the-value-with-itself).

### `optional<T>`

**Optional Type** (`OptionalType`, editor `optional<T>`) marks a value that may be absent. Its single child `nestedType` (`IViMoFieldType`, 1) is the value type.

- **ALFI:** `OptionalType` is not an ALFI type of its own. The switch copies the nested type, and the field template sets the multiplicity to `[0..1]` (`FieldStructContent.isOptionalField()`), so `optional<bool> MyOptBool` becomes `MyOptBool : Boolean [ 0 .. 1 ]`.
- **Targets:** Java keeps the boxed type (`Boolean`), C++ uses `std::optional<bool>`, C# uses `bool?`.
- **Typesystem:** the type of `optional<T>` is the type of `T` (`typeof_OptionalType`).
- **Test values:** the nested type's value, or `null` (ALFI `NullExpression`).

Scenario `Primitive Optional Boolean Asserts`:

```
     then MyOptBool == false
      and MyOptBool == true
      and MyOptBool == null
```

The generated assertion distinguishes all three states. In C++ (`LowLevelFields_ViewTests.cpp`):

```cpp
std::string actualMyOptBoolValue = (!this->sut->getMyOptBool().has_value()) ? std::string("null") : ((this->sut->getMyOptBool().value() == true) ? std::string("true") : std::string("false"));
EXPECT_EQ(std::string("null"), actualMyOptBoolValue) << ...;
```

### `list<T>`

**List Type** (`ListType`, editor `list<T>`) is an ordered sequence. Child `nestedType` (`IViMoFieldType`, 1) is the element type.

- **ALFI:** like `optional`, the switch copies the element type and the field gets multiplicity `[*]` (`FieldStructContent.isListField()`): `MyStrings : String [ * ]`.
- **Targets:** Java `List<T>` (initialized with `new LinkedList<>()`), C++ `std::vector<T>`, C# `System.Collections.Generic.List<T>` (initialized with `new List<T>()`).
- **Test values:** in assertions a list pattern `[ "A",  "B" ]` (`ListPattern` with one item pattern per element); in command or dependency call arguments a sequence `["A", "B"]` (`SequenceValuesExpression`). For a list of records, the items are record patterns.

```
     then MyStrings == [ "A",  "B" ]
```

Generated Java checks the listed items by index:

```java
    List<String> actualList = this.sut.getMyStrings();
    String actualListItem_0 = actualList.get(1 - 1);
    Assert.assertEquals("Expected list item at index 0 has value <" + "A" + ">, but it was <" + actualListItem_0 + ">", "A", actualListItem_0);
```

### `set<T>`

**Set Type** (`SetType`, editor `set<T>`) is a collection of unique elements. Child `nestedType` (`IViMoFieldType`, 1) is the element type. The switch maps it to the ALFI collection class `Set<T>`. The target mapping is ALFI's (see the lowering table in [API Reference: Types](API-Reference-Types)).

### `map<K, V>`

**Map Type** (`MapType`, editor `map<K, V>`) is an associative map. Children `nestedKeyType` and `nestedValueType` (both `IViMoFieldType`, 1) are the key and value types. The switch maps it to the ALFI collection class `Map<K, V>`.

Root `SimpleDependencies` (a dependency registry in `de.vimotest.sandbox`) uses a map as an operation parameter:

```
dependency registry SimpleDependencies {
  dependency Logger {
    operation Log ( string message )
    operation LogMultiple ( list<string> messages )
    operation LogWithResult (
      string message,
      enum MyEnum enumValue,
      map<string, string> parameters ) → bool
  }
}
```

| Target | Generated signature (`dependencies/Logger.*`) |
|---|---|
| ALFI | `public abstract LogWithResult ( in message: String , in enumValue: MyEnum , in parameters: Map <String, String> ) : Boolean ;` |
| Java | `Boolean LogWithResult(String message, MyEnum enumValue, Map<String, String> parameters);` |
| C++ | `virtual bool LogWithResult(std::string message, MyEnum enumValue, std::map<std::string, std::string> parameters) = 0;` |
| C# | `bool LogWithResult(string message, dependencies.MyEnum enumValue, System.Collections.Generic.IDictionary<string, string> parameters);` |

The sandbox has no `set<>` field and no test value for a `map<>` field.

### Nesting rules

| Rule | Where it is enforced |
|---|---|
| A collection (`list<>`, `set<>`, `map<>`, all `ICollectionFieldType`) cannot be the element type of `list<>`/`set<>` or the key or value type of `map<>`. `list<list<string>>` and `map<string, list<string>>` are rejected. | `FieldStructContent` constraint `canBeAncestor` |
| `optional<>` is not a collection, so `list<optional<bool>>` and `optional<list<string>>` pass the constraint. | same |
| ALFI's `any` type name (`AnyTypeName`) cannot be used as a field type. | same |
| Element, key and value types can be primitives, `enum …` or `record …` references. | `IViMoFieldType` child types |

Two intentions in `de.vimotest.types` help build wrapped types. Both are offered on any type node (`IViMoFieldType`):

- **Wrap list<>** / **Unwrap list<>** (`IViMoFieldType_MakeList_Intention`): wraps the selected type in `list<>`, or replaces a `list<T>` by `T`.
- **Wrap optional<>** / **Unwrap optional<>** (`IViMoFieldType_MakeOptional_Intention`): the same for `optional<>`.

## Record Types

A **Record Type** (`RecordType`, alias `record type`, virtual package `struct.types.record`) is a rootable, struct-like type with named, typed fields. Use it when several values belong together, for example the extra data of a table row. It extends `AbstractNamedStructType`, implements `IReferenceableFieldType` (so fields can reference it) and `ICustomizableTypeInfo` (custom type name, file name and namespace, see [Name Bindings](Name-Bindings)).

### Definition

Root `MyAdditions` in model `de.vimotest.sandbox` (virtual package `widgetassertions`):

```
record type MyAdditions {
  bool MyFlag
  string MyName (presentation field)
  list<string> Infos
}
```

- `contents` is specialized to `FieldStructContent`: a record holds only typed fields (constraint `RecordType.canBeParent`).
- Field types can be anything a field accepts, including `enum …` and other `record …` references, subject to the nesting rules above.
- Field names must be unique within the record (typesystem rule `check_IStructContent`, error `Duplicate name`).

### `toStringField` (presentation field)

The optional reference `toStringField` selects one of the record's `string` fields. Its scope is limited to the record's own fields for which `isStringField()` is true. Set it in the Inspector (`toString field <field>`). The editor then marks that field with the badge `(presentation field)`.

The presentation field is used only by editors, not by code generation. When a list, table or tree view has an extra row field of type `record R` or `list<record R>`, and `R` has a presentation field, `AdditionalFieldPresentationHelper` adds a column for that field to the widget's row table. In the sandbox, `CustomTableRowField` shows the column `MyName (list)` for `AdditionalCustomElements: list<record MyAdditions>`, and the test check table shows the values `Foo Bar` in it. A check row that leaves such a field without an assertion gets the warning `Should define Field Assertion for <field>` (`check_CheckRowBase` in `de.vimotest.viewmodel.testing`). See [Row and Tree Widgets](Row-and-Tree-Widgets).

### Usage

A field references a record with **record** (`RecordTypeUsage`, editor `record <RecordType>`), whose reference `recordType` specializes `FieldTypeReference.typeRef`. Its type is the referenced `RecordType` (`typeof_FieldTypeReference`, `typeof_RecordType`).

### Generation

The record's shape in the target code depends on the generation configuration flag `generateRecordAsEncapsulatedClass` (see [Generation Config](Generation-Config)).

**Default (flag off): public data structure.** ALFI `datatype` (`root_mapping_RecordType_DataType`), generated from `MyAdditions`:

```
namespace widgetassertions ;
datatype MyAdditions {
  public MyFlag : Boolean  ;
  public MyName : String  ;
  public Infos : String [ * ]  ;
}
```

| Java (`MyAdditions.java`) | C++ (`MyAdditions.h`) | C# (`MyAdditions.cs`) |
|---|---|---|
| `public class MyAdditions` with public fields, a no-arg constructor and an all-fields constructor | `struct MyAdditions` with public members, header only | `public struct MyAdditions` with public fields, a no-arg constructor and an all-fields constructor |

**Flag on: encapsulated class.** ALFI `class` (`root_mapping_RecordType_Class`) with private attributes and a getter per field. Model `de.vimotest.generationConfig.recordAsClass` sets `generateRecordAsEncapsulatedClass=true` in its `GenerationConfig` and defines `record type MyRecordObject { bool Flag }`. Generated Java (`MyRecordObject.java`):

```java
public class MyRecordObject {
  private Boolean Flag;
  public Boolean getFlag() {
    return this.Flag;
  }
}
```

C++ produces `class MyRecordObject` with `virtual bool getFlag();` in `MyRecordObject.h` and its body in `MyRecordObject.cpp`. C# produces `public class MyRecordObject` with `public virtual bool getFlag()`.

The flag also changes how generated tests read record members. Without it, they read fields directly (`actualMyAdditions.MyFlag`). With it, they call getters (`actualMyRecordObject.getFlag()`).

### Records in tests

A record value is asserted with a record pattern `{ field == value … }` (`RecordPattern` with one `FieldPattern` per checked field). Fields that are not listed are not checked. Scenario `Record Field Asserts` in `LowLevelFields_ViewTests`:

```
     then MyFieldAdditions == {
                                MyFlag == false
                                Infos == [ "A",  "B" ]
                                MyName == "Test"
                              }
      and MyFieldAdditionsList == [ {
                                      MyName == "Foo"
                                    } ]
```

Generated Java (`LowLevelFields_ViewTests_Test.java`, excerpt):

```java
    MyAdditions actualMyAdditions = this.sut.getMyFieldAdditions();
    Assert.assertFalse("Expected field 'MyFlag' has boolean value <false>, but it was <" + ((actualMyAdditions.MyFlag ? "true" : "false")) + ">", actualMyAdditions.MyFlag);
    ...
    Assert.assertEquals("Expected field 'MyName' has value <" + "Test" + ">, but it was <" + actualMyAdditions.MyName + ">", "Test", actualMyAdditions.MyName);
```

The full pattern syntax is described in [Pattern Language](Pattern-Language).

## Enums

### Enum Type and Enum Symbol

An **Enum Type** (`EnumType`, alias `enum type`, virtual package `struct.types.enum`) is a rootable enumeration. Its child `symbols` holds **Enum Symbols** (`EnumSymbol`, editor `symbol <name>`). `EnumType` implements `IValidViMoIdentifier`, `ICustomizableTypeInfo` and `IEnumDefinition`. Its type is the enum itself (`typeof_CustomEnumType`).

Root `CommandEnum` in `de.vimotest.sandbox`:

```
enum type CommandEnum
  symbol Value1
  symbol Value2
```

`IEnumDefinition` is shared with the fixed-choice widgets: a `ComboBoxWidget` with a fixed enumeration and a `RadioButtonGroupWidget` are enum definitions too and generate the same artifacts. [Widgets and Sub-Components](Widgets-and-Sub-Components) covers them.

### Usage

A field references an enum with **enum** (`EnumTypeReference`, editor `enum <EnumType>`), whose reference `enumType` specializes `FieldTypeReference.typeRef`. Root `GenericCommands_ViewModel` uses it as a command parameter:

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

Generated signatures (`commands/GenericCommands_ViewModel.*`):

| Target | Signature |
|---|---|
| ALFI | `public myCommand ( in Id: String , in MyFlag: Boolean , in Names: String [ * ] , in EnumValue: CommandEnum )` |
| Java | `public void myCommand(String Id, Boolean MyFlag, List<String> Names, CommandEnum EnumValue)` |
| C++ | `virtual void myCommand(std::string Id, bool MyFlag, std::vector<std::string> Names, CommandEnum EnumValue);` |
| C# | `public virtual void myCommand(string Id, bool MyFlag, System.Collections.Generic.List<string> Names, commands.CommandEnum EnumValue)` |

In a test, an enum value is written as an arrow followed by the symbol name (`EnumSymbolExpression`). Scenario `Generic Commands Call` in `GenericCommands_ViewTests`:

```
   when call command MyCommand("Foo", false, ["A", "B"], →Value1)
```

Generated Java: `this.sut.myCommand("Foo", false, Arrays.asList("A", "B"), CommandEnum.Value1);`. Generated C++: `this->sut->myCommand(std::string("Foo"), false, { std::string("A"), std::string("B") }, commands::CommandEnum::Value1);`.

### Generated enum and enum-to-string operation

For every `EnumType` (`root_mapping_EnumType`) the generator produces:

1. an ALFI `enum` in the namespace of the enum's virtual package, and
2. an ALFI `activity` that converts a symbol to its name (`root_mapping_ActivityConvertEnumSymbolToString`).

For `MyEnum` (virtual package `dependencies`, symbols `A`, `B`):

| Target | Enum | Enum-to-string operation |
|---|---|---|
| ALFI | `public enum MyEnum { A, B }` | `activity convertMyEnumToString ( in symbol: MyEnum ) : String` (returns `"A"`, `"B"`, otherwise `"?"`) |
| Java | `public enum MyEnum { A(), B() }` | class `ConvertMyEnumToString` with `public static String convertMyEnumToString(MyEnum symbol)` |
| C++ | `enum class MyEnum { A, B };` in `MyEnum.h` | free function `std::string convertMyEnumToString(MyEnum symbol)` in header-only `convertMyEnumToString.hpp` |
| C# | `public enum MyEnum { A, B }` | class `ConvertMyEnumToString` with `public static string Execute(dependencies.MyEnum symbol)` |

Generated tests call this operation to print the actual symbol name in assertion messages. Example from `RadioButton_ViewTests_Test.java`:

```java
Assert.assertEquals("Expected that radio button group Options has selected option <" + "OptionB" + ">, but was <" + ConvertOptionsToString.convertOptionsToString(this.sut.getOptionsRadioButtonGroupSelectedEntry()) + ">", RadioButton_ViewModelOptionsOption.OptionB, this.sut.getOptionsRadioButtonGroupSelectedEntry());
```

The default operation name is `convert<EnumName>ToString` (`ViewModelGeneratorNameHelper.getOperationNameForEnumToString`). With the generation configuration option `capitalizeOperationNames`, the default name starts with an upper-case letter (`ConvertMyEnumToString`); a custom operation name is used as written (see [Generation Config](Generation-Config)).

### Enum to String Operation Info

**Enum to String Operation Info** (`EnumToStringOperationInfo`) is an optional child `customEnumToStringOperationInfo` of every `IEnumDefinition`. You need it when the generated conversion function must fit an existing code base: a different function name, a different file, or a different C++ namespace. It is edited in the Inspector of the enum type, below the caption `define custom EnumToString operation info`:

| Setting | Editor | Effect |
|---|---|---|
| `customOperationName` | `customOperationName: <name>` | Replaces `convert<Enum>ToString` as the activity name (Java method and class name, C++ function name, C# class name) |
| `virtualPackage` | `virtual package: <pkg>` | Package / namespace of the generated activity (ALFI namespace, Java package, C# namespace). If it is empty, the enum root's virtual package is used. |
| `namespace` | `namespace: <ns>` | C++ namespace of the conversion function (emitted as `<<CustomCppNamespace>>`) |
| `@customFileName` attribute | `@customFileName '<name>'` (intention **Add Custom File Name**) | Base name of the generated C++ header |

The sandbox enum `CustomTypeInfoEnum` (virtual package `bindings`) sets all four: its conversion function becomes `ConvertMyEnumToStr` in the C++ namespace `customtypeinfo_namespace` and the header `MyCustomTypeInfoEnumValuesFile.hpp`, while the enum itself stays in `bindings`. [Name Bindings, §6.3](Name-Bindings#63-customtypeinfoenum-custom-enum-to-string-operation) shows its editor and the generated files for all targets.

For a `RadioButtonGroupWidget`, the info is only allowed when the group is a fixed enumeration. Otherwise the checker reports `Can only define custom EnumToString operation info, if isFixedEnumeration is set`.

### Dialog Result Enum

**dialog result** (`DialogResultEnum`) is a built-in pseudo-enum that can be chosen as a field type without defining an `EnumType`. It implements `IEnumTypeReferenceBase` (like `EnumTypeReference`), reports the type name `DialogResult` and creates four symbols in this order: `Ok`, `Cancel`, `Yes`, `No`. No ViewModel or testing generator template handles `DialogResultEnum`, and the sandbox does not use it. For generated code, define an explicit `enum type` with the needed symbols instead.

## Names, namespaces and custom type info

Names of Enum Types and Record Types follow `IValidViMoIdentifier`: non-empty, only word characters, `_` and spaces, and no leading or trailing space. The generator turns inner spaces into valid identifiers.

`EnumType` and `RecordType` implement `ICustomizableTypeInfo`. You can attach `@customTypeName` and `@customFileName` to them (intentions **Add Custom Type Name**, **Add Custom File Name**) and give them a `namespace`. Otherwise generated code takes its package or namespace from the root's virtual package. [Name Bindings](Name-Bindings) explains these bindings and the effective-namespace lookup.

## Checks and editor support

| Kind | Name (in `de.vimotest.types`) | What it does |
|---|---|---|
| Constraint | `FieldStructContent.canBeAncestor` | Rejects collections nested in collections and ALFI `any` as a field type |
| Constraint | `RecordType.canBeParent` / `toStringField` scope | Only fields in records; presentation field must be a `string` field of the same record |
| Constraint | `IValidViMoIdentifier.name` | Identifier syntax |
| Constraint | `CustomTypeNameBinding` / `CustomFileNameBinding` `canBeChild` | Attribute only on nodes that support it |
| Typesystem | `check_IStructContent` | `Duplicate name` when two named entries of the same list share a name (fields, widgets, record fields, command parameters) |
| Typesystem | `typeof_*` inference rules | Primitive types map to ALFI primitives; `optional<T>` has the type of `T`; enum and record references have the type of their target |
| Intention | Wrap/Unwrap `list<>`, Wrap/Unwrap `optional<>` | Wrap or unwrap a type node |
| Intention | Add Custom Type Name / Add Custom File Name | Toggle `@customTypeName` / `@customFileName` |

Fields also show the ALFI intentions of `TypedElementDefinition`, such as **Add Documentation**. Cross-language editor behavior is collected in [Editor Usability and Checks](Editor-Usability-and-Checks).

## See also

- [API Reference: Types](API-Reference-Types): every concept of `de.vimotest.types` in table form
- [Pattern Language](Pattern-Language): list, record and expression patterns for typed fields
- [Generation Config](Generation-Config): `generateRecordAsEncapsulatedClass`, `capitalizeOperationNames`
- [Name Bindings](Name-Bindings): custom type, file and namespace names
- [Commands and Operations](Commands-and-Operations) and [Dependencies and View Callbacks](Dependencies-and-View-Callbacks): typed parameters and results
- [Row and Tree Widgets](Row-and-Tree-Widgets): extra typed fields on rows
