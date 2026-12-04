## Caminho de uma interação

```mermaid
flowchart TD
    A[Aplicação Server ou WASM] --> B[Página ou layout]
    B --> C[Componente Razor]
    C --> D[Estado de parâmetros e callbacks]
    D --> B
    C --> E[Serviço por escopo]
    E --> F[Módulo JavaScript da funcionalidade]
    F --> G[DOM e eventos do navegador]
    H[Tema e recursos de tradução] --> C
```

## Onde procurar

| Área | Responsabilidade |
|---|---|
| [Omni.Blazor](https://github.com/afernandes/Omni.Blazor/tree/v0.12.0/src/Omni.Blazor) | Componentes, modelos, serviços, tema e recursos estáticos da Razor Class Library |
| [Omni.Blazor.Ai](https://github.com/afernandes/Omni.Blazor/tree/v0.12.0/src/Omni.Blazor.Ai) | Integração opcional com provedores de chat |
| [Omni.Localization](https://github.com/afernandes/Omni.Blazor/tree/v0.12.0/src/Omni.Localization) | Recursos e resolução de cultura independentes da interface |
| [Forneria.Demo](https://github.com/afernandes/Omni.Blazor/tree/v0.12.0/src/Forneria.Demo) | Páginas compartilhadas e hosts Server e WASM do catálogo |
| [Omni.Templates](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Templates/README.md) | Modelos de páginas para adaptar à aplicação |
| [FoodService](https://github.com/afernandes/Omni.Blazor/tree/v0.12.0/src/FoodService) | Aplicação de exemplo orientada a fluxos de negócio |
| [Ferramentas](https://github.com/afernandes/Omni.Blazor/tree/v0.12.0/tools) e [testes](https://github.com/afernandes/Omni.Blazor/tree/v0.12.0/test) | Manifesto, MCP e validação da biblioteca |

### Estado e ciclo de vida

`OmniComponent` fornece a base comum. `ParameterState<T>` acompanha mudanças de parâmetros. Entradas derivam de `FormComponent<TValue>` e encaminham alterações por `SetValueAsync`. O componente pai controla o estado compartilhado por parâmetros e callbacks.

Um serviço de interop encapsula operações de uma funcionalidade e importa seu módulo sob demanda. O componente é responsável por inscrições, observadores e referências que criou. Na saída, cancele tarefas pendentes e libere apenas recursos adquiridos. O contêiner controla o tempo de vida dos serviços injetados.

[Registro de serviços](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Extensions/ServiceCollectionExtensions.cs) · [Padrões de engenharia](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/docs/engineering-quality.md)
