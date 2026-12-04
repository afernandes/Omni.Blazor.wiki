## Definir aparência e densidade

O tema usa propriedades CSS com prefixo `--omni-`. Os atributos do elemento `html` escolhem a paleta, o modo e o espaçamento. Em um documento estático, comece com esta abertura.

```html
<html lang="pt-BR" data-theme="light" data-accent="blue" data-density="comfortable">
```

| Atributo | Escolhas |
|---|---|
| `data-theme` | `light`, `dark` |
| `data-density` | `compact`, `comfortable`, `spacious` |
| `data-accent` | `amber`, `crimson`, `emerald`, `blue`, `violet`, `teal`, `cyan`, `indigo`, `fuchsia`, `lime`, `orange`, `rose` |

Em um documento Razor, `OmniTheme` carrega a folha e aplica a preferência inicial. Uma escolha salva em `omni.theme` tem precedência sobre os valores iniciais. Use `OmniAppearanceToggle` para alternar a aparência e `OmniThemePicker` para expor opções ao usuário.

## Personalizar uma região

Aplique uma classe ao contêiner. Os componentes descendentes herdam os valores. Mantenha a regra na folha da aplicação.

```css
.area-pedidos {
    --omni-accent: #2563eb;
    --omni-accent-hover: #1d4ed8;
    color: var(--omni-fg);
    background: var(--omni-bg);
}
```

Use `OmniStack` para uma sequência e `OmniRow` com `OmniCol` para uma grade. Verifique quebra de textos longos e ordem de leitura antes de ocultar controles em telas estreitas. Para um estilo que precisa atravessar o limite de um componente filho, prefira tokens herdados ou uma regra global delimitada pela classe do contêiner.

[Componentes de layout](https://github.com/afernandes/Omni.Blazor/wiki/API-Layout) · [Fontes do tema](https://github.com/afernandes/Omni.Blazor/tree/v0.12.0/src/Omni.Blazor/Themes) · [Verificação de acessibilidade](https://github.com/afernandes/Omni.Blazor/wiki/Acessibilidade)
