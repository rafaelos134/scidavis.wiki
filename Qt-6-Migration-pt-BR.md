[English](Qt-6-Migration) | **Português**

# Notas da migração para Qt 6

O SciDAVis passou do Qt 5 para o **Qt 6.8 LTS** e do C++17 para o **C++20**. O que vale saber ao
mexer no código:

- **Peso das fontes nos projetos**: o Qt 6 mudou a escala de peso das fontes (negrito 75 → 700). Os
  arquivos `.sciprj` e as configurações mantêm a escala do Qt 5, para compatibilidade nos dois
  sentidos; converta com `SciDAVis::fontWeightToLegacy()` / `fontWeightFromLegacy()`
  (`app/globals.cpp`).
- **Caixas de mensagem com botões personalizados**: use `SciDAVis::choice()` (`app/globals.cpp`)
  no lugar das sobrecargas de `QMessageBox` com textos de botão, removidas; ele mantém os mesmos
  índices de botão.
- **Conexões em texto**: conexões `SIGNAL()`/`SLOT()` não são verificadas pelo compilador; um sinal
  removido no Qt 6 só aparece como aviso `No such signal` ao rodar (aconteceu com
  `QSignalMapper::mapped(int)`, `QComboBox::activated(QString)` e
  `QButtonGroup::buttonClicked(int)`). Em código novo, prefira conexões com ponteiros.
- **`QRect::normalized()`** encolhe retângulos invertidos em um pixel desde o Qt 6; `ArrowMarker` e
  `SelectionMoveResizer` mantêm de propósito o comportamento do Qt 5.
- **Texto dependente do idioma**: o Qt 6 escreve o expoente como `E` na maioria dos idiomas (`e`
  só no locale C); nunca separe números formatados por um caractere fixo, e converta-os com
  `QLocale::toDouble()`.
- **Qwt incluída**: os pacotes de Qwt das distribuições são para Qt 5, por isso a Qwt 5.2 fica,
  portada para Qt 6, em `3rdparty/qwt5`.
- **Paletas e folhas de estilo**: com uma folha de estilo global, os widgets tiram as cores não
  definidas da paleta do aplicativo, e não do widget pai; defina paletas explícitas em todo widget
  que precise manter suas cores (veja os gráficos em [Temas e ícones](Themes-and-Icons-pt-BR)).
