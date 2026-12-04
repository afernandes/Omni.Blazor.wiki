## Roteiro de verificação por fluxo

Comece na tela publicada e use dados representativos. Uma inspeção de atributos ajuda a encontrar erros de marcação. A navegação real revela problemas de foco, anúncio e ordem de leitura.

| Fluxo | Como testar | Resultado esperado |
|---|---|---|
| Navegação | Tab, Shift+Tab e Enter desde o início da página | Foco visível, ordem coerente e acesso ao conteúdo principal |
| Cadastro | Envie dados inválidos e corrija cada campo | Rótulo, erro e instrução associados ao campo, sem perda de dados |
| Diálogo | Abra pelo teclado, percorra os controles e feche por Escape | Foco contido enquanto modal e devolvido a um destino lógico |
| Grade | Ordene, pagine e selecione usando o teclado | Cabeçalhos e estado da seleção identificáveis |
| Gráfico | Consulte a informação sem distinguir cores | Nome descritivo e valores disponíveis em texto ou tabela |
| Conteúdo dinâmico | Aguarde sucesso, falha e atualização parcial | Mudanças relevantes anunciadas sem deslocar o foco |

Repita nos temas claro e escuro, com zoom de 200%, largura estreita e movimento reduzido. Em botões só com ícone, forneça nome acessível. Evite usar cor como único indicador de erro.

## Registrar uma divergência

Anote componente, versão, rota, estado inicial, teclas e comportamento observado. Para leitor de tela, registre navegador, sistema, versão do leitor e anúncio ouvido. Para problemas visuais, inclua dimensão da janela e captura com o foco visível. A evidência de um estado vale para aquele fluxo e ambiente.

[Receita de formulário](https://github.com/afernandes/Omni.Blazor/wiki/Formul%C3%A1rios) · [Receita de gráfico com grade](https://github.com/afernandes/Omni.Blazor/wiki/Grades-e-gr%C3%A1ficos) · [Relatar problema](https://github.com/afernandes/Omni.Blazor/issues)
