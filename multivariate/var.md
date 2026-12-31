---
type: Feature
title: "Vector Autoregression, Quantile VAR, and Conditional Forecasting"
description: "Frequentist reduced-form VAR estimation, recursive Quantile VAR tail-risk modeling, common-sample lag selection, and Waggoner-Zha hard or soft conditional forecasting."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/multivariate/var
tags: [var, quantile-var, conditional-forecasting, lag-selection, multivariate, time-series]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:01:03Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:23:46Z" }
sources:
  - id: src-var
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/multivariate/var
    title: "MacroEconometricModels.jl src/multivariate/var source"
  - id: manual-var
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/var.md
    title: "Reduced-Form Vector Autoregression manual"
  - id: manual-qvar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/quantile_var.md
    title: "Quantile Vector Autoregression manual"
  - id: manual-condfc
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/conditional_forecasting.md
    title: "Conditional VAR Forecasting manual"
  - id: api-multivariate
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/multivariate.md
    title: "Multivariate Time Series API reference"
---

Reduced-form Vector Autoregressions (VARs) and recursive Quantile Vector Autoregressions (QVARs) model the joint linear and conditional-quantile dynamics of multivariate macroeconomic systems from raw numeric matrices, `DataFrame` tables, or typed [data containers](../data/containers.md).[^src-var][^manual-var] `select_lag_order` scores candidate lag lengths on a common effective sample via AIC, BIC, or HQIC, while `estimate_var` (and `StatsAPI.fit(VARModel, ...)`) fits equation-by-equation ordinary least squares with stabilized matrix inversion, automatic companion-matrix stability checking, and full `StatsAPI` regression accessors (`coef`, `vcov`, `stderror`, `confint`, `loglikelihood`, `aic`, `bic`, `r2`, `predict`).[^manual-var] For asymmetric tail transmission, `estimate_qvar` estimates the Chavleishvili-Manganelli recursive structural quantile system across multiple quantile levels $\tau \in (0, 1)$ via primal-dual interior-point check-loss minimization with Powell kernel sandwich or moving-block bootstrap standard errors.[^manual-qvar]

Fitted `VARModel` instances connect directly to unconditional multi-step `forecast` (supporting Kilian bootstrap-B and closed-form Gaussian MSE error bands), scenario-constrained `conditional_forecast` via Waggoner-Zha and Antolin-Diaz-Petrella-Rubio-Ramirez SVD minimum-norm Gaussian shock sampling over `ForecastCondition` targets (applicable to both `VARModel` and [Bayesian VAR](bvar.md) posteriors), and shared [innovation accounting](innovation-accounting.md) generics (`irf`, `fevd`, `historical_decomposition`, `report`, `refs`, `plot_result`), whereas `QuantileVARModel` dispatches to `irf` (returning `QuantileImpulseResponse`), `report`, `refs`, `plot_result` (plotting quantile-varying `B(tau)` coefficient bands across `taus` for equation `eq`/`var`, up to 12 regressors), and `StatsAPI` accessors.[^manual-var][^manual-condfc][^api-multivariate] `src/multivariate/var/types.jl` also defines shared prior and set-identification containers (`MinnesotaHyperparameters` and `SignIdentifiedSet`) consumed across Bayesian and [economic SVAR](svar-economic.md) workflows.[^src-var]

In finite samples, `estimate_var` requires $T > p + n p + 1$ finite observations so residual degrees of freedom remain positive, preserves input float precision `T` (e.g., `Float32`) across `B`, `Sigma`, and information criteria, and emits a stability warning when `check_stability=true` and the companion spectral radius is at or above unity (indicating unit-root series that should be transformed or modeled via [VECM](vecm.md)).[^manual-var] In `conditional_forecast`, all-shocks Waggoner-Zha projections (`driving_shocks=nothing`) are invariant to the orthogonal rotation `Q`, hard conditions under `driving_shocks` undergo an exact column-space feasibility check (throwing `ArgumentError` if `r_H` or non-driving columns `R_Sc,H` lie outside $\operatorname{col}(R_{S,H})$), and Kullback-Leibler plausibility diagnostics (`kl_divergence`, `kl_plausibility`) use the full unconditional marginal Gaussian likelihood with covariance $R R' + \Omega$ (including non-driving shocks) to flag implausible policy trajectories.[^src-var][^manual-condfc]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [VARModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/types.jl) | `struct VARModel{T<:AbstractFloat} <: AbstractVARModel` | Fitted reduced-form `VAR(p)` container storing `Y`, `p`, `B` (`(1 + n*p) × n`), residuals `U`, ML covariance `Sigma`, `aic`, `bic`, `hqic`, `varnames`, and `dates`. |
| [VARForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/types.jl) | `struct VARForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` | Multi-step unconditional VAR forecast result holding `forecast`, `ci_lower`, `ci_upper`, `horizon`, `ci_method` (`:bootstrap`, `:analytic`, `:none`), `conf_level`, `varnames`, and `dates`. |
| [ForecastCondition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/conditional_forecast.jl) | `struct ForecastCondition{T<:AbstractFloat}` | Single-horizon path constraint specifying `variable`, `horizon`, target `value`, and conditioning `sd` (`0` for hard equality, `> 0` for soft Gaussian corridor). |
| [ConditionalForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/conditional_forecast.jl) | `struct ConditionalForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` | Conditional VAR or BVAR projection storing constrained `forecast`, `ci_lower`, `ci_upper`, `unconditional` baseline, `conditions`, `shocks`, `driving_shocks`, `kl_divergence`, `kl_plausibility`, and `manifest`. |
| [QuantileVARModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/qvar.jl) | `struct QuantileVARModel{T<:AbstractFloat} <: AbstractVARModel` | Recursive multi-quantile VAR fit storing per-quantile `A0_list`, `B_list`, `resid_list`, `se_list`, `A0_se_list`, `vcov_list`, `taus`, `ordering`, `Y`, `p`, `varnames`, and `manifest`. |
| [QuantileImpulseResponse](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/qvar.jl) | `struct QuantileImpulseResponse{T<:AbstractFloat} <: AbstractImpulseResponse` | Quantile impulse response result returned by `irf(::QuantileVARModel, H)` (with analytical impact $A_0(\tau_1)^{-1} D$ at `tau_profile[1]` propagated along `tau_profile`) holding `values`, `ci_lower`, `ci_upper`, `horizon`, `tau_profile`, `baseline_tau`, `shock_size`, `method`, and `conf_level`. |
| [MinnesotaHyperparameters](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/types.jl) | `MinnesotaHyperparameters(; tau=3.0, decay=0.5, lambda=5.0, mu=2.0, omega=1.0)` | Conjugate Minnesota prior configuration (`<: AbstractPrior`) governing inverse overall tightness `tau`, lag `decay`, sum-of-coefficients `lambda`, co-persistence `mu`, and covariance weight `omega`. |
| [SignIdentifiedSet](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/types.jl) | `struct SignIdentifiedSet{T<:AbstractFloat} <: AbstractAnalysisResult` | Accepted ensemble of sign- or narrative-identified rotations `Q_draws` and `irf_draws` with `acceptance_rate`, importance `weights`, `ess`, `ess_fraction`, and `restrictions`. |
| [select_lag_order](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/estimation.jl) | `select_lag_order(Y, max_p; criterion::Symbol=:bic) -> Int` | Evaluate `VAR(1)` through `VAR(max_p)` on the common effective sample `t = (max_p + 1):T` and return the lag order minimizing `:aic`, `:bic`, or `:hqic`. |
| [estimate_var](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/estimation.jl) | `estimate_var(Y, p; check_stability::Bool=true, varnames=nothing, dates=nothing) -> VARModel` | Fit a reduced-form `VAR(p)` by equation-by-equation OLS preserving input float precision `T` (e.g., `Float32`) on an `AbstractMatrix` or `TimeSeriesData`; `DataFrame` overload accepts `vars=Symbol[]` and `check_stability::Bool=true`. |
| [fit](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/estimation.jl) | `fit(::Type{VARModel}, Y, p) -> VARModel` | `StatsAPI.fit` interface delegating to `estimate_var` (`TimeSeriesData` accepts `kwargs...`; `DataFrame` accepts `vars=Symbol[]`). |
| [companion_matrix](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/utils.jl) | `companion_matrix(B::AbstractMatrix{T}, n::Int, p::Int) -> Matrix{T}` | Assemble the `(n*p) × (n*p)` first-order state-space companion transition matrix `F` from stacked `VAR(p)` coefficients `B`. |
| [loglikelihood](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/estimation.jl) | `loglikelihood(model::VARModel) -> AbstractFloat` | `StatsAPI.loglikelihood` returning the maximized multivariate Gaussian log-likelihood of the reduced-form VAR (and overloaded across multivariate MLE models). |
| [vcov](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/estimation.jl) | `vcov(model::VARModel) -> Matrix` | `StatsAPI.vcov` returning the degree-of-freedom-adjusted parameter covariance $\hat{\Sigma}_{\mathrm{dof}} \otimes (X'X)^{-1}$ with residual denominator `T_eff - k` (when `T_eff > k`) for $\operatorname{vec}(\hat{B})$, shared by `report(::VARModel)` and `VARModel` parameter tables. |
| [forecast_condition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/conditional_forecast.jl) | `forecast_condition(variable, horizon::Integer, value::Real; sd::Real=0.0) -> ForecastCondition` | Construct a hard (`sd=0.0`) or soft (`sd > 0`) path target on `variable` (1-based index, `String`, or `Symbol`) at `horizon >= 1`. |
| [conditional_forecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/conditional_forecast.jl) | `conditional_forecast(model::VARModel, conditions, h::Int; Q=nothing, driving_shocks=nothing, shock_names=nothing, n_sim::Int=1000, conf_level::Real=0.68, seed=nothing, rng=Random.default_rng()) / conditional_forecast(post::BVARPosterior, conditions, h::Int; Q=nothing, driving_shocks=nothing, shock_names=nothing, n_draws=nothing, conf_level::Real=0.68, point_estimate::Symbol=:mean, central=nothing, seed=nothing, rng=Random.default_rng()) -> ConditionalForecast` | Simulate Waggoner-Zha conditional projections for `VARModel` or `BVARPosterior` subject to `conditions` over `h` steps ahead, checking hard-condition feasibility under `driving_shocks` and scoring KL plausibility on the full marginal covariance $R R' + \Omega$. |
| [estimate_qvar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/qvar.jl) | `estimate_qvar(Y, p::Int, taus=[0.10, 0.50, 0.90]; ordering=1:size(Y, 2), cov_type::Symbol=:asymptotic, n_boot::Int=199, varnames=nothing, rng=Random.default_rng(), seed=nothing) -> QuantileVARModel` | Fit a recursive structural Quantile VAR across `taus` by interior-point check-loss linear programming with `:asymptotic` Powell sandwich, `:bootstrap`, or `:none` standard errors. |
| [plot_result](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/plotting/engine/models_structural.jl) | `plot_result(m::QuantileVARModel; eq=1, var=nothing, conf_level=0.68, ncols=0, title="", save_path=nothing)` | Plot quantile-varying structural coefficients $B(\tau)$ with confidence ribbons across `m.taus` for equation `var` / `eq` (capped at 12 regressors). |

# Examples

```julia
using MacroEconometricModels, Random

rng = Xoshiro(20260401)
mp = load_example(:mp_shocks)
us_mp = dropna(mp[:, ["ygap", "infl", "ffr"]])

# Lag selection, OLS VAR estimation, and unconditional Kilian bootstrap-B forecast
p_opt = select_lag_order(to_matrix(us_mp), 4; criterion=:bic)
var_fit = estimate_var(us_mp, p_opt)
fc_var = forecast(var_fit, 8; ci_method=:bootstrap, n_boot=200, conf_level=0.68, rng=rng)
report(fc_var)

# Soft interest-rate corridor conditional forecast
ffr_last = to_matrix(us_mp)[end, 3]
conds = [forecast_condition("ffr", h, ffr_last + 0.50; sd=0.15) for h in 1:4]
cfc = conditional_forecast(var_fit, conds, 8; n_sim=400, rng=rng)
report(cfc)

# Recursive Quantile VAR and 10th-percentile downside impulse response
qvar = estimate_qvar(us_mp, 2, [0.10, 0.50, 0.90]; cov_type=:asymptotic, rng=rng)
qirf = irf(qvar, 8; shock=3, shock_size=1.0, tau_profile=0.10, baseline_tau=0.50)
report(qirf)
```

# See also

* [Bayesian VAR, TVP-VAR, and Mixed-Frequency VAR](bvar.md) - conjugate Minnesota shrinkage, empirical-Bayes GLP priors, and posterior conditional forecasting.
* [Vector Error Correction and Structural VECM](vecm.md) - reduced-rank cointegrated modeling when companion eigenvalues indicate `I(1)` non-stationarity.
* [Economic SVAR Identification](svar-economic.md) - zero, sign, narrative, proxy, and max-share structural shock identification on `VARModel`.
* [Structural Innovation Accounting](innovation-accounting.md) - `irf`, `fevd`, and `historical_decomposition` generics for `VARModel` and `QuantileVARModel`.
* [Factor Models and Growth-at-Risk](factors.md) - quantile factor extraction and distributional Growth-at-Risk forecasting complementing `estimate_qvar`.

[^src-var]: MacroEconometricModels.jl src/multivariate/var source
[^manual-var]: Reduced-Form Vector Autoregression manual
[^manual-qvar]: Quantile Vector Autoregression manual
[^manual-condfc]: Conditional VAR Forecasting manual
[^api-multivariate]: Multivariate Time Series API reference
