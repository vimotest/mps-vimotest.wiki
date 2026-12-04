# `de.vimotest.types` & Preprocessing API Reference

**Language ID / Purpose:** `de.vimotest.types` provides ViMoTest's UI- and target-language-independent type system, structured container abstractions, enumeration/record definitions, identifier validation, and target-code binding annotations (`@customTypeName`, `@customFileName`, namespace overrides). It extends `alfi` (`TypedElementDefinition`, `TypeName`, `SyntaxElement`) and `jetbrains.mps.lang.core`, while its lowering templates reside in `de.vimotest.viewmodel.generator` (the generator model inside `de.vimotest.types` itself is an empty placeholder).

> **Schema Note:** Across `de.vimotest.types`, MPS `shortDescription` metadata is unset (`—`) on all 35 concepts/interfaces and 1 enumeration; the **Intent / Purpose** and behavior descriptions below are derived directly from structure definitions, behavior descriptors, constraints, typesystem rules, editors, and generator templates.

---

## 1. Design Intent

### 1.1 Decoupled Type System Extending ALFI
Rather than embedding C++, Java, or C# types directly in ViewModels and tests, `de.vimotest.types` wraps and constrains a curated subset of `alfi`:
- **`BuiltInType`** extends `alfi.SyntaxElement` and implements `alfi.TypeName` + `IViMoFieldType`, offering portable primitives (`BoolType`, `IntType`, `StringType`) and single-level collections/wrappers (`ListType`, `SetType`, `MapType`, `OptionalType`).
- **`FieldStructContent`** extends `alfi.TypedElementDefinition`, enabling uniform typed fields across `ViewModelStateSection`, `IRowBasedViewWidget.additionalFields`, `RecordType`, `OperationParameter`, and `OperationResult`.
- **Custom Domain Types** (`EnumType`, `RecordType`) are rootable `IReferenceableFieldType` definitions referenced via `EnumTypeReference` and `RecordTypeUsage` (both extending `FieldTypeReference`, which implements `alfi.TypeName`).
- **`DialogResultEnum`** implements `IEnumTypeReferenceBase` directly with fixed `"DialogResult"` semantics (`Ok`, `Cancel`, `Yes`, `No`) without requiring a user-defined `EnumType` root.
- **Custom Bindings (`ICustomizableTypeInfo`)**: `ICanHaveCustomTypeName` (`CustomTypeNameBinding`), `ICanHaveCustomFileName` (`CustomFileNameBinding`), and `ICanHaveCustomNamespace` (`namespace` property with virtual-package fallback) attach target naming/file/namespace overrides without polluting the logical domain model.

---

## 2. Complete Concept, Interface & Enumeration Reference

All **35 concepts/interfaces** and **1 enumeration** in `de.vimotest.types` are documented below. *(Column `Short Desc.` is `—` for all entries as none are defined in structure metadata.)*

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
| `IReferenceableFieldType` | interface | `struct.types` | *none* | *none* | `INamedConcept` | Implemented by user-defined types that can be referenced by `FieldTypeReference` (`IEnumDefinition`, `RecordType`). |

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
| `ICollectionFieldType` | interface | `struct.types` | *none* | *none* | `IViMoFieldType` | Marker interface for collection wrappers (`ListType`, `SetType`, `MapType`); disallowed inside other collections by `FieldStructContent` constraint. |
| `BuiltInType` | abstract concept | `struct.types` | *none* | `SyntaxElement` *(alfi)* | `TypeName` *(alfi)*, `IViMoFieldType` | Base for built-in ViMoTest primitive and wrapper types. |
| `BoolType` | concept | `struct.types.builtin` | `bool` | `BuiltInType` | *none* | Boolean primitive type. |
| `IntType` | concept | `struct.types.builtin` | `int` | `BuiltInType` | *none* | 32-bit/platform integer primitive type. |
| `StringType` | concept | `struct.types.builtin` | `string` | `BuiltInType` | *none* | String primitive type. |
| `ListType` | concept | `struct.types.builtin` | `list<>` | `BuiltInType` | `ICollectionFieldType` | Ordered sequence of `nestedType` elements. |
| `SetType` | concept | `struct.types.builtin` | `set<>` | `BuiltInType` | `ICollectionFieldType` | Unique collection of `nestedType` elements. |
| `MapType` | concept | `struct.types.builtin` | `map<>` | `BuiltInType` | `ICollectionFieldType` | Associative map from `nestedKeyType` to `nestedValueType`. |
| `OptionalType` | concept | `struct.types.builtin` | `optional<>` | `BuiltInType` | `IViMoFieldType` | Optional/nullable wrapper around `nestedType` (multiplicity `[0..1]`). |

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
| `IEnumDefinition` | interface | `struct.types.enum` | *none* | *none* | `IReferenceableFieldType` | Unified contract for enum definitions (`EnumType`, `ComboBoxWidget`, `RadioButtonGroupWidget`) supporting `getSymbolNodes()` and optional `EnumToStringOperationInfo`. |
| `EnumType` | concept (rootable) | `struct.types.enum` | `enum type` | `BaseConcept` | `IValidViMoIdentifier`, `ICustomizableTypeInfo`, `IEnumDefinition` | User-defined enumeration root containing named `EnumSymbol` literals and optional enum-to-string helper configuration. |
| `EnumSymbol` | concept | `struct.types.enum` | `enum symbol` | `BaseConcept` | `INamedConcept` | Single literal member of an `EnumType`. |
| `EnumToStringOperationInfo` | concept | `struct.types.enum` | `enum to string operation info` | `BaseConcept` | `ICanHaveCustomFileName`, `ICanHaveCustomNamespace` | Configures the generated `convert<Enum>ToString` ALFI activity (custom operation name, custom file name, custom namespace). |
| `IEnumTypeReferenceBase` | interface | `struct.types.enum` | *none* | *none* | `TypeName` *(alfi)*, `IViMoFieldType` | Common contract for enum type references (`EnumTypeReference`, `DialogResultEnum`) exposing `getEnumTypeName()` and `getSymbols()`. |
| `EnumTypeReference` | concept | `struct.types.enum` | `enum` | `FieldTypeReference` | `IEnumTypeReferenceBase` | Field type reference targeting an `EnumType` (`enum <EnumType>`). |
| `DialogResultEnum` | concept | `struct.types.enum` | `dialog result` | `BaseConcept` | `IEnumTypeReferenceBase` | Built-in pseudo-enum type representing `"DialogResult"` with fixed symbols `["Ok", "Cancel", "Yes", "No"]`. |

**Members (Group 2.3):**
- **`IEnumDefinition`**: child `customEnumToStringOperationInfo -> EnumToStringOperationInfo [0..1]`.
- **`EnumType`**: child `symbols -> EnumSymbol [0..*]` *(plus inherited `customEnumToStringOperationInfo`, `name`, `namespace`)*.
- **`EnumSymbol`**: inherits `name` from `INamedConcept`.
- **`EnumToStringOperationInfo`**: property `customOperationName : string` *(plus inherited `ICanHaveCustomNamespace.namespace : string`)*.
- **`IEnumTypeReferenceBase`**: no own properties/children/references.
- **`EnumTypeReference`**: reference `enumType -> EnumType [0..1]` *(specialized alongside `FieldTypeReference.typeRef`)*.
- **`DialogResultEnum`**: no own properties/children/references; `getEnumTypeName()` -> `"DialogResult"`, `getSymbols()` -> `["Ok", "Cancel", "Yes", "No"]`.

---

### 2.4 Record Types (`struct.types.record`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `RecordType` | concept (rootable) | `struct.types.record` | `record type` | `AbstractNamedStructType` | `IReferenceableFieldType`, `ICustomizableTypeInfo` | Root definition of a composite value/data record with typed `FieldStructContent` members and an optional `toStringField` presentation field. |
| `RecordTypeUsage` | concept | `struct.types.record` | `record` | `FieldTypeReference` | *none* | Field type reference targeting a `RecordType` (`record <RecordType>`). |

**Members (Group 2.4):**
- **`RecordType`**: child `contents -> FieldStructContent [0..1]` *(specializing `AbstractStructType.contents[0..*]`; `RecordType_Constraints.canBeParent` restricts children of `contents` to `FieldStructContent` subtypes)*; reference `toStringField -> FieldStructContent [0..1]` *(scoped to `contents` where `isStringField() == true`)*.
- **`RecordTypeUsage`**: reference `recordType -> RecordType [0..1]` *(alongside inherited `FieldTypeReference.typeRef`)*.

---

### 2.5 Custom Target Bindings (`bindings`)

| Concept / Interface | Kind | `virtualPackage` | Alias | Extends | Implements | Intent / Purpose |
|---|---|---|---|---|---|---|
| `ICustomizableTypeInfo` | interface | `bindings` | *none* | *none* | `ICanHaveCustomTypeName`, `ICanHaveCustomFileName`, `ICanHaveCustomNamespace` | Aggregate capability interface enabling custom type name, file name, and namespace overrides on `ViewModel`, `EnumType`, `RecordType`, `IReferenceableDependency`, `ComboBoxWidget`, `ComboBoxEntriesFeature`, `RadioButtonGroupWidget`, and `IRowBasedFeature`. |
| `ICanHaveCustomTypeName` | interface | `bindings` | *none* | *none* | *none* | Opts a concept into `CustomTypeNameBinding` (`isCustomTypeNameSupported()`, `getCustomTypeNameDisplayName()`). |
| `CustomTypeNameBinding` | concept | `bindings` | *none* | `NodeAttribute` | *none* | Attribute (`@customTypeName '<customName>'`) overriding the generated ALFI classifier/operation/type name. |
| `ICanHaveCustomFileName` | interface | `bindings` | *none* | *none* | *none* | Opts a concept into `CustomFileNameBinding` (`isCustomFileNameSupported()`). |
| `CustomFileNameBinding` | concept | `bindings` | *none* | `NodeAttribute` | *none* | Attribute (`@customFileName '<customBaseFileName>'`) emitting ALFI `<<CustomCppFileNameWithoutExtension>>`. |
| `ICanHaveCustomNamespace` | interface | `bindings` | *none* | *none* | *none* | Stores a `namespace` string; `getEffectiveNamespace()` resolves `own.namespace` -> ancestor `ICanHaveCustomNamespace.namespace` -> `getEffectiveVirtualPackage()`. |

**Members (Group 2.5):**
- **`CustomTypeNameBinding`**: properties `customName : string`, `old_customFileName : string` *(deprecated)*.
- **`CustomFileNameBinding`**: property `customBaseFileName : string`.
- **`ICanHaveCustomNamespace`**: property `namespace : string`.
- **`ICustomizableTypeInfo`**, **`ICanHaveCustomTypeName`**, **`ICanHaveCustomFileName`**: no own properties/children/references.

---

### 2.6 Utility Concepts & Enumerations (`util`, root)

| Concept / Enum | Kind | `virtualPackage` | Alias | Extends / Default | Implements / Literals | Intent / Purpose |
|---|---|---|---|---|---|---|
| `IValidViMoIdentifier` | interface | `util` | *none* | *none* | `INamedConcept` | Enforces ViMoTest identifier syntax on `name` (`[\w _]+`, non-empty, no leading/trailing spaces; internal spaces normalized by generator). |
| `StringValue` | concept | `util` | `string` | `BaseConcept` | *none* | Standalone string wrapper (`value : string`) for reusable string-literal AST nodes. |
| `NullableBoolean` | enumeration | `util` | *none* | Default: *none* (`<none>`) | `TRUE` (`"true"`), `FALSE` (`"false"`) | Three-state boolean property type (unset, true, false) used e.g. by `CheckedFeature.defaultIsChecked`. |

---

## 3. Editor Syntax, Constraints, Typesystem & Intentions

- **Projectional Editor Syntax**:
  - `EnumType`: `enum type <name>\n  <symbols...>`
  - `RecordType` (`AbstractNamedStructType_AliasAndName_EC`): `record type <name>` with `FieldStructContent` children (`<typeName> <name>` and `(presentation field)` badge when referenced by `toStringField`, configured in Inspector `toString field <toStringField>`).
  - `BoolType` / `IntType` / `StringType`: `bool` / `int` / `string`.
  - `ListType` / `SetType` / `MapType` / `OptionalType`: `list<<nestedType>>`, `set<<nestedType>>`, `map<<nestedKeyType>, <nestedValueType>>`, `optional<<nestedType>>`.
  - `EnumTypeReference` / `RecordTypeUsage` / `DialogResultEnum`: `enum <typeRef>` / `record <typeRef>` / `dialog result`.
  - Custom Bindings: `@customTypeName '<customName>'`, `@customFileName '<customBaseFileName>'`, `customOperationName: <name>` + namespace cell on `EnumToStringOperationInfo`.
- **Constraints**:
  - `IValidViMoIdentifier`: `name` must be non-empty, match `[\w _]+`, and must not start or end with a space `" "`.
  - `FieldStructContent`: `canBeAncestor` blocks `ICollectionFieldType` nested inside `ListType.nestedType`, `SetType.nestedType`, `MapType.nestedKeyType`, or `MapType.nestedValueType` (no nested collections), and forbids `alfi.AnyTypeName`.
  - `RecordType`: `canBeParent` restricts `contents` to `FieldStructContent` subtypes; `toStringField` scope is `contents` where `isStringField() == true`.
  - `CustomTypeNameBinding` / `CustomFileNameBinding`: `canBeChild` verifies `parent.isCustomTypeNameSupported()` / `parent.isCustomFileNameSupported()`.
- **Typesystem Rules**:
  - `check_IStructContent_NonTypesystemRule`: flags `"Duplicate name"` when two `INamedConcept` siblings under the same `AbstractStructType` share a `name`.
  - Type inference: `BoolType` -> ALFI `Boolean`, `IntType` -> ALFI `Integer`, `StringType` -> ALFI `String`, `EnumType` -> self, `RecordType` -> self, `FieldTypeReference` -> `typeof(typeRef)`, `OptionalType` -> `typeof(nestedType)`.
- **Intentions**:
  - `IViMoFieldType_MakeList_Intention`: Wrap/Unwrap selected `IViMoFieldType` in `list<>` (`ListType`).
  - `IViMoFieldType_MakeOptional_Intention`: Wrap/Unwrap selected `IViMoFieldType` in `optional<>` (`OptionalType`).
  - `ToggleCustomTypeNameBinding`: Toggle `@customTypeName` on `ICanHaveCustomTypeName`.
  - `ToggleCustomFileNameBinding`: Toggle `@customFileName` on `ICanHaveCustomFileName`.

---

## 4. Lowering Behavior: `de.vimotest.types` -> ALFI -> Java / C++ / C#

All `de.vimotest.types` lowering occurs in `de.vimotest.viewmodel.generator` (`switch_BuiltInType`, `reduce_FieldStructContent_*`, `root_mapping_EnumType`, `root_mapping_ActivityConvertEnumSymbolToString`, `root_mapping_RecordType_DataType`, `root_mapping_RecordType_Class`), and is subsequently compiled by `mps-alfi` (`mappings.mps`, `alfi.toJavaBaseLanguage`, `alfi.toCppBaseLanguage`, `alfi.toCsBaseLanguage`):

| `de.vimotest.types` Construct | ALFI Intermediate Representation (`de.vimotest.viewmodel.generator`) | Java (`alfi.toJavaBaseLanguage` + `mappings.mps`) | C++ (`alfi.toCppBaseLanguage` + `mappings.mps`) | C# (`alfi.toCsBaseLanguage` + `mappings.mps`) |
|---|---|---|---|---|
| `BoolType` | `alfStandardModelLibrary::PrimitiveTypes::Boolean` | `java.lang.Boolean` *(mapping)* / `Boolean` | `bool` *(via `CppBaseLanguage.BoolType`)* | `bool` *(via `CsBaseLanguage.BoolType`, primitive value type)* |
| `IntType` | `alfStandardModelLibrary::PrimitiveTypes::Integer` | `java.lang.Integer` *(mapping)* / `Integer` | `int` *(via `CppBaseLanguage.IntType`)* | `int` *(via `CsBaseLanguage.IntType`, primitive value type)* |
| `StringType` | `alfStandardModelLibrary::PrimitiveTypes::String` | `java.lang.String` | `std::string` | `string` *(via `CsBaseLanguage.StringType`)* |
| `ListType<T>` | `TypedElementDefinition` with `typeName = T` and `[0..*]` (`OnesidedMultiplicityRange` upper `*` via `FieldStructContent.isListField()`) | `java.util.List<T>` (`LinkedList<>()` default field initializer; `ArrayList` in `mappings.mps`) | `std::vector<T>` | `System.Collections.Generic.List<T>` |
| `SetType<T>` | `alfStandardModelLibrary::CollectionClasses::Set<T>` | `java.util.Set<T>` (`LinkedHashSet` on instantiation) | `std::set<T>` | `System.Collections.Generic.ISet<T>` (`HashSet` on instantiation) |
| `MapType<K, V>` | `alfStandardModelLibrary::CollectionClasses::Map<K, V>` | `java.util.Map<K, V>` (`LinkedHashMap` on instantiation) | `std::map<K, V>` | `System.Collections.Generic.IDictionary<K, V>` (`Dictionary` on instantiation) |
| `OptionalType<T>` | `TypedElementDefinition` with `typeName = T`, `forceOptional = true`, and `0..1` (`TwosidedMultiplicityRange` via `FieldStructContent.isOptionalField()`) | Nullable `T` directly (`AlfiGenerationContextOptionHandler.getUseJavaOptionalForGeneration` defaults to `false`; emits `java.util.Optional<T>` only if enabled) | `std::optional<T>` | `T?` (`CsBaseLanguage.OptionalType` for `CsTypeHelper.isPrimitiveValueType`) or plain `T` (for reference types) |
| `EnumType` + `EnumSymbol` | `alfi.EnumerationDefinition` (`root_mapping_EnumType`) + `alfi.ActivityDefinition` `convert<Name>ToString` (or `customOperationName`) with `<<CppHeaderOnlyFile>>` stereotype (`root_mapping_ActivityConvertEnumSymbolToString`) | Java enum + static helper activity | C++ enum (`EnumType`) + header-only helper `.h` / `.hpp` via `CppNamingHelper.toCppHeaderOnlyFileName` | C# enum + helper activity |
| `EnumTypeReference` | `QualifiedTypeName` -> `INamedConcept_EnumerationDefinition` | Reference to generated Java enum | Reference to generated C++ enum | Reference to generated C# enum |
| `DialogResultEnum` | Behavior-only pseudo-enum (`getEnumTypeName() = "DialogResult"`, `["Ok","Cancel","Yes","No"]`; no lowering template in `de.vimotest.viewmodel.generator`) | *Not lowered directly by `de.vimotest.viewmodel.generator`* | *Not lowered directly by `de.vimotest.viewmodel.generator`* | *Not lowered directly by `de.vimotest.viewmodel.generator`* |
| `RecordType` (`!generateRecordAsEncapsulatedClass`) | `alfi.DataTypeDefinition` (`root_mapping_RecordType_DataType`) with public fields and no getters | `public class` with public fields & constructors (no getters) | `struct` with public fields | `public struct` with public fields & constructors |
| `RecordType` (`generateRecordAsEncapsulatedClass`) | `alfi.ClassDefinition` (`root_mapping_RecordType_Class`) with private fields + public getter operations | Encapsulated Java class with getters | Encapsulated C++ class with getters | Encapsulated C# class with getters |
| `RecordTypeUsage` | `QualifiedTypeName` -> `RecordType_ClassifierDefinition` | Reference to generated class | Reference to generated class | Reference to generated class |
| `CustomFileNameBinding` / `CustomCppFileNameWithoutExtension` | `<<CustomCppFileNameWithoutExtension>>` ALFI stereotype (dropped attribute after copy) | Ignored by Java target | Emits `<customBaseFileName>.h` / `.cpp` via `CppNamingHelper` | Ignored by C# target |
| `ICanHaveCustomNamespace` / `CustomTypeNameBinding` | `<<CustomCppNamespace>>` ALFI stereotype (using `namespace` or ancestor/virtualPackage); overrides classifier/activity name; `AddAlfiNamespacesScript` creates missing ALFI namespace hierarchy | Namespace/package structure from `virtualPackage` & `AlfNamespaceGenerator` | Replaces `.` with `::` via `CppNamingHelper.toCppNamespaceName` | C# namespace hierarchy |

---

## 5. Preprocessing Summary (`de.vimotest.generation.preprocessing`)

`de.vimotest.generation.preprocessing` defines **0 concepts, interfaces, enums, or data types**; it consists purely of an MPS generator extending `de.vimotest.viewmodel.testing.generator` and targeting `de.vimotest.viewmodel.testing`. It runs *before* the main ViMoTest-to-ALFI generator via mapping configuration `main_dataDrivenReplacement`:

1. **Pre-mapping script (`drop_ignoredSuites`)**:
   - Scans the input model for `ViewModelFeatureTestSuite` nodes with `ignore == true` and deletes them immediately so ignored suites produce no downstream test classes or helper artifacts.
2. **Data-Driven Test Expansion (`root_DataDrivenViewModelTestScenario` root mapping rule)**:
   - Triggers for each `ViewModelTestScenario` whose `dataTable != null` (deduplicated per generation session via key `"ViewModelTestScenario-" + fqName`).
   - Creates a new `ViewModelFeatureTestSuite` named `"<baseSuiteName> <scenarioName> DataDriven"` targeting the same `targetViewModel`, preserving `virtualPackage` and `smodelAttribute`s.
   - Iterates `dataTable.rows`: for each row, clones a `ViewModelTestScenario` named `<baseScenarioName>_<row.values joined by '_'>`, copying `contextWithDescription` and `whenThenDescriptions` while substituting placeholders via `DataDrivenPlaceholderReplacer.replacePlaceholders`.
3. **Post-mapping script (`drop_scenarioWithDataTable`)**:
   - Deletes the original template `ViewModelTestScenario` nodes that have `dataTable != null`.
   - Deletes any `ViewModelFeatureTestSuite` left with empty `testScenarios`, leaving only flat, concrete scenarios for `de.vimotest.viewmodel.testing` and `de.vimotest.viewmodel` ALFI lowering.
