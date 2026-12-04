## Dados e edição

[Escolha de esquema](https://github.com/afernandes/Omni.Blazor/wiki/Configura%C3%A7%C3%A3o-tipada) · [Componentes](https://github.com/afernandes/Omni.Blazor/wiki/API-Data)

- [DataFilterField](#datafilterfield)
- [DataFilterFieldBuilder](#datafilterfieldbuilder)
- [DataFilterGroupBuilder](#datafiltergroupbuilder)
- [DataFilterQuery](#datafilterquery)
- [DataFilterQueryGroup](#datafilterquerygroup)
- [DataFilterQueryRule](#datafilterqueryrule)
- [DataFilterSchema](#datafilterschema)
- [DataFilterSchemaBuilder](#datafilterschemabuilder)
- [DataFilterValue](#datafiltervalue)
- [DataFilterValueKind](#datafiltervaluekind)
- [DataGridColumnBuilder](#datagridcolumnbuilder)
- [DataGridColumnDefinition](#datagridcolumndefinition)
- [DataGridFormActionBuilder](#datagridformactionbuilder)
- [DataGridFormActionsColumnBuilder](#datagridformactionscolumnbuilder)
- [DataGridFormBulkActionBuilder](#datagridformbulkactionbuilder)
- [DataGridFormBulkActionsBuilder](#datagridformbulkactionsbuilder)
- [DataGridFormColumnBuilder](#datagridformcolumnbuilder)
- [DataGridFormCreateBuilder](#datagridformcreatebuilder)
- [DataGridFormDeleteBuilder](#datagridformdeletebuilder)
- [DataGridFormEditBuilder](#datagridformeditbuilder)
- [DataGridFormGridBuilder](#datagridformgridbuilder)
- [DataGridFormMutationResult](#datagridformmutationresult)
- [DataGridFormMutationStatus](#datagridformmutationstatus)
- [DataGridFormSchema](#datagridformschema)
- [DataGridFormSchemaBuilder](#datagridformschemabuilder)
- [DataGridHierarchyBuilder](#datagridhierarchybuilder)
- [DataGridHierarchySchema](#datagridhierarchyschema)
- [DataGridSchema](#datagridschema)
- [DataGridSchemaBuilder](#datagridschemabuilder)
- [DataImportColumnBuilder](#dataimportcolumnbuilder)
- [DataImportSchema](#dataimportschema)
- [DataImportSchemaBuilder](#dataimportschemabuilder)
- [DelegateDataGridFormProvider](#delegatedatagridformprovider)
- [DiagramNodeBuilder](#diagramnodebuilder)
- [DiagramSchema](#diagramschema)
- [DiagramSchemaBuilder](#diagramschemabuilder)
- [GanttDependencySchema](#ganttdependencyschema)
- [GanttMarkerSchema](#ganttmarkerschema)
- [GanttSchema](#ganttschema)
- [GanttSchemaBuilder](#ganttschemabuilder)
- [IDataGridFormProvider](#idatagridformprovider)
- [KanbanCardBuilder](#kanbancardbuilder)
- [KanbanCardSchema](#kanbancardschema)
- [KanbanColumnBuilder](#kanbancolumnbuilder)
- [KanbanColumnSchema](#kanbancolumnschema)
- [KanbanQuickFilterSchema](#kanbanquickfilterschema)
- [KanbanSchema](#kanbanschema)
- [KanbanSchemaBuilder](#kanbanschemabuilder)
- [KanbanSwimlaneSchema](#kanbanswimlaneschema)
- [SchedulerSchema](#schedulerschema)
- [SchedulerSchemaBuilder](#schedulerschemabuilder)

## DataFilterField

<code>DataFilterField&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFilterSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
bool AllowsNull
string Id
string MemberPath
IReadOnlyList<FilterOperator> Operators
Func<object, string> OptionText
IReadOnlyList<object> Options
string Title
ColumnFilterType Type
Type ValueType
```

</details>


## DataFilterFieldBuilder

<code>DataFilterFieldBuilder&lt;TItem, TValue&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFilterSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFilterFieldBuilder<TItem, TValue> Id(string value)
DataFilterFieldBuilder<TItem, TValue> Operators(FilterOperator[] values)
DataFilterFieldBuilder<TItem, TValue> Select(IEnumerable<TValue> values, Func<TValue, string> textSelector)
DataFilterFieldBuilder<TItem, TValue> Title(string value)
DataFilterFieldBuilder<TItem, TValue> Type(ColumnFilterType value)
DataFilterFieldBuilder<TItem, TValue> ValueCodec(Func<TValue, string> serialize, Func<string, TValue> deserialize)
```

</details>


## DataFilterGroupBuilder

<code>DataFilterGroupBuilder&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFilterQuery.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFilterGroupBuilder<TItem> Between<TValue>(Expression<Func<TItem, TValue>> field, TValue lower, TValue upper, bool negate)
DataFilterGroupBuilder<TItem> Condition<TValue>(Expression<Func<TItem, TValue>> field, FilterOperator operator)
DataFilterGroupBuilder<TItem> Condition<TValue>(Expression<Func<TItem, TValue>> field, FilterOperator operator, TValue value)
DataFilterGroupBuilder<TItem> Group(FilterLogic logic, Action<DataFilterGroupBuilder<TItem>> configure)
```

</details>


## DataFilterQuery

<code>DataFilterQuery&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFilterQuery.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
IEnumerable<TItem> Apply(IEnumerable<TItem> source, DataFilterSchema<TItem> schema)
IQueryable<TItem> Apply(IQueryable<TItem> source, DataFilterSchema<TItem> schema)
Func<TItem, bool> Compile(DataFilterSchema<TItem> schema)
static DataFilterQuery<TItem> Deserialize(string json, DataFilterSchema<TItem> schema)
DataFilterQueryGroup Root
string Serialize()
Expression<Func<TItem, bool>> ToExpression(DataFilterSchema<TItem> schema)
static bool TryDeserialize(string json, DataFilterSchema<TItem> schema, DataFilterQuery`1& query, String& error)
Void Validate(DataFilterSchema<TItem> schema)
int Version
```

</details>


## DataFilterQueryGroup

<code>DataFilterQueryGroup</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFilterQuery.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFilterQueryGroup(FilterLogic logic, IReadOnlyList<DataFilterQueryRule> rules)
FilterLogic Logic
IReadOnlyList<DataFilterQueryRule> Rules
```

</details>


## DataFilterQueryRule

<code>DataFilterQueryRule</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFilterQuery.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFilterQueryRule(string field, FilterOperator operator, DataFilterValue value, DataFilterValue upperValue, DataFilterQueryGroup group)
string Field
DataFilterQueryGroup Group
bool IsGroup
FilterOperator Operator
DataFilterValue UpperValue
DataFilterValue Value
```

</details>


## DataFilterSchema

<code>DataFilterSchema&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFilterSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
static DataFilterSchemaBuilder<TItem> Builder()
static DataFilterSchema<TItem> Create(Action<DataFilterSchemaBuilder<TItem>> configure)
DataFilterSchema<TItem> Extend(Action<DataFilterSchemaBuilder<TItem>> configure)
IReadOnlyList<DataFilterField<TItem>> Fields
int MaximumDepth
int MaximumRules
DataFilterQuery<TItem> Query(Action<DataFilterGroupBuilder<TItem>> configure, FilterLogic logic)
bool TryGetField(string id, DataFilterField`1& field)
```

</details>


## DataFilterSchemaBuilder

<code>DataFilterSchemaBuilder&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFilterSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataFilterSchema<TItem> Build()
DataFilterSchemaBuilder<TItem> ClearFields()
DataFilterSchemaBuilder()
DataFilterSchemaBuilder<TItem> Field<TValue>(Expression<Func<TItem, TValue>> selector, Action<DataFilterFieldBuilder<TItem, TValue>> configure)
DataFilterSchemaBuilder<TItem> Include(DataFilterSchema<TItem> schema)
DataFilterSchemaBuilder<TItem> Limits(int maximumDepth, int maximumRules)
DataFilterSchemaBuilder<TItem> OverrideField<TValue>(Expression<Func<TItem, TValue>> selector, Action<DataFilterFieldBuilder<TItem, TValue>> configure)
```

</details>


## DataFilterValue

<code>DataFilterValue</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFilterQuery.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
static DataFilterValue Custom(string text)
DataFilterValue(DataFilterValueKind kind, string text)
static DataFilterValue From(object value)
DataFilterValueKind Kind
DataFilterValue Null
string Text
```

</details>


## DataFilterValueKind

<code>DataFilterValueKind</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataFilterQuery.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
Boolean
Custom
DateOnly
DateTime
DateTimeOffset
Decimal
Double
Enum
Guid
Null
SignedInteger
String
TimeOnly
UnsignedInteger
```

</details>


## DataGridColumnBuilder

<code>DataGridColumnBuilder&lt;TItem, TValue&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataGridColumnBuilder<TItem, TValue> Aggregate(AggregateFunction function, Func<TItem, decimal> selector, Func<object, string> format)
DataGridColumnBuilder<TItem, TValue> EditTemplate(RenderFragment<TItem> template)
DataGridColumnBuilder<TItem, TValue> FilterOptions(IEnumerable<TValue> options)
DataGridColumnBuilder<TItem, TValue> Filterable(bool enabled, ColumnFilterType type, FilterOperator[] operators)
DataGridColumnBuilder<TItem, TValue> Format(string format, IFormatProvider provider)
DataGridColumnBuilder<TItem, TValue> Frozen(FrozenPosition position)
DataGridColumnBuilder<TItem, TValue> Groupable(bool enabled, DateGroupInterval[] hierarchy)
DataGridColumnBuilder<TItem, TValue> HierarchyAnchor(bool enabled)
DataGridColumnBuilder<TItem, TValue> Resizable(bool enabled)
DataGridColumnBuilder<TItem, TValue> Sortable(bool enabled)
DataGridColumnBuilder<TItem, TValue> Template(RenderFragment<TItem> template)
DataGridColumnBuilder<TItem, TValue> Text(Func<TItem, string> selector)
DataGridColumnBuilder<TItem, TValue> Title(string value)
DataGridColumnBuilder<TItem, TValue> Visibility(bool visible, bool canHide)
DataGridColumnBuilder<TItem, TValue> Width(string value)
```

</details>


## DataGridColumnDefinition

<code>DataGridColumnDefinition&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
AggregateFunction Aggregate
Func<object, string> AggregateFormat
Func<TItem, decimal> AggregateProperty
bool CanHide
RenderFragment<TItem> EditTemplate
IReadOnlyList<FilterOperator> FilterOperators
IReadOnlyList<object> FilterSelectOptions
ColumnFilterType FilterType
bool Filterable
FrozenPosition Frozen
IReadOnlyList<DateGroupInterval> GroupHierarchy
bool Groupable
bool IsHierarchyAnchor
Func<TItem, object> Property
string PropertyName
bool Resizable
bool Sortable
RenderFragment<TItem> Template
Func<TItem, string> TextSelector
string Title
bool Visible
string Width
```

</details>


## DataGridFormActionBuilder

<code>DataGridFormActionBuilder&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataGridFormActionBuilder<TItem> Auto()
DataGridFormActionBuilder<TItem> Confirm(Func<TItem, string> message)
DataGridFormActionBuilder<TItem> DisabledWhen(Func<TItem, bool> predicate)
DataGridFormActionBuilder<TItem> Display(string text, string icon)
DataGridFormActionBuilder<TItem> Id(string value)
DataGridFormActionBuilder<TItem> InMenu(bool enabled)
DataGridFormActionBuilder<TItem> KeepInline()
DataGridFormActionBuilder<TItem> MenuMetadata(string group, string shortcut, string description)
DataGridFormActionBuilder<TItem> Order(int value)
DataGridFormActionBuilder<TItem> Placement(DataGridFormActionPlacement value)
DataGridFormActionBuilder<TItem> Priority(int value)
DataGridFormActionBuilder<TItem> RequiresPolicy(string policy, DataGridFormUnauthorizedBehavior unauthorizedBehavior)
DataGridFormActionBuilder<TItem> Variant(ButtonVariant value)
DataGridFormActionBuilder<TItem> VisibleWhen(Func<TItem, bool> predicate)
```

</details>


## DataGridFormActionsColumnBuilder

<code>DataGridFormActionsColumnBuilder</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataGridFormActionsColumnBuilder Frozen(FrozenPosition position)
DataGridFormActionsColumnBuilder FrozenLeft()
DataGridFormActionsColumnBuilder FrozenRight()
DataGridFormActionsColumnBuilder Menu(string text, string icon, string ariaLabel)
DataGridFormActionsColumnBuilder Overflow(DataGridFormActionOverflow value, int maximumInlineActions)
DataGridFormActionsColumnBuilder ReorderActions(DataGridFormActionPlacement placement)
DataGridFormActionsColumnBuilder Resizable(bool enabled)
DataGridFormActionsColumnBuilder Width(string value)
```

</details>


## DataGridFormBulkActionBuilder

<code>DataGridFormBulkActionBuilder&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataGridFormBulkActionBuilder<TItem> Auto()
DataGridFormBulkActionBuilder<TItem> Confirm(Func<IReadOnlyList<TItem>, string> message)
DataGridFormBulkActionBuilder<TItem> DisabledWhen(Func<IReadOnlyList<TItem>, bool> predicate)
DataGridFormBulkActionBuilder<TItem> Display(string text, string icon)
DataGridFormBulkActionBuilder<TItem> Id(string value)
DataGridFormBulkActionBuilder<TItem> InMenu(bool enabled)
DataGridFormBulkActionBuilder<TItem> KeepInline()
DataGridFormBulkActionBuilder<TItem> MenuMetadata(string group, string shortcut, string description)
DataGridFormBulkActionBuilder<TItem> Order(int value)
DataGridFormBulkActionBuilder<TItem> Placement(DataGridFormActionPlacement value)
DataGridFormBulkActionBuilder<TItem> Priority(int value)
DataGridFormBulkActionBuilder<TItem> RequiresPolicy(string policy, DataGridFormUnauthorizedBehavior unauthorizedBehavior)
DataGridFormBulkActionBuilder<TItem> Variant(ButtonVariant value)
DataGridFormBulkActionBuilder<TItem> VisibleWhen(Func<IReadOnlyList<TItem>, bool> predicate)
```

</details>


## DataGridFormBulkActionsBuilder

<code>DataGridFormBulkActionsBuilder</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataGridFormBulkActionsBuilder Menu(string text, string icon, string ariaLabel)
DataGridFormBulkActionsBuilder Overflow(DataGridFormActionOverflow value, int maximumInlineActions)
```

</details>


## DataGridFormColumnBuilder

<code>DataGridFormColumnBuilder&lt;TItem, TValue&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataGridFormColumnBuilder<TItem, TValue> Filterable(bool value, ColumnFilterType type)
DataGridFormColumnBuilder<TItem, TValue> Groupable(bool value)
DataGridFormColumnBuilder<TItem, TValue> Resizable(bool value)
DataGridFormColumnBuilder<TItem, TValue> Sortable(bool value)
DataGridFormColumnBuilder<TItem, TValue> Template(RenderFragment<TItem> template)
DataGridFormColumnBuilder<TItem, TValue> Text(Func<TItem, string> selector)
DataGridFormColumnBuilder<TItem, TValue> Title(string value)
DataGridFormColumnBuilder<TItem, TValue> Visibility(bool visible, bool canHide)
DataGridFormColumnBuilder<TItem, TValue> Width(string value)
```

</details>


## DataGridFormCreateBuilder

<code>DataGridFormCreateBuilder&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataGridFormCreateBuilder<TItem> Button(string text, string icon)
DataGridFormCreateBuilder<TItem> DisabledWhen(Func<bool> policy)
DataGridFormCreateBuilder<TItem> Factory(Func<TItem> factory)
DataGridFormCreateBuilder<TItem> Presentation(DataGridFormPresentation value, string width)
DataGridFormCreateBuilder<TItem> RequiresPolicy(string policy, DataGridFormUnauthorizedBehavior unauthorizedBehavior)
DataGridFormCreateBuilder<TItem> Title(string value)
DataGridFormCreateBuilder<TItem> VisibleWhen(Func<bool> policy)
```

</details>


## DataGridFormDeleteBuilder

<code>DataGridFormDeleteBuilder&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataGridFormDeleteBuilder<TItem> Auto()
DataGridFormDeleteBuilder<TItem> Button(string text, string icon)
DataGridFormDeleteBuilder<TItem> Confirm(Func<TItem, string> message, Func<TItem, string> title)
DataGridFormDeleteBuilder<TItem> DisabledWhen(Func<TItem, bool> policy)
DataGridFormDeleteBuilder<TItem> InMenu(bool enabled)
DataGridFormDeleteBuilder<TItem> KeepInline()
DataGridFormDeleteBuilder<TItem> MenuMetadata(string group, string shortcut, string description)
DataGridFormDeleteBuilder<TItem> Placement(DataGridFormActionPlacement value)
DataGridFormDeleteBuilder<TItem> Priority(int value)
DataGridFormDeleteBuilder<TItem> RequiresPolicy(string policy, DataGridFormUnauthorizedBehavior unauthorizedBehavior)
DataGridFormDeleteBuilder<TItem> Texts(string confirm, string cancel)
DataGridFormDeleteBuilder<TItem> VisibleWhen(Func<TItem, bool> policy)
```

</details>


## DataGridFormEditBuilder

<code>DataGridFormEditBuilder&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataGridFormEditBuilder<TItem> Auto()
DataGridFormEditBuilder<TItem> Button(string text, string icon)
DataGridFormEditBuilder<TItem> Clone(Func<TItem, TItem> factory)
DataGridFormEditBuilder<TItem> DisabledWhen(Func<TItem, bool> policy)
DataGridFormEditBuilder<TItem> InMenu(bool enabled)
DataGridFormEditBuilder<TItem> KeepInline()
DataGridFormEditBuilder<TItem> MenuMetadata(string group, string shortcut, string description)
DataGridFormEditBuilder<TItem> Placement(DataGridFormActionPlacement value)
DataGridFormEditBuilder<TItem> Presentation(DataGridFormPresentation value, string width)
DataGridFormEditBuilder<TItem> Priority(int value)
DataGridFormEditBuilder<TItem> RequiresPolicy(string policy, DataGridFormUnauthorizedBehavior unauthorizedBehavior)
DataGridFormEditBuilder<TItem> Title(Func<TItem, string> selector)
DataGridFormEditBuilder<TItem> VisibleWhen(Func<TItem, bool> policy)
```

</details>


## DataGridFormGridBuilder

<code>DataGridFormGridBuilder&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataGridFormGridBuilder<TItem> AllowColumnFilter(bool enabled)
DataGridFormGridBuilder<TItem> AllowColumnResize(bool enabled)
DataGridFormGridBuilder<TItem> AllowColumnVisibility(bool enabled)
DataGridFormGridBuilder<TItem> AllowExport(bool enabled)
DataGridFormGridBuilder<TItem> AllowGrouping(bool enabled)
DataGridFormGridBuilder<TItem> AllowPaging(bool enabled, int pageSize)
DataGridFormGridBuilder<TItem> AllowSearch(bool enabled)
DataGridFormGridBuilder<TItem> AllowSorting(bool enabled)
DataGridFormGridBuilder<TItem> AutoColumnsFromForm(bool enabled)
DataGridFormGridBuilder<TItem> Column<TValue>(Expression<Func<TItem, TValue>> property, Action<DataGridFormColumnBuilder<TItem, TValue>> configure)
DataGridFormGridBuilder<TItem> Texts(string searchPlaceholder, string empty)
DataGridFormGridBuilder<TItem> Virtualize(string height, float rowHeight)
```

</details>


## DataGridFormMutationResult

<code>DataGridFormMutationResult&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridFormModels.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
static DataGridFormMutationResult<TItem> Conflict(TItem currentItem, string message)
TItem CurrentItem
static DataGridFormMutationResult<TItem> Deleted()
IReadOnlyList<string> Errors
Exception Exception
static DataGridFormMutationResult<TItem> Failure(string message, Exception exception)
static DataGridFormMutationResult<TItem> Forbidden(string message)
TItem Item
string Message
static DataGridFormMutationResult<TItem> NotFound(string message)
DataGridFormMutationStatus Status
bool Succeeded
static DataGridFormMutationResult<TItem> Success(TItem item)
static DataGridFormMutationResult<TItem> ValidationFailed(IEnumerable<string> errors, string message)
```

</details>


## DataGridFormMutationStatus

<code>DataGridFormMutationStatus</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridFormModels.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
Conflict
Failure
Forbidden
NotFound
RefreshFailed
Success
ValidationFailed
```

</details>


## DataGridFormSchema

<code>DataGridFormSchema&lt;TItem, TKey&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
IReadOnlyList<DataGridFormAction<TItem, TKey>> Actions
DataGridFormActionsColumnOptions ActionsColumn
static DataGridFormSchemaBuilder<TItem, TKey> Builder()
IReadOnlyList<DataGridFormBulkAction<TItem, TKey>> BulkActions
DataGridFormBulkActionsOptions BulkActionsBar
static DataGridFormSchema<TItem, TKey> Create(Action<DataGridFormSchemaBuilder<TItem, TKey>> configure)
DataGridFormCreateOptions<TItem> CreateOptions
DataGridFormDeleteOptions<TItem> DeleteOptions
DataGridFormEditOptions<TItem> EditOptions
DataGridFormSchema<TItem, TKey> Extend(Action<DataGridFormSchemaBuilder<TItem, TKey>> configure)
DataFormSchema<TItem> FormSchema
DataGridFormGridOptions<TItem> Grid
Func<TItem, TKey> KeySelector
```

</details>


## DataGridFormSchemaBuilder

<code>DataGridFormSchemaBuilder&lt;TItem, TKey&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridFormSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataGridFormSchemaBuilder<TItem, TKey> Action(string text, string icon, Func<DataGridFormActionContext<TItem, TKey>, CancellationToken, ValueTask> execute, Action<DataGridFormActionBuilder<TItem>> configure)
DataGridFormSchemaBuilder<TItem, TKey> ActionsColumn(Action<DataGridFormActionsColumnBuilder> configure)
DataGridFormSchema<TItem, TKey> Build()
DataGridFormSchemaBuilder<TItem, TKey> BulkAction(string text, string icon, Func<DataGridFormBulkActionContext<TItem, TKey>, CancellationToken, ValueTask> execute, Action<DataGridFormBulkActionBuilder<TItem>> configure)
DataGridFormSchemaBuilder<TItem, TKey> BulkActions(Action<DataGridFormBulkActionsBuilder> configure)
DataGridFormSchemaBuilder<TItem, TKey> Create(Action<DataGridFormCreateBuilder<TItem>> configure)
DataGridFormSchemaBuilder()
DataGridFormSchemaBuilder<TItem, TKey> Delete(Action<DataGridFormDeleteBuilder<TItem>> configure)
DataGridFormSchemaBuilder<TItem, TKey> Edit(Action<DataGridFormEditBuilder<TItem>> configure)
DataGridFormSchemaBuilder<TItem, TKey> Form(DataFormSchema<TItem> schema)
DataGridFormSchemaBuilder<TItem, TKey> Grid(Action<DataGridFormGridBuilder<TItem>> configure)
DataGridFormSchemaBuilder<TItem, TKey> Grid(DataGridSchema<TItem> schema)
DataGridFormSchemaBuilder<TItem, TKey> Include(DataGridFormSchema<TItem, TKey> schema)
DataGridFormSchemaBuilder<TItem, TKey> Key(Expression<Func<TItem, TKey>> selector)
DataGridFormSchemaBuilder<TItem, TKey> RemoveAction(string id)
DataGridFormSchemaBuilder<TItem, TKey> RemoveBulkAction(string id)
```

</details>


## DataGridHierarchyBuilder

<code>DataGridHierarchyBuilder&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataGridHierarchyBuilder<TItem> HasChildren(Func<TItem, bool> predicate)
DataGridHierarchyBuilder<TItem> Indent(int pixels)
DataGridHierarchyBuilder<TItem> InitiallyExpanded(Func<TItem, bool> predicate)
DataGridHierarchyBuilder<TItem> Limits(int maximumDepth, int maximumVisibleRows, int maximumChildrenPerNode, int maximumCachedNodes, int maximumCachedItems, int maximumConcurrentLoads)
```

</details>


## DataGridHierarchySchema

<code>DataGridHierarchySchema&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataGridHierarchySchema<TItem> <Clone>$()
Func<TItem, IEnumerable<TItem>> Children
HierarchyChildrenProvider<TItem> ChildrenProvider
DataGridHierarchySchema(Func<TItem, IEnumerable<TItem>> Children, Func<TItem, bool> HasChildren, HierarchyChildrenProvider<TItem> ChildrenProvider, Func<TItem, bool> InitiallyExpanded, int IndentSize, int MaxChildrenPerNode, int MaxCachedNodes, int MaxCachedItems, int MaxVisibleRows, int MaxDepth, int MaxConcurrentLoads)
Void Deconstruct(Func`2& Children, Func`2& HasChildren, HierarchyChildrenProvider`1& ChildrenProvider, Func`2& InitiallyExpanded, Int32& IndentSize, Int32& MaxChildrenPerNode, Int32& MaxCachedNodes, Int32& MaxCachedItems, Int32& MaxVisibleRows, Int32& MaxDepth, Int32& MaxConcurrentLoads)
bool Equals(DataGridHierarchySchema<TItem> other)
bool Equals(object obj)
int GetHashCode()
Func<TItem, bool> HasChildren
int IndentSize
Func<TItem, bool> InitiallyExpanded
int MaxCachedItems
int MaxCachedNodes
int MaxChildrenPerNode
int MaxConcurrentLoads
int MaxDepth
int MaxVisibleRows
string ToString()
```

</details>


## DataGridSchema

<code>DataGridSchema&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
bool AllowColumnFilter
bool AllowColumnResize
bool AllowColumnVisibility
bool AllowExport
bool AllowGrouping
bool AllowKeyboardNavigation
bool AllowMultiSelection
bool AllowPaging
bool AllowSearch
bool AllowSorting
static DataGridSchemaBuilder<TItem> Builder()
IReadOnlyList<DataGridColumnDefinition<TItem>> Columns
static DataGridSchema<TItem> Create(Action<DataGridSchemaBuilder<TItem>> configure)
string EmptyText
DataGridSchema<TItem> Extend(Action<DataGridSchemaBuilder<TItem>> configure)
string Height
DataGridHierarchySchema<TItem> Hierarchy
Func<TItem, object> KeySelector
int OverscanCount
int PageSize
float RowHeight
string SearchPlaceholder
bool SelectionFollowsFocus
bool Virtualize
```

</details>


## DataGridSchemaBuilder

<code>DataGridSchemaBuilder&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataGridSchema<TItem> Build()
DataGridSchemaBuilder<TItem> ClearColumns()
DataGridSchemaBuilder<TItem> ClearHierarchy()
DataGridSchemaBuilder<TItem> Column<TValue>(Expression<Func<TItem, TValue>> property, Action<DataGridColumnBuilder<TItem, TValue>> configure)
DataGridSchemaBuilder<TItem> ColumnFilter(bool enabled)
DataGridSchemaBuilder<TItem> ColumnResize(bool enabled)
DataGridSchemaBuilder<TItem> ColumnVisibility(bool enabled)
DataGridSchemaBuilder()
DataGridSchemaBuilder<TItem> EmptyText(string text)
DataGridSchemaBuilder<TItem> Export(bool enabled)
DataGridSchemaBuilder<TItem> Grouping(bool enabled)
DataGridSchemaBuilder<TItem> Hierarchy<TKey>(Expression<Func<TItem, TKey>> key, Func<TItem, IEnumerable<TItem>> children, Action<DataGridHierarchyBuilder<TItem>> configure)
DataGridSchemaBuilder<TItem> Include(DataGridSchema<TItem> schema)
DataGridSchemaBuilder<TItem> Key<TKey>(Expression<Func<TItem, TKey>> selector)
DataGridSchemaBuilder<TItem> KeyboardNavigation(bool enabled, bool selectionFollowsFocus)
DataGridSchemaBuilder<TItem> LazyHierarchy<TKey>(Expression<Func<TItem, TKey>> key, HierarchyChildrenProvider<TItem> provider, Action<DataGridHierarchyBuilder<TItem>> configure)
DataGridSchemaBuilder<TItem> MultiSelection(bool enabled)
DataGridSchemaBuilder<TItem> OverrideColumn<TValue>(Expression<Func<TItem, TValue>> property, Action<DataGridColumnBuilder<TItem, TValue>> configure)
DataGridSchemaBuilder<TItem> Paging(int pageSize, bool enabled)
DataGridSchemaBuilder<TItem> Search(bool enabled, string placeholder)
DataGridSchemaBuilder<TItem> Sorting(bool enabled)
DataGridSchemaBuilder<TItem> Virtualization(string height, float rowHeight, int overscanCount)
```

</details>


## DataImportColumnBuilder

<code>DataImportColumnBuilder&lt;TItem, TValue&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataImportModels.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataImportColumnBuilder<TItem, TValue> Aliases(string[] values)
DataImportColumnBuilder<TItem, TValue> Header(string value)
DataImportColumnBuilder<TItem, TValue> Parse(DataImportTryParser<TValue> parser)
DataImportColumnBuilder<TItem, TValue> Required(string error)
DataImportColumnBuilder<TItem, TValue> Validate(Func<TValue, string> validator)
```

</details>


## DataImportSchema

<code>DataImportSchema&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataImportModels.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
static DataImportSchemaBuilder<TItem> Builder()
int Count
static DataImportSchema<TItem> Create(Action<DataImportSchemaBuilder<TItem>> configure)
char Delimiter
bool HasHeader
```

</details>


## DataImportSchemaBuilder

<code>DataImportSchemaBuilder&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataImportModels.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DataImportSchema<TItem> Build()
DataImportSchemaBuilder<TItem> Column<TValue>(Expression<Func<TItem, TValue>> property, Action<DataImportColumnBuilder<TItem, TValue>> configure)
DataImportSchemaBuilder()
DataImportSchemaBuilder<TItem> Delimiter(char delimiter)
DataImportSchemaBuilder<TItem> Factory(Func<TItem> factory)
DataImportSchemaBuilder<TItem> HasHeader(bool value)
```

</details>


## DelegateDataGridFormProvider

<code>DelegateDataGridFormProvider&lt;TItem, TKey&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridFormModels.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
ValueTask<DataGridFormMutationResult<TItem>> CreateAsync(TItem item, CancellationToken cancellationToken)
DelegateDataGridFormProvider(GridDataProvider<TItem> load, Func<TItem, CancellationToken, ValueTask<DataGridFormMutationResult<TItem>>> create, Func<TKey, TItem, CancellationToken, ValueTask<DataGridFormMutationResult<TItem>>> update, Func<TKey, CancellationToken, ValueTask<DataGridFormMutationResult<TItem>>> delete)
DelegateDataGridFormProvider(GridDataProvider<TItem> load, Func<TItem, CancellationToken, ValueTask<TItem>> create, Func<TKey, TItem, CancellationToken, ValueTask<TItem>> update, Func<TKey, CancellationToken, ValueTask> delete)
ValueTask<DataGridFormMutationResult<TItem>> DeleteAsync(TKey key, CancellationToken cancellationToken)
ValueTask<GridLoadResult<TItem>> LoadAsync(GridState<TItem> state, CancellationToken cancellationToken)
ValueTask<DataGridFormMutationResult<TItem>> UpdateAsync(TKey key, TItem item, CancellationToken cancellationToken)
```

</details>


## DiagramNodeBuilder

<code>DiagramNodeBuilder</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DiagramSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DiagramNodeBuilder Appearance(string icon, string color)
DiagramNodeBuilder Input(bool enabled)
DiagramNodeBuilder Output(string name, DiagramPortKind kind)
DiagramNodeBuilder Position(double x, double y)
DiagramNodeBuilder Text(string title, string subtitle)
```

</details>


## DiagramSchema

<code>DiagramSchema</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DiagramSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
string AutoLayoutText
static DiagramSchemaBuilder Builder()
static DiagramSchema Create(Action<DiagramSchemaBuilder> configure)
string DropPayloadFormat
IReadOnlyList<DiagramEdge> Edges
DiagramSchema Extend(Action<DiagramSchemaBuilder> configure)
bool FitOnMount
string FitText
IReadOnlyList<DiagramNode> Nodes
bool ReadOnly
bool ShowAutoLayout
bool ShowControls
bool ShowMinimap
DiagramViewport Viewport
string ZoomInText
string ZoomOutText
```

</details>


## DiagramSchemaBuilder

<code>DiagramSchemaBuilder</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DiagramSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
DiagramSchemaBuilder AutoLayout(double columnWidth, double rowHeight, double originX, double originY)
DiagramSchemaBuilder Behavior(bool readOnly, bool fitOnMount, bool showMinimap, bool showControls, bool showAutoLayout, string dropPayloadFormat)
DiagramSchema Build()
DiagramSchemaBuilder ClearGraph()
DiagramSchemaBuilder Connect(string id, string source, string sourcePort, string target, string targetPort)
DiagramSchemaBuilder()
DiagramSchemaBuilder Include(DiagramSchema schema)
DiagramSchemaBuilder Labels(string autoLayout, string zoomIn, string zoomOut, string fit)
DiagramSchemaBuilder Node(string id, Action<DiagramNodeBuilder> configure)
DiagramSchemaBuilder Node<TData>(string id, TData data, Action<DiagramNodeBuilder> configure)
DiagramSchemaBuilder OverrideConnection(string id, string source, string sourcePort, string target, string targetPort)
DiagramSchemaBuilder OverrideNode<TData>(string id, TData data, Action<DiagramNodeBuilder> configure)
DiagramSchemaBuilder Viewport(double x, double y, double zoom)
```

</details>


## GanttDependencySchema

<code>GanttDependencySchema&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/GanttSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
GanttDependencySchema<TItem> <Clone>$()
Void Deconstruct(TItem& From, TItem& To, GanttDependencyType& Type)
bool Equals(GanttDependencySchema<TItem> other)
bool Equals(object obj)
TItem From
GanttDependencySchema(TItem From, TItem To, GanttDependencyType Type)
int GetHashCode()
TItem To
string ToString()
GanttDependencyType Type
```

</details>


## GanttMarkerSchema

<code>GanttMarkerSchema</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/GanttSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
GanttMarkerSchema <Clone>$()
string Color
DateTime Date
Void Deconstruct(DateTime& Date, String& Label, String& Color)
bool Equals(GanttMarkerSchema other)
bool Equals(object obj)
GanttMarkerSchema(DateTime Date, string Label, string Color)
int GetHashCode()
string Label
string ToString()
```

</details>


## GanttSchema

<code>GanttSchema&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/GanttSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
Func<TItem, DateTime> BaselineEnd
Func<TItem, DateTime> BaselineStart
static GanttSchemaBuilder<TItem> Builder()
static GanttSchema<TItem> Create(Action<GanttSchemaBuilder<TItem>> configure)
IReadOnlyList<GanttDependencySchema<TItem>> Dependencies
Func<TItem, DateTime> End
GanttSchema<TItem> Extend(Action<GanttSchemaBuilder<TItem>> configure)
Func<TItem, object> Key
string LeftPaneWidth
IReadOnlyList<GanttMarkerSchema> Markers
IReadOnlyList<DayOfWeek> NonWorkingDays
Func<TItem, object> ParentKey
Func<TItem, double> Progress
int RowHeight
bool ShowCriticalPath
bool ShowNavigation
bool ShowTodayLine
bool ShowWeekends
Func<TItem, DateTime> Start
Func<TItem, string> Text
GanttZoomLevel ZoomLevel
```

</details>


## GanttSchemaBuilder

<code>GanttSchemaBuilder&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/GanttSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
GanttSchemaBuilder<TItem> Baseline(Expression<Func<TItem, DateTime>> start, Expression<Func<TItem, DateTime>> end)
GanttSchema<TItem> Build()
GanttSchemaBuilder<TItem> Dependencies(IEnumerable<GanttDependency<TItem>> values)
GanttSchemaBuilder()
GanttSchemaBuilder<TItem> Hierarchy<TKey, TParentKey>(Expression<Func<TItem, TKey>> key, Expression<Func<TItem, TParentKey>> parentKey)
GanttSchemaBuilder<TItem> Include(GanttSchema<TItem> schema)
GanttSchemaBuilder<TItem> Key<TKey>(Expression<Func<TItem, TKey>> selector)
GanttSchemaBuilder<TItem> Markers(IEnumerable<GanttMarker> values)
GanttSchemaBuilder<TItem> NonWorkingDays(DayOfWeek[] days)
GanttSchemaBuilder<TItem> Progress(Expression<Func<TItem, double>> selector)
GanttSchemaBuilder<TItem> Task(Expression<Func<TItem, string>> text, Expression<Func<TItem, DateTime>> start, Expression<Func<TItem, DateTime>> end)
GanttSchemaBuilder<TItem> Timeline(GanttZoomLevel zoom, int rowHeight, string leftPaneWidth, bool showNavigation, bool showTodayLine, bool showWeekends, bool showCriticalPath)
```

</details>


## IDataGridFormProvider

<code>IDataGridFormProvider&lt;TItem, TKey&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/DataGridFormModels.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
ValueTask<DataGridFormMutationResult<TItem>> CreateAsync(TItem item, CancellationToken cancellationToken)
ValueTask<DataGridFormMutationResult<TItem>> DeleteAsync(TKey key, CancellationToken cancellationToken)
ValueTask<GridLoadResult<TItem>> LoadAsync(GridState<TItem> state, CancellationToken cancellationToken)
ValueTask<DataGridFormMutationResult<TItem>> UpdateAsync(TKey key, TItem item, CancellationToken cancellationToken)
```

</details>


## KanbanCardBuilder

<code>KanbanCardBuilder&lt;TCard&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/KanbanSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
KanbanCardBuilder<TCard> Actions(Func<TCard, IEnumerable<KanbanCardAction>> selector)
KanbanCardBuilder<TCard> Age(Expression<Func<TCard, int>> selector, int warningDays, int staleDays)
KanbanCardBuilder<TCard> Assignee(Expression<Func<TCard, string>> selector, Expression<Func<TCard, string>> avatar)
KanbanCardBuilder<TCard> Color(Expression<Func<TCard, string>> selector)
KanbanCardBuilder<TCard> DueDate(Expression<Func<TCard, DateTime>> selector)
KanbanCardBuilder<TCard> Estimate(Expression<Func<TCard, string>> selector)
KanbanCardBuilder<TCard> Fields(Func<TCard, IEnumerable<KanbanField>> selector)
KanbanCardBuilder<TCard> Priority(Expression<Func<TCard, KanbanPriority>> selector)
KanbanCardBuilder<TCard> Subtasks(Func<TCard, ValueTuple<int, int>> selector)
KanbanCardBuilder<TCard> Title(Expression<Func<TCard, string>> selector)
```

</details>


## KanbanCardSchema

<code>KanbanCardSchema&lt;TCard&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/KanbanSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
KanbanCardSchema<TCard> <Clone>$()
Func<TCard, IEnumerable<KanbanCardAction>> Actions
Func<TCard, int> Age
int AgeStaleDays
int AgeWarnDays
Func<TCard, string> Assignee
Func<TCard, string> Avatar
Func<TCard, string> Color
Void Deconstruct(Func`2& Title, Func`2& Assignee, Func`2& Avatar, Func`2& DueDate, Func`2& Priority, Func`2& Subtasks, Func`2& Estimate, Func`2& Fields, Func`2& Color, Func`2& Age, Func`2& Actions, Boolean& ShowAge, Int32& AgeWarnDays, Int32& AgeStaleDays)
Func<TCard, DateTime> DueDate
bool Equals(KanbanCardSchema<TCard> other)
bool Equals(object obj)
Func<TCard, string> Estimate
Func<TCard, IEnumerable<KanbanField>> Fields
int GetHashCode()
KanbanCardSchema(Func<TCard, string> Title, Func<TCard, string> Assignee, Func<TCard, string> Avatar, Func<TCard, DateTime> DueDate, Func<TCard, KanbanPriority> Priority, Func<TCard, ValueTuple<int, int>> Subtasks, Func<TCard, string> Estimate, Func<TCard, IEnumerable<KanbanField>> Fields, Func<TCard, string> Color, Func<TCard, int> Age, Func<TCard, IEnumerable<KanbanCardAction>> Actions, bool ShowAge, int AgeWarnDays, int AgeStaleDays)
Func<TCard, KanbanPriority> Priority
bool ShowAge
Func<TCard, ValueTuple<int, int>> Subtasks
Func<TCard, string> Title
string ToString()
```

</details>


## KanbanColumnBuilder

<code>KanbanColumnBuilder</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/KanbanSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
KanbanColumnBuilder Appearance(string icon, CardTone tone)
KanbanColumnBuilder State(int wipLimit, bool collapsed)
```

</details>


## KanbanColumnSchema

<code>KanbanColumnSchema</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/KanbanSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
KanbanColumnSchema <Clone>$()
bool Collapsed
Void Deconstruct(String& Id, String& Title, String& Icon, CardTone& Tone, Nullable`1& WipLimit, Boolean& Collapsed)
bool Equals(KanbanColumnSchema other)
bool Equals(object obj)
int GetHashCode()
string Icon
string Id
KanbanColumnSchema(string Id, string Title, string Icon, CardTone Tone, int WipLimit, bool Collapsed)
string Title
string ToString()
CardTone Tone
int WipLimit
```

</details>


## KanbanQuickFilterSchema

<code>KanbanQuickFilterSchema&lt;TCard&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/KanbanSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
KanbanQuickFilterSchema<TCard> <Clone>$()
Void Deconstruct(String& Label, Func`2& Predicate, String& Icon)
bool Equals(KanbanQuickFilterSchema<TCard> other)
bool Equals(object obj)
int GetHashCode()
string Icon
KanbanQuickFilterSchema(string Label, Func<TCard, bool> Predicate, string Icon)
string Label
Func<TCard, bool> Predicate
string ToString()
```

</details>


## KanbanSchema

<code>KanbanSchema&lt;TCard&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/KanbanSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
bool AllowAddCard
bool AllowColumnReorder
static KanbanSchemaBuilder<TCard> Builder()
KanbanCardSchema<TCard> Card
Func<TCard, object> CardId
bool Collapsible
Func<TCard, string> ColumnSelector
Action<TCard, string> ColumnSetter
string ColumnWidth
IReadOnlyList<KanbanColumnSchema> Columns
static KanbanSchema<TCard> Create(Action<KanbanSchemaBuilder<TCard>> configure)
bool DragDisabled
KanbanSchema<TCard> Extend(Action<KanbanSchemaBuilder<TCard>> configure)
IReadOnlyList<KanbanQuickFilterSchema<TCard>> QuickFilters
Func<TCard, string> SearchSelector
bool ShowCount
bool ShowSearch
Func<TCard, string> SwimlaneSelector
Action<TCard, string> SwimlaneSetter
IReadOnlyList<KanbanSwimlaneSchema> Swimlanes
bool SwimlanesCollapsible
WipLimitMode WipLimitMode
```

</details>


## KanbanSchemaBuilder

<code>KanbanSchemaBuilder&lt;TCard&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/KanbanSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
KanbanSchemaBuilder<TCard> Behavior(bool showCount, bool collapsible, bool swimlanesCollapsible, bool allowAddCard, bool allowColumnReorder, bool dragDisabled, WipLimitMode wipLimitMode, string columnWidth)
KanbanSchema<TCard> Build()
KanbanSchemaBuilder<TCard> Card(Action<KanbanCardBuilder<TCard>> configure)
KanbanSchemaBuilder<TCard> ClearColumns()
KanbanSchemaBuilder<TCard> ClearQuickFilters()
KanbanSchemaBuilder<TCard> ClearSwimlanes()
KanbanSchemaBuilder<TCard> Column(string id, string title, Action<KanbanColumnBuilder> configure)
KanbanSchemaBuilder<TCard> ColumnState(Expression<Func<TCard, string>> selector, Action<TCard, string> setter)
KanbanSchemaBuilder<TCard> Include(KanbanSchema<TCard> schema)
KanbanSchemaBuilder()
KanbanSchemaBuilder<TCard> Key<TKey>(Expression<Func<TCard, TKey>> selector)
KanbanSchemaBuilder<TCard> OverrideColumn(string id, string title, Action<KanbanColumnBuilder> configure)
KanbanSchemaBuilder<TCard> QuickFilter(string label, Func<TCard, bool> predicate, string icon)
KanbanSchemaBuilder<TCard> Search(Expression<Func<TCard, string>> selector, bool enabled)
KanbanSchemaBuilder<TCard> Swimlane(string id, string title, string icon, bool collapsed)
KanbanSchemaBuilder<TCard> SwimlaneState(Expression<Func<TCard, string>> selector, Action<TCard, string> setter)
```

</details>


## KanbanSwimlaneSchema

<code>KanbanSwimlaneSchema</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/KanbanSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
KanbanSwimlaneSchema <Clone>$()
bool Collapsed
Void Deconstruct(String& Id, String& Title, String& Icon, Boolean& Collapsed)
bool Equals(KanbanSwimlaneSchema other)
bool Equals(object obj)
int GetHashCode()
string Icon
string Id
KanbanSwimlaneSchema(string Id, string Title, string Icon, bool Collapsed)
string Title
string ToString()
```

</details>


## SchedulerSchema

<code>SchedulerSchema&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/SchedulerSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
static SchedulerSchemaBuilder<TItem> Builder()
static SchedulerSchema<TItem> Create(Action<SchedulerSchemaBuilder<TItem>> configure)
CultureInfo Culture
Func<TItem, DateTime> End
SchedulerSchema<TItem> Extend(Action<SchedulerSchemaBuilder<TItem>> configure)
string Height
int SelectedViewIndex
bool ShowDateTitle
bool ShowHeader
bool ShowNavigationButtons
bool ShowTodayButton
Func<TItem, DateTime> Start
Func<TItem, string> Text
```

</details>


## SchedulerSchemaBuilder

<code>SchedulerSchemaBuilder&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/SchedulerSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
SchedulerSchema<TItem> Build()
SchedulerSchemaBuilder<TItem> Culture(CultureInfo value)
SchedulerSchemaBuilder<TItem> Header(bool visible, bool navigationButtons, bool todayButton, bool dateTitle)
SchedulerSchemaBuilder<TItem> Height(string value)
SchedulerSchemaBuilder<TItem> Include(SchedulerSchema<TItem> schema)
SchedulerSchemaBuilder<TItem> Range(Expression<Func<TItem, DateTime>> start, Expression<Func<TItem, DateTime>> end)
SchedulerSchemaBuilder()
SchedulerSchemaBuilder<TItem> SelectedView(int index)
SchedulerSchemaBuilder<TItem> Text(Expression<Func<TItem, string>> selector)
```

</details>
