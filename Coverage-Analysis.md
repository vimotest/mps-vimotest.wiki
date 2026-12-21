# Coverage Analysis

ViMoTest can report, for one ViewModel, which of its widget features are checked by its test scenarios and which widget commands those scenarios invoke. The analysis reads the test models only; nothing has to be generated, compiled or executed. The result is a read-only report root (**coverage result**, `ViewModelCoverageAnalysisResult`) that opens in an MPS editor and marks every feature and command as covered, partially covered or not covered. This page explains what is counted, how the report is computed, how you trigger it, how it is displayed, and what it does not count. The concept-by-concept reference is [API Reference: Coverage](API-Reference-Coverage).

## 1. What "coverage" means in ViMoTest

Coverage is measured on the **ViewModel description**, not on target code:

| Element of the ViewModel | Counted as covered by | Report node |
|---|---|---|
| A **widget** (`ViewWidget`, e.g. `button`, `checkbox`, `table view`, also table and tree columns) | – (container only) | **widget coverage** (`WidgetCoverage`) |
| A **widget feature** (`ViewWidgetFeature`, e.g. `text`, `enabled`, `visibility`, `is checked`) whose `supported` flag is set | every **check value** (`WidgetFeatureCheckValue`) in a Then-assertion that checks this feature | **feature coverage** (`WidgetFeatureCoverage`) holding **check value** refs (`CoverageCheckValueRef`) |
| A **widget command** (`ViewWidgetCommand`, e.g. `click`, `check`, `fill text`, `select entry`, `select row`) | every **widget command action** (`ViewWidgetCommandAction`: `click`, `check`, `fill text`, `select entry`, `select row`) in a When-step that invokes this command, including the action nested in a **row action** (`RowBasedViewWidgetCommandAction`) | **feature coverage** (`WidgetCommandCoverage`) holding **check value** refs (`CoverageCommandActionRef`) |

Two pairs of concepts share an alias in the language: `WidgetFeatureCoverage` and `WidgetCommandCoverage` are both **feature coverage**, and `CoverageCheckValueRef` and `CoverageCommandActionRef` are both **check value**. The aliases do not appear in the report, which labels the entries `feature:` and `command:` (section 4).

A feature is not "covered" just because some check exists. ViMoTest also looks at the *values* that the checks expect. A `visibility` feature checked only for `is visible` is reported as partial, because no scenario shows the widget hidden. The rules are listed in [section 3.2](#32-status-rules-coverageinfo).

All coverage concepts live in the language `de.vimotest.coverage` (virtual folders `coverage` and `coverage.ref`). The language is exported by the `de.vimotest.core.devkit`, so every model that uses ViMoTest has it available.

## 2. How to run it

1. In the MPS **Logical View**, right-click a **ViewModel** root (`ViewModel`).
2. Choose **Analyse ViewModel Coverage**.

The action is contributed by the coverage language to MPS's node-actions popup. It is enabled only when the selected node is a `ViewModel`; for any other node it is hidden.

What the action does:

1. It creates a **new temporary, editable model** in a temporary module. The temporary module depends on the ViewModel's module, the model imports the ViewModel's model and copies its devkits, so all references in the report resolve.
2. It builds the report root (see [section 3](#3-how-the-report-is-computed)) and adds it as a root of that temporary model.
3. The action opens the new root in an editor and logs `Successfully generated coverage result for viewmodel <name>`.

Consequences:

- **Snapshot, not live view.** The set of widgets, features, commands and covering references is fixed when you run the action. A scenario added later does not appear until you run the action again; each run creates a new temporary report.
- **Not persisted.** The report lives in a temporary model. It is not saved to your solution, does not show up in the sandbox, and is gone after MPS restarts.
- **No code generation.** The generator of `de.vimotest.coverage` contains only an empty mapping configuration, and the report is never in a generated model. Coverage results have no effect on the Java, C++ or C# output.
- **No checking rules.** The language defines no typesystem or constraints rules.

## 3. How the report is computed

The computation lives in the plugin model of the coverage language (`de.vimotest.coverage.plugin`, generated Java under `languages/de.vimotest.coverage/source_gen/de/vimotest/coverage/plugin`).

```mermaid
flowchart TD
  VM[ViewModel] -->|all ViewWidget descendants| WC[WidgetCoverage per widget]
  WC -->|child features with supported = true| FC[WidgetFeatureCoverage]
  WC -->|ViewWidgetCommand descendants| CC[WidgetCommandCoverage]
  VM -->|getLinkedTests: suites in the same model with targetViewModel = VM| TS[ViewModelFeatureTestSuite]
  TS -->|WidgetFeatureCheckValue descendants, getFeatureToCheck| FC
  TS -->|ViewWidgetCommandAction descendants, getCommand| CC
```

### 3.1 Building the skeleton and collecting evidence (`ViewModelCoverageAnalyser`, `CoverageLookupInfo`)

**Skeleton** (`setupViewModelCoverageBase`):

- Every `ViewWidget` **descendant** of the ViewModel gets one `WidgetCoverage`, including widgets nested in other widgets, such as table and tree columns.
- For each widget, its **direct child** features whose `supported` property is `true` become `WidgetFeatureCoverage` entries. Unsupported features are left out entirely.
- For each widget, every `ViewWidgetCommand` **descendant** becomes a `WidgetCommandCoverage` entry.

**Evidence** (`addCoverageFromTests`):

- The analyser calls `ViewModel.getLinkedTests()`. It returns every `ILinkedViewModelTest` in the **same MPS model** as the ViewModel whose linked ViewModel is this one. The only implementing concept is the **feature test suite** (`ViewModelFeatureTestSuite`), linked through its `targetViewModel` reference.
- For every `WidgetFeatureCheckValue` anywhere in those suites, `getFeatureToCheck()` determines the checked feature. The analyser then appends a `CoverageCheckValueRef` to that feature's entry.
- For every `ViewWidgetCommandAction` anywhere in those suites, `getCommand()` determines the invoked command. The analyser then appends a `CoverageCommandActionRef` to that command's entry.

### 3.2 Status rules (`CoverageInfo`)

`CoverageInfo` is a plain Java class with a `Status` (`WELL_COVERED`, `PARTIAL`, `UNCOVERED`) and a `Summary` text. The behavior method `WidgetFeatureCoverage.getCoverageInfo()` computes it from the referenced check values. It runs every time the report editor renders the entry, so it always reflects the current expected values of the referenced checks.

| Feature (alias) | Values compared | Well covered | Partially covered | Summary examples |
|---|---|---|---|---|
| any feature without check values | – | – | – | `Feature is uncovered` (not covered) |
| `CheckedFeature` | distinct expected checked states | all states: checked and unchecked, plus `intermediate (null)` when `supportsTriState` is set | some states missing | `checked, unchecked` / `Missing coverage of: unchecked` |
| `VisibilityFeature` | distinct expected visibility | visible and invisible | only one of them | `Covered: visible, invisible` / `Missing coverage of: invisible` |
| `EnabledFeature` | distinct expected enabled state | enabled and disabled | only one of them | `enabled, disabled` / `Missing coverage of: disabled` |
| `TextFeature`, `ToolTipFeature`, `TextColorFeature`, `ImageSourceFeature`, `SelectedEntryFeature`, `SelectedRowFeature` (single selection) | distinct expected text, tooltip, color code, image name, entry name or row handle | at least 2 distinct values | exactly 1 distinct value | `2 different values` / `Should cover at least 2 different values, but only covered: 'Test'` |
| `ComboBoxEntriesFeature`, `WidgetListRowsFeature`, `WidgetTableRowsFeature`, `WidgetTreeRowsFeature`, `SelectedRowFeature` (multiple selection) | first the distinct **counts** of entries / rows / selected rows, then the pooled entry names or row handles | at least 2 distinct counts **and** at least 2 distinct pooled values | only 1 distinct count, or 1 distinct pooled value | `Missing coverage of different count` |
| every other feature | – | any check value | – | `expected value range` |

The value rules report *not covered* with `No values` when no value can be read or the first distinct value is `null`. Long single values are shortened in the summary.

Commands have no value rules: a `WidgetCommandCoverage` is covered as soon as one command action refers to it, and the editor prints the number of actions.

Concretely: three scenarios that each check a button for `shows text 'Test'` give the `text` feature *partially covered*. A fourth scenario expecting `'Cancel'` makes it *well covered*, because two distinct texts are now specified.

### 3.3 Related metric: Visual Lines of Code (`VisualLinesOfCodeAnalyser`)

The same plugin model contains `VisualLinesOfCodeAnalyser`. It computes **Visual Lines of Code** (VLOC; the class Javadoc mistakenly reads *Visible Lines of Code (VLLC)*), a size metric for test suites that counts logical test steps instead of AST nodes, so that a projectional ViMoTest suite can be compared with a textual test suite. The class offers two static methods, `calculateVisibleLinesOfCodeForSuite(suite)` and `calculateVisibleLinesOfCode(scenario)`; no action, menu entry or editor in the project calls them. The counting rules are listed in [API Reference: Coverage, section 3.3](API-Reference-Coverage#33-visible-lines-of-code-metric-visuallinesofcodeanalyser).

## 4. How the report is displayed

The editor of the report (`de.vimotest.coverage.editor`) is a plain indented text projection:

| Report node | Rendering |
|---|---|
| `ViewModelCoverageAnalysisResult` | `coverage analysis for viewmodel <ViewModel name>`, followed by the foldable, indented list of widgets |
| `WidgetCoverage` | `widget <widget alias> <widget name>`, then its features and commands, each on a new indented line. An empty feature or command list is shown as `<< ... >>`. A widget nested inside another widget (e.g. a table column, or a label inside a column) is indented one more level and prefixed with `---> <name of the nearest enclosing widget> /`; deeper nesting is not indented further |
| `WidgetFeatureCoverage` | `feature: <feature alias>`, and on the next indented line a status badge followed by the summary text |
| `WidgetCommandCoverage` | `command: <command alias>`, and on the next indented line either `covered by <N> command actions` or `not covered` |

Status badges:

| Status | Badge text | Colors |
|---|---|---|
| `WELL_COVERED` | `covered by` | white text on dark green |
| `PARTIAL` | `partially covered` | dark gray text on orange |
| `UNCOVERED` | `not covered` | white text on red |

**Navigation.** The ViewModel name, the widget alias and name, the feature alias and the command alias are reference cells to the original ViewModel nodes, so <kbd>Ctrl</kbd>+click (Go to Declaration) jumps from the report into the ViewModel. The covering check values and command actions are stored in the report (`checkValueRefs`, `commandActionRefs`), but the report editor does **not** display them. Editors for `CoverageCheckValueRef` and `CoverageCommandActionRef` exist: they render the check's Then-text and the action's text. However, the feature and command editors contain no cell for these lists. Coverage is not shown in the ViewModel or test editors either; it appears only in the report.

### Example

Coverage results live in temporary models, so the sandbox contains none. The reports below are what **Analyse ViewModel Coverage** produces for ViewModels of `de.vimotest.sandbox`. The first uses `Buttons_ViewModel` (virtual package `widgetassertions`).

The ViewModel, as the editor shows it:

```
viewmodel Buttons_ViewModel with test Buttons_ViewTests  {
  widgets {
    button Ok  OK
    T E V
  }
  ...
}
```

Its only linked suite, `Buttons_ViewTests`, has three scenarios whose Then-steps are:

```
then Ok  Test  ⟶ is enabled, is visible, shows text 'Test'
then Ok  Test  ⟶ is not enabled, is visible, shows text 'Test'
then Ok  Test  ⟶ is enabled, is not visible, shows text 'Test'
```

For this input, the report shows:

```
coverage analysis for viewmodel Buttons_ViewModel
  widget button Ok
    feature: text
      partially covered Should cover at least 2 different values, but only covered: 'Test'
    feature: enabled
      covered by enabled, disabled
    feature: visibility
      covered by Covered: visible, invisible
    << ... >>
```

The last line is the empty command list: the button declares no `click` command.

For commands, `CheckCommand_ViewModel` (virtual package `commands`) declares `check command MyCheckBox1` and `check command MyCheckBox2`, and its suite `CheckCommand_ViewTests` runs `when check MyCheckBox1 [x] and uncheck MyCheckBox2 [ ]` with `then assert nothing`. Each checkbox is therefore reported as:

```
  widget checkbox MyCheckBox1
    feature: is checked
      not covered Feature is uncovered
    command: check
      covered by 1 command actions
```

Nested widgets, from the report for `RowBasedCommand_ViewModel` (virtual package `commands`; shortened). Its suite selects entries in the combo boxes of the table rows through row actions:

```
  widget table view MyComboBoxes
    feature: widget rows
      partially covered Missing coverage of different count
    command: select entry
      not covered
    command: select entry
      not covered
    ---> MyComboBoxes / widget table column FreeTextComboBoxes
      << ... >>
      command: select entry
        not covered
    ---> FreeTextComboBoxes / widget combobox FreeTextComboBoxes
      feature: entries
        partially covered Missing coverage of different count
      feature: selected choice
        not covered No values
      feature: text
        covered by 2 different values
      command: select entry
        covered by 2 command actions
    ...
```

The table lists the `select entry` commands of both combo box columns, and each column lists the command of its combo box again; only the entry under the combo box itself receives the command actions (see [section 5](#5-limits-what-is-not-counted)).

## 5. Limits: what is not counted

- **Only feature test suites in the same model.** `getLinkedTests()` searches only the ViewModel's own MPS model. A suite in another model that targets the ViewModel is ignored. Suites are included even when they are excluded from generation.
- **Only widget features and widget commands.** Only the five widget command kinds (`check`, `click`, `fill text`, `select entry`, `select row`; sub-concepts of `ViewWidgetCommand`) are listed. ViewModel-level commands such as `load view model command` or a generic command are not listed, and neither are their `load view` / `call command` actions. Dependency operation calls and **verify call** assertions (`DependencyCallAssertion`) are not counted. ViewModel field assertions (`ViewModelFieldAssertion`) and low-level fields are not counted either.
- **Unsupported features are invisible.** A feature whose `supported` flag is off gets no entry, even if a check exists for it.
- **Unlisted feature kinds are "well covered" with one check.** Any feature type not in the table in section 3.2 is reported as `expected value range` as soon as one check value refers to it. The rule switch matches exact concepts, so a sub-concept of a listed feature also falls into this case.
- **Nested widgets' commands appear several times.** Commands are collected from all descendants of a widget. A command of a nested widget is therefore listed under that widget and again under every enclosing widget; the `select entry` command of a combo box in a table column appears under the combo box, the column and the table. Command actions are attached only to the entry of the innermost widget, so the entries under the enclosing widgets stay `not covered`.
- **Static evidence only.** Coverage says which expectations are *specified*, not which pass. It neither runs tests nor measures coverage of the generated or hand-written target code.

## See also

- [API Reference: Coverage](API-Reference-Coverage): concept reference, VLOC rules
- [Test Assertions (Then)](Test-Assertions-Then): the check values that count as feature coverage
- [Test Actions (When)](Test-Actions-When): the command actions that count as command coverage
- [Widgets and Sub-Components](Widgets-and-Sub-Components): widget features and the `supported` flag
- [Sample: Sandbox & Generation Configs](Sample-Sandbox-and-GenConfigs): the sandbox ViewModels used above
