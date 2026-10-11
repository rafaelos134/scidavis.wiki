**English** | [Português](Calculations-pt-BR)

# Where the calculations are

Almost all the mathematics uses the **GNU Scientific Library (GSL)**. Every operation on curves
derives from `Filter` (`analysis/Filter.*`), which reads the points of the curve or columns, calls
the virtual `calculateOutputData()` and creates the resulting table/curve. Paths are relative to
`libscidavis/src/` (except `plugins/fit/`).

| Calculation | File | Method / algorithm |
|---|---|---|
| Base class of every analysis | `analysis/Filter.cpp` | Collects the curve data in [x<sub>start</sub>, x<sub>end</sub>], sorts it, creates the output |
| Differentiation | `analysis/Differentiation.cpp` | Central finite differences: mean of the slopes to the left and right of each point (`output()`) |
| Integration | `analysis/Integration.cpp` | Trapezoid rule (`trapezoid()`); linear, cubic (spline) or Akima interpolation with `gsl_interp`/`gsl_spline` |
| Interpolation | `analysis/Interpolation.cpp` | `gsl_interp_linear`, `gsl_interp_cspline`, `gsl_interp_akima` |
| Smoothing | `analysis/SmoothFilter.cpp` | Savitzky-Golay (local least squares with `gsl_linalg`/`gsl_blas`), FFT, moving average |
| FFT | `analysis/FFT.cpp` | `gsl_fft_real/complex` (forward and inverse transform, amplitude, phase) |
| FFT filters | `analysis/FFTFilter.cpp` | Low pass, high pass, band pass, band block (`gsl_fft_real_radix2`) |
| Convolution / deconvolution | `analysis/Convolution.cpp` | Radix-2 FFT (`gsl_fft_real_radix2_transform`) |
| Correlation | `analysis/Correlation.cpp` | Cross correlation through FFT |
| Nonlinear fit engine | `analysis/fit/Fit.cpp` | Levenberg-Marquardt (`gsl_multifit_fdfsolver_lmsder`/`lmder`) or Nelder-Mead simplex (`gsl_multimin_fminimizer_nmsimplex`); parameter errors from `gsl_multifit_covar`; χ², R² |
| Model functions and Jacobians | `analysis/fit/fit_gsl.cpp` | `exp_f/df`, `expd2_*`, `expd3_*`, `boltzmann_*`, `gauss_*`, `gauss_multi_peak_*`, `lorentz_multi_peak_*`, `user_*` (user formula evaluated by muParser) |
| Linear / polynomial fit | `analysis/fit/PolynomialFit.cpp` | Linear least squares (`gsl_multifit_linear`; weighted: `gsl_multifit_wlinear`) |
| Exponential (1, 2, 3 terms) | `analysis/fit/ExponentialFit.cpp` | Classes `ExponentialFit`, `TwoExpFit`, `ThreeExpFit` |
| Sigmoidal | `analysis/fit/SigmoidalFit.cpp` | Boltzmann |
| Gauss / Lorentz / multi-peak | `analysis/fit/MultiPeakFit.cpp` | `GaussFit`, `LorentzFit`, `GaussAmpFit`, `MultiPeakFit` |
| User formula | `analysis/fit/NonLinearFit.cpp` | Expression typed in the `FitDialog` |
| Fit plugins | `analysis/fit/PluginFit.cpp`, `plugins/fit/` | Loads functions from shared libraries |
| Statistics | `project/TableStatistics.cpp` | `gsl_stats_mean`, `gsl_stats_sd`, `gsl_stats_variance`, sum, min/max |
| Column/matrix formulas | `scripting/MuParserScript.cpp`, `scripting/MuParserScripting.cpp` | muParser + built-in functions; `col("A")`, `cell(i,j)` |
| Function curves f(x), parametric and polar | `plot/FunctionCurve.cpp` | Samples the expression with the muParser environment (`ScriptingLangManager`) |
| Histograms | `plot/QwtHistogram.cpp` | Bin counting with `gsl_histogram` |
| Box plots | `plot/BoxCurve.cpp` | Quartiles, percentiles and whiskers with `gsl_stats_quantile_from_sorted_data` |
| Image line profile | `plot/tools/LineProfileTool.cpp` | Pixel sampling along a line |

**A typical analysis** (e.g. *Analysis → Fit Exponential Decay*):

```
ApplicationWindow (menu action)
   └── ExpDecayDialog            (dialogs/)       — the user picks the curve and initial guesses
         └── ExponentialFit      (analysis/fit/)  — derives from Fit → Filter
               ├── Filter::setDataFromCurve()     — reads the curve points
               ├── Fit::fit()                     — GSL Levenberg-Marquardt
               │     └── exp_f / exp_df           (analysis/fit/fit_gsl.cpp)
               └── Filter::addResultCurve()       — draws the result in the Graph and
                                                    writes the log of the ApplicationWindow
```
