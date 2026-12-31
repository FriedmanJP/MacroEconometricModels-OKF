---
type: Feature
title: "ARIMA, SARIMA, and ARFIMA Models"
description: "Estimate, select, diagnose, and forecast autoregressive, moving-average, integrated ARIMA, multiplicative seasonal SARIMA, and long-memory fractionally integrated ARFIMA models."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/arima
tags: [time-series, arima, sarima, arfima, box-jenkins, long-memory, forecasting]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T08:59:45Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:23:03Z" }
sources:
  - id: src-arima
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/arima
    title: "MacroEconometricModels.jl src/timeseries/arima source"
  - id: manual-arima
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/arima.md
    title: "ARIMA Models manual"
  - id: manual-sarima
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/sarima.md
    title: "Seasonal ARIMA Models manual"
  - id: manual-arfima
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/arfima.md
    title: "Fractional Integration Models manual"
  - id: api-timeseries
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/timeseries.md
    title: "Univariate Time Series API reference"
---

The Box-Jenkins and fractional integration module unifies short-memory, integrated, seasonal, and long-memory univariate linear models under `AbstractARIMAModel{T} <: StatsAPI.RegressionModel`.[^src-arima][^api-timeseries] `estimate_ar` fits pure autoregressions by closed-form OLS (`method=:ols`) or exact Gaussian Kalman likelihood (`method=:mle`), while `estimate_ma`, `estimate_arma`, `estimate_arima`, and `estimate_sarima` support conditional sum of squares (`:css`), exact Harvey state-space Kalman maximum likelihood (`:mle`), and CSS warm-start followed by exact MLE refinement (`:css_mle`, default).[^src-arima][^manual-arima][^manual-sarima] Multiplicative seasonal `SARIMA(p,d,q)(P,D,Q)_s` models expand `phi_p(L) Phi_P(L^s)` and `theta_q(L) Theta_Q(L^s)` into exact Kalman form while enforcing factor-wise stationarity and invertibility and converting process-mean MLE estimates back to AR intercepts so multi-step forecasts remain unbiased.[^src-arima]

Automatic order selection prevents changing-sample bias when comparing lag lengths under CSS: `select_arima_order` scores every `(p, q)` candidate on a common CSS conditioning window (`t = max(max_p, max_q) + 1 : n`) when `method=:css` (using full-sample exact Kalman ICs for `:mle` and default `:css_mle`) across `:aic`, `:aicc`, and `:bic` (formatted via `ic_table`), `auto_arima` selects `d` via iterated ADF tests (from [Unit-Root and Bubble Tests](../teststat/unit-root.md)) followed by Hyndman-Khandakar stepwise or exhaustive grid search, and `auto_sarima` combines HEGY seasonal unit-root and KPSS differencing checks with common-window CSS selection and final refitting using `method` (default `:css_mle`).[^src-arima] For long-memory processes `(1 - L)^d (y_t - mu)` with `d in (-0.5, 0.5)`, `estimate_arfima` provides CSS (`:css`, switching from direct recursion to `O(T log T)` FFT fractional differencing when `T > 512`) and exact Durbin-Levinson Sowell/Hosking autocovariance MLE (`:mle`), paired with semiparametric Geweke-Porter-Hudak (`test_gph`) and Robinson local Whittle (`test_local_whittle`) estimators.[^src-arima][^manual-arfima]

Every concrete subtype implements the full `StatsAPI` regression contract (`coef`, `stderror`, `vcov`, `confint`, `residuals`, `fitted`, `predict`, `loglikelihood`, `aic`, `bic`, `nobs`, `dof`, `dof_residual`, `r2`), order queries (`ar_order`, `ma_order`, `diff_order`), `report`, `refs`, `plot_result`, and `forecast(model, h; conf_level=DEFAULT_CI_MACRO)` (plus `trunc_lag=model.trunc_lag` for `ARFIMAModel`) returning `ARIMAForecast`; `GPHResult` and `LocalWhittleResult` also dispatch to `plot_result(; conf_level=DEFAULT_CI_MACRO, title="", save_path=nothing)`, and `ARIMAOrderSelection` implements `Tables.jl`.[^src-arima][^manual-arima] Caveats: ARIMA and SARIMA prediction-interval variances expand the full non-differenced operator `phi(L) Phi(L^s) (1 - L)^d (1 - L^s)^D` so intervals widen appropriately with integration order, and exact ARFIMA `:mle` scales as `O(T^2)` via Durbin-Levinson recursion (prefer `method=:css` on very long samples).[^src-arima] SARIMA likelihoods (`_sarima_negloglik`) and fractional weights (`_frac_diff_weights`) are `ForwardDiff.Dual`-safe, discrete Lyapunov initialization scales tolerances with machine precision (`_dlyap` `eff_tol = max(T(tol), T(100) * eps(T))`, ARMA check `max(V(1e-9), V(1000) * eps(V))`), and CSS optimization relaxes gradient tolerance to `max(min(tol, T(1e-10)), sqrt(eps(T)))` for non-`Float64` inputs such as `Float32`.[^src-arima] For `ARFIMAModel`, the logit map clamps unconstrained `xi` to `[-12, 12]` so `d` stays strictly interior in `(-0.5, 0.5)`, `_arfima_autocov` validates `trunc >= 1` and sums all `L = trunc` terms without a `maxlag + 50` cap, and boundary fits (`abs(d) >= 0.5 - max(1e-5, 100 * eps(T))`) return `NaN` for `d_se` and row/column 2 of `vcov`; across AR/MA/ARMA/ARIMA/SARIMA/ARFIMA models, `stderror` returns `NaN` (not `0`) for non-finite or non-positive covariance diagonals (strictly `< 0` for OLS `ARModel`).[^src-arima] Point forecasts integrate directly with [Forecast Accuracy, Predictive Ability Tests, and Combination](forecast-evaluation.md).[^manual-arima]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [AbstractARIMAModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/types.jl) | `abstract type AbstractARIMAModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Abstract supertype for `ARModel`, `MAModel`, `ARMAModel`, `ARIMAModel`, `SARIMAModel`, and `ARFIMAModel` |
| [ARModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/types.jl) | `ARModel{T<:AbstractFloat} <: AbstractARIMAModel{T}` (`y`, `p`, `c`, `phi`, `sigma2`, `residuals`, `fitted`, `loglik`, `aic`, `bic`, `method`, `converged`, `iterations`, `dates`) | Fitted `AR(p)` model container |
| [MAModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/types.jl) | `MAModel{T<:AbstractFloat} <: AbstractARIMAModel{T}` (`y`, `q`, `c`, `theta`, `sigma2`, `residuals`, `fitted`, `loglik`, `aic`, `bic`, `method`, `converged`, `iterations`, `dates`) | Fitted `MA(q)` model container |
| [ARMAModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/types.jl) | `ARMAModel{T<:AbstractFloat} <: AbstractARIMAModel{T}` (`y`, `p`, `q`, `c`, `phi`, `theta`, `sigma2`, `residuals`, `fitted`, `loglik`, `aic`, `bic`, `method`, `converged`, `iterations`, `dates`) | Fitted stationary `ARMA(p, q)` model container |
| [ARIMAModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/types.jl) | `ARIMAModel{T<:AbstractFloat} <: AbstractARIMAModel{T}` (`y`, `y_diff`, `p`, `d`, `q`, `c`, `phi`, `theta`, `sigma2`, `residuals`, `fitted`, `loglik`, `aic`, `bic`, `method`, `converged`, `iterations`, `dates`) | Fitted integrated `ARIMA(p, d, q)` model container |
| [SARIMAModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/types.jl) | `SARIMAModel{T<:AbstractFloat} <: AbstractARIMAModel{T}` (`y`, `y_diff`, `p`, `d`, `q`, `P`, `D`, `Q`, `s`, `c`, `phi`, `theta`, `Phi`, `Theta`, `phi_expanded`, `theta_expanded`, `sigma2`, `residuals`, `fitted`, `loglik`, `aic`, `bic`, `method`, `converged`, `iterations`, `dates`) | Fitted multiplicative seasonal `SARIMA(p,d,q)(P,D,Q)_s` model container |
| [ARFIMAModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/types.jl) | `ARFIMAModel{T<:AbstractFloat} <: AbstractARIMAModel{T}` (`y`, `p`, `d`, `q`, `c`, `phi`, `theta`, `sigma2`, `d_se`, `residuals`, `fitted`, `loglik`, `aic`, `bic`, `method`, `converged`, `iterations`, `dates`, `trunc_lag`) | Fitted fractionally integrated `ARFIMA(p, d, q)` model with `d in (-0.5, 0.5)` |
| [ARIMAForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/types.jl) | `ARIMAForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` (`forecast`, `ci_lower`, `ci_upper`, `se`, `horizon`, `conf_level`, `dates`) | Multi-step forecast result with analytical `psi`-weight standard errors and intervals |
| [ARIMAOrderSelection](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/types.jl) | `ARIMAOrderSelection{T<:AbstractFloat, M<:AbstractARIMAModel}` (`best_p_aic`, `best_q_aic`, `best_p_bic`, `best_q_bic`, `aic_matrix`, `bic_matrix`, `best_model_aic`, `best_model_bic`, `criterion`, `best_p`, `best_q`, `best_model`, `aicc_matrix`) | Grid-search order-selection table and fitted winning models |
| [GPHResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/types.jl) | `GPHResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` (`d`, `se`, `tstat`, `pval`, `m`, `n`, `trim`) | Geweke-Porter-Hudak (1983) log-periodogram long-memory estimate and `H_0: d = 0` test |
| [LocalWhittleResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/types.jl) | `LocalWhittleResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` (`d`, `se`, `tstat`, `pval`, `m`, `n`, `objective`) | Robinson (1995) semiparametric local Whittle long-memory estimate and `H_0: d = 0` test |
| [estimate_ar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/estimation.jl) | `estimate_ar(y, p; method=:ols, include_intercept=true, max_iter=500, dates=nothing) -> ARModel` | Estimate an `AR(p)` model via `:ols` or exact Kalman `:mle` |
| [estimate_ma](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/estimation.jl) | `estimate_ma(y, q; method=:css_mle, include_intercept=true, max_iter=500, dates=nothing) -> MAModel` | Estimate an `MA(q)` model via `:css`, `:mle`, or `:css_mle` |
| [estimate_arma](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/estimation.jl) | `estimate_arma(y, p, q; method=:css_mle, include_intercept=true, max_iter=500, dates=nothing) -> ARMAModel` | Estimate a stationary, invertible `ARMA(p, q)` model |
| [estimate_arima](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/estimation.jl) | `estimate_arima(y, p, d, q; method=:css_mle, include_intercept=true, max_iter=500, dates=nothing) -> ARIMAModel` | Estimate an integrated `ARIMA(p, d, q)` model on `(1 - L)^d y_t` |
| [estimate_sarima](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/sarima.jl) | `estimate_sarima(y, p, d, q, P, D, Q, s; method=:css_mle, include_intercept=true, max_iter=500, dates=nothing) -> SARIMAModel` | Estimate a multiplicative seasonal `SARIMA(p,d,q)(P,D,Q)_s` model |
| [estimate_arfima](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/arfima.jl) | `estimate_arfima(y, p, q; method=:css, d0=nothing, trunc_lag=200, max_iter=500, dates=nothing) -> ARFIMAModel` | Jointly estimate fractional integration `d in (-0.5, 0.5)` and `ARMA(p, q)` dynamics |
| [select_arima_order](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/selection.jl) | `select_arima_order(y, max_p, max_q; criterion=:bic, d=0, method=:css_mle, include_intercept=true) -> ARIMAOrderSelection` | Grid-search `(p, q)` over `0:max_p` and `0:max_q` under `:aic`, `:aicc`, or `:bic` |
| [auto_arima](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/selection.jl) | `auto_arima(y; max_p=5, max_q=5, max_d=2, criterion=:bic, method=:css_mle, include_intercept=true, stepwise=true) -> AbstractARIMAModel` | Automatic ADF differencing and Hyndman-Khandakar stepwise (or grid) ARIMA selection |
| [auto_sarima](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/sarima.jl) | `auto_sarima(y, s; d=nothing, D=nothing, max_p=2, max_q=2, max_P=1, max_Q=1, criterion=:aic, method=:css_mle, include_intercept=true, dates=nothing) -> SARIMAModel` | Automatic HEGY/KPSS differencing and common-window seasonal ARIMA selection |
| [ic_table](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/selection.jl) | `ic_table(result::ARIMAOrderSelection; criterion=result.criterion) -> String` | Format the `(p, q)` AIC, AICc, or BIC matrix as a plain-text grid |
| [ar_order](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/types.jl) | `ar_order(m::AbstractARIMAModel) -> Int` | Return the non-seasonal autoregressive order `p` (`0` for `MAModel`) |
| [ma_order](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/types.jl) | `ma_order(m::AbstractARIMAModel) -> Int` | Return the non-seasonal moving-average order `q` (`0` for `ARModel`) |
| [diff_order](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/types.jl) | `diff_order(m::AbstractARIMAModel) -> Real` | Return integration order `d` (`Int` for ARIMA/SARIMA; fractional `T` for `ARFIMAModel`) |
| [test_gph](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/arfima.jl) | `test_gph(y; m=:default, trim=0) -> GPHResult` | Geweke-Porter-Hudak log-periodogram estimator of `d` over `m = floor(Int, sqrt(n))` low frequencies |
| [test_local_whittle](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/arima/arfima.jl) | `test_local_whittle(y; m=:default, max_iter=1000) -> LocalWhittleResult` | Robinson (1995) semiparametric local Whittle estimator and z-test of `d` |

# Examples

```julia
using MacroEconometricModels

qd = load_example(:fred_qd)
y_inf = 100.0 .* diff(log.(filter(isfinite, qd[:, "CPIAUCSL"])))

# Automatic BIC order selection and 8-quarter-ahead forecasting
m_auto = auto_arima(y_inf; max_p=4, max_q=3, max_d=1, criterion=:bic)
fc_inf = forecast(m_auto, 8; conf_level=0.68)
report(m_auto)
report(fc_inf)

# Semiparametric long-memory check and ARFIMA(1, d, 0) fit on annual Nile river flow
y_nile = vec(to_matrix(load_example(:nile)))
report(test_local_whittle(y_nile))
m_arf  = estimate_arfima(y_nile, 1, 0; method=:mle)
report(m_arf)
```

# See also

* [Autocorrelation and Spectral Analysis](spectral.md) - provides `acf_pacf` and spectral density estimators for ARIMA identification.
* [X-13ARIMA-SEATS Seasonal Adjustment](x13.md) - couples seasonal regARIMA pre-adjustment with SEATS and X-11 signal extraction.
* [Linear-Gaussian State-Space and Unobserved Components Models](statespace.md) - generalizes Kalman prediction-error likelihood estimation to custom unobserved-components systems.
* [ARCH, GARCH, Long-Memory, and GARCH-MIDAS Volatility Models](garch.md) - shares fractional differencing weights with `FIGARCHModel` and `FIEGARCHModel`.
* [Forecast Accuracy, Predictive Ability Tests, and Combination](forecast-evaluation.md) - compares multi-step `ARIMAForecast` projections via `forecast_evaluate` and `test_diebold_mariano`.

[^src-arima]: MacroEconometricModels.jl src/timeseries/arima source
[^manual-arima]: ARIMA Models manual
[^manual-sarima]: Seasonal ARIMA Models manual
[^manual-arfima]: Fractional Integration Models manual
[^api-timeseries]: Univariate Time Series API reference
