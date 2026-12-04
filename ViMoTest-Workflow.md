# ViMoTest Workflow

<img width="406" alt="The GUI developer defines widgets and commands. The test developer supplies a Given context, invokes a command and checks widget state." src="https://github.com/user-attachments/assets/97f4ee1c-9c8a-4a62-8e62-393c3d7f6d5a">

Start with what the view can display and which commands it can send. A scenario can then exercise that contract before the application has a finished GUI.

---

## Workflow steps

### 1. Define the ViewModel

Choose the state a scenario can observe, such as the Login button’s enabled state. Declare the widgets, their supported features and commands, and any dependencies the ViewModel needs. In the Login example, declaring a click on `Login` produces the method `loginButtonClicked()`. The application implements what happens when the user clicks. [ViewModel Description DSL](ViewModel-Description-DSL) · [Generated LoginViewModel](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModel.java)

### 2. Design a test scenario

Create a feature test suite for your ViewModel. For example, **given** an empty context, **when** the view loads, the username is filled and the password is cleared, **then** the Login button is disabled. [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL) · [Generated Login case](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java#L30-L40)

### 3. Generate the contract and tests

Generate the ViewModel API, test cases and test environment for the selected target. In the application’s test environment, implement the context setters and `BuildSut()` so each case starts with its Given data and exercises a concrete ViewModel. [Task Manager test environment](Sample-TaskManager#hand-written-application--test-environment-taskmanagersrcmainjava)

### 4. Run the tests

Run the generated suite with the target’s test runner. Each assertion checks an observable result from the ViewModel. Task Manager uses JUnit to test the same implementation its JavaFX window uses.

## Try the workflow with Task Manager

Download and extract the [MPS 2026.2 samples ZIP](https://github.com/vimotest/mps-vimotest-samples/archive/48d646f8a7d7de9493234b068cbc98e81a2d9324.zip). With JDK 21, open a terminal in the extracted folder containing `gradlew` and run `./gradlew :taskmanager:test` (Windows PowerShell: `.\gradlew.bat :taskmanager:test`). The repository includes the generated Java, so this runs all 13 example cases without opening MPS. To see the same ViewModel in the desktop application, run `./gradlew :taskmanager:run`. [Sample walkthrough](Sample-TaskManager#running-the-sample)

To edit the specification, run `./gradlew prepareMps` from the samples root, then `./gradlew mpsOpenProjectInMpsForCurrentOs`. Open the `de.vimotest.examples.taskmanager` solution and its `de.vimotest.examples.taskview` model. After editing a scenario, run `./gradlew mpsBuild` and then `./gradlew :taskmanager:test` in a separate invocation so the Java project sees the regenerated sources. [Samples build](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/build.gradle) · [CI workflow](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/.github/workflows/workflow-build.yaml)
