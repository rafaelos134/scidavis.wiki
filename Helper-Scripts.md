**English** | [Português](Helper-Scripts-pt-BR)

# Helper scripts
| Script | Use |
|---|---|
| `scripts/makeRelease.sh <version>` | Updates `app/version.cpp`, `docs/api/Doxyversion`, the manual version and the appdata; commits and tags |
| `scripts/makeDist.sh` | Creates the source tarball (including the submodules) |
| `scripts/update_translations.sh (.bat)` | Updates the `.ts` files keeping existing translations |
| `scripts/pre-commit.py` | Git hook applying `clang-format` (`ln -s ../../scripts/pre-commit.py .git/hooks/pre-commit`) |
| `scripts/compileTest.sh` | Debug build with every optional feature enabled |
| `scripts/run-coverage.sh` | Coverage build, test run and HTML report (lcov) |
| `scripts/installDoxyDocs` | Builds the API documentation (`docs/api`) and uploads it to the web site |
| `scripts/icons/make_themed_icons.py` | Regenerates the themed icon set, see [Themes and icons](Themes-and-Icons) |
| `packaging/windows/makeMsi.sh` | MSI installer (the CI uses CPack) |
| `packaging/macos/mkMacDist.sh` | macOS `.app`/`.pkg` bundle |
| `packaging/obs/smokeTest.sh` | Checks the openSUSE Build Service packages in Docker containers |

Every script can be run from any folder: it changes to the repository root first. Scripts that
build (`compileTest.sh`, `run-coverage.sh`) find Qt 6 through `CMAKE_PREFIX_PATH`, e.g.
`CMAKE_PREFIX_PATH=$HOME/Qt/6.8.3/gcc_64 scripts/compileTest.sh`.
