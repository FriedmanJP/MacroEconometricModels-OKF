---
type: Feature
title: "Panel and Cross-Section Preprocessing Operators"
description: "Longitudinal panel balancing, cross-sectional slicing, multi-axis panel collapse, within/between/FOD projections, Mundlak means, staggered event-time builders, and survey-weighted design-matrix expansions."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel_ops.jl
tags: [data, preprocessing, panel, cross-section, fixed-effects, event-study]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:00:36Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:21:58Z" }
sources:
  - id: src-panel-ops
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel_ops.jl
    title: "MacroEconometricModels.jl src/data/panel_ops.jl source"
  - id: src-panel
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl
    title: "MacroEconometricModels.jl src/data/panel.jl source"
  - id: src-cross-section
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/cross_section.jl
    title: "MacroEconometricModels.jl src/data/cross_section.jl source"
  - id: manual-panel-data
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/data/panel_data.md
    title: "Panel Data Containers manual page"
  - id: manual-cs-data
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/data/cross_section_data.md
    title: "Cross-Section Containers manual page"
---

Longitudinal and microeconometric preprocessing operators transform [typed containers](containers.md) immutably without mutating input samples or bleeding observations across entity or calendar boundaries.[^manual-panel-data][^manual-cs-data] On `PanelData`, `panel_lag`, `panel_lead`, and `panel_diff` (together with column-appending wrappers `add_panel_lag`, `add_panel_lead`, and `add_panel_diff`) resolve exact per-entity period hash lookups $t \mp k$, emitting `NaN` across irregular wave gaps rather than shifting rows positionally.[^src-panel] `balance_panel` unifies non-imputing structural alignment (`:intersect`, `:complete_groups`, `:pad_nan`) with two-way fixed-effect EM-PCA dynamic factor completion (`method=:dfm`, `scope=:global` or `:within_entity`), while `balance_series` completes ragged `TimeSeriesData` blocks via DFM smoothing.[^src-panel][^manual-panel-data]

Cross-container and fixed-effect operators in `src/data/panel_ops.jl` connect panel structures to cross-sectional and causal estimators.[^src-panel-ops] `cross_section_at` extracts a single period into a labelled `CrossSectionData`, and `collapse_panel` aggregates along `:group` (`CrossSectionData`), `:time` (`TimeSeriesData`), or `:cohort` (`PanelData`) across eleven summary statistics.[^manual-panel-data] `transform_within` performs group, time, or unbalanced two-way alternating-projection demeaning (using weighted Irons-Tuck sweeps when weights are supplied) rather than invalid balanced double-demeaning; `transform_between` computes entity means; `transform_fod` implements orthonormal Arellano-Bover forward orthogonal deviations for dynamic [panel estimators](../regression/panel.md); `add_mundlak_means` appends entity means for correlated random effects; and `add_event_time` plus `make_event_indicators` construct relative treatment times and endpoint-binned event-study dummies for [difference-in-differences causal inference](../regression/causal.md), treating only `cohort_id == 0` as never-treated so negative adoption periods remain valid treated cohorts.[^src-panel-ops][^manual-panel-data] `cross_section_at`, `collapse_panel`, `transform_within`, `transform_fod`, and `add_mundlak_means` accept scalar variable selectors (`Int`, `Symbol`, or `AbstractString`) in addition to collections and reject `Bool` selectors.[^src-panel-ops]

Design-matrix builders in `src/data/cross_section.jl` construct categorical indicators, interaction terms, polynomials, and quantile bins with strict `NaN` propagation and automatic survey-weight support.[^src-cross-section] `encode_dummies` expands discrete columns while propagating `NaN` across all generated indicators instead of silently coding missing rows into the omitted reference level; `add_interactions` optionally mean-centers factors (using `d.weights` when `weighted=true`); `add_polynomials` supports double-pass Modified Gram-Schmidt orthonormal bases (`orthogonal=true`); and `bin_quantiles` collapses exact ties into shared cumulative-weight mass so identical values never split across adjacent quantile bins.[^manual-cs-data]

# Functions and types

## Panel balancing, aggregation, projections, and lag/event builders

| Symbol | Signature / Definition | Role |
|---|---|---|
| [balance_panel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl) | `balance_panel(pd::PanelData; method=:dfm, scope=:global, window=nothing, min_periods=1, r=3, p=2, preserve_binary=true, tol=1e-12, max_iter=500) -> PanelData` | Balance an unbalanced panel via global/entity DFM factor imputation (`:dfm`) or structural alignment (`:intersect`, `:inner`, `:complete_groups`, `:pad_nan`). |
| [balance_series](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl) | `balance_series(ts::TimeSeriesData; method=:dfm, r=3, p=2, preserve_binary=true) -> TimeSeriesData` | Impute missing and ragged-edge cells of a multivariate `TimeSeriesData` container using dynamic factor smoothing. |
| [cross_section_at](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel_ops.jl) | `cross_section_at(pd::PanelData, period; vars=nothing) -> CrossSectionData` | Slice a single integer period or calendar label from `pd` into a `CrossSectionData` carrying `group_names` as `obs_labels`. |
| [collapse_panel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel_ops.jl) | `collapse_panel(pd::PanelData; by=:group, stats=[:mean], vars=nothing, weights=nothing)` | Collapse `pd` along `:group` (`CrossSectionData`), `:time` (`TimeSeriesData`), or `:cohort` (`PanelData`) across selected summary statistics. |
| [transform_within](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel_ops.jl) | `transform_within(pd::PanelData; effect=:twoway, vars=nothing, weights=nothing, tol=1e-12, max_iter=2000) -> PanelData` | Project out `:group`, `:time`, or unbalanced `:twoway` fixed effects via alternating projections while resetting transformed `tcode` entries to `1`. |
| [transform_between](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel_ops.jl) | `transform_between(pd::PanelData; vars=nothing, weights=nothing) -> CrossSectionData` | Collapse each panel entity to its (optionally weighted) time-series mean as a `CrossSectionData` container. |
| [transform_fod](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel_ops.jl) | `transform_fod(pd::PanelData; vars=nothing) -> PanelData` | Apply Arellano-Bover orthonormal forward orthogonal deviations within each entity, dropping each entity's terminal period. |
| [add_mundlak_means](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel_ops.jl) | `add_mundlak_means(pd::PanelData; vars=nothing, prefix="mean_") -> PanelData` | Append within-entity time averages of selected covariates for Mundlak correlated random-effects specifications. |
| [add_event_time](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel_ops.jl) | `add_event_time(pd::PanelData; name="event_time") -> PanelData` | Append relative event time $t - g_i$ (`NaN` for never-treated `cohort_id == 0` entities) using `pd.cohort_id`. |
| [make_event_indicators](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel_ops.jl) | `make_event_indicators(pd::PanelData; window=-4:8, ref=-1, bin_endpoints=true, prefix="event_") -> PanelData` | Generate event-study indicator columns over `window` omitting reference period `ref` and optionally binning out-of-window endpoints. |
| [panel_lag](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl) | `panel_lag(pd::PanelData, var, k::Int=1; step=:unit) -> Vector` | Extract a gap-aware within-entity $k$-period lag vector for `var` (`NaN` across missing periods and entity starts). |
| [panel_lead](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl) | `panel_lead(pd::PanelData, var, k::Int=1; step=:unit) -> Vector` | Extract a gap-aware within-entity $k$-period lead vector for `var` (`NaN` across missing periods and entity ends). |
| [panel_diff](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl) | `panel_diff(pd::PanelData, var, k::Int=1; step=:unit) -> Vector` | Compute a gap-aware within-entity $k$-period difference vector $x_{i,t} - x_{i,t-k}$. |
| [add_panel_lag](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl) | `add_panel_lag(pd::PanelData, var, k::Int=1; step=:unit) -> PanelData` | Return a new `PanelData` appending the within-entity $k$-period lag column named `"lag{k}_{var}"`. |
| [add_panel_lead](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl) | `add_panel_lead(pd::PanelData, var, k::Int=1; step=:unit) -> PanelData` | Return a new `PanelData` appending the within-entity $k$-period lead column named `"lead{k}_{var}"`. |
| [add_panel_diff](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl) | `add_panel_diff(pd::PanelData, var, k::Int=1; step=:unit) -> PanelData` | Return a new `PanelData` appending the within-entity $k$-period difference column named `"d_{var}"` (`k == 1`) or `"d{k}_{var}"` (`k > 1`). |

## Cross-section and panel design-matrix expansions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [encode_dummies](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/cross_section.jl) | `encode_dummies(d_or_df, cols; drop_first=true, ref=nothing, prefix=true, keep_original=false)` | Expand discrete categorical columns into `{0, 1}` dummy indicators on `CrossSectionData`, `PanelData`, or `DataFrame` while propagating `NaN`. |
| [add_interactions](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/cross_section.jl) | `add_interactions(d, pairs; center=false, weighted=true)` | Append pairwise or higher-order multiplicative interaction columns joined by `":"` (`:a => :b`) with optional survey-weighted mean centering. |
| [add_polynomials](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/cross_section.jl) | `add_polynomials(d, vars; degree=2, orthogonal=false)` | Append raw power columns (`x^2, ..., x^degree`) or Modified Gram-Schmidt orthonormal polynomial terms (`orthogonal=true`). |
| [bin_quantiles](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/cross_section.jl) | `bin_quantiles(d::Union{CrossSectionData,PanelData}, var, n_bins::Int=5; by=nothing, weights=nothing, labels=:index, name=nothing)` | Partition `var` (globally, or within `:time`/`:group` on `PanelData`) into tie-consistent empirical-CDF quantile bins (`labels=:index` in `1..n_bins` or `:midpoint` weighted bin means). |

# Examples

```julia
using MacroEconometricModels

# Staggered event-time indicators and cohort collapse on Callaway-Sant'Anna mpdta
mpdta = load_example(:mpdta)
mp_ev = make_event_indicators(add_event_time(mpdta); window=-3:3, ref=-1, bin_endpoints=true)
pd_coh = collapse_panel(mpdta; by=:cohort, stats=[:mean], vars=[:lemp, :lpop])
report(panel_summary(pd_coh))

# Dummy encoding, centered interaction, and orthonormal cubic terms on Mroz (1987)
mroz = load_example(:mroz)
mroz_x = encode_dummies(mroz, :kidslt6; drop_first=true)
mroz_x = add_interactions(mroz_x, [:educ => :exper]; center=true)
mroz_x = add_polynomials(mroz_x, [:exper]; degree=3, orthogonal=true)
report(describe_data(mroz_x[:, ["kidslt6_1", "educ:exper", "exper^2", "exper^3"]]))
```

# See also

* [Typed Data Containers and Tabular Interoperability](containers.md) - `PanelData`, `CrossSectionData`, `xtset`, and survey-weight metadata consumed by preprocessing operators.
* [Data Diagnostics, Outlier Cleaning, and Missing-Data Imputation](cleaning-imputation.md) - nuclear-norm matrix completion (`:mc_nnm`) and MICE imputation for unbalanced panels and surveys.
* [Panel Regression Estimators](../regression/panel.md) - fixed-effects, random-effects, Hausman-Taylor, and dynamic panel GMM models consuming preprocessed `PanelData`.
* [Difference-in-Differences and Regression Discontinuity](../regression/causal.md) - staggered DiD and event-study estimators aligned with `cohort_id` and `make_event_indicators`.

[^src-panel-ops]: MacroEconometricModels.jl src/data/panel_ops.jl source
[^src-panel]: MacroEconometricModels.jl src/data/panel.jl source
[^src-cross-section]: MacroEconometricModels.jl src/data/cross_section.jl source
[^manual-panel-data]: Panel Data Containers manual page
[^manual-cs-data]: Cross-Section Containers manual page
