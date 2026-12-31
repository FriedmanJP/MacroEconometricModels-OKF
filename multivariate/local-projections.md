---
type: Feature
title: "Local Projections"
description: "Direct horizon-by-horizon Jorda local projections spanning linear HAC/lag-augmented LP, 2SLS LP-IV with weak-IV diagnostics, B-spline Smooth LP, logistic State-Dependent LP, IPW/AIPW Propensity-Score LP, and multi-shock Structural LP."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/multivariate/lp
tags: [local-projections, lp-iv, smooth-lp, state-dependent-lp, propensity-score, structural-lp, hac]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:01:04Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:26:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:23:46Z" }
sources:
  - id: src-lp
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/multivariate/lp
    title: "MacroEconometricModels.jl src/multivariate/lp source"
  - id: manual-lp-std
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/lp_standard.md
    title: "Linear Local Projections manual"
  - id: manual-lp-iv
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/lp_iv.md
    title: "Instrumental Variable Local Projections manual"
  - id: manual-lp-smooth
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/lp_smooth.md
    title: "Smooth Local Projections manual"
  - id: manual-lp-state
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/lp_state_dependent.md
    title: "State-Dependent Local Projections manual"
  - id: manual-lp-prop
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/lp_propensity.md
    title: "Propensity-Score Local Projections manual"
  - id: manual-lp-struct
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/lp_structural.md
    title: "Structural Local Projections manual"
  - id: api-multivariate
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/multivariate.md
    title: "Multivariate Time Series API reference"
---

Local Projections (Jorda 2005) estimate dynamic impulse responses directly at each horizon $h = 0, 1, \dots, H$ by projecting future outcomes $y_{t+h}$ onto date-$t$ shocks and predetermined lag controls without iterating a parametric VAR lag polynomial.[^manual-lp-std] In `src/multivariate/lp`, `estimate_lp` (along with `estimate_lp_multi`, `estimate_lp_cholesky`, `estimate_lp_gmm`, and `compare_var_lp`) pairs rank-1 Gram-matrix downdating with horizon-aware Newey-West HAC covariance (`max(optimal_bandwidth_andrews, h + 1)`), Montiel Olea-Plagborg-Moller lag-augmented Eicker-Huber-White inference (`cov_type=:white`), Driscoll-Kraay covariance, and direct multi-step scenario `forecast` (`LPForecast`, evaluating the forecast-origin shock $\hat{\beta}_h s_T$ alongside predetermined controls and the causal shock-path convolution, with `:analytical` or parameter-perturbation residual-resampling `:bootstrap` bands).[^src-lp][^manual-lp-std]

Five specialized extensions cover identification, regularization, nonlinearity, discrete policy interventions, and full structural systems.[^api-multivariate] `estimate_lp_iv` estimates Stock-Watson 2SLS local projections paired with HAR-robust `montiel_olea_pflueger_f`, weak-IV-robust `lp_iv_ar_band`, `test_weak_instruments`, and `test_sargan`;[^manual-lp-iv] `estimate_smooth_lp` projects horizon coefficients onto a penalized `BSplineBasis` (`bspline_basis`, `cross_validate_lambda`, `compare_smooth_lp`) while propagating the full cross-horizon overlapping-HAC covariance matrix;[^manual-lp-smooth] `estimate_state_lp` estimates Auerbach-Gorodnichenko regime-dependent responses weighted by a predetermined lagged `StateTransition` (`logistic_transition`, `exponential_transition`, `indicator_transition`, `estimate_transition_params`, `test_regime_difference`);[^manual-lp-state] `estimate_propensity_lp` and `estimate_doubly_robust_lp` implement Angrist-Jorda-Kuersteiner trimmed IPW and doubly robust AIPW dynamic treatment effects (`PropensityScoreConfig`, `inverse_propensity_weights`, `propensity_diagnostics`);[^manual-lp-prop] and `estimate_structural_lp` combines any [economic](svar-economic.md) or [statistical SVAR](svar-statistical.md) shock rotation with direct projections to support multi-shock `irf`, Gorodnichenko-Lee bias-corrected `fevd` (`LPFEVD`), `historical_decomposition`, and `forecast`.[^manual-lp-struct]

All LP estimators subtype `AbstractLPModel <: StatsAPI.RegressionModel` (or `StructuralLP <: AbstractFrequentistResult`) and support `irf`, `report`, `plot_result` (including `plot_result(::MontielOleaPfluegerF)` comparing effective vs. naive $F$-statistics against the worst-case bias critical value at `tau`), and `save_model`, while `cumulative_irf` applies directly to `LPModel` or returned `LPImpulseResponse`/`ImpulseResponse` objects (see [innovation accounting](innovation-accounting.md)), and `long_table`/tidy `Tables.jl` extraction applies to `StructuralLP`, `LPModel` (extracting diagonal `Vh[var_idx, var_idx]` standard errors for joint covariance matrices), `MontielOleaPfluegerF`, `LPIVARBand`, `LPImpulseResponse`, `LPFEVD` (reporting raw `proportions` and centering bootstrap intervals on raw estimates when `bias_correct=false`), and `LPForecast` (mapping `response_vars` onto `varnames`).[^api-multivariate] Note that `estimate_state_lp` lags the transition variable $F(z_{t-1})$ by one period to prevent contemporaneous shock feedback into regime weights (and `estimate_state_lp`/`estimate_transition_params` preserve `Float32` precision via `float(promote_type(...))`), `estimate_propensity_score`/`estimate_propensity_lp`/`estimate_doubly_robust_lp` strictly validate binary `{0, 1}` or `Bool` treatment vectors (throwing `ArgumentError` on `NaN`, `Inf`, or non-binary entries) and `0 <= lower < upper <= 1` `trimming` bounds, and LP estimators require effective sample size $T_{\mathrm{obs}} - \mathrm{lags} - H > k$ at the longest horizon `H` (strictly exceeding the regressor count `k`, e.g. `2 + length(control_vars) * lags` in `estimate_lp`, throwing `SpecificationError` on shorter samples).[^manual-lp-std][^manual-lp-state][^manual-lp-prop]

# Functions and types

## Core linear, structural, and GMM local projections

| Symbol | Signature / Definition | Role |
|---|---|---|
| [AbstractLPModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/types.jl) | `abstract type AbstractLPModel <: StatsAPI.RegressionModel end` | Abstract supertype for `LPModel`, `LPIVModel`, `SmoothLPModel`, `StateLPModel`, and `PropensityLPModel`. |
| [AbstractLPImpulseResponse](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/types.jl) | `abstract type AbstractLPImpulseResponse <: AbstractImpulseResponse end` | Abstract supertype for impulse response containers returned by Local Projection models. |
| [LPModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/types.jl) | `struct LPModel{T<:AbstractFloat} <: AbstractLPModel` | Standard OLS Local Projection fit storing `Y`, `shock_var`, `response_vars`, `horizon`, `lags`, horizon-wise `B`, `residuals`, `vcov`, `T_eff`, `cov_estimator`, `varnames`, and `dates`. |
| [LPImpulseResponse](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/types.jl) | `struct LPImpulseResponse{T<:AbstractFloat} <: AbstractLPImpulseResponse` | Single-shock LP impulse response container holding `((H + 1) × n_resp)` `values`, `ci_lower`, `ci_upper`, `se`, `horizon`, `response_vars`, `shock_var`, `cov_type`, and `conf_level`. |
| [LPForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/types.jl) | `struct LPForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` | Direct multi-step LP conditional forecast along `shock_path` storing `forecast`, `ci_lower`, `ci_upper`, `se`, `horizon`, `response_vars`, `shock_var`, and `ci_method`. |
| [StructuralLP](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/types.jl) | `struct StructuralLP{T<:AbstractFloat} <: AbstractFrequentistResult` | Plagborg-Moller-Wolf multi-shock structural LP system storing `(H + 1) × n × n` `irf::ImpulseResponse`, `structural_shocks`, auxiliary `var_model`, `Q`, `method`, `se`, `lp_models`, and `manifest`. |
| [LPFEVD](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/types.jl) | `struct LPFEVD{T<:AbstractFloat} <: AbstractFEVD` | Gorodnichenko-Lee LP variance decomposition storing `(n × n × H)` raw `proportions`, VAR-bootstrap `bias_corrected` shares (equals `proportions` when `bias_correct=false`, with CIs centered on the reported estimate), `se`, `ci_lower`, `ci_upper`, and `method` (`:r2`, `:lp_a`, `:lp_b`). |
| [estimate_lp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/core.jl) | `estimate_lp(Y, shock_var::Int, horizon::Int; lags::Int=4, response_vars=collect(1:size(Y, 2)), control_vars=collect(1:size(Y, 2)), cov_type::Symbol=:newey_west, bandwidth::Int=0, conf_level::Real=0.68, varnames=..., dates=nothing) -> LPModel` | Estimate horizon-by-horizon linear OLS local projections for `h = 0:horizon` with `:newey_west`, `:white`, or `:driscoll_kraay` covariance. |
| [estimate_lp_multi](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/core.jl) | `estimate_lp_multi(Y, shock_vars::Vector{Int}, horizon::Int; kwargs...) -> Vector{LPModel}` | Estimate separate `LPModel` objects for each impulse column index in `shock_vars`. |
| [estimate_lp_cholesky](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/core.jl) | `estimate_lp_cholesky(Y, horizon::Int; lags::Int=4, cov_type::Symbol=:newey_west, dates=nothing, kwargs...) -> Vector{LPModel}` | Orthogonalize innovations recursively via auxiliary VAR Cholesky factorization and estimate direct LP projections for each shock. |
| [estimate_structural_lp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/core.jl) | `estimate_structural_lp(Y, horizon::Int; method::Symbol=:cholesky, lags::Int=4, var_lags=nothing, cov_type::Symbol=:newey_west, conf_level::Real=0.68, ci_method::Symbol=:analytical, n_boot::Int=200, check_func=nothing, narrative_check=nothing, max_draws::Int=1000, transition_var=nothing, regime_indicator=nothing, varnames=..., shock_names=nothing, dates=nothing, seed=nothing, rng=Random.default_rng()) -> StructuralLP` | Extract orthogonalized structural shocks from an auxiliary VAR under `method` and fit a complete multi-shock `StructuralLP` system (with optional VAR residual sieve/wild `:bootstrap` CIs). |
| [cholesky_factor](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/svar/identification.jl) | `cholesky_factor(model::VARModel{T}) -> Matrix{T}` | Compute the stabilized lower-triangular Cholesky factor $L$ of reduced-form innovation covariance $\Sigma_u = L L'$ (defined in `svar/identification.jl`, reused by `estimate_lp_cholesky`). |
| [compare_var_lp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/core.jl) | `compare_var_lp(Y::AbstractMatrix{T}, horizon::Int; lags::Int=4) -> NamedTuple` | Fit both a Cholesky SVAR and Cholesky-orthogonalized Local Projections on `Y` and return `(var_irf, lp_irf, difference)`. |
| [lp_gmm_moments](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/gmm.jl) | `lp_gmm_moments(Y::AbstractMatrix{T}, shock_var::Int, h::Int, theta, lags::Int; response_var::Int=shock_var) -> Matrix{T}` | Evaluate the `(T_eff × k)` horizon-`h` orthogonality moment matrix $X_h \odot e_{t+h}(\theta)$ for GMM local projection estimation. |
| [estimate_lp_gmm](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/gmm.jl) | `estimate_lp_gmm(Y, shock_var::Int, horizon::Int; response_var::Int=shock_var, lags::Int=4, weighting::Symbol=:two_step, hac::Bool=true, bandwidth::Int=0) -> Vector{GMMModel}` | Estimate horizon-by-horizon local projections via two-step or iterated HAC-weighted GMM returning one `GMMModel` per horizon `0:horizon`. |

## Instrumental-variable, smooth, state-dependent, and propensity-score variants

| Symbol | Signature / Definition | Role |
|---|---|---|
| [LPIVModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/types_variants.jl) | `struct LPIVModel{T<:AbstractFloat} <: AbstractLPModel` | Stock-Watson 2SLS Local Projection fit storing `Y`, `shock_var`, `response_vars`, `instruments`, `horizon`, `lags`, `B`, `residuals`, `vcov`, `first_stage_F`, and `first_stage_coef`. |
| [MontielOleaPfluegerF](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/weak_iv.jl) | `struct MontielOleaPfluegerF{T<:AbstractFloat}` | HAR-robust Montiel Olea-Pflueger effective first-stage $F$ diagnostic storing `f_effective`, `critical_value`, worst-case bias target `tau`, `weak::Bool`, `n_instruments`, `bandwidth`, and `f_naive` (supports `plot_result`, `refs`, and `Tables.jl`). |
| [LPIVARBand](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/weak_iv.jl) | `struct LPIVARBand{T<:AbstractFloat}` | Weak-IV-robust Anderson-Rubin confidence set container (shared by `lp_iv_ar_band` and `proxy_ar_band`) storing `lower`/`upper` envelopes, component `sets`, `bounded`, `is_empty`, and Wald bounds. |
| [BSplineBasis](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/types_variants.jl) | `struct BSplineBasis{T<:AbstractFloat}` | Clamped B-spline basis container storing polynomial `degree`, `n_interior_knots`, `knots`, evaluated `basis_matrix`, and `horizons`. |
| [SmoothLPModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/types_variants.jl) | `struct SmoothLPModel{T<:AbstractFloat} <: AbstractLPModel` | Barnichon-Brownlees penalized B-spline Smooth LP storing `spline_basis`, spline weights `theta`, cross-horizon-HAC `vcov_theta`, `lambda`, smoothed `irf_values`, and `irf_se`. |
| [StateTransition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/types_variants.jl) | `StateTransition(state_var::AbstractVector{T}, gamma::Real, threshold::Real, method::Symbol=:logistic)` | Smooth regime transition container holding `state_var`, curvature `gamma`, `threshold`, `method`, and evaluated `F_values` in `[0, 1]`. |
| [StateLPModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/types_variants.jl) | `struct StateLPModel{T<:AbstractFloat} <: AbstractLPModel` | Auerbach-Gorodnichenko State-Dependent LP storing `state::StateTransition`, `B_expansion`, `B_recession`, `vcov_expansion`, `vcov_recession`, and cross-regime `vcov_diff`. |
| [PropensityScoreConfig](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/types_variants.jl) | `PropensityScoreConfig(; method::Symbol=:logit, trimming=(0.01, 0.99), normalize::Bool=true)` | Propensity-score estimation and Hajek IPW configuration specifying `:logit`/`:probit` link, score clamping `trimming`, and within-group `normalize`. |
| [PropensityLPModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/types_variants.jl) | `struct PropensityLPModel{T<:AbstractFloat} <: AbstractLPModel` | Angrist-Jorda-Kuersteiner Propensity LP fit storing binary `treatment`, `covariates`, `propensity_scores`, `ipw_weights`, dynamic `ate`, `ate_se`, `config`, and `estimator` (`:ipw` or `:doubly_robust`). |
| [estimate_lp_iv](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/iv.jl) | `estimate_lp_iv(Y, shock_var::Int, instruments::AbstractMatrix, horizon::Int; lags::Int=4, response_vars=collect(1:size(Y, 2)), cov_type::Symbol=:newey_west, bandwidth::Int=0, varnames=..., dates=nothing) -> LPIVModel` | Fit horizon-by-horizon 2SLS local projections instrumenting endogenous `shock_var` with external `instruments`. |
| [montiel_olea_pflueger_f](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/weak_iv.jl) | `montiel_olea_pflueger_f(model::LPIVModel; tau::Real=0.10, bandwidth::Int=0) -> MontielOleaPfluegerF` | Compute the HAR-robust Montiel Olea-Pflueger effective first-stage $F$-statistic and Patnaik simplified critical value at relative bias target `tau`. |
| [lp_iv_ar_band](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/weak_iv.jl) | `lp_iv_ar_band(model::LPIVModel; conf_level::Real=0.68, n_grid::Int=401, span::Real=20, bandwidth::Int=0, responses=nothing) -> LPIVARBand` | Invert the horizon-wise HAR-robust Anderson-Rubin statistic over a `n_grid`-point search grid to form weak-IV-robust confidence sets. |
| [test_weak_instruments](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/iv.jl) | `test_weak_instruments(model_or_F_stats; threshold::Real=10.0) -> NamedTuple` | Screen first-stage $F$-statistics across horizons against `threshold` (default Staiger-Stock `10.0`) and flag weak horizons. |
| [test_sargan](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/iv.jl) | `test_sargan(model::LPIVModel, h::Int; response=nothing) -> NamedTuple` | Compute the HAR-robust Hansen / Sargan-Hansen $J$ overidentification test at horizon `h` (joint 2-step system test when `response === nothing`) for `size(model.instruments, 2) > 1`. |
| [bspline_basis](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/smooth.jl) | `bspline_basis(horizons::AbstractVector{<:Real}, degree::Int, n_interior_knots::Int; T::Type{<:AbstractFloat}=Float64) -> BSplineBasis{T}` | Build a clamped B-spline basis of polynomial `degree` with `n_interior_knots` interior knots evaluated across `horizons`. |
| [estimate_smooth_lp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/smooth.jl) | `estimate_smooth_lp(Y, shock_var::Int, horizon::Int; degree::Int=3, n_knots::Int=4, lambda::Real=zero(T), lags::Int=4, response_vars=collect(1:size(Y, 2)), cov_type::Symbol=:newey_west, bandwidth::Int=0, varnames=..., dates=nothing) -> SmoothLPModel` | Fit a penalized B-spline Smooth Local Projection with finite non-negative second-difference roughness penalty `lambda` and full cross-horizon HAC standard errors. |
| [cross_validate_lambda](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/smooth.jl) | `cross_validate_lambda(Y, shock_var::Int, horizon::Int; lambda_grid=10.0 .^ (-4:0.5:2), k_folds::Int=5, kwargs...) -> AbstractFloat` | Select the optimal B-spline roughness penalty `lambda` via contiguous `k_folds` blocked cross-validation. |
| [compare_smooth_lp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/smooth.jl) | `compare_smooth_lp(Y, shock_var::Int, horizon::Int; lambda::Real=1.0, kwargs...) -> NamedTuple` | Fit standard unpenalized `LPModel` and penalized `SmoothLPModel` side-by-side and report their IRFs and variance-reduction ratio. |
| [logistic_transition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/state.jl) | `logistic_transition(z, gamma::Real, c::Real)` | Evaluate the smooth logistic state weight $F(z) = (1 + \exp(-\gamma(z - c)))^{-1}$ on scalar or vector `z`. |
| [exponential_transition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/state.jl) | `exponential_transition(z::AbstractVector{T}, gamma::Real, c::Real) -> Vector{T}` | Evaluate the symmetric exponential state weight $F(z) = 1 - \exp(-\gamma(z - c)^2)$ on `z`. |
| [indicator_transition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/state.jl) | `indicator_transition(z::AbstractVector{T}, c::Real) -> Vector{T}` | Evaluate the sharp threshold indicator weight $\mathbf{1}\{z \ge c\}$ as a floating-point vector in `{0.0, 1.0}`. |
| [estimate_transition_params](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/state.jl) | `estimate_transition_params(Y, shock_var::Int, state_var::AbstractVector; method::Symbol=:nlls, gamma_init::Real=1.5, lags::Int=4, c_init=:median, fix_gamma=nothing, fix_c=nothing) -> NamedTuple` | Estimate logistic curvature `gamma` and cutoff `threshold` via horizon-zero nonlinear least squares (`:nlls`). |
| [estimate_state_lp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/state.jl) | `estimate_state_lp(Y, shock_var::Int, state_var::AbstractVector, horizon::Int; gamma=:estimate, threshold=:estimate, lags::Int=4, response_vars=collect(1:size(Y, 2)), cov_type::Symbol=:newey_west, bandwidth::Int=0, varnames=..., dates=nothing) -> StateLPModel` | Estimate smooth-transition expansion and recession local projections interacted with lagged $F(z_{t-1})$ and $1 - F(z_{t-1})$. |
| [test_regime_difference](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/state.jl) | `test_regime_difference(model::StateLPModel; h=nothing) -> NamedTuple` | Compute joint-HAC Wald $t$-statistics and two-sided p-values testing $H_0: \beta_h^E = \beta_h^R$ at horizon `h` or across `0:model.horizon`. |
| [inverse_propensity_weights](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/propensity.jl) | `inverse_propensity_weights(treatment::AbstractVector{Bool}, propensity::AbstractVector{T}; trimming=(0.01, 0.99), normalize::Bool=true) -> Vector{T}` | Compute clamped Horvitz-Thompson (`normalize=false`) or Hajek (`normalize=true`) inverse propensity weights from binary `treatment` and `propensity` scores. |
| [estimate_propensity_lp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/propensity.jl) | `estimate_propensity_lp(Y, treatment::AbstractVector, covariates::AbstractMatrix, horizon::Int; ps_method::Symbol=:logit, trimming=(0.01, 0.99), lags::Int=4, response_vars=collect(1:size(Y, 2)), cov_type::Symbol=:newey_west, bandwidth::Int=0, varnames=..., dates=nothing) -> PropensityLPModel` | Estimate dynamic average treatment effects across `0:horizon` via trimmed inverse-propensity-weighted local projections (`estimator=:ipw`). |
| [estimate_doubly_robust_lp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/propensity.jl) | `estimate_doubly_robust_lp(Y, treatment::AbstractVector, covariates::AbstractMatrix, horizon::Int; ps_method::Symbol=:logit, trimming=(0.01, 0.99), lags::Int=4, response_vars=collect(1:size(Y, 2)), cov_type::Symbol=:newey_west, bandwidth::Int=0, varnames=..., dates=nothing) -> PropensityLPModel` | Estimate doubly robust AIPW dynamic average treatment effects combining regime outcome regressions with IPW residual corrections (`estimator=:doubly_robust`). |
| [propensity_diagnostics](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/lp/propensity.jl) | `propensity_diagnostics(model::PropensityLPModel) -> NamedTuple` | Report treated/control propensity quantiles, overlap support shares, effective sample sizes, and raw vs IPW-weighted covariate balance SMDs. |

# Examples

```julia
using MacroEconometricModels

mp = load_example(:mp_shocks)
win = 37:192
Y_mp = mp.data[win, 1:4]
Z_rr = reshape(mp.data[win, 5], :, 1)
vnames = ["ygap", "infl", "ffr", "lpcom"]

# 2SLS LP-IV with HAR-robust Montiel Olea-Pflueger F and Anderson-Rubin bands
lp_iv = estimate_lp_iv(Y_mp, 3, Z_rr, 8; lags=4, varnames=vnames)
report(montiel_olea_pflueger_f(lp_iv; tau=0.10))
ar_b = lp_iv_ar_band(lp_iv; conf_level=0.68, n_grid=121, responses=[1, 2])
report(ar_b)

# Multi-shock Structural LP and Gorodnichenko-Lee bias-corrected LP-FEVD
slp = estimate_structural_lp(Y_mp[:, 1:3], 8; method=:cholesky, lags=2,
                             varnames=["ygap", "infl", "ffr"],
                             shock_names=["demand", "supply", "monetary"])
fv_lp = fevd(slp, 8; method=:r2, bias_correct=true, n_boot=30, seed=303)
report(fv_lp)
```

# See also

* [Economic SVAR Identification](svar-economic.md) - `identify_proxy`, `proxy_ar_band`, and SVAR rotation schemes bridged by `estimate_structural_lp`.
* [Structural Innovation Accounting](innovation-accounting.md) - `irf`, `cumulative_irf`, `fevd`, and `historical_decomposition` across LP and VAR models.
* [Causal Inference: DiD and RDD](../regression/causal.md) - panel event-study local projections (`estimate_did_lp`) and staggered Difference-in-Differences.
* [Discrete Choice and RI Logit](../regression/discrete-choice.md) - binary logit/probit models underlying `estimate_propensity_score` and `PropensityScoreConfig`.
* [Kalman, Optimization, and HAC Kernels](../infrastructure/numerical-kernels.md) - Andrews automatic bandwidth and Newey-West/White/Driscoll-Kraay covariance estimators.

[^src-lp]: MacroEconometricModels.jl src/multivariate/lp source
[^manual-lp-std]: Linear Local Projections manual
[^manual-lp-iv]: Instrumental Variable Local Projections manual
[^manual-lp-smooth]: Smooth Local Projections manual
[^manual-lp-state]: State-Dependent Local Projections manual
[^manual-lp-prop]: Propensity-Score Local Projections manual
[^manual-lp-struct]: Structural Local Projections manual
[^api-multivariate]: Multivariate Time Series API reference
