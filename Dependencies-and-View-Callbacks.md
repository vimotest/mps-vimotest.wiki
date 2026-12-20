# Dependencies and View Callbacks

A ViewModel rarely works alone. It calls services, repositories, loggers or other ViewModels, and it must call back into its View, for example to show a confirmation dialog. ViMoTest models these collaborators as **dependencies**: named interfaces whose **dependency operations** have typed parameters and results. Dependencies are declared inline in a ViewModel's **dependencies** section or centrally in a **dependency registry**. A **view callback** is the special dependency for calls into the View. The generator emits a target-language interface for each definition. When call tracking is enabled, the test generator also emits a spy that records calls.

All concepts on this page are in `de.vimotest.viewmodel`, virtual package `dependencies`, except the view callback, which is in `dependencies.view`.

## Concepts

```mermaid
classDiagram
  direction TB
  class INamedConcept {
    <<interface>>
  }
  class ICustomizableTypeInfo {
    <<interface>>
  }
  class IValidViMoIdentifier {
    <<interface>>
  }
  class IOperation {
    <<interface>>
  }
  class IReferenceableDependency {
    <<interface>>
    supportsSpying boolean
    namespace string
    getOperations()
  }
  class IDependencySectionContent {
    <<interface>>
    getDependency()
    isInRegistry()
  }
  class IDependencyDefinition {
    <<interface>>
    operations DependencyOperation[0..*]
  }
  class StandardDependency {
    alias dependency
  }
  class ViewCallbackDependency {
    alias view callback
  }
  class ViewModel {
    alias viewmodel
  }
  class DependencyRef {
    ref IReferenceableDependency
  }
  class DependencySection {
    alias dependencies
    contents IDependencySectionContent[0..*]
  }
  class DependencyRegistry {
    <<root>>
    alias dependency registry
    dependencies IDependencyDefinition[0..*]
  }
  class DependencyOperation {
    alias dependency operation
    parameters OperationParameter[0..*]
    result OperationResult[0..*]
  }

  INamedConcept <|-- IReferenceableDependency
  ICustomizableTypeInfo <|-- IReferenceableDependency
  IReferenceableDependency <|-- IDependencyDefinition
  IDependencySectionContent <|-- IDependencyDefinition
  IValidViMoIdentifier <|-- IDependencyDefinition
  IDependencyDefinition <|.. StandardDependency
  IDependencyDefinition <|.. ViewCallbackDependency
  IReferenceableDependency <|.. ViewModel
  IDependencySectionContent <|.. DependencyRef
  IOperation <|.. DependencyOperation
  DependencySection o-- IDependencySectionContent
  DependencyRegistry o-- IDependencyDefinition
  IDependencyDefinition o-- DependencyOperation
  DependencyRef --> IReferenceableDependency : ref
```

| Concept | Alias / keyword | Role |
|---|---|---|
| `IReferenceableDependency` | – | Anything a `ref` can point to: the two dependency definitions and `ViewModel`. Declares `supportsSpying`, `namespace` and the behavior `getOperations()`. |
| `IDependencyDefinition` | – | A declared dependency interface with `operations : DependencyOperation [0..*]`. Implemented by `StandardDependency` and `ViewCallbackDependency`. |
| **Standard Dependency** (`StandardDependency`) | `dependency` | The general-purpose collaborator: a service, repository, logger, message bus. |
| **View Callback** (`ViewCallbackDependency`) | `view callback` | The ViewModel's callback interface into its View. See [View callbacks](#view-callbacks). |
| **Dependency Operation** (`DependencyOperation`) | `dependency operation` (editor keyword `operation`) | A method of a dependency with any number of `parameters` and `result`s. Implements `IOperation`, see [Commands and Operations](Commands-and-Operations#ioperation-the-common-operation-contract). |
| **Dependency Section** (`DependencySection`) | `dependencies` | Optional section of a ViewModel (`dependencySection [0..1]`) holding inline definitions and references. |
| **Dependency Registry** (`DependencyRegistry`) | `dependency registry` | Root concept that holds definitions shared by several ViewModels. |
| **Dependency Reference** (`DependencyRef`) | `ref` | Section entry that uses a registry definition or another ViewModel. |

## Defining dependencies

### Dependency operations

The operation editor is:

```
operation <Name> ( <type> <param>, … ) → <result type>
```

- **Parameters** are `OperationParameter`s. They use the field types of the [Type System](Type-System), such as `string`, `int`, `bool`, `list<…>`, `map<…, …>`, `enum …` and records. An empty list shows `( << ... >> )`.
- **Results.** Zero results give a `void` operation. One result gives a return value of that type. Several results are listed vertically after `→`. The Inspector also shows them under `result:`. Each result is a `_operationResult` field whose name is fixed.
- Operation names must be unique among the siblings in one dependency (`Duplicate name '<name>'`).

Operation names are generated verbatim. `capitalizeOperationNames` does not apply to them, so `Log` stays `Log`, while commands are decapitalized by default.

### Inline definitions in a dependency section

Sandbox model `de.vimotest.sandbox`, root `SimpleDependency_ViewModel` (package `dependencies`):

```
dependencies
  dependency MessageBus {
    operation OnMessage (
      int messageId,
      list<string> names )
    operation Foo ( bool bar ) → bool
  }
  ref Logger
```

The section mixes an inline **Standard Dependency** (`MessageBus`) with a **Dependency Reference** to the registry definition `Logger`.

### Dependency registry and references

Sandbox model `de.vimotest.sandbox`, root `SimpleDependencies` (package `dependencies`):

```
dependency registry SimpleDependencies {
  dependency Logger {
    operation Log ( string message )
    operation LogMultiple ( list<string> messages )
    operation LogWithResult (
      string message,
      enum MyEnum enumValue,
      map<string, string> parameters ) → bool
  }
}
```

A ViewModel uses a registry definition with `ref Logger`. The intention **Move To \<registry\>** is offered on an inline definition. It is offered once for each registry in the same model and once as **Move To \<NewRegistry\>**, which creates a registry root named `NewRegistry`. The intention moves the definition into the registry and replaces it with a `ref` in the section.

A ViewModel can also be a dependency: `ref SimpleDependency_ViewModel` in `ViewModelDependency_ViewModel` declares that ViewModel as a collaborator. Its operations are the Load and generic commands of its command section.

### Scoping and naming rules

| Rule | Behavior (source) |
|---|---|
| What a `ref` can see | Every definition in every `DependencyRegistry` root and every `ViewModel` root, in the current model and its imported models. The enclosing ViewModel is excluded. |
| What a `ref` cannot see | Definitions declared inline in another ViewModel's dependency section. To share an inline definition, move it to a registry. |
| Where definitions live | A `StandardDependency` can be a child of a `DependencySection` or a `DependencyRegistry`. A `ViewCallbackDependency` belongs in a ViewModel's dependency section: the editor also accepts it in a registry, but its name is computed from the enclosing ViewModel, and a registry has none. There the name getter of `ViewCallbackDependency_Constraints` fails with a `NullPointerException` (`Cannot invoke "String.endsWith(String)" because "viewModelName" is null`). MPS logs the exception as an error on every read of the name and treats the name as unset: the editor shows `view callback <no name>`. See [Known Issues](Known-Issues#view-callbacks-in-a-dependency-registry-have-no-name). |
| One view callback per section | At most one `ViewCallbackDependency` per `DependencySection`. |
| Dependency namespace | A definition inside a registry without its own virtual package takes the registry's virtual package. Otherwise it takes its own `namespace`, else the namespace of an enclosing namespace-bearing node, else its virtual package or that of its root. |
| Unique names | Two definitions with the same name and the same dependency namespace, anywhere in the model and its imports, are an error (`Duplicate name '<name>'`). |

The sandbox packages `dependencies` and `dependencies.subscope` use these rules. `RepeatUsageDependency_ViewModel` (virtual package `dependencies.subscope`) defines its own inline `MessageBus`, so the model contains two `MessageBus` definitions. They are legal because their namespaces differ. The ViewModel also references the shared `Logger` from the parent package:

```
dependencies
  dependency MessageBus {
    operation OnMessage (
      int messageId,
      list<string> names )
    operation Foo ( bool bar )
  }
  ref Logger
```

The two `MessageBus` interfaces are generated into different namespaces: Java packages `de.vimotest.sandbox.dependencies` and `de.vimotest.sandbox.dependencies.subscope`, C++ namespaces `dependencies` and `dependencies::subscope`, C# namespaces `dependencies` and `dependencies.subscope`.

## View callbacks

A **View Callback** (`ViewCallbackDependency`, alias `view callback`, virtual package `dependencies.view`) is the ViewModel's outgoing interface to its View. It plays the role of the `IView` interface in MVP. Presentation logic calls it to trigger View-side behavior that cannot be expressed as state, such as refreshing, showing a message box or asking the user for a decision. The View implements it.

It is an `IDependencyDefinition` like a Standard Dependency, with the same operations, parameters and results. The differences are:

| | Standard Dependency | View Callback |
|---|---|---|
| Name | free | computed, read-only: the enclosing ViewModel's name; a name ending in `ViewModel` loses the trailing `Model` (`ViewDependencyViewModel` gives `ViewDependencyView`), any other name is used unchanged |
| Count per dependency section | any | at most one |
| Implemented by | application services | the View |
| Generated artifact | interface | interface (same template) |

A result can be typed with the built-in **dialog result** type (`DialogResultEnum`, symbols `Ok`, `Cancel`, `Yes`, `No`) to model a message-box answer. See [Type System](Type-System).

Sandbox model `de.vimotest.sandbox`, root `ViewDependencyViewModel` (package `dependencies`):

```
dependencies
  view callback ViewDependencyView {
    operation Refresh ( << ... >> )
    operation ConfirmDeletion ( << ... >> ) → bool
    operation AskForEnum ( << ... >> ) → enum MyEnum
    operation GetSomeResultList ( string scope ) → list<string>
  }
```

## What is generated

### Interfaces (ViewModel generator, auto-generated)

Every `IDependencyDefinition` becomes an ALFI class with the `<<interface>>` stereotype, named after the definition or its `CustomTypeNameBinding`. A `DependencyOperation` with several results additionally gets a data type `<CapitalizedOperationName>Result`. The registry root itself is dropped after its definitions are mapped.

`source_gen/de/vimotest/sandbox/dependencies/Logger.*`:

```java
public interface Logger {
  void Log(String message);
  void LogMultiple(List<String> messages);
  Boolean LogWithResult(String message, MyEnum enumValue, Map<String, String> parameters);
}
```

```cpp
namespace dependencies
{
  class Logger
  {
  public:
    virtual ~Logger() = default;
    virtual void Log(std::string message) = 0;
    virtual void LogMultiple(std::vector<std::string> messages) = 0;
    virtual bool LogWithResult(std::string message, MyEnum enumValue, std::map<std::string, std::string> parameters) = 0;
  };
}
```

```csharp
namespace dependencies
{
    public interface Logger
    {
        void Log(string message);
        void LogMultiple(System.Collections.Generic.List<string> messages);
        bool LogWithResult(string message, dependencies.MyEnum enumValue, System.Collections.Generic.IDictionary<string, string> parameters);
    }
}
```

The view callback is generated in the same way. In C++, `ViewDependencyView.h` contains `virtual bool ConfirmDeletion() = 0;`, `virtual MyEnum AskForEnum() = 0;` and `virtual std::vector<std::string> GetSomeResultList(std::string scope) = 0;`.

**No injection code.** The generated ViewModel class contains no field, constructor parameter or setter for its dependencies. `SimpleDependency_ViewModel.java` only holds its state and `loadViewModel(String Path)`. Wiring a ViewModel to its dependencies is left to hand-written code, for example a subclass or the factory that creates it. In tests, this code goes in the test environment (below).

### Test environment (test generator, partly manual)

For a ViewModel with a test suite, the test generator emits an abstract test environment. It has one getter per dependency-section entry, named `get<DependencyName>()`, next to `Init()` and `BuildSut()`. It also emits an `…Impl` scaffold with empty bodies that you complete by hand. `SimpleDependency_ViewModelTestEnvironment.java`:

```java
public abstract class SimpleDependency_ViewModelTestEnvironment {
  public abstract void Init();
  public abstract SimpleDependency_ViewModel BuildSut();
  public abstract MessageBus getMessageBus();
  public abstract LoggerSpy getLogger();
}
```

In C++ the getters return `std::shared_ptr<…>`. `MessageBus` is returned as its interface, while `Logger` is returned as `LoggerSpy` because it supports spying. Your `BuildSut()` implementation creates the system under test and connects it to the objects these getters return. A `dependency stub` context adds `SetDependencyStubContext()` to the environment (`ViewDependencyViewModelTestEnvironment`), see [Test Contexts (Given)](Test-Contexts-Given).

### Call tracking (spies)

The Inspector checkbox **supports call tracking (spy)** sets `supportsSpying` on a Standard Dependency, a View Callback or a ViewModel. For such a dependency the test generator emits `<Name>Spy`. The spy:

- implements the interface (for a ViewModel dependency, extends the ViewModel class);
- has `setWrapped(<Name>)`, an optional real implementation that every call is forwarded to;
- defines one `<Operation>CallInfo` record per operation with a `<parameter>Value` field per parameter, and keeps the list `<Operation>CallInfos` of recorded calls;
- returns a default value (for example `false`) when nothing is wrapped and the operation has a result.

`LoggerSpy.java` (excerpt):

```java
public class LoggerSpy implements Logger {
  private Logger wrapped;
  public void setWrapped(Logger wrappedObject) { this.wrapped = wrappedObject; }
  public static class LogCallInfo {
    public String messageValue;
  }
  public List<LogCallInfo> LogCallInfos = new LinkedList<>();
  @Override
  public void Log(String message) {
    LogCallInfo callInfo = new LogCallInfo();
    callInfo.messageValue = message;
    this.LogCallInfos.add(callInfo);
    if (!(Objects.equals(this.wrapped, null))) {
      this.wrapped.Log(message);
    }
  }
}
```

In C++, `LoggerSpy : public Logger` uses nested `struct LogCallInfo`, `std::vector<LogCallInfo> LogCallInfos` and a `std::shared_ptr<Logger> wrapped`. The test environment getter returns the spy type, so generated `verify called` assertions can read the call lists. For example, the scenario `then verify called Logger.Log ( string message == "my log" ) [3..6 times]` checks `spy.LogCallInfos.size()` and each `messageValue`. See [Test Assertions (Then)](Test-Assertions-Then).

For a spied ViewModel dependency (`SimpleDependency_ViewModel`, `supportsSpying` set), the spy records the command under its modeled name: `SimpleDependency_ViewModelSpy` declares `LoadViewModel(String Path)`, while the ViewModel method is `loadViewModel(String Path)`. The spy method therefore does not override the ViewModel method in Java, C++ or C#. In the sandbox suite `ViewModelDependency_ViewModelTests`, the generated When step of the dependency call calls `loadViewModel("MyPath")` on the spy, which runs the inherited ViewModel method and adds nothing to `LoadViewModelCallInfos`; the generated `verify called` reads that list. This is a current limitation, see [Known Issues](Known-Issues).

### Calling, stubbing and verifying in tests

| Test element | Keyword (sandbox) | Page |
|---|---|---|
| `DependencyOperationCallAction` | `when call dependency Logger.Log(…)` | [Test Actions (When)](Test-Actions-When) |
| `DependencyStubContext` | `given stub dependency operation ViewDependencyView.AskForEnum → _operationResult := …` | [Test Contexts (Given)](Test-Contexts-Given) |
| `DependencyCallAssertion` | `then verify called Logger.Log ( string message == any ) [1 time]` | [Test Assertions (Then)](Test-Assertions-Then) |

All three select the dependency from the tested ViewModel's dependency section and the operation from that dependency's `getOperations()`.

## See also

- [Commands and Operations](Commands-and-Operations): `IOperation`, commands of a ViewModel used as a dependency
- [Test Contexts (Given)](Test-Contexts-Given) · [Test Actions (When)](Test-Actions-When) · [Test Assertions (Then)](Test-Assertions-Then)
- [Type System](Type-System) · [Generation Config](Generation-Config) · [Name Bindings](Name-Bindings)
- [Sample: Sandbox and GenConfigs](Sample-Sandbox-and-GenConfigs#25-dependencies-dependenciescalls-and-dependenciessubscope)
