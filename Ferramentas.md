## Consultar a API sem adivinhar parâmetros

| Recurso | Uso |
|---|---|
| [llms.txt](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/llms.txt) | Localizar o componente e sua categoria |
| [llms-full.txt](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/llms-full.txt) | Pesquisar parâmetros, eventos, slots e tokens |
| [components.json](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/docs/components.json) | Automatizar consultas ao manifesto |
| [Skill para aplicações](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/docs/agent-skill.md) | Configurar assistentes que compõem telas com Omni.Blazor |

## Servidor MCP local

```sh
dotnet tool install -g AndersonN.Omni.Blazor.Mcp --version 0.12.0
```

Configure o cliente MCP para executar `omni-blazor-mcp` por stdio. Em clientes com configuração JSON compatível, use a entrada abaixo.

```json
{
  "mcpServers": {
    "omni-blazor": {
      "command": "omni-blazor-mcp"
    }
  }
}
```

Consulte `get_catalog_info` e compare a versão com o pacote da aplicação. Use `search_components` para encontrar candidatos e `get_component` para confirmar nomes, tipos, valores de enumeração e slots. Para esquemas, consulte as ferramentas de configuração tipada. O catálogo é incorporado ao executável. Ao trocar de versão, atualize a ferramenta correspondente e reinicie o cliente.

[Instruções do repositório](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/AGENTS.md) · [Implementação do servidor](https://github.com/afernandes/Omni.Blazor/tree/v0.12.0/tools/Omni.Blazor.Mcp)
