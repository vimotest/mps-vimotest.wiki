# `de.vimotest.types` & Preprocessing API Reference

`de.vimotest.types` provides ViMoTest's UI- and target-language-independent type system, structured container abstractions, enumeration/record definitions, identifier validation, and target-code binding annotations (`@customTypeName`, `@customFileName`, namespace overrides). It extends `alfi` (`TypedElementDefinition`, `TypeName`, `SyntaxElement`) and uses concepts from `jetbrains.mps.lang.core`. The ViewModel generator contains the type-lowering rules. The types generator declares an empty `main` mapping configuration. [Language descriptor](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.types/de.vimotest.types.mpl) · [Types generator](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.types/generator/templates/de.vimotest.types.generator.templates@generator.mps)

> **Guide:** [Type System](Type-System) explains when to use typed fields instead of widgets, and shows each type with sandbox examples, generated code and test values. This page is the lookup table.

**Contents**

- [1. Design Intent](#1-design-intent)
- [2. Complete Concept, Interface & Enumeration Reference](#2-complete-concept-interface--enumeration-reference)
- [3. Editor Syntax, Constraints, Typesystem & Intentions](#3-editor-syntax-constraints-typesystem--intentions)
- [4. Lowering Behavior: `de.vimotest.types` -> ALFI -> Java / C++ / C#](#4-lowering-behavior-devimotesttypes---alfi---java--c--c)
- [5. Preprocessing Summary (`de.vimotest.generation.preprocessing`)](#5-preprocessing-summary-devimotestgenerationpreprocessing)

---

## 1. Design Intent

### 1.1 Decoupled Type System Extending ALFI
`de.vimotest.types` reuses ALFI’s type-name and typed-element concepts in ViewModels and tests.

- **`BuiltInType`** extends `alfi.SyntaxElement` and implements `alfi.TypeName` + `IViMoFieldType`, offering portable primitives (`BoolType`, `IntType`, `StringType`) and collection and optional wrappers (`ListType`, `SetType`, `MapType`, `OptionalType`).
- **`FieldStructContent`** extends `alfi.TypedElementDefinition`, enabling uniform typed fields across `ViewModelStateSection`, `IRowBasedViewWidget.additionalFields`, `RecordType`, the parameters of generic and load commands (`AbstractParameterizedCommand` extends `AbstractNamedStructType`), `OperationParameter`, and `OperationResult`.
- **Custom Domain Types** (`EnumType`, `RecordType`) are rootable `IReferenceableFieldType` definitions referenced via `EnumTypeReference` and `RecordTypeUsage` (both extending `FieldTypeReference`, which implements `alfi.TypeName`).
- **`DialogResultEnum`** implements `IEnumTypeReferenceBase` directly with fixed `"DialogResult"` semantics (`Ok`, `Cancel`, `Yes`, `No`) without requiring a user-defined `EnumType` root.
- **Custom Bindings (`ICustomizableTypeInfo`)**: `ICanHaveCustomTypeName` (`CustomTypeNameBinding`), `ICanHaveCustomFileName` (`CustomFileNameBinding`), and `ICanHaveCustomNamespace` (`namespace` property with virtual-package fallback) attach target naming/file/namespace overrides without polluting the logical domain model.

---

## 2. Complete Concept, Interface & Enumeration Reference

`de.vimotest.types` declares **35 concepts and interfaces** and **1 enumeration**. [Structure declarations](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.types/models/de.vimotest.types.structure.mps#L110)

### 2.1 Core Struct & Field Abstractions (`struct`, `struct.types`, root)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `AbstractType` | abstract concept | *none* | *none* | `BaseConcept` | *none* | Root abstraction for ViMoTest type definitions. |
| `AbstractStructType` | concept | `struct` | *none* | `AbstractType` | *none* | Base container holding ordered `IStructContent` members (`contents: IStructContent[0..*]`). |
| `AbstractNamedStructType` | concept | `struct` | *none* | `AbstractStructType` | `IValidViMoIdentifier` | Named struct container (base for `RecordType` and `AbstractParameterizedCommand`). |
| `IStructContent` | interface | `struct` | *none* | *none* | *none* | Marker interface for entries allowed inside `AbstractStructType.contents`. |
| `EmptyStructContent` | concept | `struct` | *none* | `BaseConcept` | `IStructContent` | Blank-line placeholder inside `AbstractStructType.contents` for projectional editing. |
| `FieldStructContent` | concept | `struct.types` | `primitive field` | `TypedElementDefinition` *(alfi)* | `IStructContent` | Typed named field (`typeName` + `name`); hides `alfi` visibility (`showVisibility() = false`) and powers ViewModel fields, record fields, row extra fields, and operation parameters/results. |
| `FieldTypeReference` | abstract concept | `struct.types` | *none* | `SyntaxElement` *(alfi)* | `TypeName` *(alfi)*, `IViMoFieldType` | Base concept for type usages referencing an `IReferenceableFieldType` (`typeRef`). |
| `IReferenceableFieldType` | interface | `struct.types` | *none* | `INamedConcept` | *none* | Implemented by user-defined types that can be referenced by `FieldTypeReference` (`IEnumDefinition`, `RecordType`). |

**Members (Group 2.1):**
- **`AbstractType`**: no own properties/children/references.
- **`AbstractStructType`**: child `contents -> IStructContent [0..*]`.
- **`AbstractNamedStructType`**: inherits `contents` and `IValidViMoIdentifier.name`.
- **`IStructContent`**, **`EmptyStructContent`**: no own members.
- **`FieldStructContent`**: inherits `typeName` and `name` from `alfi.TypedElementDefinition`. Behavior helpers: `isBooleanField()`, `isStringField()`, `isListField()`, `isOptionalField()`.
- **`FieldTypeReference`**: reference `typeRef -> IReferenceableFieldType [0..1]`.
- **`IReferenceableFieldType`**: inherits `name` from `INamedConcept`.

---

### 2.2 Built-In Primitive & Collection Types (`struct.types`, `struct.types.builtin`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `IViMoFieldType` | interface | `struct.types` | *none* | *none* | *none* | Marker interface for all valid ViMoTest field/nested type nodes (`BuiltInType`, `FieldTypeReference`, `IEnumTypeReferenceBase`). |
| `ICollectionFieldType` | interface | `struct.types` | *none* | `IViMoFieldType` | *none* | Marker interface for collection wrappers (`ListType`, `SetType`, `MapType`); excluded as direct element, key or value types of other collections under `FieldStructContent`. |
| `BuiltInType` | abstract concept | `struct.types` | *none* | `SyntaxElement` *(alfi)* | `TypeName` *(alfi)*, `IViMoFieldType` | Base for built-in ViMoTest primitive and wrapper types. |
| `BoolType` | concept | `struct.types.builtin` | `bool` | `BuiltInType` | *none* | Boolean primitive type. |
| `IntType` | concept | `struct.types.builtin` | `int` | `BuiltInType` | *none* | Integer primitive. ViMoTest maps it to ALFI `Integer`. |
| `StringType` | concept | `struct.types.builtin` | `string` | `BuiltInType` | *none* | String primitive type. |
| `ListType` | concept | `struct.types.builtin` | `list<>` | `BuiltInType` | `ICollectionFieldType` | Ordered sequence of `nestedType` elements. |
| `SetType` | concept | `struct.types.builtin` | `set<>` | `BuiltInType` | `ICollectionFieldType` | Unique collection of `nestedType` elements. |
| `MapType` | concept | `struct.types.builtin` | `map<>` | `BuiltInType` | `ICollectionFieldType` | Associative map from `nestedKeyType` to `nestedValueType`. |
| `OptionalType` | concept | `struct.types.builtin` | `optional<>` | `BuiltInType` | `IViMoFieldType` | Represents an optional value. Its `nestedType` child is required. |

`BoolType`, `IntType` and `StringType` are the only primitive types; there is no floating-point, date or character type.

**Members (Group 2.2):**
- **`IViMoFieldType`**, **`ICollectionFieldType`**, **`BuiltInType`**, **`BoolType`**, **`IntType`**, **`StringType`**: no own properties/children/references.
- **`ListType`**: child `nestedType -> IViMoFieldType [1]`.
- **`SetType`**: child `nestedType -> IViMoFieldType [1]`.
- **`MapType`**: children `nestedKeyType -> IViMoFieldType [1]`, `nestedValueType -> IViMoFieldType [1]`.
- **`OptionalType`**: child `nestedType -> IViMoFieldType [1]`.

---

### 2.3 Enumerations & References (`struct.types.enum`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `IEnumDefinition` | interface | `struct.types.enum` | *none* | `IReferenceableFieldType` | *none* | Unified contract for enum definitions (`EnumType`, `ComboBoxWidget`, `RadioButtonGroupWidget`) supporting `getSymbolNodes()` and optional `EnumToStringOperationInfo`. |
| `EnumType` | concept (rootable) | `struct.types.enum` | `enum type` | `BaseConcept` | `IValidViMoIdentifier`, `ICustomizableTypeInfo`, `IEnumDefinition` | User-defined enumeration root containing named `EnumSymbol` literals and optional enum-to-string helper configuration. |
| `EnumSymbol` | concept | `struct.types.enum` | `enum symbol` | `BaseConcept` | `INamedConcept` | Single literal member of an `EnumType`. |
| `EnumToStringOperationInfo` | concept | `struct.types.enum` | `enum to string operation info` | `BaseConcept` | `ICanHaveCustomFileName`, `ICanHaveCustomNamespace` | Configures the `convert<Enum>ToString` ALFI activity generated for every enum definition: `customOperationName` replaces the activity name, its `virtualPackage` sets the activity's package/namespace (fallback: the enum root's virtual package), `namespace` sets the C++ namespace (`<<CustomCppNamespace>>`), and a `@customFileName` attribute sets the C++ header name. Edited in the enum's Inspector (`define custom EnumToString operation info`). On a `RadioButtonGroupWidget` it requires `isFixedEnumeration`. |
| `IEnumTypeReferenceBase` | interface | `struct.types.enum` | *none* | `TypeName` *(alfi)*, `IViMoFieldType` | *none* | Common contract for enum type references (`EnumTypeReference`, `DialogResultEnum`) exposing `getEnumTypeName()` and `getSymbols()`. |
| `EnumTypeReference` | concept | `struct.types.enum` | `enum` | `FieldTypeReference` | `IEnumTypeReferenceBase` | Field type reference targeting an `EnumType` (`enum <EnumType>`). |
| `DialogResultEnum` | concept | `struct.types.enum` | `dialog result` | `BaseConcept` | `IEnumTypeReferenceBase` | Built-in pseudo-enum type representing `"DialogResult"` with four `EnumSymbol` nodes named `Ok`, `Cancel`, `Yes`, and `No`. |

**Members (Group 2.3):**
- **`IEnumDefinition`**: child `customEnumToStringOperationInfo -> EnumToStringOperationInfo [0..1]`.
- **`EnumType`**: child `symbols -> EnumSymbol [0..*]` *(plus inherited `customEnumToStringOperationInfo`, `name`, `namespace`)*.
- **`EnumSymbol`**: inherits `name` from `INamedConcept`.
- **`EnumToStringOperationInfo`**: property `customOperationName : string` *(plus inherited `ICanHaveCustomNamespace.namespace : string`)*.
- **`IEnumTypeReferenceBase`**: no own properties/children/references.
- **`EnumTypeReference`**: reference `enumType -> EnumType [0..1]` *(specializes `FieldTypeReference.typeRef`)*.
- **`DialogResultEnum`**: no own properties/children/references; `getEnumTypeName()` -> `"DialogResult"`, `getSymbols()` creates four `EnumSymbol` nodes in the order `Ok`, `Cancel`, `Yes`, `No`. No ViewModel or testing generator template handles `DialogResultEnum`, and the sandbox does not use it. [Dialog result behavior](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.types/models/de.vimotest.types.behavior.mps#L373-L509)

---

### 2.4 Record Types (`struct.types.record`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `RecordType` | concept (rootable) | `struct.types.record` | `record type` | `AbstractNamedStructType` | `IReferenceableFieldType`, `ICustomizableTypeInfo` | Root definition of a composite value/data record with typed `FieldStructContent` members and an optional `toStringField` presentation field. |
| `RecordTypeUsage` | concept | `struct.types.record` | `record` | `FieldTypeReference` | *none* | Field type reference targeting a `RecordType` (`record <RecordType>`). |

**Members (Group 2.4):**
- **`RecordType`**: `contents` specializes the inherited list to `FieldStructContent`. A record can contain multiple typed fields. The optional `toStringField` reference selects a string field from those contents. It only affects editors: list, table and tree views show it as an extra column for row fields of type `record R` or `list<record R>` (`AdditionalFieldPresentationHelper`); it is not used by code generation. [Specialized link](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.types/models/de.vimotest.types.structure.mps#L484-L507) · [Three-field record](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/widgetassertions/MyAdditions.alf#L5-L12)
- **`RecordTypeUsage`**: reference `recordType -> RecordType [0..1]` *(specializes `FieldTypeReference.typeRef`)*.

---

### 2.5 Custom Target Bindings (`bindings`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `ICustomizableTypeInfo` | interface | `bindings` | *none* | `ICanHaveCustomTypeName`, `ICanHaveCustomFileName`, `ICanHaveCustomNamespace` | *none* | Aggregate capability interface enabling custom type name, file name, and namespace overrides on `ViewModel`, `ViewModelFeatureTestSuite`, `EnumType`, `RecordType`, `IReferenceableDependency`, `ComboBoxWidget`, `ComboBoxEntriesFeature`, `RadioButtonGroupWidget`, and `IRowBasedFeature`. |
| `ICanHaveCustomTypeName` | interface | `bindings` | *none* | *none* | *none* | Opts a concept into `CustomTypeNameBinding` (`isCustomTypeNameSupported()`, `getCustomTypeNameDisplayName()`). |
| `CustomTypeNameBinding` | concept | `bindings` | *none* | `NodeAttribute` | *none* | Attribute (`@customTypeName '<customName>'`) overriding the generated ALFI classifier/type name. Operation and property names are overridden by `CustomOperationNameBinding` and `CustomPropertyNameBinding` in `de.vimotest.viewmodel`; see [Name Bindings](Name-Bindings). |
| `ICanHaveCustomFileName` | interface | `bindings` | *none* | *none* | *none* | Opts a concept into `CustomFileNameBinding` (`isCustomFileNameSupported()`). |
| `CustomFileNameBinding` | concept | `bindings` | *none* | `NodeAttribute` | *none* | Attribute (`@customFileName '<customBaseFileName>'`) emitting ALFI `<<CustomCppFileNameWithoutExtension>>`. |
| `ICanHaveCustomNamespace` | interface | `bindings` | *none* | *none* | *none* | Stores a `namespace` string; `getEffectiveNamespace()` resolves `own.namespace` -> ancestor `ICanHaveCustomNamespace.namespace` -> `getEffectiveVirtualPackage()`. |

**Members (Group 2.5):**
- **`CustomTypeNameBinding`**: properties `customName : string`, `old_customFileName : string` *(deprecated)*.
- **`CustomFileNameBinding`**: property `customBaseFileName : string`.
- **`ICanHaveCustomNamespace`**: property `namespace : string`.
- **`ICustomizableTypeInfo`**, **`ICanHaveCustomTypeName`**, **`ICanHaveCustomFileName`**: no own properties/children/references.
- Besides the `ICustomizableTypeInfo` implementors, `ICanHaveCustomTypeName` is implemented directly by `ICommand` and `ViewModelCommandSection`, and `ICanHaveCustomFileName` by `ViewModelCommandSection` and `EnumToStringOperationInfo`. See [Name Bindings](Name-Bindings).

---

### 2.6 Utility Concepts & Enumerations (`util`, root)

| Concept / Enum | Kind | `virtualPackage` | Alias | Extends / Default | Implements / Literals | Intent / Purpose |
|---|---|---|---|---|---|---|
| `IValidViMoIdentifier` | interface | `util` | *none* | `INamedConcept` | *none* | Enforces ViMoTest identifier syntax on `name` (`[\w _]+`, non-empty, no leading/trailing spaces; internal spaces normalized by generator). |
| `StringValue` | concept | `util` | `string` | `BaseConcept` | *none* | Standalone string wrapper (`value : string`) for reusable string-literal AST nodes. |
| `NullableBoolean` | enumeration | `util` | *none* | Default: *none* (`<none>`) | `TRUE` (`"true"`), `FALSE` (`"false"`) | Three-state boolean property type (unset, true, false) used e.g. by `CheckedFeature.defaultIsChecked`. |

---

## 3. Editor Syntax, Constraints, Typesystem & Intentions

[Editors](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.types/models/de.vimotest.types.editor.mps) · [Constraints](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.types/models/de.vimotest.types.constraints.mps#L147-L451) · [Type rules](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.types/models/de.vimotest.types.typesystem.mps#L148-L474) · [Intentions](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.types/models/de.vimotest.types.intentions.mps#L143-L556)

- **Projectional Editor Syntax**:
  - `EnumType`: `enum type <name>\n  <symbols...>`, each `EnumSymbol` as `symbol <name>`. The Inspector shows `virtual package` / `namespace` and, under `define custom EnumToString operation info`, the optional `EnumToStringOperationInfo`.
  - `RecordType` (`AbstractNamedStructType_AliasAndName_EC`): `record type <name> { … }` with `FieldStructContent` children (`<typeName> <name>` and `(presentation field)` badge when referenced by `toStringField`, configured in Inspector `toString field <toStringField>`).
  - `BoolType` / `IntType` / `StringType`: `bool` / `int` / `string`.
  - `ListType` / `SetType` / `MapType` / `OptionalType`: examples include `list<string>`, `set<int>`, `map<string, int>`, and `optional<bool>`.
  - `EnumTypeReference` / `RecordTypeUsage` / `DialogResultEnum`: `enum <enum name>` / `record <record name>` / `dialog result`.
  - Custom Bindings: `@customTypeName '<customName>'`, `@customFileName '<customBaseFileName>'`, `customOperationName: <name>` + namespace cell on `EnumToStringOperationInfo`.
- **Constraints**:
  - `IValidViMoIdentifier`: `name` must be non-empty, match `[\w _]+`, and must not start or end with a space `" "`.
  - `FieldStructContent`: `canBeAncestor` blocks `ICollectionFieldType` nested inside `ListType.nestedType`, `SetType.nestedType`, `MapType.nestedKeyType`, or `MapType.nestedValueType`. In other roles the constraint rejects `alfi.AnyTypeName`. `OptionalType` does not implement `ICollectionFieldType`.
  - `RecordType`: `canBeParent` restricts `contents` to `FieldStructContent` subtypes; `toStringField` scope is `contents` where `isStringField() == true`.
  - `CustomTypeNameBinding` / `CustomFileNameBinding`: `canBeChild` verifies `parent.isCustomTypeNameSupported()` / `parent.isCustomFileNameSupported()`.
- **Typesystem Rules**:
  - `check_IStructContent` flags `"Duplicate name"` on a named struct member if a named sibling shares its `name`.
  - Type inference: `BoolType` -> ALFI `Boolean`, `IntType` -> ALFI `Integer`, `StringType` -> ALFI `String`, `EnumType` -> self, `RecordType` -> self, `FieldTypeReference` -> `typeof(typeRef)`, `OptionalType` -> `typeof(nestedType)`. `ListType`, `SetType`, `MapType` and `DialogResultEnum` have no inference rule.
- **Intentions**:
  - `IViMoFieldType_MakeList_Intention`: Wrap/Unwrap selected `IViMoFieldType` in `list<>` (`ListType`).
  - `IViMoFieldType_MakeOptional_Intention`: Wrap/Unwrap selected `IViMoFieldType` in `optional<>` (`OptionalType`).
  - `ToggleCustomTypeNameBinding`: Toggle `@customTypeName` on `ICanHaveCustomTypeName`.
  - `ToggleCustomFileNameBinding`: Toggle `@customFileName` on `ICanHaveCustomFileName`.

---

## 4. Lowering Behavior: `de.vimotest.types` -> ALFI -> Java / C++ / C#

The ViewModel generator selects ALFI type names in `switch_BuiltInType` and sets multiplicity on the containing declaration. The target columns show ALFI 2026.2.0 mappings and generated examples. [Built-in type switch](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/generator/templates/de.vimotest.viewmodel.generator.templates@generator.mps#L3666-L3941) · [Field and getter templates](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/generator/templates/de.vimotest.viewmodel.generator.templates@generator.mps#L4463-L4755) · [ALFI version](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/build.gradle#L6) · [ALFI target mappings](https://github.com/vimotest/mps-alfi/blob/2026.2.0/solutions/alfi.StandardModelLibrary/models/mappings.mps)

| `de.vimotest.types` Construct | ALFI Intermediate Representation (`de.vimotest.viewmodel.generator`) | Java (`alfi.toJavaBaseLanguage` + `mappings.mps`) | C++ (`alfi.toCppBaseLanguage` + `mappings.mps`) | C# (`alfi.toCsBaseLanguage` + `mappings.mps`) |
|---|---|---|---|---|
| `BoolType` | `Alf::Library::PrimitiveTypes::Boolean` | `java.lang.Boolean` *(mapping)* / `Boolean` | `bool` *(via `CppBaseLanguage.BoolType`)* | `bool` *(via `CsBaseLanguage.BoolType`, primitive value type)* |
| `IntType` | `Alf::Library::PrimitiveTypes::Integer` | `java.lang.Integer` *(mapping)* / `Integer` | `int` *(via `CppBaseLanguage.IntType`)* | `int` *(via `CsBaseLanguage.IntType`, primitive value type)* |
| `StringType` | `Alf::Library::PrimitiveTypes::String` | `java.lang.String` | `std::string` | `string` *(via `CsBaseLanguage.StringType`)* |
| `ListType<T>` | `TypedElementDefinition` with `typeName = T` and `[0..*]` (`OnesidedMultiplicityRange` upper `*` via `FieldStructContent.isListField()`) | `java.util.List<T>` (`LinkedList<>()` in the generated field example) | `std::vector<T>` | `System.Collections.Generic.List<T>` |
| `SetType<T>` | `Alf::Library::CollectionClasses::Set<T>` | `java.util.Set<T>` (`LinkedHashSet` on instantiation) | `std::set<T>` | `System.Collections.Generic.ISet<T>` (`HashSet` on instantiation) |
| `MapType<K, V>` | `Alf::Library::CollectionClasses::Map<K, V>` | `java.util.Map<K, V>` (`LinkedHashMap` on instantiation) | `std::map<K, V>` | `System.Collections.Generic.IDictionary<K, V>` (`Dictionary` on instantiation) |
| `OptionalType<T>` on a field | `TypedElementDefinition` with `typeName = T`, `forceOptional = true`, and `0..1` (`TwosidedMultiplicityRange` via `FieldStructContent.isOptionalField()`) | Boxed or reference `T` by default. ALFI also has a `useJavaOptionals` generation option. | `std::optional<T>` | `T?` (`CsBaseLanguage.OptionalType` for `CsTypeHelper.isPrimitiveValueType`) or plain `T` (for reference types) |
| `EnumType` + `EnumSymbol` | `alfi.EnumerationDefinition` (`root_mapping_EnumType`) + `alfi.ActivityDefinition` `convert<Name>ToString` (or `customOperationName`) with `<<CppHeaderOnlyFile>>` stereotype (`root_mapping_ActivityConvertEnumSymbolToString`) | Java `enum`; class `Convert<Name>ToString` with static method `convert<Name>ToString(symbol)` | C++ `enum class` in `<Name>.h`; free function in header-only `convert<Name>ToString.hpp` | C# `enum`; class `Convert<Name>ToString` with static method `Execute(symbol)` |
| `EnumTypeReference` | `QualifiedTypeName` -> `INamedConcept_EnumerationDefinition` | Reference to generated Java enum | Reference to generated C++ enum | Reference to generated C# enum |
| `DialogResultEnum` | Supplies a name and symbol nodes through behavior. The ViewModel generator has no reduction for this concept. | — | — | — |
| `RecordType` (`!generateRecordAsEncapsulatedClass`) | `alfi.DataTypeDefinition` (`root_mapping_RecordType_DataType`) with public fields and no getters | `public class` with public fields & constructors (no getters) | `struct` with public fields | `public struct` with public fields & constructors |
| `RecordType` (`generateRecordAsEncapsulatedClass`) | `alfi.ClassDefinition` (`root_mapping_RecordType_Class`) with private fields + public getter operations | Encapsulated Java class with getters | Encapsulated C++ class with getters | Encapsulated C# class with getters |
| `RecordTypeUsage` | `QualifiedTypeName` -> `RecordType_ClassifierDefinition` | Reference to record class | Reference to generated struct or class | Reference to generated struct or class |
| `CustomFileNameBinding` / `CustomCppFileNameWithoutExtension` | `<<CustomCppFileNameWithoutExtension>>` ALFI stereotype (dropped attribute after copy) | Ignored by Java target | Uses the configured base name for applicable C++ output files | Ignored by C# target |
| `ICanHaveCustomNamespace` / `CustomTypeNameBinding` | `CustomTypeNameBinding` supplies a generated name. Where `hasCustomNamespace()` is true, the template emits `<<CustomCppNamespace>>` with the effective namespace; an explicit `namespace` value therefore changes only the C++ output, while Java packages and C# namespaces keep following the virtual package. `AddAlfiNamespacesScript` builds the ALFI namespace hierarchy | Namespace/package structure from `virtualPackage` & `AlfNamespaceGenerator` | Replaces `.` with `::` via `CppNamingHelper.toCppNamespaceName` | C# namespace hierarchy |

The `MyOptBool` field illustrates the target differences. Its ALFI declaration is `Boolean [0..1]`, and the generated types are Java `Boolean`, C++ `std::optional<bool>`, and C# `bool?`. The dependency-operation parameter and result templates handle list multiplicity explicitly and omit the field template’s optional handling. [ALFI field](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/widgetassertions/LowLevelFields_ViewModel.alf#L26-L36) · [Java](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/widgetassertions/LowLevelFields_ViewModel.java#L22-L27) · [C++](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/widgetassertions/LowLevelFields_ViewModel.h#L30-L37) · [C#](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/widgetassertions/LowLevelFields_ViewModel.cs#L28-L37) · [Operation templates](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/generator/templates/de.vimotest.viewmodel.generator.templates@generator.mps#L5659-L5776)

The activity name `convert<Name>ToString` starts with a lower-case letter unless the generation configuration sets `capitalizeOperationNames`; a `customOperationName` is used as written. Generated tests call the activity to print the actual symbol in assertion messages (e.g. `ConvertOptionsToString.convertOptionsToString(...)` in `RadioButton_ViewTests_Test.java`). [Generated enum example](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/dependencies/ConvertMyEnumToString.java)

`ListType` and `OptionalType` are not ALFI types: `switch_BuiltInType` copies the nested type, and the field template expresses the wrapper as multiplicity (`[*]` / `[0..1]`). `SetType` and `MapType` become the ALFI collection classes `Set<T>` and `Map<K, V>`. The sandbox `Logger` dependency shows the map mapping (Java `Map<String, String>`, C++ `std::map<std::string, std::string>`, C# `IDictionary<string, string>`); the sandbox has no `set<>` usage.

For set and map instantiation, the ALFI backends choose the concrete collection types shown above. [Java instance creation](https://github.com/vimotest/mps-alfi/blob/2026.2.0/languages/alfi.toJavaBaseLanguage/generator/templates/alfi.toJavaBaseLanguage.generator.helper.mps#L194-L310) · [C# instance creation](https://github.com/vimotest/mps-alfi/blob/2026.2.0/languages/alfi.toCsBaseLanguage/generator/templates/alfi.toCsBaseLanguage.generator.cshelper.mps#L610-L721)

---

## 5. Preprocessing Summary (`de.vimotest.generation.preprocessing`)

`de.vimotest.generation.preprocessing` has an empty structure model. Its generator depends on `de.vimotest.viewmodel.testing.generator` and rewrites testing-language nodes in `main_dataDrivenReplacement`. `ViMoTestToAlfiGenPlan` runs preprocessing in its own step, records a checkpoint, then applies the types, ViewModel and testing generators. [Generator dependency](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.generation.preprocessing/de.vimotest.generation.preprocessing.mpl) · [Generation plan](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.genplan/models/de.vimotest.genplan.vimotestToAlfi@genplan.mps#L40-L69)

1. **Pre-mapping script (`drop_ignoredSuites`)**:
   - Scans the input model for `ViewModelFeatureTestSuite` nodes with `ignore == true` and removes them before the root mapping. [Ignored-suite script](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.generation.preprocessing/generator/templates/de.vimotest.generation.preprocessing.generator.templates@generator.mps#L819-L871)
2. **Data-Driven Test Expansion (`root_DataDrivenViewModelTestScenario` root mapping rule)**:
   - Triggers for each `ViewModelTestScenario` whose `dataTable != null` (deduplicated per generation session via key `"ViewModelTestScenario-" + fqName`).
   - Creates a new `ViewModelFeatureTestSuite` named `"<baseSuiteName> <scenarioName> DataDriven"` targeting the same `targetViewModel`, copying `virtualPackage` from the base suite and `smodelAttribute` children from the source scenario. [Attribute and package transfer](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.generation.preprocessing/generator/templates/de.vimotest.generation.preprocessing.generator.templates@generator.mps#L610-L690)
   - Iterates `dataTable.rows`: for each row, creates a `ViewModelTestScenario` named `<baseScenarioName>_<row.values joined by '_'>`, copying `contextWithDescription` and `whenThenDescriptions` with `DataDrivenPlaceholderReplacer.replacePlaceholders`. On each copy the helper writes the row value for the referenced column into the annotated property and removes its placeholder attribute. [Placeholder replacement](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/generator/templates/de.vimotest.viewmodel.testing.generator.utils.mps#L4629-L4745)
3. **Post-mapping script (`drop_scenarioWithDataTable`)**:
   - Deletes the original template `ViewModelTestScenario` nodes that have `dataTable != null`.
   - Deletes any `ViewModelFeatureTestSuite` whose `tests` list is empty. The sandbox’s `DataDrivenTable` example produces separate Java tests for the Max and Alice rows. [Cleanup script](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.generation.preprocessing/generator/templates/de.vimotest.generation.preprocessing.generator.templates@generator.mps#L697-L813) · [Generated tests](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/DataDrivenViewModel_DataDrivenTests_DataDrivenTable_DataDriven_Tests_Test.java#L20-L34)
