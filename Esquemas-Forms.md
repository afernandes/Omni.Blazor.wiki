## Formulários

[Escolha de esquema](https://github.com/afernandes/Omni.Blazor/wiki/Configura%C3%A7%C3%A3o-tipada) · [Componentes](https://github.com/afernandes/Omni.Blazor/wiki/API-Forms)

- [DataFormCollectionEditorBuilder](#dataformcollectioneditorbuilder)
- [DataFormConventionBuilder](#dataformconventionbuilder)
- [DataFormDateEditorBuilder](#dataformdateeditorbuilder)
- [DataFormFieldBuilder](#dataformfieldbuilder)
- [DataFormGroupBuilder](#dataformgroupbuilder)
- [DataFormLayoutBuilder](#dataformlayoutbuilder)
- [DataFormLookupEditorBuilder](#dataformlookupeditorbuilder)
- [DataFormNumericEditorBuilder](#dataformnumericeditorbuilder)
- [DataFormPasswordEditorBuilder](#dataformpasswordeditorbuilder)
- [DataFormSchema](#dataformschema)
- [DataFormSchemaBuilder](#dataformschemabuilder)
- [DataFormSelectEditorBuilder](#dataformselecteditorbuilder)
- [DataFormTextAreaEditorBuilder](#dataformtextareaeditorbuilder)
- [DataFormTextEditorBuilder](#dataformtexteditorbuilder)
- [DataFormWizardSchema](#dataformwizardschema)
- [DataFormWizardSchemaBuilder](#dataformwizardschemabuilder)
- [DataFormWizardStepBuilder](#dataformwizardstepbuilder)

## DataFormCollectionEditorBuilder

<code>DataFormCollectionEditorBuilder&lt;TModel, TCollection, TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormCollectionModels.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFormCollectionEditorBuilder<TModel, TCollection, TItem> Bounds(int minimum, int maximum, string minimumError, string maximumError)
DataFormCollectionEditorBuilder<TModel, TCollection, TItem> CreateCollection(Func<TCollection> factory)
DataFormCollectionEditorBuilder<TModel, TCollection, TItem> CreateItem(Func<TItem> factory)
DataFormCollectionEditorBuilder<TModel, TCollection, TItem> Grid<TKey>(DataGridFormSchema<TItem, TKey> schema)
DataFormCollectionEditorBuilder<TModel, TCollection, TItem> ItemSchema(DataFormSchema<TItem> schema)
DataFormCollectionEditorBuilder<TModel, TCollection, TItem> Key(Func<TItem, object> selector)
DataFormCollectionEditorBuilder<TModel, TCollection, TItem> Removable(bool value)
DataFormCollectionEditorBuilder<TModel, TCollection, TItem> Reorderable(bool value)
DataFormCollectionEditorBuilder<TModel, TCollection, TItem> Templates(RenderFragment empty, RenderFragment<DataFormCollectionItemContext<TItem>> itemHeader)
DataFormCollectionEditorBuilder<TModel, TCollection, TItem> Texts(string add, string remove, string moveUp, string moveDown)
```

</details>


## DataFormConventionBuilder

<code>DataFormConventionBuilder&lt;TModel&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormSchemaComposition.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFormConventionBuilder<TModel> Disabled(bool value)
DataFormConventionBuilder<TModel> Hint(string value)
DataFormConventionBuilder<TModel> Label(Func<PropertyInfo, string> value)
DataFormConventionBuilder<TModel> Label(string value)
DataFormConventionBuilder<TModel> Order(int value)
DataFormConventionBuilder<TModel> Placeholder(string value)
DataFormConventionBuilder<TModel> ReadOnly(bool value)
DataFormConventionBuilder<TModel> Required(string error)
DataFormConventionBuilder<TModel> Span(int value)
DataFormConventionBuilder<TModel> Visible(bool value)
```

</details>


## DataFormDateEditorBuilder

<code>DataFormDateEditorBuilder</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFormDateEditorBuilder Clearable(bool value)
DataFormDateEditorBuilder DisableWeekends(bool value)
DataFormDateEditorBuilder Format(string value)
DataFormDateEditorBuilder Max(DateOnly value)
DataFormDateEditorBuilder Min(DateOnly value)
```

</details>


## DataFormFieldBuilder

<code>DataFormFieldBuilder&lt;TModel, TValue&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFormFieldBuilder<TModel, TValue> Auto()
DataFormFieldBuilder<TModel, TValue> CheckBox()
DataFormFieldBuilder<TModel, TValue> Class(string value)
DataFormFieldBuilder<TModel, TValue> Collection<TItem>(Action<DataFormCollectionEditorBuilder<TModel, TValue, TItem>> configure)
DataFormFieldBuilder<TModel, TValue> Date(Action<DataFormDateEditorBuilder> configure)
DataFormFieldBuilder<TModel, TValue> DateTime(Action<DataFormDateEditorBuilder> configure)
DataFormFieldBuilder<TModel, TValue> Disabled(bool value)
DataFormFieldBuilder<TModel, TValue> Email(Action<DataFormTextEditorBuilder> configure)
DataFormFieldBuilder<TModel, TValue> EnabledWhen(Func<TModel, bool> predicate)
DataFormFieldBuilder<TModel, TValue> Hint(string value)
DataFormFieldBuilder<TModel, TValue> HintRight(string value)
DataFormFieldBuilder<TModel, TValue> Label(string value)
DataFormFieldBuilder<TModel, TValue> Numeric(Action<DataFormNumericEditorBuilder> configure)
DataFormFieldBuilder<TModel, TValue> Order(int value)
DataFormFieldBuilder<TModel, TValue> Password(Action<DataFormPasswordEditorBuilder> configure)
DataFormFieldBuilder<TModel, TValue> Placeholder(string value)
DataFormFieldBuilder<TModel, TValue> ReadOnly(bool value)
DataFormFieldBuilder<TModel, TValue> ReadOnlyWhen(Func<TModel, bool> predicate)
DataFormFieldBuilder<TModel, TValue> Required(string error)
DataFormFieldBuilder<TModel, TValue> RequiredWhen(Func<TModel, bool> predicate, string error)
DataFormFieldBuilder<TModel, TValue> Select(Action<DataFormSelectEditorBuilder<TValue>> configure)
DataFormFieldBuilder<TModel, TValue> Select<TItem>(Func<TItem, TValue> valueSelector, Func<TItem, string> textSelector, Action<DataFormLookupEditorBuilder<TModel, TItem, TValue>> configure)
DataFormFieldBuilder<TModel, TValue> Span(Breakpoint breakpoint, int columns)
DataFormFieldBuilder<TModel, TValue> Span(int columns)
DataFormFieldBuilder<TModel, TValue> Style(string value)
DataFormFieldBuilder<TModel, TValue> Switch()
DataFormFieldBuilder<TModel, TValue> Telephone(Action<DataFormTextEditorBuilder> configure)
DataFormFieldBuilder<TModel, TValue> Template(RenderFragment<DataFormFieldContext<TModel, TValue>> content)
DataFormFieldBuilder<TModel, TValue> Text(Action<DataFormTextEditorBuilder> configure)
DataFormFieldBuilder<TModel, TValue> TextArea(Action<DataFormTextAreaEditorBuilder> configure)
DataFormFieldBuilder<TModel, TValue> Time(Action<DataFormDateEditorBuilder> configure)
DataFormFieldBuilder<TModel, TValue> Url(Action<DataFormTextEditorBuilder> configure)
DataFormFieldBuilder<TModel, TValue> Validate(Func<TValue, TModel, string> validator)
DataFormFieldBuilder<TModel, TValue> ValidateAsync(Func<TValue, TModel, CancellationToken, ValueTask<string>> validator)
DataFormFieldBuilder<TModel, TValue> Visible(bool value)
DataFormFieldBuilder<TModel, TValue> VisibleWhen(Func<TModel, bool> predicate)
```

</details>


## DataFormGroupBuilder

<code>DataFormGroupBuilder&lt;TModel&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFormGroupBuilder<TModel> Description(string value)
DataFormGroupBuilder<TModel> Field<TValue>(Expression<Func<TModel, TValue>> property, Action<DataFormFieldBuilder<TModel, TValue>> configure)
DataFormGroupBuilder<TModel> Group(string title, Action<DataFormGroupBuilder<TModel>> configure)
DataFormGroupBuilder<TModel> Id(string value)
DataFormGroupBuilder<TModel> Layout(Action<DataFormLayoutBuilder> configure)
DataFormGroupBuilder<TModel> Order(int value)
DataFormGroupBuilder<TModel> Visible(bool value)
DataFormGroupBuilder<TModel> VisibleWhen(Func<TModel, bool> predicate)
```

</details>


## DataFormLayoutBuilder

<code>DataFormLayoutBuilder</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormAdvancedModels.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFormLayoutBuilder ColumnGap(string value)
DataFormLayoutBuilder Columns(Breakpoint breakpoint, int value)
DataFormLayoutBuilder Columns(int value)
DataFormLayoutBuilder RowGap(string value)
```

</details>


## DataFormLookupEditorBuilder

<code>DataFormLookupEditorBuilder&lt;TModel, TItem, TValue&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormLookupModels.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFormLookupEditorBuilder<TModel, TItem, TValue> CacheEntries(int value)
DataFormLookupEditorBuilder<TModel, TItem, TValue> ClearValueOnDependencyChange(bool value)
DataFormLookupEditorBuilder<TModel, TItem, TValue> Clearable(bool value)
DataFormLookupEditorBuilder<TModel, TItem, TValue> DependsOn<TDependency>(Expression<Func<TModel, TDependency>> property)
DataFormLookupEditorBuilder<TModel, TItem, TValue> Items(IEnumerable<TItem> items, int maxItems)
DataFormLookupEditorBuilder<TModel, TItem, TValue> ItemsProvider(DataFormLookupProvider<TModel, TItem> provider, int pageSize, int maxItems)
DataFormLookupEditorBuilder<TModel, TItem, TValue> ResolveItem(DataFormLookupResolver<TModel, TItem, TValue> resolver)
DataFormLookupEditorBuilder<TModel, TItem, TValue> Templates(RenderFragment loading, RenderFragment empty, RenderFragment<OmniItemsProviderErrorContext> error)
DataFormLookupEditorBuilder<TModel, TItem, TValue> Texts(string empty, string loading, string loadError, string retry, string loadMore)
```

</details>


## DataFormNumericEditorBuilder

<code>DataFormNumericEditorBuilder</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFormNumericEditorBuilder Decimals(int value)
DataFormNumericEditorBuilder Max(decimal value)
DataFormNumericEditorBuilder Min(decimal value)
DataFormNumericEditorBuilder Prefix(string value)
DataFormNumericEditorBuilder Step(decimal value)
DataFormNumericEditorBuilder Suffix(string value)
```

</details>


## DataFormPasswordEditorBuilder

<code>DataFormPasswordEditorBuilder</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFormPasswordEditorBuilder Autocomplete(string value)
DataFormPasswordEditorBuilder MinLength(int value)
DataFormPasswordEditorBuilder ShowToggle(bool value)
```

</details>


## DataFormSchema

<code>DataFormSchema&lt;TModel&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
bool AutoGenerateFields
static DataFormSchemaBuilder<TModel> Builder()
int Count
static DataFormSchema<TModel> Create(Action<DataFormSchemaBuilder<TModel>> configure)
DataFormSchema<TModel> Extend(Action<DataFormSchemaBuilder<TModel>> configure)
IReadOnlyList<DataFormGroup<TModel>> Groups
DataFormLayout Layout
```

</details>


## DataFormSchemaBuilder

<code>DataFormSchemaBuilder&lt;TModel&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFormSchemaBuilder<TModel> Apply(IDataFormSchemaProfile<TModel> profile)
DataFormSchemaBuilder<TModel> AutoGenerateFields(bool enabled)
DataFormSchema<TModel> Build()
DataFormSchemaBuilder<TModel> ConventionFor<TValue>(Action<DataFormConventionBuilder<TModel>> configure)
DataFormSchemaBuilder<TModel> ConventionForAttribute<TAttribute>(Action<DataFormConventionBuilder<TModel>> configure)
DataFormSchemaBuilder()
DataFormSchemaBuilder<TModel> Field<TValue>(Expression<Func<TModel, TValue>> property, Action<DataFormFieldBuilder<TModel, TValue>> configure)
DataFormSchemaBuilder<TModel> Group(string title, Action<DataFormGroupBuilder<TModel>> configure)
DataFormSchemaBuilder<TModel> Include(DataFormSchema<TModel> schema)
DataFormSchemaBuilder<TModel> IncludeFragment(Action<DataFormSchemaBuilder<TModel>> fragment)
DataFormSchemaBuilder<TModel> Layout(Action<DataFormLayoutBuilder> configure)
DataFormSchemaBuilder<TModel> Override<TValue>(Expression<Func<TModel, TValue>> property, Action<DataFormFieldBuilder<TModel, TValue>> configure)
```

</details>


## DataFormSelectEditorBuilder

<code>DataFormSelectEditorBuilder&lt;TValue&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFormSelectEditorBuilder<TValue> Clearable(bool value)
DataFormSelectEditorBuilder<TValue> ItemsProvider(OmniItemsProvider<TValue> provider, int pageSize, int maxItems)
DataFormSelectEditorBuilder<TValue> Option(TValue value, string text)
DataFormSelectEditorBuilder<TValue> Options(IEnumerable<TValue> values, Func<TValue, string> textSelector)
```

</details>


## DataFormTextAreaEditorBuilder

<code>DataFormTextAreaEditorBuilder</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFormTextAreaEditorBuilder MaxLength(int value)
DataFormTextAreaEditorBuilder Rows(int value)
```

</details>


## DataFormTextEditorBuilder

<code>DataFormTextEditorBuilder</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFormTextEditorBuilder Autocomplete(string value)
DataFormTextEditorBuilder Clearable(bool value)
DataFormTextEditorBuilder MaxLength(int value)
DataFormTextEditorBuilder MinLength(int value)
```

</details>


## DataFormWizardSchema

<code>DataFormWizardSchema&lt;TModel&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormWizardModels.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
static DataFormWizardSchemaBuilder<TModel> Builder()
static DataFormWizardSchema<TModel> Create(Action<DataFormWizardSchemaBuilder<TModel>> configure)
IReadOnlyList<DataFormWizardStep<TModel>> Steps
```

</details>


## DataFormWizardSchemaBuilder

<code>DataFormWizardSchemaBuilder&lt;TModel&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormWizardModels.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFormWizardSchema<TModel> Build()
DataFormWizardSchemaBuilder()
DataFormWizardSchemaBuilder<TModel> Step(string id, string title, DataFormSchema<TModel> schema, Action<DataFormWizardStepBuilder<TModel>> configure)
```

</details>


## DataFormWizardStepBuilder

<code>DataFormWizardStepBuilder&lt;TModel&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFormWizardModels.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFormWizardStepBuilder<TModel> CanEnter(Func<TModel, bool> predicate)
DataFormWizardStepBuilder<TModel> Description(string value)
DataFormWizardStepBuilder<TModel> Icon(string value)
DataFormWizardStepBuilder<TModel> ValidateAsync(Func<TModel, CancellationToken, ValueTask<IReadOnlyList<string>>> validator)
DataFormWizardStepBuilder<TModel> VisibleWhen(Func<TModel, bool> predicate)
```

</details>
