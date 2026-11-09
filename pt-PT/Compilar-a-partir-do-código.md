# Compilar a partir do código

## Pré-requisitos

- Windows 10 ou 11
- [SDK do .NET 10](https://dotnet.microsoft.com/download/dotnet/10.0)
- Git
- Para criar o instalador: [Inno Setup 6](https://jrsoftware.org/isinfo.php) (`winget install JRSoftware.InnoSetup`)

## Estrutura do repositório

| Caminho | Conteúdo |
|---|---|
| `src/Reticle` | A aplicação WPF (.NET 10) |
| `src/Reticle.Launcher` | Um pequeno lançador em .NET Framework 4.8 que a Facilidade de Acesso inicia |
| `tests/Reticle.Tests` | Testes xUnit do motor de permanência, com um relógio simulado |
| `installer/Reticle.iss` | Script do Inno Setup |
| `tools/publish.ps1` | Publica `dist/Reticle.exe` (autónomo, ficheiro único) e `dist/Reticle.Launcher.exe` |
| `tools/build-installer.ps1` | Assina os executáveis e cria `dist/Reticle-<versão>-setup.exe` |
| `tools/make-icon.ps1` | Gera de novo `src/Reticle/Assets/Reticle.ico` |
| `docs/design.md` | Especificação do comportamento |
| `.github/workflows` | Pipelines de CI e de lançamento |

## Compilar e testar

```powershell
git clone https://github.com/D3FT99/reticle.git
cd reticle
dotnet build Reticle.slnx
dotnet test Reticle.slnx
```

Executar a versão Debug:

```powershell
dotnet run --project src/Reticle
```

As versões Debug usam o `app.manifest` (sem uiAccess), por isso correm a partir de qualquer pasta. Não conseguem clicar dentro de janelas elevadas.

## Publicar

```powershell
./tools/publish.ps1                    # versão do Reticle.csproj
./tools/publish.ps1 -Version 1.2.0     # indicar outra versão
```

O resultado fica em `dist/`. Um `Reticle.exe` Release pede uiAccess, por isso **não arranca** enquanto não estiver assinado e instalado em Program Files.

## Criar o instalador localmente

```powershell
./tools/build-installer.ps1                  # versão do Reticle.csproj
./tools/build-installer.ps1 -Version 1.2.0
./tools/build-installer.ps1 -SkipPublish     # reutiliza o que já está em dist/
```

Na primeira execução, o script cria um certificado de assinatura de código autoassinado `CN=Reticle` em `Cert:\CurrentUser\My`. A chave privada não pode ser exportada. Depois assina os dois executáveis, compila o instalador e assina-o também. O certificado do seu computador é **diferente** do que o pipeline de lançamento do GitHub usa, por isso um instalador local e um oficial confiam cada um no seu próprio certificado.

| Parâmetro | Por omissão | Para que serve |
|---|---|---|
| `-Subject` | `CN=Reticle` | Assunto do certificado a usar ou criar |
| `-TimestampServer` | `http://timestamp.digicert.com` | Servidor de carimbo temporal RFC 3161 |
| `-Version` | do `Reticle.csproj` | Versão gravada nos executáveis e no instalador |
| `-SkipPublish` | desligado | Não executa o `publish.ps1` primeiro |
| `-NoCreateCert` | desligado | Falha se não encontrar um certificado, em vez de criar um (usado na CI) |

## Gerar o ícone

```powershell
./tools/make-icon.ps1
```

## Integração contínua

O `.github/workflows/ci.yml` compila as configurações Debug e Release e corre os testes em cada push e pull request para `main`.
