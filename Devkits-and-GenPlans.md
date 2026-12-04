# Devkits and generation plans

Choose a devkit for the languages you need in the model. For a single target, the Java, C++ and C# devkits each provide a matching default generation plan. If the enclosing solution selects a plan in its generator facet, check that setting to determine what the solution will generate.

Task Manager illustrates the distinction. Its model imports `de.vimotest.core.devkit`, whose default is multi-target. Its solution explicitly selects `ViMoTestToJavaGenPlan`, so the sample generates Java. The ViMoTest sandbox imports `de.vimotest.all.devkit` and explicitly selects the multi-target main plan. [Task Manager model](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/solutions/de.vimotest.examples.taskmanager/models/de.vimotest.examples.taskview.mps#L5) · [Task Manager solution](https://github.com/vimotest/mps-vimotest-samples/blob/48d646f8a7d7de9493234b068cbc98e81a2d9324/solutions/de.vimotest.examples.taskmanager/de.vimotest.examples.taskmanager.msd#L12) · [Sandbox model](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/models/de.vimotest.sandbox.mps#L8) · [Sandbox solution](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.sandbox/de.vimotest.sandbox.msd#L12)

## Packaged devkits

The release build includes five devkits in `languages/mps-devkits/`. **Core** directly exports the `de.vimotest.viewmodel`, `de.vimotest.viewmodel.testing`, `de.vimotest.types`, `de.vimotest.generation.preprocessing` and `de.vimotest.coverage` languages and the `de.vimotest.genplan` solution. Core extends no other devkit. Its main plan can invoke ALFI generators even though core itself supplies no ALFI authoring languages. [Build packaging](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.build/models/de.vimotest.build.mps#L1278-L1508)

The other four devkits declare their own plan and obtain all language and solution exports through core and the corresponding ALFI devkit. Each adds `alfi`, `alfi.PrimitiveMapping`, `alfi.StandardModelLibrary` and `alfi.genplan` to core’s exports. [ALFI core descriptor](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/devkits/alfi.core.devkit/alfi.core.devkit.devkit) · [ALFI devkit descriptors](https://github.com/vimotest/mps-alfi/tree/08797f7418fb6ca51455b86f955985b76edec9cd/devkits)

| Devkit descriptor | Directly extends | Target-specific authoring languages supplied | Default generation plan |
|---|---|---|---|
| [`de.vimotest.core.devkit`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/devkits/de.vimotest.core.devkit/de.vimotest.core.devkit.devkit) | None | None | `ViMoTestGenPlanMain` |
| [`de.vimotest.all.devkit`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/devkits/de.vimotest.all.devkit/de.vimotest.all.devkit.devkit) | ViMoTest core and `alfi.all.devkit` | All target-specific languages in the three rows below | `ViMoTestGenPlanMain` |
| [`de.vimotest.java.devkit`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/devkits/de.vimotest.java.devkit/de.vimotest.java.devkit.devkit) | ViMoTest core and `alfi.java.devkit` | `alfi.toJavaBaseLanguage` | `ViMoTestToJavaGenPlan` |
| [`de.vimotest.cpp.devkit`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/devkits/de.vimotest.cpp.devkit/de.vimotest.cpp.devkit.devkit) | ViMoTest core and `alfi.cpp.devkit` | `alfi.toCppBaseLanguage`, `CppBaseLanguage` | `ViMoTestToCppGenPlan` |
| [`de.vimotest.cs.devkit`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/devkits/de.vimotest.cs.devkit/de.vimotest.cs.devkit.devkit) | ViMoTest core and `alfi.cs.devkit` | `alfi.toCsBaseLanguage`, `CsBaseLanguage` | `ViMoTestToCsGenPlan` |

## Legacy devkits

Two older descriptors remain in the source tree. Both directly export `de.vimotest.types`, `de.vimotest.viewmodel`, `de.vimotest.viewmodel.testing` and `alfi`, plus the solutions `alfi.StandardModelLibrary` and `de.vimotest.genplan`. Neither extends another devkit. They bind the ALFI target plans directly, bypassing ViMoTest’s shared preprocessing and translation plan.

| Source-only devkit | Bound ALFI plan | Packaged counterpart |
|---|---|---|
| [`de.vimotest.devkit.java`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/devkits/de.vimotest.devkit.java/de.vimotest.devkit.java.devkit) | `AlfiToJavaBaselanguage` | `de.vimotest.java.devkit` |
| [`de.vimotest.devkit.cpp`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/devkits/de.vimotest.devkit.cpp/de.vimotest.devkit.cpp.devkit) | `AlfiToCppBaselanguage` | `de.vimotest.cpp.devkit` |

## ViMoTest generation plans

| Plan definition | Declared steps in order |
|---|---|
| [`ViMoTestToAlfiGenPlan`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.genplan/models/de.vimotest.genplan.vimotestToAlfi@genplan.mps) | Transform `de.vimotest.generation.preprocessing` with an individual step per generator. Declare `de.vimotest.generation.preprocessing.checkpoint`. Then transform `de.vimotest.types`, `de.vimotest.viewmodel` and `de.vimotest.viewmodel.testing` together. |
| [`ViMoTestGenPlanMain`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.genplan/models/de.vimotest.genplan.main@genplan.mps) | Include `ViMoTestToAlfiGenPlan`. Fork the resulting ALFI model to `AlfiToJavaBaselanguage`, `AlfiToCppBaselanguage` and `AlfiToCsBaselanguage`. On the original branch, transform `alfi` with an individual step per generator to produce ALF text. |
| [`ViMoTestToJavaGenPlan`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.genplan/models/de.vimotest.genplan.vimotestToJava@genplan.mps) | Include `ViMoTestToAlfiGenPlan`, then include `AlfiToJavaBaselanguage`. |
| [`ViMoTestToCppGenPlan`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.genplan/models/de.vimotest.genplan.vimotestToCpp@genplan.mps) | Transform preprocessing with an individual step per generator and declare the preprocessing checkpoint. Include `ViMoTestToAlfiGenPlan`, then include `AlfiToCppBaselanguage`. |
| [`ViMoTestToCsGenPlan`](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/solutions/de.vimotest.genplan/models/de.vimotest.genplan.vimotestToCs@genplan.mps) | Transform preprocessing with an individual step per generator and declare the preprocessing checkpoint. Include `ViMoTestToAlfiGenPlan`, then include `AlfiToCsBaselanguage`. |

When tracing preprocessing, the C++ and C# wrappers each declare their own checkpoint named `de.vimotest.generation.preprocessing.checkpoint` **before** including the shared plan, which declares a checkpoint with the same name. The Java wrapper and main plan reach the checkpoint through the shared plan alone.

## ALFI target plans

ViMoTest uses the ALFI 2026.2.0 target plans. Each target starts with a transform containing `alfi.simplifyAlfiLanguage` and its target-specific language (`alfi.toJavaBaseLanguage`, `alfi.toCppBaseLanguage` or `alfi.toCsBaseLanguage`). Java then applies a second transform for `jetbrains.mps.baseLanguage.unitTest` and `jetbrains.mps.baseLanguage`, including an `Extend` entry for BaseLanguage. All these transforms request an individual step per generator. [ViMoTest dependency version](https://github.com/vimotest/mps-vimotest/blob/70c86dea2b560dd1a8db4723e320837773bf8e80/build.gradle#L6) · [ALFI Java plan](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.genplan/models/alfi.genplan.alfi.toJavaBaseLanguage@genplan.mps) · [ALFI C++ plan](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.genplan/models/alfi.genplan.alfi.toCppBaseLanguage@genplan.mps) · [ALFI C# plan](https://github.com/vimotest/mps-alfi/blob/08797f7418fb6ca51455b86f955985b76edec9cd/solutions/alfi.genplan/models/alfi.genplan.alfi.toCsBaseLanguage@genplan.mps)
