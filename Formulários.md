## Validar antes de confirmar

Use `EditForm` quando a composição dos campos é explícita. Para formulários gerados por metadados, consulte `OmniDataForm` e os [esquemas de formulário](https://github.com/afernandes/Omni.Blazor/wiki/Configura%C3%A7%C3%A3o-tipada). O exemplo usa o projeto dos [primeiros passos](https://github.com/afernandes/Omni.Blazor/wiki/Primeiros-passos).

`Components/Pages/Cadastro.razor`

```razor
@page "/cadastro"

<h1>Cadastro</h1>
<EditForm Model="pessoa" OnValidSubmit="Confirmar">
    <DataAnnotationsValidator />
    <label for="nome">Nome</label>
    <OmniTextBox InputId="nome" @bind-Value="pessoa.Nome" />
    <ValidationMessage For="() => pessoa.Nome" />
    <OmniButton Type="submit" Text="Confirmar" />
</EditForm>
<p role="status">@resultado</p>
```

`Components/Pages/Pessoa.cs`

```csharp
using System.ComponentModel.DataAnnotations;

namespace WikiDemo.Components.Pages;

public sealed class Pessoa
{
    [Required(ErrorMessage = "Informe o nome.")]
    public string Nome { get; set; } = "";
}
```

`Components/Pages/Cadastro.razor.cs`

```csharp
namespace WikiDemo.Components.Pages;

public partial class Cadastro
{
    private readonly Pessoa pessoa = new();
    private string resultado = "";

    private void Confirmar() => resultado = $"Último nome confirmado: {pessoa.Nome}";
}
```

Envie o formulário vazio. Deve aparecer “Informe o nome.”. Preencha o campo, saia dele e envie novamente. O exemplo apenas mostra a última confirmação na tela. Em uma gravação remota, valide também no servidor, bloqueie envios duplicados e preserve os dados se houver erro.

`@bind-Value` conecta valor, mudança e expressão do campo. Mantenha a mesma instância do modelo durante a edição. Se construir um `EditContext` explícito, passe somente esse contexto ao formulário. Use um `InputId` exclusivo para cada rótulo.

[Entradas](https://github.com/afernandes/Omni.Blazor/wiki/API-Inputs) · [Componentes de formulário](https://github.com/afernandes/Omni.Blazor/wiki/API-Forms)
