---
type: Feature
title: "Perturbation, Epstein-Zin Preferences, and ABCD Invertibility"
description: "First- through third-order rational-expectations perturbation solvers, pruned state spaces, recursive Epstein-Zin risky steady states and asset-pricing moments, determinacy sweeps, and ABCD state-space invertibility diagnostics."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/302b4ed1/src/structural/dsge
tags: [perturbation, dsge, gensys, klein, epstein-zin, pruning, abcd, invertibility]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-26T13:49:13Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-26T14:00:05Z" }
sources:
  - id: src-dsge
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/302b4ed1/src/structural/dsge
    title: "MacroEconometricModels.jl src/structural/dsge source"
  - id: src-abcd
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/302b4ed1/src/structural/abcd
    title: "MacroEconometricModels.jl src/structural/abcd source"
  - id: manual-pert1
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/first_order_perturbation.md
    title: "First-Order Linear Perturbation manual"
  - id: manual-pert-hi
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/higher_order_perturbation.md
    title: "Higher-Order Pruned Perturbation manual"
  - id: manual-ez
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/epstein_zin_perturbation.md
    title: "Recursive Preference Perturbation manual"
  - id: manual-abcd
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/abcd_invertibility.md
    title: "State-Space Invertibility Diagnostics manual"
---

Local rational-expectations perturbation expands the equilibrium residual system of a compiled `Economy` from the [structural equilibrium DSL](dsl-compiler.md) around its deterministic steady state using single-pass and nested `ForwardDiff` automatic differentiation over zero-`eval` `TapeKernel` bytecode.[^manual-pert1][^manual-pert-hi] At first order (`order=1`), `linearize` builds the canonical Sims system (`LinearDSGE`), solved identically to machine precision by `:gensys`, `:blanchard_kahn`, or `:klein` (with automatic sparse Newton-GMRES routing on large dynamic pencils) into `DSGESolution`, while `determinacy_region` sweeps 1D or 2D parameter grids in parallel (`DeterminacyMap`).[^src-dsge][^manual-pert1] Across `:gensys`, `:blanchard_kahn`, and `:klein`, `solve` warns on indeterminate or non-existent equilibria unless `allow_indeterminate=true` or `silent=true` and throws `DSGESolveError` when `check_determinacy=true` or `strict=true`; post-solve `irf`, `fevd`, and `simulate` on `DSGESolution` require `is_determined(sol)` by default and throw `DSGESolveError` unless `allow_indeterminate=true`.[^src-dsge] Because `impact`, `hx`, and `gx` already incorporate declared shock standard deviations $\sigma$, pre-drawn `shock_draws` passed to `simulate` are interpreted in unit-variance (`1σ`, `N(0, 1)`) units.[^src-dsge][^manual-pert1][^manual-pert-hi] When any variable uses `scale=:log`, `DSGESolution`, `PerturbationSolution`, and `ProjectionSolution` display dual `Level` and `Solver Coord` steady-state columns alongside `Scale`.[^src-dsge]

At second and third order (`order=2` or `3`), `perturbation_solver` solves Kronecker-Sylvester tensor systems via complex generalized Schur back-substitution (`PerturbationSolution`) and constructs the globally stable Kim-Kim-Schaumburg-Sims / Andreasen-Fernández-Villaverde-Rubio-Ramírez pruned recursion (`pruned_state_space`).[^src-dsge][^manual-pert-hi] For macro-finance models with recursive `EpsteinZin` preferences, overflow-free `expm1_div` log-normalized certainty equivalents support high risk aversion ($\gamma \in [40, 100]$), `stochastic_steady_state` computes the zero-shock risky steady state (`from=:stochastic_ss` in `irf`), and `asset_pricing_moments` evaluates equity premia, Sharpe ratios, and zero-coupon yield and term-premium curves.[^src-dsge][^manual-ez]

Bridging structural equilibria to [empirical SVAR identification](../multivariate/svar-economic.md) and [non-fundamental SVARMA](../multivariate/svarma.md), `to_abcd` maps solved linear, perturbation, or heterogeneous-agent models into Fernández-Villaverde-Rubio-Ramírez-Sargent-Watson `ABCDSystem` form.[^src-abcd][^manual-abcd] `check_invertibility` tests the Poor Man's Invertibility Condition and Komunjer-Ng Rosenbrock transmission zeros, `innovations_representation` solves the steady-state filtering Riccati equation, `shock_recoverability` quantifies Sims two-sided $R_j^2(\ell)$ fundamentalness, `compare_dsge_svar_irf` performs Ravenna's three-way distortion audit against `population_var`, and `search_invertible_observables` ranks candidate observable subsets.[^src-abcd][^manual-abcd] Note that higher-order unpruned polynomial policies admit extraneous explosive fixed points; always simulate and compute generalized IRFs or moments through the default pruned state-space pathway.[^manual-pert-hi]

# Functions and types

## Equilibrium and structural solution containers

| Symbol | Signature / Definition | Role |
|---|---|---|
| [LinearDSGE](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/types.jl) | `LinearDSGE{T<:AbstractFloat}(Gamma0, Gamma1, C, Psi, Pi, spec)` | Linearized rational-expectations system in canonical Sims form $\Gamma_0 \hat{y}_t = \Gamma_1 \hat{y}_{t-1} + C + \Psi \varepsilon_t + \Pi \eta_t$. |
| [DSGESolution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/types.jl) | `DSGESolution{T<:AbstractFloat}` | First-order rational-expectations solution $\hat{y}_t = C_{\text{sol}} + G_1 \hat{y}_{t-1} + \text{impact}\,\varepsilon_t$ with `eu`, `eigenvalues`, and Lyapunov covariance `Sigma`. |
| [PerturbationSolution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/types.jl) | `PerturbationSolution{T<:AbstractFloat}` | First-, second-, or third-order perturbation policy tensors (`gx`, `hx`, `gxx`, `hxx`, `gσσ`, `hσσ`, `gxxx`, `hxxx`, `gσσx`, `hσσx`, `gσσσ`, `hσσσ`). |
| [PrunedStateSpace](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/pruned_state_space.jl) | `PrunedStateSpace{T<:AbstractFloat}` | Split state/shock pruned policy recursion container driving `simulate`, generalized `irf`, `fevd`, and closed-form moments. |
| [ProjectionSolution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/types.jl) | `ProjectionSolution{T<:AbstractFloat}` | Global Chebyshev tensor or Smolyak policy/value approximation container with `state_timing::Symbol` (`:pre_shock` for `:projection`/`:pfi`, `:post_shock` Bellman state for `:vfi`) returned by [global projection and dynamic programming solvers](global-occbin.md). |
| [PerfectForesightPath](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/types.jl) | `PerfectForesightPath{T<:AbstractFloat}` | Deterministic nonlinear transition path container storing level `path`, steady-state `deviations`, `converged`, and `iterations`. |
| [OccBinConstraint](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/types.jl) | `OccBinConstraint{T<:AbstractFloat}` | Single occasionally binding inequality and binding-regime equation specification for `occbin_solve`. |
| [OccBinRegime](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/types.jl) | `OccBinRegime{T<:AbstractFloat}` | Linearized structural Jacobian matrices `(A, B, C, D)` for a slack or binding OccBin regime. |
| [OccBinSolution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/types.jl) | `OccBinSolution{T<:AbstractFloat}` | Piecewise-linear OccBin trajectory storing `linear_path`, `piecewise_path`, `regime_history`, and `converged`. |
| [OccBinIRF](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/types.jl) | `OccBinIRF{T<:AbstractFloat} <: AbstractImpulseResponse` | Linear versus piecewise-linear impulse-response comparison container under occasionally binding constraints. |
| [DSGEEstimation](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/types.jl) | `DSGEEstimation{T<:AbstractFloat} <: AbstractDSGEModel` | Frequentist minimum-distance / GMM structural parameter estimation container with `theta`, `vcov`, Hansen `J_stat`, and solved equilibrium. |
| [StochasticSteadyState](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/epstein_zin.jl) | `StochasticSteadyState{T<:AbstractFloat}` | Zero-shock risky steady state of a higher-order `PerturbationSolution` storing levels, deterministic steady state, and precautionary deviations. |
| [AssetPricingMoments](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/epstein_zin.jl) | `AssetPricingMoments{T<:AbstractFloat}` | Annualized risk-free rate, equity premium, Sharpe ratio, SDF volatility, and nominal/real zero-coupon yield and term-premium curves. |

## Perturbation solvers, determinacy, and Epstein-Zin diagnostics

| Symbol | Signature / Definition | Role |
|---|---|---|
| [solve](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/gensys.jl) | `solve(econ::Economy; method=:auto, order=1, ss=nothing, allow_indeterminate=false, check_determinacy=false, strict=false, silent=false, kwargs...)` / `solve(econ::Economy, solver::AbstractSolver; ss=nothing, kwargs...)` | Unified equilibrium dispatcher routing `Economy` to `Perturbation`, `Projection`, `PFI`, `VFI`, `HowardVFI`, `SSJ`, `Reiter`, `KrusellSmith`, `RationalInattention`, `StickyInfo`, or `DispersedInfo`, with linear determinacy controls on `:gensys`, `:blanchard_kahn`, and `:klein`. |
| [gensys](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/gensys.jl) | `gensys(Gamma0, Gamma1, C, Psi, Pi; div=1.0+1e-8, cluster_tol=1e-6, rank_rtol=1e-8)` / `gensys(ld::LinearDSGE; kwargs...)` | Solve linear rational-expectations systems via Sims (2002) generalized Schur (QZ) decomposition and SVD existence/uniqueness checks. |
| [blanchard_kahn](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/blanchard_kahn.jl) | `blanchard_kahn(ld::LinearDSGE, econ::Economy; ss=nothing, div=1.0+1e-8, cluster_tol=1e-6, rank_rtol=1e-8, sparse=:auto) -> DSGESolution` | Solve `LinearDSGE` via Blanchard-Kahn (1980) eigenvalue counting and companion-QZ decoupling. |
| [klein](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/klein.jl) | `klein(ld::LinearDSGE, econ::Economy; ss=nothing, div=1.0+1e-8, cluster_tol=1e-6, rank_rtol=1e-8, sparse=:auto) -> DSGESolution` | Solve `LinearDSGE` via Klein (2000) generalized Schur decoupling with automatic sparse Newton-GMRES routing on large pencils. |
| [perturbation_solver](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/perturbation.jl) | `perturbation_solver(econ::Economy; order=2, method=:gensys, sylvester_method=:auto, gmres_tol=..., gmres_max_outer=20) -> PerturbationSolution` | Compute order-1, order-2, or order-3 perturbation approximations via exact `ForwardDiff` tensors and Kronecker-Sylvester solvers. |
| [pruned_state_space](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/pruned_state_space.jl) | `pruned_state_space(sol::PerturbationSolution) -> PrunedStateSpace` | Assemble the canonical order-1/2/3 pruned state-space recursion from `sol`. |
| [solve_lyapunov](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/analytical.jl) | `solve_lyapunov(G1::AbstractMatrix, impact::AbstractMatrix) -> Matrix` | Solve the discrete Lyapunov covariance equation $\Sigma = G_1 \Sigma G_1' + \text{impact}\cdot\text{impact}'$ via doubling with Bartels-Stewart fallback. |
| [is_determined](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/types.jl) | `is_determined(sol) -> Bool` | Return `true` when `sol.eu == [1, 1]` certifies existence and uniqueness of a bounded rational-expectations equilibrium. |
| [is_stable](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/types.jl) | `is_stable(sol) -> Bool` | Return `true` when all state-transition eigenvalues of `DSGESolution`/`PerturbationSolution` lie strictly inside the unit circle (or `sol.converged` on `ProjectionSolution`). |
| [DETERMINACY_CODES](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/determinacy.jl) | `const DETERMINACY_CODES = (determinate=1, indeterminate=0, no_solution=-1, failed=-2)` | Ordered integer verdict codes stored in `DeterminacyMap.verdict`. |
| [DeterminacyMap](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/determinacy.jl) | `DeterminacyMap{T<:AbstractFloat}` | 1D or 2D parameter-grid sweep result storing `params`, `axes`, integer `verdict` grid, and `[existence, uniqueness]` `eu` array. |
| [determinacy_region](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/determinacy.jl) | `determinacy_region(econ::Economy, theta_base=nothing; ss=nothing, params, grids, div=1.0+1e-8, rank_rtol=1e-8, method=:gensys, threaded=true, parallel=:threads, workers=nothing) -> DeterminacyMap` | Map Blanchard-Kahn / Sims determinacy verdicts over one or two structural parameters. |
| [determinacy_boundary](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/determinacy.jl) | `determinacy_boundary(m::DeterminacyMap) -> Vector` | Extract bracketing midpoint thresholds where determinacy verdicts change along a 1D `DeterminacyMap`. |
| [determinacy_label](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/determinacy.jl) | `determinacy_label(code::Integer) -> String` | Convert a `DETERMINACY_CODES` integer (`1`, `0`, `-1`, `-2`) into its human-readable label. |
| [stochastic_steady_state](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/epstein_zin.jl) | `stochastic_steady_state(sol; method=:pruned, tol=1e-10, max_iter=200)` / `stochastic_steady_state(econ::Economy; order=3, ss=nothing, method=:pruned, tol=1e-10, max_iter=200) -> StochasticSteadyState` | Compute the risky steady-state fixed point where realized shocks are zero but future volatility remains priced. |
| [asset_pricing_moments](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/epstein_zin.jl) | `asset_pricing_moments(sol; sdf=nothing, risk_free=nothing, equity_return=nothing, inflation=nothing, leverage=1.0, maturities=1:40, annualization=4, n_gh=5, ...) -> AssetPricingMoments` | Compute macro-finance return moments, Hansen-Jagannathan bounds, and term-structure curves from a perturbation solution. |

## ABCD state-space representation and invertibility diagnostics

| Symbol | Signature / Definition | Role |
|---|---|---|
| [ABCDSystem](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd.jl) | `ABCDSystem{T<:AbstractFloat}` | Canonical state-space system $x_{t+1} = c + A x_t + B w_{t+1}$, $y_{t+1} = d + C x_t + D w_{t+1}$ with unit-variance shocks $w_t$. |
| [InvertibilityResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd.jl) | `InvertibilityResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Result of Poor Man's Invertibility ($M = A - B D^{-1} C$) and Rosenbrock transmission-zero diagnostics. |
| [InnovationsRepresentation](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd_riccati.jl) | `InnovationsRepresentation{T<:AbstractFloat}` | Minimum-phase Wold steady-state Kalman innovations representation $(A, K, C, \Sigma_u)$ solved via filtering DARE. |
| [ShockRecoverabilityResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd_var.jl) | `ShockRecoverabilityResult{T<:AbstractFloat}` | Sims (2012) contemporaneous and $\ell$-lead Kalman-smoother shock recoverability matrix $R_j^2(\ell) \in [0, 1]$. |
| [DSGEVARIRFAudit](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd_var.jl) | `DSGEVARIRFAudit{T<:AbstractFloat} <: AbstractAnalysisResult` | Ravenna (2007) three-way decomposition of DSGE versus population `SVAR(p)` IRF distortions into non-invertibility, truncation, and rotation wedges. |
| [ObservableSearchResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd_search.jl) | `ObservableSearchResult{T<:AbstractFloat}` | `Tables.jl`-compatible ranked table of candidate `k`-observable subsets sorted by invertibility and minimum shock recoverability. |
| [to_abcd](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd.jl) | `to_abcd(sol, observables=Symbol[]; measurement_error=nothing, reduction=:predetermined, tol=1e-10) -> ABCDSystem` | Extract a predetermined, minimal Kalman-controllable/observable, or unreduced (`reduction=:none`) `ABCDSystem` from `DSGESolution`, `PerturbationSolution`, `HADSGESolution`, `SSJEconomySolution`, `StickyInfoSolution`, `StateSpaceModel`, or `Economy`. |
| [nstates](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd.jl) | `nstates(sys::ABCDSystem) -> Int` | Return the number of latent state variables `size(sys.A, 1)` (also defined on DSGE/perturbation solutions). |
| [nobservables](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd.jl) | `nobservables(sys::ABCDSystem) -> Int` | Return the number of observable series `size(sys.C, 1)` in `sys`. |
| [nshocks](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd.jl) | `nshocks(sys::ABCDSystem) -> Int` | Return the number of structural/measurement innovations `size(sys.B, 2)` in `sys`. |
| [analytical_moments](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd.jl) | `analytical_moments(sys::ABCDSystem; lags=1, format=:vector)` / `analytical_moments(sol::PerturbationSolution; lags=1, format=:covariance, observable_indices=nothing)` | Compute closed-form unconditional autocovariance moments of an `ABCDSystem`, `DSGESolution` (`observable_indices=nothing`, no `format` keyword), or pruned `PerturbationSolution`. |
| [check_invertibility](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd.jl) | `check_invertibility(abcd_or_sol, observables=Symbol[]; tol=1e-8, max_var_lags=50, ...) -> InvertibilityResult` | Test fundamentalness via spectral radius $\rho(A - B D^{-1} C) < 1$ (square) or finite Rosenbrock transmission zeros (rectangular). |
| [is_invertible](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd.jl) | `is_invertible(abcd_or_sol, observables=Symbol[]; tol=1e-8) -> Bool` | Boolean predicate returning `true` when structural shocks are recoverable from current and lagged observables. |
| [innovations_representation](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd_riccati.jl) | `innovations_representation(abcd_or_sol, observables=Symbol[]; rcond_tol=1e-12) -> InnovationsRepresentation` | Map a possibly non-fundamental `ABCDSystem` to its unique minimum-phase Wold innovations state space. |
| [shock_recoverability](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd_var.jl) | `shock_recoverability(sys_or_sol; max_lead=12, observables=nothing, rcond_tol=1e-12) -> ShockRecoverabilityResult` | Compute shock-by-shock $R_j^2(\ell)$ recoverability across leads `0:max_lead`. |
| [population_var](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd_var.jl) | `population_var(sys_or_sol, p::Int; observables=nothing, n_obs_effective=1000, unit_root_damping=1e-5) -> VARModel` | Project a solved structural model's analytical autocovariances onto an exact population `VAR(p)` via block-Toeplitz Yule-Walker equations. |
| [compare_dsge_svar_irf](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd_var.jl) | `compare_dsge_svar_irf(sys_or_sol, p::Int=4, horizon::Int=20; identification=:best_rotation, ...) -> DSGEVARIRFAudit` | Decompose discrepancy between true DSGE IRFs and population `SVAR(p)` IRFs into fundamentalness, finite-lag truncation, and rotation wedges. |
| [search_invertible_observables](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/abcd_search.jl) | `search_invertible_observables(sol, k=nshocks(sol); candidates=..., must_include=Symbol[], target_shocks=..., max_combinations=2000) -> ObservableSearchResult` | Enumerate and rank `k`-observable subsets by invertibility and contemporaneous shock recoverability. |

# Examples

```julia
using MacroEconometricModels

ez_rbc = Presets.caldara_ez_rbc(; gamma=40.0, psi=1.5)
sol3 = solve(ez_rbc, Perturbation(; order=3))
sss  = stochastic_steady_state(sol3)
report(sss)
report(irf(sol3, 12; from=:stochastic_ss))

sw = Presets.smets_wouters_2007()
sol_sw = solve(sw; method=:gensys)
abcd = to_abcd(sol_sw, [:dy, :pinfobs, :robs]; reduction=:minimal)
report(check_invertibility(abcd))
report(shock_recoverability(abcd; max_lead=8))
```

# See also

* [Structural Equilibrium DSL, IR Compiler, and Presets](dsl-compiler.md) - `@model`, `EpsteinZin`, `Perturbation`, `linearize`, `steady_state_sensitivity`, and `Presets`.
* [Global Projection, Dynamic Programming, Perfect Foresight, and OccBin](global-occbin.md) - Global nonlinear solvers producing `ProjectionSolution`, `PerfectForesightPath`, `OccBinSolution`, and `OccBinIRF`.
* [Orthogonal Structural Estimation, Filtering, and Identification](estimation.md) - State-space Kalman, quadratic/cubic Gaussian-closure, particle-filter, and DSGE-VAR($\lambda$) estimation.
* [Economic SVAR Identification](../multivariate/svar-economic.md) - Empirical SVAR identification whose fundamentalness and truncation assumptions are audited by `check_invertibility` and `compare_dsge_svar_irf`.
* [Non-Fundamental SVARMA Models](../multivariate/svarma.md) - Non-fundamental moving-average estimation when `is_invertible` rejects VAR fundamentalness.

[^src-dsge]: MacroEconometricModels.jl src/structural/dsge source
[^src-abcd]: MacroEconometricModels.jl src/structural/abcd source
[^manual-pert1]: First-Order Linear Perturbation manual
[^manual-pert-hi]: Higher-Order Pruned Perturbation manual
[^manual-ez]: Recursive Preference Perturbation manual
[^manual-abcd]: State-Space Invertibility Diagnostics manual
