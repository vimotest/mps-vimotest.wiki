# Traceability Links

**Traceability links** connect a ViewModel, a feature test suite or a single test scenario to the user requirement it implements or verifies, for example a Jira issue or a GitHub issue. A link stores only the requirement ID. A model-wide **project config** supplies the issue-tracker URL pattern from which the editor computes a URL that can be opened in the browser. Traceability links are editor-only metadata and do not appear in generated code.

## Concepts

All concepts are in `de.vimotest.viewmodel`, virtual package `core.traceability`.

| Concept | Alias | Kind | Members |
|---|---|---|---|
| **Trace ID** (`TraceabilityLink`) | `trace id` | concept | `requirementId : string` (edited), `requirementUrl : string` (computed, read-only) |
| `IHasTraceabilityLinks` | – | interface | child `traceabilityLinks : TraceabilityLink [0..*]` |
| **Project Config** (`ProjectConfig`) | `project config` | root concept | `issueTrackerUrlPattern : string`: the URL pattern of the issue tracker, e.g. `https://jira.mycompany.com/browse/$requirementId` |

## Where links can be attached

`IHasTraceabilityLinks` is implemented by three concepts:

| Concept | Language | Typical use |
|---|---|---|
| `ViewModel` | `de.vimotest.viewmodel` | the requirement(s) the screen implements |
| `ViewModelFeatureTestSuite` | `de.vimotest.viewmodel.testing` | the feature the suite verifies |
| `ViewModelTestScenario` | `de.vimotest.viewmodel.testing` | the acceptance criterion a single scenario verifies |

A node can carry any number of links.

## Editor

The links are edited in the **Inspector** of the ViewModel, test suite or scenario, not in the main editor. The shared editor component `IHasTraceabilityLinks_EC` shows the heading `tracability links:` (spelled this way in the editor) followed by a vertical list of links. Each link renders as:

```
requirement ID: <requirementId> --> <requirementUrl>
```

The `--> <URL>` part is shown only when a URL could be computed. The URL is rendered as an MPS URL cell in dark-gray italics. The intention **Open in Browser** (`OpenTraceabilityLinkInBrowser_Intention`, Alt+Enter on the link) opens it in the system browser. It is offered only when the URL is non-empty.

The project config root renders as:

```
project config
  issue tracker URL: <issueTrackerUrlPattern> use $requirementId as placeholder
```

## URL computation

`requirementUrl` is a computed property (`TraceabilityLink_Constraints`, getter without setter):

1. Take the **first** `ProjectConfig` root found in the link's model and its imported models.
2. If both `issueTrackerUrlPattern` and `requirementId` are non-empty, the URL is the pattern with every `$requirementId` replaced by the ID.
3. Otherwise the URL is empty, and the editor hides the `-->` part and the intention.

Place one project config in a shared model that the ViewModel and test models import, so that all links use the same tracker. With several reachable configs, the first one wins and no check reports the duplicates.

## Sandbox example

Model `de.vimotest.examples.loginview` contains the root `project config`:

```
project config
  issue tracker URL: https://github.com/vimotest/mps-vimotest/issues/$requirementId use $requirementId as placeholder
```

The first scenario of suite `LoginViewModelTests`, *Load View on empty context*, carries one link. Its Inspector shows:

```
tracability links:
  requirement ID: 7 --> https://github.com/vimotest/mps-vimotest/issues/7
```

**Open in Browser** on that link opens GitHub issue 7.

## Generated code

None of the ViMoTest generators (ViewModel, testing, preprocessing) reference `TraceabilityLink`, `traceabilityLinks`, `requirementId` or `ProjectConfig`. Requirement IDs and URLs do not appear in generated ViewModels, test classes, comments or annotations. For the login example, the generated `LoginViewModelTests_Test.java` contains no reference to issue 7. Traceability exists only in the model, where it is shown in the Inspector and can be opened in the browser.

## See also

- [ViewModel Description DSL](ViewModel-Description-DSL)
- [ViewModel Test Scenario DSL](ViewModel-Test-Scenario-DSL)
- [Editor Usability and Checks](Editor-Usability-and-Checks)
- [API Reference: ViewModel](API-Reference-ViewModel#36-generation-config-bindings-traceability--value-utilities-util-utilvalues-bindings-coretraceability)
