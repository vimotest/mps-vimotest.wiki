# Integrating Generated Code

This page is for developers who consume the code that ViMoTest generates: it shows which files are generated per target (Java, C++, C#), which two parts you write by hand (the ViewModel implementation and the Test Environment implementation), and how the generated files get into a Gradle, CMake or MSBuild build. The example is the sandbox ViewModel `LoginViewModel` ([Sample LoginView](Sample-LoginView)); the build recipes come from the repository's sandbox scripts and the Task Manager sample.

## Generated versus hand-written

For each ViewModel and each feature test suite the generator writes the following files into the model's `source_gen` folder. Names use the defaults; [Name Bindings](Name-Bindings) and [Generation Config](Generation-Config) change them.

| Artifact | Java | C++ | C# | Who writes it |
|---|---|---|---|---|
| ViewModel contract | `<VM>.java` | `<VM>.h`, `<VM>.cpp` | `<VM>.cs` | generated; you implement the behavior |
| Row classes, enums, records, dependency interfaces, spies | one `.java` each | `.h` (+ `.cpp`) | `.cs` | generated |
| Test Environment contract | `<VM>TestEnvironment.java` (abstract) | `<VM>TestEnvironment.h` (pure virtual) | `<VM>TestEnvironment.cs` (abstract) | generated |
| Test Environment implementation | `<VM>TestEnvironmentImpl.java` | `<VM>TestEnvironmentImpl.h`, `.cpp` | `<VM>TestEnvironmentImpl.cs` | generated as a **stub**; you replace it |
| Test suite | `<Suite>_Test.java` (JUnit 5) | `<Suite>.cpp` (GoogleTest) | `<Suite>.cs` (MSTest) | generated |
| Build fragments | – | `<model>.cmake`, `<model>.tests.cmake` | `<model>.sources.props`, `.tests.props`, `.all.props` | generated, one set per model |

The `<VM>` prefix is the ViewModel name; the Test Environment name can be changed per suite with `testEnvironmentClassName`. Generated files are rewritten on every generation, so never edit them; put hand-written code next to them.

Two rules connect the hand-written parts with the generated tests:

1. **The test suite creates the Test Environment by its implementation name.** Every generated suite instantiates `<VM>TestEnvironmentImpl` directly, calls `Init()`, and obtains the system under test from `BuildSut()`:

   ```java
   this.testEnvironment = new LoginViewModelTestEnvironmentImpl();               // Java
   ```
   ```cpp
   this->testEnvironment = std::make_shared<LoginViewModelTestEnvironmentImpl>(); // C++
   ```
   ```csharp
   this.testEnvironment = new de.vimotest.examples.loginview.LoginViewModelTestEnvironmentImpl(); // C#
   ```

   Your implementation must therefore have exactly this class name, in the same package or namespace (and, in C++, the header name `LoginViewModelTestEnvironmentImpl.h`), and the generated stub must be left out of your build.
2. **The tests only see the generated ViewModel type.** `BuildSut()` returns the generated ViewModel type, so your ViewModel is a subclass of it (or, with the switch **generate abstract ViewModel**, an implementation of the abstract class; see [Generation Config](Generation-Config#generate-abstract-viewmodel-generateabstractviewmodel)). With **generate separated ViewModel controller** the environment has two methods, `BuildSutViewController()` and `GetViewModel()`, instead of `BuildSut()` ([Sample Sandbox and GenConfigs](Sample-Sandbox-and-GenConfigs#34-separateviewmodelcontroller)).

## The generated contract for `LoginViewModel`

Without generation switches the ViewModel is a concrete class: one private field and one getter per supported widget feature, and one empty method per command. In C++ and C# all methods are `virtual`; in Java all methods can be overridden.

```cpp
// C++ LoginViewModel.h (generated)
namespace de::vimotest::examples::loginview
{
  class LoginViewModel
  {
  public:
    virtual std::string getUsernameTextBoxText();
    virtual std::string getPasswordTextBoxText();
    virtual bool getIsShowPasswordCheckBoxChecked();
    virtual bool getIsLoginButtonEnabled();
    virtual std::string getErrorLabelText();
    virtual bool getIsErrorLabelVisible();
    virtual void loadViewModel();
    virtual void usernameTextBoxTextFilled(std::string text);
    virtual void passwordTextBoxTextFilled(std::string text);
    virtual void showPasswordCheckBoxChecked(bool isChecked);
    virtual void loginButtonClicked();
  private:
    std::string UsernameTextBoxText;
    ...
  };
}
```

Java (`LoginViewModel.java`) and C# (`LoginViewModel.cs`) declare the same members with `String`/`Boolean` and `string`/`bool`. Because the fields are private, a subclass keeps its own state and overrides the getters.

The Test Environment contract has one setter per kind of Given context used by the suites of this ViewModel, plus `Init()` and `BuildSut()`:

```java
// Java LoginViewModelTestEnvironment.java (generated)
public abstract class LoginViewModelTestEnvironment {
  public abstract void Init();
  public abstract void SetEmptyContext();
  public abstract void SetXmlElementContext(String xml);
  public abstract LoginViewModel BuildSut();
}
```
```cpp
// C++ LoginViewModelTestEnvironment.h (generated)
class LoginViewModelTestEnvironment
{
public:
  virtual ~LoginViewModelTestEnvironment() = default;
  virtual void Init() = 0;
  virtual void SetEmptyContext() = 0;
  virtual void SetXmlElementContext(std::string xml) = 0;
  virtual std::shared_ptr<LoginViewModel> BuildSut() = 0;
};
```

The generated stub `LoginViewModelTestEnvironmentImpl` implements all four with empty bodies and returns `null` / `nullptr` from `BuildSut()`. A generated test calls the setter of its Given, then `BuildSut()`, then the When methods on the returned ViewModel, then the Then getters. What each context passes is described in [Test Contexts (Given)](Test-Contexts-Given).

## Writing the hand-written parts

The repository contains no hand-written implementation for `LoginViewModel` in any language; the sandbox compiles against the generated stubs. The code below is a **skeleton derived from the generated contracts**: it shows where your code goes, not a finished login logic. A complete, working Java implementation is the Task Manager sample (`TaskListViewModelImpl`, `TaskListViewModelTestEnvironmentImpl`; see [Sample Task Manager](Sample-TaskManager#hand-written-application--test-environment-taskmanagersrcmainjava)).

### Java (skeleton)

```java
// Your code: LoginViewModelImpl.java
public class LoginViewModelImpl extends LoginViewModel {
  private String username = "";
  private String password = "";
  private boolean showPassword;

  @Override public String getUsernameTextBoxText() { return username; }
  @Override public void usernameTextBoxTextFilled(String text) { username = text; }
  @Override public Boolean getIsLoginButtonEnabled() { return !password.isEmpty(); }
  // ... remaining getters and commands
}

// Your code, replaces the generated stub: LoginViewModelTestEnvironmentImpl.java
// (same package as the generated LoginViewModelTestEnvironment)
public class LoginViewModelTestEnvironmentImpl extends LoginViewModelTestEnvironment {
  private String prefsXml;

  @Override public void Init() { }
  @Override public void SetEmptyContext() { prefsXml = null; }
  @Override public void SetXmlElementContext(String xml) { prefsXml = xml; }
  @Override public LoginViewModel BuildSut() { return new LoginViewModelImpl(/* preferences from prefsXml */); }
}
```

### C++ (skeleton)

```cpp
// Your code, replaces the generated stub: LoginViewModelTestEnvironmentImpl.h
#pragma once
#include "LoginViewModelTestEnvironment.h"

namespace de::vimotest::examples::loginview
{
  class LoginViewModelImpl : public LoginViewModel
  {
  public:
    std::string getUsernameTextBoxText() override { return username; }
    void usernameTextBoxTextFilled(std::string text) override { username = text; }
    bool getIsLoginButtonEnabled() override { return !password.empty(); }
    // ... remaining getters and commands
  private:
    std::string username, password;
  };

  class LoginViewModelTestEnvironmentImpl : public LoginViewModelTestEnvironment
  {
  public:
    void Init() override {}
    void SetEmptyContext() override { prefsXml.clear(); }
    void SetXmlElementContext(std::string xml) override { prefsXml = xml; }
    std::shared_ptr<LoginViewModel> BuildSut() override
    {
      return std::make_shared<LoginViewModelImpl>(/* preferences from prefsXml */);
    }
  private:
    std::string prefsXml;
  };
}
```

### C# (skeleton)

```csharp
// Your code, replaces the generated stub: LoginViewModelTestEnvironmentImpl.cs
namespace de.vimotest.examples.loginview
{
    public class LoginViewModelImpl : LoginViewModel
    {
        private string username = "", password = "";

        public override string getUsernameTextBoxText() => username;
        public override void usernameTextBoxTextFilled(string text) => username = text;
        public override bool getIsLoginButtonEnabled() => password.Length > 0;
        // ... remaining getters and commands
    }

    public class LoginViewModelTestEnvironmentImpl : LoginViewModelTestEnvironment
    {
        private string? prefsXml;

        public override void Init() { }
        public override void SetEmptyContext() => prefsXml = null;
        public override void SetXmlElementContext(string xml) => prefsXml = xml;
        public override LoginViewModel BuildSut() => new LoginViewModelImpl(/* preferences from prefsXml */);
    }
}
```

In a real application the ViewModel implementation lives in production code and the Test Environment implementation in test code; only the class name and namespace of the Test Environment implementation are fixed.

## Pulling the generated files into a build

### Java with Gradle and JUnit

The generated Java files are plain sources; the test suites import `org.junit.jupiter.api.Test` / `BeforeEach` and use `org.junit.Assert` for assertions, so the test classpath needs JUnit Jupiter plus JUnit 4 (`org.junit.Assert`).

- **Sandbox** ([`scripts/java/build.gradle`](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/scripts/java/build.gradle)): `packageGeneratedCode` copies all `.java` files into `src/main/java` and moves every file that contains `org.junit.jupiter` to `src/test/java`. The test dependencies are `junit-jupiter-api`/`-engine` 5.7.0, `junit-vintage-engine` 5.7.0 and `junit-platform-launcher` 1.7.0, with `useJUnitPlatform()`.
- **Task Manager** ([`taskmanager/build.gradle`](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/taskmanager/build.gradle#L16-L50)): the task `copyGeneratedSources` copies `source_gen` into `src/generated/java` (all `.java` except `*Test.java` and the generated `TaskListViewModelTestEnvironmentImpl.java`) and `src/generated/test` (`*Test.java`), and both folders are added as source directories. The excluded stub is replaced by the hand-written class in `src/main/java`. Details: [Sample Task Manager](Sample-TaskManager#gradle-sync-taskmanagerbuildgradle).

### C++ with CMake and GoogleTest

Each model gets two CMake fragments next to its sources. A fragment only sets two variables, with paths relative to its own location:

```cmake
# de.vimotest.examples.loginview.cmake (generated)
set(GENERATED_SOURCES
  ${CMAKE_CURRENT_LIST_DIR}/de/vimotest/examples/loginview/LoginViewModel.cpp
)
set(GENERATED_HEADERS
  ${CMAKE_CURRENT_LIST_DIR}/de/vimotest/examples/loginview/LoginViewModel.h
)

# de.vimotest.examples.loginview.tests.cmake (generated)
set(GENERATED_SOURCES
  ${CMAKE_CURRENT_LIST_DIR}/de/vimotest/examples/loginview/LoginViewModelTestEnvironmentImpl.cpp
  ${CMAKE_CURRENT_LIST_DIR}/de/vimotest/examples/loginview/LoginViewModelTests.cpp
)
set(GENERATED_HEADERS
  ${CMAKE_CURRENT_LIST_DIR}/de/vimotest/examples/loginview/LoginViewModelTestEnvironment.h
  ${CMAKE_CURRENT_LIST_DIR}/de/vimotest/examples/loginview/LoginViewModelTestEnvironmentImpl.h
)
```

Because every fragment overwrites `GENERATED_SOURCES`/`GENERATED_HEADERS`, the sandbox's [`scripts/cpp/CMakeLists.txt`](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/scripts/cpp/CMakeLists.txt) appends the variables to its own lists right after each `include`:

```cmake
set(CMAKE_CXX_STANDARD 17)

include(${CMAKE_SOURCE_DIR}/de/vimotest/examples/loginview/de.vimotest.examples.loginview.cmake)
list(APPEND SANDBOX_SOURCES ${GENERATED_SOURCES})
list(APPEND SANDBOX_HEADERS ${GENERATED_HEADERS})
# ... one block per model
add_library(sandbox_lib ${SANDBOX_SOURCES} ${SANDBOX_HEADERS})
target_include_directories(sandbox_lib PUBLIC ${CMAKE_SOURCE_DIR}/de/vimotest/sandbox)

include(${CMAKE_SOURCE_DIR}/de/vimotest/examples/loginview/de.vimotest.examples.loginview.tests.cmake)
list(APPEND SANDBOX_TEST_SOURCES ${GENERATED_SOURCES})
list(APPEND SANDBOX_TEST_HEADERS ${GENERATED_HEADERS})
# ... one block per model; GoogleTest v1.17.0 via FetchContent
add_executable(sandbox_tests ${SANDBOX_TEST_SOURCES} ${SANDBOX_TEST_HEADERS})
target_link_libraries(sandbox_tests sandbox_lib gtest_main)
```

Points to carry over into your own CMake project:

- The generated code needs C++17 (nested namespaces, `std::shared_ptr`) and GoogleTest; the suites have no `main`, so link `gtest_main` or provide one.
- Generated files include headers of other virtual packages relative to the model's output root (for example `#include "dependencies/LoggerSpy.h"` in `dependencies/calls/`), so add that root as include directory. In the sandbox it is `de/vimotest/sandbox`.
- The `.tests.cmake` fragment lists the generated stub `<VM>TestEnvironmentImpl.cpp`/`.h`. Remove these entries from the test source list after the `include` (for example with `list(REMOVE_ITEM ...)`) and add your own implementation instead; the sandbox compiles the stubs.

### C# with MSBuild and MSTest

Each model gets three MSBuild fragments with `Compile` items relative to the fragment (`$(MSBuildThisFileDirectory)`): `.sources.props` (ViewModel side), `.tests.props` (Test Environment, stub implementation and suites) and `.all.props` (both):

```xml
<!-- de.vimotest.examples.loginview.tests.props (generated) -->
<Project>
  <ItemGroup>
    <Compile Include="$(MSBuildThisFileDirectory)de/vimotest/examples/loginview/LoginViewModelTestEnvironment.cs" />
    <Compile Include="$(MSBuildThisFileDirectory)de/vimotest/examples/loginview/LoginViewModelTestEnvironmentImpl.cs" />
    <Compile Include="$(MSBuildThisFileDirectory)de/vimotest/examples/loginview/LoginViewModelTests.cs" />
  </ItemGroup>
</Project>
```

A project can `<Import>` the fragment it needs, for example the `.sources.props` in the production project and the `.tests.props` in the test project. The `.tests.props` also lists the stub `LoginViewModelTestEnvironmentImpl.cs`; remove it (`<Compile Remove="..." />` after the import) when you add your own implementation.

The sandbox itself does not use the fragments: `packageGeneratedCode` copies all `.cs` files into `src/` of an SDK-style project ([`scripts/csharp/Sandbox.csproj`](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/solutions/de.vimotest.sandbox/scripts/csharp/Sandbox.csproj), `net9.0`, `MSTest.TestFramework` 3.6.0), which compiles every file below its folder. That project only compiles the tests; it is not set up to run them.

## Running the tests

The commands below use the sandbox layout that `packageGeneratedCode` produces in `build/code-gen/sandbox/` (one folder per target, see [Build and Headless Generation](Build-and-Headless-Generation#compiling-the-generated-sandbox-code)). It needs the sources jar from a previous `./gradlew mpsBuild`. For your own project, run the same commands in the project into which you pulled the generated files.

**Expect failures until the hand-written parts exist.** The sandbox has no hand-written ViewModels or Test Environments; it builds against the generated stubs, whose `BuildSut()` returns `null` / `nullptr`. Run as-is, about one fifth of the tests pass (those that never touch the ViewModel). The others fail: a `NullPointerException` in Java, a `NullReferenceException` in C#, and an access violation in C++ (GoogleTest reports it as a failed test). For green tests, replace the stub `<VM>TestEnvironmentImpl` of each ViewModel as described in [Writing the hand-written parts](#writing-the-hand-written-parts).

What CI does with the sandbox code (`.github/workflows/workflow-build.yaml`):

| Target | CI job | What it does | Runs the tests? |
|---|---|---|---|
| Java | `buildAndTestSandboxJavaCode` → `./gradlew buildJavaSandboxProject` | `gradlew -p build/code-gen/sandbox/java assemble`: compiles the main sources only | no; the test sources are not compiled either |
| C++ | `buildCpp` → `./gradlew buildCppSandboxProject` | `cmake -S … -B …/build`, then `cmake --build …/build` (CMake 3.29) | no; builds `sandbox_tests` |
| C# | `buildCsharp` → `./gradlew buildCsharpSandboxProject` | `dotnet build Sandbox.sln` (.NET 9) | no; the project has no test adapter |

The `mpsTest` step of the same workflow runs the language tests inside MPS, not the generated tests.

### Java tests with JUnit

Requires a JDK; the repository's Gradle wrapper (8.10.2) needs JDK 17 or newer. From the repository root:

```sh
./gradlew packageGeneratedCode
./gradlew -p build/code-gen/sandbox/java test      # Windows: gradlew.bat -p build\code-gen\sandbox\java test
```

`scripts/java/build.gradle` already declares JUnit Jupiter, the vintage engine (which brings `org.junit.Assert`) and `useJUnitPlatform()`, so `test` compiles and runs all `*_Test` classes. The report is written to `build/code-gen/sandbox/java/build/reports/tests/test/index.html`. In the Task Manager sample, which has hand-written parts, the same step is `./gradlew :taskmanager:test` ([Sample Task Manager](Sample-TaskManager#running-the-sample)).

### C++ tests with GoogleTest

Requires CMake 3.10 or newer, a C++17 compiler and network access on the first configure (`FetchContent` downloads GoogleTest v1.17.0). In `build/code-gen/sandbox/cpp`:

```sh
cmake -S . -B build
cmake --build build
./build/sandbox_tests                 # single-configuration generators (Makefiles, Ninja)
build\Debug\sandbox_tests.exe         # Visual Studio generator (default configuration Debug)
```

`sandbox_tests` links `gtest_main`, so it is a complete test program; GoogleTest options such as `--gtest_filter=LoginViewModelTests.*` or `--gtest_brief=1` apply. The CMakeLists has no `enable_testing()` / `gtest_discover_tests()`, so `ctest` finds no tests; run the executable directly, or add those two lines in your own CMake project to use `ctest`.

### C# tests with MSTest

`scripts/csharp/Sandbox.csproj` references only `MSTest.TestFramework`, which is enough to compile the tests but not to run them. `dotnet test` additionally needs the test adapter and the test SDK. Add them to the project (in the sandbox: to the copy in `build/code-gen/sandbox/csharp`):

```xml
<ItemGroup>
  <PackageReference Include="MSTest.TestFramework" Version="3.6.0" />
  <PackageReference Include="MSTest.TestAdapter" Version="3.6.0" />
  <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.11.1" />
</ItemGroup>
```

Then, with the .NET 9 SDK (the project targets `net9.0`):

```sh
dotnet test Sandbox.sln
```

Filter single suites with `dotnet test --filter "FullyQualifiedName~LoginViewModelTests"`.

## See also

- [Generation Config](Generation-Config): abstract ViewModel, separate controller, parameter objects, capitalized names
- [Name Bindings](Name-Bindings): type, operation, field and file names and namespaces, for example to match existing types
- [Build and Headless Generation](Build-and-Headless-Generation#compiling-the-generated-sandbox-code): how CI packages and compiles the sandbox code
- [Known Issues](Known-Issues): generator limitations that affect integration
