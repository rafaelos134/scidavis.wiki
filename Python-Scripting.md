**English** | [Português](Python-Scripting-pt-BR)

# Python scripting

Python scripting is optional (`-DSCRIPTING_PYTHON=ON`). The build instructions are in the
[README](https://github.com/rafaelos134/scidavis#python-scripting-optional); in short it needs SIP 6
and a **PyQt6 built against the same Qt installation** as SciDAVis (the PyQt6 wheels on PyPI bundle
their own Qt and crash inside SciDAVis), and `Python3_EXECUTABLE` must point to the Python that has
this PyQt6.

## How it works

- `libscidavis/src/scripting/scidavis.sip` describes the classes exposed to Python. CMake runs
  `sip-build` (configured by `project.py` and `pyproject.toml` in the same folder) to generate the
  C++ binding sources at build time.
- `PythonScripting` embeds the interpreter; it adds the `site-packages` of the Python SciDAVis was
  built against to `sys.path`, so PyQt6 can live in a virtual environment.
- On start-up `scidavis/python/scidavisrc.py` imports the math functions, PyQt6 and the SciDAVis
  classes into the global namespace; `scidavisUtil.py` holds helper functions.
- PyQt6 releases the GIL around calls into C++. Every C++ entry point that uses the Python C API
  takes it back with `PythonGilLock` (`PythonGilLock.h`); forgetting it crashes as soon as a script
  calls back into SciDAVis (for instance `app.loadProject()`).

## Compatibility with older scripts

- PyQt6 only accepts scoped enum names (`Qt.GlobalColor.red`); `scidavisrc.py` adds the short
  names back (`Qt.red`) for Qt and SciDAVis classes.
- SciDAVis enums are `IntEnum`s (`/BaseType=IntEnum/` in the `.sip` file), and methods taking them
  also have `int` overloads, so `setYErrorSource(0)` keeps working.

## Tests

The scripts in `test/python/` run as tests when Python is enabled
(`scidavis -l=en -x script.py`).
