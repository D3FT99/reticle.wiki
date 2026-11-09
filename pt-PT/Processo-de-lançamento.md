# Processo de lançamento

O workflow **Release** (`.github/workflows/release.yml`) compila, assina e publica cada versão num runner Windows. Corre no ambiente protegido `release`, que guarda a chave de assinatura.

## O que cada versão inclui

| Ficheiro | Descrição |
|---|---|
| `Reticle-<versão>-setup.exe` | Instalador assinado (inglês/português) |
| `Reticle-signing.cer` | Parte pública do certificado de assinatura, para poder verificar assinaturas |
| `SHA256SUMS.txt` | Hashes SHA-256 dos dois ficheiros acima |

As notas da versão incluem instruções de instalação, seguidas das notas que o GitHub gera a partir dos pull requests integrados desde a versão anterior.

## Lançar uma versão

1. Confirme que a CI está verde em `main`.
2. Crie a etiqueta no commit e envie-a:
   ```powershell
   git checkout main
   git pull
   git tag v1.2.0
   git push origin v1.2.0
   ```
3. A execução **Release** fica à espera de aprovação. Abra-a em **Actions** e clique em **Review deployments → release → Approve and deploy**. O GitHub também lhe envia um email.
4. Quando a execução terminar, a versão aparece na [página de versões](../releases).

Só os administradores do repositório podem enviar etiquetas `v*`, porque as regras de [[Segurança do repositório|Segurança-do-repositório]] bloqueiam todos os outros. Pela mesma razão, o workflow não consegue criar etiquetas e por isso não há botão "Run workflow".

### Versões

- Use [versões semânticas](https://semver.org/lang/pt-PT/): `MAJOR.MINOR.PATCH`.
- Uma versão com hífen, como `1.2.0-beta.1`, é publicada como **pré-lançamento**.
- A etiqueta define a versão. O workflow passa-a ao `dotnet publish` (`-p:Version=`) e ao Inno Setup, por isso não precisa de alterar o `<Version>` nos ficheiros `.csproj` para lançar. Mesmo assim, mantenha-os atualizados, porque as compilações locais usam-nos.
- O workflow para se já existir uma versão com essa etiqueta.

## O que o workflow faz

1. Lê a versão a partir da etiqueta e verifica o formato.
2. Espera que um revisor aprove o ambiente `release`.
3. Faz checkout do código sem guardar o token e instala o SDK do .NET 10. As duas actions estão fixadas a SHAs de commit.
4. Corre o `dotnet test` em Release. Se um teste falhar, o lançamento para.
5. Instala o Inno Setup com o Chocolatey.
6. Importa o certificado de assinatura do segredo de ambiente `SIGNING_CERT_PFX` para o arquivo de certificados do utilizador no runner e apaga o `.pfx` temporário.
7. Corre o `tools/build-installer.ps1 -Version <v> -NoCreateCert`, que publica, assina o `Reticle.exe` e o `Reticle.Launcher.exe`, cria o instalador e assina-o.
8. Escreve o `SHA256SUMS.txt`.
9. Cria a versão no GitHub com `gh release create` e carrega os ficheiros.
10. Remove o certificado e a chave privada do runner, mesmo que um passo anterior tenha falhado.

## Segredos do certificado de assinatura

Os segredos estão no **ambiente `release`**, não nos segredos do repositório, por isso só um trabalho de lançamento aprovado e iniciado a partir de uma etiqueta `v*` os consegue ler.

| Segredo | Conteúdo |
|---|---|
| `SIGNING_CERT_PFX` | Base64 do certificado de assinatura de código `CN=Reticle` em `.pfx` |
| `SIGNING_CERT_PASSWORD` | A palavra-passe do `.pfx` |

Para os ver ou substituir, vá a **Settings → Environments → release**.

Todas as versões devem ser assinadas com **o mesmo** certificado. O instalador confia nele em cada computador e o desinstalador retira essa confiança pelo thumbprint.

### Criar ou substituir o certificado

Corra isto num computador de confiança. Cria um certificado exportável, guarda-o no ambiente e apaga as cópias locais:

```powershell
$cert = New-SelfSignedCertificate -Type CodeSigningCert -Subject 'CN=Reticle' `
    -CertStoreLocation Cert:\CurrentUser\My -KeyExportPolicy Exportable -NotAfter (Get-Date).AddYears(5)
$bytes = New-Object byte[] 32
[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
$password = [Convert]::ToBase64String($bytes)
$pfx = Join-Path $env:TEMP 'reticle-signing.pfx'
Export-PfxCertificate -Cert $cert -FilePath $pfx -Password (ConvertTo-SecureString $password -AsPlainText -Force) | Out-Null
# Use --body: enviar valores por pipe para o gh a partir do Windows PowerShell pode acrescentar uma marca BOM.
gh secret set SIGNING_CERT_PFX --env release --body ([Convert]::ToBase64String([IO.File]::ReadAllBytes($pfx)))
gh secret set SIGNING_CERT_PASSWORD --env release --body $password
Remove-Item $pfx
Remove-Item "Cert:\CurrentUser\My\$($cert.Thumbprint)" -DeleteKey
```

Quando substitui o certificado, porque expirou ou porque a chave foi exposta:

- As novas versões são assinadas com o novo certificado e confiam nele ao serem instaladas.
- Os computadores que instalaram uma versão anterior continuam a confiar no certificado **antigo** até essa versão ser desinstalada. Se a chave antiga foi exposta, peça aos utilizadores para desinstalar e voltar a instalar.
- O certificado é válido durante cinco anos. As assinaturas com carimbo temporal continuam válidas depois de expirar, mas as novas versões precisam de um novo certificado.

> Trate o `SIGNING_CERT_PFX` como uma chave raiz. Quem o tiver consegue assinar código em que todos os computadores com o Reticle instalado vão confiar.

A `v1.0.0-rc.1` é um pré-lançamento de teste assinado com um certificado anterior, antes de a chave passar para o ambiente `release`. As versões a partir da `v1.0.0` usam o certificado do ambiente.

## Lista de verificação

- [ ] A CI está verde em `main`
- [ ] O `docs/design.md` e esta wiki (nas duas línguas) descrevem as alterações de comportamento
- [ ] Os dois ficheiros de idioma (`en.xaml`, `pt-PT.xaml`) têm os textos novos
- [ ] Etiqueta enviada e implementação aprovada
- [ ] A página da versão mostra os três ficheiros
- [ ] Instalador testado num Windows limpo (máquina virtual): instalar, clicar numa janela elevada, atualizar, desinstalar

## Se um lançamento falhar

- **Teste falhou**: corrija em `main` através de um pull request. Depois apague a etiqueta com `git push --delete origin v1.2.0` e `git tag -d v1.2.0` e crie-a de novo. Só os administradores podem apagar etiquetas `v*`.
- **`SIGNING_CERT_PFX secret is not set`**: adicione os segredos ao ambiente `release` como descrito acima.
- **Execução parada em "Waiting"**: precisa de aprovação. Veja o passo 3 de *Lançar uma versão*.
- **"Tag … is not allowed to deploy to release"**: a execução não começou a partir de uma etiqueta `v*`.
- **A versão já existe**: suba o número da versão, ou apague primeiro a versão e a etiqueta no GitHub.
- **Erros do servidor de carimbo temporal**: corra o trabalho de novo. O serviço da DigiCert às vezes falha por um momento.
