---
type: Feature
title: "Perpetual-Youth and Finite-Cohort Life-Cycle OLG Models"
description: "Discrete-time Blanchard perpetual-youth overlapping-generations saddle-path and New Keynesian solvers alongside finite-cohort Auerbach-Kotlikoff-Huggett life-cycle backward-EGM and demographic transition models."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/302b4ed1/src/structural/olg
tags: [olg, overlapping-generations, blanchard, lifecycle, social-security, demographics]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:15:00Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
sources:
  - id: src-olg
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/302b4ed1/src/structural/olg
    title: "MacroEconometricModels.jl src/structural/olg source"
  - id: manual-perpetual-youth
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/perpetual_youth_olg.md
    title: "Perpetual-Youth OLG Models manual"
  - id: manual-lifecycle-olg
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/lifecycle_olg.md
    title: "Finite-Cohort Life-Cycle OLG manual"
  - id: api-structural
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/api/structural.md
    title: "Structural Macroeconomics API reference"
---

Overlapping-generations (OLG) models relax infinite-horizon Ricardian neutrality by introducing generational turnover, finite lifespans, hump-shaped age-earnings profiles, and public debt or pay-as-you-go pension transfers.[^manual-perpetual-youth][^manual-lifecycle-olg] `MacroEconometricModels.jl` supports both analytical perpetual-youth aggregation following Blanchard (1985) and quantitative multi-cohort Auerbach-Kotlikoff / Huggett (1996) life-cycle economies with idiosyncratic wage risk and age-specific mortality.[^src-olg][^api-structural]

Perpetual-youth economies can be declared directly in `@model` (or built via `BlanchardOLG`, `blanchard_nk_spec`, and `Presets.blanchard_olg` in the [structural equilibrium DSL](dsl-compiler.md)) and solved with [first-order perturbation](perturbation-abcd.md) or analytical 2×2 saddle-path linearization (`blanchard_steady_state`, `blanchard_solve`, `blanchard_transition`).[^manual-perpetual-youth] Finite-cohort economies declared via `@agent` with `@time discrete ages=1:J` and `@demographics` (or `LifeCycleOLG` and `Presets.lifecycle_olg`) solve household consumption-saving policies by backward age induction with one Endogenous Grid Method (EGM) sweep per cohort (`lifecycle_policies`), aggregate assets over a 3D `(asset, productivity, age)` Young histogram (`lifecycle_distribution`), and support `steady_state`, deterministic `transition`, and `solve(..., SSJ())` [sequence-space general equilibrium](heterogeneous-agents.md).[^src-olg][^manual-lifecycle-olg]

When constructing idiosyncratic productivity chains for finite-cohort models, use `lifecycle_income` rather than raw log-scale `rouwenhorst` or `tauchen`: `lifecycle_income` exponentiates log states into levels and normalizes $\mathbb{E}[e] = 1$ so aggregate efficiency labor matches the demographic age-earnings profile.[^src-olg][^manual-lifecycle-olg] With missing annuity markets (`annuities=false`), `lifecycle_steady_state` iterates an inner fixed point (`bequest_iter`) to clear accidental-bequest lump-sum rebates alongside pay-as-you-go payroll taxes.[^src-olg][^manual-lifecycle-olg]

# Functions and types

## Blanchard perpetual-youth OLG

| Symbol | Signature / Definition | Role |
|---|---|---|
| [BlanchardOLG](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/blanchard.jl) | `BlanchardOLG(; alpha=0.36, beta=0.96, delta=0.08, gamma=0.98, Z=1.0, b=0.0)` | Discrete-time Blanchard (1985) perpetual-youth model parameters with survival probability `gamma ∈ (0, 1]` and public debt `b`. |
| [BlanchardOLGSteadyState](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/blanchard.jl) | `BlanchardOLGSteadyState{T<:AbstractFloat} <: AbstractSteadyState` | Stationary perpetual-youth general equilibrium storing `(k, C, r, w, H, mpc, b, converged)`. |
| [BlanchardOLGSolution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/blanchard.jl) | `BlanchardOLGSolution{T<:AbstractFloat}` | Local 2×2 `(k, C)` saddle-path linearization storing transition matrix `M`, `eigenvalues`, `stable_eig`, and `policy_slope`. |
| [blanchard_steady_state](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/blanchard.jl) | `blanchard_steady_state(m::BlanchardOLG; tol=1e-10, max_iter=200) -> BlanchardOLGSteadyState` | Compute stationary capital and consumption by bisecting on `k` (recovering the analytical Ramsey steady state when `gamma == 1`). |
| [blanchard_solve](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/blanchard.jl) | `blanchard_solve(m::BlanchardOLG, ss=blanchard_steady_state(m)) -> BlanchardOLGSolution` | Linearize the aggregate `(k, C)` perpetual-youth system around `ss` and verify saddle-path determinacy. |
| [blanchard_transition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/blanchard.jl) | `blanchard_transition(m::BlanchardOLG, sol::BlanchardOLGSolution, k0; H=50) -> NamedTuple` | Simulate `H + 1` periods of transitional `(k, C, r, w)` dynamics from initial capital `k0` along the stable saddle arm. |
| [blanchard_nk_spec](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/blanchard.jl) | `blanchard_nk_spec(m::BlanchardOLG; rho_z=0, sigma_z=0, kappa=0.1, phi_pi=1.5, phi_y=0.125, rho_i=0, sigma_i=0, omega=0) -> Economy` | Construct a pure-IR `Economy` coupling the perpetual-youth OLG core with a New Keynesian Phillips curve, Taylor rule, and Fisher equation. |

## Finite-cohort life-cycle OLG

| Symbol | Signature / Definition | Role |
|---|---|---|
| [LifeCycleOLG](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/lifecycle.jl) | `LifeCycleOLG(; J=60, J_retire=45, survival=0.99, earnings=nothing, income=lifecycle_income(0.95, 0.2, 5), a_max=60.0, n_a=200, beta=0.97, sigma=2.0, alpha=0.36, delta=0.06, Z=1.0, n_pop=0.0, replacement=0.4, credit_limit=0.0, annuities=true, grid_type=:double_exp)` | Quantitative `J`-cohort overlapping-generations model with age-specific mortality, retirement, PAYG pensions, and idiosyncratic risk. |
| [LifeCycleSteadyState](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/lifecycle.jl) | `LifeCycleSteadyState{T<:AbstractFloat} <: AbstractSteadyState` | Stationary life-cycle OLG equilibrium storing factor prices `(r, w)`, `(K, L, Y)`, payroll tax `tau`, `pension`, bequest `transfer`, `(c_policy, a_policy)`, 3D `dist`, `cohort_mass`, and age profiles. |
| [LifeCycleTransition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/lifecycle.jl) | `LifeCycleTransition{T<:AbstractFloat}` | Deterministic `H + 1`-period perfect-foresight `(K, r, w, Y, C, Z, pension, transfer, tau)` transition path with `converged`, `iterations`, and terminal `ss`. |
| [lifecycle_survival](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/lifecycle.jl) | `lifecycle_survival(J::Int; age0=21, makeham=0.0002, gompertz=2.7e-5, growth=0.095) -> Vector{Float64}` | Generate a `J`-cohort Gompertz-Makeham conditional survival schedule `s_j` starting at `age0` with terminal `s_J = 0`. |
| [lifecycle_income](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/lifecycle.jl) | `lifecycle_income(rho::Real, sigma::Real, n::Int; method=:rouwenhorst) -> IncomeProcess` | Discretize log-AR(1) labor productivity via `:rouwenhorst` or `:tauchen` and return a level-normalized chain with `E[e] = 1`. |
| [lifecycle_policies](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/lifecycle.jl) | `lifecycle_policies(m::LifeCycleOLG, r, w; tau=0.0, pension=0.0, transfer=0.0) -> (c_pol, a_pol)` | Solve cohort consumption and savings policies `(n_a × n_e × J)` by backward induction from terminal age `J` to age `1` via EGM. |
| [lifecycle_distribution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/lifecycle.jl) | `lifecycle_distribution(m::LifeCycleOLG, a_pol; initial_assets=0.0) -> Array{T,3}` | Propagate newborn cohorts forward across ages `1:J` using Young linear lottery weights weighted by stationary cohort masses. |
| [lifecycle_steady_state](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/lifecycle.jl) | `lifecycle_steady_state(m::LifeCycleOLG; r_bounds=(-0.02, 0.10), tol=1e-6, max_iter=60, bequest_iter=50, verbose=false) -> LifeCycleSteadyState` | Solve stationary general equilibrium by bisecting on `r` while balancing PAYG pensions and accidental-bequest transfers. |
| [lifecycle_transition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/olg/lifecycle.jl) | `lifecycle_transition(m::LifeCycleOLG, k0; Z_path=nothing, H=80, ss=nothing, tol=1e-5, max_iter=80, damping=0.5, verbose=false) -> LifeCycleTransition` | Compute deterministic perfect-foresight transitional dynamics from initial capital `k0` (also accepts `(m, Z_path; k0=nothing, ...)`). |

# Examples

```julia
using MacroEconometricModels

# 1. Perpetual-youth OLG with public debt crowd-out
m_bl = BlanchardOLG(; alpha=0.36, beta=0.96, delta=0.08, gamma=0.98, b=0.15)
ss_bl = blanchard_steady_state(m_bl)
sol_bl = blanchard_solve(m_bl, ss_bl)
report(sol_bl)

# 2. 60-cohort Auerbach-Kotlikoff-Huggett life-cycle OLG
surv = lifecycle_survival(60; age0=21)
inc  = lifecycle_income(0.95, 0.20, 3; method=:rouwenhorst)
m_lc = LifeCycleOLG(; J=60, J_retire=45, survival=surv, income=inc,
                    n_a=60, replacement=0.40, annuities=true)
ss_lc = lifecycle_steady_state(m_lc; r_bounds=(-0.02, 0.12), tol=1e-6)
report(ss_lc)
```

# See also

* [Structural Equilibrium DSL, IR Compiler, and Presets](dsl-compiler.md) - `@agent` finite-age `@demographics` syntax, `LifeCycleAgentBlock`, `LifeCycleEGM`, and `Presets.blanchard_olg` / `Presets.lifecycle_olg`.
* [Perturbation, Epstein-Zin Preferences, and ABCD Invertibility](perturbation-abcd.md) - First- and higher-order perturbation solvers for `@model` and `blanchard_nk_spec` OLG economies.
* [Heterogeneous-Agent, Labor-Search, and Sovereign-Default Economies](heterogeneous-agents.md) - Infinite-horizon incomplete-markets households, `DCEGM` retirement models, and sequence-space general equilibrium.
* [Continuous-Time HJB-KFE Heterogeneous-Agent Economies](continuous-time.md) - Continuous-time incomplete-markets steady-state and MIT-shock PDE solvers.

[^src-olg]: MacroEconometricModels.jl src/structural/olg source
[^manual-perpetual-youth]: Perpetual-Youth OLG Models manual
[^manual-lifecycle-olg]: Finite-Cohort Life-Cycle OLG manual
[^api-structural]: Structural Macroeconomics API reference
