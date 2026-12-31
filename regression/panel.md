---
type: Feature
title: "Static, Dynamic, IV, Nonlinear, and Heterogeneous Panel Estimators"
description: "Fixed-effects, random-effects, first-difference, Mundlak CRE, high-dimensional FE absorption, Arellano-Bond and Blundell-Bond dynamic GMM, panel IV/Hausman-Taylor, panel logit/probit, Pooled Mean Group ARDL, and panel cointegrating regression."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/panel
tags: [regression, panel-data, fixed-effects, random-effects, hdfe, arellano-bond, blundell-bond, panel-iv, hausman-taylor, pmg, panel-fmols]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:25:26Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:27:48Z" }
sources:
  - id: src-panel
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/panel
    title: "MacroEconometricModels.jl src/regression/panel source"
  - id: src-pmg
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/pmg.jl
    title: "MacroEconometricModels.jl src/timeseries/ardl/pmg.jl source"
  - id: src-panel-cointreg
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/cointreg/panel.jl
    title: "MacroEconometricModels.jl src/timeseries/cointreg/panel.jl source"
  - id: manual-static-panel
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/static_panel.md
    title: "Static Linear Panel Models manual"
  - id: manual-dynamic-panel
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/dynamic_panel_gmm.md
    title: "Dynamic Panel GMM manual"
  - id: manual-panel-iv
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/panel_iv.md
    title: "Panel Instrumental Variables manual"
  - id: manual-panel-binary
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/panel_binary_choice.md
    title: "Panel Binary Choice Models manual"
  - id: manual-pmg
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/pooled_mean_group.md
    title: "Pooled Mean Group Models manual"
  - id: api-regression
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/regression.md
    title: "Regression Econometrics API reference"
---

The longitudinal regression suite in `src/regression/panel/` (together with macro-panel dynamic extensions in `src/timeseries/ardl/pmg.jl` and `src/timeseries/cointreg/panel.jl`) operates natively on `PanelData` containers from [Typed Data Containers](../data/containers.md).[^src-panel][^api-regression] `estimate_panel_reg` unifies one-way and two-way Fixed Effects (`:fe`), Swamy-Arora Random Effects (`:re`), First Differences (`:fd`), Between (`:between`), Mundlak Correlated Random Effects (`:cre`), Prais-Winsten AR(1) FGLS (`ar1=:common` or `:panel_specific`), multi-way high-dimensional fixed-effect absorption (`absorb=[...]` via `absorb_fe` using Irons-Tuck accelerated alternating projections with recursive singleton pruning), and two-step Windmeijer-corrected Arellano-Bond Difference GMM (`:ab`) and Blundell-Bond System GMM (`:bb`) with instrument-collapse and PCA proliferation controls.[^manual-static-panel][^manual-dynamic-panel] Covariance choices span entity-clustered (`:cluster`), two-way clustered (`:twoway`), Driscoll-Kraay spatial-temporal HAC (`:driscoll_kraay`; underlying `driscoll_kraay` adds `demean=false`), and Beck-Katz panel-corrected standard errors (`:pcse`).[^manual-static-panel]

Endogenous regressors in static panels are handled by `estimate_panel_iv` (`:fe` within-2SLS, `:re` Baltagi EC2SLS, `:fd` first-differenced 2SLS, and `:hausman_taylor`, which identifies time-invariant endogenous slopes using internal within-means of time-varying exogenous covariates), with weak-instrument inference available through `test_anderson_rubin` and `anderson_rubin_ci` in [Linear Regression, Instrumental Variables, and Sample Selection](linear-iv.md).[^manual-panel-iv] Binary panel outcomes are modeled via `estimate_panel_logit` (`:pooled`, Chamberlain conditional `:fe`—using `loggamma` null likelihoods and slicing `y`/`X`/`fitted` to kept active rows so `length(predict(m)) == nobs(m)`—Gauss-Hermite quadrature `:re`, and Mundlak `:cre`) and `estimate_panel_probit` (`:pooled`, `:re`, `:cre`; conditional `:fe` probit is intentionally omitted because no sufficient statistic eliminates incidental entity intercepts under the normal link).[^src-panel][^manual-panel-binary]

For large-$T$ macroeconomic panels with $I(1)$ variables, `estimate_pmg` estimates Pesaran-Shin-Smith Pooled Mean Group (`:pmg`), Mean Group (`:mg`), and Dynamic Fixed Effects (`:dfe`) error-correction ARDL($p, q$) models (extending single-unit [ARDL, NARDL, and Bounds Cointegration](../timeseries/ardl.md)), while `estimate_panel_cointreg` estimates Pedroni group-mean and Kao-Chiang-Mark pooled panel FMOLS and DOLS cointegrating regressions (extending [MIDAS and Cointegrating Regression](../timeseries/midas-cointreg.md)).[^src-pmg][^src-panel-cointreg][^manual-pmg] All panel specification, serial-correlation, cross-sectional-dependence, and unit-root/cointegration tests (`test_hausman`, `test_fixed_effects`, `test_modified_wald` with `df = N - 1`, `N >= 2`, and `e_it^2` scaled by `T_i / (T_i - 1)` — i.e., `sqrt(T_i / (T_i - 1))`-rescaled residuals applying `(T_i / (T_i - 1))^2` to `e_it^4` — `test_pesaran_cd`, `test_arellano_bond_ar`, etc.) are documented in [Panel Unit-Root, Cointegration, and Specification Tests](../teststat/panel-tests.md).

# Functions and types

## Model types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`PanelRegModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/types.jl) | `struct PanelRegModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Fitted linear or dynamic-GMM panel model storing `beta`, `vcov_mat`, `residuals`, `fitted`, `r2_within`/`r2_between`/`r2_overall`, variance components `sigma_u`, `sigma_e`, `rho`, GLS `theta`, and `method` |
| [`PanelIVModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/types.jl) | `struct PanelIVModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Fitted FE-IV, EC2SLS, FD-IV, or Hausman-Taylor panel IV model storing `beta`, `vcov_mat`, `r2_within`/`r2_between`/`r2_overall` (`StatsAPI.r2` returns `r2_overall` for `:re`, `:re_iv`, `:hausman_taylor`, `:between`, else `r2_within`), variance components, and `first_stage_f` (`dof` includes absorbed entity intercepts on `:fe_iv`) |
| [`PanelLogitModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/types.jl) | `struct PanelLogitModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Fitted pooled, Chamberlain conditional FE, quadrature RE, or Mundlak CRE panel logit model storing `beta`, `vcov_mat`, `fitted`, `loglik`, `pseudo_r2`, `sigma_u`, `rho`, and `method` |
| [`PanelProbitModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/types.jl) | `struct PanelProbitModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Fitted pooled, quadrature RE, or Mundlak CRE panel probit model storing `beta`, `vcov_mat`, `fitted`, `loglik`, `pseudo_r2`, `sigma_u`, `rho`, and `method` |
| [`PMGModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/types.jl) | `struct PMGModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Heterogeneous-panel ARDL($p, q$) error-correction model (`:pmg`, `:mg`, or `:dfe`) storing long-run `theta`/`theta_se`, unit-level `theta_i`/`phi_i`, average adjustment speed `phi`, and short-run `sr` |
| [`PanelCointRegModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/cointreg/types.jl) | `struct PanelCointRegModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Group-mean or pooled panel FMOLS/DOLS model storing `coef`, `vcov`, `se`, `tstats`, `pvalues`, $k \times N$ `unit_coefs`, per-entity `unit_models`, `N`, and `T_i` |

## Estimation, HDFE absorption, and `StatsAPI` functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`estimate_panel_reg`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/estimation.jl) | `estimate_panel_reg(pd::PanelData, depvar, indepvars; model=:fe, twoway=false, absorb=Symbol[], hdfe_tol=1e-8, hdfe_maxiter=1000, hdfe_accel=true, collinearity=:omit, drop_singletons=true, cov_type=:cluster, bandwidth=nothing, pcse_unbalanced=:casewise, ar1=:none, collapse=false, min_lag_endo=2, max_lag_endo=99, pca_instruments=false, pca_max_components=0) -> PanelRegModel{T}` | Unified panel estimator for `:fe`, `:re`, `:fd`, `:between`, `:cre`, multi-way HDFE (`absorb`), Prais-Winsten AR(1), and two-step `:ab`/`:bb` dynamic panel GMM |
| [`absorb_fe`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/hdfe.jl) | `absorb_fe(y, X, fe_groups; tol=default_abstol(T), max_iter=1000, accel=true, drop_singletons=true, dim_weights=nothing) -> NamedTuple` | Absorb arbitrary multi-way categorical fixed effects via Irons-Tuck alternating projections with connected-component mobility-group degree-of-freedom accounting |
| [`estimate_panel_iv`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/iv.jl) | `estimate_panel_iv(pd::PanelData, depvar, exog, endog, instruments=Symbol[]; model=:fe, cov_type=:cluster, time_invariant_exog=Symbol[], time_invariant_endog=Symbol[]) -> PanelIVModel{T}` | Estimate panel IV via within-2SLS (`:fe`), Baltagi EC2SLS (`:re`), first-difference 2SLS (`:fd`), or `:hausman_taylor` |
| [`estimate_panel_logit`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/logit.jl) | `estimate_panel_logit(pd::PanelData, depvar, indepvars; model=:pooled, cov_type=:cluster, max_iter=2000, tol=default_abstol(T), n_quadrature=12) -> PanelLogitModel{T}` | Estimate longitudinal binary logit (`:pooled`, Chamberlain conditional `:fe`, Gauss-Hermite `:re`, or Mundlak `:cre`) |
| [`estimate_panel_probit`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/probit.jl) | `estimate_panel_probit(pd::PanelData, depvar, indepvars; model=:pooled, cov_type=:cluster, max_iter=200, tol=default_abstol(T), n_quadrature=12) -> PanelProbitModel{T}` | Estimate longitudinal binary probit (`:pooled`, Gauss-Hermite `:re`, or Mundlak `:cre`) |
| [`estimate_pmg`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/ardl/pmg.jl) | `estimate_pmg(pd::PanelData, y::Symbol, xs::Symbol...; p=1, q=1, method=:pmg, trend=:constant, max_iter=100, tol=default_abstol(T)) -> PMGModel{T}` | Estimate Pooled Mean Group (`:pmg`), Mean Group (`:mg`), or Dynamic Fixed Effects (`:dfe`; omits unit FE demeaning when `trend=:none`) heterogeneous-panel ARDL($p, q$) error-correction models (also accepts raw `y, X, id, time`) |
| [`estimate_panel_cointreg`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/cointreg/panel.jl) | `estimate_panel_cointreg(pd::PanelData, y, xs...; method=:fmols, pooling=:group, trend=:const, kernel=:bartlett, bandwidth=:andrews, leads=:auto, lags=:auto, ic=:aic, dols_se=:lrv) -> PanelCointRegModel{T}` | Estimate group-mean (`:group`) or pooled (`:pooled`) panel FMOLS (`:fmols`) and panel DOLS (`:dols`) cointegrating regressions (also accepts raw `y, X, id, time`) |
| [`dof_residual`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/types.jl) | `dof_residual(m::StatsAPI.StatisticalModel) -> Int` | Re-exported `StatsAPI.dof_residual` returning residual degrees of freedom accounting for absorbed fixed effects and mobility groups (`PanelRegModel`, `PanelIVModel`, `PanelLogitModel`, and `PanelProbitModel` also implement `StatsAPI.modelmatrix`) |

# Examples

```julia
using MacroEconometricModels

# Static FE and RE on Grunfeld corporate investment panel
grun = load_example(:grunfeld)
m_fe = estimate_panel_reg(grun, :invest, [:value, :capital]; model=:fe, cov_type=:cluster)
m_re = estimate_panel_reg(grun, :invest, [:value, :capital]; model=:re, cov_type=:cluster)
report(m_fe)
report(m_re)

# Fixed-effects IV and Chamberlain conditional FE logit on NLS Young Women panel
nls = load_example(:nls_wages)
m_feiv  = estimate_panel_iv(nls, :lwage, [:union, :south, :married], [:tenure], [:age, :exper];
                            model=:fe, cov_type=:cluster)
m_felgt = estimate_panel_logit(nls, :union, [:lwage, :tenure, :hours, :married]; model=:fe)
report(m_feiv)
report(m_felgt)
```

# See also

* [Panel Unit-Root, Cointegration, and Specification Tests](../teststat/panel-tests.md) - Hausman, Breusch-Pagan LM, Pesaran CD, Wooldridge AR, Arellano-Bond AR, and panel unit-root/cointegration tests.
* [Panel VAR (FD-GMM and System GMM)](../multivariate/pvar.md) - Multi-equation dynamic panel vector autoregressions estimated by FD-GMM and System GMM.
* [Difference-in-Differences, Event-Study LP, and Regression Discontinuity](causal.md) - Staggered DiD and LP-DiD causal estimators on `PanelData`.
* [ARDL, NARDL, and Bounds Cointegration](../timeseries/ardl.md) - Single-unit ARDL error-correction models extended to heterogeneous panels by `estimate_pmg`.
* [MIDAS and Cointegrating Regression](../timeseries/midas-cointreg.md) - Single-equation FMOLS/CCR/DOLS models extended to panels by `estimate_panel_cointreg`.
* [Typed Data Containers](../data/containers.md) - `PanelData` construction (`xtset`), balancing, and group extraction (`group_data`).

[^src-panel]: MacroEconometricModels.jl src/regression/panel source
[^src-pmg]: MacroEconometricModels.jl src/timeseries/ardl/pmg.jl source
[^src-panel-cointreg]: MacroEconometricModels.jl src/timeseries/cointreg/panel.jl source
[^manual-static-panel]: Static Linear Panel Models manual
[^manual-dynamic-panel]: Dynamic Panel GMM manual
[^manual-panel-iv]: Panel Instrumental Variables manual
[^manual-panel-binary]: Panel Binary Choice Models manual
[^manual-pmg]: Pooled Mean Group Models manual
[^api-regression]: Regression Econometrics API reference
