---
type: Feature
title: "FAVAR and Mixed-Frequency Nowcasting"
description: "Two-step, Bayesian Gibbs, and Variational-Bayes Quantile Factor-Augmented VARs paired with mixed-frequency DFM, empirical-Bayes BVAR, and pairwise bridge-equation nowcasting and Banbura-Modugno vintage news decompositions."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/multivariate/nowcast
tags: [favar, quantile-favar, nowcasting, ragged-edge, mixed-frequency, bridge-equations, nowcast-news]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:01:04Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:23:46Z" }
sources:
  - id: src-nowcast
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/multivariate/nowcast
    title: "MacroEconometricModels.jl src/multivariate/nowcast source"
  - id: src-favar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/multivariate/favar
    title: "MacroEconometricModels.jl src/multivariate/favar source"
  - id: manual-favar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/favar.md
    title: "Factor-Augmented VAR manual"
  - id: manual-nc-dfm
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/nowcast_dfm.md
    title: "Dynamic Factor Nowcasting manual"
  - id: manual-nc-bvar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/nowcast_bvar.md
    title: "Mixed-Frequency BVAR Nowcasting manual"
  - id: manual-nc-bridge
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/nowcast_bridge.md
    title: "Bridge Equation Nowcasting manual"
  - id: manual-nc-news
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/nowcast_news.md
    title: "Nowcast News Decomposition manual"
  - id: api-multivariate
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/multivariate.md
    title: "Multivariate Time Series API reference"
---

`src/multivariate/favar` and `src/multivariate/nowcast` connect broad macroeconomic indicator panels to policy analysis and real-time ragged-edge GDP tracking.[^src-favar][^src-nowcast] Following Bernanke, Boivin, and Eliasz (2005), `estimate_favar` embeds $r$ purged latent factors alongside observed policy or key series inside a joint `VAR(p)` via either two-step slow-factor PCA purging (`method=:two_step`, `FAVARModel`) or single-step Carter-Kohn FFBS Gibbs sampling (`method=:bayesian`, `BayesianFAVARPosterior`), while `estimate_qfavar` generalizes the system to Korobilis-Schroder Quantile FAVARs across quantile grids via two-step QFM-QVAR (`QuantileFAVAR`) or Asymmetric Laplace Coordinate Ascent Variational Inference with Minnesota-Horseshoe shrinkage (`method=:vb`, `VBQuantileFAVARPosterior`).[^manual-favar]

For real-time mixed-frequency panels stacking $n_M$ monthly indicators ahead of $n_Q$ quarterly series with `NaN` in non-quarter months and asynchronous publication lags (readily assembled via `align_data` in [reversible transforms](../data/transforms.md)), three dedicated nowcasting engines are provided: `estimate_nowcast_dfm` (Banbura-Modugno EM state-space DFM with Mariano-Murasawa `[1, 2, 3, 2, 1]` temporal aggregation, AR(1) or i.i.d. idiosyncratic errors, and optional binary sectoral `blocks`), `estimate_nowcast_bvar` (Cimadomo et al. monthly Large BVAR with empirical-Bayes `:conjugate` GLP or `:litterman` cross-variable shrinkage smoothed through a missing-data companion Kalman smoother), and `estimate_nowcast_bridge` (median combination of ridge-stabilized pairwise monthly-to-quarterly OLS bridge equations).[^manual-nc-dfm][^manual-nc-bvar][^manual-nc-bridge]

`FAVARModel` converts to a core `VARModel` via `to_var` and dispatches to [innovation accounting](innovation-accounting.md) (`irf` and `forecast` in `space=:factor` or `space=:panel`, plus `fevd` and `historical_decomposition`). `BayesianFAVARPosterior` implements `irf` (`space=:factor`/`:panel`), `fevd`, `historical_decomposition`, and posterior predictive `forecast` (`BVARForecast` in `space=:factor` or `space=:panel`, propagating joint `(B_draws, Sigma_draws, factor_draws)` and loading uncertainty while skipping non-stationary draws), while `QuantileFAVAR` and `VBQuantileFAVARPosterior` implement `irf` and `forecast` (defaulting to `space=:panel`, or `space=:factor`; `uncertainty_bounds(::VBQuantileFAVARPosterior; conf_level=...)` returns per-quantile posterior-draw credible matrix bounds).[^manual-favar][^api-multivariate] All nowcast models dispatch to `nowcast` (`NowcastResult`, also overloaded for Wiener-Kolmogorov ragged-edge projection on `GeneralizedDynamicFactorModel` in [factor models](factors.md)), `plot_result` (directly on `NowcastDFM` with `:overview`/`:heatmap`/`:contributions`, `NowcastBVAR` and `NowcastBridge` with `:overview`/`:heatmap`, and `plot_result(::NowcastResult; view=:contributions)` accumulating all 5 Mariano-Murasawa lags aligned to quarter-end), and `forecast` (`NowcastForecast`, `forecast_horizon`), while `nowcast_news` attributes vintage-to-vintage nowcast revisions on `NowcastDFM` and `NowcastBVAR` into exact additive contributions from new releases (`impact_news`), historical revisions (`impact_revision`), and parameter updates (`impact_reestimation`).[^manual-nc-news] Note that `estimate_nowcast_bvar` forbids `theta_cross0` under `prior=:conjugate` because NIW dummy conjugacy ties cross-variable variance ratios to $\Sigma$.[^manual-nc-bvar]

# Functions and types

## Factor-Augmented VAR and Quantile FAVAR

| Symbol | Signature / Definition | Role |
|---|---|---|
| [FAVARModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/favar/types.jl) | `struct FAVARModel{T<:AbstractFloat} <: AbstractVARModel` | Two-step Bernanke-Boivin-Eliasz FAVAR storing core `VAR(p)` matrices (`Y`, `B`, `U`, `Sigma`), `X_panel`, `Y_key_indices`, purged `factors`, `loadings`, direct `Lambda_y`, and `factor_model`. |
| [BayesianFAVARPosterior](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/favar/types.jl) | `struct BayesianFAVARPosterior{T<:AbstractFloat} <: AbstractBayesianResult` | Single-step Carter-Kohn Gibbs FAVAR posterior storing `B_draws`, `Sigma_draws`, `factor_draws`, `loadings_draws`, `lambda_y_draws`, `X_panel`, `Y_key_indices`, and `manifest` (supports `forecast(post, h; space=:factor/:panel, ...)`). |
| [QuantileFAVAR](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/favar/qfavar.jl) | `struct QuantileFAVAR{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Two-step Quantile FAVAR storing recursive `qvar::QuantileVARModel`, per-quantile `factors_list`, `loadings_list`, `lambda_y_list`, `qfm_models`, `taus`, and `manifest`. |
| [VBQuantileFAVARPosterior](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/favar/qfavar.jl) | `struct VBQuantileFAVARPosterior{T<:AbstractFloat} <: AbstractBayesianResult` | Variational Bayes Quantile FAVAR posterior storing `qvar`, variational posterior means/covariances, `A0_draws`, `B_draws`, `loadings_draws`, `lambda_y_draws`, `vb_converged`, and `manifest` (draw-based `uncertainty_bounds` when each quantile has `>= 2` draws). |
| [estimate_favar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/favar/estimation.jl) | `estimate_favar(X, Y_key_or_indices, r::Int, p::Int; method::Symbol=:two_step, panel_varnames=nothing, slow_indices=nothing, n_draws::Int=5000, burnin::Int=1000, dates=nothing, seed=nothing, rng=Random.default_rng())` | Fit a two-step PCA-purged `FAVARModel` (`:two_step`) or single-step FFBS Gibbs `BayesianFAVARPosterior` (`:bayesian`, honoring `slow_indices` anchor/zero-`Λ_y` restrictions and literal `burnin = 0`, requiring `n_draws >= 1` and `burnin >= 0`) with `r` latent factors and `p` lags. |
| [forecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/favar/forecast.jl) | `forecast(post::BayesianFAVARPosterior{T}, h::Int; space::Symbol=:factor, n_draws=nothing, conf_level=0.68, point_estimate::Symbol=:mean, central=nothing, store_draws::Bool=false, rng=Random.default_rng(), seed=nothing) -> BVARForecast{T}` | Simulate `h`-step Bayesian FAVAR posterior predictive paths in factor/key (`:factor`) or full-panel (`:panel`) space, throwing `ConvergenceError` if all draws are non-stationary. |
| [estimate_qfavar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/favar/qfavar.jl) | `estimate_qfavar(X_panel, Y_key_or_indices, r::Int, p::Int, taus=[0.10, 0.50, 0.90]; method::Symbol=:two_step, standardize::Bool=true, panel_varnames=nothing, key_names=nothing, cov_type::Symbol=:none, vb_maxiter::Int=100, vb_tol::Real=1e-4, n_draws::Int=200, rng=Random.default_rng(), seed=nothing)` | Estimate a Quantile FAVAR across `taus` via two-step QFM+QVAR (`:two_step`) or Asymmetric Laplace CAVI with Minnesota-Horseshoe shrinkage (`:vb`). |
| [to_var](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/favar/types.jl) | `to_var(m::Union{FAVARModel,VECMModel}) -> VARModel` | Convert the core factor-policy block of a `FAVARModel` (or reduced-rank `VECMModel`) into an equivalent levels `VARModel`. |
| [nlags](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/favar/qfavar.jl) | `nlags(m) -> Int` | Return the autoregressive lag order `p` across `QuantileFAVAR`, `VBQuantileFAVARPosterior`, `FAVARModel`, `VARModel`, `QuantileVARModel`, `VECMModel`, `LPModel`, and LMS/Lanne-Luoto SVARs. |
| [ncoefs](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/favar/qfavar.jl) | `ncoefs(m) -> Int` | Return the per-equation lag-and-intercept regressor count (`1 + nvars(m) * m.p` for VAR, QVAR, FAVAR, `BayesianFAVARPosterior`, `QuantileFAVAR`, and `VBQuantileFAVARPosterior`; `rank + n*(p-1) + det_terms` for `VECMModel`). |

## Mixed-frequency nowcasting and vintage news decomposition

| Symbol | Signature / Definition | Role |
|---|---|---|
| [NowcastDFM](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/nowcast/types.jl) | `struct NowcastDFM{T<:AbstractFloat} <: AbstractNowcastModel` | Mixed-frequency EM state-space DFM storing Kalman-smoothed panel `X_sm`, factors `F`, state-space matrices `(C, A, Q, R)`, `r`, `p`, `blocks`, `nM`, `nQ`, `idio`, `loglik`, and `converged` (direct `plot_result` supports `:overview`, `:heatmap`, `:contributions`). |
| [NowcastBVAR](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/nowcast/types.jl) | `struct NowcastBVAR{T<:AbstractFloat} <: AbstractNowcastModel` | Mixed-frequency empirical-Bayes BVAR storing smoothed panel `X_sm`, posterior mode `(beta, sigma)`, optimized `(lambda, theta, miu, alpha, theta_cross)`, `prior`, `lags`, `loglik`, and `converged` (direct `plot_result` supports `:overview`, `:heatmap`). |
| [NowcastBridge](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/nowcast/types.jl) | `struct NowcastBridge{T<:AbstractFloat} <: AbstractNowcastModel` | Pairwise monthly-to-quarterly bridge combination storing interpolated `X_sm`, median `Y_nowcast`, per-pair `Y_individual`, `n_equations`, `coefficients`, `nM`, `nQ`, `lagM`, `lagQ`, and `lagY` (direct `plot_result` supports `:overview`, `:heatmap`). |
| [NowcastResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/nowcast/types.jl) | `struct NowcastResult{T<:AbstractFloat}` | Real-time target nowcast summary storing `model`, smoothed panel `X_sm`, `target_index`, current-quarter `nowcast`, next-quarter `forecast`, `method`, and `dates`. |
| [NowcastForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/nowcast/types.jl) | `struct NowcastForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` | Multi-step forecast container returned by `forecast(::AbstractNowcastModel, h)` storing `values` (vector or matrix), horizon `h`, `target_var`, `varnames`, `dates`, and `frequency`. |
| [NowcastNews](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/nowcast/types.jl) | `struct NowcastNews{T<:AbstractFloat}` | Banbura-Modugno vintage revision attribution storing `old_nowcast`, `new_nowcast`, per-release `impact_news`, `impact_revision`, `impact_reestimation`, `group_impacts`, and `group_names`. |
| [estimate_nowcast_dfm](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/nowcast/dfm.jl) | `estimate_nowcast_dfm(Y, nM::Int, nQ::Int; r::Int=2, p::Int=1, idio::Symbol=:ar1, blocks=nothing, max_iter::Int=100, tol=nothing, dates=nothing, varnames=nothing) -> NowcastDFM` | Fit a mixed-frequency state-space DFM (`nM` monthly columns followed by `nQ` quarterly columns) by missing-data Kalman-smoother EM. |
| [estimate_nowcast_bvar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/nowcast/bvar_nowcast.jl) | `estimate_nowcast_bvar(Y, nM::Int, nQ::Int; lags::Int=5, tol=nothing, max_iter=nothing, lambda0::Real=0.2, theta0::Real=1.0, miu0::Real=1.0, alpha0::Real=2.0, prior::Symbol=:conjugate, theta_cross0=nothing, dates=nothing, varnames=nothing) -> NowcastBVAR` | Fit a mixed-frequency Large BVAR with Nelder-Mead marginal-likelihood hyperparameter selection (`:conjugate` or `:litterman`) and companion Kalman smoothing. |
| [estimate_nowcast_bridge](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/nowcast/bridge.jl) | `estimate_nowcast_bridge(Y, nM::Int, nQ::Int; lagM::Int=1, lagQ::Int=1, lagY::Int=1, dates=nothing, varnames=nothing) -> NowcastBridge` | Fit pairwise ridge-stabilized OLS bridge regressions from partial-quarter monthly averages to quarterly targets and combine via cross-equation median. |
| [nowcast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/factor/generalized.jl) | `nowcast(model::AbstractNowcastModel; target_var=nothing) -> NowcastResult` / `nowcast(gdfm::GeneralizedDynamicFactorModel, X_ragged, h::Int=0; n_lags::Int=2, dates=nothing) -> GDFMNowcastResult` | Extract real-time current-quarter nowcast and next-quarter forecast from `NowcastDFM`, `NowcastBVAR`, or `NowcastBridge`, or run Wiener-Kolmogorov projection on `GeneralizedDynamicFactorModel`. |
| [nowcast_news](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/nowcast/news.jl) | `nowcast_news(model::Union{NowcastDFM,NowcastBVAR}, X_old::AbstractMatrix, X_new::AbstractMatrix, target_period; target_var::Int=size(X_new, 2), groups=nothing, group_names=nothing, dates=nothing, varnames=nothing) -> NowcastNews` | Decompose the nowcast update at `target_period` between vintages `X_old` and `X_new` into exact Kalman-weighted release news, historical data revisions, and re-estimation effects. |
| [forecast_horizon](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/nowcast/types.jl) | `forecast_horizon(f::NowcastForecast) -> Int` | Return the forecast step horizon `h` from `NowcastForecast` (and generically from all `AbstractForecastResult` types). |

# Examples

```julia
using MacroEconometricModels

md = load_example(:fred_md)
qd = load_example(:fred_qd)
m_cols = ["INDPRO", "PAYEMS", "MANEMP", "UNRATE", "RPI", "RETAILx"]
md_tr = apply_tcode(md[:, m_cols])["1990-01" => "2019-12", :]
qd_tr = apply_tcode(qd[:, ["GDPC1"]])["1990Q1" => "2019Q4", :]
panel_ts = align_data(md_tr, qd_tr; join=:left, target_frequency=Monthly, low_freq_anchor=:end)

Y_new = copy(to_matrix(panel_ts))
Y_new[:, [1, 2, 3, 5, 6]] .*= 1200.0; Y_new[:, 7] .*= 400.0
Y_new[end, 7] = NaN
Y_old = copy(Y_new); Y_old[end, 1:6] .= NaN

m_dfm = estimate_nowcast_dfm(Y_new, 6, 1; r=2, p=1, idio=:ar1, max_iter=200,
                             varnames=panel_ts.varnames, dates=panel_ts.dates)
report(nowcast(m_dfm))
news = nowcast_news(m_dfm, Y_old, Y_new, size(Y_new, 1); target_var=7)
report(news)
```

# See also

* [Factor Models and Growth-at-Risk](factors.md) - static PCA, state-space `DynamicFactorModel`, spectral `GeneralizedDynamicFactorModel`, and `QuantileFactorModel` building blocks.
* [Bayesian VAR, TVP-VAR, and Mixed-Frequency VAR](bvar.md) - full Gibbs posterior `estimate_mfvar` complementing posterior-mode `estimate_nowcast_bvar`.
* [Reversible Transformations and Frequency Alignment](../data/transforms.md) - `apply_tcode` and `align_data` for assembling mixed-frequency monthly/quarterly panels.
* [Outlier Detection and Missing-Data Imputation](../data/cleaning-imputation.md) - `balance_series` and `balance_panel` invoking DFM Kalman-smoother imputation.
* [MIDAS and Cointegrating Regression](../timeseries/midas-cointreg.md) - single-equation Mixed Data Sampling (`estimate_midas`) alternatives to state-space nowcasting.

[^src-nowcast]: MacroEconometricModels.jl src/multivariate/nowcast source
[^src-favar]: MacroEconometricModels.jl src/multivariate/favar source
[^manual-favar]: Factor-Augmented VAR manual
[^manual-nc-dfm]: Dynamic Factor Nowcasting manual
[^manual-nc-bvar]: Mixed-Frequency BVAR Nowcasting manual
[^manual-nc-bridge]: Bridge Equation Nowcasting manual
[^manual-nc-news]: Nowcast News Decomposition manual
[^api-multivariate]: Multivariate Time Series API reference
