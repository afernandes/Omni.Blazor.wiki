## Quando usar um esquema

Um esquema concentra metadados de campos, colunas ou séries. É útil quando várias telas compartilham regras ou a configuração precisa ser testada fora do Razor. Para telas simples, os parâmetros e slots do [catálogo](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo) deixam a composição visível na página.

1. Escolha o tipo do modelo e uma chave estável para operações de edição.
2. Consulte a fábrica do esquema e os métodos do construtor correspondente.
3. Monte o esquema e passe-o ao parâmetro indicado no componente. Confira no código quando a coleção é materializada.
4. Recrie a configuração quando os dados ou metadados que ela captura mudarem. Teste coleções vazias, chaves repetidas e atualização de registro.

| Área | Ponto de partida |
|---|---|
| [Dados](https://github.com/afernandes/Omni.Blazor/wiki/Esquemas-Data) | Grade, filtros, importação, hierarquias, Kanban, Gantt, agenda e diagramas |
| [Exibição](https://github.com/afernandes/Omni.Blazor/wiki/Esquemas-Display) | Gráficos, séries e projeções de pontos |
| [Formulários](https://github.com/afernandes/Omni.Blazor/wiki/Esquemas-Forms) | Campos, validação e etapas |

As assinaturas abaixo de cada tipo seguem o manifesto da versão. O link de implementação inclui comentários e sobrecargas.
