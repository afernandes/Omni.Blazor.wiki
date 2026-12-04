## Layout e aparência

[Todas as categorias](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo) · [Como ler a API](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo#leitura-da-api)

| Componente | Finalidade |
|---|---|
| [OmniAppBar](#omniappbar) | Barra da aplicação |
| [OmniAppearanceToggle](#omniappearancetoggle) | Alternância de aparência |
| [OmniAuthLayout](#omniauthlayout) | Estrutura de autenticação |
| [OmniBanner](#omnibanner) | Faixa de aviso |
| [OmniBento](#omnibento) | Grade de blocos |
| [OmniBentoItem](#omnibentoitem) | Bloco da grade |
| [OmniBrand](#omnibrand) | Marca |
| [OmniBreakpointProvider](#omnibreakpointprovider) | Provedor de largura responsiva |
| [OmniCol](#omnicol) | Coluna |
| [OmniContainer](#omnicontainer) | Contêiner |
| [OmniCulturePicker](#omniculturepicker) | Seleção de cultura |
| [OmniCultureScope](#omniculturescope) | Cultura de uma região |
| [OmniDrawer](#omnidrawer) | Painel lateral |
| [OmniDrawerToggle](#omnidrawertoggle) | Acionador do painel |
| [OmniFooter](#omnifooter) | Rodapé |
| [OmniHidden](#omnihidden) | Visibilidade responsiva |
| [OmniLayout](#omnilayout) | Estrutura da página |
| [OmniMain](#omnimain) | Conteúdo principal |
| [OmniMasonry](#omnimasonry) | Colunas de alturas variáveis |
| [OmniMediaQuery](#omnimediaquery) | Consulta de mídia |
| [OmniPaneHeader](#omnipaneheader) | Cabeçalho de painel |
| [OmniPaneToolbar](#omnipanetoolbar) | Ações do painel |
| [OmniParallax](#omniparallax) | Efeito de paralaxe |
| [OmniParallaxLayer](#omniparallaxlayer) | Camada de paralaxe |
| [OmniRow](#omnirow) | Linha |
| [OmniSplitAsideLabel](#omnisplitasidelabel) | Rótulo da área lateral |
| [OmniSplitView](#omnisplitview) | Visualização dividida |
| [OmniSplitter](#omnisplitter) | Divisor redimensionável |
| [OmniSplitterPane](#omnisplitterpane) | Painel redimensionável |
| [OmniStack](#omnistack) | Sequência de elementos |
| [OmniSwipeArea](#omniswipearea) | Gestos de deslizar |
| [OmniTheme](#omnitheme) | Inicialização do tema |
| [OmniThemePicker](#omnithemepicker) | Seletor de tema |
| [OmniToolBar](#omnitoolbar) | Barra de ferramentas |

## OmniAppBar

Barra da aplicação · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniAppBar.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Wireframes/Wf01AppBarOnly.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniAppBarTests.cs)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Bordered</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ElevateOnScroll</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Elevated</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Fixed</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>HideOnScroll</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Position</code> | <code>BarPosition</code> | Parâmetro | <code>Top</code> · <code>Top</code>, <code>Bottom</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniAppearanceToggle

Alternância de aparência · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniAppearanceToggle.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Foundations/AppearanceTogglePage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniAppearanceToggleTests.cs)

<details>
<summary>Consultar contrato (15 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>ButtonVariant</code> | <code>ButtonVariant</code> | Parâmetro | <code>Default</code> · <code>Default</code>, <code>Primary</code>, <code>Ghost</code>, <code>Danger</code>, <code>Link</code> |
| <code>DarkIcon</code> | <code>string</code> | Parâmetro | <code>moon</code> |
| <code>DarkLabel</code> | <code>string</code> | Parâmetro | — |
| <code>LightIcon</code> | <code>string</code> | Parâmetro | <code>sun</code> |
| <code>LightLabel</code> | <code>string</code> | Parâmetro | — |
| <code>OnModeChanged</code> | <code>EventCallback&lt;ThemeMode&gt;</code> | Evento | — |
| <code>ShowLabels</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>SystemIcon</code> | <code>string</code> | Parâmetro | <code>monitor</code> |
| <code>SystemLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Variant</code> | <code>AppearanceToggleVariant</code> | Parâmetro | <code>Dropdown</code> · <code>Dropdown</code>, <code>Segmented</code>, <code>Cycle</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniAuthLayout

Estrutura de autenticação · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniAuthLayout.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Layout/AuthLayoutPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniAuthLayoutTests.cs)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Brand</code> | <code>RenderFragment</code> | Slot | — |
| <code>Decor</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniBanner

Faixa de aviso · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniBanner.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Layout/BannerPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniBannerTests.cs)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Actions</code> | <code>RenderFragment</code> | Slot | — |
| <code>Dismissible</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>OnClosed</code> | <code>EventCallback</code> | Evento | — |
| <code>Severity</code> | <code>NotificationSeverity</code> | Parâmetro | <code>Info</code> · <code>Info</code>, <code>Success</code>, <code>Warning</code>, <code>Error</code> |
| <code>Sticky</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniBento

Grade de blocos · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniBento.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/BentoPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniBentoTests.cs)

<details>
<summary>Consultar contrato (17 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AlignItems</code> | <code>StackAlign</code> | Parâmetro | <code>Stretch</code> · <code>Start</code>, <code>Center</code>, <code>End</code>, <code>Stretch</code>, <code>Baseline</code> |
| <code>Columns</code> | <code>int</code> | Parâmetro | <code>12</code> |
| <code>ColumnsLg</code> | <code>int</code> | Parâmetro | — |
| <code>ColumnsMd</code> | <code>int</code> | Parâmetro | — |
| <code>ColumnsSm</code> | <code>int</code> | Parâmetro | — |
| <code>Connected</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Container</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Dense</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>EqualRows</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Gap</code> | <code>int</code> | Parâmetro | <code>16</code> |
| <code>MinTileWidth</code> | <code>int</code> | Parâmetro | — |
| <code>RowHeight</code> | <code>int</code> | Parâmetro | — |
| <code>Square</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniBentoItem

Bloco da grade · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniBentoItem.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/BentoPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniBentoItemTests.cs)

<details>
<summary>Consultar contrato (22 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AlignContent</code> | <code>StackAlign</code> | Parâmetro | — · <code>Start</code>, <code>Center</code>, <code>End</code>, <code>Stretch</code>, <code>Baseline</code> |
| <code>AspectRatio</code> | <code>string</code> | Parâmetro | — |
| <code>ColSpan</code> | <code>int</code> | Parâmetro | <code>1</code> |
| <code>ColSpanLg</code> | <code>int</code> | Parâmetro | — |
| <code>ColSpanMd</code> | <code>int</code> | Parâmetro | — |
| <code>ColSpanSm</code> | <code>int</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Href</code> | <code>string</code> | Parâmetro | — |
| <code>JustifyContent</code> | <code>StackAlign</code> | Parâmetro | — · <code>Start</code>, <code>Center</code>, <code>End</code>, <code>Stretch</code>, <code>Baseline</code> |
| <code>NoPadding</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>OnClick</code> | <code>EventCallback&lt;MouseEventArgs&gt;</code> | Evento | — |
| <code>RowSpan</code> | <code>int</code> | Parâmetro | <code>1</code> |
| <code>RowSpanLg</code> | <code>int</code> | Parâmetro | — |
| <code>RowSpanMd</code> | <code>int</code> | Parâmetro | — |
| <code>RowSpanSm</code> | <code>int</code> | Parâmetro | — |
| <code>Scrim</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Target</code> | <code>string</code> | Parâmetro | — |
| <code>Tone</code> | <code>CardTone</code> | Parâmetro | <code>None</code> · <code>None</code>, <code>Accent</code>, <code>Neutral</code>, <code>Info</code>, <code>Success</code>, <code>Warning</code>, <code>Danger</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniBrand

Marca · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniBrand.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/WireframesPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniBrandTests.cs)

<details>
<summary>Consultar contrato (8 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Href</code> | <code>string</code> | Parâmetro | — |
| <code>Initial</code> | <code>string</code> | Parâmetro | <code>F</code> |
| <code>Large</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Name</code> | <code>string</code> | Parâmetro | <code>Forneria</code> |
| <code>Tenant</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniBreakpointProvider

Provedor de largura responsiva · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniBreakpointProvider.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Foundations/BreakpointsPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniBreakpointProviderTests.cs)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Breakpoint</code> | <code>Breakpoint</code> | Parâmetro | <code>Xs</code> · <code>Xs</code>, <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code>, <code>Xxl</code> |
| <code>BreakpointChanged</code> | <code>EventCallback&lt;Breakpoint&gt;</code> | Evento | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniCol

Coluna · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniCol.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Wireframes/GridPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniColTests.cs)

<details>
<summary>Consultar contrato (8 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Size</code> | <code>int</code> | Parâmetro | <code>12</code> |
| <code>SizeLg</code> | <code>int</code> | Parâmetro | — |
| <code>SizeMd</code> | <code>int</code> | Parâmetro | — |
| <code>SizeSm</code> | <code>int</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniContainer

Contêiner · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniContainer.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Wireframes/ContainerPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniContainerTests.cs)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Fluid</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Gutters</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>MaxWidth</code> | <code>ContainerMaxWidth</code> | Parâmetro | <code>Lg</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code>, <code>Xxl</code>, <code>Full</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniCulturePicker

Seleção de cultura · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniCulturePicker.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Foundations/CulturePickerPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniCulturePickerTests.cs)

<details>
<summary>Consultar contrato (11 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Cultures</code> | <code>IReadOnlyList&lt;OmniCultureOption&gt;</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>FlagTemplate</code> | <code>RenderFragment&lt;OmniCultureOption&gt;</code> | Slot | — |
| <code>ShowFlags</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ShowLabel</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Value</code> | <code>string</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniCultureScope

Cultura de uma região · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniCultureScope.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Foundations/LocalizationCultureCard.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniCultureScopeTests.cs)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Culture</code> | <code>CultureInfo</code> | Parâmetro | — |
| <code>Direction</code> | <code>string</code> | Parâmetro | — |
| <code>UICulture</code> | <code>CultureInfo</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDrawer

Painel lateral · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniDrawer.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Wireframes/Wf05LeftRightDrawer.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniDrawerTests.cs)

<details>
<summary>Consultar contrato (18 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Anchor</code> | <code>DrawerAnchor</code> | Parâmetro | <code>Left</code> · <code>Left</code>, <code>Right</code> |
| <code>AutoCloseOnNavigate</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Breakpoint</code> | <code>Breakpoint</code> | Parâmetro | <code>Md</code> · <code>Xs</code>, <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code>, <code>Xxl</code> |
| <code>Collapsed</code> | <code>bool</code> | Parâmetro | — |
| <code>ExpandOnHover</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Footer</code> | <code>RenderFragment</code> | Slot | — |
| <code>Header</code> | <code>RenderFragment</code> | Slot | — |
| <code>MiniWidth</code> | <code>string</code> | Parâmetro | — |
| <code>Open</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>OpenChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>Persist</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>PersistKey</code> | <code>string</code> | Parâmetro | — |
| <code>Variant</code> | <code>DrawerVariant</code> | Parâmetro | <code>Responsive</code> · <code>Persistent</code>, <code>Mini</code>, <code>Temporary</code>, <code>Responsive</code> |
| <code>Width</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDrawerToggle

Acionador do painel · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniDrawerToggle.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/WireframesPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniDrawerToggleTests.cs)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Anchor</code> | <code>DrawerAnchor</code> | Parâmetro | — · <code>Left</code>, <code>Right</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | <code>menu</code> |
| <code>Target</code> | <code>OmniDrawer</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniFooter

Rodapé · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniFooter.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/WireframesPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniFooterTests.cs)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Bordered</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Fixed</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniHidden

Visibilidade responsiva · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniHidden.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Foundations/HiddenPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniHiddenTests.cs)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Breakpoint</code> | <code>Breakpoint</code> | Parâmetro | <code>Md</code> · <code>Xs</code>, <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code>, <code>Xxl</code> |
| <code>Invert</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Mode</code> | <code>HiddenMode</code> | Parâmetro | <code>Down</code> · <code>Down</code>, <code>Up</code>, <code>Only</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniLayout

Estrutura da página · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniLayout.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/LayoutPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniLayoutTests.cs)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>SkipLabel</code> | <code>string</code> | Parâmetro | — |
| <code>SkipTarget</code> | <code>string</code> | Parâmetro | <code>#main</code> |
| <code>SkipToContent</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniMain

Conteúdo principal · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniMain.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/WireframesPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniMainTests.cs)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Container</code> | <code>ContainerMaxWidth</code> | Parâmetro | — · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code>, <code>Xxl</code>, <code>Full</code> |
| <code>NoPadding</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniMasonry

Colunas de alturas variáveis · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniMasonry.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/MasonryPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniMasonryTests.cs)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Columns</code> | <code>int</code> | Parâmetro | <code>3</code> |
| <code>ColumnsLg</code> | <code>int</code> | Parâmetro | — |
| <code>ColumnsMd</code> | <code>int</code> | Parâmetro | — |
| <code>ColumnsSm</code> | <code>int</code> | Parâmetro | — |
| <code>Gap</code> | <code>int</code> | Parâmetro | <code>16</code> |
| <code>MinColumnWidth</code> | <code>int</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniMediaQuery

Consulta de mídia · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniMediaQuery.cs) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Foundations/MediaQueryPage.razor)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Breakpoint</code> | <code>Breakpoint</code> | Parâmetro | — · <code>Xs</code>, <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code>, <code>Xxl</code> |
| <code>Change</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>ChildContent</code> | <code>RenderFragment&lt;bool&gt;</code> | Slot | — |
| <code>Matches</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>MatchesChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>Query</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniPaneHeader

Cabeçalho de painel · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniPaneHeader.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/LayoutPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniPaneHeaderTests.cs)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Actions</code> | <code>RenderFragment</code> | Slot | — |
| <code>Breadcrumb</code> | <code>RenderFragment</code> | Slot | — |
| <code>Subtabs</code> | <code>RenderFragment</code> | Slot | — |
| <code>Subtitle</code> | <code>string</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>TitleContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniPaneToolbar

Ações do painel · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniPaneToolbar.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/LayoutPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniPaneToolbarTests.cs)

<details>
<summary>Consultar contrato (4 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniParallax

Efeito de paralaxe · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniParallax.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/ParallaxPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniParallaxTests.cs)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Axis</code> | <code>ParallaxAxis</code> | Parâmetro | <code>Vertical</code> · <code>Vertical</code>, <code>Horizontal</code>, <code>Both</code> |
| <code>DisableBelow</code> | <code>Breakpoint</code> | Parâmetro | <code>Sm</code> · <code>Xs</code>, <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code>, <code>Xxl</code> |
| <code>DisableOnMobile</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>MouseParallax</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>MouseStrength</code> | <code>double</code> | Parâmetro | <code>1</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniParallaxLayer

Camada de paralaxe · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniParallaxLayer.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/ParallaxPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniParallaxLayerTests.cs)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Axis</code> | <code>ParallaxAxis</code> | Parâmetro | — · <code>Vertical</code>, <code>Horizontal</code>, <code>Both</code> |
| <code>Range</code> | <code>double</code> | Parâmetro | <code>300</code> |
| <code>Speed</code> | <code>double</code> | Parâmetro | <code>0.3</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniRow

Linha · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniRow.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Wireframes/GridPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniRowTests.cs)

<details>
<summary>Consultar contrato (5 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Gap</code> | <code>int</code> | Parâmetro | <code>16</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniSplitAsideLabel

Rótulo da área lateral · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniSplitAsideLabel.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/LayoutPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniSplitAsideLabelTests.cs)

<details>
<summary>Consultar contrato (5 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniSplitView

Visualização dividida · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniSplitView.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/LayoutPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniSplitViewTests.cs)

<details>
<summary>Consultar contrato (11 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AsideContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>AsideRight</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>AsideSize</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>AsideWidth</code> | <code>string</code> | Parâmetro | — |
| <code>AutoCloseOnNavigate</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>MobileBreakpoint</code> | <code>Breakpoint</code> | Parâmetro | <code>Lg</code> · <code>Xs</code>, <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code>, <code>Xxl</code> |
| <code>ShowMobileToggle</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniSplitter

Divisor redimensionável · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniSplitter.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Wireframes/SplitterPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniSplitterTests.cs)

<details>
<summary>Consultar contrato (12 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Height</code> | <code>string</code> | Parâmetro | <code>100%</code> |
| <code>OnResize</code> | <code>EventCallback&lt;SplitterResizeEventArgs&gt;</code> | Evento | — |
| <code>OnResizeEnd</code> | <code>EventCallback&lt;SplitterResizeEventArgs&gt;</code> | Evento | — |
| <code>Orientation</code> | <code>Orientation</code> | Parâmetro | <code>Horizontal</code> · <code>Horizontal</code>, <code>Vertical</code> |
| <code>ResetOnDoubleClick</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>UseAsOverlay</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Variant</code> | <code>SplitterVariant</code> | Parâmetro | <code>Solid</code> · <code>Solid</code>, <code>Line</code>, <code>Gap</code> |
| <code>Width</code> | <code>string</code> | Parâmetro | <code>100%</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniSplitterPane

Painel redimensionável · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniSplitterPane.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Wireframes/SplitterPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniSplitterPaneTests.cs)

<details>
<summary>Consultar contrato (11 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Collapsed</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>CollapsedChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>Collapsible</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Max</code> | <code>string</code> | Parâmetro | — |
| <code>Min</code> | <code>string</code> | Parâmetro | — |
| <code>Resizable</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Size</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniStack

Sequência de elementos · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniStack.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Navigation/StackPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniStackTests.cs)

<details>
<summary>Consultar contrato (12 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AlignItems</code> | <code>StackAlign</code> | Parâmetro | <code>Stretch</code> · <code>Start</code>, <code>Center</code>, <code>End</code>, <code>Stretch</code>, <code>Baseline</code> |
| <code>Direction</code> | <code>StackDirection</code> | Parâmetro | <code>Column</code> · <code>Column</code>, <code>Row</code> |
| <code>DirectionLg</code> | <code>StackDirection</code> | Parâmetro | — · <code>Column</code>, <code>Row</code> |
| <code>DirectionMd</code> | <code>StackDirection</code> | Parâmetro | — · <code>Column</code>, <code>Row</code> |
| <code>DirectionSm</code> | <code>StackDirection</code> | Parâmetro | — · <code>Column</code>, <code>Row</code> |
| <code>Gap</code> | <code>int</code> | Parâmetro | <code>8</code> |
| <code>Justify</code> | <code>StackJustify</code> | Parâmetro | <code>Start</code> · <code>Start</code>, <code>Center</code>, <code>End</code>, <code>Between</code>, <code>Around</code>, <code>Evenly</code> |
| <code>Wrap</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniSwipeArea

Gestos de deslizar · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniSwipeArea.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Wireframes/SwipeAreaPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniSwipeAreaTests.cs)

<details>
<summary>Consultar contrato (11 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>LiveTransform</code> | <code>SwipeAreaLiveTransform</code> | Parâmetro | <code>None</code> · <code>None</code>, <code>X</code>, <code>Y</code>, <code>Both</code> |
| <code>OnSwipeCancel</code> | <code>EventCallback&lt;PointerEventArgs&gt;</code> | Evento | — |
| <code>OnSwipeEnd</code> | <code>EventCallback&lt;SwipeEventArgs&gt;</code> | Evento | — |
| <code>OnSwipeLeave</code> | <code>EventCallback&lt;PointerEventArgs&gt;</code> | Evento | — |
| <code>OnSwipeMove</code> | <code>EventCallback&lt;MultiDimensionSwipeEventArgs&gt;</code> | Evento | — |
| <code>PreventDefault</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Sensitivity</code> | <code>int</code> | Parâmetro | <code>100</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniTheme

Inicialização do tema · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniTheme.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/GetStarted.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniThemeTests.cs)

<details>
<summary>Consultar contrato (2 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Accent</code> | <code>string</code> | Parâmetro | <code>amber</code> |
| <code>Dark</code> | <code>bool</code> | Parâmetro | <code>false</code> |

</details>


## OmniThemePicker

Seletor de tema · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniThemePicker.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Foundations/ThemePickerPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniThemePickerTests.cs)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Accents</code> | <code>IReadOnlyList&lt;string&gt;</code> | Parâmetro | — |
| <code>ShowDensity</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniToolBar

Barra de ferramentas · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Layout/OmniToolBar.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Wireframes/Wf04ToolBar.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Layout/OmniToolBarTests.cs)

<details>
<summary>Consultar contrato (5 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Bordered</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>
