[English](Source-Code-Modules) | **Português**

# Módulos do código-fonte

Os arquivos estão agrupados por responsabilidade em `libscidavis/src/`. **Todas as pastas estão no
include path** do CMake, então os `#include` usam só o nome do arquivo (`#include "Graph.h"`),
seja qual for a pasta.

## `app/` — aplicação

| Arquivo | Responsabilidade |
|---|---|
| `ApplicationWindow.*` | Janela principal (MDI): menus, barras de ferramentas, abrir/salvar `.sciprj`, criação de tabelas e gráficos, ligação entre todos os módulos. É o maior arquivo do projeto (~13,7 mil linhas). |
| `globals.*`, `version.cpp` | Número de versão, diálogo "Sobre" (`SciDAVisAbout.ui`), conversão de peso de fonte, caixas de mensagem `SciDAVis::choice()`. `version.cpp` é reescrito por `scripts/makeRelease.sh`. |
| `IconLoader.*` | Ícones da interface: SVGs monocromáticos desenhados na hora com as cores da paleta, veja [Temas e ícones](Themes-and-Icons-pt-BR). |
| `Theme.*` | Temas **Sistema**, **Claro** e **Escuro**: paleta, estilo (Fusion com barras de título MDI planas) e folha de estilo. |
| `customevents.h`, `SciDAVisObject.h`, `QStringStdString.h` | Eventos Qt próprios, classe-base de objetos scriptáveis, conversões de string. |

## `project/` — objetos que aparecem na árvore do projeto

| Arquivo | Responsabilidade |
|---|---|
| `MyWidget.*` | Classe-base de toda sub-janela (Table, Matrix, MultiLayer, Note, Graph3D). |
| `Folder.*` | Pastas do projeto (árvore do "Project Explorer"). |
| `Table.*` | Janela de tabela; os dados ficam em `future/table/future_Table`. |
| `Matrix.*` | Janela de matriz; os dados ficam em `future/matrix/future_Matrix`. |
| `TableStatistics.*` | Tabela derivada com estatísticas de linhas/colunas. |
| `Note.*` | Janela de notas/scripts. |

## `plot/` — gráficos 2D (baseados na Qwt 5)

| Arquivo | Responsabilidade |
|---|---|
| `MultiLayer.*` | Janela de gráfico; contém uma ou mais camadas (`Graph`). |
| `Graph.*` | Uma camada de gráfico: curvas, eixos, escalas, marcadores, exportação. |
| `Plot.*` | Subclasse de `QwtPlot` usada por `Graph`. |
| `PlotCurve.*` | Classe-base das curvas ligadas a colunas de tabela. |
| `QwtBarCurve`, `QwtHistogram`, `QwtPieCurve`, `BoxCurve`, `VectorCurve`, `QwtErrorPlotCurve`, `FunctionCurve`, `Spectrogram` | Tipos específicos de curva. |
| `ScaleDraw.*`, `Grid.*`, `Legend.*` | Eixos/rótulos de escala, grade e legenda. |
| `ArrowMarker.*`, `ImageMarker.*`, `PlotEnrichement.*` | Setas, imagens e anotações sobre o gráfico. |
| `SelectionMoveResizer.*` | Mover/redimensionar elementos selecionados. |
| `3d/Graph3D.*`, `3d/Bar.*`, `3d/Cone3D.*` | Gráficos 3D (QwtPlot3D + OpenGL). |
| `tools/*` | `DataPickerTool`, `RangeSelectorTool`, `TranslateCurveTool`, `MultiPeakFitTool`, `LineProfileTool`, `ScreenPickerTool` (todos implementam `PlotToolInterface`) e os "pickers" de canvas/escala/título. |

## `scripting/`

| Arquivo | Responsabilidade |
|---|---|
| `ScriptingEnv.*`, `Script.*` | Interface abstrata de linguagem de script. |
| `MuParserScripting.*`, `MuParserScript.*` | Avaliador de fórmulas muParser; tabela de funções embutidas (`math_functions[]`) e funções `col()`, `cell()`, ... |
| `PythonScripting.*`, `PythonScript.*`, `PythonGilLock.h` | Interpretador Python embutido (opcional), veja [Scripts em Python](Python-Scripting-pt-BR). |
| `scidavis.sip`, `project.py`, `pyproject.toml` | Definição dos bindings Python gerados pelo SIP. |
| `MyParser.*` | Avaliador muParser simples usado em diálogos (ex.: limites de função). |
| `ScriptEdit.*` | Editor de texto das notas e do "Set Column Values". |

## `dialogs/` e `widgets/`

`dialogs/` contém todas as caixas de diálogo (`*Dialog`, `PlotWizard`, `ExtensibleFileDialog`). Os
nomes indicam a função: `FitDialog` (assistente de ajuste), `AxesDialog`, `PlotDialog`,
`ConfigDialog` (preferências), `ImportASCIIDialog`, `FFTDialog`, `IntDialog` (integração), ...

`widgets/` contém componentes reutilizados pelos diálogos: `ColorButton`, `ColorBox`, `PatternBox`,
`SymbolBox`, `PenWidget`, `ColorMapEditor`, `TextFormatButtons`, `TeXTableSettingsWidget` e
`BracketHighlighter` (parênteses coloridos nos campos de fórmula).

## `io/`

| Arquivo | Responsabilidade |
|---|---|
| `importOPJ.*` | Importa projetos do Origin (`.opj`) com a `liborigin` (`-DORIGIN_IMPORT=ON`). |
| `TeXTableSettings.*` | Opções de exportação de tabela em LaTeX. |

A importação ASCII em si fica em `future/table/AsciiTableImportFilter.*`.

## `future/` — framework de dados ("aspects")

Camada mais nova, em estilo MVC, que guarda os dados de verdade: `AbstractAspect` é a base de tudo
que fica na árvore do projeto (com desfazer/refazer via `QUndoStack`); `Column` guarda os valores
de uma coluna; os filtros em `core/datatypes/` convertem entre tipos (texto ↔ número ↔ data).
`Table` e `Matrix` em `project/` são "cascas" de compatibilidade (macro `LEGACY_CODE_0_2_x`) que
encapsulam `future_Table` e `future_Matrix`.
