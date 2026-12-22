# ViMoTest Workflow

This page tells the whole ViMoTest loop once, from the ViewModel description to coverage, and shows which artifacts are generated and which are written by hand. It is meant for everyone new to ViMoTest; for the hands-on version with the LoginView example, follow [Getting Started](Getting-Started).

![The seven stages: describe the ViewModel, write scenarios, choose devkit and config, generate, implement by hand, run the tests and analyse coverage. Refining the model starts the loop again.](https://raw.githubusercontent.com/wiki/vimotest/mps-vimotest/images/workflow-loop.svg)

ViMoTest follows the Model-View-ViewModel idea: the ViewModel holds the state a view displays and receives the commands a user triggers. Tests written against the ViewModel need no GUI framework, so a scenario can specify a screen before the GUI exists.

## Generated and hand-written artifacts

```mermaid
flowchart LR
    subgraph MPS["Modeled in MPS"]
        VM["ViewModel<br/>(viewmodel root)"]
        TS["Test scenarios<br/>(feature test suite)"]
        CFG["Devkit, plan,<br/>generation config"]
    end
    subgraph GEN["Generated into source_gen"]
        C["ViewModel contract"]
        TE["Abstract Test Environment"]
        T["Test classes<br/>JUnit 5 / GoogleTest / MSTest"]
        F["Build fragments<br/>.cmake / .props"]
    end
    subgraph HAND["Written by hand"]
        VMI["ViewModel implementation<br/>+ view (GUI)"]
        TEI["Test Environment implementation"]
    end
    VM --> C
    TS --> T
    TS --> TE
    CFG -.-> GEN
    VMI -->|implements| C
    TEI -->|implements| TE
    TEI -->|builds| VMI
    T -->|calls| TEI
    T -->|exercises| VMI
    VM -.->|coverage| COV["Coverage report<br/>(temporary, in MPS)"]
    TS -.-> COV
```

## Stages

1. **Describe the ViewModel.** Declare the widgets, their supported features (text, enabled, checked, rows, …), the commands, typed fields and dependencies. LoginView declares five widgets; a click on `Login` becomes `loginButtonClicked()`. → [ViewModel Description DSL](ViewModel-Description-DSL)
2. **Write scenarios.** A feature test suite targets one ViewModel. Each scenario has a Given context, When actions and Then assertions; for example, *given* an empty context, *when* the username is filled and the password cleared, *then* Login is not enabled. → [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL)
3. **Choose devkit and generation config.** The devkit selects the target (Java, C++, C# or all) and its generation plan; an optional generation config changes the shape of the code (abstract ViewModel, parameter objects, short test names, …). → [Devkits and Generation Plans](Devkits-and-GenPlans), [Generation Config](Generation-Config)
4. **Generate.** *Make* expands data-driven scenarios, translates ViewModels and suites into the intermediate language ALFI and generates the target code into `source_gen`. → [Architecture and Generation Pipeline](Architecture-and-Generation-Pipeline), [Build and Headless Generation](Build-and-Headless-Generation)
5. **Implement ViewModel and Test Environment.** The application implements the generated ViewModel contract. The Test Environment implementation turns each Given context into application state and returns the ViewModel under test from `BuildSut()`. → [The Test Environment](ViewModel-Test-Scenario-DSL#the-test-environment), [Integrating Generated Code](Integrating-Generated-Code)
6. **Run.** Compile generated and hand-written code together and run the target's test runner. Each test case calls the Given helpers, `BuildSut()`, the When helpers and the Then assertions on the ViewModel. → [Getting Started](Getting-Started#9-run-the-tests)
7. **Analyse coverage.** *Analyse ViewModel Coverage* on a ViewModel root reports which widgets, features and commands the scenarios use. → [Coverage Analysis](Coverage-Analysis)

When the ViewModel or a scenario changes, regenerate (stage 4); only the hand-written parts of stage 5 may need adjusting, because the generated files are overwritten on every make.

## Try the workflow with Task Manager

Download and extract the [MPS 2026.2 samples ZIP](https://github.com/vimotest/mps-vimotest-samples/archive/48d646f8a7d7de9493234b068cbc98e81a2d9324.zip). With JDK 21, open a terminal in the extracted folder containing `gradlew` and run `./gradlew :taskmanager:test` (Windows PowerShell: `.\gradlew.bat :taskmanager:test`). The repository includes the generated Java, so this runs all 13 example cases without opening MPS. To see the same ViewModel in the desktop application, run `./gradlew :taskmanager:run`. [Sample walkthrough](Sample-TaskManager#running-the-sample)

To edit the specification, run `./gradlew prepareMps` from the samples root, then `./gradlew mpsOpenProjectInMpsForCurrentOs`. Open the `de.vimotest.examples.taskmanager` solution and its `de.vimotest.examples.taskview` model. After editing a scenario, run `./gradlew mpsBuild` and then `./gradlew :taskmanager:test` in a separate invocation so the Java project sees the regenerated sources.

## See also

- [Getting Started](Getting-Started) · [Glossary](Glossary) · [JetBrains MPS Platform](JetBrains-MPS-Platform)
- [Sample: LoginView](Sample-LoginView) · [Sample: Task Manager](Sample-TaskManager)
