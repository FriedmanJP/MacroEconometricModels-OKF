---
type: Feature
title: "ARDL and Nonlinear ARDL Models"
description: "Estimate autoregressive distributed lag and partial-sum nonlinear ARDL regressions with common-sample lag selection, delta-method long-run multipliers, Pesaran-Shin-Smith and Narayan bounds tests, symmetry Wald tests, and dynamic multipliers."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/ardl
tags: [time-series, ardl, nardl, bounds-test, cointegration, error-correction, dynamic-multipliers]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:01:01Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:23:03Z" }
sources:
  - id: src-ardl
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/ardl
    title: "MacroEconometricModels.jl src/timeseries/ardl source"
  - id: manual-ardl
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/ardl.md
    title: "Autoregressive Distributed Lag Models manual"
  - id: manual-nardl
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/nardl.md
    title: "Nonlinear ARDL Models manual"
  - id: api-timeseries
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/timeseries.md
    title: "Univariate Time Series API reference"
---

The ARDL and NARDL module estimates single-equation dynamic levels regressions and conditional error-correction models across arbitrary combinations of `I(0)` and `I(1)` forcing variables without unit-root pre-testing.[^src-ardl][^manual-ardl] `estimate_ardl` fits `ARDL(p; q_1, ..., q_k)` models under any of the five Pesaran-Shin-Smith (2001) deterministic specifications (`case in 1:5`); when `p=:auto` or `q=:auto`, it evaluates all candidate lag tuples on a common trimmed effective sample (`t = max(max_p, max_q) + 1 : N`) before refitting the AIC- or BIC-minimizing lag structure on its full sample.[^src-ardl][^manual-ardl] From the fitted levels covariance matrix, `long_run` computes equilibrium multipliers `theta_j = (sum_ell beta_{j,ell}) / (1 - sum_i varphi_i)` with exact delta-method standard errors (`ARDLLongRun`), and `ecm_form` recovers the error-correction speed of adjustment `alpha = sum_i varphi_i - 1` without re-estimating the regression.[^src-ardl]

To test for a non-degenerate long-run level relationship, `test_bounds` computes the joint Wald `F`-statistic on the lagged level block (including restricted deterministics in Cases II and IV) alongside the Dickey-Fuller-type `t`-ratio on `y_{t-1}`, validating that the requested `case` is compatible with the estimated deterministic columns (`case == 1`: no intercept or trend; `2:3`: intercept only; `4:5`: intercept and trend) and comparing them against either asymptotic Pesaran-Shin-Smith (2001) `I(0)`/`I(1)` tables (`cv_source=:pss`, `k in 1:10`, Cases `1:5`) or finite-sample Narayan (2005) `F`-bounds (`cv_source=:narayan`, `k in 1:7`, Cases `2:5`, `alpha in {0.10, 0.05, 0.01}`, tabulated on `n = 30..80`—`30..75` for Case IV—with clamping at `n = 30` and `1/n` interpolation across interior points and toward the asymptotic PSS limit above `n_max`).[^src-ardl] Extending the framework to asymmetric pass-through, `estimate_nardl` implements Shin, Yu, and Greenwood-Nimmo (2014) nonlinear ARDL by splitting selected regressors into cumulative positive and negative partial sums `(x^+_j, x^-_j)`, running the bounds test at the enlarged regressor count `k` (with `test_bounds(m::NARDLModel; case=..., alpha=..., cv_source=...)` returning cached `m.bounds` when arguments match defaults or delegating to `test_bounds(m.ardl; ...)` otherwise), testing long-run (`theta^+_j = theta^-_j`) and short-run (`sum pi^+_{j,ell} = sum pi^-_{j,ell}`) symmetry via `test_symmetry`, and tracing step-response paths `m^+_{j,h}`, `m^-_{j,h}`, and `m^+_{j,h} - m^-_{j,h}` with recursive-design residual bootstrap bands via `dynamic_multipliers`.[^src-ardl][^manual-nardl]

Both `ARDLModel` and `NARDLModel` subtype `StatsAPI.RegressionModel`, accept vectors/matrices or [Typed Data Containers](../data/containers.md) `TimeSeriesData` (`estimate_ardl` forwards `xnames`, `yname`, and `dates`; `estimate_nardl` forwards `xnames` and `yname` only and has no `dates` keyword), and dispatch to `report` and `plot_result` (with tidy `Tables.jl` output on `NARDLMultipliers`, `StatsAPI.nobs(::ARDLBoundsTest) == r.n`, `StatsAPI.dof(::NARDLSymmetryTest) == r.df`, `default_ci_level(r::ARDLBoundsTest) == Float64(1 - r.level)`, and `default_ci_level(r::NARDLMultipliers) == Float64(r.level)`).[^src-ardl][^api-timeseries] Caveats: `ARDLBoundsTest` intentionally reports no `p`-value because the null distributions are non-standard Brownian functionals (`f_decision` and `t_decision` classify outcomes into `:cointegrated`, `:not_cointegrated`, `:inconclusive`, or `:undefined` for `t` under Cases II/IV or `:narayan`), and bounds testing requires variables to be at most `I(1)` (never `I(2)`).[^src-ardl][^manual-ardl] Dynamic heterogeneous panel ARDL (`PMGModel` and `estimate_pmg`, whose `:dfe` path now applies unit fixed-effect demeaning only when `trend !== :none` and reflects absorbed fixed effects accurately in `StatsAPI.dof`) is documented in [Panel Regression Estimators](../regression/panel.md), while pure `I(1)` cointegrating estimators (`FMOLS`, `CCR`, `DOLS`) live in [MIDAS and Single-Equation Cointegrating Regressions](midas-cointreg.md) and system tests in [Cointegration Tests](../teststat/cointegration.md).

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [ARDLModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/types.jl) | `ARDLModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` (`y`, `X`, `coef`, `vcov`, `residuals`, `fitted`, `p`, `q`, `case`, `trend`, `ssr`, `sigma2`, `loglik`, `aic`, `bic`, `n`, `K`, `ar_idx`, `x_idx`, `det_idx`, `...`, `longrun`, `omitted`, `dates`) | Fitted single-equation levels `ARDL(p; q_1, ..., q_k)` regression container |
| [ARDLLongRun](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/types.jl) | `ARDLLongRun{T<:AbstractFloat}` (`theta`, `se`, `denom`, `varnames`) | Long-run level multipliers `theta_j` with delta-method standard errors and `1 - sum(varphi)` denominator |
| [ARDLBoundsTest](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/types.jl) | `ARDLBoundsTest{T<:AbstractFloat} <: StatsAPI.HypothesisTest` (`fstat`, `tstat`, `k`, `case`, `cv_source`, `levels`, `f_lower`, `f_upper`, `t_lower`, `t_upper`, `level`, `f_decision`, `t_decision`, `n`) | Pesaran-Shin-Smith (2001) or Narayan (2005) `I(0)`/`I(1)` bounds cointegration test result |
| [NARDLModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/types.jl) | `NARDLModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` (`ardl`, `bounds`, `y`, `X`, `Xsplit`, `asym`, `meta`, `k_orig`, `k`, `xnames`, `enames`, `yname`) | Shin-Yu-Greenwood-Nimmo (2014) partial-sum nonlinear ARDL container with enlarged-`k` bounds test |
| [NARDLSymmetryTest](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/types.jl) | `NARDLSymmetryTest{T<:AbstractFloat} <: StatsAPI.HypothesisTest` (`reg_index`, `reg_names`, `lr_stat`, `lr_p_chi2`, `lr_p_f`, `sr_stat`, `sr_p_chi2`, `sr_p_f`, `theta_pos`, `theta_neg`, `df`, `dof_resid`) | Long-run (`theta^+ = theta^-`) and short-run (`sum pi^+ = sum pi^-`) Wald symmetry test result |
| [NARDLMultipliers](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/types.jl) | `NARDLMultipliers{T<:AbstractFloat}` (`horizons`, `reg_index`, `reg_names`, `m_pos`, `m_neg`, `m_diff`, `m_pos_lo`, `m_pos_hi`, `m_neg_lo`, `m_neg_hi`, `m_diff_lo`, `m_diff_hi`, `theta_pos`, `theta_neg`, `nreps`, `level`, `manifest`) | Cumulative dynamic step multipliers `m^+_h`, `m^-_h`, and `m^+_h - m^-_h` over `0:H` |
| [estimate_ardl](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/estimation.jl) | `estimate_ardl(y, X; p=:auto, q=:auto, max_p=4, max_q=4, ic=:aic, case=3, xnames=nothing, yname="y", collinearity=:omit, dates=nothing) -> ARDLModel{T}` | Estimate an `ARDL(p; q_1, ..., q_k)` model by OLS with fixed or common-sample IC-selected lags |
| [long_run](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/estimation.jl) | `long_run(m::Union{ARDLModel,NARDLModel}) -> ARDLLongRun` | Extract equilibrium long-run multipliers and delta-method standard errors |
| [ecm_form](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/estimation.jl) | `ecm_form(m::ARDLModel) -> NamedTuple` | Return conditional error-correction `(alpha, alpha_se, alpha_t, longrun)` |
| [test_bounds](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/bounds.jl) | `test_bounds(m::ARDLModel; case=m.case, alpha=0.05, cv_source=:pss) -> ARDLBoundsTest` (also `test_bounds(m::NARDLModel; case=m.bounds.case, alpha=m.bounds.level, cv_source=m.bounds.cv_source)`) | Run PSS (2001) asymptotic (`:pss`) or Narayan (2005) finite-sample (`:narayan`) bounds cointegration test (validating `case` compatibility with `m`'s deterministics) |
| [estimate_nardl](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/nardl.jl) | `estimate_nardl(y, X; asymmetric=:all, p=:auto, q=:auto, max_p=4, max_q=4, ic=:aic, case=3, xnames=nothing, yname="y") -> NARDLModel{T}` | Estimate a partial-sum nonlinear ARDL splitting `asymmetric` regressors into `_POS` and `_NEG` levels |
| [test_symmetry](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/nardl.jl) | `test_symmetry(m::NARDLModel) -> NARDLSymmetryTest` | Compute long-run and short-run Wald symmetry tests (`chi^2(1)` and `F(1, dof_resid)`) |
| [dynamic_multipliers](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/nardl.jl) | `dynamic_multipliers(m::NARDLModel, H::Int; bootstrap=true, n_boot=500, conf_level=DEFAULT_CI_MACRO, seed=nothing, rng=Random.default_rng()) -> NARDLMultipliers` | Compute positive, negative, and asymmetry cumulative dynamic multipliers with bootstrap bands |

# Examples

```julia
using MacroEconometricModels, Statistics

dk = load_example(:denmark)
cols = ["LRM", "LRY", "IBO", "IDE"]
M = to_matrix(dk[:, cols])
dk_std = TimeSeriesData((M .- mean(M; dims=1)) ./ std(M; dims=1);
                        varnames=cols, dates=dk.dates)

# BIC-selected ARDL with PSS and Narayan finite-sample bounds tests
m_ardl = estimate_ardl(dk_std[:, ["LRM"]], dk_std[:, ["LRY", "IBO", "IDE"]];
                       p=:auto, q=:auto, max_p=2, max_q=2, ic=:bic, case=3)
report(m_ardl)
report(test_bounds(m_ardl; alpha=0.05, cv_source=:narayan))

# Asymmetric NARDL splitting bond yield (column 2), symmetry test, and dynamic multipliers
m_nardl = estimate_nardl(dk_std[:, "LRM"], to_matrix(dk_std[:, ["LRY", "IBO", "IDE"]]);
                         asymmetric=[2], max_p=2, max_q=2, ic=:bic,
                         xnames=["LRY", "IBO", "IDE"], yname="LRM")
report(test_symmetry(m_nardl))
mult = dynamic_multipliers(m_nardl, 16; n_boot=300, seed=42)
report(mult)
```

# See also

* [MIDAS and Single-Equation Cointegrating Regressions](midas-cointreg.md) - estimates single-equation `FMOLS`, `CCR`, and `DOLS` cointegrating vectors when all regressors are `I(1)`.
* [Panel Regression Estimators](../regression/panel.md) - extends ARDL error-correction models to heterogeneous panels via `estimate_pmg` (`:pmg`, `:mg`, `:dfe`) and `estimate_panel_cointreg`.
* [Cointegration Tests](../teststat/cointegration.md) - provides residual-based Engle-Granger/Phillips-Ouliaris and system Johansen cointegration tests.
* [VECM and Structural VECM](../multivariate/vecm.md) - models full multi-equation error-correction systems when multiple variables are endogenous.

[^src-ardl]: MacroEconometricModels.jl src/timeseries/ardl source
[^manual-ardl]: Autoregressive Distributed Lag Models manual
[^manual-nardl]: Nonlinear ARDL Models manual
[^api-timeseries]: Univariate Time Series API reference
