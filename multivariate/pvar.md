---
type: Feature
title: "Dynamic Panel Vector Autoregression"
description: "Arellano-Bond Difference GMM, Blundell-Bond System GMM, forward orthogonal deviations, Windmeijer finite-sample inference, and Andrews-Lu MMSC selection for dynamic Panel VARs."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/multivariate/pvar
tags: [panel-var, pvar, arellano-bond, blundell-bond, system-gmm, windmeijer, panel]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:01:03Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:23:46Z" }
sources:
  - id: src-pvar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/multivariate/pvar
    title: "MacroEconometricModels.jl src/multivariate/pvar source"
  - id: manual-pvar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/panel_var.md
    title: "Dynamic Panel VAR manual"
  - id: api-multivariate
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/multivariate.md
    title: "Multivariate Time Series API reference"
---

Dynamic Panel Vector Autoregressions (PVARs) estimate multi-equation autoregressive dynamics across cross-sectional units $i = 1, \dots, N$ on typed `PanelData` from [data containers](../data/containers.md) while eliminating unobserved unit-specific fixed effects $\mu_i$.[^src-pvar][^manual-pvar] `estimate_pvar` expands each entity onto a contiguous integer calendar lattice (rejecting duplicate `time_id` rows per group with `ArgumentError`, inserting `NaN` for interior gaps, and substituting `0` for missing lagged GMM instruments per Holtz-Eakin, Newey, and Rosen 1988), supports first-difference (`transformation=:fd`, Arellano-Bond, with gap-aware $H$ weighting) and forward-orthogonal-deviations (`transformation=:fod`, excluding gapped rows from forward means) transforms, optional Blundell-Bond level-equation moment conditions (`system_instruments=true`), predetermined and strictly exogenous covariates, and one-step, optimal two-step (with Windmeijer finite-sample bias-corrected standard errors), or iterated `m`-step GMM weighting.[^manual-pvar] For large-$T$ macro panels where Nickell bias is small, `estimate_pvar_feols` provides a calendar-aligned within-demeaned fixed-effects OLS benchmark requiring at least two valid post-lag rows per active group.[^manual-pvar]

To guard against instrument proliferation when $T$ grows relative to $N$, `estimate_pvar` provides lag-depth caps (`min_lag_endo`, `max_lag_endo`), time-collapsed moment columns (`collapse=true`), and principal-component instrument compression (`pca_instruments=true`, `pca_max_components`).[^src-pvar][^manual-pvar] Model specification and dynamic stability are audited through centered Hansen $J$-tests (`test_hansen_j` from [GMM and SMM](../regression/gmm-smm.md), using stored per-equation optimal weights and Hotelling/Wishart `F` calibration when $q < N$), Arellano-Bond serial-correlation tests (`test_arellano_bond_ar(m::PVARModel; order=2)` returning `ArellanoBondARTestResult` on `:fd_gmm` or `:system_gmm` fits while respecting interior calendar gaps), Andrews-Lu Moment and Model Selection Criteria (`select_gmm_mmsc` and common-sample `select_pvar_lags` reporting MMSC-BIC, MMSC-AIC, and MMSC-HQIC), and companion eigenvalue inspection (`check_stability`, `is_stationary`).[^manual-pvar]

Fitted `PVARModel` instances conform to `StatsAPI.RegressionModel` (`coef`, `vcov`, `stderror`, `confint`, `nobs`, `dof`; parameter tables include the System-GMM intercept when `system_constant=true`), track surviving group IDs in `active_groups` (used by unit-resampling bootstrap IRFs), and dispatch directly to [innovation accounting](innovation-accounting.md) via `irf(pvar, horizon; method=:oirf | :girf, ci_method=:bootstrap)` and `fevd(pvar, horizon)` (both requiring `horizon >= 1` and returning exactly `horizon` steps `h = 0, ..., horizon - 1`), as well as `report` and `plot_result` (`view=:oirf`, `:girf`, `:fevd`, or `:stability`).[^manual-pvar][^api-multivariate] Note that `test_hansen_j`, `select_gmm_mmsc`, and `test_arellano_bond_ar` throw `ArgumentError` on `estimate_pvar_feols` (`:fe_ols`) fits (while just-identified GMM returns `df = 0`, `pvalue = 1.0`, and `steps=:one_step` emits a warning); `estimate_pvar` also warns automatically whenever `n_instruments > n_groups` or the companion spectral radius is `>= 0.999`.[^src-pvar][^manual-pvar]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [PVARModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/pvar/types.jl) | `struct PVARModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Fitted dynamic Panel VAR storing slope matrix `Phi`, innovation covariance `Sigma`, Windmeijer/robust `se`, `pvalues`, `m`, `p`, `method`, `transformation`, `steps`, `n_groups`, `active_groups`, `n_instruments`, and `manifest`. |
| [PVARStability](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/pvar/types.jl) | `struct PVARStability{T<:AbstractFloat}` | Companion-matrix stability diagnostic returned by `check_stability` holding complex `eigenvalues`, sorted `moduli`, and `is_stable::Bool` (all moduli `< 1`). |
| [PVARTestResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/pvar/types.jl) | `struct PVARTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Overidentification test container returned by `test_hansen_j(::PVARModel)` storing `test_name`, `statistic`, `pvalue`, `df`, `n_instruments`, and `n_params`. |
| [estimate_pvar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/pvar/estimation.jl) | `estimate_pvar(d::PanelData{T}, p::Int; dependent_vars=nothing, predet_vars=String[], exog_vars=String[], transformation::Symbol=:fd, steps::Symbol=:two_step, system_instruments::Bool=false, system_constant::Bool=true, min_lag_endo::Int=2, max_lag_endo::Int=99, collapse::Bool=false, pca_instruments::Bool=false, pca_max_components::Int=0, max_iter::Int=100, dates=nothing) -> PVARModel{T}` | Estimate a dynamic `PVAR(p)` by Difference GMM or Blundell-Bond System GMM with `:fd` or `:fod` fixed-effect elimination and Windmeijer two-step SEs. |
| [estimate_pvar_feols](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/pvar/estimation.jl) | `estimate_pvar_feols(d::PanelData{T}, p::Int; dependent_vars=nothing, predet_vars=String[], exog_vars=String[], dates=nothing) -> PVARModel{T}` | Estimate a `PVAR(p)` via equation-by-equation within-demeaned Fixed-Effects OLS (`method=:fe_ols`). |
| [select_gmm_mmsc](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/pvar/selection.jl) | `select_gmm_mmsc(model::PVARModel{T}; hq_criterion::Real=2.1) -> NamedTuple` | Compute Andrews-Lu Moment and Model Selection Criteria (`(bic=..., aic=..., hqic=...)`) from Hansen's $J$-statistic on a GMM `PVARModel`. |
| [select_pvar_lags](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/pvar/selection.jl) | `select_pvar_lags(d::PanelData{T}, max_p::Int; dependent_vars=nothing, kwargs...) -> NamedTuple` | Fit `estimate_pvar` across `1:max_p` on the common transformed sample $t \ge \text{max\_p} + 2$ and return `(table, best_bic, best_aic, best_hqic, models)` with `models::Vector{Union{PVARModel{T},Nothing}}`. |
| [check_stability](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/pvar/analysis.jl) | `check_stability(model::PVARModel{T}) -> PVARStability{T}` | Compute eigenvalues and moduli of the $m p \times m p$ PVAR companion matrix and verify dynamic stability inside the unit circle. |
| [test_arellano_bond_ar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/pvar_ar_test.jl) | `test_arellano_bond_ar(m::PVARModel; order::Int=2) -> ArellanoBondARTestResult` | Arellano-Bond (1991) `m1`/`m2` serial-correlation test (`order` in `(1, 2)`) on calendar-gap-aligned first-differenced residuals of `:fd_gmm` or `:system_gmm` fits. |
| [plot_result](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/plotting/multivariate/pvar.jl) | `plot_result(m::PVARModel; view=:oirf, var=nothing, shock=nothing, horizon=20, show_bands=false, share_y=:row, ncols=0, title="", save_path=nothing)` | Visualize PVAR structural exhibits (`:oirf`, `:girf`, `:fevd`, or `:stability`) over `horizon` steps. |

# Examples

```julia
using MacroEconometricModels, DataFrames, Random

rng = Xoshiro(20260409)
pwt = load_example(:pwt)
rows_id = String[]; rows_t = Int[]; d_gdp = Float64[]; d_emp = Float64[]
for g in groups(pwt)
    ts = group_data(pwt, g)
    Y_g = to_matrix(ts[46:74, ["rgdpna", "emp"]])
    for t in 2:size(Y_g, 1)
        push!(rows_id, g); push!(rows_t, 1994 + t)
        push!(d_gdp, 100.0 * log(Y_g[t, 1] / Y_g[t - 1, 1]))
        push!(d_emp, 100.0 * log(Y_g[t, 2] / Y_g[t - 1, 2]))
    end
end
pd_oecd = PanelData(DataFrame(id=rows_id, year=rows_t,
                              gdp_growth=d_gdp, emp_growth=d_emp), :id, :year)

pvar = estimate_pvar(pd_oecd, 1; transformation=:fod, steps=:two_step,
                     max_lag_endo=5, collapse=true)
report(pvar)
report(check_stability(pvar))
mmsc = select_gmm_mmsc(pvar)
ir_p = irf(pvar, 8; method=:oirf, ci_method=:bootstrap, n_boot=100, rng=rng)
report(ir_p)
```

# See also

* [Vector Autoregression, Quantile VAR, and Conditional Forecasting](var.md) - single-unit time-series `VARModel` estimation and forecasting.
* [Panel Regression Estimators](../regression/panel.md) - single-equation Fixed Effects, Random Effects, Arellano-Bond, Blundell-Bond, and Pesaran CCE/DFE models.
* [GMM and Simulated Method of Moments](../regression/gmm-smm.md) - `test_hansen_j` overidentification testing dispatched on `PVARModel`.
* [Typed Data Containers](../data/containers.md) - `PanelData` construction, `groups`, and `group_data` panel slicing.
* [Structural Innovation Accounting](innovation-accounting.md) - orthogonalized (`:oirf`) and generalized (`:girf`) panel `irf` and `fevd`.

[^src-pvar]: MacroEconometricModels.jl src/multivariate/pvar source
[^manual-pvar]: Dynamic Panel VAR manual
[^api-multivariate]: Multivariate Time Series API reference
