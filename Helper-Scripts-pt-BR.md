[English](Helper-Scripts) | **Português**

# Scripts auxiliares
| Script | Uso |
|---|---|
| `scripts/makeRelease.sh <version>` | Atualiza `app/version.cpp`, `docs/api/Doxyversion`, a versão do manual e o appdata; cria commit e tag |
| `scripts/makeDist.sh` | Gera o tarball de código-fonte (incluindo os submódulos) |
| `scripts/update_translations.sh (.bat)` | Atualiza os `.ts` preservando as traduções existentes |
| `scripts/pre-commit.py` | Hook de git que aplica o `clang-format` (`ln -s ../../scripts/pre-commit.py .git/hooks/pre-commit`) |
| `scripts/compileTest.sh` | Compilação Debug com todos os recursos opcionais ligados |
| `scripts/run-coverage.sh` | Compilação com cobertura, execução dos testes e relatório HTML (lcov) |
| `scripts/installDoxyDocs` | Gera a documentação da API (`docs/api`) e envia para o site |
| `scripts/icons/make_themed_icons.py` | Regenera o conjunto de ícones temáticos, veja [Temas e ícones](Themes-and-Icons-pt-BR) |
| `packaging/windows/makeMsi.sh` | Instalador MSI (o CI usa o CPack) |
| `packaging/macos/mkMacDist.sh` | Bundle `.app`/`.pkg` do macOS |
| `packaging/obs/smokeTest.sh` | Verifica os pacotes do openSUSE Build Service em contêineres Docker |

Todos os scripts podem ser chamados de qualquer pasta: eles mudam para a raiz do repositório
antes. Os que compilam (`compileTest.sh`, `run-coverage.sh`) encontram o Qt 6 pelo
`CMAKE_PREFIX_PATH`, por exemplo `CMAKE_PREFIX_PATH=$HOME/Qt/6.8.3/gcc_64 scripts/compileTest.sh`.
