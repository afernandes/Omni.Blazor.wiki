## Exibição e indicadores

[Todas as categorias](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo) · [Como ler a API](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo#leitura-da-api)

| Componente | Finalidade |
|---|---|
| [OmniAccordion](#omniaccordion) | Painéis expansíveis |
| [OmniAccordionItem](#omniaccordionitem) | Painel expansível |
| [OmniAlert](#omnialert) | Aviso na página |
| [OmniAvatar](#omniavatar) | Avatar |
| [OmniAvatarGroup](#omniavatargroup) | Grupo de avatares |
| [OmniBadge](#omnibadge) | Marcador curto |
| [OmniBarcode](#omnibarcode) | Código de barras |
| [OmniCard](#omnicard) | Cartão |
| [OmniCardBody](#omnicardbody) | Corpo do cartão |
| [OmniCardGroup](#omnicardgroup) | Grupo de cartões |
| [OmniCardMedia](#omnicardmedia) | Mídia do cartão |
| [OmniCarousel](#omnicarousel) | Carrossel |
| [OmniCarouselItem](#omnicarouselitem) | Item do carrossel |
| [OmniChart](#omnichart) | Gráfico |
| [OmniChip](#omnichip) | Etiqueta interativa |
| [OmniDescriptionItem](#omnidescriptionitem) | Par de termo e valor |
| [OmniDescriptionList](#omnidescriptionlist) | Lista descritiva |
| [OmniEmptyState](#omniemptystate) | Estado sem dados |
| [OmniIcon](#omniicon) | Ícone |
| [OmniImage](#omniimage) | Imagem |
| [OmniKbd](#omnikbd) | Representação de tecla |
| [OmniLabel](#omnilabel) | Rótulo |
| [OmniLink](#omnilink) | Link |
| [OmniMarkdown](#omnimarkdown) | Conteúdo Markdown |
| [OmniOptionCard](#omnioptioncard) | Cartão de opção |
| [OmniProgress](#omniprogress) | Progresso linear |
| [OmniProgressCircular](#omniprogresscircular) | Progresso circular |
| [OmniQRCode](#omniqrcode) | Código QR |
| [OmniResult](#omniresult) | Resultado de operação |
| [OmniSkeleton](#omniskeleton) | Espaço de carregamento |
| [OmniSparkline](#omnisparkline) | Minigráfico |
| [OmniSpinner](#omnispinner) | Indicador de espera |
| [OmniStat](#omnistat) | Indicador numérico |
| [OmniStatGroup](#omnistatgroup) | Grupo de indicadores |
| [OmniStatusBadge](#omnistatusbadge) | Marcador de estado |
| [OmniTimeline](#omnitimeline) | Linha do tempo |
| [OmniTimelineItem](#omnitimelineitem) | Evento da linha do tempo |

## OmniAccordion

Painéis expansíveis · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniAccordion.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/AccordionPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniAccordionTests.cs)

<details>
<summary>Consultar contrato (5 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Mode</code> | <code>AccordionMode</code> | Parâmetro | <code>Single</code> · <code>Single</code>, <code>Multi</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniAccordionItem

Painel expansível · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniAccordionItem.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/AccordionPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniAccordionItemTests.cs)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Expanded</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ExpandedChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>TitleContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniAlert

Aviso na página · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniAlert.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/AlertPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniAlertTests.cs)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Actions</code> | <code>RenderFragment</code> | Slot | — |
| <code>Dismissible</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>OnClosed</code> | <code>EventCallback</code> | Evento | — |
| <code>Severity</code> | <code>NotificationSeverity</code> | Parâmetro | <code>Info</code> · <code>Info</code>, <code>Success</code>, <code>Warning</code>, <code>Error</code> |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniAvatar

Avatar · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniAvatar.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/AvatarGroupPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniAvatarTests.cs)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ImageUrl</code> | <code>string</code> | Parâmetro | — |
| <code>Initials</code> | <code>string</code> | Parâmetro | — |
| <code>Size</code> | <code>AvatarSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code>, <code>XXl</code> |
| <code>Square</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniAvatarGroup

Grupo de avatares · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniAvatarGroup.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/AvatarGroupPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniAvatarGroupTests.cs)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>More</code> | <code>int</code> | Parâmetro | — |
| <code>Size</code> | <code>AvatarSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code>, <code>XXl</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniBadge

Marcador curto · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniBadge.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/BadgeChipPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniBadgeTests.cs)

<details>
<summary>Consultar contrato (16 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Bordered</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Content</code> | <code>object</code> | Parâmetro | — |
| <code>Dot</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>Max</code> | <code>int</code> | Parâmetro | <code>99</code> |
| <code>OnClick</code> | <code>EventCallback&lt;MouseEventArgs&gt;</code> | Evento | — |
| <code>Origin</code> | <code>BadgeOrigin</code> | Parâmetro | <code>TopEnd</code> · <code>TopEnd</code>, <code>TopStart</code>, <code>BottomEnd</code>, <code>BottomStart</code> |
| <code>Overlap</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Variant</code> | <code>BadgeVariant</code> | Parâmetro | <code>Default</code> · <code>Default</code>, <code>Good</code>, <code>Warn</code>, <code>Danger</code>, <code>Info</code>, <code>Accent</code>, <code>Plain</code>, <code>Solid</code> |
| <code>Visible</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniBarcode

Código de barras · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniBarcode.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/BarcodePage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniBarcodeTests.cs)

<details>
<summary>Consultar contrato (15 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Background</code> | <code>string</code> | Parâmetro | <code></code> |
| <code>BarHeight</code> | <code>double</code> | Parâmetro | <code>60</code> |
| <code>FontSize</code> | <code>double</code> | Parâmetro | <code>10</code> |
| <code>Foreground</code> | <code>string</code> | Parâmetro | <code>var(--omni-fg)</code> |
| <code>Height</code> | <code>string</code> | Parâmetro | — |
| <code>QuietZoneModules</code> | <code>int</code> | Parâmetro | <code>10</code> |
| <code>ShowValue</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Stretch</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Type</code> | <code>BarcodeType</code> | Parâmetro | <code>Code128</code> · <code>Code128</code>, <code>Code39</code>, <code>Ean13</code>, <code>Ean8</code>, <code>UpcA</code> |
| <code>Value</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>Width</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniCard

Cartão · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniCard.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/CardPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniCardTests.cs)

<details>
<summary>Consultar contrato (19 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Clickable</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Elevated</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Flat</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>FooterContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>HeaderActions</code> | <code>RenderFragment</code> | Slot | — |
| <code>HeaderContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>HeadingLevel</code> | <code>int</code> | Parâmetro | <code>3</code> |
| <code>Horizontal</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>MaxBodyHeight</code> | <code>string</code> | Parâmetro | — |
| <code>NoPadding</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>OnClick</code> | <code>EventCallback&lt;MouseEventArgs&gt;</code> | Evento | — |
| <code>Subtitle</code> | <code>string</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Tone</code> | <code>CardTone</code> | Parâmetro | <code>None</code> · <code>None</code>, <code>Accent</code>, <code>Neutral</code>, <code>Info</code>, <code>Success</code>, <code>Warning</code>, <code>Danger</code> |
| <code>Variant</code> | <code>CardVariant</code> | Parâmetro | <code>Default</code> · <code>Default</code>, <code>Accent</code>, <code>Outline</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniCardBody

Corpo do cartão · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniCardBody.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/CardPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniCardBodyTests.cs)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Divided</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>NoPadding</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniCardGroup

Grupo de cartões · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniCardGroup.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/CardGroupPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniCardGroupTests.cs)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Orientation</code> | <code>Orientation</code> | Parâmetro | <code>Horizontal</code> · <code>Horizontal</code>, <code>Vertical</code> |
| <code>Responsive</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniCardMedia

Mídia do cartão · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniCardMedia.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/CardPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniCardMediaTests.cs)

<details>
<summary>Consultar contrato (8 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Alt</code> | <code>string</code> | Parâmetro | — |
| <code>Height</code> | <code>string</code> | Parâmetro | — |
| <code>Position</code> | <code>CardMediaPosition</code> | Parâmetro | <code>Top</code> · <code>Top</code>, <code>Bottom</code>, <code>Overlay</code>, <code>Start</code>, <code>End</code> |
| <code>Src</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniCarousel

Carrossel · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniCarousel.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/CarouselPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniCarouselTests.cs)

<details>
<summary>Consultar contrato (25 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AllowNavigation</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>AllowPaging</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>AllowScroll</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>AnimationDuration</code> | <code>double</code> | Parâmetro | — |
| <code>Auto</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ButtonSize</code> | <code>ComponentSize</code> | Parâmetro | <code>Lg</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>ButtonVariant</code> | <code>ButtonVariant</code> | Parâmetro | <code>Ghost</code> · <code>Default</code>, <code>Primary</code>, <code>Ghost</code>, <code>Danger</code>, <code>Link</code> |
| <code>Change</code> | <code>EventCallback&lt;int&gt;</code> | Evento | — |
| <code>Interval</code> | <code>double</code> | Parâmetro | <code>4000</code> |
| <code>ItemsPerPage</code> | <code>int</code> | Parâmetro | <code>1</code> |
| <code>NextAriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>NextIcon</code> | <code>string</code> | Parâmetro | <code>chevron-right</code> |
| <code>NextText</code> | <code>string</code> | Parâmetro | <code></code> |
| <code>PagerButtonAriaLabelFormat</code> | <code>string</code> | Parâmetro | — |
| <code>PagerOverlay</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>PagerPosition</code> | <code>CarouselPagerPosition</code> | Parâmetro | <code>Bottom</code> · <code>Top</code>, <code>Bottom</code>, <code>TopAndBottom</code> |
| <code>PrevAriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>PrevIcon</code> | <code>string</code> | Parâmetro | <code>chevron-left</code> |
| <code>PrevText</code> | <code>string</code> | Parâmetro | <code></code> |
| <code>SelectedIndex</code> | <code>int</code> | Parâmetro | <code>0</code> |
| <code>SelectedIndexChanged</code> | <code>EventCallback&lt;int&gt;</code> | Evento | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniCarouselItem

Item do carrossel · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniCarouselItem.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/CarouselPage.razor)

<details>
<summary>Consultar contrato (4 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniChart

Gráfico · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniChart.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/ChartPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniChartTests.cs)

<details>
<summary>Consultar contrato (16 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>ColorScheme</code> | <code>ChartColorScheme</code> | Parâmetro | <code>Palette</code> · <code>Palette</code>, <code>Accent</code>, <code>Pastel</code>, <code>Semantic</code> |
| <code>DonutCenterLabel</code> | <code>string</code> | Parâmetro | — |
| <code>DonutCenterValue</code> | <code>string</code> | Parâmetro | — |
| <code>Height</code> | <code>string</code> | Parâmetro | <code>260px</code> |
| <code>LegendPosition</code> | <code>ChartLegendPosition</code> | Parâmetro | <code>Bottom</code> · <code>Top</code>, <code>Right</code>, <code>Bottom</code>, <code>Left</code>, <code>None</code> |
| <code>Schema</code> | <code>ChartSchema</code> | Parâmetro | — |
| <code>Series</code> | <code>IEnumerable&lt;ChartSeries&gt;</code> | Parâmetro | — |
| <code>ShowGrid</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>ValueFormatter</code> | <code>Func&lt;double, string&gt;</code> | Parâmetro | — |
| <code>ValueTicks</code> | <code>int</code> | Parâmetro | <code>5</code> |
| <code>Width</code> | <code>string</code> | Parâmetro | <code>100%</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniChip

Etiqueta interativa · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniChip.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/BadgeChipPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniChipTests.cs)

<details>
<summary>Consultar contrato (11 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Accent</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Active</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>OnClick</code> | <code>EventCallback&lt;MouseEventArgs&gt;</code> | Evento | — |
| <code>ShowDot</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Static</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDescriptionItem

Par de termo e valor · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniDescriptionItem.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/DescriptionListPage.razor)

<details>
<summary>Consultar contrato (5 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Term</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDescriptionList

Lista descritiva · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniDescriptionList.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/DescriptionListPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniDescriptionListTests.cs)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Bordered</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Columns</code> | <code>int</code> | Parâmetro | <code>2</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniEmptyState

Estado sem dados · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniEmptyState.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/EmptyStatePage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniEmptyStateTests.cs)

<details>
<summary>Consultar contrato (11 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Actions</code> | <code>RenderFragment</code> | Slot | — |
| <code>Compact</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Description</code> | <code>string</code> | Parâmetro | — |
| <code>DescriptionContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Icon</code> | <code>string</code> | Parâmetro | <code>inbox</code> |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Visual</code> | <code>RenderFragment</code> | Slot | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniIcon

Ícone · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniIcon.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/IconsPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniIconTests.cs)

<details>
<summary>Consultar contrato (5 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Name</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniImage

Imagem · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniImage.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/ImagePage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniImageTests.cs)

<details>
<summary>Consultar contrato (8 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Alt</code> | <code>string</code> | Parâmetro | <code></code> |
| <code>Click</code> | <code>EventCallback&lt;MouseEventArgs&gt;</code> | Evento | — |
| <code>Fit</code> | <code>ObjectFit</code> | Parâmetro | <code>Fill</code> · <code>Fill</code>, <code>Contain</code>, <code>Cover</code>, <code>None</code>, <code>ScaleDown</code> |
| <code>Lazy</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Src</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniKbd

Representação de tecla · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniKbd.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/KbdPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniKbdTests.cs)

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


## OmniLabel

Rótulo · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniLabel.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/LabelLinkPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniLabelTests.cs)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>For</code> | <code>string</code> | Parâmetro | — |
| <code>Helper</code> | <code>string</code> | Parâmetro | — |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniLink

Link · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniLink.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/LabelLinkPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniLinkTests.cs)

<details>
<summary>Consultar contrato (14 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Href</code> | <code>string</code> | Parâmetro | — |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>OnClick</code> | <code>EventCallback&lt;MouseEventArgs&gt;</code> | Evento | — |
| <code>ShowExternalIcon</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Target</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>TrailingIcon</code> | <code>string</code> | Parâmetro | — |
| <code>Underline</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Variant</code> | <code>LinkVariant</code> | Parâmetro | <code>Default</code> · <code>Default</code>, <code>Muted</code>, <code>Danger</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniMarkdown

Conteúdo Markdown · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniMarkdown.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/MarkdownPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniMarkdownTests.cs)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AllowHtml</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniOptionCard

Cartão de opção · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniOptionCard.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/OptionCardPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniOptionCardTests.cs)

<details>
<summary>Consultar contrato (13 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Badge</code> | <code>string</code> | Parâmetro | — |
| <code>Description</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>OnClick</code> | <code>EventCallback</code> | Evento | — |
| <code>Price</code> | <code>string</code> | Parâmetro | — |
| <code>PricePeriod</code> | <code>string</code> | Parâmetro | — |
| <code>Selected</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>SelectedChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniProgress

Progresso linear · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniProgress.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/ProgressPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniProgressTests.cs)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Active</code> | <code>int</code> | Parâmetro | <code>0</code> |
| <code>Color</code> | <code>string</code> | Parâmetro | — |
| <code>Max</code> | <code>double</code> | Parâmetro | <code>100</code> |
| <code>Segments</code> | <code>int</code> | Parâmetro | <code>0</code> |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Value</code> | <code>double</code> | Parâmetro | <code>0</code> |
| <code>Variant</code> | <code>BadgeVariant</code> | Parâmetro | <code>Accent</code> · <code>Default</code>, <code>Good</code>, <code>Warn</code>, <code>Danger</code>, <code>Info</code>, <code>Accent</code>, <code>Plain</code>, <code>Solid</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniProgressCircular

Progresso circular · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniProgressCircular.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/ProgressCircularPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniProgressCircularTests.cs)

<details>
<summary>Consultar contrato (14 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Color</code> | <code>string</code> | Parâmetro | — |
| <code>Indeterminate</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Max</code> | <code>double</code> | Parâmetro | <code>100</code> |
| <code>Min</code> | <code>double</code> | Parâmetro | <code>0</code> |
| <code>ShowValue</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Unit</code> | <code>string</code> | Parâmetro | <code>%</code> |
| <code>Value</code> | <code>double</code> | Parâmetro | <code>0</code> |
| <code>Variant</code> | <code>BadgeVariant</code> | Parâmetro | <code>Accent</code> · <code>Default</code>, <code>Good</code>, <code>Warn</code>, <code>Danger</code>, <code>Info</code>, <code>Accent</code>, <code>Plain</code>, <code>Solid</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniQRCode

Código QR · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniQRCode.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/QRCodePage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniQRCodeTests.cs)

<details>
<summary>Consultar contrato (17 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Background</code> | <code>string</code> | Parâmetro | <code></code> |
| <code>Ecc</code> | <code>QRCodeEcc</code> | Parâmetro | <code>Medium</code> · <code>Low</code>, <code>Medium</code>, <code>Quartile</code>, <code>High</code> |
| <code>EyeColor</code> | <code>string</code> | Parâmetro | — |
| <code>EyeShape</code> | <code>QRCodeEyeShape</code> | Parâmetro | <code>Square</code> · <code>Square</code>, <code>Rounded</code>, <code>Framed</code> |
| <code>Foreground</code> | <code>string</code> | Parâmetro | <code>var(--omni-fg)</code> |
| <code>Image</code> | <code>string</code> | Parâmetro | — |
| <code>ImageBackground</code> | <code>string</code> | Parâmetro | <code>var(--omni-bg-elev)</code> |
| <code>ImagePadding</code> | <code>double</code> | Parâmetro | <code>1</code> |
| <code>ImageSizePercent</code> | <code>double</code> | Parâmetro | <code>20</code> |
| <code>ModuleShape</code> | <code>QRCodeModuleShape</code> | Parâmetro | <code>Square</code> · <code>Square</code>, <code>Rounded</code>, <code>Circle</code> |
| <code>QuietZone</code> | <code>int</code> | Parâmetro | <code>4</code> |
| <code>Size</code> | <code>string</code> | Parâmetro | <code>200px</code> |
| <code>Value</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniResult

Resultado de operação · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniResult.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/ResultPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniResultTests.cs)

<details>
<summary>Consultar contrato (12 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Actions</code> | <code>RenderFragment</code> | Slot | — |
| <code>Compact</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Description</code> | <code>string</code> | Parâmetro | — |
| <code>DescriptionContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>Status</code> | <code>ResultStatus</code> | Parâmetro | <code>Info</code> · <code>Info</code>, <code>Success</code>, <code>Warning</code>, <code>Error</code>, <code>Forbidden</code>, <code>NotFound</code>, <code>Maintenance</code> |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Visual</code> | <code>RenderFragment</code> | Slot | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniSkeleton

Espaço de carregamento · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniSkeleton.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/SkeletonPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniSkeletonTests.cs)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Height</code> | <code>string</code> | Parâmetro | — |
| <code>Lines</code> | <code>int</code> | Parâmetro | <code>1</code> |
| <code>Variant</code> | <code>SkeletonVariant</code> | Parâmetro | <code>Text</code> · <code>Text</code>, <code>Rect</code>, <code>Circle</code> |
| <code>Width</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniSparkline

Minigráfico · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniSparkline.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/SparklinePage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniSparklineTests.cs)

<details>
<summary>Consultar contrato (15 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AreaOpacity</code> | <code>double</code> | Parâmetro | <code>0.18</code> |
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>BarGap</code> | <code>double</code> | Parâmetro | <code>2</code> |
| <code>Color</code> | <code>string</code> | Parâmetro | — |
| <code>Data</code> | <code>IEnumerable&lt;double&gt;</code> | Parâmetro | — |
| <code>PieInnerRadius</code> | <code>double</code> | Parâmetro | <code>0</code> |
| <code>PiePalette</code> | <code>IReadOnlyList&lt;string&gt;</code> | Parâmetro | — |
| <code>ShowAllMarkers</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ShowMarker</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Smooth</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>StrokeWidth</code> | <code>double</code> | Parâmetro | <code>1.8</code> |
| <code>Variant</code> | <code>SparklineVariant</code> | Parâmetro | <code>Line</code> · <code>Line</code>, <code>Area</code>, <code>Column</code>, <code>Bar</code>, <code>Pie</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniSpinner

Indicador de espera · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniSpinner.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Loading.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniSpinnerTests.cs)

<details>
<summary>Consultar contrato (5 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Label</code> | <code>string</code> | Parâmetro | — |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniStat

Indicador numérico · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniStat.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/StatPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniStatTests.cs)

<details>
<summary>Consultar contrato (12 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Card</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Delta</code> | <code>string</code> | Parâmetro | — |
| <code>DeltaCaption</code> | <code>string</code> | Parâmetro | — |
| <code>DeltaDown</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>Label</code> | <code>string</code> | Parâmetro | — |
| <code>Value</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>Visual</code> | <code>RenderFragment</code> | Slot | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniStatGroup

Grupo de indicadores · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniStatGroup.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/StatGroupPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniStatGroupTests.cs)

<details>
<summary>Consultar contrato (5 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Columns</code> | <code>int</code> | Parâmetro | <code>4</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniStatusBadge

Marcador de estado · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniStatusBadge.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/DescriptionListPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniStatusBadgeTests.cs)

<details>
<summary>Consultar contrato (9 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Kind</code> | <code>StatusBadgeKind</code> | Parâmetro | <code>Neutral</code> · <code>Neutral</code>, <code>Accent</code>, <code>Good</code>, <code>Warn</code>, <code>Danger</code> |
| <code>Label</code> | <code>string</code> | Parâmetro | — |
| <code>Meta</code> | <code>string</code> | Parâmetro | — |
| <code>Pulse</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniTimeline

Linha do tempo · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniTimeline.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/TimelinePage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Display/OmniTimelineTests.cs)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>LinePosition</code> | <code>TimelineLinePosition</code> | Parâmetro | <code>Center</code> · <code>Center</code>, <code>Start</code>, <code>End</code>, <code>Alternate</code> |
| <code>Orientation</code> | <code>Orientation</code> | Parâmetro | <code>Vertical</code> · <code>Horizontal</code>, <code>Vertical</code> |
| <code>Reverse</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniTimelineItem

Evento da linha do tempo · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Display/OmniTimelineItem.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Display/TimelinePage.razor)

<details>
<summary>Consultar contrato (11 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Label</code> | <code>string</code> | Parâmetro | — |
| <code>LabelContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>PointContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>PointSize</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>PointStyle</code> | <code>TimelinePointStyle</code> | Parâmetro | <code>Base</code> · <code>Base</code>, <code>Accent</code>, <code>Good</code>, <code>Warn</code>, <code>Danger</code>, <code>Info</code> |
| <code>PointVariant</code> | <code>TimelinePointVariant</code> | Parâmetro | <code>Filled</code> · <code>Filled</code>, <code>Outlined</code>, <code>Text</code> |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>
