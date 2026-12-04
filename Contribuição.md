## Executar o repositório

```sh
git clone https://github.com/afernandes/Omni.Blazor.git
cd Omni.Blazor
dotnet build src/Omni.Blazor/Omni.Blazor.csproj
dotnet test test/Omni.Blazor.Tests/Omni.Blazor.Tests.csproj
dotnet run --project src/Forneria.Demo/Forneria.Demo
```

Para reproduzir a referência desta Wiki, selecione a tag `v0.12.0` no clone. Para contribuir, crie uma branch a partir da `main` atual e consulte as instruções dessa revisão. Para a demonstração cliente, use `dotnet run --project src/Forneria.Demo/Forneria.Demo.Wasm`.

## Alterar um componente

1. Identifique a categoria, o componente base e os contratos públicos. Preserve parâmetros, eventos e nomes de slots consumidos pelas aplicações.
2. Separe marcação, comportamento e estilos específicos. Encaminhe `Class`, `Style` e `Attributes` ao elemento raiz. Componha classes com `CssBuilder` e acrescente a classe do consumidor por último.
3. Em listas mutáveis, use `@key` estável. Cancele trabalho obsoleto, observe falhas assíncronas e teste descarte e reentrada.
4. Documente parâmetros e acrescente um exemplo à página do showcase. Cubra comportamento e atributos no bUnit. Para foco, geometria ou interop, valide no navegador.
5. Se a API mudou, regenere o manifesto. Se mudou `OmniTexts`, regenere também os recursos de tradução.

```sh
dotnet run --project tools/Omni.Blazor.ManifestGen
pwsh ./tools/generate-localization-resources.ps1
dotnet format --verify-no-changes
dotnet test test/Omni.Blazor.Tests/Omni.Blazor.Tests.csproj
```

## Da alteração à versão

```mermaid
flowchart LR
    A[Alteração e exemplo] --> B[Testes e manifesto]
    B --> C[Pull request e CI]
    C --> D[Revisão e integração]
    D --> E[Tag de versão]
    E --> F[Pacotes NuGet]
```

O MinVer deriva a versão das tags. Antes de atualizar a Wiki, compare os manifestos das duas tags, revise mudanças incompatíveis, compile as receitas com o novo pacote e confira os links de código e demonstração. A Wiki tem histórico Git próprio.

[Guia de contribuição](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/CONTRIBUTING.md) · [CI](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/.github/workflows/ci.yml) · [Publicação](https://github.com/afernandes/Omni.Blazor/blob/v0.12.0/.github/workflows/release.yml) · [Versões](https://github.com/afernandes/Omni.Blazor/releases)
