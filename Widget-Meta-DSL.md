# Widget Meta-DSL

The Widget Meta-DSL (`de.vimotest.widgetdsl`) is a small language for language developers. It declares ViMoTest's widget vocabulary abstractly: which **features** (state such as *checked* or *enabled*), which **commands** (user interactions such as *click*) and which **widgets** and **sub-components** exist and how they combine. The plugin action **Generate Widgets** turns these definitions into concept declarations, editor components, behaviors, constraints and substitute menus in the ViewModel and testing languages. **Check Widgets** then verifies that the hand-maintained languages still match the definitions. This page explains the language, the standard catalog and the generation pipeline. It also shows which parts are generated and which you must write by hand.

**Contents**

- [1. Moving parts](#1-moving-parts)
- [2. The language `de.vimotest.widgetdsl`](#2-the-language-devimotestwidgetdsl)
- [3. The standard catalog](#3-the-standard-catalog)
- [4. Generate Widgets: from definition to language](#4-generate-widgets-from-definition-to-language)
- [5. Check Widgets](#5-check-widgets)
- [6. Generated vs. manual](#6-generated-vs-manual)
- [7. Walkthroughs](#7-walkthroughs)
- [8. Limitations and pitfalls](#8-limitations-and-pitfalls)
- [9. What the standard widgets have beyond the Meta-DSL](#9-what-the-standard-widgets-have-beyond-the-meta-dsl)
- [See also](#see-also)

## 1. Moving parts

| Module | Kind | Role in the pipeline |
|---|---|---|
| `de.vimotest.widgetdsl` | Language | The Meta-DSL: 6 concepts, editors, one behavior, one constraint. It has no generator templates (its `main` mapping configuration is empty) and an empty typesystem. |
| `de.vimotest.widgetdsl.widgets` | Solution (stored under `languages/`) | The standard catalog. Its single model `de.vimotest.widgetdsl.widgets` has `doNotGenerate = true`. It is input for the plugin, not for the MPS generator. |
| `de.vimotest.plugin` | Solution, model `de.vimotest.plugin.plugin` | The two IDE actions and the six *meta-node generators* plus the `WidgetChecker` (virtual folder `generator`). |
| `de.vimotest.viewmodel`, `de.vimotest.viewmodel.testing` | Languages | Targets. The plugin writes roots into their `structure`, `editor`, `constraints` and `behavior` models. |
| `de.vimotest.mpswidgets` | Language | Not part of the pipeline. Hand-written editors use its `checkbox` cell model (`CellModel_CheckBox`). Its generator only reduces that cell model to an `EditorCell_CheckBox`. See [API Reference: Widgets](API-Reference-Widgets#4-devimotestmpswidgets--runtime-reference). |

The Swing cells used by widget editors (checkbox, radio button, combo box, custom table) live in the runtime solution `de.vimotest.mpswidgets.runtime`.

```mermaid
flowchart LR
    CAT["Catalog model<br/>de.vimotest.widgetdsl.widgets<br/>(widget / feature / command roots)"]
    GEN["Generate Widgets<br/>(6 meta-node generators)"]
    CHK["Check Widgets<br/>(WidgetChecker)"]
    VM["de.vimotest.viewmodel<br/>structure · editor · behavior"]
    VMT["de.vimotest.viewmodel.testing<br/>structure · editor · constraints · behavior"]
    MAN["Hand-written parts<br/>(editors, behavior bodies, extra links,<br/>generator templates, coverage)"]
    CAT --> GEN
    GEN -->|"creates missing roots"| VM
    GEN -->|"creates missing roots"| VMT
    MAN --> VM
    MAN --> VMT
    CAT --> CHK
    VM --> CHK
    VMT --> CHK
```

## 2. The language `de.vimotest.widgetdsl`

All six concepts extend `BaseConcept`. The three root concepts implement `INamedConcept`. Virtual packages: `widgets`, `features`, `commands`.

### 2.1 Command Definition

A **command** (`CommandDefinition`, rootable) declares a user interaction that a widget can support and a test can trigger.

| Member | Type | Meaning |
|---|---|---|
| `name` | string | PascalCase name. It becomes the prefix of the generated concepts (`<name>Command`, `<name>CommandAction`). |
| `shortName` | string | Becomes the concept alias of both generated concepts, so it is the keyword the user types (`fill text`, `select row`). |

Editor rendering (catalog root `FillText`):

```
command FillText
  short name fill text
```

### 2.2 Widget Feature Definition

A **feature** (`WidgetFeatureDefinition`, rootable) declares one observable property of a widget: its text, whether it is enabled, its selected row, and so on. In a ViewModel a feature can be marked as supported, and tests can assert on it.

| Member | Type | Meaning |
|---|---|---|
| `name` | string | Prefix of `<name>Feature` and `<name>CheckValue`. The widget's child link is `<decapitalized name>Feature` (e.g. `checkedFeature`). |
| `shortName` | string | Alias of `<name>Feature` and `<name>CheckValue`. Also the tooltip text `supports <shortName>` on the feature badge. |
| `tooltipMnemonic` | string | The 1–2 character badge shown under a widget in the ViewModel editor when the feature is supported (`C`, `T`, `tc`). |
| `tooltipMnemonicColor` | `_Colors_Enum` (default `none`) | The badge background. The plugin picks the foreground: `white` for `black`, `darkBlue`, `darkGray`, `darkGreen` and `darkMagenta`, `black` for every other value. |
| `defaultSupported` | boolean | Shown in the editor, but none of the generators or the checker reads it. All standard features leave it `false`. |

Editor rendering (catalog root `Checked`; the color cell shows the light/dark theme values of the chosen color):

```
feature Checked
  default supported false
  short name is checked
  mnemonic C with color light: light blue    | dark: lupine blue (#A2B8D0 / #6897BA)
```

### 2.3 Widget Definition

A **widget** (`WidgetDefinition`, rootable) declares a widget type and lists the features and commands it supports.

| Member | Type | Meaning |
|---|---|---|
| `name` | string | Prefix of all widget roots (`<name>Widget`, `<name>Check`, `I<name>CheckValue`, ...). |
| `shortName` | string | Alias of `<name>Widget`. The check concept gets the alias `check <shortName>`. |
| `package` | string | Virtual package for the generated ViewModel roots. Test roots use `test.assert.<package>`. The constructor initializes it to `widgets`. |
| `features` | `WidgetFeatureDefinitionRef` [0..*] | Supported features (see below). |
| `commands` | `CommandDefinitionRef` [0..*] | Supported commands (see below). |
| `subComponents` | `WidgetSubComponentDefinition` [0..*] | Nested widget types (columns, radio buttons). |

The behavior method `isSubComponent()` returns `true` for sub-component definitions. The checker uses it to decide the required base concept.

A **feature ref** (`WidgetFeatureDefinitionRef`, `-> <feature>`) points to a feature (`widgetFeature` [1]). Its `inherentFeature` flag (Inspector: `inherent feature:`; shown as gray `(inherent)` after the name) marks a feature that the widget always has, such as `Checked` for a checkbox. Two things are generated from the flag:

- an `if (feature == this.<x>Feature) { return true; }` line in the widget's `hasFeatureInherentSupport()`
- a `this.checks.add new(<X>CheckValue)` line in the check concept's constructor, so a new `check checkbox` starts with an *is checked* expectation

A **command ref** (`CommandDefinitionRef`, `-> <command>`) points to a command (`command` [1]) and has two optional feature references:

- `operatesOnFeature` [0..1], rendered inline as `operates on feature <F>`: the feature that the command changes. It controls three generated pieces. The case in `<Command>Command_Behavior.getFeatureToOperateOn()`, the `supported` guard in `<Command>CommandAction_Behavior.canReferenceWidget()`, and through the first one the ViewModel checking rule *"Command X needs supported feature: Y"* (`check_ViewWidgetCommand`).
- `canExecuteByFeature` [0..1], rendered on the next line as `can execute by feature: <F>`: the feature that makes the command executable. All standard commands name `Enabled`. This is documentation only; no generator or checker reads it.

The constraint `CommandDefinitionRef_Constraints` scopes both references to the features listed in the same widget's `features`. You can therefore only point to a feature the widget declares.

Editor rendering (catalog root `ComboBox`):

```
widget ComboBox
  short name: combobox
  package: widgets.choices
  features:
  -> ComboBoxEntries (inherent)
  -> SelectedEntry (inherent)
  -> Text
  -> Visibility
  -> Enabled
  commands:
  -> SelectEntry operates on feature SelectedEntry
    can execute by feature: Enabled
  -> FillText operates on feature Text
    can execute by feature: Enabled
  sub components:
    << ... >>
```

### 2.4 Widget Sub-Component Definition

A **sub-component** (`WidgetSubComponentDefinition`, alias `sub component`) extends `WidgetDefinition` and is contained only in a widget's `subComponents`. It has one extra property, `isMany` (Inspector `isMany:`; rendered as a trailing `[*]`). It tells the checker whether the parent concept links to one instance (`<sub>Widget` / `<sub>Check`) or to many (pluralized: `tableColumnWidgets`, `tableColumnChecks`).

The `short name:` line is editable, but the `package:` line is shown only on root widgets. A sub-component therefore keeps the constructor default `widgets`. Editor rendering (inside catalog root `TableView`):

```
  sub components:
    sub component TableColumn
  short name: table column
  features:
  -> Text
  -> Visibility
  -> Enabled
  commands:
  << ... >>[*]
```

## 3. The standard catalog

The model `de.vimotest.widgetdsl.widgets` holds 29 roots: 13 features, 6 commands and 10 widgets with 3 sub-components. The plugin refers to the model by a fixed model reference. It is the only catalog the actions process, and they are enabled only on this model. The lookup tables with every value are in [API Reference: Widgets, §3](API-Reference-Widgets#3-standard-widget-catalog-devimotestwidgetdslwidgets). Below is the catalog as the editor renders it.

All 13 features have the layout shown in [§2.2](#22-widget-feature-definition); their values are listed in the API reference.

Commands:

```
command Check
  short name check
command Click
  short name click
command FillText
  short name fill text
command Load
  short name load view
command SelectRow
  short name select row
command SelectEntry
  short name select entry
```

`Load` is not referenced by any widget. It stands for the ViewModel-level Load command, the concept `LoadCommand` (alias `load view model`). Its short name `load view` became the alias of the deprecated test action `LoadCommandAction`; see [§9](#9-what-the-standard-widgets-have-beyond-the-meta-dsl).

Widgets, verbatim (`<< ... >>` is an empty collection; `[*]` after a sub-component marks `isMany = true`):

```
widget CheckBox
  short name: checkbox
  package: widgets.checkbox
  features:
  -> Checked (inherent)
  -> Text
  -> Visibility
  -> Enabled
  commands:
  -> Check operates on feature Checked
    can execute by feature: Enabled
  sub components:
    << ... >>

widget Label
  short name: label
  package: widgets.standard
  features:
  -> Text (inherent)
  -> Enabled
  -> Visibility
  -> ToolTip
  -> TextColor
  commands:
  << ... >>
  sub components:
    << ... >>

widget TextBox
  short name: textbox
  package: widgets.standard
  features:
  -> Text (inherent)
  -> Visibility
  -> Enabled
  commands:
  -> FillText operates on feature Text
    can execute by feature: Enabled
  sub components:
    << ... >>

widget Button
  short name: button
  package: widgets.standard
  features:
  -> Text
  -> Enabled
  -> Visibility
  commands:
  -> Click
    can execute by feature: Enabled
  sub components:
    << ... >>

widget Image
  short name: image
  package: widgets.image
  features:
  -> ImageSource (inherent)
  -> Enabled
  -> Visibility
  commands:
  << ... >>
  sub components:
    << ... >>

widget ComboBox
  short name: combobox
  package: widgets.choices
  features:
  -> ComboBoxEntries (inherent)
  -> SelectedEntry (inherent)
  -> Text
  -> Visibility
  -> Enabled
  commands:
  -> SelectEntry operates on feature SelectedEntry
    can execute by feature: Enabled
  -> FillText operates on feature Text
    can execute by feature: Enabled
  sub components:
    << ... >>

widget RadioButtonGroup
  short name: radio button group
  package: widgets.choices
  features:
  -> SelectedEntry (inherent)
  -> Visibility
  -> Enabled
  commands:
  -> SelectEntry operates on feature SelectedEntry
    can execute by feature: Enabled
  sub components:
    sub component RadioButton
  short name: radio button
  features:
  -> Visibility
  -> Enabled
  commands:
  << ... >>[*]

widget ListView
  short name: list view
  package: widgets.structures
  features:
  -> WidgetListRows (inherent)
  -> SelectedRow
  -> Visibility
  -> Enabled
  commands:
  -> SelectRow operates on feature SelectedRow
    can execute by feature: Enabled
  sub components:
    << ... >>

widget TableView
  short name: table view
  package: widgets.structures
  features:
  -> WidgetTableRows (inherent)
  -> SelectedRow
  -> Visibility
  -> Enabled
  commands:
  -> SelectRow operates on feature SelectedRow
    can execute by feature: Enabled
  sub components:
    sub component TableColumn
  short name: table column
  features:
  -> Text
  -> Visibility
  -> Enabled
  commands:
  << ... >>[*]

widget TreeView
  short name: tree view
  package: widgets.structures
  features:
  -> WidgetTreeRows (inherent)
  -> SelectedRow
  -> Visibility
  -> Enabled
  commands:
  -> SelectRow operates on feature SelectedRow
    can execute by feature: Enabled
  sub components:
    sub component TreeColumn
  short name: tree column
  features:
  -> Text
  -> Visibility
  -> Enabled
  commands:
  << ... >>[*]
```

## 4. Generate Widgets: from definition to language

### 4.1 Trigger

Right-click the model `de.vimotest.widgetdsl.widgets` in the Project view. The action group `ViMoTestActions` sits in the model context menu at the *Make* insertion point and contributes **Generate Widgets** (`GenerateWidgets_Action`) and **Check Widgets** (`CheckWidgets_Action`). Both are enabled only when the selected model is the catalog model. They run as an undoable project command.

### 4.2 Execution model

`GenerateWidgets_Action` runs six generators in this fixed order, each over all definitions in the catalog:

1. `WidgetFeatureGenerator`: features → ViewModel
2. `WidgetGenerator`: widgets and sub-components → ViewModel
3. `TestWidgetSupportGenerator`: widgets and sub-components → testing
4. `TestWidgetFeatureSupportGenerator`: features → testing
5. `CommandGenerator`: commands → ViewModel and testing
6. `HelperClassesGenerator`: mapping helpers → testing

Each generator first indexes all root concepts and behaviors of the eight target models (`de.vimotest.viewmodel.{structure,editor,constraints,behavior}`, `de.vimotest.viewmodel.testing.{structure,editor,constraints,behavior}`) by name.

- **Create-only (generators 1–5).** The action is registered with `regenerate = false`. A root is created only if no root with the exact target name exists in any of the eight models. Existing roots are never changed, even when the catalog entry changed. For example, adding `RadioButtonGroup` to the `SelectEntry` command did not add a case to the existing `SelectEntryCommand_Behavior`. Its `getFeatureToOperateOn()` still has only the `ComboBoxWidget` case.
- **Always regenerated (generator 6).** `HelperClassesGenerator` ignores the flag and always runs in *regenerate* mode. It deletes `WidgetConceptMappingHelper` and `CommandConceptMappingHelper` and builds them again from the current catalog. The new roots and their methods take over the node IDs of the deleted ones (matched by name), so references from hand-written code stay valid. Manual edits in these two classes are lost on the next run.
- The base class also supports *regenerate* mode for all other generators. It deletes the matching roots and recreates them with the old node IDs, concept IDs and link IDs. The UI does not offer this mode; only the `false` variant of the action is registered.

### 4.3 What is generated

Names use the definition's `name` (`<N>`); `<n>` is the decapitalized name. "Package" is the virtual package of the generated root.

**Per feature** (`WidgetFeatureGenerator`, `TestWidgetFeatureSupportGenerator`):

| Root | Kind | Target model | Package | Generated content |
|---|---|---|---|---|
| `<N>Feature` | Concept | `viewmodel.structure` | `features` | extends `ViewWidgetFeature`; alias = `shortName`. No own members. |
| `<N>Feature_Indication_EC` | Editor component | `viewmodel.editor` | `features` | overrides `ViewWidgetFeature_Indication_EC`. A lazy tooltip cell: visible text = `tooltipMnemonic` with the mnemonic colors, tooltip = `supports <shortName>`. |
| `<N>CheckValue` | Concept | `testing.structure` | `test.assert._checkvalues` | extends `WidgetFeatureCheckValue`; alias = `shortName`. Implements `I<W>CheckValue` for every widget `W` that references the feature. |
| `<N>CheckValue_expectationCell_EC` | Editor component | `testing.editor` | `test.assert._checkvalues` | overrides `WidgetFeatureCheckValue_expectationCell_EC`. Placeholder cell `shows TODO`. |

**Per widget and per sub-component** (`WidgetGenerator`, `TestWidgetSupportGenerator`). `widgetModel.nodes(WidgetDefinition)` includes sub-components, so they get the same set:

| Root | Kind | Target model | Package | Generated content |
|---|---|---|---|---|
| `<N>Widget` | Concept | `viewmodel.structure` | `package` | extends `ViewWidget`; alias = `shortName`. One child link `<f>Feature : <F>Feature [1]` per feature ref and `<c>Command : <C>Command [0..1]` per command ref. |
| `<N>Widget_Features_EC` | Editor component | `viewmodel.editor` | `package` | overrides `ViewWidget_WidgetFeatures_EC`. Vertical collection with one `% <f>Feature %` cell per feature. |
| `<N>Widget_Commands_EC` | Editor component | `viewmodel.editor` | `package` | overrides `ViewWidget_Commands_EC`. Vertical collection with one `% <c>Command %` cell per command. |
| `<N>Widget_Behavior` | Behavior | `viewmodel.behavior` | `package` | `createEditorCell()` stub (`// TODO: return an EditorCell for a <N>` + super call). `hasFeatureInherentSupport()` from the `inherent` flags. |
| `I<N>CheckValue` | Interface concept | `testing.structure` | `test.assert.<package>` | extends `IWidgetCheckValue`. |
| `I<N>CheckValue_SubstituteMenu` | Substitute menu | `testing.editor` | `test.assert.<package>` | default menu; subconcepts filtered by `!CheckValueHelper.isCheckValueAlreadyUsed(...)`, so each expectation can be added only once per check. |
| `I<N>CheckValue_Behavior` | Behavior | `testing.behavior` | `test.assert.<package>` | abstract `applyOn<N>(EditorCell <n>EditorCell)`. Every check value that implements the interface must implement it. |
| `<N>Check` | Concept | `testing.structure` | `test.assert.<package>` | extends `ViewWidgetCheck`; alias `check <shortName>`; child `checks : I<N>CheckValue [1..*]`. |
| `<N>Check_Constraints` | Constraints | `testing.constraints` | `test.assert.<package>` | `can be child` only where `ViewWidgetCheck.getWidgetConceptToCheckByParentNode(parentNode)` is `<N>Widget`. |
| `<N>Check_Inspector_Checks_EC` | Editor component | `testing.editor` | `test.assert.<package>` | overrides `ViewWidgetCheck_Inspector_Checks_EC`; `(/ % checks % /)`. |
| `<N>Check_Behavior` | Behavior | `testing.behavior` | `test.assert.<package>` | constructor adds one check value per inherent feature; `applyOnWidget()` forwards to `applyOn<N>()` of every check value; `createEditorCellForCheck()` stub (`// TODO: create custom cell handling`). |

**Per command** (`CommandGenerator`):

| Root | Kind | Target model | Package | Generated content |
|---|---|---|---|---|
| `<N>Command` | Concept | `viewmodel.structure` | `commands` | extends `ViewWidgetCommand`; alias = `shortName`. See the naming limitation in [§8](#8-limitations-and-pitfalls). |
| `<N>Command_Behavior` | Behavior | `viewmodel.behavior` | `commands` | Only if at least one command ref has `operates on feature`. Contains `getFeatureToOperateOn()` with one `exactly <W>Widget : return this.getWidget().children.ofConcept<<F>Feature>.first;` case per such ref. |
| `<N>CommandAction` | Concept | `testing.structure` | `test.actions` | extends `ViewWidgetCommandAction`; alias = `shortName`. |
| `<N>CommandAction_Behavior` | Behavior | `testing.behavior` | `test.actions` | `canReferenceWidget()` with one statement per widget using the command. If the ref has `operates on feature`, it is `if (widget as <W>Widget.<f>Feature.supported) return true;`; otherwise `if (widget.isInstanceOf(<W>Widget)) return true;`. |

**Once for the whole catalog** (`HelperClassesGenerator`, both in `testing.behavior`, package `util.widgets`):

| Root | Methods (each a `concept switch` over the catalog) |
|---|---|
| `WidgetConceptMappingHelper` | `getWidgetConceptForCheckConcept`, `getCheckConceptForWidgetConcept`, `getWidgetFeatureConceptForFeatureCheckValueConcept` |
| `CommandConceptMappingHelper` | `getCommandActionConceptForCommandConcept`, `getCommandConceptForCommandActionConcept` |

The hand-written language code calls these helpers wherever it must move between the two languages:

- `ViewWidgetAssertion_Constraints` creates the matching `<W>Check` when an assertion's widget reference is set.
- `ViewWidgetCommandAction_SubstituteMenu` and `RowBasedViewWidgetCommandAction_SubstituteMenu` offer one action per command the widget has.
- `ViewWidgetCommandAction.getCommand()` finds the command of an action.
- `ViewWidgetCheck.isFeatureSupported()` maps a check value back to its feature.
- `CellCheckConsistencyHelper` (testing typesystem) creates cell checks for table columns.

Nothing is generated for the coverage language or for the code generators (see [§6](#6-generated-vs-manual)).

### 4.4 Example: `CheckBox` end to end

The catalog root `CheckBox` (shown in §3) produced, among others, these roots. Current state; several were edited by hand after generation.

`CheckBoxWidget_Features_EC` and `CheckBoxWidget_Commands_EC` (`de.vimotest.viewmodel.editor`, unchanged since generation):

```
editor component CheckBoxWidget_Features_EC
  overrides:
    ViewWidget_WidgetFeatures_EC
  applicable concept:
    CheckBoxWidget

  component cell layout:
     [/
     % checkedFeature %
     % textFeature %
     % visibilityFeature %
     % enabledFeature %
     /]

editor component CheckBoxWidget_Commands_EC
  overrides:
    ViewWidget_Commands_EC
  applicable concept:
    CheckBoxWidget

  component cell layout:
     [/
     % checkCommand %
     /]
```

`CheckBoxWidget_Behavior` (`de.vimotest.viewmodel.behavior`). The `hasFeatureInherentSupport` method is generated from `-> Checked (inherent)`. The `createEditorCell` body, the constructor and the other methods were written by hand:

```
concept behavior CheckBoxWidget {
  constructor {
  this.checkCommand.set new initialized(<default>);
}
  public virtual EditorCell createEditorCell(EditorContext context)
  overrides ViewWidget.createEditorCell {
  PropertyAccessor checkedPropertyAccessor = new  PropertyAccessor(this.checkedFeature, property/CheckedFeature : defaultIsChecked/, false, this.checkedFeature.supportsTriState);
  ...
}
  public virtual boolean hasFeatureInherentSupport(node<ViewWidgetFeature> feature)
  overrides ViewWidget.hasFeatureInherentSupport {
  if (feature == this.checkedFeature) { return true; }
  false;
}
  ...
}
```

`CheckBoxCheck_Behavior` and `ICheckBoxCheckValue_Behavior` (`de.vimotest.viewmodel.testing.behavior`). The constructor line comes from the inherent `Checked` feature, and `applyOnWidget` is generated. `createEditorCellForCheck` was filled in by hand:

```
concept behavior CheckBoxCheck {
  constructor {
  this.checks.add new(CheckedCheckValue);
}
  public virtual EditorCell createEditorCellForCheck(EditorContext context, node<ViewWidget> widgetNode)
  overrides ViewWidgetCheck.createEditorCellForCheck { ... }

  public virtual void applyOnWidget(EditorCell editorCell, node<ViewWidget> widget)
  overrides ViewWidgetCheck.applyOnWidget {
  this.checks.forEach({it => it.applyOnCheckBox(editorCell); });
}
}

interface concept behavior ICheckBoxCheckValue {
  public virtual abstract void applyOnCheckBox(EditorCell checkBoxEditorCell);
}
```

`ClickCommandAction_Behavior`. The `Button` command ref has no `operates on feature`, so the generated guard is an instance check. `toText` was added by hand:

```
concept behavior ClickCommandAction {
  protected virtual boolean canReferenceWidget(node<ViewWidget> widget)
  overrides ViewWidgetCommandAction.canReferenceWidget {
  if (widget.isInstanceOf(ButtonWidget)) { return true; }
  false;
}
  public virtual string toText()
  overrides ITestScenarioAction.toText {
  "click " + this.widget.name;
}
}
```

The result in the sandbox model `de.vimotest.examples.loginview`, root `LoginViewModel`: the keywords are the aliases from `shortName`, and the letters under each widget are the generated feature badges (`C` = *supports is checked*, `T`, `E`, `V`):

```
viewmodel LoginViewModel with test LoginViewModelTests  {
  widgets {
    textbox Username  <empty>
     T
    textbox Password  <empty>
     T
    checkbox ShowPassword  ⟦1⟧
     C
    button Login   Login
     E
    label Error  <empty>
     T  V
  }
  ...
```

In root `LoginViewModelTests` of the same model, `check ShowPassword [x]` is a `CheckCommandAction`, and the assertion line is a `CheckBoxCheck` with its `CheckedCheckValue`:

```
       when call command LoadViewModel
        and check ShowPassword [x]

       then ...
        and ShowPassword ⟦1⟧  ⟶ is checked
```

## 5. Check Widgets

`CheckWidgets_Action` runs `WidgetChecker.check()`. It never modifies anything and reports to the MPS Messages view (*"Widget implementations are consistent"* or the first error found). It checks the parts that generation does not keep in sync, including the hand-maintained ones:

- concept names and virtual packages (the concept's package must *contain* the definition's `package`)
- `ViewWidget` vs. `SubComponentViewWidget` inheritance
- feature and command child links, including the command link's target type
- the parent's sub-component link (`<sub>Widget` or the plural) and `IViewWidgetComposite`
- the parent check's sub-check link (`<sub>Check` or the plural) and `IViewWidgetCheckComposite`
- `I<W>CheckValue` on every `<F>CheckValue` whose feature `W` uses

Details: [Language Tests and Widget Checker](Language-Tests-and-Widget-Checker).

## 6. Generated vs. manual

| Category | What |
|---|---|
| **(a) Fully generated, kept in sync** | `WidgetConceptMappingHelper` and `CommandConceptMappingHelper`, rebuilt on every run. |
| **(b) Generated once, then maintained by hand** | Every other root from [§4.3](#43-what-is-generated). After the first run nothing updates them: new feature or command links on an existing widget, new `I<W>CheckValue` interfaces on an existing check value, new `getFeatureToOperateOn` or `canReferenceWidget` cases, renamed aliases and moved packages are all manual. The generated stubs must be completed: `createEditorCell()` in `<W>Widget_Behavior`, `createEditorCellForCheck()` in `<W>Check_Behavior`, the `shows TODO` expectation cell, and `applyOn<W>()` in every check value. |
| **(c) Always manual** | The sub-component link on the parent widget (`tableColumnWidgets`, ...) and the `IViewWidgetComposite` interface. The sub-check link on the parent check (`tableColumnChecks`, ...) and `IViewWidgetCheckComposite`. `SubComponentViewWidget` as base of sub-components. Feature, check-value and widget properties and extra children (default values, `supportsTriState`, row definitions, ...) and their editors. The main widget and check editors, actions and intentions. Command operation names (`getCommandOperationName`, `hasParameters`), action `toText()`. The target-code generator templates in `de.vimotest.viewmodel` and `de.vimotest.viewmodel.testing`; for example, `switch_WidgetFeatureType` needs a case per feature concept and abandons unknown ones. Coverage analysis (`WidgetFeatureCoverage` has one `analyse…` method per check value). |

## 7. Walkthroughs

**Concretely:** the Meta-DSL saves you the boilerplate roots for a new feature, widget or command. Wiring into existing widgets and all real behavior is manual, and Check Widgets tells you what is missing.

### Adding a new feature to new or existing widgets

1. In `de.vimotest.widgetdsl.widgets`, create a `feature` root with name, short name, mnemonic and color.
2. Add `-> <Feature>` (and `inherent` if applicable) to each widget that supports it.
3. Run **Generate Widgets**. This creates `<F>Feature`, `<F>Feature_Indication_EC` and `<F>CheckValue`, which implements `I<W>CheckValue` for all referencing widgets, plus `<F>CheckValue_expectationCell_EC`. The mapping helpers get the new case.
4. By hand, for each *existing* widget: add the child link `<f>Feature : <F>Feature [1]` to `<W>Widget`, add the cell to `<W>Widget_Features_EC`, and for inherent features extend `hasFeatureInherentSupport()` and the `<W>Check_Behavior` constructor.
5. By hand: the feature's own properties and editor, the expectation cell, `applyOn<W>()` in `<F>CheckValue` for every widget interface, and the generator template cases (`switch_WidgetFeatureType` and the testing templates). Coverage support is optional.
6. Run **Check Widgets** and fix what it reports. Then rebuild the languages.

### Adding a new widget

1. Create a `widget` root with short name, `package`, feature refs and command refs. New features can be generated in the same run, because their generator runs first. Referenced commands must already exist as `<C>Command` concepts, or the widget's command link has no target (see [§8](#8-limitations-and-pitfalls)).
2. Run **Generate Widgets**. This creates the 11 roots from §4.3 with all links. Existing `<F>CheckValue` concepts are *not* updated, so add `I<W>CheckValue` to their `implements` by hand.
3. Fill in `createEditorCell()`, `createEditorCellForCheck()` and the check values' `applyOn<W>()`. Add widget-specific interfaces, the main editor and the generator templates for the target languages.
4. Run **Check Widgets**.

### Adding a sub-component

1. Add `sub component <S>` to the parent widget, set `isMany` in the Inspector, and add its feature refs.
2. Run **Generate Widgets**. `<S>Widget` is created with base `ViewWidget` and package `widgets`.
3. By hand: change the base to `SubComponentViewWidget`, move the package if desired, add the link `<s>Widget(s)` to the parent and make the parent implement `IViewWidgetComposite`. Do the same for the check (`<s>Check(s)`, `IViewWidgetCheckComposite`).
4. Run **Check Widgets**. It reports each of these items until they are done.

### Adding a new command

1. Create a `command` root and add `-> <Command>` (with `operates on feature` / `can execute by feature`) to the widgets.
2. Run **Generate Widgets**. Because of the naming limitation in [§8](#8-limitations-and-pitfalls), check the result: the structure concept must be named `<N>Command`.
3. By hand, for each existing widget: add `<c>Command : <N>Command [0..1]`, the cell in `<W>Widget_Commands_EC`, and if needed a case in `getFeatureToOperateOn()` and `canReferenceWidget()`.
4. By hand: the command's operation name and parameters, the action's properties, editor and `toText()`, and the target-code templates.
5. Run **Check Widgets**.

## 8. Limitations and pitfalls

Generator defects of the plugin are collected on [Known Issues](Known-Issues). The points below are what you meet when you run the actions.

- **Command naming.** A new command's structure concept is currently created as `<N>Command_Behavior` instead of `<N>Command`. Rename it, then set the behavior's concept reference and the widget command links; until then the checker reports *"has invalid command type"* or a missing command link.
- **Order of generators.** `WidgetGenerator` runs before `CommandGenerator`. On the run that creates both a widget and a new command, the widget's command link has no target yet.
- **Roots are matched by their stored name.** A run looks up existing roots by their `name` property and creates every expected root whose name it does not find. There is no exclusion list. This has two effects on the current languages:
  - Deleted or never-created roots are created. Today this applies to `TableColumnWidget_Commands_EC`, `TreeColumnWidget_Features_EC` and `TreeColumnWidget_Commands_EC`.
  - Hand-made roots that have no stored name are not recognized, so a run adds a **second** root for the same concept next to them. This applies to `CheckBoxCheck_Constraints`, the default substitute menus of `ICheckBoxCheckValue`, `ILabelCheckValue`, `IImageCheckValue` and `IListViewCheckValue`, and `CheckCommandAction_Behavior`. Delete the duplicates after the run.
- **Helper edits are lost.** In `CommandConceptMappingHelper.getCommandConceptForCommandActionConcept`, the `LoadCommandAction` case is commented out by hand, because `LoadCommand` is not a `ViewWidgetCommand`. A run re-creates the case.
- **Commands without `operates on feature` get no `<N>Command_Behavior`**. This applies to `ClickCommand` and `LoadCommand`.
- `canExecuteByFeature` and `defaultSupported` have no effect on generation or checking.

## 9. What the standard widgets have beyond the Meta-DSL

The widget concepts themselves are documented in [Widgets and Sub-Components](Widgets-and-Sub-Components) and [Row and Tree Widgets](Row-and-Tree-Widgets). The following differences between the catalog and `de.vimotest.viewmodel(.testing).structure` are deliberate hand-maintained extensions:

| Area | Not expressed in the Meta-DSL |
|---|---|
| Widget interfaces | `ISingleOrMultiLineStringSupport` (Label, TextBox, Button, CheckBox, ComboBox), `IProvideChoiceEntries` / `IEnumDefinition` / `ICustomizableTypeInfo` (ComboBox, RadioButtonGroup), `IDefinesImageSourceScope` (Image), `IRowBasedViewWidget` (List/Table/TreeView), `IChoiceEntry` (RadioButton), `ITableColumn` (TableColumn). |
| Extra widget members | `namespace`, `customEnumToStringOperationInfo` (ComboBox, RadioButtonGroup), `isFixedEnumeration` (RadioButtonGroup), `columnFeature : ColumnDefinition` (ListView), `additionalFields` (List/Table/TreeView), legacy `columnDefinitions_old` / `columnsFeature_old`, `header` and `widgetType` (TableColumn). |
| Sub-components | Parent links `radioButtonWidgets`, `tableColumnWidgets`, `treeColumnWidgets` and sub-checks `radioButtonChecks`, `tableColumnChecks`, `treeColumnChecks` (checked, not generated). `TreeColumnWidget` extends `TableColumnWidget`, which is why `TreeColumnWidget_Features_EC` does not exist. |
| Feature content | Every feature concept's own state, e.g. `CheckedFeature.defaultIsChecked` / `supportsTriState`, `TextFeature.defaultText`, `SelectedRowFeature.supportMultipleSelectedRows`, and the interfaces `ICanHaveMultipleValues`, `IRowBasedFeature`, `IProvideComboBoxConfig`. |
| Custom features | `RowHandleCustomFeature`, `TreeRowLevelCustomFeature`, `UpdatingRowsFlagCustomFeature` (extend `CustomFeature`, not `ViewWidgetFeature`). |
| Check values and actions | Expected values (`CheckedCheckValue.expectedIsChecked`, ...), `IHasRowHandle` on `SelectedRowCheckValue` and `SelectRowCommandAction` (row handles), `CheckCommandAction.checked`. Alias `hierarchic widget rows` on `WidgetTreeRowsCheckValue` (catalog: `widget rows`). |
| `Load` command | `LoadCommand` extends `AbstractParameterizedCommand`, not `ViewWidgetCommand`, and has `hasParameters` and `contents`. Only `LoadCommandAction` (deprecated; tests use `call command`) follows the generated pattern. See [Commands and Operations](Commands-and-Operations). |
| Packages | Command actions live in `test.actions.base` (generated: `test.actions`). Row widget checks use `test.assert.widgets.structures.{listview,tableview,treeview}`, columns `widgets.structures.column`, and RadioButton `widgets.choices` (catalog: `widgets`). The checker accepts these because it only requires the catalog package as a substring. |

## See also

- [API Reference: Widgets](API-Reference-Widgets): lookup tables for the Meta-DSL concepts and the standard catalog
- [Widgets and Sub-Components](Widgets-and-Sub-Components) and [Row and Tree Widgets](Row-and-Tree-Widgets): the generated widgets as ViewModel authors use them
- [Test Assertions (Then)](Test-Assertions-Then) and [Test Actions (When)](Test-Actions-When): widget checks and command actions in scenarios
- [Language Tests and Widget Checker](Language-Tests-and-Widget-Checker)
- [Architecture and Generation Pipeline](Architecture-and-Generation-Pipeline#31-devimotestplugin-widget-meta-dsl-tooling)
