**English** | [Português](Repository-Structure-pt-BR)

# Repository structure

```
scidavis/
├── CMakeLists.txt          # CMake build of the whole project
├── README.md · README.pt-BR.md
├── CONTRIBUTING.md · CONTRIBUTING.pt-BR.md
├── CREDITS.md · LICENSE    # credits and license (GPL v2+)
├── ChangeLog.md · NEWS.md  # version history and notes of the current version
├── INSTALL.md · SECURITY.md
│
├── libscidavis/            # >>> library with ALL the program logic <<<
│   ├── CMakeLists.txt      #   source list
│   └── src/                #   code, by module (see Source code modules)
├── scidavis/               # the executable
│   ├── src/main.cpp        #   entry point
│   ├── resources/          #   embedded resources: icons, themes (QSS), .qrc files
│   ├── translations/       #   translations (Qt Linguist .ts files)
│   ├── python/             #   scidavisrc.py and scidavisUtil.py (Python scripting)
│   └── data/               #   desktop integration: .desktop, appdata, MIME type, man page
├── plugins/
│   └── fit/                #   example curve fitting plugins (shared libraries)
├── test/                   # tests (GoogleTest + Python scripts)
│   ├── *.cpp               #   C++ tests
│   ├── python/             #   Python tests
│   ├── data/               #   sample projects used by the tests
│   └── reference/          #   expected output (menus)
├── 3rdparty/               # external libraries
│   ├── qwt5/               #   Qwt 5.2 ported to Qt 6 (code kept in this repository)
│   ├── qwtplot3d/          #   3D plots (git submodule)
│   ├── liborigin/          #   Origin project reader (git submodule)
│   └── minigzip/           #   compression of .sciprj.gz files
├── docs/                   # documentation
│   ├── manual/             #   user manual (LaTeX)
│   ├── api/                #   Doxygen configuration (code documentation)
│   ├── screenshots/        #   screenshots
│   └── ROADMAP.md          #   planned improvements (in Portuguese)
├── cmake/                  # CMake modules (FindSIP, FindPyQt, Windeployqt)
├── scripts/                # developer tools (release, translations, coverage, icons)
├── packaging/              # packaging
│   ├── windows/            #   MSI installer and installer license
│   ├── macos/              #   .app/.pkg bundle
│   └── obs/                #   openSUSE Build Service package checks (Docker)
├── .github/                # CI (Ubuntu, Windows MSVC/MinGW, macOS), issue templates
├── .clang-format           # code style (apply with clang-format -i)
└── .editorconfig           # editor settings
```

`build*/` folders are created by the build and ignored by git.
