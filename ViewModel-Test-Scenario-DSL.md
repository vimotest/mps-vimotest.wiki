### ViewModel Test Scenario DSL

<img width="406" alt="image" src="https://github.com/user-attachments/assets/e98e5371-7dbf-4596-8000-973ec5552368">

The **ViewModel Test Scenario DSL** extends the capabilities of the ViewModel Description DSL by enabling the specification of interaction sequences, expected state transitions, and validation checks. This DSL is designed to align closely with behavior-driven development (BDD) principles, ensuring that test scenarios are both expressive and executable.

Key features include:
1. **Scenario Modeling**: Test scenarios can describe user interactions with commands or state changes in a declarative manner.
2. **Given Context**: The DSL allows the definition of initial states and configurations required before the test begins.
3. **Trigger Commands**: Scenarios define triggers to commands in the ViewModel, to mimic user interaction.
4. **Expected Outcomes**: Assertions on ViewModel properties results can be specified to validate expected behavior.
5. **GUI Abstraction**: While targeting the ViewModel layer, the DSL is inherently GUI-agnostic, focusing on logical interactions rather than visual elements.

By decoupling the test scenarios from GUI implementations, this DSL enables automated testing at the ViewModel level, providing faster and more robust feedback during development.

## Given Context

### TestSetup

One challenge in specifying test is the integration of the setup code for the System under Test (SUT), i.e., the ViewModel with its dependencies.
While ViMoTest does not know and model dependencies and how to actually instantiate the SUT object in code, it generates an integration of a helper class, the `TestSetup`.
It is similar to a factory, which provides a `BuildSut` method to obtain the SUT object. This method is implemented by the test developer by hand.
Further, ViMoTest supports modeling of the context data, i.e., data which describes the state before loading a ViewModel. The TestSetup also provides methods to apply such data as strings (either file names, or strings containing the full data like XML).

Note: we initially named this component "ContextProvider". When we observed that it does more than only providing context, we decided to use a more flexible name with "TestSetup".

***

ViMoTest supports several context data types.

### Simple String Context

![image](https://github.com/user-attachments/assets/000fb0f2-228e-48cb-b09d-29e1d976da10)

The most simply data is plain text. The test developer can either specify single-line or multi-line data.

### Data Table Context

![image](https://github.com/user-attachments/assets/e6fd6f50-863f-47a3-b352-ffbad3610d67)

Similar to BDD tools like Cucumber, ViMoTest supports specifiying context data with generic data tables.
For generation, the test developer can control in which format the data is passed to the TestSetup:

* String: the data format is formated as an ASCII-table (`| Header | ...`)
* JSON: the data format is JSON
* XML: the data format is XML

### Context Reference

![image](https://github.com/user-attachments/assets/4e544cfe-2448-4cad-9cb1-b7d77ec26f82)

A context reference allows to reuse another context defined in the same test suite.

### XML File Context

![image](https://github.com/user-attachments/assets/79af335f-f752-40ae-8bc0-fa79ccc88050)

MPS ships an XML language, which is integrated by language composition to also model XML data.
It can be either generated as an external file, or as an inline string.