---
type: Feature
title: "Data Diagnostics, Outlier Cleaning, and Missing-Data Imputation"
description: "Container validation, robust outlier detection and winsorization, missing-data taxonomy and Little's MCAR test, four-family single imputation, and Rubin-Barnard-Rubin multiple-imputation pooling."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/imputation.jl
tags: [data, validation, outliers, missing-data, imputation, multiple-imputation]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:00:36Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:21:58Z" }
sources:
  - id: src-imputation
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/imputation.jl
    title: "MacroEconometricModels.jl src/data/imputation.jl source"
  - id: src-multiple-imputation
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/multiple_imputation.jl
    title: "MacroEconometricModels.jl src/data/multiple_imputation.jl source"
  - id: src-missing-diag
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/missing_diagnostics.jl
    title: "MacroEconometricModels.jl src/data/missing_diagnostics.jl source"
  - id: src-outliers
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/outliers.jl
    title: "MacroEconometricModels.jl src/data/outliers.jl source"
  - id: src-validation
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/validation.jl
    title: "MacroEconometricModels.jl src/data/validation.jl source"
  - id: src-v22-types
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/v22_types.jl
    title: "MacroEconometricModels.jl src/data/v22_types.jl source"
  - id: src-tables-v2
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/tables_v2.jl
    title: "MacroEconometricModels.jl src/reporting/tables_v2.jl source"
  - id: manual-missing
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/data/missing_data_imputation.md
    title: "Missing Data Imputation manual page"
  - id: manual-stationarity
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/data/stationarity_transforms.md
    title: "Stationarity Transformations manual page"
---

Data quality auditing, outlier treatment, and missing-data repair operate uniformly across [typed data containers](containers.md).[^src-validation][^manual-missing] `diagnose` scans for `NaN`, `Inf`, zero-variance constant columns, and short samples (`DataDiagnostic`), `validate_for_model` enforces estimator-specific dimensionality and finiteness preconditions before fitting, and `dropna`, `keeprows`, and `fix` provide fast deterministic row filtering and repair.[^src-validation] For heavy-tailed or pandemic-era spikes (such as the McCracken-Ng $10 \times \text{IQR}$ FRED-MD screen), `detect_outliers` and `clean_outliers` support `:iqr`, `:mad`, and `:zscore` rules with zero-dispersion tie protection (disabling screening cleanly when IQR or MAD vanishes) and `:nan`, `:clip`, `:median`, or `:local_median` replacement, complemented by survey-weight-aware `winsorize_data` and `trim_data`.[^src-outliers][^manual-stationarity]

Missing-data taxonomy and single imputation follow a structured pipeline: `diagnose_missing` classifies leading, interior, max-gap, trailing, and co-missing patterns into a `MissingDiagnostic` (visualized directly via [plotting](../infrastructure/plotting.md)), and `test_mcar` runs Little's (1988) affine-invariant Gaussian EM $\chi^2$ test (`MCARTestResult` implementing `StatsAPI.pvalue` and `Tables.jl`), excluding globally constant columns (exact equality against the first finite entry) from degrees of freedom and quadratic forms and applying the `(n - 1) / n` unbiased covariance scaling factor.[^src-v22-types][^src-missing-diag][^src-tables-v2][^manual-missing] `impute_data` unifies four single-imputation families—univariate interpolation and Kalman state-space smoothers (`:locf`, `:nocb`, `:linear`, `:pchip`, `:cubic_spline`, `:akima`, `:moving_median`, `:moving_mean`, `:kalman_level`, `:kalman_trend`, `:kalman_bsm`, `:kalman_arima`), `tcode`-aware multivariate dynamic factor and EM-PCA models (`:dfm`, `:em_pca`, `:gdfm`, `:fhlz`), cross-sectional donor/regression methods (`:mean`, `:median`, `:group_mean`, `:group_median`, `:hot_deck`, `:knn`, `:em_mvn` with column-mean backfilling for all-`NaN` rows, `:pmm`, `:mice`), and two-way fixed-effect nuclear-norm matrix completion (`:panel_em_pca`, `:mc_nnm`)—optionally returning an `ImputationResult` wrapper with exact imputation masks and domain preservation (`{0, 1}` binaries, integers, and positive log-code domains).[^src-imputation][^manual-missing]

For proper post-imputation uncertainty quantification, `impute_multiple` generates $M \ge 2$ stochastic completed datasets (`MultipleImputationData`) using pre-drawn `UInt64` sub-seeds that guarantee bit-exact single-thread versus multi-thread reproducibility (`reproduce` in [core runtime](../infrastructure/core-runtime.md)).[^src-multiple-imputation][^manual-missing] In `:mice`, log transformation codes (`tcode in (4, 5, 6)`) take precedence over integer/count domain rounding and Poisson PMM routing applies only to bounded discrete count columns (non-negative integers with `n >= 10`, `maximum <= 500`, and `length(unique) <= n ÷ 2`) so large continuous integer-valued series are not routed to Poisson PMM; in `:kalman_arima`, stationary `d == 0` models center the observation intercept at the unconditional mean `c / (1 - sum(phi))` (falling back to the sample mean when `|1 - sum(phi)| <= 1e-8`).[^src-multiple-imputation] `pool_mi` combines any `StatsAPI`-conforming estimator across the $M$ completed datasets via Rubin's (1987) variance decomposition and Barnard-Rubin (1999) finite-sample degrees of freedom into an `MIPooledModel` (treating identical draws or relative-ULP zero between-imputation variance `<= 100 * eps(Float64)^2 * max(W_jj, beta[j]^2, floatmin(Float64))` as `riv = 0, fmi = 0`, and exposing `coefnames`, `confint`, `nobs`, `islinear`, `Tables.jl`, and `report`), while `test_wald_mi` executes the Li-Raghunathan-Rubin $D_1$ joint $F$-test (`MIWaldTestResult`, also implementing `Tables.jl`); note that `impute_data` defaults to `fill_edges=false` (leaving leading/trailing ragged edges untouched across ordered `TimeSeriesData` and `PanelData`, including Family-C methods, unless requested), whereas `impute_multiple` defaults to `fill_edges=true`.[^src-tables-v2][^manual-missing]

# Functions and types

## Diagnostic, outlier, and multiple-imputation result types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [DataDiagnostic](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/validation.jl) | `struct DataDiagnostic` | Per-variable cleanliness summary recording `n_nan`, `n_inf`, `is_constant`, `is_short`, `varnames`, and overall `is_clean`. |
| [OutlierDiagnostic](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/v22_types.jl) | `struct OutlierDiagnostic{T<:AbstractFloat}` | Outlier screening report holding `method`, `threshold`, per-column `n_outliers`, `pct_outliers`, cutoffs, and `mask::BitMatrix`. |
| [MissingDiagnostic](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/v22_types.jl) | `struct MissingDiagnostic{T<:AbstractFloat}` | Missingness taxonomy result storing leading, interior, max-gap, and trailing counts, variable pattern tags, `co_missing`, and `missing_mask`. |
| [MCARTestResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/v22_types.jl) | `struct MCARTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Little's (1988) multivariate MCAR $\chi^2$ test result storing `statistic`, `df`, `pvalue`, pattern counts, and Gaussian EM moments. |
| [ImputationResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/v22_types.jl) | `struct ImputationResult{D<:AbstractMacroData,T<:AbstractFloat}` | Provenance wrapper returned by `impute_data(...; return_result=true)` storing `data`, `original_data`, `imputed_mask`, counts, and convergence metadata. |
| [MultipleImputationData](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/v22_types.jl) | `struct MultipleImputationData{D<:AbstractMacroData,T<:AbstractFloat}` | Ensemble of $M$ stochastic completed datasets paired with `original_data`, `imputed_mask`, `method`, and `ReproManifest`. |
| [MIPooledModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/v22_types.jl) | `struct MIPooledModel{T<:AbstractFloat}` | Rubin and Barnard-Rubin pooled parameter model storing `beta`, `vcov_total`, `vcov_within`, `vcov_between`, `dof_mi`, `riv`, and `fmi`. |
| [MIWaldTestResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/v22_types.jl) | `struct MIWaldTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Li-Raghunathan-Rubin $D_1$ joint Wald $F$-test result on linear restrictions $R\theta = r$ for `MIPooledModel`. |

## Validation, outlier cleaning, and imputation functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [diagnose](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/validation.jl) | `diagnose(d::AbstractMacroData) -> DataDiagnostic` | Audit `d` for `NaN`s, `Inf`s, constant zero-variance columns, and insufficient observation counts. |
| [validate_for_model](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/validation.jl) | `validate_for_model(d::AbstractMacroData, model_type::Symbol)` | Validate container finiteness, sample size, and variable count against `model_type` (e.g., `:var`, `:arima`, `:ols`), throwing `DataValidationError` on failure. |
| [fix](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/validation.jl) | `fix(d::AbstractMacroData; method=:listwise, drop_constant=true, preserve_binary=true)` | Repair non-finite entries and constant columns via `:listwise` deletion, linear `:interpolate`, or column `:mean` substitution. |
| [dropna](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/validation.jl) | `dropna(d::AbstractMacroData; vars=nothing) -> AbstractMacroData` | Drop rows containing any `NaN` or `Inf` across all columns (or selected `vars`), throwing `DataValidationError` if zero rows remain. |
| [keeprows](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/validation.jl) | `keeprows(d::AbstractMacroData, mask_or_indices) -> AbstractMacroData` | Subset rows of `TimeSeriesData`, `PanelData`, or `CrossSectionData` by boolean mask or integer index vector while preserving metadata. |
| [detect_outliers](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/outliers.jl) | `detect_outliers(d::AbstractMacroData; method=:iqr, threshold=10.0, skip_binary=true, by_group=false, by_time=false, vars=nothing) -> OutlierDiagnostic` | Screen finite observations for outliers using `:iqr`, `:mad`, or `:zscore` dispersion cutoffs with zero-IQR tie protection. |
| [clean_outliers](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/outliers.jl) | `clean_outliers(d::AbstractMacroData; method=:iqr, threshold=10.0, action=:nan, window=5, skip_binary=true, by_group=false, by_time=false, vars=nothing)` | Flag outliers via `detect_outliers` and replace cells using `:nan`, boundary `:clip`, global `:median`, or rolling `:local_median`. |
| [winsorize_data](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/outliers.jl) | `winsorize_data(d::AbstractMacroData; limits=(0.01, 0.99), by_group=false, by_time=false, weights=nothing, skip_binary=true, vars=nothing)` | Clamp lower and upper empirical tail quantiles (honoring survey weights) without dropping observations. |
| [trim_data](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/outliers.jl) | `trim_data(d::AbstractMacroData; limits=(0.01, 0.99), by_group=false, by_time=false, weights=nothing, skip_binary=true, vars=nothing, drop_rows=false)` | Mask tail observations outside quantile `limits` to `NaN` (or remove affected rows when `drop_rows=true`). |
| [diagnose_missing](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/missing_diagnostics.jl) | `diagnose_missing(d::AbstractMacroData) -> MissingDiagnostic` | Decompose missingness into leading, interior, max-gap, trailing, monotone/ragged/sporadic pattern classes, and pairwise co-missing counts. |
| [test_mcar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/missing_diagnostics.jl) | `test_mcar(d; max_iter=500, tol=1e-8, ridge=1e-8) -> MCARTestResult` | Execute Little's (1988) global multivariate Missing Completely at Random $\chi^2$ test via standardized Gaussian EM. |
| [impute_data](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/imputation.jl) | `impute_data(d; method=:auto, vars=nothing, max_gap=nothing, fill_edges=false, preserve_domain=true, return_result=false, r=nothing, k=5, k_donors=5, max_cycles=10, lambda=nothing, tcode_transform=true, rng=Random.default_rng(), seed=nothing, kwargs...)` | Unified four-family single-imputation interface returning completed container `D` (or `ImputationResult{D,T}` when `return_result=true`). |
| [impute_multiple](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/multiple_imputation.jl) | `impute_multiple(d; M=20, method=:auto, vars=nothing, max_cycles=10, k_donors=5, continuous_method=:pmm, preserve_domain=true, r=nothing, p=nothing, lambda=nothing, tcode_transform=true, fill_edges=true, max_gap=nothing, s=nothing, seasonal=:dummy, p_ar=1, d_ar=1, q_ar=0, rng=nothing, seed=nothing, threaded=true) -> MultipleImputationData` | Generate $M \ge 2$ stochastic completed datasets with thread-count-invariant seeding (`:auto`, `:mice`, `:pmm`, `:em_mvn`, `:dfm`, `:kalman_trend`, `:kalman_bsm`, `:kalman_arima`, `:mc_nnm_boot`, `:hot_deck`). |
| [pool_mi](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/multiple_imputation.jl) | `pool_mi(estimator_fn_or_models[, mi]; conf_level=nothing, dof_complete=nothing[, method=:custom]) -> MIPooledModel` | Fit `estimator_fn` across `MultipleImputationData` (or pool fitted models, accepting `method=:custom`) using Rubin's rules and Barnard-Rubin small-sample degrees of freedom. |
| [test_wald_mi](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/multiple_imputation.jl) | `test_wald_mi(m::MIPooledModel, R_or_indices[, r]) -> MIWaldTestResult` | Compute the Li-Raghunathan-Rubin $D_1$ joint Wald $F$-test for linear hypotheses $R\theta = r$ or zero-index subsets on `MIPooledModel`. |
| [pvalue](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/missing_diagnostics.jl) | `pvalue(r::Union{MCARTestResult,MIPooledModel,MIWaldTestResult}) -> AbstractFloat or Vector` | `StatsAPI.pvalue` accessor returning the asymptotic $\chi^2$ or $F$-distribution p-value of MCAR, MI Wald, and package hypothesis tests (or coefficient p-value vector on `MIPooledModel`). |
| [coefnames](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/multiple_imputation.jl) | `coefnames(m::MIPooledModel) -> Vector{String}` | `StatsAPI.coefnames` accessor returning parameter names of a pooled multiple-imputation model (and standard regression models). |
| [confint](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/multiple_imputation.jl) | `confint(m::MIPooledModel; level=m.conf_level) -> Matrix` | `StatsAPI.confint` accessor computing two-sided Barnard-Rubin $t$-distribution confidence intervals `[lower upper]`. |
| [nobs](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/multiple_imputation.jl) | `nobs(x) -> Int` | `StatsAPI.nobs` accessor returning the observation count on `AbstractMacroData` containers, `MIPooledModel`, and fitted econometric models. |
| [islinear](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/multiple_imputation.jl) | `islinear(m::MIPooledModel) -> Bool` | `StatsAPI.islinear` trait reporting whether the pooled underlying estimator is linear. |

# Examples

```julia
using MacroEconometricModels

# Missingness audit, Little's MCAR test, and Rubin MI pooling on Mroz (1987)
mroz = load_example(:mroz)
report(diagnose_missing(mroz[:, [:lwage, :educ, :exper, :age, :kidslt6]]))
report(test_mcar(mroz[:, [:lwage, :educ, :exper, :age, :kidslt6]]))

mi = impute_multiple(mroz; M=5, method=:mice, max_cycles=4, seed=2026)
pooled = pool_mi(mi) do d_m
    estimate_reg(d_m, :lwage, [:educ, :exper, :expersq, :age, :kidslt6])
end
report(pooled)
report(test_wald_mi(pooled, [4, 5]))
```

# See also

* [Typed Data Containers and Tabular Interoperability](containers.md) - `TimeSeriesData`, `PanelData`, and `CrossSectionData` containers validated and repaired by this module.
* [Stationarity Codes, Reversible Transforms, and Frequency Alignment](transforms.md) - FRED `tcode` transformations paired with `detect_outliers` and `tcode_transform=true` DFM imputation.
* [Linear State-Space and Unobserved Components](../timeseries/statespace.md) - Durbin-Koopman `kalman_simulation_smoother` state-space posterior draws complementing `:kalman_*` imputation.
* [Core Type Hierarchy, Error Taxonomy, Serialization, and Reproducibility](../infrastructure/core-runtime.md) - `DataValidationError` diagnostics and `reproduce` verification for `MultipleImputationData`.

[^src-imputation]: MacroEconometricModels.jl src/data/imputation.jl source
[^src-multiple-imputation]: MacroEconometricModels.jl src/data/multiple_imputation.jl source
[^src-missing-diag]: MacroEconometricModels.jl src/data/missing_diagnostics.jl source
[^src-outliers]: MacroEconometricModels.jl src/data/outliers.jl source
[^src-validation]: MacroEconometricModels.jl src/data/validation.jl source
[^src-v22-types]: MacroEconometricModels.jl src/data/v22_types.jl source
[^src-tables-v2]: MacroEconometricModels.jl src/reporting/tables_v2.jl source
[^manual-missing]: Missing Data Imputation manual page
[^manual-stationarity]: Stationarity Transformations manual page
