---
type: Feature
title: "Forecast Accuracy, Predictive Ability Tests, and Combination"
description: "Evaluate point-forecast errors and Theil MSE decompositions, test equal predictive ability, nested MSPE improvement, unbiasedness, and encompassing, and combine competing forecasts."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/fceval
tags: [time-series, forecast-evaluation, diebold-mariano, clark-west, mincer-zarnowitz, encompassing, forecast-combination]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:01:01Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:23:03Z" }
sources:
  - id: src-fceval
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/fceval
    title: "MacroEconometricModels.jl src/timeseries/fceval source"
  - id: manual-fc-acc
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/forecast_accuracy.md
    title: "Point Forecast Accuracy manual"
  - id: manual-fc-tests
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/predictive_ability_tests.md
    title: "Predictive Accuracy Comparison manual"
  - id: manual-fc-cal
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/forecast_calibration.md
    title: "Forecast Calibration manual"
  - id: manual-fc-comb
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/forecast_combination.md
    title: "Forecast Combination manual"
  - id: api-timeseries
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/timeseries.md
    title: "Univariate Time Series API reference"
---

The forecast evaluation and combination toolkit (`src/timeseries/fceval/`) operates on plain realization vectors and single- or multi-model forecast matrices, scoring point projections uniformly across [ARIMA, SARIMA, and ARFIMA Models](arima.md), [MIDAS and Single-Equation Cointegrating Regressions](midas-cointreg.md), [VAR and Quantile VAR](../multivariate/var.md), [Bayesian VAR, TVP-VAR, and Mixed-Frequency VAR](../multivariate/bvar.md), and external benchmarks.[^src-fceval][^manual-fc-acc][^api-timeseries] `forecast_evaluate` computes eight accuracy metrics under the `e_t = actual_t - fc_t` convention—`ME`, `MAE`, `RMSE`, zero-guarded `MAPE` and `sMAPE`, Hyndman-Koehler scale-free `MASE` (scaled against `insample` or evaluation seasonal naive errors at lag `seasonal_period`), and Theil's `U1` and naive-relative `U2`—together with Theil's bias, variance, and covariance MSE decomposition proportions summing to `1.0`, using scale-relative tolerances (and clamping sample correlation `rho` to `[-1, 1]`) so small decimal-scale forecasts decompose cleanly.[^src-fceval][^manual-fc-acc]

Four HAC-robust hypothesis tests subtype `StatsAPI.HypothesisTest` (`StatsAPI.pvalue`, `StatsAPI.nobs` returning `r.T_obs`, `report`, and `plot_result`): `test_diebold_mariano` compares **non-nested** forecasts via squared (`:se`), absolute (`:ad`), or custom callable loss differentials with truncated long-run variance at lag `h - 1` and optional Harvey-Leybourne-Newbold small-sample `t_{T-1}` calibration (`hln=true`); `test_clark_west` tests **nested** MSPE improvement (`f_t = e_small^2 - (e_big^2 - (fc_small - fc_big)^2)`) where standard Diebold-Mariano asymptotics degenerate (both DM and CW automatically fall back from `:rectangular` to the PSD `:bartlett` kernel with a warning when the truncated rectangular long-run variance is non-positive at `h >= 2`, throwing `ArgumentError` if variance remains non-positive); `test_mincer_zarnowitz` runs `actual = a + b * fc + u` to test joint weak efficiency `(a, b) = (0, 1)` via White (`lags=0`) or Newey-West (`lags >= 1`) covariance; and `test_encompassing` estimates `actual = a + b_1 * fc1 + b_2 * fc2 + u` to test `H_0: b_2 = 0` (whether `fc1` encompasses `fc2`, with `plot_result(::ForecastEncompassingResult; conf_level=DEFAULT_CI_MACRO, title="", save_path=nothing)` plotting `b_2` and its interval against `0`).[^src-fceval][^manual-fc-tests][^manual-fc-cal]

To pool competing `T x M` forecast columns into a consensus projection, `combine_forecasts` supports simple equal weighting (`:equal`), Bates-Granger inverse-MSE weights (`:bates_granger`), and Granger-Ramanathan sum-to-one constrained least squares (`:granger_ramanathan`, solved via an exact orthonormal Helmert nullspace basis `1^perp` that remains finite even under collinear forecast columns).[^src-fceval][^manual-fc-comb] Caveats: a positive `DMTestResult.statistic` indicates that forecast 1 has **larger** average loss than forecast 2, `test_clark_west` defaults to one-sided `alternative=:greater` (testing whether the unrestricted model improves MSPE), and Granger-Ramanathan weights sum to `1` without restricting individual weights to `[0, 1]`.[^src-fceval]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [ForecastEvaluation](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/fceval/types.jl) | `ForecastEvaluation{T<:AbstractFloat}` (`models`, `metrics`, `values`, `decomp`, `n`) | Multi-model point-accuracy table (`ME`, `MAE`, `RMSE`, `MAPE`, `sMAPE`, `MASE`, `U1`, `U2`) and Theil MSE decomposition |
| [DMTestResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/fceval/types.jl) | `DMTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` (`statistic`, `pvalue`, `dbar`, `lrvar`, `h`, `loss`, `hln`, `alternative`, `T_obs`) | Diebold-Mariano (1995) / Harvey-Leybourne-Newbold (1997) equal-predictive-accuracy test result |
| [ClarkWestResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/fceval/types.jl) | `ClarkWestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` (`statistic`, `pvalue`, `fbar`, `lrvar`, `h`, `alternative`, `T_obs`) | Clark-West (2007) nested-model adjusted-MSPE test result |
| [MincerZarnowitzResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/fceval/types.jl) | `MincerZarnowitzResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` (`a`, `b`, `se`, `wald`, `pvalue_wald`, `fstat`, `pvalue_f`, `lags`, `kernel`, `T_obs`) | Mincer-Zarnowitz (1969) `(a, b) = (0, 1)` HAC Wald and `F` forecast-efficiency test result |
| [ForecastEncompassingResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/fceval/types.jl) | `ForecastEncompassingResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` (`b1`, `b2`, `se_b2`, `tstat`, `pvalue`, `lags`, `kernel`, `T_obs`) | Fair-Shiller / Harvey-Leybourne-Newbold regression forecast-encompassing test result (`H_0: b_2 = 0`; supports `StatsAPI.nobs` and `plot_result`) |
| [ForecastCombination](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/fceval/types.jl) | `ForecastCombination{T<:AbstractFloat}` (`weights`, `combined`, `method`, `mse`, `models`) | Combined forecast series `F * weights`, combination weights, and individual-model MSEs |
| [forecast_evaluate](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/fceval/metrics.jl) | `forecast_evaluate(actual, fc; seasonal_period=1, insample=nothing, model_names=nothing) -> ForecastEvaluation` | Evaluate a single forecast vector or `T x M` forecast matrix against `actual` |
| [test_diebold_mariano](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/fceval/tests.jl) | `test_diebold_mariano(e1, e2; h=1, loss=:se, hln=true, kernel=:rectangular, alternative=:two_sided) -> DMTestResult` (also `test_diebold_mariano(actual, fc1, fc2; ...)`) | Test equal predictive accuracy between two non-nested forecasts |
| [test_clark_west](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/fceval/tests.jl) | `test_clark_west(e_small, e_big; h=1, kernel=:rectangular, alternative=:greater) -> ClarkWestResult` (also `test_clark_west(actual, fc_small, fc_big; ...)`) | Test nested MSPE improvement of an unrestricted forecast `fc_big` over restricted `fc_small` |
| [test_mincer_zarnowitz](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/fceval/tests.jl) | `test_mincer_zarnowitz(actual, fc; lags=0, kernel=:bartlett) -> MincerZarnowitzResult` | Test forecast unbiasedness and efficiency `(a, b) = (0, 1)` with HC0 or Newey-West HAC covariance |
| [test_encompassing](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/fceval/tests.jl) | `test_encompassing(actual, fc1, fc2; lags=0, kernel=:bartlett) -> ForecastEncompassingResult` | Test whether `fc1` encompasses `fc2` (`b_2 = 0`) with HC0 or Newey-West HAC covariance |
| [combine_forecasts](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/fceval/combine.jl) | `combine_forecasts(actual, F::AbstractMatrix; method=:equal, model_names=nothing) -> ForecastCombination` | Combine `M` competing forecasts via `:equal`, `:bates_granger`, or `:granger_ramanathan` weights |

# Examples

```julia
using MacroEconometricModels, Statistics

qd  = load_example(:fred_qd)
gdp = 100.0 .* diff(log.(filter(isfinite, qd[:, "GDPC1"])))[1:240]

f_ar2, f_rw, f_mean = Float64[], Float64[], Float64[]
for t in (length(gdp) - 59):length(gdp)
    tr = gdp[1:(t - 1)]
    push!(f_ar2,  forecast(estimate_ar(tr, 2), 1).forecast[1])
    push!(f_rw,   tr[end])
    push!(f_mean, mean(tr))
end
actual = gdp[(end - 59):end]
F = hcat(f_ar2, f_rw, f_mean)
names = ["AR(2)", "Random Walk", "Mean"]

report(forecast_evaluate(actual, F; insample=gdp[1:(end - 60)], model_names=names))
report(test_diebold_mariano(actual, f_ar2, f_rw; h=1, loss=:se, hln=true))
report(test_clark_west(actual, f_mean, f_ar2; h=1))   # Mean is nested in AR(2)
report(test_mincer_zarnowitz(actual, f_ar2; lags=4))
report(test_encompassing(actual, f_ar2, f_rw; lags=4))

comb = combine_forecasts(actual, F; method=:bates_granger, model_names=names)
report(comb)
```

# See also

* [ARIMA, SARIMA, and ARFIMA Models](arima.md) - produces univariate multi-step `ARIMAForecast` projections for rolling and expanding out-of-sample horse races.
* [MIDAS and Single-Equation Cointegrating Regressions](midas-cointreg.md) - generates direct mixed-frequency `MIDASForecast` nowcasts and multi-step forecasts.
* [Factor Models and Growth-at-Risk](../multivariate/factors.md) - complements point-forecast evaluation with probabilistic density scoring (CRPS and PIT) in `growth_at_risk`.
* [FAVAR and Mixed-Frequency Nowcasting](../multivariate/favar-nowcast.md) - produces real-time ragged-edge `nowcast` series evaluated and combined with `forecast_evaluate` and `combine_forecasts`.
* [Kalman, Optimization, and HAC Numerical Kernels](../infrastructure/numerical-kernels.md) - supplies the `newey_west` HAC covariance estimator backing `test_mincer_zarnowitz` and `test_encompassing`.

[^src-fceval]: MacroEconometricModels.jl src/timeseries/fceval source
[^manual-fc-acc]: Point Forecast Accuracy manual
[^manual-fc-tests]: Predictive Accuracy Comparison manual
[^manual-fc-cal]: Forecast Calibration manual
[^manual-fc-comb]: Forecast Combination manual
[^api-timeseries]: Univariate Time Series API reference
