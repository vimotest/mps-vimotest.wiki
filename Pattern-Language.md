# Pattern Language

The pattern language describes the expected value of a typed field in a Then part. A **Field Assertion** names a field of the ViewModel state (or an additional field of a row) and compares it with a pattern: a literal, a list of item patterns, or a record of field patterns, nested as deep as the field's type. This page lists every pattern concept, how the pattern is chosen from the field type, its matching semantics and the code it generates.

All concepts live in `de.vimotest.viewmodel.testing`, virtual package `test.assert.field`; the helper expressions are in `test.assert.util`. Field types are described in [Type System](Type-System).

## Concepts

```mermaid
flowchart TD
    VFA["ViewModelFieldAssertion<br/>alias: field assertion"] -->|fieldPattern 1| FP
    AP["AbstractPattern (abstract)"] --> EP["ExpressionPattern<br/>alias: {literal}"]
    AP --> FP["FieldPattern<br/>alias: {field}<br/>→ field : FieldStructContent"]
    AP --> LP["ListPattern<br/>alias: {list}"]
    AP --> RP["RecordPattern<br/>alias: {record}"]
    FP -->|expectedPattern 0..1| AP
    LP -->|items 0..n| AP
    RP -->|fieldPatterns 0..n| FP
    EP -->|expectedValue 1| EXP["ALFI Expression<br/>(literal, null, enum value, sequence values, empty sequence)"]
```

`AbstractPattern` has exactly these four subconcepts; there are no separate set, map, optional, wildcard or multi-line patterns. Optional types are handled by unwrapping, collections share `ListPattern`, and "don't care" is expressed by leaving a field's pattern empty (see below).

| Concept | Alias | Children / reference | Editor form |
|---|---|---|---|
| **Field Assertion** (`ViewModelFieldAssertion`) | `field assertion` | `fieldPattern : FieldPattern [1]` | the field pattern |
| **Field Pattern** (`FieldPattern`) | `{field}` | `field → FieldStructContent [1]`, `expectedPattern : AbstractPattern [0..1]` | `<field> == <pattern>`; empty pattern shows `<ignore>` |
| **Expression Pattern** (`ExpressionPattern`) | `{literal}` | `expectedValue : Expression [1]` | the expression, e.g. `true`, `42`, `"text"`, `null` |
| **List Pattern** (`ListPattern`) | `{list}` | `items : AbstractPattern [0..n]` | `[ <item>, <item> ]` |
| **Record Pattern** (`RecordPattern`) | `{record}` | `fieldPatterns : FieldPattern [0..n]` | `{ <field pattern> ... }`, one field pattern per line |

## Choosing the pattern from the field type

Setting `FieldPattern.field` runs `FieldPattern.initializeExpression`, which creates a default pattern for the field's type; the constraint `FieldPattern.canBeParent` then only allows that pattern concept in `expectedPattern`. `OptionalType` is unwrapped first, so `optional<bool>` behaves like `bool`.

| Field type | Default pattern created | Allowed pattern |
|---|---|---|
| `bool` (`BoolType`) | `ExpressionPattern` with a boolean literal | `ExpressionPattern` |
| `int` (`IntType`) | `ExpressionPattern` with a decimal literal | `ExpressionPattern` |
| `string` (`StringType`) | `ExpressionPattern` with a string literal | `ExpressionPattern` |
| `list<>`, `set<>`, `map<>` (`ICollectionFieldType`) | empty `ListPattern` | `ListPattern` |
| `record` (`RecordTypeUsage`) | empty `RecordPattern` | `RecordPattern` |
| `optional<T>` (`OptionalType`) | default of `T` | as for `T` |
| other types (e.g. `enum`) | none | no restriction |

Scopes:

- **Field Assertion**: the fields of the target ViewModel's `state` section; inside a row check (`CheckRowBase.additionalFieldAssertions`) the named `additionalFields` of the row-based widget.
- **Record Pattern**: the fields (`contents`) of the record type of the enclosing field; for a record pattern that is an item of a `ListPattern`, the record type of the list's element type.
- **List Pattern items**: a `FieldPattern` cannot be a direct item. For a `list<T>` field the item concept follows `T`: `ExpressionPattern` for `bool`/`int`/`string`, `ListPattern` for collections, `RecordPattern` for records.
- **Expression Pattern**: has no own constraints. Besides ALFI literals and `null`, the testing language contributes `enum value` (`EnumSymbolExpression`, editor `→ <symbol>`), `sequence values` (`SequenceValuesExpression`, `[ … ]`) and `empty sequence` (`EmptySequenceExpression`); intentions convert between the two sequence forms.

## Semantics

| Pattern | Match rule |
|---|---|
| Expression Pattern | equality of the field value with the expression; for `optional<bool>` the value is mapped to `"true"`, `"false"` or `"null"` and compared as text, so `== null` asserts absence |
| Field Pattern | applies its pattern to the named field; an **empty** pattern (`<ignore>`) generates no check at all |
| Record Pattern | **partial**: only the listed field patterns are checked, in model order; unlisted record fields are not compared |
| List Pattern | **positional prefix**: item *i* is checked against element *i* in order; the list size is **not** asserted, so extra actual elements are accepted and a shorter actual list fails when an element is accessed |

Nesting is unrestricted: records in lists, lists in records, and records/lists in row additional fields all use the same rules.

## Examples and generated code

### Primitive and optional fields

Sandbox `de.vimotest.sandbox`, root `LowLevelFields_ViewTests` (package `widgetassertions`); the ViewModel declares `bool MyBool`, `int MyInt`, `string MyString`, `optional<bool> MyOptBool`:

```
     then MyBool == true
      and MyInt == 42
      and MyString == "text"
  ...
     then MyOptBool == false
      and MyOptBool == true
      and MyOptBool == null
```

The BDD text of a field pattern is `<field> is <expression>`, which gives helper names such as `then_MyInt_is_42`. Generated C# (`widgetassertions/LowLevelFields_ViewTests.cs`):

```csharp
Assert.AreEqual(42, this.sut.getMyInt(), "Expected field 'MyInt' has numeric value <42>, but it was <" + Convert.ToString(this.sut.getMyInt()) + ">");
...
string actualMyOptBoolValue = (this.sut.getMyOptBool() == null) ? "null" : ((this.sut.getMyOptBool() == true) ? "true" : "false");
Assert.AreEqual("null", actualMyOptBoolValue, "Expected field 'MyOptBool' has optional boolean value <null>, but it was <" + actualMyOptBoolValue + ">");
```

Booleans generate `assertTrue`/`assertFalse` (`EXPECT_TRUE`/`EXPECT_FALSE`, `Assert.IsTrue`/`IsFalse`), strings an equality check. For `int` patterns, the checked-in Java output compares the getter with itself (`Assert.assertEquals(..., Integer.valueOf(this.sut.getMyInt()), this.sut.getMyInt())`); C++ and C# compare with the literal (see [Test Assertions (Then)](Test-Assertions-Then#what-a-failing-assertion-reports)).

### Lists and records

```
     then MyStrings == [ "A",  "B" ]
  ...
     then MyFieldAdditions == {
                                MyFlag == false
                                Infos == [ "A",  "B" ]
                                MyName == "Test"
                              }
      and MyFieldAdditionsList == [ {                 ]
                                      MyName == "Foo"
                                    }
```

`MyFieldAdditions` is a `record MyAdditions` with fields `bool MyFlag`, `string MyName`, `list<string> Infos`; `MyFieldAdditionsList` is a `list<record MyAdditions>` whose single item pattern checks only `MyName`. Generated C++ (`widgetassertions/LowLevelFields_ViewTests.cpp`):

```cpp
void LowLevelFields_ViewTests::then_MyStrings_is_todo_listpattern()
{
  auto actualList = this->sut->getMyStrings();
  auto actualListItem_0 = actualList.at(0);
  EXPECT_EQ(std::string("A"), actualListItem_0) << std::string("Expected list item at index 0 has value <") + std::string("A") + ...;
  auto actualListItem_1 = actualList.at(1);
  EXPECT_EQ(std::string("B"), actualListItem_1) << ...;
}
void LowLevelFields_ViewTests::then_MyFieldAdditions_is_todo_recordpattern()
{
  auto actualMyAdditions = this->sut->getMyFieldAdditions();
  EXPECT_FALSE(actualMyAdditions.MyFlag) << std::string("Expected field 'MyFlag' has boolean value <false>, but it was <") + ...;
  auto actualList_1 = actualMyAdditions.Infos;
  auto actualListItem_0 = actualList_1.at(0);
  ...
  EXPECT_EQ(std::string("Test"), actualMyAdditions.MyName) << ...;
}
void LowLevelFields_ViewTests::then_MyFieldAdditionsList_is_todo_listpattern()
{
  auto actualList_2 = this->sut->getMyFieldAdditionsList();
  auto actualListItem_0 = actualList_2.at(0);
  EXPECT_EQ(std::string("Foo"), actualListItem_0.MyName) << ...;
}
```

List and record patterns currently contribute the placeholder texts `todo: listpattern` / `todo: recordpattern` to the BDD description, which is why their helpers are named `then_<field>_is_todo_listpattern` / `…_recordpattern`. Java accesses list items 1-based through `get(n - 1)`, C++ with `at(n)`, C# with `[n]`.

### Records as encapsulated classes

With the generation config option *generate records as encapsulated classes* ([Generation Config](Generation-Config)), record fields are read through getters instead of public fields. Model `de.vimotest.generationConfig.recordAsClass`, root `RecordAsClass_ViewTests` (record `MyRecordObject { bool Flag }`):

```
   then Object == {
  Flag == true
}
```
```java
public void then_Object_is_todo_recordpattern() {
  MyRecordObject actualMyRecordObject = this.sut.getObject();
  Assert.assertTrue("Expected field 'Flag' has boolean value <true>, but it was <" + ((actualMyRecordObject.getFlag() ? "true" : "false")) + ">", actualMyRecordObject.getFlag());
}
```
```cpp
auto actualMyRecordObject = this->sut->getObject();
EXPECT_TRUE(actualMyRecordObject->getFlag()) << ...;
```

### Patterns on row additional fields

Inside a row check, field assertions address the widget's `additionalFields`. Sandbox `LowLevelFields_ViewTests`, table view `CustomTableRowField` (row editor):

```
row: row handle="0"
  ...
  additional primitive field assertions:
    AdditionalBool == false
    AdditionalCustomElements == [ {
    MyFlag == false
    MyName == "Foo"
  },  {
    MyFlag == true
    MyName == "Bar"
  } ]
  AdditionalElement == <ignore>
```

Additional fields that have a presentation (marked `*` in the table header, e.g. `AdditionalElement*`, `AdditionalCustomElements*`) also appear as grid columns showing the presentation field values (`Foo Bar`), and a checking rule asks for a field assertion on each of them. `AdditionalElement == <ignore>` has an empty pattern and therefore generates nothing. Generated Java:

```java
Assert.assertFalse("Expected field 'AdditionalBool' has boolean value <false>, but it was <" + ((row0.getAdditionalBool() ? "true" : "false")) + ">", row0.getAdditionalBool());
List<MyAdditions> actualList_3 = row0.getAdditionalCustomElements();
MyAdditions actualListItem_0 = actualList_3.get(1 - 1);
Assert.assertFalse("Expected field 'MyFlag' has boolean value <false>, but it was <" + ((actualListItem_0.MyFlag ? "true" : "false")) + ">", actualListItem_0.MyFlag);
Assert.assertEquals("Expected field 'MyName' has value <" + "Foo" + ">, but it was <" + actualListItem_0.MyName + ">", "Foo", actualListItem_0.MyName);
```

## Rules and limits

- One `ExpressionPattern` per scalar field; the pattern concept is fixed by the field type (see the table above).
- No size assertion for list patterns; assert the size of a widget list with the widget `has <n> rows` check instead, or list every element and accept that extra elements are not detected.
- No unordered or "contains" matching; items are compared by position.
- `set<>` and `map<>` fields accept a `ListPattern`, but the sandbox has no example of them, so their generated comparison is not documented here.

## See also

- [Test Assertions (Then)](Test-Assertions-Then)
- [Type System](Type-System)
- [Row and Tree Widgets](Row-and-Tree-Widgets) — additional fields of rows
- [Generation Config](Generation-Config)
- [API Reference: Testing](API-Reference-Testing)
