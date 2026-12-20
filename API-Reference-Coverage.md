# API Reference: `de.vimotest.coverage`

**Elements**: 6 concepts, 0 interfaces, 0 enumerations

---

## 1. Design Intent

Select a `ViewModel` in MPS and run **Analyse ViewModel Coverage** from its node actions. The report opens in the editor and shows which supported widget features the linked suites check and which widget commands they invoke. The evidence comes from the test definitions, so the report is available before running any tests. Each feature or command has its own status. [Coverage action and report builder](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.coverage/models/de.vimotest.coverage.plugin.mps#L348)

The plugin model also defines `VisualLinesOfCodeAnalyser`, a separate size metric for suites and scenarios. Its calculation is described below.

For a task-oriented guide with a worked example and the list of what is not counted, see [Coverage Analysis](Coverage-Analysis). The language is exported by `de.vimotest.core.devkit`.

---

## 2. Complete Concept Reference

| Name | Kind | Alias | Virtual Package | Extends |
|---|---|---|---|---|
| `ViewModelCoverageAnalysisResult` | concept (rootable) | `coverage result` | — | `BaseConcept` |
| `WidgetCoverage` | concept | `widget coverage` | `coverage` | `BaseConcept` |
| `WidgetFeatureCoverage` | concept | `feature coverage` | `coverage` | `BaseConcept` |
| `WidgetCommandCoverage` | concept | `feature coverage` (same alias as `WidgetFeatureCoverage`) | `coverage` | `BaseConcept` |
| `CoverageCheckValueRef` | concept | `check value` | `coverage.ref` | `BaseConcept` |
| `CoverageCommandActionRef` | concept | `check value` | `coverage.ref` | `BaseConcept` |

### `ViewModelCoverageAnalysisResult`
- **Kind**: rootable concept
- **Alias**: `coverage result`
- **Extends**: `BaseConcept`
- **Properties**: *None*
- **Children**:
  - `widgetCoverage` : `WidgetCoverage` [`0..*`]
- **References**:
  - `viewModel` -> `ViewModel` [`1`]
- **Intent**: Root node holding the full coverage analysis report for a single `ViewModel`. Created in a temporary editable model by `ViewModelCoverageAnalyser.analyse(viewModel)`.

### `WidgetCoverage`
- **Kind**: concept
- **Alias**: `widget coverage`
- **Virtual Package**: `coverage`
- **Extends**: `BaseConcept`
- **Properties**: *None*
- **Children**:
  - `featureCoverage` : `WidgetFeatureCoverage` [`0..*`]
  - `commandCoverage` : `WidgetCommandCoverage` [`0..*`]
- **References**:
  - `widget` -> `ViewWidget` [`1`]
- **Intent**: Captures coverage for a single `ViewWidget` descendant of the analyzed `ViewModel`, grouping its supported `ViewWidgetFeature`s and its `ViewWidgetCommand`s.

### `WidgetFeatureCoverage`
- **Kind**: concept
- **Alias**: `feature coverage`
- **Virtual Package**: `coverage`
- **Extends**: `BaseConcept`
- **Properties**: *None*
- **Children**:
  - `checkValueRefs` : `CoverageCheckValueRef` [`0..*`]
- **References**:
  - `feature` -> `ViewWidgetFeature` [`1`]
- **Intent**: Tracks all `WidgetFeatureCheckValue` assertions across linked test suites that verify `feature`, and computes a `CoverageInfo` (`WELL_COVERED`, `PARTIAL`, or `UNCOVERED`) with a human-readable `Summary`.

### `WidgetCommandCoverage`
- **Kind**: concept
- **Alias**: `feature coverage`
- **Virtual Package**: `coverage`
- **Extends**: `BaseConcept`
- **Properties**: *None*
- **Children**:
  - `commandActionRefs` : `CoverageCommandActionRef` [`0..*`]
- **References**:
  - `command` -> `ViewWidgetCommand` [`1`]
- **Intent**: Tracks all `ViewWidgetCommandAction` steps across linked test suites that trigger `command`.

### `CoverageCheckValueRef`
- **Kind**: concept
- **Alias**: `check value`
- **Virtual Package**: `coverage.ref`
- **Extends**: `BaseConcept`
- **Properties**: *None*
- **Children**: *None*
- **References**:
  - `ref` -> `WidgetFeatureCheckValue` [`1`]
- **Intent**: Reference wrapper pointing to a specific `WidgetFeatureCheckValue` node inside a `ViewModelFeatureTestSuite`.

### `CoverageCommandActionRef`
- **Kind**: concept
- **Alias**: `check value`
- **Virtual Package**: `coverage.ref`
- **Extends**: `BaseConcept`
- **Properties**: *None*
- **Children**: *None*
- **References**:
  - `ref` -> `ViewWidgetCommandAction` [`1`]
- **Intent**: Reference wrapper pointing to a specific `ViewWidgetCommandAction` node inside a `ViewModelFeatureTestSuite`. [Coverage structure](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.coverage/models/de.vimotest.coverage.structure.mps#L42)

---

## 3. Behavior, Typesystem, Editor & Plugin Integration

### 3.1 Coverage Computation (`ViewModelCoverageAnalyser` & `CoverageLookupInfo`)

1. **`ViewModelCoverageAnalyser.analyse(viewModel)`** runs inside an MPS repository write action and creates an editable temporary model (`TemporaryModels.getInstance().createEditable(...)`) importing the `ViewModel`'s module, model, and devkits.
2. **`setupViewModelCoverageBase`**:
   - Traverses all `ViewWidget` descendants of `viewModel` and creates a `WidgetCoverage` node per widget, indexed in `CoverageLookupInfo.widgetCoverageLookup`.
   - For each widget, collects all child `ViewWidgetFeature`s where `supported == true` into `WidgetFeatureCoverage` nodes (`featureCoverageLookup`) and all descendant `ViewWidgetCommand`s into `WidgetCommandCoverage` nodes (`commandCoverageLookup`).
3. **`addCoverageFromTests`**:
   - Calls `ViewModel.getLinkedTests()`, which searches the selected ViewModel’s own MPS model for tests linked to that ViewModel. The analyser includes matching `ViewModelFeatureTestSuite` nodes, including suites marked `ignore` for generation. A suite stored in another model falls outside this search. [Linked test lookup](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.behavior.mps#L1133)
   - Collects all `WidgetFeatureCheckValue` descendants and maps each via `WidgetFeatureCheckValue.getFeatureToCheck()` to its `WidgetFeatureCoverage`, appending a `CoverageCheckValueRef`.
   - Collects all `ViewWidgetCommandAction` descendants and maps each via `ViewWidgetCommandAction.getCommand()` to its `WidgetCommandCoverage`, appending a `CoverageCommandActionRef`. Actions nested in a row action (`RowBasedViewWidgetCommandAction.nestedAction`) are included. `LoadCommandAction` is a `ViewWidgetCommandAction`, but `LoadCommand` is not a `ViewWidgetCommand` and has no entry, so `load view` actions are not counted.
4. **Duplicate command entries for nested widgets**: the commands of a widget are collected from all its descendants, so a command of a nested widget (e.g. a table column) also gets an entry under the enclosing widget. Every widget's entries are written to the same `commandCoverageLookup` map. The nested widget comes later in document order, so its entry wins. The entry under the enclosing widget never receives actions and stays `not covered`.

### 3.2 Feature Coverage Status Rules (`WidgetFeatureCoverage__BehaviorDescriptor` & `CoverageInfo`)

`CoverageInfo` defines `CoverageStatus` (`WELL_COVERED`, `PARTIAL`, `UNCOVERED`) and a `Summary` string. `WidgetFeatureCoverage.getCoverageInfo()` evaluates `checkValueRefs`:

| Feature Kind | `UNCOVERED` | `PARTIAL` | `WELL_COVERED` |
|---|---|---|---|
| Any feature with `0` refs | `"Feature is uncovered"` | — | — |
| `CheckedFeature` | `0` refs | Distinct-state count differs from the expected count | Exactly 2 distinct states for an ordinary checkbox, or 3 for tri-state. The expected states are checked, unchecked and, for tri-state, intermediate (`null`). |
| `VisibilityFeature` | `0` refs | Only `visible` or only `invisible` covered | Both `visible` and `invisible` covered |
| `EnabledFeature` | `0` refs | Only `enabled` or only `disabled` covered | Both `enabled` and `disabled` covered |
| `TextFeature`, `ToolTipFeature`, `TextColorFeature`, `ImageSourceFeature`, `SelectedEntryFeature`, single-row `SelectedRowFeature` | `0` refs, an empty value sequence, or a first distinct value of `null` | One distinct non-null value | At least 2 distinct values with a non-null first value |
| `ComboBoxEntriesFeature`, `WidgetListRowsFeature`, `WidgetTableRowsFeature`, `WidgetTreeRowsFeature`, multi-row `SelectedRowFeature` | `0` refs, or the scalar “No values” rule after the count check passes | Only one distinct count, including zero, or the scalar rule finds only one distinct value | At least 2 distinct counts, and the pooled entry names or row handles pass the scalar value rule |
| Other features | `0` refs | — | `"expected value range"` |

For example, two checks expecting combo-box entries `[Open]` and `[Closed]` give **partial** coverage. Both expect one entry. Adding a check for `[]` makes the feature **well covered** because the checks now contain two distinct counts (zero and one) and two distinct names. [Feature coverage rules](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.coverage/models/de.vimotest.coverage.behavior.mps#L1882)

### 3.3 Visible Lines of Code Metric (`VisualLinesOfCodeAnalyser`)

`VisualLinesOfCodeAnalyser` computes Visible Lines of Code (VLLC) from the authored test model. The action above displays feature and command coverage. VLLC is available through two static analyser methods. No action, menu entry or editor in the project calls them.

- `calculateVisibleLinesOfCodeForSuite(suite)`: `1` (suite) `+` sum of `calculateVisibleLinesOfCode(scenario)` for all `tests`.
- `calculateVisibleLinesOfCode(scenario)`:
  - `1` (scenario)
  - `+` `dataTable.rows.count` (if `dataTable != null`)
  - `+` `max(1, sum(context.getSemanticStatementCount()))`
  - `+` `max(1, count(actionsWithDescription))`
  - `+` `max(1, sum(assert.getSemanticStatementCount()))`

The action and assertion totals span all When/Then groups in a scenario. Each of the three section minima applies once per scenario. Contexts and assertions count as one semantic statement by default. A `ViewWidgetAssertion` adds one for each `CheckRowBase` descendant of its check. For instance, a scenario with two data rows, one context, one action and a widget assertion containing three check rows contributes `1 + 2 + 1 + 1 + 4 = 9` VLLC. A suite containing only that scenario contributes 10. [VLLC calculation](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.coverage/models/de.vimotest.coverage.plugin.mps#L1733) · [Widget assertion statement count](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.viewmodel.testing/models/de.vimotest.viewmodel.testing.behavior.mps#L7470)

### 3.4 Editor Visualization

- **`ViewModelCoverageAnalysisResult_EditorBuilder_a`**: Displays `"coverage analysis for viewmodel <viewModel.name>"` with an indented, foldable list of `WidgetCoverage` nodes.
- **`WidgetCoverage_EditorBuilder_a`**: If the `widget` has an ancestor `ViewWidget` (e.g., nested inside a container or table column), indents and prefixes it with `"---> <parentWidget.name> /"`, followed by `"widget <alias> <widget.name>"` and its `featureCoverage` and `commandCoverage` lists.
- **`WidgetFeatureCoverage_EditorBuilder_a`**: Displays `"feature: <feature.alias>"` and on an indented new line renders a color-coded status badge plus `CoverageInfo.Summary`:
  - `WELL_COVERED`: `"covered by"` (`WHITE` text on `DARK_GREEN` background)
  - `PARTIAL`: `"partially covered"` (`darkGray` text on `orange` background)
  - `UNCOVERED`: `"not covered"` (`WHITE` text on `red` background)
- **`WidgetCommandCoverage_EditorBuilder_a`**: Displays `"command: <command.alias>"` and on an indented new line either `"covered by <N> command actions"` (`WHITE` on `DARK_GREEN`) when `commandActionRefs` is non-empty, or `"not covered"` (`WHITE` on `red`).
- **`CoverageCheckValueRef_EditorBuilder_a`** / **`CoverageCommandActionRef_EditorBuilder_a`**: Read-only model accessors rendering `WidgetFeatureCheckValue.getThenDescriptionText()` and `ITestScenarioAction.toText()`. Neither the `WidgetFeatureCoverage` nor the `WidgetCommandCoverage` editor includes a cell for `checkValueRefs` / `commandActionRefs`, so these refs are not visible in the report.
- **Navigation**: the `viewModel`, `widget`, `feature` and `command` cells are reference cells, so Go to Declaration (<kbd>Ctrl</kbd>+click) leads back to the ViewModel. The coverage language defines no inspector editors and contributes no highlighting to ViewModel or test editors.
- **Live status, fixed evidence**: the status and summary cells call `getCoverageInfo()` whenever they are rendered. The set of refs is fixed when the analysis runs.

### 3.5 Typesystem, Generator & Plugin Integration

- **Typesystem & Constraints**: The coverage language defines no typesystem validation rules or constraints. The analyser creates the report in an editable temporary model. [Coverage language models](https://github.com/vimotest/mps-vimotest/tree/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.coverage/models)
- **Generator**: `de.vimotest.coverage.generator.templates@generator` contains only an empty `main` `MappingConfiguration`—coverage reports are purely in-IDE analytical models and do not generate target code.
- **Plugin Integration (`Coverage_ApplicationPlugin`)**:
  - Registers `GenerateViewModelCoverageAction_Action` (`"Analyse ViewModel Coverage"`) inside `GenerateViewModelCoverageActionGroup_ActionGroup`, inserted into MPS's `NodeActions_ActionGroup`.
  - Applicable whenever the selected node is a `ViewModel` (`de.vimotest.viewmodel.structure.ViewModel`).
  - Executes `ViewModelCoverageAnalyser.analyse(node)` in a write action and navigates directly to the generated `ViewModelCoverageAnalysisResult` via `EditorNavigator.open(node.getReference())`. The surrounding `new Thread(...).run()` calls `run()` directly, so the analysis runs synchronously on the calling thread.
  - The result root lives in a temporary model (`TemporaryModels`), is never saved, and each run creates a new one.
