---
type: Feature
title: "Publication Tables, Tidy Result Extraction, and Runtime Citations"
description: "Task-scoped text, LaTeX, and HTML estimation reporting, domain-adaptive confidence conventions, unrounded coefficient and long-format Tables.jl extraction, RFC-4180 CSV export, and runtime AEA/BibTeX citations."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/reporting
tags: [infrastructure, reporting, latex, html, tables-jl, csv, citations, bibtex]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:25:26Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:27:41Z" }
sources:
  - id: src-reporting
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/reporting
    title: "MacroEconometricModels.jl src/reporting directory"
  - id: src-ci-defaults
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/ci_defaults.jl
    title: "MacroEconometricModels.jl src/core/ci_defaults.jl source"
  - id: src-ci-dispatch
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/ci_dispatch.jl
    title: "MacroEconometricModels.jl src/core/ci_dispatch.jl source"
  - id: manual-est-report
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/infrastructure/estimation_reporting.md
    title: "Formatted Estimation Tables manual page"
  - id: manual-tidy-tables
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/infrastructure/tidy_result_tables.md
    title: "Result Table Extraction manual page"
  - id: manual-citations
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/infrastructure/runtime_citations.md
    title: "Runtime Method Citations manual page"
  - id: api-reporting
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/reporting.md
    title: "Publication Reporting API reference"
---

Every fitted model, hypothesis test, filter, decomposition, and [typed data container](../data/containers.md) in the package renders publication-grade tables through the symmetric `report([io::IO], x)` facade, accepting `conf_level=default_ci_level(x)` uniformly across interval-bearing types (including `SURModel`, `ThreeSLSModel`, `EventStudyLP`, `LPDiDResult`, and `RILogitModel`), while multi-model `report(m1, m2, ...)` resolves estimate and SE columns by header name (ignoring `Bool` entries and leaving missing, non-positive, or non-finite SEs blank rather than reading column 2 positionally).[^src-reporting][^manual-est-report] Display formatting switches cleanly across `:text` (non-cropping `PrettyTables` terminal output), `:latex` (`booktabs` rules with automatic math-mode wrapping for `<`, `>`, and `|` under OT1 encoding), and `:html` backends via process-wide `set_display_backend` or concurrency-safe `Base.ScopedValues` overrides in `with_display_backend` (`get_display_backend`).[^manual-est-report] Confidence and credible intervals adapt automatically to disciplinary norms through `default_ci_level` (`39` methods across `src/`—`38` in `src/core/` plus `StateSpaceForecast` in `src/timeseries/statespace/types.jl`—including `src/core/ci_dispatch.jl` dispatches for `MultinomialMarginalEffects`, `AndersonRubinCI`, `WildClusterBootstrap`, `LPIVARBand`, `NARDLMultipliers`, `RobustBayesResult`, `LP*`/`QuantileImpulseResponse`, all `*Forecast` containers, and `1 - r.level` conversions on `ARDLBoundsTest` and `StabilityResult`): macroeconomic, time-series, VAR, dynamic, Bayesian, structural, and LP-DiD results default to 68% one-standard-error coverage (`DEFAULT_CI_MACRO = 0.68`, `DEFAULT_QUANTILES_MACRO = [0.16, 0.5, 0.84]`), whereas microeconometric, cross-sectional, discrete-choice, count, panel, GMM, and non-LP causal results default to 90% coverage (`DEFAULT_CI_MICRO = 0.90`, `DEFAULT_QUANTILES_MICRO = [0.05, 0.5, 0.95]`), while preserving estimation-time stored levels on causal/quantile results and accepting `conf_level` overrides at render time without re-estimation (with `VARModel` reporting dof-adjusted `U'U / (T_eff - k)` SEs matching `stderror`).[^src-ci-defaults][^src-ci-dispatch][^manual-est-report]

For programmatic pipelines, single-shape estimators expose unrounded `Float64` column `NamedTuple`s via `coef_table` across `310` tuple-registered types (`332` total registered `Tables.jl` source types across `src/`; backing `StatsAPI.coeftable` and `DataFrame(m)`, expanded with non-Gaussian and set-identified SVAR, `SVECResult`, IO and Baqaee-Farhi, `StructuralDFM`, `HonestDiDResult`, `OddsRatio`, `ARIMAOrderSelection`, `MCARTestResult`, and `MIWaldTestResult` tables, keeping all `J` categories in `MultinomialMarginalEffects`, and guarding zero/non-finite SEs to `NaN` in `DIDResult`), while multi-dimensional dynamic results—such as [innovation accounting](../multivariate/innovation-accounting.md) IRFs (0-based horizons `0:H-1`), FEVDs (respecting `bias_correction` on `LPFEVD`) and forecasts (1-based horizons `1:H`, `response_vars` labeling on `LPForecast`, or `[f.horizon]` for direct single-horizon `MIDASForecast`), historical decompositions, quantile factor grids, and multinomial marginal effects—flatten onto tidy `DataFrame`s via `long_table`.[^manual-tidy-tables][^api-reporting] Generic post-estimation code inspects any `AbstractAnalysisResult` uniformly via `point_estimate`, `has_uncertainty`, and `uncertainty_bounds` (using `_conf_z(default_ci_level(r))` on `SVARModel`, `KernelRegression`, and `KalmanSmootherResult`, and posterior draws on `VBQuantileFAVARPosterior`), and `write_csv` exports any `Tables.jl` source or `long_table`-backed object to RFC-4180 CSV using pure Julia `Base` I/O with zero external CSV dependency.[^manual-tidy-tables]

Academic attribution is built directly into the runtime through `refs([io::IO], x; format=get_display_backend())`, which lazily caches the bundled `data/references.toml` database (`525` bibliographic entries, `602` `type_refs` mappings, and `339` top-level `refs(io::IO, ...)` dispatches in `src/reporting/summary_refs.jl` — `336` concrete-type plus `3` non-concrete helpers; `340` including `refs(x; kw...)`) once per process via `Base.OncePerProcess`.[^manual-citations] `refs` dispatches on fitted model instances (resolving variant-specific choices such as Mundlak random effects, specific ICA algorithms, penalized LASSO/Ridge variants, or residual diagnostic tests), on [benchmark datasets](../data/datasets-dgp.md) carrying `source_refs`, and on bare method symbols (`refs(:johansen)`, `refs(:newey_west)`), emitting American Economic Association (AEA) `:text`, `\bibitem` `:latex`, `@article`/`@book`/`@incollection` `:bibtex`, or `:html` citations; note that volatile `ReproManifest` git hashes are omitted from `report` by default unless `repro=true` is passed, and calling `refs` on a custom container lacking `source_refs` throws `ArgumentError`.[^manual-est-report][^manual-citations]

# Functions and types

## Confidence-interval defaults and display backend controls

| Symbol | Signature / Definition | Role |
|---|---|---|
| [DEFAULT_CI_MACRO](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/ci_defaults.jl) | `const DEFAULT_CI_MACRO = 0.68` | Default 68% confidence/credible coverage for macroeconomic, time-series, VAR, dynamic, Bayesian, and structural results. |
| [DEFAULT_CI_MICRO](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/ci_defaults.jl) | `const DEFAULT_CI_MICRO = 0.90` | Default 90% confidence coverage for cross-sectional, discrete-choice, count, panel, GMM, and causal results. |
| [DEFAULT_QUANTILES_MACRO](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/ci_defaults.jl) | `const DEFAULT_QUANTILES_MACRO = [0.16, 0.5, 0.84]` | Default posterior summary quantile vector matching 68% macroeconomic credible intervals. |
| [DEFAULT_QUANTILES_MICRO](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/ci_defaults.jl) | `const DEFAULT_QUANTILES_MICRO = [0.05, 0.5, 0.95]` | Default posterior/quantile summary vector matching 90% microeconometric confidence intervals. |
| [default_ci_level](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/ci_defaults.jl) | `default_ci_level(m) -> Float64` | Resolve the domain-appropriate or estimation-stored default confidence level for model or result `m`. |
| [get_display_backend](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/display.jl) | `get_display_backend() -> Symbol` | Return the active task-scoped or process-wide table backend (`:text`, `:latex`, or `:html`). |
| [set_display_backend](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/display.jl) | `set_display_backend(backend::Symbol) -> Symbol` | Set the process-wide default display backend to `:text`, `:latex`, or `:html`. |
| [with_display_backend](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/display.jl) | `with_display_backend(f, backend::Symbol)` | Execute `f()` with a task-scoped `Base.ScopedValues` display backend override (`:text`, `:latex`, or `:html`). |

## Publication reporting, tidy extraction, CSV export, and runtime citations

| Symbol | Signature / Definition | Role |
|---|---|---|
| [report](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/summary.jl) | `report([io::IO,] x[; conf_level=default_ci_level(x), repro=false]) -> Nothing` | Render formatted terminal, LaTeX `booktabs`, or HTML summary tables (`conf_level` and `repro` apply on supporting result types, e.g., `repro=true` on manifest-bearing results). |
| [refs](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/summary_refs.jl) | `refs([io::IO,] x_or_symbol; format=get_display_backend()) -> Nothing` | Emit variant-aware AEA `:text`, `:latex`, `:bibtex`, or `:html` bibliographic citations for any model, dataset, or method symbol. |
| [coef_table](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/tables_reg.jl) | `coef_table(m; conf_level=default_ci_level(m)) -> NamedTuple` | Extract unrounded `Float64` parameter estimates, standard errors, statistics, p-values, and CIs as a `Tables.jl` column table. |
| [long_table](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/tables_reg.jl) | `long_table(result) -> DataFrame` | Flatten dynamic arrays (IRF, FEVD, HD, forecasts, marginal effects, factor grids) into tidy coordinate-indexed `DataFrame`s. |
| [write_csv](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/tables_reg.jl) | `write_csv(result, path::AbstractString) -> String` | Serialize any `Tables.jl` source or `long_table`-compatible result to RFC-4180 CSV using pure Julia `Base` I/O. |
| [point_estimate](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/summary.jl) | `point_estimate(result::AbstractAnalysisResult)` | Return the central point-estimate array or vector from any `AbstractAnalysisResult` subtype. |
| [has_uncertainty](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/summary.jl) | `has_uncertainty(result::AbstractAnalysisResult) -> Bool` | Return `true` when `result` carries asymptotic, bootstrap, or posterior credible uncertainty bounds. |
| [uncertainty_bounds](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/summary.jl) | `uncertainty_bounds(result::AbstractAnalysisResult[; conf_level=DEFAULT_CI_MACRO]) -> Union{Nothing,Tuple}` | Return `(lower, upper)` uncertainty bound arrays matching `point_estimate(result)`, or `nothing` when `has_uncertainty` is `false` (`conf_level` accepted on demand-computed posteriors such as `DSGEVARPosterior` and `VBQuantileFAVARPosterior`). |

# Examples

```julia
using MacroEconometricModels, DataFrames

# Scoped LaTeX booktabs table + BibTeX references + tidy CSV export on a monetary VAR(2)
mp = dropna(load_example(:mp_shocks)[:, ["ygap", "infl", "ffr"]])
var_m = estimate_var(mp, 2)
ir_m  = irf(var_m, 8; ci_method=:bootstrap, n_boot=40, seed=2026)

latex_tbl = with_display_backend(:latex) do
    sprint(io -> report(io, var_m; conf_level=0.95))
end
bib_entries = sprint(io -> refs(io, var_m; format=:bibtex))

df_irf = long_table(ir_m)
mktempdir() do dir
    write_csv(ir_m, joinpath(dir, "monetary_irf.csv"))
end
```

# See also

* [Core Type Hierarchy, Error Taxonomy, Serialization, and Reproducibility](core-runtime.md) - `AbstractAnalysisResult`, `StatsAPI.coeftable` (`ModelCoefTable`), and `ReproManifest` footers.
* [Interactive D3 and Static Vector/Raster Graphics Engine](plotting.md) - companion `plot_result` and `save_plot` visual output pipeline.
* [Typed Data Containers and Tabular Interoperability](../data/containers.md) - `Tables.jl` schema rules across containers and diagnostics exported via `write_csv`.
* [Impulse Responses, FEVD, and Historical Decomposition](../multivariate/innovation-accounting.md) - dynamic array results flattened by `long_table` and queried via `point_estimate`/`uncertainty_bounds`.

[^src-reporting]: MacroEconometricModels.jl src/reporting directory
[^src-ci-defaults]: MacroEconometricModels.jl src/core/ci_defaults.jl source
[^src-ci-dispatch]: MacroEconometricModels.jl src/core/ci_dispatch.jl source
[^manual-est-report]: Formatted Estimation Tables manual page
[^manual-tidy-tables]: Result Table Extraction manual page
[^manual-citations]: Runtime Method Citations manual page
[^api-reporting]: Publication Reporting API reference
