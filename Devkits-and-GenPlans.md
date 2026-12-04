# Devkits and Generation Plans Reference

This page documents all 7 devkits in `devkits/` and all 5 generation plans in `solutions/de.vimotest.genplan/models/`.

---

## 1. Devkits Reference

ViMoTest provides five **current** devkits (packaged into `mps-vimotest.zip` under `languages/mps-devkits/`) and two **legacy** devkits (retained in `devkits/` on disk, not packaged by `de.vimotest.build`).

> **Note on Devkit Inheritance:** The `core`, `all`, `java`, `cpp`, and `cs` devkits compose ViMoTest's core languages with the corresponding `alfi.*.devkit` from `mps-alfi` via `<extendedDevKits>`, so models using them automatically gain access to `alfi`, `alfi.PrimitiveMapping`, `alfi.StandardModelLibrary`, and target-specific ALF languages.

| Devkit | UUID | Status | Direct Exported Languages | Extended Devkits | Exported Solutions | Bound Generation Plan | When to Use |
|---|---|---|---|---|---|---|---|
| `de.vimotest.core.devkit` | `d1a914ef-09af-4c66-a6d1-618e1f9114ea` | **Current** | • `de.vimotest.viewmodel` (`ce7915b5-...`)<br/>• `de.vimotest.viewmodel.testing` (`716e8717-...`)<br/>• `de.vimotest.types` (`611ecc9e-...`)<br/>• `de.vimotest.generation.preprocessing` (`5e0eeeb3-...`)<br/>• `de.vimotest.coverage` (`45198cf2-...`) | *None* | `de.vimotest.genplan` (`b28932ae-...`) | `de.vimotest.genplan.main@genplan` (`r:1824e859-c1f6-46d5-8ab9-c61fd55c97bb`) | Models that only need the ViMoTest DSLs and full multi-target generation without directly referencing `alfi` or target-language concepts in the model itself (e.g., `de.vimotest.examples.taskview` in `mps-vimotest-samples`). |
| `de.vimotest.all.devkit` | `1511a6f0-18cf-4e0d-a302-d49c56209130` | **Current** | *None directly* (inherits all 5 ViMoTest languages + `alfi`, `alfi.PrimitiveMapping`, `alfi.toJavaBaseLanguage`, `alfi.toCppBaseLanguage`, `CppBaseLanguage`, `alfi.toCsBaseLanguage`, `CsBaseLanguage`) | • `de.vimotest.core.devkit` (`d1a914ef-...`)<br/>• `alfi.all.devkit` (`3480a401-...`) | *Inherited:* `de.vimotest.genplan`, `alfi.genplan`, `alfi.StandardModelLibrary` | `de.vimotest.genplan.main@genplan` (`r:1824e859-c1f6-46d5-8ab9-c61fd55c97bb`) | Multi-target models (like `de.vimotest.sandbox`) that need all ViMoTest languages, `alfi` standard types/expressions, and simultaneous generation to **Java, C++, and C#**. |
| `de.vimotest.java.devkit` | `75f14ea5-e499-4fbf-8683-2924042b8aa5` | **Current** | *None directly* (inherits 5 ViMoTest languages + `alfi`, `alfi.PrimitiveMapping`, `alfi.toJavaBaseLanguage`) | • `de.vimotest.core.devkit` (`d1a914ef-...`)<br/>• `alfi.java.devkit` (`d82d7362-...`) | *Inherited:* `de.vimotest.genplan`, `alfi.genplan`, `alfi.StandardModelLibrary` | `de.vimotest.genplan.vimotestToJava@genplan` (`r:829834d4-c16b-4fd7-bcaa-de740a30ef0a`) | Projects targeting **Java only** (`BaseLanguage` + JUnit 5). |
| `de.vimotest.cpp.devkit` | `4d8d5c90-be1b-4498-b93e-7cc05c02acbe` | **Current** | *None directly* (inherits 5 ViMoTest languages + `alfi`, `alfi.PrimitiveMapping`, `alfi.toCppBaseLanguage`, `CppBaseLanguage`) | • `de.vimotest.core.devkit` (`d1a914ef-...`)<br/>• `alfi.cpp.devkit` (`1909918a-...`) | *Inherited:* `de.vimotest.genplan`, `alfi.genplan`, `alfi.StandardModelLibrary` | `de.vimotest.genplan.vimotestToCpp@genplan` (`r:d04ada8d-b323-4226-9e8f-fa7839c95b13`) | Projects targeting **C++ only** (`CppBaseLanguage` + CMake). |
| `de.vimotest.cs.devkit` | `bf23a82d-b147-4ba0-826b-672105a6b088` | **Current** | *None directly* (inherits 5 ViMoTest languages + `alfi`, `alfi.PrimitiveMapping`, `alfi.toCsBaseLanguage`, `CsBaseLanguage`) | • `de.vimotest.core.devkit` (`d1a914ef-...`)<br/>• `alfi.cs.devkit` (`3738f73e-...`) | *Inherited:* `de.vimotest.genplan`, `alfi.genplan`, `alfi.StandardModelLibrary` | `de.vimotest.genplan.vimotestToCs@genplan` (`r:4219b6ad-6f8b-48c3-8f54-1a94678b41fe`) | Projects targeting **C# only** (`CsBaseLanguage`). |
| `de.vimotest.devkit.java` | `e94af119-3595-4522-b43e-d513dad29a47` | **Legacy** *(not in `mps-vimotest.zip`)* | • `de.vimotest.types` (`611ecc9e-...`)<br/>• `de.vimotest.viewmodel` (`ce7915b5-...`)<br/>• `de.vimotest.viewmodel.testing` (`716e8717-...`)<br/>• `alfi` (`bf897046-...`) | *None* | • `alfi.StandardModelLibrary` (`e9b40a72-...`)<br/>• `de.vimotest.genplan` (`b28932ae-...`) | `alfi.genplan.alfi.toJavaBaseLanguage@genplan` (`r:a5eeda19-54af-4c12-a5b4-4113a08de4b3`) | Pre-refactor legacy devkit; lacks `de.vimotest.generation.preprocessing`, `de.vimotest.coverage`, and the `ViMoTestToJavaGenPlan` wrapper. Use `de.vimotest.java.devkit` instead. |
| `de.vimotest.devkit.cpp` | `46a8af36-23a4-42a2-a602-f54da5c1bbf7` | **Legacy** *(not in `mps-vimotest.zip`)* | • `de.vimotest.types` (`611ecc9e-...`)<br/>• `de.vimotest.viewmodel` (`ce7915b5-...`)<br/>• `de.vimotest.viewmodel.testing` (`716e8717-...`)<br/>• `alfi` (`bf897046-...`) | *None* | • `alfi.StandardModelLibrary` (`e9b40a72-...`)<br/>• `de.vimotest.genplan` (`b28932ae-...`) | `alfi.genplan.alfi.toCppBaseLanguage` (`r:0374a2a3-2e83-460e-8228-7bd146963871`) | Pre-refactor legacy devkit; lacks `de.vimotest.generation.preprocessing`, `de.vimotest.coverage`, and the `ViMoTestToCppGenPlan` wrapper. Use `de.vimotest.cpp.devkit` instead. |

---

## 2. Generation Plans Reference (`de.vimotest.genplan`)

The `de.vimotest.genplan` solution (`uuid: b28932ae-6b0e-4f97-ad77-84f278001d91`) defines 5 generation plan models. Each plan's steps are listed below in exact execution order.

### 2.1 `ViMoTestGenPlanMain` (`de.vimotest.genplan.main@genplan`)

- **Model Reference:** `r:1824e859-c1f6-46d5-8ab9-c61fd55c97bb(de.vimotest.genplan.main@genplan)`
- **Bound by:** `de.vimotest.all.devkit`, `de.vimotest.core.devkit`, and `de.vimotest.sandbox` (`generator` facet).

| Step | Kind | Target / Languages | Options |
|---:|---|---|---|
| 1 | `IncludePlan` | `ViMoTestToAlfiGenPlan` (`de.vimotest.genplan.vimotestToAlfi@genplan`) | — |
| 2 | `Fork` | `AlfiToJavaBaselanguage` (`alfi.genplan.alfi.toJavaBaseLanguage@genplan`) | — |
| 3 | `Fork` | `AlfiToCppBaselanguage` (`alfi.genplan.alfi.toCppBaseLanguage@genplan`) | — |
| 4 | `Fork` | `AlfiToCsBaselanguage` (`alfi.genplan.alfi.toCsBaseLanguage@genplan`) | — |
| 5 | `Transform` | • `alfi` (`bf897046-1e4e-4c49-b9d6-a7ab6d3f8703`) | `individualStepPerGenerator = true` |

---

### 2.2 `ViMoTestToAlfiGenPlan` (`de.vimotest.genplan.vimotestToAlfi@genplan`)

- **Model Reference:** `r:037d404d-f9a9-43ed-8048-9f09b287fd4d(de.vimotest.genplan.vimotestToAlfi@genplan)`
- **Role:** Shared ViMoTest frontend plan included by `ViMoTestGenPlanMain`, `ViMoTestToJavaGenPlan`, `ViMoTestToCppGenPlan`, and `ViMoTestToCsGenPlan`.

| Step | Kind | Target / Languages | Options |
|---:|---|---|---|
| 1 | `Transform` | • `de.vimotest.generation.preprocessing` (`5e0eeeb3-eed4-4b9b-abeb-23480a03ca33`) | `individualStepPerGenerator = true` |
| 2 | `CheckpointDeclaration` | `de.vimotest.generation.preprocessing.checkpoint` | — |
| 3 | `Transform` | • `de.vimotest.types` (`611ecc9e-0703-4ab9-a13c-fb396c607716`)<br/>• `de.vimotest.viewmodel` (`ce7915b5-36b4-4478-a67c-f5a8a72ed4a0`)<br/>• `de.vimotest.viewmodel.testing` (`716e8717-88c0-4280-8c16-b4d88567596f`) | — |

---

### 2.3 `ViMoTestToJavaGenPlan` (`de.vimotest.genplan.vimotestToJava@genplan`)

- **Model Reference:** `r:829834d4-c16b-4fd7-bcaa-de740a30ef0a(de.vimotest.genplan.vimotestToJava@genplan)`
- **Bound by:** `de.vimotest.java.devkit`

| Step | Kind | Target / Languages | Options |
|---:|---|---|---|
| 1 | `IncludePlan` | `ViMoTestToAlfiGenPlan` (`de.vimotest.genplan.vimotestToAlfi@genplan`) | — |
| 2 | `IncludePlan` | `AlfiToJavaBaselanguage` (`alfi.genplan.alfi.toJavaBaseLanguage@genplan`) | — |

---

### 2.4 `ViMoTestToCppGenPlan` (`de.vimotest.genplan.vimotestToCpp@genplan`)

- **Model Reference:** `r:d04ada8d-b323-4226-9e8f-fa7839c95b13(de.vimotest.genplan.vimotestToCpp@genplan)`
- **Bound by:** `de.vimotest.cpp.devkit`

| Step | Kind | Target / Languages | Options |
|---:|---|---|---|
| 1 | `Transform` | • `de.vimotest.generation.preprocessing` (`5e0eeeb3-eed4-4b9b-abeb-23480a03ca33`) | `individualStepPerGenerator = true` |
| 2 | `CheckpointDeclaration` | `de.vimotest.generation.preprocessing.checkpoint` | — |
| 3 | `IncludePlan` | `ViMoTestToAlfiGenPlan` (`de.vimotest.genplan.vimotestToAlfi@genplan`) | — |
| 4 | `IncludePlan` | `AlfiToCppBaselanguage` (`alfi.genplan.alfi.toCppBaseLanguage@genplan`) | — |

---

### 2.5 `ViMoTestToCsGenPlan` (`de.vimotest.genplan.vimotestToCs@genplan`)

- **Model Reference:** `r:4219b6ad-6f8b-48c3-8f54-1a94678b41fe(de.vimotest.genplan.vimotestToCs@genplan)`
- **Bound by:** `de.vimotest.cs.devkit`

| Step | Kind | Target / Languages | Options |
|---:|---|---|---|
| 1 | `Transform` | • `de.vimotest.generation.preprocessing` (`5e0eeeb3-eed4-4b9b-abeb-23480a03ca33`) | `individualStepPerGenerator = true` |
| 2 | `CheckpointDeclaration` | `de.vimotest.generation.preprocessing.checkpoint` | — |
| 3 | `IncludePlan` | `ViMoTestToAlfiGenPlan` (`de.vimotest.genplan.vimotestToAlfi@genplan`) | — |
| 4 | `IncludePlan` | `AlfiToCsBaselanguage` (`alfi.genplan.alfi.toCsBaseLanguage@genplan`) | — |

> **Implementation note:** `ViMoTestToCppGenPlan` and `ViMoTestToCsGenPlan` declare `Transform(de.vimotest.generation.preprocessing)` + `CheckpointDeclaration(de.vimotest.generation.preprocessing.checkpoint)` before `IncludePlan(ViMoTestToAlfiGenPlan)` (which also starts with those two steps), whereas `ViMoTestToJavaGenPlan` delegates directly to `IncludePlan(ViMoTestToAlfiGenPlan)`.

---

## 3. Referenced `alfi.genplan` Target Plans (External, from `mps-alfi`)

For completeness, the three `alfi.genplan` plans invoked via `Fork` or `IncludePlan` perform the following `Transform` steps (`individualStepPerGenerator = true` on all `Transform` steps):

1. **`AlfiToJavaBaselanguage`** (`r:a5eeda19-54af-4c12-a5b4-4113a08de4b3(alfi.genplan.alfi.toJavaBaseLanguage@genplan)`):
   - Step 1 (`Transform`): `alfi.simplifyAlfiLanguage`, `alfi.toJavaBaseLanguage`
   - Step 2 (`Transform`): `jetbrains.mps.baseLanguage.unitTest`, `jetbrains.mps.baseLanguage`, and `Extend` `jetbrains.mps.baseLanguage`
2. **`AlfiToCppBaselanguage`** (`r:0374a2a3-2e83-460e-8228-7bd146963871(alfi.genplan.alfi.toCppBaseLanguage@genplan)`):
   - Step 1 (`Transform`): `alfi.simplifyAlfiLanguage`, `alfi.toCppBaseLanguage`
3. **`AlfiToCsBaselanguage`** (`r:40561aac-5491-43fc-a1e6-30abe63e5a61(alfi.genplan.alfi.toCsBaseLanguage@genplan)`):
   - Step 1 (`Transform`): `alfi.simplifyAlfiLanguage`, `alfi.toCsBaseLanguage`
