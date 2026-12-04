## Traduzir textos e formatar valores

`CurrentUICulture` seleciona os textos da interface. `CurrentCulture` orienta datas, números e moeda. `AddOmniComponents()` registra o recurso `OmniBlazorResource` com textos pt-BR e inglês. As chaves públicas estão em `OmniTranslationKeys`.

### Substituir textos do componente

Em `Program.cs`, importe `Omni.Blazor` e `Omni.Blazor.Localization`. Antes de construir o host, registre as traduções e mantenha uma única chamada ao registro principal.

```csharp
builder.Services.AddOmniTranslations("fr", new Dictionary<string, string>
{
    [OmniTranslationKeys.Close] = "Fermer",
    [OmniTranslationKeys.Save] = "Enregistrer"
});
builder.Services.AddOmniComponents();
```

A tradução passa a ser usada quando a cultura de interface é francesa. Mantenha os textos de negócio em um recurso próprio. Para reutilização fora do Blazor, use `AndersonN.Omni.Localization`. Os pacotes `AndersonN.Omni.Localization.Json` e `AndersonN.Omni.Localization.Po` acrescentam leitores de catálogos.

### Escolher o alcance

- **Server** — configure as culturas aceitas no middleware e persista a escolha por usuário. Uma nova requisição pode precisar recriar o circuito.
- **WASM** — restaure a escolha antes de executar o host e publique os dados de globalização necessários.
- **Região da página** — consulte `OmniCultureScope` para restringir uma cultura à subárvore e `OmniCulturePicker` para a seleção.

Confira uma data, um valor com separador decimal, um plural e uma tradução ausente. Em idiomas da direita para a esquerda, verifique `dir`, setas, alinhamento e posição dos menus.

[RESX, JSON, PO, pluralização e fallback](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/docs/localization.md) · [Chaves de tradução](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Localization/OmniTranslationKeys.cs)
