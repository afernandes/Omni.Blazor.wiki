## Exibição e indicadores

[Escolha de esquema](https://github.com/afernandes/Omni.Blazor/wiki/Configura%C3%A7%C3%A3o-tipada) · [Componentes](https://github.com/afernandes/Omni.Blazor/wiki/API-Display)

- [ChartDataPointSchema](#chartdatapointschema)
- [ChartSchema](#chartschema)
- [ChartSchemaBuilder](#chartschemabuilder)
- [ChartSeriesBuilder](#chartseriesbuilder)
- [ChartSeriesSchema](#chartseriesschema)

## ChartDataPointSchema

<code>ChartDataPointSchema</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/ChartSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
ChartDataPointSchema <Clone>$()
string Category
ChartDataPointSchema(string Category, double Value, string Color, bool IsTotal, double X, double Size)
string Color
Void Deconstruct(String& Category, Double& Value, String& Color, Boolean& IsTotal, Nullable`1& X, Nullable`1& Size)
bool Equals(ChartDataPointSchema other)
bool Equals(object obj)
int GetHashCode()
bool IsTotal
double Size
string ToString()
double Value
double X
```

</details>


## ChartSchema

<code>ChartSchema</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/ChartSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
string AriaLabel
static ChartSchemaBuilder Builder()
ChartColorScheme ColorScheme
static ChartSchema Create(Action<ChartSchemaBuilder> configure)
string DonutCenterLabel
string DonutCenterValue
ChartSchema Extend(Action<ChartSchemaBuilder> configure)
string Height
ChartLegendPosition LegendPosition
IReadOnlyList<ChartSeriesSchema> Series
bool ShowGrid
string Title
Func<double, string> ValueFormatter
int ValueTicks
string Width
```

</details>


## ChartSchemaBuilder

<code>ChartSchemaBuilder</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/ChartSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
ChartSchemaBuilder Appearance(ChartColorScheme colorScheme, ChartLegendPosition legendPosition, bool showGrid)
ChartSchema Build()
ChartSchemaBuilder()
ChartSchemaBuilder ClearSeries()
ChartSchemaBuilder DonutCenter(string label, string value)
ChartSchemaBuilder Include(ChartSchema schema)
ChartSchemaBuilder Labels(string title, string ariaLabel, Func<double, string> valueFormatter, int valueTicks)
ChartSchemaBuilder OverrideSeries<TItem>(string title, IEnumerable<TItem> items, Expression<Func<TItem, string>> category, Expression<Func<TItem, double>> value, Action<ChartSeriesBuilder<TItem>> configure)
ChartSchemaBuilder Series(string title, IEnumerable<ChartDataPoint> points, Action<ChartSeriesBuilder<ChartDataPoint>> configure)
ChartSchemaBuilder Series<TItem>(string title, IEnumerable<TItem> items, Expression<Func<TItem, string>> category, Expression<Func<TItem, double>> value, Action<ChartSeriesBuilder<TItem>> configure)
ChartSchemaBuilder Size(string height, string width)
```

</details>


## ChartSeriesBuilder

<code>ChartSeriesBuilder&lt;TItem&gt;</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/ChartSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
ChartSeriesBuilder<TItem> BubbleSize(Expression<Func<TItem, double>> selector)
ChartSeriesBuilder<TItem> Color(string color)
ChartSeriesBuilder<TItem> GaugeRange(double minimum, double maximum)
ChartSeriesBuilder<TItem> Line(ChartInterpolation interpolation, double strokeWidth, bool showMarkers, double areaOpacity)
ChartSeriesBuilder<TItem> PointColor(Expression<Func<TItem, string>> selector)
ChartSeriesBuilder<TItem> TotalWhen(Expression<Func<TItem, bool>> predicate)
ChartSeriesBuilder<TItem> Type(ChartSeriesType type)
ChartSeriesBuilder<TItem> X(Expression<Func<TItem, double>> selector)
```

</details>


## ChartSeriesSchema

<code>ChartSeriesSchema</code> · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Models/ChartSchema.cs)

<details>
<summary>Consultar assinaturas</summary>

```text
double AreaOpacity
string Color
double GaugeMaximum
double GaugeMinimum
ChartInterpolation Interpolation
IReadOnlyList<ChartDataPointSchema> Points
bool ShowMarkers
double StrokeWidth
string Title
ChartSeriesType Type
```

</details>
