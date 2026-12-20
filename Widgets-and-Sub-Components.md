# Widgets and Sub-Components

Widgets are the building blocks of a ViewModel's state section: each one stands for a UI control and exposes a fixed set of **features** (observable state such as text, enabled or checked) and **commands** (user interactions such as click or fill text). This page is the reference for all ten widgets of `de.vimotest.viewmodel`, their sub-components (radio buttons and columns), the image registry, and what each produces in generated code and in tests. Row identification and tree hierarchy of list, table and tree views are covered separately in [Row and Tree Widgets](Row-and-Tree-Widgets).

## Common concepts

### Widgets, features and commands

Every widget extends `ViewWidget` (virtual package `widgets`) and has a `name` that must be a valid identifier. Its features are fixed children, one per feature kind; all extend `ViewWidgetFeature` (virtual package `features`) with three Boolean properties:

| Property | Meaning |
|---|---|
| `supported` | The feature exists in this ViewModel; only supported features are generated and can be asserted. |
| `inherentSupport` | Set by the widget type for its core feature (e.g. the text of a label). An inherent feature always reads as supported. |
| `ignoreInherentSupport` | Set by the **Ignore Inherent Feature Support** intention; afterwards the stored `supported` flag applies again, so even the core feature can be switched off (sandbox `Labels_ViewModel.OnlyVisibility` generates only `isOnlyVisibilityLabelVisible`). |

Features are switched on and off in the widget's Inspector. Widget commands (`ViewWidgetCommand`) are optional children of the widget; a new textbox, checkbox and button already contain their fill-text, check and click command, a new combo box its select-entry command. A command needs its feature: the checker reports `Command <Cmd> needs supported feature: <Feature>` otherwise. Enabling **selected row** on a list/table/tree adds the select-row command, disabling it removes the command again.

### Feature indicators

Under each widget the editor prints one letter per supported feature (each with a tooltip):

| Indicator | Feature | Indicator | Feature |
|---|---|---|---|
| `T` / `T*` | Text / multiline text | `t` / `t*` | ToolTip / multiline tooltip |
| `C` / `C?` | Checked / tri-state checked | `tc` | TextColor |
| `E` | Enabled | `V` | Visibility |
| `I` | ImageSource | `r` | Rows (list/table/tree) |
| `e` / `e-` | Entries / fixed choices | `s` / `s*` | SelectedEntry or SelectedRow / multiple selected rows |

Graphical cells (checkboxes, images) are written as `⟦…⟧` in the text excerpts below.

### Generated members

The generator creates one private field plus a getter per supported feature, and one operation per command, in the ViewModel class (or, for widgets in columns, in the row class). Names are built from the **widget prefix** = widget name + type suffix (`Label`, `TextBox`, `Button`, `CheckBox`, `Image`, `ComboBox`, `RadioButtonGroup`, `RadioButton`, `List`, `Table`, `Tree`, `Column`):

| Feature / command | Field (ALF) | Getter / operation |
|---|---|---|
| Text | `<Prefix>Text : String` (`String [*]` if multiline) | `get<Prefix>Text()` |
| ToolTip | `<Prefix>ToolTip : String` (`[*]` if multiline) | `get<Prefix>ToolTip()` |
| TextColor | `<Prefix>TextColor : String` | `get<Prefix>TextColor()` |
| Enabled / Visibility | `is<Prefix>Enabled` / `is<Prefix>Visible : Boolean` | `getIs<Prefix>Enabled()` / `getIs<Prefix>Visible()` |
| Checked | `is<Prefix>Checked : Boolean` (`[0..1]` if tri-state) | `getIs<Prefix>Checked()` |
| ImageSource | `<Prefix>Name : String` | `get<Prefix>Name()` |
| Entries / SelectedEntry | `<Prefix>Entries`, `<Prefix>SelectedEntry` | `get…()` |
| Rows / SelectedRow | `<Prefix>Rows : <Row>[*]`, `<Prefix>SelectedRow(s)` | `get…()` |
| Fill Text / Click / Check | – | `<prefix>TextFilled(text)` / `<prefix>Clicked()` / `<prefix>Checked(isChecked)` |
| Select Entry / Select Row | – | `<prefix>EntrySelected(…)` / `<prefix>RowSelected(…)` |

Names can be changed per feature/command with name bindings ([Name Bindings](Name-Bindings)); capitalization and abstract classes are controlled by the [Generation Config](Generation-Config). Feature defaults are *not* used as field initializers (see [Default values](ViewModel-Description-DSL#default-values)). The checker warns when a widget name already ends with a type indicator, e.g. `Name should not end with 'Button' inherently defined by the widget type` for a button called `SaveButton`.

All examples below come from the sandbox model `de.vimotest.sandbox`, virtual package `widgetassertions`. Assertions are described in [Test Assertions (Then)](Test-Assertions-Then).

## Label

![Label examples show single-line and multiline text, tooltips and a custom text color.](https://github.com/user-attachments/assets/7e47cfcc-3884-429a-b62c-a60249a308a4)

**Concept:** `LabelWidget`, keyword `label`, virtual package `widgets.standard`. A read-only text.

| Feature | Concept | Notes |
|---|---|---|
| Text (inherent) | `TextFeature` | default `defaultText`, single or multiline |
| Enabled, Visibility | `EnabledFeature`, `VisibilityFeature` | |
| ToolTip | `ToolTipFeature` | default `defaultToolTipText`, single or multiline |
| TextColor | `TextColorFeature` | default `defaultColorCode`, a free string (`red`, `blue` in the sandbox) |

Commands: none. Root `Labels_ViewModel`:

```
label Test  test
T E V
label MultiLine  Line1
T*               Line2
label WithToolTip  Info tooltip
T t
label WithMultiLineToolTip  MultiLineInfo tooltip
T t*
label WithTextColor  Info
T tc
label OnlyVisibility  StaticText
V
```

Generated (ALF, Java, C++ excerpts):

```
private WithTextColorLabelTextColor : String  ;            // ALF
private List<String> WithMultiLineToolTipLabelToolTip = new LinkedList<>();   // Java
virtual std::string getWithToolTipLabelToolTip();          // C++
```

Assertion: `then WithTextColor  Info  ⟶ shows text 'Info', has text color 'blue'`.

A label is also the cell widget that the [first label column row handle](Row-and-Tree-Widgets#first-label-column) uses.

## TextBox

![The MyValue text box displays My Text.](https://github.com/user-attachments/assets/4ddc9051-e170-46c1-87b7-0a0b34957599)

**Concept:** `TextBoxWidget`, keyword `textbox`, virtual package `widgets.standard`. Features: **Text** (inherent, single or multiline), Visibility, Enabled. Command: **Fill Text** (`FillTextCommand`, keyword `fill text`). Root `TextBoxes_ViewModel`:

```
textbox MyValue  My Text
T V E
textbox MultiLineTextBoxValue  Line1
T*                             Line2
```

Generated: `getMyValueTextBoxText() : String`, `getMultiLineTextBoxValueTextBoxText() : String [*]`, and for the fill-text command (root `FillTextCommand_ViewModel`) `myValueTextBoxTextFilled(in text: String)`. Assertion: `then MyValue  Some entered Input  ⟶ shows text 'Some entered Input', is enabled, is visible`. Action: `fill text` ([Test Actions (When)](Test-Actions-When)).

## Button

![The Ok button displays OK.](https://github.com/user-attachments/assets/8079a204-06ec-4b4d-9aae-eab166082c33)

**Concept:** `ButtonWidget`, keyword `button`, virtual package `widgets.standard`. Features: Text (not inherent, single-line only), Enabled, Visibility. Command: **Click** (`ClickCommand`, keyword `click`). Root `Buttons_ViewModel`:

```
button Ok  OK
T E V
```

Generated: `getOkButtonText()`, `getIsOkButtonEnabled()`, `getIsOkButtonVisible()`; with a click command `okButtonClicked()` (root `ClickCommand_ViewModel`). The editor renders the button with its default text; in a test assertion the button shows the expected text if one is given, otherwise the default. Assertion: `then Ok  Test  ⟶ is enabled, is visible, shows text 'Test'`.

## CheckBox

![Three checkbox declarations show a checked box with a label, an unlabeled box and a tri-state box.](https://github.com/user-attachments/assets/830b9cb7-f13b-405e-96ac-71891de4b328)

**Concept:** `CheckBoxWidget`, keyword `checkbox`, virtual package `widgets.checkbox`.

| Feature | Notes |
|---|---|
| Checked (inherent) | `CheckedFeature`: `defaultIsChecked` (TRUE / FALSE / unset), `supportsTriState` (Inspector `tri-state`) |
| Text | the checkbox caption, single-line only |
| Visibility, Enabled | |

Command: **Check** (`CheckCommand`, keyword `check`). Root `CheckBoxes_ViewModel`:

```
checkbox   MyFlagWithLabel ⟦1⟧ With Label
 C V  E T
checkbox MyFlagNoLabel  ⟦2⟧
 C
checkbox MyFlagTriState  ⟦3⟧
 C?
```

Generated: a tri-state checkbox becomes an optional Boolean:

| Target | `MyFlagTriState` |
|---|---|
| ALF | `isMyFlagTriStateCheckBoxChecked : Boolean [ 0 .. 1 ]` |
| C++ | `std::optional<bool> getIsMyFlagTriStateCheckBoxChecked();` |
| C# | `bool? isMyFlagTriStateCheckBoxChecked;` |

Current limitation: the generated C# getter returns `this.isMyFlagTriStateCheckBoxChecked == true`, so an unset (`null`) state reads as `false`. See [Known Issues](Known-Issues).

The check command generates `<prefix>CheckBoxChecked(in isChecked: Boolean)`. Assertion: `then MyFlagWithLabel ⟦1⟧ My Label  ⟶ is checked, is enabled, is visible, shows text 'My Label'`; for tri-state additionally `is mixed`.

## Image

![The Status image displays an information icon.](https://github.com/user-attachments/assets/90798998-bf3e-4c0e-9a27-5e04e3691104)

**Concept:** `ImageWidget`, keyword `image`, virtual package `widgets.image`. Features: **ImageSource** (inherent; `ImageSourceFeature` with the required `defaultImage` and an optional `basedOnImageSet`), Enabled, Visibility. Commands: none. Root `Images_ViewModel`:

```
image   Status ⟦1⟧
 I E  V
image UpOrDown ⟦2⟧
 I
```

`Status` shows `image_info` by default; `UpOrDown` is restricted to the closed set `updown` and shows `image_up`. Generated: the image is represented by its **name**, a String: `getStatusImageName() : String`, `getUpOrDownImageName() : String`. The closed set restricts the choice in the editor only; it does not create an enum. Assertion: `then UpOrDown ⟦2⟧ ⟶ shows image 'image_down'`, generated as `AssertEqualWithMessage("image_down", this.sut.getUpOrDownImageName(), …)`.

### Image registry and inline rendering

Images are declared once in an **image registry** root (`ImageDefinitionRegistry`, keyword `image registry`). Sandbox root `Sandbox Images`:

```
images Sandbox Images
  image ⟦1⟧ image_up images/image_up.png
  image ⟦2⟧ image_down images/image_down.png
  image ⟦3⟧ image_info images/image_info.png
  ...
closed sets (image enums)
  image set updown
    -> image_up   ⟦13⟧
    -> image_down ⟦14⟧
  image set forms
    -> image_circle   ⟦15⟧
    -> image_triangle ⟦16⟧
    -> image_star     ⟦17⟧
```

| Concept | Keyword | Content |
|---|---|---|
| `ImageDefinition` | `image` | `name`, `sourcePath`, optional `disabledSourcePath`, `width`, `height`, `generatedName` |
| `ClosedImageSet` | `image set` | named list of `ImageDefinitionRef`s (`-> image_up`) |
| `ImageDefinitionRef` | `image ref` | reference to an `ImageDefinition`; scoped to the closed set when the enclosing widget uses one |

How images are rendered in the editor:

- `sourcePath` is resolved relative to the **module directory** (the parent of the model's `models` folder). The sandbox keeps its PNGs in `solutions/de.vimotest.sandbox/images/`, hence `images/image_up.png`.
- The file is loaded and drawn as an image cell in the registry, in image widgets, in image cells of lists/tables/trees and in test assertions. A missing file shows `<no image>`.
- `width`/`height` scale the image (one of them keeps the aspect ratio); `disabledSourcePath` provides the picture used for the disabled state.
- The intention **Add All Images Contained in Given Folder** on a registry opens a folder chooser and adds every `gif`, `jpg` and `png` in it with the file name as image name, a module-relative path and 16×16 size.
- The image name used in generated assertions is `generatedName` if set, otherwise `name`.

The registry is an editor and test asset only; it is dropped during generation.

## ComboBox

![The MyOptions combo box shows A as the selected entry.](https://github.com/user-attachments/assets/1b2c0ee0-f356-4fa6-be0a-81ec5413ee13)

**Concept:** `ComboBoxWidget`, keyword `combobox`, virtual package `widgets.choices`.

| Feature | Concept | Notes |
|---|---|---|
| Entries (inherent) | `ComboBoxEntriesFeature` | `defaultEntries` (`ComboBoxEntry`), Inspector `has fixed choices`, `has separate display value`, `@custom logical value field name` (default `Value`), `@custom display value field name` (default `DisplayValue`) |
| SelectedEntry (inherent) | `SelectedEntryFeature` | `defaultSelectedEntry` |
| Text | `TextFeature` | free text of an editable combo box, single-line |
| Visibility, Enabled | | |

Commands: **Select Entry** (`SelectEntryCommand`, keyword `select entry`) and **Fill Text** (`FillTextCommand`). With fixed choices the text feature must stay unsupported and no fill-text command is allowed. A `ComboBoxEntry` has a `name` (what is displayed) and a `value`; the value mirrors the name unless *has separate display value* is set. Root `ComboBoxes_ViewModel`:

```
combobox  MyOptions  A ⟦1⟧
 e s  V E
combobox     MyOptionsWithFreeText  FreeText ⟦2⟧
 e s  T V  E
combobox MyOptionsWithFixedChoices  Green ⟦3⟧
 e- s
combobox MyOptionsWithDisplayValue  Option 1 ⟦4⟧
 e s
combobox MyOptionsWithFixedChoicesAndDisplayValue  (green) ⟦5⟧
 e- s
```

Generated types depend on the two switches:

| Fixed choices | Separate display value | Entries type | SelectedEntry type | Select-entry parameter |
|---|---|---|---|---|
| no | no | `String [*]` | `String` | `entryName: String` |
| yes | no | `<VM><Widget>Option [*]` (enum `Green, Yellow, Red`) | `<VM><Widget>Option` | `entryOption: <VM><Widget>Option` |
| no | yes | `<VM><Widget>Entry [*]` (`Value`, `DisplayValue : String`) | `String` | `entryName: String` |
| yes | yes | `<VM><Widget>Entry [*]` (`EnumValue : <…>Option`, `VisibleValue : String` with the custom field names) | `<…>Option` | `entryOption: <…>Option` |

For fixed choices the generator also creates an enum-to-string conversion activity (`convertMyOptionsWithFixedChoicesToString`), whose name can be customized ([Type System](Type-System)). With `generateRecordAsEncapsulatedClass` the entry type becomes a class ([Generation Config](Generation-Config)). Assertion: `then MyOptions A1 ⟦1⟧  ⟶ has 3 entries, selected 'A1', is enabled, is visible`; free text: `shows text 'My Free Text'`.

## RadioButtonGroup

![The MyChoices radio group has three options with OptionB selected.](https://github.com/user-attachments/assets/5affa076-81c5-4e14-9541-af87e7c2003f)

**Concept:** `RadioButtonGroupWidget`, keyword `radio button group`, virtual package `widgets.choices`, property `isFixedEnumeration` (on for new groups). Features: **SelectedEntry** (inherent), Visibility, Enabled. Command: **Select Entry**. Sub-component: **Radio Button** (`RadioButtonWidget`, keyword `radio button`) with its own Visibility and Enabled features. Root `RadioButton_ViewModel`:

```
radio button group Options  ⟦1⟧ OptionA
 s V  E                     ⟦2⟧ OptionB
                            ⟦3⟧ OptionC
```

Generated: the radio buttons become the enum `RadioButton_ViewModelOptionsOption { OptionA, OptionB, OptionC }`; the group exposes `getOptionsRadioButtonGroupSelectedEntry() : RadioButton_ViewModelOptionsOption` and each radio button with supported features gets its own members, e.g. `getIsOptionBRadioButtonVisible()`. The select-entry command generates `<prefix>RadioButtonGroupEntrySelected(in entryName: <Option>)` (root `SelectEntryCommand_ViewModel`). A custom enum-to-string operation may only be defined when `isFixedEnumeration` is set. Assertion: `then Options ⟦1⟧ OptionA … ⟶ selected 'OptionB'`.

## ListView

![The list example displays My Value and Inner Value.](https://github.com/user-attachments/assets/61e2d458-ada4-41fc-b250-9e8520c4f57b)

**Concept:** `ListViewWidget`, keyword `list view`, virtual package `widgets.structures`. Features: **Rows** (inherent, `WidgetListRowsFeature`), SelectedRow (`SelectedRowFeature`, optionally `support multiple selected rows`), Visibility, Enabled. Command: **Select Row**. A list has exactly one cell widget, defined by its column child `columnFeature` (a `ColumnDefinition`, see below), plus optional [additional row fields](#additional-row-fields). Root `ListViews_ViewModel`:

```
list view MyListOfLabel    My Value
 V E  r s                  Inner Value

list view MyCheckboxes    Header
 r s  V E                 ⟦2⟧ test

list view MyListWithMultiRowSelection    Header
 r s*                                    <empty>

list view MyButtons    Buttons
 r                      Button
```

Generated: a row class `<VM><Widget>Row` holding the cell widget's features plus the row handle, and on the ViewModel the row list and the selection:

```
public class ListViews_ViewModelMyListOfLabelRow {
  private MyValueLabelText : String  ;
  private isMyValueLabelEnabled : Boolean  ;
  private isMyValueLabelVisible : Boolean  ;
  private RowIndex : Integer  ;
}
// ListViews_ViewModel
private MyListOfLabelListRows : ListViews_ViewModelMyListOfLabelRow [ * ]  ;
private MyListOfLabelListSelectedRow : Integer  ;
private MyListWithMultiRowSelectionListSelectedRows : Integer [ * ]  ;
```

Assertion: `then MyListWithMultiRowSelection  Header  ⟶ has 3 rows, selected row indices [0,2]`. Row handles, selection types and row-based commands: [Row and Tree Widgets](Row-and-Tree-Widgets).

## TableView

![The MyElements table shows a checkbox, a name, a description and an icon in one row.](https://github.com/user-attachments/assets/f0aa99ac-18a4-473f-b188-9c9dc78cb98a)

**Concept:** `TableViewWidget`, keyword `table view`, virtual package `widgets.structures`. Features: **Rows** (inherent, `WidgetTableRowsFeature`), SelectedRow, Visibility, Enabled. Command: **Select Row**. Sub-component: **Table Column** (`TableColumnWidget`, keyword `table column`), any number. Root `TableViews_ViewModel`:

```
table view MyElements    Include Name     Description InfoIcon
 r s  V E                ⟦1⟧     My Name  My Descr.   ⟦2⟧
```

The header line shows the column headers, the second line one preview row built from the cell widgets' defaults. Generated row class and ViewModel members:

```
public class TableViews_ViewModelMyElementsRow {
  private isIncludeCheckBoxChecked : Boolean  ;
  private NameLabelText : String  ;
  private DescriptionLabelText : String  ;
  private InfoIconImageName : String  ;
  private RowIndex : Integer  ;
}
// TableViews_ViewModel
private MyElementsTableRows : TableViews_ViewModelMyElementsRow [ * ]  ;
private MyElementsTableSelectedRow : Integer  ;
private isMyElementsTableDescriptionColumnVisible : Boolean  ;
```

C++ returns rows as shared pointers: `virtual std::vector<std::shared_ptr<TableViews_ViewModelMyElementsRow>> getMyElementsTableRows();`. Assertion (rows are written as a table):

```
then MyElements   Include  Name Description InfoIcon    ⟶ has 2 rows, selected row index 1, is visible, is enabled
                   »  ⟦1⟧   A    B          ⟦2⟧
                   »  ⟦3⟧   C    D          ⟦4⟧
```

## TreeView

![The MyTreeViewElements tree shows an expandable row with a checkbox, a name, a description and an icon.](https://github.com/user-attachments/assets/a6415e56-5cd8-409e-8772-232cfa56adfd)

**Concept:** `TreeViewWidget`, keyword `tree view`, virtual package `widgets.structures`. Like the table view, with **Tree Column** sub-components (`TreeColumnWidget`, keyword `tree column`, a specialization of the table column) and the Rows feature `WidgetTreeRowsFeature`, which additionally carries the **tree row level** (depth or parent handle). Root `TreeViews_ViewModel`:

```
tree view MyTreeViewElements    Include Name     Description Info
 s V  E r                       ▶  ⟦1⟧  My Name  My Descr.   ⟦2⟧
```

Generated row class `TreeViews_ViewModelMyTreeViewElementsRow` has the cell members, `RowIndex : Integer` and `RowDepth : Integer`. Hierarchy encoding, parent handles and the indented assertion syntax: [Row and Tree Widgets](Row-and-Tree-Widgets#tree-row-level-kind).

## Columns and cell widgets

Rows are not modelled per row; the ViewModel declares **columns**, and each column names the **cell widget** that every row contains. All three column concepts implement `ITableColumn` (property `header`, virtual package `widgets.structures.column`).

| Concept | Used in | Features of the column itself | Cell widget |
|---|---|---|---|
| `TableColumnWidget` (`table column`) | table view `tableColumnWidgets` | Text (header), Visibility, Enabled | child `widgetType` (Inspector `cell type`) |
| `TreeColumnWidget` (`tree column`) | tree view `treeColumnWidgets` | inherited from table column | child `widgetType` |
| `ColumnDefinition` (`column`) | list view `columnFeature` | none | child `widgetType`; must not be a list/table/tree |

Rules:

- The column's `name` is the cell widget's name; the `header` is the column's text default when its Text feature is supported, otherwise also the cell widget's name. Table and tree columns cannot be placed directly in the state section.
- The cell widget is an ordinary widget (the sandbox uses checkbox, label, image, textbox, combo box and button) with its own features and commands. Its features become members of the **row class**; the column's own features become members of the **ViewModel** (`isMyElementsTableDescriptionColumnVisible`).
- Commands of a cell widget are **row-based**: they are listed as `rowbased click command MyButtons/Buttons` and get a leading row parameter (details in [Row and Tree Widgets](Row-and-Tree-Widgets#row-based-widget-commands)).
- `ColumnDefinition` is documented in the model as nearly obsolete and kept for the list view; the table and tree view still contain deprecated `columnDefinitions_old` / `columnsFeature_old` links from earlier versions.

## Additional row fields

List, table and tree views accept typed fields per row (`additionalFields`, any [type](Type-System)). Root `LowLevelFields_ViewModel`, widget `CustomTableRowField`:

```
table view CustomTableRowField    Header   AdditionalElement* AdditionalCustomElements*
 r                                <empty> MyName              MyName (list)
```

Generated row class:

```
public class LowLevelFields_ViewModelCustomTableRowFieldRow {
  private HeaderLabelText : String  ;
  private AdditionalBool : Boolean  ;
  private AdditionalElement : MyAdditions  ;
  private AdditionalCustomElements : MyAdditions [ * ]  ;
  private RowHandle : String  ;
}
```

Tests assert these fields per row with field assertions and record patterns ([Test Assertions (Then)](Test-Assertions-Then)).

## Language features beyond the widget catalog

The widget catalog `de.vimotest.widgetdsl.widgets` (described in [Widget Meta-DSL](Widget-Meta-DSL)) lists, per widget, its features (with inherent flags), commands with their target and enabling feature, and sub-components. It matches the language for all ten widgets. The following exists only in `de.vimotest.viewmodel`:

| Widget | Not in the catalog |
|---|---|
| all | default values; `ignoreInherentSupport`; field/getter/operation name bindings; namespace and type name customization (`--- Type Information` in the Inspector) |
| Label, TextBox | multiline text (and multiline tooltip for labels) |
| Label | the text color is a free string |
| CheckBox | tri-state (`supportsTriState`, optional Boolean) |
| Image | image registry, closed image sets, image scaling and disabled image, `generatedName` |
| ComboBox | fixed choices (enum), separate display value with custom field names, enum-to-string operation, "fixed choices forbid Text/Fill Text" |
| RadioButtonGroup | `isFixedEnumeration`, enum-to-string operation |
| ListView | the single cell widget (`ColumnDefinition`), which the catalog does not model as a sub-component |
| ListView, TableView, TreeView | additional row fields, row handle kind, multiple selected rows, updating-rows flag, `generateNoRowHandleParameter` on cell commands, the cell widget type of a column |
| TreeView | tree row level kind |

## See also

- [ViewModel Description DSL](ViewModel-Description-DSL)
- [Row and Tree Widgets](Row-and-Tree-Widgets)
- [Commands and Operations](Commands-and-Operations)
- [Test Assertions (Then)](Test-Assertions-Then) · [Test Actions (When)](Test-Actions-When)
- [Widget Meta-DSL](Widget-Meta-DSL) · [Name Bindings](Name-Bindings) · [Generation Config](Generation-Config)
- [API Reference: ViewModel](API-Reference-ViewModel)
