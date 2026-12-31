---
type: Feature
title: "Typed Data Containers and Tabular Interoperability"
description: "Observation-major TimeSeriesData, PanelData, and CrossSectionData containers with calendar indexing, immutable column ergonomics, Tables.jl interoperability, and direct estimator dispatch."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl
tags: [data, containers, timeseries, panel, cross-section, tables-jl]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:00:36Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:27:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-26T13:59:17Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:21:58Z" }
sources:
  - id: src-data-types
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl
    title: "MacroEconometricModels.jl src/data/types.jl source"
  - id: src-data-dir
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/data
    title: "MacroEconometricModels.jl src/data directory"
  - id: manual-ts-data
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/data/time_series_data.md
    title: "Time Series Containers manual page"
  - id: manual-panel-data
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/data/panel_data.md
    title: "Panel Data Containers manual page"
  - id: manual-cs-data
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/data/cross_section_data.md
    title: "Cross-Section Containers manual page"
  - id: manual-tables-interop
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/data/tables_interoperability.md
    title: "Tabular Interoperability manual page"
  - id: api-data
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/data.md
    title: "Data Architecture API reference"
---

The data container layer wraps observation-major floating-point matrices (`Float32` or `Float64`) in three concrete subtypes of `AbstractMacroData`: `TimeSeriesData`, `PanelData`, and `CrossSectionData`.[^src-data-types] `TimeSeriesData` pairs a $T \times k$ numeric matrix with a `Frequency` enum tag, integer `time_index`, calendar `dates` (`Date`, `DateTime`, or `String`), per-column FRED stationarity codes (`tcode` in `1:7`), variable descriptions (`vardesc`), and bibliographic `source_refs`, supporting zero-copy `@view` subarrays and inclusive `Pair` calendar slicing (`"1985Q1" => "2007Q4"`) without type piracy on `Base.:(:)`.[^manual-ts-data] `PanelData` (constructed directly or registered from a `DataFrame` via `xtset`) maintains lexicographically sorted `(group_id, time_id)` longitudinal records with entity `group_names`, optional non-integer `time_labels`, and optional staggered-adoption `cohort_id`, while `CrossSectionData` stores microeconometric survey matrices alongside integer `obs_id`, string `obs_labels`, and validated non-negative sampling `weights`.[^manual-panel-data][^manual-cs-data]

Immutable column and row ergonomics (`with_vars`, `keep_vars`, `drop_vars`, `rename_vars`, `subset_data`, `drop_missing`, `with_dates`, `with_desc`, `with_obs_labels`, `with_weights`) return independent containers preserving attached metadata, complemented by explicit in-place metadata mutators (`rename_vars!`, `set_dates!`, `set_time_index!`, `set_obs_id!`, `set_vardesc!`), where `rename_vars!` rejects duplicate names with `ArgumentError` and rebuilds `vardesc` in a fresh dictionary so cyclic or swapping vector renames never overwrite descriptions.[^src-data-dir] Descriptive moment tables come from `describe_data` (`DataSummary`) and `panel_summary` (`PanelSummary`): the three containers together with `DataSummary` (as well as `IOData` and `DataDiagnostic`, but not `PanelSummary`) satisfy the full `Tables.jl` source interface (`istable`, `columnaccess`, `rowaccess`, `schema`, `columns`, `rows`), round-trip losslessly with `DataFrame`, and export to RFC-4180 CSV via [reporting](../infrastructure/reporting.md), while the three data containers (`TimeSeriesData`, `PanelData`, `CrossSectionData`) render trajectory and correlation exhibits via `plot_result` and persist atomically via `save_model` (neither `DataSummary` nor `PanelSummary` dispatches `plot_result`).[^manual-tables-interop]

Container-dispatched wrappers in `src/data/convert.jl` forward variable names and calendar dates into univariate, multivariate, structural, and microeconometric estimators—covering regime-switching time-series models, structural DSGE and rational-inattention likelihoods, structural DSGE-VAR wrappers (`marginal_likelihood`, `select_dsge_var_lambda`, `estimate_dsge_var`) on `TimeSeriesData` (accepting `Economy` across all three, accepting `SSJEconomySolution` cleanly on `marginal_likelihood`, and automatically matching `Symbol.(d.varnames)` against model observables when `observables=nothing`; note that `select_dsge_var_lambda` and `estimate_dsge_var` include `SSJEconomySolution` in their `TimeSeriesData` union in `src/data/convert.jl` but lack `AbstractMatrix` overloads in `src/structural/abcd/dsge_var.jl`, so pass `to_abcd(sol, observables)` instead; `#1136`), column-selector cross-sectional regressions (`estimate_iv`, `estimate_qreg`, `estimate_robust`, `estimate_heckman`, `estimate_rdd`, `estimate_propensity_score`), and `PanelData` extraction/spectral helpers (`to_matrix`, `acf`, `spectral_density`).[^src-data-dir][^api-data] Panel estimators accept `PanelData` natively in `src/regression/panel/`, [stationarity and frequency transforms](transforms.md) and [outlier and missing-data imputation](cleaning-imputation.md) define native container methods directly in `src/data/`, and survey `weights` on `CrossSectionData` are consumed automatically by container transforms and preprocessing (`scale_data`, `demean_data`, `winsorize_data`, `trim_data`, `add_interactions`, `bin_quantiles`) while passed explicitly (`weights=d.weights`) to regression estimators. Unobserved or missing numeric entries inside containers are stored uniformly as IEEE-754 `NaN` (incoming `missing` cells in `DataFrame` constructors convert automatically to `NaN`, and `Bool` columns are excluded from numeric extraction); cross-sectional weights must be finite, non-negative, and sum to a strictly positive total or construction raises `DataValidationError`, while `with_weights` and `bin_quantiles` also reject boolean weights with `ArgumentError`, and `estimate_propensity_score` rejects missing/non-finite or non-`{0, 1}` treatment entries with `DataValidationError`.[^manual-cs-data][^manual-tables-interop]

# Functions and types

## Core container and summary types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [TimeSeriesData](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `TimeSeriesData(data; varnames=nothing, frequency=Other, tcode=nothing, time_index=nothing, desc="", vardesc=nothing, source_refs=Symbol[], dates=nothing)` | Observation-major $T \times k$ time-series container accepting matrices, vectors, or `DataFrame`s with calendar dates and FRED `tcode` metadata. |
| [PanelData](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `PanelData{T<:AbstractFloat} <: AbstractMacroData` | Stacked longitudinal panel container sorted by unique `(group_id, time_id)` pairs with entity names, balance flag, and optional `cohort_id`. |
| [CrossSectionData](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `CrossSectionData(data_or_df; varnames=nothing, obs_id=nothing, obs_labels=nothing, weights=nothing, id_col=nothing, weight_col=nothing, desc="", vardesc=nothing, source_refs=Symbol[])` | Cross-sectional $N \times k$ container with integer observation IDs, optional string `obs_labels`, and validated non-negative survey `weights`. |
| [Frequency](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `@enum Frequency Daily Monthly Quarterly Yearly Mixed Other Weekly SemiAnnual` | Sampling cadence enumeration attached to `TimeSeriesData` and `PanelData` containers. |
| [Yearly](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `Yearly::Frequency` | Annual observation frequency enum instance (used for annual macro series and panels such as `:nile` and `:pwt`). |
| [Other](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `Other::Frequency` | Default unspecified, irregular, or custom observation frequency enum instance. |
| [DataSummary](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/summary_stats.jl) | `struct DataSummary` | Per-variable descriptive statistics table (`n`, `mean`, `std`, `min`, `p25`, `median`, `p75`, `max`, `skewness`, `kurtosis`) implementing `Tables.jl` and `report`. |
| [PanelSummary](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl) | `struct PanelSummary` | Longitudinal structure summary recording `n_groups`, `T_obs`, `n_vars`, `balanced`, `min_obs`, `avg_obs`, `max_obs`, `n_cohorts`, and `frequency`. |

## Registration, accessors, and summaries

| Symbol | Signature / Definition | Role |
|---|---|---|
| [xtset](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl) | `xtset(df::DataFrame, group_col, time_col; varnames=nothing, frequency=Other, tcode=nothing, desc="", vardesc=nothing, cohort=nothing) -> PanelData` | Register a `DataFrame` as a sorted `PanelData` container indexed by entity, period (mapping regular parseable calendar labels onto a gap-preserving calendar-spaced `time_id` grid), and optional treatment cohort column. |
| [describe_data](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/summary_stats.jl) | `describe_data(d::AbstractMacroData) -> DataSummary` | Compute finite-sample count, moments, quantiles, skewness, and kurtosis for each variable in `d`. |
| [panel_summary](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl) | `panel_summary([io::IO,] d::PanelData) -> PanelSummary` | Summarize entity counts, observation spans per group, balance status, and cohort structure of a panel container. |
| [nvars](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `nvars(d::AbstractMacroData) -> Int` | Return the number of variables (columns) stored in `d`. |
| [varnames](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `varnames(d::AbstractMacroData) -> Vector{String}` | Return ordered variable names matching the columns of `d.data`. |
| [frequency](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `frequency(d::Union{TimeSeriesData,PanelData}) -> Frequency` | Return the sampling `Frequency` metadata of a time-series or panel container. |
| [time_index](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `time_index(d::TimeSeriesData) -> Vector{Int}` | Return the length-$T$ integer period index vector of `d`. |
| [dates](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `dates(d::TimeSeriesData) -> Union{Vector{String},Vector{Date},Vector{DateTime}}` | Return calendar dates or string date labels attached to `d` (`String[]` when unset). |
| [time_labels](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `time_labels(d::PanelData) -> Union{Vector{String},Vector{Date},Vector{DateTime},Nothing}` | Return original non-integer period labels preserved by `xtset`, or `nothing` when integer time IDs were supplied. |
| [obs_id](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `obs_id(d::CrossSectionData) -> Vector{Int}` | Return the integer observation identifier vector of a cross-sectional container. |
| [obs_labels](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/ergonomics.jl) | `obs_labels(d::CrossSectionData) -> Vector{String}` | Return string unit labels attached to `d` (empty `String[]` when unset). |
| [desc](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `desc(d::AbstractMacroData) -> String` | Return the dataset-level description string (`""` if unset). |
| [vardesc](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `vardesc(d::AbstractMacroData[, name])` | Return the `Dict{String,String}` of all variable descriptions or the description string for a single variable `name`. |
| [isbalanced](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl) | `isbalanced(d::PanelData) -> Bool` | Check whether every panel entity is observed over the exact same aligned set of time periods without duplicates. |
| [ngroups](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl) | `ngroups(d::PanelData) -> Int` | Return the number of distinct cross-sectional entities (`d.n_groups`) in `d`. |
| [group_data](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/panel.jl) | `group_data(d::PanelData, g) -> TimeSeriesData` | Extract entity `g` (by 1-based integer ID, `Symbol`, or `String` name) sorted chronologically by `time_id` into a standalone `TimeSeriesData` container. |
| [to_matrix](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `to_matrix(d::AbstractMacroData) -> Matrix` | Extract the underlying observation-major numeric `Matrix{T}` (`d.data`). |
| [to_vector](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `to_vector(d::TimeSeriesData[, var]) -> Vector` | Extract a single column from a `TimeSeriesData` container as `Vector{T}` (requires 1-variable container when `var` is omitted, or selects column `var`). |

## Immutable ergonomics and in-place metadata mutators

| Symbol | Signature / Definition | Role |
|---|---|---|
| [with_vars](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/ergonomics.jl) | `with_vars(d::AbstractMacroData, pairs_or_nt...; vardesc=nothing) -> AbstractMacroData` | Immutably compute and append or overwrite columns defined by `name => vector_or_row_fn` pairs, `NamedTuple`s, or `Dict`s. |
| [keep_vars](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/ergonomics.jl) | `keep_vars(d::AbstractMacroData, vars) -> AbstractMacroData` | Return a new container retaining only the selected columns in the specified order. |
| [drop_vars](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/ergonomics.jl) | `drop_vars(d::AbstractMacroData, vars) -> AbstractMacroData` | Return a new container with the specified variable(s) removed while preserving all remaining metadata. |
| [rename_vars](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/ergonomics.jl) | `rename_vars(d::AbstractMacroData, pairs_or_names...) -> AbstractMacroData` | Immutably rename one or more columns via `old => new` pairs, a dictionary, or a full name vector, updating `vardesc` keys. |
| [subset_data](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/ergonomics.jl) | `subset_data(d::AbstractMacroData, pred_or_rows; vars=nothing) -> AbstractMacroData` | Filter rows by row-predicate closure, boolean mask, integer indices, or `Pair` calendar window, optionally subsetting `vars`. |
| [drop_missing](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/ergonomics.jl) | `drop_missing(d::AbstractMacroData; vars=nothing) -> AbstractMacroData` | Return a new container dropping rows with non-finite (`NaN`/`Inf`) entries across all columns or selected `vars`. |
| [with_dates](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `with_dates(d::TimeSeriesData{T}, dates) -> TimeSeriesData{T}` | Return a copy of `d` with normalized calendar `dates` (`Vector{Date}`, `Vector{DateTime}`, or `Vector{String}`). |
| [with_desc](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `with_desc(d::AbstractMacroData, text::AbstractString) -> AbstractMacroData` | Return a copy of `d` with updated dataset description `text`. |
| [with_obs_labels](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/ergonomics.jl) | `with_obs_labels(d::CrossSectionData{T}, labels) -> CrossSectionData{T}` | Return a copy of `d` with validated non-empty string observation labels (`length == 0` or `N_obs`). |
| [with_weights](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/ergonomics.jl) | `with_weights(d::CrossSectionData{T}, weights) -> CrossSectionData{T}` | Return a copy of `d` with updated non-negative survey weights (or `nothing` to clear weights). |
| [rename_vars!](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `rename_vars!(d::AbstractMacroData, old_to_new_or_names)` | Rename one variable via `old => new` or all variables via a name vector in place, rejecting duplicates and migrating `vardesc` entries via a fresh dictionary copy. |
| [set_dates!](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `set_dates!(d::TimeSeriesData, dates) -> TimeSeriesData` | Set or replace calendar dates on `d` in place across `String`, `Date`, or `DateTime` representations. |
| [set_desc!](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `set_desc!(d::AbstractMacroData, text::AbstractString) -> AbstractMacroData` | Return a container with updated dataset description `text` (delegates to `with_desc`). |
| [set_obs_id!](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `set_obs_id!(d::CrossSectionData, ids::Vector{Int}) -> CrossSectionData` | Overwrite integer observation identifiers `d.obs_id` in place after verifying length `N_obs`. |
| [set_time_index!](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `set_time_index!(d::TimeSeriesData, idx::Vector{Int}) -> TimeSeriesData` | Overwrite integer time indices `d.time_index` in place after verifying length `T_obs`. |
| [set_vardesc!](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/types.jl) | `set_vardesc!(d::AbstractMacroData, name_or_dict, [text]) -> AbstractMacroData` | Set or merge per-variable description strings in `d.vardesc` in place. |

## Container-dispatched estimator and spectral wrappers

| Symbol | Signature / Definition | Role |
|---|---|---|
| [acf](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `acf(d::Union{TimeSeriesData,PanelData}; var=nothing, lags::Int=0, kwargs...)` | Compute sample autocorrelation function `ACFResult` on a `TimeSeriesData` series or `Dict{Any,ACFResult}` per panel group. |
| [spectral_density](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `spectral_density(d::Union{TimeSeriesData,PanelData}; var=nothing, kwargs...)` | Estimate `SpectralDensityResult` directly from a `TimeSeriesData` column or `Dict{Any,SpectralDensityResult}` per panel group. |
| [estimate_threshold](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `estimate_threshold(y::TimeSeriesData, X, q; kwargs...) -> ThresholdModel` | Container dispatch for two-regime threshold regression forwarding series names and calendar dates. |
| [estimate_setar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `estimate_setar(d::TimeSeriesData, p::Int; kwargs...) -> ThresholdModel` | Container dispatch for self-exciting threshold autoregression SETAR($p$) forwarding calendar dates. |
| [estimate_star](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `estimate_star(d::TimeSeriesData, p::Int; kwargs...) -> STARModel` | Container dispatch for logistic or exponential smooth-transition autoregression STAR($p$). |
| [estimate_ms](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `estimate_ms(d::TimeSeriesData[, X]; kwargs...) -> MSModel` | Container dispatch for Markov-switching regression forwarding variable names and dates. |
| [estimate_ms_ar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `estimate_ms_ar(d::TimeSeriesData, p::Int; kwargs...) -> MSModel` | Container dispatch for Hamilton Markov-switching autoregression MS-AR($p$). |
| [estimate_dsge_bayes](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `estimate_dsge_bayes(econ::Economy, d::TimeSeriesData, theta0; observables=Symbol[], kwargs...)` | Container dispatch mapping `TimeSeriesData` column names onto structural DSGE observables for Bayesian SMC/MCMC estimation (also accepts `_CompiledSpec`). |
| [estimate_ri](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `estimate_ri(build_or_prob, d::TimeSeriesData; observables=nothing, kwargs...) -> RIEstimationResult` | Container dispatch estimating rational-inattention structural parameters from observed `TimeSeriesData` columns. |
| [estimate_qreg](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `estimate_qreg(d::CrossSectionData, depvar, indepvars, tau=0.5; intercept=true, kwargs...)` | Column-selector wrapper assembling design matrix and labels for conditional quantile regression on `CrossSectionData`. |
| [estimate_robust](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `estimate_robust(d::CrossSectionData, depvar, indepvars; intercept=true, kwargs...)` | Column-selector wrapper for Huber/Bisquare/MM/LMS/LTS outlier-robust regression on `CrossSectionData`. |
| [estimate_propensity_score](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `estimate_propensity_score(d::CrossSectionData, treatment, covariates; kwargs...)` | Column-selector wrapper fitting binary `{0, 1}` treatment propensity scores directly from `CrossSectionData` (raises `DataValidationError` on non-finite or non-binary entries). |
| [estimate_iv](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `estimate_iv(d::CrossSectionData, depvar, exog, endog, instruments; intercept=true, kwargs...)` | Column-selector wrapper assembling exogenous controls, endogenous regressors, and excluded instruments for 2SLS/LIML/Fuller IV. |
| [estimate_heckman](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `estimate_heckman(d::CrossSectionData, outcome_var, outcome_vars, sel_var, sel_vars; intercept=true, kwargs...)` | Column-selector wrapper for two-step or MLE Heckman sample-selection estimation on `CrossSectionData` (`intercept` applies to both outcome and selection equations). |
| [estimate_rdd](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/data/convert.jl) | `estimate_rdd(d::CrossSectionData, depvar, running_var; fuzzy=nothing, kwargs...) -> RDDResult` | Column-selector wrapper extracting outcome, running-variable, and optional `fuzzy` treatment (column selector or `AbstractVector`) vectors for sharp or fuzzy regression discontinuity estimation. |

# Examples

```julia
using MacroEconometricModels, DataFrames

# Calendar Pair windowing and immutable ergonomics on FRED-QD
qd = load_example(:fred_qd)
gm = qd["1985Q1" => "2007Q4", ["GDPC1", "GDPCTPI", "FEDFUNDS"]]
gm = rename_vars(with_vars(gm, :real_gap => r -> log(r.GDPC1)), :FEDFUNDS => :ffr)
report(describe_data(drop_missing(gm)))

# Tables.jl round-trip and PanelData registration via xtset
grun = load_example(:grunfeld)
df_g = DataFrame(grun)
pd_g = xtset(df_g, :group, :time; frequency=Yearly)
report(panel_summary(pd_g))
```

# See also

* [Stationarity Codes, Reversible Transforms, and Frequency Alignment](transforms.md) - FRED transformation codes, reversible `DataTransform` pipelines, and mixed-frequency calendar alignment on containers.
* [Panel and Cross-Section Preprocessing Operators](preprocessing.md) - structural panel balancing, fixed-effect projections, event-time indicators, and design-matrix expansions.
* [Data Diagnostics, Outlier Cleaning, and Missing-Data Imputation](cleaning-imputation.md) - `diagnose`, `validate_for_model`, outlier cleaning, and single/multiple imputation for `AbstractMacroData`.
* [Bundled Benchmark Datasets and Synthetic Data Generators](datasets-dgp.md) - offline `load_example` datasets returning pre-populated `TimeSeriesData`, `PanelData`, `CrossSectionData`, and `IOData`.
* [Publication Tables, Tidy Result Extraction, and Runtime Citations](../infrastructure/reporting.md) - `Tables.jl` extraction, `write_csv`, `report`, and `refs` dispatch on containers and summaries.

[^src-data-types]: MacroEconometricModels.jl src/data/types.jl source
[^src-data-dir]: MacroEconometricModels.jl src/data directory
[^manual-ts-data]: Time Series Containers manual page
[^manual-panel-data]: Panel Data Containers manual page
[^manual-cs-data]: Cross-Section Containers manual page
[^manual-tables-interop]: Tabular Interoperability manual page
[^api-data]: Data Architecture API reference
