## Onde executar a interface

| Modelo | Local dos eventos | Integração |
|---|---|---|
| Blazor Web App com Interactive Server | Processo ASP.NET Core, por circuito | Registre os serviços no servidor e defina interatividade global ou por página. |
| WebAssembly independente | Runtime .NET no navegador | Registre os serviços no cliente. Carregue o CSS no documento inicial. |
| Web App com Interactive WebAssembly ou Auto | Cliente e, durante a pré-renderização, servidor | Disponibilize dependências nos dois projetos. Mantenha páginas executadas no navegador no projeto cliente. |
| SSR estático | Requisição HTTP | Use para conteúdo e navegação por links. Para callbacks Blazor, crie uma região interativa. |
| Hybrid | Aplicação .NET com BlazorWebView | Registre os serviços na aplicação e carregue os estilos na página hospedeira. Teste teclado, toque e permissões na WebView de destino. |

## WebAssembly independente

```sh
dotnet new blazorwasm -n Portal
cd Portal
dotnet add package AndersonN.Omni.Blazor --version 0.12.0
```

Use os registros e imports dos [primeiros passos](https://github.com/afernandes/Omni.Blazor/wiki/Primeiros-passos). Em `wwwroot/index.html`, dentro de `head`, acrescente a referência abaixo. HTML estático não processa tags Razor. Mantenha também a referência a `Portal.styles.css`.

```html
<link rel="stylesheet" href="_content/Omni.Blazor/css/omni.css">
```

Para publicar, execute `dotnet publish -c Release` e sirva a pasta `publish/wwwroot` por HTTP. Em um subdiretório como `/portal/`, ajuste o `base href` para esse prefixo com barra final. Configure o servidor para devolver a página inicial em rotas da aplicação e servir arquivos estáticos com seus tipos MIME. Abra diretamente uma rota interna e atualize com F5.

## Pré-renderização

O servidor pode produzir HTML antes de existir conexão com o navegador. O componente interativo terá sua própria inicialização. Evite gravações em `OnInitializedAsync` e faça medições do DOM em `OnAfterRenderAsync`. Compartilhe os hosts de diálogo e o estado da página dentro do mesmo escopo interativo.

[Host Server](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo/Program.cs) · [Host WASM](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Wasm/Program.cs) · [Publicação no Pages](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/.github/workflows/pages.yml)
