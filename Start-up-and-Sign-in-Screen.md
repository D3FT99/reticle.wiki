# Start-up and sign-in screen

Reticle can start by itself through Windows **Ease of Access**, the same mechanism Windows uses for Magnifier and the On-Screen Keyboard.

## Turning it on

1. Open [[Settings]].
2. Under **Start Reticle automatically**, choose one or both:
   - **Desktop and User Account Control (UAC) prompts**: starts on your own desktop, for your account only.
   - **Sign-in screen**: starts before anyone signs in, so you can sign in hands-free. This applies to the whole machine.
3. The first time, Windows asks for administrator approval so Reticle can register itself.

Some changes only take effect the next time you start your computer. These options are hidden when Reticle is already running on the sign-in screen.

## What Reticle changes in Windows

| What | Registry location | Elevation |
|---|---|---|
| Assistive Technology registration | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Accessibility\ATs\reticle` | Yes |
| Start on your desktop | `HKCU\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Accessibility` → `Configuration` contains `reticle` | No, once registered |
| Start on the sign-in screen | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Accessibility` → `Configuration` contains `reticle` | Yes |

Reticle registers `Reticle.Launcher.exe` as the program to start (`StartExe`). This small launcher exists because Windows refuses to start a uiAccess program directly from Ease of Access (error 740). The launcher hands the start to the Windows shell, so Reticle keeps running when you switch between the sign-in screen and your desktop. See [[Signing and uiAccess|Signing-and-uiAccess]].

## One copy per desktop

The copy on the sign-in screen and the copy on your desktop are separate, and each runs at most once. Both use the same settings file.

## Turning it off

Clear the options in Settings. Uninstalling Reticle also removes the registration and both start-up entries. To remove them by hand from an elevated prompt:

```powershell
& 'C:\Program Files\Reticle\Reticle.exe' --eoa unregister
```
