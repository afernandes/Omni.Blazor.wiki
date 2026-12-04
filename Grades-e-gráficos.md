## Comparar valores e consultar os dados

A página usa o mesmo conjunto de dados para o gráfico e a grade. A grade permite consultar os números sem depender da leitura visual da linha. Siga os [primeiros passos](https://github.com/afernandes/Omni.Blazor/wiki/Primeiros-passos) antes de adicionar os arquivos.

`Components/Pages/Volume.razor`

```razor
@page "/volume"

<h1>Pedidos por dia</h1>
<OmniChart Series="series" AriaLabel="Pedidos por dia. Valores na grade a seguir." />
<OmniDataGrid TItem="ChartDataPoint" Data="pontos" AllowSorting AllowPaging PageSize="10">
    <Columns>
        <OmniDataGridColumn TItem="ChartDataPoint" Title="Dia" Property="@(p => p.Category)" />
        <OmniDataGridColumn TItem="ChartDataPoint" Title="Pedidos" Property="@(p => (object)p.Value)" />
    </Columns>
</OmniDataGrid>
```

`Components/Pages/Volume.razor.cs`

```csharp
using Omni.Blazor.Models;

namespace WikiDemo.Components.Pages;

public partial class Volume
{
    private static readonly ChartDataPoint[] pontos =
    [
        new() { Category = "Segunda", Value = 18 },
        new() { Category = "Terça", Value = 25 },
        new() { Category = "Quarta", Value = 21 }
    ];

    private readonly ChartSeries[] series =
    [
        new() { Title = "Pedidos", Points = pontos }
    ];
}
```

### Conferir e ampliar

A terça-feira deve ter o maior volume. Ordene a coluna Pedidos e confira 18, 21 e 25. A ordem cronológica do gráfico deve continuar intacta. Ao trocar os dados, forneça uma nova série para que a projeção seja recalculada.

Para grandes consultas, aplique o filtro e uma ordenação estável antes de paginar. Calcule o total filtrado antes de recortar a página. Para gráficos densos, agregue por intervalo e disponibilize os valores detalhados em tabela ou exportação. Compare tempo até a pintura e memória no navegador com o mesmo volume e a mesma alternativa acessível.

[Grade e colunas](https://github.com/afernandes/Omni.Blazor/wiki/API-Data) · [Gráficos](https://github.com/afernandes/Omni.Blazor/wiki/API-Display) · [Configuração tipada](https://github.com/afernandes/Omni.Blazor/wiki/Configura%C3%A7%C3%A3o-tipada)
