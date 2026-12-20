# Devkits and generation plans

This page is for anyone who sets up a model or solution that uses ViMoTest, and for language engineers who need the exact generation order. A model gets the ViMoTest languages by importing a **devkit**, and it gets its target code (Java, C++, C# or all of them) from a **generation plan**. Each ViMoTest devkit bundles the languages with a default plan; a solution can override that plan in its generator facet. This page lists what each devkit exports, what ends up in the packaged IDE plugin, every step of the five ViMoTest plans and how MPS decides which plan to use.

Task Manager illustrates the distinction. Its model imports `de.vimotest.core.devkit`, whose default is multi-target. Its solution explicitly selects `ViMoTestToJavaGenPlan`, so the sample generates Java. The ViMoTest sandbox imports `de.vimotest.all.devkit` and explicitly selects the multi-target main plan. [Task Manager model](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/solutions/de.vimotest.examples.taskmanager/models/de.vimotest.examples.taskview.mps#L5) · [Task Manager solution](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/solutions/de.vimotest.examples.taskmanager/de.vimotest.examples.taskmanager.msd#L12) · [Sandbox model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L8) · [Sandbox solution](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/de.vimotest.sandbox.msd#L12)

## Which devkit should I import?

Add exactly one ViMoTest devkit to the model (model properties, *Used Languages* tab). All of them give you the ViewModel, testing, types, preprocessing and coverage languages; they differ in the ALFI backend languages they add and in the plan they bring along.

| You want to generate | Import | Default plan |
|---|---|---|
| Java (contracts + JUnit 5 tests) | `de.vimotest.java.devkit` | `ViMoTestToJavaGenPlan` |
| C++ (sources, headers, CMake fragments, GoogleTest tests) | `de.vimotest.cpp.devkit` | `ViMoTestToCppGenPlan` |
| C# (sources, MSBuild fragments, MSTest tests) | `de.vimotest.cs.devkit` | `ViMoTestToCsGenPlan` |
| Java, C++, C# and ALF text at once | `de.vimotest.all.devkit` | `ViMoTestGenPlanMain` |
| Only the modeling languages; the plan is chosen by the solution's generator facet | `de.vimotest.core.devkit` | `ViMoTestGenPlanMain` |

Concretely: every model of the sandbox (`de.vimotest.sandbox`, `de.vimotest.examples.loginview`, three `de.vimotest.generationConfig.*` models) imports `de.vimotest.all.devkit`; the solution's generator facet additionally names `ViMoTestGenPlanMain`, so `make` produces all three targets. `de.vimotest.generationConfig.recordAsClass` imports the languages directly without any devkit and still generates all targets, because the module facet supplies the plan.

## Packaged devkits

The release build includes five devkits in `languages/mps-devkits/`. **Core** directly exports the `de.vimotest.viewmodel`, `de.vimotest.viewmodel.testing`, `de.vimotest.types`, `de.vimotest.generation.preprocessing` and `de.vimotest.coverage` languages and the `de.vimotest.genplan` solution. Core extends no other devkit. Its main plan can invoke ALFI generators even though core itself supplies no ALFI authoring languages. [Build packaging](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.build/models/de.vimotest.build.mps#L1278-L1508)

The other four devkits declare their own plan and obtain all language and solution exports through core and the corresponding ALFI devkit. Each adds `alfi`, `alfi.PrimitiveMapping`, `alfi.StandardModelLibrary` and `alfi.genplan` to core's exports (via `alfi.core.devkit`, which the target ALFI devkits extend). [ALFI core descriptor](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/devkits/alfi.core.devkit/alfi.core.devkit.devkit) · [ALFI devkit descriptors](https://github.com/vimotest/mps-alfi/tree/08797f7418fb6ca51455b86f955985b76edec9cd/devkits)

| Devkit descriptor | Directly extends | Target-specific authoring languages supplied | Default generation plan |
|---|---|---|---|
| [`de.vimotest.core.devkit`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/devkits/de.vimotest.core.devkit/de.vimotest.core.devkit.devkit) | None | None | `ViMoTestGenPlanMain` |
| [`de.vimotest.all.devkit`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/devkits/de.vimotest.all.devkit/de.vimotest.all.devkit.devkit) | ViMoTest core and `alfi.all.devkit` | All target-specific languages in the three rows below | `ViMoTestGenPlanMain` |
| [`de.vimotest.java.devkit`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/devkits/de.vimotest.java.devkit/de.vimotest.java.devkit.devkit) | ViMoTest core and `alfi.java.devkit` | `alfi.toJavaBaseLanguage` | `ViMoTestToJavaGenPlan` |
| [`de.vimotest.cpp.devkit`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/devkits/de.vimotest.cpp.devkit/de.vimotest.cpp.devkit.devkit) | ViMoTest core and `alfi.cpp.devkit` | `alfi.toCppBaseLanguage`, `CppBaseLanguage` | `ViMoTestToCppGenPlan` |
| [`de.vimotest.cs.devkit`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/devkits/de.vimotest.cs.devkit/de.vimotest.cs.devkit.devkit) | ViMoTest core and `alfi.cs.devkit` | `alfi.toCsBaseLanguage`, `CsBaseLanguage` | `ViMoTestToCsGenPlan` |

The extended ALFI devkits declare plans of their own (`alfi.all.devkit` → `AlfiMain`, `alfi.java.devkit` → `AlfiToJavaBaselanguage`, …). For a model that imports a ViMoTest devkit, MPS only looks up the plan of the imported ViMoTest devkit, so the ALFI-only plans are not used.

## What the IDE plugin contains

The build model `de.vimotest.build` (root `mps-vimotest`, see [Build and Headless Generation](Build-and-Headless-Generation)) assembles one IDE plugin, `de.vimotest` (name `mps-vimotest`), from three module groups. Two further groups are built but **not** packaged into the plugin:

| MPS group in the build model | Modules | Where they end up |
|---|---|---|
| `mps-vimotest` | languages `de.vimotest.viewmodel`, `.viewmodel.testing`, `.coverage`, `.generation.preprocessing`, `.types`, `.mpswidgets`; solution `de.vimotest.mpswidgets.runtime` | plugin, `languages/mps-vimotest/` |
| `mps-build` | solutions `de.vimotest.build`, `de.vimotest.genplan` | plugin, `languages/mps-build/` |
| `mps-devkits` | `de.vimotest.core.devkit`, `.all.devkit`, `.java.devkit`, `.cpp.devkit`, `.cs.devkit` | plugin, `languages/mps-devkits/` |
| `mps-meta-dsl` | language `de.vimotest.widgetdsl`, solutions `de.vimotest.widgetdsl.widgets`, `de.vimotest.plugin` | not in the plugin; `de.vimotest.widgetdsl` and `de.vimotest.plugin` go to the internal `tests/` folder |
| `sandbox and test` | solutions `de.vimotest.sandbox`, `de.vimotest.mpstest` | not in the plugin; `tests/` folder |

Consequences for users:

- The installed plugin carries everything needed to **write and generate** ViewModels and tests: the five languages, their generators, the genplan solution and the devkits. The plugin descriptor declares dependencies on `jetbrains.mps.core`, `jetbrains.mps.editor.tooltips` and `alfi`; the ALFI, CppBaseLanguage and CsBaseLanguage plugins have to be installed as well (the release ships them together as `vimotest-plugins-all.zip`).
- The Widget Meta-DSL tooling (**Generate Widgets** / **Check Widgets** in `de.vimotest.plugin`) is language-development tooling. It is only available when the `mps-vimotest` repository itself is open in MPS. See [Widget Meta-DSL](Widget-Meta-DSL) and [Language Tests and Widget Checker](Language-Tests-and-Widget-Checker#widget-checker).
- `de.vimotest.mpswidgets.runtime` is the runtime of the custom editor cells used by the ViMoTest editors; it is packaged but users never import it.

## Legacy devkits

Two older descriptors remain in the source tree. They are neither registered in the MPS project (`.mps/modules.xml`) nor packaged. Both directly export `de.vimotest.types`, `de.vimotest.viewmodel`, `de.vimotest.viewmodel.testing` and `alfi`, plus the solutions `alfi.StandardModelLibrary` and `de.vimotest.genplan`. Neither extends another devkit. They bind the ALFI target plans directly, bypassing ViMoTest's shared preprocessing and translation plan. Do not use them for new models.

| Source-only devkit | Bound ALFI plan | Packaged counterpart |
|---|---|---|
| [`de.vimotest.devkit.java`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/devkits/de.vimotest.devkit.java/de.vimotest.devkit.java.devkit) | `AlfiToJavaBaselanguage` | `de.vimotest.java.devkit` |
| [`de.vimotest.devkit.cpp`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/devkits/de.vimotest.devkit.cpp/de.vimotest.devkit.cpp.devkit) | `AlfiToCppBaselanguage` | `de.vimotest.cpp.devkit` |

## How a plan is attached to a model

MPS (*Show Generation Plan* on a model) looks for an explicit plan in two places:

1. **Generator facet of the module.** A solution's `generator` facet can name a plan model (persisted as `<facet type="generator" planModel="…" />` in the `.msd`). It applies to every model of the module and **shadows** any devkit plan.
2. **Devkit.** A devkit names a plan model (`<generation-plan model="…" />` in the `.devkit`). A model that imports the devkit uses it, unless a facet plan exists.

Without either, MPS computes a default plan from the generator priorities of the used languages. ViMoTest relies on an explicit plan, because the order "preprocessing → ViewModel/testing → ALFI backend" is expressed only in the plans.

Concretely, for the sandbox model `de.vimotest.sandbox` MPS reports the plan source as **FACET** (`de.vimotest.sandbox` → `ViMoTestGenPlanMain`, applied) and lists the devkit plan of `de.vimotest.all.devkit` (also `ViMoTestGenPlanMain`) as not applied.

## ViMoTest generation plans

The five plans live in the solution `de.vimotest.genplan` (one model per plan, stereotype `@genplan`), which depends on `alfi.genplan`. The wiki refers to a plan by its root name (`ViMoTestGenPlanMain`, `ViMoTestToJavaGenPlan`, ...); the table below gives the model that holds each plan, which is what a generator facet or devkit stores. The editor shows them like this:

```text
ViMoTestToAlfiGenPlan

transform
de.vimotest.generation.preprocessing  Transform
declare checkpoint de.vimotest.generation.preprocessing.checkpoint
transform
de.vimotest.types  Transform
de.vimotest.viewmodel  Transform
de.vimotest.viewmodel.testing  Transform
```

```text
ViMoTestGenPlanMain

include plan ViMoTestToAlfiGenPlan  de.vimotest.genplan.vimotestToAlfi
fork with AlfiToJavaBaselanguage  alfi.genplan.alfi.toJavaBaseLanguage
fork with AlfiToCppBaselanguage  alfi.genplan.alfi.toCppBaseLanguage
fork with AlfiToCsBaselanguage  alfi.genplan.alfi.toCsBaseLanguage
transform
alfi  Transform
```

```text
ViMoTestToJavaGenPlan

include plan ViMoTestToAlfiGenPlan  de.vimotest.genplan.vimotestToAlfi
include plan AlfiToJavaBaselanguage  alfi.genplan.alfi.toJavaBaseLanguage
```

```text
ViMoTestToCppGenPlan

transform
de.vimotest.generation.preprocessing  Transform
declare checkpoint de.vimotest.generation.preprocessing.checkpoint
include plan ViMoTestToAlfiGenPlan  de.vimotest.genplan.vimotestToAlfi
include plan AlfiToCppBaselanguage  alfi.genplan.alfi.toCppBaseLanguage
```

`ViMoTestToCsGenPlan` is identical to the C++ plan with `AlfiToCsBaselanguage` in the last line.

| Plan definition | Plan model | Declared steps in order |
|---|---|---|
| [`ViMoTestToAlfiGenPlan`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.genplan/models/de.vimotest.genplan.vimotestToAlfi@genplan.mps) | `de.vimotest.genplan.vimotestToAlfi@genplan` | Transform `de.vimotest.generation.preprocessing` with an individual step per generator. Declare `de.vimotest.generation.preprocessing.checkpoint`. Then transform `de.vimotest.types`, `de.vimotest.viewmodel` and `de.vimotest.viewmodel.testing` together in **one** step (individual steps off). |
| [`ViMoTestGenPlanMain`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.genplan/models/de.vimotest.genplan.main@genplan.mps) | `de.vimotest.genplan.main@genplan` | Include `ViMoTestToAlfiGenPlan`. Fork the resulting ALFI model to `AlfiToJavaBaselanguage`, `AlfiToCppBaselanguage` and `AlfiToCsBaselanguage`. On the original branch, transform `alfi` with an individual step per generator to produce ALF text. |
| [`ViMoTestToJavaGenPlan`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.genplan/models/de.vimotest.genplan.vimotestToJava@genplan.mps) | `de.vimotest.genplan.vimotestToJava@genplan` | Include `ViMoTestToAlfiGenPlan`, then include `AlfiToJavaBaselanguage`. |
| [`ViMoTestToCppGenPlan`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.genplan/models/de.vimotest.genplan.vimotestToCpp@genplan.mps) | `de.vimotest.genplan.vimotestToCpp@genplan` | Transform preprocessing with an individual step per generator and declare the preprocessing checkpoint. Include `ViMoTestToAlfiGenPlan`, then include `AlfiToCppBaselanguage`. |
| [`ViMoTestToCsGenPlan`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.genplan/models/de.vimotest.genplan.vimotestToCs@genplan.mps) | `de.vimotest.genplan.vimotestToCs@genplan` | Transform preprocessing with an individual step per generator and declare the preprocessing checkpoint. Include `ViMoTestToAlfiGenPlan`, then include `AlfiToCsBaselanguage`. |

When tracing preprocessing, the C++ and C# wrappers each declare their own checkpoint named `de.vimotest.generation.preprocessing.checkpoint` **before** including the shared plan, which declares a checkpoint with the same name. The Java wrapper and main plan reach the checkpoint through the shared plan alone.

Because the ViewModel and testing generators share one step, their mapping priorities (declared in the testing language's generator) decide the order inside that step. `de.vimotest.types` is listed in the plan but has no generator; the record and enum mappings belong to the ViewModel generator. See [Architecture and Generation Pipeline](Architecture-and-Generation-Pipeline#which-languages-own-generators).

### Computed plan for the sandbox

The plan MPS actually computes for `de.vimotest.sandbox` (via `ViMoTestGenPlanMain`) has these steps:

| # | Step | Generators |
|---|---|---|
| 1 | transform | `de.vimotest.generation.preprocessing` |
| 2 | transform | `de.vimotest.viewmodel`, `de.vimotest.viewmodel.testing` |
| 3 | fork (Java) | `alfi.simplifyAlfiLanguage` → `alfi.toJavaBaseLanguage` → `jetbrains.mps.baseLanguageInternal` → `jetbrains.mps.baseLanguage.unitTest` → `jetbrains.mps.baseLanguage` (and its extensions) |
| 4 | fork (C++) | `alfi.simplifyAlfiLanguage` → `alfi.toCppBaseLanguage` |
| 5 | fork (C#) | `alfi.simplifyAlfiLanguage` → `alfi.toCsBaseLanguage` |
| 6 | transform (main branch) | `alfi` (ALF text) |

MPS marks `de.vimotest.types`, `jetbrains.mps.core.xml` and `jetbrains.mps.lang.text` as languages without generators.

## ALFI target plans

ViMoTest uses the ALFI 2026.2.0 target plans. Each target starts with a transform containing `alfi.simplifyAlfiLanguage` and its target-specific language (`alfi.toJavaBaseLanguage`, `alfi.toCppBaseLanguage` or `alfi.toCsBaseLanguage`). Java then applies a second transform for `jetbrains.mps.baseLanguage.unitTest` and `jetbrains.mps.baseLanguage`, including an `Extend` entry for BaseLanguage. All these transforms request an individual step per generator. [ViMoTest dependency version](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/build.gradle#L6) · [ALFI Java plan](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.genplan/models/alfi.genplan.alfi.toJavaBaseLanguage@genplan.mps) · [ALFI C++ plan](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.genplan/models/alfi.genplan.alfi.toCppBaseLanguage@genplan.mps) · [ALFI C# plan](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.genplan/models/alfi.genplan.alfi.toCsBaseLanguage@genplan.mps)

```text
AlfiToJavaBaselanguage

transform
alfi.simplifyAlfiLanguage  Transform
alfi.toJavaBaseLanguage  Transform
transform
jetbrains.mps.baseLanguage.unitTest  Transform
jetbrains.mps.baseLanguage  Transform
jetbrains.mps.baseLanguage  Extend
```

## See also

- [Build and Headless Generation](Build-and-Headless-Generation): how the plugin is built and how the sandbox is generated outside the IDE
- [Architecture and Generation Pipeline](Architecture-and-Generation-Pipeline): what each generation step does
- [Sample Sandbox and GenConfigs](Sample-Sandbox-and-GenConfigs): the sandbox models generated by the main plan
- [Generation Config](Generation-Config): target-specific naming and structure options
