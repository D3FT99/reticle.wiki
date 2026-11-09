# Arquitetura

A especificação completa do comportamento está em [`docs/design.md`](../blob/main/docs/design.md) (em inglês). Esta página é um mapa do código.

## Estrutura do código (`src/Reticle`)

| Pasta | Responsabilidade |
|---|---|
| `Engine/` | `DwellEngine`, `Dweller` (máquina de estados), `ButtonDweller`, `ScreenDweller` e contratos (`IClock`, `IMouse`, `IDisplayScale`, …). Não depende do WPF, exceto `Point`/`Rect`. |
| `Core/` | `AppSettings` (gravação em XML, intervalos, valores por omissão) e `ClickSound` |
| `Platform/` | Interop com Win32: `Win32Mouse` (`SendInput`), `MonitorDisplayScale`, `EaseOfAccess`, `ElevatedHelper`, `Log` |
| `Views/` | `MainWindow` (barra de ferramentas), `DwellOverlayWindow` (anel), `SettingsWindow`, `PositionPickerWindow`, `DialogWindow`, `TrayIcon` |
| `ViewModels/` | `MainViewModel`, `SettingsViewModel` |
| `Controls/` | `DwellButton`, `ProgressRing` |
| `Themes/` | `Theme.xaml`, `Controls.xaml`, `Palettes/{Midnight,Daylight,Ocean}.xaml`, `ThemeManager` |
| `Localization/` | `en.xaml`, `pt-PT.xaml`, `Localizer` |

## Ciclo principal

A `App` liga-se a `CompositionTarget.Rendering`. Em cada frame, mas no máximo uma vez a cada 16 ms, lê a posição física do cursor e chama `DwellEngine.Update(point)`. O motor tem um `ButtonDweller` para cada botão da barra de ferramentas e um `ScreenDweller`.

## Máquina de estados

```mermaid
stateDiagram-v2
    [*] --> PointerIsMoving
    PointerIsMoving --> Settling: parado durante metade da pré-permanência
    Settling --> Dwelling: pré-permanência terminada
    Dwelling --> PointerIsMoving: permanência completa → ação
    Settling --> PointerIsMoving: o ponteiro sai do quadrado do alvo
    Dwelling --> PointerIsMoving: o ponteiro sai do quadrado do alvo
```

| Grandeza | Valor |
|---|---|
| Pré-permanência | tempo de permanência / 10 |
| Progresso | (tempo decorrido − pré-permanência) / tempo de permanência |
| Quadrado do alvo | tamanho do alvo (DIPs) × escala DPI do monitor onde está o ponteiro |

Depois de uma ação, o dweller fica parado até o ponteiro sair do quadrado do alvo. O `ScreenDweller` fica inativo quando o tipo de clique é Pausa ou quando o ponteiro está sobre um botão da barra de ferramentas.

## Tipos de clique

`None` (Pausa), `LeftClick`, `RightClick`, `DoubleLeftClick`, `Drag`. Clique direito, Duplo clique e Arrastar aplicam-se uma vez e voltam ao clique esquerdo. Escolher o mesmo duas vezes fixa-o. Os cliques são enviados com `SendInput`, usando botões lógicos.

## DPI

Os tamanhos estão em DIPs, por isso têm o mesmo aspeto em todos os monitores. O motor trabalha em píxeis físicos e converte com `IDisplayScale` (`MonitorFromPoint` + `GetDpiForMonitor`). Os testes usam uma escala fixa.

## Janelas

- **Barra de ferramentas**: sempre visível por cima, nunca é ativada, não aparece na barra de tarefas e fica encostada numa de oito posições da área de trabalho do monitor principal.
- **Anel de progresso**: uma janela de ferramenta sempre por cima, que deixa passar os cliques e não é ativada, movida com `SetWindowPos`. Um contorno escuro por baixo do arco mantém-no legível em qualquer fundo.
- **Definições**: aplicam as alterações de imediato e têm um único botão *Concluído*, sem botão de fechar na barra de título.

## Temas e tradução

As paletas definem as mesmas chaves de pincel e as vistas usam `DynamicResource`, por isso o `ThemeManager` troca a paleta com o Reticle a correr. Os ficheiros de idioma definem as mesmas chaves de texto. Os view models usam `Localizer.Get`/`Format` e atualizam-se quando dispara `Localizer.Changed`.

## Uma única instância

O Reticle permite uma instância por ambiente de trabalho através do mutex `Local\Reticle` no ambiente de trabalho do utilizador e `Global\Reticle.SecureDesktop` no ambiente de início de sessão. Deteta o ambiente de início de sessão quando o nome do ambiente de entrada começa por `Winlogon`.

## Robustez

Os erros inesperados na interface ficam no registo e são marcados como tratados, porque uma ferramenta de apoio que desaparece deixa o utilizador sem forma de continuar.

## Testes

O `tests/Reticle.Tests` testa o `DwellEngine` com um relógio, um rato e uma escala simulados (`Harness.cs`). Corra-os com `dotnet test Reticle.slnx`.
