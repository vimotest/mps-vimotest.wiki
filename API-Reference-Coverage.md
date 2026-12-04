# API Reference: `de.vimotest.coverage`

**Language ID (UUID)**: `45198cf2-80c5-4f3a-ba3a-92c8ecda811c`  
**Extended Languages**: `jetbrains.mps.lang.core`  
**Elements**: 6 concepts, 0 interfaces, 0 enumerations

---

## 1. Design Intent

`de.vimotest.coverage` provides **model-level test coverage analysis and visualization** for `ViewModel` definitions against linked `ViewModelFeatureTestSuite`s in `de.vimotest.viewmodel.testing`.

Rather than measuring line coverage on generated Java/C++/C# code, `de.vimotest.coverage` evaluates coverage directly at the **ViewModel abstraction level**:
- Every `ViewWidget` in a `ViewModel` is inspected for its **supported `ViewWidgetFeature`s** (`supported == true`) and **`ViewWidgetCommand`s**.
- All linked `ViewModelFeatureTestSuite`s (resolved via `ViewModel.getLinkedTests()`) are scanned for `WidgetFeatureCheckValue` assertions and `ViewWidgetCommandAction` invocations.
- Coverage results are materialized into an editable temporary MPS model (`ViewModelCoverageAnalysisResult`) and opened immediately in the MPS editor with color-coded status badges (`covered by`, `partially covered`, `not covered`) and value-diversity diagnostics.
- In addition, the plugin package provides `VisualLinesOfCodeAnalyser`, which calculates **Visible Lines of Code (VLLC)**—an LLOC-equivalent structural complexity metric for ViMoTest test suites and scenarios.

---

## 2. Complete Concept Reference

| Name | Kind | Alias | Virtual Package | Extends |
|---|---|---|---|---|
| `ViewModelCoverageAnalysisResult` | concept (rootable) | `coverage result` | — | `BaseConcept` |
| `WidgetCoverage` | concept | `widget coverage` | `coverage` | `BaseConcept` |
| `WidgetFeatureCoverage` | concept | `feature coverage` | `coverage` | `BaseConcept` |
| `WidgetCommandCoverage` | concept | `feature coverage` | `coverage` | `BaseConcept` |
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
- **Intent**: Reference wrapper pointing to a specific `ViewWidgetCommandAction` node inside a `ViewModelFeatureTestSuite`.

---

## 3. Behavior, Typesystem, Editor & Plugin Integration

### 3.1 Coverage Computation (`ViewModelCoverageAnalyser` & `CoverageLookupInfo`)

1. **`ViewModelCoverageAnalyser.analyse(viewModel)`** runs inside an MPS repository write action and creates an editable temporary model (`TemporaryModels.getInstance().createEditable(...)`) importing the `ViewModel`'s module, model, and devkits.
2. **`setupViewModelCoverageBase`**:
   - Traverses all `ViewWidget` descendants of `viewModel` and creates a `WidgetCoverage` node per widget, indexed in `CoverageLookupInfo.widgetCoverageLookup`.
   - For each widget, collects all child `ViewWidgetFeature`s where `supported == true` into `WidgetFeatureCoverage` nodes (`featureCoverageLookup`) and all descendant `ViewWidgetCommand`s into `WidgetCommandCoverage` nodes (`commandCoverageLookup`).
3. **`addCoverageFromTests`**:
   - Retrieves all linked `ViewModelFeatureTestSuite`s via `ViewModel__BehaviorDescriptor.getLinkedTests(...)`.
   - Collects all `WidgetFeatureCheckValue` descendants and maps each via `WidgetFeatureCheckValue.getFeatureToCheck()` to its `WidgetFeatureCoverage`, appending a `CoverageCheckValueRef`.
   - Collects all `ViewWidgetCommandAction` descendants and maps each via `ViewWidgetCommandAction.getCommand()` to its `WidgetCommandCoverage`, appending a `CoverageCommandActionRef`.

### 3.2 Feature Coverage Status Rules (`WidgetFeatureCoverage__BehaviorDescriptor` & `CoverageInfo`)

`CoverageInfo` defines `CoverageStatus` (`WELL_COVERED`, `PARTIAL`, `UNCOVERED`) and a `Summary` string. `WidgetFeatureCoverage.getCoverageInfo()` evaluates `checkValueRefs`:

| Feature Kind | `UNCOVERED` | `PARTIAL` | `WELL_COVERED` |
|---|---|---|---|
| Any feature with `0` refs | `"Feature is uncovered"` | — | — |
| `CheckedFeature` | `0` refs | Missing at least one state (`checked`, `unchecked`, or `intermediate (null)` when `supportsTriState == true`) | All 2 (or 3 for tri-state) states covered |
| `VisibilityFeature` | `0` refs | Only `visible` or only `invisible` covered | Both `visible` and `invisible` covered |
| `EnabledFeature` | `0` refs | Only `enabled` or only `disabled` covered | Both `enabled` and `disabled` covered |
| `TextFeature`, `ToolTipFeature`, `TextColorFeature`, `ImageSourceFeature`, `SelectedEntryFeature`, single-row `SelectedRowFeature` | `0` refs or no non-null values (`"No values"`) | Only `1` distinct value covered (`"Should cover at least 2 different values, but only covered: '...'"`) | `>= 2` distinct values covered |
| `ComboBoxEntriesFeature`, `WidgetListRowsFeature`, `WidgetTableRowsFeature`, `WidgetTreeRowsFeature`, multi-row `SelectedRowFeature` | `0` refs (`>= 2` distinct counts with empty/null entries yields `"No values"`) | `<= 1` distinct item/row count (`"Missing coverage of different count"` — including a single `0`-count check), or `< 2` distinct entry/row-handle values | `>= 2` distinct counts **and** `>= 2` distinct entry/row-handle values |
| Other features | `0` refs | — | `"expected value range"` |

### 3.3 Visible Lines of Code Metric (`VisualLinesOfCodeAnalyser`)

`VisualLinesOfCodeAnalyser` computes VLLC for comparing projectional ViMoTest specifications against textual unit tests:
- `calculateVisibleLinesOfCodeForSuite(suite)`: `1` (suite) `+` sum of `calculateVisibleLinesOfCode(scenario)` for all `tests`.
- `calculateVisibleLinesOfCode(scenario)`:
  - `1` (scenario)
  - `+` `dataTable.rows.count` (if `dataTable != null`)
  - `+` `max(1, sum(context.getSemanticStatementCount()))`
  - `+` `max(1, count(actionsWithDescription))`
  - `+` `max(1, sum(assert.getSemanticStatementCount()))`

### 3.4 Editor Visualization

- **`ViewModelCoverageAnalysisResult_EditorBuilder_a`**: Displays `"coverage analysis for viewmodel <viewModel.name>"` with an indented, foldable list of `WidgetCoverage` nodes.
- **`WidgetCoverage_EditorBuilder_a`**: If the `widget` has an ancestor `ViewWidget` (e.g., nested inside a container or table column), indents and prefixes it with `"---> <parentWidget.name> /"`, followed by `"widget <alias> <widget.name>"` and its `featureCoverage` and `commandCoverage` lists.
- **`WidgetFeatureCoverage_EditorBuilder_a`**: Displays `"feature: <feature.alias>"` and on an indented new line renders a color-coded status badge plus `CoverageInfo.Summary`:
  - `WELL_COVERED`: `"covered by"` (`WHITE` text on `DARK_GREEN` background)
  - `PARTIAL`: `"partially covered"` (`darkGray` text on `orange` background)
  - `UNCOVERED`: `"not covered"` (`WHITE` text on `red` background)
- **`WidgetCommandCoverage_EditorBuilder_a`**: Displays `"command: <command.alias>"` and on an indented new line either `"covered by <N> command actions"` (`WHITE` on `DARK_GREEN`) when `commandActionRefs` is non-empty, or `"not covered"` (`WHITE` on `red`).
- **`CoverageCheckValueRef_EditorBuilder_a`** / **`CoverageCommandActionRef_EditorBuilder_a`**: Read-only model accessors rendering `WidgetFeatureCheckValue.getThenDescriptionText()` and `ITestScenarioAction.toText()`.

### 3.5 Typesystem, Generator & Plugin Integration

- **Typesystem & Constraints**: `TypesystemDescriptor` is empty; `de.vimotest.coverage` defines no typesystem validation rules or constraints (reports are read-only derived ASTs in temporary models).
- **Generator**: `de.vimotest.coverage.generator.templates@generator` contains only an empty `main` `MappingConfiguration`—coverage reports are purely in-IDE analytical models and do not generate target code.
- **Plugin Integration (`Coverage_ApplicationPlugin`)**:
  - Registers `GenerateViewModelCoverageAction_Action` (`"Analyse ViewModel Coverage"`) inside `GenerateViewModelCoverageActionGroup_ActionGroup`, inserted into MPS's `NodeActions_ActionGroup`.
  - Applicable whenever the selected node is a `ViewModel` (`de.vimotest.viewmodel.structure.ViewModel`).
  - Executes `ViewModelCoverageAnalyser.analyse(node)` in a write action and navigates directly to the generated `ViewModelCoverageAnalysisResult` via `EditorNavigator.open(node.getReference())`.
