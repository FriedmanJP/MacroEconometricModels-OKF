---
type: Feature
title: "Continuous-Time HJB-KFE Heterogeneous-Agent Economies"
description: "Implicit upwind finite-difference Hamilton-Jacobi-Bellman and Kolmogorov-Forward solvers for one-asset continuous-time Aiyagari and two-asset liquid-illiquid Kaplan-Moll-Violante economies."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/302b4ed1/src/structural/ct
tags: [continuous-time, hjb, kfe, aiyagari, two-asset-hank, upwind-finite-difference]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-26T13:59:59Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:27:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-26T13:59:59Z" }
sources:
  - id: src-ct
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/302b4ed1/src/structural/ct
    title: "MacroEconometricModels.jl src/structural/ct source"
  - id: manual-ct-ha
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/continuous_time_ha.md
    title: "Continuous-Time HJB-KFE Economies manual"
  - id: api-structural
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/api/structural.md
    title: "Structural Macroeconomics API reference"
---

Continuous-time differential formulations cast incomplete-markets heterogeneous-agent economies as coupled Hamilton-Jacobi-Bellman (HJB) and Kolmogorov-Forward (KFE) partial differential equations.[^manual-ct-ha] Discretizing asset drifts with implicit upwind finite differences (forward differences where drift is positive and backward differences where drift is negative) alongside finite-state Poisson labor-productivity jumps produces a sparse M-matrix infinitesimal generator $A$ whose exact transpose $A^\top g = 0$ governs the stationary wealth density and enforces borrowing-constraint boundary conditions exactly.[^src-ct][^manual-ct-ha]

Through the [structural equilibrium DSL](dsl-compiler.md), `@agent` blocks declared with `@time continuous` and `@drift` lower directly into `ContinuousTimeAgentBlock` wrappers around one-asset Achdou-Han-Lasry-Lions-Moll (`CTAiyagari`) and two-asset liquid-illiquid Kaplan-Moll-Violante (`CTTwoAsset`) PDE solvers (`Presets.continuous_aiyagari` and `Presets.kmv_two_asset` provide pre-packaged equivalents).[^manual-ct-ha][^api-structural] One-asset `CTAiyagari` (via `a_grid=...`) and `@time continuous` `@agent` blocks support arbitrary strictly increasing non-uniform wealth grids (`GeometricGrid`, `PowerGrid`, `DoubleExpGrid`), applying finite-volume upwind spacing and trapezoidal dual cell weights $w_i$ ($w_1 = (a_2 - a_1)/2$, $w_i = (a_{i+1} - a_{i-1})/2$, $w_I = (a_I - a_{I-1})/2$ on non-uniform grids, and constant `fill(da, I)` on uniform grids to preserve $\sum g\,\Delta a = 1$) to solve the probability-mass adjoint KFE $A^\top m = 0$ with density $g_{i,j} = m_{i,j} / w_i$, preserving exact mass conservation and Walras's law $C + \delta K = Y$.[^src-ct][^manual-ct-ha] Composed into an `Economy`, continuous-time blocks participate directly in `steady_state`, nonlinear deterministic `transition` paths, and `solve(..., SSJ())` [sequence-space general equilibrium](heterogeneous-agents.md) via `block_jacobian`, while `report` and `plot_result` render stationary policy schedules, wealth densities, and transition trajectories.[^manual-ct-ha]

In two-asset liquid-illiquid specifications, quadratic portfolio adjustment costs cap maximum withdrawals at a constant rate and can cause illiquid wealth to diverge above `a_star = 1 / (chi * r_a)`.[^src-ct][^manual-ct-ha] Always verify boundedness of the illiquid distribution with `ct_two_asset_stationarity` and inspect `ceiling_mass` and `hand_to_mouth` (poor versus wealthy hand-to-mouth shares) before running `ct_two_asset_ge` or `ct_two_asset_mit`, switching to `cost=:kinked` when a genuine portfolio inaction band and stationary upper tail are required.[^src-ct][^manual-ct-ha]

# Functions and types

## Model containers and equilibrium results

| Symbol | Signature / Definition | Role |
|---|---|---|
| [CTAiyagari](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/continuous_aiyagari.jl) | `CTAiyagari(; alpha=0.36, rho=0.05, sigma=2.0, delta=0.05, Z=1.0, z=[0.1, 0.2], lambda=[0.5, 0.5], a_min=0.0, a_max=30.0, I=500, a_grid=nothing)` | One-asset continuous-time Aiyagari model specification, Poisson income process, and `I`-node wealth grid (optional strictly increasing non-uniform `a_grid` overrides `a_min`, `a_max`, and `I`). |
| [CTPoissonIncome](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/continuous_aiyagari.jl) | `CTPoissonIncome{T<:AbstractFloat}(z, lambda, Q)` | Finite-state continuous-time Markov (Poisson) productivity process with state levels `z`, exit intensities `lambda`, and generator `Q`. |
| [CTSteadyState](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/continuous_aiyagari.jl) | `CTSteadyState{T<:AbstractFloat} <: AbstractSteadyState` | Stationary equilibrium of `CTAiyagari` storing `(r, w, K, L)`, wealth grid `a`, density `g`, value/consumption/saving arrays `(v, c, s)`, sparse generator `A`, and `converged`. |
| [CTTransition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/continuous_aiyagari.jl) | `CTTransition{T<:AbstractFloat}` | Deterministic continuous-time Aiyagari MIT-shock transition path over time grid `t` storing `(Z, K, r, w, C, converged, iterations)`. |
| [CTTwoAsset](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/two_asset.jl) | `CTTwoAsset(; sigma=2.0, rho=0.06, r_a=0.05, r_b=0.02, chi=2.0, w=1.0, z=[0.8, 1.2], lambda=[0.5, 0.5], b_max=20.0, a_max=20.0, Ib=40, Ia=40, cost=:quadratic, chi0=0.04383, chi1=0.48236, chi2=0.40176, a_kink=0.0219, dmax=0.0, a_power=1.0, b_power=1.0, tau=0.0, alpha=0.36, delta=0.05, Z=1.0, B_supply=1.0)` | Two-asset liquid-illiquid continuous-time household and production specification supporting `:quadratic` and `:kinked` KMV portfolio adjustment costs. |
| [CTTwoAssetSolution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/two_asset.jl) | `CTTwoAssetSolution{T<:AbstractFloat}` | Partial-equilibrium two-asset household solution storing 3D `(b, a, z)` arrays `(V, c, d, sb, sa, g)`, aggregates `(B, A)`, generator, and `kfe_residual`. |
| [CTTwoAssetGE](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/two_asset.jl) | `CTTwoAssetGE{T<:AbstractFloat}` | Stationary general equilibrium of `CTTwoAsset` clearing both illiquid capital (`A = K`) and liquid government bonds (`B = B_supply`). |
| [CTTwoAssetTransition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/two_asset.jl) | `CTTwoAssetTransition{T<:AbstractFloat}` | Deterministic MIT-shock general-equilibrium transition trajectory of a two-asset continuous-time economy. |

## HJB-KFE PDE solvers, transitions, and diagnostics

| Symbol | Signature / Definition | Role |
|---|---|---|
| [ct_hjb](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/continuous_aiyagari.jl) | `ct_hjb(m::CTAiyagari, r, w; max_iter=100, tol=1e-6, Delta=1000.0, v_init=nothing) -> (v, c, s, A, a, converged)` | Solve the one-asset HJB equation at prices `(r, w)` by implicit upwind finite differences and return the sparse generator `A`. |
| [ct_kfe](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/continuous_aiyagari.jl) | `ct_kfe(A::SparseMatrixCSC, I::Int, da_or_w) -> Matrix` | Solve the probability-mass adjoint Kolmogorov-Forward system `A' * m = 0` normalized to `∑ m = 1`, accepting uniform step `da` or a length-`I` dual cell-width vector `w_a`, and return density `g[i, j] = m[i, j] / w_a[i]`. |
| [ct_steady_state](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/continuous_aiyagari.jl) | `ct_steady_state(m::CTAiyagari; r_bounds=(0.0001, m.rho - 1e-4), max_iter=100, tol=1e-6, hjb_max_iter=100, hjb_tol=1e-6, Delta=1000.0) -> CTSteadyState` | Solve one-asset continuous-time general equilibrium by Brent root-finding on `r` until household asset supply equals firm capital demand. |
| [ct_mit_shock](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/continuous_aiyagari.jl) | `ct_mit_shock(m::CTAiyagari, ss0::CTSteadyState, Z_path; dt=0.25, max_iter=300, tol=1e-6, damping=0.3) -> CTTransition` | Compute the nonlinear perfect-foresight transition path of a `CTAiyagari` economy via backward HJB and forward implicit KFE sweeps. |
| [block_jacobian](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/continuous_aiyagari.jl) | `block_jacobian(b::MitBlock{T,_CTAiyagariEval{T}}, T_horizon::Int)` | Assemble `T_horizon × T_horizon` sequence-space Jacobians for continuous-time `CTAiyagari` `MitBlock` instances (generic `AbstractBlock` dispatches accept `kwargs...`). |
| [ct_two_asset_stationarity](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/two_asset.jl) | `ct_two_asset_stationarity(m::CTTwoAsset; margin=0.9, max_ceiling_mass=nothing, solution=nothing)` | Verify whether portfolio adjustment costs admit a bounded stationary illiquid-wealth distribution `(ok, bound, a_star, message, ceiling_mass)`. |
| [ct_two_asset_solve](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/two_asset.jl) | `ct_two_asset_solve(m::CTTwoAsset; max_iter=200, tol=1e-6, Delta=1000.0, check_stationarity=true, V_init=nothing) -> CTTwoAssetSolution` | Solve the two-asset HJB and stationary cell-mass KFE `A' * m = 0` at fixed asset returns and wage. |
| [ct_two_asset_ge](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/two_asset.jl) | `ct_two_asset_ge(m::CTTwoAsset; K_init=nothing, rb_init=nothing, max_iter=60, tol=1e-4, relax_K=0.3, relax_rb=0.02, ...) -> CTTwoAssetGE` | Close the two-asset continuous-time economy in general equilibrium across illiquid capital `K` and liquid bond rate `r_b`. |
| [ct_two_asset_mit](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/two_asset.jl) | `ct_two_asset_mit(m::CTTwoAsset, ge0::CTTwoAssetGE, Z_path; dt=0.25, max_iter=200, tol=1e-5, relax_K=0.3, relax_rb=0.02, verbose=false) -> CTTwoAssetTransition` | Compute the deterministic MIT-shock transition path of a two-asset continuous-time economy from `ge0`. |
| [hand_to_mouth](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/two_asset.jl) | `hand_to_mouth(s::CTTwoAssetSolution; b_threshold=nothing, a_threshold=nothing)` | Decompose low-liquid-wealth households into `(poor, wealthy, total, b_threshold, a_threshold)` hand-to-mouth shares. |
| [ceiling_mass](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ct/two_asset.jl) | `ceiling_mass(s::CTTwoAssetSolution) -> (liquid, illiquid)` | Measure probability mass sitting on the upper boundary nodes of the liquid and illiquid asset grids. |

# Examples

```julia
using MacroEconometricModels

ct_hh = @agent CT1Household begin
    @time continuous infinite
    @inputs r, w
    @outputs A, C
    @parameters begin
        rho = 0.05
        sigma = 2.0
    end
    @states begin
        @state a ∈ [0.0, 30.0] grid=UniformGrid(100)
    end
    @shocks z ~ PoissonJump([0.1, 0.2], [0.5, 0.5])
    @controls c
    @objective discount=rho flow=(c^(1.0 - sigma) / (1.0 - sigma))
    @drift begin
        ∂(a) = w * z + r * a - c
    end
    @aggregate begin
        A := ∫(a)
        C := ∫(c)
    end
end

econ_ct = Economy(
    Presets.cobb_douglas_firm_block(; alpha=0.36, delta=0.05, L=0.15),
    ct_hh,
    Presets.asset_market_block();
    name=:ct_aiyagari,
    unknowns=[:K], targets=[:asset_mkt], ge_shocks=[:Z],
    exogenous=(Z=1.0,), shock_rho=0.9, shock_sigma=0.01,
)
ss_ct = steady_state(econ_ct; tol=1e-8, max_iter=80)
sol_ct = solve(econ_ct, SSJ(; T_horizon=24, n_reduced=6); ss=ss_ct)
report(irf(sol_ct, 12))
```

# See also

* [Structural Equilibrium DSL, IR Compiler, and Presets](dsl-compiler.md) - `@agent` continuous-time `@drift` grammar, `PoissonJump`, `UpwindHJB`, and `Presets.continuous_aiyagari` / `Presets.kmv_two_asset`.
* [Heterogeneous-Agent, Labor-Search, and Sovereign-Default Economies](heterogeneous-agents.md) - Discrete-time one- and two-asset HANK, `MitBlock`, and sequence-space general-equilibrium Jacobians.
* [Perpetual-Youth and Finite-Cohort Life-Cycle OLG Models](olg.md) - Finite-horizon and life-cycle overlapping-generations economies sharing `MitBlock` and `SSJ` integration.
* [Sequence-Space Policy Counterfactuals, OPP, and Model Averaging](counterfactuals.md) - Policy counterfactuals built on heterogeneous-agent sequence-space causal menus.

[^src-ct]: MacroEconometricModels.jl src/structural/ct source
[^manual-ct-ha]: Continuous-Time HJB-KFE Economies manual
[^api-structural]: Structural Macroeconomics API reference
