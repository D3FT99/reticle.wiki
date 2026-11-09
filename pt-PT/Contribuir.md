# Contribuir

Reportes de erros, traduções e pull requests são bem-vindos.

## Reportar erros

[Abra um problema (issue)](../issues/new) e inclua:

- a versão do Windows e a escala do ecrã
- a versão do Reticle
- o seu dispositivo apontador (rato de cabeça, controlo pelo olhar, …)
- o que esperava e o que aconteceu
- o ficheiro `%LocalAppData%\Reticle\Reticle.log`

Pode escrever em português ou em inglês.

## Pull requests

1. Faça um fork do repositório e crie um ramo a partir de `main`.
2. Compile e teste: `dotnet build Reticle.slnx` e `dotnet test Reticle.slnx`.
3. Se alterar o comportamento, atualize o `docs/design.md` e a página da wiki correspondente, nas duas línguas.
4. Acrescente testes em `tests/Reticle.Tests` para qualquer alteração ao motor de permanência.
5. Abra o pull request. O `main` só aceita pull requests: a verificação `build` tem de passar, o ramo tem de estar atualizado e todas as conversas de revisão têm de estar resolvidas. Os pull requests integram-se por rebase.
6. Se encontrar um problema de segurança, reporte-o em privado como explica o `SECURITY.md`, não num problema público.

### Regras

- Todos os controlos interativos têm de funcionar parando o ponteiro: pelo menos 36 DIPs e nada que funcione só com hover ou só com o teclado.
- Nada pode tirar o foco à aplicação do utilizador.
- Use `DynamicResource` para pincéis e textos, para os temas e idiomas mudarem com o Reticle a correr.

## Acrescentar um idioma

1. Copie `src/Reticle/Localization/en.xaml` para `<cultura>.xaml` e traduza todos os valores. Não altere as chaves.
2. Acrescente o idioma ao `AppLanguage` em `Core/AppSettings.cs` e associe-o ao ficheiro e à cultura no `switch` de `Localization/Localizer.cs`.
3. Acrescente-o ao seletor de idioma das Definições.
4. Acrescente o ficheiro de mensagens do Inno Setup a `[Languages]` em `installer/Reticle.iss`, com as traduções de `[CustomMessages]`.

## Acrescentar um tema

Copie um dos ficheiros `src/Reticle/Themes/Palettes/*.xaml` e mantenha todas as chaves de pincel. Dê ao ficheiro o nome de um novo valor de `AppTheme` (por exemplo `HighContrast.xaml` para `AppTheme.HighContrast`), porque o `ThemeManager` carrega `Themes/Palettes/<tema>.xaml` pelo nome. Depois acrescente o tema ao seletor de tema das Definições.

## Traduzir a wiki

A wiki tem uma versão em inglês (na raiz) e outra em português de Portugal (na pasta `pt-PT/`). Quando alterar uma página, atualize a outra versão também.
