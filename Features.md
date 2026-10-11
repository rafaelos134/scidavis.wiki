**English** | [Português](Features-pt-BR)

# Features

| Feature | What it does | Where (folder in `libscidavis/src/`) |
|---|---|---|
| **Tables** | Spreadsheets with numeric, text, date/time, month and weekday columns; column formulas ("Set Column Values"); sorting; statistics | `project/Table.*`, `future/table/`, `future/core/column/` |
| **Matrices** | 2D data (z = f(x, y)) with formulas; the base of 3D plots and spectrograms | `project/Matrix.*`, `future/matrix/` |
| **2D plots** | Lines, scatter, bars, histograms, pie, box plots, vectors, error bars, spectrograms, function curves; several layers per window | `plot/` |
| **3D plots** | Surfaces, 3D bars, cones, 3D scatter (QwtPlot3D/OpenGL) | `plot/3d/` |
| **Interactive tools** | Data reader, range selection, moving curves, line profile, multi-peak fitting with the mouse | `plot/tools/` |
| **Curve fitting** | Linear, polynomial, exponential (1, 2 and 3 terms), sigmoidal (Boltzmann), Gauss, Lorentz, multi-peak, user defined function and plugins | `analysis/fit/` |
| **Numerical analysis** | Differentiation, integration, interpolation, smoothing, FFT, FFT filters, convolution/deconvolution, correlation | `analysis/` |
| **Statistics** | Row and column statistics (mean, standard deviation, variance, sum, min/max) | `project/TableStatistics.*` |
| **Scripting** | Formulas with muParser and Python scripts (PyQt6 through SIP 6, optional) | `scripting/` |
| **Notes** | Text/script windows inside the project | `project/Note.*` |
| **Import/export** | ASCII/CSV, Origin projects (`.opj`), LaTeX tables, image export (PNG, SVG, PDF, EPS, ...) | `io/`, `dialogs/ImportASCIIDialog.*`, `dialogs/ImageExportDialog.*` |
| **Projects** | `.sciprj` files with folders, tables, matrices, plots and notes | `app/ApplicationWindow.*`, `project/Folder.*`, `future/core/Project.*` |
| **Interface** | System/light/dark themes, themed icons, colored brackets in formulas, translations | `app/Theme.*`, `app/IconLoader.*`, `widgets/BracketHighlighter.*` |
