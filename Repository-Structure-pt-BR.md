[English](Repository-Structure) | **Português**

# Estrutura do repositório

```
scidavis/
├── CMakeLists.txt          # build (CMake) do projeto inteiro
├── README.md · README.pt-BR.md
├── CONTRIBUTING.md · CONTRIBUTING.pt-BR.md
├── CREDITS.md · LICENSE    # créditos e licença (GPL v2+)
├── ChangeLog.md · NEWS.md  # histórico de versões e notas da versão atual
├── INSTALL.md · SECURITY.md
│
├── libscidavis/            # >>> biblioteca com TODA a lógica do programa <<<
│   ├── CMakeLists.txt      #   lista de fontes
│   └── src/                #   código, por módulo (veja Módulos do código-fonte)
├── scidavis/               # o executável
│   ├── src/main.cpp        #   ponto de entrada
│   ├── resources/          #   recursos embutidos: ícones, temas (QSS), arquivos .qrc
│   ├── translations/       #   traduções (.ts do Qt Linguist)
│   ├── python/             #   scidavisrc.py e scidavisUtil.py (scripts em Python)
│   └── data/               #   integração com o sistema: .desktop, appdata, MIME, página de manual
├── plugins/
│   └── fit/                #   exemplos de plugins de ajuste de curvas (bibliotecas dinâmicas)
├── test/                   # testes (GoogleTest + scripts Python)
│   ├── *.cpp               #   testes em C++
│   ├── python/             #   testes em Python
│   ├── data/               #   projetos de exemplo usados pelos testes
│   └── reference/          #   saídas esperadas (menus)
├── 3rdparty/               # bibliotecas externas
│   ├── qwt5/               #   Qwt 5.2 portada para Qt 6 (código mantido neste repositório)
│   ├── qwtplot3d/          #   gráficos 3D (submódulo git)
│   ├── liborigin/          #   leitura de projetos do Origin (submódulo git)
│   └── minigzip/           #   compressão de arquivos .sciprj.gz
├── docs/                   # documentação
│   ├── manual/             #   manual do usuário (LaTeX)
│   ├── api/                #   configuração do Doxygen (documentação do código)
│   ├── screenshots/        #   capturas de tela
│   └── ROADMAP.md          #   melhorias planejadas
├── cmake/                  # módulos do CMake (FindSIP, FindPyQt, Windeployqt)
├── scripts/                # ferramentas de desenvolvimento (release, traduções, cobertura, ícones)
├── packaging/              # empacotamento
│   ├── windows/            #   instalador MSI e licença do instalador
│   ├── macos/              #   bundle .app/.pkg
│   └── obs/                #   testes de pacotes do openSUSE Build Service (Docker)
├── .github/                # CI (Ubuntu, Windows MSVC/MinGW, macOS), modelos de issue
├── .clang-format           # estilo de código (aplique com clang-format -i)
└── .editorconfig           # configuração dos editores
```

Pastas `build*/` são geradas pela compilação e ignoradas pelo git.
