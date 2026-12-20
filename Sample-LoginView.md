# Sample: LoginView (`de.vimotest.examples.loginview`)

This walkthrough is for new users who want to follow one small specification from the MPS editor to the generated Java, C++ and C# code. The model `de.vimotest.examples.loginview` in the sandbox solution `de.vimotest.sandbox` describes a login form, tests it with an empty and an XML-backed context, links a scenario to a requirement and uses short test method names. [Login model](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/models/de.vimotest.examples.loginview.mps) · [Generated LoginView files](https://github.com/vimotest/mps-vimotest/tree/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview)

The model has four roots. `LoginViewModel` and `LoginViewModelTests` sit in the virtual package `de.vimotest.examples.loginview`; the `GenerationConfig` and `ProjectConfig` roots sit in `de.vimotest.examples.loginview.config`. Like every sandbox model it imports `de.vimotest.all.devkit`, so one generation run writes ALF, Java, C++ and C# ([Devkits and GenPlans](Devkits-and-GenPlans#which-devkit-should-i-import)).

## The ViewModel

How the editor shows `LoginViewModel` (`baseName = "LoginView"`). The letters under each widget are its supported features: `T` text, `C` checked, `E` enabled, `V` visibility. `☐` stands for the graphical checkbox cell that shows the default checked state:

```text
viewmodel LoginViewModel with test LoginViewModelTests  {
  widgets {
    textbox Username  <empty>
     T
    textbox Password  <empty>
     T
    checkbox ShowPassword  ☐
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

Each widget feature becomes a getter, each command a method ([Widgets and Sub-Components](Widgets-and-Sub-Components), [Commands and Operations](Commands-and-Operations)). Generated Java:

| Member | Widget or command | Generated Java operations |
|---|---|---|
| `LoadViewModel` | Load command | `loadViewModel()` |
| `Username` | Text box | `getUsernameTextBoxText()`, `usernameTextBoxTextFilled(text)` |
| `Password` | Text box | `getPasswordTextBoxText()`, `passwordTextBoxTextFilled(text)` |
| `ShowPassword` | Check box | `getIsShowPasswordCheckBoxChecked()`, `showPasswordCheckBoxChecked(isChecked)` |
| `Login` | Button with modeled text `Login` | `getIsLoginButtonEnabled()`, `loginButtonClicked()` |
| `Error` | Label | `getErrorLabelText()`, `getIsErrorLabelVisible()` |

[Login state and commands](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/models/de.vimotest.examples.loginview.mps#L168-L234) · [Generated Java contract](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModel.java)

## The configuration roots

```text
name generation config:
  [ ] capitalize operations (command, getter methods)
  [ ] use parameter objects for command parameters
  [ ] generate separated ViewModel controller (for commands)
  [ ] generate abstract ViewModel
  [ ] generate table updating flag property
  [ ] generate rows as reference lists (C++)
  [ ] generate records as encapsulated classes
  [x] generate short testcase names

project config
  issue tracker URL: https://github.com/vimotest/mps-vimotest/issues/$requirementId use $requirementId as placeholder
```

- `generateShortTestCaseNames` shortens test method names to the scenario name and a running index, for example `Load_View_on_empty_context_0_` ([Generation Config](Generation-Config#generate-short-testcase-names-generateshorttestcasenames)).
- The project config turns requirement IDs into links. The scenario `Load View on empty context` links to `requirementId = "7"`; the link is edited in the Inspector ([Traceability Links](Traceability-Links)).

## The test suite

How the editor shows `LoginViewModelTests` (separator lines shortened). Each scenario has one Given and several When/Then groups; every group becomes its own test case ([ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL#chunking-one-given-several-whenthen-groups)):

```text
feature test suite LoginViewModelTests for viewmodel LoginViewModel  {

  scenario: Load View on empty context

    given empty context

       when call command LoadViewModel
        and fill text Username User
        and fill text Password MyPass123
        and check ShowPassword [x]

       then Username  User  ⟶ shows text 'User'
        and Password  MyPass123  ⟶ shows text 'MyPass123'
        and Login   Login   ⟶ is enabled
    ----------------------------------------
       when call command LoadViewModel
        and fill text Username User
        and fill text Password <empty>

       then Username  User  ⟶ shows text 'User'
        and Password  <empty>  ⟶ shows empty text
        and Login   Login   ⟶ is not enabled

  scenario: Load View on Pre-filled User-Preferences

    given prefilledValues = <Prefs>
                              <User>Ada</User>
                              <Pw>Lovelace1</Pw>
                            </Prefs>

       when call command LoadViewModel

       then Username  Ada  ⟶ shows text 'Ada'
        and Password  ******  ⟶ shows text '******'
        and Login   Login   ⟶ is enabled
    ----------------------------------------
       when call command LoadViewModel
        and check ShowPassword [x]

       then Username  Ada  ⟶ shows text 'Ada'
        and Password  Lovelace1  ⟶ shows text 'Lovelace1'
        and ShowPassword ☐  ⟶ is checked
        and Login   Login   ⟶ is enabled
    ----------------------------------------
       when call command LoadViewModel
        and fill text Password lovelace
        and click Login

       then Error  Needs uppercase letters  ⟶ shows text 'Needs uppercase letters'
}
```

The five cases specify the behavior: the password is masked until **ShowPassword** is checked, **Login** is enabled only with a non-empty password, and a password without uppercase letters produces an error text. The second scenario's XML element context reaches the Test Environment through `SetXmlElementContext` before the suite builds the ViewModel ([Test Contexts (Given)](Test-Contexts-Given#xml-element-context-inline)). [Generated Java tests](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java)

## Generated outputs across Java, C++ and C#

| Artifact | Java (JUnit 5 + `org.junit.Assert`) | C++ (C++17 + GoogleTest) | C# (MSTest) |
|---|---|---|---|
| **ViewModel** | `LoginViewModel.java` (`Boolean`, `String`) | `LoginViewModel.h` / `.cpp` (`virtual` methods, `std::string`, `bool`, `namespace de::vimotest::examples::loginview`) | `LoginViewModel.cs` (`public virtual` methods, `string`, `bool`, `namespace de.vimotest.examples.loginview`) |
| **Test Environment** | `LoginViewModelTestEnvironment.java` (`abstract class`, `SetEmptyContext()`, `SetXmlElementContext(String xml)`) | `LoginViewModelTestEnvironment.h` (`= 0`, `std::shared_ptr<LoginViewModel> BuildSut()`) | `LoginViewModelTestEnvironment.cs` (`abstract class`) |
| **Test suite** | `LoginViewModelTests_Test.java` (`@Test`, `@BeforeEach`, `Assert.assertEquals` / `assertTrue` / `assertFalse`) | `LoginViewModelTests.cpp` (`TEST_F`, raw string literal `R"(<Prefs>...)"`, `EXPECT_EQ` / `EXPECT_TRUE` / `EXPECT_FALSE`) | `LoginViewModelTests.cs` (`[TestClass]`, `[TestMethod]`, `[TestInitialize]`, verbatim string `@"<Prefs>..."`, `Assert.AreEqual` / `IsTrue` / `IsFalse`) |
| **Build fragments** | – | `de.vimotest.examples.loginview.cmake`, `.tests.cmake` | `de.vimotest.examples.loginview.sources.props`, `.tests.props`, `.all.props` |

The Java classes are in the package `de.vimotest.examples.loginview.de.vimotest.examples.loginview` (model name followed by the virtual package); the JUnit class `LoginViewModelTests_Test` is in the model package `de.vimotest.examples.loginview`.

To follow one expectation across targets, open `then_Login_is_enabled`. All four outputs read `getIsLoginButtonEnabled()`. ALF expresses the check with `AssertTrueWithMessage`, Java uses `Assert.assertTrue`, C++ uses `EXPECT_TRUE`, and C# uses `Assert.IsTrue`. [ALF](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModelTests.alf#L205-L207) · [Java](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java#L115-L117) · [C++](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModelTests.cpp#L169-L172) · [C#](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModelTests.cs#L185-L188)

## Making the tests run

The generated ViewModel has empty command methods, and the generated `LoginViewModelTestEnvironmentImpl` is a stub whose `BuildSut()` returns `null` (`nullptr` in C++). In the sandbox the cases therefore compile but do not run against an application. To run them, write the ViewModel logic and a Test Environment implementation that interprets the contexts and returns your ViewModel. [Integrating Generated Code](Integrating-Generated-Code) shows both for this ViewModel in Java, C++ and C#, and the [Task Manager sample](Sample-TaskManager) shows a complete Java application.

## See also

- [Sample Sandbox and GenConfigs](Sample-Sandbox-and-GenConfigs): the other sandbox models
- [ViewModel Description DSL](ViewModel-Description-DSL), [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL)
- [Generation Config](Generation-Config), [Traceability Links](Traceability-Links)
