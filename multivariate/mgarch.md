---
type: Feature
title: "Multivariate GARCH"
description: "Bollerslev Constant Conditional Correlation (CCC), Engle and Aielli Dynamic Conditional Correlation (DCC/cDCC), and Engle-Kroner scalar or diagonal BEKK conditional covariance models and multi-step forecasts."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/volatility/mgarch
tags: [mgarch, ccc-garch, dcc-garch, cdcc, bekk, conditional-covariance, volatility]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:01:04Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:23:46Z" }
sources:
  - id: src-mgarch
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/volatility/mgarch
    title: "MacroEconometricModels.jl src/timeseries/volatility/mgarch source"
  - id: manual-dcc
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/dcc_garch.md
    title: "Conditional Correlation GARCH manual"
  - id: manual-bekk
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/bekk_garch.md
    title: "BEKK Covariance GARCH manual"
  - id: api-timeseries
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/timeseries.md
    title: "Univariate Time Series API reference"
---

Multivariate Generalized Autoregressive Conditional Heteroskedasticity (MGARCH) models estimate time-varying $n \times n$ conditional covariance matrices $H_t = \mathbb{E}_{t-1}[\varepsilon_t \varepsilon_t']$ across financial return or macroeconomic volatility panels while guaranteeing symmetric positive definiteness at every date $t$.[^src-mgarch][^manual-dcc] Implemented in `src/timeseries/volatility/mgarch` and unified under `AbstractMGARCHModel` and `MGARCHModel`, two estimation families are supported: two-stage correlation-decomposed estimators (`estimate_ccc` and `estimate_dcc`) that fit univariate `GARCH(p, q)` margins from [univariate GARCH](../timeseries/garch.md) before modeling conditional correlations $R_t$, and one-step variance-targeted `BEKK(1, 1)` estimators (`estimate_bekk`) that model $H_t$ directly as a quadratic covariance recursion.[^manual-dcc][^manual-bekk]

In `estimate_dcc`, `correction=:none` fits Engle's (2002) standard Dynamic Conditional Correlation recursion, while `correction=:aielli` fits Aielli's (2013) consistency-corrected `cDCC` recursion ($q_t^* = \operatorname{diag}(Q_t)^{1/2} z_t$) so correlation targeting is unbiased; Bollerslev's Constant Conditional Correlation (`estimate_ccc`) nests at $a = b = 0$.[^manual-dcc] In `estimate_bekk`, `kind=:scalar` estimates common news and persistence scalars $(a, b)$ across any dimension $n$, while `kind=:diagonal` estimates series-specific diagonal matrices $(A, B)$ with $2n$ parameters whose variance-targeted intercept $\tilde{C} = \bar{\Sigma} \odot (\mathbf{1}\mathbf{1}' - a a' - b b')$ is **not** automatically PSD for heterogeneous $(a, b)$; estimation rejects non-PSD intercepts via Cholesky check (with PSD projection fallback $C C'$ following Pedersen & Rahbek 2014).[^manual-bekk]

All estimators accept raw numeric matrices or multi-column `TimeSeriesData` (rejecting constant or zero/non-finite variance columns with `ArgumentError` via `_mgarch_validate`), compute second-stage Bollerslev-Wooldridge QML sandwich standard errors (`stderror`, empty for CCC where margin SEs live on `m.margins[i]`, preserving PSD boundary zeros and returning `NaN` for negative/non-finite variances, alongside `confint`, `coef`, `loglikelihood`, `aic`, `bic`, `nobs`, and `dof`), expose conditional trajectory accessors (`covariances`, `correlations`, `variances`), and dispatch to multi-step `forecast` (`MGARCHForecast`: analytic per-margin variances with fixed `R` for CCC, Engle-Sheppard linear correlation approximation for DCC/cDCC, and deterministic recursion for BEKK) and `StatsAPI.predict(m, h)` (returning `forecast(m, h).covariance`), `report`, and `plot_result` (`MGARCHModel`: `view=:correlations` or `:covariance_heatmap`; `MGARCHForecast`: `view=:variances` or `:correlations`, requiring `n >= 2` for `:correlations`).[^manual-dcc][^api-timeseries] Note a design distinction on BEKK fits: `m.margins` is empty (because BEKK is estimated in one step without separate univariate GARCH margins), while `m.R` and `correlations(m)` store and return the time-varying implied conditional correlations $R_{ij,t} = H_{ij,t} / \sqrt{H_{ii,t} H_{jj,t}}$ (and `m.Rbar` holds the unconditional targeting correlation).[^manual-bekk]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [AbstractMGARCHModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractMGARCHModel <: StatsAPI.RegressionModel end` | Core abstract supertype for all Multivariate GARCH conditional covariance estimators. |
| [MGARCHModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/mgarch/types.jl) | `struct MGARCHModel{T<:AbstractFloat} <: AbstractMGARCHModel` | Fitted CCC, DCC/cDCC, or BEKK model storing `Y`, `mu`, univariate `margins`, `(n × n × T)` `H`, correlation `R`, `Rbar`, `params`, QML sandwich `param_vcov`, `loglik`, `aic`, `bic`, `kind`, `correction`, `bekk_kind`, and `converged`. |
| [MGARCHForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/mgarch/types.jl) | `struct MGARCHForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` | Multi-step conditional covariance forecast container storing `(n × n × horizon)` `covariance`, `horizon`, `kind` (`:ccc`, `:dcc`, `:bekk`), `n`, and `dates` (supports `plot_result` with `view=:variances` or `:correlations`). |
| [estimate_ccc](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/mgarch/ccc.jl) | `estimate_ccc(Y, p::Int=1, q::Int=1; dates=nothing) -> MGARCHModel` | Fit Bollerslev's Constant Conditional Correlation `CCC-GARCH(p, q)` model (`kind=:ccc`) on a matrix or `TimeSeriesData`. |
| [estimate_dcc](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/mgarch/dcc.jl) | `estimate_dcc(Y, p::Int=1, q::Int=1; correction::Symbol=:none, max_iter::Int=2000, dates=nothing) -> MGARCHModel` | Fit Engle's Dynamic Conditional Correlation (`correction=:none`) or Aielli's `cDCC` (`correction=:aielli`) `DCC-GARCH(p, q)` model (`kind=:dcc`) via two-stage QMLE. |
| [estimate_bekk](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/mgarch/bekk.jl) | `estimate_bekk(Y; kind::Symbol=:scalar, max_iter=nothing, dates=nothing) -> MGARCHModel` | Fit a variance-targeted `:scalar` (2 parameters) or `:diagonal` (`2n` parameters) `BEKK(1, 1)` conditional covariance model by one-step Gaussian QMLE. |
| [covariances](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/mgarch/types.jl) | `covariances(m::MGARCHModel{T}) -> Array{T,3}` | Return the `(n × n × T)` array of in-sample conditional covariance matrices $H_t$. |
| [correlations](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/mgarch/types.jl) | `correlations(m::MGARCHModel{T}) -> Array{T,3}` | Return the `(n × n × T)` array of conditional correlation matrices $R_t$ (time-varying for DCC/cDCC and BEKK; broadcast constant correlation for CCC). |
| [variances](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/mgarch/types.jl) | `variances(m::MGARCHModel{T}) -> Matrix{T}` | Return the `(T × n)` matrix of diagonal conditional variances $H_{ii,t}$ across all $n$ series. |
| [confint](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/mgarch/types.jl) | `confint(m::MGARCHModel{T}; level::Real=0.68) -> Matrix{T}` | `StatsAPI.confint` Wald confidence intervals for second-stage MGARCH parameters (`0 × 2` for CCC where `m.params` is empty). |
| [predict](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/mgarch/forecast.jl) | `predict(m::MGARCHModel, h::Int) -> Array{T,3}` | `StatsAPI.predict` returning the `(n × n × h)` conditional covariance forecast array `forecast(m, h).covariance`. |

# Examples

```julia
using MacroEconometricModels

md = load_example(:fred_md)
fx_raw = md.data[181:720, [87, 88, 86]]   # EXJPUSx, EXUSUKx, EXSZUSx
Y_fx = 100.0 .* diff(log.(fx_raw); dims=1)

# Constant vs Aielli consistency-corrected Dynamic Conditional Correlation GARCH(1,1)
m_ccc = estimate_ccc(Y_fx)
m_cdcc = estimate_dcc(Y_fx; correction=:aielli, max_iter=2000)
R_path = correlations(m_cdcc)
fc_dcc = forecast(m_cdcc, 6)
report(m_cdcc)
report(fc_dcc)

# Variance-targeted diagonal BEKK(1,1) on bivariate FX returns
m_bekk = estimate_bekk(Y_fx[:, 1:2]; kind=:diagonal)
H_path = covariances(m_bekk)
report(m_bekk)
```

# See also

* [ARCH, GARCH, FIGARCH, and GARCH-MIDAS](../timeseries/garch.md) - univariate `estimate_garch` volatility margins used inside Stage 1 of `estimate_ccc` and `estimate_dcc`.
* [Stochastic Volatility](../timeseries/sv.md) - univariate latent-state stochastic volatility alternatives to deterministic GARCH recursions.
* [Bayesian VAR, TVP-VAR, and Mixed-Frequency VAR](bvar.md) - `estimate_tvpvar` multivariate VARs with drifting parameters and stochastic volatility.
* [Statistical SVAR Identification](svar-statistical.md) - `identify_garch` structural VAR shock identification exploiting conditional heteroskedasticity.
* [Benchmark Datasets and Synthetic DGPs](../data/datasets-dgp.md) - `dgp_mgarch` synthetic CCC, DCC, and BEKK simulation generators.

[^src-mgarch]: MacroEconometricModels.jl src/timeseries/volatility/mgarch source
[^manual-dcc]: Conditional Correlation GARCH manual
[^manual-bekk]: BEKK Covariance GARCH manual
[^api-timeseries]: Univariate Time Series API reference
