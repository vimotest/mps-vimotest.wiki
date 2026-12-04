# Sample: Task Manager (`de.vimotest.examples.taskmanager`)

The Task Manager sample demonstrates end-to-end **ViMoTest** usage from modeled ViewModels and test specifications in JetBrains MPS to a working **JavaFX** desktop application built with Gradle.

It consists of two parts inside the `mps-vimotest-samples` repository:
1. **MPS Solution (`solutions/de.vimotest.examples.taskmanager/`)**: Defines the `TaskListViewModel` contract, priority image registry, generation configuration, and three ViMoTest test suites in `models/de.vimotest.examples.taskview.mps`.
2. **JavaFX Application (`taskmanager/`)**: Consumes the generated abstract ViewModel, row interface, test environment contract, and JUnit 5 test suites from `solutions/de.vimotest.examples.taskmanager/source_gen/` and provides concrete JavaFX ViewModel implementations, domain logic, and UI bindings.

---

## 1. Architecture & Build Configuration

### MPS Solution Configuration (`de.vimotest.examples.taskmanager.msd`)

* **Module**: `de.vimotest.examples.taskmanager`
* **Generator Plan**: `de.vimotest.genplan.vimotestToJava@genplan` — generates Java-only artifacts (no C++ or C# outputs).
* **Generation Configuration** (in `de.vimotest.examples.taskview.mps`):
  * `generateAbstractViewModel = true`: Generates `TaskListViewModel` and `TaskListViewModelTasksRow` as `public abstract class` types rather than concrete classes, enabling hand-written subclasses (`TaskListViewModelImpl`, `TaskListViewModelTasksRowImpl`) in the JavaFX project.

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

The ViewModel `TaskListViewModel` (`baseName = "TaskListViewModel"`) models a task list view with a load command, a 3-column table view, and two action buttons. No external service dependencies (`DependencySection`) are modeled on the ViewModel itself; instead, `TaskManager` and `DueDateFormatter` are wired in the Java implementation and `TestEnvironment`.

### Commands (`ViewModelCommandSection`)

| Command / Widget Action | Type | Generated Method |
|---|---|---|
| `LoadViewModel` | `LoadCommand` | `public abstract void loadViewModel()` |
| `Tasks` row selection | `SelectRowCommand` | `public abstract void tasksTableRowSelected(String rowHandle)` |
| `AddNewTask` click | `ClickCommand` | `public abstract void addNewTaskButtonClicked()` |
| `DeleteTask` click | `ClickCommand` | `public abstract void deleteTaskButtonClicked()` |

### Widgets & State (`ViewModelStateSection`)

#### TableView: `Tasks`
* **Row Handle**: `StringRowHandle` (`getRowHandle()` returns `String`)
* **Updating Rows Flag**: `UpdatingRowsFlagCustomFeature` enabled
* **Selected Row**: `SelectedRowFeature` supported (`getTasksTableSelectedRow()` returns `String`)
* **Visibility & Enabled**: `VisibilityFeature`, `EnabledFeature` (present in model; `supported` not set on table level)
* **Columns & Row Structure (`TaskListViewModelTasksRow`)**:

| Column Header | Cell Widget Type | Cell Name | Modeled Features & Defaults | Generated Row Methods |
|---|---|---|---|---|
| `Priority` | `ImageWidget` | `Priority` | `ImageSourceFeature` based on `PriorityImages`, default `PrioMedium`; `EnabledFeature`; `VisibilityFeature` | `String getPriorityImageName()` |
| `Task Name` | `LabelWidget` | `Task Name` | `TextFeature` (default `"My Task"`); `TextColorFeature` (supported, default `"black"`); `ToolTipFeature`; `EnabledFeature`; `VisibilityFeature` | `String getTaskNameLabelText()`<br>`String getTaskNameLabelTextColor()` |
| `Due Date` | `LabelWidget` | `Due Date` | `TextFeature` (default `"2024/12/04"`); `ToolTipFeature` (supported, default `"4th Dec 2024"`); `TextColorFeature` (supported, default `"black"`); `EnabledFeature`; `VisibilityFeature` | `String getDueDateLabelText()`<br>`String getDueDateLabelToolTip()`<br>`String getDueDateLabelTextColor()` |

#### Buttons
| Widget | Type | Modeled Features & Defaults | Generated ViewModel Methods |
|---|---|---|---|
| `AddNewTask` | `ButtonWidget` | `TextFeature` (`"Add New"`), `EnabledFeature` (`supported = true`), `VisibilityFeature`, `ClickCommand` | `Boolean getIsAddNewTaskButtonEnabled()`<br>`void addNewTaskButtonClicked()` |
| `DeleteTask` | `ButtonWidget` | `TextFeature` (`"Delete"`), `EnabledFeature` (`supported = true`), `VisibilityFeature`, `ClickCommand` | `Boolean getIsDeleteTaskButtonEnabled()`<br>`void deleteTaskButtonClicked()` |

---

## 3. Modeled Test Suites

Three `ViewModelFeatureTestSuite` nodes target `TaskListViewModel`. Test data is supplied via `DataTableContext` nodes configured with `generationMode = JSON`, which generate JSON array string fields and `testEnvironment.SetDataTableJson(...)` calls.

### 3.1 `TaskListViewModel_LoadTests` (6 tests)

Tests initial loading, selection, priority icon mapping, overdue coloring, and due-date tooltip formatting:

| Scenario | Given Context (`JSON` DataTable) | When | Then Assertions |
|---|---|---|---|
| **Load Empty Tasks** | *(none)* | `LoadViewModel` | `Tasks` has 0 rows |
| **Load one Task with all values** | `oneTask`: `[{ id:"0", name:"A", priority:"low", dueDate:"2024/12/01" }]` | `LoadViewModel` | `Tasks` has 1 row: handle `"0"`, `Priority`=`PrioLow`, `Task Name`=`"A"`, `Due Date`=`"2024/12/01"` |
| **Initial selection** | `twoTasks`: `[{ id:"0", name:"A" }, { id:"1", name:"B" }]` | `LoadViewModel` | `Tasks` has 2 rows (`"0"` -> `"A"`, `"1"` -> `"B"`, ignoring `Priority` & `Due Date` columns) and selected row handle `"0"` |
| **Load Tasks with all three priority levels** | `priorityCombinations`: ids `"0"`, `"1"`, `"2"` with `"low"`, `"medium"`, `"high"` | `LoadViewModel` | `Tasks` has 3 rows with `Priority` images `PrioLow`, `PrioMedium`, `PrioHigh` (ignoring `Task Name` & `Due Date` columns) |
| **Due Date from 2023** | `dueDate2023`: `[{ id:"0", name:"Task A", dueDate:"2023/01/01" }]` | `LoadViewModel` | Row `"0"` has `Task Name`=`"Task A"` with text color `"red"`, `Due Date`=`"2023/01/01"` with text color `"red"` (ignoring `Priority`) |
| **Due Date Tooltip** | `dueDate2024`: `[{ id:"0", name:"Task A", dueDate:"2024/10/11" }]` | `LoadViewModel` | Row `"0"` has `Due Date`=`"2024/10/11"` and tooltip `"11th October 2024"` (ignoring `Priority` & `Task Name`) |

### 3.2 `TaskListViewModel_AddDeleteTests` (6 tests)

Tests creating tasks, deleting tasks from different positions, deleting until empty, and button enablement states:

| Scenario | Given Context (`JSON` DataTable) | When-Then Cases |
|---|---|---|
| **Add New Task** | `oneTask` (`id:"0", name:"A", priority:"low", dueDate:"2024/12/01"`) | `LoadViewModel` -> click `AddNewTask` => 2 rows (`"0"`: `"A"` with ignored `Priority`/`Due Date` cells; `"1"`: `PrioMedium`, `"<New Task>"`, `""`) and selected row handle `"1"` |
| **Delete Task** (4 sub-scenarios) | `threeTasks` (`id:"0"/"A"`, `id:"1"/"B"`, `id:"2"/"C"`) | 1. `LoadViewModel` -> select `"0"` -> click `DeleteTask` => rows `"1"` (`"B"`), `"2"` (`"C"`), selected `"1"`<br>2. `LoadViewModel` -> select `"1"` -> click `DeleteTask` => rows `"0"` (`"A"`), `"2"` (`"C"`), selected `"2"`<br>3. `LoadViewModel` -> select `"2"` -> click `DeleteTask` => rows `"0"` (`"A"`), `"1"` (`"B"`), selected `"1"`<br>4. `LoadViewModel` -> click `DeleteTask` × 3 => 0 rows |
| **Delete disabled if nothing selected** | `emptyTasks` (`[{ id:"0", name:"Task A", dueDate:"2023/01/01" }]`) | `LoadViewModel` -> select `"0"` -> click `DeleteTask` => `AddNewTask` is enabled (`true`), `DeleteTask` is not enabled (`false`) |

### 3.3 `TaskListViewModel_ComplexTests` (1 test)

Combines loading, overdue formatting, tooltip verification, adding a new task, row selection, and button states in a single end-to-end scenario:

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
```java
public class TaskListViewModel_ComplexTests_Test {
  private TaskListViewModel sut;
  private TaskListViewModelTestEnvironment testEnvironment;
  private String sampleTasks = "[ { id:\"0\", name:\"Exercise\", priority:\"low\", dueDate:\"2024/01/04\" },\n  { id:\"1\", name:\"Taxes\", priority:\"high\", dueDate:\"2023/12/31\" } ]";

  @Test
  public void test_Load_Tasks_and_Add_New_given_sampleTasks_when_LoadViewModel_and_click_AddNewTask_then_Tasks_has_3_rows_and_selected_row_handle_2_and_AddNewTask_is_enabled_and_DeleteTask_is_enabled() throws Exception {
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
  ...
```

---

## 5. JavaFX Integration (`taskmanager/`)

### Gradle Sync (`taskmanager/build.gradle`)

`taskmanager/build.gradle` configures Java 17, JavaFX `17.0.9` (`javafx.controls`, `javafx.fxml`, `javafx.web`, `javafx.media`), Gson `2.8.8`, and JUnit 5 (`5.9.2`, plus JUnit 4 `4.13.2` for `org.junit.Assert` used in generated assertions).

The `copyGeneratedSources` task bridges MPS `source_gen/` into `taskmanager/src/generated/` *(note: root `README.md` refers to `src/taskmanager/generated`, whereas `build.gradle` targets `src/generated/java` and `src/generated/test`)*:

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

The root `mps-vimotest-samples/build.gradle` defines `mpsTest` to depend on `mpsAntCheck` and then execute `./gradlew test` inside `taskmanager/`, verifying both the MPS build and the JavaFX test suite together.

### Hand-Written Application & Test Environment (`taskmanager/src/main/java/...`)

| File | Role |
|---|---|
| `logic/Task.java` | Domain entity (`id`, `name`, `dueDate`, `priority`), with default constructor (`"<New Task>"`, `null`, `"medium"`). |
| `logic/TaskManager.java` | In-memory task store tracking `nextId` (`addTask(...)`, `addTasks(...)`, `getTasks()`). |
| `logic/DueDateFormatter.java` | Formats `YYYY/MM/DD` into human-readable tooltips (e.g., `"2024/10/11"` -> `"11th October 2024"`). |
| `viewmodel/TaskListViewModelTasksRowImpl.java` | Extends `TaskListViewModelTasksRow`. Wraps `id`, `name`, `dueDate`, and `priority` in JavaFX `StringProperty` instances; maps `"low"`/`"medium"`/`"high"` to `"PrioLow"`/`"PrioMedium"`/`"PrioHigh"`; highlights `2023*` due dates in `"red"` (otherwise `"black"`); delegates `getDueDateLabelToolTip()` to `DueDateFormatter.formatDueDate(...)`. |
| `viewmodel/TaskListViewModelImpl.java` | Extends `TaskListViewModel`. Holds `ObservableList<TaskListViewModelTasksRowImpl>`, `StringProperty selectedRow`, and `BooleanProperty` flags for button enablement. Implements `loadViewModel()`, `tasksTableRowSelected(rowHandle)`, `addNewTaskButtonClicked()`, and `deleteTaskButtonClicked()` (updating selection to the next/previous remaining row or `""`). |
| `TaskListViewModelTestEnvironmentImpl.java` | Extends `TaskListViewModelTestEnvironment`. Stores JSON from `SetDataTableJson(String)`, deserializes it with `Gson` (`gson.fromJson(tasksJson, Task[].class)`), populates a fresh `TaskManager`, and returns `new TaskListViewModelImpl(taskManager)` from `BuildSut()`. |
| `MainApp.java` | JavaFX `Application` creating a `TableView<TaskListViewModelTasksRowImpl>` bound to `taskListViewModel.getTasks()`, rendering priority PNGs via a custom `TableCell` (`getResourceAsStream(item + ".png")`), binding button `disableProperty()` to `*ButtonEnabledProperty().not()`, synchronizing table selection bidirectionally with `selectedRowProperty()` using an `AtomicBoolean` guard, and invoking `taskListViewModel.loadViewModel()`. |

### Running the Sample

```bash
# Generate sources in MPS or via root Gradle
./gradlew mpsBuild

# Copy generated Java sources and run tests in taskmanager/
cd taskmanager
./gradlew copyGeneratedSources check

# Launch the JavaFX desktop GUI
./gradlew run
```
