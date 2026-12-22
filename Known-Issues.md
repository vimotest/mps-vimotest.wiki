# Known Issues

This page collects the current limitations of the ViMoTest generators and tooling in one place, for test authors, integrators and language engineers. Each entry names the affected targets, shows what the checked-in sandbox output looks like, explains the impact and gives a workaround where one exists. The topic pages mention these issues briefly and link here.

| Area | Issue | Targets |
|---|---|---|
| Generated tests | [Java integer assertions compare the value with itself](#java-integer-assertions-compare-the-value-with-itself) *(fixed in [mps-alfi `3ff1c2e`](https://github.com/vimotest/mps-alfi/commit/3ff1c2e), [mps-alfi#18](https://github.com/vimotest/mps-alfi/issues/18); regenerated in `4008bf3`)* | Java |
| Generated tests | [Argument checks over all calls read an invalid index](#argument-checks-over-all-calls-read-an-invalid-index) *(fixed in `e4a6b16`, [#29](https://github.com/vimotest/mps-vimotest/issues/29))* | Java, C++, C# |
| Generated tests | [Call verification at a fixed index needs one extra call](#call-verification-at-a-fixed-index-needs-one-extra-call) *(fixed in `e4a6b16`, [#29](https://github.com/vimotest/mps-vimotest/issues/29))* | Java, C++, C# |
| Generated tests | [Call count ranges accept an upper bound below the lower bound](#call-count-ranges-accept-an-upper-bound-below-the-lower-bound) | all |
| Generated tests | [ViewModel spies do not record calls](#viewmodel-spies-do-not-record-calls) *(fixed in `637cc37`, [#30](https://github.com/vimotest/mps-vimotest/issues/30))* | Java, C++, C# |
| Generated tests | [Dependency stub values are not generated](#dependency-stub-values-are-not-generated) | all |
| Generated tests | [Data-driven tests get an extra ITestScenarioContext Given](#data-driven-tests-get-an-extra-itestscenariocontext-given) | all |
| Generated tests | [Data table JSON and XML values are not strictly formatted](#data-table-json-and-xml-values-are-not-strictly-formatted) | all |
| Generated ViewModel code | [Parameter objects are generated for commands without parameters](#parameter-objects-are-generated-for-commands-without-parameters) | all |
| Generated ViewModel code | [C# tri-state checkbox getter never returns null](#c-tri-state-checkbox-getter-never-returns-null) | C# |
| Generated ViewModel code | [Row-based widget commands always take an integer row index](#row-based-widget-commands-always-take-an-integer-row-index) | all |
| Generated ViewModel code | [Setter names in property name bindings have no effect](#setter-names-in-property-name-bindings-have-no-effect) | all |
| Generated ViewModel code | [Abstract ViewModels leave encapsulated record classes without fields](#abstract-viewmodels-leave-encapsulated-record-classes-without-fields) | all |
| ViewModel language | [View callbacks in a dependency registry have no name](#view-callbacks-in-a-dependency-registry-have-no-name) | – |
| Meta-DSL plugin | [New command concepts get the name of their behavior](#new-command-concepts-get-the-name-of-their-behavior) | – |
| Meta-DSL plugin | [Widget command links stay empty when widget and command are created together](#widget-command-links-stay-empty-when-widget-and-command-are-created-together) | – |
| Meta-DSL plugin | [Hand-made roots without a name are created again](#hand-made-roots-without-a-name-are-created-again) | – |
| Meta-DSL plugin | [Edits in the concept mapping helpers are overwritten](#edits-in-the-concept-mapping-helpers-are-overwritten) | – |
| Build and CI | [Generated sandbox tests are not executed in CI](#generated-sandbox-tests-are-not-executed-in-ci) | Java, C++, C# |
| Build and CI | [C++ output of recordAsClass is not compiled](#c-output-of-recordasclass-is-not-compiled) | C++ |

"All" means every output of the multi-target plan, including the ALF text.

## Generated tests

### Java integer assertions compare the value with itself

**Status:** **Fixed** in upstream [vimotest/mps-alfi#18](https://github.com/vimotest/mps-alfi/issues/18) (commit `3ff1c2e`, release `2026.2.1`) and picked up in `mps-vimotest` commit `4008bf3` (release `2026.2.1`), which regenerated the 6 affected sandbox Java test suites. `addJavaPrimitiveBoxingToAssertStatements` now boxes `it.expected` (`<Boxed>.valueOf(it.expected)`) instead of `it.actual`.

**Targets (historically):** Java. The ALF text, C++ and C# compare with the expected literal. Tracked upstream in [vimotest/mps-alfi#18](https://github.com/vimotest/mps-alfi/issues/18).

Where an integer expectation is compared with an integer getter, the Java backend passes the actual value as the expected value. Field pattern `MyInt == 42` in `LowLevelFields_ViewTests`:

```java
// Java (LowLevelFields_ViewTests_Test.java)
Assert.assertEquals("Expected field 'MyInt' has numeric value <42>, ...",
    Integer.valueOf(this.sut.getMyInt()), this.sut.getMyInt());
```
```cpp
// C++ (widgetassertions/LowLevelFields_ViewTests.cpp)
EXPECT_EQ(42, this->sut->getMyInt()) << ...;
```

**Impact:** the Java assertion always passes. Affected are integer field patterns, integer row-handle checks (`getRowIndex()`), the selected row of index-based list, table and tree views, and tree depth and parent-index checks (`ListViews_ViewTest_Test.java`, `TableViews_ViewTest_Test.java`, `TreeViews_ViewTest_Test.java`). Row counts and string values are compared correctly.

**Workaround:** none in the model. Rely on the C++ or C# tests for integer expectations, or review the Java assertions by hand.

See: [Test Assertions (Then)](Test-Assertions-Then#field-assertions), [Pattern Language](Pattern-Language).

### Argument checks over all calls read an invalid index

**Status:** **Fixed** in commit `e4a6b16` ([vimotest/mps-vimotest#29](https://github.com/vimotest/mps-vimotest/issues/29)). `reduce_DependencyCallAssertion` now starts the loop at `1` (`1 .. size()`), so generated Java, C++, and C# iterate `for (int callInfoIndex = 1; callInfoIndex <= ...; callInfoIndex++)` and read `callInfoIndex - 1` starting at index `0`.

**Targets (historically):** Java, C++, C# (the ALF text contains the source loop).

In the count and range modes of `verify called`, the argument values are checked for every recorded call when at least one argument has a concrete value. The ALF loop `for ( callInfoIndex in 0 .. size )` uses 1-based access; every backend renders it as a loop from `0` to `size` inclusive that reads element `callInfoIndex - 1`:

```csharp
// C# (dependencies/calls/VerifyDependencyCallViewModelTests.cs)
for (int callInfoIndex = 0; callInfoIndex <= spy.LogCallInfos.Count; callInfoIndex++)
{
    var callInfo = spy.LogCallInfos[callInfoIndex - 1];
    ...
}
```

**Impact:** the first iteration reads index `-1` (Java `get(-1)`, C++ `at(-1)`, C# `[-1]`), so such a verification ends with an index error instead of passing, whatever calls were recorded. The same loop appears for the ViewModel dependency in `ViewModelDependency_ViewModelTests`.

**Workaround:** use `any` for all arguments; then only the call count is checked.

See: [Test Assertions (Then)](Test-Assertions-Then#dependency-call-verification), [Dependencies and View Callbacks](Dependencies-and-View-Callbacks).

### Call verification at a fixed index needs one extra call

**Status:** **Fixed** in commit `e4a6b16` ([vimotest/mps-vimotest#29](https://github.com/vimotest/mps-vimotest/issues/29)). Both index-guard branches in `reduce_DependencyCallAssertion` now use `<=` instead of `<`, so `[3]` passes with 3 recorded calls.

**Targets (historically):** Java, C++, C#.

The form `[3]` reads the third recorded call (`get(3 - 1)`), but its guard requires more than three calls:

```java
// Java (VerifyDependencyCallViewModelTests_Test.java)
if (3 < spy.LogCallInfos.size()) {
  LoggerSpy.LogCallInfo callInfo = spy.LogCallInfos.get(3 - 1);
  ...
} else {
  Assert.assertTrue("Expected a call to Logger.Log at index [3], but it was only called ...", false);
}
```

**Impact:** with exactly three recorded calls the test fails although the third call exists.

**Workaround:** none in the model; the check passes once at least one more call is recorded.

See: [Test Assertions (Then)](Test-Assertions-Then#dependency-call-verification).

### Call count ranges accept an upper bound below the lower bound

**Targets:** all (editor check).

The constraint on `atMostCount` of a `verify called` assertion only rejects negative values in range mode; it compares with `atLeastCount` only when range mode is off. A range such as `[6..3 times]` is accepted without an error.

**Impact:** the generated test checks "at least 6" and "at most 3" and can never pass.

**Workaround:** check the bounds of every range by hand.

See: [Test Assertions (Then)](Test-Assertions-Then#dependency-call-verification).

### ViewModel spies do not record calls

**Status:** **Fixed** in commit `637cc37` ([vimotest/mps-vimotest#30](https://github.com/vimotest/mps-vimotest/issues/30)). `root_mapping_DependencySpy` now computes operation names via `ViewModelGeneratorNameHelper` (`getOperationName` / `getOperationNameForParameterizedCommand`, falling back to `node.name`), so generated Java (`@Override`), C++ (`override`), and C# (`override`) spies override ViewModel methods such as `loadViewModel`.

**Targets (historically):** Java, C++, C#.

For a ViewModel used as a dependency with **supports call tracking (spy)**, the spy declares its recording method under the modeled command name, while the ViewModel method uses the generated operation name. The spy method therefore does not override the ViewModel method:

```java
// Java (dependencies/SimpleDependency_ViewModel.java)
public void loadViewModel(String Path) { }

// Java (dependencies/SimpleDependency_ViewModelSpy.java)
public class SimpleDependency_ViewModelSpy extends SimpleDependency_ViewModel {
  public void LoadViewModel(String Path) { /* records the call, forwards to wrapped */ }
}
```

The same mismatch exists in C++ (`virtual void LoadViewModel(std::string Path);` vs. `virtual void loadViewModel(std::string Path);`) and C#. The generated test calls the ViewModel method: `this.testEnvironment.getSimpleDependency_ViewModel().loadViewModel("MyPath");`.

**Impact:** calls through the ViewModel API reach the empty base method of the spy; they are neither recorded in `LoadViewModelCallInfos` nor forwarded to the wrapped instance. A `verify called` on the ViewModel dependency fails. Spies of standard dependencies and view callbacks are not affected, because their method names match.

**Workaround:** in the hand-written Test Environment, return a subclass of the spy that overrides `loadViewModel` and delegates to `LoadViewModel`.

See: [Dependencies and View Callbacks](Dependencies-and-View-Callbacks#call-tracking-spies).

### Dependency stub values are not generated

**Targets:** all.

A `DependencyStubContext` (Given) models result values for a dependency operation. The generated suite only calls a parameterless setter; the modeled values (in the sandbox the value `enumvalue` for `AskForEnum` in `ViewDependencyViewModelTests`) appear in no generated file:

```java
// Java (ViewDependencyViewModelTests_Test.java)
public void given_DependencyStubContext() {
  this.testEnvironment.SetDependencyStubContext();
}
```

**Impact:** the stub values only document the intended behavior; the dependency returns whatever the Test Environment implementation returns.

**Workaround:** configure the stub in the Test Environment implementation of `SetDependencyStubContext()`. Set `customTestContextTypeName` on the context to get a distinct setter per stubbed situation.

See: [Test Contexts (Given)](Test-Contexts-Given#dependency-stub-context-and-stub-values).

### Data-driven tests get an extra ITestScenarioContext Given

**Targets:** all.

The preprocessing template that expands a scenario data table adds a second Given clause with an empty abstract `ITestScenarioContext` to every expanded scenario:

```java
// Java (DataDrivenViewModel_DataDrivenTests_DataDrivenTable_DataDriven_Tests_Test.java)
public void test_DataDrivenTable_Max_22_..._given_Person_name_Max_age_22_and_ITestScenarioContext_when_...() {
  ...
  this.given_ITestScenarioContext();
```

**Impact:** every data-driven test name contains `_and_ITestScenarioContext_`, and the Test Environment gets an extra abstract method `SetITestScenarioContext()` (C++: `virtual void SetITestScenarioContext() = 0;`).

**Workaround:** implement `SetITestScenarioContext()` as an empty method.

See: [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios).

### Data table JSON and XML values are not strictly formatted

**Targets:** all; the value is the same string in every target.

A `DataTableContext` with generation mode JSON or XML passes the table as one string. The JSON form has unquoted keys; in the XML form every cell text is followed by four spaces and every `<DataRow>` also contains the row in pipe format:

```java
// Java (DataTableContext_ViewTests_Test.java)
private String dataTableToJson = "[ { id:\"0\", name:\"A\" } ]";
private String dataTableToXml = "<Data>\n  <DataRow>\n    <id>0    </id>\n    <name>A    </name>\n| 0 | A |\n  </DataRow>\n</Data>";
```

**Impact:** a strict JSON parser rejects the value; an XML reader sees trailing spaces in the cell values and mixed text content in each row.

**Workaround:** parse JSON with a lenient parser (the [Task Manager sample](Sample-TaskManager) uses Gson), and trim cell texts and ignore the text content of `<DataRow>` when reading XML.

See: [Data-Driven Test Scenarios](Data-Driven-Test-Scenarios).

## Generated ViewModel code

### Parameter objects are generated for commands without parameters

**Targets:** all.

With the switch **use parameter objects for command parameters** (`useParameterObjects`), the ViewModel command template (`reduce_Base_Command`) checks only the switch. The test generator passes a parameter object only when the command or action has parameters:

```java
// testing generator (QueriesGenerated.java, simplified): condition for passing a parameter object
GenerationConfigHelper.generateParameterObjects(node) && hasParameters(node)
// ViewModel generator, reduce_Base_Command: condition for the parameters argument
GenerationConfigHelper.generateParameterObjects(node)
```

**Impact:** a click command, or a load or generic command without **has parameters**, is declared with a single `parameters` argument, while the generated test calls it without an argument. The sandbox model `de.vimotest.generationConfig.parameterObject` has no such command, so there is no checked-in output for this case.

**Workaround:** keep ViewModels with parameterless commands in a model whose generation config does not set the switch; the config applies per model.

See: [Generation Config](Generation-Config), [Commands and Operations](Commands-and-Operations).

### C# tri-state checkbox getter never returns null

**Targets:** C#. Java returns the `Boolean` field unchanged.

For a checkbox with tri-state support the C# field and getter are `bool?`, but the getter converts the value:

```csharp
// C# (widgetassertions/CheckBoxes_ViewModel.cs)
private bool? isMyFlagTriStateCheckBoxChecked;

public virtual bool? getIsMyFlagTriStateCheckBoxChecked()
{
    return this.isMyFlagTriStateCheckBoxChecked == true;
}
```

**Impact:** the generated getter returns `false` for the indeterminate state, so an "is indeterminate (null)" expectation fails against the generated implementation.

**Workaround:** override the getter (it is `virtual`) in the hand-written ViewModel.

See: [Widgets and Sub-Components](Widgets-and-Sub-Components).

### Row-based widget commands always take an integer row index

**Targets:** all.

A command on a widget inside a row (for example a button in a list row) always gets the parameter `rowIndex` of type integer, independent of the row handle kind of the enclosing list, table or tree. In `ListViews_ViewModel` the rows of `MyButtons` have a string handle, but the command still takes an index:

```java
// Java (widgetassertions/ListViews_ViewModelMyButtonsRow.java)
private String RowHandle;
// Java (widgetassertions/ListViews_ViewModel.java)
public void buttonsButtonClicked(Integer rowIndex) { }
```

C++ and C# generate `int rowIndex`.

**Impact:** the implementation receives the position of the row, not its handle, and has to map it to the row itself.

**Workaround:** none; resolve the row by position in the implementation.

See: [Row and Tree Widgets](Row-and-Tree-Widgets#row-based-widget-commands).

### Setter names in property name bindings have no effect

**Targets:** all.

ViMoTest generates getters only; no template emits a setter. The helper that computes a custom setter name exists in the generator utilities but is not called by any template.

**Impact:** a setter name entered in a `@customPropertyName` binding changes nothing in the generated code.

**Workaround:** not needed; leave the setter name empty.

See: [Name Bindings](Name-Bindings).

### Abstract ViewModels leave encapsulated record classes without fields

**Targets:** all. Records generated as data types (switch `generateRecordAsEncapsulatedClass` off) are not affected.

With **generate records as encapsulated classes** (`generateRecordAsEncapsulatedClass`), the record-class template (`root_mapping_RecordType_Class`) generates each record field with the same field template as ViewModel state fields (`reduce_FieldStructContent_toProperty`). That template omits the attribute and the getter body `return this.<field>;` when **generate abstract ViewModel** (`generateAbstractViewModel`) is on. The helper that decides about the attribute treats an encapsulated record field like a ViewModel field:

```java
// de.vimotest.viewmodel (FieldPropertyGenerationHelper.java)
boolean generateRecord = (SNodeOperations.getNodeAncestor(node, CONCEPTS.RecordType$Y3, false, false) != null);
if (generateRecord) {
  if (GenerationConfigHelper.generateRecordAsEncapsulatedClass(node)) {
    return false;
  }
  return true;
}
...
// ViewModel/Row
return !(GenerationConfigHelper.generateAbstractViewModel(node));
```

The record-class template sets no abstract flag, neither on the class nor on the getters.

**Impact:** with both switches on, every encapsulated record class is generated without attributes, and its getters have no body, although neither the class nor the getters are abstract. The record cannot hold its values. No sandbox model combines the two switches, so there is no checked-in output for this case.

**Workaround:** do not enable both switches in the same generation config. The switches are read from the config of the model that contains the record type.

See: [Generation Config](Generation-Config#generate-records-as-encapsulated-classes-generaterecordasencapsulatedclass), [Generation Config: generate abstract ViewModel](Generation-Config#generate-abstract-viewmodel-generateabstractviewmodel).

## ViewModel language

### View callbacks in a dependency registry have no name

The name of a **view callback** (`ViewCallbackDependency`) is computed from the enclosing ViewModel. The editor accepts a view callback in a **dependency registry** (`DependencyRegistry`) as well, but a registry has no enclosing ViewModel, and the name getter does not check for that:

```java
// de.vimotest.viewmodel (ViewCallbackDependency_Constraints.java)
String viewModelName = SPropertyOperations.getString(SNodeOperations.getNodeAncestor(node, CONCEPTS.ViewModel$S2, false, false), PROPS.name$MnvL);
if (viewModelName.endsWith("ViewModel")) {
```

**Impact:** every read of the name throws a `NullPointerException` (`Cannot invoke "String.endsWith(String)" because "viewModelName" is null`). MPS logs it as an error and treats the name as unset; the editor shows `view callback <no name>`. The **Move To \<registry\>** intention is offered only for standard dependencies, so a view callback ends up in a registry only when it is added there by hand.

**Workaround:** keep view callbacks in a ViewModel's dependency section.

See: [Dependencies and View Callbacks](Dependencies-and-View-Callbacks#scoping-and-naming-rules).

## Meta-DSL plugin (Generate Widgets)

These issues concern the language-development action **Generate Widgets** in `de.vimotest.plugin`, which is only available when the `mps-vimotest` repository is open in MPS.

### New command concepts get the name of their behavior

`CommandGenerator.generateConcepts()` assigns the behavior name to the new structure concept:

```java
// de.vimotest.plugin (CommandGenerator.java)
SPropertyOperations.assign(concept, PROPS.name$MnvL, getBehaviorName(commandDefinition));
```

**Impact:** a new command's concept is created as `<N>Command_Behavior` instead of `<N>Command`. All lookups use `<N>Command`, so the behavior's concept reference and the widget command links stay empty. **Check Widgets** reports an invalid command type or a missing command link.

**Workaround:** rename the concept to `<N>Command` and set the empty references by hand.

See: [Widget Meta-DSL](Widget-Meta-DSL).

### Widget command links stay empty when widget and command are created together

**Generate Widgets** runs its generators in a fixed order: features, widgets, test widget support, test feature support, commands, helper classes.

**Impact:** in a run that creates a widget and a new command it references, the widget's command link has no target, because the command concept does not exist yet when the widget is generated.

**Workaround:** create the command first (and fix its name, see above), then run **Generate Widgets** again for the widget, or set the link by hand.

See: [Widget Meta-DSL](Widget-Meta-DSL).

### Hand-made roots without a name are created again

The generators skip a root when a root with the expected name already exists. They collect existing roots by their stored `name` property:

```java
// de.vimotest.plugin (MetaNodeGeneratorBase.java, shortened)
alreadyDefinedNodes.addSequence(roots(targetModel, INamedConcept).select((it) -> getString(it, PROPS.name)));
```

Some roots in the testing language were created by hand and have no stored name: the constraints of `CheckBoxCheck`, the default substitute menus of `ICheckBoxCheckValue`, `ILabelCheckValue`, `IImageCheckValue` and `IListViewCheckValue`, and the behavior of `CheckCommandAction`.

**Impact:** a run does not find these roots and creates a second constraints, menu or behavior root for the same concept.

**Workaround:** after a run, delete the duplicated roots, or give the hand-made roots the name the generator expects (for example `CheckBoxCheck_Constraints`).

See: [Widget Meta-DSL](Widget-Meta-DSL).

### Edits in the concept mapping helpers are overwritten

`HelperClassesGenerator` always deletes and rebuilds the two concept mapping helpers, regardless of the regenerate flag. In `CommandConceptMappingHelper.getCommandConceptForCommandActionConcept` the case `LoadCommandAction` → `LoadCommand` is commented out by hand, because `LoadCommand` is not a `ViewWidgetCommand`.

**Impact:** a run restores the commented-out case.

**Workaround:** comment the `LoadCommandAction` case out again after every run.

See: [Widget Meta-DSL](Widget-Meta-DSL).

## Build and CI

### Generated sandbox tests are not executed in CI

**Targets:** Java, C++, C#.

The CI jobs that follow the MPS build only compile the generated sandbox code: Java with Gradle `assemble` (main sources only), C++ with `cmake --build` (library `sandbox_lib` and executable `sandbox_tests`), C# with `dotnet build`. No job runs the tests, and the generated Test Environment implementations are stubs whose `BuildSut()` returns `null`.

**Impact:** a green CI run shows that the generated code compiles in the three targets, not that the generated scenarios pass. The Java tests are compiled only by the MPS build itself.

**Workaround:** to see generated scenarios execute against an application, run the [Task Manager sample](Sample-TaskManager#running-the-sample).

See: [Build and Headless Generation](Build-and-Headless-Generation#compiling-the-generated-sandbox-code).

### C++ output of recordAsClass is not compiled

**Targets:** C++.

The model `de.vimotest.generationConfig.recordAsClass` produces both CMake fragments (`de.vimotest.generationConfig.recordAsClass.cmake` and `.tests.cmake`), but `solutions/de.vimotest.sandbox/scripts/cpp/CMakeLists.txt` includes only the fragments of the other models.

**Impact:** the C++ output for `generateRecordAsEncapsulatedClass` is packaged but not compiled in CI.

**Workaround:** add the two `include(...)` lines for the model to the CMake file when compiling locally.

See: [Build and Headless Generation](Build-and-Headless-Generation#target-projects), [Generation Config](Generation-Config).

## See also

- [Build and Headless Generation](Build-and-Headless-Generation)
- [Integrating Generated Code](Integrating-Generated-Code)
- [Sample Sandbox and GenConfigs](Sample-Sandbox-and-GenConfigs)
