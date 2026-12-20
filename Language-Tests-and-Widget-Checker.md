# Language Tests and Widget Checker

The solution `de.vimotest.mpstest` holds the automated tests of the ViMoTest languages themselves: one editor test, one model-checker test over the whole sandbox, two typesystem node tests and one test that runs the **Widget Checker**. The Widget Checker verifies that the widget catalog written in the Widget Meta-DSL (`de.vimotest.widgetdsl.widgets`) and the concepts in the ViewModel and testing languages still match. This page lists every test case, explains how to run them, and documents each check and message of the Widget Checker.

## Test solution `de.vimotest.mpstest`

The solution uses `jetbrains.mps.lang.test` and depends on `de.vimotest.plugin` (for `WidgetChecker`), `de.vimotest.sandbox` (checked by the model-checker test), `de.vimotest.viewmodel.testing`, `MPS.Core`, `MPS.Editor` and `jetbrains.mps.ide.editor`. MPS generates each test root into a JUnit 5 class `<Root>_Test` (`@MPSLaunch`), six test methods in total:

| Model | Test root (concept) | Generated class | Test methods |
|---|---|---|---|
| `de.vimotest.mpstest.editor@tests` | `ViewWidgetAssertionTest` (Editor test case) + fixture `MyViewModel_ViewModel` | `ViewWidgetAssertionTest_Test` | 1 |
| `de.vimotest.mpstest.modelchecks@tests` | `SandboxModelCheckerTests` (Test case) | `SandboxModelCheckerTests_Test` | 1 (`ensureSandboxHasNoWarningsAndErrors`) |
| `de.vimotest.mpstest.node@tests` | `Typesystem_GenericCommandParameterTests` (Test case) | `Typesystem_GenericCommandParameterTests_Test` | 2 |
| `de.vimotest.mpstest.node@tests` | `Typesystem_ViewWidgetCommandTests` (Test case) | `Typesystem_ViewWidgetCommandTests_Test` | 1 |
| `de.vimotest.mpstest.widgetchecks@tests` | `WidgetCheckerTests` (Test case) | `WidgetCheckerTests_Test` | 1 (`ensureWidgetsAreConsistentToMetaDsl`) |

### `editor@tests`: completion in a Then section

`ViewWidgetAssertionTest` opens a feature test suite whose Then section is empty and the caret is placed there, invokes code completion and checks the offered choices. Fixture and test as the editor shows them:

```text
viewmodel MyViewModel_ViewModel with test Test  {
  widgets {
    label MyLabel  Text
  }
  ...
}
```

```text
Editor test case ViewWidgetAssertionTest
before: feature test suite Test for viewmodel MyViewModel_ViewModel  {

  scenario: Test

  given no context

   when do nothing

   then <cell     >
}
code:
  invoke action -> Complete
  assert editor component.getNodeSubstituteChooser().getNumberOfActions() equals 3 ;
  // 2: MyLabel and "verify call"
  assert true editor component.getNodeSubstituteChooser().getCurrentSubstituteAction().getEditorMenuTraceInfo().getMenuDescriptor().getDescription().contains("MyLabel") ;
```

It verifies that the completion menu for a Then assertion offers exactly three entries and that the preselected entry comes from the menu part for the ViewModel's widget `MyLabel`. (The in-code comment still mentions two entries; the assertion expects three.) A changed substitute menu in `de.vimotest.viewmodel.testing` (more or fewer assertion kinds, different ordering) makes this test fail.

### `modelchecks@tests`: the sandbox is error- and warning-free

`SandboxModelCheckerTests.ensureSandboxHasNoWarningsAndErrors` calls `checkModule(de.vimotest.sandbox)`, which runs MPS's model checker on every model of the sandbox with these checkers: `TypesystemChecker`, `NonTypesystemChecker`, `ConstraintsChecker`, `RefScopeChecker`, `TargetConceptChecker2`, `StructureChecker`, `UsedLanguagesChecker`, `SuppressErrorsChecker`. Every report item must have severity `MessageStatus.OK`; the first error **or warning** fails the test with the message, the model name and the node (`NODE: <presentation>/<concept> | ref: <node reference>`).

The sandbox therefore doubles as a regression suite for all checking rules, constraints and scopes: a new rule that flags an existing sandbox node, or a sandbox edit that introduces a warning, breaks the build. See [Sample Sandbox and GenConfigs](Sample-Sandbox-and-GenConfigs).

### `node@tests`: typesystem rules on commands

**`Typesystem_GenericCommandParameterTests`** checks argument checking for a command call in a When step. The test nodes:

```text
viewmodel MyGenericCommandViewModel_ViewModel with test TestSuite  {
  ...
  commands {
    load view model command LoadViewModel {
      int Parameter
    }
  }
}

feature test suite TestSuite for viewmodel MyGenericCommandViewModel_ViewModel  {
  scenario: Scenario
  given no context
   when <check call command LoadViewModel(<check "" has error <no errorRef>>) >
    and <check call command LoadViewModel(0, <check 0 has error tooManyParameters>) >
   then assert nothing
}
```

| Test method | Expects |
|---|---|
| `test_NodeErrorCheck…` | any error on the string argument `""` passed to the `int` parameter (type mismatch) |
| `test_NodetooManyParametersCheck…` | the error of rule `check_OperationCallAction` (language `de.vimotest.viewmodel.testing`) on the surplus last argument: *"Action should have 1 parameters"* |

**`Typesystem_ViewWidgetCommandTests`** contains a ViewModel with a combo box `MyComboBox` whose `Text` feature is not supported, but which has a **fill text** command. It expects the error of rule `check_ViewWidgetCommand` (language `de.vimotest.viewmodel`) on the command: *"Command FillTextCommand needs supported feature: TextFeature"*. A widget command may only exist when the feature it operates on is enabled. See [Commands and Operations](Commands-and-Operations).

### `widgetchecks@tests`: catalog and languages are consistent

```text
test ensureWidgetsAreConsistentToMetaDsl {
  model widgetModel = model-ptr/de.vimotest.widgetdsl.widgets/.resolve(project.getRepository());
  WidgetChecker checker = new  WidgetChecker(widgetModel, project);
  boolean actual = checker.check();
  assert actual;
}
```

The test runs the same `WidgetChecker` that the **Check Widgets** action uses (below) and fails if it reports any inconsistency. It uses a Java `assert`, which is effective because the test JVM runs with `-ea`.

### Running the tests

- **In the IDE**: open the `mps-vimotest` project, make the project, then run a test root, a test model or the whole `de.vimotest.mpstest` solution with MPS's *Run* action from the context menu. Results appear in the MPS test runner.
- **Headless**: `./gradlew mpsTest` (after `./gradlew mpsBuild`). It runs the Ant target `check`, whose `test.runModuleTests` launches MPS with the repository project open (`<project path="${basedir}" />`), the built plugin `de.vimotest`, the ALFI/CppBaseLanguage/CsBaseLanguage plugins, the libraries `tests/de.vimotest.plugin.jar`, `tests/de.vimotest.sandbox.jar`, `tests/de.vimotest.widgetdsl.jar`, and `tests/de.vimotest.mpstest.jar` as test module. Gradle prints one line per test case (`PASS`/`FAIL`/`ERROR`/`SKIP`), moves the `TEST-junit-*.xml` reports to `build/mps-tests/` and fails if any test failed. The editor test needs a display; CI provides it with `Xvfb`. Details: [Build and Headless Generation](Build-and-Headless-Generation#tasks).

## Widget Checker

### What it is

The ViewModel and testing languages contain one concept per widget, per widget check, per feature check value and per command. Many of them are created by the **Generate Widgets** action from the widget catalog in the Widget Meta-DSL. The **Widget Checker** (`WidgetChecker`, class in `de.vimotest.plugin`, model `de.vimotest.plugin.plugin`, virtual folder `checker`) detects drift between the catalog and the languages: a renamed concept, a missing feature link, a wrong virtual package, a missing interface. It does not change anything; it only reports. Background on the catalog and the generator: [Widget Meta-DSL](Widget-Meta-DSL).

It runs in exactly two places:

| Where | How |
|---|---|
| Action **Check Widgets** | Model context menu, in group `ViMoTestActions` (inserted into MPS's model actions at the *Make* position, next to **Generate Widgets**). Enabled only on the model `de.vimotest.widgetdsl.widgets`. |
| Test `WidgetCheckerTests` | `de.vimotest.mpstest.widgetchecks@tests`, so `mpsTest` and CI run it on every build. |

It is not part of the MPS model checker, and editing the catalog does not trigger it. The actions exist only when the `mps-vimotest` project is open, because `de.vimotest.plugin` is not packaged into the IDE plugin.

### Inputs

`WidgetChecker` extends `TargetModelsOperatorBase`, like the widget generators. It reads the catalog model `de.vimotest.widgetdsl.widgets` and indexes, by name, all concept declarations (and behaviors) that are roots of eight target models:

- `de.vimotest.viewmodel.structure`, `.editor`, `.constraints`, `.behavior`
- `de.vimotest.viewmodel.testing.structure`, `.editor`, `.constraints`, `.behavior`

Lookups are purely **by name**, using the same naming functions the generators use:

| Catalog element | Expected concept name | Defined by |
|---|---|---|
| widget `X` | `XWidget` | `WidgetGenerator.getConceptName` |
| widget `X` | `XCheck` | `TestWidgetSupportGenerator.getCheckConceptName` |
| widget `X` | `IXCheckValue` | `TestWidgetSupportGenerator.getCheckInterfaceConceptName` |
| feature `F` | `FCheckValue` | `TestWidgetFeatureSupportGenerator.getCheckValueConceptName` |
| command `C` | `CCommand` | `CommandGenerator.getConceptName` |
| feature reference `F` in a widget | link `fFeature` (first letter lowercased) | |
| sub component `S` in a widget | link `sWidget` / `sWidgets` (many) on the widget concept, `sCheck` / `sChecks` on the check concept | |
| command reference `C` in a widget | link `cCommand` | |

### Checks and messages

`check()` runs six checks in this order and stops at the first failing one (`consistent && …`); within a check, the first problem ends it. So one run reports one inconsistency at a time. All messages are written with MPS's `message` statements (logged under `WidgetChecker`); the overall result is logged at the end.

| # | Check | For each … | Message on failure |
|---|---|---|---|
| 1 | `checkConceptNameAndStructures` | widget definition, its three concepts `XWidget`, `XCheck`, `IXCheckValue` | `WidgetChecker: Concept <name> not found for <widget>` — the concept does not exist |
| | | | `WidgetChecker: <concept> based on <widget> does not contain package name <package>` — the concept's virtual package does not contain the widget's `package` (substring test, so `test.assert.widgets.standard` matches `widgets.standard`) |
| | | | `WidgetChecker: <concept> based on <widget> does not inherit <ViewWidget\|SubComponentViewWidget>` — only for `XWidget`: a sub-component definition must extend `SubComponentViewWidget`, any other widget `ViewWidget` |
| 2 | `checkWidgetFeatureUsages` | feature reference inside a widget | `WidgetChecker: <XWidget> does not contain feature <fFeature>` |
| 3 | `checkWidgetSubComponentsUsages` | sub-component definition | `WidgetChecker: <ParentWidget> does not contain sub component <sWidget(s)>` |
| | | | `WidgetChecker: <ParentWidget> does not inherit IViewWidgetComposite` |
| 4 | `checkWidgetCheckSubChecksUsages` | sub-component definition | `WidgetChecker: <ParentCheck> does not contain sub check <sCheck(s)>` |
| | | | `WidgetChecker: <ParentCheck> does not inherit from IViewWidgetCheckComposite` |
| 5 | `checkCheckValueImplementations` | feature definition `F` and every widget `X` that references it | `Did not find <FCheckValue> in conceptByNameMap` (no `WidgetChecker:` prefix; the check continues and then fails on the interface test) |
| | | | `WidgetChecker: <FCheckValue> does not implement <IXCheckValue>` — reported for every affected widget of that feature before the check fails |
| 6 | `checkCommandsIntegration` | command reference inside a widget | `WidgetChecker: <XWidget> does not contain command <cCommand>` |
| | | | `WidgetChecker: <XWidget>/<link> has invalid command type, expected <CCommand>` — the link exists but targets another concept |
| – | result | | `Widget implementations are consistent` (info) or `Found widget implementation consistency errors` (error); `check()` returns `true`/`false` |

### Example: TextBox

The catalog entry (as the Meta-DSL editor shows it):

```text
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
```

The checker expects, and finds in the languages:

- `TextBoxWidget` (alias `textbox`) in `de.vimotest.viewmodel`, virtual folder `widgets.standard`, extends `ViewWidget`, with child links `textFeature`, `visibilityFeature`, `enabledFeature` and `fillTextCommand : FillTextCommand`.
- `TextBoxCheck` in `de.vimotest.viewmodel.testing`, virtual folder `test.assert.widgets.standard`.
- `ITextBoxCheckValue`, and `TextCheckValue` implementing it (`TextCheckValue` implements `ILabelCheckValue`, `ITextBoxCheckValue`, `ICheckBoxCheckValue`, `IComboBoxCheckValue`, `IButtonCheckValue`, `ITableColumnCheckValue`, `ITreeColumnCheckValue` and `ISingleOrMultiLineStringSupport`).

If someone renamed the link `textFeature` to `text` in the structure, **Check Widgets** would log `WidgetChecker: TextBoxWidget does not contain feature textFeature` and `Found widget implementation consistency errors`, and `WidgetCheckerTests` would fail in CI.

### Acting on findings

1. Run **Check Widgets** on `de.vimotest.widgetdsl.widgets` and read the first `WidgetChecker:` message.
2. Decide which side is right. If the catalog is right (new widget, feature, sub component or command), run **Generate Widgets**; it runs with `regenerate = false`, i.e. it looks up existing roots by name and creates only missing declarations. If the language concept is right, fix the catalog entry (name, package, feature/command references).
3. For problems the generator does not repair (wrong virtual package, wrong super concept, missing `implements` on an existing `…CheckValue`, link targeting the wrong command concept), fix the concept declaration by hand.
4. Re-run **Check Widgets** until it reports `Widget implementations are consistent`, since each run stops at the first problem; then run `WidgetCheckerTests` (or `mpsTest`).

## See also

- [Widget Meta-DSL](Widget-Meta-DSL): the catalog language and the **Generate Widgets** generators
- [API Reference Widgets](API-Reference-Widgets): the widget catalog entries
- [Build and Headless Generation](Build-and-Headless-Generation): `mpsTest` and CI
- [Editor Usability and Checks](Editor-Usability-and-Checks): the checking rules exercised by the sandbox model-checker test
- [Sample Sandbox and GenConfigs](Sample-Sandbox-and-GenConfigs)
