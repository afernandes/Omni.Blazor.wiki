## Dados e edição

[Todas as categorias](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo) · [Como ler a API](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo#leitura-da-api)

| Componente | Finalidade |
|---|---|
| [OmniChat](#omnichat) | Conversa |
| [OmniDataFilter](#omnidatafilter) | Construtor de filtros |
| [OmniDataFilterItem](#omnidatafilteritem) | Campo do filtro |
| [OmniDataGrid](#omnidatagrid) | Grade tabular |
| [OmniDataGridColumn](#omnidatagridcolumn) | Coluna da grade |
| [OmniDataGridForm](#omnidatagridform) | Edição de registro da grade |
| [OmniDataImport](#omnidataimport) | Importação de dados |
| [OmniDayView](#omnidayview) | Agenda diária |
| [OmniDiagramCanvas](#omnidiagramcanvas) | Superfície de diagrama |
| [OmniDropZone](#omnidropzone) | Área de soltura |
| [OmniDropZoneContainer](#omnidropzonecontainer) | Grupo de áreas de soltura |
| [OmniDropZoneItem](#omnidropzoneitem) | Item arrastável |
| [OmniFileManager](#omnifilemanager) | Arquivos e pastas |
| [OmniGantt](#omnigantt) | Cronograma de tarefas |
| [OmniGanttColumn](#omniganttcolumn) | Coluna do cronograma |
| [OmniGanttForm](#omniganttform) | Edição de tarefa |
| [OmniHtmlEditor](#omnihtmleditor) | Editor HTML |
| [OmniHtmlEditorButton](#omnihtmleditorbutton) | Ação do editor |
| [OmniKanban](#omnikanban) | Quadro de cartões |
| [OmniKanbanForm](#omnikanbanform) | Edição de cartão |
| [OmniMonthView](#omnimonthview) | Agenda mensal |
| [OmniMultiDayView](#omnimultidayview) | Agenda de vários dias |
| [OmniPivotColumn](#omnipivotcolumn) | Dimensão de coluna |
| [OmniPivotGrid](#omnipivotgrid) | Tabela dinâmica |
| [OmniPivotRow](#omnipivotrow) | Dimensão de linha |
| [OmniPivotValue](#omnipivotvalue) | Medida agregada |
| [OmniScheduler](#omnischeduler) | Agendamentos |
| [OmniSchedulerForm](#omnischedulerform) | Edição de compromisso |
| [OmniTree](#omnitree) | Árvore |
| [OmniTreeGrid](#omnitreegrid) | Grade hierárquica |
| [OmniTreeGridColumn](#omnitreegridcolumn) | Coluna hierárquica |
| [OmniTreeItem](#omnitreeitem) | Nó da árvore |
| [OmniTreeLevel](#omnitreelevel) | Configuração por nível |
| [OmniVirtualize](#omnivirtualize) | Lista virtualizada |
| [OmniWeekView](#omniweekview) | Agenda semanal |
| [OmniWorkflowDesigner](#omniworkflowdesigner) | Editor de fluxos |
| [OmniYearPlannerView](#omniyearplannerview) | Planejamento anual |
| [OmniYearTimelineView](#omniyeartimelineview) | Linha do tempo anual |
| [OmniYearView](#omniyearview) | Agenda anual |

## OmniChat

Conversa · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Chat/OmniChat.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/ChatPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniChatTests.cs)

<details>
<summary>Consultar contrato (34 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ChatCleared</code> | <code>EventCallback</code> | Evento | — |
| <code>ClearButtonText</code> | <code>string</code> | Parâmetro | — |
| <code>CurrentUserId</code> | <code>string</code> | Parâmetro | <code></code> |
| <code>DateSeparatorFormat</code> | <code>string</code> | Parâmetro | <code>D</code> |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>EmptyMessage</code> | <code>string</code> | Parâmetro | — |
| <code>EmptyTemplate</code> | <code>RenderFragment</code> | Slot | — |
| <code>Height</code> | <code>string</code> | Parâmetro | <code>480px</code> |
| <code>InputLabel</code> | <code>string</code> | Parâmetro | — |
| <code>MaxMessages</code> | <code>int</code> | Parâmetro | <code>200</code> |
| <code>MaxVisibleUsers</code> | <code>int</code> | Parâmetro | <code>5</code> |
| <code>MessageAdded</code> | <code>EventCallback&lt;OmniChatMessage&gt;</code> | Evento | — |
| <code>MessageSent</code> | <code>EventCallback&lt;OmniChatMessage&gt;</code> | Evento | — |
| <code>MessageTemplate</code> | <code>RenderFragment&lt;OmniChatMessage&gt;</code> | Slot | — |
| <code>Messages</code> | <code>IEnumerable&lt;OmniChatMessage&gt;</code> | Parâmetro | — |
| <code>MessagesChanged</code> | <code>EventCallback&lt;IEnumerable&lt;OmniChatMessage&gt;&gt;</code> | Evento | — |
| <code>MessagesLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RenderMarkdown</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>SendLabel</code> | <code>string</code> | Parâmetro | — |
| <code>ShowClearButton</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ShowDateSeparator</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ShowTypingIndicator</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ShowUserNames</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ShowUsers</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>TimestampFormat</code> | <code>string</code> | Parâmetro | <code>HH:mm</code> |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>TypingChanged</code> | <code>EventCallback&lt;OmniChatTypingEventArgs&gt;</code> | Evento | — |
| <code>TypingTimeout</code> | <code>int</code> | Parâmetro | <code>1500</code> |
| <code>Users</code> | <code>IEnumerable&lt;OmniChatUser&gt;</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDataFilter

Construtor de filtros · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/DataFilter/OmniDataFilter.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/DataFilterPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniDataFilterTests.cs)

<details>
<summary>Consultar contrato (35 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AddFilterText</code> | <code>string</code> | Parâmetro | — |
| <code>AddGroupText</code> | <code>string</code> | Parâmetro | — |
| <code>AllowGroups</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowSqlMode</code> | <code>bool</code> | Parâmetro | — |
| <code>AndOperatorText</code> | <code>string</code> | Parâmetro | — |
| <code>ApplyFilterText</code> | <code>string</code> | Parâmetro | — |
| <code>ApplySqlText</code> | <code>string</code> | Parâmetro | — |
| <code>Auto</code> | <code>bool</code> | Parâmetro | — |
| <code>ClearFilterText</code> | <code>string</code> | Parâmetro | — |
| <code>CopyText</code> | <code>string</code> | Parâmetro | — |
| <code>Data</code> | <code>IEnumerable&lt;TItem&gt;</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>FieldsLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Filter</code> | <code>EventCallback&lt;IEnumerable&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>Logic</code> | <code>FilterLogic</code> | Parâmetro | — · <code>And</code>, <code>Or</code> |
| <code>LogicChanged</code> | <code>EventCallback&lt;FilterLogic&gt;</code> | Evento | — |
| <code>OrOperatorText</code> | <code>string</code> | Parâmetro | — |
| <code>Query</code> | <code>DataFilterQuery&lt;TItem&gt;</code> | Parâmetro | — |
| <code>QueryChanged</code> | <code>EventCallback&lt;DataFilterQuery&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>RemoveFilterText</code> | <code>string</code> | Parâmetro | — |
| <code>Rules</code> | <code>List&lt;OmniFilterRule&gt;</code> | Parâmetro | — |
| <code>RulesChanged</code> | <code>EventCallback&lt;List&lt;OmniFilterRule&gt;&gt;</code> | Evento | — |
| <code>Schema</code> | <code>DataFilterSchema&lt;TItem&gt;</code> | Parâmetro obrigatório | — |
| <code>ShowSqlPreview</code> | <code>bool</code> | Parâmetro | — |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | — · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>SqlModeText</code> | <code>string</code> | Parâmetro | — |
| <code>SqlPlaceholder</code> | <code>string</code> | Parâmetro | — |
| <code>SqlPreviewLabel</code> | <code>string</code> | Parâmetro | — |
| <code>SqlValidText</code> | <code>string</code> | Parâmetro | — |
| <code>ValuePlaceholder</code> | <code>string</code> | Parâmetro | — |
| <code>ViewChanged</code> | <code>EventCallback&lt;IEnumerable&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>VisualModeText</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDataFilterItem

Campo do filtro · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/DataFilter/OmniDataFilterItem.razor)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>IsRoot</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ParentRules</code> | <code>List&lt;OmniFilterRule&gt;</code> | Parâmetro | — |
| <code>Rule</code> | <code>OmniFilterRule</code> | Parâmetro obrigatório | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDataGrid

Grade tabular · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/OmniDataGrid.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/DataGridDateGroupingPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniDataGridTests.cs)

<details>
<summary>Consultar contrato (88 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AllowColumnFilter</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowColumnResize</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowColumnVisibility</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowExport</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowGrouping</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowKeyboardNavigation</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowMultiSelection</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowPaging</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowSearch</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowSorting</code> | <code>bool</code> | Parâmetro | — |
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>AutoCollapseGroupsThreshold</code> | <code>int</code> | Parâmetro | — |
| <code>AutoFocusSearch</code> | <code>bool</code> | Parâmetro | — |
| <code>Children</code> | <code>Func&lt;TItem, IEnumerable&lt;TItem&gt;&gt;</code> | Parâmetro | — |
| <code>ChildrenProvider</code> | <code>HierarchyChildrenProvider&lt;TItem&gt;</code> | Parâmetro | — |
| <code>CollapseText</code> | <code>string</code> | Parâmetro | — |
| <code>ColumnResized</code> | <code>EventCallback&lt;DataGridColumnResizedEventArgs&gt;</code> | Evento | — |
| <code>Columns</code> | <code>RenderFragment</code> | Slot | — |
| <code>Count</code> | <code>int</code> | Parâmetro | — |
| <code>Data</code> | <code>IEnumerable&lt;TItem&gt;</code> | Parâmetro | — |
| <code>DataProvider</code> | <code>GridDataProvider&lt;TItem&gt;</code> | Parâmetro | — |
| <code>DebounceMs</code> | <code>int</code> | Parâmetro | — |
| <code>DetailTemplate</code> | <code>RenderFragment&lt;TItem&gt;</code> | Slot | — |
| <code>EditMode</code> | <code>DataGridEditMode</code> | Parâmetro | — · <code>None</code>, <code>Cell</code>, <code>Row</code> |
| <code>Embed</code> | <code>bool</code> | Parâmetro | — |
| <code>EmptyTemplate</code> | <code>RenderFragment</code> | Slot | — |
| <code>EmptyText</code> | <code>string</code> | Parâmetro | — |
| <code>ExpandMode</code> | <code>ExpandMode</code> | Parâmetro | — · <code>Single</code>, <code>Multi</code> |
| <code>ExpandText</code> | <code>string</code> | Parâmetro | — |
| <code>ExpandedKeys</code> | <code>IReadOnlyCollection&lt;object&gt;</code> | Parâmetro | — |
| <code>ExpandedKeysChanged</code> | <code>EventCallback&lt;IReadOnlyCollection&lt;object&gt;&gt;</code> | Evento | — |
| <code>ExportBatchSize</code> | <code>int</code> | Parâmetro | — |
| <code>ExportFailed</code> | <code>EventCallback&lt;Exception&gt;</code> | Evento | — |
| <code>ExportFilename</code> | <code>string</code> | Parâmetro | — |
| <code>ExportProvider</code> | <code>GridExportProvider&lt;TItem&gt;</code> | Parâmetro | — |
| <code>ExportTruncated</code> | <code>EventCallback&lt;int&gt;</code> | Evento | — |
| <code>GroupLimitReachedText</code> | <code>string</code> | Parâmetro | — |
| <code>GroupPanelText</code> | <code>string</code> | Parâmetro | — |
| <code>Grouped</code> | <code>EventCallback&lt;IReadOnlyList&lt;string&gt;&gt;</code> | Evento | — |
| <code>HasChildren</code> | <code>Func&lt;TItem, bool&gt;</code> | Parâmetro | — |
| <code>Height</code> | <code>string</code> | Parâmetro | — |
| <code>HideGroupedColumn</code> | <code>bool</code> | Parâmetro | — |
| <code>HierarchyAriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>HierarchyLimitReachedText</code> | <code>string</code> | Parâmetro | — |
| <code>HierarchyLoadErrorText</code> | <code>string</code> | Parâmetro | — |
| <code>HierarchyLoadFailed</code> | <code>EventCallback&lt;Exception&gt;</code> | Evento | — |
| <code>HierarchyRetryText</code> | <code>string</code> | Parâmetro | — |
| <code>IndentSize</code> | <code>int</code> | Parâmetro | — |
| <code>InitiallyExpanded</code> | <code>Func&lt;TItem, bool&gt;</code> | Parâmetro | — |
| <code>KeySelector</code> | <code>Func&lt;TItem, object&gt;</code> | Parâmetro | — |
| <code>Loading</code> | <code>bool</code> | Parâmetro | — |
| <code>LoadingSkeleton</code> | <code>bool</code> | Parâmetro | — |
| <code>LoadingTemplate</code> | <code>RenderFragment</code> | Slot | — |
| <code>MaxCachedItems</code> | <code>int</code> | Parâmetro | — |
| <code>MaxCachedNodes</code> | <code>int</code> | Parâmetro | — |
| <code>MaxChildrenPerNode</code> | <code>int</code> | Parâmetro | — |
| <code>MaxConcurrentLoads</code> | <code>int</code> | Parâmetro | — |
| <code>MaxDepth</code> | <code>int</code> | Parâmetro | — |
| <code>MaxExportRows</code> | <code>int</code> | Parâmetro | — |
| <code>MaxGroups</code> | <code>int</code> | Parâmetro | — |
| <code>MaxVisibleRows</code> | <code>int</code> | Parâmetro | — |
| <code>OnRowClick</code> | <code>EventCallback&lt;TItem&gt;</code> | Evento | — |
| <code>OnRowCollapse</code> | <code>EventCallback&lt;TItem&gt;</code> | Evento | — |
| <code>OnRowExpand</code> | <code>EventCallback&lt;TItem&gt;</code> | Evento | — |
| <code>OverscanCount</code> | <code>int</code> | Parâmetro | — |
| <code>PageSize</code> | <code>int</code> | Parâmetro | — |
| <code>PersistKey</code> | <code>string</code> | Parâmetro | — |
| <code>RowClass</code> | <code>Func&lt;TItem, string&gt;</code> | Parâmetro | — |
| <code>RowHeight</code> | <code>float</code> | Parâmetro | — |
| <code>RowSelectable</code> | <code>Func&lt;TItem, bool&gt;</code> | Parâmetro | — |
| <code>RowUpdated</code> | <code>EventCallback&lt;TItem&gt;</code> | Evento | — |
| <code>Schema</code> | <code>DataGridSchema&lt;TItem&gt;</code> | Parâmetro | — |
| <code>SearchCursorNavigation</code> | <code>bool</code> | Parâmetro | — |
| <code>SearchPlaceholder</code> | <code>string</code> | Parâmetro | — |
| <code>SelectedItem</code> | <code>TItem</code> | Parâmetro | — |
| <code>SelectedItemChanged</code> | <code>EventCallback&lt;TItem&gt;</code> | Evento | — |
| <code>SelectedItems</code> | <code>HashSet&lt;TItem&gt;</code> | Parâmetro | — |
| <code>SelectedItemsChanged</code> | <code>EventCallback&lt;HashSet&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>SelectionFollowsFocus</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowAggregateRow</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowGroupFooters</code> | <code>bool</code> | Parâmetro | — |
| <code>ToolbarContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>ViewState</code> | <code>DataGridViewState</code> | Parâmetro | — |
| <code>ViewStateChanged</code> | <code>EventCallback&lt;DataGridViewState&gt;</code> | Evento | — |
| <code>Virtualize</code> | <code>bool</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDataGridColumn

Coluna da grade · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/OmniDataGridColumn.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/DataGridDateGroupingPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniDataGridColumnTests.cs)

<details>
<summary>Consultar contrato (27 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Aggregate</code> | <code>AggregateFunction</code> | Parâmetro | — · <code>Sum</code>, <code>Average</code>, <code>Count</code>, <code>Min</code>, <code>Max</code> |
| <code>AggregateFormat</code> | <code>Func&lt;object, string&gt;</code> | Parâmetro | — |
| <code>AggregateProperty</code> | <code>Func&lt;TItem, decimal&gt;</code> | Parâmetro | — |
| <code>CanHide</code> | <code>bool</code> | Parâmetro | — |
| <code>EditTemplate</code> | <code>RenderFragment&lt;TItem&gt;</code> | Slot | — |
| <code>FilterOperators</code> | <code>FilterOperator[]</code> | Parâmetro | — |
| <code>FilterSelectOptions</code> | <code>IEnumerable&lt;object&gt;</code> | Parâmetro | — |
| <code>FilterType</code> | <code>ColumnFilterType</code> | Parâmetro | — · <code>Text</code>, <code>Number</code>, <code>Date</code>, <code>Boolean</code>, <code>Select</code> |
| <code>Filterable</code> | <code>bool</code> | Parâmetro | — |
| <code>Frozen</code> | <code>FrozenPosition</code> | Parâmetro | — · <code>Left</code>, <code>Right</code> |
| <code>GroupHierarchy</code> | <code>IReadOnlyList&lt;DateGroupInterval&gt;</code> | Parâmetro | — |
| <code>Groupable</code> | <code>bool</code> | Parâmetro | — |
| <code>IsHierarchyAnchor</code> | <code>bool</code> | Parâmetro | — |
| <code>Monospace</code> | <code>bool</code> | Parâmetro | — |
| <code>Numeric</code> | <code>bool</code> | Parâmetro | — |
| <code>Property</code> | <code>Func&lt;TItem, object&gt;</code> | Parâmetro | — |
| <code>PropertyName</code> | <code>string</code> | Parâmetro | — |
| <code>Resizable</code> | <code>bool</code> | Parâmetro | — |
| <code>Sortable</code> | <code>bool</code> | Parâmetro | — |
| <code>Template</code> | <code>RenderFragment&lt;TItem&gt;</code> | Slot | — |
| <code>TextSelector</code> | <code>Func&lt;TItem, string&gt;</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Visible</code> | <code>bool</code> | Parâmetro | — |
| <code>Width</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDataGridForm

Edição de registro da grade · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/OmniDataGridForm.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/DataGridFormPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniDataGridFormTests.cs)

<details>
<summary>Consultar contrato (38 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ActionsFrozen</code> | <code>FrozenPosition</code> | Parâmetro | — · <code>Left</code>, <code>Right</code> |
| <code>ActionsMenuAriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>ActionsMenuIcon</code> | <code>string</code> | Parâmetro | — |
| <code>ActionsMenuText</code> | <code>string</code> | Parâmetro | — |
| <code>ActionsResizable</code> | <code>bool</code> | Parâmetro | — |
| <code>ActionsWidth</code> | <code>string</code> | Parâmetro | — |
| <code>AllowCreate</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowDelete</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowEdit</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowReorder</code> | <code>bool</code> | Parâmetro | — |
| <code>ConfirmDiscardChanges</code> | <code>bool</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>EmptyTemplate</code> | <code>RenderFragment</code> | Slot | — |
| <code>GuardNavigationWithUnsavedChanges</code> | <code>bool</code> | Parâmetro | — |
| <code>Items</code> | <code>IList&lt;TItem&gt;</code> | Parâmetro | — |
| <code>ItemsChanged</code> | <code>EventCallback&lt;IList&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>LoadingTemplate</code> | <code>RenderFragment</code> | Slot | — |
| <code>MaximumItems</code> | <code>int</code> | Parâmetro | — |
| <code>MaximumSelectedItems</code> | <code>int</code> | Parâmetro | — |
| <code>MinimumItems</code> | <code>int</code> | Parâmetro | — |
| <code>OperationCompleted</code> | <code>EventCallback&lt;DataGridFormOperationEventArgs&lt;TItem, TKey&gt;&gt;</code> | Evento | — |
| <code>OperationErrorTemplate</code> | <code>RenderFragment&lt;DataGridFormOperationFailedEventArgs&lt;TItem, TKey&gt;&gt;</code> | Slot | — |
| <code>OperationFailed</code> | <code>EventCallback&lt;DataGridFormOperationFailedEventArgs&lt;TItem, TKey&gt;&gt;</code> | Evento | — |
| <code>PersistViewStateKey</code> | <code>string</code> | Parâmetro | — |
| <code>Provider</code> | <code>IDataGridFormProvider&lt;TItem, TKey&gt;</code> | Parâmetro | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>RenderEditorFormElement</code> | <code>bool</code> | Parâmetro | — |
| <code>ReorderActionsPlacement</code> | <code>DataGridFormActionPlacement</code> | Parâmetro | — · <code>Inline</code>, <code>Menu</code>, <code>Auto</code> |
| <code>Schema</code> | <code>DataGridFormSchema&lt;TItem, TKey&gt;</code> | Parâmetro obrigatório | — |
| <code>SelectedItems</code> | <code>HashSet&lt;TItem&gt;</code> | Parâmetro | — |
| <code>SelectedItemsChanged</code> | <code>EventCallback&lt;HashSet&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>ShowOperationErrors</code> | <code>bool</code> | Parâmetro | — |
| <code>ToolbarContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>ViewState</code> | <code>DataGridViewState</code> | Parâmetro | — |
| <code>ViewStateChanged</code> | <code>EventCallback&lt;DataGridViewState&gt;</code> | Evento | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDataImport

Importação de dados · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/OmniDataImport.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/DataImportPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniDataImportTests.cs)

<details>
<summary>Consultar contrato (23 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Accept</code> | <code>string</code> | Parâmetro | — |
| <code>AllowPartialImport</code> | <code>bool</code> | Parâmetro | — |
| <code>ClearText</code> | <code>string</code> | Parâmetro | — |
| <code>Culture</code> | <code>CultureInfo</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>Failed</code> | <code>EventCallback&lt;Exception&gt;</code> | Evento | — |
| <code>Handler</code> | <code>DataImportHandler&lt;TItem&gt;</code> | Parâmetro | — |
| <code>ImportText</code> | <code>string</code> | Parâmetro | — |
| <code>Imported</code> | <code>EventCallback&lt;DataImportCompletedEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>LoadingTemplate</code> | <code>RenderFragment</code> | Slot | — |
| <code>MappingTitle</code> | <code>string</code> | Parâmetro | — |
| <code>MaxFileSize</code> | <code>long</code> | Parâmetro | — |
| <code>MaximumCellLength</code> | <code>int</code> | Parâmetro | — |
| <code>MaximumColumns</code> | <code>int</code> | Parâmetro | — |
| <code>MaximumRows</code> | <code>int</code> | Parâmetro | — |
| <code>PreviewRowCount</code> | <code>int</code> | Parâmetro | — |
| <code>PreviewTitle</code> | <code>string</code> | Parâmetro | — |
| <code>RowTemplate</code> | <code>RenderFragment&lt;DataImportRow&lt;TItem&gt;&gt;</code> | Slot | — |
| <code>Schema</code> | <code>DataImportSchema&lt;TItem&gt;</code> | Parâmetro obrigatório | — |
| <code>UploadText</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDayView

Agenda diária · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Scheduler/OmniDayView.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/SchedulerPage.razor)

<details>
<summary>Consultar contrato (9 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>EndTime</code> | <code>TimeSpan</code> | Parâmetro | — |
| <code>Icon</code> | <code>string</code> | Parâmetro | <code>clock</code> |
| <code>MinutesPerSlot</code> | <code>int</code> | Parâmetro | <code>30</code> |
| <code>StartTime</code> | <code>TimeSpan</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>TimeFormat</code> | <code>string</code> | Parâmetro | <code>HH:mm</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDiagramCanvas

Superfície de diagrama · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Diagram/OmniDiagramCanvas.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/DiagramCanvasPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniDiagramCanvasTests.cs)

<details>
<summary>Consultar contrato (28 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AutoLayoutText</code> | <code>string</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>DropPayloadFormat</code> | <code>string</code> | Parâmetro | <code>application/x-omni-diagram</code> |
| <code>Edges</code> | <code>IReadOnlyList&lt;DiagramEdge&gt;</code> | Parâmetro | — |
| <code>EmptyContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>FitOnMount</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>FitText</code> | <code>string</code> | Parâmetro | — |
| <code>NodeTemplate</code> | <code>RenderFragment&lt;DiagramNode&gt;</code> | Slot | — |
| <code>Nodes</code> | <code>IReadOnlyList&lt;DiagramNode&gt;</code> | Parâmetro | — |
| <code>NodesMoved</code> | <code>EventCallback&lt;IReadOnlyList&lt;DiagramNodeMove&gt;&gt;</code> | Evento | — |
| <code>OnConnect</code> | <code>EventCallback&lt;DiagramConnectEventArgs&gt;</code> | Evento | — |
| <code>OnDeleteRequested</code> | <code>EventCallback&lt;DiagramSelection&gt;</code> | Evento | — |
| <code>OnExternalDrop</code> | <code>EventCallback&lt;DiagramExternalDropEventArgs&gt;</code> | Evento | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RunState</code> | <code>DiagramRunState</code> | Parâmetro | — |
| <code>Schema</code> | <code>DiagramSchema</code> | Parâmetro | — |
| <code>Selection</code> | <code>DiagramSelection</code> | Parâmetro | — |
| <code>SelectionChanged</code> | <code>EventCallback&lt;DiagramSelection&gt;</code> | Evento | — |
| <code>ShowAutoLayout</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ShowControls</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ShowMinimap</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Viewport</code> | <code>DiagramViewport</code> | Parâmetro | — |
| <code>ViewportChanged</code> | <code>EventCallback&lt;DiagramViewport&gt;</code> | Evento | — |
| <code>ZoomInText</code> | <code>string</code> | Parâmetro | — |
| <code>ZoomOutText</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDropZone

Área de soltura · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/OmniDropZone.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/DropZonePage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniDropZoneTests.cs)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Footer</code> | <code>RenderFragment</code> | Slot | — |
| <code>Value</code> | <code>object</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDropZoneContainer

Grupo de áreas de soltura · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/OmniDropZoneContainer.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/DropZonePage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniDropZoneContainerTests.cs)

<details>
<summary>Consultar contrato (12 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>CanDrop</code> | <code>Func&lt;DropZoneItemEventArgs&lt;TItem&gt;, bool&gt;</code> | Parâmetro | — |
| <code>Data</code> | <code>IEnumerable&lt;TItem&gt;</code> | Parâmetro | — |
| <code>DragEnd</code> | <code>EventCallback&lt;DropZoneItemEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>DragStart</code> | <code>EventCallback&lt;DropZoneItemEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>Drop</code> | <code>EventCallback&lt;DropZoneItemEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>ItemRender</code> | <code>Action&lt;DropZoneItemRenderEventArgs&lt;TItem&gt;&gt;</code> | Parâmetro | — |
| <code>ItemSelector</code> | <code>Func&lt;TItem, OmniDropZone&lt;TItem&gt;, bool&gt;</code> | Parâmetro | — |
| <code>Template</code> | <code>RenderFragment&lt;TItem&gt;</code> | Slot | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDropZoneItem

Item arrastável · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/OmniDropZoneItem.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniDropZoneItemTests.cs)

<details>
<summary>Consultar contrato (4 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ItemAttributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniFileManager

Arquivos e pastas · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/OmniFileManager.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/FileManagerPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniFileManagerTests.cs)

<details>
<summary>Consultar contrato (43 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>BreadcrumbLabel</code> | <code>string</code> | Parâmetro | — |
| <code>CancelText</code> | <code>string</code> | Parâmetro | — |
| <code>Capabilities</code> | <code>FileManagerCapabilities</code> | Parâmetro | <code>Browse</code> · <code>Browse</code>, <code>CreateFolder</code>, <code>Rename</code>, <code>Delete</code>, <code>Upload</code>, <code>Download</code>, <code>All</code> |
| <code>ConfirmText</code> | <code>string</code> | Parâmetro | — |
| <code>DeleteConfirmationText</code> | <code>string</code> | Parâmetro | — |
| <code>DeleteText</code> | <code>string</code> | Parâmetro | — |
| <code>DirectoryOpened</code> | <code>EventCallback&lt;FileManagerEntry&gt;</code> | Evento | — |
| <code>DownloadRequested</code> | <code>EventCallback&lt;FileManagerEntry&gt;</code> | Evento | — |
| <code>DownloadText</code> | <code>string</code> | Parâmetro | — |
| <code>EmptyText</code> | <code>string</code> | Parâmetro | — |
| <code>ErrorText</code> | <code>string</code> | Parâmetro | — |
| <code>GridViewText</code> | <code>string</code> | Parâmetro | — |
| <code>ItemTemplate</code> | <code>RenderFragment&lt;FileManagerEntry&gt;</code> | Slot | — |
| <code>ItemsChanged</code> | <code>EventCallback</code> | Evento | — |
| <code>ItemsCountText</code> | <code>string</code> | Parâmetro | — |
| <code>LimitText</code> | <code>string</code> | Parâmetro | — |
| <code>ListViewText</code> | <code>string</code> | Parâmetro | — |
| <code>LoadingText</code> | <code>string</code> | Parâmetro | — |
| <code>MaxItems</code> | <code>int</code> | Parâmetro | <code>1000</code> |
| <code>MaxUploadFiles</code> | <code>int</code> | Parâmetro | <code>20</code> |
| <code>NewFolderPlaceholder</code> | <code>string</code> | Parâmetro | — |
| <code>NewFolderText</code> | <code>string</code> | Parâmetro | — |
| <code>OperationFailed</code> | <code>EventCallback&lt;Exception&gt;</code> | Evento | — |
| <code>Path</code> | <code>string</code> | Parâmetro | <code>/</code> |
| <code>PathChanged</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>Provider</code> | <code>IOmniFileManagerProvider</code> | Parâmetro obrigatório | — |
| <code>RefreshText</code> | <code>string</code> | Parâmetro | — |
| <code>RenamePlaceholder</code> | <code>string</code> | Parâmetro | — |
| <code>RenameText</code> | <code>string</code> | Parâmetro | — |
| <code>SaveText</code> | <code>string</code> | Parâmetro | — |
| <code>SearchDebounce</code> | <code>int</code> | Parâmetro | <code>250</code> |
| <code>SearchPlaceholder</code> | <code>string</code> | Parâmetro | — |
| <code>SearchText</code> | <code>string</code> | Parâmetro | <code></code> |
| <code>SearchTextChanged</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>SelectedItem</code> | <code>FileManagerEntry</code> | Parâmetro | — |
| <code>SelectedItemChanged</code> | <code>EventCallback&lt;FileManagerEntry&gt;</code> | Evento | — |
| <code>UploadText</code> | <code>string</code> | Parâmetro | — |
| <code>View</code> | <code>FileManagerView</code> | Parâmetro | <code>List</code> · <code>List</code>, <code>Grid</code> |
| <code>ViewChanged</code> | <code>EventCallback&lt;FileManagerView&gt;</code> | Evento | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniGantt

Cronograma de tarefas · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Gantt/OmniGantt.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/GanttPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniGanttTests.cs)

<details>
<summary>Consultar contrato (29 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AllowColumnResize</code> | <code>bool</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>ColumnResized</code> | <code>EventCallback&lt;GanttColumnResizedEventArgs&gt;</code> | Evento | — |
| <code>Data</code> | <code>IEnumerable&lt;TItem&gt;</code> | Parâmetro | — |
| <code>Dependencies</code> | <code>IEnumerable&lt;GanttDependency&lt;TItem&gt;&gt;</code> | Parâmetro | — |
| <code>LeftPaneWidth</code> | <code>string</code> | Parâmetro | — |
| <code>Markers</code> | <code>IEnumerable&lt;GanttMarker&gt;</code> | Parâmetro | — |
| <code>NonWorkingDays</code> | <code>IEnumerable&lt;DayOfWeek&gt;</code> | Parâmetro | — |
| <code>RowClick</code> | <code>EventCallback&lt;TItem&gt;</code> | Evento | — |
| <code>RowHeightPx</code> | <code>int</code> | Parâmetro | — |
| <code>Schema</code> | <code>GanttSchema&lt;TItem&gt;</code> | Parâmetro obrigatório | — |
| <code>ShowCriticalPath</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowNavigation</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowTodayLine</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowWeekends</code> | <code>bool</code> | Parâmetro | — |
| <code>TaskClick</code> | <code>EventCallback&lt;TItem&gt;</code> | Evento | — |
| <code>TaskMouseEnter</code> | <code>EventCallback&lt;GanttTaskMouseEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>TaskMouseLeave</code> | <code>EventCallback&lt;GanttTaskMouseEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>TaskMove</code> | <code>EventCallback&lt;GanttTaskMovedEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>TaskRender</code> | <code>Action&lt;GanttBarRenderEventArgs&lt;TItem&gt;&gt;</code> | Parâmetro | — |
| <code>TaskResize</code> | <code>EventCallback&lt;GanttTaskMovedEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>TaskTemplate</code> | <code>RenderFragment&lt;TItem&gt;</code> | Slot | — |
| <code>ViewEnd</code> | <code>DateTime</code> | Parâmetro | — |
| <code>ViewStart</code> | <code>DateTime</code> | Parâmetro | — |
| <code>ZoomLevel</code> | <code>GanttZoomLevel</code> | Parâmetro | — · <code>Day</code>, <code>Week</code>, <code>Month</code>, <code>Year</code> |
| <code>ZoomToFitText</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniGanttColumn

Coluna do cronograma · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Gantt/OmniGanttColumn.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/GanttPage.razor)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>FormatString</code> | <code>string</code> | Parâmetro | — |
| <code>MinWidth</code> | <code>string</code> | Parâmetro | — |
| <code>Property</code> | <code>Func&lt;TItem, object&gt;</code> | Parâmetro | — |
| <code>Resizable</code> | <code>bool</code> | Parâmetro | — |
| <code>Template</code> | <code>RenderFragment&lt;TItem&gt;</code> | Slot | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Width</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniGanttForm

Edição de tarefa · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Gantt/OmniGanttForm.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/GanttFormPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniGanttFormTests.cs)

<details>
<summary>Consultar contrato (25 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ColumnResized</code> | <code>EventCallback&lt;GanttColumnResizedEventArgs&gt;</code> | Evento | — |
| <code>Columns</code> | <code>RenderFragment</code> | Slot | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>EditorSchema</code> | <code>EntityEditorSchema&lt;TItem, TKey&gt;</code> | Parâmetro obrigatório | — |
| <code>GanttClass</code> | <code>string</code> | Parâmetro | — |
| <code>GanttSchema</code> | <code>GanttSchema&lt;TItem&gt;</code> | Parâmetro obrigatório | — |
| <code>GanttStyle</code> | <code>string</code> | Parâmetro | — |
| <code>Items</code> | <code>IList&lt;TItem&gt;</code> | Parâmetro obrigatório | — |
| <code>ItemsChanged</code> | <code>EventCallback&lt;IList&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>MaximumItems</code> | <code>int</code> | Parâmetro | — |
| <code>MinimumItems</code> | <code>int</code> | Parâmetro | — |
| <code>OperationCompleted</code> | <code>EventCallback&lt;EntityEditorOperationEventArgs&lt;TItem, TKey&gt;&gt;</code> | Evento | — |
| <code>OperationFailed</code> | <code>EventCallback&lt;EntityEditorOperationFailedEventArgs&lt;TItem, TKey&gt;&gt;</code> | Evento | — |
| <code>Provider</code> | <code>IOmniEntityMutationProvider&lt;TItem, TKey&gt;</code> | Parâmetro | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>RefreshRequested</code> | <code>EventCallback</code> | Evento | — |
| <code>RowClick</code> | <code>EventCallback&lt;TItem&gt;</code> | Evento | — |
| <code>TaskClick</code> | <code>EventCallback&lt;TItem&gt;</code> | Evento | — |
| <code>TaskMove</code> | <code>EventCallback&lt;GanttTaskMovedEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>TaskResize</code> | <code>EventCallback&lt;GanttTaskMovedEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>TaskTemplate</code> | <code>RenderFragment&lt;TItem&gt;</code> | Slot | — |
| <code>ToolbarContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniHtmlEditor

Editor HTML · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/HtmlEditor/OmniHtmlEditor.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/HtmlEditorPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniHtmlEditorTests.cs)

<details>
<summary>Consultar contrato (20 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Execute</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>Height</code> | <code>string</code> | Parâmetro | <code>320px</code> |
| <code>Input</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>Mode</code> | <code>HtmlEditorMode</code> | Parâmetro | <code>Design</code> · <code>Design</code>, <code>Source</code> |
| <code>ShowToolbar</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>string</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;string&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniHtmlEditorButton

Ação do editor · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/HtmlEditor/OmniHtmlEditorButton.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/HtmlEditorPage.razor)

<details>
<summary>Consultar contrato (5 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Command</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>Icon</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>Shortcut</code> | <code>string</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Value</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniKanban

Quadro de cartões · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/OmniKanban.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/KanbanPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniKanbanTests.cs)

<details>
<summary>Consultar contrato (51 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AddCardText</code> | <code>string</code> | Parâmetro | — |
| <code>AgeStaleDays</code> | <code>int</code> | Parâmetro | — |
| <code>AgeWarnDays</code> | <code>int</code> | Parâmetro | — |
| <code>AllowAddCard</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowColumnReorder</code> | <code>bool</code> | Parâmetro | — |
| <code>CardAction</code> | <code>EventCallback&lt;KanbanCardActionEventArgs&lt;TCard&gt;&gt;</code> | Evento | — |
| <code>CardActions</code> | <code>Func&lt;TCard, IEnumerable&lt;KanbanCardAction&gt;&gt;</code> | Parâmetro | — |
| <code>CardAge</code> | <code>Func&lt;TCard, int&gt;</code> | Parâmetro | — |
| <code>CardAssignee</code> | <code>Func&lt;TCard, string&gt;</code> | Parâmetro | — |
| <code>CardAvatar</code> | <code>Func&lt;TCard, string&gt;</code> | Parâmetro | — |
| <code>CardClick</code> | <code>EventCallback&lt;TCard&gt;</code> | Evento | — |
| <code>CardColor</code> | <code>Func&lt;TCard, string&gt;</code> | Parâmetro | — |
| <code>CardDueDate</code> | <code>Func&lt;TCard, DateTime&gt;</code> | Parâmetro | — |
| <code>CardEstimate</code> | <code>Func&lt;TCard, string&gt;</code> | Parâmetro | — |
| <code>CardFields</code> | <code>Func&lt;TCard, IEnumerable&lt;KanbanField&gt;&gt;</code> | Parâmetro | — |
| <code>CardId</code> | <code>Func&lt;TCard, object&gt;</code> | Parâmetro | — |
| <code>CardMoved</code> | <code>EventCallback&lt;KanbanCardMovedEventArgs&lt;TCard&gt;&gt;</code> | Evento | — |
| <code>CardPriority</code> | <code>Func&lt;TCard, KanbanPriority&gt;</code> | Parâmetro | — |
| <code>CardSubtasks</code> | <code>Func&lt;TCard, ValueTuple&lt;int, int&gt;&gt;</code> | Parâmetro | — |
| <code>CardTemplate</code> | <code>RenderFragment&lt;TCard&gt;</code> | Slot | — |
| <code>CardTitle</code> | <code>Func&lt;TCard, string&gt;</code> | Parâmetro | — |
| <code>Collapsible</code> | <code>bool</code> | Parâmetro | — |
| <code>ColumnFooterTemplate</code> | <code>RenderFragment&lt;KanbanColumn&gt;</code> | Slot | — |
| <code>ColumnHeaderTemplate</code> | <code>RenderFragment&lt;KanbanColumn&gt;</code> | Slot | — |
| <code>ColumnMoved</code> | <code>EventCallback&lt;KanbanColumnMovedEventArgs&gt;</code> | Evento | — |
| <code>ColumnSelector</code> | <code>Func&lt;TCard, string&gt;</code> | Parâmetro | — |
| <code>ColumnSetter</code> | <code>Action&lt;TCard, string&gt;</code> | Parâmetro | — |
| <code>ColumnWidth</code> | <code>string</code> | Parâmetro | — |
| <code>Columns</code> | <code>IEnumerable&lt;KanbanColumn&gt;</code> | Parâmetro | — |
| <code>ColumnsChanged</code> | <code>EventCallback&lt;IEnumerable&lt;KanbanColumn&gt;&gt;</code> | Evento | — |
| <code>DragDisabled</code> | <code>bool</code> | Parâmetro | — |
| <code>DueDateFormat</code> | <code>string</code> | Parâmetro | — |
| <code>EmptyColumnTemplate</code> | <code>RenderFragment</code> | Slot | — |
| <code>Items</code> | <code>IEnumerable&lt;TCard&gt;</code> | Parâmetro | — |
| <code>ItemsChanged</code> | <code>EventCallback&lt;IEnumerable&lt;TCard&gt;&gt;</code> | Evento | — |
| <code>OnAddCard</code> | <code>EventCallback&lt;KanbanColumn&gt;</code> | Evento | — |
| <code>QuickFilters</code> | <code>IEnumerable&lt;KanbanQuickFilter&lt;TCard&gt;&gt;</code> | Parâmetro | — |
| <code>Schema</code> | <code>KanbanSchema&lt;TCard&gt;</code> | Parâmetro | — |
| <code>SearchPlaceholder</code> | <code>string</code> | Parâmetro | — |
| <code>SearchSelector</code> | <code>Func&lt;TCard, string&gt;</code> | Parâmetro | — |
| <code>ShowCardAge</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowCount</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowSearch</code> | <code>bool</code> | Parâmetro | — |
| <code>SwimlaneSelector</code> | <code>Func&lt;TCard, string&gt;</code> | Parâmetro | — |
| <code>SwimlaneSetter</code> | <code>Action&lt;TCard, string&gt;</code> | Parâmetro | — |
| <code>Swimlanes</code> | <code>IEnumerable&lt;KanbanSwimlane&gt;</code> | Parâmetro | — |
| <code>SwimlanesCollapsible</code> | <code>bool</code> | Parâmetro | — |
| <code>WipLimitMode</code> | <code>WipLimitMode</code> | Parâmetro | — · <code>Warn</code>, <code>Enforce</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniKanbanForm

Edição de cartão · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/OmniKanbanForm.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/KanbanFormPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniKanbanFormTests.cs)

<details>
<summary>Consultar contrato (23 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AddCard</code> | <code>EventCallback&lt;KanbanColumn&gt;</code> | Evento | — |
| <code>BoardClass</code> | <code>string</code> | Parâmetro | — |
| <code>BoardStyle</code> | <code>string</code> | Parâmetro | — |
| <code>CardClick</code> | <code>EventCallback&lt;TItem&gt;</code> | Evento | — |
| <code>CardMoved</code> | <code>EventCallback&lt;KanbanCardMovedEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>CardTemplate</code> | <code>RenderFragment&lt;TItem&gt;</code> | Slot | — |
| <code>ColumnFactory</code> | <code>Func&lt;KanbanColumn, TItem&gt;</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>EditorSchema</code> | <code>EntityEditorSchema&lt;TItem, TKey&gt;</code> | Parâmetro obrigatório | — |
| <code>Items</code> | <code>IList&lt;TItem&gt;</code> | Parâmetro obrigatório | — |
| <code>ItemsChanged</code> | <code>EventCallback&lt;IList&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>KanbanSchema</code> | <code>KanbanSchema&lt;TItem&gt;</code> | Parâmetro obrigatório | — |
| <code>MaximumItems</code> | <code>int</code> | Parâmetro | — |
| <code>MinimumItems</code> | <code>int</code> | Parâmetro | — |
| <code>OperationCompleted</code> | <code>EventCallback&lt;EntityEditorOperationEventArgs&lt;TItem, TKey&gt;&gt;</code> | Evento | — |
| <code>OperationFailed</code> | <code>EventCallback&lt;EntityEditorOperationFailedEventArgs&lt;TItem, TKey&gt;&gt;</code> | Evento | — |
| <code>Provider</code> | <code>IOmniEntityMutationProvider&lt;TItem, TKey&gt;</code> | Parâmetro | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>RefreshRequested</code> | <code>EventCallback</code> | Evento | — |
| <code>ToolbarContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniMonthView

Agenda mensal · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Scheduler/OmniMonthView.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/SchedulerPage.razor)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Icon</code> | <code>string</code> | Parâmetro | <code>grid</code> |
| <code>MaxAppointmentsInSlot</code> | <code>int</code> | Parâmetro | <code>3</code> |
| <code>MoreText</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniMultiDayView

Agenda de vários dias · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Scheduler/OmniMultiDayView.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/SchedulerPage.razor)

<details>
<summary>Consultar contrato (12 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AdvanceDays</code> | <code>int</code> | Parâmetro | <code>1</code> |
| <code>EndTime</code> | <code>TimeSpan</code> | Parâmetro | — |
| <code>HeaderFormat</code> | <code>string</code> | Parâmetro | <code>ddd</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | <code>columns</code> |
| <code>MinutesPerSlot</code> | <code>int</code> | Parâmetro | <code>30</code> |
| <code>NumberOfDays</code> | <code>int</code> | Parâmetro | <code>2</code> |
| <code>StartTime</code> | <code>TimeSpan</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>TimeFormat</code> | <code>string</code> | Parâmetro | <code>HH:mm</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniPivotColumn

Dimensão de coluna · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Pivot/OmniPivotColumn.cs) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/PivotGridPage.razor)

<details>
<summary>Consultar contrato (3 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Width</code> | <code>string</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Value</code> | <code>Func&lt;TItem, object&gt;</code> | Parâmetro obrigatório | — |

</details>


## OmniPivotGrid

Tabela dinâmica · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Pivot/OmniPivotGrid.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/PivotGridPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniPivotGridTests.cs)

<details>
<summary>Consultar contrato (13 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AllowDrillDown</code> | <code>bool</code> | Parâmetro | — |
| <code>Columns</code> | <code>RenderFragment</code> | Slot | — |
| <code>Data</code> | <code>IReadOnlyList&lt;TItem&gt;</code> | Parâmetro | — |
| <code>EmptyText</code> | <code>string</code> | Parâmetro | — |
| <code>GrandTotalText</code> | <code>string</code> | Parâmetro | — |
| <code>Rows</code> | <code>RenderFragment</code> | Slot | — |
| <code>ShowColumnTotals</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowRowTotals</code> | <code>bool</code> | Parâmetro | — |
| <code>TotalsText</code> | <code>string</code> | Parâmetro | — |
| <code>Values</code> | <code>RenderFragment</code> | Slot | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniPivotRow

Dimensão de linha · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Pivot/OmniPivotRow.cs) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/PivotGridPage.razor)

<details>
<summary>Consultar contrato (2 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Value</code> | <code>Func&lt;TItem, object&gt;</code> | Parâmetro obrigatório | — |

</details>


## OmniPivotValue

Medida agregada · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Pivot/OmniPivotValue.cs) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/PivotGridPage.razor)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Aggregate</code> | <code>AggregateFunction</code> | Parâmetro | — · <code>Sum</code>, <code>Average</code>, <code>Count</code>, <code>Min</code>, <code>Max</code> |
| <code>Align</code> | <code>string</code> | Parâmetro | — |
| <code>FormatString</code> | <code>string</code> | Parâmetro | — |
| <code>Template</code> | <code>RenderFragment&lt;object&gt;</code> | Slot | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Value</code> | <code>Func&lt;TItem, object&gt;</code> | Parâmetro obrigatório | — |

</details>


## OmniScheduler

Agendamentos · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Scheduler/OmniScheduler.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/SchedulerPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniSchedulerTests.cs)

<details>
<summary>Consultar contrato (32 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AppointmentMouseEnter</code> | <code>EventCallback&lt;SchedulerAppointmentMouseEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>AppointmentMouseLeave</code> | <code>EventCallback&lt;SchedulerAppointmentMouseEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>AppointmentMove</code> | <code>EventCallback&lt;SchedulerAppointmentMoveEventArgs&gt;</code> | Evento | — |
| <code>AppointmentRender</code> | <code>Action&lt;SchedulerAppointmentRenderEventArgs&lt;TItem&gt;&gt;</code> | Parâmetro | — |
| <code>AppointmentSelect</code> | <code>EventCallback&lt;SchedulerAppointmentSelectEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Culture</code> | <code>CultureInfo</code> | Parâmetro | — |
| <code>Data</code> | <code>IEnumerable&lt;TItem&gt;</code> | Parâmetro | — |
| <code>Date</code> | <code>DateTime</code> | Parâmetro | — |
| <code>DateChanged</code> | <code>EventCallback&lt;DateTime&gt;</code> | Evento | — |
| <code>DaySelect</code> | <code>EventCallback&lt;SchedulerDaySelectEventArgs&gt;</code> | Evento | — |
| <code>Height</code> | <code>string</code> | Parâmetro | — |
| <code>LoadData</code> | <code>EventCallback&lt;SchedulerLoadDataEventArgs&gt;</code> | Evento | — |
| <code>MonthSelect</code> | <code>EventCallback&lt;SchedulerMonthSelectEventArgs&gt;</code> | Evento | — |
| <code>MoreSelect</code> | <code>EventCallback&lt;SchedulerMoreSelectEventArgs&gt;</code> | Evento | — |
| <code>NavigationTemplate</code> | <code>RenderFragment</code> | Slot | — |
| <code>NextText</code> | <code>string</code> | Parâmetro | — |
| <code>PrevText</code> | <code>string</code> | Parâmetro | — |
| <code>Schema</code> | <code>SchedulerSchema&lt;TItem&gt;</code> | Parâmetro obrigatório | — |
| <code>SelectedIndex</code> | <code>int</code> | Parâmetro | — |
| <code>ShowDateTitle</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowHeader</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowNavigationButtons</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowTodayButton</code> | <code>bool</code> | Parâmetro | — |
| <code>SlotRender</code> | <code>Action&lt;SchedulerSlotRenderEventArgs&gt;</code> | Parâmetro | — |
| <code>SlotSelect</code> | <code>EventCallback&lt;SchedulerSlotSelectEventArgs&gt;</code> | Evento | — |
| <code>Template</code> | <code>RenderFragment&lt;TItem&gt;</code> | Slot | — |
| <code>TodaySelect</code> | <code>EventCallback&lt;SchedulerTodaySelectEventArgs&gt;</code> | Evento | — |
| <code>TodayText</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniSchedulerForm

Edição de compromisso · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Scheduler/OmniSchedulerForm.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/SchedulerFormPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniSchedulerFormTests.cs)

<details>
<summary>Consultar contrato (33 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AppointmentMouseEnter</code> | <code>EventCallback&lt;SchedulerAppointmentMouseEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>AppointmentMouseLeave</code> | <code>EventCallback&lt;SchedulerAppointmentMouseEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>AppointmentMove</code> | <code>EventCallback&lt;SchedulerAppointmentMoveEventArgs&gt;</code> | Evento | — |
| <code>AppointmentRender</code> | <code>Action&lt;SchedulerAppointmentRenderEventArgs&lt;TItem&gt;&gt;</code> | Parâmetro | — |
| <code>AppointmentSelect</code> | <code>EventCallback&lt;SchedulerAppointmentSelectEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>AppointmentTemplate</code> | <code>RenderFragment&lt;TItem&gt;</code> | Slot | — |
| <code>Date</code> | <code>DateTime</code> | Parâmetro | — |
| <code>DateChanged</code> | <code>EventCallback&lt;DateTime&gt;</code> | Evento | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>EditorSchema</code> | <code>EntityEditorSchema&lt;TItem, TKey&gt;</code> | Parâmetro obrigatório | — |
| <code>Items</code> | <code>IList&lt;TItem&gt;</code> | Parâmetro obrigatório | — |
| <code>ItemsChanged</code> | <code>EventCallback&lt;IList&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>LoadData</code> | <code>EventCallback&lt;SchedulerLoadDataEventArgs&gt;</code> | Evento | — |
| <code>MaximumItems</code> | <code>int</code> | Parâmetro | — |
| <code>MinimumItems</code> | <code>int</code> | Parâmetro | — |
| <code>NavigationTemplate</code> | <code>RenderFragment</code> | Slot | — |
| <code>OperationCompleted</code> | <code>EventCallback&lt;EntityEditorOperationEventArgs&lt;TItem, TKey&gt;&gt;</code> | Evento | — |
| <code>OperationFailed</code> | <code>EventCallback&lt;EntityEditorOperationFailedEventArgs&lt;TItem, TKey&gt;&gt;</code> | Evento | — |
| <code>Provider</code> | <code>IOmniEntityMutationProvider&lt;TItem, TKey&gt;</code> | Parâmetro | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>RefreshRequested</code> | <code>EventCallback</code> | Evento | — |
| <code>SchedulerClass</code> | <code>string</code> | Parâmetro | — |
| <code>SchedulerSchema</code> | <code>SchedulerSchema&lt;TItem&gt;</code> | Parâmetro obrigatório | — |
| <code>SchedulerStyle</code> | <code>string</code> | Parâmetro | — |
| <code>SelectedIndex</code> | <code>int</code> | Parâmetro | — |
| <code>SlotFactory</code> | <code>Func&lt;SchedulerSlotSelectEventArgs, TItem&gt;</code> | Parâmetro | — |
| <code>SlotRender</code> | <code>Action&lt;SchedulerSlotRenderEventArgs&gt;</code> | Parâmetro | — |
| <code>SlotSelect</code> | <code>EventCallback&lt;SchedulerSlotSelectEventArgs&gt;</code> | Evento | — |
| <code>ToolbarContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Views</code> | <code>RenderFragment</code> | Slot | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniTree

Árvore · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Tree/OmniTree.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/TreePage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniTreeTests.cs)

<details>
<summary>Consultar contrato (16 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AllowCheckChildren</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>AllowCheckParents</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>AllowCheckboxes</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>CheckedValues</code> | <code>IEnumerable&lt;object&gt;</code> | Parâmetro | — |
| <code>CheckedValuesChanged</code> | <code>EventCallback&lt;IEnumerable&lt;object&gt;&gt;</code> | Evento | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Collapsed</code> | <code>EventCallback&lt;TreeEventArgs&gt;</code> | Evento | — |
| <code>Data</code> | <code>IEnumerable</code> | Parâmetro | — |
| <code>Expand</code> | <code>EventCallback&lt;TreeExpandEventArgs&gt;</code> | Evento | — |
| <code>Expanded</code> | <code>EventCallback&lt;TreeEventArgs&gt;</code> | Evento | — |
| <code>SelectionChanged</code> | <code>EventCallback&lt;TreeEventArgs&gt;</code> | Evento | — |
| <code>Value</code> | <code>object</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;object&gt;</code> | Evento | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniTreeGrid

Grade hierárquica · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/OmniTreeGrid.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/TreeGridPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniTreeGridTests.cs)

<details>
<summary>Consultar contrato (33 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Children</code> | <code>Func&lt;TItem, IEnumerable&lt;TItem&gt;&gt;</code> | Parâmetro | — |
| <code>ChildrenProvider</code> | <code>HierarchyChildrenProvider&lt;TItem&gt;</code> | Parâmetro | — |
| <code>CollapseText</code> | <code>string</code> | Parâmetro | — |
| <code>Columns</code> | <code>RenderFragment</code> | Slot | — |
| <code>EmptyTemplate</code> | <code>RenderFragment</code> | Slot | — |
| <code>EmptyText</code> | <code>string</code> | Parâmetro | — |
| <code>ExpandOnRowDoubleClick</code> | <code>bool</code> | Parâmetro | — |
| <code>ExpandText</code> | <code>string</code> | Parâmetro | — |
| <code>ExpandedKeys</code> | <code>IReadOnlyCollection&lt;object&gt;</code> | Parâmetro | — |
| <code>ExpandedKeysChanged</code> | <code>EventCallback&lt;IReadOnlyCollection&lt;object&gt;&gt;</code> | Evento | — |
| <code>HasChildren</code> | <code>Func&lt;TItem, bool&gt;</code> | Parâmetro | — |
| <code>IndentSize</code> | <code>int</code> | Parâmetro | — |
| <code>InitiallyExpanded</code> | <code>Func&lt;TItem, bool&gt;</code> | Parâmetro | — |
| <code>Items</code> | <code>IEnumerable&lt;TItem&gt;</code> | Parâmetro | — |
| <code>KeySelector</code> | <code>Func&lt;TItem, object&gt;</code> | Parâmetro | — |
| <code>LimitReachedText</code> | <code>string</code> | Parâmetro | — |
| <code>LoadErrorText</code> | <code>string</code> | Parâmetro | — |
| <code>LoadFailed</code> | <code>EventCallback&lt;Exception&gt;</code> | Evento | — |
| <code>MaxCachedItems</code> | <code>int</code> | Parâmetro | — |
| <code>MaxCachedNodes</code> | <code>int</code> | Parâmetro | — |
| <code>MaxChildrenPerNode</code> | <code>int</code> | Parâmetro | — |
| <code>MaxConcurrentLoads</code> | <code>int</code> | Parâmetro | — |
| <code>MaxDepth</code> | <code>int</code> | Parâmetro | — |
| <code>MaxVisibleRows</code> | <code>int</code> | Parâmetro | — |
| <code>RetryText</code> | <code>string</code> | Parâmetro | — |
| <code>RowClass</code> | <code>Func&lt;TItem, string&gt;</code> | Parâmetro | — |
| <code>RowSelected</code> | <code>EventCallback&lt;TItem&gt;</code> | Evento | — |
| <code>SelectedItem</code> | <code>TItem</code> | Parâmetro | — |
| <code>SelectedItemChanged</code> | <code>EventCallback&lt;TItem&gt;</code> | Evento | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniTreeGridColumn

Coluna hierárquica · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/OmniTreeGridColumn.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/TreeGridPage.razor)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Align</code> | <code>TreeGridColumnAlign</code> | Parâmetro | — · <code>Start</code>, <code>Center</code>, <code>End</code> |
| <code>IsHierarchyAnchor</code> | <code>bool</code> | Parâmetro | — |
| <code>Property</code> | <code>Func&lt;TItem, object&gt;</code> | Parâmetro | — |
| <code>Template</code> | <code>RenderFragment&lt;TItem&gt;</code> | Slot | — |
| <code>TextSelector</code> | <code>Func&lt;TItem, string&gt;</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Width</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniTreeItem

Nó da árvore · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Tree/OmniTreeItem.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/TreePage.razor)

<details>
<summary>Consultar contrato (12 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Checkable</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Expanded</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>HasChildren</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>Selected</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Template</code> | <code>RenderFragment&lt;OmniTreeItem&gt;</code> | Slot | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Value</code> | <code>object</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniTreeLevel

Configuração por nível · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Tree/OmniTreeLevel.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/TreePage.razor)

<details>
<summary>Consultar contrato (8 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Checkable</code> | <code>Func&lt;object, bool&gt;</code> | Parâmetro | — |
| <code>Children</code> | <code>Func&lt;object, IEnumerable&gt;</code> | Parâmetro | — |
| <code>Expanded</code> | <code>Func&lt;object, bool&gt;</code> | Parâmetro | — |
| <code>HasChildren</code> | <code>Func&lt;object, bool&gt;</code> | Parâmetro | — |
| <code>Icon</code> | <code>Func&lt;object, string&gt;</code> | Parâmetro | — |
| <code>Selected</code> | <code>Func&lt;object, bool&gt;</code> | Parâmetro | — |
| <code>Template</code> | <code>RenderFragment&lt;OmniTreeItem&gt;</code> | Slot | — |
| <code>Text</code> | <code>Func&lt;object, string&gt;</code> | Parâmetro | — |

</details>


## OmniVirtualize

Lista virtualizada · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/OmniVirtualize.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/VirtualizePage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniVirtualizeTests.cs)

<details>
<summary>Consultar contrato (13 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>DefaultEmptyText</code> | <code>string</code> | Parâmetro | — |
| <code>EmptyContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Height</code> | <code>string</code> | Parâmetro | — |
| <code>ItemContent</code> | <code>RenderFragment&lt;TItem&gt;</code> | Slot obrigatório | — |
| <code>ItemSize</code> | <code>float</code> | Parâmetro | — |
| <code>Items</code> | <code>ICollection&lt;TItem&gt;</code> | Parâmetro | — |
| <code>ItemsProvider</code> | <code>ItemsProviderDelegate&lt;TItem&gt;</code> | Parâmetro | — |
| <code>OverscanCount</code> | <code>int</code> | Parâmetro | — |
| <code>Placeholder</code> | <code>RenderFragment&lt;PlaceholderContext&gt;</code> | Slot | — |
| <code>SpacerElement</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniWeekView

Agenda semanal · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Scheduler/OmniWeekView.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/SchedulerPage.razor)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>EndTime</code> | <code>TimeSpan</code> | Parâmetro | — |
| <code>HeaderFormat</code> | <code>string</code> | Parâmetro | <code>ddd</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | <code>calendar</code> |
| <code>MinutesPerSlot</code> | <code>int</code> | Parâmetro | <code>30</code> |
| <code>StartTime</code> | <code>TimeSpan</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>TimeFormat</code> | <code>string</code> | Parâmetro | <code>HH:mm</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniWorkflowDesigner

Editor de fluxos · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Diagram/OmniWorkflowDesigner.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/WorkflowDesignerPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Data/OmniWorkflowDesignerTests.cs)

<details>
<summary>Consultar contrato (40 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>CanvasClass</code> | <code>string</code> | Parâmetro | — |
| <code>CanvasStyle</code> | <code>string</code> | Parâmetro | — |
| <code>ConnectionFactory</code> | <code>Func&lt;DiagramConnectEventArgs, DiagramEdge&gt;</code> | Parâmetro | — |
| <code>Edges</code> | <code>IReadOnlyList&lt;DiagramEdge&gt;</code> | Parâmetro | — |
| <code>EdgesChanged</code> | <code>EventCallback&lt;IReadOnlyList&lt;DiagramEdge&gt;&gt;</code> | Evento | — |
| <code>EmptyContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>FitOnMount</code> | <code>bool</code> | Parâmetro | — |
| <code>InspectorAriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>InspectorChanged</code> | <code>EventCallback&lt;PropertyGridChangedEventArgs&lt;TNode&gt;&gt;</code> | Evento | — |
| <code>InspectorEmptyContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>InspectorEmptyText</code> | <code>string</code> | Parâmetro | — |
| <code>InspectorSchema</code> | <code>DataFormSchema&lt;TNode&gt;</code> | Parâmetro | — |
| <code>InspectorTitle</code> | <code>string</code> | Parâmetro | — |
| <code>MaximumHistory</code> | <code>int</code> | Parâmetro | — |
| <code>NodeTemplate</code> | <code>RenderFragment&lt;DiagramNode&gt;</code> | Slot | — |
| <code>Nodes</code> | <code>IReadOnlyList&lt;DiagramNode&gt;</code> | Parâmetro | — |
| <code>NodesChanged</code> | <code>EventCallback&lt;IReadOnlyList&lt;DiagramNode&gt;&gt;</code> | Evento | — |
| <code>OnConnect</code> | <code>EventCallback&lt;DiagramConnectEventArgs&gt;</code> | Evento | — |
| <code>OnExternalDrop</code> | <code>EventCallback&lt;DiagramExternalDropEventArgs&gt;</code> | Evento | — |
| <code>PaletteAriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>PaletteContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>RedoText</code> | <code>string</code> | Parâmetro | — |
| <code>RunState</code> | <code>DiagramRunState</code> | Parâmetro | — |
| <code>Selection</code> | <code>DiagramSelection</code> | Parâmetro | — |
| <code>SelectionChanged</code> | <code>EventCallback&lt;DiagramSelection&gt;</code> | Evento | — |
| <code>ShowAutoLayout</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowControls</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowMinimap</code> | <code>bool</code> | Parâmetro | — |
| <code>ToolbarAriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>ToolbarContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>UndoText</code> | <code>string</code> | Parâmetro | — |
| <code>UpdateNode</code> | <code>Func&lt;DiagramNode, TNode, DiagramNode&gt;</code> | Parâmetro | — |
| <code>ValidationTitle</code> | <code>string</code> | Parâmetro | — |
| <code>Validator</code> | <code>Func&lt;IReadOnlyList&lt;DiagramNode&gt;, IReadOnlyList&lt;DiagramEdge&gt;, IReadOnlyList&lt;string&gt;&gt;</code> | Parâmetro | — |
| <code>Viewport</code> | <code>DiagramViewport</code> | Parâmetro | — |
| <code>ViewportChanged</code> | <code>EventCallback&lt;DiagramViewport&gt;</code> | Evento | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniYearPlannerView

Planejamento anual · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Scheduler/OmniYearPlannerView.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/SchedulerPage.razor)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Icon</code> | <code>string</code> | Parâmetro | <code>grid</code> |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>StartMonth</code> | <code>Month</code> | Parâmetro | <code>January</code> · <code>January</code>, <code>February</code>, <code>March</code>, <code>April</code>, <code>May</code>, <code>June</code>, <code>July</code>, <code>August</code>, <code>September</code>, <code>October</code>, <code>November</code>, <code>December</code> |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniYearTimelineView

Linha do tempo anual · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Scheduler/OmniYearTimelineView.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/SchedulerPage.razor)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Icon</code> | <code>string</code> | Parâmetro | <code>trending-up</code> |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>StartMonth</code> | <code>Month</code> | Parâmetro | <code>January</code> · <code>January</code>, <code>February</code>, <code>March</code>, <code>April</code>, <code>May</code>, <code>June</code>, <code>July</code>, <code>August</code>, <code>September</code>, <code>October</code>, <code>November</code>, <code>December</code> |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniYearView

Agenda anual · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Data/Scheduler/OmniYearView.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/SchedulerPage.razor)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Icon</code> | <code>string</code> | Parâmetro | <code>calendar</code> |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>StartMonth</code> | <code>Month</code> | Parâmetro | <code>January</code> · <code>January</code>, <code>February</code>, <code>March</code>, <code>April</code>, <code>May</code>, <code>June</code>, <code>July</code>, <code>August</code>, <code>September</code>, <code>October</code>, <code>November</code>, <code>December</code> |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>
