# Sample: Task Manager (`de.vimotest.examples.taskmanager`)

This walkthrough is for developers who want to see a complete ViMoTest round trip in Java: a model becomes a Java contract, a set of JUnit tests, and a JavaFX desktop application, and the tests exercise the same hand-written ViewModel that powers the application. The samples repository is configured for MPS 2026.2 and downloads the ViMoTest release `2026.2.0` (`mps-vimotest.zip`); the release tag is independent of the plugin version stored in the plugin descriptor ([Build and Headless Generation](Build-and-Headless-Generation#build-model-devimotestbuild)). [Sample build configuration](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/build.gradle)

The MPS solution contains `TaskListViewModel`, the priority images, the generation settings, and three test suites. The `taskmanager` Gradle project combines the generated abstract ViewModel and row classes, test environment contract, and JUnit tests with the hand-written application. [Task Manager model](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/solutions/de.vimotest.examples.taskmanager/models/de.vimotest.examples.taskview.mps) · [JavaFX build](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/taskmanager/build.gradle)

---

## 1. Architecture & Build Configuration

### MPS Solution Configuration (`de.vimotest.examples.taskmanager.msd`)

* **Module**: `de.vimotest.examples.taskmanager`
* **Generation plan**: The solution's generator facet selects `ViMoTestToJavaGenPlan` (model `de.vimotest.genplan.vimotestToJava@genplan`) for Java generation ([Devkits and GenPlans](Devkits-and-GenPlans#how-a-plan-is-attached-to-a-model)). [Solution descriptor](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/solutions/de.vimotest.examples.taskmanager/de.vimotest.examples.taskmanager.msd#L8-L13)
* **Generation Configuration** (in `de.vimotest.examples.taskview.mps`):
  * `generateAbstractViewModel = true`: Generates `TaskListViewModel` and `TaskListViewModelTasksRow` as abstract Java classes with hand-written subclasses (`TaskListViewModelImpl`, `TaskListViewModelTasksRowImpl`) in the JavaFX project.

### Image Registry (`TaskImages`)

The model defines an `ImageDefinitionRegistry` named `TaskImages` with 16×16 priority icons and a closed image set `PriorityImages`:

| Image Name | Source Path | Dimensions | Member of `PriorityImages` |
|---|---|---|---|
| `PrioLow` | `images/image_prio_low.png` | 16 × 16 | Yes |
| `PrioMedium` | `images/image_prio_medium.png` | 16 × 16 | Yes |
| `PrioHigh` | `images/image_prio_high.png` | 16 × 16 | Yes |

In the JavaFX project, these correspond to `taskmanager/src/main/resources/PrioLow.png`, `PrioMedium.png`, and `PrioHigh.png`.

---

## 2. Modeled ViewModel (`TaskListViewModel`)

![MPS 2026.2 displays the three-column Tasks widget, two buttons, and the load, select and click commands](https://raw.githubusercontent.com/wiki/vimotest/mps-vimotest/images/task-manager-viewmodel.png)

`TaskListViewModel` models a load command, a three-column table, and two action buttons. The test environment supplies a `TaskManager` to the concrete ViewModel. Each row implementation calls `DueDateFormatter` for its due-date tooltip. [Modeled commands and state](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/solutions/de.vimotest.examples.taskmanager/models/de.vimotest.examples.taskview.mps#L848-L973)

### Commands (`ViewModelCommandSection`)

| Command / Widget Action | Type | Generated Method |
|---|---|---|
| `LoadViewModel` | `LoadCommand` | `public abstract void loadViewModel()` |
| `Tasks` row selection | `SelectRowCommand` | `public abstract void tasksTableRowSelected(String rowHandle)` |
| `AddNewTask` click | `ClickCommand` | `public abstract void addNewTaskButtonClicked()` |
| `DeleteTask` click | `ClickCommand` | `public abstract void deleteTaskButtonClicked()` |

### Widgets & State (`ViewModelStateSection`)

#### TableView: `Tasks`

* Each row has a string handle, available through `getRowHandle()`.
* `getTasksTableRows()` returns the ordered rows. The sample leaves **generate table updating flag property** off.
* `getTasksTableSelectedRow()` returns the string handle of the selected row.
* Table-level visibility and enabled features are off.

The row class `TaskListViewModelTasksRow` exposes the following columns.

| Column Header | Cell Widget Type | Cell Name | Supported state and editor defaults | Generated Row Methods |
|---|---|---|---|---|
| `Priority` | `ImageWidget` | `Priority` | `ImageSourceFeature` based on `PriorityImages`, default `PrioMedium` | `String getPriorityImageName()` |
| `Task Name` | `LabelWidget` | `Task Name` | `TextFeature` (default `"My Task"`); `TextColorFeature` (supported, default `"black"`) | `String getTaskNameLabelText()`<br>`String getTaskNameLabelTextColor()` |
| `Due Date` | `LabelWidget` | `Due Date` | `TextFeature` (default `"2024/12/04"`); `ToolTipFeature` (supported, default `"4th Dec 2024"`); `TextColorFeature` (supported, default `"black"`) | `String getDueDateLabelText()`<br>`String getDueDateLabelToolTip()`<br>`String getDueDateLabelTextColor()` |

#### Buttons

| Widget | Type | Supported state and editor defaults | Generated ViewModel Methods |
|---|---|---|---|
| `AddNewTask` | `ButtonWidget` | Caption `"Add New"` in the editor, enabled state and click command | `Boolean getIsAddNewTaskButtonEnabled()`<br>`void addNewTaskButtonClicked()` |
| `DeleteTask` | `ButtonWidget` | Caption `"Delete"` in the editor, enabled state and click command | `Boolean getIsDeleteTaskButtonEnabled()`<br>`void deleteTaskButtonClicked()` |

---

## 3. Modeled Test Suites

Three `ViewModelFeatureTestSuite` nodes target `TaskListViewModel`. Test data is supplied via `DataTableContext` nodes configured with `generationMode = JSON`, which generate a string containing the rows and pass it to `testEnvironment.SetDataTableJson(...)`. The generated text uses unquoted field names, which the sample's Gson reader accepts. The worked `Load Tasks and Add New` example shows the same input with quoted JSON keys.

### 3.1 `TaskListViewModel_LoadTests` (6 tests)

The six generated cases cover initial loading, selection, priority images, the sample’s fixed 2023 color rule, and due-date tooltips. [Generated load tests](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/solutions/de.vimotest.examples.taskmanager/source_gen/de/vimotest/examples/taskview/TaskListViewModel_LoadTests_Test.java)

| Scenario | Given Context (`JSON` DataTable) | When | Then Assertions |
|---|---|---|---|
| **Load Empty Tasks** | *(none)* | `LoadViewModel` | `Tasks` has 0 rows |
| **Load one Task with all values** | `oneTask`: `[{ id:"0", name:"A", priority:"low", dueDate:"2024/12/01" }]` | `LoadViewModel` | `Tasks` has 1 row: handle `"0"`, `Priority`=`PrioLow`, `Task Name`=`"A"`, `Due Date`=`"2024/12/01"` |
| **Initial selection** | `twoTasks`: `[{ id:"0", name:"A" }, { id:"1", name:"B" }]` | `LoadViewModel` | `Tasks` has 2 rows (`"0"` -> `"A"`, `"1"` -> `"B"`, ignoring `Priority` & `Due Date` columns) and selected row handle `"0"` |
| **Load Tasks with all three priority levels** | `priorityCombinations`: ids `"0"`, `"1"`, `"2"` with `"low"`, `"medium"`, `"high"` | `LoadViewModel` | `Tasks` has 3 rows with `Priority` images `PrioLow`, `PrioMedium`, `PrioHigh` (ignoring `Task Name` & `Due Date` columns) |
| **Due Date from 2023** | `dueDate2023`: `[{ id:"0", name:"Task A", dueDate:"2023/01/01" }]` | `LoadViewModel` | Row `"0"` has `Task Name`=`"Task A"` with text color `"red"`, `Due Date`=`"2023/01/01"` with text color `"red"` (ignoring `Priority`) |
| **Due Date Tooltip** | `dueDate2024`: `[{ id:"0", name:"Task A", dueDate:"2024/10/11" }]` | `LoadViewModel` | Row `"0"` has `Due Date`=`"2024/10/11"` and tooltip `"11th October 2024"` (ignoring `Priority` & `Task Name`) |

### 3.2 `TaskListViewModel_AddDeleteTests` (6 tests)

The six generated cases cover adding a task, deleting from each position, emptying the table, and checking the buttons after the last deletion. [Generated add/delete tests](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/solutions/de.vimotest.examples.taskmanager/source_gen/de/vimotest/examples/taskview/TaskListViewModel_AddDeleteTests_Test.java)

| Scenario | Given Context (`JSON` DataTable) | When-Then Cases |
|---|---|---|
| **Add New Task** | `oneTask` (`id:"0", name:"A", priority:"low", dueDate:"2024/12/01"`) | `LoadViewModel` -> click `AddNewTask` => 2 rows (`"0"`: `"A"` with ignored `Priority`/`Due Date` cells; `"1"`: `PrioMedium`, `"<New Task>"`, `""`) and selected row handle `"1"` |
| **Delete Task** (4 sub-scenarios) | `threeTasks` (`id:"0"/"A"`, `id:"1"/"B"`, `id:"2"/"C"`) | 1. `LoadViewModel` -> select `"0"` -> click `DeleteTask` => rows `"1"` (`"B"`), `"2"` (`"C"`), selected `"1"`<br>2. `LoadViewModel` -> select `"1"` -> click `DeleteTask` => rows `"0"` (`"A"`), `"2"` (`"C"`), selected `"2"`<br>3. `LoadViewModel` -> select `"2"` -> click `DeleteTask` => rows `"0"` (`"A"`), `"1"` (`"B"`), selected `"1"`<br>4. `LoadViewModel` -> click `DeleteTask` × 3 => 0 rows |
| **Delete disabled if nothing selected** | `emptyTasks` (`[{ id:"0", name:"Task A", dueDate:"2023/01/01" }]`) | `LoadViewModel` -> select `"0"` -> click `DeleteTask` => `AddNewTask` is enabled (`true`), `DeleteTask` is not enabled (`false`) |

### 3.3 `TaskListViewModel_ComplexTests` (1 test)

This scenario follows two tasks through loading and adding a third. The generated test checks the ViewModel’s row values, tooltips, colors, selection, and button states. [Generated complex test](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/solutions/de.vimotest.examples.taskmanager/source_gen/de/vimotest/examples/taskview/TaskListViewModel_ComplexTests_Test.java)

![Load Tasks and Add New in MPS 2026.2. The Given table contains Exercise and Taxes. After loading and adding, the Then table shows three rows with the new task selected.](https://raw.githubusercontent.com/wiki/vimotest/mps-vimotest/images/task-manager-complex-scenario.png)

* **Scenario**: `Load Tasks and Add New`
* **Given (`sampleTasks`)**:
  ```json
  [
    { "id": "0", "name": "Exercise", "priority": "low", "dueDate": "2024/01/04" },
    { "id": "1", "name": "Taxes", "priority": "high", "dueDate": "2023/12/31" }
  ]
  ```
* **When**: `LoadViewModel` -> click `AddNewTask`
* **Then**:
  * `Tasks` has 3 rows:
    * Row `"0"`: `PrioLow`, `"Exercise"`, `"2024/01/04"` (tooltip `"4th January 2024"`)
    * Row `"1"`: `PrioHigh`, `"Taxes"` (color `"red"`), `"2023/12/31"` (color `"red"`, tooltip `"31st December 2023"`)
    * Row `"2"`: `PrioMedium`, `"<New Task>"`, `""`
  * Selected row handle is `"2"`
  * `AddNewTask` is enabled and `DeleteTask` is enabled

---

## 4. Generated Artifacts (`source_gen/`)

MPS generates seven Java files into `solutions/de.vimotest.examples.taskmanager/source_gen/de/vimotest/examples/taskview/`:

### `TaskListViewModel.java`

The generated contract exposes the table state, button state, and four commands. [ViewModel source](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/solutions/de.vimotest.examples.taskmanager/source_gen/de/vimotest/examples/taskview/TaskListViewModel.java)

```java
package de.vimotest.examples.taskview;

import java.util.List;

public abstract class TaskListViewModel {
  public abstract List<TaskListViewModelTasksRow> getTasksTableRows();
  public abstract String getTasksTableSelectedRow();
  public abstract Boolean getIsAddNewTaskButtonEnabled();
  public abstract Boolean getIsDeleteTaskButtonEnabled();
  public abstract void loadViewModel();
  public abstract void tasksTableRowSelected(String rowHandle);
  public abstract void addNewTaskButtonClicked();
  public abstract void deleteTaskButtonClicked();
}
```

### `TaskListViewModelTasksRow.java`

Each row exposes a string handle and the properties that tests can assert. [Row source](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/solutions/de.vimotest.examples.taskmanager/source_gen/de/vimotest/examples/taskview/TaskListViewModelTasksRow.java)

```java
package de.vimotest.examples.taskview;

public abstract class TaskListViewModelTasksRow {
  public abstract String getPriorityImageName();
  public abstract String getTaskNameLabelText();
  public abstract String getTaskNameLabelTextColor();
  public abstract String getDueDateLabelText();
  public abstract String getDueDateLabelToolTip();
  public abstract String getDueDateLabelTextColor();
  public abstract String getRowHandle();
}
```

### `TaskListViewModelTestEnvironment.java`

Each test uses the environment to construct the system under test. [Test environment contract](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/solutions/de.vimotest.examples.taskmanager/source_gen/de/vimotest/examples/taskview/TaskListViewModelTestEnvironment.java)

```java
package de.vimotest.examples.taskview;

public abstract class TaskListViewModelTestEnvironment {
  public abstract void Init();
  public abstract void SetDataTableJson(String json);
  public abstract TaskListViewModel BuildSut();
}
```
*(MPS also generates a stub `TaskListViewModelTestEnvironmentImpl.java` in `source_gen/`, which is excluded when copying into `taskmanager` so the application's real test environment implementation is used.)*

### `TaskListViewModel_ComplexTests_Test.java` (excerpt)
The full method name lists every Given, When and Then step (`..._then_Tasks_has_3_rows_and_selected_row_handle_2_and_AddNewTask_is_enabled_and_DeleteTask_is_enabled`); see [Naming of generated tests](ViewModel-Test-Scenario-DSL#naming-of-generated-tests).

```java
public class TaskListViewModel_ComplexTests_Test {
  private TaskListViewModel sut;
  private TaskListViewModelTestEnvironment testEnvironment;
  private String sampleTasks = "[ { id:\"0\", name:\"Exercise\", ... },\n  { id:\"1\", name:\"Taxes\", ... } ]";

  @Test
  public void test_Load_Tasks_and_Add_New_given_sampleTasks_when_LoadViewModel_..._DeleteTask_is_enabled() throws Exception {
    this.given_sampleTasks();
    this.BuildSut();
    this.when_LoadViewModel();
    this.when_click_AddNewTask();
    this.then_Tasks_has_3_rows_and_selected_row_handle_2();
    this.then_AddNewTask_is_enabled();
    this.then_DeleteTask_is_enabled();
  }

  @BeforeEach
  public void setUp() {
    this.testEnvironment = new TaskListViewModelTestEnvironmentImpl();
    this.testEnvironment.Init();
  }
  // Remaining generated helper methods omitted.
}
```

---

## 5. JavaFX Integration (`taskmanager/`)

![JavaFX Task Manager after clicking Create Task, with the third row selected](https://raw.githubusercontent.com/wiki/vimotest/mps-vimotest/images/task-manager-javafx.png)

The desktop application starts with its own two demo tasks. Clicking *Create Task* invokes the same `addNewTaskButtonClicked()` method used by the generated scenario. The JavaFX table also displays the row ID. The same integration pattern for C++ and C# is described in [Integrating Generated Code](Integrating-Generated-Code). [JavaFX bindings](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/taskmanager/src/main/java/de/vimotest/examples/taskview/MainApp.java)

### Gradle Sync (`taskmanager/build.gradle`)

`taskmanager/build.gradle` configures Java 17, JavaFX `17.0.9` (`javafx.controls`, `javafx.fxml`, `javafx.web`, `javafx.media`), Gson `2.8.8`, and JUnit 5 (`5.9.2`, plus JUnit 4 `4.13.2` for `org.junit.Assert` used in generated assertions).

The `copyGeneratedSources` task bridges MPS `source_gen/` into `taskmanager/src/generated/` and excludes the generated test environment stub. The delete and copy statements run during Gradle project configuration. Run the Java build in a separate Gradle invocation after MPS generation so it picks up the new sources. [Copy task and source sets](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/taskmanager/build.gradle#L16-L50)

```groovy
sourceSets {
    main {
        java { srcDirs 'src/generated/java' }
    }
    test {
        java { srcDirs 'src/generated/test' }
    }
}

task copyGeneratedSources {
    group 'copy-vimotest-generated-sources'
    def generatedDir = "$rootDir/solutions/de.vimotest.examples.taskmanager/source_gen"
    delete 'src/generated'

    copy {
        from generatedDir
        into 'src/generated/java'
        include '**/*.java'
        exclude '**/*Test.java', '**/TaskListViewModelTestEnvironmentImpl.java'
    }
    copy {
        from generatedDir
        into 'src/generated/test'
        include '**/*Test.java'
    }
}
```

The root `mpsTest` task runs `mpsAntCheck`, then invokes `./gradlew test` inside `taskmanager/`. Generation and compilation of the MPS project are separate steps under `mpsBuild`. [Root Gradle tasks](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/build.gradle#L18-L47)

### Hand-Written Application & Test Environment (`taskmanager/src/main/java/...`)

| File | Role |
|---|---|
| `logic/Task.java` | Domain entity (`id`, `name`, `dueDate`, `priority`), with default constructor (`"<New Task>"`, `null`, `"medium"`). |
| `logic/TaskManager.java` | In-memory task store tracking `nextId` (`addTask(...)`, `addTasks(...)`, `getTasks()`). |
| `logic/DueDateFormatter.java` | Formats `YYYY/MM/DD` into human-readable tooltips (e.g., `"2024/10/11"` -> `"11th October 2024"`). |
| [`viewmodel/TaskListViewModelTasksRowImpl.java`](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/taskmanager/src/main/java/de/vimotest/examples/taskview/viewmodel/TaskListViewModelTasksRowImpl.java) | Extends `TaskListViewModelTasksRow`. Wraps `id`, `name`, `dueDate`, and `priority` in JavaFX `StringProperty` instances; maps `"low"`/`"medium"`/`"high"` to `"PrioLow"`/`"PrioMedium"`/`"PrioHigh"`; highlights `2023*` due dates in `"red"` (otherwise `"black"`); delegates `getDueDateLabelToolTip()` to `DueDateFormatter.formatDueDate(...)`. |
| [`viewmodel/TaskListViewModelImpl.java`](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/taskmanager/src/main/java/de/vimotest/examples/taskview/viewmodel/TaskListViewModelImpl.java) | Extends `TaskListViewModel`. Holds `ObservableList<TaskListViewModelTasksRowImpl>`, `StringProperty selectedRow`, and `BooleanProperty` flags for button enablement. Implements `loadViewModel()`, `tasksTableRowSelected(rowHandle)`, `addNewTaskButtonClicked()`, and `deleteTaskButtonClicked()` (updating selection to the next/previous remaining row or `""`). |
| [`TaskListViewModelTestEnvironmentImpl.java`](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/taskmanager/src/main/java/de/vimotest/examples/taskview/TaskListViewModelTestEnvironmentImpl.java) | Extends `TaskListViewModelTestEnvironment`. Stores JSON from `SetDataTableJson(String)`, deserializes it with `Gson` (`gson.fromJson(tasksJson, Task[].class)`), populates a fresh `TaskManager`, and returns `new TaskListViewModelImpl(taskManager)` from `BuildSut()`. |
| [`MainApp.java`](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/taskmanager/src/main/java/de/vimotest/examples/taskview/MainApp.java) | JavaFX `Application` creating a `TableView<TaskListViewModelTasksRowImpl>` bound to `taskListViewModel.getTasks()`, rendering priority PNGs via a custom `TableCell` (`getResourceAsStream(item + ".png")`), binding button `disableProperty()` to `*ButtonEnabledProperty().not()`, synchronizing table selection bidirectionally with `selectedRowProperty()` using an `AtomicBoolean` guard, and invoking `taskListViewModel.loadViewModel()`. |

The JavaFX window shows ID, Priority, Name, and Due Date, with **Create Task** and **Delete Task** buttons. The color and tooltip assertions call the row getters directly. `MainApp` binds the date column to the date string and uses the default text cell. [JavaFX table and button bindings](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/taskmanager/src/main/java/de/vimotest/examples/taskview/MainApp.java#L32-L83)

### Running the Sample

Start in the root of `mps-vimotest-samples` with JDK 21, as used in the sample’s CI. The generated sources are checked in, so you can run the tests and open the desktop window immediately. In PowerShell, use `.\gradlew.bat` for `./gradlew`. [Sample CI workflow](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/.github/workflows/workflow-build.yaml)

```bash
./gradlew :taskmanager:test
./gradlew :taskmanager:run
```

After changing the MPS model, prepare the matching MPS bundle, regenerate, and run the Java checks. Use separate invocations as shown.

```bash
./gradlew prepareMps
./gradlew mpsBuild
./gradlew :taskmanager:copyGeneratedSources :taskmanager:check
```
