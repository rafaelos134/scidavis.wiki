**English** | [Português](Themes-and-Icons-pt-BR)

# Themes, icons and formula editors

## Themes

`libscidavis/src/app/Theme.*` provides three themes, selected in *Edit → Preferences → General →
Theme*:

- **System** follows the light/dark setting of the platform, also when it changes while SciDAVis
  runs;
- **Light** and **Dark**.

A theme is the Fusion style (with flat, theme colored MDI title bars drawn by a `QProxyStyle`), a
palette and the style sheet `scidavis/resources/styles/theme.qss`. The style sheet is shared by both
themes: its `@tokens@` are replaced by the colors defined in `lightColors()` / `darkColors()`.
Changing the theme takes effect immediately, without restarting.

Plots are documents: they keep a fixed black on white palette (`Graph` constructor), so axes and
labels do not change with the theme on screen nor in exported images. Tables follow the theme as
long as the table colors in the preferences are at their defaults.

## Icons

Always load interface icons with `IconLoader::load("name")`. The icons are monochrome SVGs in
`scidavis/resources/icons/themed/` (listed in `scidavis/resources/themedicons.qrc`):
`currentColor` is the stroke and `#ACCENT` the accent color. `IconLoader` draws them on demand in
the current palette colors (normal, disabled, selected) and caches the pixmaps, so icons follow
theme changes without recreating actions.

Most icons are [Tabler Icons](https://tabler.io/icons) (MIT); the scientific ones Tabler lacks (box
plot, error bars, 3D surfaces and grids, vector fields, axis positions, ...) are drawn in the same
style by `scripts/icons/make_themed_icons.py`, which also maps SciDAVis' historical icon names
(`scripts/icons/icon_mapping.py`). Only the mouse cursor bitmaps are left in `icons.qrc`.

## Colored brackets in formulas

`libscidavis/src/widgets/BracketHighlighter.*` colors `()`, `[]` and `{}` by nesting level, marks
closing brackets without an opening one, and highlights the pair next to the cursor. Brackets in
quoted strings and `#` comments are ignored. It works on `QTextEdit` (through a
`QSyntaxHighlighter`) and on single line inputs (`QLineEdit`, editable `QComboBox`).

It is attached to script editors (notes, column and matrix formulas), the function curve dialog,
the 3D surface function, the fit formula editor and the axis formula. Call
`BracketHighlighter::attach(input)` on any new formula input.

## Numbers

The default number format follows the interface language (Portuguese `1.000,5`, English
`1,000.5`); a fixed format can be chosen in *Preferences → General → Numeric Format*
(`ApplicationWindow::applyNumberFormat()`).
