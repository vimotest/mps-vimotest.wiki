# Test Assertions (Then)

The **Then** part of a ViMoTest scenario states what must hold after the When actions ran. Three kinds of assertions exist: widget assertions that check the features of a view widget (text, enabled, checked, rows, ...), field assertions that check typed ViewModel state with the [Pattern Language](Pattern-Language), and dependency call verifications that check calls recorded by a spy. This page explains every assertion and check value of `de.vimotest.viewmodel.testing`, how they are written in the editor, and what the generator emits for Java, C++ and C#.

All concepts on this page live in the language `de.vimotest.viewmodel.testing`, virtual packages `test.assert`, `test.assert._checkvalues`, `test.assert.widgets.*`, `test.assert.calls`, `test.assert.field` and `test.assert.util`.

## Assertion hierarchy

Every Then entry is a `ThenDescriptionWithAssert` (virtual package `test.description`) whose single child `assert` is an `ITestScenarioAssertion`. The interface has exactly three implementations in the project.

```mermaid
flowchart TD
    T["ThenDescriptionWithAssert<br/>(test.description)"] -->|assert 1| I["ITestScenarioAssertion<br/>(interface)"]
    I -.-> VWA["ViewWidgetAssertion<br/>alias: assert"]
    I -.-> VFA["ViewModelFieldAssertion<br/>alias: field assertion"]
    I -.-> DCA["DependencyCallAssertion<br/>alias: verify call"]
    VWA -->|check 0..1| VWC["ViewWidgetCheck (abstract)"]
    VWC --> STD["ButtonCheck / LabelCheck / TextBoxCheck"]
    VWC --> CB["CheckBoxCheck"]
    VWC --> IMG["ImageCheck"]
    VWC --> CH["ComboBoxCheck / RadioButtonCheck / RadioButtonGroupCheck"]
    VWC --> RW["ListViewCheck / TableViewCheck / TreeViewCheck"]
    VWC --> COL["TableColumnCheck / TreeColumnCheck"]
    VWC -->|checks| CV["IWidgetCheckValue<br/>→ WidgetFeatureCheckValue (abstract)"]
    VFA -->|fieldPattern 1| FP["FieldPattern → AbstractPattern<br/>(see Pattern Language)"]
    DCA -->|expectedValues 0..n| ARG["DependencyCallArgumentExpectation<br/>alias: verify argument"]
```

| Assertion | Editor form | Checks | Section |
|---|---|---|---|
| **View Widget Assertion** (`ViewWidgetAssertion`) | `<widget> <preview> ⟶ <check value>, <check value>, ...` | features of one view widget | [Widget assertions](#widget-assertions) |
| **Field Assertion** (`ViewModelFieldAssertion`) | `<field> == <pattern>` | a typed field of the ViewModel state (or of a row's additional fields) | [Field assertions](#field-assertions) |
| **Verify Call** (`DependencyCallAssertion`) | `verify called <Dependency>.<Operation> ( <param> == <value> ) [n time(s)]` | calls recorded by a dependency spy | [Dependency call verification](#dependency-call-verification) |

## Composing assertions in a Then part

A When/Then group (`ComposedWhenThenParts`) holds a list `assertsWithDescription : ThenDescriptionWithAssert [0..n]`. The scenario editor joins the entries with ` and`; an empty list is shown as `then assert nothing`. Each entry can carry a custom surrounding text (`hasCustomSurroundingText`, `textBefore`, `textAfter`) that is put around the assertion text in the BDD description.

Sandbox `de.vimotest.sandbox`, root `CheckBoxes_ViewTest` (package `widgetassertions`):

```
  scenario: My Scenario

    given empty context

     when do nothing

     then MyFlagWithLabel ⟦1⟧ My Label  ⟶ is checked, is enabled, is visible, shows text 'My Label'
      and MyFlagNoLabel ⟦2⟧  ⟶ is not checked
      and MyFlagTriState ⟦3⟧  ⟶ is mixed
      and MyFlagTriState ⟦4⟧  ⟶ is checked
      and MyFlagTriState ⟦5⟧  ⟶ is not checked
```

`⟦n⟧` marks a painted widget preview (here: a check box) that has no text representation.

**Generation.** Every Then entry becomes one helper method `then_<description>` in the generated test class; the test case calls the helpers in model order after the When helpers. Identical helpers are reused (a numeric suffix such as `_1` distinguishes different bodies with the same name). The text after `⟶` is the BDD description that also forms the method name. Generated Java (`source_gen/de/vimotest/sandbox/CheckBoxes_ViewTest_Test.java`):

```java
@Test
public void test_My_Scenario_given_empty_context_when_then_MyFlagWithLabel_is_checked_and_is_enabled_and_..._MyFlagTriState_is_not_checked() throws Exception {
  this.given_empty_context();
  this.BuildSut();
  this.then_MyFlagWithLabel_is_checked_and_is_enabled_and_is_visible_and_shows_text_My_Label_();
  this.then_MyFlagNoLabel_is_not_checked();
  this.then_MyFlagTriState_is_mixed();
  this.then_MyFlagTriState_is_checked();
  this.then_MyFlagTriState_is_not_checked();
}
```

The same structure is generated as a GoogleTest `TEST_F` (C++, `widgetassertions/CheckBoxes_ViewTest.cpp`) and an MSTest `[TestMethod]` (C#, `widgetassertions/CheckBoxes_ViewTest.cs`), with the scenario's Given/When/Then text as a doc comment.

### What a failing assertion reports

Every generated check carries a message of the form *Expected that &lt;widget kind&gt; &lt;name&gt; &lt;expectation&gt;, but was &lt;actual&gt;*. The assertion API differs per target, which changes how many failures one run shows:

| Target | Framework / call | Behaviour on failure |
|---|---|---|
| Java | JUnit 5 test methods using `org.junit.Assert.assertEquals/assertTrue/assertFalse` | throws; the remaining checks of the test case are not run |
| C++ | GoogleTest `EXPECT_EQ/EXPECT_TRUE/EXPECT_FALSE << message` | non-fatal; all checks run and every failure is reported |
| C# | MSTest `Assert.AreEqual/IsTrue/IsFalse(..., message)` | throws; the remaining checks are not run |

Same check in the three targets (`then_MyFlagWithLabel_..._shows_text_My_Label_`):

```java
Assert.assertTrue("Expected that checkbox MyFlagWithLabel is checked, but was <" + ((this.sut.getIsMyFlagWithLabelCheckBoxChecked() ? "checked" : "unchecked")) + ">", this.sut.getIsMyFlagWithLabelCheckBoxChecked());
Assert.assertTrue("Expected checkbox MyFlagWithLabel is enabled, but it was disabled", this.sut.getIsMyFlagWithLabelCheckBoxEnabled());
```
```cpp
EXPECT_TRUE(this->sut->getIsMyFlagWithLabelCheckBoxEnabled()) << std::string("Expected checkbox MyFlagWithLabel is enabled, but it was disabled");
```
```csharp
Assert.AreEqual("indeterminate (null)", actualCheckValue, "Expected that checkbox MyFlagTriState is indeterminate (null), but was <" + actualCheckValue + ">");
```

> **Known limitation of the checked-in Java output.** Where an *integer* expectation is compared with an `int` getter, the Java backend emits `Assert.assertEquals(msg, Integer.valueOf(<actual>), <actual>)`, i.e. it compares the actual value with itself. This affects integer row-handle checks, `selected row index`, tree depth / parent index checks and field patterns such as `MyInt == 42` (`LowLevelFields_ViewTests_Test.java`: `Assert.assertEquals(..., Integer.valueOf(this.sut.getMyInt()), this.sut.getMyInt())`). The intermediate ALFI code (`.alf`) and the C++/C# output compare with the literal (`EXPECT_EQ(42, this->sut->getMyInt())`, `Assert.AreEqual(42, this.sut.getMyInt(), ...)`). Row counts and string values are compared correctly in Java.

## Widget assertions

### View Widget Assertion and View Widget Checks

A **View Widget Assertion** (`ViewWidgetAssertion`, alias `assert`) references one `widget : ViewWidget` of the suite's target ViewModel and contains one `check : ViewWidgetCheck`. Selecting the widget creates the matching check concept automatically (`WidgetConceptMappingHelper.getCheckConceptForWidgetConcept`), so the user never picks the check concept by hand. The optional `descriptionLabel` is edited in the Inspector (`description:`).

The editor shows `<widget name> <live widget preview> ⟶ <check value texts separated by ", ">`. The preview is drawn from the expected values (a ticked check box, an image, a label text, a radio group).

| View Widget Check | Alias | Widget | `checks` child | Extra children |
|---|---|---|---|---|
| `ButtonCheck` | `check button` | Button | `IButtonCheckValue [0..n]` | – |
| `LabelCheck` | `check label` | Label | `ILabelCheckValue [1..n]` | – |
| `TextBoxCheck` | `check textbox` | Text box | `ITextBoxCheckValue [1..n]` | – |
| `CheckBoxCheck` | `check checkbox` | Check box | `ICheckBoxCheckValue [1..n]` | – |
| `ImageCheck` | `check image` | Image | `IImageCheckValue [1..n]` | – |
| `ComboBoxCheck` | `check combobox` | Combo box | `IComboBoxCheckValue [1..n]` | – |
| `RadioButtonCheck` | `check radio button` | Radio button | `IRadioButtonCheckValue [0..n]` | – |
| `RadioButtonGroupCheck` | `check radio button group` | Radio button group | `IRadioButtonGroupCheckValue [1..n]` | `radioButtonChecks : RadioButtonCheck [0..n]` |
| `ListViewCheck` | `check list view` | List view | `IListViewCheckValue [1..n]` | – |
| `TableViewCheck` | `check table view` | Table view | `ITableViewCheckValue [1..n]` | `tableColumnChecks : TableColumnCheck [0..n]` |
| `TreeViewCheck` | `check tree view` | Tree view | `ITreeViewCheckValue [1..n]` | `treeColumnChecks : TreeColumnCheck [0..n]` |
| `TableColumnCheck` | `check table column` | Table column | `ITableColumnCheckValue [0..n]` | – |
| `TreeColumnCheck` | `check tree column` | Tree column | `ITreeColumnCheckValue [0..n]` | – |

`RadioButtonGroupCheck`, `TableViewCheck` and `TreeViewCheck` implement `IViewWidgetCheckComposite`: their nested radio-button and column checks are part of the same assertion and contribute `and <child> <text>` to the BDD name (e.g. `then_MyElements_has_2_rows_and_..._and_Description_is_not_visible`). A check rule keeps `radioButtonChecks` in sync with the group's radio buttons (quick fix `adjustSubChecks`). The concrete widgets and their sub-components are described in [Widgets and Sub-Components](Widgets-and-Sub-Components).

### Feature-based check values

A check value (`WidgetFeatureCheckValue`, implements `IWidgetCheckValue`) asserts one **widget feature**. Each check value concept maps to one feature concept of the widget (`WidgetConceptMappingHelper.getWidgetFeatureConceptForFeatureCheckValueConcept`); it may only be added to a check when the widget declares that feature and the feature's `supported` flag is set (constraint `WidgetFeatureCheckValue.canBeChild` → `ViewWidgetCheck.isFeatureSupported`). Each check value concept may occur at most once per check (checking rule: *"You can only use one … per check"*).

| Check value | Alias | Widget feature | Expected value (type) | Editor text after `⟶` | Inspector cell (`expect …`) |
|---|---|---|---|---|---|
| `EnabledCheckValue` | `enabled` | `EnabledFeature` | `expectedIsEnabled : boolean` | `is enabled` / `is not enabled` | `[x]`/`[ ]` |
| `VisibilityCheckValue` | `visibility` | `VisibilityFeature` | `expectedIsVisible : boolean` | `is visible` / `is not visible` | `[x]`/`[ ]` |
| `CheckedCheckValue` | `is checked` | `CheckedFeature` | `expectedIsChecked : NullableBoolean` | `is checked` / `is not checked` / `is mixed` (unset = indeterminate) | `[☑]` / `[☐]` / `[◼]` |
| `TextCheckValue` | `text` | `TextFeature` | `expectedText : SingleOrMultiLineString` | `shows text '<text>'` (multi-line joined with `\|`), `shows empty text` | `shows text …` |
| `ToolTipCheckValue` | `tooltip` | `ToolTipFeature` | `expectedToolTipText : SingleOrMultiLineString` | `shows tooltip '<text>'` | `shows tooltip …` |
| `TextColorCheckValue` | `text color` | `TextColorFeature` | `expectedColorCode : string` | `has text color '<code>'` | `has text color …` |
| `ImageSourceCheckValue` | `image source` | `ImageSourceFeature` | `expectedImage : ImageDefinitionRef` | `shows image '<image>'` | `shows -> <image>` |
| `ComboBoxEntriesCheckValue` | `entries` | `ComboBoxEntriesFeature` | `entries : ComboBoxEntry [0..n]` | `has <n> entries` | entry list / `no entries` |
| `SelectedEntryCheckValue` | `selected choice` | `SelectedEntryFeature` | `selectedEntry → IChoiceEntry` (or `selectedEntryName`) | `selected '<entry>'` | `selected entry …` |
| `SelectedRowCheckValue` | `selected row` | `SelectedRowFeature` | row handle (`indexRowHandle` / `stringRowHandle`) or `multipleRowHandles : RowHandleValue [0..n]` | `selected row index 3`, `selected row handle ROW1`, `selected row indices [0,2]`, `selected row handles [A]` | `selected …` |
| `WidgetListRowsCheckValue` | `widget rows` | `WidgetListRowsFeature` | `columnCheckInfo [1]`, `rows : ListCheckRow [0..n]` | `has <n> rows` | row grid |
| `WidgetTableRowsCheckValue` | `widget rows` | `WidgetTableRowsFeature` | `columnCheckInfos [0..n]`, `rows : TableCheckRow [0..n]` | `has <n> rows` | row grid |
| `WidgetTreeRowsCheckValue` | `hierarchic widget rows` | `WidgetTreeRowsFeature` | `columnCheckInfos [0..n]`, `rows : TreeCheckRow [0..n]` | `has <n> rows` | indented row grid |

Rules attached to check values:

- `TextCheckValue` / `ToolTipCheckValue`: the expected string must be multi-line exactly when the feature is multi-line (`TextFeature.isMultiLine()` / `ToolTipFeature.isMultiLine()`).
- `SelectedEntryCheckValue`: error *"You cannot expect an selected entry and a freetext value."* when a selected entry and a non-empty `TextCheckValue` are combined on a free-text combo box.
- `ComboBoxEntriesCheckValue` is forbidden on combo boxes with a fixed enumeration (quick fix removes it).
- `SelectedRowCheckValue.multipleRowHandles` is only allowed when the widget's selected-row feature allows multi-selection; the label follows the widget's row-handle kind ([Row and Tree Widgets](Row-and-Tree-Widgets)).

### Which widget offers which check value

The availability follows the feature children declared on the widget concepts in `de.vimotest.viewmodel` (see [Widgets and Sub-Components](Widgets-and-Sub-Components) and [Widget Meta DSL](Widget-Meta-DSL)); a feature whose `supported` flag is off is not offered.

| Widget | enabled | visibility | text | tooltip | text color | is checked | image source | entries | selected choice | selected row | widget rows |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Button | ✓ | ✓ | ✓ | | | | | | | | |
| Label | ✓ | ✓ | ✓ | ✓ | ✓ | | | | | | |
| Text box | ✓ | ✓ | ✓ | | | | | | | | |
| Check box | ✓ | ✓ | ✓ | | | ✓ | | | | | |
| Image | ✓ | ✓ | | | | | ✓ | | | | |
| Combo box | ✓ | ✓ | ✓ (free text) | | | | | ✓ | ✓ | | |
| Radio button | ✓ | ✓ | | | | | | | | | |
| Radio button group | ✓ | ✓ | | | | | | | ✓ | | |
| List / table / tree view | ✓ | ✓ | | | | | | | | ✓ | list / table / tree rows |
| Table / tree column | ✓ | ✓ | ✓ | | | | | | | | |

### Examples and generated code per check value

**Labels** — sandbox root `Labels_ViewTest`:

```
     then MultiLine  Expected Line 1   ⟶ shows text 'Expected Line 1|Expected Line 2'
                     Expected Line 2
     then WithMultiLineToolTip  Info tooltip  ⟶ shows text 'Info', shows tooltip 'Line1|Line2'
     then WithTextColor  Info  ⟶ shows text 'Info', has text color 'blue'
```

A single-line text compares the getter with the string; a multi-line text compares the line count and then each line:

```java
List<String> actualMultiLineLines = this.sut.getMultiLineLabelText();
Assert.assertEquals("Expected that label MultiLine has text with 2 lines, but has " + Integer.toString(actualMultiLineLines.size()), Integer.valueOf(2), Integer.valueOf(actualMultiLineLines.size()));
Assert.assertEquals("Expected that label MultiLine has text line at index 0 matching <" + "Expected Line 1" + ">, but was <" + actualMultiLineLines.get(1 - 1) + ">", "Expected Line 1", actualMultiLineLines.get(1 - 1));
...
Assert.assertEquals("Expected that label WithTextColor has text color <" + "blue" + ">, but was <" + this.sut.getWithTextColorLabelTextColor() + ">", "blue", this.sut.getWithTextColorLabelTextColor());
```

**Check boxes** — a two-state check box compares the boolean getter; a tri-state one maps the nullable value to `"indeterminate (null)"`, `"checked"` or `"unchecked"` and compares strings (see the C++ form above).

**Combo boxes** — sandbox root `ComboBoxes_ViewTest`:

```
     then MyOptions A1 ⟦1⟧  ⟶ has 3 entries, selected 'A1', is enabled, is visible
      and MyOptionsWithFreeText  My Free Text ⟦2⟧  ⟶ has 2 entries, shows text 'My Free Text'
      and MyOptionsWithDisplayValue OptionA ⟦3⟧  ⟶ has 2 entries, selected 'OptionA'
      and MyOptionsWithFixedChoices Red ⟦4⟧  ⟶ selected 'Red'
```

`entries` asserts the entry count and every entry in order (for entries with a display value, both `DisplayValue` and logical `Value`); `selected choice` compares the selected entry (string for free entries, the generated enum literal for fixed choices; an empty selection is compared with `""`):

```java
Assert.assertEquals("Expected that combobox MyOptions has 3 entries, but has " + Integer.toString(actualMyOptionsEntries.size()), Integer.valueOf(3), Integer.valueOf(actualMyOptionsEntries.size()));
Assert.assertEquals("Expected that combobox MyOptions has entry at index 0 matching <" + "A1" + ">, but was <" + actualMyOptionsEntries.get(1 - 1) + ">", "A1", actualMyOptionsEntries.get(1 - 1));
...
Assert.assertEquals("Expected that combobox MyOptionsWithFixedChoices has selected entry <" + "Red" + ">, but was <" + ConvertMyOptionsWithFixedChoicesToString.convertMyOptionsWithFixedChoicesToString(this.sut.getMyOptionsWithFixedChoicesComboBoxSelectedEntry()) + ">", ComboBoxes_ViewModelMyOptionsWithFixedChoicesOption.Red, this.sut.getMyOptionsWithFixedChoicesComboBoxSelectedEntry());
```

**Radio button groups** — sandbox root `RadioButton_ViewTests`. The group check asserts the selected option; the nested `RadioButtonCheck`s (one per radio button, drawn as `⟦n⟧` previews) assert enabled/visible per option:

```
     then Options  ⟦4⟧ OptionA  ⟶ selected 'OptionA'
                   ⟦5⟧ OptionB
                   ⟦6⟧ OptionC
```
```java
Assert.assertEquals("Expected that radio button group Options has selected option <" + "OptionA" + ">, but was <" + ConvertOptionsToString.convertOptionsToString(this.sut.getOptionsRadioButtonGroupSelectedEntry()) + ">", RadioButton_ViewModelOptionsOption.OptionA, this.sut.getOptionsRadioButtonGroupSelectedEntry());
Assert.assertFalse("Expected radio button OptionB is disabled, but it was enabled", this.sut.getIsOptionBRadioButtonEnabled());
```

**Images** — `then Status ⟦1⟧ ⟶ shows image 'image_active'` compares the image name: `Assert.assertEquals(..., "image_active", this.sut.getStatusImageName());`.

## Row, table and tree assertions

### Structure

```mermaid
flowchart TD
    LV["ListViewCheck"] --> LR["WidgetListRowsCheckValue<br/>(widget rows)"]
    TV["TableViewCheck"] --> TR["WidgetTableRowsCheckValue<br/>(widget rows)"]
    TRV["TreeViewCheck"] --> TRR["WidgetTreeRowsCheckValue<br/>(hierarchic widget rows)"]
    LR -->|columnCheckInfo 1| CCI["ColumnCheckInfo<br/>ignoreChecksOnColumn, → columnDefinition"]
    TR -->|columnCheckInfos| CCI
    TRR -->|columnCheckInfos| CCI
    LR -->|rows| LCR["ListCheckRow"]
    TR -->|rows| TCR["TableCheckRow"]
    TRR -->|rows| TRC["TreeCheckRow<br/>expectedDepth"]
    CRB["CheckRowBase (abstract)<br/>implements IHasRowHandle:<br/>indexRowHandle, stringRowHandle"] --> LCR
    CRB --> TCR
    CRB --> TRC
    CRB -->|additionalFieldAssertions| VFA["ViewModelFieldAssertion"]
    LCR -->|cellCheck 1| WCC["WidgetCellCheck<br/>ignoreCellCheck"]
    TCR -->|cellChecks| WCC
    TRC -->|cellChecks| WCC
    WCC -->|nestedCheck 1| VWC["ViewWidgetCheck of the cell widget"]
```

- **Rows check value** (`WidgetListRowsCheckValue`, `WidgetTableRowsCheckValue`, `WidgetTreeRowsCheckValue`): the expected rows in order. One **Column Check Info** (`ColumnCheckInfo`) per column references the column (`columnDefinition → ITableColumn`) and can switch off all checks of that column (`ignoreChecksOnColumn`, Inspector `ignore column`).
- **Row check** (`ListCheckRow`, `TableCheckRow`, `TreeCheckRow`, alias `row check`, base `CheckRowBase`): one expected row. `indexRowHandle` is derived from the position of the row (`getIndexInParent`); `stringRowHandle` is entered by the user when the widget uses string row handles. `TreeCheckRow.expectedDepth` (default 0) gives the tree level.
- **Cell check** (`WidgetCellCheck`, alias `cell check`): wraps the `nestedCheck` for the cell widget of one column (a `LabelCheck`, `CheckBoxCheck`, `ImageCheck`, ...). `ignoreCellCheck` skips just this cell.
- **Additional field assertions** (`CheckRowBase.additionalFieldAssertions`): field assertions on the row widget's `additionalFields`, written with the [Pattern Language](Pattern-Language).

Checking rules keep the structure consistent with the widget: cell checks must match the columns (count and widget type; quick fix inserts/removes cells), column check infos must match the columns, a `stringRowHandle` on a widget whose row-handle kind is not *string row handle* produces the warning *"Check Row defines String Row Handle, but has implicit one (kind …)"*, and each additional field that has a presentation should get a field assertion (*"Should define Field Assertion for …"*, with quick fix).

### Table-like editor notation

The rows check value is rendered as a grid below the widget's column headers: `»` starts a list/table row, `▶` a tree row, and tree rows are indented by `expectedDepth`. Each grid cell shows the preview of the cell's nested check; `.` marks an ignored cell or a cell of an ignored column; `<empty>` is an empty expected text.

Sandbox root `TableViews_ViewTest` (widget `MyElements` has a check box, two labels and an image column):

```
     then MyElements   Include  Name Description InfoIcon    ⟶ has 2 rows, selected row index 1, is visible, is enabled
                        »  ⟦1⟧   A    B          ⟦2⟧
                        »  ⟦3⟧   C    D          ⟦4⟧
      and MyStringRowHandle   Values     ⟶ has 2 rows, selected row handle ROW1
                               »  A
                               »  B
      and MyStringMultiRowHandles   Values         ⟶ has 2 rows, selected row handles [A]
                                     »  <empty>
                                     »  <empty>
  ...
  scenario: Table Ignore Columns
     then MyElements    Include Name Des..ion InfoIcon  ⟶ has 2 rows
                        »  .  A    .     .
                        »  .  .    .     ⟦5⟧
```

The grid shows only the cell preview. The complete row — string row handle, depth, every check value of every cell and the additional field assertions — is edited in the row's own editor (Inspector). Printed for one row of `TreeViews_ViewTest` and one of `LowLevelFields_ViewTests`:

```
[1] row: row handle="HANDLE_B" depth=1
  check label  A.B  ⟶ shows text 'A.B'
   Embedded Inspector
   expect shows text A.B
```
```
row: row handle="0"
  check label  <empty>  ⟶ shows empty text
   Embedded Inspector
   expect shows text <empty>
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

The `row handle="…"` part is only shown when the widget's row-handle kind is *string row handle*. Column-level checks (`TableColumnCheck`/`TreeColumnCheck`, e.g. `is not visible` on the `Description` column) are not part of the grid text; they appear in the BDD name as `and Description is not visible` and generate e.g. `Assert.assertFalse("Expected table column Description is hidden, but it was visible", this.sut.getIsMyElementsTableDescriptionColumnVisible());`.

Row-level editing intentions: duplicate, delete, move up/down a row; toggle *ignore cell check*; toggle *ignore column* ([Editor Usability and Checks](Editor-Usability-and-Checks)).

### How rows are addressed

Rows are matched **by position**: the n-th row check is compared with the n-th actual row (`actualRows.get(n)`), and the row count must match exactly (`has <n> rows`). There is no partial or unordered row matching; to skip content use ignored cells/columns, not omitted rows. In addition, each row asserts its row handle according to the widget's row-handle kind ([Row and Tree Widgets](Row-and-Tree-Widgets)):

| Row-handle kind (`RowHandleKind`) | Expected handle | Generated check per row |
|---|---|---|
| `IndexRowHandle` ("index row handle") | row position (`indexRowHandle`, derived) | `row.getRowIndex()` equals the position |
| `StringRowHandle` ("string row handle") | `stringRowHandle` entered on the row | `row.getRowHandle()` equals the string |
| `FirstLabelColumn` ("use first label column as row handle") | text of the first label column | no separate handle check; the first column's text check identifies the row |

For tree rows, the level is checked according to the widget's tree-row-level kind (`TreeRowLevelKind`):

| Tree row level kind | What is compared |
|---|---|
| `ByDepth` ("numeric depth") | `row.getRowDepth()` with `expectedDepth` |
| `ByParentRowHandle` ("parent row handle") | the parent handle (`getParentRowIndex()` or `getParentRowHandle()`) with the handle of the **nearest preceding row whose depth is `expectedDepth − 1`** (`TreeCheckRow.getParentRow()`); root rows expect `-1` (index handles) or `"-"` (string handles) |

Sandbox root `TreeViews_ViewTest`, widgets `MyParentIndexRowHandles` and `MyParentStringRowHandles` (both by parent row handle):

```
      and MyParentIndexRowHandles   Values       ⟶ has 4 rows
                                     ▶  A
                                       ▶  A.B
                                     ▶  C
                                       ▶  C.D
```

Generated C++ for the second row of each (`widgetassertions/TreeViews_ViewTest.cpp`):

```cpp
EXPECT_EQ(1, row1->getRowIndex()) << std::string("Expected that tree view MyParentIndexRowHandles row at index 1 has rowhandle <1>, but was <") + ...;
EXPECT_EQ(0, row1->getParentRowIndex()) << std::string("Expected that tree view MyParentIndexRowHandles row at index 1 has parent rowhandle <") + std::to_string(0) + ...;
```
```java
Assert.assertEquals("Expected that tree view MyParentStringRowHandles row at index 1 has rowhandle <HANDLE_B>, but was <" + row1.getRowHandle() + ">", "HANDLE_B", row1.getRowHandle());
Assert.assertEquals("Expected that tree view MyParentStringRowHandles row at index 1 has parent rowhandle <" + "HANDLE_A" + ">, but was <" + row1.getParentRowHandle() + ">", "HANDLE_A", row1.getParentRowHandle());
```

### Generated code for rows

For each rows check value the generator fetches the row list, asserts its size, then emits one block per row: the row-handle (and tree level) checks, the checks of all non-ignored cells against the row object's getters, and the additional field assertions. Selected-row checks follow after the rows. Java, `ListViews_ViewTest_Test.java` (`MyStringRowHandles`):

```java
List<ListViews_ViewModelMyStringRowHandlesRow> actualRows = this.sut.getMyStringRowHandlesListRows();
Assert.assertEquals("Expected that list view MyStringRowHandles has 2 rows, but has " + Integer.toString(actualRows.size()), Integer.valueOf(2), Integer.valueOf(actualRows.size()));
// {
ListViews_ViewModelMyStringRowHandlesRow row0 = actualRows.get(1 - 1);
Assert.assertEquals("Expected that list view MyStringRowHandles row at index 0 has rowhandle <ROW0>, but was <" + row0.getRowHandle() + ">", "ROW0", row0.getRowHandle());
Assert.assertEquals("Expected that label Values has text <" + "A" + ">, but was <" + row0.getValuesLabelText() + ">", "A", row0.getValuesLabelText());
// }
...
Assert.assertEquals("Expected that list view MyStringRowHandles has selected row with row handle <" + "ROW1" + ">, but was <" + this.sut.getMyStringRowHandlesListSelectedRow() + ">", "ROW1", this.sut.getMyStringRowHandlesListSelectedRow());
```

A multi-selection (`selected row indices [0,2]`) asserts the size of `get…SelectedRows()` and then each selected handle in order. A cell check with several check values (e.g. text plus `is not visible`, set in the Inspector) emits all of them, even though the grid shows only the text. Ignored cells and ignored columns emit nothing.

## Field assertions

A **Field Assertion** (`ViewModelFieldAssertion`, alias `field assertion`) asserts a typed field with one `fieldPattern : FieldPattern`. Its scope depends on where it is used:

- directly in a Then part: the fields of the target ViewModel's `state` section;
- inside a row check (`additionalFieldAssertions`): the `additionalFields` of the row-based widget.

Editor: `<field> == <pattern>`. Sandbox root `LowLevelFields_ViewTests`:

```
     then MyBool == true
      and MyInt == 42
      and MyString == "text"
  ...
     then MyFieldAdditions == {
                                MyFlag == false
                                Infos == [ "A",  "B" ]
                                MyName == "Test"
                              }
```

Generated C++ (`widgetassertions/LowLevelFields_ViewTests.cpp`):

```cpp
EXPECT_TRUE(this->sut->getMyBool()) << std::string("Expected field 'MyBool' has boolean value <true>, but it was <") + ...;
EXPECT_EQ(42, this->sut->getMyInt()) << std::string("Expected field 'MyInt' has numeric value <42>, but it was <") + std::to_string(this->sut->getMyInt()) + std::string(">");
```

All pattern kinds, their matching semantics and their generated code are described in [Pattern Language](Pattern-Language).

## Dependency call verification

A **Verify Call** (`DependencyCallAssertion`, alias `verify call`) checks the calls a spy recorded on one operation of a dependency. It references `targetDependency : IReferenceableDependency` and `targetOperation : IOperation`, and holds one **Verify Argument** (`DependencyCallArgumentExpectation`, alias `verify argument`) per operation parameter.

**Spying prerequisite.** The `targetDependency` scope offers only dependencies of the target ViewModel's dependency section whose `supportsSpying` flag is set (dependencies, view callbacks and referenced ViewModels all carry the flag). For such a dependency the generator emits a `<Dependency>Spy` class that implements the dependency interface, records each call's arguments in a `<Operation>CallInfos` list and forwards to an optional wrapped implementation; the test environment hands the spy to the test (`testEnvironment.get<Dependency>()`). See [Dependencies and View Callbacks](Dependencies-and-View-Callbacks).

### Editor syntax and options

```
verify called <Dependency>.<Operation> ( <type> <param> == <value | any>, ... ) [<count spec>]
```

| Mode (Inspector) | Properties | Editor | Generated check |
|---|---|---|---|
| exact count (default) | `atLeastCount` (default 1), `isExpectRange=false` | `[1 time]`, `[3 times]` | recorded call count equals `atLeastCount` |
| range | `isExpectRange=true`, `atLeastCount`, `atMostCount` | `[3..6 times]` | count `>= atLeastCount` and `<= atMostCount` |
| specific index | `isSpecificIndex=true`, `expectedIndex` | `[3]` | the call at that (1-based) position exists and its arguments match; no count check |

Constraints: counts must be `>= 0`; without range `atMostCount` mirrors `atLeastCount`; with *specific index* both counts read as 1 and range is off. Because a count of `0` is allowed, `[0 times]` is the way to state that an operation was **not** called.

**Arguments.** `expectedValue` is restricted to literal ALFI expressions, `sequence values`, `empty sequence` and `enum value` (`AlfiExpressionScopingHelper.isSupportedExpressionConcept`). An empty `expectedValue` is shown as `any` and accepts every value. A checking rule requires one argument expectation per operation parameter (quick fix fills the missing ones), and each expectation must reference the parameter at its own position (quick fix re-binds it).

Sandbox root `VerifyDependencyCallViewModelTests` (package `dependencies.calls`):

```
  scenario: Verify dependency call any
     then verify called Logger.Log ( string message == any ) [1 time]

  scenario: Verify dependency call 1 times
     then verify called Logger.Log ( string message == "my log" ) [1 time]

  scenario: Verify dependency call at index 3
     then verify called Logger.Log ( string message == "my log" ) [3]

  scenario: Verify dependency call 3-6
     then verify called Logger.Log ( string message == "my log" ) [3..6 times]
```

The suite `ViewModelDependency_ViewModelTests` verifies a call on a referenced ViewModel: `then verify called SimpleDependency_ViewModel.LoadViewModel ( string Path == "MyPath" ) [1 time]`.

### Generated verification code

In the count and range modes, the arguments are checked for every recorded call, but only when at least one argument has a concrete value (`any` everywhere generates only the count check). Generated C# (`dependencies/calls/VerifyDependencyCallViewModelTests.cs`):

```csharp
var spy = this.testEnvironment.getLogger();
for (int callInfoIndex = 0; callInfoIndex <= spy.LogCallInfos.Count; callInfoIndex++)
{
    var callInfo = spy.LogCallInfos[callInfoIndex - 1];
    Assert.AreEqual("my log", callInfo.messageValue, "Logger.Log Call[" + Convert.ToString(callInfoIndex) + "]: Expected argument value 'message' is <" + "my log" + "> but was <" + callInfo.messageValue + ">");
}
Assert.AreEqual(1, spy.LogCallInfos.Count, "Expected that Logger.Log was called exactly 1 times, but was " + Convert.ToString(spy.LogCallInfos.Count));
```

Specific index (Java):

```java
LoggerSpy spy = this.testEnvironment.getLogger();
if (3 < spy.LogCallInfos.size()) {
  LoggerSpy.LogCallInfo callInfo = spy.LogCallInfos.get(3 - 1);
  Assert.assertEquals("Logger.Log Call[" + Integer.toString(3) + "]: Expected argument value 'message' is <" + "my log" + "> but was <" + callInfo.messageValue + ">", "my log", callInfo.messageValue);
} else {
  Assert.assertTrue("Expected a call to Logger.Log at index [3], but it was only called " + Integer.toString(spy.LogCallInfos.size()) + " times", false);
}
```

Range: `Expected that Logger.Log was called at least 3 times, …` / `… at most 6 times, …` as two boolean checks.

> **Limitation of the current templates (all targets).** The intermediate ALFI code iterates `for ( callInfoIndex in 0 .. size )` with 1-based list access, which every backend renders as a loop from `0` to `size` inclusive reading element `callInfoIndex - 1`; the first iteration therefore reads index `-1`. The specific-index guard `index < size` requires one call more than the index needs. Both patterns are visible in the checked-in Java, C++ and C# output of `VerifyDependencyCallViewModelTests`.

## See also

- [Pattern Language](Pattern-Language) — patterns used by field assertions
- [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL), [Test Contexts (Given)](Test-Contexts-Given), [Test Actions (When)](Test-Actions-When)
- [Widgets and Sub-Components](Widgets-and-Sub-Components), [Row and Tree Widgets](Row-and-Tree-Widgets), [Widget Meta DSL](Widget-Meta-DSL)
- [Dependencies and View Callbacks](Dependencies-and-View-Callbacks)
- [API Reference: Testing](API-Reference-Testing)
