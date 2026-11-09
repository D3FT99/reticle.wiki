# Building from source

## Prerequisites

- Windows 10 or 11
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- Git
- To build the installer: [Inno Setup 6](https://jrsoftware.org/isinfo.php) (`winget install JRSoftware.InnoSetup`)

## Repository layout

| Path | Contents |
|---|---|
| `src/Reticle` | The WPF app (.NET 10) |
| `src/Reticle.Launcher` | A small .NET Framework 4.8 launcher that Ease of Access starts |
| `tests/Reticle.Tests` | xUnit tests for the dwell engine, run with a fake clock |
| `installer/Reticle.iss` | Inno Setup script |
| `tools/publish.ps1` | Publishes `dist/Reticle.exe` (self-contained, single file) and `dist/Reticle.Launcher.exe` |
| `tools/build-installer.ps1` | Signs the exes and builds `dist/Reticle-<version>-setup.exe` |
| `tools/make-icon.ps1` | Regenerates `src/Reticle/Assets/Reticle.ico` |
| `docs/design.md` | Behaviour specification |
| `.github/workflows` | CI and release pipelines |

## Build and test

```powershell
git clone https://github.com/D3FT99/reticle.git
cd reticle
dotnet build Reticle.slnx
dotnet test Reticle.slnx
```

Run the Debug build:

```powershell
dotnet run --project src/Reticle
```

Debug builds use `app.manifest` (no uiAccess), so they run from any folder. They can't click inside elevated windows.

## Publish

```powershell
./tools/publish.ps1                    # version from Reticle.csproj
./tools/publish.ps1 -Version 1.2.0     # override the version
```

The output goes to `dist/`. A Release `Reticle.exe` requests uiAccess, so it **won't start** until it's signed and installed under Program Files.

## Build the installer locally

```powershell
./tools/build-installer.ps1                  # version from Reticle.csproj
./tools/build-installer.ps1 -Version 1.2.0
./tools/build-installer.ps1 -SkipPublish     # reuse what is already in dist/
```

On the first run, the script creates a self-signed `CN=Reticle` code-signing certificate in `Cert:\CurrentUser\My`. Its private key can't be exported. The script then signs both exes, compiles the installer and signs it too. The certificate on your machine is **different** from the one the GitHub release pipeline uses, so a local installer and an official one each trust their own certificate.

| Parameter | Default | Purpose |
|---|---|---|
| `-Subject` | `CN=Reticle` | Subject of the certificate to use or create |
| `-TimestampServer` | `http://timestamp.digicert.com` | RFC 3161 timestamp server |
| `-Version` | from `Reticle.csproj` | Version stamped into the exes and the installer |
| `-SkipPublish` | off | Don't run `publish.ps1` first |
| `-NoCreateCert` | off | Fail if no certificate is found, instead of creating one (used by CI) |

## Regenerate the icon

```powershell
./tools/make-icon.ps1
```

## Continuous integration

`.github/workflows/ci.yml` builds the Debug and Release configurations and runs the tests on every push and pull request to `main`.
