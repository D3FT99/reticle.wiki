# Definições

Abra as Definições com o botão **Definições** da barra de ferramentas ou com um clique esquerdo no ícone da área de notificação. Cada alteração aplica-se e fica guardada de imediato. Feche a janela com **Concluído**, ou carregue em Esc ou Enter.

Todos os controlos têm pelo menos 36 px, mais do que o alvo mais pequeno, para que uma paragem fique no controlo onde começou.

| Definição | Intervalo | Por omissão | Notas |
|---|---|---|---|
| Tamanho do alvo | 30–100, de 5 em 5 | 60 | Lado do quadrado de permanência, em píxeis efetivos. Uma pré-visualização mostra o tamanho. |
| Tamanho da barra de ferramentas | 40–120, de 5 em 5 | 50 | Tamanho de cada botão da barra. Independente do tamanho do alvo. |
| Tempo de permanência | 0,3–5,0 s, de 0,1 em 0,1 | 2,0 s | Quanto tempo o ponteiro tem de ficar parado antes de clicar. |
| Som do clique | ligado / desligado | ligado | Toca o aviso sonoro predefinido do Windows em cada clique. |
| Posição da barra de ferramentas | 8 posições | Topo do ecrã | Abre um seletor em ecrã inteiro com oito setas. A barra esconde-se enquanto o seletor está aberto. Nas posições à esquerda e à direita a barra fica na vertical. |
| Tema | Meia-noite, Dia, Oceano | Meia-noite | |
| Idioma | English, Português (Portugal) | English | |
| Iniciar o Reticle automaticamente | ambiente de trabalho / ecrã de início de sessão | desligado | Veja [[Arranque automático|Arranque-automático]]. Não aparece no ecrã de início de sessão. |

## Onde ficam guardadas

`%ProgramData%\Reticle\settings.xml` (normalmente `C:\ProgramData\Reticle\settings.xml`)

As definições são comuns a todo o computador para que a cópia do Reticle no ecrã de início de sessão, que corre como SYSTEM, use as mesmas definições que a sua. A pasta dá controlo total a Todos.

Exemplo:

```xml
<Settings>
  <TargetSize>60</TargetSize>
  <SoundEnabled>true</SoundEnabled>
  <PositionX>Center</PositionX>
  <PositionY>Top</PositionY>
  <DwellTime>2000</DwellTime>
  <ButtonSize>50</ButtonSize>
  <Theme>Midnight</Theme>
  <Language>English</Language>
</Settings>
```

| Elemento | Valores |
|---|---|
| `PositionX` | `Left`, `Center`, `Right` |
| `PositionY` | `Top`, `Center`, `Bottom` (`Center`/`Center` não está disponível) |
| `Theme` | `Midnight` (Meia-noite), `Daylight` (Dia), `Ocean` (Oceano) |
| `Language` | `English`, `PortuguesePortugal` |

Valores em falta, desconhecidos ou fora do intervalo voltam ao valor por omissão. Se o ficheiro não for XML válido, o Reticle apaga-o e arranca com os valores por omissão.

Para repor tudo, saia do Reticle e apague o `settings.xml`.
