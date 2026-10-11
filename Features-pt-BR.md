[English](Features) | **Português**

# Funcionalidades

| Funcionalidade | O que faz | Onde fica (pasta em `libscidavis/src/`) |
|---|---|---|
| **Tabelas** | Planilhas com colunas numéricas, texto, data/hora, mês e dia da semana; fórmulas por coluna ("Set Column Values"); ordenação; estatísticas | `project/Table.*`, `future/table/`, `future/core/column/` |
| **Matrizes** | Dados 2D (z = f(x, y)) com fórmulas; base para gráficos 3D e espectrogramas | `project/Matrix.*`, `future/matrix/` |
| **Gráficos 2D** | Linhas, pontos, barras, histogramas, pizza, box-plot, vetores, barras de erro, espectrogramas, curvas de função; várias camadas por janela | `plot/` |
| **Gráficos 3D** | Superfícies, barras 3D, cones, dispersão 3D (QwtPlot3D/OpenGL) | `plot/3d/` |
| **Ferramentas interativas** | Leitura de pontos, seleção de intervalo, mover curvas, perfil de linha, ajuste de múltiplos picos com o mouse | `plot/tools/` |
| **Ajuste de curvas** | Linear, polinomial, exponencial (1, 2 e 3 termos), sigmoidal (Boltzmann), Gauss, Lorentz, multi-picos, função definida pelo usuário e plugins | `analysis/fit/` |
| **Análise numérica** | Derivada, integral, interpolação, suavização, FFT, filtros FFT, convolução/deconvolução, correlação | `analysis/` |
| **Estatística** | Estatísticas de linhas e colunas (média, desvio-padrão, variância, soma, mín/máx) | `project/TableStatistics.*` |
| **Scripts** | Fórmulas com muParser e scripts Python (PyQt6 via SIP 6, opcional) | `scripting/` |
| **Notas** | Janelas de texto/script dentro do projeto | `project/Note.*` |
| **Importar/exportar** | ASCII/CSV, projetos do Origin (`.opj`), tabelas em LaTeX, exportação de imagens (PNG, SVG, PDF, EPS, ...) | `io/`, `dialogs/ImportASCIIDialog.*`, `dialogs/ImageExportDialog.*` |
| **Projetos** | Arquivos `.sciprj` com pastas, tabelas, matrizes, gráficos e notas | `app/ApplicationWindow.*`, `project/Folder.*`, `future/core/Project.*` |
| **Interface** | Temas sistema/claro/escuro, ícones temáticos, parênteses coloridos nas fórmulas, traduções | `app/Theme.*`, `app/IconLoader.*`, `widgets/BracketHighlighter.*` |
