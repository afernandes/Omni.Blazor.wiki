## Sobreposições

[Todas as categorias](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo) · [Como ler a API](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo#leitura-da-api)

| Componente | Finalidade |
|---|---|
| [AlertDialog](#alertdialog) | Diálogo de aviso |
| [ConfirmDialog](#confirmdialog) | Diálogo de confirmação |
| [OmniBottomSheet](#omnibottomsheet) | Painel inferior |
| [OmniCommandPalette](#omnicommandpalette) | Paleta de comandos |
| [OmniConfirmPrompt](#omniconfirmprompt) | Pedido de confirmação |
| [OmniContextMenuHost](#omnicontextmenuhost) | Host do menu de contexto |
| [OmniDialogHost](#omnidialoghost) | Host de diálogos |
| [OmniMenu](#omnimenu) | Menu |
| [OmniMenuItem](#omnimenuitem) | Item do menu |
| [OmniMenuSeparator](#omnimenuseparator) | Separador de menu |
| [OmniNotificationHost](#omninotificationhost) | Host de notificações |
| [OmniOverlay](#omnioverlay) | Camada sobreposta |
| [OmniOverlayHosts](#omnioverlayhosts) | Conjunto de hosts |
| [OmniPopover](#omnipopover) | Painel ancorado |
| [OmniTooltipHost](#omnitooltiphost) | Host de dicas |
| [OmniTour](#omnitour) | Visita guiada |
| [OmniTourHost](#omnitourhost) | Host de visitas |
| [OmniTourStep](#omnitourstep) | Passo da visita |

## AlertDialog

Diálogo de aviso · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/AlertDialog.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/AlertDialogTests.cs)

<details>
<summary>Consultar contrato (5 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Message</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>Options</code> | <code>AlertOptions</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## ConfirmDialog

Diálogo de confirmação · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/ConfirmDialog.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/ConfirmDialogTests.cs)

<details>
<summary>Consultar contrato (5 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Message</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>Options</code> | <code>ConfirmOptions</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniBottomSheet

Painel inferior · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniBottomSheet.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Overlays/BottomSheetPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/OmniBottomSheetTests.cs)

<details>
<summary>Consultar contrato (20 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Adaptive</code> | <code>BottomSheetAdaptive</code> | Parâmetro | <code>Always</code> · <code>Always</code>, <code>DrawerOnDesktop</code>, <code>DialogOnDesktop</code> |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>CloseOnEsc</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>CloseOnOverlayClick</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>DesktopBreakpoint</code> | <code>Breakpoint</code> | Parâmetro | <code>Md</code> · <code>Xs</code>, <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code>, <code>Xxl</code> |
| <code>DismissThresholdPx</code> | <code>double</code> | Parâmetro | <code>100</code> |
| <code>DragToDismiss</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Footer</code> | <code>RenderFragment</code> | Slot | — |
| <code>Header</code> | <code>RenderFragment</code> | Slot | — |
| <code>InitialSnapIndex</code> | <code>int</code> | Parâmetro | <code>0</code> |
| <code>Open</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>OpenChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>ShowCloseButton</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ShowDragHandle</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>SnapPoints</code> | <code>double[]</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Variant</code> | <code>BottomSheetVariant</code> | Parâmetro | <code>Modal</code> · <code>Modal</code>, <code>Standard</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniCommandPalette

Paleta de comandos · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniCommandPalette.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Overlay/CommandPalettePage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/OmniCommandPaletteTests.cs)

<details>
<summary>Consultar contrato (17 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>CommandSource</code> | <code>Func&lt;string, Task&lt;IEnumerable&lt;OmniCommand&gt;&gt;&gt;</code> | Parâmetro | — |
| <code>Commands</code> | <code>IEnumerable&lt;OmniCommand&gt;</code> | Parâmetro | — |
| <code>EnableHistory</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>EnableHotkey</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>HistoryKey</code> | <code>string</code> | Parâmetro | <code>default</code> |
| <code>HotKey</code> | <code>string</code> | Parâmetro | <code>Ctrl+K&#124;Meta+K</code> |
| <code>OnCommand</code> | <code>EventCallback&lt;OmniCommand&gt;</code> | Evento | — |
| <code>Open</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>OpenChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>RecentCount</code> | <code>int</code> | Parâmetro | <code>5</code> |
| <code>RecentLabel</code> | <code>string</code> | Parâmetro | — |
| <code>SearchDebounce</code> | <code>int</code> | Parâmetro | <code>200</code> |
| <code>ShowFooter</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniConfirmPrompt

Pedido de confirmação · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniConfirmPrompt.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Overlay/ConfirmPromptPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/OmniConfirmPromptTests.cs)

<details>
<summary>Consultar contrato (10 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ButtonText</code> | <code>string</code> | Parâmetro | — |
| <code>CaseSensitive</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ConfirmationText</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>Label</code> | <code>string</code> | Parâmetro | — |
| <code>OnConfirm</code> | <code>EventCallback</code> | Evento | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniContextMenuHost

Host do menu de contexto · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniContextMenuHost.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/OmniContextMenuHostTests.cs)

<details>
<summary>Consultar contrato (3 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDialogHost

Host de diálogos · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniDialogHost.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/OmniDialogHostTests.cs)

<details>
<summary>Consultar contrato (3 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniMenu

Menu · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniMenu.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Feedback/PopoverPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/OmniMenuTests.cs)

<details>
<summary>Consultar contrato (4 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniMenuItem

Item do menu · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniMenuItem.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Buttons/SplitToggleButtonPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/OmniMenuItemTests.cs)

<details>
<summary>Consultar contrato (11 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Description</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>IsDanger</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>OnClick</code> | <code>EventCallback&lt;MouseEventArgs&gt;</code> | Evento | — |
| <code>Shortcut</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniMenuSeparator

Separador de menu · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniMenuSeparator.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Buttons/SplitToggleButtonPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/OmniMenuSeparatorTests.cs)

<details>
<summary>Consultar contrato (3 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniNotificationHost

Host de notificações · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniNotificationHost.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/OmniNotificationHostTests.cs)

<details>
<summary>Consultar contrato (3 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniOverlay

Camada sobreposta · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniOverlay.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Feedback/OverlayPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/OmniOverlayTests.cs)

<details>
<summary>Consultar contrato (14 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Absolute</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>AutoClose</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>CloseOnEsc</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>LockScroll</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Modal</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>OnClick</code> | <code>EventCallback&lt;MouseEventArgs&gt;</code> | Evento | — |
| <code>OnClosed</code> | <code>EventCallback</code> | Evento | — |
| <code>Open</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>OpenChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>ZIndex</code> | <code>int</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniOverlayHosts

Conjunto de hosts · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniOverlayHosts.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/GetStarted.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/OmniOverlayHostsTests.cs)


## OmniPopover

Painel ancorado · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniPopover.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Feedback/PopoverPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/OmniPopoverTests.cs)

<details>
<summary>Consultar contrato (13 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AlignEnd</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>CloseOnContentClick</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Offset</code> | <code>int</code> | Parâmetro | <code>8</code> |
| <code>Open</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>OpenChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>Position</code> | <code>PopoverPosition</code> | Parâmetro | <code>Bottom</code> · <code>Top</code>, <code>Bottom</code>, <code>Left</code>, <code>Right</code> |
| <code>ShowArrow</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Trigger</code> | <code>RenderFragment</code> | Slot obrigatório | — |
| <code>Width</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniTooltipHost

Host de dicas · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniTooltipHost.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/OmniTooltipHostTests.cs)

<details>
<summary>Consultar contrato (3 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniTour

Visita guiada · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniTour.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Overlay/TourPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/OmniTourTests.cs)

<details>
<summary>Consultar contrato (12 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AutoStart</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>OnCompleted</code> | <code>EventCallback</code> | Evento | — |
| <code>OnSkipped</code> | <code>EventCallback</code> | Evento | — |
| <code>Persist</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ShowBackdrop</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>StartTrigger</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>StartTriggerChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>TourId</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniTourHost

Host de visitas · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniTourHost.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Overlay/OmniTourHostTests.cs)

<details>
<summary>Consultar contrato (3 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniTourStep

Passo da visita · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Overlay/OmniTourStep.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Overlay/TourPage.razor)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Position</code> | <code>TourPosition</code> | Parâmetro | <code>Auto</code> · <code>Auto</code>, <code>Top</code>, <code>Bottom</code>, <code>Left</code>, <code>Right</code> |
| <code>Target</code> | <code>string</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>
