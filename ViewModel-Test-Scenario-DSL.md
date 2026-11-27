### ViewModel Test Scenario DSL

<img width="406" alt="image" src="https://github.com/user-attachments/assets/e98e5371-7dbf-4596-8000-973ec5552368">

The **ViewModel Test Scenario DSL** extends the capabilities of the ViewModel Description DSL by enabling the specification of interaction sequences, expected state transitions, and validation checks. This DSL is designed to align closely with behavior-driven development (BDD) principles, ensuring that test scenarios are both expressive and executable.

Key features include:
1. **Scenario Modeling**: Test scenarios can describe user interactions with commands or state changes in a declarative manner.
2. **Given Context**: The DSL allows the definition of initial states and configurations required before the test begins.
3. **Trigger Commands**: Scenarios define triggers to commands in the ViewModel, to mimic user interaction.
4. **Expected Outcomes**: Assertions on ViewModel properties and widget features can be specified to validate expected behavior. For `record` fields, the test oracle can verify individual subvalues (e.g., `{prop1 == "x", prop2 == "y"}`).
5. **GUI Abstraction**: While targeting the ViewModel layer, the DSL is inherently GUI-agnostic, focusing on logical interactions rather than visual elements.

By decoupling the test scenarios from GUI implementations, this DSL enables automated testing at the ViewModel level, providing faster and more robust feedback during development.

## Given Context

### TestEnvironment

One challenge in specifying tests is integrating the setup code for the System Under Test (SUT), i.e., the ViewModel with its dependencies.
To bridge generated test scenarios to the application-specific SUT, ViMoTest generates an abstract helper class, the `TestEnvironment`.
Similar to a factory, it provides an `Init()` method for setup, a `BuildSut()` method to instantiate and return the SUT object, and context setter methods to apply modeled context data (such as file paths or inline strings like XML/JSON). The test developer implements these methods in a subclass.

Note: This component was previously named `ContextProvider` and `TestSetup` before being standardized as `TestEnvironment`.

***

ViMoTest supports several context data types.

### Simple String Context

![image](https://github.com/user-attachments/assets/000fb0f2-228e-48cb-b09d-29e1d976da10)

The simplest context data is plain text. The test developer can specify either single-line or multi-line data.

### Data Table Context

![image](https://github.com/user-attachments/assets/e6fd6f50-863f-47a3-b352-ffbad3610d67)

Similar to BDD tools like Cucumber, ViMoTest supports specifying context data with generic data tables.
For generation, the test developer can control in which format the data is passed to the `TestEnvironment`:

* String: the data format is formatted as an ASCII-table (`| Header | ...`)
* JSON: the data format is JSON
* XML: the data format is XML

### Context Reference

![image](https://github.com/user-attachments/assets/4e544cfe-2448-4cad-9cb1-b7d77ec26f82)

A context reference allows reusing another context defined in the same test suite.

### XML File Context

![image](https://github.com/user-attachments/assets/79af335f-f752-40ae-8bc0-fa79ccc88050)

MPS ships an XML language, which is integrated via language composition to model XML data using `XmlFileContext` (generated as an external file) or `XmlElementContext` (generated as an inline string).

### Additional Built-in & Custom Contexts

ViMoTest also provides the following built-in context types:

* **`DataPathContext`**: References an external test data file path.
* **`DependencyStubContext`**: Configures stub behavior or return values for declared ViewModel dependencies.
* **`EmptyContext`**: Explicitly denotes a scenario with no initial context data.

Custom context sub-DSLs can also be added by implementing `ITestScenarioContext` via MPS language composition.