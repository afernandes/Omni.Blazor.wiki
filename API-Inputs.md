## Entradas

[Todas as categorias](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo) · [Como ler a API](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo#leitura-da-api)

| Componente | Finalidade |
|---|---|
| [OmniAutoComplete](#omniautocomplete) | Sugestões ao digitar |
| [OmniCalendar](#omnicalendar) | Calendário |
| [OmniCheckBox](#omnicheckbox) | Caixa de seleção |
| [OmniCheckBoxList](#omnicheckboxlist) | Lista de caixas |
| [OmniColorPicker](#omnicolorpicker) | Seleção de cor |
| [OmniDatePicker](#omnidatepicker) | Data |
| [OmniDateRangePicker](#omnidaterangepicker) | Intervalo de datas |
| [OmniEntityPicker](#omnientitypicker) | Busca de entidade |
| [OmniFileUpload](#omnifileupload) | Envio de arquivos |
| [OmniFormField](#omniformfield) | Composição de campo |
| [OmniListBox](#omnilistbox) | Lista de seleção |
| [OmniMaskedTextBox](#omnimaskedtextbox) | Entrada com máscara |
| [OmniMultiListBox](#omnimultilistbox) | Lista multisseleção |
| [OmniMultiSelect](#omnimultiselect) | Seletor múltiplo |
| [OmniNumeric](#omninumeric) | Entrada numérica |
| [OmniPassword](#omnipassword) | Senha |
| [OmniPasswordStrength](#omnipasswordstrength) | Força da senha |
| [OmniPickList](#omnipicklist) | Transferência entre listas |
| [OmniQtyStepper](#omniqtystepper) | Ajuste de quantidade |
| [OmniRadio](#omniradio) | Opção exclusiva |
| [OmniRadioGroup](#omniradiogroup) | Grupo de opções |
| [OmniRating](#omnirating) | Avaliação |
| [OmniSecurityCode](#omnisecuritycode) | Código de verificação |
| [OmniSelect](#omniselect) | Seleção simples |
| [OmniSignaturePad](#omnisignaturepad) | Coleta de assinatura |
| [OmniSlider](#omnislider) | Controle deslizante |
| [OmniSpeechToText](#omnispeechtotext) | Transcrição de voz |
| [OmniSpeechToTextButton](#omnispeechtotextbutton) | Acionador de transcrição |
| [OmniSwitch](#omniswitch) | Alternância binária |
| [OmniTagInput](#omnitaginput) | Entrada de etiquetas |
| [OmniTextArea](#omnitextarea) | Texto multilinha |
| [OmniTextBox](#omnitextbox) | Texto de uma linha |
| [OmniTimePicker](#omnitimepicker) | Horário |
| [OmniVirtualKeyboard](#omnivirtualkeyboard) | Teclado virtual |

## OmniAutoComplete

Sugestões ao digitar · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniAutoComplete.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/SelectPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniAutoCompleteTests.cs)

<details>
<summary>Consultar contrato (31 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Clearable</code> | <code>bool</code> | Parâmetro | — |
| <code>DebounceMs</code> | <code>int</code> | Parâmetro | — |
| <code>EmptyText</code> | <code>string</code> | Parâmetro | — |
| <code>ItemTemplate</code> | <code>RenderFragment&lt;TItem&gt;</code> | Slot | — |
| <code>Items</code> | <code>IEnumerable&lt;TItem&gt;</code> | Parâmetro | — |
| <code>ItemsProvider</code> | <code>OmniItemsProvider&lt;TItem&gt;</code> | Parâmetro | — |
| <code>ItemsProviderFailed</code> | <code>EventCallback&lt;Exception&gt;</code> | Evento | — |
| <code>LoadErrorText</code> | <code>string</code> | Parâmetro | — |
| <code>LoadMoreText</code> | <code>string</code> | Parâmetro | — |
| <code>LoadingText</code> | <code>string</code> | Parâmetro | — |
| <code>MaxProviderItems</code> | <code>int</code> | Parâmetro | — |
| <code>MinSearchLength</code> | <code>int</code> | Parâmetro | — |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>ProviderPageSize</code> | <code>int</code> | Parâmetro | — |
| <code>RetryText</code> | <code>string</code> | Parâmetro | — |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | — · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>TextSelector</code> | <code>Func&lt;TItem, string&gt;</code> | Parâmetro obrigatório | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>Required</code> | <code>bool</code> | Parâmetro | — |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>TItem</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;TItem&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;TItem&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniCalendar

Calendário · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniCalendar.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniCalendarTests.cs)

<details>
<summary>Consultar contrato (25 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AutoFocus</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>DateRender</code> | <code>Action&lt;DateRenderEventArgs&gt;</code> | Parâmetro | — |
| <code>DisableWeekends</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>DisabledDates</code> | <code>Func&lt;DateOnly, bool&gt;</code> | Parâmetro | — |
| <code>FirstDayOfWeek</code> | <code>DayOfWeek</code> | Parâmetro | — · <code>Sunday</code>, <code>Monday</code>, <code>Tuesday</code>, <code>Wednesday</code>, <code>Thursday</code>, <code>Friday</code>, <code>Saturday</code> |
| <code>Footer</code> | <code>RenderFragment</code> | Slot | — |
| <code>InitialViewDate</code> | <code>DateOnly</code> | Parâmetro | — |
| <code>MaxDate</code> | <code>DateOnly</code> | Parâmetro | — |
| <code>MinDate</code> | <code>DateOnly</code> | Parâmetro | — |
| <code>OnDateSelected</code> | <code>EventCallback&lt;DateOnly&gt;</code> | Evento | — |
| <code>OnDayHover</code> | <code>EventCallback&lt;DateOnly&gt;</code> | Evento | — |
| <code>OnEscape</code> | <code>EventCallback</code> | Evento | — |
| <code>RangeEnd</code> | <code>DateOnly</code> | Parâmetro | — |
| <code>RangeHoverEnd</code> | <code>DateOnly</code> | Parâmetro | — |
| <code>RangeStart</code> | <code>DateOnly</code> | Parâmetro | — |
| <code>Selected</code> | <code>DateOnly</code> | Parâmetro | — |
| <code>ShowNavButtons</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ShowNextButton</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ShowPrevButton</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ShowWeekNumbers</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ViewMonth</code> | <code>DateOnly</code> | Parâmetro | — |
| <code>ViewMonthChanged</code> | <code>EventCallback&lt;DateOnly&gt;</code> | Evento | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniCheckBox

Caixa de seleção · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniCheckBox.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Data/ChatPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniCheckBoxTests.cs)

<details>
<summary>Consultar contrato (17 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Label</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ValueChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;bool&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniCheckBoxList

Lista de caixas · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniCheckBoxList.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/SelectionExtrasPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniCheckBoxListTests.cs)

<details>
<summary>Consultar contrato (22 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>DescriptionSelector</code> | <code>Func&lt;TValue, string&gt;</code> | Parâmetro | — |
| <code>DisabledSelector</code> | <code>Func&lt;TValue, bool&gt;</code> | Parâmetro | — |
| <code>Items</code> | <code>IEnumerable&lt;TValue&gt;</code> | Parâmetro | — |
| <code>Orientation</code> | <code>Orientation</code> | Parâmetro | — · <code>Horizontal</code>, <code>Vertical</code> |
| <code>TextSelector</code> | <code>Func&lt;TValue, string&gt;</code> | Parâmetro | — |
| <code>ValueSelector</code> | <code>Func&lt;TValue, TValue&gt;</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>Required</code> | <code>bool</code> | Parâmetro | — |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>IEnumerable&lt;TValue&gt;</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;IEnumerable&lt;TValue&gt;&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;IEnumerable&lt;TValue&gt;&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniColorPicker

Seleção de cor · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniColorPicker.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/ColorPickerPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniColorPickerTests.cs)

<details>
<summary>Consultar contrato (20 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>DefaultColor</code> | <code>string</code> | Parâmetro | <code>#d97706</code> |
| <code>Palette</code> | <code>IEnumerable&lt;string&gt;</code> | Parâmetro | — |
| <code>ShowAlpha</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ShowInput</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ShowPresets</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>string</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;string&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniDatePicker

Data · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniDatePicker.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/DatePickerPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniDatePickerTests.cs)

<details>
<summary>Consultar contrato (35 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Clearable</code> | <code>bool</code> | Parâmetro | — |
| <code>DateFormat</code> | <code>string</code> | Parâmetro | — |
| <code>DateRender</code> | <code>Action&lt;DateRenderEventArgs&gt;</code> | Parâmetro | — |
| <code>DisableWeekends</code> | <code>bool</code> | Parâmetro | — |
| <code>DisabledDates</code> | <code>Func&lt;DateOnly, bool&gt;</code> | Parâmetro | — |
| <code>FirstDayOfWeek</code> | <code>DayOfWeek</code> | Parâmetro | — · <code>Sunday</code>, <code>Monday</code>, <code>Tuesday</code>, <code>Wednesday</code>, <code>Thursday</code>, <code>Friday</code>, <code>Saturday</code> |
| <code>Footer</code> | <code>RenderFragment</code> | Slot | — |
| <code>HourFormat</code> | <code>string</code> | Parâmetro | — |
| <code>InitialViewDate</code> | <code>DateOnly</code> | Parâmetro | — |
| <code>Inline</code> | <code>bool</code> | Parâmetro | — |
| <code>MaxDate</code> | <code>DateOnly</code> | Parâmetro | — |
| <code>MinDate</code> | <code>DateOnly</code> | Parâmetro | — |
| <code>MinutesStep</code> | <code>int</code> | Parâmetro | — |
| <code>ParseInput</code> | <code>Func&lt;string, DateTime&gt;</code> | Parâmetro | — |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>SecondsStep</code> | <code>int</code> | Parâmetro | — |
| <code>ShowSeconds</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowTime</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowTimeOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowWeekNumbers</code> | <code>bool</code> | Parâmetro | — |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | — · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>Required</code> | <code>bool</code> | Parâmetro | — |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>TValue</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;TValue&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;TValue&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniDateRangePicker

Intervalo de datas · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniDateRangePicker.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/DatePickerPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniDateRangePickerTests.cs)

<details>
<summary>Consultar contrato (25 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ApplyText</code> | <code>string</code> | Parâmetro | — |
| <code>AutoApply</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>CancelText</code> | <code>string</code> | Parâmetro | — |
| <code>ClearText</code> | <code>string</code> | Parâmetro | — |
| <code>DateFormat</code> | <code>string</code> | Parâmetro | — |
| <code>DateRender</code> | <code>Action&lt;DateRenderEventArgs&gt;</code> | Parâmetro | — |
| <code>DisableWeekends</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>DisabledDates</code> | <code>Func&lt;DateOnly, bool&gt;</code> | Parâmetro | — |
| <code>FirstDayOfWeek</code> | <code>DayOfWeek</code> | Parâmetro | — · <code>Sunday</code>, <code>Monday</code>, <code>Tuesday</code>, <code>Wednesday</code>, <code>Thursday</code>, <code>Friday</code>, <code>Saturday</code> |
| <code>From</code> | <code>DateOnly</code> | Parâmetro | — |
| <code>FromChanged</code> | <code>EventCallback&lt;DateOnly&gt;</code> | Evento | — |
| <code>FromExpression</code> | <code>Expression&lt;Func&lt;DateOnly&gt;&gt;</code> | Parâmetro | — |
| <code>MaxDate</code> | <code>DateOnly</code> | Parâmetro | — |
| <code>MinDate</code> | <code>DateOnly</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>Presets</code> | <code>IReadOnlyList&lt;DateRangePreset&gt;</code> | Parâmetro | — |
| <code>ShowClearButton</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ShowWeekNumbers</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>To</code> | <code>DateOnly</code> | Parâmetro | — |
| <code>ToChanged</code> | <code>EventCallback&lt;DateOnly&gt;</code> | Evento | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniEntityPicker

Busca de entidade · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniEntityPicker.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Inputs/EntityPickerPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniEntityPickerTests.cs)

<details>
<summary>Consultar contrato (39 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AllowClear</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowPaging</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowSearch</code> | <code>bool</code> | Parâmetro | — |
| <code>ClearText</code> | <code>string</code> | Parâmetro | — |
| <code>CloseText</code> | <code>string</code> | Parâmetro | — |
| <code>ColumnTitle</code> | <code>string</code> | Parâmetro | — |
| <code>Columns</code> | <code>RenderFragment</code> | Slot | — |
| <code>DataProvider</code> | <code>GridDataProvider&lt;TItem&gt;</code> | Parâmetro | — |
| <code>EmptyKey</code> | <code>Func&lt;TKey, bool&gt;</code> | Parâmetro | — |
| <code>EmptyText</code> | <code>string</code> | Parâmetro | — |
| <code>GridSchema</code> | <code>DataGridSchema&lt;TItem&gt;</code> | Parâmetro | — |
| <code>Items</code> | <code>IEnumerable&lt;TItem&gt;</code> | Parâmetro | — |
| <code>KeySelector</code> | <code>Func&lt;TItem, TKey&gt;</code> | Parâmetro obrigatório | — |
| <code>LoadingTemplate</code> | <code>RenderFragment</code> | Slot | — |
| <code>PageSize</code> | <code>int</code> | Parâmetro | — |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>Presentation</code> | <code>EntityPickerPresentation</code> | Parâmetro | — · <code>Dialog</code>, <code>Drawer</code> |
| <code>ResolveFailed</code> | <code>EventCallback&lt;Exception&gt;</code> | Evento | — |
| <code>ResolveItem</code> | <code>EntityPickerResolver&lt;TItem, TKey&gt;</code> | Parâmetro | — |
| <code>SearchPlaceholder</code> | <code>string</code> | Parâmetro | — |
| <code>SelectedItem</code> | <code>TItem</code> | Parâmetro | — |
| <code>SelectedItemChanged</code> | <code>EventCallback&lt;TItem&gt;</code> | Evento | — |
| <code>TextSelector</code> | <code>Func&lt;TItem, string&gt;</code> | Parâmetro obrigatório | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Width</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>Required</code> | <code>bool</code> | Parâmetro | — |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>TKey</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;TKey&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;TKey&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniFileUpload

Envio de arquivos · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniFileUpload.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/UploadPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniFileUploadTests.cs)

<details>
<summary>Consultar contrato (13 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Accept</code> | <code>string</code> | Parâmetro | — |
| <code>FilesExpression</code> | <code>Expression&lt;Func&lt;IReadOnlyList&lt;IBrowserFile&gt;&gt;&gt;</code> | Parâmetro | — |
| <code>HintText</code> | <code>string</code> | Parâmetro | — |
| <code>LabelText</code> | <code>string</code> | Parâmetro | — |
| <code>MaxFileCount</code> | <code>int</code> | Parâmetro | <code>0</code> |
| <code>MaxFileSize</code> | <code>long</code> | Parâmetro | <code>10485760</code> |
| <code>Multiple</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnFileRemoved</code> | <code>EventCallback&lt;IBrowserFile&gt;</code> | Evento | — |
| <code>OnFilesSelected</code> | <code>EventCallback&lt;IReadOnlyList&lt;IBrowserFile&gt;&gt;</code> | Evento | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniFormField

Composição de campo · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniFormField.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/FormFieldPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniFormFieldTests.cs)

<details>
<summary>Consultar contrato (12 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Error</code> | <code>string</code> | Parâmetro | — |
| <code>For</code> | <code>string</code> | Parâmetro | — |
| <code>Hint</code> | <code>string</code> | Parâmetro | — |
| <code>HintRight</code> | <code>string</code> | Parâmetro | — |
| <code>Label</code> | <code>string</code> | Parâmetro | — |
| <code>LabelContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ValidationFor</code> | <code>Expression&lt;Func&lt;object&gt;&gt;</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniListBox

Lista de seleção · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniListBox.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/SelectionExtrasPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniListBoxTests.cs)

<details>
<summary>Consultar contrato (22 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>DescriptionSelector</code> | <code>Func&lt;TValue, string&gt;</code> | Parâmetro | — |
| <code>DisabledSelector</code> | <code>Func&lt;TValue, bool&gt;</code> | Parâmetro | — |
| <code>IconSelector</code> | <code>Func&lt;TValue, string&gt;</code> | Parâmetro | — |
| <code>Items</code> | <code>IEnumerable&lt;TValue&gt;</code> | Parâmetro | — |
| <code>MaxHeight</code> | <code>string</code> | Parâmetro | — |
| <code>TextSelector</code> | <code>Func&lt;TValue, string&gt;</code> | Parâmetro | — |
| <code>ValueSelector</code> | <code>Func&lt;TValue, TValue&gt;</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>Required</code> | <code>bool</code> | Parâmetro | — |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>TValue</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;TValue&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;TValue&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniMaskedTextBox

Entrada com máscara · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniMaskedTextBox.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/MaskedPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniMaskedTextBoxTests.cs)

<details>
<summary>Consultar contrato (19 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Autocomplete</code> | <code>string</code> | Parâmetro | — |
| <code>KeepMask</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Mask</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>string</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;string&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniMultiListBox

Lista multisseleção · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniMultiListBox.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/SelectionExtrasPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniMultiListBoxTests.cs)

<details>
<summary>Consultar contrato (22 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>DescriptionSelector</code> | <code>Func&lt;TValue, string&gt;</code> | Parâmetro | — |
| <code>DisabledSelector</code> | <code>Func&lt;TValue, bool&gt;</code> | Parâmetro | — |
| <code>IconSelector</code> | <code>Func&lt;TValue, string&gt;</code> | Parâmetro | — |
| <code>Items</code> | <code>IEnumerable&lt;TValue&gt;</code> | Parâmetro | — |
| <code>MaxHeight</code> | <code>string</code> | Parâmetro | — |
| <code>TextSelector</code> | <code>Func&lt;TValue, string&gt;</code> | Parâmetro | — |
| <code>ValueSelector</code> | <code>Func&lt;TValue, TValue&gt;</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>Required</code> | <code>bool</code> | Parâmetro | — |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>IEnumerable&lt;TValue&gt;</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;IEnumerable&lt;TValue&gt;&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;IEnumerable&lt;TValue&gt;&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniMultiSelect

Seletor múltiplo · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniMultiSelect.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/SelectionExtrasPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniMultiSelectTests.cs)

<details>
<summary>Consultar contrato (35 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>DebounceMs</code> | <code>int</code> | Parâmetro | — |
| <code>DescriptionSelector</code> | <code>Func&lt;TValue, string&gt;</code> | Parâmetro | — |
| <code>DisabledSelector</code> | <code>Func&lt;TValue, bool&gt;</code> | Parâmetro | — |
| <code>IconSelector</code> | <code>Func&lt;TValue, string&gt;</code> | Parâmetro | — |
| <code>Items</code> | <code>IEnumerable&lt;TValue&gt;</code> | Parâmetro | — |
| <code>ItemsProvider</code> | <code>OmniItemsProvider&lt;TValue&gt;</code> | Parâmetro | — |
| <code>ItemsProviderFailed</code> | <code>EventCallback&lt;Exception&gt;</code> | Evento | — |
| <code>LoadErrorText</code> | <code>string</code> | Parâmetro | — |
| <code>LoadMoreText</code> | <code>string</code> | Parâmetro | — |
| <code>LoadingText</code> | <code>string</code> | Parâmetro | — |
| <code>MaxProviderItems</code> | <code>int</code> | Parâmetro | — |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>PopoverMaxHeight</code> | <code>string</code> | Parâmetro | — |
| <code>PopoverWidth</code> | <code>string</code> | Parâmetro | — |
| <code>ProviderPageSize</code> | <code>int</code> | Parâmetro | — |
| <code>RetryText</code> | <code>string</code> | Parâmetro | — |
| <code>SearchPlaceholder</code> | <code>string</code> | Parâmetro | — |
| <code>Searchable</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowClearAll</code> | <code>bool</code> | Parâmetro | — |
| <code>TextSelector</code> | <code>Func&lt;TValue, string&gt;</code> | Parâmetro | — |
| <code>ValueSelector</code> | <code>Func&lt;TValue, TValue&gt;</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>Required</code> | <code>bool</code> | Parâmetro | — |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>IEnumerable&lt;TValue&gt;</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;IEnumerable&lt;TValue&gt;&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;IEnumerable&lt;TValue&gt;&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniNumeric

Entrada numérica · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniNumeric.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/NumericPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniNumericTests.cs)

<details>
<summary>Consultar contrato (26 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AutoDecimalSeparator</code> | <code>bool</code> | Parâmetro | — |
| <code>Decimals</code> | <code>int</code> | Parâmetro | — |
| <code>Format</code> | <code>string</code> | Parâmetro | — |
| <code>Max</code> | <code>decimal</code> | Parâmetro | — |
| <code>Min</code> | <code>decimal</code> | Parâmetro | — |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>Prefix</code> | <code>string</code> | Parâmetro | — |
| <code>ShowSpinButtons</code> | <code>bool</code> | Parâmetro | — |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | — · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Step</code> | <code>decimal</code> | Parâmetro | — |
| <code>Suffix</code> | <code>string</code> | Parâmetro | — |
| <code>Wrap</code> | <code>bool</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>Required</code> | <code>bool</code> | Parâmetro | — |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>TValue</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;TValue&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;TValue&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniPassword

Senha · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniPassword.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Inputs/PasswordStrengthPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniPasswordTests.cs)

<details>
<summary>Consultar contrato (19 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Autocomplete</code> | <code>string</code> | Parâmetro | <code>current-password</code> |
| <code>MinLength</code> | <code>int</code> | Parâmetro | — |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>ShowToggle</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>string</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;string&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniPasswordStrength

Força da senha · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniPasswordStrength.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Inputs/PasswordStrengthPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniPasswordStrengthTests.cs)

<details>
<summary>Consultar contrato (14 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>LabelText</code> | <code>string</code> | Parâmetro | — |
| <code>MinLength</code> | <code>int</code> | Parâmetro | <code>8</code> |
| <code>Password</code> | <code>string</code> | Parâmetro | — |
| <code>RequireDigit</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>RequireLowercase</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>RequireSymbol</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>RequireUppercase</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>RequiredUniqueChars</code> | <code>int</code> | Parâmetro | <code>0</code> |
| <code>Rules</code> | <code>IEnumerable&lt;OmniPasswordRule&gt;</code> | Parâmetro | — |
| <code>ShowLabel</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ShowRules</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniPickList

Transferência entre listas · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniPickList.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/PickListPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniPickListTests.cs)

<details>
<summary>Consultar contrato (26 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AllowFiltering</code> | <code>bool</code> | Parâmetro | — |
| <code>AllowMoveAll</code> | <code>bool</code> | Parâmetro | — |
| <code>ButtonSize</code> | <code>ComponentSize</code> | Parâmetro | — · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>ButtonVariant</code> | <code>ButtonVariant</code> | Parâmetro | — · <code>Default</code>, <code>Primary</code>, <code>Ghost</code>, <code>Danger</code>, <code>Link</code> |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>DisabledSelector</code> | <code>Func&lt;TItem, bool&gt;</code> | Parâmetro | — |
| <code>FilterPlaceholder</code> | <code>string</code> | Parâmetro | — |
| <code>IconSelector</code> | <code>Func&lt;TItem, string&gt;</code> | Parâmetro | — |
| <code>ListHeight</code> | <code>string</code> | Parâmetro | — |
| <code>Moved</code> | <code>EventCallback&lt;PickListMoveEventArgs&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>Orientation</code> | <code>Orientation</code> | Parâmetro | — · <code>Horizontal</code>, <code>Vertical</code> |
| <code>ShowHeader</code> | <code>bool</code> | Parâmetro | — |
| <code>Source</code> | <code>IEnumerable&lt;TItem&gt;</code> | Parâmetro | — |
| <code>SourceChanged</code> | <code>EventCallback&lt;IEnumerable&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>SourceEmptyText</code> | <code>string</code> | Parâmetro | — |
| <code>SourceHeader</code> | <code>RenderFragment</code> | Slot | — |
| <code>SourceTitle</code> | <code>string</code> | Parâmetro | — |
| <code>Target</code> | <code>IEnumerable&lt;TItem&gt;</code> | Parâmetro | — |
| <code>TargetChanged</code> | <code>EventCallback&lt;IEnumerable&lt;TItem&gt;&gt;</code> | Evento | — |
| <code>TargetEmptyText</code> | <code>string</code> | Parâmetro | — |
| <code>TargetHeader</code> | <code>RenderFragment</code> | Slot | — |
| <code>TargetTitle</code> | <code>string</code> | Parâmetro | — |
| <code>TextSelector</code> | <code>Func&lt;TItem, string&gt;</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniQtyStepper

Ajuste de quantidade · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniQtyStepper.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/QtyStepperPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniQtyStepperTests.cs)

<details>
<summary>Consultar contrato (17 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Max</code> | <code>int</code> | Parâmetro | — |
| <code>Min</code> | <code>int</code> | Parâmetro | <code>1</code> |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>int</code> | Parâmetro | <code>0</code> |
| <code>ValueChanged</code> | <code>EventCallback&lt;int&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;int&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniRadio

Opção exclusiva · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniRadio.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/CheckSwitchRadioPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniRadioTests.cs)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>Label</code> | <code>string</code> | Parâmetro | — |
| <code>Value</code> | <code>TValue</code> | Parâmetro obrigatório | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniRadioGroup

Grupo de opções · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniRadioGroup.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/CheckSwitchRadioPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniRadioGroupTests.cs)

<details>
<summary>Consultar contrato (16 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Orientation</code> | <code>Orientation</code> | Parâmetro | — · <code>Horizontal</code>, <code>Vertical</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>Required</code> | <code>bool</code> | Parâmetro | — |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>TValue</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;TValue&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;TValue&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniRating

Avaliação · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniRating.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/SliderRatingPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniRatingTests.cs)

<details>
<summary>Consultar contrato (24 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AllowClear</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Color</code> | <code>string</code> | Parâmetro | — |
| <code>EmptyIconName</code> | <code>string</code> | Parâmetro | <code>star</code> |
| <code>FullIconName</code> | <code>string</code> | Parâmetro | <code>star</code> |
| <code>HalfStep</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Max</code> | <code>int</code> | Parâmetro | <code>5</code> |
| <code>ShowValue</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>ValueFormatter</code> | <code>Func&lt;double, string&gt;</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>double</code> | Parâmetro | <code>0</code> |
| <code>ValueChanged</code> | <code>EventCallback&lt;double&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;double&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniSecurityCode

Código de verificação · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniSecurityCode.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/SecurityCodePage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniSecurityCodeTests.cs)

<details>
<summary>Consultar contrato (18 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Count</code> | <code>int</code> | Parâmetro | <code>4</code> |
| <code>Gap</code> | <code>string</code> | Parâmetro | <code>8px</code> |
| <code>Type</code> | <code>SecurityCodeType</code> | Parâmetro | <code>Text</code> · <code>Text</code>, <code>Numeric</code>, <code>Password</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>string</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;string&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniSelect

Seleção simples · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniSelect.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/SelectPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniSelectTests.cs)

<details>
<summary>Consultar contrato (34 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Clearable</code> | <code>bool</code> | Parâmetro | — |
| <code>EmptyTemplate</code> | <code>RenderFragment</code> | Slot | — |
| <code>EmptyText</code> | <code>string</code> | Parâmetro | — |
| <code>ErrorTemplate</code> | <code>RenderFragment&lt;OmniItemsProviderErrorContext&gt;</code> | Slot | — |
| <code>Items</code> | <code>IEnumerable&lt;TValue&gt;</code> | Parâmetro | — |
| <code>ItemsProvider</code> | <code>OmniItemsProvider&lt;TValue&gt;</code> | Parâmetro | — |
| <code>ItemsProviderFailed</code> | <code>EventCallback&lt;Exception&gt;</code> | Evento | — |
| <code>LoadErrorText</code> | <code>string</code> | Parâmetro | — |
| <code>LoadMoreText</code> | <code>string</code> | Parâmetro | — |
| <code>LoadingTemplate</code> | <code>RenderFragment</code> | Slot | — |
| <code>LoadingText</code> | <code>string</code> | Parâmetro | — |
| <code>MaxProviderItems</code> | <code>int</code> | Parâmetro | — |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>ProviderPageSize</code> | <code>int</code> | Parâmetro | — |
| <code>ProviderVersion</code> | <code>long</code> | Parâmetro | — |
| <code>RetryText</code> | <code>string</code> | Parâmetro | — |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | — · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>TextSelector</code> | <code>Func&lt;TValue, string&gt;</code> | Parâmetro | — |
| <code>ValueSelector</code> | <code>Func&lt;TValue, TValue&gt;</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>Required</code> | <code>bool</code> | Parâmetro | — |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>TValue</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;TValue&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;TValue&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniSignaturePad

Coleta de assinatura · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniSignaturePad.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Inputs/SignaturePadPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniSignaturePadTests.cs)

<details>
<summary>Consultar contrato (27 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>BackgroundColor</code> | <code>string</code> | Parâmetro | <code>#ffffff</code> |
| <code>ClearText</code> | <code>string</code> | Parâmetro | — |
| <code>EmptyText</code> | <code>string</code> | Parâmetro | — |
| <code>Format</code> | <code>SignaturePadFormat</code> | Parâmetro | <code>Png</code> · <code>Png</code>, <code>Jpeg</code>, <code>Svg</code> |
| <code>Height</code> | <code>int</code> | Parâmetro | <code>220</code> |
| <code>Quality</code> | <code>double</code> | Parâmetro | <code>0.92</code> |
| <code>ShowToolbar</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>SignedText</code> | <code>string</code> | Parâmetro | — |
| <code>StrokeColor</code> | <code>string</code> | Parâmetro | <code>#111827</code> |
| <code>StrokeCompleted</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>StrokeWidth</code> | <code>double</code> | Parâmetro | <code>2</code> |
| <code>UndoText</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>string</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;string&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniSlider

Controle deslizante · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniSlider.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/SliderRatingPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniSliderTests.cs)

<details>
<summary>Consultar contrato (28 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Color</code> | <code>string</code> | Parâmetro | — |
| <code>Marks</code> | <code>IEnumerable&lt;SliderMark&gt;</code> | Parâmetro | — |
| <code>Max</code> | <code>double</code> | Parâmetro | <code>100</code> |
| <code>Min</code> | <code>double</code> | Parâmetro | <code>0</code> |
| <code>Range</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ShowTicks</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ShowValueLabel</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Step</code> | <code>double</code> | Parâmetro | <code>1</code> |
| <code>ValueEnd</code> | <code>double</code> | Parâmetro | <code>0</code> |
| <code>ValueEndChanged</code> | <code>EventCallback&lt;double&gt;</code> | Evento | — |
| <code>ValueFormatter</code> | <code>Func&lt;double, string&gt;</code> | Parâmetro | — |
| <code>ValueStart</code> | <code>double</code> | Parâmetro | <code>0</code> |
| <code>ValueStartChanged</code> | <code>EventCallback&lt;double&gt;</code> | Evento | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>double</code> | Parâmetro | <code>0</code> |
| <code>ValueChanged</code> | <code>EventCallback&lt;double&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;double&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniSpeechToText

Transcrição de voz · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniSpeechToText.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/SpeechToTextPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniSpeechToTextTests.cs)

<details>
<summary>Consultar contrato (11 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ChildContent</code> | <code>RenderFragment&lt;SpeechContext&gt;</code> | Slot | — |
| <code>Continuous</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>InterimResults</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Language</code> | <code>string</code> | Parâmetro | — |
| <code>MaxAlternatives</code> | <code>int</code> | Parâmetro | <code>1</code> |
| <code>OnEnd</code> | <code>EventCallback</code> | Evento | — |
| <code>OnError</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>OnResult</code> | <code>EventCallback&lt;SpeechRecognitionResult&gt;</code> | Evento | — |
| <code>OnStart</code> | <code>EventCallback</code> | Evento | — |
| <code>OnStateChange</code> | <code>EventCallback&lt;SpeechRecognitionState&gt;</code> | Evento | — |
| <code>OnUnsupported</code> | <code>EventCallback</code> | Evento | — |

</details>


## OmniSpeechToTextButton

Acionador de transcrição · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniSpeechToTextButton.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/SpeechToTextPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniSpeechToTextButtonTests.cs)

<details>
<summary>Consultar contrato (29 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AllowInterrupt</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>BusyIcon</code> | <code>string</code> | Parâmetro | <code>loader</code> |
| <code>BusyText</code> | <code>string</code> | Parâmetro | — |
| <code>BusyTitle</code> | <code>string</code> | Parâmetro | — |
| <code>ConnectingText</code> | <code>string</code> | Parâmetro | — |
| <code>Continuous</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ErrorIcon</code> | <code>string</code> | Parâmetro | <code>alert-circle</code> |
| <code>Icon</code> | <code>string</code> | Parâmetro | <code>mic</code> |
| <code>InterimResults</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Language</code> | <code>string</code> | Parâmetro | — |
| <code>MaxAlternatives</code> | <code>int</code> | Parâmetro | <code>1</code> |
| <code>OnEnd</code> | <code>EventCallback</code> | Evento | — |
| <code>OnError</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>OnResult</code> | <code>EventCallback&lt;SpeechRecognitionResult&gt;</code> | Evento | — |
| <code>OnStart</code> | <code>EventCallback</code> | Evento | — |
| <code>OnStateChange</code> | <code>EventCallback&lt;SpeechRecognitionState&gt;</code> | Evento | — |
| <code>RecordingText</code> | <code>string</code> | Parâmetro | — |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>StopIcon</code> | <code>string</code> | Parâmetro | <code>stop-circle</code> |
| <code>StopTitle</code> | <code>string</code> | Parâmetro | — |
| <code>StoppingText</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>UnsupportedTitle</code> | <code>string</code> | Parâmetro | — |
| <code>Variant</code> | <code>ButtonVariant</code> | Parâmetro | <code>Default</code> · <code>Default</code>, <code>Primary</code>, <code>Ghost</code>, <code>Danger</code>, <code>Link</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniSwitch

Alternância binária · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniSwitch.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/CheckSwitchRadioPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniSwitchTests.cs)

<details>
<summary>Consultar contrato (16 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Label</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>ValueChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;bool&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniTagInput

Entrada de etiquetas · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniTagInput.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/TagInputPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniTagInputTests.cs)

<details>
<summary>Consultar contrato (24 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AllowCustom</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>AllowDuplicates</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>CaseSensitive</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Max</code> | <code>int</code> | Parâmetro | — |
| <code>MaxSuggestions</code> | <code>int</code> | Parâmetro | <code>8</code> |
| <code>OnTagAdded</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>OnTagRemoved</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>Suggestions</code> | <code>IEnumerable&lt;string&gt;</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>IEnumerable&lt;string&gt;</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;IEnumerable&lt;string&gt;&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;IEnumerable&lt;string&gt;&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniTextArea

Texto multilinha · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniTextArea.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Foundations/UxMarkersPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniTextAreaTests.cs)

<details>
<summary>Consultar contrato (17 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>MaxLength</code> | <code>int</code> | Parâmetro | — |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>Rows</code> | <code>int</code> | Parâmetro | <code>4</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>string</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;string&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniTextBox

Texto de uma linha · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniTextBox.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/TextBoxPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniTextBoxTests.cs)

<details>
<summary>Consultar contrato (27 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Autocomplete</code> | <code>string</code> | Parâmetro | — |
| <code>Clearable</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputAttributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>LeadingIcon</code> | <code>string</code> | Parâmetro | — |
| <code>MaxLength</code> | <code>int</code> | Parâmetro | — |
| <code>MinLength</code> | <code>int</code> | Parâmetro | — |
| <code>OnBlur</code> | <code>EventCallback&lt;FocusEventArgs&gt;</code> | Evento | — |
| <code>OnKeyDown</code> | <code>EventCallback&lt;KeyboardEventArgs&gt;</code> | Evento | — |
| <code>Placeholder</code> | <code>string</code> | Parâmetro | — |
| <code>ShowCharCount</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Size</code> | <code>ComponentSize</code> | Parâmetro | <code>Md</code> · <code>Sm</code>, <code>Md</code>, <code>Lg</code>, <code>Xl</code> |
| <code>TrailingIcon</code> | <code>string</code> | Parâmetro | — |
| <code>Type</code> | <code>string</code> | Parâmetro | <code>text</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>string</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;string&gt;&gt;</code> | Parâmetro | — |

</details>


## OmniTimePicker

Horário · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniTimePicker.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniTimePickerTests.cs)

<details>
<summary>Consultar contrato (11 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>HourFormat</code> | <code>string</code> | Parâmetro | <code>24</code> |
| <code>MinutesStep</code> | <code>int</code> | Parâmetro | <code>1</code> |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>SecondsStep</code> | <code>int</code> | Parâmetro | <code>1</code> |
| <code>ShowSeconds</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Time</code> | <code>TimeOnly</code> | Parâmetro | — |
| <code>TimeChanged</code> | <code>EventCallback&lt;TimeOnly&gt;</code> | Evento | — |
| <code>TimeExpression</code> | <code>Expression&lt;Func&lt;TimeOnly&gt;&gt;</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniVirtualKeyboard

Teclado virtual · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Inputs/OmniVirtualKeyboard.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Inputs/VirtualKeyboardPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Inputs/OmniVirtualKeyboardTests.cs)

<details>
<summary>Consultar contrato (20 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AriaLabel</code> | <code>string</code> | Parâmetro | — |
| <code>Layout</code> | <code>VirtualKeyboardLayout</code> | Parâmetro | — |
| <code>MaxLength</code> | <code>int</code> | Parâmetro | — |
| <code>OnEnter</code> | <code>EventCallback</code> | Evento | — |
| <code>OnKeyPress</code> | <code>EventCallback&lt;VirtualKeyboardKeyEventArgs&gt;</code> | Evento | — |
| <code>Type</code> | <code>VirtualKeyboardType</code> | Parâmetro | <code>Standard</code> · <code>Standard</code>, <code>Numeric</code>, <code>Email</code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>InputId</code> | <code>string</code> | Parâmetro | — |
| <code>Name</code> | <code>string</code> | Parâmetro | — |
| <code>OnlyValidateIfDirty</code> | <code>bool</code> | Parâmetro | <code>true</code> |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Required</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>RequiredError</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Validation</code> | <code>object</code> | Parâmetro | — |
| <code>Value</code> | <code>string</code> | Parâmetro | — |
| <code>ValueChanged</code> | <code>EventCallback&lt;string&gt;</code> | Evento | — |
| <code>ValueExpression</code> | <code>Expression&lt;Func&lt;string&gt;&gt;</code> | Parâmetro | — |

</details>
