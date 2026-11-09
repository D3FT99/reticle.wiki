# Signing and uiAccess

## The problem

Windows isolates elevated (administrator) windows from normal programs, a feature called User Interface Privilege Isolation. When a normal program calls `SendInput` to click on an elevated window, **Windows drops the click without any error**. An assistive tool that can't click Task Manager, Registry Editor or a UAC-elevated installer leaves its user stuck.

## The fix: uiAccess

A program whose manifest says `uiAccess="true"` may send input to elevated windows. Windows starts such a program only when:

1. it's **Authenticode-signed** by a certificate that chains to a trusted root, and
2. it's installed in a **secure location**, such as `C:\Program Files`.

Release builds of Reticle embed `src/Reticle/app.release.manifest` with `uiAccess="true"`. Debug builds use `app.manifest` with `uiAccess="false"` so you can run them from anywhere.

## Self-signed certificate

Reticle doesn't buy a commercial code-signing certificate. Each release is signed with a self-signed `CN=Reticle` certificate, and the installer:

- adds the certificate to `LocalMachine\Root` and `LocalMachine\TrustedPublisher` with `certutil -addstore`
- removes it again on uninstall with `certutil -delstore <thumbprint>`

Trusting a root certificate is a powerful change, so only install Reticle on machines you control. The release assets include `Reticle-signing.cer` so you can inspect the certificate before trusting it:

```powershell
Get-AuthenticodeSignature 'C:\Program Files\Reticle\Reticle.exe' | Format-List
certutil -dump .\Reticle-signing.cer
```

Signatures are SHA-256 and timestamped (RFC 3161, DigiCert), so they stay valid after the certificate expires.

Where the key is kept:

| Build | Where the private key lives |
|---|---|
| Local (`tools/build-installer.ps1`) | Your `Cert:\CurrentUser\My`, not exportable |
| Official releases (GitHub Actions) | Encrypted repository secret `SIGNING_CERT_PFX`, imported only for the length of the job. See [[Release Process|Release-Process]]. |

## Why a launcher?

Ease of Access (ATBroker) starts assistive technologies with `CreateProcess`. `CreateProcess` refuses to start a uiAccess program and fails with error 740 (`ERROR_ELEVATION_REQUIRED`).

`Reticle.Launcher.exe` is a small .NET Framework 4.8 program without uiAccess. ATBroker starts the launcher, and the launcher starts `Reticle.exe` through `ShellExecute`. That passes the request to the AppInfo service, which:

- can start uiAccess programs
- creates the process outside ATBroker's job object, so Reticle keeps running when ATBroker ends its job on a desktop switch

.NET Framework 4.8 comes with Windows, so the launcher stays around 40 KB.

The installer starts Reticle after setup with the same `shellexec` flag for the same reason.
