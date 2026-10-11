[English](Themes-and-Icons) | **Português**

# Temas, ícones e editores de fórmulas

## Temas

`libscidavis/src/app/Theme.*` oferece três temas, escolhidos em *Editar → Preferências → Geral →
Tema*:

- **Sistema** segue o claro/escuro do sistema operacional, inclusive quando ele muda com o SciDAVis
  aberto;
- **Claro** e **Escuro**.

Um tema é o estilo Fusion (com barras de título MDI planas, na cor do tema, desenhadas por um
`QProxyStyle`), uma paleta e a folha de estilo `scidavis/resources/styles/theme.qss`. A folha de
estilo é a mesma para os dois temas: seus `@tokens@` são trocados pelas cores definidas em
`lightColors()` / `darkColors()`. A troca de tema vale na hora, sem reiniciar.

Gráficos são documentos: mantêm uma paleta fixa preto sobre branco (construtor de `Graph`), então
eixos e rótulos não mudam com o tema nem na tela nem nas imagens exportadas. As tabelas seguem o
tema enquanto as cores de tabela das preferências estiverem no padrão.

## Ícones

Carregue sempre os ícones da interface com `IconLoader::load("nome")`. Eles são SVGs monocromáticos
em `scidavis/resources/icons/themed/` (listados em `scidavis/resources/themedicons.qrc`):
`currentColor` é o traço e `#ACCENT` a cor de destaque. O `IconLoader` os desenha na hora com as
cores da paleta atual (normal, desabilitado, selecionado) e guarda as imagens em cache, então os
ícones acompanham a troca de tema sem recriar as ações.

A maioria vem do [Tabler Icons](https://tabler.io/icons) (MIT); os científicos que o Tabler não tem
(box plot, barras de erro, superfícies e grades 3D, campos vetoriais, posição de eixos, ...) são
desenhados no mesmo estilo por `scripts/icons/make_themed_icons.py`, que também mapeia os nomes
históricos dos ícones (`scripts/icons/icon_mapping.py`). Só os bitmaps de cursor do mouse ficaram
em `icons.qrc`.

## Parênteses coloridos nas fórmulas

`libscidavis/src/widgets/BracketHighlighter.*` colore `()`, `[]` e `{}` por nível de aninhamento,
marca fechamentos sem abertura e destaca o par junto ao cursor. Parênteses entre aspas e em
comentários `#` são ignorados. Funciona em `QTextEdit` (via `QSyntaxHighlighter`) e em campos de uma
linha (`QLineEdit`, `QComboBox` editável).

Está ligado nos editores de script (notas, fórmulas de coluna e de matriz), no diálogo de curvas de
função, na função da superfície 3D, no editor de fórmula do ajuste e na fórmula de eixo. Chame
`BracketHighlighter::attach(campo)` em qualquer novo campo de fórmula.

## Números

O formato numérico padrão segue o idioma da interface (português `1.000,5`, inglês `1,000.5`); um
formato fixo pode ser escolhido em *Preferências → Geral → Formato numérico*
(`ApplicationWindow::applyNumberFormat()`).
