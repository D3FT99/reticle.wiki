# Contributing

Bug reports, translations and pull requests are welcome.

## Reporting bugs

[Open an issue](../issues/new) and include:

- your Windows version and display scaling
- the Reticle version
- your pointing device (head mouse, eye tracker, …)
- what you expected and what happened
- `%LocalAppData%\Reticle\Reticle.log`

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Build and test it: `dotnet build Reticle.slnx` and `dotnet test Reticle.slnx`.
3. When you change behaviour, update `docs/design.md` and the relevant wiki page in both languages.
4. Add tests to `tests/Reticle.Tests` for any change to the dwell engine.
5. Open the pull request. `main` only accepts pull requests: the `build` check must pass, the branch must be up to date, and every review conversation must be resolved. Pull requests merge by rebase.
6. If you find a security issue, report it privately as described in `SECURITY.md`, not in a public issue.

### Guidelines

- Every interactive control must be usable by dwelling: at least 36 DIPs, and no hover-only or keyboard-only features.
- Nothing may take focus away from the user's application.
- Use `DynamicResource` for brushes and strings so themes and languages switch while Reticle runs.

## Adding a language

1. Copy `src/Reticle/Localization/en.xaml` to `<culture>.xaml` and translate every value. Keep the keys unchanged.
2. Add the language to `AppLanguage` in `Core/AppSettings.cs`, and map it to its file and culture in the `switch` in `Localization/Localizer.cs`.
3. Add it to the Settings language picker.
4. Add the Inno Setup messages file to `[Languages]` in `installer/Reticle.iss`, along with the `[CustomMessages]` translations.

## Translating the wiki

The wiki has an English version (at the root) and a Portuguese (Portugal) version (in the `pt-PT/` folder). When you change a page, update the other version too.

## Adding a theme

Copy one of `src/Reticle/Themes/Palettes/*.xaml` and keep every brush key. Name the file after a new `AppTheme` value (for example `HighContrast.xaml` for `AppTheme.HighContrast`), because `ThemeManager` loads `Themes/Palettes/<theme>.xaml` by name. Then add the theme to the Settings theme picker.
