# Release process

The **Release** workflow (`.github/workflows/release.yml`) builds, signs and publishes each release on a Windows runner. It runs in the protected `release` environment, which holds the signing key.

## What a release contains

| Asset | Description |
|---|---|
| `Reticle-<version>-setup.exe` | Signed installer (English/Portuguese) |
| `Reticle-signing.cer` | Public part of the signing certificate, so you can verify signatures |
| `SHA256SUMS.txt` | SHA-256 hashes of the two files above |

The release notes include install instructions, followed by notes GitHub generates from the pull requests merged since the previous release.

## Cutting a release

1. Make sure CI is green on `main`.
2. Tag the commit and push the tag:
   ```powershell
   git checkout main
   git pull
   git tag v1.2.0
   git push origin v1.2.0
   ```
3. The **Release** run waits for approval. Open it from **Actions** and click **Review deployments → release → Approve and deploy**. GitHub also emails you.
4. When the run finishes, the release appears on the [Releases page](../releases).

Only repository admins can push `v*` tags, because the [[Repository Security|Repository-Security]] rules block everyone else. For the same reason, the workflow can't create a tag itself, so there's no manual "Run workflow" button.

### Versioning

- Use [semantic versions](https://semver.org): `MAJOR.MINOR.PATCH`.
- A version with a hyphen, such as `1.2.0-beta.1`, is published as a **pre-release**.
- The tag decides the version. The workflow passes it to `dotnet publish` (`-p:Version=`) and to Inno Setup, so you don't need to edit `<Version>` in the `.csproj` files to release. Keep them roughly current anyway, because local builds use them.
- The workflow stops if a release with that tag already exists.

## What the workflow does

1. Reads the version from the tag and checks its format.
2. Waits for a reviewer to approve the `release` environment.
3. Checks out the code without saving the token, and installs the .NET 10 SDK. Both actions are pinned to commit SHAs.
4. Runs `dotnet test` in Release. A failing test stops the release.
5. Installs Inno Setup with Chocolatey.
6. Imports the signing certificate from the `SIGNING_CERT_PFX` environment secret into the runner's user certificate store, then deletes the temporary `.pfx` file.
7. Runs `tools/build-installer.ps1 -Version <v> -NoCreateCert`, which publishes, signs `Reticle.exe` and `Reticle.Launcher.exe`, builds and signs the installer.
8. Writes `SHA256SUMS.txt`.
9. Creates the GitHub release with `gh release create` and uploads the assets.
10. Removes the certificate and its private key from the runner, even if an earlier step failed.

## Signing certificate secrets

The secrets are stored in the **`release` environment**, not as repository secrets, so only an approved release job running from a `v*` tag can read them.

| Secret | Contents |
|---|---|
| `SIGNING_CERT_PFX` | Base64 of the `CN=Reticle` code-signing certificate as a `.pfx` |
| `SIGNING_CERT_PASSWORD` | The `.pfx` password |

To see or replace them, go to **Settings → Environments → release**.

Every release should be signed with **the same** certificate. The installer trusts it on each user's machine, and the uninstaller removes trust by thumbprint.

### Creating or rotating the certificate

Run this on a trusted machine. It creates an exportable certificate, stores it in the environment, and deletes the local copies:

```powershell
$cert = New-SelfSignedCertificate -Type CodeSigningCert -Subject 'CN=Reticle' `
    -CertStoreLocation Cert:\CurrentUser\My -KeyExportPolicy Exportable -NotAfter (Get-Date).AddYears(5)
$bytes = New-Object byte[] 32
[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
$password = [Convert]::ToBase64String($bytes)
$pfx = Join-Path $env:TEMP 'reticle-signing.pfx'
Export-PfxCertificate -Cert $cert -FilePath $pfx -Password (ConvertTo-SecureString $password -AsPlainText -Force) | Out-Null
# Pass values with --body: piping into gh from Windows PowerShell can add a byte-order mark.
gh secret set SIGNING_CERT_PFX --env release --body ([Convert]::ToBase64String([IO.File]::ReadAllBytes($pfx)))
gh secret set SIGNING_CERT_PASSWORD --env release --body $password
Remove-Item $pfx
Remove-Item "Cert:\CurrentUser\My\$($cert.Thumbprint)" -DeleteKey
```

When you rotate the certificate, because it expires or its key leaks:

- New releases are signed with the new certificate and trust it when installed.
- Machines that installed an older release still trust the **old** certificate until that version is uninstalled. If the old key leaked, ask users to uninstall, then reinstall.
- The certificate is valid for five years. Timestamped signatures stay valid after it expires, but new releases need a new certificate.

> Treat `SIGNING_CERT_PFX` like a root key. Anyone who has it can sign code that every machine with Reticle installed will trust.

`v1.0.0-rc.1` is a test pre-release signed with an earlier certificate, before the key moved to the `release` environment. Releases from `v1.0.0` onwards use the environment's certificate.

## Checklist

- [ ] CI is green on `main`
- [ ] `docs/design.md` and this wiki (both languages) describe any behaviour changes
- [ ] Both language files (`en.xaml`, `pt-PT.xaml`) contain any new strings
- [ ] Tag pushed and the deployment approved
- [ ] Release page shows the three assets
- [ ] Installer tested on a clean Windows VM: install, dwell-click an elevated window, upgrade, uninstall

## If a release fails

- **Test failure**: fix it on `main` through a pull request. Then delete the tag with `git push --delete origin v1.2.0` and `git tag -d v1.2.0`, and tag again. Only admins can delete `v*` tags.
- **`SIGNING_CERT_PFX secret is not set`**: add the secrets to the `release` environment as described above.
- **Run stuck on "Waiting"**: it needs approval. See *Cutting a release*, step 3.
- **"Tag … is not allowed to deploy to release"**: the run didn't start from a `v*` tag.
- **Release already exists**: bump the version, or delete the release and its tag on GitHub first.
- **Timestamp server errors**: run the job again. DigiCert's timestamp service sometimes fails for a moment.
