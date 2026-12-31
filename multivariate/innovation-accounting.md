---
type: Feature
title: "Structural Innovation Accounting"
description: "Unified impulse response functions, cumulative responses, orthogonal and Pesaran-Shin generalized forecast-error variance decompositions, and additive historical shock decompositions across frequentist and Bayesian systems."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/multivariate/innovation
tags: [irf, fevd, generalized-fevd, historical-decomposition, bootstrap, innovation-accounting]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:01:04Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:23:46Z" }
sources:
  - id: src-innovation
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/multivariate/innovation
    title: "MacroEconometricModels.jl src/multivariate/innovation source"
  - id: manual-irf
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/impulse_responses.md
    title: "Impulse Response Analysis manual"
  - id: manual-fevd
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/variance_decomposition.md
    title: "Forecast Error Variance Decomposition manual"
  - id: manual-hd
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/historical_decomposition.md
    title: "Historical Shock Decomposition manual"
  - id: api-multivariate
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/multivariate.md
    title: "Multivariate Time Series API reference"
---

Structural innovation accounting provides three polymorphic post-estimation verbs—`irf`, `fevd` (with ordering-invariant `generalized_fevd`), and `historical_decomposition`—that dispatch across [VAR and QVAR](var.md), [BVAR, TVP-VAR, and MF-VAR](bvar.md), [VECM and SVEC](vecm.md), [Panel VAR](pvar.md), [SVARMA](svarma.md), [Local Projections](local-projections.md), [factor models](factors.md), [FAVAR](favar-nowcast.md), and solved [structural macroeconomic models](../structural/perturbation-abcd.md).[^src-innovation][^api-multivariate] Every identification rule registered in [economic](svar-economic.md) or [statistical SVAR identification](svar-statistical.md) (`:cholesky`, `:long_run`, `:ab`, `:sign`, `:narrative`, `:arias`, `:proxy`, `:max_share`, `:svec`, `:fastica`, `:nongaussian_ml`, `:markov_switching`, `:garch`, etc.) can be selected directly via the `method` keyword.[^manual-irf]

For uncertainty quantification, frequentist `irf` supports recursive-design residual bootstrap (`:iid`, `:wild` Rademacher/Mammen, or `:block` automatically upgraded for `:proxy`), Kilian bootstrap-after-bootstrap finite-sample bias correction (`bias_correct=true`), delta-method `:theoretical` bands, and joint `:bootstrap_x_rotations` set inference, with thread-count-invariant `Xoshiro` sub-seeding recorded in a `ReproManifest` verifiable via `reproduce` in [core runtime](../infrastructure/core-runtime.md).[^manual-irf] For closure-based `method=:sign` and `method=:narrative`, `BVARPosterior` `irf` and `fevd` apply Antolín-Díaz & Rubio-Ramírez (2018) importance-weighted posterior sampling (weighting each reduced-form draw by its Haar acceptance probability $\hat{\alpha}_s$, multiplied by $1/\hat{\omega}_s$ for `:narrative` with `n_narrative_sims=200`, and recording `_weights` and `_draw_indices` on `BayesianImpulseResponse`); structured `restrictions` with `method=:narrative` and `check_func === nothing` route through the Arias importance-weighted path, and frequentist set-identified `irf`/`fevd` forward `s.weights` for weighted quantiles (with `plot_result(::BayesianImpulseResponse)` using `_weights` when `stat=:mean` and falling back to the stored median when `_draws === nothing`).[^manual-irf][^manual-fevd] Crucially, `cumulative_irf`, set-identified `fevd`, and Bayesian/set-identified `historical_decomposition` evaluate nonlinear functionals **draw by draw** before summarizing (importance-weighted) quantiles so cross-horizon and cross-equation coherence is never broken by pointwise median mixing.[^manual-irf][^manual-fevd][^manual-hd]

All results integrate with `report`, `plot_result`, `long_table`, and `save_model`, and follow consistent tensor axis conventions: `ImpulseResponse` and `BayesianImpulseResponse` use `(horizon, variable, shock)` where index `1` is impact $h = 0$; `FEVD` and `BayesianFEVD` use `(variable, shock, horizon)` for $1:H$; and `HistoricalDecomposition` and `BayesianHistoricalDecomposition` use `(time, variable, shock)`.[^manual-irf][^manual-fevd][^manual-hd] Use `verify_decomposition` to confirm exact historical accounting additivity (note that `point_estimate=:mean` preserves additivity under expectation on `BayesianHistoricalDecomposition`, whereas pointwise medians do not sum identically to `actual`).[^manual-hd]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [ImpulseResponse](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/types.jl) | `struct ImpulseResponse{T<:AbstractFloat} <: AbstractImpulseResponse` | Frequentist or set-identified IRF container storing `(H × n × n)` `values`, `ci_lower`, `ci_upper`, `horizon`, `variables`, `shocks`, `ci_type`, optional `_draws`, and `manifest`. |
| [BayesianImpulseResponse](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/types.jl) | `struct BayesianImpulseResponse{T<:AbstractFloat} <: AbstractImpulseResponse` | Bayesian posterior IRF container storing `(H × n × n × q)` `quantiles`, `(H × n × n)` `point_estimate`, `quantile_levels`, `n_requested`, `n_effective`, and `n_failed`. |
| [FEVD](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/types.jl) | `struct FEVD{T<:AbstractFloat} <: AbstractFEVD` | Frequentist forecast-error variance decomposition storing `(n × n × H)` raw `decomposition` and variance-share `proportions`, `variables`, `shocks`, and `n_effective`. |
| [BayesianFEVD](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/var/types.jl) | `struct BayesianFEVD{T<:AbstractFloat} <: AbstractFEVD` | Bayesian posterior FEVD storing `(n × n × H × q)` `quantiles`, `(n × n × H)` `point_estimate`, `horizon`, `variables`, `shocks`, `quantile_levels`, and draw accounting. |
| [AbstractHistoricalDecomposition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/innovation/hd.jl) | `abstract type AbstractHistoricalDecomposition <: AbstractAnalysisResult end` | Abstract supertype shared by frequentist `HistoricalDecomposition` and posterior `BayesianHistoricalDecomposition`. |
| [HistoricalDecomposition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/innovation/hd.jl) | `struct HistoricalDecomposition{T<:AbstractFloat} <: AbstractHistoricalDecomposition` | Frequentist historical decomposition storing `(T_eff × n × n)` `contributions`, `initial_conditions`, `actual`, `shocks`, `T_eff`, `variables`, `shock_names`, `method`, and `dates`. |
| [BayesianHistoricalDecomposition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/innovation/hd.jl) | `struct BayesianHistoricalDecomposition{T<:AbstractFloat} <: AbstractHistoricalDecomposition` | Posterior historical decomposition storing `(T_eff × n × n × q)` `quantiles`, `point_estimate`, `initial_quantiles`, `initial_point_estimate`, `actual`, `quantile_levels`, and `manifest`. |
| [irf](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/bvar/tvpvar.jl) | `irf(model_or_post, [horizon::Int]; method=:cholesky, ci_method=:none, n_boot=200, conf_level=0.68, bootstrap=:iid, bias_correct=false, quantiles=[0.16, 0.5, 0.84], point_estimate=:mean, normalize=nothing, shock_size=nothing, seed=nothing, kwargs...)` | Generic impulse-response verb dispatching across `VARModel`, `QuantileVARModel`, `BVARPosterior`, `TVPVARPosterior`, `MFVARPosterior`, `VECMModel`, `SVECResult`, `PVARModel`, `SVARModel`, `SVARMAModel`, `LanneLuotoGMMResult`, `AbstractLPModel`, `StructuralLP`, `StructuralDFM`, `CointegratedGDFM`, `FAVARModel`, `BayesianFAVARPosterior`, and DSGE solutions. |
| [cumulative_irf](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/innovation/irf.jl) | `cumulative_irf(irf_or_lp) -> AbstractImpulseResponse` | Accumulate impulse responses $\sum_{s=0}^h \Theta_s$ draw-by-draw on `ImpulseResponse` or `BayesianImpulseResponse`, or with cross-horizon HAC covariance on `LPImpulseResponse` / `LPModel`. |
| [fevd](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/factor/bandpass.jl) | `fevd(model_or_post, [horizon::Int]; method=:cholesky, quantiles=[0.16, 0.5, 0.84], point_estimate=:mean, max_draws=1000, shock_names=nothing, kwargs...)` | Generic orthogonal forecast-error variance decomposition dispatching across `VARModel`, `BVARPosterior`, `MFVARPosterior`, `BayesianSetIdentifiedSVAR`, `SignIdentifiedSet`, `AriasSVARResult`, `UhligSVARResult`, `VECMModel`, `SVECResult`, `PVARModel`, `SVARModel`, `SVARMAModel`, `LanneLuotoGMMResult`, `StructuralLP` (`LPFEVD`), `FAVARModel`, `BayesianFAVARPosterior`, `CointegratedGDFM`, and time/spectral `StructuralDFM` (`SpectralFEVDResult`). |
| [generalized_fevd](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/innovation/fevd.jl) | `generalized_fevd(model_or_post, horizon::Int; normalize::Bool=false, quantiles=[0.16, 0.5, 0.84], point_estimate::Symbol=:mean, central=nothing, shock_names=nothing, n_draws=nothing, max_draws=nothing, threaded::Bool=true)` | Compute the ordering-invariant Pesaran-Shin (1998) generalized FEVD for `VARModel` (`FEVD`) or `BVARPosterior` (`BayesianFEVD`, defaulting draw cap to `1000` with `max_draws` as alias for `n_draws`), with optional unit-row normalization (`normalize=true`). |
| [historical_decomposition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/factor/gdfm_i1.jl) | `historical_decomposition(model_or_post, [horizon]; method=:cholesky, quantiles=[0.16, 0.5, 0.84], point_estimate=:mean, max_draws=1000, shock_names=nothing, kwargs...)` | Decompose realized sample paths into additive shock convolutions plus initial conditions across `VARModel`, `BVARPosterior`, `MFVARPosterior`, `VECMModel`, `SVECResult`, `SVARModel`, `LanneLuotoGMMResult`, `StructuralLP`, `FAVARModel`, `BayesianFAVARPosterior`, `StructuralDFM`, `GeneralizedDynamicFactorModel`, and `CointegratedGDFM`. |
| [contribution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/innovation/hd.jl) | `contribution(hd::AbstractHistoricalDecomposition, var, shock; stat=:mean) -> Vector` | Extract the `T_eff`-element historical contribution series of `shock` (index or name) to `var` (index or name), selecting `:mean`, `:median`, or quantile index on Bayesian HD. |
| [total_shock_contribution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/innovation/hd.jl) | `total_shock_contribution(hd::AbstractHistoricalDecomposition, var) -> Vector` | Sum historical contributions across all structural shocks for target variable `var` (index or name) over `1:T_eff`. |
| [verify_decomposition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/innovation/hd.jl) | `verify_decomposition(hd::AbstractHistoricalDecomposition; tol=...) -> Bool` | Check that `total_shock_contribution(hd, i) + initial_conditions[:, i]` matches `actual[:, i]` within `tol` (`1e-10` frequentist, `1e-6` Bayesian mean). |

# Examples

```julia
using MacroEconometricModels

mp = load_example(:mp_shocks)
Y_us = mp.data[37:192, 1:3]
m_var = estimate_var(Y_us, 4; varnames=["ygap", "infl", "ffr"])

# Kilian bias-corrected wild-bootstrap IRFs with unit-effect normalization
ir = irf(m_var, 12; method=:cholesky, ci_method=:bootstrap, bootstrap=:wild,
         bias_correct=true, n_boot=50, bias_reps=30,
         normalize=:unit_effect, shock_size=("ffr" => 1.0), seed=202)
ir_cum = cumulative_irf(ir)
report(ir_cum)

# Orthogonal vs ordering-invariant generalized FEVD and verified historical decomposition
fv = fevd(m_var, 12; method=:cholesky)
gfv = generalized_fevd(m_var, 12; normalize=true)
hd = historical_decomposition(m_var, 40; method=:cholesky)
@assert verify_decomposition(hd)
c_mp = contribution(hd, "ygap", "ffr")
report(hd)
```

# See also

* [Economic SVAR Identification](svar-economic.md) - zero, sign, Arias, narrative, proxy, and max-share `method` backends consumed by `irf`, `fevd`, and `historical_decomposition`.
* [Statistical SVAR Identification](svar-statistical.md) - ICA, non-Gaussian ML, higher-moment GMM, and heteroskedastic `method` backends.
* [Local Projections](local-projections.md) - direct `LPImpulseResponse`, Gorodnichenko-Lee `LPFEVD`, and `StructuralLP` historical decompositions.
* [Reporting, Tidy Tables, and Bibliographic References](../infrastructure/reporting.md) - `report`, `long_table`, and `refs` formatting for innovation-accounting containers.
* [Plotting and Visual Diagnostics](../infrastructure/plotting.md) - `plot_result` grid layouts for IRFs, stacked FEVDs, and historical decomposition bars.

[^src-innovation]: MacroEconometricModels.jl src/multivariate/innovation source
[^manual-irf]: Impulse Response Analysis manual
[^manual-fevd]: Forecast Error Variance Decomposition manual
[^manual-hd]: Historical Shock Decomposition manual
[^api-multivariate]: Multivariate Time Series API reference
