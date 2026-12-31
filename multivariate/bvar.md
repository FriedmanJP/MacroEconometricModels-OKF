---
type: Feature
title: "Bayesian VAR, TVP-VAR, and Mixed-Frequency VAR"
description: "Conjugate Normal-Inverse-Wishart Bayesian VARs with Giannone-Lenza-Primiceri empirical-Bayes shrinkage, Primiceri TVP-VAR-SV state-space Gibbs sampling, and Schorfheide-Song mixed-frequency BVARs."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/multivariate/bvar
tags: [bvar, minnesota-prior, glp, tvp-var, stochastic-volatility, mixed-frequency, bayesian]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:25:26Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:27:41Z" }
sources:
  - id: src-bvar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/multivariate/bvar
    title: "MacroEconometricModels.jl src/multivariate/bvar source"
  - id: manual-bvar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/bvar.md
    title: "Bayesian Vector Autoregression manual"
  - id: manual-tvpvar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/tvp_var.md
    title: "Time-Varying Parameter VAR manual"
  - id: manual-mfvar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/mf_var.md
    title: "Mixed-Frequency Bayesian VAR manual"
  - id: api-multivariate
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/multivariate.md
    title: "Multivariate Time Series API reference"
---

The `src/multivariate/bvar` module implements three Bayesian vector autoregressive estimators without external MCMC framework dependencies: conjugate Normal-Inverse-Wishart (NIW) `estimate_bvar`, drifting-parameter stochastic-volatility `estimate_tvpvar`, and state-space mixed-frequency `estimate_mfvar`.[^src-bvar][^api-multivariate] In `estimate_bvar`, Minnesota own-lag tightness, sum-of-coefficients, and single-unit-root co-persistence priors (`MinnesotaHyperparameters` from [frequentist and quantile VARs](var.md)) are implemented via dummy-observation augmentation — with a fixed proper diffuse intercept row (independent of `mu`, keeping prior degrees of freedom continuous at `mu = 0`) and $\sqrt{n}$-scaled covariance dummy blocks so $E[\Sigma] = \operatorname{diag}(\hat{\sigma}^2)$ when `lambda > 0` and `omega >= 1` is integer-valued — enabling exact closed-form marginal log-likelihoods (`log_marginal_likelihood`) to be maximized automatically by Giannone-Lenza-Primiceri hierarchical empirical Bayes (`optimize_hyperparameters_glp`) or grid search (`optimize_hyperparameters`, `optimize_hyperparameters_full`).[^manual-bvar]

For evolving macroeconomic regimes, `estimate_tvpvar` implements the Primiceri / Cogley-Sargent random-walk coefficient and stochastic-volatility Gibbs sampler (`tvp` and `sv` toggles) using forward-filtering backward-sampling (FFBS) and Kim-Shephard-Chib 10-component log-$\chi_1^2$ mixture indicators, exposing smoothed shock standard deviations via `volatility_path` and date-specific local impulse responses via `irf(tvp, horizon; t=...)`.[^manual-tvpvar] For panels mixing monthly indicators with quarterly or annual aggregates, `estimate_mfvar` runs a Durbin-Koopman simulation-smoother Gibbs sampler under exact `:growth`, `:flow`, `:average`, or `:stock` temporal aggregation constraints, recovering interpolated high-frequency trajectories with `latent_path`.[^manual-mfvar]

All three posterior objects (`BVARPosterior`, `TVPVARPosterior`, `MFVARPosterior`) subtype `AbstractBayesianResult`, carry optional `ReproManifest` provenance for `reproduce`, and dispatch directly to `irf`, `report`, and `plot_result`.[^manual-bvar][^api-multivariate] `BVARPosterior` additionally dispatches to `forecast`, `conditional_forecast`, [economic SVAR](svar-economic.md) Bayesian set identification (`identify_arias_bayesian`, `identify_robust_bayes`), and full [innovation accounting](innovation-accounting.md) (`fevd`, `historical_decomposition`; ADRR importance weights on closure-based `method=:sign` and `method=:narrative` posterior draws apply to `irf` and `fevd`, not `historical_decomposition`, which uses a single unweighted rotation per draw), while `MFVARPosterior` additionally supports high-frequency `forecast` from each draw's terminal latent state, `fevd`, and `historical_decomposition`.[^src-bvar][^api-multivariate] Note that `MinnesotaHyperparameters.tau` parameterizes inverse tightness (larger `tau` implies looser shrinkage), and calling `irf` on `TVPVARPosterior` with `stationary_only=true` throws `ConvergenceError` if every draw at date `t` has companion spectral radius at or above unity.[^manual-bvar][^manual-tvpvar]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [BVARPosterior](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/types.jl) | `struct BVARPosterior{T<:AbstractFloat} <: AbstractBayesianResult` | Conjugate BVAR posterior draw container storing `B_draws` (`n_draws × k × n`), `Sigma_draws` (`n_draws × n × n`), `n_draws`, `p`, `n`, `data`, `prior`, `sampler`, `varnames`, `dates`, and `manifest`. |
| [BVARForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/types.jl) | `struct BVARForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` | Posterior predictive BVAR forecast container holding `forecast`, `ci_lower`, `ci_upper`, `horizon`, `conf_level`, `point_estimate`, `varnames`, optional `_draws`, and `dates`. |
| [GLPHyperparameters](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/glp.jl) | `struct GLPHyperparameters{T<:AbstractFloat} <: AbstractPrior` | Giannone-Lenza-Primiceri MAP hyperparameter optimization result storing optimized `hyper::MinnesotaHyperparameters{T}`, `log_ml`, `log_posterior`, `converged`, `at_bound`, `iterations`, and `log_ml_default`. |
| [TVPVARPosterior](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/tvpvar.jl) | `struct TVPVARPosterior{T<:AbstractFloat} <: AbstractBayesianResult` | Gibbs posterior from `estimate_tvpvar` storing time-varying `B_draws`, lower-triangular `A_draws`, log-variance `H_draws`, state covariances `Q_draws`, `S_draws`, `W_draws`, `tvp`, `sv`, and `manifest`. |
| [MFVARPosterior](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/mfvar.jl) | `struct MFVARPosterior{T<:AbstractFloat} <: AbstractBayesianResult` | Mixed-frequency BVAR Gibbs posterior storing high-frequency `B_draws`, `Sigma_draws`, latent paths `Z_draws`, `low_freq`, `freq_ratio`, `aggregation`, `varnames`, `dates`, and `manifest`. |
| [estimate_bvar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/estimation.jl) | `estimate_bvar(Y, p::Int; n_draws::Int=1000, sampler::Symbol=:direct, burnin::Int=0, thin::Int=1, prior::Symbol=:diffuse, hyper=nothing, hyperopt::Symbol=:glp, varnames=nothing, dates=nothing, seed=nothing, rng=Random.default_rng()) -> BVARPosterior` | Draw exact `:direct` i.i.d. or two-block `:gibbs` posterior samples from a `:diffuse` or `:minnesota` conjugate NIW BVAR on a matrix or `TimeSeriesData`. |
| [log_marginal_likelihood](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/priors.jl) | `log_marginal_likelihood(Y::AbstractMatrix{T}, p::Int, hyper::MinnesotaHyperparameters) -> T` | Compute the exact closed-form conjugate NIW log marginal likelihood (including multivariate Gamma normalizing constants) under dummy-observation prior `hyper`. |
| [optimize_hyperparameters](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/priors.jl) | `optimize_hyperparameters(Y::AbstractMatrix{T}, p::Int; grid_size::Int=20, tau_range::Tuple{Real,Real}=(0.01, 10.0)) -> MinnesotaHyperparameters` | Select inverse overall tightness `tau` by 1D grid search maximizing `log_marginal_likelihood`. |
| [optimize_hyperparameters_full](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/priors.jl) | `optimize_hyperparameters_full(Y::AbstractMatrix{T}, p::Int; tau_grid=range(T(0.1), T(5.0), length=10), lambda_grid=T.([1.0, 5.0, 10.0]), mu_grid=T.([1.0, 2.0, 5.0])) -> Tuple{MinnesotaHyperparameters,T}` | Perform a 3D grid search over `(tau, lambda, mu)` returning the optimal `MinnesotaHyperparameters` and maximized log marginal likelihood. |
| [optimize_hyperparameters_glp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/glp.jl) | `optimize_hyperparameters_glp(Y::AbstractMatrix{T}, p::Int; decay::Real=0.5, omega::Real=1.0, starts::Int=4, max_iter::Int=500, f_reltol::Real=1e-8, verbose::Bool=true) -> GLPHyperparameters{T}` | Maximize the conjugate Minnesota log marginal likelihood plus GLP Gamma hyperpriors jointly over `(tau, lambda, mu)` from multi-start initializations. |
| [posterior_mean_model](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/estimation.jl) | `posterior_mean_model(post::BVARPosterior{T}; data=Matrix{T}(undef, 0, 0)) -> VARModel{T}` | Collapse a `BVARPosterior` into a plug-in `VARModel` evaluated at the posterior mean of `(B, Sigma)`. |
| [posterior_median_model](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/estimation.jl) | `posterior_median_model(post::BVARPosterior{T}; data=Matrix{T}(undef, 0, 0)) -> VARModel{T}` | Collapse a `BVARPosterior` into a plug-in `VARModel` evaluated at the elementwise posterior median of `(B, Sigma)`. |
| [forecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/estimation.jl) | `forecast(post::BVARPosterior, h::Int; n_draws=nothing, conf_level::Real=0.68, point_estimate::Symbol=:mean, central=nothing, store_draws::Bool=false, rng=Random.default_rng(), seed=nothing) -> BVARForecast` | Generic multi-step forecasting verb dispatching across `BVARPosterior`, `MFVARPosterior`, `VARModel`, `VECMModel`, `LPModel`, `StructuralLP`, factor, nowcast, and MGARCH models. |
| [estimate_tvpvar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/tvpvar.jl) | `estimate_tvpvar(Y, p::Int; tvp::Bool=true, sv::Bool=true, n_draws::Int=2000, burnin::Int=1000, thin::Int=1, n_train::Int=0, k_Q::Real=0.01, k_S::Real=0.1, k_W::Real=0.01, varnames=String[], dates=nothing, seed=nothing, rng=Random.default_rng()) -> TVPVARPosterior` | Fit a Primiceri drifting-coefficient TVP-VAR with stochastic volatility (or constant-coefficient SV-BVAR when `tvp=false`) by five-block state-space Gibbs sampling. |
| [volatility_path](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/tvpvar.jl) | `volatility_path(post::TVPVARPosterior; quantiles=[0.16, 0.5, 0.84]) -> Tuple{Matrix,Array{<:AbstractFloat,3}}` | Extract the `T_eff × n` posterior mean and `T_eff × n × n_q` quantile bands of structural shock standard deviations $\sigma_{i,t} = \exp(h_{i,t}/2)$. |
| [estimate_mfvar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/mfvar.jl) | `estimate_mfvar(data, p::Int; low_freq::Vector{Int}=Int[], freq_ratio::Int=3, aggregation::Union{Symbol,Vector{Symbol}}=:growth, n_draws::Int=1000, burnin::Int=500, prior::Symbol=:minnesota, hyper=nothing, varnames=String[], dates=nothing, seed=nothing, rng=Random.default_rng()) -> MFVARPosterior` | Estimate a Schorfheide-Song mixed-frequency BVAR by alternating Durbin-Koopman simulation smoothing of `NaN` low-frequency rows with conjugate NIW VAR draws. |
| [latent_path](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/mfvar.jl) | `latent_path(post::MFVARPosterior; quantiles=[0.16, 0.5, 0.84]) -> Tuple{Matrix,Array{<:AbstractFloat,3}}` | Return the `T_hf × n` posterior mean and `T_hf × n × n_q` credible bands of interpolated latent high-frequency trajectories. |
| [fevd](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/mfvar.jl) | `fevd(post::MFVARPosterior, horizon::Int; kwargs...) -> BayesianFEVD` | Compute high-frequency forecast-error variance decomposition by forwarding `MFVARPosterior` draws to `fevd(::BVARPosterior, ...)`. |
| [historical_decomposition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/mfvar.jl) | `historical_decomposition(post::MFVARPosterior, horizon::Int=0; kwargs...) -> BayesianHistoricalDecomposition` | Compute high-frequency historical shock decomposition using `MFVARPosterior` draws and posterior-mean latent path via `historical_decomposition(::BVARPosterior, ...)`. |

# Examples

```julia
using MacroEconometricModels, Random

rng = Xoshiro(20260402)
mp = load_example(:mp_shocks)
us_mp = dropna(mp[:, ["ygap", "infl", "ffr"]])

# Empirical-Bayes GLP Minnesota BVAR and posterior predictive forecast
glp = optimize_hyperparameters_glp(to_matrix(us_mp), 4; starts=3, max_iter=200, verbose=false)
post = estimate_bvar(us_mp, 4; prior=:minnesota, hyper=glp.hyper, n_draws=300, rng=rng)
bfc = forecast(post, 8; conf_level=0.68, point_estimate=:mean, rng=rng)
report(bfc)

# Time-varying parameter VAR with stochastic volatility on inflation and policy rate
us_sub = dropna(mp[:, ["infl", "ffr"]])[105:156, :]
tvp = estimate_tvpvar(us_sub, 1; tvp=true, sv=true, n_draws=600, burnin=300,
                      n_train=20, k_Q=0.05, k_W=0.05, rng=rng)
vol_mean, vol_q = volatility_path(tvp)
ir_tvp = irf(tvp, 8; t=tvp.T_eff, n_draws=200, stationary_only=true)
report(ir_tvp)
```

# See also

* [Vector Autoregression, Quantile VAR, and Conditional Forecasting](var.md) - `MinnesotaHyperparameters`, frequentist `VARModel`, and Bayesian `conditional_forecast`.
* [Economic SVAR Identification](svar-economic.md) - `identify_arias_bayesian` and Giacomini-Kitagawa `identify_robust_bayes` on `BVARPosterior`.
* [FAVAR and Mixed-Frequency Nowcasting](favar-nowcast.md) - empirical-Bayes `estimate_nowcast_bvar` and `nowcast_news` for real-time ragged-edge panels.
* [Structural Innovation Accounting](innovation-accounting.md) - posterior credible `irf`, `fevd`, `generalized_fevd`, and `historical_decomposition`.
* [Stochastic Volatility](../timeseries/sv.md) - univariate Kim-Shephard-Chib stochastic volatility state-space models.

[^src-bvar]: MacroEconometricModels.jl src/multivariate/bvar source
[^manual-bvar]: Bayesian Vector Autoregression manual
[^manual-tvpvar]: Time-Varying Parameter VAR manual
[^manual-mfvar]: Mixed-Frequency Bayesian VAR manual
[^api-multivariate]: Multivariate Time Series API reference
