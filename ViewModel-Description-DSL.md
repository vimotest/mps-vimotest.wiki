# ViewModel Description DSL

<img width="406" alt="The ViewModel description step defines the widgets the view displays and the commands it can send." src="https://github.com/user-attachments/assets/fc5f6a9d-14dc-4848-9ac9-dba953e445be">

A ViMoTest **ViewModel** (`ViewModel`, language `de.vimotest.viewmodel`, virtual package `viewmodel`) is a static, UI-framework independent description of one screen: the **state** a scenario can observe, the **commands** a user or the system can invoke, and the **dependencies** the ViewModel talks to. Test scenarios are written against this description (see [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL)), and the generator turns it into a ViewModel class scaffold for Java, C++ and C# via ALFI. The full concept list is in the [API reference](API-Reference-ViewModel).

## Structure of a ViewModel

| Part | Concept | Editor keyword | Content |
|---|---|---|---|
| Header | `ViewModel` | `viewmodel <Name> with test <Suite…>` | Name, linked test suites, Inspector settings (see below) |
| State | `ViewModelStateSection` | `widgets` / `state` | [Widgets](Widgets-and-Sub-Components) and typed fields ([Type System](Type-System)) |
| Commands | `ViewModelCommandSection` | `commands` | `load view model` and `generic command` entries, plus a projection of all widget commands ([Commands and Operations](Commands-and-Operations)) |
| Dependencies | `DependencySection` (optional) | `dependencies` | `dependency`, `view callback`, `ref` entries ([Dependencies and View Callbacks](Dependencies-and-View-Callbacks)) |
| Traceability | `TraceabilityLink` children | `trace id` | Requirement IDs, edited in the Inspector, not in the main editor ([Traceability Links](Traceability-Links)) |

Properties of the `ViewModel` root:

| Property | Meaning |
|---|---|
| `baseName` | What you type. The effective `name` is computed: `Login`, `LoginView` and `LoginViewModel` all yield `LoginViewModel`; the sandbox root `TableViews_View` becomes `TableViews_ViewModel`. |
| `namespace` | Optional custom namespace. Without it the root's virtual package is used (next section). |
| `supportsSpying` | Only relevant when another ViewModel references this one as a dependency: a spy is generated for it ([Dependencies and View Callbacks](Dependencies-and-View-Callbacks)). |
| `traceabilityLinks` | `trace id` entries linking the ViewModel to requirements (Inspector only). |

A new ViewModel starts with a `load view model command LoadViewModel` in its command section. The state section is labelled **widgets** while it holds only widgets; as soon as a typed field is added the label changes to **state** (compare `LoginViewModel` and `LowLevelFields_ViewModel` below). An absent dependency section is shown as `<no dependencySection>`.

### Complete example

Sandbox model `de.vimotest.examples.loginview`, root `LoginViewModel`, as the editor shows it:

```
viewmodel LoginViewModel with test LoginViewModelTests  {
  widgets {
    textbox Username  <empty>
     T
    textbox Password  <empty>
     T
    checkbox ShowPassword  ⟦checkbox⟧
     C
    button Login   Login
     E
    label Error  <empty>
     T  V
  }

  commands {
    load view model command LoadViewModel
    fill text command Username
    fill text command Password
    check command ShowPassword
    click command Login
  }

  <no dependencySection>
}
```

Cells the editor paints graphically (checkboxes, images) are written as `⟦…⟧` in the text excerpts of this wiki. The letters under each widget are **feature indicators**: they show which features are supported (`T` text, `C` checked, `E` enabled, `V` visibility, …; full legend in [Widgets and Sub-Components](Widgets-and-Sub-Components#feature-indicators)). The widget commands (`fill text`, `check`, `click`) are stored on their widget and only *projected* into the command section. The generated Java scaffold (`source_gen/.../loginview/LoginViewModel.java`, excerpt):

```java
public class LoginViewModel {
  private String UsernameTextBoxText;
  public String getUsernameTextBoxText() { return this.UsernameTextBoxText; }
  private Boolean isLoginButtonEnabled;
  public Boolean getIsLoginButtonEnabled() { return this.isLoginButtonEnabled; }
  ...
  public void loadViewModel() { }
  public void usernameTextBoxTextFilled(String text) { }
  public void showPasswordCheckBoxChecked(Boolean isChecked) { }
  public void loginButtonClicked() { }
}
```

Fields and getters are generated; the command bodies are empty and are implemented manually in the application (or the class is made abstract, see [Generation Config](Generation-Config)).

A ViewModel using all three sections, sandbox model `de.vimotest.sandbox`, root `SimpleDependency_ViewModel`:

```
viewmodel SimpleDependency_ViewModel with test SimpleDependency_ViewModelTests  {
  state {
    bool MyBool
  }

  commands {
    load view model command LoadViewModel {
      string Path
    }
  }

  dependencies
    dependency MessageBus {
      operation OnMessage (
        int messageId,
        list<string> names )
      operation Foo ( bool bar ) → bool
    }
    ref Logger
}
```

## Virtual packages and namespaces

Each ViewModel root sits in an MPS virtual package (the root's `virtualPackage`). The sandbox groups its roots into `widgetassertions`, `commands`, `context`, `bindings`, `dependencies`, `dependencies.calls`, `dependencies.subscope` and `datadriven`. The virtual package determines where the generated code goes:

| Target | `TableViews_ViewModel` (virtual package `widgetassertions`, model `de.vimotest.sandbox`) |
|---|---|
| ALF (intermediate) | `namespace widgetassertions ;` |
| Java | `package de.vimotest.sandbox.widgetassertions;` (model name + virtual package) |
| C# | `namespace widgetassertions` |
| C++ | `namespace widgetassertions` |

The `namespace` property overrides the C++ namespace only: `NameBinding_ViewModel` (virtual package `bindings`, `namespace` = `mybindings`) generates `namespace mybindings` in its `.h`, while ALF and C# keep `bindings`. Elements nested in a ViewModel (row classes, option enums) inherit the effective namespace. Details and the other naming overrides are in [Name Bindings](Name-Bindings).

## Default values

Most widget features carry a **default value** in the ViewModel:

| Feature | Default value |
|---|---|
| Text, ToolTip | single- or multiline string (`defaultText`, `defaultToolTipText`) |
| Checked | `defaultIsChecked` (checked / unchecked / unset) |
| TextColor | `defaultColorCode` (e.g. `red` in `Labels_ViewModel.WithTextColor`) |
| ImageSource | `defaultImage`, a reference to an image definition (required) |
| ComboBox entries / selected entry | `defaultEntries` and `defaultSelectedEntry` |
| RadioButtonGroup | the radio buttons themselves |

Defaults exist so that the ViewModel and the test assertions can be rendered as a preview of the real screen: the editor draws a button with its default text, an image with its default picture, a combo box with its default entries. In a test assertion the widget preview falls back to the ViewModel default when the assertion does not state its own value.

What is generated from defaults: the generated state fields are **not** initialized with them (`Labels_ViewModel` declares `private String TestLabelText;` although the default is `test`). The exception is the fixed choice set: for a combo box with `has fixed choices` and for a radio button group with `isFixedEnumeration`, the default entries / radio buttons become the literals of the generated option enum (`ComboBoxes_ViewModelMyOptionsWithFixedChoicesOption { Green, Yellow, Red }`). In addition, a multiline default text switches the feature's generated type to a list (next section).

## Multiline strings

Text-like values use the **single/multiline string** (`SingleOrMultiLineString`, virtual package `util.values`): either a single-line `singleLineValue` or, with `isMultiLine`, an embedded MPS text block (`jetbrains.mps.lang.text.Text`) whose lines are the value.

- **Where:** as the default of the Text feature and the ToolTip feature in the ViewModel, and in the Test Scenario DSL as the expected text (`TextCheckValue`), expected tooltip (`ToolTipCheckValue`) and the simple string context.
- **Which widgets allow multiline:** only **label** and **textbox** (`supportsMultiLineString()` returns `true`); button, checkbox and combo box text is always single-line. Outside a widget (e.g. in a test assertion) multiline is always allowed.
- **Editing:** select the string and toggle `multiline:` in the Inspector (offered only where allowed). Toggling converts line breaks to text lines and back. Code completion on a single-line value proposes strings already used in sibling values of the same root. The checker requires an empty single-line value when multiline is set and warns `Richtext is not supported` for bold/italic/underlined/URL words (quick fix available).
- **Editor rendering:** the lines are stacked, and the feature indicator gets a `*` (`T*`, `t*`):

```
label MultiLine  Line1
T*               Line2
```

- **Generated code:** a multiline default turns the feature into a list of lines, one element per line (sandbox `Labels_ViewModel`):

```
private MultiLineLabelText : String [ * ]  ;                 // ALF
private List<String> MultiLineLabelText = new LinkedList<>(); // Java
std::vector<std::string> MultiLineLabelText;                  // C++
```

- **Tests:** a multiline expectation is shown as stacked lines and summarized with `|` (sandbox `Labels_ViewTest`, scenario *Multi Line Label*):

```
then MultiLine  Expected Line 1   ⟶ shows text 'Expected Line 1|Expected Line 2'
                Expected Line 2
```

  The generated test asserts the line count and then each line (`Expected that label MultiLine has text with 2 lines…`). See [Test Assertions (Then)](Test-Assertions-Then).

## Widgets

The state section contains widgets; each widget has a fixed set of optional **features** (observable state) and optional **commands**. A feature marked *inherent* is always supported unless the **Ignore Inherent Feature Support** intention is applied. Full reference with editor syntax, generated code and assertions: [Widgets and Sub-Components](Widgets-and-Sub-Components). Row identification and tree hierarchy for list/table/tree: [Row and Tree Widgets](Row-and-Tree-Widgets).

| Widget | Keyword | Features (inherent in **bold**) | Commands | Sub-Components |
|---|---|---|---|---|
| [Label](Widgets-and-Sub-Components#label) | `label` | **Text**, Enabled, Visibility, ToolTip, TextColor | – | – |
| [TextBox](Widgets-and-Sub-Components#textbox) | `textbox` | **Text**, Visibility, Enabled | Fill Text | – |
| [Button](Widgets-and-Sub-Components#button) | `button` | Text, Enabled, Visibility | Click | – |
| [CheckBox](Widgets-and-Sub-Components#checkbox) | `checkbox` | **Checked**, Text, Visibility, Enabled | Check | – |
| [Image](Widgets-and-Sub-Components#image) | `image` | **ImageSource**, Enabled, Visibility | – | – |
| [ComboBox](Widgets-and-Sub-Components#combobox) | `combobox` | **Entries**, **SelectedEntry**, Text, Visibility, Enabled | Select Entry, Fill Text | – |
| [RadioButtonGroup](Widgets-and-Sub-Components#radiobuttongroup) | `radio button group` | **SelectedEntry**, Visibility, Enabled | Select Entry | Radio Button |
| [ListView](Widgets-and-Sub-Components#listview) | `list view` | **Rows**, SelectedRow, Visibility, Enabled | Select Row | Column (cell widget) |
| [TableView](Widgets-and-Sub-Components#tableview) | `table view` | **Rows**, SelectedRow, Visibility, Enabled | Select Row | Table Column |
| [TreeView](Widgets-and-Sub-Components#treeview) | `tree view` | **Rows**, SelectedRow, Visibility, Enabled | Select Row | Tree Column |

## Typed fields and record types

For state that no widget feature covers, add typed fields to the state section: `bool`, `int`, `string`, `list<>`, `set<>`, `map<>`, `optional<>`, enums and records (sandbox `LowLevelFields_ViewModel`):

```
state {
  bool MyBool
  int MyInt
  string MyString
  optional<bool> MyOptBool
  list<string> MyStrings
  record MyAdditions MyFieldAdditions
  list<record MyAdditions> MyFieldAdditionsList
  ...
}
```

List, table and tree views additionally accept typed fields per row (see [Widgets and Sub-Components](Widgets-and-Sub-Components#additional-row-fields)). Types, enums and records are documented in [Type System](Type-System).

## Commands and dependencies

The command section holds the ViewModel-level commands (`load view model`, `generic command`, both with optional parameters). Widget commands are owned by their widget but listed here; commands of widgets inside a column are listed as `rowbased <command> <Widget>/<Column>`, and multi-selection rows as `select rows command`. Semantics and generated signatures: [Commands and Operations](Commands-and-Operations).

The optional dependency section declares collaborators: an inline `dependency`, a `view callback` (calls back into the view, at most one) or a `ref` to a dependency from a `dependency registry` or to another ViewModel: [Dependencies and View Callbacks](Dependencies-and-View-Callbacks).

## Link to test suites

A test suite (`ViewModelFeatureTestSuite`) points to its ViewModel through the reference `targetViewModel`, shown as `feature test suite <Suite> for viewmodel <ViewModel>`. The ViewModel header shows the reverse link, `with test <Suite>`, listing every suite in the **same model** that targets it (for example `viewmodel TableViews_ViewModel with test TableViews_ViewTest`). See [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL).

## Generation settings

Model-wide switches (separate controller, abstract ViewModel, parameter objects, capitalized names, table updating flag, rows as reference lists, records as classes, short test names) live in a `generation config` root: [Generation Config](Generation-Config). Per-element names, file names and namespaces can be overridden with bindings: [Name Bindings](Name-Bindings).

## See also

- [Widgets and Sub-Components](Widgets-and-Sub-Components)
- [Row and Tree Widgets](Row-and-Tree-Widgets)
- [Commands and Operations](Commands-and-Operations)
- [Dependencies and View Callbacks](Dependencies-and-View-Callbacks)
- [Type System](Type-System) · [Name Bindings](Name-Bindings) · [Generation Config](Generation-Config) · [Traceability Links](Traceability-Links)
- [API Reference: ViewModel](API-Reference-ViewModel)
