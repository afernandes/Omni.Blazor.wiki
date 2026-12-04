## Identificar a camada que falhou

| Sintoma | Primeira verificação | Próxima ação |
|---|---|---|
| Razor trata o componente como HTML ou acusa tipo desconhecido | `dotnet list package` e `_Imports.razor` | Confira o namespace e o pacote opcional na [referência](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo). |
| Falha na injeção de serviço | Projeto que executou a página | Registre `AddOmniComponents()` nos hosts envolvidos na pré-renderização e interatividade. |
| Estilos ausentes | Resposta de `_content/Omni.Blazor/css/omni.css` na aba Rede | Confira o caminho base, o CSS isolado da aplicação e regras que sobrescrevem o tema. |
| Botão visível sem resposta | Modo de renderização e console | Verifique o circuito Server ou a inicialização do cliente WASM. |
| Diálogo não aparece | Instância de `OmniOverlayHosts` | Monte um host no mesmo escopo interativo do serviço. |
| F5 retorna 404 | URL interna acessada diretamente | Confira o fallback de rotas e o prefixo da publicação. |
| DLL bloqueada na compilação | Processo que mantém o arquivo aberto | Encerre a própria execução de Debug antes de recompilar o host. |

## Exceção durante o descarte

Quando o Visual Studio exibir `ObjectDisposedException`, habilite a interrupção na geração dessa exceção em **Configurações de Exceção**. Reproduza uma vez e registre `ObjectName`, a primeira chamada da biblioteca na pilha e o momento em que ocorreu.

Se a pilha passa por `OmniJsModule` e `DisposeAsync` de um overlay após a pré-renderização, confira se houve registro no navegador antes da limpeza. Compare os casos nunca aberto, aberto e fechado e navegação com o controle aberto. Uma resposta HTTP 200 pode coexistir com uma exceção tratada.

## Pedir ajuda

Inclua versão resolvida, SDK, modo de renderização, trecho mínimo e passos para reproduzir. Remova dados pessoais e credenciais dos logs. Para relatos de segurança, siga o canal indicado na política do projeto.

[Issues](https://github.com/afernandes/Omni.Blazor/issues) · [Política de segurança](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/SECURITY.md) · [Alterações por versão](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/CHANGELOG.md)
