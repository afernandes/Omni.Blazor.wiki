## Criar uma página interativa

Ao final, o botão de uma página Blazor incrementará um contador sem recarregar a aplicação. Use o SDK .NET 10. O exemplo cria um Blazor Web App com interatividade Server global.

```sh
dotnet new blazor -n WikiDemo --interactivity Server --all-interactive
cd WikiDemo
dotnet add package AndersonN.Omni.Blazor --version 0.12.0
```

### 1. Registrar os serviços

Em `Program.cs`, adicione `using Omni.Blazor;` no topo. Antes de `builder.Build()`, inclua a linha abaixo. Preserve os registros do template.

```csharp
builder.Services.AddOmniComponents();
```

### 2. Importar os tipos e carregar o tema

Acrescente a `Components/_Imports.razor` os namespaces usados nas páginas desta Wiki.

```razor
@using Omni.Blazor.Components
@using Omni.Blazor.Models
@using Omni.Blazor.Services
```

Dentro de `<head>` em `Components/App.razor`, inclua `<OmniTheme Accent="blue" />`. Mantenha a folha `WikiDemo.styles.css` gerada pelo Blazor. Os módulos JavaScript são importados sob demanda.

### 3. Criar a tela

`Components/Pages/Contagem.razor`

```razor
@page "/contagem"

<h1>Contagem</h1>
<OmniButton Text="Somar um" OnClick="Somar" />
<p role="status">Total: @total</p>
```

`Components/Pages/Contagem.razor.cs`

```csharp
namespace WikiDemo.Components.Pages;

public partial class Contagem
{
    private int total;
    private void Somar() => total++;
}
```

### 4. Conferir o resultado

Execute `dotnet run`, abra a URL exibida e acrescente `/contagem`. Pressione Tab até o botão e Enter duas vezes. O total deve avançar de 0 para 2. Se o clique não produzir efeito, confira o [modo de renderização](https://github.com/afernandes/Omni.Blazor/wiki/Hospedagem). Se faltar estilo, veja [diagnóstico](https://github.com/afernandes/Omni.Blazor/wiki/Diagn%C3%B3stico).

Os exemplos seguintes usam a mesma pasta e namespace. Em outro projeto, ajuste o namespace das classes parciais.
