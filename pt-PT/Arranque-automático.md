# Arranque automático

O Reticle pode arrancar sozinho através da **Facilidade de Acesso** do Windows, o mesmo mecanismo que o Windows usa para a Lupa e o Teclado no Ecrã.

## Ativar

1. Abra as [[Definições]].
2. Em **Iniciar o Reticle automaticamente**, escolha uma ou as duas opções:
   - **Ambiente de trabalho e pedidos do Controlo de Conta de Utilizador (UAC)**: arranca no seu ambiente de trabalho, apenas para a sua conta.
   - **Ecrã de início de sessão**: arranca antes de alguém iniciar sessão, para poder entrar sem as mãos. Aplica-se a todo o computador.
3. Na primeira vez, o Windows pede aprovação de administrador para o Reticle se registar.

Algumas alterações só têm efeito da próxima vez que iniciar o computador. Estas opções ficam escondidas quando o Reticle já está a correr no ecrã de início de sessão.

## O que o Reticle altera no Windows

| O quê | Localização no registo | Precisa de administrador |
|---|---|---|
| Registo como tecnologia de apoio | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Accessibility\ATs\reticle` | Sim |
| Arranque no seu ambiente de trabalho | `HKCU\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Accessibility` → `Configuration` contém `reticle` | Não, depois de registado |
| Arranque no ecrã de início de sessão | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Accessibility` → `Configuration` contém `reticle` | Sim |

O Reticle regista o `Reticle.Launcher.exe` como o programa a iniciar (`StartExe`). Este pequeno lançador existe porque o Windows recusa iniciar um programa com uiAccess diretamente a partir da Facilidade de Acesso (erro 740). O lançador passa o arranque à shell do Windows, por isso o Reticle continua a correr quando muda entre o ecrã de início de sessão e o ambiente de trabalho. Veja [[Assinatura e uiAccess|Assinatura-e-uiAccess]].

## Uma cópia por ambiente de trabalho

A cópia no ecrã de início de sessão e a cópia no seu ambiente de trabalho são independentes, e cada uma corre no máximo uma vez. As duas usam o mesmo ficheiro de definições.

## Desativar

Desmarque as opções nas Definições. Desinstalar o Reticle também remove o registo e as duas entradas de arranque. Para as remover à mão numa linha de comandos de administrador:

```powershell
& 'C:\Program Files\Reticle\Reticle.exe' --eoa unregister
```
