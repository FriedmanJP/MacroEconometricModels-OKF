---
type: Feature
title: "MIDAS and Single-Equation Cointegrating Regressions"
description: "Estimate mixed-data sampling regressions linking low-frequency targets to high-frequency indicators alongside single-equation FMOLS, CCR, and DOLS cointegrating regressions."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/midas
tags: [time-series, midas, u-midas, cointegrating-regression, fmols, ccr, dols]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:01:01Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:23:03Z" }
sources:
  - id: src-midas
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/midas
    title: "MacroEconometricModels.jl src/timeseries/midas source"
  - id: src-cointreg
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/cointreg
    title: "MacroEconometricModels.jl src/timeseries/cointreg source"
  - id: manual-midas
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/midas.md
    title: "MIDAS Regression manual"
  - id: manual-cointreg
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/cointegrating_regression.md
    title: "Single-Equation Cointegrating Regression manual"
  - id: api-timeseries
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/timeseries.md
    title: "Univariate Time Series API reference"
---

This concept pairs two specialized single-equation time-series regression frameworks: mixed-data sampling (`src/timeseries/midas/`) for linking low-frequency targets to high-frequency indicators, and single-equation cointegrating regression (`src/timeseries/cointreg/`) for asymptotically efficient inference on `I(1)` equilibrium relationships.[^src-midas][^src-cointreg][^api-timeseries] `estimate_midas` regresses a direct `h`-step-ahead low-frequency outcome `y_{t+h-1}` (`h=1` for nowcasting) on `K` high-frequency lags observed at frequency ratio `m`, optionally augmented with `p_ar` autoregressive lags of `y` (ADL-MIDAS).[^src-midas][^manual-midas] Four normalized parametric weight schemes—exponential Almon (`:expalmon`), 2-parameter Beta (`:beta2`, `K >= 2`), 3-parameter Beta with non-negative floor (`:beta3`, `K >= 2`, evaluated in shifted log-space and normalized to sum to `1` before adding `max(theta[3], 0)`, with matching analytical Jacobian avoiding large-`(a, b)` underflow `NaN`s and `theta[3]` scale collapse), and radially normalized polynomial Almon (`:almon` of degree `poly_degree`)—are estimated via multi-start L-BFGS on the OLS-concentrated profile SSR with spectral Gauss-Newton covariances, while `:umidas` fits Foroni-Marcellino-Schumacher unrestricted MIDAS by closed-form OLS.[^src-midas][^manual-midas] `midas_weights` extracts or evaluates lag weight curves directly, and `forecast(mm, X_new; y_lags=nothing, conf_level=DEFAULT_CI_MACRO)` returns `MIDASForecast` (with `default_ci_level(fc) == Float64(fc.conf_level)`) intervals combining residual variance with parameter-gradient uncertainty.[^src-midas]

For nonstationary `I(1)` levels regressions `y_t = D_t' delta + x_t' beta + u_t` (`trend in (:none, :const, :linear)`), `estimate_cointreg` eliminates second-order endogeneity bias and serial-correlation nuisance parameters so Wald and `t`-tests follow standard mixed-normal asymptotics.[^src-cointreg][^manual-cointreg] Three estimators share `CointRegModel`: Phillips-Hansen Fully-Modified OLS (`method=:fmols`), Park Canonical Cointegrating Regression (`method=:ccr`), and Saikkonen / Stock-Watson Dynamic OLS (`method=:dols`, augmenting the regression with `leads` and `lags` of `Delta x_t` selected automatically via `:aic` or `:bic` when `:auto`, with long-run-variance `:lrv` or `:robust` standard errors—Newey-West HAC when rounded bandwidth `> 0`, White HC0 when `<= 0`).[^src-cointreg][^manual-cointreg] Two-sided (`Omega`), one-sided (`Lambda`), and contemporaneous (`Sigma`) long-run covariances of `(u_t, Delta x_t)` reuse the HAC kernels (`:bartlett`, `:parzen`, `:qs` / `:quadratic_spectral`, `:tukey_hanning`, with `:andrews`, `:nw94`, or fixed real truncation lag `bandwidth`) in [Kalman, Optimization, and HAC Numerical Kernels](../infrastructure/numerical-kernels.md).[^src-cointreg]

Both `MIDASModel` and `CointRegModel` subtype `StatsAPI.RegressionModel`, accept [Typed Data Containers](../data/containers.md) `TimeSeriesData`, and dispatch to `report` and `plot_result`.[^src-midas][^src-cointreg] `StatsAPI.coefnames(m::MIDASModel)` returns `copy(m.varnames)` directly when aligned with `[beta; theta]`, and tidy reporting tables now emit the full `[beta; theta]` parameter vector with `StatsAPI.dof_residual(m)` on `MIDASModel` and `t`-distribution inference with `dof_residual(m)` on `CointRegModel` (matching `StatsAPI.confint`), while `StatsAPI.dof(r::ParkAddedResult)` returns `r.q_add`.[^src-midas][^src-cointreg] Caveats: `estimate_midas` anchors the final low-frequency observation to the final observation of `X_hf` while `forecast(::MIDASModel, X_new)` expects `X_new` ordered **most-recent-first** (`length(X_new) >= K`), and `estimate_cointreg` assumes `x_t` is `I(1)` without mutual cointegration among the regressors themselves (use [ARDL and Nonlinear ARDL Models](ardl.md) for mixed `I(0)`/`I(1)` regressors, or [Panel Regression Estimators](../regression/panel.md) `estimate_panel_cointreg` for panel FMOLS/DOLS).[^src-midas][^src-cointreg]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [MIDASModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/midas/types.jl) | `MIDASModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` (`y`, `Xlags`, `Wlin`, `theta`, `beta`, `vcov_mat`, `weights_kind`, `m`, `K`, `p_ar`, `poly_degree`, `h`, `w`, `fitted`, `residuals`, `ssr`, `sigma2`, `r2`, `adj_r2`, `loglik`, `aic`, `bic`, `varnames`, `converged`, `dates`) | Fitted restricted MIDAS, ADL-MIDAS, or unrestricted U-MIDAS regression container |
| [MIDASForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/midas/types.jl) | `MIDASForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` (`forecast`, `ci_lower`, `ci_upper`, `se`, `horizon`, `conf_level`, `dates`) | Direct `h`-step MIDAS forecast container with Gauss-Newton NLS prediction interval |
| [estimate_midas](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/midas/estimation.jl) | `estimate_midas(y_lf, X_hf; m::Int, K::Int, weights=:expalmon, p_ar=0, poly_degree=2, h=1, max_iter=500, dates=nothing) -> MIDASModel{T}` | Estimate a mixed-data sampling regression under `:expalmon`, `:beta2`, `:beta3`, `:almon`, or `:umidas` |
| [midas_weights](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/midas/types.jl) | `midas_weights(m::MIDASModel) -> Vector` or `midas_weights(theta::AbstractVector, K::Int; kind=:expalmon) -> Vector` | Extract fitted MIDAS lag weights or evaluate a length-`K` normalized weight polynomial at `theta` |
| [CointRegModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/cointreg/types.jl) | `CointRegModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` (`y`, `X`, `method`, `trend`, `kernel`, `bandwidth`, `coef`, `vcov`, `residuals`, `fitted`, `varnames`, `nobs`, `leads`, `lags`, `Omega`, `Lambda`, `Sigma`, `omega_uv`, `d`, `k`) | Single-equation FMOLS, CCR, or DOLS cointegrating regression container with long-run covariance blocks |
| [estimate_cointreg](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/cointreg/fmols.jl) | `estimate_cointreg(y, X; method=:fmols, trend=:const, kernel=:bartlett, bandwidth=:andrews, leads=:auto, lags=:auto, ic=:aic, dols_se=:lrv) -> CointRegModel{T}` | Estimate a single cointegrating vector via `:fmols`, `:ccr`, or `:dols` |

# Examples

```julia
using MacroEconometricModels

# Monthly-to-quarterly MIDAS nowcast (m=3, K=6) of US real GDP growth from industrial production
qd_pre = load_example(:fred_qd)[1:244, :]
md_pre = load_example(:fred_md)[3:732, :]
y_gdp  = 100.0 .* diff(log.(qd_pre[:, "GDPC1"]))
x_ip   = 100.0 .* diff(log.(md_pre[:, "INDPRO"]))

mm = estimate_midas(y_gdp, x_ip; m=3, K=6, weights=:expalmon, p_ar=1)
fc = forecast(mm, reverse(x_ip[(end - 5):end]))   # X_new ordered most-recent-first
report(mm)
report(fc)

# Single-equation FMOLS and DOLS cointegrating regressions on Danish money demand
dk = load_example(:denmark)
m_fmols = estimate_cointreg(dk[:, "LRM"], to_matrix(dk[:, ["LRY", "IBO", "IDE"]]);
                            method=:fmols, trend=:const, kernel=:bartlett, bandwidth=:andrews)
m_dols  = estimate_cointreg(dk[:, "LRM"], to_matrix(dk[:, ["LRY", "IBO", "IDE"]]);
                            method=:dols, leads=:auto, lags=:auto, ic=:bic)
report(m_fmols)
report(m_dols)
```

# See also

* [ARCH, GARCH, Long-Memory, and GARCH-MIDAS Volatility Models](garch.md) - reuses Beta MIDAS lag weights inside `estimate_garch_midas` for low-frequency variance trends.
* [FAVAR and Mixed-Frequency Nowcasting](../multivariate/favar-nowcast.md) - provides multivariate mixed-frequency state-space nowcasting (`NowcastDFM`, `NowcastBVAR`, `NowcastBridge`).
* [ARDL and Nonlinear ARDL Models](ardl.md) - estimates single-equation long-run multipliers and bounds tests accommodating mixed `I(0)`/`I(1)` regressors.
* [Panel Regression Estimators](../regression/panel.md) - aggregates unit-level `estimate_cointreg` fits into group-mean and pooled panel FMOLS/DOLS (`estimate_panel_cointreg`).
* [Cointegration Tests](../teststat/cointegration.md) - tests single-equation and system cointegration hypotheses prior to FMOLS/CCR/DOLS estimation.

[^src-midas]: MacroEconometricModels.jl src/timeseries/midas source
[^src-cointreg]: MacroEconometricModels.jl src/timeseries/cointreg source
[^manual-midas]: MIDAS Regression manual
[^manual-cointreg]: Single-Equation Cointegrating Regression manual
[^api-timeseries]: Univariate Time Series API reference
