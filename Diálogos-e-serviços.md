## Confirmar uma ação

Adicione `<OmniOverlayHosts />` uma vez ao `Components/Layout/MainLayout.razor` do [projeto interativo](https://github.com/afernandes/Omni.Blazor/wiki/Primeiros-passos), ao lado de `@Body`. Ele reúne os hosts de diálogo, notificação, tooltip, menu de contexto e tour. Em uma aplicação com interatividade por página, coloque o host e o acionador na mesma árvore interativa.

`Components/Pages/Confirmacao.razor`

```razor
@page "/confirmacao"
@inject DialogService Dialogos

<h1>Revisão</h1>
<OmniButton Text="Concluir revisão" OnClick="PerguntarAsync" />
<p role="status">@estado</p>
```

`Components/Pages/Confirmacao.razor.cs`

```csharp
namespace WikiDemo.Components.Pages;

public partial class Confirmacao
{
    private string estado = "Em revisão";

    private async Task PerguntarAsync()
    {
        if (await Dialogos.Confirm("Concluir esta revisão?") == true)
            estado = "Revisão concluída";
    }
}
```

```mermaid
sequenceDiagram
    participant P as Página
    participant S as DialogService
    participant H as OmniDialogHost
    P->>S: Confirm
    S->>H: Solicita abertura
    H-->>S: Confirmação ou fechamento
    S-->>P: Resultado anulável
```

O retorno é `bool?`. Só prossiga com `true`. Teste cancelamento e Escape antes da confirmação. Verifique o foco inicial, o percurso de Tab e o retorno ao acionador. Se a ação remover o acionador, ofereça um destino de foco lógico na tela seguinte.

Para um aviso sem decisão, use `NotificationService`. Para conteúdo ancorado ao controle, use `OmniPopover`. `OmniOverlay` é uma camada avulsa. O componente plural `OmniOverlayHosts` conecta os serviços à interface.

[Referência de sobreposições](https://github.com/afernandes/Omni.Blazor/wiki/API-Overlay) · [Implementação do serviço](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Services/DialogService.cs)
