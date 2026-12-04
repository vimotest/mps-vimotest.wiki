# ViewModel Test Scenario DSL

<img width="406" alt="The test scenario step defines a Given context, a When command and a Then assertion on a widget feature." src="https://github.com/user-attachments/assets/e98e5371-7dbf-4596-8000-973ec5552368">

A feature test suite targets one ViewModel. Each scenario describes optional **Given** setup and one or more **When/Then** groups. Within a group, When actions run in order, followed by the Then assertions. Actions can invoke a widget command, a parameterized ViewModel command or a dependency operation. Assertions can inspect widget state, individual fields of a record or calls recorded by a dependency spy. [Testing API](API-Reference-Testing)

Each group becomes an independent test case. For example, two groups in the LoginView scenario start from an empty context. One fills the password and expects Login to be enabled. The other clears the password and expects Login to be disabled. Both build a fresh ViewModel and issue their own load command. Marking a suite `ignore` removes it during preprocessing. [Generated LoginView cases](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java#L15-L38) · [Suite ignore handling](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/languages/de.vimotest.generation.preprocessing/generator/templates/de.vimotest.generation.preprocessing.generator.templates@generator.mps#L819-L872)

## Scenario examples

Attach a `ScenarioDataTable` to run a scenario with several sets of values. Bind a property in a Given, When or Then clause to a column header using the example-placeholder intention. The generator substitutes the row values before creating the test methods. In the sandbox, the **Max** and **Alice** rows each supply XML setup, a load-command argument and expected result cells. A scenario with two rows and two When/Then groups produces four independent cases. [Modeled examples](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L6909-L7040) · [Generated row-specific tests](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/DataDrivenViewModel_DataDrivenTests_DataDrivenTable_DataDriven_Tests_Test.java)

## Given Context

### TestEnvironment

The generated suite creates a `TestEnvironmentImpl` and calls `Init()` before each case. Given clauses apply their setup through the environment, then `BuildSut()` supplies the application ViewModel. The generated implementation is a scaffold. In the LoginView example, its `BuildSut()` returns `null`. The application supplies the concrete implementation used when running the tests. With a separate controller, the environment supplies `BuildSutViewController()` for actions and `GetViewModel()` for assertions. [LoginView scaffold](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/de/vimotest/examples/loginview/LoginViewModelTestEnvironmentImpl.java) · [Split-controller case](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/generationConfig/separateViewModelController/SeparateViewModelController_ViewTests_Test.java#L12-L35)

### Simple String Context

![The Given clause supplies Alice, Bob, Charlie as one string.](https://github.com/user-attachments/assets/000fb0f2-228e-48cb-b09d-29e1d976da10)

The simplest context data is plain text. The test developer can specify either single-line or multi-line data.

### Data Table Context

![The Given clause supplies a table with columns id and name and one row containing 0 and A.](https://github.com/user-attachments/assets/e6fd6f50-863f-47a3-b352-ffbad3610d67)

A `DataTableContext` supplies the **whole table as one fixture** to a Given setter. String mode uses pipe-delimited text. JSON mode produces object literals with unquoted column names. XML mode emits `Data` and `DataRow` elements and includes the pipe-delimited row as text in the checked-in sample. The default setters are `SetDataTableString`, `SetDataTableJson` and `SetDataTableXml`. A custom context type name changes the setter, for example to `SetIdAndName`. [Generated table strings and setters](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/DataTableContext_ViewTests_Test.java)

### Context Reference

![One scenario defines a context named base. A second scenario references it.](https://github.com/user-attachments/assets/4e544cfe-2448-4cad-9cb1-b7d77ec26f82)

A `ContextReference` can reuse a concrete Given context within the suite or from another suite in the same MPS model that targets the same ViewModel. In the sandbox, two scenarios in `ContextReference_ViewTests_OtherSuite` both reference `baseContext`. The generated suite stores one local copy of the fixture and both Given helpers pass that fixture to the same environment setter. [Cross-suite references](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L6306-L6328) · [Generated consuming suite](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/ContextReference_ViewModel_ContextReference_ViewTests_OtherSuite_Tests_Test.java)

### XML File Context

![The Given clause names XmlFile_ExternalFile.xml and shows its MyExternalXML root and Inner child.](https://github.com/user-attachments/assets/79af335f-f752-40ae-8bc0-fa79ccc88050)

`XmlElementContext` passes an inline XML string. `XmlFileContext` can pass the content of an XML document inline or generate a separate file. With `generateAsFile` enabled, the generated Given helper passes the filename to `SetXmlExternalFileContext`. [Inline element](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java#L83-L88) · [Inline and external document](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/XmlFileContext_ViewTests_Test.java#L35-L43)

### Additional Built-in & Custom Contexts

* **`DataPathContext`** passes a path string to the environment.
* **`DependencyStubContext`** models desired operation results. The generated Java suite calls the parameterless `SetDependencyStubContext()` hook, where the application can configure the dependency. [Generated stub hook](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/ViewDependencyViewModelTests_Test.java#L37-L47)
* **`EmptyContext`** makes an empty Given explicit. Its generated helper does nothing. A scenario may also omit Given entirely. [Empty helper](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/examples/loginview/LoginViewModelTests_Test.java#L83-L87) · [Case with no Given](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/source_gen/de/vimotest/sandbox/ViewDependencyViewModelTests_Test.java#L14-L18)

Custom context sub-DSLs can also be added by implementing `ITestScenarioContext` via MPS language composition.
