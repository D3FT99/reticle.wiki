# Resolução de problemas

## Ficheiro de registo

`%LocalAppData%\Reticle\Reticle.log`

O registo guarda o arranque, problemas com as definições, alterações na Facilidade de Acesso e erros inesperados. Anexe-o quando reportar um erro.

## Os cliques não chegam a algumas janelas

O Windows ignora sem aviso os cliques que um programa normal envia para janelas **elevadas** (de administrador), como o Gestor de Tarefas, o Editor de Registo ou instaladores. O Reticle só consegue clicar nessas janelas quando tudo isto se verifica:

- foi instalado com o instalador e por isso está em `C:\Program Files\Reticle`
- é uma versão Release, assinada com o certificado do Reticle
- o instalador confiou nesse certificado

Se copiou o `Reticle.exe` para outra pasta, ou está a usar uma versão Debug, os cliques em janelas elevadas não chegam. Reinstale com o instalador. Veja [[Assinatura e uiAccess|Assinatura-e-uiAccess]].

## "Foi devolvida uma referência do servidor" ou o Reticle não arranca

Uma versão Release do `Reticle.exe` pede uiAccess ao Windows, e o Windows só a inicia se estiver assinada por um editor de confiança **e** instalada em Program Files. Inicie-o pelo atalho do menu Iniciar, não a partir de uma cópia noutra pasta.

## Paro o ponteiro e não acontece nada

- Confirme que a barra de ferramentas não está em **Pausa**.
- Mantenha o ponteiro dentro do quadrado do alvo. Se sair antes de o anel encher, a contagem recomeça.
- Depois de um clique, tire o ponteiro do quadrado e volte. O Reticle não clica duas vezes no mesmo sítio enquanto o ponteiro não se mexer.
- Os ratos de cabeça e o controlo pelo olhar podem tremer. Aumente o **Tamanho do alvo** nas [[Definições]].

## Os cliques acontecem demasiado depressa ou devagar

Altere o **Tempo de permanência** nas [[Definições]]. O anel só começa a encher depois de um curto tempo de estabilização (um décimo do tempo de permanência), por isso o clique acontece cerca de 1,1 vezes o tempo de permanência depois de parar o ponteiro.

## O Reticle não arranca no ecrã de início de sessão

- Confirme que **Ecrã de início de sessão** está marcado nas Definições. Alterar esta opção pede aprovação de administrador.
- Reinstale se faltar o `C:\Program Files\Reticle\Reticle.Launcher.exe`. A Facilidade de Acesso inicia o lançador, não o `Reticle.exe`.
- Procure no registo a linha `Ease of Access LocalMachine start set to True`.

## O Reticle diz que já está a correr

Cada ambiente de trabalho corre uma cópia. Procure o ícone na área de notificação; pode estar escondido atrás da seta (`^`).

## As definições voltaram ao início

Quando o `settings.xml` não é XML válido, o Reticle apaga-o e arranca com os valores por omissão. O registo mostra a linha `Settings file is not valid XML`.

## Continua sem resolver?

[Abra um problema (issue)](../issues/new) com a versão do Windows, a versão do Reticle (aparece no instalador e em *Aplicações → Aplicações instaladas*), o que esperava, o que aconteceu e o ficheiro de registo.
