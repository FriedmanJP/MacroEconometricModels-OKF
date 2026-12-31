---
type: Feature
title: "Structural Equilibrium DSL, IR Compiler, and Presets"
description: "Declarative @block, @model, and @agent grammar, closure-free EconomyIR compiler passes, zero-eval TapeKernel evaluators, capability traits, solver descriptors, and the 40-constructor Presets library."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/structural/dsl
tags: [dsl, compiler, dsge, hank, tape-kernel, economy-ir, presets]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:00:58Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-26T13:59:17Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:24:20Z" }
sources:
  - id: src-dsl
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/structural/dsl
    title: "MacroEconometricModels.jl src/structural/dsl source"
  - id: src-presets
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/structural/presets
    title: "MacroEconometricModels.jl src/structural/presets source"
  - id: manual-dsl
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/structural/dsl_overview.md
    title: "Macro Modeling Language manual"
  - id: manual-ext
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/structural/extending_blocks.md
    title: "Custom Model Extensions manual"
  - id: api-structural
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/structural.md
    title: "Structural Macroeconomics API reference"
---

The structural modeling language in `MacroEconometricModels.jl` (`v2.2.2`) unifies representative-agent, heterogeneous-agent, continuous-time, overlapping-generations, and limited-information models inside a hygienic native-Julia grammar (`@block`, `@model`, `@agent`, and `Economy`), accompanied by the 40-constructor `MacroEconometricModels.Presets` benchmark model library.[^manual-dsl][^src-presets][^api-structural] Every macro or programmatic `EquationBlock` / `AgentBlock` lowers deterministically into immutable, closure-free pure-data intermediate representation (`EconomyIR`) that round-trips losslessly through [JLD2 serialization](../infrastructure/core-runtime.md) without anonymous closures.[^src-dsl][^manual-dsl]

Calling `compile` executes six composable `AbstractIRPass` stages—scope/DAG validation (`validate_block_dag`), symbolic Lagrangian first-order condition derivation (`@optimize`, including `EpsteinZin` recursive utility), conditional-expectation lifting (`𝔼[...]`), `@var ... scale=:log` substitution, canonical deep lag/lead and news-shock augmentation, and static `StructuralSparsity` / Tarjan SCC / `ParameterPartition` extraction—before compiling equations into zero-`eval`, `ForwardDiff.Dual`-compatible bytecode (`CompiledEconomy`).[^manual-dsl] Open `AbstractBlockCapability` traits (`block_capabilities`, `has_capability`) route `steady_state`, `linearize`, `solve`, and `transition` across [perturbation and ABCD solvers](perturbation-abcd.md), [global projection and OccBin](global-occbin.md), [heterogeneous-agent SSJ/Reiter/DCEGM](heterogeneous-agents.md), [continuous-time HJB-KFE](continuous-time.md), [OLG](olg.md), and [rational inattention](rational-inattention.md), while empirical data and priors remain strictly separated in [orthogonal `@observe` and `@priors` containers](estimation.md).[^manual-dsl][^manual-ext]

Note key hygiene and diagnostic rules: only Unicode `𝔼[...]` (`\bbE`) denotes conditional expectation (leaving ASCII `E` free as an ordinary variable identifier such as employment `E[t]`). Compile-time `SpecificationError` diagnostics reject positive shock leads `ε[t+k]` (`k > 0`; use lagged news shocks `ε[t-k]` instead), duplicate equation or constraint `:label` declarations, parameter defaults outside declared `∈ (lo, hi)` bounds, and single-line comma-separated `@parameters` assignments (require space-separated `@parameters a = 1.0 b = 2.0` or `begin ... end` blocks; `#1140`, `#1141`).[^src-dsl][^manual-dsl] Analytical `@steady_state` blocks are always validated against equilibrium residuals (`steady_state`), throwing `DSGESolveError` if an inconsistent closed-form formula is supplied.[^manual-dsl]

# Functions and types

## Macros, top-level containers, and equilibrium verbs

| Symbol | Signature / Definition | Role |
|---|---|---|
| [@block](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/block_macro.jl) | `@block [Name] begin ... end -> EquationBlock` | Declare a reusable structural `EquationBlock` with `@inputs`, `@outputs`, `@parameters`, `@variables`, `@shocks`, `@information`, `@equations`, `@optimize`, `@calibrate`, `@constraints`, and `@steady_state`. |
| [@model](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/block_macro.jl) | `@model [Name] [linear=true] begin ... end -> Economy` | Declare and immediately compile a standalone representative-agent `Economy` (`linear=true` marks pre-linearized deviation systems). |
| [@agent](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_macro.jl) | `@agent Name begin ... end -> AgentBlock` | Declare a discrete-time HA, two-asset, continuous-time HJB-KFE, finite-age OLG, DCEGM, firm, or intermediary population block. |
| [EquationBlock](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `EquationBlock(ir::BlockIR)` / `EquationBlock(name::Symbol; inputs=..., outputs=..., params=..., variables=..., shocks=..., equations=..., ...) <: AbstractBlock` | Dual-surface macro and programmatic aggregate equation block backed by `BlockIR` and a transient bytecode cache. |
| [AgentBlock](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `AgentBlock(ir::AgentBlockIR) <: AbstractAgentBlock` | Programmatic and `@agent`-generated heterogeneous-agent block backed by pure-data `AgentBlockIR`. |
| [Economy](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/passes.jl) | `Economy(blocks::AbstractBlock...; name=:economy, unknowns=nothing, targets=nothing, ge_shocks=nothing, exogenous=nothing, bounds=nothing, initial_guess=nothing, shock_rho=nothing, shock_sigma=nothing, compile_now=false, ...) <: AbstractStructuralModel` | Top-level compositional macroeconomic model container assembling `EquationBlock`, `AgentBlock`, and custom `AbstractBlock` DAGs. |
| [CompiledEconomy](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/passes.jl) | `CompiledEconomy{K<:AbstractResidualKernel}` | Deterministically lowered economy holding `TapeKernel` residual and `:=` derived-parameter evaluators, `ParameterPartition`, and `StructuralSparsity`. |
| [EconomySteadyState](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/solvers.jl) | `EconomySteadyState{T<:AbstractFloat} <: AbstractSteadyState` | Validated deterministic steady state of a flat `Economy` storing solver-scale `values`, natural-level `original` variables, and `@calibrate`-solved `params` (`report` prints `Variable`, `Scale`, and natural-level `Value`; `DSGESolution`, `PerturbationSolution`, and `ProjectionSolution` steady-state display tables via `_ss_table` print both natural `Level` and `Solver Coord` columns whenever `@var ... scale=:log` variables are present, `#1144`). |
| [MultiBlockSteadyState](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `MultiBlockSteadyState{T<:AbstractFloat,E<:Economy} <: AbstractSteadyState` | Stationary general-equilibrium steady state of a multi-block or heterogeneous-agent `Economy` storing `aggregates`, `prices`, and per-block `block_states`. |
| [EconomyTransition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `EconomyTransition{T<:AbstractFloat,E<:Economy} <: AbstractTransition` | Deterministic perfect-foresight / MIT transition trajectory of a multi-block or heterogeneous-agent `Economy`. |
| [SSJEconomySolution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `SSJEconomySolution{T<:AbstractFloat,E<:Economy} <: AbstractStructuralSolution` | First-order sequence-space general-equilibrium solution storing `(H_U, H_Z, G_U)` Jacobians, an interior-prefix noise-filtered Ho-Kalman state-space realization with real Sylvester Riesz-Schur stable-subspace decoupling (preserving explosive `eu = [0, 0]` paths unscaled; `#1129`), and `to_abcd`, `dsge_var_prior`, and `marginal_likelihood` dispatch (`#1136`). |
| [compile](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/passes.jl) | `compile(econ_or_ir; passes=...) -> CompiledEconomy{TapeKernel}` | Execute the six-stage `AbstractIRPass` pipeline and compile lowered equations into zero-`eval` `TapeKernel` bytecode. |
| [residual!](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/passes.jl) | `residual!(F, ce::CompiledEconomy, y_t, y_lag, y_lead, ε, θ_free=...) -> F` | Evaluate compiled equilibrium residuals in-place with automatic `:=` derived-parameter expansion and `ForwardDiff.Dual` support. |
| [residual](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/passes.jl) | `residual(ce::CompiledEconomy, y_t, y_lag, y_lead, ε, θ_free=...) -> Vector` | Allocating wrapper around `residual!` promoting output element types across states, shocks, and `Dual` numbers. |
| [steady_state](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/solvers.jl) | `steady_state(econ::Economy; initial_guess=nothing, solver=nothing, constraints=nothing, algorithm=nothing, validate=true, tol=1e-10, kwargs...)` | Solve and validate the deterministic or stationary general-equilibrium steady state (`EconomySteadyState` or `MultiBlockSteadyState`), with strict non-expanding explicit `bounds` enforcement and inner agent-block convergence propagation during multi-block HA general-equilibrium root-finding (`#1133`). |
| [compute_steady_state](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsge/steady_state.jl) | `compute_steady_state(spec::_CompiledSpec; ...)` / `compute_steady_state(econ::Economy; kwargs...)` | Steady-state solver entry point supporting `_CompiledSpec`, family structs, and `Economy`/`EconomySteadyState` delegation to `steady_state`. |
| [economy_steady_state](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/passes.jl) | `economy_steady_state(econ::Economy; exogenous=Dict(), params=Dict()) -> Dict{Symbol,Float64}` | Evaluate block steady-state outputs across all `AbstractBlock`s in `econ` along topological DAG order. |
| [steady_state_sensitivity](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/solvers.jl) | `steady_state_sensitivity(econ::Economy, ss::EconomySteadyState=steady_state(econ)) -> Matrix{Float64}` | Compute exact Implicit Function Theorem sensitivities $\partial y_{\text{ss}} / \partial \theta_{\text{free}}$ through `:=` derived chains. |
| [linearize](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/solvers.jl) | `linearize(econ::Economy; ss=nothing) -> LinearDSGE{Float64}` | Linearize `econ` around `ss` in a single `ForwardDiff` pass, propagating `@shocks` covariance factors into `Psi`. |
| [shock_covariance](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/solvers.jl) | `shock_covariance(econ::Economy; θ_free=nothing) -> (; Sigma, L)` | Build the structural shock covariance matrix $\Sigma_\varepsilon(\theta)$ and square-root factor $L_\varepsilon$ from `@shocks` and `corr(...)`. |
| [update_params](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/solvers.jl) | `update_params(econ::Economy, pairs_or_dict...; kwargs...) -> Economy` | Return an immutably updated, freshly compiled copy of `econ` with new free parameter values and recomputed `:=` derived parameters. |
| [transition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `transition(econ::Economy, shock_path; ss=nothing, kwargs...)` | Compute deterministic perfect-foresight (`PerfectForesightPath`) or multi-block/HA MIT-shock (`EconomyTransition`) transition trajectories; `shock_path` is expressed in units of each shock's declared standard deviation (`1.0` = `1σ`; `#1142`). |

## Pure-data intermediate representation (`EconomyIR`)

| Symbol | Signature / Definition | Role |
|---|---|---|
| [SymExpr](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `SymExpr(kind::Symbol, val::Any, args::Vector{SymExpr})` | Closure-free symbolic expression AST node used across compiler passes, symbolic FOC differentiation, and `TapeKernel` lowering. |
| [ExpectationNode](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `ExpectationNode(info::Symbol=:full, vintage::Int=0, mode::Symbol=:default)` | Metadata attached to `𝔼[...]` nodes encoding channel `:full` or `:name`, lag `vintage <= 0`, and `:default`/`:consensus`/`:individual` mode. |
| [ParameterDecl](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `ParameterDecl(name::Symbol, value::Real=NaN; bounds=(-Inf, Inf), derived_expr=nothing)` | Free or `:=` derived parameter declaration with optional domain bounds. |
| [VariableDecl](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `VariableDecl(name::Symbol; bounds=(-Inf, Inf), scale=:level, init=NaN, auxiliary=false)` | Endogenous variable declaration supporting `scale=:log` automatic log-level substitution and solver initial guesses. |
| [ShockDecl](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `ShockDecl(name::Symbol; std=1.0, distribution=:Normal, std_param=nothing)` | Exogenous structural shock declaration with literal or parameter-linked standard deviation. |
| [InformationDecl](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `InformationDecl(name::Symbol, structure::AbstractInformationStructure; param_bindings=..., noise=..., discount=nothing, blocks=...)` | Pure-data declaration binding a named `@information` channel and symbolic parameter links inside `BlockIR` / `EconomyIR`. |
| [EquationIR](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `EquationIR(label::Symbol, lhs::SymExpr, rhs::SymExpr; defines=nothing, auxiliary=false)` | Named structural equilibrium equation $\text{lhs} = \text{rhs}$ inside `BlockIR`. |
| [ConstraintIR](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `ConstraintIR(label::Symbol, kind::Symbol, lhs::SymExpr, op::Symbol, rhs::SymExpr; target_eq=nothing)` | Unified `:box`, `:inequality`, `:equality`, and `:complementarity` (`⟂ :target_eq`) constraint IR node. |
| [CalibrationTargetIR](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `CalibrationTargetIR(expr::SymExpr, param::Symbol)` | Steady-state `@calibrate` target solving `expr == 0` jointly for calibrated parameter `param`. |
| [EpsteinZin](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `EpsteinZin(; beta=0.99, gamma=10.0, psi=1.5, value=nothing, ce=nothing)` | Recursive Epstein-Zin-Weil preference descriptor decoupling risk aversion `gamma` from EIS `psi` inside `@optimize`. |
| [EpsteinZinIR](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `EpsteinZinIR(discount, risk_aversion, ies, value_var, ce_var)` | Symbolic IR representation of recursive Epstein-Zin utility lowered into overflow-free `expm1_div` equations. |
| [OptimizeIR](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `OptimizeIR(discount, flow, choices, constraints; info=nothing, recursive=nothing)` | Intertemporal `@optimize` specification driving symbolic Lagrangian FOCs, direct Bellman VFI, and LQG RI extraction. |
| [AgentStateDecl](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `AgentStateDecl(name::Symbol; bounds=(0.0, 1.0), grid=:double_exp, n_points=100, discrete=false, values=Symbol[], absorbing=Symbol[], taste_scale=0.0)` | Continuous-grid (`@state`) or discrete-option (`@discrete`) idiosyncratic state declaration inside `AgentBlockIR`. |
| [BlockIR](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `BlockIR(name::Symbol; inputs=..., outputs=..., parameters=..., variables=..., shocks=..., equations=..., ...)` | Immutable pure-data IR of a single aggregate equation block. |
| [AgentBlockIR](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `AgentBlockIR(name::Symbol; clock=:discrete, horizon=:infinite, ages=nothing, states=..., controls=..., ...)` | Immutable pure-data IR of an `@agent` heterogeneous population block. |
| [EconomyIR](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/ir.jl) | `EconomyIR(name::Symbol=:economy; blocks=BlockIR[], agents=AgentBlockIR[], parameters=..., ...)` | Top-level pure-data IR of a complete single- or multi-block macroeconomic model. |

## Compiler artifacts, open protocols, and capability traits

| Symbol | Signature / Definition | Role |
|---|---|---|
| [AbstractBlock](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `abstract type AbstractBlock end` | Open supertype for composable macroeconomic blocks participating in `Economy` DAGs. |
| [AbstractAgentBlock](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `abstract type AbstractAgentBlock <: AbstractBlock end` | Open supertype for heterogeneous-agent population blocks (households, cohorts, firms, banks, or custom populations). |
| [AbstractBlockCapability](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `abstract type AbstractBlockCapability end` | Holy-trait supertype advertising which equilibrium and Jacobian algorithms a block supports. |
| [AbstractIRPass](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `abstract type AbstractIRPass end` | Supertype for composable compiler transformation passes executed during `compile`. |
| [AbstractResidualKernel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/tape_kernel.jl) | `abstract type AbstractResidualKernel end` | Supertype for compiled residual evaluators (`TapeKernel` and `PackedKernel`). |
| [AbstractSolver](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `abstract type AbstractSolver end` | Supertype for typed equilibrium and agent solver configuration structs passed to `solve`. |
| [AbstractEstimator](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `abstract type AbstractEstimator end` | Supertype for structural model estimators passed to `estimate(::EstimationProblem, ...)`. |
| [AbstractGrid](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `abstract type AbstractGrid end` | Supertype for 1D state-space discretization grid descriptors in `@agent`. |
| [AbstractStochasticProcess](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `abstract type AbstractStochasticProcess end` | Supertype for exogenous and endogenous idiosyncratic stochastic processes in `@agent`. |
| [ParameterPartition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/passes.jl) | `ParameterPartition` | Static partition of free parameters into `(ss, dyn, shock, obs)` plus topologically ordered `derived_order`. |
| [StructuralSparsity](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/passes.jl) | `StructuralSparsity` | Compile-time boolean incidence matrices `(S_lag, S_cur, S_lead, S_shock, S_param, S_ss)` and Tarjan `ss_scc_blocks`. |
| [InformationDecoratedBlock](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `InformationDecoratedBlock{B<:AbstractBlock,I<:AbstractInformationStructure} <: AbstractBlock` | Wrapper attaching an `AbstractInformationStructure` to a non-agent block so `block_jacobian` applies `apply_information`. |
| [AgentInformationBlock](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `AgentInformationBlock{B<:AbstractAgentBlock,I<:AbstractInformationStructure} <: AbstractAgentBlock` | Wrapper attaching an `AbstractInformationStructure` to an `AbstractAgentBlock` prior to sequence-space closure. |
| [HasFlatResiduals](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `struct HasFlatResiduals <: AbstractBlockCapability end` | Trait indicating flat algebraic residuals $F(y_t, y_{t-1}, y_{t+1}, \varepsilon_t, \theta) = 0$. |
| [HasPerturbation](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `struct HasPerturbation <: AbstractBlockCapability end` | Trait gating order-1 to order-3 local rational-expectations perturbation (`Perturbation`). |
| [HasGlobalVFI](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `struct HasGlobalVFI <: AbstractBlockCapability end` | Trait gating global dynamic programming (`VFI`, `PFI`, `HowardVFI`). |
| [HasFakeNewsSSJ](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `struct HasFakeNewsSSJ <: AbstractBlockCapability end` | Trait indicating fast single-sweep fake-news sequence-space Jacobians. |
| [HasMitSSJ](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `struct HasMitSSJ <: AbstractBlockCapability end` | Trait indicating MIT-perturbation sequence-space Jacobian support. |
| [HasMITTransition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `struct HasMITTransition <: AbstractBlockCapability end` | Trait gating deterministic perfect-foresight / MIT transition paths (`transition`). |
| [HasReiter](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `struct HasReiter <: AbstractBlockCapability end` | Trait gating Reiter state-space distribution projection (`Reiter`). |
| [HasWinberry](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `struct HasWinberry <: AbstractBlockCapability end` | Trait gating Winberry parametric exponential-family distribution dynamics. |
| [HasInformationFriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `struct HasInformationFriction <: AbstractBlockCapability end` | Trait indicating an active non-FIRE `AbstractInformationStructure`. |
| [HasRationalInattention](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `struct HasRationalInattention <: AbstractBlockCapability end` | Trait indicating an active `Shannon` rational-inattention channel. |
| [block_name](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `block_name(blk::AbstractBlock) -> Symbol` | Return the unique identifier `Symbol` of `blk` inside an `Economy` DAG. |
| [block_ports](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `block_ports(blk::AbstractBlock) -> (; inputs, outputs)` | Return the declared input and output aggregate variable `Symbol` vectors of `blk`. |
| [block_capabilities](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_blocks.jl) | `block_capabilities(blk::AbstractBlock) -> Tuple{Vararg{AbstractBlockCapability}}` | Return the tuple of `AbstractBlockCapability` traits advertised by `blk`. |
| [block_information](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/passes.jl) | `block_information(blk::AbstractBlock, [params]) -> AbstractInformationStructure` | Resolve the runtime `AbstractInformationStructure` attached to `blk`. |
| [has_capability](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `has_capability(blk::AbstractBlock, ::Type{C}) -> Bool` | Query whether `blk` advertises capability trait `C` in `block_capabilities(blk)`. |

## DAG assembly, grids, processes, fast-path agent blocks, and solver descriptors

| Symbol | Signature / Definition | Role |
|---|---|---|
| [validate_block_dag](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/protocols.jl) | `validate_block_dag(blocks) -> Vector{Int}` | Validate unique block names, unique output producers, and DAG acyclicity, returning deterministic Kahn topological order. |
| [economy_ssj_jacobian](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/passes.jl) | `economy_ssj_jacobian(econ::Economy, T_horizon::Int; unknowns, targets, shocks, exogenous=Dict(), params=Dict(), eps=1e-5)` | Assemble first-order sequence-space Jacobians `(H_U, H_Z)` and linear GE operator $G_U = -H_U^{-1} H_Z$ across an `Economy` DAG. |
| [extract_lqg_ri](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/solvers.jl) | `extract_lqg_ri(econ::Economy; ss=nothing) -> NamedTuple` | Extract exact `ForwardDiff` LQG matrices `(A, B_u, B, Q_x, N_xu, R_u, H, M, beta)` from an `@optimize` + `Shannon` economy. |
| [DoubleExpGrid](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_macro.jl) | `DoubleExpGrid(n::Int) <: AbstractGrid` | Double-exponential 1D asset grid clustering points densely near borrowing limits. |
| [GeometricGrid](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_macro.jl) | `GeometricGrid(n::Int) <: AbstractGrid` | Pivot-geometric 1D asset grid balancing lower-bound density with wide upper-tail coverage. |
| [PowerGrid](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_macro.jl) | `PowerGrid(n::Int, curvature::Real=2.0) <: AbstractGrid` | Power-spaced 1D grid $a_i = \underline{a} + (\bar{a}-\underline{a})((i-1)/(n-1))^p$. |
| [UniformGrid](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_macro.jl) | `UniformGrid(n::Int) <: AbstractGrid` | Uniformly spaced 1D discretization grid (standard for upwind finite-difference PDEs). |
| [build_grid](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_macro.jl) | `build_grid(g::AbstractGrid, lb::Real, ub::Real) -> Vector{Float64}` | Materialize sorted 1D grid nodes over `[lb, ub]` from an `AbstractGrid` descriptor or `:kind` symbol. |
| [RouwenhorstProcess](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_macro.jl) | `RouwenhorstProcess{T<:AbstractFloat} <: AbstractStochasticProcess` | Pure-data Rouwenhorst (1995) finite-state Markov AR(1) process specification. |
| [Rouwenhorst](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_macro.jl) | `Rouwenhorst(rho, sigma, n; sigma_is=:unconditional, normalize_mean=true) -> RouwenhorstProcess` | Construct a `RouwenhorstProcess` for `@agent` `@shocks` declarations. |
| [TauchenProcess](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_macro.jl) | `TauchenProcess{T<:AbstractFloat} <: AbstractStochasticProcess` | Pure-data Tauchen (1986) finite-state Markov AR(1) process specification. |
| [Tauchen](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_macro.jl) | `Tauchen(rho, sigma, n; m=3.0, sigma_is=:unconditional, normalize_mean=true) -> TauchenProcess` | Construct a `TauchenProcess` spanning $\pm m$ standard deviations for `@agent` `@shocks`. |
| [DiscreteMarkov](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_macro.jl) | `DiscreteMarkov(states, transition; stationary_dist=nothing)` / `DiscreteMarkov{T}(states, transition, stationary_dist) <: AbstractStochasticProcess` | Explicit finite-state discrete-time Markov chain with custom states and row-stochastic transition matrix. |
| [PoissonJump](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_macro.jl) | `PoissonJump(states, rates) <: AbstractStochasticProcess` | Continuous-time Poisson jump productivity process for `@time continuous` `@agent` blocks. |
| [UniformProcess](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_macro.jl) | `UniformProcess(low::Real, high::Real; n::Int=5) <: AbstractStochasticProcess` | Discretized i.i.d. uniform shock draw on `[low, high]` (e.g., fixed adjustment costs). |
| [DiscreteHAAgentBlock](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_blocks.jl) | `DiscreteHAAgentBlock{T,I} <: AbstractAgentBlock` | Fast-path discrete-time 1-asset/2-asset household block backed by EGM (supporting rate-scaled `-c * dt` consumption-slope lowering, asymptotic CRRA permanent-income MPC initialization, contraction-gap tolerance scaling `min(1 - β, 1 - βR)`, and return-impatience `βR >= 1` short-circuiting; `#1133`), Young histograms, and fake-news SSJ. |
| [ContinuousTimeAgentBlock](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_blocks.jl) | `ContinuousTimeAgentBlock{T,M,I} <: AbstractAgentBlock` | Fast-path continuous-time HJB-KFE household block wrapping `CTAiyagari` or `CTTwoAsset`, supporting non-uniform `@state` wealth grids (`GeometricGrid`, `PowerGrid`, `DoubleExpGrid`) via finite-volume dual quadrature weights and probability-mass adjoint KFE `A' m = 0` (`#1145`). |
| [LifeCycleAgentBlock](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_blocks.jl) | `LifeCycleAgentBlock{T,I} <: AbstractAgentBlock` | Fast-path finite-cohort OLG household block wrapping `LifeCycleOLG`. |
| [DCEGMAgentBlock](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_blocks.jl) | `DCEGMAgentBlock{T,P,I} <: AbstractAgentBlock` | Fast-path discrete-continuous choice block wrapping `DCEGMProblem` (advertising `HasMITTransition`, plus information-friction traits when non-FIRE). |
| [LumpyFirmAgentBlock](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_blocks.jl) | `LumpyFirmAgentBlock{T,I} <: AbstractAgentBlock` | Fast-path Khan-Thomas heterogeneous lumpy-investment plant population block wrapping `FirmSystem`. |
| [IntermediaryAgentBlock](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_blocks.jl) | `IntermediaryAgentBlock{T,I} <: AbstractAgentBlock` | Fast-path Jamilov-Monacelli Bewley-bank financial intermediary block wrapping `IntermediarySystem`. |
| [Perturbation](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `Perturbation(; order=1, method=:gensys) <: AbstractSolver` | Local rational-expectations perturbation solver descriptor (`order` in `1:3`). |
| [Projection](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `Projection(; degree=5, max_iter=500, tol=1e-8) <: AbstractSolver` | Global Chebyshev spectral collocation solver descriptor. |
| [PFI](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `PFI(; degree=5, damping=1.0, max_iter=500, tol=1e-8) <: AbstractSolver` | Global Coleman Policy Function Iteration (time-iteration) solver descriptor. |
| [VFI](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `VFI(; max_iter=500, tol=1e-8, howard_steps=20) <: AbstractSolver` | Global representative-agent Bellman Value Function Iteration solver descriptor. |
| [HowardVFI](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `HowardVFI(; max_iter=1000, tol=1e-8, howard_steps=20) <: AbstractSolver` | Howard-accelerated Value Function Iteration stationary agent solver descriptor. |
| [EGM](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `EGM(; max_iter=1000, tol=1e-10) <: AbstractSolver` | One-asset Carroll (2006) Endogenous Grid Method stationary household solver descriptor. |
| [TwoAssetEGM](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `TwoAssetEGM(; max_iter=500, tol=1e-7, howard_steps=10) <: AbstractSolver` | Two-asset nested Endogenous Grid Method stationary household solver descriptor. |
| [DCEGM](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `DCEGM(; max_iter=1000, tol=1e-8) <: AbstractSolver` | Iskhakov-Jørgensen-Rust-Schjerning upper-envelope Discrete-Continuous EGM solver descriptor. |
| [UpwindHJB](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `UpwindHJB(; max_iter=500, tol=1e-8, dt=1000.0) <: AbstractSolver` | Implicit upwind finite-difference continuous-time HJB-KFE solver descriptor. |
| [LifeCycleEGM](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `LifeCycleEGM(; max_iter=200, tol=1e-8) <: AbstractSolver` | Finite-age backward-induction life-cycle OLG EGM solver descriptor. |
| [SSJ](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `SSJ(; T_horizon=300, n_reduced=30, unknowns=Symbol[], targets=Symbol[], shocks=Symbol[], eps=1e-4, endogenous_gain=true, ...) <: AbstractSolver` | Auclert-Bardóczy-Rognlie-Straub Sequence-Space Jacobian general-equilibrium solver descriptor. |
| [Reiter](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `Reiter(; n_reduced=30, hh_solver=:egm, distribution=:young, n_moments=3, n_quad=4) <: AbstractSolver` | Reiter (2009) and Winberry (2018) distribution-projection perturbation solver descriptor; `solve(econ, Reiter(); capital_timing=...)` (`:auto`, `:end_of_period`, or `:predetermined`) aligns end-of-period `:K` timing with `SSJ` and `transition` (`#1137`), with Unicode parameter lowering (`α`, `δ`, `ρ_z`, `σ_z`). |
| [KrusellSmith](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `KrusellSmith(; T_sim=11000, T_burn=1000, max_outer=20, seed=1234) <: AbstractSolver` | Krusell-Smith (1998) simulation-based perceived-law-of-motion solver descriptor. |
| [RationalInattention](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/dsl/agent_solvers.jl) | `RationalInattention(; strategic_complementarity=0.85, horizon=40, method=:water_filling, ma_trunc=40, tol=1e-8, max_iter=200, anderson_m=5) <: AbstractSolver` | LQG and general-equilibrium Rational Inattention solver descriptor. |
| [Presets](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/Presets.jl) | `module Presets` | Submodule (`MacroEconometricModels.Presets`) housing 40 reusable aggregate blocks and calibrated benchmark `Economy` constructors. |

## Presets benchmark library (`MacroEconometricModels.Presets`)

| Symbol | Signature / Definition | Role |
|---|---|---|
| [Presets.cobb_douglas_firm_block](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/common.jl) | `Presets.cobb_douglas_firm_block(; alpha=0.36, delta=0.025, L=1.0, endogenous_labor=false, name=:firms) -> EquationBlock` | Competitive Cobb-Douglas production block mapping `(K, Z)` or `(K, L, Z)` to `(r, w, Y)`. |
| [Presets.two_asset_firm_block](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/common.jl) | `Presets.two_asset_firm_block(; alpha=0.36, delta=0.025, L=1.0, B_supply=2.0, name=:firms) -> EquationBlock` | Two-asset Cobb-Douglas production and liquid government-bond tax block mapping `(K, r_b, Z)` to `(r_a, w, Y, tau)`. |
| [Presets.asset_market_block](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/common.jl) | `Presets.asset_market_block(; endogenous_labor=false, name=:asset_market) -> EquationBlock` | Capital market-clearing residual block `asset_mkt = A - K` (plus `labor_mkt = L_s - L` when `endogenous_labor=true`). |
| [Presets.bond_market_block](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/common.jl) | `Presets.bond_market_block(; B_supply=0.0, name=:bond_market) -> EquationBlock` | Pure-exchange risk-free bond market-clearing residual block `bond_mkt = A - B_supply`. |
| [Presets.two_asset_market_block](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/common.jl) | `Presets.two_asset_market_block(; B_supply=2.0, name=:markets) -> EquationBlock` | Simultaneous illiquid-capital (`A - K`) and liquid-bond (`B - B_supply`) clearing block. |
| [Presets.kt_wage_clearing_block](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/common.jl) | `Presets.kt_wage_clearing_block(; phi=2.400, name=:labor_market) -> EquationBlock` | Hansen-Rogerson indivisible-labor wage-clearing block `wage_mkt = w - phi * C` for Khan-Thomas models. |
| [Presets.credit_market_block](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/common.jl) | `Presets.credit_market_block(; alpha=0.36, name=:credit_market) -> EquationBlock` | Credit-market clearing residual block equating bank lending `L` to firm capital demand in Bewley-bank economies. |
| [Presets.continuous_aiyagari](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ct_olg_presets.jl) | `Presets.continuous_aiyagari(; alpha=0.36, rho=0.05, sigma=2.0, delta=0.05, Z=1.0, I=500, info=FullInformation(), block_only=false)` | Achdou et al. (2022) one-asset continuous-time Aiyagari HJB-KFE `Economy` (or household block when `block_only=true`). |
| [Presets.kmv_two_asset](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ct_olg_presets.jl) | `Presets.kmv_two_asset(; sigma=2.0, rho=0.06, r_a=0.05, r_b=0.02, Ib=40, Ia=40, cost=:kinked, ...)` | Kaplan-Moll-Violante (2018) two-asset liquid-illiquid continuous-time HANK `Economy`. |
| [Presets.blanchard_olg](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ct_olg_presets.jl) | `Presets.blanchard_olg(; alpha=0.36, beta=0.96, delta=0.08, gamma=0.98, Z=1.0, b=0.0, rho_z=0.95, sigma_z=0.01) -> Economy` | Blanchard (1985) discrete-time perpetual-youth OLG `Economy`. |
| [Presets.lifecycle_olg](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ct_olg_presets.jl) | `Presets.lifecycle_olg(; J=60, J_retire=45, survival=0.99, n_a=200, beta=0.97, sigma=2.0, replacement=0.4, annuities=true, ...)` | Auerbach-Kotlikoff / İmrohoroğlu-İmrohoroğlu-Joines 60-cohort life-cycle OLG `Economy`. |
| [Presets.caldara_ez_rbc](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ez_presets.jl) | `Presets.caldara_ez_rbc(; beta=0.99, gamma=40.0, psi=1.5, alpha=0.36, delta=0.025, rho_z=0.95, sigma_z=0.01) -> Economy` | Caldara et al. (2012) recursive Epstein-Zin stochastic-growth RBC benchmark `Economy`. |
| [Presets.bansal_yaron_2004](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ez_presets.jl) | `Presets.bansal_yaron_2004(; beta=0.998, gamma=10.0, psi=1.5, stochastic_volatility=true, ...) -> Economy` | Bansal and Yaron (2004) long-run risks Epstein-Zin endowment asset-pricing `Economy`. |
| [Presets.rudebusch_swanson_2012](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ez_presets.jl) | `Presets.rudebusch_swanson_2012(; beta=0.99, gamma=75.0, psi=0.5, ...) -> Economy` | Rudebusch and Swanson (2012) Epstein-Zin New Keynesian nominal bond term-premium `Economy`. |
| [Presets.basu_bundick_2017](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ez_presets.jl) | `Presets.basu_bundick_2017(; beta=0.994, gamma=80.0, psi=0.95, ...) -> Economy` | Basu and Bundick (2017) uncertainty-shock New Keynesian `Economy` with Epstein-Zin preferences. |
| [Presets.mackowiak_wiederholt_2015](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ge_ri_presets.jl) | `Presets.mackowiak_wiederholt_2015(; capacity=3.0, r=0.85, beta=0.99, ...) -> Economy` | Maćkowiak and Wiederholt (2015) general-equilibrium business-cycle Rational Inattention `Economy`. |
| [Presets.afrouzi_yang_2021](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ge_ri_presets.jl) | `Presets.afrouzi_yang_2021(; omega=1e-6, beta=0.99, alpha=0.15, sigma=1.0, ...) -> Economy` | Afrouzi and Yang (2021) dynamic general-equilibrium Rational Inattention Phillips-curve `Economy`. |
| [Presets.woodford_2003](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ge_ri_presets.jl) | `Presets.woodford_2003(; precision=1.0, r=0.85, rho=0.9, sigma=0.01) -> Economy` | Woodford (2003) exogenous dispersed-information higher-order-belief beauty-contest `Economy`. |
| [Presets.hank_ri](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ge_ri_presets.jl) | `Presets.hank_ri(; capacity=0.5, cost=nothing, units=:bits, n_e=5, n_a=80, ...) -> Economy` | Heterogeneous-agent incomplete-markets `Economy` with rationally inattentive households (`Shannon`). |
| [Presets.krusell_smith](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ha_presets.jl) | `Presets.krusell_smith(; alpha=0.36, beta=0.99, delta=0.025, n_e=7, n_a=200, distribution=:young, ...)` | Krusell and Smith (1998) incomplete-markets production `Economy` supporting `:young` and `:winberry` distributions. |
| [Presets.one_asset_hank](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ha_presets.jl) | `Presets.one_asset_hank(; alpha=0.36, beta=0.986, delta=0.025, a_min=-2.0, n_e=7, n_a=200, ...)` | One-asset incomplete-markets HANK benchmark `Economy`. |
| [Presets.two_asset_hank](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ha_presets.jl) | `Presets.two_asset_hank(; alpha=0.36, beta=0.986, n_liquid=50, n_illiquid=50, B_supply=2.0, ...)` | Discrete-time two-asset liquid-illiquid HANK benchmark `Economy`. |
| [Presets.huggett](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ha_presets.jl) | `Presets.huggett(; credit_limit=-2.0, a_max=4.0, n_a=300, sigma=1.5, beta=0.99322, ...)` | Huggett (1993) pure-exchange zero-net-supply risk-free bond `Economy`. |
| [Presets.khan_thomas](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ha_presets.jl) | `Presets.khan_thomas(; n_k=16, n_eps=3, alpha=0.256, nu=0.640, xi_bar=0.0083, ...)` | Khan and Thomas (2008) heterogeneous-plant non-convex lumpy-investment `Economy`. |
| [Presets.bewley_banks](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ha_presets.jl) | `Presets.bewley_banks(; n_n=25, n_xi=3, beta=0.99, lambda=0.20, ...)` | Jamilov and Monacelli (2026) Bewley-banks heterogeneous financial-intermediary `Economy`. |
| [Presets.dcegm_retirement](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ha_presets.jl) | `Presets.dcegm_retirement(; n_a=100, n_periods=20, beta=0.98, taste_scale=0.0, ...)` | Iskhakov et al. (2017) discrete-continuous retirement consumption-savings `Economy`. |
| [Presets.smets_wouters_2007](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ra_ri_presets.jl) | `Presets.smets_wouters_2007(; include_observables=true, kwargs...) -> Economy` | Smets and Wouters (2007) 7-shock medium-scale New Keynesian DSGE `Economy` compiled natively on `EconomyIR`. |
| [Presets.sims_2003](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ra_ri_presets.jl) | `Presets.sims_2003(; rho=0.9, sigma=1.0, beta=0.99, capacity=0.5, cost=nothing, units=:bits) -> Economy` | Sims (2003) LQG rational-inattention Gaussian state-tracking `Economy`. |
| [Presets.luo_2008](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ra_ri_presets.jl) | `Presets.luo_2008(; rho=0.9, sigma=1.0, beta=0.99, capacity=0.5, cost=nothing, units=:bits) -> Economy` | Luo (2008) rational-inattention permanent-income consumption-smoothing `Economy`. |
| [Presets.mackowiak_wiederholt_2009](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/ra_ri_presets.jl) | `Presets.mackowiak_wiederholt_2009(; rho_agg=0.9, sigma_agg=0.01, rho_idio=0.5, sigma_idio=0.05, capacity=1.0, ...) -> Economy` | Maćkowiak and Wiederholt (2009) multi-block shared-capacity rational-inattention pricing `Economy`. |
| [Presets.dmp_shimer_2005](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/sam_presets.jl) | `Presets.dmp_shimer_2005(; eta=0.72, b_ui=0.40, s_bar=0.034, matching=:cobb_douglas, vacancy_zlb=false, ...) -> Economy` | Shimer (2005) baseline Diamond-Mortensen-Pissarides Nash-bargaining labor search `Economy`. |
| [Presets.dmp_hagedorn_manovskii_2008](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/sam_presets.jl) | `Presets.dmp_hagedorn_manovskii_2008(; eta=0.052, b_ui=0.955, matching=:drw, ...) -> Economy` | Hagedorn and Manovskii (2008) small-surplus Den Haan-Ramey-Watson DMP labor search `Economy`. |
| [Presets.cet_2016_sam](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/sam_presets.jl) | `Presets.cet_2016_sam(; beta=0.99, gamma_ao=0.04, delta_ao=0.05, b_ui=0.88, ...) -> Economy` | Christiano, Eichenbaum, and Trabandt (2016) New Keynesian alternating-offer wage-bargaining SAM `Economy`. |
| [Presets.hank_sam_gkn](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/sam_presets.jl) | `Presets.hank_sam_gkn(; endogenous_risk=true, beta=0.985, sigma=2.0, n_a=50, ...) -> Economy` | Gornemann-Kuester-Nakajima HANK-SAM `Economy` with countercyclical endogenous unemployment risk. |
| [Presets.arellano_2008](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/sovereign_presets.jl) | `Presets.arellano_2008(; beta=0.953, gamma=2.0, r_f=0.017, n_b=151, n_y=21, mode=:discrete, ...) -> Economy` | Arellano (2008) one-period sovereign default and endogenous bond-spread `Economy`. |
| [Presets.chatterjee_eyigungor_2012](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/sovereign_presets.jl) | `Presets.chatterjee_eyigungor_2012(; beta=0.954, delta=0.05, coupon=0.03, m_bar=0.006, ...) -> Economy` | Chatterjee and Eyigungor (2012) long-term maturity sovereign debt and quadratic default-cost `Economy`. |
| [Presets.hatchondo_martinez_2009](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/sovereign_presets.jl) | `Presets.hatchondo_martinez_2009(; beta=0.95, delta=0.05, coupon=0.03, mode=:interpolated, ...) -> Economy` | Hatchondo and Martinez (2009) long-duration coupon-bond sovereign default `Economy`. |
| [Presets.mankiw_reis_2002](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/sticky_info_presets.jl) | `Presets.mankiw_reis_2002(; lambda=0.25, alpha=0.1, rho_m=0.5, sigma_m=0.01) -> Economy` | Mankiw and Reis (2002) Sticky-Information Phillips Curve (SIPC) `Economy`. |
| [Presets.mankiw_reis_2007](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/sticky_info_presets.jl) | `Presets.mankiw_reis_2007(; lambda_p=0.25, lambda_w=0.25, lambda_c=0.25, ...) -> Economy` | Mankiw and Reis (2007) three-sector sticky-information general-equilibrium `Economy`. |
| [Presets.trabandt_2007](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/presets/sticky_info_presets.jl) | `Presets.trabandt_2007(; lambda_p=0.25, beta=0.99, alpha=0.15, h=0.65, ...) -> Economy` | Trabandt (2007) sticky-information New Keynesian DSGE benchmark `Economy`. |

# Examples

```julia
using MacroEconometricModels

rbc = @model KingPlosserRebelo begin
    @parameters begin
        α = 0.36 ∈ (0, 1)
        β = 0.99 ∈ (0, 1)
        δ = 0.025
        χ = 1.72
        ρ_a = 0.95
        σ_a = 0.007
        r_ss := 1 / β - 1 + δ
        ky_ss := α / r_ss
    end
    @variables begin
        @var Y > 0 scale=:log
        @var C > 0 scale=:log
        @var I > 0 scale=:log
        @var K > 0 scale=:log
        @var L > 0 scale=:log
        @var A > 0 scale=:log
    end
    @shocks ε_a ~ Normal(0, σ_a)
    @equations begin
        :prod  => Y[t] = A[t] * K[t - 1]^α * L[t]^(1 - α)
        :res   => C[t] + I[t] = Y[t]
        :kacc  => I[t] = K[t] - (1 - δ) * K[t - 1]
        :euler => 1 / C[t] = β * 𝔼[(1 / C[t + 1]) * (α * A[t + 1] * K[t]^(α - 1) * L[t + 1]^(1 - α) + 1 - δ)]
        :labor => χ / (1 - L[t]) = (1 - α) * Y[t] / (L[t] * C[t])
        :tfp   => log(A[t]) = ρ_a * log(A[t - 1]) + ε_a[t]
    end
    @calibrate begin
        L = 1 / 3 => χ
    end
    @steady_state begin
        A = 1.0
        L = 1 / 3
        K = (α / r_ss)^(1 / (1 - α)) * L
        Y = K^α * L^(1 - α)
        I = δ * K
        C = Y - I
    end
end

ss  = steady_state(rbc)
sol = solve(rbc, Perturbation(; order=1); ss=ss)
report(ss)
report(sol)
```

# See also

* [Perturbation, Epstein-Zin Preferences, and ABCD Invertibility](perturbation-abcd.md) - First- through third-order perturbation, Epstein-Zin risky steady states, and ABCD state-space analysis on compiled `Economy` models.
* [Global Projection, Dynamic Programming, Perfect Foresight, and OccBin](global-occbin.md) - Global Chebyshev collocation, PFI/VFI, deterministic transitions, and OccBin constraint solvers.
* [Heterogeneous-Agent, Labor-Search, and Sovereign-Default Economies](heterogeneous-agents.md) - Incomplete-markets `@agent` blocks, sequence-space general equilibrium, DMP blocks, and sovereign default plug-ins.
* [Rational Inattention, Sticky Information, and Dispersed Information](rational-inattention.md) - Limited-information `@information` channels and `𝔼[... | :channel]` expectation solvers.
* [Orthogonal Structural Estimation, Filtering, and Identification](estimation.md) - `@observe`, `@priors`, and `EstimationProblem` binding data to `Economy` without recompilation.

[^src-dsl]: MacroEconometricModels.jl src/structural/dsl source
[^src-presets]: MacroEconometricModels.jl src/structural/presets source
[^manual-dsl]: Macro Modeling Language manual
[^manual-ext]: Custom Model Extensions manual
[^api-structural]: Structural Macroeconomics API reference
