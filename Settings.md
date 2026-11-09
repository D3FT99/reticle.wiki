# Settings

Open Settings from the toolbar's **Settings** button or by left-clicking the notification-area icon. Every change takes effect and is saved right away. Close the window with **Done**, or press Escape or Enter.

Every control is at least 36 px, larger than the smallest target square, so a dwell stays on the control where it started.

| Setting | Range | Default | Notes |
|---|---|---|---|
| Target size | 30–100, step 5 | 60 | Side of the dwell square in effective pixels. A preview shows the size. |
| Toolbar size | 40–120, step 5 | 50 | Size of each toolbar button. This is separate from the target size. |
| Dwell time | 0.3–5.0 s, step 0.1 | 2.0 s | How long to hold still before Reticle clicks. |
| Click sound | on / off | on | Plays the Windows default beep on each click. |
| Toolbar position | 8 positions | Top centre | Opens a full-screen picker with eight arrows. The toolbar hides while the picker is open. Left and right positions stack the toolbar vertically. |
| Theme | Midnight, Daylight, Ocean | Midnight | |
| Language | English, Português (Portugal) | English | |
| Start Reticle automatically | desktop / sign-in screen | off | See [[Start-up and Sign-in Screen|Start-up-and-Sign-in-Screen]]. Not shown on the sign-in screen. |

## Where settings are stored

`%ProgramData%\Reticle\settings.xml` (usually `C:\ProgramData\Reticle\settings.xml`)

The settings are machine-wide so the copy of Reticle on the sign-in screen, which runs as SYSTEM, uses the same settings as yours. The folder gives Everyone full control.

Example:

```xml
<Settings>
  <TargetSize>60</TargetSize>
  <SoundEnabled>true</SoundEnabled>
  <PositionX>Center</PositionX>
  <PositionY>Top</PositionY>
  <DwellTime>2000</DwellTime>
  <ButtonSize>50</ButtonSize>
  <Theme>Midnight</Theme>
  <Language>English</Language>
</Settings>
```

| Element | Values |
|---|---|
| `PositionX` | `Left`, `Center`, `Right` |
| `PositionY` | `Top`, `Center`, `Bottom` (`Center`/`Center` is not offered) |
| `Theme` | `Midnight`, `Daylight`, `Ocean` |
| `Language` | `English`, `PortuguesePortugal` |

Missing, unknown or out-of-range values fall back to their defaults. If the file isn't valid XML, Reticle deletes it and starts with defaults.

To reset everything, exit Reticle and delete `settings.xml`.
