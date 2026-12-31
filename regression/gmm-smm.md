---
type: Feature
title: "Generalized and Simulated Method of Moments"
description: "One-step, two-step, iterated, and continuously updated GMM, simulation-based SMM with autocovariance moment kernels, Bartlett-HAC optimal weighting, Hansen J and Andrews-Lu MMSC diagnostics, and bijective box-constraint parameter transforms."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/gmm
tags: [regression, gmm, smm, cue, hansen-j, overidentification, hac, simulated-moments, parameter-transforms]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:25:26Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:27:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:27:48Z" }
sources:
  - id: src-gmm
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/gmm
    title: "MacroEconometricModels.jl src/regression/gmm source"
  - id: manual-gmm
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/gmm.md
    title: "Generalized Method of Moments manual"
  - id: manual-smm
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/smm.md
    title: "Simulated Method of Moments manual"
  - id: api-regression
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/regression.md
    title: "Regression Econometrics API reference"
---

The moment-estimation framework in `src/regression/gmm/` implements Hansen's Generalized Method of Moments (`estimate_gmm` -> `GMMModel`) and Lee-Ingram / Duffie-Singleton / Ruge-Murcia Simulated Method of Moments (`estimate_smm` -> `SMMModel`) under a common `AbstractGMMModel` hierarchy.[^src-gmm][^api-regression] In `estimate_gmm`, a user-supplied `moment_fn(theta, data)` returns an $n \times q$ matrix of per-observation moment contributions $g_i(\theta)$ (or a $1 \times q$ matrix for single-observation analytical moments), minimized under `:identity` (one-step), `:two_step`, `:optimal`, `:iterated`, or Hansen-Heaton-Yaron continuously updated (`:cue`) weighting (`GMMWeighting`) with optional Bartlett-HAC long-run covariance (`hac=true`, Andrews automatic or user-specified `bandwidth`).[^src-gmm][^manual-gmm] Passing `X`, `Z`, and `endogenous` attaches first-stage weak-instrument $F$-diagnostics to linear or nonlinear IV moment systems.

When analytical moment conditions are unavailable, `estimate_smm` pairs a stochastic `simulator_fn(theta, T_sim, burn; rng)` (run at simulation-to-data length ratio `sim_ratio` with common random numbers fixed across optimizer evaluations) with a summary-statistic `moments_fn(data)` and optional per-observation `contributions_fn(data)` for Bartlett-HAC data-moment covariance estimation, computing the $(1 + 1/\tau)$ simulation-noise sandwich covariance automatically.[^src-gmm][^manual-smm] Built-in `autocovariance_moments` and `autocovariance_moment_contributions` construct contemporaneous variance/covariance and diagonal lagged autocovariance vectors (or off-diagonal correlations and diagonal autocorrelations when `standardize=true`) and aligned influence matrices directly from $T \times k$ data matrices, and the same moment machinery powers structural equilibrium estimation in [Structural Estimation (GMM, SMM, Bayesian SMC/MCMC, DSGE-VAR)](../structural/estimation.md).[^manual-smm]

For models whose parameters lie on bounded, semi-infinite, or open intervals (such as stationarity $|\rho| < 1$ or positive volatility $\sigma > 0$), `ParameterTransform(lower, upper)` maps between constrained parameter space $\theta$ and unconstrained optimizer space $\phi \in \mathbb{R}^k$ via identity, log, shifted-log, negated-log, and logit bijections (`to_unconstrained`, `to_constrained`, `transform_jacobian`, `log_jacobian`) and propagates delta-method Jacobians back to `vcov`.[^src-gmm][^manual-gmm] Overidentifying restrictions ($q > k$) are tested via `test_hansen_j`—returning `HansenJTestResult` on `GMMModel`/`SMMModel` and `PVARTestResult` on `PVARModel` from [Panel VAR (FD-GMM and System GMM)](../multivariate/pvar.md)—and compared across moment sets via Andrews-Lu moment and model selection criteria (`andrews_lu_mmsc`).[^manual-gmm][^manual-smm]

# Functions and types

## Model, configuration, and diagnostic types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`AbstractGMMModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/gmm.jl) | `abstract type AbstractGMMModel <: StatsAPI.StatisticalModel` | Abstract supertype for moment-based estimators (`GMMModel` and `SMMModel`) |
| [`GMMModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/gmm.jl) | `struct GMMModel{T<:AbstractFloat} <: AbstractGMMModel` | Fitted GMM model storing `theta`, `vcov`, `n_moments`, `n_params`, `n_obs`, `weighting`, weighting matrix `W`, sample moment vector `g_bar`, `J_stat`, `J_pvalue`, `converged`, `iterations`, `first_stage_F`, and rank-adjusted `j_df` (`max(eff_rank - n_params, 0)` when `Ω̂` is rank-deficient, else `n_moments - n_params`) |
| [`SMMModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/smm.jl) | `struct SMMModel{T<:AbstractFloat} <: AbstractGMMModel` | Fitted SMM model storing `theta`, simulation-adjusted `vcov`, `n_moments`, `n_params`, `n_obs`, `W`, `g_bar`, `J_stat`, `J_pvalue`, `sim_ratio`, and reproducibility `manifest` |
| [`GMMWeighting`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/gmm.jl) | `struct GMMWeighting{T<:AbstractFloat}` | Weighting-scheme specification validating `method` $\in \{`:identity`, `:optimal`, `:two_step`, `:iterated`, `:cue`\}$, `max_iter`, and `tol` |
| [`HansenJTestResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/gmm.jl) | `struct HansenJTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Hansen's $J$-test of overidentifying restrictions storing $\chi^2(\mathrm{df})$ `statistic`, `pvalue`, `df` (`GMMModel.j_df`; `StatsAPI.dof`), `reject_05`, and human-readable `message` (supports `refs` and `plot_result(::HansenJTestResult; alpha=0.05)`) |
| [`ParameterTransform`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/transforms.jl) | `struct ParameterTransform{T<:AbstractFloat}` (`ParameterTransform(lower, upper)`) | Element-wise bijective map between box-constrained model parameters (`lower[i] < theta[i] < upper[i]`, allowing `±Inf`) and $\mathbb{R}^k$ |

## Estimation, weighting, moment, diagnostic, and transform functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`estimate_gmm`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/gmm.jl) | `estimate_gmm(moment_fn::Function, theta0::AbstractVector, data; weighting=:two_step, max_iter=100, tol=default_abstol(T), hac=true, bandwidth=0, bounds=nothing, X=nothing, Z=nothing, endogenous=nothing) -> GMMModel{T}` | Estimate linear or nonlinear GMM parameters under one-step, two-step, iterated, or CUE weighting with optional `ParameterTransform` bounds (non-float `Real` `theta0` promotes to `Float64`) |
| [`estimate_smm`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/smm.jl) | `estimate_smm(simulator_fn::Function, moments_fn::Function, theta0::AbstractVector, data::AbstractMatrix; sim_ratio=5, burn=100, weighting=:two_step, contributions_fn=nothing, bounds=nothing, hac=true, bandwidth=0, max_iter=1000, tol=nothing, seed=nothing, rng=Random.default_rng()) -> SMMModel{T}` | Estimate simulation-based models by matching simulated and empirical moment vectors with common random numbers |
| [`identity_weighting`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/gmm.jl) | `identity_weighting(n_moments::Int, ::Type{T}=Float64) -> Matrix{T}` | Construct the $q \times q$ identity weighting matrix $I_q$ for first-stage GMM/SMM |
| [`optimal_weighting_matrix`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/gmm.jl) | `optimal_weighting_matrix(moment_fn::Function, theta::AbstractVector, data; hac=true, bandwidth=0) -> Matrix{T}` | Compute the inverse long-run moment covariance matrix $\hat{S}(\theta)^{-1}$ with optional Bartlett-HAC correction |
| [`gmm_objective`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/gmm.jl) | `gmm_objective(moment_fn::Function, theta::AbstractVector, data, W::AbstractMatrix) -> T` | Evaluate the quadratic form $Q(\theta) = \bar{g}(\theta)' W \bar{g}(\theta)$ at parameter vector `theta` |
| [`test_hansen_j`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/gmm.jl) | `test_hansen_j(model::Union{GMMModel,SMMModel}) -> HansenJTestResult{T}` (also `PVARModel -> PVARTestResult{T}`) | Evaluate Hansen's $\chi^2$ overidentification test using rank-adjusted `model.j_df` on `GMMModel` (`max(eff_rank - n_params, 0)` when `Ω̂` is rank-deficient, else $q - k$) and $q - k$ on `SMMModel` or `PVARModel` |
| [`gmm_summary`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/gmm.jl) | `gmm_summary(model::GMMModel) -> NamedTuple` | Return a `NamedTuple` of estimates, standard errors, `t_stats`, `p_values`, `j_test`, and `first_stage_F` diagnostics |
| [`andrews_lu_mmsc`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/gmm.jl) | `andrews_lu_mmsc(j_stat, n_instruments::Int, n_params::Int, n_obs::Int; hq_criterion=2.1) -> NamedTuple{(:bic, :aic, :hqic)}` | Compute Andrews-Lu (2001) BIC, AIC, and HQIC Moment and Model Selection Criteria from a $J$-statistic and overidentification degree $q - k$ |
| [`autocovariance_moments`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/smm.jl) | `autocovariance_moments(data::AbstractMatrix; lags=1, standardize=false) -> Vector{T}` | Extract upper-triangle contemporaneous variances/covariances ($k(k+1)/2$) plus `lags` $\times k$ diagonal autocovariances (or $k(k-1)/2$ off-diagonal correlations plus `lags` $\times k$ diagonal autocorrelations when `standardize=true`) |
| [`autocovariance_moment_contributions`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/smm.jl) | `autocovariance_moment_contributions(data::AbstractMatrix; lags=1, standardize=false) -> Matrix{T}` | Compute $T \times q$ per-observation moment contributions aligned with `autocovariance_moments` (contemporaneous columns populated for all $t$; each lag-$\ell$ autocovariance numerator zero-padded for $t \le \ell$; delta-method denominator terms included for all $t$ when `standardize=true`) |
| [`to_unconstrained`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/transforms.jl) | `to_unconstrained(pt::ParameterTransform, theta::AbstractVector) -> Vector{T}` | Transform strictly interior constrained parameters `theta` to unconstrained $\phi \in \mathbb{R}^k$ |
| [`to_constrained`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/transforms.jl) | `to_constrained(pt::ParameterTransform, phi::AbstractVector) -> Vector{T}` | Map unconstrained $\phi \in \mathbb{R}^k$ back into `(pt.lower, pt.upper)` |
| [`transform_jacobian`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/transforms.jl) | `transform_jacobian(pt::ParameterTransform, phi::AbstractVector) -> Matrix{T}` | Compute the $k \times k$ diagonal Jacobian matrix $\partial \theta / \partial \phi$ for delta-method covariance transformation |
| [`log_jacobian`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/gmm/transforms.jl) | `log_jacobian(pt::ParameterTransform, phi::AbstractVector) -> T` | Compute $\sum_i \log |\partial \theta_i / \partial \phi_i|$ for change-of-variables prior densities in Bayesian MCMC/SMC |

# Examples

```julia
using MacroEconometricModels

# Overidentified 2-step IV-GMM on Mroz working women + Hansen J and Andrews-Lu MMSC
mroz_w = keeprows(load_example(:mroz), load_example(:mroz)[:, "inlf"] .== 1.0)
n = mroz_w.N_obs
y = mroz_w[:, "lwage"]
X = hcat(ones(n), mroz_w[:, "educ"], mroz_w[:, "exper"], mroz_w[:, "expersq"] ./ 100.0)
Z = hcat(ones(n), mroz_w[:, "exper"], mroz_w[:, "expersq"] ./ 100.0,
         mroz_w[:, "motheduc"], mroz_w[:, "fatheduc"], mroz_w[:, "huseduc"])

iv_moments(theta, d) = d.Z .* (d.y .- d.X * theta)
m_gmm = estimate_gmm(iv_moments, zeros(4), (y=y, X=X, Z=Z);
                     weighting=:two_step, hac=false, X=X, Z=Z, endogenous=[2])
report(m_gmm)
report(test_hansen_j(m_gmm))
mmsc = andrews_lu_mmsc(m_gmm.J_stat, m_gmm.n_moments, m_gmm.n_params, m_gmm.n_obs)
```

# See also

* [Linear Regression, Instrumental Variables, and Sample Selection](linear-iv.md) - Closed-form $k$-class 2SLS/LIML/Fuller special cases under homoskedastic weighting.
* [Seemingly Unrelated Regressions and Three-Stage Least Squares](systems.md) - Multi-equation SUR and 3SLS FGLS estimators under homoskedastic cross-equation covariance.
* [Static, Dynamic, IV, Nonlinear, and Heterogeneous Panel Estimators](panel.md) - Arellano-Bond and Blundell-Bond dynamic panel GMM estimators.
* [Panel VAR (FD-GMM and System GMM)](../multivariate/pvar.md) - Panel VAR models dispatched by `test_hansen_j` and `andrews_lu_mmsc`.
* [Structural Estimation (GMM, SMM, Bayesian SMC/MCMC, DSGE-VAR)](../structural/estimation.md) - DSGE Euler-equation GMM, structural SMM, and Bayesian estimation using `ParameterTransform` and `log_jacobian`.
* [Numerical Kernels (Kalman, Optimization, Quadrature, HAC)](../infrastructure/numerical-kernels.md) - Underlying optimization and long-run HAC covariance engines.

[^src-gmm]: MacroEconometricModels.jl src/regression/gmm source
[^manual-gmm]: Generalized Method of Moments manual
[^manual-smm]: Simulated Method of Moments manual
[^api-regression]: Regression Econometrics API reference
