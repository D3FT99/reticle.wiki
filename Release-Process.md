# Release process

Releases are built, signed and published by the **Release** GitHub Actions workflow (`.github/workflows/release.yml`) on a Windows runner.

## What a release contains

| Asset | Description |
|---|---|
| `Reticle-<version>-setup.exe` | Signed installer (English/Portuguese) |
| `Reticle-signing.cer` | Public part of the signing certificate, so you can verify signatures |
| `SHA256SUMS.txt` | SHA-256 hashes of the two files above |

The release notes include install instructions, followed by notes GitHub generates from the merged pull requests and commits since the previous release.

## Cutting a release

### Option A: push a tag

```powershell
git checkout main
git pull
git tag v1.2.0
git push origin v1.2.0
```

### Option B: run it from GitHub

1. Go to **Actions → Release → Run workflow**.
2. Enter the version without the `v`, for example `1.2.0`.
3. Click **Run workflow**. The workflow creates the `v1.2.0` tag on the commit it built.

### Versioning

- Use [semantic versions](https://semver.org): `MAJOR.MINOR.PATCH`.
- A version with a hyphen, such as `1.2.0-beta.1`, is published as a **pre-release**.
- The tag decides the version. The workflow passes it to `dotnet publish` (`-p:Version=`) and to Inno Setup, so you don't need to edit `<Version>` in the `.csproj` files to release. Keep them roughly current anyway, because local builds use them.
- The workflow refuses to run if a release with that tag already exists.

## What the workflow does

1. Works out the version from the tag or the manual input and checks its format.
2. Checks out the code and installs the .NET 10 SDK.
3. Runs `dotnet test` in Release. A failing test stops the release.
4. Installs Inno Setup with Chocolatey.
5. Imports the signing certificate from the `SIGNING_CERT_PFX` secret into the runner's user certificate store, then deletes the temporary `.pfx` file.
6. Runs `tools/build-installer.ps1 -Version <v> -NoCreateCert`, which publishes, signs `Reticle.exe` and `Reticle.Launcher.exe`, builds and signs the installer.
7. Writes `SHA256SUMS.txt`.
8. Creates the GitHub release with `gh release create` and uploads the assets.
9. Removes the certificate from the runner, even if an earlier step failed.

## Signing certificate secrets

Every release must be signed with **the same** certificate. The installer trusts it on each user's machine, and the uninstaller removes trust by thumbprint.

| Secret | Contents |
|---|---|
| `SIGNING_CERT_PFX` | Base64 of the `CN=Reticle` code-signing certificate as a `.pfx` |
| `SIGNING_CERT_PASSWORD` | The `.pfx` password |

Set them in **Settings → Secrets and variables → Actions**.

### Creating or rotating the certificate

Run this on a trusted machine. It creates an exportable certificate, uploads it as secrets and deletes the local copies:

```powershell
$cert = New-SelfSignedCertificate -Type CodeSigningCert -Subject 'CN=Reticle' `
    -CertStoreLocation Cert:\CurrentUser\My -KeyExportPolicy Exportable -NotAfter (Get-Date).AddYears(5)
$password = [Convert]::ToBase64String((1..32 | ForEach-Object { Get-Random -Maximum 256 }) -as [byte[]])
$pfx = Join-Path $env:TEMP 'reticle-signing.pfx'
Export-PfxCertificate -Cert $cert -FilePath $pfx -Password (ConvertTo-SecureString $password -AsPlainText -Force) | Out-Null
# Pass values with --body: piping into gh from Windows PowerShell can add a byte-order mark.
gh secret set SIGNING_CERT_PFX --body ([Convert]::ToBase64String([IO.File]::ReadAllBytes($pfx)))
gh secret set SIGNING_CERT_PASSWORD --body $password
Remove-Item $pfx
Remove-Item "Cert:\CurrentUser\My\$($cert.Thumbprint)" -DeleteKey
```

Rotating the certificate (when it expires or if its key leaks) means:

- Releases signed with the new certificate trust the new certificate when installed.
- Machines that installed an older release still trust the **old** certificate until that version is uninstalled. If the old key leaked, ask users to uninstall, then reinstall.
- The certificate is valid for five years. Timestamped signatures stay valid after it expires, but new releases need a new certificate.

> Treat `SIGNING_CERT_PFX` like a root key. Anyone who has it can sign code that every machine with Reticle installed will trust.

## Checklist

- [ ] CI is green on `main`
- [ ] `docs/design.md` and this wiki describe any behaviour changes
- [ ] Both language files (`en.xaml`, `pt-PT.xaml`) contain any new strings
- [ ] Tag pushed, or workflow run started
- [ ] Release page shows the three assets
- [ ] Installer tested on a clean Windows VM: install, dwell-click an elevated window, upgrade, uninstall

## If a release fails

- **Test failure**: fix it on `main` and run the release again. The tag (for option A) already exists; delete it first with `git push --delete origin v1.2.0` and `git tag -d v1.2.0`.
- **`SIGNING_CERT_PFX secret is not set`**: add the secrets as described above.
- **Release already exists**: bump the version, or delete the release and its tag on GitHub first.
- **Timestamp server errors**: run the job again. DigiCert's timestamp service sometimes fails for a moment.
