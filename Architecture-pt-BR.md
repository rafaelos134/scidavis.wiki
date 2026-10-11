[English](Architecture) | **Português**

# Arquitetura

```
                         ┌───────────────────────────┐
  scidavis/src/main.cpp ─▶   ApplicationWindow (app) │  janela MDI, menus, salvar/abrir
                         └──────────┬────────────────┘
                                    │ cria e gerencia
          ┌─────────────┬───────────┼─────────────┬──────────────┐
          ▼             ▼           ▼             ▼              ▼
       Folder        Table       Matrix      MultiLayer        Note       (project/, plot/)
      (árvore)         │           │          └─ Graph (camadas)
                       ▼           ▼              └─ PlotCurve, eixos, legenda
                 future_Table  future_Matrix
                       └─ Column ─ filtros de tipo (future/core)

   As análises (analysis/) leem curvas do Graph ou colunas da Table, calculam com a GSL e
   devolvem novas colunas/curvas. Os scripts (scripting/) acessam tudo isso via muParser ou Python.
```

- **Arquivo de projeto (`.sciprj`)**: texto com marcadores como `<table>`, `<graph>`, `<note>`,
  lidos linha a linha em `ApplicationWindow.cpp` (`openProject`, `saveProject`) e nos métodos
  `saveToString()` / `restore()` de cada janela. O peso das fontes é gravado na escala do Qt 5, veja
  [Notas da migração para Qt 6](Qt-6-Migration-pt-BR).
- **Desfazer/refazer**: implementado na camada `future/` com os comandos de `aspectcommands.h`,
  `columncommands.*`, `tablecommands.*` e `matrixcommands.*`.
- **Bindings Python**: `scripting/scidavis.sip` expõe `ApplicationWindow`, `Table`, `Matrix`,
  `Graph`, os ajustes e os filtros para o Python; o módulo de inicialização é
  `scidavis/python/scidavisrc.py`.
- **Interface**: `app/Theme` define estilo e paleta, `app/IconLoader` desenha os ícones nas cores
  da paleta, e os gráficos mantêm uma paleta fixa de "documento" (preto sobre branco), veja
  [Temas e ícones](Themes-and-Icons-pt-BR).
