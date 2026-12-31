---
type: Feature
title: "Stationarity Codes, Reversible Transforms, and Frequency Alignment"
description: "FRED stationarity transformation codes, composable reversible DataTransform pipelines, multi-variable trend-cycle filter alignment, gap-safe growth and rolling operators, and mixed-frequency aggregation and disaggregation."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/transform.jl
tags: [data, transforms, stationarity, tcode, frequency-conversion, ragged-edge]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:00:36Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:21:58Z" }
sources:
  - id: src-transform
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/transform.jl
    title: "MacroEconometricModels.jl src/data/transform.jl source"
  - id: src-frequency
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/frequency.jl
    title: "MacroEconometricModels.jl src/data/frequency.jl source"
  - id: src-growth-rolling
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/growth_rolling.jl
    title: "MacroEconometricModels.jl src/data/growth_rolling.jl source"
  - id: src-filter
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/filter.jl
    title: "MacroEconometricModels.jl src/data/filter.jl source"
  - id: manual-stationarity
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/data/stationarity_transforms.md
    title: "Stationarity Transformations manual page"
  - id: manual-ts-containers
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/data/time_series_data.md
    title: "Time Series Containers manual page"
---

Macroeconomic time-series preparation combines the seven McCracken-Ng FRED stationarity codes (`1` level, `2` $\Delta x_t$, `3` $\Delta^2 x_t$, `4` $\ln x_t$, `5` $\Delta \ln x_t$, `6` $\Delta^2 \ln x_t$, `7` $\Delta(x_t/x_{t-1} - 1)$) with a serializable, multi-stage `DataTransform` pipeline.[^manual-stationarity] Calling `scale_data`, `demean_data`, `detrend_data`, `rebase_index`, or `transform_tcode` returns both the transformed [typed container](containers.md) and a fitted `DataTransform` record that composes via `compose_transforms`, applies forward out-of-sample without refitting via `apply_transform`, and unwinds in exact reverse stage order via `invert_transform`—either reconstructing data and forecast levels (`kind=:levels`) or rescaling structural impulse responses and cumulative difference paths (`kind=:irf`).[^src-transform] Date-period alignment covers `Yearly`, `SemiAnnual`, `Quarterly`, `Monthly`, Monday-aligned `Weekly`, and `Daily` calendars, so `detrend_data` records the anchor period coordinate and frequency to align out-of-sample dated `TimeSeriesData` passed with default `time_index = 1:T` to `apply_transform`, while raw-matrix `invert_transform` tracks cumulative `tcode_row_offset` rows before unwinding `detrend` stages.[^src-transform] On `kind=:irf`, `tcode = 7` now integrates twice alongside codes `3` and `6` (including `LPImpulseResponse._cross_cov`), and under cumulative codes (`2, 3, 5, 6, 7`), `invert_transform` recomputes confidence bands and quantiles from transformed `_draws` (using weighted quantiles when weights are attached) on `VARForecast`, `BVARForecast`, `ImpulseResponse`, and `BayesianImpulseResponse`, recomputes symmetric normal bounds from exact transformed `se` (`NaN` without cross-horizon covariance) on `LPImpulseResponse`, and reconstructs `VECMForecast.differences` from inverted `levels` (or propagates scale/detrend/IRF stages otherwise).[^src-filter]

For multi-variable detrending and cyclical extraction, `apply_filter` applies heterogeneous [trend-cycle filters](../timeseries/filters.md) (`:hp`, `:hamilton`, `:beveridge_nelson`, `:baxter_king`, `:boosted_hp`, `:x13`, `:bandpass`, `:polynomial`, `:linear`, or pre-computed filter objects) across columns of `TimeSeriesData` or entity-by-entity on `PanelData`, extracting `cycle` or `trend` components and trimming to their common valid-range intersection; both `apply_filter` and panel `tcode` pipelines (`apply_tcode`, `transform_tcode`, `inverse_tcode`, `apply_transform`) sort each entity chronologically by `time_id` and restore original input row order while preserving per-row `cohort_id` and `time_labels`.[^src-filter][^src-transform] Calendar-coordinate lag, lead, difference, growth-rate, rolling-window, cumulation, and ratio operators (`lag_data`, `lead_data`, `diff_data`, `compute_growth`, `rolling_stats`, `rolling_corr`, `cumulate_data`, `compute_ratio`) automatically detect missing calendar periods and panel entity boundaries so calculations never bridge across temporal gaps or bleed between entities.[^src-growth-rolling]

Mixed-frequency calendar utilities in `src/data/frequency.jl` convert higher-frequency series to coarser buckets (`aggregate_frequency`), interpolate low-frequency aggregates onto high-frequency grids under exact linear aggregation constraints $C \hat{y}_H = y_L$ via Denton-Cholette, Chow-Lin, Fernández, or Litterman GLS (`disaggregate_frequency`), and join heterogeneous release schedules onto a unified calendar grid (`align_data`).[^src-frequency][^manual-ts-containers] Before estimation or [missing-data imputation](cleaning-imputation.md), `inspect_ragged_edge` quantifies leading pre-inception spans, interior holes, and trailing publication lags in a `RaggedEdgeSummary`, while `trim_ragged_edge`, `extract_balanced`, and `pad_horizon` isolate contiguous balanced cores or append forecast horizons; note that `apply_tcode` and `transform_tcode` fall back to first differences (`tcode = 2`) with a warning when log codes encounter non-positive observations unless `strict=true` is set.[^manual-stationarity][^manual-ts-containers]

# Functions and types

## Reversible pipeline types and stationarity transforms

| Symbol | Signature / Definition | Role |
|---|---|---|
| [DataTransform](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/v22_types.jl) | `struct DataTransform{T<:AbstractFloat}` | Composable, JLD2-serializable pipeline storing stage kinds, location/scale parameters, `tcode` level anchors, and polynomial trend coefficients. |
| [RaggedEdgeSummary](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/v22_types.jl) | `struct RaggedEdgeSummary{T<:AbstractFloat}` | Per-variable sample availability diagnostic recording first/last dates, leading/interior/trailing missing counts, and balanced core bounds. |
| [Weekly](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `Weekly::Frequency` | Weekly observation frequency enum instance of `Frequency`. |
| [SemiAnnual](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `SemiAnnual::Frequency` | Semi-annual (half-yearly) observation frequency enum instance of `Frequency`. |
| [apply_tcode](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/transform.jl) | `apply_tcode(d[, tcodes]; strict=false)` / `apply_tcode(y, tcode)` | Apply FRED stationarity transformation codes (`1:7`) to a vector, `TimeSeriesData`, or `PanelData` (`strict` applies to containers, resetting container `tcode` to `1`). |
| [inverse_tcode](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/transform.jl) | `inverse_tcode(d_or_y[, tcodes]; x_prev=nothing)` | Invert FRED stationarity transformation codes (`1:7`) back to original level scales using initial level anchors `x_prev`. |
| [transform_tcode](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/transform.jl) | `transform_tcode(d::Union{TimeSeriesData,PanelData}; tcodes=nothing, strict=false) -> (d_tr, DataTransform)` | Apply FRED `tcode` transformations while capturing pre-sample and end-of-sample level anchors inside a reversible `DataTransform`. |
| [scale_data](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/transform.jl) | `scale_data(d; method=:zscore, vars=nothing, exclude=nothing, skip_binary=true, by_group=false, by_time=false, weights=nothing) -> (d_sc, DataTransform)` | Standardize or robustly scale columns (`:zscore`, `:demean`, `:minmax`, `:iqr`, `:mad`) and return the paired `DataTransform`. |
| [demean_data](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/transform.jl) | `demean_data(d; vars=nothing, exclude=nothing, skip_binary=true, by_group=false, by_time=false, weights=nothing) -> (d_dm, DataTransform)` | Subtract global, within-group, or within-period means (honoring weights) and return the reversible `DataTransform`. |
| [detrend_data](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/transform.jl) | `detrend_data(d::Union{TimeSeriesData,PanelData}; degree=1, breaks=nothing, vars=nothing) -> (d_dt, DataTransform)` | Remove OLS polynomial trends with optional structural breaks and store basis coefficients for in-sample and forecast reconstruction. |
| [rebase_index](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/transform.jl) | `rebase_index(d::Union{TimeSeriesData,PanelData}, base; base_value=100.0, vars=nothing) -> (d_idx, DataTransform)` | Rescale series so the observation or inclusive `Pair` period window `base` averages `base_value`, returning `(d_idx, DataTransform)`. |
| [compose_transforms](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/transform.jl) | `compose_transforms(trs::DataTransform...) -> DataTransform` | Chain multiple `DataTransform` objects in forward execution order so `invert_transform` unwinds them in reverse order. |
| [apply_transform](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/transform.jl) | `apply_transform(d, tr::DataTransform)` | Apply a previously fitted `DataTransform` pipeline forward to new data without refitting location, scale, or trend parameters. |
| [invert_transform](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/transform.jl) | `invert_transform(x, tr::DataTransform; kind=:levels)` | Invert a `DataTransform` pipeline in reverse stage order on containers, forecasts (`kind=:levels`), or impulse responses (`kind=:irf`). |
| [apply_filter](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/filter.jl) | `apply_filter(d::Union{TimeSeriesData,PanelData}, specs; component=:cycle, vars=nothing, kwargs...)` | Apply per-variable or uniform trend-cycle filters and align the output container to the common valid-range intersection. |
| [cycle](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/filter.jl) | `cycle(r::AbstractFilterResult) -> Vector` | Extract the cyclical component vector from a trend-cycle filter result. |
| [trend](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/filter.jl) | `trend(r::AbstractFilterResult) -> Vector` | Extract the estimated trend component vector from a trend-cycle filter result. |

## Gap-safe lag, growth, rolling, and frequency-alignment operators

| Symbol | Signature / Definition | Role |
|---|---|---|
| [lag_data](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/growth_rolling.jl) | `lag_data(d::Union{TimeSeriesData,PanelData}, k=1; vars=nothing, step=:auto, drop_na=false, keep_original=false, suffix=nothing)` | Compute calendar-gap-safe and entity-boundary-safe lags of scalar or vector order `k`. |
| [lead_data](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/growth_rolling.jl) | `lead_data(d::Union{TimeSeriesData,PanelData}, k=1; vars=nothing, step=:auto, drop_na=false, keep_original=false, suffix=nothing)` | Compute calendar-gap-safe and entity-boundary-safe leads of scalar or vector order `k`. |
| [diff_data](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/growth_rolling.jl) | `diff_data(d::Union{TimeSeriesData,PanelData}; k=1, order=1, log_diff=false, vars=nothing, step=:auto, drop_na=false, strict=false)` | Compute `order`-th differences (or log-differences) at lag `k` without bridging calendar holes or panel entity boundaries. |
| [compute_growth](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/growth_rolling.jl) | `compute_growth(d::Union{TimeSeriesData,PanelData}; kind=:pct, span=nothing, scale=100.0, annualize_factor=nothing, vars=nothing, step=:auto, drop_na=false, strict=false)` | Compute `:log`, `:pct`, `:ann_log`, `:ann_pct`, `:yoy_log`, or `:yoy_pct` growth rates using frequency-inferred annualization factors. |
| [rolling_stats](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/growth_rolling.jl) | `rolling_stats(d::Union{TimeSeriesData,PanelData}, window::Int; stat=:mean, q=0.5, min_obs=window, align=:right, vars=nothing)` | Compute within-series or within-entity rolling statistics (`:mean`, `:std`, `:var`, `:median`, `:quantile`, `:min`, `:max`, `:sum`, `:iqr`, or `Function`). |
| [rolling_corr](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/growth_rolling.jl) | `rolling_corr(d::Union{TimeSeriesData,PanelData}, var1, var2, window::Int; min_obs=window, align=:right, name=nothing)` | Compute centered two-pass rolling Pearson correlations in `[-1, 1]` between `var1` and `var2`. |
| [cumulate_data](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/growth_rolling.jl) | `cumulate_data(d::Union{TimeSeriesData,PanelData}; op=:sum, vars=nothing, skip_nan=true, strict=false)` | Accumulate within-series or within-entity cumulative sums, products, or `log1p` log returns (`:sum`, `:prod`, `:log_return`). |
| [compute_ratio](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/growth_rolling.jl) | `compute_ratio(d::AbstractMacroData, num, den; log_scale=false, scale=1.0, name=nothing, append=true, strict=false)` | Compute `scale * (num / den)` or `scale * log(num / den)` across any `AbstractMacroData` container with zero-denominator guards. |
| [aggregate_frequency](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/frequency.jl) | `aggregate_frequency(d::Union{TimeSeriesData,PanelData}, target::Frequency; agg=:mean, complete_only=true)` | Aggregate higher-frequency series to coarser calendar buckets (`:mean`, `:sum`, `:last`, `:first`, `:median`, `:min`, `:max`). |
| [disaggregate_frequency](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/frequency.jl) | `disaggregate_frequency(d_low::TimeSeriesData, target::Frequency; indicators=nothing, method=:denton_cholette, conversion=:sum, rho=nothing, include_intercept=true)` | Temporally disaggregate low-frequency series onto `target` via `:denton_cholette`, `:denton`, `:chow_lin`, `:fernandez`, or `:litterman`. |
| [align_data](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/frequency.jl) | `align_data(datasets...; join=:outer, target_frequency=nothing, low_freq_anchor=:end, rename_duplicates=true) -> TimeSeriesData` | Join two or more same- or mixed-frequency `TimeSeriesData` containers onto a common calendar or integer period grid. |
| [inspect_ragged_edge](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/frequency.jl) | `inspect_ragged_edge(d::TimeSeriesData) -> RaggedEdgeSummary` | Audit per-variable first/last observed dates, leading/interior/trailing missing counts, and the longest balanced core. |
| [trim_ragged_edge](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/frequency.jl) | `trim_ragged_edge(d::TimeSeriesData; mode=:balanced_core, vars=nothing) -> TimeSeriesData` | Trim leading and trailing ragged-edge rows (`:balanced_core` or `:all_missing`) while preserving interior observations. |
| [extract_balanced](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/frequency.jl) | `extract_balanced(d::TimeSeriesData; vars=nothing) -> TimeSeriesData` | Extract the longest contiguous subperiod in which all selected variables are simultaneously finite. |
| [pad_horizon](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/frequency.jl) | `pad_horizon(d::TimeSeriesData, horizon::Int) -> TimeSeriesData` | Append `horizon` trailing `NaN` rows with frequency-aware extrapolated calendar dates for out-of-sample forecasting. |

# Examples

```julia
using MacroEconometricModels

# Reversible FRED tcode + z-score pipeline with IRF Jacobian inversion
md = load_example(:fred_md)
core = extract_balanced(md[:, ["INDPRO", "CPIAUCSL", "FEDFUNDS"]])[end-179:end, :]
d_tc, t_tc = transform_tcode(core)
d_sc, t_sc = scale_data(d_tc; method=:zscore)
pipe = compose_transforms(t_tc, t_sc)

var_sc = estimate_var(d_sc, 2)
ir_lvl = invert_transform(irf(var_sc, 8; method=:cholesky, ci_method=:none), pipe; kind=:irf)
report(ir_lvl)

# Chow-Lin temporal disaggregation of quarterly real GDP using monthly INDPRO
qd = load_example(:fred_qd)
gdpc_m = disaggregate_frequency(qd["2000Q1" => "2019Q4", ["GDPC1"]], Monthly;
                                indicators=md["2000-01" => "2019-12", ["INDPRO"]],
                                method=:chow_lin, conversion=:mean)
report(describe_data(gdpc_m))
```

# See also

* [Typed Data Containers and Tabular Interoperability](containers.md) - `TimeSeriesData` and `PanelData` containers storing `Frequency` and `tcode` metadata.
* [Data Diagnostics, Outlier Cleaning, and Missing-Data Imputation](cleaning-imputation.md) - McCracken-Ng outlier screening and dynamic-factor ragged-edge imputation.
* [Trend-Cycle Decomposition Filters](../timeseries/filters.md) - standalone `filter_hp`, `filter_hamilton`, `filter_baxter_king`, and `filter_boosted_hp` routines wrapped by `apply_filter`.
* [FAVAR and Mixed-Frequency Nowcasting](../multivariate/favar-nowcast.md) - mixed-frequency dynamic factor nowcasting consuming ragged-edge panels assembled by `align_data`.

[^src-transform]: MacroEconometricModels.jl src/data/transform.jl source
[^src-frequency]: MacroEconometricModels.jl src/data/frequency.jl source
[^src-growth-rolling]: MacroEconometricModels.jl src/data/growth_rolling.jl source
[^src-filter]: MacroEconometricModels.jl src/data/filter.jl source
[^manual-stationarity]: Stationarity Transformations manual page
[^manual-ts-containers]: Time Series Containers manual page
