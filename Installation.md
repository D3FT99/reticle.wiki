# Installation

## Requirements

- Windows 10 or Windows 11, 64-bit (x64)
- Administrator approval during setup

You don't need to install .NET separately because `Reticle.exe` comes with its own runtime.

## Install

1. Open the [latest release](../releases/latest).
2. Download `Reticle-<version>-setup.exe`.
3. Optional: check the file against `SHA256SUMS.txt` from the same release:
   ```powershell
   Get-FileHash .\Reticle-1.0.0-setup.exe -Algorithm SHA256
   ```
4. Run the installer and approve the administrator prompt. Choose English or Portuguese.
5. Leave **Start Reticle** ticked on the last page to start Reticle right away.

The installer:

| Does | Where |
|---|---|
| Copies `Reticle.exe` and `Reticle.Launcher.exe` | `C:\Program Files\Reticle` |
| Adds a Start menu shortcut (and an optional desktop shortcut) | Start menu: *Reticle* |
| Trusts the Reticle signing certificate | `LocalMachine\Root` and `LocalMachine\TrustedPublisher` |

The certificate step is the reason Reticle can click inside elevated (administrator) windows. See [[Signing and uiAccess|Signing-and-uiAccess]].

> **Only install Reticle on machines you control.** Trusting a self-signed certificate means Windows trusts anything signed with that certificate's key on that machine.

## Upgrade

Run the newer installer. It stops any running copy of Reticle, replaces the files and keeps your settings, which are stored in `%ProgramData%\Reticle\settings.xml`.

## Uninstall

Go to **Settings → Apps → Installed apps → Reticle → Uninstall**, or use *Add or remove programs*. The uninstaller:

- stops Reticle
- removes the Ease of Access registration and both automatic-start entries (`Reticle.exe --eoa unregister`)
- removes the certificate trust it added
- deletes the program files

It keeps `%ProgramData%\Reticle\settings.xml` and the log at `%LocalAppData%\Reticle\Reticle.log`. Delete them yourself if you want them gone.

## Silent install

Inno Setup's standard switches work:

```powershell
Reticle-1.0.0-setup.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
```

A silent install doesn't start Reticle afterwards.
