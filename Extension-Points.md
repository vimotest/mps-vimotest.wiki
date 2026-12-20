# Extension Points

ViMoTest is a family of MPS languages, and most of its vocabulary is defined against interfaces and abstract concepts rather than closed lists. A language engineer can add new Given contexts, When actions, Then assertions, widget check values, widgets with their features and commands, dependency kinds and name bindings in an extension language, and the existing editors, scopes and generators pick them up. This page lists the extension points, what a new sub-concept has to provide (structure, behavior, editor, generator), and which built-in concept to copy from.

## Overview

| Extension point | Interface / abstract concept | Language | What you get for free | Built-in to copy |
|---|---|---|---|---|
| [Given context](#custom-given-context) | `ITestScenarioContext` | `de.vimotest.viewmodel.testing` | Given completion, naming, context references, a `Set…()` setter on the Test Environment | `DataPathContext`, `SimpleStringContext`, `DependencyStubContext` |
| [Tabular data context](#custom-tabular-data-context) | `IDataTable` (+ `ITestScenarioContext`) | `de.vimotest.viewmodel.testing` | table editor model, column-count check and quick fix, row/column intentions | `DataTableContext` |
| [When action](#custom-when-action) | `ITestScenarioAction` | `de.vimotest.viewmodel.testing` | When completion, helper method generation | `ClickCommandAction`, `DependencyOperationCallAction` |
| [Widget command action](#widget-command-actions) | `ViewWidgetCommandAction` | `de.vimotest.viewmodel.testing` | command completion per widget, generic call generation | `ClickCommandAction`, `FillTextCommandAction` |
| [Operation call action](#operation-call-actions) | `OperationCallAction` | `de.vimotest.viewmodel.testing` | argument-count check + quick fix, argument type inference | `ParameterizedCommandCallAction` |
| [Then assertion](#custom-then-assertion) | `ITestScenarioAssertion` | `de.vimotest.viewmodel.testing` | Then completion, helper generation, Test Environment hook | `ViewModelFieldAssertion`, `DependencyCallAssertion` |
| [Widget check value](#custom-check-value) | `WidgetFeatureCheckValue` + `I<Widget>CheckValue` | `de.vimotest.viewmodel.testing` | feature-support filtering, duplicate check | `TextColorCheckValue`, `EnabledCheckValue` |
| [Widget, feature, command](#widgets-features-and-commands-via-the-meta-dsl) | `ViewWidget`, `ViewWidgetFeature`, `ViewWidgetCommand`, `ViewWidgetCheck` | `de.vimotest.viewmodel`, `…testing` | scaffolding from the Widget Meta-DSL | existing widgets in `de.vimotest.widgetdsl.widgets` |
| [ViewModel command](#parameterized-viewmodel-commands) | `AbstractParameterizedCommand` | `de.vimotest.viewmodel` | usable in **call command** with arguments | `GenericViewModelCommand`, `LoadCommand` |
| [Dependency kind](#custom-dependency-definitions) | `IDependencyDefinition` | `de.vimotest.viewmodel` | dependency getter, spy, call/stub/verify in tests | `StandardDependency`, `ViewCallbackDependency` |
| [Name bindings](#type-and-name-bindings) | `ICustomizableTypeInfo`, `ICanHaveCustomOperationName` | `de.vimotest.types`, `de.vimotest.viewmodel` | custom type/file/namespace/operation names | see [Name Bindings](Name-Bindings) |

Two mechanisms make most of this work without touching the base languages:

- **Wrapping substitute menus.** The Given, When and Then wrappers (`GivenDescriptionWithContext`, `WhenDescriptionWithAction`, `ThenDescriptionWithAssert`) wrap the *default* substitute menu of `ITestScenarioContext`, `ITestScenarioAction` and `ITestScenarioAssertion`. Any concrete sub-concept that is visible in the model (its language is used) appears in the completion of the corresponding slot.
- **Polymorphic generator rules.** The testing generator dispatches on the interfaces and abstract concepts: the When helper body is the reduced action (`$COPY_SRC$` of `action`), the Then helper body is the reduced assertion, and context arguments come from template switches with a default. To add generator support from another language, write reduction rules for your concepts and, where a switch is used, a template switch that **extends** the built-in switch (MPS `template switch … extends …`; the built-in switches extend `<none>`).

## Custom Given context

**Interface:** `ITestScenarioContext` (`test.context`; extends `INamedConcept`, `ISmartReferent`; property `customTestContextTypeName`).

| Aspect | What to provide |
|---|---|
| Structure | A concept that extends `BaseConcept` and implements `ITestScenarioContext`, with the children/properties that hold your setup data. |
| Behavior | All methods have defaults. Override `getTestContextType()` to choose the setter suffix (default: concept name, so the setter is `Set<ConceptName>`); override `representContentAsString()` to derive an implicit name from the content (default: TextGen output or the names/string values in the subtree, else the concept name); optionally `getEffectiveContextName()` and `getSemanticStatementCount()` (default 1, read by the coverage plugin's `VisualLinesOfCodeAnalyser`, see [Coverage Analysis](Coverage-Analysis)). |
| Editor | Start with the editor component `ITestScenarioContext_name_EC` (renders `name =` when a name is set), then your content. Put `ITestScenarioContext_customTestContextTypeName_Inspector_EC` and `ITestScenarioContext_name_Inspector_EC` into the Inspector. |
| Generator | Optional cases in three template switches of the testing generator: `switch_ITestScenarioContext_TestEnvironment_Parameters` (formal parameter of the setter), `switch_ITestScenarioContext_Expression` (argument passed by the Given helper), `switch_ITestScenarioContext_Definition` (a field on the test class, mapped with label `ITestScenarioContext_NamespaceDefinition`). |

Without any generator cases the switches abandon the input, so a new context still produces a **parameterless** setter `Set<Type>()` on the Test Environment and a Given helper that calls it. This is exactly how `DependencyStubContext` is generated. Context references (`ContextReference`) to your context work without changes because their scope is every `ITestScenarioContext` in the suites of the same ViewModel.

Recipe:

1. Copy `DataPathContext` (no field, literal argument) or `SimpleStringContext` (field + argument).
2. Implement `ITestScenarioContext`; set an alias so it reads well in the Given slot.
3. Override `representContentAsString()` so that unnamed contexts get a meaningful helper name.
4. Add switch cases for the parameter and the argument (and a field definition if the value is large).
5. Implement the new `Set<Type>(…)` in your Test Environment.

Concretely: a hypothetical `JsonFileContext` with `getTestContextType()` returning `"JsonFile"` and a parameter case `in json : String` makes every suite that uses it declare `public abstract void SetJsonFile(String json);` in `<ViewModel>TestEnvironment`, shared by all JSON contexts of the ViewModel unless an author sets `customTestContextTypeName`.

## Custom tabular data context

**Interface:** `IDataTable` (`test.context.datatable`; behavior `getHeadersRow()`, `getRows()`, both abstract). Implement it together with `ITestScenarioContext` (as `DataTableContext` does) to reuse the table editor model `DataTableTableModel`, the checking rule `check_IDataTable_NonTypesystemRule` with the quick fix `fix_IDataTable_columns_QuickFix` (every row must have as many cells as the header), and the intentions **Delete Column**, **Clone Row** and **Delete Row**. Serialization is up to your generator; `DataTableContextSerializer` in the testing generator shows the three built-in formats ([Data-Driven Test Scenarios](Data-Driven-Test-Scenarios#3-data-table-context-a-whole-table-as-one-given)).

## Custom When action

**Interface:** `ITestScenarioAction` (`test.actions.base`; one abstract behavior method `toText()`).

| Aspect | What to provide |
|---|---|
| Structure | A concept implementing `ITestScenarioAction`. |
| Behavior | `toText()`: the readable clause text; it becomes the When helper name (`when_<toText>`) and part of long test case names. |
| Editor | Any editor; the When wrapper adds the optional surrounding text cells. |
| Generator | A reduction rule from your concept to ALFI statements. The When helper is generated by `reduce_Operation_WhenDescriptionWithContext` as `public when_…() { $COPY_SRC$ action }`, so your rule runs in a context where the test class attributes `sut` and `testEnvironment` exist (mapping labels `ViewModelFeatureTestSuite_Sut_AttributeDefinition`, `ViewModelFeatureTestSuite_TestEnvironment_AttributeDefinition`). |

Copy `reduce_DependencyOperationCallAction` (calls through `testEnvironment`) or `reduce_ViewWidgetCommandAction` (calls the SUT).

### Widget command actions

**Abstract concept:** `ViewWidgetCommandAction` (`test.actions.base.base`; reference `widget → ViewWidget`).

- Override `canReferenceWidget(widget)` to restrict the widgets (default `true`), and optionally `getCommandDisplayName()` (default: the concept alias).
- Implement `toText()`.
- The action must map to a `ViewWidgetCommand` concept in `CommandConceptMappingHelper` (both directions). The helper is generated by the Meta-DSL scaffolding (below); the substitute menu of `ViewWidgetCommandAction` uses it to offer `<command> <widget>` for every non-row-based command of the ViewModel, and the menu of `RowBasedViewWidgetCommandAction` does the same for row-based commands. A new widget action is therefore automatically usable inside a **row action**.
- Generation: the reduction rule `reduce_ViewWidgetCommandAction` applies to all sub-concepts and calls the command's generated operation on the SUT. Arguments come from `switch_CommandActionParameters`, whose default is *no argument*; add a case if your command has a parameter (copy the `FillTextCommandAction` case).

### Operation call actions

**Abstract concept:** `OperationCallAction` (`test.actions.base.base`). Implement the abstract behavior methods `getTargetOperation()`, `getArguments()` and `createNewArguments()` and add a `PositionalTuple` child for arguments. You inherit `toText()` (operation name), the argument-count check `check_OperationCallAction_NonTypesystemRule` with quick fix, and the inference rule `typeof_OperationCallAction_InferenceRule`. Restrict argument expressions with `AlfiExpressionScopingHelper.isSupportedExpressionConcept` in a `canBeAncestor` constraint, as the built-in actions do.

## Custom Then assertion

**Interface:** `ITestScenarioAssertion` (`test.assert`).

| Behavior method | Default | Purpose |
|---|---|---|
| `toText()` | abstract | Clause text and Then helper name. |
| `getEffectiveTestAssertionTypeName()` | concept name | Key for Test Environment hook operations (one per distinct value per ViewModel). |
| `getSemanticStatementCount()` | 1 | Statement count used by the coverage plugin (`VisualLinesOfCodeAnalyser`). |

Generator: a reduction rule to ALFI statements (the Then helper is `public then_…() { $COPY_SRC$ assert }`). If your assertion needs something from the Test Environment (for example an accessor to a recorder), add a case to **`switch_TestAssertion_TestEnvironment_additionalOperation`**. This switch is intentionally empty; its documentation says it is a hook for language engineers to insert operations needed by custom assertions. The environment template loops over one representative assertion per distinct `getEffectiveTestAssertionTypeName()` and applies the switch, mapping the result with label `ITestScenarioAssertion_TestEnvironment_Additional_OperationDefinition`. Built-in assertions are described in [Test Assertions (Then)](Test-Assertions-Then).

## Custom check value

Widget assertions consist of a widget check (`ViewWidgetCheck` sub-concept such as `LabelCheck`) whose `checks` child accepts the widget's marker interface (`ILabelCheckValue`, `IButtonCheckValue`, …, all extending `IWidgetCheckValue`). A check value is a sub-concept of **`WidgetFeatureCheckValue`** (`test.assert._checkvalues`) that implements one or more of these marker interfaces; implementing an interface makes the value available in that widget's check.

| Aspect | What to provide |
|---|---|
| Structure | Extend `WidgetFeatureCheckValue`, implement the `I<Widget>CheckValue` interfaces, add the expected-value property or child. |
| Behavior | `getFeatureToCheck()` (abstract): the `ViewWidgetFeature` of the checked widget. Optional: `getThenDescriptionText()`, `supportMultipleOccurencesInCheck()` (default false; otherwise the checker rejects a second occurrence in the same check), `initializedByEditor()`. |
| Constraints | Inherited: the value can only be added if `ViewWidgetCheck.isFeatureSupported(...)` is true for the widget, i.e. the feature is marked supported on the widget. |
| Generator | A case in `switch_ViewWidgetCheckValue` producing the assertion statement; `reduce_CheckValue_PropertyGetter` yields the getter call. The switch default ignores unknown values, so without a case no assertion is generated. |

Copy `TextColorCheckValue` (string expectation, `AssertEqualWithMessage`) or `EnabledCheckValue` (boolean). See [Test Assertions (Then)](Test-Assertions-Then) for the user view.

## Widgets, features and commands via the Meta-DSL

New widget types are described in the **Widget Meta-DSL** (`de.vimotest.widgetdsl`: **widget** `WidgetDefinition`, **feature** `WidgetFeatureDefinition`, **command** `CommandDefinition`, with feature/command references and sub-components); the built-in widgets are defined in `de.vimotest.widgetdsl.widgets`. The Meta-DSL's own generator is empty. Instead, the plugin action **Generate Widgets** (`de.vimotest.plugin`) creates the concept scaffolding in the ViMoTest languages for definitions that do not exist yet:

| From | Scaffolded concept | Extends | Virtual package |
|---|---|---|---|
| feature `<F>` | `<F>Feature` | `ViewWidgetFeature` | `features` |
| widget `<W>` | `<W>Widget` | `ViewWidget` | – |
| widget `<W>` | `<W>Check`, interface `I<W>CheckValue` | `ViewWidgetCheck` / `IWidgetCheckValue` | test language |
| feature `<F>` | `<F>CheckValue` | `WidgetFeatureCheckValue` | `test.assert._checkvalues` |
| command `<C>` | `<C>Command` + behavior | `ViewWidgetCommand` | `commands` |
| command `<C>` | `<C>CommandAction` + behavior (`canReferenceWidget` for the widgets that declare the command) | `ViewWidgetCommandAction` | `test.actions` |
| all | `WidgetConceptMappingHelper`, `CommandConceptMappingHelper` | – | – |

Editors are created as overrides of shared editor components. Generator rules (ViewModel class members, ALFI assertions and calls) are **not** scaffolded and must be added by hand as described in the sections above. The **Check Widgets** action compares the definitions with the language implementation. Details: [Widget Meta-DSL](Widget-Meta-DSL), [Language Tests and Widget Checker](Language-Tests-and-Widget-Checker).

## Parameterized ViewModel commands

Commands that take arguments derive from **`AbstractParameterizedCommand`** (`de.vimotest.viewmodel`, virtual package `commands.base`; implements `ICommand`, contents `IStructContent`). Built-ins: `LoadCommand`, `GenericViewModelCommand`. Any sub-concept is in scope of the When action **call command** (`ParameterizedCommandCallAction.targetCommand`), which takes its parameters from `getDefinedParameters()`. Definition side and generated ViewModel operations: [Commands and Operations](Commands-and-Operations).

## Custom dependency definitions

**Interface:** `IDependencyDefinition` (`de.vimotest.viewmodel`, virtual package `dependencies`; implements `IDependencySectionContent`, `IReferenceableDependency`, `IValidViMoIdentifier`; properties `supportsSpying`, `namespace`; child `operations : DependencyOperation`). Built-ins: `StandardDependency`, `ViewCallbackDependency`; a ViewModel can also be referenced as a dependency through `DependencyRef`.

| Behavior method | Kind | Meaning |
|---|---|---|
| `getDependency()` (from `IDependencySectionContent`) | virtual | The referenceable dependency behind a section entry. |
| `isInRegistry()` | virtual | `true` if the entry is placed inside a `DependencyRegistry`. |
| `getOperations()` (from `IReferenceableDependency`) | virtual | Operations offered to tests (call, stub, verify). |
| `getDependencyNamespace()` | public | Namespace used for generation. |

The testing generator handles every `IReferenceableDependency` polymorphically: one abstract getter per dependency on the Test Environment (`switch_IDependencySectionContent_TestEnvironment_getDependency`, inheritors on), a spy class if `supportsSpying` is set (`root_mapping_DependencySpy`, inheritors on), and the call/stub/verify scopes use `getOperations()` and `IOperation.getDefinedParameters()/getDefinedResults()`. What a new kind must add is the ViewModel-side generation of its type; see [Dependencies and View Callbacks](Dependencies-and-View-Callbacks).

## Type and name bindings

Concepts that implement **`ICustomizableTypeInfo`** (`de.vimotest.types`: `ICanHaveCustomTypeName`, `ICanHaveCustomFileName`, `ICanHaveCustomNamespace`) accept the **Custom Type Name Binding**, **Custom File Name Binding** and the `namespace` property; widget commands (`ViewWidgetCommand`) implement `ICanHaveCustomOperationName` for **Custom Operation Name Binding**. Implement these interfaces on your own generated elements to give users the same renaming options. `ViewModelFeatureTestSuite` implements `ICustomizableTypeInfo`, which is why a test class name can be bound. Details and precedence rules: [Name Bindings](Name-Bindings).

## See also

- [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL) · [Test Contexts (Given)](Test-Contexts-Given) · [Test Actions (When)](Test-Actions-When) · [Test Assertions (Then)](Test-Assertions-Then)
- [Widget Meta-DSL](Widget-Meta-DSL) · [Commands and Operations](Commands-and-Operations) · [Dependencies and View Callbacks](Dependencies-and-View-Callbacks) · [Name Bindings](Name-Bindings)
- [Architecture and Generation Pipeline](Architecture-and-Generation-Pipeline) · [Testing API](API-Reference-Testing)
