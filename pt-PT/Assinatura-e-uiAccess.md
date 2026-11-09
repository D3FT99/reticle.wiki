# Assinatura e uiAccess

## O problema

O Windows isola as janelas elevadas (de administrador) dos programas normais, uma funcionalidade chamada User Interface Privilege Isolation. Quando um programa normal chama `SendInput` para clicar numa janela elevada, **o Windows descarta o clique sem dar erro**. Uma ferramenta de apoio que não consegue clicar no Gestor de Tarefas, no Editor de Registo ou num instalador elevado deixa o utilizador bloqueado.

## A solução: uiAccess

Um programa cujo manifesto diga `uiAccess="true"` pode enviar input para janelas elevadas. O Windows só inicia um programa destes quando:

1. está **assinado com Authenticode** por um certificado ligado a uma raiz de confiança, e
2. está instalado numa **localização segura**, como `C:\Program Files`.

As versões Release do Reticle incluem o `src/Reticle/app.release.manifest` com `uiAccess="true"`. As versões Debug usam o `app.manifest` com `uiAccess="false"`, para poderem correr a partir de qualquer pasta.

## Certificado autoassinado

O Reticle não compra um certificado de assinatura de código comercial. Cada versão é assinada com um certificado autoassinado `CN=Reticle`, e o instalador:

- adiciona o certificado a `LocalMachine\Root` e `LocalMachine\TrustedPublisher` com `certutil -addstore`
- remove-o na desinstalação com `certutil -delstore <thumbprint>`

Confiar num certificado raiz é uma alteração com muito poder, por isso instale o Reticle apenas em computadores que controla. Os ficheiros de cada versão incluem o `Reticle-signing.cer` para poder ver o certificado antes de confiar nele:

```powershell
Get-AuthenticodeSignature 'C:\Program Files\Reticle\Reticle.exe' | Format-List
certutil -dump .\Reticle-signing.cer
```

O `Reticle-signing.cer` tem apenas a parte pública do certificado. Não serve para assinar nada.

As assinaturas usam SHA-256 e têm carimbo temporal (RFC 3161, DigiCert), por isso continuam válidas depois de o certificado expirar.

Onde fica a chave:

| Compilação | Onde está a chave privada |
|---|---|
| Local (`tools/build-installer.ps1`) | No seu `Cert:\CurrentUser\My`, sem possibilidade de exportar |
| Versões oficiais (GitHub Actions) | No segredo cifrado `SIGNING_CERT_PFX` do ambiente `release`, importado apenas durante o trabalho. Veja [[Processo de lançamento|Processo-de-lançamento]]. |

## Porquê um lançador?

A Facilidade de Acesso (ATBroker) inicia as tecnologias de apoio com `CreateProcess`. O `CreateProcess` recusa iniciar um programa com uiAccess e falha com o erro 740 (`ERROR_ELEVATION_REQUIRED`).

O `Reticle.Launcher.exe` é um pequeno programa em .NET Framework 4.8 sem uiAccess. O ATBroker inicia o lançador e o lançador inicia o `Reticle.exe` através do `ShellExecute`. Isso passa o pedido ao serviço AppInfo, que:

- consegue iniciar programas com uiAccess
- cria o processo fora do job object do ATBroker, por isso o Reticle continua a correr quando o ATBroker termina o job ao mudar de ambiente de trabalho

O .NET Framework 4.8 vem com o Windows, por isso o lançador tem cerca de 40 KB.

Pela mesma razão, o instalador inicia o Reticle no fim da instalação com a opção `shellexec`.
