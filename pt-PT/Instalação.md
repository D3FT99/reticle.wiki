# Instalação

## Requisitos

- Windows 10 ou Windows 11, 64 bits (x64)
- Aprovação de administrador durante a instalação

Não precisa de instalar o .NET à parte, porque o `Reticle.exe` já inclui o seu próprio runtime.

## Instalar

1. Abra a [versão mais recente](../releases/latest).
2. Transfira o ficheiro `Reticle-<versão>-setup.exe`.
3. Opcional: compare o ficheiro com o `SHA256SUMS.txt` da mesma versão:
   ```powershell
   Get-FileHash .\Reticle-1.0.0-setup.exe -Algorithm SHA256
   ```
4. Execute o instalador e aprove o pedido de administrador. Escolha inglês ou português.
5. Deixe a opção **Iniciar o Reticle** marcada na última página para o Reticle arrancar logo.

O instalador:

| Faz | Onde |
|---|---|
| Copia o `Reticle.exe` e o `Reticle.Launcher.exe` | `C:\Program Files\Reticle` |
| Cria um atalho no menu Iniciar (e, se quiser, no ambiente de trabalho) | Menu Iniciar: *Reticle* |
| Confia no certificado de assinatura do Reticle | `LocalMachine\Root` e `LocalMachine\TrustedPublisher` |

É por causa do certificado que o Reticle consegue clicar dentro de janelas elevadas (de administrador). Veja [[Assinatura e uiAccess|Assinatura-e-uiAccess]].

> **Instale o Reticle apenas em computadores que controla.** Confiar num certificado autoassinado significa que o Windows confia em tudo o que for assinado com a chave desse certificado nesse computador.

## Atualizar

Execute o instalador mais recente. Ele fecha o Reticle se estiver a correr, substitui os ficheiros e mantém as suas definições, que ficam em `%ProgramData%\Reticle\settings.xml`.

## Desinstalar

Vá a **Definições → Aplicações → Aplicações instaladas → Reticle → Desinstalar**, ou use *Adicionar ou remover programas*. O desinstalador:

- fecha o Reticle
- remove o registo na Facilidade de Acesso e as duas entradas de arranque automático (`Reticle.exe --eoa unregister`)
- retira a confiança no certificado que o instalador adicionou
- apaga os ficheiros do programa

Mantém o `%ProgramData%\Reticle\settings.xml` e o registo em `%LocalAppData%\Reticle\Reticle.log`. Apague-os à mão se não os quiser.

## Instalação silenciosa

Funcionam os parâmetros habituais do Inno Setup:

```powershell
Reticle-1.0.0-setup.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
```

Uma instalação silenciosa não inicia o Reticle no fim.
