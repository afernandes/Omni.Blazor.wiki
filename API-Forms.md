## Formulários

[Todas as categorias](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo) · [Como ler a API](https://github.com/afernandes/Omni.Blazor/wiki/Cat%C3%A1logo#leitura-da-api)

| Componente | Finalidade |
|---|---|
| [OmniCompareValidator](#omnicomparevalidator) | Comparação de valores |
| [OmniCustomValidator](#omnicustomvalidator) | Regra própria |
| [OmniDataAnnotationValidator](#omnidataannotationvalidator) | Validação por atributos |
| [OmniDataForm](#omnidataform) | Formulário por esquema |
| [OmniDataFormWizard](#omnidataformwizard) | Formulário por etapas |
| [OmniEmailValidator](#omniemailvalidator) | Validação de e-mail |
| [OmniForm](#omniform) | Formulário |
| [OmniLengthValidator](#omnilengthvalidator) | Limite de comprimento |
| [OmniPropertyGrid](#omnipropertygrid) | Editor de propriedades |
| [OmniRangeValidator](#omnirangevalidator) | Intervalo permitido |
| [OmniRegexValidator](#omniregexvalidator) | Expressão regular |
| [OmniRequiredValidator](#omnirequiredvalidator) | Preenchimento obrigatório |
| [OmniValidationMessage](#omnivalidationmessage) | Erro de campo |
| [OmniValidationSummary](#omnivalidationsummary) | Resumo de erros |

## OmniCompareValidator

Comparação de valores · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Forms/Validators/OmniCompareValidator.cs) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/FormValidationPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Forms/Validators/OmniCompareValidatorTests.cs)

<details>
<summary>Consultar contrato (9 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Operator</code> | <code>CompareOperator</code> | Parâmetro | <code>Equal</code> · <code>Equal</code>, <code>NotEqual</code>, <code>LessThan</code>, <code>LessThanEqual</code>, <code>GreaterThan</code>, <code>GreaterThanEqual</code> |
| <code>OtherComponent</code> | <code>string</code> | Parâmetro | — |
| <code>Value</code> | <code>object</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Component</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>ShowMessage</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniCustomValidator

Regra própria · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Forms/Validators/OmniCustomValidator.cs) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/FormValidationPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Forms/Validators/OmniCustomValidatorTests.cs)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Validator</code> | <code>Func&lt;TValue, bool&gt;</code> | Parâmetro obrigatório | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Component</code> | <code>string</code> | Parâmetro obrigatório | — |
| <code>ShowMessage</code> | <code>bool</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDataAnnotationValidator

Validação por atributos · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Forms/Validators/OmniDataAnnotationValidator.cs) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Forms/Validators/OmniDataAnnotationValidatorTests.cs)

<details>
<summary>Consultar contrato (8 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>MessageSeparator</code> | <code>string</code> | Parâmetro | <code>; </code> |
| <code>Property</code> | <code>Expression&lt;Func&lt;object&gt;&gt;</code> | Parâmetro obrigatório | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Component</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>ShowMessage</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDataForm

Formulário por esquema · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Forms/OmniDataForm.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/DataFormPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Forms/OmniDataFormTests.cs)

<details>
<summary>Consultar contrato (33 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Actions</code> | <code>RenderFragment</code> | Slot | — |
| <code>AddDataAnnotationsValidator</code> | <code>bool</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Columns</code> | <code>int</code> | Parâmetro | — |
| <code>DiagnosticsChanged</code> | <code>EventCallback&lt;IReadOnlyList&lt;DataFormDiagnostic&gt;&gt;</code> | Evento | — |
| <code>DiagnosticsTemplate</code> | <code>RenderFragment&lt;IReadOnlyList&lt;DataFormDiagnostic&gt;&gt;</code> | Slot | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>EditContext</code> | <code>EditContext</code> | Parâmetro | — |
| <code>FieldChanged</code> | <code>EventCallback&lt;DataFormFieldChangedEventArgs&lt;TModel&gt;&gt;</code> | Evento | — |
| <code>FieldStateChanged</code> | <code>EventCallback&lt;DataFormFieldStateChangedEventArgs&lt;TModel&gt;&gt;</code> | Evento | — |
| <code>FocusFirstInvalidOnSubmit</code> | <code>bool</code> | Parâmetro | — |
| <code>IsTouched</code> | <code>bool</code> | Parâmetro | — |
| <code>IsTouchedChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>Model</code> | <code>TModel</code> | Parâmetro | — |
| <code>OnInvalidSubmit</code> | <code>EventCallback&lt;EditContext&gt;</code> | Evento | — |
| <code>OnValidSubmit</code> | <code>EventCallback&lt;EditContext&gt;</code> | Evento | — |
| <code>ReadOnly</code> | <code>bool</code> | Parâmetro | — |
| <code>RenderFormElement</code> | <code>bool</code> | Parâmetro | — |
| <code>Schema</code> | <code>DataFormSchema&lt;TModel&gt;</code> | Parâmetro | — |
| <code>ShowDiagnostics</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowSubmitButton</code> | <code>bool</code> | Parâmetro | — |
| <code>ShowValidationSummary</code> | <code>bool</code> | Parâmetro | — |
| <code>SubmitText</code> | <code>string</code> | Parâmetro | — |
| <code>Submitting</code> | <code>bool</code> | Parâmetro | — |
| <code>Validation</code> | <code>Action&lt;EditContext, ValidationMessageStore&gt;</code> | Parâmetro | — |
| <code>ValidationAsync</code> | <code>Func&lt;EditContext, ValidationMessageStore, Task&gt;</code> | Parâmetro | — |
| <code>ValidationAsyncWithCancellation</code> | <code>Func&lt;EditContext, ValidationMessageStore, CancellationToken, Task&gt;</code> | Parâmetro | — |
| <code>ValidationDelay</code> | <code>int</code> | Parâmetro | — |
| <code>ValidationStateChanged</code> | <code>EventCallback&lt;DataFormValidationStateChangedEventArgs&lt;TModel&gt;&gt;</code> | Evento | — |
| <code>ValidationSummaryTitle</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniDataFormWizard

Formulário por etapas · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Forms/OmniDataFormWizard.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/DataFormWizardPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Forms/OmniDataFormWizardTests.cs)

<details>
<summary>Consultar contrato (21 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>ActionsTemplate</code> | <code>RenderFragment&lt;DataFormWizardTemplateContext&lt;TModel&gt;&gt;</code> | Slot | — |
| <code>ActiveStepIndex</code> | <code>int</code> | Parâmetro | — |
| <code>ActiveStepIndexChanged</code> | <code>EventCallback&lt;int&gt;</code> | Evento | — |
| <code>AllowStepNavigation</code> | <code>bool</code> | Parâmetro | — |
| <code>BackText</code> | <code>string</code> | Parâmetro | — |
| <code>CompleteText</code> | <code>string</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>EditContext</code> | <code>EditContext</code> | Parâmetro | — |
| <code>HeaderTemplate</code> | <code>RenderFragment&lt;DataFormWizardTemplateContext&lt;TModel&gt;&gt;</code> | Slot | — |
| <code>Linear</code> | <code>bool</code> | Parâmetro | — |
| <code>Model</code> | <code>TModel</code> | Parâmetro | — |
| <code>NavigationLabel</code> | <code>string</code> | Parâmetro | — |
| <code>NextText</code> | <code>string</code> | Parâmetro | — |
| <code>OnCompleted</code> | <code>EventCallback&lt;EditContext&gt;</code> | Evento | — |
| <code>RenderFormElement</code> | <code>bool</code> | Parâmetro | — |
| <code>Schema</code> | <code>DataFormWizardSchema&lt;TModel&gt;</code> | Parâmetro obrigatório | — |
| <code>ShowValidationSummary</code> | <code>bool</code> | Parâmetro | — |
| <code>StepChanged</code> | <code>EventCallback&lt;DataFormWizardStepChangedEventArgs&lt;TModel&gt;&gt;</code> | Evento | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniEmailValidator

Validação de e-mail · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Forms/Validators/OmniEmailValidator.cs) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/FormValidationPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Forms/Validators/OmniEmailValidatorTests.cs)

<details>
<summary>Consultar contrato (6 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Component</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>ShowMessage</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniForm

Formulário · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Forms/OmniForm.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/FormValidationPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Forms/OmniFormTests.cs)

<details>
<summary>Consultar contrato (15 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>AddDataAnnotationsValidator</code> | <code>bool</code> | Parâmetro | — |
| <code>ChildContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>EditContext</code> | <code>EditContext</code> | Parâmetro | — |
| <code>IsTouched</code> | <code>bool</code> | Parâmetro | — |
| <code>IsTouchedChanged</code> | <code>EventCallback&lt;bool&gt;</code> | Evento | — |
| <code>Model</code> | <code>TModel</code> | Parâmetro | — |
| <code>OnInvalidSubmit</code> | <code>EventCallback&lt;EditContext&gt;</code> | Evento | — |
| <code>OnValidSubmit</code> | <code>EventCallback&lt;EditContext&gt;</code> | Evento | — |
| <code>RenderFormElement</code> | <code>bool</code> | Parâmetro | — |
| <code>SnapshotFactory</code> | <code>Func&lt;TModel, TModel&gt;</code> | Parâmetro | — |
| <code>SnapshotRestorer</code> | <code>Action&lt;TModel, TModel&gt;</code> | Parâmetro | — |
| <code>Validation</code> | <code>Action&lt;EditContext, ValidationMessageStore&gt;</code> | Parâmetro | — |
| <code>ValidationAsync</code> | <code>Func&lt;EditContext, ValidationMessageStore, Task&gt;</code> | Parâmetro | — |
| <code>ValidationAsyncWithCancellation</code> | <code>Func&lt;EditContext, ValidationMessageStore, CancellationToken, Task&gt;</code> | Parâmetro | — |
| <code>ValidationDelay</code> | <code>int</code> | Parâmetro | — |

</details>


## OmniLengthValidator

Limite de comprimento · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Forms/Validators/OmniLengthValidator.cs) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/FormValidationPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Forms/Validators/OmniLengthValidatorTests.cs)

<details>
<summary>Consultar contrato (8 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Max</code> | <code>int</code> | Parâmetro | — |
| <code>Min</code> | <code>int</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Component</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>ShowMessage</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniPropertyGrid

Editor de propriedades · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Forms/OmniPropertyGrid.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/PropertyGridPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Forms/OmniPropertyGridTests.cs)

<details>
<summary>Consultar contrato (17 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Actions</code> | <code>RenderFragment</code> | Slot | — |
| <code>AddDataAnnotationsValidator</code> | <code>bool</code> | Parâmetro | — |
| <code>Disabled</code> | <code>bool</code> | Parâmetro | — |
| <code>EditContext</code> | <code>EditContext</code> | Parâmetro | — |
| <code>Editable</code> | <code>bool</code> | Parâmetro | — |
| <code>HeaderContent</code> | <code>RenderFragment</code> | Slot | — |
| <code>Model</code> | <code>TModel</code> | Parâmetro obrigatório | — |
| <code>OnInvalidSubmit</code> | <code>EventCallback&lt;EditContext&gt;</code> | Evento | — |
| <code>OnValidSubmit</code> | <code>EventCallback&lt;EditContext&gt;</code> | Evento | — |
| <code>PropertyChanged</code> | <code>EventCallback&lt;PropertyGridChangedEventArgs&lt;TModel&gt;&gt;</code> | Evento | — |
| <code>RenderFormElement</code> | <code>bool</code> | Parâmetro | — |
| <code>Schema</code> | <code>DataFormSchema&lt;TModel&gt;</code> | Parâmetro | — |
| <code>ShowValidationSummary</code> | <code>bool</code> | Parâmetro | — |
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniRangeValidator

Intervalo permitido · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Forms/Validators/OmniRangeValidator.cs) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Forms/Validators/OmniRangeValidatorTests.cs)

<details>
<summary>Consultar contrato (8 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Max</code> | <code>object</code> | Parâmetro | — |
| <code>Min</code> | <code>object</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Component</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>ShowMessage</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniRegexValidator

Expressão regular · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Forms/Validators/OmniRegexValidator.cs) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/FormValidationPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Forms/Validators/OmniRegexValidatorTests.cs)

<details>
<summary>Consultar contrato (8 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Options</code> | <code>RegexOptions</code> | Parâmetro | <code>None</code> · <code>None</code>, <code>IgnoreCase</code>, <code>Multiline</code>, <code>ExplicitCapture</code>, <code>Compiled</code>, <code>Singleline</code>, <code>IgnorePatternWhitespace</code>, <code>RightToLeft</code>, <code>ECMAScript</code>, <code>CultureInvariant</code>, <code>NonBacktracking</code> |
| <code>Pattern</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Component</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>ShowMessage</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniRequiredValidator

Preenchimento obrigatório · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Forms/Validators/OmniRequiredValidator.cs) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/FormValidationPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Forms/Validators/OmniRequiredValidatorTests.cs)

<details>
<summary>Consultar contrato (7 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>DefaultValue</code> | <code>object</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Component</code> | <code>string</code> | Parâmetro obrigatório | <code></code> |
| <code>ShowMessage</code> | <code>bool</code> | Parâmetro | <code>false</code> |
| <code>Style</code> | <code>string</code> | Parâmetro | — |
| <code>Text</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniValidationMessage

Erro de campo · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Forms/OmniValidationMessage.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/FormValidationPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Forms/OmniValidationMessageTests.cs)

<details>
<summary>Consultar contrato (5 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>For</code> | <code>Expression&lt;Func&lt;TValue&gt;&gt;</code> | Parâmetro obrigatório | — |
| <code>ShowAll</code> | <code>bool</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>


## OmniValidationSummary

Resumo de erros · [Implementação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Omni.Blazor/Components/Forms/OmniValidationSummary.razor) · [Exemplo Razor](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/src/Forneria.Demo/Forneria.Demo.Pages/Pages/Showcase/Forms/FormValidationPage.razor) · [Testes](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/test/Omni.Blazor.Tests/Components/Forms/OmniValidationSummaryTests.cs)

<details>
<summary>Consultar contrato (4 membros)</summary>

| Nome | Tipo | Papel | Padrão ou opções |
|---|---|---|---|
| <code>Title</code> | <code>string</code> | Parâmetro | — |
| <code>Attributes</code> | <code>IReadOnlyDictionary&lt;string, object&gt;</code> | Parâmetro | — |
| <code>Class</code> | <code>string</code> | Parâmetro | — |
| <code>Style</code> | <code>string</code> | Parâmetro | — |

</details>
