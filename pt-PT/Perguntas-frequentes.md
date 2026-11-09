# Perguntas frequentes

**O Reticle é gratuito?**
Sim. Tem licença MIT.

**Funciona com controlo pelo olhar e ratos de cabeça?**
Sim. O Reticle funciona com qualquer dispositivo que mova o ponteiro do Windows. Se o seu dispositivo tremer, aumente o tamanho do alvo.

**O Reticle move o ponteiro ou encaixa-o nos botões?**
Não. Os cliques acontecem exatamente onde o ponteiro está.

**Porque é que o instalador confia num certificado?**
Sem uiAccess, o Windows ignora os cliques em janelas de administrador, e o uiAccess exige um programa assinado por um editor de confiança. O Reticle usa um certificado autoassinado próprio, por isso o instalador confia nele no seu computador e o desinstalador retira essa confiança. Veja [[Assinatura e uiAccess|Assinatura-e-uiAccess]].

**O Windows SmartScreen vai mostrar um aviso?**
Provavelmente, nas primeiras vezes. O certificado é autoassinado, por isso o SmartScreen não reconhece o editor. Se confia na versão que transferiu, escolha *Mais informações → Executar mesmo assim* e compare o ficheiro com o `SHA256SUMS.txt`.

**Posso usá-lo sem instalar?**
Pode compilar e executar uma versão Debug a partir de qualquer pasta (veja [[Compilar a partir do código|Compilar-a-partir-do-código]]). Essa versão não consegue clicar dentro de janelas elevadas.

**Que idiomas estão disponíveis?**
Inglês e português (Portugal). Veja [[Contribuir]] se quiser acrescentar outro idioma.

**Funciona em ARM64?**
Ainda não. As versões são apenas para x64.
