# Getting Started: your first ViewModel test

This page takes a new test author from an empty MPS installation to a generated, runnable ViewModel test. It uses the sandbox example **LoginView** (model `de.vimotest.examples.loginview` in the solution `de.vimotest.sandbox`) as the running example and links to the topic pages for depth. Terms such as *root*, *devkit* or *Test Environment* are explained in the [Glossary](Glossary).

```mermaid
flowchart LR
    A["1. Install MPS<br/>+ plugins"] --> B["2. Solution<br/>+ model"]
    B --> C["3. Import<br/>a devkit"]
    C --> D["4. viewmodel<br/>root"]
    D --> E["5. Create test<br/>(intention)"]
    E --> F["6. Plan and<br/>generation config"]
    F --> G["7. Check<br/>and make"]
    G --> H["8. Hand-written<br/>ViewModel + Test Environment"]
    H --> I["9. Run tests"]
```

## 1. Prerequisites and installation

ViMoTest is a set of plugins for **JetBrains MPS 2026.2** (the build uses MPS 2026.2.1). It needs three further plugins, which the ViMoTest build downloads from their release pages:

| Plugin | Provides | Release used by the build |
|---|---|---|
| `alfi` | ALFI, the intermediate language every target is generated from | `vimotest/mps-alfi`, release `2026.2.0`, `alfi.zip` |
| `CppBaseLanguage` | C++ target language | `Fumapps/CppBaseLanguage`, release `2026.2.0` |
| `CsBaseLanguage` | C# target language | `Fumapps/CsBaseLanguage`, release `2026.2.0` |

There are three ways to get a working installation:

- **Release assets.** A tagged ViMoTest release carries `mps-vimotest.zip` (the ViMoTest plugin) and `vimotest-plugins-all.zip`, which contains ViMoTest together with `alfi`, `CppBaseLanguage` and `CsBaseLanguage`, each as its own folder and zip. The optional *Bundle ViMoTest MPS* workflow also attaches `vimotest-mps-bundle-<os>.zip` (`windows-x64`, `osx-x64`, `osx-aarch64`, `linux-x64`): a complete MPS with all plugin folders already copied into its `plugins/` folder. This bundle is the quickest way to start: extract it and run `bin/mps.bat` (Windows), `bin/mps.sh` (Linux) or `Contents/MacOS/mps` (macOS). The macOS bundle is not signed; release it from quarantine first with `xattr -dr com.apple.quarantine <extracted folder>/Contents`. To equip an existing MPS 2026.2 by hand, either copy the plugin folders into the `plugins/` folder of the MPS installation and restart MPS (this is what the bundle workflow does), or install them through the plugin manager:
  1. Unpack `vimotest-plugins-all.zip`. It holds one zip per plugin: `alfi.zip`, `CppBaseLanguage.zip`, `CsBaseLanguage.zip` and `mps-vimotest.zip`.
  2. In MPS open *Settings* (Ctrl+Alt+S; on macOS *MPS › Settings*), select **Plugins**, click the gear icon and choose **Install Plugin from Disk...**.
  3. Select one of the four plugin zips (not `vimotest-plugins-all.zip` itself). Repeat for the others in dependency order: `CppBaseLanguage.zip`, `CsBaseLanguage.zip`, `alfi.zip`, then `mps-vimotest.zip`.
  4. Restart MPS when it asks you to.
- **Start from the samples repository.** `vimotest/mps-vimotest-samples` is a ready-made Gradle project: `./gradlew prepareMps` downloads MPS and the plugins, `./gradlew mpsOpenProjectInMpsForCurrentOs` opens it. See [Try the workflow with Task Manager](ViMoTest-Workflow#try-the-workflow-with-task-manager). Its solution is a good template for your own.
- **Build from source.** In a clone of `vimotest/mps-vimotest`, run `./gradlew buildAndOpenProjectInMps` (Windows: `gradlew.bat`). It downloads MPS 2026.2.1, the JetBrains Runtime and the three plugins into `build/mps-bundle`, builds the languages and opens the project, including the sandbox with LoginView. Gradle (wrapper 8.10.2) needs **JDK 17 or newer** (`JAVA_HOME` or `PATH`); CI uses JDK 21. Details: [Build and Headless Generation](Build-and-Headless-Generation#gradle).

## 2. Create a solution and a model

Your ViewModels and tests live in an ordinary MPS **solution**. In the Project view, create a solution (*New › Solution*) and in it a **model** (*New › Model*). The model name becomes the base of the generated Java package and of the file paths in `source_gen`.

LoginView: solution `de.vimotest.sandbox`, model `de.vimotest.examples.loginview`.

## 3. Import a devkit

Open the model properties and add exactly one ViMoTest **devkit** under *Used Languages*. The devkit brings all ViMoTest languages and decides the default target:

| Target | Devkit |
|---|---|
| Java (JUnit 5) | `de.vimotest.java.devkit` |
| C++ (GoogleTest) | `de.vimotest.cpp.devkit` |
| C# (MSTest) | `de.vimotest.cs.devkit` |
| Java, C++, C# and ALF text | `de.vimotest.all.devkit` |

LoginView imports `de.vimotest.all.devkit`. The full table, including the modeling-only `de.vimotest.core.devkit`, is in [Devkits and Generation Plans](Devkits-and-GenPlans#which-devkit-should-i-import).

## 4. Describe the ViewModel

Add a root of the concept **viewmodel** to the model (*New › viewmodel* on the model). Type the base name: `Login`, `LoginView` and `LoginViewModel` all yield `LoginViewModel`. A new ViewModel already contains a `load view model command LoadViewModel`. Add widgets to the `widgets` section with code completion (Ctrl+Space); a new text box, check box or button already brings its fill-text, check or click command.

LoginView as the editor shows it (`⟦checkbox⟧` stands for the drawn check box cell; the letters below each widget mark its supported features: **T**ext, **C**hecked, **E**nabled, **V**isibility):

```
viewmodel LoginViewModel with test LoginViewModelTests  {
  widgets {
    textbox Username  <empty>
     T
    textbox Password  <empty>
     T
    checkbox ShowPassword  ⟦checkbox⟧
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

Which features a widget supports is switched in the Inspector ([feature indicators](Widgets-and-Sub-Components#feature-indicators)). In depth: [ViewModel Description DSL](ViewModel-Description-DSL), [Widgets and Sub-Components](Widgets-and-Sub-Components).

## 5. Create a test suite for it

Put the caret on the ViewModel and press **Alt+Enter**. The intention **Create test for view model LoginViewModel** adds a **feature test suite** root `LoginViewModelTests` that targets the ViewModel and opens it ([Editor Usability and Checks](Editor-Usability-and-Checks#95-start-a-test-suite-for-a-viewmodel)). Add scenarios with Given, When and Then parts. The first LoginView scenario:

```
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
  ...
}
```

In depth: [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL), [Given](Test-Contexts-Given), [When](Test-Actions-When), [Then](Test-Assertions-Then).

## 6. Generation plan and generation config

**Plan.** Every ViMoTest devkit except `de.vimotest.core.devkit` carries a generation plan, and a model that imports the devkit uses it. With `de.vimotest.java.devkit`, `de.vimotest.cpp.devkit`, `de.vimotest.cs.devkit` or `de.vimotest.all.devkit` you can skip this step. Set a plan on the solution only if you import `de.vimotest.core.devkit` (or the languages without a devkit), or if all models of the solution should use one plan regardless of their devkit:

1. In the Project view, open the solution's *Module Properties* from its context menu. The **Solution Properties** dialog opens; go to its **Facets** tab.
2. Check **Custom Generation**. A **Custom Generation** tab appears in the same dialog.
3. On the **Custom Generation** tab, select the plan model for your target:

   | Target | Plan | Plan model to select |
   |---|---|---|
   | Java | `ViMoTestToJavaGenPlan` | `de.vimotest.genplan.vimotestToJava@genplan` |
   | C++ | `ViMoTestToCppGenPlan` | `de.vimotest.genplan.vimotestToCpp@genplan` |
   | C# | `ViMoTestToCsGenPlan` | `de.vimotest.genplan.vimotestToCs@genplan` |
   | Java, C++, C# and ALF text | `ViMoTestGenPlanMain` | `de.vimotest.genplan.main@genplan` |

4. Apply. MPS stores the choice in the solution's `.msd` file. The sandbox selects `ViMoTestGenPlanMain`:

   ```xml
   <facets>
     <facet type="java" compile="mps" classes="mps" ext="no">…</facet>
     <facet type="generator" planModel="r:1824e859-c1f6-46d5-8ab9-c61fd55c97bb(de.vimotest.genplan.main@genplan)" />
   </facets>
   ```

The facet plan applies to every model of the solution and shadows the plan of the devkit. Task Manager selects `ViMoTestToJavaGenPlan` this way. To see which plan a model actually uses, choose *Show Generation Plan* on the model. Details: [How a plan is attached to a model](Devkits-and-GenPlans#how-a-plan-is-attached-to-a-model).

**Generation config (optional).** A **generation config** root in the model changes the shape of the generated code with eight switches. LoginView sets only *generate short testcase names*. If you want to subclass the generated ViewModel (step 8), also set *generate abstract ViewModel*, as Task Manager does. See [Generation Config](Generation-Config#creating-a-config).

## 7. Make and find the generated code

**Check.** The editor marks problems while you type. To check everything at once, right-click the model in the Project view and choose **Check Model**; the solution's context menu has the same check for all its models. The results open in the Model Checker tool window. ViMoTest reports there, for example, duplicate ViewModel, command or scenario names, commands whose widget feature is switched off (`Command <CommandConcept> needs supported feature: <FeatureConcept>`), actions with the wrong number of arguments and arguments of the wrong type. Most consistency problems in tests are repaired by quick fixes as soon as the editor shows them. The full list: [Model checks and quick fixes](Editor-Usability-and-Checks#6-model-checks-and-quick-fixes). MPS can also run the check automatically before every generation (an option in *Settings › Build, Execution, Deployment › Generator*).

**Make.** Make the model or the solution (*Build › Make Project* also works). Fix reported errors first.

The output goes to the solution's `source_gen` folder, below a folder path derived from the model name. For LoginView (all targets):

```
de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/
├── LoginViewModelTests_Test.java                    JUnit test class
├── de.vimotest.examples.loginview.cmake             C++ sources/headers (CMake fragment)
├── de.vimotest.examples.loginview.tests.cmake       C++ tests (CMake fragment)
├── de.vimotest.examples.loginview.{sources,tests,all}.props   MSBuild fragments
└── de/vimotest/examples/loginview/                  virtual package of the roots
    ├── LoginViewModel.{java,h,cpp,cs,alf}           ViewModel contract
    ├── LoginViewModelTestEnvironment.{java,h,cs,alf}      abstract Test Environment
    ├── LoginViewModelTestEnvironmentImpl.{java,h,cpp,cs,alf}  empty scaffold
    └── LoginViewModelTests.{cpp,cs,alf}             C++ / C# test classes
```

The Java package is the model name plus the virtual package, here `de.vimotest.examples.loginview.de.vimotest.examples.loginview`. Which file comes from which concept: [What is generated](ViewModel-Test-Scenario-DSL#what-is-generated).

## 8. Write the hand-written parts

Everything in `source_gen` is regenerated on every make. Two things are yours:

1. **The ViewModel implementation.** The generated `LoginViewModel` has the getters and command methods (`loginButtonClicked()`, `usernameTextBoxTextFilled(text)`, …) with empty bodies. Your application implements the behavior, typically in a subclass. With *generate abstract ViewModel* the generated class is abstract; Task Manager's `TaskListViewModelImpl` extends it.
2. **The Test Environment implementation.** The generated tests create a `LoginViewModelTestEnvironmentImpl`, call its context setters (`SetEmptyContext()`, `SetXmlElementContext(xml)`) and then `BuildSut()`. The generated scaffold returns `null` from `BuildSut()`, so the tests fail until you provide your own class with the same name that builds the real ViewModel and applies the Given data. Exclude the generated scaffold from your build.

```java
public class LoginViewModelTestEnvironmentImpl extends LoginViewModelTestEnvironment {
  @Override public void Init() { }
  @Override public void SetEmptyContext() { }
  @Override public void SetXmlElementContext(String xml) { /* parse and keep the prefilled values */ }
  @Override public LoginViewModel BuildSut() { /* return your ViewModel implementation */ }
}
```

A complete Java example is Task Manager's [hand-written test environment](Sample-TaskManager#hand-written-application--test-environment-taskmanagersrcmainjava). The contract per target is described in [The Test Environment](ViewModel-Test-Scenario-DSL#the-test-environment).

## 9. Run the tests

Compile the generated code together with your hand-written classes and run the target's test runner:

- **Java**: the tests use JUnit 5 (`org.junit.jupiter.api`) and `org.junit.Assert` from JUnit 4, so add both. Task Manager's `copyGeneratedSources` task copies `source_gen` into its Gradle project, puts `*Test.java` into the test sources and skips the generated `TestEnvironmentImpl`; then `./gradlew :taskmanager:test` runs the tests ([Running the sample](Sample-TaskManager#running-the-sample)). For the sandbox: `./gradlew -p build/code-gen/sandbox/java test`.
- **C++**: `include` the `<model>.cmake` fragment into your library and the `<model>.tests.cmake` fragment into a GoogleTest executable. Build with `cmake -S . -B build` and `cmake --build build`, then run the test executable (in the sandbox `build/sandbox_tests`; with the Visual Studio generator `build\Debug\sandbox_tests.exe`).
- **C#**: import the generated MSBuild `.props` fragments into an MSTest project. To run the tests with `dotnet test`, the project needs `MSTest.TestAdapter` and `Microsoft.NET.Test.Sdk` in addition to `MSTest.TestFramework`.

For the sandbox, `./gradlew packageGeneratedCode` copies the generated code into ready-made Java, CMake and .NET projects below `build/code-gen/sandbox/`. CI only **compiles** them (Java main sources, the C++ test executable, the C# project) and runs none of the generated tests. Run as they are, most sandbox tests fail, because the sandbox has no hand-written ViewModel or Test Environment and the generated `BuildSut()` stub returns `null`; they pass only after step 8. Exact commands per target and what CI does: [Running the tests](Integrating-Generated-Code#running-the-tests).

How to wire the generated files into an existing build: [Integrating Generated Code](Integrating-Generated-Code).

## Next steps

- See which widgets, features and commands your scenarios exercise: right-click the ViewModel root in the Logical View and choose **Analyse ViewModel Coverage** ([Coverage Analysis](Coverage-Analysis)).
- Read the whole LoginView example: [Sample: LoginView](Sample-LoginView).
- Understand the overall flow and roles: [ViMoTest Workflow](ViMoTest-Workflow).
- Work on the models with an AI assistant: [MPS MCP Server](MPS-MCP-Server).

## See also

- [ViMoTest Workflow](ViMoTest-Workflow) · [JetBrains MPS Platform](JetBrains-MPS-Platform) · [Glossary](Glossary)
- [Devkits and Generation Plans](Devkits-and-GenPlans) · [Generation Config](Generation-Config) · [Build and Headless Generation](Build-and-Headless-Generation)
