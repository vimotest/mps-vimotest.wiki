# Row and Tree Widgets

List views, table views and tree views show a variable number of rows. A ViewModel does not model individual rows; it declares the columns, and the generator creates a **row class** whose instances the application fills at runtime. Two settings decide how rows are identified and how a tree's hierarchy is represented: the **row handle kind** (index, string handle, or first label column) and, for trees, the **tree row level kind** (numeric depth or parent row handle). This page explains both, together with selection, row-based commands and how tests address rows.

## Row-based widgets

`ListViewWidget`, `TableViewWidget` and `TreeViewWidget` implement `IRowBasedViewWidget`. Their inherent Rows feature (`WidgetListRowsFeature`, `WidgetTableRowsFeature`, `WidgetTreeRowsFeature`, all `IRowBasedFeature`, virtual package `features.rowbased`) owns two hidden custom features:

| Custom feature | Concept | Generated where | Purpose |
|---|---|---|---|
| row handle | `RowHandleCustomFeature` (property `kind : RowHandleKind`) | row class | identifies a row |
| updating rows flag | `UpdatingRowsFlagCustomFeature` | ViewModel | Boolean flag, only with `generateTableUpdatingProperties` |
| tree row level (tree only) | `TreeRowLevelCustomFeature` (property `kind : TreeRowLevelKind`) | row class | depth or parent of a row |

Both kinds are set in the Inspector of the widget's Rows feature (`rowhandle kind:` and, for trees, `kind:`). The row-based feature's `rowHandleKind` property reads and writes the row handle feature's `kind`. Combo box entries are not row-based: they are addressed by entry name or enum option (see [Widgets and Sub-Components](Widgets-and-Sub-Components#combobox)).

The row class is named `<ViewModel><Widget>Row` and contains the features of every cell widget, the [additional row fields](Widgets-and-Sub-Components#additional-row-fields), the row handle and (trees) the level. The ViewModel gets `<Prefix>Rows : <Row> [*]` and, if Selected Row is supported, `<Prefix>SelectedRow` or `<Prefix>SelectedRows`.

```mermaid
flowchart LR
  W[list / table / tree view] --> R[Rows feature]
  R --> H[row handle kind]
  R --> U[updating rows flag]
  R --> L[tree row level kind<br/>tree only]
  W --> S[Selected Row feature<br/>single / multiple]
  W --> C[columns → cell widgets]
  H --> RC[row class: RowIndex / RowHandle / none]
  L --> RC2[row class: RowDepth / ParentRowIndex / ParentRowHandle]
  S --> VM[ViewModel: SelectedRow or SelectedRows]
```

## Row Handle Kind

`RowHandleKind` (virtual package `features.rowbased`) has three literals:

| Literal | Editor text | Row class member | SelectedRow type | Select Row parameter | String-based |
|---|---|---|---|---|---|
| `IndexRowHandle` | `index row handle` | `RowIndex : Integer` | `Integer` (`Integer [*]`) | `rowIndex: Integer` (`rowIndices: Integer [*]`) | no |
| `StringRowHandle` | `string row handle` | `RowHandle : String` | `String` (`String [*]`) | `rowHandle: String` (`rowHandles: String [*]`) | yes |
| `FirstLabelColumn` | `use first label column as row handle` | none | `String` (`String [*]`) | `rowHandle: String` (`rowHandles: String [*]`) | yes |

Values in parentheses apply when *support multiple selected rows* is enabled on the Selected Row feature. The enumeration's declared default is `IndexRowHandle`; newly created Rows features and row handle features are initialized to `StringRowHandle`, so many older sandbox widgets show the index default while new widgets start with string handles.

### Index

The row is identified by its position. Sandbox root `SelectRowCommand_ViewModel`:

```
list view MyListViewElements    Header
 r s                            <empty>
...
select row command MyListViewElements
```

Generated:

```
private MyListViewElementsListSelectedRow : Integer  ;
public myListViewElementsListRowSelected (   in rowIndex: Integer  ) { }
```

Test (`SelectRowCommand_ViewTests`): `when select row MyListViewElements 1` generates `this.sut.myListViewElementsListRowSelected ( 1 );`. In row assertions each expected row carries its index, and the generated test checks it: `AssertEqualWithMessage ( 0, row0.getRowIndex (  ), "Expected that table view MyElements row at index 0 has rowhandle <0>, …")`. Selection is asserted as `selected row index 1`.

### String handle

The application assigns each row a logical string handle that stays stable when rows are re-ordered, filtered or inserted. Sandbox root `TableViews_ViewModel`, widget `MyStringRowHandle`:

```
table view MyStringRowHandle    Values
 r s                            <empty>
```

Generated row class and members:

```
public class TableViews_ViewModelMyStringRowHandleRow {
  private ValuesLabelText : String  ;
  private RowHandle : String  ;
}
private MyStringRowHandleTableSelectedRow : String  ;
```

Tests address rows by handle: `when select row MyStringRowHandleTableViewElements "ROW_B"` generates `this.sut.myStringRowHandleTableViewElementsTableRowSelected ( "ROW_B" );`. Each expected row stores its handle (`stringRowHandle` of the row check; it is not part of the row text in the editor), and the generated test compares it: `AssertEqualWithMessage ( "ROW0", row0.getRowHandle (  ), …)`. Selection is asserted as `selected row handle ROW1`.

### First label column

An edge case of string handles: the row is identified by the text of its **first column whose cell widget is a label**, so no separate handle member is generated. Sandbox root `TableViews_ViewModel`, widget `FirstColumnRowHandle` (row handle kind `use first label column as row handle`):

```
table view FirstColumnRowHandle    Name
 r s                               <empty>
```

Generated:

```
public class TableViews_ViewModelFirstColumnRowHandleRow {
  private NameLabelText : String  ;          // no RowIndex / RowHandle
}
private FirstColumnRowHandleTableSelectedRow : String  ;
```

Test (`TableViews_ViewTest`, scenario *FirstLabelColumn row handle*):

```
then FirstColumnRowHandle   Name          ⟶ has 2 rows, selected row handle MyRow1
                             »  MyRow0
                             »  MyRow1
 and FirstColumnMultiRowHandle   Name        ⟶ has 2 rows, selected row handles [Row0,Row1]
                                  »  Row0
                                  »  Row1
```

The rows are checked only through the label text (`row0.getNameLabelText()` equals `MyRow0`); the expected selection is written as label text and compared with `getFirstColumnRowHandleTableSelectedRow()`. Use this kind when the visible name is unique and is what the application uses as key.

## Selection

The **Selected Row** feature (`SelectedRowFeature`, indicator `s`, `s*` for multiple) is optional. Turning it on adds a `select row` command to the widget; turning it off removes it. With `support multiple selected rows` the getter becomes plural and the command is shown as `select rows command`:

```
list view MyIndexBasedMultiSelectRowListViewElements    Header
 r s*                                                   <empty>
...
select rows command MyIndexBasedMultiSelectRowListViewElements
```

Generated (root `SelectRowCommand_ViewModel`):

```
private MyIndexBasedMultiSelectRowListViewElementsListSelectedRows : Integer [ * ]  ;
public myIndexBasedMultiSelectRowListViewElementsListRowSelected (   in rowIndices: Integer [ * ]  ) { }
public myStringHandleMultiSelectRowListViewElementsListRowSelected (   in rowHandles: String [ * ]  ) { }
```

Test: `when select rows MyStringHandleMultiSelectRowListViewElements ⁅ "ROW_A", "ROW_C" ⁆` generates `…ListRowSelected ( new String [] { "ROW_A",  "ROW_C" } );`; assertions read `selected row indices [0,2]` or `selected row handles [A]`. The action and assertion concepts are `SelectRowCommandAction` and `SelectedRowCheckValue`, both holding one handle or a list of `RowHandleValue`s ([Test Actions (When)](Test-Actions-When), [Test Assertions (Then)](Test-Assertions-Then)).

## Row-based widget commands

Commands of a **cell widget** (check, click, fill text, select entry inside a column) are row-based: they are listed in the command section as `rowbased <command> <Widget>/<Column>` and get a leading row parameter. Sandbox root `RowBasedCommand_ViewModel`:

```
list view MyFlags    Checkboxes
 r                   ⟦1⟧
table view MyComboBoxes    FreeTextComboBoxes EntryComboBoxes
 r                         Value ⟦2⟧          A ⟦3⟧
tree view MyStandardControls    TextBoxes   Buttons
 r                              ▶  <empty>   OK
...
rowbased check command MyFlags/Checkboxes
rowbased select entry command MyComboBoxes/FreeTextComboBoxes
rowbased fill text command MyStandardControls/TextBoxes
rowbased click command MyStandardControls/Buttons
```

Generated:

```
public checkboxesCheckBoxChecked (   in rowIndex: Integer ,   in isChecked: Boolean  ) { }
public freeTextComboBoxesComboBoxEntrySelected (   in rowIndex: Integer ,   in entryName: String  ) { }
public textBoxesTextBoxTextFilled (   in rowIndex: Integer ,   in text: String  ) { }
public buttonsButtonClicked (   in rowIndex: Integer  ) { }
```

Rules:

- The operation name is built from the **cell widget** only (`checkboxesCheckBoxChecked`), not from the list/table/tree; give cell widgets distinct names across a ViewModel.
- The generated row parameter is `rowIndex: Integer`. This also holds for widgets with string row handles: `ListViews_ViewModel.MyButtons` uses `string row handle` (its row class has `RowHandle : String`), yet its click command is generated as `buttonsButtonClicked ( in rowIndex: Integer )`.
- Setting `@generateNoRowHandleParameter` (Inspector of the command) suppresses the row parameter: in `RowBasedCommandWithNoRowHandleParameter` the check command becomes `checkboxesCheckBoxChecked ( in isChecked: Boolean )`, typically combined with a separate select-row command.

Tests address the row with `in <Widget> at <row>` (`RowBasedViewWidgetCommandAction`), scenario *ListView RowBased Commands*:

```
when in MyFlags at 0 check Checkboxes [x]
 and in MyFlags at 1 uncheck Checkboxes [ ]
```

generates `this.sut.checkboxesCheckBoxChecked ( 0, true );` and `( 1, false )`. See [Commands and Operations](Commands-and-Operations) for command semantics in general.

## Tree Row Level Kind

A tree's rows are a flat list in pre-order (parent before its children); the hierarchy is encoded per row. `TreeRowLevelKind` (virtual package `features.rowbased`):

| Literal | Editor text | Row class member |
|---|---|---|
| `ByDepth` (default) | `numeric depth` | `RowDepth : Integer` (0 for top-level rows) |
| `ByParentRowHandle` with index handles | `parent row handle` | `ParentRowIndex : Integer` |
| `ByParentRowHandle` with string or first-label handles | `parent row handle` | `ParentRowHandle : String` |

Sandbox root `TreeViews_ViewModel` contains all variants:

| Widget | Row handle kind | Tree row level | Generated row members (besides cells) |
|---|---|---|---|
| `MyTreeViewElements` | index | depth | `RowIndex : Integer`, `RowDepth : Integer` |
| `MyStringRowHandles` | string | depth | `RowHandle : String`, `RowDepth : Integer` |
| `MyParentIndexRowHandles` | index | parent | `RowIndex : Integer`, `ParentRowIndex : Integer` |
| `MyParentStringRowHandles` | string | parent | `RowHandle : String`, `ParentRowHandle : String` |

C++ for the last one:

```cpp
class TreeViews_ViewModelMyParentStringRowHandlesRow
{
public:
  virtual std::string getValuesLabelText();
  virtual std::string getRowHandle();
  virtual std::string getParentRowHandle();
  ...
};
```

### Hierarchy in test assertions

In a tree assertion each expected row (`TreeCheckRow`) has an `expectedDepth`, shown as indentation; the row handle is stored per row as for tables. `TreeViews_ViewTest`, scenario *My Scenario*:

```
and MyParentIndexRowHandles   Values       ⟶ has 4 rows
                               ▶  A
                                 ▶  A.B
                               ▶  C
                                 ▶  C.D
and MyParentStringRowHandles   Values       ⟶ has 4 rows
                                ▶  A
                                  ▶  A.B
                                ▶  C
                                  ▶  C.D
```

The generated test translates the indentation according to the widget's kind:

- **Depth:** `RowDepth` must equal the row's indentation (`AssertEqualWithMessage ( 1, row1.getRowDepth (  ), … )` for an indented row).
- **Parent:** the expected parent is the nearest *preceding* row with depth − 1; its handle is compared with `ParentRowIndex` / `ParentRowHandle`. Top-level rows expect `-1` (index) or `"-"` (string):

```
AssertEqualWithMessage ( -1, row0.getParentRowIndex (  ), … );          // A
AssertEqualWithMessage ( 0, row1.getParentRowIndex (  ), … );           // A.B
AssertEqualWithMessage ( "-", row0.getParentRowHandle (  ), … );        // A
AssertEqualWithMessage ( "HANDLE_A", row1.getParentRowHandle (  ), … ); // A.B
```

So the same indented assertion works for both encodings; the application must deliver rows in pre-order and fill the level member that matches the chosen kind.

## Related generation switches

Two [Generation Config](Generation-Config) switches concern row-based widgets; neither is enabled in the sandbox:

| Switch | Editor text | Effect |
|---|---|---|
| `generateTableUpdatingProperties` | `generate table updating flag property` | For every list/table/tree view, a Boolean field and getter `is<Prefix>UpdatingRowsFlag` on the ViewModel (from `UpdatingRowsFlagCustomFeature`; renameable with `@customPropertyName`). |
| `generateRowsAsReferenceLists` | `generate rows as reference lists (C++)` | Used by the testing generator: the local `actualRows` variable that reads the rows in a generated assertion is declared as a reference. |

The row handle and tree level members can also be renamed with `@customPropertyName` on their custom features ([Name Bindings](Name-Bindings)).

## See also

- [Widgets and Sub-Components](Widgets-and-Sub-Components) (columns, cell widgets, additional row fields)
- [Commands and Operations](Commands-and-Operations)
- [Test Actions (When)](Test-Actions-When) · [Test Assertions (Then)](Test-Assertions-Then)
- [Generation Config](Generation-Config) · [Name Bindings](Name-Bindings)
- [API Reference: ViewModel](API-Reference-ViewModel#37-enumerations-rowhandlekind-treerowlevelkind)
