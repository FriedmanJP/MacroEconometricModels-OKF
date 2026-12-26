---
type: Feature
title: "Rational Inattention, Sticky Information, and Dispersed Information"
description: "Information-structure primitives, Sims-Luo-Miao-Wu-Young LQG Kalman rational inattention, dynamic and multi-block equilibrium attention, Meyer-Gohde sticky-information MA(∞) solvers, and dispersed-information higher-order beliefs."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/302b4ed1/src/structural/ri
tags: [rational-inattention, shannon-entropy, sticky-information, dispersed-information, cognitive-discounting, coibion-gorodnichenko]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:15:00Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
sources:
  - id: src-ri
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/302b4ed1/src/structural/ri
    title: "MacroEconometricModels.jl src/structural/ri source"
  - id: src-info
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl
    title: "MacroEconometricModels.jl src/core/information.jl source"
  - id: src-sticky
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/sticky_info.jl
    title: "MacroEconometricModels.jl src/structural/dsge/sticky_info.jl source"
  - id: manual-lqg-ri
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/lqg_rational_inattention.md
    title: "Linear-Quadratic-Gaussian Attention manual"
  - id: manual-dyn-ri
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/dynamic_attention.md
    title: "Dynamic Rational Inattention manual"
  - id: manual-ge-ri
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/equilibrium_attention.md
    title: "General-Equilibrium Attention manual"
  - id: manual-sticky
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/sticky_information.md
    title: "Sticky-Information Dynamics manual"
  - id: manual-dispersed
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/dispersed_information.md
    title: "Dispersed-Information Equilibrium manual"
---

Limited-information macroeconomics replaces full-information rational expectations (`FullInformation`) with endogenous signal processing (`Shannon`), infrequent expectation updating (`StickyInformation`), behavioral horizon damping (`CognitiveDiscounting`), or exogenous private signals (`NoisyChannel`).[^src-info][^manual-lqg-ri] `MacroEconometricModels.jl` shares pure-data `AbstractInformationStructure` primitives across discrete-choice [rational-inattention logit](../regression/discrete-choice.md), sequence-space Jacobian dampening (`apply_information`, `with_information`), and equilibrium structural models declared with `@information` and channel-indexed `𝔼[expr | :channel]` expectations in the [structural equilibrium DSL](dsl-compiler.md).[^src-info][^manual-lqg-ri]

In linear-quadratic-Gaussian (LQG) decision problems (`RationalInattentionProblem` or `@optimize` with `@information Shannon(...)`), `solve_ri_kalman` computes steady-state water-filling attention allocation and optimal Kalman gains with Miao-Wu-Young control-feedback Riccati separation (`SimsKalmanSolution`), `solve_ri_transition` tracks dynamic Afrouzi-Yang transition paths from arbitrary prior uncertainty (`DynamicRISolution`), and `solve_mw_attention` / `solve_ge_ri` solve Maćkowiak-Wiederholt multi-block shared-capacity and general-equilibrium attention fixed points (`MultiBlockRISolution`, `GERISolution`).[^src-ri][^manual-dyn-ri][^manual-ge-ri] For non-Shannon expectation frictions, `solve_sticky_info` (`StickyInfo`) implements Meyer-Gohde (2010) exact infinite-horizon moving-average recursions (`StickyInfoSolution`) with exact `autocovariance` and frequency-domain `whittle_loglikelihood`, while `solve_dispersed_info` (`DispersedInfo`) solves Woodford-Lorenzoni-Nimark higher-order-belief equilibria (`DispersedInfoSolution`).[^src-sticky][^manual-sticky][^manual-dispersed]

Solved limited-information models integrate directly with `to_state_space`, `to_abcd`, `irf`, `fevd`, `simulate`, `report`, `plot_result` (for LQG, dynamic, and multi-block RI solutions and diagnostics, or via `irf`/`fevd`), and [orthogonal structural estimation](estimation.md), while `test_coibion_gorodnichenko` tests empirical survey forecast errors against forecast revisions using Newey-West HAC inference (`CGTestResult`).[^src-ri][^manual-lqg-ri] Note that `Shannon` accepts either `capacity` ($\kappa \ge 0$) or marginal shadow `cost` ($\omega \ge 0$)—never both simultaneously—and converts bits and nats via $1\text{ bit} = \ln 2\text{ nats}$ (`information_capacity_bits`, `information_capacity_nats`, `information_cost_per_bit`, `information_cost_per_nat`).[^src-info]

# Functions and types

## Information-structure primitives and operators

| Symbol | Signature / Definition | Role |
|---|---|---|
| [AbstractInformationStructure](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl) | `abstract type AbstractInformationStructure end` | Open abstract supertype for all agent expectation and signal-processing structures. |
| [AbstractInformationCost](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl) | `abstract type AbstractInformationCost end` | Open abstract supertype for divergence or mutual-information cost functionals in rational inattention. |
| [ShannonEntropy](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl) | `struct ShannonEntropy <: AbstractInformationCost end` | Shannon mutual-information cost functional $I(X; S)$ used by default in `Shannon`. |
| [FullInformation](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl) | `struct FullInformation <: AbstractInformationStructure end` | Full-information rational expectations (FIRE) benchmark acting as the identity operator under `apply_information`. |
| [Shannon](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl) | `Shannon(; capacity=nothing, cost=nothing, units=:bits, noise=:common, cost_fn=ShannonEntropy(), rho_news=0.8)` | Rational-inattention channel parameterized by capacity $\kappa \ge 0$ or marginal cost $\omega \ge 0$ in `:bits` or `:nats`. |
| [StickyInformation](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl) | `StickyInformation(lambda; noise=:idiosyncratic)` / `StickyInformation(; lambda=0.25, noise=:idiosyncratic)` | Mankiw-Reis (2002) infrequent-updating structure with per-period updating probability $\lambda \in [0, 1]$. |
| [CognitiveDiscounting](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl) | `CognitiveDiscounting(m; noise=:common)` / `CognitiveDiscounting(; m=0.85, noise=:common)` | Gabaix (2020) behavioral cognitive-discounting structure with horizon attention factor $m \in [0, 1]$. |
| [NoisyChannel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl) | `NoisyChannel(H, Sigma_v; noise=:idiosyncratic)` / `NoisyChannel(; precision=1.0, noise=:idiosyncratic)` | Exogenous linear-Gaussian signal channel $s_t = H x_t + v_t$ with noise covariance $\Sigma_v$. |
| [information_capacity_bits](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl) | `information_capacity_bits(s::Shannon) -> Union{Nothing,AbstractFloat}` | Return mutual-information capacity converted to bits ($\kappa_{\text{nat}} / \ln 2$), or `nothing` in cost mode. |
| [information_capacity_nats](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl) | `information_capacity_nats(s::Shannon) -> Union{Nothing,AbstractFloat}` | Return mutual-information capacity converted to nats ($\kappa_{\text{bit}} \ln 2$), or `nothing` in cost mode. |
| [information_cost_per_bit](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl) | `information_cost_per_bit(s::Shannon) -> Union{Nothing,AbstractFloat}` | Return marginal information cost per bit ($\omega_{\text{nat}} \ln 2$), or `nothing` in capacity mode. |
| [information_cost_per_nat](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl) | `information_cost_per_nat(s::Shannon) -> Union{Nothing,AbstractFloat}` | Return marginal information cost per nat ($\omega_{\text{bit}} / \ln 2$), or `nothing` in capacity mode. |
| [information_noise](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl) | `information_noise(s::AbstractInformationStructure) -> Symbol` | Query the cross-sectional signal-noise correlation mode (`:common` or `:idiosyncratic`) of `s`. |
| [apply_information](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl) | `apply_information(J::AbstractMatrix, info::AbstractInformationStructure) -> Matrix` | Transform a $T \times T$ sequence-space Jacobian `J` under `FullInformation`, `CognitiveDiscounting`, `StickyInformation`, or `Shannon`. |
| [with_information](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/information.jl) | `with_information(blk_or_econ, info_or_pairs...)` | Attach `AbstractInformationStructure` wrappers to an `AbstractBlock`, `AbstractSSJBlock`, or named blocks inside an `Economy`. |
| [Quarterly](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/data/types.jl) | `Quarterly::Frequency` | Quarterly observation frequency enum value used when binding macroeconomic survey and consumption `TimeSeriesData`. |

## LQG, dynamic, and general-equilibrium rational inattention

| Symbol | Signature / Definition | Role |
|---|---|---|
| [RationalInattentionProblem](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/types.jl) | `RationalInattentionProblem(A, B, H; M=nothing, B_u=nothing, Q_x=nothing, N_xu=nothing, R_u=nothing, beta=1.0, capacity=nothing, omega=nothing, channel=nothing, units=nothing)` | Discounted LQG rational-inattention problem (`M` defaults to `I`, `units` to `:bits`/`:nats` from mode) with tracking, general `(Q_x, R_u, N_xu)` overload, and Miao-Wu-Young control feedback (`B_u != nothing`). |
| [SimsKalmanSolution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/types.jl) | `SimsKalmanSolution{T<:AbstractFloat} <: AbstractStructuralSolution` | Steady-state LQG rational-inattention solution storing prior/posterior covariances, signal loadings, Kalman gain, active signal rank, and capacity. |
| [DynamicRISolution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/types.jl) | `DynamicRISolution{T<:AbstractFloat} <: AbstractTransition` | Afrouzi-Yang (2021) dynamic attention transition path storing time-varying covariances, shadow values `Xi_path`, and capacities. |
| [MultiBlockRIProblem](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/types.jl) | `MultiBlockRIProblem(blocks; capacity=nothing, omega=nothing, channel=nothing, units=nothing, strategic_complementarity=0.85, horizon=40, block_names=nothing) <: AbstractStructuralModel` | $K$-block ($K \ge 2$) multi-shock Maćkowiak-Wiederholt attention-allocation problem under a shared `Shannon` capacity or cost. |
| [MultiBlockRISolution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/types.jl) | `MultiBlockRISolution{T<:AbstractFloat} <: AbstractStructuralSolution` | Equilibrium multi-block attention allocation storing per-block capacities, shadow cost `omega`, block `SimsKalmanSolution`s, and IRFs. |
| [MWAttentionResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/types.jl) | `const MWAttentionResult = MultiBlockRISolution` | Convenience alias for `MultiBlockRISolution` exposing `:kappa_agg` and `:kappa_idio` properties for two-block models. |
| [GERISolution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/ge_solver.jl) | `GERISolution{T<:AbstractFloat} <: AbstractStructuralSolution` | General-equilibrium rational-inattention solution coupling forward-looking FIRE equations with endogenous `Shannon` water-filling channels. |
| [solve_ri_kalman](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/lqg_solver.jl) | `solve_ri_kalman(prob::RationalInattentionProblem; method=:water_filling, tol=1e-11, max_iter=2000, warm_state=nothing) -> SimsKalmanSolution` | Solve steady-state LQG rational inattention via `:water_filling` or `:logdet_barrier` iteration. |
| [solve_ri_transition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/dynamic.jl) | `solve_ri_transition(prob_or_econ, Sigma_init; n_periods=100, omega_path=nothing, capacity_path=nothing, tol=1e-10, ...) -> DynamicRISolution` | Compute the deterministic dynamic-attention transition path from initial state uncertainty `Sigma_init`. |
| [solve_mw_attention](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/multiblock.jl) | `solve_mw_attention(agg_block, idio_block; capacity=nothing, omega=nothing, channel=nothing, strategic_complementarity=0.85, horizon=40, tol=1e-8, max_iter=200) -> MultiBlockRISolution` | Solve two-block or $K$-block (vector overload also takes `units=nothing`; scalar or vector `strategic_complementarity`) Maćkowiak-Wiederholt fixed-point attention allocation. |
| [solve_ge_ri](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/ge_solver.jl) | `solve_ge_ri(econ::Economy, solver::RationalInattention=RationalInattention(); ss=nothing) -> GERISolution` | Solve a linear general-equilibrium `Economy` combining FIRE equations and single- or multi-block `Shannon` attention channels. |

## Sticky information, dispersed information, and empirical diagnostics

| Symbol | Signature / Definition | Role |
|---|---|---|
| [StickyInfo](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/sticky_info.jl) | `StickyInfo(; method=:exact_ma, max_lag=250, state_trunc=50, trunc=nothing, likelihood=:kalman, fire_method=:gensys) <: AbstractSolver` | Solver descriptor for Mankiw-Reis / Meyer-Gohde sticky-information DSGE models. |
| [StickyInfoSolution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/sticky_info.jl) | `StickyInfoSolution{T<:AbstractFloat} <: AbstractStructuralSolution` | Exact infinite-horizon moving-average (`MA(∞)`) solution storing impulse-response coefficient matrices `thetas`. |
| [solve_sticky_info](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/sticky_info.jl) | `solve_sticky_info(econ::Economy, solver::StickyInfo=StickyInfo(); ss=nothing)` | Solve an `Economy` with `@information :cohort => StickyInformation(λ)` via `:exact_ma` or `:truncated` recursion. |
| [autocovariance](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/sticky_info.jl) | `autocovariance(sol::StickyInfoSolution; max_lag=20) -> Array{T,3}` | Compute exact population autocovariance matrices $\Gamma_y(h)$ for lags `0:max_lag` from a `StickyInfoSolution`. |
| [whittle_loglikelihood](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/sticky_info.jl) | `whittle_loglikelihood(sol::StickyInfoSolution, obs::ObservationModel, data::AbstractMatrix; theta_obs=Dict(), econ=nothing) -> Float64` | Evaluate the exact frequency-domain Gaussian Whittle log-likelihood against the `MA(∞)` spectral density of `sol`. |
| [DispersedInfo](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/ge_solver.jl) | `DispersedInfo(; ma_trunc=40, tol=1e-9, max_iter=200, anderson_m=5, fire_method=:gensys) <: AbstractSolver` | Solver descriptor for exogenous dispersed-information higher-order-belief models (`NoisyChannel`). |
| [DispersedInfoSolution](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/ge_solver.jl) | `DispersedInfoSolution{T<:AbstractFloat} <: AbstractStructuralSolution` | General-equilibrium dispersed-information solution capturing Woodford-Lorenzoni-Nimark higher-order belief persistence. |
| [solve_dispersed_info](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/ge_solver.jl) | `solve_dispersed_info(econ::Economy, solver::DispersedInfo=DispersedInfo(); ss=nothing) -> DispersedInfoSolution` | Solve a linear `Economy` carrying `@information :ch => NoisyChannel(...)` via Anderson-accelerated MA(`L`) Kalman fixed-point iteration. |
| [RIEstimationResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/diagnostics.jl) | `RIEstimationResult{T<:AbstractFloat} <: StatsAPI.StatisticalModel` | Result container for maximum-likelihood or Bayesian MCMC estimation of an LQG rational-inattention model, including the FIRE boundary LR test. |
| [CGTestResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/diagnostics.jl) | `CGTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Coibion-Gorodnichenko (2015) forecast-error-on-revision regression result with Newey-West HAC standard errors and implied rigidity parameters. |
| [test_coibion_gorodnichenko](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/ri/diagnostics.jl) | `test_coibion_gorodnichenko(realized, forecast_now, forecast_lag; hac_lags=:auto) -> CGTestResult` | Estimate the Coibion-Gorodnichenko information-rigidity slope $\beta_{\text{CG}}$ with automatic Newey-West HAC inference. |

# Examples

```julia
using MacroEconometricModels

luo = @model LuoPermanentIncome begin
    @parameters rho = 0.90 sig = 0.87 beta = 0.99 kap = 0.50
    @variables y, c
    @shocks eps_y ~ Normal(0, sig)
    @equations begin
        :income => y[t] = rho * y[t - 1] + eps_y[t]
    end
    @optimize begin
        @information Shannon(capacity=kap, units=:bits)
        @objective discount=beta flow=(-(c[t] - y[t])^2)
        @choose c
    end
end

sol_ri = solve(luo)
report(sol_ri)
report(irf(sol_ri, 10; observables=:actions))

sipc = Presets.mankiw_reis_2002(; lambda=0.25, alpha=0.10, rho_m=0.50)
sol_si = solve_sticky_info(sipc)
report(irf(sol_si, 16))
```

# See also

* [Structural Equilibrium DSL, IR Compiler, and Presets](dsl-compiler.md) - `@information`, `𝔼[... | :channel]` expectation AST nodes, `extract_lqg_ri`, `RationalInattention`, and RI/sticky-info `Presets`.
* [Orthogonal Structural Estimation, Filtering, and Identification](estimation.md) - `EstimationProblem`, survey-expectation `@observe` measurement equations, and `implied_cg_slope`.
* [Sequence-Space Policy Counterfactuals, OPP, and Model Averaging](counterfactuals.md) - Behavioral sequence-space expectation operators `apply_behavioral`, `cognitive_discounting`, `sticky_expectations`, and `rational_inattention_jacobian`.
* [Discrete Choice and Rational Inattention Logit](../regression/discrete-choice.md) - Cross-sectional Matějka-McKay generalized multinomial logit sharing `Shannon` and `AbstractInformationStructure`.

[^src-ri]: MacroEconometricModels.jl src/structural/ri source
[^src-info]: MacroEconometricModels.jl src/core/information.jl source
[^src-sticky]: MacroEconometricModels.jl src/structural/dsge/sticky_info.jl source
[^manual-lqg-ri]: Linear-Quadratic-Gaussian Attention manual
[^manual-dyn-ri]: Dynamic Rational Inattention manual
[^manual-ge-ri]: General-Equilibrium Attention manual
[^manual-sticky]: Sticky-Information Dynamics manual
[^manual-dispersed]: Dispersed-Information Equilibrium manual
