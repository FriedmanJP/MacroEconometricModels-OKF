---
type: Feature
title: "Linear-Gaussian State-Space and Unobserved Components Models"
description: "Specify, estimate by prediction-error maximum likelihood, filter, smooth, simulation-smooth, and forecast custom linear-Gaussian state-space systems, unobserved-components models, and time-varying-parameter regressions."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/statespace
tags: [time-series, state-space, kalman-filter, unobserved-components, structural-time-series, simulation-smoother, tvp]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T08:59:45Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:23:03Z" }
sources:
  - id: src-statespace
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/statespace
    title: "MacroEconometricModels.jl src/timeseries/statespace source"
  - id: manual-uc
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/unobserved_components.md
    title: "Unobserved Components Models manual"
  - id: api-timeseries
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/timeseries.md
    title: "Univariate Time Series API reference"
---

The public state-space module exposes Durbin-Koopman and Harvey linear-Gaussian state-space modeling (`y_t = Z alpha_t + d + varepsilon_t`, `alpha_{t+1} = T alpha_t + c + R eta_t`) as a typed front end over the consolidated Joseph-form Kalman filter and Rauch-Tung-Striebel smoother in [Kalman, Optimization, and HAC Numerical Kernels](../infrastructure/numerical-kernels.md).[^src-statespace][^manual-uc] Users can construct a `StateSpaceModel` either from fixed system matrices `(Z, H, T_mat, Q)`—with optional intercepts `(d, c)`, shock loading `R`, state-observation shock cross-covariance `G = Cov(eta_t, varepsilon_t)`, and initialization `init_mode` (`:kappa`, `:diffuse`, `:stationary`, or `:explicit` `(a1, P1)`)—or from a parametric closure `build(theta) -> NamedTuple` maximized via forward-AD L-BFGS prediction-error likelihood in `estimate_statespace`, which forwards `init_mode=:diffuse` to the exact diffuse Kalman prefix (populating unwhitened innovations `v`, combined covariance `F`, and effective Kalman gains `K` with `eps`-scaled tolerances; steady-state Riccati freeze uses max-abs scale-relative tolerance `max(1e-12, 100 * eps(T)) * maximum(abs, P_curr)` and requires positive diagonal `H` for the sequential fast path) and accepts `theta_inverse` to store a display-to-builder mapping `θ -> build(theta_inverse(θ))` when `theta_transform !== identity`.[^src-statespace][^manual-uc]

Four canonical unobserved-components wrappers build and estimate standard macroeconomic specifications directly: `estimate_local_level` (random walk plus noise), `estimate_local_linear_trend` (stochastic level plus drifting slope), `estimate_basic_structural` (Harvey's Basic Structural Model with `:dummy` or `:trigonometric` seasonal states and automatic seasonal-period inference from `TimeSeriesData`), and `estimate_tvp_reg` (time-varying-parameter regression `y_t = X_t beta_t + varepsilon_t` with random-walk slopes, pre-allocated `O(k^2)` Joseph updates, and full `1 x k x T_obs` path stored in `StateSpaceModel.Z_tv` while holding `X[end:end, :]` in `Z` for forecasting); the first three pass `theta_inverse=(θ -> log.(θ))`.[^src-statespace][^manual-uc] For Bayesian state extraction and missing-data completion, `kalman_simulation_smoother` implements the exact Durbin-Koopman (2002) mean-correction simulation smoother with PSD-safe eigendecomposition fallbacks, antithetic variance reduction, thread-count-invariant per-trajectory `Xoshiro` seeds, time-varying `Z_tv` and `predict_first` support (`_tvz_simulation_smoother` automatically selected for `StateSpaceModel` when `Z_tv !== nothing && size(Z_tv, 3) == T_obs && G === nothing`), and direct dispatch on raw matrices, fitted `StateSpaceModel` objects, and `NowcastDFM` models from [FAVAR and Mixed-Frequency Nowcasting](../multivariate/favar-nowcast.md).[^src-statespace]

Fitted `StateSpaceModel` instances (`isfitted(ss) == true`) implement `StatsAPI` (`loglikelihood`, `nobs`, `coef`, `coefnames`, `dof`, `aic`, `bic`, `residuals`, `fitted`, `predict`), `steady_state_kalman(ss)` discrete algebraic Riccati analysis, `report`, `plot_result`, and `forecast(ss, h; conf_level=DEFAULT_CI_MACRO)` returning `StateSpaceForecast` (which also dispatches to `plot_result(; var=nothing, history=nothing, n_history=50, dates=nothing, shade=nothing, ncols=0, title="", save_path=nothing)`).[^src-statespace][^api-timeseries] Practical caveats: `a1` and `P1` must always be supplied together (passing only one throws an `ArgumentError`), `NaN` entries in `y` are treated natively as missing observations while `Inf` entries raise `DataValidationError`, and `kalman_simulation_smoother` takes `(n_obs, T_obs)` input `Y` and returns `(n_state, T_obs, n_draws)` states (plus `(n_obs, T_obs, n_draws)` `obs` when `draw_obs=true`) for raw matrix calls versus `(T_obs, n_obs)` `ssm.y` returning `(T_obs, n_state, n_draws)` states (plus `(T_obs, n_obs, n_draws)` `obs`) for fitted `StateSpaceModel` calls.[^src-statespace]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [StateSpaceModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/statespace/types.jl) | `StateSpaceModel{T<:AbstractFloat} <: AbstractStateSpaceModel{T}` (`StateSpaceModel(Z, H, T_mat, Q; d=nothing, c=nothing, R=nothing, G=nothing, a1=nothing, P1=nothing, init_mode=:kappa, kappa=1e6)` or `StateSpaceModel(build::Function, theta0; init_mode=:kappa, kappa=1e6, param_names=nothing)`) | Fixed or parametric linear-Gaussian state-space specification and fitted Kalman/RTS result container (includes optional `Z_tv::Union{Nothing,Array{T,3}}`) |
| [StateSpaceForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/statespace/types.jl) | `StateSpaceForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` (`mean`, `se`, `ci_lower`, `ci_upper`, `state`, `state_cov`, `obs_cov`, `horizon`, `conf_level`, `dates`) | Multi-step state and observation forecast container (`h x n_obs`), plottable via `plot_result` |
| [isfitted](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/statespace/types.jl) | `isfitted(ss::StateSpaceModel) -> Bool` (`StatsAPI.isfitted`) | Return `true` when `ss` holds filtered/smoothed states (`ss.method !== :spec && ss.T_obs > 0`) |
| [estimate_statespace](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/statespace/estimation.jl) | `estimate_statespace(y, build::Function, theta0; init_mode=:kappa, kappa=1e6, param_names=nothing, theta_transform=identity, theta_inverse=nothing, display_names=nothing, max_iter=1000, tol=nothing, dates=nothing) -> StateSpaceModel` (also `estimate_statespace(y, ss::StateSpaceModel; dates=nothing)`) | Maximize prediction-error log-likelihood over `theta` (forwarding exact `:diffuse` init and optional `theta_inverse`) or filter/smooth a fixed specification |
| [estimate_local_level](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/statespace/estimation.jl) | `estimate_local_level(y; init_mode=:kappa, kappa=1e6, dates=nothing) -> StateSpaceModel` | Fit the random-walk-plus-noise local-level model estimating `[sigma^2_eps, sigma^2_eta]` |
| [estimate_local_linear_trend](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/statespace/estimation.jl) | `estimate_local_linear_trend(y; init_mode=:kappa, kappa=1e6, dates=nothing) -> StateSpaceModel` | Fit the local-linear-trend model with stochastic level and slope variances `[sigma^2_eps, sigma^2_xi, sigma^2_zeta]` |
| [estimate_basic_structural](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/statespace/estimation.jl) | `estimate_basic_structural(y; s=nothing, seasonal=:dummy, init_mode=:kappa, kappa=1e6, max_iter=1000, tol=nothing, dates=nothing) -> StateSpaceModel` | Fit Harvey's (1989) Basic Structural Model with `:dummy` or `:trigonometric` seasonal states |
| [estimate_tvp_reg](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/statespace/estimation.jl) | `estimate_tvp_reg(y, X::AbstractMatrix; include_intercept=true, init_mode=:kappa, kappa=1e6, max_iter=1000, tol=default_abstol(Float64), dates=nothing) -> StateSpaceModel` | Estimate a time-varying-parameter regression with random-walk coefficients via MLE and RTS smoothing |
| [kalman_simulation_smoother](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/statespace/sim_smoother.jl) | `kalman_simulation_smoother(Y, Z, T_mat, R, H, Q, a1, P1; c=nothing, d=nothing, G=nothing, predict_first=false, n_draws=1, draw_obs=false, antithetic=false, rng=nothing, seed=nothing, threaded=true)` (also dispatches on `ssm::StateSpaceModel` and `ndfm::NowcastDFM`) | Exact Durbin-Koopman (2002) posterior state and missing-observation trajectory sampler |

# Examples

```julia
using MacroEconometricModels

y_nile = vec(to_matrix(load_example(:nile)))

# Local-level MLE, 6-step forecast, and Durbin-Koopman posterior state draws
ss_nile = estimate_local_level(y_nile)
report(ss_nile)

fc_nile = forecast(ss_nile, 6; conf_level=0.68)
report(fc_nile)

draws = kalman_simulation_smoother(ss_nile; n_draws=200, antithetic=true, seed=42)

# Basic Structural Model on quarterly not-seasonally-adjusted real GDP
nsa_q = load_example(:us_nsa_q)
y_nsa = TimeSeriesData(100.0 .* log.(nsa_q[:, "ND000334Q"]);
                       varname="log_gdp_nsa", frequency=Quarterly, dates=dates(nsa_q))
ss_bsm = estimate_basic_structural(y_nsa; seasonal=:trigonometric)
report(ss_bsm)
```

# See also

* [Kalman, Optimization, and HAC Numerical Kernels](../infrastructure/numerical-kernels.md) - implements the underlying Joseph-form Kalman filter, RTS smoother, and `steady_state_kalman` Riccati solver.
* [Trend-Cycle Filters](filters.md) - uses correlated unobserved-components state-space MLE inside `filter_beveridge_nelson(; method=:statespace)`.
* [ARIMA, SARIMA, and ARFIMA Models](arima.md) - evaluates exact Gaussian ARMA and SARIMA likelihoods through Harvey's companion state-space representation.
* [FAVAR and Mixed-Frequency Nowcasting](../multivariate/favar-nowcast.md) - supports `kalman_simulation_smoother(ndfm::NowcastDFM; draw_obs=true)` for latent-factor and ragged-edge draws.

[^src-statespace]: MacroEconometricModels.jl src/timeseries/statespace source
[^manual-uc]: Unobserved Components Models manual
[^api-timeseries]: Univariate Time Series API reference
