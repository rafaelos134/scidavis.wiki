**English** | [Português](Qt-6-Migration-pt-BR)

# Qt 6 migration notes

SciDAVis moved from Qt 5 to **Qt 6.8 LTS** and from C++17 to **C++20**. Things worth knowing when
working on the code:

- **Font weights in projects**: Qt 6 changed the font weight scale (bold 75 → 700). `.sciprj` files
  and settings keep the Qt 5 scale for compatibility in both directions; convert with
  `SciDAVis::fontWeightToLegacy()` / `fontWeightFromLegacy()` (`app/globals.cpp`).
- **Message boxes with custom buttons**: use `SciDAVis::choice()` (`app/globals.cpp`) instead of
  the removed `QMessageBox` overloads that took button texts; it keeps the same button indexes.
- **String based connections**: `SIGNAL()`/`SLOT()` connections are not checked by the compiler; a
  signal removed in Qt 6 only shows up as a `No such signal` warning at run time (this happened
  with `QSignalMapper::mapped(int)`, `QComboBox::activated(QString)` and
  `QButtonGroup::buttonClicked(int)`). Prefer pointer to member connections in new code.
- **`QRect::normalized()`** shrinks inverted rectangles by one pixel since Qt 6; `ArrowMarker` and
  `SelectionMoveResizer` keep the Qt 5 behavior on purpose.
- **Locale dependent text**: Qt 6 writes the exponent as `E` for most languages (`e` only for the C
  locale); never split formatted numbers on a fixed character, and parse them with
  `QLocale::toDouble()`.
- **Bundled Qwt**: distribution Qwt packages are built for Qt 5, so Qwt 5.2 is kept, ported to
  Qt 6, in `3rdparty/qwt5`.
- **Palettes and style sheets**: with an application style sheet, widgets take unset colors from
  the application palette instead of their parent; set explicit palettes on every widget that must
  keep its colors (see the plots in [Themes and icons](Themes-and-Icons)).
