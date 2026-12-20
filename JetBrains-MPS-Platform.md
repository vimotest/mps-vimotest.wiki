# JetBrains MPS Platform

ViMoTest runs inside **JetBrains MPS** ([product page](https://www.jetbrains.com/mps/), [documentation](https://www.jetbrains.com/help/mps/)), a language workbench with a projectional editor. This page is for ViMoTest users who have not worked with MPS: it explains the MPS features ViMoTest relies on and what you need to know about each when you write ViewModels and tests. The current ViMoTest release targets MPS 2026.2.

## Projects, solutions, models and roots

| MPS term | What it is in ViMoTest |
|---|---|
| **Solution** | A module that holds your models, for example `de.vimotest.sandbox` or Task Manager's `de.vimotest.examples.taskmanager`. Its generated code goes to the solution's `source_gen` folder. |
| **Model** | A file of the solution that contains roots. All ViewModels, suites and the generation config that belong together live in one model; the model name becomes part of the generated package and file paths. |
| **Root** | A top-level node with its own editor tab: a `viewmodel`, a `feature test suite`, a `generation config`, a `dependency registry`, … |
| **Virtual package** | A folder for roots inside a model, shown in the Logical View. ViMoTest uses it as the namespace of the generated code ([Virtual packages and namespaces](ViewModel-Description-DSL#virtual-packages-and-namespaces)). |
| **Language** | A DSL such as `de.vimotest.viewmodel` or `de.vimotest.viewmodel.testing`. A model can only contain concepts of the languages it uses. |
| **Concept** | A language element, the MPS counterpart of a grammar rule or class, for example `ViewModel` or `FillTextCommandAction`. Every concept is listed in the [Metamodel Quick Index](Metamodel-Quick-Index). |

Concretely: the LoginView example is the model `de.vimotest.examples.loginview` in the solution `de.vimotest.sandbox`; it has four roots (`LoginViewModel`, `LoginViewModelTests`, a generation config and a project config) in two virtual packages.

## Projectional editor

MPS edits the model directly; there is no text file that is parsed. The editor *projects* each node as text, tables or graphical cells. For a ViMoTest user this means:

- **Use code completion.** Ctrl+Space offers what fits at the caret; ViMoTest filters the lists, for example only widgets of the tested ViewModel ([Completion menus](Editor-Usability-and-Checks#4-completion-menus-and-smart-defaults)).
- **Some cells are not text.** Check boxes, inline images and table grids are drawn cells; a check box toggles with Space or a click. On this wiki such cells appear as `⟦…⟧` or `[x]` in text excerpts.
- **References are links, not names.** `fill text Username` points to the widget node; renaming the widget updates every scenario.

## Inspector

The Inspector tool window shows additional properties of the selected node that the main editor hides. ViMoTest uses it for settings that would clutter the main view, for example the supported features of a widget or the expected-value cells of widget checks (`expect …`). If a property is mentioned on a topic page but not visible in the editor, select the node and look in the Inspector.

## Intentions

Intentions are context actions offered with **Alt+Enter**. ViMoTest contributes 29 of them, for example *Create test for view model LoginViewModel* on a ViewModel, *Add Further When/Then Part* in a scenario, or *Add Custom Type Name* for name bindings. Quick fixes for reported problems appear in the same menu. The full catalog: [Editor Usability and Checks](Editor-Usability-and-Checks#2-intention-catalog).

## Model checker

MPS checks models continuously and marks errors and warnings in the editor, much like a compiler would. ViMoTest adds its own rules, for example *Command needs supported feature* when a widget command is declared without its feature, or unique context names within a scenario. The checker can also be run explicitly on a model or module. The rules and their quick fixes: [Model checks and quick fixes](Editor-Usability-and-Checks#6-model-checks-and-quick-fixes).

## Devkits

A devkit is a bundle of languages (and possibly a generation plan) that a model imports as one unit. Instead of adding the ViMoTest languages one by one, import one of `de.vimotest.java.devkit`, `de.vimotest.cpp.devkit`, `de.vimotest.cs.devkit` or `de.vimotest.all.devkit` in the model properties. The devkit also decides the default target. See [Which devkit should I import?](Devkits-and-GenPlans#which-devkit-should-i-import)

## Generators and generation plans

*Make* runs the generators of the used languages and writes the result to `source_gen`. A **generation plan** fixes the order of the generator steps. ViMoTest needs an explicit plan, because the order "preprocessing → ViewModel and testing → ALFI → target language" is expressed only there. The plan comes from the imported devkit, or from the solution's generator facet, which overrides it. *Show Generation Plan* on a model displays the plan in use. Details: [Devkits and Generation Plans](Devkits-and-GenPlans#how-a-plan-is-attached-to-a-model).

ViMoTest does not generate Java, C++ or C# directly: it generates ALFI, an intermediate language from the separate `alfi` plugin, whose backends produce the three targets ([Architecture and Generation Pipeline](Architecture-and-Generation-Pipeline)).

## Node attributes

MPS can attach extra information to any node without changing its concept. ViMoTest uses these attributes for name bindings such as `@customTypeName 'MyRow'`, which are added and removed with intentions and rendered above the annotated node ([Node attributes](Name-Bindings#3-node-attributes)).

## Language composition

MPS languages can extend each other, and a model can mix concepts of several languages. ViMoTest uses this for its own layering (the testing language refers to ViewModel concepts; the types language extends ALFI) and offers it to you: a language of your own can add new Given contexts, When actions, Then assertions or check values that appear in the normal completion menus. See [Extension Points](Extension-Points).

## See also

- [Getting Started](Getting-Started) · [Glossary](Glossary) · [ViMoTest Workflow](ViMoTest-Workflow)
- [MPS MCP Server](MPS-MCP-Server): access the open MPS project from an AI assistant
- [Build and Headless Generation](Build-and-Headless-Generation): generating without the IDE
