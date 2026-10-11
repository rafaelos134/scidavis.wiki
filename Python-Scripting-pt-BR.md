[English](Python-Scripting) | **Português**

# Scripts em Python

Os scripts em Python são opcionais (`-DSCRIPTING_PYTHON=ON`). As instruções de compilação estão no
[README](https://github.com/rafaelos134/scidavis/blob/master/README.pt-BR.md#scripts-em-python-opcional);
em resumo, é preciso o SIP 6 e um **PyQt6 compilado contra a mesma instalação do Qt** do SciDAVis
(os pacotes PyQt6 do PyPI trazem um Qt próprio e travam dentro do SciDAVis), e o
`Python3_EXECUTABLE` deve apontar para o Python que tem esse PyQt6.

## Como funciona

- `libscidavis/src/scripting/scidavis.sip` descreve as classes expostas ao Python. O CMake roda o
  `sip-build` (configurado por `project.py` e `pyproject.toml` na mesma pasta) para gerar o código
  C++ dos bindings durante a compilação.
- `PythonScripting` embute o interpretador; ele acrescenta ao `sys.path` o `site-packages` do Python
  usado na compilação, para que o PyQt6 possa ficar num ambiente virtual.
- Na inicialização, `scidavis/python/scidavisrc.py` importa as funções matemáticas, o PyQt6 e as
  classes do SciDAVis no espaço global; `scidavisUtil.py` tem funções auxiliares.
- O PyQt6 libera o GIL nas chamadas para o C++. Todo ponto de entrada em C++ que usa a API C do
  Python precisa readquiri-lo com `PythonGilLock` (`PythonGilLock.h`); sem isso o programa trava
  assim que um script chama o SciDAVis de volta (por exemplo `app.loadProject()`).

## Compatibilidade com scripts antigos

- O PyQt6 só aceita nomes de enum completos (`Qt.GlobalColor.red`); o `scidavisrc.py` repõe os
  nomes curtos (`Qt.red`) para as classes do Qt e do SciDAVis.
- Os enums do SciDAVis são `IntEnum` (`/BaseType=IntEnum/` no `.sip`), e os métodos que os recebem
  também aceitam `int`, então `setYErrorSource(0)` continua funcionando.

## Testes

Os scripts de `test/python/` rodam como testes quando o Python está ligado
(`scidavis -l=en -x script.py`).
