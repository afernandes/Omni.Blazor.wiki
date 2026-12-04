## Inteligência artificial

[Todas as categorias](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo) · [Como ler a API](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo#leitura-da-api)

| Componente | Finalidade |
|---|---|
| [OmniAiConversation](#omniaiconversation) | Conversa com provedor |
| [OmniCitation](#omnicitation) | Citação de fonte |
| [OmniMessage](#omnimessage) | Mensagem da conversa |
| [OmniPromptInput](#omnipromptinput) | Entrada de prompt |
| [OmniStreamingText](#omnistreamingtext) | Texto recebido em fluxo |
| [OmniSuggestionChips](#omnisuggestionchips) | Sugestões de resposta |
| [OmniThinkingBlock](#omnithinkingblock) | Bloco de raciocínio |

## OmniAiConversation

Conversa com provedor · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor.Ai/Components/Ai/OmniAiConversation.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Ai/AiConversationPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Ai/OmniAiConversationTests.cs)

Requer `AndersonN.Omni.Blazor.Ai`.

<details>
<summary>Consultar contrato (15 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AssistantInitials</code> | <code>string</code> | Parâmetro | <code>AI</code> |
| <code>AssistantName</code> | <code>string</code> | Parâmetro | — |
| <code>Client</code> | <code>OmniChatClient</code> | Parâmetro obrigatório | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>EmptyContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>HeaderContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>LogLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>SendLabel</code> | <code>string</code> | Parâmetro | — |
| <code>ShowAuthor</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>UserInitials</code> | <code>string</code> | Parâmetro | <code>U</code> |
| <code>UserName</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniCitation

Citação de fonte · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Ai/OmniCitation.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Ai/CitationPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Ai/OmniCitationTests.cs)

<details>
<summary>Consultar contrato (8 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Index</code> | <code>int</code> | Parâmetro | <code>0</code> |
| <code>Snippet</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Url</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniMessage

Mensagem da conversa · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Ai/OmniMessage.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Ai/MessagePage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Ai/OmniMessageTests.cs)

<details>
<summary>Consultar contrato (12 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Author</code> | <code>string</code> | Parâmetro | — |
| <code>AvatarContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>AvatarInitials</code> | <code>string</code> | Parâmetro | — |
| <code>AvatarUrl</code> | <code>string</code> | Parâmetro | — |
| <code>Footer</code> | <code>RenderFragment</code> | Slot | — |
| <code>Role</code> | <code>MessageRole</code> | Parâmetro | <code>Assistant</code> · <code>User</code>, <code>Assistant</code>, <code>System</code> |
| <code>Streaming</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniPromptInput

Entrada de prompt · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Ai/OmniPromptInput.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Ai/PromptInputPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Ai/OmniPromptInputTests.cs)

<details>
<summary>Consultar contrato (21 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Actions</code> | <code>RenderFragment</code> | Slot | — |
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>MaxLength</code> | <code>int</code> | Parâmetro | — |
| <code>OnSend</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>Rows</code> | <code>int</code> | Parâmetro | <code>3</code> |
| <code>SendLabel</code> | <code>string</code> | Parâmetro | — |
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


## OmniStreamingText

Texto recebido em fluxo · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Ai/OmniStreamingText.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Ai/StreamingTextPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Ai/OmniStreamingTextTests.cs)

<details>
<summary>Consultar contrato (8 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Caret</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Markdown</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>Streaming</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniSuggestionChips

Sugestões de resposta · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Ai/OmniSuggestionChips.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Ai/SuggestionChipsPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Ai/OmniSuggestionChipsTests.cs)

<details>
<summary>Consultar contrato (8 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Icon</code> | <code>string</code> | Parâmetro | — |
| <code>OnSelect</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>Suggestions</code> | <code>IEnumerable&lt;string&gt;</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniThinkingBlock

Bloco de raciocínio · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Ai/OmniThinkingBlock.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Ai/ThinkingBlockPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Ai/OmniThinkingBlockTests.cs)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Expanded</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ExpandedChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>
