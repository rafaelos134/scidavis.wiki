[English](Calculations) | **Português**

# Onde estão os cálculos

Quase toda a matemática usa a **GNU Scientific Library (GSL)**. Todas as operações sobre curvas
herdam de `Filter` (`analysis/Filter.*`), que lê os pontos da curva ou das colunas, chama o método
virtual `calculateOutputData()` e gera a tabela/curva de resultado. Os caminhos são relativos a
`libscidavis/src/` (exceto `plugins/fit/`).

| Cálculo | Arquivo | Método / algoritmo |
|---|---|---|
| Classe-base de toda análise | `analysis/Filter.cpp` | Coleta os dados da curva em [x<sub>início</sub>, x<sub>fim</sub>], ordena, cria a saída |
| Derivada | `analysis/Differentiation.cpp` | Diferenças finitas centrais: média das inclinações à esquerda e à direita de cada ponto (`output()`) |
| Integral | `analysis/Integration.cpp` | Regra do trapézio (`trapezoid()`); interpolação linear, cúbica (spline) ou Akima com `gsl_interp`/`gsl_spline` |
| Interpolação | `analysis/Interpolation.cpp` | `gsl_interp_linear`, `gsl_interp_cspline`, `gsl_interp_akima` |
| Suavização | `analysis/SmoothFilter.cpp` | Savitzky-Golay (mínimos quadrados locais com `gsl_linalg`/`gsl_blas`), FFT, média móvel |
| FFT | `analysis/FFT.cpp` | `gsl_fft_real/complex` (transformada direta e inversa, amplitude, fase) |
| Filtros FFT | `analysis/FFTFilter.cpp` | Passa-baixa, passa-alta, passa-banda, rejeita-banda (`gsl_fft_real_radix2`) |
| Convolução / deconvolução | `analysis/Convolution.cpp` | FFT radix-2 (`gsl_fft_real_radix2_transform`) |
| Correlação | `analysis/Correlation.cpp` | Correlação cruzada via FFT |
| Motor de ajuste não linear | `analysis/fit/Fit.cpp` | Levenberg-Marquardt (`gsl_multifit_fdfsolver_lmsder`/`lmder`) ou simplex de Nelder-Mead (`gsl_multimin_fminimizer_nmsimplex`); erros dos parâmetros por `gsl_multifit_covar`; χ², R² |
| Funções-modelo e Jacobianas | `analysis/fit/fit_gsl.cpp` | `exp_f/df`, `expd2_*`, `expd3_*`, `boltzmann_*`, `gauss_*`, `gauss_multi_peak_*`, `lorentz_multi_peak_*`, `user_*` (fórmula do usuário avaliada pelo muParser) |
| Ajuste linear / polinomial | `analysis/fit/PolynomialFit.cpp` | Mínimos quadrados lineares (`gsl_multifit_linear`; ponderado: `gsl_multifit_wlinear`) |
| Exponencial (1, 2, 3 termos) | `analysis/fit/ExponentialFit.cpp` | Classes `ExponentialFit`, `TwoExpFit`, `ThreeExpFit` |
| Sigmoidal | `analysis/fit/SigmoidalFit.cpp` | Boltzmann |
| Gauss / Lorentz / multi-picos | `analysis/fit/MultiPeakFit.cpp` | `GaussFit`, `LorentzFit`, `GaussAmpFit`, `MultiPeakFit` |
| Fórmula do usuário | `analysis/fit/NonLinearFit.cpp` | Expressão digitada no `FitDialog` |
| Plugins de ajuste | `analysis/fit/PluginFit.cpp`, `plugins/fit/` | Carrega funções de bibliotecas dinâmicas |
| Estatísticas | `project/TableStatistics.cpp` | `gsl_stats_mean`, `gsl_stats_sd`, `gsl_stats_variance`, soma, mín/máx |
| Fórmulas de colunas/matrizes | `scripting/MuParserScript.cpp`, `scripting/MuParserScripting.cpp` | muParser + funções embutidas; `col("A")`, `cell(i,j)` |
| Curvas de função f(x), paramétricas e polares | `plot/FunctionCurve.cpp` | Amostra a expressão com o ambiente muParser (`ScriptingLangManager`) |
| Histogramas | `plot/QwtHistogram.cpp` | Contagem por classes com `gsl_histogram` |
| Box-plot | `plot/BoxCurve.cpp` | Quartis, percentis e whiskers com `gsl_stats_quantile_from_sorted_data` |
| Perfil de linha em imagem | `plot/tools/LineProfileTool.cpp` | Amostragem de pixels ao longo de uma linha |

**Fluxo típico de uma análise** (ex.: *Analysis → Fit Exponential Decay*):

```
ApplicationWindow (ação do menu)
   └── ExpDecayDialog            (dialogs/)       — usuário escolhe a curva e o chute inicial
         └── ExponentialFit      (analysis/fit/)  — herda Fit → Filter
               ├── Filter::setDataFromCurve()     — lê os pontos da curva
               ├── Fit::fit()                     — GSL Levenberg-Marquardt
               │     └── exp_f / exp_df           (analysis/fit/fit_gsl.cpp)
               └── Filter::addResultCurve()       — desenha o resultado no Graph e
                                                    escreve o log da ApplicationWindow
```
