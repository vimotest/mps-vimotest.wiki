# Sample: Sandbox, LoginView & Generation Configurations

The `de.vimotest.sandbox` solution inside `mps-vimotest/solutions/de.vimotest.sandbox/` serves as both an introductory multi-target tutorial (`LoginView`) and the comprehensive feature & code-generation testbed for ViMoTest across **ALF**, **Java**, **C++**, and **C#**.

Its solution descriptor (`de.vimotest.sandbox.msd`) binds the multi-target generator plan `de.vimotest.genplan.main@genplan`, producing `.alf`, `.java`, `.h`/`.cpp`/`.hpp`, `.cs`, `.cmake`, and `.props` files in `source_gen/`, which are compiled by standalone project templates in `scripts/{java,cpp,csharp}/`.

---

## 1. LoginView Example (`de.vimotest.examples.loginview`)

The `de.vimotest.examples.loginview.mps` model demonstrates a realistic login form ViewModel tested with empty and XML-backed prefilled contexts, traceability links, and short test method names.

### Model Configuration
* **`GenerationConfig`**: `generateShortTestCaseNames = true` — omits verbose `then_...` suffixes from generated test method names (e.g., `Load_View_on_empty_context_0_`).
* **`ProjectConfig`**: `issueTrackerUrlPattern = "https://github.com/vimotest/mps-vimotest/issues/$requirementId"`.
* **Traceability**: Scenario `Load View on empty context` links to `requirementId = "7"`.

### Modeled ViewModel (`LoginViewModel`, `baseName = "LoginView"`)
No external service dependencies (`DependencySection`) are modeled on `LoginViewModel`; external initial state is injected through `LoginViewModelTestEnvironment`.

| Member / Widget | Type | Features & Defaults | Commands / Accessors |
|---|---|---|---|
| `LoadViewModel` | `LoadCommand` | — | `loadViewModel()` |
| `Username` | `TextBoxWidget` | `TextFeature` (`""`), `VisibilityFeature`, `EnabledFeature` | `getUsernameTextBoxText()`, `usernameTextBoxTextFilled(text)` |
| `Password` | `TextBoxWidget` | `TextFeature` (`""`), `VisibilityFeature`, `EnabledFeature` | `getPasswordTextBoxText()`, `passwordTextBoxTextFilled(text)` |
| `ShowPassword` | `CheckBoxWidget` | `CheckedFeature`, `VisibilityFeature`, `EnabledFeature`, `TextFeature` | `getIsShowPasswordCheckBoxChecked()`, `showPasswordCheckBoxChecked(isChecked)` |
| `Login` | `ButtonWidget` | `TextFeature` (`"Login"`), `EnabledFeature` (`supported = true`), `VisibilityFeature` | `getIsLoginButtonEnabled()`, `loginButtonClicked()` |
| `Error` | `LabelWidget` | `TextFeature`, `EnabledFeature`, `VisibilityFeature` (`supported = true`), `ToolTipFeature`, `TextColorFeature` | `getErrorLabelText()`, `getIsErrorLabelVisible()` |

### Modeled Test Scenarios (`LoginViewModelTests`)

1. **`Load View on empty context`** (Given: `EmptyContext`, linked to requirement `7`):
   * **Case 0**: `LoadViewModel` -> fill `"User"` in `Username` -> fill `"MyPass123"` in `Password` -> check `ShowPassword` => `Username` is `"User"`, `Password` is `"MyPass123"`, `Login` is enabled.
   * **Case 1**: `LoadViewModel` -> fill `"User"` in `Username` -> clear `Password` => `Username` is `"User"`, `Password` is `""`, `Login` is disabled.
2. **`Load View on Pre-filled User-Preferences`** (Given: `XmlElementContext` `prefilledValues`):
   ```xml
   <Prefs>
     <User>Ada</User>
     <Pw>Lovelace1</Pw>
   </Prefs>
   ```
   * **Case 0**: `LoadViewModel` => `Username` is `"Ada"`, `Password` is `"******"` (masked), `Login` is enabled.
   * **Case 1**: `LoadViewModel` -> check `ShowPassword` => `Username` is `"Ada"`, `Password` is `"Lovelace1"`, `ShowPassword` is checked, `Login` is enabled.
   * **Case 2**: `LoadViewModel` -> fill `"lovelace"` in `Password` -> click `Login` => `Error` shows `"Needs uppercase letters"`.

### Generated Outputs Across Java, C++, and C#

| Artifact | Java (`JUnit 5` + `org.junit.Assert`) | C++ (`C++17` + `GoogleTest`) | C# (`MSTest`) |
|---|---|---|---|
| **ViewModel** | `LoginViewModel.java` (`Boolean`, `String`) | `LoginViewModel.h` / `.cpp` (`virtual` methods, `std::string`, `bool`, `namespace de::vimotest::examples::loginview`) | `LoginViewModel.cs` (`public virtual` methods, `string`, `bool`, `namespace de.vimotest.examples.loginview`) |
| **TestEnvironment** | `LoginViewModelTestEnvironment.java` (`abstract class`, `SetEmptyContext()`, `SetXmlElementContext(String xml)`) | `LoginViewModelTestEnvironment.h` (`= 0`, `std::shared_ptr<LoginViewModel> BuildSut()`) | `LoginViewModelTestEnvironment.cs` (`abstract class`) |
| **Test Suite** | `LoginViewModelTests_Test.java` (`@Test`, `@BeforeEach`, `Assert.assertEquals` / `assertTrue` / `assertFalse`) | `LoginViewModelTests.cpp` (`TEST_F`, raw string literal `R"(<Prefs>...)"`, `EXPECT_EQ` / `EXPECT_TRUE` / `EXPECT_FALSE`) | `LoginViewModelTests.cs` (`[TestClass]`, `[TestMethod]`, `[TestInitialize]`, verbatim string `@"<Prefs>..."`, `Assert.AreEqual` / `IsTrue` / `IsFalse`) |
| **ALF & Build** | `LoginViewModel.alf`, `LoginViewModelTests.alf` | `de.vimotest.examples.loginview.cmake`, `de.vimotest.examples.loginview.tests.cmake` | `*.sources.props`, `*.tests.props`, `*.all.props` |

---

## 2. Main Sandbox (`de.vimotest.sandbox`)

`models/de.vimotest.sandbox.mps` (7,205 lines) organizes ViMoTest language features into six virtual packages:

### 2.1 `widgetassertions` (11 ViewModels + `Sandbox Images` + `MyAdditions` Record)
Exercises every supported UI widget, property assertion, and low-level field:
* **Simple widgets**: `Buttons_View` (text, enabled, visible), `CheckBoxes_View` (checked/unchecked, label text, tri-state `supportsTriState = true`), `TextBoxes_View` (single-line and multi-line `List<String>` text), `Labels_View` (text, multi-line text, tooltip, multi-line tooltip, text color, visibility-only), `Images_View` (referencing `Sandbox Images` registry and closed image sets).
* **Selection widgets**:
  * `ComboBoxes_View`: free-text vs. fixed choices (`ComboBoxes_ViewModel*Option` enums), display-value entries (`*Entry` structs), and `comboBoxEntrySelected(...)` commands.
  * `RadioButton_View`: `OptionsRadioButtonGroupSelectedEntry` enum plus per-option visibility/enabled flags (`isOptionBRadioButtonVisible`, `isOptionCRadioButtonEnabled`).
* **Collection widgets**:
  * `ListViews_View`: rows containing labels, images, checkboxes, and buttons; default index row handles vs. `StringRowHandle`; single vs. `supportMultipleSelectedRows = true`.
  * `TableViews_View`: multi-column rows, column visibility (`isMyElementsTableDescriptionColumnVisible`), index vs. `StringRowHandle` vs. `FirstLabelColumn` row handles, and single/multi-row selection.
  * `TreeViews_View`: hierarchical rows with `TreeRowLevelCustomFeature` (depth `getRowDepth()` vs. `ByParentRowHandle`), index vs. `StringRowHandle`, and column visibility.
* **Low-level fields (`LowLevelFields_View`)**: Tests non-widget `FieldStructContent` assertions for `BoolType`, `IntType`, `StringType`, optional `Boolean`, `List<String>`, custom `RecordType` (`MyAdditions`), `List<MyAdditions>`, and row-based custom fields inside table, list, and tree rows (`AdditionalBool`, `AdditionalCustomElements`, `AdditionalStrings`, `AdditionalInt`).

### 2.2 `commands` (8 ViewModels + `CommandEnum`)
Covers every command form: `LoadCommand`, `ClickCommand`, `FillTextCommand`, `CheckCommand`, `SelectEntryCommand` (string/enum/display-value options), `SelectRowCommand` (index/string, single/multi-select), `RowBasedCommand` (checkbox, combo box, text box, button actions inside list/table/tree rows, both with and without a `rowIndex` parameter), and `GenericCommands` (`myCommand(String Id, Boolean MyFlag, List<String> Names, CommandEnum EnumValue)`).

### 2.3 `context` (6 ViewModels, 9 Test Suites)
Demonstrates all `GivenDescriptionWithContext` variants:
* `StringContext` (`SetSimpleStringContext(String)`) & `StringContext2`
* `XmlElementContext` (`SetXmlElementContext(String)`)
* `XmlFileContext` (inline XML via `SetXmlFileContext(String)` vs. external file `"XmlFile_ExternalFile.xml"` via `SetXmlExternalFileContext(String)`)
* `DataPathContext` (`SetDataPathContext("resource:/elements/myelement")`)
* `DataTableContext` serialized as custom setter (`SetIdAndName(...)`), Markdown/text table (`SetDataTableString`), JSON (`SetDataTableJson`), and XML (`SetDataTableXml`), plus `DataTableContext_ViewTests_Naming` verifying implicit names and deduplication (`data`, `data1`, `given_data_1`).
* `ContextReference` & `ContextReference_ViewTests_OtherSuite` verifying context reuse across scenarios and across suites.

### 2.4 `datadriven` (`DataDriven` + `DataDrivenTests`)
Uses a `ScenarioDataTable` (`ID`, `Name`, `Age`, `Description` with rows `Max_22` and `Alice_34`) bound via `ScenarioExamplePlaceholderAttribute` into:
* `XmlElementContext` (`<Person name="..." age="..."></Person>`)
* `LoadViewModel` argument (`name`)
* `TableViewCheck` cell expectations (`Name`, `Id`, `Description`)

This generates one test method per table row in `DataDrivenViewModel_DataDrivenTests_DataDrivenTable_DataDriven_Tests_Test.java` (and `.cpp` / `.cs`), e.g. `test_DataDrivenTable_Max_22_Max_22_Max_is_22_years_old_...` and `test_DataDrivenTable_Alice_34_...`.

### 2.5 `dependencies`, `dependencies.calls`, `dependencies.subscope`
Demonstrates dependency injection, callbacks, spying, stubbing, and call verification:
* **`SimpleDependency_` & `SimpleDependencies` registry**:
  * Inline `StandardDependency MessageBus` (`OnMessage`, `Foo`) and shared registry `Logger` (`Log`, `LogMultiple`, `LogWithResult`) with `supportsSpying = true`.
  * Generates `Logger.java` (interface) and `LoggerSpy.java` (wrapping `Logger`, recording `LogCallInfos`, `LogMultipleCallInfos`, `LogWithResultCallInfos`), exposed on `SimpleDependency_ViewModelTestEnvironment` via `getMessageBus()` and `getLogger()`.
* **`ViewDependency` (`ViewCallbackDependency`)**:
  * Generates callback interface `ViewDependencyView` (`Refresh()`, `Boolean ConfirmDeletion()`, `MyEnum AskForEnum()`, `List<String> GetSomeResultList(String scope)`).
  * Uses `DependencyStubContext` (`ViewDependencyView.AskForEnum` -> `"enumvalue"`), generating `SetDependencyStubContext()` on the test environment.
* **`ViewModelDependency_`**:
  * References `SimpleDependency_ViewModel` as a ViewModel dependency (`SimpleDependency_ViewModelSpy` with `LoadViewModelCallInfos`) and exercises both invoking and asserting calls on it.
* **`VerifyDependencyCall` (`dependencies.calls`)**:
  * Tests `DependencyCallAssertion` modes against `LoggerSpy.LogCallInfos`: exact count (`1`), argument matching (`"my log"`), specific call index (`at index 3`), and bounded call counts (`atLeastCount = 3`, `atMostCount = 6`).
* **`RepeatUsageDependency_` (`dependencies.subscope`)**:
  * Reuses `Logger` from the parent package alongside a subscope-local `MessageBus`.

### 2.6 `bindings` (`NameBinding_View`, `FileNameBinding_View`, `CustomTypeInfoEnum`)
Demonstrates customizing generated identifiers, namespaces, and filenames:
* **`NameBinding_View`**: Sets `namespace = "mybindings"`, `CustomPropertyNameBinding` (`mText`/`getCustomText`, `mEnabled`/`getCustomEnabled`, `rows`, `handle`, `updatingFlag`, `level`, `RowText`/`GetRowText`), `CustomTypeNameBinding` (`MyCustomRow`), and `CustomOperationNameBinding` (`OkClicked()`).
* **`FileNameBinding_View`**: Uses `CustomFileNameBinding = "CustomFileNameBinding"` and `CustomTypeNameBinding = "ViMoTestFileNameBinding"`, generating `CustomFileNameBinding.h`/`.cpp` (with `class ViMoTestFileNameBinding`) in C++, and `ViMoTestFileNameBinding.java` / `ViMoTestFileNameBinding.cs` / `ViMoTestFileNameBinding.alf` in Java/C#/ALF.
* **`CustomTypeInfoEnum`**: Uses `EnumToStringOperationInfo` (`namespace = "customtypeinfo_namespace"`, `customOperationName = "ConvertMyEnumToStr"`, `CustomFileNameBinding = "MyCustomTypeInfoEnumValuesFile"`), generating `ConvertMyEnumToStr.java` and `MyCustomTypeInfoEnumValuesFile.hpp`.

---

## 3. Generation Configuration Examples

Four dedicated models in `solutions/de.vimotest.sandbox/models/` isolate individual `GenerationConfig` flags:

| Model | `GenerationConfig` Flag | Default Behavior (Sandbox) | Configured Behavior |
|---|---|---|---|
| `de.vimotest.generationConfig.capitalizedGetterSetterNames` | `capitalizeOperationNames = true` | `get...()` (`camelCase`) | `Get...()` (`PascalCase`) across Java, C++, C# |
| `de.vimotest.generationConfig.parameterObject` | `useParameterObjects = true` | Flat parameter lists (`loadViewModel(String, Boolean, Integer)`) | Nested parameter object class/struct per command (`LoadViewParams`, `CheckParams`) |
| `de.vimotest.generationConfig.recordAsClass` | `generateRecordAsEncapsulatedClass = true` | Public fields + constructors (`MyAdditions` struct/class) | Encapsulated `class` with `private` fields and `get...()` accessors (`MyRecordObject`) |
| `de.vimotest.generationConfig.separateViewModelController` | `separateControllerViewModel = true` | Combined ViewModel holding both state and commands | Split into passive state ViewModel (`MyViewModel`) + abstract controller (`MyViewController`) |

### 3.1 `capitalizedGetterSetterNames`

Models `CapitalizedGetterNames_View` with checkbox `MyFlag` (custom visibility field `myVisibility`) and list `MyElements` (custom `myRows` and `myRowHandle`).

```java
// Default (e.g. LoginViewModel.java)
public Boolean getIsShowPasswordCheckBoxChecked() { return this.isShowPasswordCheckBoxChecked; }

// With capitalizeOperationNames = true (CapitalizedGetterNames_ViewModel.java)
public Boolean GetIsMyFlagCheckBoxChecked() { return this.isMyFlagCheckBoxChecked; }
public Boolean GetMyVisibility() { return this.myVisibility; }
public List<CapitalizedGetterNames_ViewModelMyElementsRow> GetMyRows() { return this.myRows; }
```
The same `Get...()` naming applies in C++ (`virtual bool GetIsMyFlagCheckBoxChecked();`) and C# (`public virtual bool GetIsMyFlagCheckBoxChecked()`).

### 3.2 `parameterObject`

Models `ParameterObjectCommand_View` with a 3-parameter `LoadViewModel(Value1: String, Value2: Boolean, Value3: Int)` (annotated with `CustomTypeNameBinding = "LoadViewParams"`) and checkbox `MyFlag` check command (annotated with `"CheckParams"`).

* **Java (`ParameterObjectCommand_ViewModel.java`)**: Generates `public static class LoadViewParams` and `public static class CheckParams` with public fields and constructors, and methods `loadViewModel(LoadViewParams parameters)` / `myFlagCheckBoxChecked(CheckParams parameters)`.
* **C++ (`ParameterObjectCommand_ViewModel.h`)**: Generates nested `struct LoadViewParams { std::string Value1; bool Value2; int Value3; };` and `struct CheckParams { bool isChecked; };`.
* **C# (`ParameterObjectCommand_ViewModel.cs`)**: Generates nested `public struct LoadViewParams` and `public struct CheckParams`.
* **Generated Test (`ParameterObjectCommand_ViewTests_Test.java`)**:
  ```java
  public void when_LoadViewModel() {
    ParameterObjectCommand_ViewModel.LoadViewParams loadViewModelParameters =
        new ParameterObjectCommand_ViewModel.LoadViewParams("A", true, 42);
    this.sut.loadViewModel(loadViewModelParameters);
  }
  ```

### 3.3 `recordAsClass`

Models `RecordType MyRecordObject` (`Flag: Boolean`) used as field `Object` in `RecordAsClass_View`, and compares against unconfigured `RecordType` (`MyAdditions` in `de.vimotest.sandbox.widgetassertions`).

| Target | Default (`MyAdditions`) | `generateRecordAsEncapsulatedClass = true` (`MyRecordObject`) |
|---|---|---|
| **Java** | `public class MyAdditions` with `public Boolean MyFlag;`, `public String MyName;`, constructors | `public class MyRecordObject` with `private Boolean Flag;` and `public Boolean getFlag()` |
| **C++** | `struct MyAdditions { bool MyFlag; ... };` | `class MyRecordObject { public: virtual bool getFlag(); private: bool Flag; };` |
| **C#** | `public struct MyAdditions` with `public` fields + constructors | `public class MyRecordObject` with `private bool Flag;` and `public virtual bool getFlag()` |
| **Test Assertion** | `actualMyAdditions.MyFlag` (direct field access) | `actualMyRecordObject.getFlag()` (getter invocation) |

### 3.4 `separateViewModelController`

Models `SeparateViewModelController_View` with `CustomTypeNameBinding`: `"MyViewController"` on the `ViewModelCommandSection` and `"MyViewModel"` on the `ViewModel` itself, plus two test suites (`SeparateViewModelController_ViewTests` and `SeparateViewModelController_2_ViewTests`).

* **Split Artifacts**:
  * `MyViewModel` (Java/C++/C#): State-only class (`getIsMyFlagCheckBoxChecked()`).
  * `MyViewController` (Java `abstract class`, C++ class with `virtual ~MyViewController() = default`, C# `abstract class`): Command-only class (`loadViewModel()`, `myFlagCheckBoxChecked(isChecked)`).
* **Test Environment (`SeparateViewModelController_ViewModelTestEnvironment`)**: Replaces single `BuildSut()` with:
  ```java
  public abstract MyViewController BuildSutViewController();
  public abstract MyViewModel GetViewModel();
  ```
* **Test Lifecycle (`SeparateViewModelController_ViewTests_Test.java`)**: Separates `sutViewController` (for `when_*` actions) and `sutViewModel` (populated via `this.RetrieveViewModel()` after `when_*` steps):
  ```java
  @Test
  public void test_MyTest_given_empty_context_when_LoadViewModel_and_uncheck_MyFlag_then_() throws Exception {
    this.given_empty_context();
    this.BuildSut();         // this.sutViewController = this.testEnvironment.BuildSutViewController();
    this.when_LoadViewModel();
    this.when_uncheck_MyFlag();
    this.RetrieveViewModel(); // this.sutViewModel = this.testEnvironment.GetViewModel();
  }
  ```

---

## 4. Multi-Target Verification Scripts (`scripts/java`, `scripts/cpp`, `scripts/csharp`)

In `mps-vimotest`, generated sandbox code is packaged and compiled across all three target toolchains via Gradle (`gradle/sandbox/package-generated-code.gradle`, `gradle/sandbox/make-project-sandbox-*.gradle`) and CI (`.github/workflows/workflow-build.yaml`):

### Packaging (`packageGeneratedCode`)
Extracts `build/artifacts/mps-vimotest/tests/de.vimotest.sandbox-src.jar` into `build/code-gen/sandbox/{java,cpp,csharp,alf}` and overlays the corresponding `solutions/de.vimotest.sandbox/scripts/<lang>/` build files:
* **Java**: Copies `**/*.java` into `java/src/main/java`, copies `scripts/java/`, and moves any file containing `"org.junit.jupiter"` into `java/src/test/java`.
* **C++**: Copies `**/*.cpp`, `**/*.h`, `**/*.hpp`, `**/*.cmake` into `cpp/` alongside `scripts/cpp/CMakeLists.txt`.
* **C#**: Copies `**/*.cs` into `csharp/src/` alongside `scripts/csharp/{Sandbox.csproj,Sandbox.sln}`.
* **ALF**: Copies `**/*.alf` into `alf/` and flattens intermediate directories.

### Target Build Configurations

| Target | Script Files | Toolchain & Dependencies | Gradle Task / CI Job |
|---|---|---|---|
| **Java** | `scripts/java/build.gradle` | Java 8 (`sourceCompatibility = 1.8`), JUnit Jupiter `5.7.0`, JUnit Platform Launcher `1.7.0`, JUnit Vintage Engine `1.7.0` (`useJUnitPlatform()`) | `buildJavaSandboxProject` (`./gradlew -p build/code-gen/sandbox/java assemble`) |
| **C++** | `scripts/cpp/CMakeLists.txt` | CMake `>= 3.10`, C++17, GoogleTest `v1.17.0` via `FetchContent`. Includes `.cmake` and `.tests.cmake` files from `sandbox`, `loginview`, `capitalizedGetterSetterNames` (sources only; no tests), `parameterObject`, and `separateViewModelController` into `sandbox_lib` and `sandbox_tests` *(note: `recordAsClass` is not listed in `CMakeLists.txt`)*. | `buildCppSandboxProject` (`cmake -S ... -B .../build` + `cmake --build .../build`) |
| **C#** | `scripts/csharp/Sandbox.csproj`<br>`scripts/csharp/Sandbox.sln` | .NET `net9.0`, `RootNamespace = ViMoTest.Sandbox`, `ImplicitUsings` + `Nullable` enabled, `MSTest.TestFramework` `3.6.0` (suppresses `CS0162;CS8603;CS8618;CS0649` for generated stubs) | `buildCsharpSandboxProject` (`dotnet build Sandbox.sln`) |
