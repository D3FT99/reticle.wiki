# Architecture

The full behaviour specification is in [`docs/design.md`](../blob/main/docs/design.md). This page is a map of the code.

## Source layout (`src/Reticle`)

| Folder | Responsibility |
|---|---|
| `Engine/` | `DwellEngine`, `Dweller` (state machine), `ButtonDweller`, `ScreenDweller`, and contracts (`IClock`, `IMouse`, `IDisplayScale`, …). It has no WPF dependency beyond `Point`/`Rect`. |
| `Core/` | `AppSettings` (XML persistence, ranges, defaults) and `ClickSound` |
| `Platform/` | Win32 interop: `Win32Mouse` (`SendInput`), `MonitorDisplayScale`, `EaseOfAccess`, `ElevatedHelper`, `Log` |
| `Views/` | `MainWindow` (toolbar), `DwellOverlayWindow` (ring), `SettingsWindow`, `PositionPickerWindow`, `DialogWindow`, `TrayIcon` |
| `ViewModels/` | `MainViewModel`, `SettingsViewModel` |
| `Controls/` | `DwellButton`, `ProgressRing` |
| `Themes/` | `Theme.xaml`, `Controls.xaml`, `Palettes/{Midnight,Daylight,Ocean}.xaml`, `ThemeManager` |
| `Localization/` | `en.xaml`, `pt-PT.xaml`, `Localizer` |

## Main loop

`App` hooks `CompositionTarget.Rendering`. On each frame, but no more than once every 16 ms, it reads the physical cursor position and calls `DwellEngine.Update(point)`. The engine owns one `ButtonDweller` for each toolbar button and one `ScreenDweller`.

## Dweller state machine

```mermaid
stateDiagram-v2
    [*] --> PointerIsMoving
    PointerIsMoving --> Settling: still for half the pre-dwell
    Settling --> Dwelling: pre-dwell elapsed
    Dwelling --> PointerIsMoving: dwell complete → action
    Settling --> PointerIsMoving: pointer leaves the target square
    Dwelling --> PointerIsMoving: pointer leaves the target square
```

| Quantity | Value |
|---|---|
| Pre-dwell | dwell time / 10 |
| Progress | (elapsed − pre-dwell) / dwell time |
| Target square | target size (DIPs) × DPI scale of the monitor under the pointer |

After an action, a dweller stays idle until the pointer leaves the target square. The screen dweller is inactive while the click type is Rest or the pointer is over a toolbar button.

## Click types

`None` (Rest), `LeftClick`, `RightClick`, `DoubleLeftClick`, `Drag`. Right, Double and Drag apply once and then return to Left. Choosing the same one twice locks it. Clicks are injected with `SendInput` using logical buttons.

## DPI

Sizes are in DIPs, so they look the same on every monitor. The engine works in physical pixels and converts with `IDisplayScale` (`MonitorFromPoint` + `GetDpiForMonitor`). Tests use a fixed scale.

## Windows

- **Toolbar**: topmost, never activates, not on the taskbar, docked to one of eight positions in the primary monitor's work area.
- **Dwell ring**: a topmost, click-through, non-activating tool window moved with `SetWindowPos`. A dark outline under the arc keeps it readable on any background.
- **Settings**: applies changes immediately and has a single *Done* button with no title-bar close button.

## Themes and localisation

Palettes define the same brush keys, and views use `DynamicResource`, so `ThemeManager` can swap the palette while Reticle runs. Language files define the same string keys. View models use `Localizer.Get`/`Format` and refresh on `Localizer.Changed`.

## Single instance

Reticle allows one instance per desktop through the `Local\Reticle` mutex on the user desktop and `Global\Reticle.SecureDesktop` on the sign-in desktop. Reticle detects the sign-in desktop when the input desktop's name starts with `Winlogon`.

## Robustness

Unhandled UI exceptions are logged and marked as handled, because an assistive tool that disappears leaves its user stranded.

## Tests

`tests/Reticle.Tests` drives `DwellEngine` with a fake clock, mouse and display scale (`Harness.cs`). Run them with `dotnet test Reticle.slnx`.
