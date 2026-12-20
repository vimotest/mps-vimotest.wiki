# Metamodel quick index

This page is a lookup index for language users and language engineers: it lists every concept, interface and enumeration that the seven ViMoTest language structure models declare, with alias, super concept and virtual package. The widget catalog at the end lists the standard widget definitions of the Meta-DSL; the API reference pages explain each entry.

**Jump to:** [Language summary](#language-summary) · [coverage](#devimotestcoverage-full-reference) · [generation.preprocessing](#devimotestgenerationpreprocessing-full-reference) · [mpswidgets](#devimotestmpswidgets-full-reference) · [types](#devimotesttypes-full-reference) · [viewmodel](#devimotestviewmodel-full-reference) · [viewmodel.testing](#devimotestviewmodeltesting-full-reference) · [widgetdsl](#devimotestwidgetdsl-full-reference) · [Standard widget catalog](#standard-widget-catalog-devimotestwidgetdslwidgets)

## Language Summary

| Language | Concepts | Interfaces | Enums | Detailed Reference | Structure Model |
|---|---:|---:|---:|---|---|
| `de.vimotest.coverage` | 6 | 0 | 0 | [API-Reference-Coverage](API-Reference-Coverage) | [Source](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.coverage/models/de.vimotest.coverage.structure.mps) |
| `de.vimotest.generation.preprocessing` | 0 | 0 | 0 | [API-Reference-Types](API-Reference-Types) | [Source](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.generation.preprocessing/models/de.vimotest.generation.preprocessing.structure.mps) |
| `de.vimotest.mpswidgets` | 2 | 0 | 0 | [API-Reference-Widgets](API-Reference-Widgets) | [Source](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.mpswidgets/models/de.vimotest.mpswidgets.structure.mps) |
| `de.vimotest.types` | 24 | 11 | 1 | [API-Reference-Types](API-Reference-Types) | [Source](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.types/models/de.vimotest.types.structure.mps) |
| `de.vimotest.viewmodel` | 69 | 23 | 2 | [API-Reference-ViewModel](API-Reference-ViewModel) | [Source](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.viewmodel/models/de.vimotest.viewmodel.structure.mps) |
| `de.vimotest.viewmodel.testing` | 77 | 20 | 1 | [API-Reference-Testing](API-Reference-Testing) | [Source](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.viewmodel.testing/models/de.vimotest.viewmodel.testing.structure.mps) |
| `de.vimotest.widgetdsl` | 6 | 0 | 0 | [API-Reference-Widgets](API-Reference-Widgets) | [Source](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.widgetdsl/models/de.vimotest.widgetdsl.structure.mps) |

**242 declarations in total** across the seven languages, including 184 concepts, 54 interfaces, and 4 enumerations.

## `de.vimotest.coverage` ([Full Reference](API-Reference-Coverage))

| Name | Kind | Alias | Extends | Implements | Package |
|---|---|---|---|---|---|
| `CoverageCheckValueRef` | concept | `check value` | `BaseConcept` | — | `coverage.ref` |
| `CoverageCommandActionRef` | concept | `check value` | `BaseConcept` | — | `coverage.ref` |
| `ViewModelCoverageAnalysisResult` | concept, rootable | `coverage result` | `BaseConcept` | — | — |
| `WidgetCommandCoverage` | concept | `feature coverage` | `BaseConcept` | — | `coverage` |
| `WidgetCoverage` | concept | `widget coverage` | `BaseConcept` | — | `coverage` |
| `WidgetFeatureCoverage` | concept | `feature coverage` | `BaseConcept` | — | `coverage` |

The repeated aliases are the values set in the language: both reference concepts carry `check value`, and both `WidgetCommandCoverage` and `WidgetFeatureCoverage` carry `feature coverage`. Nodes of these concepts are created by the **Analyse ViewModel Coverage** action ([Coverage Analysis](Coverage-Analysis)).

## `de.vimotest.generation.preprocessing` ([Full Reference](API-Reference-Types))

This generator language preprocesses view model tests. Its structure model contains no declarations. Where it runs in the generation plans: [Architecture and Generation Pipeline](Architecture-and-Generation-Pipeline#1-from-a-scenario-to-generated-code).

## `de.vimotest.mpswidgets` ([Full Reference](API-Reference-Widgets))

| Name | Kind | Alias | Extends | Implements | Package |
|---|---|---|---|---|---|
| `CellModel_CheckBox` | concept | `checkbox` | `CellModel_Property` | — | `checkbox` |
| `StubCellModel_CheckBox` | concept | — | `CellModel_CheckBox` | `IStubForAnotherConcept` | `checkbox` |

## `de.vimotest.types` ([Full Reference](API-Reference-Types))

| Name | Kind | Alias | Extends | Implements | Package |
|---|---|---|---|---|---|
| `AbstractNamedStructType` | concept | — | `AbstractStructType` | `IValidViMoIdentifier` | `struct` |
| `AbstractStructType` | concept | — | `AbstractType` | — | `struct` |
| `AbstractType` | concept, abstract | — | `BaseConcept` | — | — |
| `BoolType` | concept | `bool` | `BuiltInType` | — | `struct.types.builtin` |
| `BuiltInType` | concept, abstract | — | `SyntaxElement` | `TypeName`, `IViMoFieldType` | `struct.types` |
| `CustomFileNameBinding` | concept | — | `NodeAttribute` | — | `bindings` |
| `CustomTypeNameBinding` | concept | — | `NodeAttribute` | — | `bindings` |
| `DialogResultEnum` | concept | `dialog result` | `BaseConcept` | `IEnumTypeReferenceBase` | `struct.types.enum` |
| `EmptyStructContent` | concept | — | `BaseConcept` | `IStructContent` | `struct` |
| `EnumSymbol` | concept | `enum symbol` | `BaseConcept` | `INamedConcept` | `struct.types.enum` |
| `EnumToStringOperationInfo` | concept | `enum to string operation info` | `BaseConcept` | `ICanHaveCustomFileName`, `ICanHaveCustomNamespace` | `struct.types.enum` |
| `EnumType` | concept, rootable | `enum type` | `BaseConcept` | `IValidViMoIdentifier`, `ICustomizableTypeInfo`, `IEnumDefinition` | `struct.types.enum` |
| `EnumTypeReference` | concept | `enum` | `FieldTypeReference` | `IEnumTypeReferenceBase` | `struct.types.enum` |
| `FieldStructContent` | concept | `primitive field` | `TypedElementDefinition` | `IStructContent` | `struct.types` |
| `FieldTypeReference` | concept, abstract | — | `SyntaxElement` | `TypeName`, `IViMoFieldType` | `struct.types` |
| `ICanHaveCustomFileName` | interface | — | — | — | `bindings` |
| `ICanHaveCustomNamespace` | interface | — | — | — | `bindings` |
| `ICanHaveCustomTypeName` | interface | — | — | — | `bindings` |
| `ICollectionFieldType` | interface | — | `IViMoFieldType` | — | `struct.types` |
| `ICustomizableTypeInfo` | interface | — | `ICanHaveCustomTypeName`, `ICanHaveCustomFileName`, `ICanHaveCustomNamespace` | — | `bindings` |
| `IEnumDefinition` | interface | — | `IReferenceableFieldType` | — | `struct.types.enum` |
| `IEnumTypeReferenceBase` | interface | — | `TypeName`, `IViMoFieldType` | — | `struct.types.enum` |
| `IntType` | concept | `int` | `BuiltInType` | — | `struct.types.builtin` |
| `IReferenceableFieldType` | interface | — | `INamedConcept` | — | `struct.types` |
| `IStructContent` | interface | — | — | — | `struct` |
| `IValidViMoIdentifier` | interface | — | `INamedConcept` | — | `util` |
| `IViMoFieldType` | interface | — | — | — | `struct.types` |
| `ListType` | concept | `list<>` | `BuiltInType` | `ICollectionFieldType` | `struct.types.builtin` |
| `MapType` | concept | `map<>` | `BuiltInType` | `ICollectionFieldType` | `struct.types.builtin` |
| `OptionalType` | concept | `optional<>` | `BuiltInType` | `IViMoFieldType` | `struct.types.builtin` |
| `RecordType` | concept, rootable | `record type` | `AbstractNamedStructType` | `IReferenceableFieldType`, `ICustomizableTypeInfo` | `struct.types.record` |
| `RecordTypeUsage` | concept | `record` | `FieldTypeReference` | — | `struct.types.record` |
| `SetType` | concept | `set<>` | `BuiltInType` | `ICollectionFieldType` | `struct.types.builtin` |
| `StringType` | concept | `string` | `BuiltInType` | — | `struct.types.builtin` |
| `StringValue` | concept | `string` | `BaseConcept` | — | `util` |

### `de.vimotest.types` Enumerations

| Enum | Default | Members |
|---|---|---|
| `NullableBoolean` | — *(no default)* | `TRUE` (`true`), `FALSE` (`false`) |

## `de.vimotest.viewmodel` ([Full Reference](API-Reference-ViewModel))

| Name | Kind | Alias | Extends | Implements | Package |
|---|---|---|---|---|---|
| `AbstractParameterizedCommand` | concept, abstract | — | `AbstractNamedStructType` | `ICommand` | `commands.base` |
| `ButtonWidget` | concept | `button` | `ViewWidget` | `ISingleOrMultiLineStringSupport` | `widgets.standard` |
| `CheckBoxWidget` | concept | `checkbox` | `ViewWidget` | `ISingleOrMultiLineStringSupport` | `widgets.checkbox` |
| `CheckCommand` | concept | `check` | `ViewWidgetCommand` | — | `commands` |
| `CheckedFeature` | concept | `is checked` | `ViewWidgetFeature` | — | `features` |
| `ClickCommand` | concept | `click` | `ViewWidgetCommand` | — | `commands` |
| `ClosedImageSet` | concept | `closed set of images` | `BaseConcept` | `INamedConcept` | `widgets.image` |
| `ColumnDefinition` | concept | `column` | `BaseConcept` | `ITableColumn` | `widgets.structures.column` |
| `ComboBoxEntriesFeature` | concept | `entries` | `ViewWidgetFeature` | `ICanHaveMultipleValues`, `IProvideComboBoxConfig`, `ICustomizableTypeInfo` | `features` |
| `ComboBoxEntry` | concept | `entry` | `BaseConcept` | `IChoiceEntry` | `widgets.choices` |
| `ComboBoxWidget` | concept | `combobox` | `ViewWidget` | `ICustomizableTypeInfo`, `ISingleOrMultiLineStringSupport`, `IProvideChoiceEntries`, `IEnumDefinition` | `widgets.choices` |
| `CustomFeature` | concept, abstract | — | `FeatureBase` | — | `widgets.util` |
| `CustomOperationNameBinding` | concept | — | `NodeAttribute` | — | `bindings` |
| `CustomPropertyNameBinding` | concept | — | `NodeAttribute` | — | `bindings` |
| `DependencyOperation` | concept | `dependency operation` | `BaseConcept` | `IOperation` | `dependencies` |
| `DependencyRef` | concept | — | `BaseConcept` | `IDependencySectionContent` | `dependencies` |
| `DependencyRegistry` | concept, rootable | `dependency registry` | `BaseConcept` | `IValidViMoIdentifier` | `dependencies` |
| `DependencySection` | concept | `dependencies` | `BaseConcept` | — | `dependencies` |
| `EmptyCommandSectionContent` | concept | — | `BaseConcept` | `IViewModelCommandSectionContent` | `viewmodel.empty` |
| `EnabledFeature` | concept | `enabled` | `ViewWidgetFeature` | — | `features` |
| `FeatureBase` | concept, abstract | — | `BaseConcept` | `ICanHaveCustomPropertyName` | `widgets.util` |
| `FillTextCommand` | concept | `fill text` | `ViewWidgetCommand` | — | `commands` |
| `GenerationConfig` | concept, rootable | `generation config` | `BaseConcept` | — | `util` |
| `GenerationConfigRef` | concept, rootable | `generation config reference` | `BaseConcept` | — | `util` |
| `GenericViewModelCommand` | concept | `generic command` | `AbstractParameterizedCommand` | — | `commands.base` |
| `ICanHaveCustomOperationName` | interface | — | — | — | `bindings` |
| `ICanHaveCustomPropertyName` | interface | — | — | — | `bindings` |
| `ICanHaveMultipleValues` | interface | — | — | — | `util.values` |
| `IChoiceEntry` | interface | — | `INamedConcept` | — | `widgets.choices` |
| `ICommand` | interface | — | `IOperation`, `IViewModelCommandSectionContent`, `ICanHaveCustomTypeName` | — | `viewmodel.commands` |
| `IDefinesImageSourceScope` | interface | — | — | — | `widgets.image` |
| `IDependencyDefinition` | interface | — | `IValidViMoIdentifier`, `IDependencySectionContent`, `IReferenceableDependency` | — | `dependencies` |
| `IDependencySectionContent` | interface | — | — | — | `dependencies` |
| `IHasRowHandle` | interface | — | — | — | `features.rowbased` |
| `IHasTraceabilityLinks` | interface | — | — | — | `core.traceability` |
| `ILinkedViewModelTest` | interface | — | — | — | `viewmodel.util` |
| `ImageDefinition` | concept | `image` | `BaseConcept` | `INamedConcept` | `widgets.image` |
| `ImageDefinitionRef` | concept | `image ref` | `BaseConcept` | — | `widgets.image` |
| `ImageDefinitionRegistry` | concept, rootable | `image registry` | `BaseConcept` | `IValidViMoIdentifier` | `widgets.image` |
| `ImageSourceFeature` | concept | `image source` | `ViewWidgetFeature` | — | `features` |
| `ImageWidget` | concept | `image` | `ViewWidget` | `IDefinesImageSourceScope` | `widgets.image` |
| `IOperation` | interface | — | `INamedConcept` | — | `core` |
| `IProvideChoiceEntries` | interface | — | — | — | `widgets.choices` |
| `IProvideComboBoxConfig` | interface | — | — | — | `widgets.choices` |
| `IReferenceableDependency` | interface | — | `INamedConcept`, `ICustomizableTypeInfo` | — | `dependencies` |
| `IRowBasedFeature` | interface | — | `ICustomizableTypeInfo` | — | `features.rowbased` |
| `IRowBasedViewWidget` | interface | — | `INamedConcept` | — | `widgets.structures.row` |
| `ISingleOrMultiLineStringSupport` | interface | — | — | — | `util.values` |
| `ITableColumn` | interface | — | — | — | `widgets.structures.column` |
| `ITableRow` | interface | — | — | — | `widgets.structures.row` |
| `ITreeRow` | interface | — | `ITableRow` | — | `widgets.structures.row` |
| `IViewModelCommandSectionContent` | interface | — | — | — | `viewmodel.commands` |
| `IViewWidgetComposite` | interface | — | — | — | `widgets.util` |
| `LabelWidget` | concept | `label` | `ViewWidget` | `ISingleOrMultiLineStringSupport` | `widgets.standard` |
| `ListViewWidget` | concept | `list view` | `ViewWidget` | `IRowBasedViewWidget` | `widgets.structures` |
| `LoadCommand` | concept | `load view model` | `AbstractParameterizedCommand` | — | `commands` |
| `OperationParameter` | concept | `parameter` | `FieldStructContent` | — | `core` |
| `OperationResult` | concept | `result` | `FieldStructContent` | — | `core` |
| `ProjectConfig` | concept, rootable | `project config` | `BaseConcept` | — | `core.traceability` |
| `RadioButtonGroupWidget` | concept | `radio button group` | `ViewWidget` | `IViewWidgetComposite`, `IProvideChoiceEntries`, `ICustomizableTypeInfo`, `IEnumDefinition` | `widgets.choices` |
| `RadioButtonWidget` | concept | `radio button` | `SubComponentViewWidget` | `IChoiceEntry` | `widgets.choices` |
| `RowHandleCustomFeature` | concept | `row handle` | `CustomFeature` | — | `features.custom` |
| `RowHandleValue` | concept | `rowhandle` | `BaseConcept` | `IHasRowHandle` | `features.rowbased` |
| `SelectedEntryFeature` | concept | `selected choice` | `ViewWidgetFeature` | — | `features` |
| `SelectedRowFeature` | concept | `selected row` | `ViewWidgetFeature` | `ICanHaveMultipleValues` | `features` |
| `SelectEntryCommand` | concept | `select entry` | `ViewWidgetCommand` | — | `commands` |
| `SelectRowCommand` | concept | `select row` | `ViewWidgetCommand` | — | `commands` |
| `SingleOrMultiLineString` | concept | `single/multiline string` | `BaseConcept` | — | `util.values` |
| `StandardDependency` | concept | `dependency` | `BaseConcept` | `IDependencyDefinition` | `dependencies` |
| `SubComponentViewWidget` | concept, abstract | — | `ViewWidget` | — | `widgets.util` |
| `TableColumnWidget` | concept | `table column` | `SubComponentViewWidget` | `ITableColumn` | `widgets.structures.column` |
| `TableViewWidget` | concept | `table view` | `ViewWidget` | `IRowBasedViewWidget`, `IViewWidgetComposite` | `widgets.structures` |
| `TextBoxWidget` | concept | `textbox` | `ViewWidget` | `ISingleOrMultiLineStringSupport` | `widgets.standard` |
| `TextColorFeature` | concept | `text color` | `ViewWidgetFeature` | — | `features` |
| `TextFeature` | concept | `text` | `ViewWidgetFeature` | `ICanHaveMultipleValues` | `features` |
| `ToolTipFeature` | concept | `tooltip` | `ViewWidgetFeature` | `ICanHaveMultipleValues` | `features` |
| `TraceabilityLink` | concept | `trace id` | `BaseConcept` | — | `core.traceability` |
| `TreeColumnWidget` | concept | `tree column` | `TableColumnWidget` | — | `widgets.structures.column` |
| `TreeRowLevelCustomFeature` | concept | `tree row level` | `CustomFeature` | — | `features.custom` |
| `TreeViewWidget` | concept | `tree view` | `ViewWidget` | `IRowBasedViewWidget`, `IViewWidgetComposite` | `widgets.structures` |
| `UpdatingRowsFlagCustomFeature` | concept | `updating rows flag` | `CustomFeature` | — | `features.custom` |
| `ViewCallbackDependency` | concept | `view callback` | `BaseConcept` | `IDependencyDefinition` | `dependencies.view` |
| `ViewModel` | concept, rootable | `viewmodel` | `BaseConcept` | `IValidViMoIdentifier`, `ICustomizableTypeInfo`, `ScopeProvider`, `IReferenceableDependency`, `IHasTraceabilityLinks` | `viewmodel` |
| `ViewModelCommandSection` | concept | `commands` | `BaseConcept` | `ICanHaveCustomTypeName`, `ICanHaveCustomFileName` | `viewmodel.commands` |
| `ViewModelStateSection` | concept | `state` | `AbstractStructType` | — | `viewmodel` |
| `ViewWidget` | concept, abstract | — | `BaseConcept` | `IValidViMoIdentifier`, `IStructContent` | `widgets` |
| `ViewWidgetCommand` | concept, abstract | — | `BaseConcept` | `ICommand`, `ICanHaveCustomOperationName` | `commands.base` |
| `ViewWidgetFeature` | concept, abstract | — | `FeatureBase` | — | `widgets` |
| `VisibilityFeature` | concept | `visibility` | `ViewWidgetFeature` | — | `features` |
| `WidgetListRowsFeature` | concept | `widget rows` | `ViewWidgetFeature` | `IRowBasedFeature`, `ICanHaveMultipleValues` | `features` |
| `WidgetTableRowsFeature` | concept | `widget rows` | `ViewWidgetFeature` | `IRowBasedFeature`, `ICanHaveMultipleValues` | `features` |
| `WidgetTreeRowsFeature` | concept | `widget rows` | `ViewWidgetFeature` | `IRowBasedFeature`, `ICanHaveMultipleValues` | `features` |

### `de.vimotest.viewmodel` Enumerations

| Enum | Default | Members |
|---|---|---|
| `RowHandleKind` | `IndexRowHandle` | `IndexRowHandle` (`index row handle`), `StringRowHandle` (`string row handle`), `FirstLabelColumn` (`use first label column as row handle`) |
| `TreeRowLevelKind` | `ByDepth` | `ByDepth` (`numeric depth`), `ByParentRowHandle` (`parent row handle`) |

## `de.vimotest.viewmodel.testing` ([Full Reference](API-Reference-Testing))

| Name | Kind | Alias | Extends | Implements | Package |
|---|---|---|---|---|---|
| `AbstractPattern` | concept, abstract | — | `BaseConcept` | — | `test.assert.field` |
| `ButtonCheck` | concept | `check button` | `ViewWidgetCheck` | — | `test.assert.widgets.standard` |
| `CheckBoxCheck` | concept | `check checkbox` | `ViewWidgetCheck` | — | `test.assert.widgets.checkbox` |
| `CheckCommandAction` | concept | `check` | `ViewWidgetCommandAction` | — | `test.actions.base` |
| `CheckedCheckValue` | concept | `is checked` | `WidgetFeatureCheckValue` | `ICheckBoxCheckValue` | `test.assert._checkvalues` |
| `CheckRowBase` | concept, abstract | — | `BaseConcept` | `IHasRowHandle` | `test.assert.widgets.structures.base` |
| `ClickCommandAction` | concept | `click` | `ViewWidgetCommandAction` | — | `test.actions.base` |
| `ColumnCheckInfo` | concept | `column check info` | `BaseConcept` | — | `test.assert._checkvalues` |
| `ComboBoxCheck` | concept | `check combobox` | `ViewWidgetCheck` | `IProvideChoiceEntries` | `test.assert.widgets.choices` |
| `ComboBoxEntriesCheckValue` | concept | `entries` | `WidgetFeatureCheckValue` | `IComboBoxCheckValue`, `IProvideChoiceEntries`, `IProvideComboBoxConfig` | `test.assert._checkvalues` |
| `ComposedWhenThenParts` | concept | — | `BaseConcept` | — | `test.description` |
| `ContextReference` | concept | `context ref` | `BaseConcept` | `ITestScenarioContext` | `test.context.other` |
| `DataPathContext` | concept | `data context path` | `BaseConcept` | `ITestScenarioContext` | `test.context.other` |
| `DataPlaceholder` | concept | — | `BaseConcept` | — | `test.datadriven` |
| `DataTableContext` | concept | `data table context` | `BaseConcept` | `ITestScenarioContext`, `IDataTable` | `test.context.datatable` |
| `DataTableRow` | concept | `data table row` | `BaseConcept` | — | `test.context.datatable` |
| `DependencyCallArgumentExpectation` | concept | `verify argument` | `BaseConcept` | — | `test.assert.calls` |
| `DependencyCallAssertion` | concept | `verify call` | `BaseConcept` | `ITestScenarioAssertion`, `ScopeProvider` | `test.assert.calls` |
| `DependencyOperationCallAction` | concept | `call dependency operation` | `OperationCallAction` | — | `test.actions.base` |
| `DependencyStubContext` | concept | `dependency stub` | `BaseConcept` | `ITestScenarioContext`, `ScopeProvider` | `test.context.dependencies` |
| `DependencyStubValues` | concept | `stub values` | `BaseConcept` | — | `test.context.dependencies` |
| `EmptyContext` | concept | `empty context` | `BaseConcept` | `ITestScenarioContext` | `test.context.other` |
| `EmptySequenceExpression` | concept | `empty sequence` | `Expression` | — | `test.assert.util` |
| `EnabledCheckValue` | concept | `enabled` | `WidgetFeatureCheckValue` | `ICheckBoxCheckValue`, `ILabelCheckValue`, `ITextBoxCheckValue`, `IImageCheckValue`, `IListViewCheckValue`, `ITableViewCheckValue`, `ITableColumnCheckValue`, `ITreeViewCheckValue`, `ITreeColumnCheckValue`, `IRadioButtonCheckValue`, `IRadioButtonGroupCheckValue`, `IComboBoxCheckValue`, `IButtonCheckValue` | `test.assert._checkvalues` |
| `EnumSymbolExpression` | concept | `enum value` | `Expression` | `ScopeProvider` | `test.assert.util` |
| `ExpressionPattern` | concept | `{literal}` | `AbstractPattern` | — | `test.assert.field` |
| `FieldPattern` | concept | `{field}` | `AbstractPattern` | — | `test.assert.field` |
| `FillTextCommandAction` | concept | `fill text` | `ViewWidgetCommandAction` | — | `test.actions.base` |
| `GivenDescriptionWithContext` | concept | — | `TestDescriptionPart` | — | `test.description` |
| `IButtonCheckValue` | interface | — | `IWidgetCheckValue` | — | `test.assert.widgets.standard` |
| `ICheckBoxCheckValue` | interface | — | `IWidgetCheckValue` | — | `test.assert.widgets.checkbox` |
| `IComboBoxCheckValue` | interface | — | `IWidgetCheckValue` | — | `test.assert.widgets.choices` |
| `IDataTable` | interface | — | — | — | `test.context.datatable` |
| `IImageCheckValue` | interface | — | `IWidgetCheckValue` | — | `test.assert.widgets.image` |
| `ILabelCheckValue` | interface | — | `IWidgetCheckValue` | — | `test.assert.widgets.standard` |
| `IListViewCheckValue` | interface | — | `IWidgetCheckValue` | — | `test.assert.widgets.structures.listview` |
| `ImageCheck` | concept | `check image` | `ViewWidgetCheck` | `IDefinesImageSourceScope` | `test.assert.widgets.image` |
| `ImageSourceCheckValue` | concept | `image source` | `WidgetFeatureCheckValue` | `IImageCheckValue` | `test.assert._checkvalues` |
| `IProvideWidget` | interface | — | — | — | `test.assert` |
| `IRadioButtonCheckValue` | interface | — | `IWidgetCheckValue` | — | `test.assert.widgets.choices` |
| `IRadioButtonGroupCheckValue` | interface | — | `IWidgetCheckValue` | — | `test.assert.widgets.choices` |
| `ITableColumnCheckValue` | interface | — | `IWidgetCheckValue` | — | `test.assert.widgets.structures.column` |
| `ITableViewCheckValue` | interface | — | `IWidgetCheckValue` | — | `test.assert.widgets.structures.tableview` |
| `ITestScenarioAction` | interface | — | — | — | `test.actions.base` |
| `ITestScenarioAssertion` | interface | — | — | — | `test.assert` |
| `ITestScenarioContext` | interface | — | `INamedConcept`, `ISmartReferent` | — | `test.context` |
| `ITextBoxCheckValue` | interface | — | `IWidgetCheckValue` | — | `test.assert.widgets.standard` |
| `ITreeColumnCheckValue` | interface | — | `IWidgetCheckValue` | — | `test.assert.widgets.structures.column` |
| `ITreeViewCheckValue` | interface | — | `IWidgetCheckValue` | — | `test.assert.widgets.structures.treeview` |
| `IViewWidgetCheckComposite` | interface | — | — | — | `test.assert.util` |
| `IWidgetCheckValue` | interface | — | — | — | `test.assert._checkvalues` |
| `LabelCheck` | concept | `check label` | `ViewWidgetCheck` | — | `test.assert.widgets.standard` |
| `ListCheckRow` | concept | `row check` | `CheckRowBase` | — | `test.assert.widgets.structures.listview` |
| `ListPattern` | concept | `{list}` | `AbstractPattern` | — | `test.assert.field` |
| `ListViewCheck` | concept | `check list view` | `ViewWidgetCheck` | — | `test.assert.widgets.structures.listview` |
| `LoadCommandAction` | concept, deprecated | `load view` | `ViewWidgetCommandAction` | — | `test.actions.base` |
| `OperationCallAction` | concept, abstract | — | `BaseConcept` | `ITestScenarioAction`, `ScopeProvider` | `test.actions.base.base` |
| `ParameterizedCommandCallAction` | concept | `call command` | `OperationCallAction` | — | `test.actions.base` |
| `RadioButtonCheck` | concept | `check radio button` | `ViewWidgetCheck` | — | `test.assert.widgets.choices` |
| `RadioButtonGroupCheck` | concept | `check radio button group` | `ViewWidgetCheck` | `IViewWidgetCheckComposite`, `IProvideChoiceEntries` | `test.assert.widgets.choices` |
| `RecordPattern` | concept | `{record}` | `AbstractPattern` | `ScopeProvider` | `test.assert.field` |
| `RowBasedViewWidgetCommandAction` | concept | `row action` | `BaseConcept` | `ITestScenarioAction`, `IHasRowHandle`, `ScopeProvider` | `test.actions.base.base` |
| `ScenarioDataTable` | concept | `data table` | `BaseConcept` | `IDataTable` | `test.datadriven` |
| `ScenarioExamplePlaceholderAttribute` | concept | `scenario example value placeholder` | `PropertyAttribute` | — | `test.datadriven` |
| `SelectedEntryCheckValue` | concept | `selected choice` | `WidgetFeatureCheckValue` | `IComboBoxCheckValue`, `IRadioButtonGroupCheckValue` | `test.assert._checkvalues` |
| `SelectedRowCheckValue` | concept | `selected row` | `WidgetFeatureCheckValue` | `IHasRowHandle`, `IListViewCheckValue`, `ITableViewCheckValue`, `ITreeViewCheckValue` | `test.assert._checkvalues` |
| `SelectEntryCommandAction` | concept | `select entry` | `ViewWidgetCommandAction` | — | `test.actions.base` |
| `SelectRowCommandAction` | concept | `select row` | `ViewWidgetCommandAction` | `IHasRowHandle` | `test.actions.base` |
| `SequenceValuesExpression` | concept | `sequence values` | `Expression` | — | `test.assert.util` |
| `SimpleStringContext` | concept | `simple string context` | `BaseConcept` | `ITestScenarioContext` | `test.context.other` |
| `TableCheckRow` | concept | `row check` | `CheckRowBase` | `ITableRow` | `test.assert.widgets.structures.tableview` |
| `TableColumnCheck` | concept | `check table column` | `ViewWidgetCheck` | — | `test.assert.widgets.structures.column` |
| `TableViewCheck` | concept | `check table view` | `ViewWidgetCheck` | `IViewWidgetCheckComposite` | `test.assert.widgets.structures.tableview` |
| `TestDescriptionPart` | concept, abstract | — | `BaseConcept` | — | `test.description` |
| `TextBoxCheck` | concept | `check textbox` | `ViewWidgetCheck` | — | `test.assert.widgets.standard` |
| `TextCheckValue` | concept | `text` | `WidgetFeatureCheckValue` | `ILabelCheckValue`, `ITextBoxCheckValue`, `ICheckBoxCheckValue`, `IComboBoxCheckValue`, `IButtonCheckValue`, `ITableColumnCheckValue`, `ITreeColumnCheckValue`, `ISingleOrMultiLineStringSupport` | `test.assert._checkvalues` |
| `TextColorCheckValue` | concept | `text color` | `WidgetFeatureCheckValue` | `ILabelCheckValue` | `test.assert._checkvalues` |
| `ThenDescriptionWithAssert` | concept | — | `TestDescriptionPart` | — | `test.description` |
| `ToolTipCheckValue` | concept | `tooltip` | `WidgetFeatureCheckValue` | `ILabelCheckValue`, `ISingleOrMultiLineStringSupport` | `test.assert._checkvalues` |
| `TreeCheckRow` | concept | `row check` | `CheckRowBase` | `ITreeRow` | `test.assert.widgets.structures.treeview` |
| `TreeColumnCheck` | concept | `check tree column` | `ViewWidgetCheck` | — | `test.assert.widgets.structures.column` |
| `TreeViewCheck` | concept | `check tree view` | `ViewWidgetCheck` | `IViewWidgetCheckComposite` | `test.assert.widgets.structures.treeview` |
| `ViewModelFeatureTestSuite` | concept, rootable | `feature test suite` | `BaseConcept` | `IValidViMoIdentifier`, `ICustomizableTypeInfo`, `ILinkedViewModelTest`, `ScopeProvider`, `IHasTraceabilityLinks` | `test` |
| `ViewModelFieldAssertion` | concept | `field assertion` | `BaseConcept` | `ITestScenarioAssertion`, `ScopeProvider` | `test.assert.field` |
| `ViewModelTestScenario` | concept | `test scenario` | `BaseConcept` | `INamedConcept`, `IHasTraceabilityLinks` | `test` |
| `ViewWidgetAssertion` | concept | `assert` | `BaseConcept` | `ITestScenarioAssertion`, `IProvideWidget` | `test.assert` |
| `ViewWidgetCheck` | concept, abstract | — | `BaseConcept` | — | `test.assert` |
| `ViewWidgetCommandAction` | concept, abstract | — | `BaseConcept` | `ITestScenarioAction`, `ScopeProvider` | `test.actions.base.base` |
| `VisibilityCheckValue` | concept | `visibility` | `WidgetFeatureCheckValue` | `ICheckBoxCheckValue`, `ILabelCheckValue`, `ITextBoxCheckValue`, `IImageCheckValue`, `IListViewCheckValue`, `ITableViewCheckValue`, `ITableColumnCheckValue`, `ITreeViewCheckValue`, `ITreeColumnCheckValue`, `IRadioButtonCheckValue`, `IRadioButtonGroupCheckValue`, `IComboBoxCheckValue`, `IButtonCheckValue` | `test.assert._checkvalues` |
| `WhenDescriptionWithAction` | concept | — | `TestDescriptionPart` | — | `test.description` |
| `WidgetCellCheck` | concept | `cell check` | `BaseConcept` | `IProvideWidget` | `test.assert.widgets.structures` |
| `WidgetFeatureCheckValue` | concept, abstract | — | `BaseConcept` | `IWidgetCheckValue` | `test.assert._checkvalues` |
| `WidgetListRowsCheckValue` | concept | `widget rows` | `WidgetFeatureCheckValue` | `IListViewCheckValue` | `test.assert._checkvalues` |
| `WidgetTableRowsCheckValue` | concept | `widget rows` | `WidgetFeatureCheckValue` | `ITableViewCheckValue` | `test.assert._checkvalues` |
| `WidgetTreeRowsCheckValue` | concept | `hierarchic widget rows` | `WidgetFeatureCheckValue` | `ITreeViewCheckValue` | `test.assert._checkvalues` |
| `XmlElementContext` | concept | `xml element context` | `BaseConcept` | `ITestScenarioContext` | `test.context.xml` |
| `XmlFileContext` | concept | `xml file context` | `BaseConcept` | `ITestScenarioContext` | `test.context.xml` |

### `de.vimotest.viewmodel.testing` Enumerations

| Enum | Default | Members |
|---|---|---|
| `DataTableGenerationMode` | `MultiLineString` | `MultiLineString` (`multiLineString`), `XML` (`xml`), `JSON` (`json`) |

## `de.vimotest.widgetdsl` ([Full Reference](API-Reference-Widgets))

| Name | Kind | Alias | Extends | Implements | Package |
|---|---|---|---|---|---|
| `CommandDefinition` | concept, rootable | `command` | `BaseConcept` | `INamedConcept` | `commands` |
| `CommandDefinitionRef` | concept | `command ref` | `BaseConcept` | — | `commands` |
| `WidgetDefinition` | concept, rootable | `widget` | `BaseConcept` | `INamedConcept` | `widgets` |
| `WidgetFeatureDefinition` | concept, rootable | `feature` | `BaseConcept` | `INamedConcept` | `features` |
| `WidgetFeatureDefinitionRef` | concept | `feature ref` | `BaseConcept` | — | `features` |
| `WidgetSubComponentDefinition` | concept | `sub component` | `WidgetDefinition` | — | `widgets` |

## Standard Widget Catalog (`de.vimotest.widgetdsl.widgets`)

The catalog defines 10 top-level widgets. An asterisk marks a repeatable sub-component. [Catalog source](https://github.com/vimotest/mps-vimotest/blob/c7926dc25e3946191e1a0e2d11118ae0d7c55a93/languages/de.vimotest.widgetdsl.widgets/models/de.vimotest.widgetdsl.widgets.mps) · [Widget reference](API-Reference-Widgets)

| Widget | Short Name | Package | Features | Commands | Sub-components |
|---|---|---|---|---|---|
| `CheckBox` | `checkbox` | `widgets.checkbox` | `Checked` *(inherent)*, `Text`, `Visibility`, `Enabled` | `Check` | — |
| `Label` | `label` | `widgets.standard` | `Text` *(inherent)*, `Enabled`, `Visibility`, `ToolTip`, `TextColor` | — | — |
| `Image` | `image` | `widgets.image` | `ImageSource` *(inherent)*, `Enabled`, `Visibility` | — | — |
| `ListView` | `list view` | `widgets.structures` | `WidgetListRows` *(inherent)*, `SelectedRow`, `Visibility`, `Enabled` | `SelectRow` | — |
| `TreeView` | `tree view` | `widgets.structures` | `WidgetTreeRows` *(inherent)*, `SelectedRow`, `Visibility`, `Enabled` | `SelectRow` | `TreeColumn`[*] |
| `TableView` | `table view` | `widgets.structures` | `WidgetTableRows` *(inherent)*, `SelectedRow`, `Visibility`, `Enabled` | `SelectRow` | `TableColumn`[*] |
| `ComboBox` | `combobox` | `widgets.choices` | `ComboBoxEntries` *(inherent)*, `SelectedEntry` *(inherent)*, `Text`, `Visibility`, `Enabled` | `SelectEntry`, `FillText` | — |
| `TextBox` | `textbox` | `widgets.standard` | `Text` *(inherent)*, `Visibility`, `Enabled` | `FillText` | — |
| `Button` | `button` | `widgets.standard` | `Text`, `Enabled`, `Visibility` | `Click` | — |
| `RadioButtonGroup` | `radio button group` | `widgets.choices` | `SelectedEntry` *(inherent)*, `Visibility`, `Enabled` | `SelectEntry` | `RadioButton`[*] |
