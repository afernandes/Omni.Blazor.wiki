## Botões

[Todas as categorias](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo) · [Como ler a API](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo#leitura-da-api)

| Componente | Finalidade |
|---|---|
| [OmniButton](#omnibutton) | Ação principal |
| [OmniFab](#omnifab) | Ação flutuante |
| [OmniFabMenu](#omnifabmenu) | Menu flutuante |
| [OmniFabMenuItem](#omnifabmenuitem) | Ação do menu flutuante |
| [OmniScrollToTopButton](#omniscrolltotopbutton) | Retorno ao topo |
| [OmniSocialButton](#omnisocialbutton) | Ação com marca social |
| [OmniSplitButton](#omnisplitbutton) | Ação com alternativas |
| [OmniToggleButton](#omnitogglebutton) | Botão de dois estados |

## OmniButton

Ação principal · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Buttons/OmniButton.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Buttons/ButtonPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Buttons/OmniButtonTests.cs)

<details>
<summary>Consultar contrato (16 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Block</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>IconOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Loading</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>LoadingText</code> | <code>string</code> | Parâmetro | — |
| <code>OnClick</code> | <code>EventCallback&lt;MouseEventArgs&gt;</code> | Evento | — |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>TrailingIcon</code> | <code>string</code> | Parâmetro | — |
| <code>Type</code> | <code>string</code> | Parâmetro | <code>button</code> |
| <code>Variant</code> | <code>ButtonVariant</code> | Parâmetro | <code>Default</code> · <code>Default</code>, <code>Primary</code>, <code>Ghost</code>, <code>Danger</code>, <code>Link</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniFab

Ação flutuante · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Buttons/OmniFab.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Buttons/FabPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Buttons/OmniFabTests.cs)

<details>
<summary>Consultar contrato (12 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | <code>plus</code> |
| <code>OnClick</code> | <code>EventCallback&lt;MouseEventArgs&gt;</code> | Evento | — |
| <code>Position</code> | <code>FabPosition</code> | Parâmetro | <code>BottomRight</code> · <code>BottomRight</code>, <code>BottomLeft</code>, <code>TopRight</code>, <code>TopLeft</code>, <code>BottomCenter</code>, <code>Static</code> |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Lg</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Variant</code> | <code>ButtonVariant</code> | Parâmetro | <code>Primary</code> · <code>Default</code>, <code>Primary</code>, <code>Ghost</code>, <code>Danger</code>, <code>Link</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniFabMenu

Menu flutuante · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Buttons/OmniFabMenu.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Buttons/FabPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Buttons/OmniFabMenuTests.cs)

<details>
<summary>Consultar contrato (21 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Animation</code> | <code>FabMenuAnimation</code> | Parâmetro | <code>Stagger</code> · <code>Stagger</code>, <code>Linear</code>, <code>None</code> |
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>CloseOnEsc</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>CloseOnItemClick</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>CloseOnOutsideClick</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Direction</code> | <code>FabMenuDirection</code> | Parâmetro | <code>Up</code> · <code>Up</code>, <code>Down</code>, <code>Left</code>, <code>Right</code> |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | <code>plus</code> |
| <code>Open</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>OpenChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>OpenIcon</code> | <code>string</code> | Parâmetro | <code>x</code> |
| <code>OpenTitle</code> | <code>string</code> | Parâmetro | — |
| <code>Position</code> | <code>FabPosition</code> | Parâmetro | <code>BottomRight</code> · <code>BottomRight</code>, <code>BottomLeft</code>, <code>TopRight</code>, <code>TopLeft</code>, <code>BottomCenter</code>, <code>Static</code> |
| <code>ShowBackdrop</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Lg</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Variant</code> | <code>ButtonVariant</code> | Parâmetro | <code>Primary</code> · <code>Default</code>, <code>Primary</code>, <code>Ghost</code>, <code>Danger</code>, <code>Link</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniFabMenuItem

Ação do menu flutuante · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Buttons/OmniFabMenuItem.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Buttons/FabPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Buttons/OmniFabMenuItemTests.cs)

<details>
<summary>Consultar contrato (12 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro obrigatório | <code>circle</code> |
| <code>LabelPosition</code> | <code>FabMenuItemLabelPosition</code> | Parâmetro | <code>Auto</code> · <code>Auto</code>, <code>Left</code>, <code>Right</code>, <code>None</code> |
| <code>OnClick</code> | <code>EventCallback&lt;MouseEventArgs&gt;</code> | Evento | — |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Variant</code> | <code>ButtonVariant</code> | Parâmetro | <code>Default</code> · <code>Default</code>, <code>Primary</code>, <code>Ghost</code>, <code>Danger</code>, <code>Link</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniScrollToTopButton

Retorno ao topo · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Buttons/OmniScrollToTopButton.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Buttons/FabPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Buttons/OmniScrollToTopButtonTests.cs)

<details>
<summary>Consultar contrato (14 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Hidden</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | <code>arrow-up</code> |
| <code>Position</code> | <code>FabPosition</code> | Parâmetro | <code>BottomRight</code> · <code>BottomRight</code>, <code>BottomLeft</code>, <code>TopRight</code>, <code>TopLeft</code>, <code>BottomCenter</code>, <code>Static</code> |
| <code>ScrollBehavior</code> | <code>ScrollBehavior</code> | Parâmetro | <code>Smooth</code> · <code>Auto</code>, <code>Smooth</code>, <code>Instant</code> |
| <code>ScrollContainerSelector</code> | <code>string</code> | Parâmetro | — |
| <code>ShowAfterPercent</code> | <code>double</code> | Parâmetro | — |
| <code>ShowAfterPx</code> | <code>double</code> | Parâmetro | <code>200</code> |
| <code>ShowProgress</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Lg</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Variant</code> | <code>ButtonVariant</code> | Parâmetro | <code>Primary</code> · <code>Default</code>, <code>Primary</code>, <code>Ghost</code>, <code>Danger</code>, <code>Link</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniSocialButton

Ação com marca social · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Buttons/OmniSocialButton.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Buttons/SocialButtonPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Buttons/OmniSocialButtonTests.cs)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Block</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Compact</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>OnClick</code> | <code>EventCallback</code> | Evento | — |
| <code>Provider</code> | <code>SocialProvider</code> | Parâmetro | <code>Google</code> · <code>Google</code>, <code>Microsoft</code>, <code>Apple</code>, <code>GitHub</code>, <code>Facebook</code>, <code>Passkey</code> |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniSplitButton

Ação com alternativas · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Buttons/OmniSplitButton.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Buttons/SplitToggleButtonPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Buttons/OmniSplitButtonTests.cs)

<details>
<summary>Consultar contrato (15 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>Loading</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>LoadingText</code> | <code>string</code> | Parâmetro | — |
| <code>MenuAlignEnd</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>MenuAriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>MenuPosition</code> | <code>PopoverPosition</code> | Parâmetro | <code>Bottom</code> · <code>Top</code>, <code>Bottom</code>, <code>Left</code>, <code>Right</code> |
| <code>OnClick</code> | <code>EventCallback&lt;MouseEventArgs&gt;</code> | Evento | — |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Variant</code> | <code>ButtonVariant</code> | Parâmetro | <code>Default</code> · <code>Default</code>, <code>Primary</code>, <code>Ghost</code>, <code>Danger</code>, <code>Link</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniToggleButton

Botão de dois estados · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Buttons/OmniToggleButton.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Buttons/SplitToggleButtonPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Buttons/OmniToggleButtonTests.cs)

<details>
<summary>Consultar contrato (14 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Active</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ActiveChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>IconOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>OnClick</code> | <code>EventCallback&lt;MouseEventArgs&gt;</code> | Evento | — |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>TrailingIcon</code> | <code>string</code> | Parâmetro | — |
| <code>Variant</code> | <code>ToggleVariant</code> | Parâmetro | <code>Default</code> · <code>Default</code>, <code>Primary</code>, <code>Accent</code>, <code>Ghost</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>
