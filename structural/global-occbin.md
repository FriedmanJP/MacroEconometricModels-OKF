---
type: Feature
title: "Global Projection, Dynamic Programming, Perfect Foresight, and OccBin"
description: "Global Chebyshev tensor and Smolyak collocation, policy- and value-function iteration, deterministic nonlinear perfect-foresight boundary-value solvers, and OccBin piecewise-linear occasionally binding constraint recursions."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5b436053/src/structural/dsge
tags: [global-projection, smolyak, pfi, vfi, perfect-foresight, occbin, zlb]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:26:00Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:27:00Z" }
sources:
  - id: src-dsge
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5b436053/src/structural/dsge
    title: "MacroEconometricModels.jl src/structural/dsge source"
  - id: manual-projection
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/docs/src/structural/spectral_projection.md
    title: "Spectral Projection Solvers manual"
  - id: manual-ddp
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/docs/src/structural/discrete_dynamic_programming.md
    title: "Discrete Dynamic Programming manual"
  - id: manual-pf
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/docs/src/structural/perfect_foresight.md
    title: "Deterministic Perfect Foresight manual"
  - id: manual-occbin
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/docs/src/structural/occbin.md
    title: "Occasionally Binding Constraints manual"
  - id: api-structural
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/docs/src/api/structural.md
    title: "Structural Macroeconomics API reference"
---

When large shocks, steep nonlinearities, permanent structural reforms, or binding inequality constraints invalidate local polynomial expansions around a single steady state, `MacroEconometricModels.jl` provides global spectral and dynamic-programming solvers alongside deterministic perfect-foresight and piecewise-linear regime-switching algorithms.[^manual-projection][^manual-pf][^manual-occbin] Every solver operates directly on compiled `Economy` containers from the [structural equilibrium DSL](dsl-compiler.md) without manual Jacobian coding, sharing declarative `@constraints` box bounds, nonlinear inequalities, and complementarity conditions (`:zlb => (i_nom[t] >= i_min) ⟂ :taylor`).[^manual-pf][^manual-occbin][^api-structural]

For stochastic global solutions returning `ProjectionSolution` (documented in [perturbation and solution containers](perturbation-abcd.md)), `collocation_solver` (`Projection`) solves simultaneous Chebyshev residuals on full tensor-product or isotropic, anisotropic, and dimension-adaptive Gerstner-Griebel Smolyak sparse grids against Gauss-Hermite or Judd-Maliar-Maliar monomial quadrature.[^src-dsge][^manual-projection] `pfi_solver` (`PFI`) implements Coleman time iteration with Type-II Anderson acceleration, while `vfi_solver` (`VFI`) extracts the Bellman objective, controls, and transitions directly from `@optimize` with Howard policy improvement; all three support `evaluate_policy`, `physical_nodes`, `max_euler_error`, `irf`, `simulate`, and `report` (with `evaluate_value` available on `:vfi` solutions).[^src-dsge][^manual-ddp]

For deterministic and piecewise-linear transitions, `perfect_foresight` (and `transition`) solves stacked $T n$-dimensional two-point boundary-value systems—escalating automatically from $O(T n^3)$ block-tridiagonal Thomas Newton on unconstrained models, to semismooth min-map projected Newton on box bounds, to built-in `MadNLPCore` sparse interior-point barriers (or optional `Ipopt` / `PATHSolver` extensions) on nonlinear inequalities.[^manual-pf] `occbin_solve` and `occbin_irf` implement the Guerrieri and Iacoviello (2015) backward-recursion regime fixed point across one or two occasionally binding constraints, automatically extending the horizon if a constraint remains binding at $T$ and offering `curb_retrench=true` to damp two-constraint regime cycling.[^src-dsge][^manual-occbin]

# Functions and types

## Constraints, perfect foresight, and OccBin solvers

| Symbol | Signature / Definition | Role |
|---|---|---|
| [DSGEConstraint](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/constraints.jl) | `abstract type DSGEConstraint{T<:AbstractFloat} end` | Abstract supertype for box bounds and nonlinear inequality constraints enforced in steady-state and perfect-foresight solvers. |
| [VariableBound](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/constraints.jl) | `VariableBound{T}(var_name, lower, upper, target_eq=nothing) <: DSGEConstraint{T}` | Box constraint `lower <= var <= upper` on an endogenous variable with optional complementary `target_eq`. |
| [NonlinearConstraint](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/constraints.jl) | `NonlinearConstraint{T,F}(fn, label) <: DSGEConstraint{T}` | General nonlinear inequality constraint `fn(y, y_lag, y_lead, e, theta) <= 0` specialized on callable type `F`. |
| [variable_bound](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/constraints.jl) | `variable_bound(var::Symbol; lower=nothing, upper=nothing, target_eq=nothing) -> VariableBound{Float64}` | Construct a `VariableBound` box constraint on endogenous variable `var`. |
| [nonlinear_constraint](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/constraints.jl) | `nonlinear_constraint(fn::Function; label="constraint") -> NonlinearConstraint{Float64}` | Construct a `NonlinearConstraint` inequality satisfied when `fn(...) <= 0`. |
| [perfect_foresight](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/perfect_foresight.jl) | `perfect_foresight(econ::Economy; ss=nothing, n_periods=100, shock_path=nothing, max_iter=100, tol=1e-8, abstol=tol, constraints=nothing, solver=nothing, algorithm=nothing, linear_solver=nothing, sparsity=:auto, initial_state=nothing, terminal_state=nothing, initial_path=nothing, warm_start=:auto, homotopy=false) -> PerfectForesightPath` | Solve the exact nonlinear two-point boundary-value transition path under unanticipated shocks, pre-announced paths, or permanent regime shifts (`constraints=nothing` auto-lowers `@constraints`). |
| [parse_constraint](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/occbin.jl) | `parse_constraint(expr::Expr, econ::Economy; ss=nothing) -> OccBinConstraint` | Parse an inequality expression such as `:(i_nom[t] >= i_min)` against `econ` into an `OccBinConstraint`. |
| [occbin_solve](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/occbin.jl) | `occbin_solve(econ::Economy, shock_path; ss=nothing, n_periods=size(shock_path, 1), max_iter=100, curb_retrench=false, anticipated=false) -> OccBinSolution` | Solve piecewise-linear transition dynamics under declarative `@constraints` or explicit one- and two-constraint `OccBinConstraint`/`Expr` regimes (returning `EconomyTransition` on multi-block HA DAGs). |
| [occbin_irf](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/occbin.jl) | `occbin_irf(econ::Economy, constraint, [c2,] shock, horizon; ss=nothing, shock_size=1.0, max_iter=100, curb_retrench=false, anticipated=false) -> OccBinIRF` | Compute linear versus piecewise-linear impulse response trajectories for one or two occasionally binding constraints. |

## Global spectral projection and dynamic programming

| Symbol | Signature / Definition | Role |
|---|---|---|
| [collocation_solver](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/projection.jl) | `collocation_solver(econ::Economy; ss=nothing, degree=5, grid=:auto, smolyak_mu=3, quadrature=:auto, n_quad=5, scale=3.0, tol=1e-8, max_iter=100, next_state=:nonlinear, threaded=true, adaptive=false, euler_tol=1e-6, ...) -> ProjectionSolution` | Solve global equilibrium policies by simultaneous damped-Newton Chebyshev collocation on tensor or Smolyak grids. |
| [pfi_solver](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/pfi.jl) | `pfi_solver(econ::Economy; ss=nothing, degree=5, grid=:auto, smolyak_mu=3, quadrature=:auto, n_quad=5, scale=3.0, tol=1e-8, max_iter=500, damping=1.0, anderson_m=0, howard_steps=0, ...) -> ProjectionSolution` | Solve global policies recursively by node-wise Coleman Euler time iteration with optional Type-II Anderson acceleration. |
| [vfi_solver](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/vfi.jl) | `vfi_solver(econ::Economy; ss=nothing, utility=nothing, beta=nothing, degree=5, n_grid=12, grid=:auto, smolyak_mu=2, n_quad=5, n_choice=41, howard_steps=20, max_iter=500, tol=1e-8, ...) -> ProjectionSolution` | Solve Bellman value and control functions via Howard-accelerated Value Function Iteration lowered automatically from `@optimize`. |
| [evaluate_policy](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/projection.jl) | `evaluate_policy(sol::ProjectionSolution, x_state::AbstractVecOrMat)` | Evaluate the Chebyshev policy approximation in natural state units at one state vector or an `n_points × n_x` matrix. |
| [evaluate_value](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/vfi.jl) | `evaluate_value(sol::ProjectionSolution, x_state::AbstractVector)` | Evaluate the converged Bellman value function stored on a `method == :vfi` `ProjectionSolution`. |
| [physical_nodes](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/projection.jl) | `physical_nodes(sol::ProjectionSolution) -> Matrix` | Rescale `[-1, 1]` Chebyshev collocation nodes through `sol.state_bounds` into physical state units (`n_nodes × n_x`). |
| [max_euler_error](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/structural/dsge/projection.jl) | `max_euler_error(sol::ProjectionSolution; n_test=1000, next_state=:nonlinear, rng=Random.default_rng(), seed=nothing)` | Measure the maximum out-of-sample absolute Euler equation residual across random draws inside the physical state domain. |

# Examples

```julia
using MacroEconometricModels

nk_zlb = @model OccBinNKZLB begin
    @parameters begin
        β = 0.99
        κ = 0.10
        φ_π = 1.5
        φ_y = 0.125
        ρ_d = 0.85
        i_min = -0.01
    end
    @variables y, π_inf, i_nom, d
    @shocks ε_d ~ Normal(0, 0.01)
    @equations begin
        :is     => y[t] = 𝔼[y[t + 1]] - (i_nom[t] - 𝔼[π_inf[t + 1]]) + d[t]
        :pc     => π_inf[t] = β * 𝔼[π_inf[t + 1]] + κ * y[t]
        :taylor => i_nom[t] = φ_π * π_inf[t] + φ_y * y[t]
        :demand => d[t] = ρ_d * d[t - 1] + ε_d[t]
    end
    @constraints begin
        :zlb => (i_nom[t] >= i_min) ⟂ :taylor
    end
end

sh = zeros(60, 1)
sh[1, 1] = -2.5
ob = occbin_solve(nk_zlb, sh)
pf = transition(nk_zlb, sh)
report(irf(ob, 25; shock=:ε_d, shock_size=-2.5))
report(pf)
```

# See also

* [Structural Equilibrium DSL, IR Compiler, and Presets](dsl-compiler.md) - Declarative `@constraints`, `@optimize`, `Projection`, `PFI`, `VFI`, and `transition` dispatch.
* [Perturbation, Epstein-Zin Preferences, and ABCD Invertibility](perturbation-abcd.md) - Result containers `ProjectionSolution`, `PerfectForesightPath`, `OccBinConstraint`, `OccBinRegime`, `OccBinSolution`, and `OccBinIRF`.
* [Orthogonal Structural Estimation, Filtering, and Identification](estimation.md) - `InversionFilter` and `TemperedParticleFilter` likelihood evaluation on global `ProjectionSolution` state spaces.
* [Sequence-Space Policy Counterfactuals, OPP, and Model Averaging](counterfactuals.md) - ZLB-constrained policy rules, `OccBinIRF` causal adapters, and Lucas-wedge decompositions.

[^src-dsge]: MacroEconometricModels.jl src/structural/dsge source
[^manual-projection]: Spectral Projection Solvers manual
[^manual-ddp]: Discrete Dynamic Programming manual
[^manual-pf]: Deterministic Perfect Foresight manual
[^manual-occbin]: Occasionally Binding Constraints manual
[^api-structural]: Structural Macroeconomics API reference
