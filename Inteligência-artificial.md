## Conectar uma conversa a um provedor

Os controles de mensagem, entrada e texto em fluxo podem compor uma interface própria. Para orquestrar a conversa com `Microsoft.Extensions.AI.IChatClient`, instale a integração opcional.

```sh
dotnet add package AndersonN.Omni.Blazor.Ai --version 0.12.0
```

No servidor, registre primeiro o `IChatClient` do provedor escolhido. Com esse pré-requisito, acrescente ao `Program.cs` o adaptador por escopo.

```csharp
builder.Services.AddScoped(sp =>
    new Omni.Blazor.Ai.OmniChatClient(
        sp.GetRequiredService<Microsoft.Extensions.AI.IChatClient>()));
```

Na página interativa, usando os imports dos [primeiros passos](https://github.com/afernandes/Omni.Blazor/wiki/Primeiros-passos), injete a conversa.

```razor
@inject Omni.Blazor.Ai.OmniChatClient Conversa

<OmniAiConversation Client="Conversa" AssistantName="Assistente" UserName="Você" />
```

O construtor mostrado preserva a propriedade do cliente subjacente no contêiner de serviços. No Server, o escopo interativo acompanha o circuito. Em WASM, um serviço por escopo pode durar toda a sessão da aplicação. Defina explicitamente quando limpar o histórico ou iniciar outra conversa.

Mantenha credenciais do provedor no servidor. Para clientes WASM, exponha uma API autenticada com limites de consumo. Teste interrupção do fluxo, falha do provedor e navegação enquanto há resposta pendente. Confira se mensagens parciais continuam legíveis e se o usuário consegue retomar a conversa.

[Controles de IA](https://github.com/afernandes/Omni.Blazor/wiki/API-Ai) · [Cliente e política de descarte](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor.Ai/OmniChatClient.cs)
