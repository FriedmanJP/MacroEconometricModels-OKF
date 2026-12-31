---
type: Feature
title: "Core Type Hierarchy, Error Taxonomy, Serialization, and Reproducibility"
description: "Package-wide abstract model and result hierarchies, StatsAPI conformance, typed MacroModelError exceptions, task-scoped logging, atomic JLD2 v2 model serialization, and SHA-256 ReproManifest provenance."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/core
tags: [infrastructure, core, types, exceptions, logging, statsapi, serialization, reproducibility]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:25:26Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:27:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:27:41Z" }
sources:
  - id: src-core
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/core
    title: "MacroEconometricModels.jl src/core directory"
  - id: src-license-notices
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/license_notices.jl
    title: "MacroEconometricModels.jl src/license_notices.jl source"
  - id: manual-errors
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/infrastructure/error_diagnostics.md
    title: "Error Taxonomy manual page"
  - id: manual-serial
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/infrastructure/model_serialization.md
    title: "Model Serialization manual page"
  - id: manual-repro
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/infrastructure/reproducibility_provenance.md
    title: "Reproducibility Provenance manual page"
  - id: api-core
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/core.md
    title: "Core Infrastructure API reference"
---

The `src/core/` pillar defines the abstract type tree (`AbstractMacroData`, `AbstractAnalysisResult`, `AbstractVARModel`, `AbstractStructuralModel`, and domain supertypes), `StatsAPI` conformance (`coeftable` returning `ModelCoefTable` with `default_ci_level(::ModelCoefTable)`, `fitted` across volatility models including `GARCHMIDASModel`, `r2` pseudo-$R^2$ for discrete-choice models, `adjr2` using `df_star` on `PenalizedRegModel`, `modelmatrix` including panel models, full-length `coefnames(::MIDASModel)`, and `pvalue`/`nobs`/`dof` completeness across `HypothesisTest` types), domain-adaptive `default_ci_level` dispatch (`39` methods across `src/`—`38` in `src/core/` plus `StateSpaceForecast` in `src/timeseries/statespace/types.jl`—including `src/core/ci_dispatch.jl` coverage for `MultinomialMarginalEffects`, `AndersonRubinCI`, `WildClusterBootstrap`, `LPIVARBand`, `NARDLMultipliers`, `RobustBayesResult`, `LP*`/`QuantileImpulseResponse`, all `*Forecast` types, and `1 - r.level` conversions on `ARDLBoundsTest` and `StabilityResult`), precision-generic solver tolerances (`default_abstol`, `default_reltol`), and GPL-3.0-only interactive license notices (`warranty`, `conditions`).[^src-core][^src-license-notices][^api-core] All econometric and numerical failures throw typed concrete subtypes of `MacroModelError <: Exception` carrying structured diagnostic fields—partitioned into per-draw recoverable numerical failures (`ConvergenceError`, `SingularSystemError`, `IdentificationError`, `DSGESolveError`) that bootstrap or MCMC loops may redraw, and structural/input failures (`DataValidationError`, `SpecificationError`, `StochasticSingularityError`, `SerializationError`) that propagate immediately.[^manual-errors] Package-local verbosity is governed via `Base.ScopedValues` (`get_log_level`, `set_log_level`, `with_log_level`), never mutating `Logging.global_logger()`.[^manual-errors]

Durable persistence in `src/core/serial/` avoids brittle compiler-layout `Serialization.serialize` archives by flattening every registered model, posterior, [data container](../data/containers.md), input-output model (`LeontiefModel`, `GhoshModel`), or compiled structural `Economy` (`469` registered types in `_SERIALIZABLE_TYPES`; `121` in `_SERIALIZATION_EXCLUDED`) into primitive-only JLD2 v2 groups (`SERIALIZATION_FORMAT_VERSION == 2`) governed by the module-public hooks `MacroEconometricModels.serial_fields` and `MacroEconometricModels.serial_construct`.[^manual-serial][^api-core] `save_model` writes single objects or named multi-model study bundles via sibling temp-file atomic rename and records a canonical SHA-256 payload digest in `f["header"]`, enabling $O(1)$ metadata inspection (`model_info`, `list_bundle_keys`) and selective integrity-verified reconstruction (`load_model`) with zero runtime `eval` (anonymous closures are intentionally rejected with `SerializationError`).[^manual-serial]

Stochastic estimators, multiple-imputation ensembles, and bootstrap [reporting](reporting.md) objects attach a `ReproManifest` recording the canonical RNG seed, thread and BLAS counts, Julia/package/dependency versions, git SHA, little-endian NaN-normalized `data_sha256` and `spec_sha256` digests, and primitive call settings.[^manual-repro] Because parallel loops pre-draw sequential `UInt64` sub-seeds from `Xoshiro(seed)` before entering threaded regions (`1T == NT` invariance), `reproduce` re-executes the stored specification and returns a per-field `ReproReport` (`ReproFieldDiff`) without throwing on missing provenance (`matched === missing`), while `export_manifest`, `diff_manifests`, and `repro_script` produce TOML/JSON audit trails and standalone journal replication scripts.[^manual-repro]

# Functions and types

## Abstract model, data, and analysis hierarchies

| Symbol | Signature / Definition | Role |
|---|---|---|
| [AbstractMacroData](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractMacroData end` | Root supertype for observation-major data containers (`TimeSeriesData`, `PanelData`, `CrossSectionData`) and the accounting container `IOData`. |
| [AbstractAnalysisResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractAnalysisResult end` | Root supertype for post-estimation dynamic, causal, and decomposition results supporting `point_estimate` and `uncertainty_bounds`. |
| [AbstractFrequentistResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractFrequentistResult <: AbstractAnalysisResult end` | Supertype for frequentist post-estimation results carrying asymptotic or bootstrap confidence intervals. |
| [AbstractBayesianResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractBayesianResult <: AbstractAnalysisResult end` | Supertype for Bayesian posterior draws and credible-quantile dynamic analysis results. |
| [AbstractImpulseResponse](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractImpulseResponse <: AbstractAnalysisResult end` | Supertype for frequentist, Bayesian, local-projection, and structural impulse-response containers. |
| [AbstractFEVD](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractFEVD <: AbstractAnalysisResult end` | Supertype for forecast error variance decomposition result types. |
| [AbstractForecastResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractForecastResult{T<:AbstractFloat} end` | Parametric supertype for multi-step univariate, multivariate, volatility, and state-space forecast results. |
| [AbstractFilterResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractFilterResult end` | Supertype for trend-cycle and seasonal adjustment filter results (`HPFilterResult`, `HamiltonFilterResult`, `X13FilterResult`, etc.). |
| [AbstractVARModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractVARModel <: StatsAPI.RegressionModel end` | Supertype for vector autoregressive system estimators (`VARModel`, `VECMModel`, `FAVARModel`, `QuantileVARModel`, `SVARMAModel`). |
| [AbstractPrior](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractPrior end` | Supertype for Bayesian VAR and structural prior hyperparameter specifications. |
| [AbstractFactorModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractFactorModel <: StatsAPI.StatisticalModel end` | Supertype for static, dynamic, generalized dynamic, and quantile factor models. |
| [AbstractNowcastModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractNowcastModel <: StatsAPI.StatisticalModel end` | Supertype for mixed-frequency DFM, BVAR, and bridge-equation nowcasting models. |
| [AbstractNonGaussianSVAR](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractNonGaussianSVAR end` | Supertype for statistical SVAR identification results (ICA, non-Gaussian ML, and heteroskedasticity-based estimators). |
| [AbstractVolatilityModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractVolatilityModel <: StatsAPI.RegressionModel end` | Supertype for univariate ARCH/GARCH, MIDAS-GARCH, and stochastic volatility models (multivariate `MGARCHModel` subtypes the separate sibling `AbstractMGARCHModel`). |
| [AbstractNonlinearTSModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractNonlinearTSModel <: StatsAPI.StatisticalModel end` | Supertype for threshold (`ThresholdModel`), smooth-transition (`STARModel`), and Markov-switching (`MSModel`) time-series models. |
| [AbstractStateSpaceModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractStateSpaceModel{T<:AbstractFloat} <: StatsAPI.StatisticalModel end` | Parametric supertype for linear-Gaussian state-space and unobserved-components models. |
| [AbstractNormalityTest](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractNormalityTest <: StatsAPI.HypothesisTest end` | Supertype for univariate and multivariate residual normality test results. |
| [AbstractDSGEModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractDSGEModel <: StatsAPI.StatisticalModel end` | Supertype for compiled dynamic stochastic general equilibrium models. |
| [AbstractStructuralModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractStructuralModel <: StatsAPI.StatisticalModel end` | Supertype for structural macro models across DSGE, HANK, continuous-time, OLG, and rational-inattention families. |
| [AbstractStructuralSolution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractStructuralSolution end` | Supertype for solved structural dynamics (`SSJEconomySolution`, `SimsKalmanSolution`, `StickyInfoSolution`, `GERISolution`, `DispersedInfoSolution`, `MultiBlockRISolution`). |
| [AbstractSteadyState](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractSteadyState end` | Supertype for deterministic representative-agent, heterogeneous-agent, continuous-time, and OLG steady states. |
| [AbstractTransition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/types.jl) | `abstract type AbstractTransition end` | Supertype for solved structural transition paths (`EconomyTransition`, `DynamicRISolution`). |

## Typed exception taxonomy, logging, tolerances, license notices, and StatsAPI

| Symbol | Signature / Definition | Role |
|---|---|---|
| [MacroModelError](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/exceptions.jl) | `abstract type MacroModelError <: Exception end` | Abstract root exception for all structured econometric, numerical, specification, and serialization errors. |
| [ConvergenceError](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/exceptions.jl) | `ConvergenceError(msg; iters=nothing, max_iter=nothing, residual=nothing, tol=nothing)` | Draw-recoverable iterative solver or optimizer non-convergence error carrying iteration and residual metadata. |
| [IdentificationError](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/exceptions.jl) | `IdentificationError(msg; rank=nothing, required_rank=nothing)` | Draw-recoverable rank or structural under-identification error (IV rank failure, empty sign-restriction rotation set). |
| [SingularSystemError](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/exceptions.jl) | `SingularSystemError(msg; cond=nothing, collinear_vars=nothing)` | Draw-recoverable singular or ill-conditioned matrix error recording condition estimates and collinear variable names. |
| [DSGESolveError](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/exceptions.jl) | `DSGESolveError(msg)` | Draw-recoverable Blanchard-Kahn indeterminacy, explosive root, or steady-state failure inside structural solvers. |
| [DataValidationError](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/exceptions.jl) | `DataValidationError(msg; n_missing=nothing, columns=nothing)` | Non-recoverable input data validation error (`NaN`/`Inf` entries, invalid weights, SHA-256 mismatch, insufficient rows). |
| [SpecificationError](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/exceptions.jl) | `SpecificationError(msg; context=nothing)` | Non-recoverable model or `@model`/`@block` DSL specification error carrying optional block/equation `context`. |
| [StochasticSingularityError](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/exceptions.jl) | `StochasticSingularityError(msg)` | Non-recoverable DSGE likelihood evaluation failure when observed series exceed exogenous structural shocks without measurement error. |
| [SerializationError](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/exceptions.jl) | `SerializationError(msg)` | Non-recoverable JLD2 persistence error (unregistered type, closure, version mismatch, missing key, or SHA-256 tampering). |
| [get_log_level](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/logging.jl) | `get_log_level() -> Logging.LogLevel` | Query the active task-scoped or process-default package log threshold (default `Logging.Info`). |
| [set_log_level](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/logging.jl) | `set_log_level(level::Union{Symbol,LogLevel}) -> Logging.LogLevel` | Set the package-local process default log threshold (`:debug`, `:info`, `:warn`, `:error`) without touching `global_logger()`. |
| [with_log_level](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/logging.jl) | `with_log_level(f, level::Union{Symbol,LogLevel})` | Execute `f()` under a concurrency-safe `Base.ScopedValues` package log threshold override. |
| [default_abstol](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/tolerances.jl) | `default_abstol(::Type{T}=Float64) -> T` | Precision-generic default absolute convergence tolerance (`1e-8` for `Float64`; `sqrt(eps(T))` for `Float32`, `BigFloat`, etc.). |
| [default_reltol](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/tolerances.jl) | `default_reltol(::Type{T}=Float64) -> T` | Precision-generic default relative step/objective tolerance `sqrt(eps(T))`. |
| [warranty](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/license_notices.jl) | `warranty(io::IO=stdout) -> Nothing` | Print the GNU GPL-3.0-only Sections 15-16 disclaimer of warranty and limitation of liability to `io`. |
| [conditions](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/license_notices.jl) | `conditions(io::IO=stdout) -> Nothing` | Print the GNU GPL-3.0-only Sections 4-5 redistribution terms and conditions to `io`. |
| [ModelCoefTable](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/statsapi.jl) | `struct ModelCoefTable` | `Tables.jl`-compatible coefficient table wrapper returned by `StatsAPI.coeftable` supporting `DataFrame` conversion and `report`. |
| [coeftable](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/statsapi.jl) | `coeftable(m; level=default_ci_level(m)) -> ModelCoefTable` | `StatsAPI.coeftable` returning unrounded parameter estimates, standard errors, test statistics, p-values, and confidence bounds. |
| [adjr2](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/statsapi.jl) | `adjr2(m) -> Union{AbstractFloat,Vector}` | `StatsAPI.adjr2` accessor returning adjusted $R^2$ across linear, panel, penalized (using effective degrees of freedom `m.df_star`), MIDAS, ARDL, NARDL, and VAR (per-equation vector) models. |
| [modelmatrix](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/statsapi.jl) | `modelmatrix(m) -> Matrix` | `StatsAPI.modelmatrix` accessor returning the fitted design matrix `m.X` across linear, LDV, penalized, quantile, panel (`PanelRegModel`, `PanelIVModel`, `PanelLogitModel`, `PanelProbitModel`), ARDL, and cointegration models. |
| [response](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/statsapi.jl) | `response(m) -> Union{Vector,Matrix}` | `StatsAPI.response` accessor returning the fitted dependent vector `m.y` or endogenous system matrix `m.Y`. |
| [responsename](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/statsapi.jl) | `responsename(m) -> String` | `StatsAPI.responsename` accessor returning the dependent variable label (`m.depvar` or `m.yname`). |
| [weights](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/statsapi.jl) | `weights(m) -> Union{Vector,Nothing}` | `StatsAPI.weights` accessor returning regression sampling, IRLS robust, or IPW propensity weights. |

## Atomic JLD2 v2 serialization and reproducibility provenance

| Symbol | Signature / Definition | Role |
|---|---|---|
| [SERIALIZATION_FORMAT_VERSION](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/serial/registry.jl) | `const SERIALIZATION_FORMAT_VERSION = 2` | Active JLD2 group-container schema version enforced on `load_model`. |
| [save_model](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/serial/api.jl) | `save_model(model_or_bundle, path::AbstractString; note="", compress=false) -> path` | Atomically persist a fitted model, container, compiled `Economy`, or `AbstractDict{String,<:Any}`/`AbstractVector` bundle to a SHA-256-protected JLD2 v2 archive. |
| [load_model](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/serial/api.jl) | `load_model(path::AbstractString[, key::AbstractString]; verify_integrity=true)` | Verify format version and payload SHA-256 digest and reconstruct the stored object, full bundle, or selective bundle entry `key`. |
| [model_info](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/serial/bundles.jl) | `model_info(path::AbstractString) -> Dict{String,Any}` | Inspect JLD2 v2 header metadata (`format_version`, `type`, `note`, `bundle`, `manifest`, `payload_sha256`) in $O(1)$ without loading arrays. |
| [list_bundle_keys](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/serial/bundles.jl) | `list_bundle_keys(path::AbstractString) -> Vector{String}` | List sorted entry keys stored in a multi-model JLD2 v2 bundle header in $O(1)$ without reading entry payloads. |
| [MacroEconometricModels.serial_fields](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/serial/reconstruct.jl) | `MacroEconometricModels.serial_fields(::Type{T}) -> Tuple{Vararg{Symbol}}` | Non-exported `public` schema hook declaring the persisted field tuple for registered type `T` (defaults to `fieldnames(T)`). |
| [MacroEconometricModels.serial_construct](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/serial/reconstruct.jl) | `MacroEconometricModels.serial_construct(::Type{T}, nt::NamedTuple; type_params=nothing) -> T` | Non-exported `public` reconstruction hook rebuilding an instance of `T` from decoded plain-data primitives (`zero-eval` IR recompile on `Economy`). |
| [ReproManifest](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/repro.jl) | `struct ReproManifest` | Provenance record storing `seed`, `rng_type`, thread/BLAS counts, Julia/package/dependency versions, `git_sha`, SHA-256 hashes, and `settings`. |
| [ReproReport](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/repro.jl) | `struct ReproReport` | Audit result returned by `reproduce` recording overall `matched` (`Bool` or `missing`), per-field `fields`, `seed`, thread counts, and `note`. |
| [ReproFieldDiff](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/repro.jl) | `struct ReproFieldDiff` | Per-field numerical comparison record (`name`, `matched::Bool`, `max_abs_diff::Float64`) inside `ReproReport.fields`. |
| [capture_manifest](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/repro.jl) | `capture_manifest(; seed=nothing, rng=nothing, data=nothing, spec=nothing, data_sha256=nothing, spec_sha256=nothing, settings=Dict()) -> ReproManifest` | Capture a `ReproManifest` combining memoized session environment metadata with live thread counts and canonical input SHA-256 digests. |
| [manifest](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/repro.jl) | `manifest(x) -> Union{ReproManifest,Nothing}` | Extract the attached `ReproManifest` from `x`, or return `nothing` if none is present. |
| [has_manifest](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/repro.jl) | `has_manifest(x) -> Bool` | Return `true` when `x` carries an attached `ReproManifest`. |
| [reproduce](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/repro_methods.jl) | `reproduce(result[, source]) -> ReproReport` | Re-run a seeded stochastic estimator, posterior, bootstrap IRF, or MI ensemble from its manifest and verify bit-exact field equality. |
| [export_manifest](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/repro.jl) | `export_manifest(x, path::AbstractString; format=:auto) -> String` | Atomically write `manifest(x)` to disk as TOML or RFC 8259 JSON (`:auto`, `:toml`, `:json`). |
| [diff_manifests](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/repro.jl) | `diff_manifests(x1, x2; include_timestamp=false) -> Dict{String,Tuple{Any,Any}}` | Compare two manifests (or manifest-bearing results) and return all differing environment, hash, seed, or setting keys. |
| [repro_script](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/repro.jl) | `repro_script(x; path="model.jld2") -> String` | Generate a standalone Julia replication script loading `path` and asserting `reproduce(...).matched === true`. |

# Examples

```julia
using MacroEconometricModels

# Seeded Bayesian VAR: provenance inspection, bit-exact reproduction, and atomic JLD2 v2 bundle persistence
mp = dropna(load_example(:mp_shocks)[:, ["ygap", "infl", "ffr"]])
bvar = estimate_bvar(mp, 2; n_draws=40, seed=20260717)

rep = reproduce(bvar)
report(rep)

mktempdir() do dir
    bpath = joinpath(dir, "study.jld2")
    save_model(Dict("bvar" => bvar, "data" => mp), bpath; note="monetary-replication", compress=true)
    keys_stored = list_bundle_keys(bpath)
    bvar_rt = load_model(bpath, "bvar")
    export_manifest(bvar_rt, joinpath(dir, "manifest.toml"))
end
```

# See also

* [Kalman Filtering, Long-Run Variance, and Robust Covariance Kernels](numerical-kernels.md) - `SingularSystemError`-guarded factorizations and covariance estimators built on `src/core/` tolerances.
* [Publication Tables, Tidy Result Extraction, and Runtime Citations](reporting.md) - `report(...; repro=true)`, `coef_table`, and `ModelCoefTable` formatting.
* [Bayesian Vector Autoregression](../multivariate/bvar.md) - Bayesian posteriors automatically attaching `ReproManifest` and supporting `reproduce` and `save_model`.
* [`@block`/`@model`/`@agent` DSL and Benchmark Presets](../structural/dsl-compiler.md) - compiled `Economy` IR serialized with zero runtime `eval` via `MacroEconometricModels.serial_fields`.

[^src-core]: MacroEconometricModels.jl src/core directory
[^src-license-notices]: MacroEconometricModels.jl src/license_notices.jl source
[^manual-errors]: Error Taxonomy manual page
[^manual-serial]: Model Serialization manual page
[^manual-repro]: Reproducibility Provenance manual page
[^api-core]: Core Infrastructure API reference
