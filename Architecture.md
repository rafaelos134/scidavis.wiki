**English** | [Português](Architecture-pt-BR)

# Architecture

```
                         ┌───────────────────────────┐
  scidavis/src/main.cpp ─▶   ApplicationWindow (app) │  MDI window, menus, save/open
                         └──────────┬────────────────┘
                                    │ creates and manages
          ┌─────────────┬───────────┼─────────────┬──────────────┐
          ▼             ▼           ▼             ▼              ▼
       Folder        Table       Matrix      MultiLayer        Note       (project/, plot/)
       (tree)          │           │          └─ Graph (layers)
                       ▼           ▼              └─ PlotCurve, axes, legend
                 future_Table  future_Matrix
                       └─ Column ─ data type filters (future/core)

   Analyses (analysis/) read curves of a Graph or columns of a Table, compute with GSL and
   return new columns/curves. Scripts (scripting/) reach all of this through muParser or Python.
```

- **Project file (`.sciprj`)**: text with markers such as `<table>`, `<graph>`, `<note>`, read line
  by line in `ApplicationWindow.cpp` (`openProject`, `saveProject`) and in the `saveToString()` /
  `restore()` methods of each window. Font weights are stored in the Qt 5 scale, see
  [Qt 6 migration notes](Qt-6-Migration).
- **Undo/redo**: implemented in the `future/` layer with the commands in `aspectcommands.h`,
  `columncommands.*`, `tablecommands.*` and `matrixcommands.*`.
- **Python bindings**: `scripting/scidavis.sip` exposes `ApplicationWindow`, `Table`, `Matrix`,
  `Graph`, the fits and the filters to Python; the start-up module is
  `scidavis/python/scidavisrc.py`.
- **Interface**: `app/Theme` sets the style and palette, `app/IconLoader` draws the icons in the
  palette colors, plots keep a fixed black on white "document" palette, see
  [Themes and icons](Themes-and-Icons).
