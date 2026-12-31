---
type: Feature
title: "Markov-Switching, Threshold, and Smooth-Transition Models"
description: "Estimate discrete Markov-switching regressions and Hamilton MS-AR models, two-regime threshold and SETAR regressions, and logistic or exponential STAR models with linearity tests and simulation forecasting."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/nonlinear
tags: [time-series, regime-switching, markov-switching, threshold, setar, star, nonlinearity]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:01:01Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:23:03Z" }
sources:
  - id: src-nonlinear
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/nonlinear
    title: "MacroEconometricModels.jl src/timeseries/nonlinear source"
  - id: manual-ms
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/markov_switching.md
    title: "Markov-Switching Autoregression manual"
  - id: manual-tar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/threshold_ar.md
    title: "Threshold Autoregression manual"
  - id: manual-star
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/smooth_transition_ar.md
    title: "Smooth-Transition Autoregression manual"
  - id: api-timeseries
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/timeseries.md
    title: "Univariate Time Series API reference"
---

The nonlinear regime-switching module captures discrete latent state shifts, observable threshold splits, and smooth state transitions under `AbstractNonlinearTSModel`.[^src-nonlinear][^api-timeseries] For unobserved Markovian regimes `s_t in {1, ..., K}`, `estimate_ms` fits `K`-state switching regressions `y_t = x_t' beta_{s_t} + varepsilon_t` via max-shifted log-sum-exp softmax transition maps (preventing `exp` overflow), log-sum-exp-stabilized Hamilton forward filtering, Kim backward smoothing, Baum-Welch EM, and forward-AD L-BFGS maximum-likelihood polishing, while `estimate_ms_ar` fits Hamilton's (1989) mean-switching `MS-AR(p)` model `(y_t - mu_{s_t}) = sum_j phi_j (y_{t-j} - mu_{s_{t-j}}) + varepsilon_t` over the exact `K^{p+1}` expanded regime-path state space.[^src-nonlinear][^manual-ms] Regimes are ordered deterministically by increasing average fitted mean (`:regression`) or regime mean `mu` (`:ms_ar`) to eliminate label-switching ambiguity across runs.[^src-nonlinear]

When regime transitions are driven by an observable threshold variable `q_t`, `estimate_threshold` and self-exciting `estimate_setar` (`q_t = y_{t-d}`, supporting automatic delay search `d=:auto` and retaining the full `max(p, maximum(delays))` trailing observations in `y_history` so both forecasting and `Base.show` adjusted sample spans reflect all dropped lags) minimize concentrated split-sample SSR across trimmed order statistics in `O(n log n + n k^2 + G k^3)` prefix/suffix Gram passes.[^src-nonlinear][^manual-tar] Threshold confidence intervals invert Hansen's (2000) likelihood-ratio statistic `LR(gamma) = n * (S(gamma) - S(gamma_hat)) / S(gamma_hat)` against the critical value `c(alpha) = -2 ln(1 - sqrt(alpha))` (with optional Gaussian-kernel heteroskedasticity scaling `eta_hat^2` when `het=true`), while `test_hansen_linearity` resolves the Davies unidentified-nuisance-parameter problem via a multi-threaded fixed-regressor bootstrap for `sup_lm` and `sup_wald`.[^src-nonlinear] When transitions occur gradually, `estimate_star` fits `1 / sigma_s`-scaled (`:lstr1`) or `1 / sigma_s^2`-scaled (`:lstr2`, `:estr`) logistic and exponential smooth-transition autoregressions (using overflow- and `ForwardDiff.Dual`-safe branching logistic evaluation `_safe_logistic` for `:lstr1`/`:lstr2` so large `|z|` avoids `0 * Inf = NaN` partials) from a concentrated 2-D `(gamma, c)` grid refined by L-BFGS, selecting between `:estr` and `:lstr1` automatically (`type=:auto`) via Terasvirta's sequential `F`-tests alongside `test_star_linearity` (Luukkonen-Saikkonen-Terasvirta `LM3`).[^src-nonlinear][^manual-star]

All fitted models accept [Typed Data Containers](../data/containers.md) `TimeSeriesData`, implement `StatsAPI` (`coef`, `vcov`, `stderror`, `confint`, `coefnames`, `residuals`, `fitted`, `loglikelihood`, `aic`, `bic`, `nobs`, `dof`; `predict(; probs=:smoothed | :filtered)` is defined on `MSModel` only), and dispatch to `report` (with tidy `MSModel` tables distinguishing `:ms_ar` regime means `mu` and common `ar$l` rows at `regime = 0` from `:regression` regime-specific `coefs`), `plot_result` (including `MSForecast` with `view in (:forecast, :regimes, :both)`, `HansenLinearityTest`, and `STARLinearityTest`), and `forecast`.[^src-nonlinear][^manual-ms] Caveats: `forecast(m::MSModel, h)` applies to `:ms_ar` models (computing the exact analytic conditional mean plus simulated Gaussian-mixture bands in `MSForecast`, carrying `default_ci_level(fc) == Float64(fc.conf_level)`) whereas `:regression` models require `forecast(m::MSModel, X_new)`; similarly, `forecast` on `ThresholdModel` (`ThresholdForecast`) and `STARModel` (`STARForecast`) requires self-exciting specifications (`is_setar == true` or `s_t = y_{t-d}`), both exposing `default_ci_level(fc) == Float64(fc.conf_level)`.[^src-nonlinear] Multivariate state-dependent impulse responses are available in [Local Projections](../multivariate/local-projections.md), and unknown calendar-date breaks are tested in [Structural-Break Tests](../teststat/structural-breaks.md).

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [MSModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/nonlinear/types.jl) | `MSModel{T<:AbstractFloat} <: AbstractNonlinearTSModel` (`model_type`, `y`, `X`, `k_regimes`, `p`, `mu`, `coefs`, `se_coefs`, `ar`, `se_ar`, `sigma2`, `se_sigma2`, `P`, `ergodic`, `expected_durations`, `filtered_prob`, `smoothed_prob`, `residuals`, `loglik`, `aic`, `bic`, `n`, `n_params`, `switching_var`, `...`) | Fitted Markov-switching regression (`:regression`) or Hamilton mean-switching AR (`:ms_ar`) container |
| [MSForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/nonlinear/types.jl) | `MSForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` (`forecast`, `ci_lower`, `ci_upper`, `se`, `regime_prob`, `horizon`, `conf_level`, `reps`, `dates`, `manifest`) | Exact conditional-mean Markov-switching forecast with propagated `regime_prob` and mixture bands (plotted via `plot_result(; view=:forecast | :regimes | :both, ...)`) |
| [ThresholdModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/nonlinear/types.jl) | `ThresholdModel{T<:AbstractFloat} <: AbstractNonlinearTSModel` (`y`, `X`, `q`, `gamma`, `gamma_ci`, `gamma_ci_level`, `beta1`, `beta2`, `se1`, `se2`, `regime`, `ssr1`, `ssr2`, `ssr`, `sigma2`, `residuals`, `n`, `k`, `n1`, `n2`, `p`, `d`, `is_setar`, `aic`, `bic`, `...`, `linearity`, `dates`, `y_history`, `manifest`) | Two-regime threshold regression or SETAR model with Hansen (2000) LR-inversion threshold CI |
| [ThresholdForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/nonlinear/types.jl) | `ThresholdForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` (`forecast`, `ci_lower`, `ci_upper`, `se`, `horizon`, `conf_level`, `reps`, `dates`, `manifest`) | Within-regime residual-bootstrap forecast container for SETAR `ThresholdModel` |
| [HansenLinearityTest](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/nonlinear/types.jl) | `HansenLinearityTest{T<:AbstractFloat} <: StatsAPI.HypothesisTest` (`sup_lm`, `sup_wald`, `pvalue_lm`, `pvalue_wald`, `gamma_sup`, `reps`, `trim`, `n_grid`, `manifest`) | Hansen (1996) fixed-regressor bootstrap `sup-LM` and `sup-Wald` threshold linearity test result (supports `plot_result(; alpha=0.05, ...)`) |
| [STARModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/nonlinear/types.jl) | `STARModel{T<:AbstractFloat} <: AbstractNonlinearTSModel` (`y`, `z`, `s`, `phi1`, `phi2`, `se_phi1`, `se_phi2`, `gamma`, `c`, `se_gamma`, `se_c`, `G`, `trans_type`, `residuals`, `ssr`, `sigma2`, `n`, `p`, `d`, `k`, `sigma_s`, `aic`, `bic`, `...`, `lm3_stat`, `lm3_pvalue`, `sel_pvalues`, `converged`, `...`) | Fitted `:lstr1`, `:lstr2`, or `:estr` smooth-transition autoregression container |
| [STARForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/nonlinear/types.jl) | `STARForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` (`forecast`, `ci_lower`, `ci_upper`, `se`, `horizon`, `conf_level`, `reps`, `dates`, `manifest`) | Multi-step residual-bootstrap forecast container for self-exciting `STARModel` |
| [STARLinearityTest](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/nonlinear/types.jl) | `STARLinearityTest{T<:AbstractFloat} <: StatsAPI.HypothesisTest` (`stat`, `pvalue`, `fstat`, `fpvalue`, `df`) | Luukkonen-Saikkonen-Terasvirta (1988) third-order Taylor `LM3` linearity test result (supports `plot_result(; alpha=0.05, ...)`) |
| [test_hansen_linearity](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/nonlinear/threshold.jl) | `test_hansen_linearity(y, X, q; trim=0.15, n_boot=1000, seed=nothing, rng=Random.default_rng()) -> HansenLinearityTest` | Test `H_0: beta_1 = beta_2` against a two-regime threshold alternative via fixed-regressor bootstrap |
| [test_star_linearity](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/nonlinear/star.jl) | `test_star_linearity(y, p; s=nothing, d=1) -> STARLinearityTest` | Test linear `AR(p)` against smooth-transition `STAR(p)` via cubic auxiliary `chi^2` and `F` statistics |
| [estimate_ms](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/nonlinear/markov_switching.jl) | `estimate_ms(y, X; k_regimes=2, switching_variance=true, max_iter=1000, tol=nothing, xnames=nothing, dates=nothing) -> MSModel` (also `estimate_ms(y; kwargs...)`) | Estimate a `K`-regime Markov-switching regression by Baum-Welch EM + L-BFGS MLE polish |
| [estimate_ms_ar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/nonlinear/markov_switching.jl) | `estimate_ms_ar(y, p; k_regimes=2, switching_variance=true, max_iter=1000, tol=nothing, yname="y", dates=nothing) -> MSModel` | Estimate Hamilton's (1989) mean-switching `MS-AR(p)` over the `K^{p+1}` regime-path space |
| [estimate_threshold](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/nonlinear/threshold.jl) | `estimate_threshold(y, X, q; trim=0.15, linearity=true, n_boot=1000, conf_level=DEFAULT_CI_MACRO, het=false, rng=Random.default_rng(), seed=nothing, xnames=nothing, qname="q", ...) -> ThresholdModel` | Estimate a two-regime threshold regression by conditional least squares |
| [estimate_setar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/nonlinear/threshold.jl) | `estimate_setar(y, p; d=1, trim=0.15, linearity=true, n_boot=1000, conf_level=DEFAULT_CI_MACRO, het=false, seed=nothing, rng=Random.default_rng(), dates=nothing) -> ThresholdModel` | Estimate a self-exciting `SETAR(2; p, p)` model with fixed, range, or `:auto` delay `d` |
| [estimate_star](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/nonlinear/star.jl) | `estimate_star(y, p; s=nothing, d=1, type=:auto, n_gamma=15, n_c=15, max_iter=1000, dates=nothing) -> STARModel` | Estimate a two-regime `:lstr1`, `:lstr2`, `:estr`, or Terasvirta `:auto`-selected `STAR(p)` model |

# Examples

```julia
using MacroEconometricModels

# Hamilton (1989) homoskedastic 2-regime MS-AR(4) on postwar US real GNP growth
gnp = load_example(:gnp_hamilton)
m_ms = estimate_ms_ar(gnp, 4; switching_variance=false, max_iter=500)
report(m_ms)
fc_ms = forecast(m_ms, 8; n_sim=500, seed=31)
report(fc_ms)

# Self-exciting SETAR(2; 2, 2) with automatic delay selection and STAR(2) comparison
y_gnp = vec(to_matrix(gnp))
m_setar = estimate_setar(y_gnp, 2; d=:auto, n_boot=500, seed=42)
m_star  = estimate_star(y_gnp, 2; d=1, type=:auto)
report(m_setar)
report(m_star)
```

# See also

* [ARIMA, SARIMA, and ARFIMA Models](arima.md) - provides the linear `AR(p)` baseline nested inside `MS-AR`, `SETAR`, and `STAR` specifications.
* [Structural-Break Tests](../teststat/structural-breaks.md) - tests and dates permanent calendar-time parameter breaks (Andrews, Bai-Perron, Chow, CUSUM).
* [Local Projections](../multivariate/local-projections.md) - estimates state-dependent smooth-transition impulse responses in multivariate systems.
* [Typed Data Containers](../data/containers.md) - provides `TimeSeriesData` dispatch and calendar-date propagation across `estimate_ms`, `estimate_setar`, and `estimate_star`.
* [Benchmark Datasets and Synthetic DGPs](../data/datasets-dgp.md) - bundles Hamilton's `:gnp_hamilton` dataset and nonlinear synthetic DGP generators.

[^src-nonlinear]: MacroEconometricModels.jl src/timeseries/nonlinear source
[^manual-ms]: Markov-Switching Autoregression manual
[^manual-tar]: Threshold Autoregression manual
[^manual-star]: Smooth-Transition Autoregression manual
[^api-timeseries]: Univariate Time Series API reference
