## Navegação

[Todas as categorias](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo) · [Como ler a API](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo#leitura-da-api)

| Componente | Finalidade |
|---|---|
| [OmniBreadcrumb](#omnibreadcrumb) | Caminho hierárquico |
| [OmniExitPrompt](#omniexitprompt) | Confirmação de saída |
| [OmniGlobalSearch](#omniglobalsearch) | Busca global |
| [OmniHotkey](#omnihotkey) | Atalho de teclado |
| [OmniMenuBar](#omnimenubar) | Barra de menus |
| [OmniMenuBarItem](#omnimenubaritem) | Item da barra |
| [OmniPagination](#omnipagination) | Paginação |
| [OmniPanelMenu](#omnipanelmenu) | Menu lateral |
| [OmniPanelMenuItem](#omnipanelmenuitem) | Item lateral |
| [OmniPanelMenuSection](#omnipanelmenusection) | Seção do menu |
| [OmniSegmentedControl](#omnisegmentedcontrol) | Controle segmentado |
| [OmniStep](#omnistep) | Etapa |
| [OmniStepper](#omnistepper) | Sequência de etapas |
| [OmniTabItem](#omnitabitem) | Aba |
| [OmniTabs](#omnitabs) | Grupo de abas |

## OmniBreadcrumb

Caminho hierárquico · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Navigation/OmniBreadcrumb.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/BreadcrumbPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Navigation/OmniBreadcrumbTests.cs)

<details>
<summary>Consultar contrato (4 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Items</code> | <code>IEnumerable&lt;Item&gt;</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniExitPrompt

Confirmação de saída · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Navigation/OmniExitPrompt.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/ExitPromptPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Navigation/OmniExitPromptTests.cs)

<details>
<summary>Consultar contrato (9 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>CancelText</code> | <code>string</code> | Parâmetro | — |
| <code>ConfirmText</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>UseNativePrompt</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>When</code> | <code>Func&lt;bool&gt;</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniGlobalSearch

Busca global · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Navigation/OmniGlobalSearch.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/GlobalSearchPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Navigation/OmniGlobalSearchTests.cs)

<details>
<summary>Consultar contrato (23 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>ClearText</code> | <code>string</code> | Parâmetro | — |
| <code>Debounce</code> | <code>int</code> | Parâmetro | <code>250</code> |
| <code>EmptyText</code> | <code>string</code> | Parâmetro | — |
| <code>ErrorText</code> | <code>string</code> | Parâmetro | — |
| <code>HintText</code> | <code>string</code> | Parâmetro | — |
| <code>InitialContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Items</code> | <code>IEnumerable&lt;GlobalSearchResult&gt;</code> | Parâmetro | — |
| <code>LoadingText</code> | <code>string</code> | Parâmetro | — |
| <code>MaxResults</code> | <code>int</code> | Parâmetro | <code>50</code> |
| <code>MinQueryLength</code> | <code>int</code> | Parâmetro | <code>2</code> |
| <code>NavigateOnSelect</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>Query</code> | <code>string</code> | Parâmetro | — |
| <code>QueryChanged</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>ResultSelected</code> | <code>EventCallback&lt;GlobalSearchResult&gt;</code> | Evento | — |
| <code>ResultTemplate</code> | <code>RenderFragment&lt;GlobalSearchResult&gt;</code> | Slot | — |
| <code>SearchFailed</code> | <code>EventCallback&lt;Exception&gt;</code> | Evento | — |
| <code>SearchProvider</code> | <code>GlobalSearchProvider</code> | Parâmetro | — |
| <code>ShowAllWhenEmpty</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniHotkey

Atalho de teclado · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Navigation/OmniHotkey.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/HotkeysPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Navigation/OmniHotkeyTests.cs)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Combo</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Key</code> | <code>string</code> | Parâmetro | — |
| <code>Modifiers</code> | <code>Modifier</code> | Parâmetro | <code>None</code> · <code>None</code>, <code>Ctrl</code>, <code>Alt</code>, <code>Shift</code>, <code>Meta</code> |
| <code>OnPressed</code> | <code>EventCallback&lt;KeyboardEventArgs&gt;</code> | Evento | — |
| <code>PreventDefault</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>StopPropagation</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniMenuBar

Barra de menus · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Navigation/OmniMenuBar.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/MenuBarPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Navigation/OmniMenuBarTests.cs)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Aux</code> | <code>RenderFragment</code> | Slot | — |
| <code>Trigger</code> | <code>MenuTrigger</code> | Parâmetro | <code>Click</code> · <code>Hover</code>, <code>Click</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniMenuBarItem

Item da barra · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Navigation/OmniMenuBarItem.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/MenuBarPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Navigation/OmniMenuBarItemTests.cs)

<details>
<summary>Consultar contrato (21 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ChildrenLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Count</code> | <code>int</code> | Parâmetro | — |
| <code>Description</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>DropdownContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>FooterKbd</code> | <code>string</code> | Parâmetro | — |
| <code>FooterPath</code> | <code>string</code> | Parâmetro | — |
| <code>FooterText</code> | <code>string</code> | Parâmetro | — |
| <code>GroupLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>Match</code> | <code>NavLinkMatch</code> | Parâmetro | <code>Prefix</code> · <code>Prefix</code>, <code>All</code> |
| <code>Meta</code> | <code>string</code> | Parâmetro | — |
| <code>MetaKind</code> | <code>MenuMetaKind</code> | Parâmetro | <code>Neutral</code> · <code>Neutral</code>, <code>Accent</code>, <code>Good</code>, <code>Warn</code>, <code>Danger</code> |
| <code>OnClick</code> | <code>EventCallback</code> | Evento | — |
| <code>OnFooter</code> | <code>EventCallback</code> | Evento | — |
| <code>Path</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | <code></code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniPagination

Paginação · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Navigation/OmniPagination.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/PaginationPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Navigation/OmniPaginationTests.cs)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Compact</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>CurrentPage</code> | <code>int</code> | Parâmetro | <code>0</code> |
| <code>CurrentPageChanged</code> | <code>EventCallback&lt;int&gt;</code> | Evento | — |
| <code>MaxVisible</code> | <code>int</code> | Parâmetro | <code>7</code> |
| <code>PageSize</code> | <code>int</code> | Parâmetro | <code>10</code> |
| <code>ShowSummary</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>TotalCount</code> | <code>int</code> | Parâmetro | <code>0</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniPanelMenu

Menu lateral · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Navigation/OmniPanelMenu.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/PanelMenuPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Navigation/OmniPanelMenuTests.cs)

<details>
<summary>Consultar contrato (5 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>SectionLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniPanelMenuItem

Item lateral · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Navigation/OmniPanelMenuItem.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/PanelMenuPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Navigation/OmniPanelMenuItemTests.cs)

<details>
<summary>Consultar contrato (16 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Count</code> | <code>int</code> | Parâmetro | — |
| <code>CountKind</code> | <code>MenuMetaKind</code> | Parâmetro | <code>Neutral</code> · <code>Neutral</code>, <code>Accent</code>, <code>Good</code>, <code>Warn</code>, <code>Danger</code> |
| <code>CountText</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Expanded</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ExpandedChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>Match</code> | <code>NavLinkMatch</code> | Parâmetro | <code>Prefix</code> · <code>Prefix</code>, <code>All</code> |
| <code>OnClick</code> | <code>EventCallback</code> | Evento | — |
| <code>Path</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | <code></code> |
| <code>TextContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniPanelMenuSection

Seção do menu · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Navigation/OmniPanelMenuSection.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Wireframes/Wf10Hybrid.razor)

<details>
<summary>Consultar contrato (5 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Label</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniSegmentedControl

Controle segmentado · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Navigation/OmniSegmentedControl.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/SegmentedPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Navigation/OmniSegmentedControlTests.cs)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Items</code> | <code>IEnumerable&lt;Item&lt;TValue&gt;&gt;</code> | Parâmetro | — |
| <code>Value</code> | <code>TValue</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;TValue&gt;</code> | Evento | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniStep

Etapa · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Navigation/OmniStep.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/StepperPage.razor)

<details>
<summary>Consultar contrato (9 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Description</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>Optional</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Title</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniStepper

Sequência de etapas · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Navigation/OmniStepper.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/StepperPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Navigation/OmniStepperTests.cs)

<details>
<summary>Consultar contrato (11 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ActiveStep</code> | <code>int</code> | Parâmetro | <code>0</code> |
| <code>ActiveStepChanged</code> | <code>EventCallback&lt;int&gt;</code> | Evento | — |
| <code>CompleteText</code> | <code>string</code> | Parâmetro | — |
| <code>Linear</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>NextText</code> | <code>string</code> | Parâmetro | — |
| <code>OnComplete</code> | <code>EventCallback</code> | Evento | — |
| <code>PrevText</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniTabItem

Aba · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Navigation/OmniTabItem.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/TabsPage.razor)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniTabs

Grupo de abas · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Navigation/OmniTabs.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/TabsPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Navigation/OmniTabsTests.cs)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ActiveIndex</code> | <code>int</code> | Parâmetro | <code>-1</code> |
| <code>ActiveIndexChanged</code> | <code>EventCallback&lt;int&gt;</code> | Evento | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>
