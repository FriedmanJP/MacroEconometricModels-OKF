---
type: Feature
title: "Difference-in-Differences, Event-Study LP, and Regression Discontinuity"
description: "Staggered Difference-in-Differences (TWFE, Callaway-Sant'Anna, Sun-Abraham, Borusyak-Jaravel-Spiess, de Chaisemartin-D'Haultfoeuille), event-study local projections, LP-DiD, Goodman-Bacon and HonestDiD diagnostics, and sharp/fuzzy local-polynomial RDD."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/causal
tags: [regression, causal-inference, difference-in-differences, staggered-did, callaway-santanna, sun-abraham, bjs, lpdid, honest-did, rdd]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T08:59:45Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:29:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:22:15Z" }
sources:
  - id: src-causal
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/causal
    title: "MacroEconometricModels.jl src/regression/causal source"
  - id: manual-did
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/difference_in_differences.md
    title: "Staggered Difference-in-Differences manual"
  - id: manual-eslp
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/event_study_lp.md
    title: "Event-Study Local Projections manual"
  - id: manual-rdd
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/regression_discontinuity.md
    title: "Regression Discontinuity Designs manual"
  - id: api-regression
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/regression.md
    title: "Regression Econometrics API reference"
---

The quasi-experimental causal inference suite in `src/regression/causal/` combines staggered Difference-in-Differences (DiD), dynamic panel event-study local projections, and local-polynomial Regression Discontinuity Designs (RDD).[^src-causal][^api-regression] On `PanelData` containers from [Typed Data Containers](../data/containers.md), `estimate_did` dispatches across five staggered-adoption estimators returning a unified `DIDResult`: classical two-way fixed effects (`:twfe`), Callaway-Sant'Anna group-time ATTs (`:callaway_santanna`), Sun-Abraham interaction-weighted cohorts (`:sun_abraham`), Borusyak-Jaravel-Spiess untreated-observation imputation (`:bjs`), and de Chaisemartin-D'Haultfoeuille switching-cell comparisons (`:did_multiplegt`).[^manual-did] For dynamic macro-panel outcomes with serial persistence or non-absorbing treatments, `estimate_did_event_study` fits panel event-study local projections (`EventStudyLP`) and `estimate_did_lp` implements the Dube-Girardi-Jordà-Taylor clean-control LP-DiD specification (`LPDiDResult`) with optional IPW reweighting and pooled pre/post windows, complementing time-series [Local Projections](../multivariate/local-projections.md).[^manual-eslp]

Diagnostic and sensitivity routines quantify threats to TWFE and parallel-trends identification: `bacon_decomposition` partitions static TWFE slopes into $2 \times 2$ timing versus never-treated comparisons (`BaconDecomposition`), `test_negative_weights` audits implicit TWFE cell weights for sign reversals (`NegativeWeightResult`), `test_pretrend` runs joint Wald pre-trend tests (`PretrendTestResult`), and `sensitivity_honest_did` constructs Rambachan-Roth HonestDiD robust confidence sets and breakdown values (`HonestDiDResult`) under relative-magnitudes (`:rm`) or smoothness (`:sd`) parallel-trends relaxations.[^src-causal][^manual-did] Note that when applying `sensitivity_honest_did` to a `:callaway_santanna` `DIDResult`, the event study must be estimated with `base_period=:universal` (anchoring pre-treatment leads to $g - 1$) rather than sequential `:varying` first differences.[^manual-did]

For cross-sectional threshold designs, `estimate_rdd` (returning `RDDResult`) implements sharp and fuzzy local-polynomial RDD around `cutoff` with triangular, Epanechnikov, or uniform kernel weights, automatic MSE-optimal bandwidth selection, and Calonico-Cattaneo-Titiunik (2014) robust bias-corrected confidence intervals and $p$-values.[^src-causal][^manual-rdd] All causal result objects integrate with `report` (with `conf_level=default_ci_level(x)` supported on `DIDResult`, `EventStudyLP`, `LPDiDResult`, and `RDDResult`) and event-study / discontinuity visualization via `plot_result` in [Visualization Engine (`plot_result`)](../infrastructure/plotting.md); `refs` is defined for all eight causal and diagnostic types (including `RDDResult`), `StatsAPI` `coef`/`stderror`/`confint`/`nobs` (and `coefnames`) are defined on all four estimation results (`DIDResult`, `EventStudyLP`, `LPDiDResult`, and `RDDResult`), with `PretrendTestResult` implementing `pvalue` and `dof`; diagnostic structs `BaconDecomposition`, `NegativeWeightResult`, and `HonestDiDResult` have no `StatsAPI` methods.[^api-regression]

# Functions and types

## Result and diagnostic types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`DIDResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/did/types.jl) | `struct DIDResult{T<:AbstractFloat} <: AbstractFrequentistResult` | Event-study and overall ATT container for `estimate_did` storing `att`, `se`, `ci_lower`, `ci_upper`, `event_times`, `reference_period`, optional `group_time_att`, `overall_att`, `att_vcov`, and `base_period` (`confint` and `show`/`report` rescale simultaneous Gaussian-multiplier sup-$t$ bands for `:callaway_santanna` when `att_vcov` has $\ge 2$ active periods) |
| [`EventStudyLP`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/did/types.jl) | `struct EventStudyLP{T<:AbstractFloat} <: AbstractFrequentistResult` | Panel event-study local-projection result storing dynamic `coefficients`, `se`, `ci_lower`, `ci_upper`, `event_times`, per-horizon design/residual/covariance matrices, `clean_controls=true`, and `T_eff` (`report` accepts `conf_level`) |
| [`LPDiDResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/did/types.jl) | `struct LPDiDResult{T<:AbstractFloat} <: AbstractFrequentistResult` | Dube-Girardi-Jordà-Taylor clean-control LP-DiD result storing per-horizon `coefficients`, `se`, `ci_lower`/`ci_upper`, `nobs_per_horizon`, and optional `pooled_post`/`pooled_pre` summaries |
| [`BaconDecomposition`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/did/types.jl) | `struct BaconDecomposition{T<:AbstractFloat}` | Goodman-Bacon TWFE decomposition storing $2 \times 2$ `estimates`, convex `weights`, `comparison_type` (`:treated_vs_untreated`, `:earlier_vs_later`, `:later_vs_earlier`), cohort pairs, and `overall_att` |
| [`NegativeWeightResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/did/types.jl) | `struct NegativeWeightResult{T<:AbstractFloat}` | de Chaisemartin-D'Haultfoeuille TWFE diagnostic storing `has_negative_weights`, `n_negative`, `total_negative_weight`, cell `weights`, and `cohort_time_pairs` |
| [`PretrendTestResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/did/types.jl) | `struct PretrendTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Joint pre-trend Wald test result storing `statistic`, `pvalue`, `df`, `pre_coefficients`, `pre_se`, and `test_type` |
| [`HonestDiDResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/did/types.jl) | `struct HonestDiDResult{T<:AbstractFloat}` | Rambachan-Roth parallel-trends sensitivity result storing `Mbar` / `M`, `robust_ci_lower`, `robust_ci_upper`, `original_ci_lower`, `original_ci_upper`, `breakdown_value`, and `restriction` |
| [`RDDResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/rdd.jl) | `struct RDDResult{T<:AbstractFloat} <: AbstractFrequentistResult` | Sharp or fuzzy local-polynomial RDD result storing `tau_conventional`, `tau_bias_corrected`, `se_conventional`, `se_robust`, `ci_conventional`, `ci_robust`, `pvalue_robust`, bandwidths `h`/`b`, and positive-kernel-weight counts `n_left`/`n_right` (excluding open-support boundary zeros; `report` accepts `conf_level`) |

## Estimation, diagnostic, and sensitivity functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`estimate_did`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/did/estimation.jl) | `estimate_did(pd::PanelData, outcome, treatment; method=:twfe, leads=0, horizon=5, covariates=String[], control_group=:never_treated, cluster=:unit, conf_level=DEFAULT_CI_MICRO, n_boot=200, base_period=:varying, collinearity=:omit, seed=nothing, rng=Random.default_rng()) -> DIDResult{T}` | Estimate staggered DiD via `:twfe` (event-time grid and endpoint bins scale by inferred regular panel cadence `dt`, e.g., biennial `dt=2`), `:callaway_santanna`, `:sun_abraham`, `:bjs`, or `:did_multiplegt` |
| [`estimate_did_event_study`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/did/event_study.jl) | `estimate_did_event_study(pd::PanelData, outcome, treatment; horizon=5, leads=3, lags=4, covariates=String[], cluster=:unit, conf_level=DEFAULT_CI_MICRO) -> EventStudyLP{T}` | Estimate panel event-study local projections in long differences on the switching indicator $\Delta D_{it}$ with time fixed effects and lagged outcome controls |
| [`estimate_did_lp`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/did/lpdid.jl) | `estimate_did_lp(pd::PanelData, outcome, treatment; horizon=5, leads=3, y_lags=0, dy_lags=0, covariates=String[], control_group=:all, treatment_type=:absorbing, stabilization_window=nothing, first_treat_only=false, pre_mean_diff=nothing, reweight=false, balanced_composition=false, cluster=:unit, conf_level=DEFAULT_CI_MICRO, output=:both, post_pooled=nothing, pre_pooled=nothing) -> LPDiDResult{T}` | Estimate clean-control LP-DiD for `:absorbing`, `:non_absorbing`, or `:one_off` treatments with optional reweighting and pooled horizon summaries (`output=:pooled` defaults `post_pooled=(0, horizon)` when both pooled args are `nothing`) |
| [`bacon_decomposition`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/did/diagnostics.jl) | `bacon_decomposition(pd::PanelData, outcome, treatment) -> BaconDecomposition{T}` | Decompose the static TWFE DiD estimate into weighted $2 \times 2$ cohort-timing comparisons |
| [`test_negative_weights`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/did/diagnostics.jl) | `test_negative_weights(pd::PanelData, treatment) -> NegativeWeightResult{T}` | Compute de Chaisemartin-D'Haultfoeuille implicit TWFE cell weights and flag negative-weight contamination |
| [`test_pretrend`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/did/diagnostics.jl) | `test_pretrend(result::Union{DIDResult,EventStudyLP,LPDiDResult}) -> PretrendTestResult{T}` | Joint Wald test that all pre-treatment lead coefficients equal zero |
| [`sensitivity_honest_did`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/did/honest_did.jl) | `sensitivity_honest_did(result::Union{DIDResult,EventStudyLP,LPDiDResult}; restriction=:rm, Mbar=1.0, M=0.0, conf_level=DEFAULT_CI_MICRO) -> HonestDiDResult{T}` (also `(betahat, sigma; num_pre, num_post, ...) -> NamedTuple`) | Construct Rambachan-Roth HonestDiD confidence sets and breakdown thresholds under `:rm` (relative magnitudes) or `:sd` (bounded second differences) |
| [`estimate_rdd`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/causal/rdd.jl) | `estimate_rdd(y, running; cutoff=0.0, fuzzy=nothing, kernel=:triangular, p=1, h=nothing, b=nothing, conf_level=DEFAULT_CI_MICRO) -> RDDResult{T}` | Companion sharp or fuzzy local-polynomial RDD estimator with Calonico-Cattaneo-Titiunik robust bias-corrected inference (also dispatched on `CrossSectionData`) |

# Examples

```julia
using MacroEconometricModels

# Callaway-Sant'Anna staggered DiD, pre-trend Wald test, and HonestDiD sensitivity
mpdta = load_example(:mpdta)
did_cs = estimate_did(mpdta, :lemp, :first_treat;
                      method=:callaway_santanna, leads=3, horizon=3,
                      control_group=:never_treated, base_period=:universal)
report(did_cs)
report(test_pretrend(did_cs))
report(sensitivity_honest_did(did_cs; restriction=:rm, Mbar=1.0))

# Sharp and fuzzy local-polynomial RDD on Head Start county mortality data
hs = load_example(:head_start_rd)
rd_sharp = estimate_rdd(hs, :mort_hs, :povrate60; cutoff=59.1984)
rd_fuzzy = estimate_rdd(hs, :mort_hs, :povrate60; cutoff=59.1984, fuzzy=hs[:, "hs_spend_68"])
report(rd_sharp)
report(rd_fuzzy)
```

# See also

* [Static, Dynamic, IV, Nonlinear, and Heterogeneous Panel Estimators](panel.md) - Baseline two-way FE and HDFE panel regressions underlying TWFE and BJS imputation.
* [Local Projections](../multivariate/local-projections.md) - Time-series Jordà, IV, smooth, state-dependent, and doubly robust local projections.
* [Kernel Density, Local Polynomial, LOWESS, Binscatter, and Spline Nonparametrics](nonparametric.md) - Nonparametric local-polynomial kernel regression closely related to boundary RDD fits.
* [Linear Regression, Instrumental Variables, and Sample Selection](linear-iv.md) - `wild_cluster_bootstrap` for few-cluster DiD policy designs.
* [Visualization Engine (`plot_result`)](../infrastructure/plotting.md) - Event-study ribbon plots and RDD discontinuity figures via `plot_result`.

[^src-causal]: MacroEconometricModels.jl src/regression/causal source
[^manual-did]: Staggered Difference-in-Differences manual
[^manual-eslp]: Event-Study Local Projections manual
[^manual-rdd]: Regression Discontinuity Designs manual
[^api-regression]: Regression Econometrics API reference
