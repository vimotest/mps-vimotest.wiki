# Editor Usability and Checks

This page describes the editing help that ViMoTest adds on top of the plain projectional editor. It lists every intention in the Alt+Enter menu, the refactoring and IDE actions, the completion menus and smart defaults, the rules that decide what may be placed where, and the model checks with their quick fixes. All statements refer to the languages `de.vimotest.viewmodel`, `de.vimotest.viewmodel.testing` and `de.vimotest.types`. The worked examples use roots of the sandbox model `de.vimotest.sandbox`.

The concepts themselves are explained on the topic pages ([ViewModel Description DSL](ViewModel-Description-DSL), [Test Scenario DSL](ViewModel-Test-Scenario-DSL), [Type System](Type-System) and the others listed under [See also](#see-also)). This page covers how the editor helps you work with them.

**Contents:** [1. Where the help shows up](#1-where-the-help-shows-up) · [2. Intention catalog](#2-intention-catalog) · [3. Refactorings and IDE actions](#3-refactorings-and-ide-actions) · [4. Completion menus and smart defaults](#4-completion-menus-and-smart-defaults) · [5. What you can put where](#5-what-you-can-put-where) · [6. Model checks and quick fixes](#6-model-checks-and-quick-fixes) · [7. Type inference and expected values](#7-type-inference-and-expected-values) · [8. Automatic migrations](#8-automatic-migrations) · [9. Worked examples](#9-worked-examples) · [See also](#see-also)

## 1. Where the help shows up

| You press / do | What ViMoTest contributes |
|---|---|
| **Alt+Enter** | The intentions in [section 2](#2-intention-catalog) and quick fixes for reported problems ([section 6](#6-model-checks-and-quick-fixes)). An intention marked *child nodes: yes* is also offered when the caret is inside one of the target node's children. For example, the row intentions work from any cell of a row. |
| **Ctrl+Space** (completion) | Custom completion menus filter the list to what fits. For example, only widgets of the tested ViewModel are offered, and a check value that is already present is not offered again ([section 4](#4-completion-menus-and-smart-defaults)). Reference scopes restrict every reference cell ([section 5](#5-what-you-can-put-where)). |
| **Space / click on a check box cell** | Toggles boolean flags drawn as check boxes. The generated `Checkbox_KeyMap_*` maps `VK_SPACE`, and the action map binds `CLICK`. |
| Right-click → **Refactor** | **Delete Widget** ([section 3](#3-refactorings-and-ide-actions)). |
| Right-click on a node (node actions) | **Analyse ViewModel Coverage**, contributed by `de.vimotest.coverage` ([Coverage Analysis](Coverage-Analysis)). |
| Right-click on a model in the Project view | **Generate Widgets** and **Check Widgets** on the widget catalog model ([section 3](#3-refactorings-and-ide-actions)). |
| Typing / on-the-fly analysis | Model checks with error and warning markers. Every ViMoTest quick fix has *apply immediately* set, so MPS applies it automatically during on-the-fly analysis in an open editor. |
| Opening an old project | The language migrations in [section 8](#8-automatic-migrations). |

## 2. Intention catalog

There are 29 intentions in total: 6 in `de.vimotest.viewmodel`, 4 in `de.vimotest.types` and 19 in `de.vimotest.viewmodel.testing`. The *Menu text* column shows the exact text of the Alt+Enter entry. Text in angle brackets is filled in from the model.

### 2.1 ViewModel modelling (`de.vimotest.viewmodel.intentions`)

| Menu text | Offered on | Condition | What it does | Child nodes |
|---|---|---|---|---|
| `Add All Images Contained in Given Folder` | **image registry** (`ImageDefinitionRegistry`) | always | Opens a folder chooser that starts in the module directory. For each `gif`, `jpg` or `png` file directly in the chosen folder, it adds an image definition. The definition takes the file name without its extension as name, the module-relative path as `sourcePath`, and a width and height of 16. Files whose name is already registered are skipped. Subfolders are not scanned. A folder outside the module directory is rejected with the notification *Image Import Failed: "The image file is outside of the module directory … Cannot import files."* | no |
| `Ignore Inherent Feature Support` | a widget feature (`ViewWidgetFeature`, e.g. the text feature of a label) | the feature is inherently supported by the widget type and not yet ignored | Sets `ignoreInherentSupport = true`. The computed `inherentSupport` then becomes `false`, and `supported` is no longer forced to `true`. The change is one-way: no intention reverts it. | no |
| `Move To <registry name>` / `Move To <NewRegistry>` | a **dependency** defined inline in a ViewModel (`StandardDependency`) | the dependency is not already inside a **dependency registry** | A parameterized intention that offers one entry per registry in the same model and one entry for a new registry. It moves the dependency to the end of the chosen registry and leaves a `ref <name>` (`DependencyRef`) in its place. The new-registry entry first creates a root named `NewRegistry`. The registry editor then opens with the moved dependency selected. See [Dependencies and View Callbacks](Dependencies-and-View-Callbacks). | yes |
| `Open in Browser` | **trace id** (`TraceabilityLink`) | the computed requirement URL is not empty. This needs a project config URL pattern and a requirement ID. | Opens the URL in the system browser. See [Traceability Links](Traceability-Links). | no |
| `Add Custom Operation Name` / `Remove Custom Operation Name` | widget commands (`ICanHaveCustomOperationName`: click, check, fill text, select entry and select row commands) | always | Attaches or removes `@customOperationName` (`CustomOperationNameBinding`). | no |
| `Add Custom Property Name` / `Remove Custom Property Name` | widget features (`ICanHaveCustomPropertyName`, e.g. text, enabled, visibility and checked features) | always | Attaches or removes `@customPropertyName` (`CustomPropertyNameBinding`). | yes |

### 2.2 Types and name bindings (`de.vimotest.types.intentions`)

| Menu text | Offered on | Condition | What it does | Child nodes |
|---|---|---|---|---|
| `Wrap list<>` / `Unwrap list<>` | any field type (`IViMoFieldType`: `bool`, `int`, `string`, `enum …`, `record …`, `list<>`, `set<>`, `map<,>`, `optional<>` …) | always | Wraps the type in `list<…>` or, on a `list<>`, replaces it with its element type. | no |
| `Wrap optional<>` / `Unwrap optional<>` | any field type | always | The same with `optional<…>`. | no |
| `Add <name>` / `Remove <name>` | nodes that can carry a custom type name (`ICanHaveCustomTypeName`) | `isCustomTypeNameSupported()`. For the commands section this requires a separate controller. For a command it requires generated parameter objects and at least one parameter. | Attaches or removes `@customTypeName` (`CustomTypeNameBinding`). `<name>` is the node's display name for the binding, otherwise `Custom Type Name`. On a command with parameters the entry reads `Add Custom ParameterObject Type Name`. | no |
| `Add Custom File Name` / `Remove Custom File Name` | nodes that can carry a custom file name (`ICanHaveCustomFileName`) | `isCustomFileNameSupported()`, with the same restrictions as above | Attaches or removes `@customFileName` (`CustomFileNameBinding`). | no |

Wrapping a collection into another collection is possible, but the result is rejected by the nesting rule in [section 5.2](#52-types). The bindings themselves are explained in [Name Bindings](Name-Bindings).

### 2.3 Test suites and scenarios (`de.vimotest.viewmodel.testing.intentions`)

| Menu text | Offered on | Condition | What it does | Child nodes |
|---|---|---|---|---|
| `Create test for view model <ViewModel>` | **ViewModel** | always | Adds a new **feature test suite** root named `<ViewModel name>Tests` that targets the ViewModel, and opens it. The virtual package is chosen in this order: (1) the package of the last test suite already linked to the ViewModel; (2) the first package in the model that matches `<vm package>.?tests?` (case-insensitive), e.g. `bindings.tests`; (3) the ViewModel's own package. | no |
| `Add Further Test Suite` | **feature test suite** (`ViewModelFeatureTestSuite`) | always | Adds a sibling suite root with the same target ViewModel, virtual package and namespace, named `<ViewModel name> Tests` (with a space), and opens it. | no |
| `Split into New Test Suite` | **test scenario** (`ViewModelTestScenario`) | always | Creates a suite named after the scenario, with the same target ViewModel, package and namespace, moves the scenario into it and opens it. | no |
| `Move to Suite: <suite>` | **test scenario** | another suite tests the same ViewModel (one entry per suite) | Moves the scenario to the end of that suite. | no |
| `Add Further When/Then Part` | a When/Then block (`ComposedWhenThenParts`) | always | Inserts an empty When/Then part after the current one. Each part becomes its own test case ([Test Scenario DSL](ViewModel-Test-Scenario-DSL)). | yes |
| `Add Explicit Context Name` | any Given context (`ITestScenarioContext`) | the context has no name | Sets the name to `name`, so the context is rendered as `name = …`. Rename it afterwards. See [Test Contexts (Given)](Test-Contexts-Given). | yes |

### 2.4 Data tables (Given data tables and example tables)

| Menu text | Offered on | Condition | What it does | Child nodes |
|---|---|---|---|---|
| `Add Data Table` / `Remove Data Table` | **test scenario** | always | Adds an empty **data table** (`ScenarioDataTable`, the *Example Values* table) or deletes the existing one. See [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios). | no |
| `Add {{example placeholder}} to Value of <property>` / `Remove …` | any node | the node is inside a scenario that has a data table, **and** the caret is on a property cell, e.g. the text of a string literal or of an expected label text | Attaches or removes a **scenario example value placeholder** (`ScenarioExamplePlaceholderAttribute`) on that property. After it is added, the caret moves into the placeholder so that you can pick the column header. | no |
| `Clone Row` | a row (`DataTableRow`) | the row is a data row of a **data table context** (`DataTableContext`) | Inserts a copy of the row after it. | yes |
| `Delete Row` | a row | as above, and at least one other data row exists | Deletes the row. | yes |
| `Delete Column '<header>'` / `Delete <n> Columns` | any data table (`IDataTable`: Given data table context and scenario example table) | one or more cells are selected | Deletes every cell at the selected column positions, in the header row and in all data rows. | yes |

The intentions `Clone Row` and `Delete Row` check for the `rows` link of `DataTableContext`. They are therefore **not** offered in a scenario's *Example Values* table, where the rows live in `ScenarioDataTable.rows`. In the sandbox suite `DataTableContext_ViewTests` a data row offers `Clone Row`; the rows of `DataDrivenTests` offer neither entry. In example tables, add and remove rows with the ordinary editor actions (Enter, Delete).

### 2.5 Table check rows and cells

| Menu text | Offered on | Condition | What it does | Child nodes |
|---|---|---|---|---|
| `Duplicate Row` | **row check** of a table view (`TableCheckRow`) | always | Inserts a copy after the row and selects it. | yes |
| `Delete Row` | table row check | always | Deletes the row. | yes |
| `Move Row up` / `Move Row down` | table row check | a previous / next row exists | Swaps the row with its neighbour. Row indices (`indexRowHandle`) are computed from the position, so they follow the move. | yes |
| `Ignore Check For '<widget>'` / `Activate Check For '<widget>'` | **cell check** (`WidgetCellCheck`) | always | Toggles `ignoreCellCheck`. An ignored cell is drawn as `.`, and no assertion is generated for it. | yes |
| `Ignore Checks For column '<header>'` / `Activate Checks For column '<header>'` | **column check info** (`ColumnCheckInfo`, the column header of a rows check) | always | Toggles `ignoreChecksOnColumn` for the whole column. | no |

The four row intentions are registered on `TableCheckRow` only. `TableCheckRow` has no sub-concepts, so list view and tree view row checks (`ListCheckRow`, `TreeCheckRow`) do not get them. See [Row and Tree Widgets](Row-and-Tree-Widgets) and [Test Assertions (Then)](Test-Assertions-Then).

### 2.6 Values in actions and assertions

| Menu text | Offered on | Condition | What it does | Child nodes |
|---|---|---|---|---|
| `Convert to Empty Sequence` | **sequence values** (`SequenceValuesExpression`, e.g. `["A", "B"]`) | always | Replaces the node with an **empty sequence** (`EmptySequenceExpression`). The listed values are discarded. | no |
| `Convert to Sequence Values` | **empty sequence** | always | Replaces it with an empty **sequence values** node. | no |

## 3. Refactorings and IDE actions

| Action | Where | What it does | Limits |
|---|---|---|---|
| **Delete Widget** (`DeleteWidgetAction`, refactoring `de.vimotest.viewmodel.testing.refactorings.DeleteWidget`) | Context menu → **Refactor**. The group `ViMoTestTestingActionGroup` is inserted into MPS's `NodeRefactoring_ActionGroup`. The entry reads `Delete Widget '<alias> <name>'` for one widget and `Delete <n> Widgets` for several. | Collects all usages of the selected widgets with the standard *Node Usages* finder and shows them as affected nodes. In every editable model that uses a widget it then removes the following: the **assert** on the widget (`ViewWidgetAssertion`), together with its enclosing Then step (`ThenDescriptionWithAssert`); for a table or tree column, the column check info, every cell check of that column in the rows check, and the matching `TableColumnCheck` / `TreeColumnCheck`. Finally it deletes the widgets. | Works only on `ViewWidget` nodes. It is disabled in read-only models, and usages in read-only models are left untouched. Other usages, such as command actions in When steps, are not cleaned up and become unresolved references that the checker reports. The refactoring descriptor's internal display name is "Delete Column", but the menu entry shows the action text above. |
| **Analyse ViewModel Coverage** | Node context menu (`NodeActions_ActionGroup`), from `de.vimotest.coverage` | Computes the coverage of a ViewModel by its tests. | See [Coverage Analysis](Coverage-Analysis). |
| **Generate Widgets** | Model context menu in the Project view, at the *Make* position (group `ViMoTestActions`, from the plugin solution `de.vimotest.plugin`) | Generates concepts, editor components, behaviors, constraints and substitute menus in the ViewModel and testing languages from the widget catalog. | Enabled only on the catalog model `de.vimotest.widgetdsl.widgets`. For language developers, see [Widget Meta-DSL](Widget-Meta-DSL#4-generate-widgets-from-definition-to-language). |
| **Check Widgets** | Same group as Generate Widgets | Reports where the ViewModel and testing languages no longer match the widget catalog. | Enabled only on the catalog model. See [Widget Meta-DSL](Widget-Meta-DSL#5-check-widgets) and [Language Tests and Widget Checker](Language-Tests-and-Widget-Checker#widget-checker). |

The languages define no keyboard shortcuts of their own (apart from Space on check box cells), no custom find-usages finders and no copy/paste handlers.

## 4. Completion menus and smart defaults

| Situation (Ctrl+Space at …) | What the menu offers | Extra behaviour |
|---|---|---|
| a Then step: **assert** (`ViewWidgetAssertion`) | Each named widget of the tested ViewModel's state section, listed by widget name, except widgets already asserted in the same When/Then part. | Picking a widget immediately creates the matching widget check, e.g. `TableViewCheck` for a table view, and initializes it (`onReferenceSet` → `initializedByEditor()`). |
| a When step: widget command action | One entry `<command alias> <widget name>` per widget command of a top-level widget. | Sets the widget reference. A check or uncheck command only accepts check boxes whose *checked* feature is supported. |
| a When step: **row action** (`RowBasedViewWidgetCommandAction`) | One entry `<table>→<column header> <command alias> <widget name>` per command of a column widget. | Creates the nested command action and fills in both the table and the column widget. |
| a When step: **call command** | The parameterized commands of the tested ViewModel. | Enum-symbol arguments complete to the symbols of the enums used by that command's parameters. |
| a Given step: **dependency stub** | Offered only if a dependency of the tested ViewModel has an operation with a result. | Its operation reference lists only operations that have results. |
| a check value inside a widget check (e.g. `TextBoxCheck`) | The check values of that widget type. A value type that is already present in the check is not offered again. Values for features the widget does not support are excluded (see [5.3](#53-tests)). | |
| a **{field}** pattern (`FieldPattern`) or **field assertion** | The fields in scope, minus fields already used in the same record pattern or row check. | Picking a field creates the expected pattern for its type ([section 7](#7-type-inference-and-expected-values)). |
| a Given / When / Then slot | You can type a context, action or assertion directly. The menu wraps it into the step node (`GivenDescriptionWithContext`, `WhenDescriptionWithAction`, `ThenDescriptionWithAssert`). | |
| a row-handle value | String row handles: the valid string handles of the widget. Index row handles: the valid row indices. | |
| a single-line text (`SingleOrMultiLineString`) | The typed text, plus every distinct non-blank single-line value already used by the same kind of node in the same root. | Lets you reuse expected or default texts quickly. |
| a `ref` in a dependency section | The dependencies of all dependency registries and the other ViewModels in this model and its imported models. | |
| changing a widget's type (substitution) | All widget types. | The widget node factory copies the name of the replaced widget to the new widget. |

Other values are computed for you:

- A ViewModel's **name** is derived from `baseName`. `Login`, `LoginView` and `LoginViewModel` all become `LoginViewModel`.
- A view callback dependency is named after its ViewModel, e.g. `LoginView`.
- A widget command is named `<widget> <operation>`.
- An operation result is always named `_operationResult`.
- A context reference shows the name of the referenced context.
- Row checks number themselves by position.
- A **verify called** assertion at a specific index forces both counts to 1.
- A **trace id** computes its URL from the project config.

Toggling *multi-line* on a text converts the existing value between a single line and multi-line text and keeps the content.

## 5. What you can put where

These constraints restrict both the completion menu and what the checker accepts.

### 5.1 ViewModel

| Element | Rule |
|---|---|
| Widgets | Only inside a ViewModel's widgets (state) section, at any depth, e.g. as column widgets. A **radio button** may only be placed inside a **radio button group**. A table column widget may not be a top-level widget. A column definition cannot hold a table, tree or list widget. |
| Combo box with fixed choices (`isFixedEnumeration`) | The text feature must be unsupported, and no fill-text command can be added. |
| Command parameters | A command's contents accept only parameters (and the empty placeholder). Commands cannot have a result. Parameters and results are allowed only inside operations. New commands default to **generic command** (`GenericViewModelCommand`). |
| View callback dependency | At most one per dependency section. |
| Default selected entry | Only the entries of the owning choice widget. |
| Image references | Inside a closed image set's scope, only that set's images. Otherwise all images in this model and its imported models. |
| Multi-line strings | Multi-line text only when *multi-line* is on. Multi-line is not allowed where the feature cannot be multi-line. Text elements are restricted to plain words. |

### 5.2 Types

| Element | Rule |
|---|---|
| Names (`IValidViMoIdentifier`) | Must not be empty and may contain only letters, digits, `_` and spaces, with no leading or trailing space. Spaces are converted by the generators. |
| Collection nesting | The element, key or value type of `list<>`, `set<>` and `map<,>` must not be another collection. `optional<>` is not a collection. |
| Record type contents | Fields only. A record's *toString field* lists only its `string` fields. |
| `@customTypeName` / `@customFileName` | Only where the node supports them (see [2.2](#22-types-and-name-bindings-devimotesttypesintentions)). |

### 5.3 Tests

| Element | Rule / completion scope |
|---|---|
| Widget checks | Each check concept is only allowed for its widget type, e.g. a `TextBoxCheck` only for a text box. A radio button check is also allowed inside a radio button group check. |
| Check values | Only values for features the widget supports. A combo box with fixed choices cannot have an **entries** check. Multiple row handles in a selected-rows check or a select-row action require multi-selection. |
| Widgets, commands, parameterized commands | Resolved against the suite's target ViewModel. |
| Dependencies and dependency operations (call, verify, stub) | The dependencies listed in the target ViewModel's dependency section, then the operations of the chosen dependency. |
| Arguments and expected values in actions and verify assertions | Only literals, sequence values, empty sequences and enum symbols. |
| Patterns | See [section 7](#7-type-inference-and-expected-values). A `{list}` cannot directly contain a `{field}`. |
| Context reference (`ref`) | Named contexts of suites in the same model that test the same ViewModel, excluding other references. |
| Example placeholder column | The header cells of the enclosing scenario's data table. |
| Verify-call counts | `at least` and `at most` must be at least 0. Without a range, `at most` follows `at least`. In range mode, `at most` smaller than `at least` is accepted, so the assertion can never pass. |
| Selected choice | Writing a name looks up the matching entry, and the entry reference keeps the displayed name in sync. |

## 6. Model checks and quick fixes

Every quick fix below is declared *apply immediately*. MPS executes it automatically during on-the-fly analysis in an open editor, so many inconsistencies are repaired as soon as they appear. The quick fixes have no custom menu text. The message column shows the text exactly as reported; `<…>` is filled in.

### 6.1 ViewModel and types

| Message | Severity | Triggered when | Quick fix |
|---|---|---|---|
| `ViewModel names must be unique` | error | Two ViewModels in one model have the same fully qualified name. | – |
| `Command names must be unique` | error | Two generic commands in one ViewModel have the same name. | – |
| `Duplicate name '<name>'` | error | Two dependency definitions with the same name and namespace exist in this model or its imported models, or two operations of one dependency share a name. | – |
| `Name should not end with '<Suffix>' inherently defined by the widget type` | warning | A widget name repeats its type, e.g. a button named `SaveButton`. The suffix is the camel-cased concept alias. | – |
| `Command <CommandConcept> needs supported feature: <FeatureConcept>` | error | A widget command operates on a feature that is switched off, e.g. a fill-text command without a supported text feature. | – |
| `Can only define custom EnumToString operation info, if isFixedEnumeration is set` | error | A radio button group without fixed choices defines enum-to-string info. | – |
| `string should define multiLineText` / `string should not define singleLineValue` | error | A multi-line text is inconsistent. | – |
| `Richtext is not supported` | warning | A text word is bold, italic, underlined or has a URL. | Clears the formatting. |
| `customPropertyBinding must have custom field or getter name` | error | `@customPropertyName` is empty. | – |
| `Only one GenerationConfig is supported per model` | error | A model holds two or more **generation config** / config reference roots. See [Generation Config](Generation-Config). | – |
| `Duplicate name` | error | Two fields of a record (or other struct members) share a name. | – |

### 6.2 Tests

| Message | Severity | Triggered when | Quick fix (applied automatically) |
|---|---|---|---|
| `Test Scenario names must be unique` | error | Two scenarios in one model have the same fully qualified name. | – |
| `TestContext names have to be unique inside scenario: <name>` | warning | Two named contexts in a scenario share a name. Empty contexts and context references are ignored. | – |
| `Action should have <n> parameters` | error | A **call command** or **call dependency operation** has fewer or more arguments than the operation has parameters. | When arguments are missing, it adds a default argument per missing parameter: a string literal for `string`, sequence values for collections, an enum symbol for enums, and an empty slot otherwise. Surplus arguments are only reported. |
| `Passed expression at <i> is not compatible with <TypeConcept>` | error | The type of an argument does not match its parameter (see [section 7](#7-type-inference-and-expected-values)). | – |
| `Action should have <n> parameters` | error | A **verify called** assertion has fewer or more argument expectations than the operation has parameters. | Adds a **verify argument** for each missing parameter. |
| `Actual Parameter Must Reference Index <i> (current: <j>)` | error | A verify argument is bound to the wrong parameter. | Re-binds it to the parameter at its own position. |
| `You can only use one <check value alias> per check` | error | The same check value appears twice in a widget check, unless that value kind allows repetition. | – |
| `Should check multiline text` / `Should check singleline text` (and `… tooltip`) | error | The expected text does not match whether the feature is multi-line. | – |
| `Cannot check entries when choices are fix` | error | An **entries** check is used on a combo box with fixed choices. | Removes the entries check. |
| `You cannot expect an selected entry and a freetext value.` | error | A **selected choice** check has both an entry and a free text. | – |
| `RadioButtonChecks size does not match radio button count: <n>` | error | A radio button group check is out of sync with the widget. | Adjusts the sub-checks. |
| `Row defines <n> values` | error | A data table row has a different number of cells than the header row. | Adds a missing trailing cell or removes the last surplus cell. |
| `Check Row defines String Row Handle, but has implicit one (kind <kind>)` | warning | A row check sets a string handle, but the widget's row-handle kind is implicit. | Clears the string handle. |
| `Should define Field Assertion for <field>` | warning | A row-based widget has an additional field with a presentation, and the row check does not assert it. | Adds a field assertion for that field. |
| `Cell Checks have to match Size of Columns: <n> != expected <m>` / `Cell must check widget <Widget> of column <header>` | error | A table, tree or list row check does not match the widget's columns. | Adds cell checks for missing columns or removes surplus cell checks. |
| `Column Check Infos have to match Size of Columns: <n> != expected <m>` / `Column Check Info must check Column <header>` | error | The column header infos of a rows check do not match the widget's columns. | Synchronises the column check infos. |

Because these fixes run automatically, editing a ViewModel usually updates the open tests by itself. For example, adding a column to a table view makes the open row checks gain a cell check and a column check info.

## 7. Type inference and expected values

The type system is small and works mostly in the background:

- **ViMoTest types map to ALFI types.** `bool`, `int` and `string` have the ALFI primitive types `Boolean`, `Integer` and `String`. An enum or record type is its own type. A type reference has the type of its target. `optional<T>` has the type of `T`. Details are on [Type System](Type-System).
- **Command and dependency arguments are checked positionally.** For **call command** and **call dependency operation**, the *i*-th argument must be comparable to the declared type of the *i*-th parameter. If it is not, you get `Passed expression at <i> is not compatible with <TypeConcept>`. The argument count is checked separately (section 6.2).
- **Expected patterns follow the field type.** When you pick the field of a **{field}** pattern, the editor creates the matching expected pattern:

  | Field type | Created pattern | Allowed patterns |
  |---|---|---|
  | `bool` | **{literal}** with a boolean literal | `{literal}` only |
  | `int` | **{literal}** with a decimal literal | `{literal}` only |
  | `string` | **{literal}** with a string literal | `{literal}` only |
  | `list<>` / `set<>` / `map<,>` | **{list}** | `{list}` only |
  | `record …` | **{record}** | `{record}` only |
  | `optional<T>` | the pattern for `T` | – |

  Inside a **{list}** under a field, the item patterns are restricted by the list's element type in the same way. Inside a **{record}**, the field completion lists only the record's fields. See [Pattern Language](Pattern-Language).
- **Widget checks follow the widget.** The check concept and its allowed check values are derived from the asserted widget and its supported features ([5.3](#53-tests)). They are not inferred by the type system.
- **Data-table cells are plain text.** Cells (`StringValue`) are not typed. A value reaches a typed property only through an example placeholder, and the substitution happens at generation time ([Data-Driven Test Scenarios](Data-Driven-Test-Scenarios)).

## 8. Automatic migrations

MPS offers these scripts in its migration assistant when a project uses an older language version.

| Language (version) | Script | Effect |
|---|---|---|
| `de.vimotest.viewmodel` 0 → 1 | `ViewModel_Migrate_baseName` | Moves a ViewModel's stored `name` into `baseName` when `baseName` is empty. The name has been computed from `baseName` since then. |
| `de.vimotest.viewmodel` 1 → 2 | `ParametrizedCommand_Migrate_Parameter` | Turns command parameters stored as fields into operation parameters (`OperationParameter`) and keeps the name, type, multiplicity, documentation and `forceOptional`. |
| `de.vimotest.viewmodel.testing` 0 → 1 | `TableTreeViewWidget_ColumnDefinition_migrateTo_TableTreeColumnWidget` | Converts legacy table and tree column definitions into column widgets, re-targets column check infos and adds missing column checks. |

## 9. Worked examples

The "after" states below show what each intention produces.

### 9.1 Ignore one cell of a table check

*Sandbox root `TableViews_ViewTest`, scenario `My Scenario`.* Before (checkbox and image cells are shown as `⟦n⟧`):

```
then MyElements   Include  Name Description InfoIcon    ⟶ has 2 rows, selected row index 1, is visible, is enabled
                   »  ⟦1⟧   A    B          ⟦2⟧
                   »  ⟦3⟧   C    D          ⟦4⟧
```

With the caret on the `A` cell, Alt+Enter offers `Ignore Check For 'Name'`, `Duplicate Row`, `Delete Row` and `Move Row down`. Choosing `Ignore Check For 'Name'` sets `ignoreCellCheck` on that cell check, and the cell is drawn as `.`. The sibling scenario `Table Ignore Columns` shows the result of both ignore intentions. There, `Include` and `Description` are ignored columns and single cells are ignored:

```
then MyElements    Include Name Des..ion InfoIcon  ⟶ has 2 rows
                   »  .  A    .     .
                   »  .  .    .     ⟦5⟧
```

### 9.2 Move an inline dependency into a registry

*Sandbox root `SimpleDependency_ViewModel`.* Before:

```
dependencies
  dependency MessageBus {
    operation OnMessage (
      int messageId,
      list<string> names )
    operation Foo ( bool bar ) → bool
  }
  ref Logger
```

On `MessageBus`, Alt+Enter lists `Move To <NewRegistry>` and `Move To SimpleDependencies`, together with `Add Custom File Name` and `Add Custom Type Name`. After `Move To SimpleDependencies`, the ViewModel holds only references:

```
dependencies
  ref MessageBus
  ref Logger
```

The full `dependency MessageBus { … }` block is appended to the registry `SimpleDependencies` after `dependency Logger { … }`, and that registry opens with `MessageBus` selected.

### 9.3 Name an implicit Given context

*Sandbox root `DataTableContext_ViewTests_Naming`, scenario `DataTable Context (implicit name)`.* Before:

```
given  id name   |
       0  A
```

`Add Explicit Context Name` sets the name to `name`. The context is then rendered like its named siblings (`given data =  id name |`):

```
given name =  id name   |
              0  A
```

The same scenario also offers `Move to Suite: DataTableContext_ViewTests`, because that suite tests the same ViewModel, along with `Split into New Test Suite` and `Add Data Table`.

### 9.4 Turn a field into a list

*Sandbox root `MyAdditions`.* Before:

```
record type MyAdditions {
  bool MyFlag
  string MyName (presentation field)
  list<string> Infos
}
```

On the type `bool`, Alt+Enter offers `Wrap list<>` and `Wrap optional<>`. After `Wrap list<>` the field reads `list<bool> MyFlag`. On `list<string>`, the menu shows `Unwrap list<>`, which turns the field back into `string Infos`.

### 9.5 Start a test suite for a ViewModel

*Sandbox root `NameBinding_ViewModel`* (virtual package `bindings`, no linked tests yet). Alt+Enter on the ViewModel shows `Create test for view model NameBinding_ViewModel`. No suite is linked yet, and no virtual package matches `bindings.?tests?`. The intention therefore creates the root `NameBinding_ViewModelTests` in package `bindings`, targeting `NameBinding_ViewModel`, and opens it. Its header reads `feature test suite NameBinding_ViewModelTests for viewmodel NameBinding_ViewModel`. After that, the ViewModel header shows the link, as in `viewmodel Buttons_ViewModel with test Buttons_ViewTests`.

On the same ViewModel, the label's text feature (inherently supported) offers `Ignore Inherent Feature Support` and `Remove Custom Property Name`. The `click command Ok` offers `Remove Custom Operation Name`, because it carries `@customOperationName 'OkClicked'`.

## See also

- [ViewModel Description DSL](ViewModel-Description-DSL), [Widgets and Sub-Components](Widgets-and-Sub-Components), [Row and Tree Widgets](Row-and-Tree-Widgets)
- [Test Scenario DSL](ViewModel-Test-Scenario-DSL), [Test Contexts (Given)](Test-Contexts-Given), [Test Actions (When)](Test-Actions-When), [Test Assertions (Then)](Test-Assertions-Then), [Pattern Language](Pattern-Language), [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios)
- [Type System](Type-System), [Name Bindings](Name-Bindings), [Dependencies and View Callbacks](Dependencies-and-View-Callbacks), [Traceability Links](Traceability-Links)
- [Coverage Analysis](Coverage-Analysis), [Architecture and Generation Pipeline](Architecture-and-Generation-Pipeline)
