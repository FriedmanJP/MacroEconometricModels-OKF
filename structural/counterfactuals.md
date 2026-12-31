---
type: Feature
title: "Sequence-Space Policy Counterfactuals, OPP, and Model Averaging"
description: "McKay-Wolf sufficient-statistics policy rule and optimal-policy counterfactuals, Wold second-moment and historical counterfactuals, Barnichon-Mesters optimal policy perturbations, behavioral expectation operators, and Caravello-McKay-Wolf model-bank averaging."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/structural/counterfactual
tags: [policy-counterfactuals, mckay-wolf, optimal-policy-perturbation, barnichon-mesters, model-averaging, lucas-critique]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:00:58Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:27:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-26T13:59:59Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:24:20Z" }
sources:
  - id: src-cf
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/structural/counterfactual
    title: "MacroEconometricModels.jl src/structural/counterfactual source"
  - id: src-plot-cf
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/plotting/structural/counterfactual.jl
    title: "MacroEconometricModels.jl src/plotting/structural/counterfactual.jl source"
  - id: manual-seq-cf
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/structural/sequence_space_counterfactuals.md
    title: "Sequence-Space Policy Counterfactuals manual"
  - id: manual-opp
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/structural/optimal_policy_perturbations.md
    title: "Optimal Policy Perturbations manual"
  - id: manual-mbank
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/structural/model_bank_counterfactuals.md
    title: "Multi-Model Robust Counterfactuals manual"
  - id: api-structural
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/structural.md
    title: "Structural Macroeconomics API reference"
---

When private-sector equilibrium equations are linear in sequence space, the dynamic causal effects of current and anticipated policy news shocks (`PolicyCausalEffects`) are sufficient statistics for evaluating alternative policy rules and optimal commitment trajectories without re-solving the structural model.[^manual-seq-cf][^api-structural] `MacroEconometricModels.jl` extracts square $H \times H$ policy news menus from linear `Economy` models (`policy_news_matrix`) and [heterogeneous-agent steady states](heterogeneous-agents.md) (`policy_causal_effects`, `sequence_jacobian`), as well as thin empirical shock menus from [SVAR](../multivariate/svar-economic.md), [BVAR](../multivariate/bvar.md), and [Local Projection](../multivariate/local-projections.md) models.[^src-cf][^manual-seq-cf]

Built on `PolicyCausalEffects` and `BaselinePath`, `counterfactual_rule` and `optimal_policy` solve rule-enforcement and half-quadratic-loss (`PolicyLoss`, $L = \tfrac{1}{2}\sum_{h=1}^H \beta^{h-1}(\sum_i \lambda_i x_{i,h}^2 + \dots)$) counterfactuals; `PolicyCounterfactual` (`loss_base`, `loss_cf`) and `OPPResult` (`loss_base`, `loss_opp`) both report this half-quadratic convention so analytical gradients match `foc_norm` and `gradient` without a factor of 2.[^src-cf][^manual-seq-cf][^manual-opp] `policy_loss`, `optimal_policy`, `opp`, `estimate_opp`, and `constrained_opp` permit exact zero entries in `lambda` (e.g., strict targeting `lambda = [1.0, 0.0]`) as long as weights are finite, non-negative, and at least one outcome weight or instrument penalty `W_z` is strictly positive.[^src-cf][^manual-seq-cf] `counterfactual_moments` maps orthonormalized VAR `WoldRepresentation` columns into counterfactual second moments (with `plot_result(::WoldRepresentation; var=nothing, shock=nothing, ncols=0, title="", save_path=nothing)` plotting $\Theta_h$ over `0:H-1` and optional 16%–84% posterior bands), and `counterfactual_forecast` / `counterfactual_history` roll reduced-form forecast revisions through alternative rules without identifying non-policy shocks.[^src-cf][^src-plot-cf][^manual-seq-cf] For real-time central-bank evaluation, `opp`, `estimate_opp`, `constrained_opp` (with `zlb_constraint` or nonlinear `FunctionConstraint` liftoff pledges), `opp_sequence`, `opp_sensitivity`, and `robust_weights` implement Barnichon and Mesters (2023) Optimal Policy Perturbations around `PolicyForecast` gap paths.[^src-cf][^manual-opp]

To bridge thin empirical shock menus and structural news extrapolation, `stacked_irf_target`, `ctw_covariance`, `estimate_irf_matching`, `posterior_model_probs`, and `model_average` implement Caravello, McKay, and Wolf (2025) Bayesian limited-information model-bank pooling, while `apply_behavioral` transforms rational-expectations menus under cognitive discounting, sticky expectations, or [rational inattention](rational-inattention.md).[^src-cf][^manual-mbank] Under the default `decouple=true`, `apply_behavioral` applies the open-loop transform $\tilde{\Theta}_x = \mathcal{B}(\Theta_x \Theta_z^{-1})\Theta_z$ with undiscounted $\Theta_z$ to preserve McKay-Wolf baseline-rule immateriality, which can cause long-horizon columns of $\tilde{\Theta}_x$ to reverse sign and grow on GE-closed menus for $m < 1$; pass `decouple=false` (or apply `cognitive_discounting` to private-sector blocks prior to GE closure) for direct monotonic menu attenuation.[^src-cf][^manual-mbank] Always inspect `test_modesty` (Leeper-Zha modesty thresholds), `lucas_wedge_decomposition` (news versus unanticipated surprise implementation), `spanning_diagnostic` (thin empirical versus square structural gap), and `forecast_sufficiency` (`ABCD` Wold versus full-information forecast-error variance ratios); pad `H` comfortably beyond the reporting window because finite-horizon truncation induces boundary distortions in the final 2–3 periods (`h = H - 2..H`), and note that `optimal_rule` requires a square (`is_square(ce) == true`) model-implied news menu.[^src-cf][^manual-seq-cf]

# Functions and types

## Containers and rule/loss specifications

| Symbol | Signature / Definition | Role |
|---|---|---|
| [AbstractCounterfactual](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `abstract type AbstractCounterfactual end` | Abstract supertype for all sequence-space policy counterfactual, OPP, diagnostic, and model-bank containers. |
| [PolicyCausalEffects](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `PolicyCausalEffects{T<:AbstractFloat} <: AbstractCounterfactual` | Sufficient-statistic causal menu storing `H × n_s` outcome and instrument response matrices `Theta_x`, `Theta_z` and posterior/bootstrap draws. |
| [BaselinePath](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `BaselinePath{T<:AbstractFloat} <: AbstractCounterfactual` | Horizon-`H` status-quo impulse response or forecast path (`x`, `z`, and optional draws) upon which a counterfactual acts. |
| [PolicyRule](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `PolicyRule{T<:AbstractFloat}` | Linear sequence-space policy rule $\sum_i A_x[i] x_i + \sum_k A_z[k] z_k = \text{wedge}$ over horizon `H`. |
| [PolicyLoss](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `PolicyLoss{T<:AbstractFloat}` | Half-quadratic sequence-space loss functional $L = \tfrac{1}{2}(\sum_i x_i' W_x[i] x_i + \sum_k z_k' W_z[k] z_k)$. |
| [PolicyCounterfactual](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `PolicyCounterfactual{T<:AbstractFloat} <: AbstractCounterfactual` | Rule or optimal-policy counterfactual trajectories, enforcing shock vector `nu`, quantile bands, and `rel_residual` / `foc_norm` diagnostics. |
| [PolicyForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `PolicyForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` | Baseline forecast of policy objective gaps $\mathbb{E}_t Y_t^0$ with optional predictive draws for Barnichon-Mesters OPP. |
| [WoldRepresentation](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `WoldRepresentation{T<:AbstractFloat} <: AbstractCounterfactual` | Horizon-`H` orthonormalized Wold moving-average tensor `Theta` (`H × n × n`) and innovation covariance `Sigma_u` of a VAR/BVAR (plottable via `plot_result` with optional 16%–84% draw bands). |
| [CounterfactualMoments](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `CounterfactualMoments{T<:AbstractFloat} <: AbstractCounterfactual` | Baseline versus counterfactual unconditional covariance matrices, standard deviations, correlations, and optional spectral bands. |
| [CounterfactualHistory](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `CounterfactualHistory{T<:AbstractFloat} <: AbstractCounterfactual` | Realized versus counterfactual historical panel computed strictly from sequential reduced-form forecast revisions. |
| [ModestyDiagnostic](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `ModestyDiagnostic{T<:AbstractFloat} <: AbstractCounterfactual` | Leeper-Zha (2003) standardized intervention modesty ratios `eta` testing invariance of private-sector expectation rules. |
| [LucasWedgeDecomposition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `LucasWedgeDecomposition{T<:AbstractFloat} <: AbstractCounterfactual` | Additive decomposition of a rule counterfactual into unanticipated surprise shocks (`:surprise`) and the anticipation Lucas wedge. |
| [SpanningDiagnostic](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `SpanningDiagnostic{T<:AbstractFloat} <: AbstractCounterfactual` | Trajectory gap and subspace-loading comparison between a thin empirical causal menu and a square structural news menu. |
| [ForecastSufficiency](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `ForecastSufficiency{T<:AbstractFloat} <: AbstractCounterfactual` | Ratio of observables-only Wold forecast-error variance to full-state forecast-error variance across horizons `1:H`. |
| [OPPResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `OPPResult{T<:AbstractFloat} <: AbstractCounterfactual` | Barnichon-Mesters Optimal Policy Perturbation vector `delta`, optimality gradient, Wald test statistic, and two-source confidence intervals. |
| [OPPSequence](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `OPPSequence{T<:AbstractFloat} <: AbstractCounterfactual` | Multi-date OPP evaluation history decomposing policy adjustments into news revisions and time-inconsistency components. |
| [OPPConstraint](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/constrained.jl) | `abstract type OPPConstraint end` | Abstract supertype for linear path-floor (`PathFloorConstraint`) and general nonlinear (`FunctionConstraint`) OPP constraints. |
| [PathFloorConstraint](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/constrained.jl) | `PathFloorConstraint(instrument::Symbol, floor::T, horizons::UnitRange{Int}) <: OPPConstraint` | Linear lower bound $P^0 + R_p \delta \ge \text{floor}$ on a recommended policy instrument path over `horizons`. |
| [FunctionConstraint](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/constrained.jl) | `FunctionConstraint(g::Function, n_out::Int, name::String) <: OPPConstraint` | `ForwardDiff`-compatible nonlinear or state-contingent liftoff constraint $g(\delta, \text{paths}) \ge 0$ for `constrained_opp`. |
| [ConstrainedOPPResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `ConstrainedOPPResult{T<:AbstractFloat} <: AbstractCounterfactual` | Constrained OPP result wrapping `OPPResult`, solver `method_used`, active `binding` labels, and `kkt_residual`. |
| [ModelBankMember](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `ModelBankMember{T<:AbstractFloat} <: AbstractCounterfactual` | Limited-information IRF-matching posterior member storing RWMH draws, Geweke log marginal likelihood, and sampled news menus. |

## Causal adapters, baseline builders, rules, and losses

| Symbol | Signature / Definition | Role |
|---|---|---|
| [policy_news_matrix](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/model_dsge.jl) | `policy_news_matrix(econ_or_sol, policy_shock, outcomes, instruments=[]; H=100, solver=:gensys, chunk=0) -> PolicyCausalEffects` | Assemble the exact square $H \times H$ model-implied policy news menu in $O(n^3 + n^2 H)$ forward-operator steps. |
| [sequence_jacobian](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/model_ha.jl) | `sequence_jacobian(econ_or_spec, ss, input::Symbol, output::Symbol; T_horizon=300, dx=1e-4) -> Matrix` | Compute the $T \times T$ fake-news sequence-space Jacobian $\partial O_t / \partial I_s$ of a heterogeneous-agent household block. |
| [policy_causal_effects](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/empirical.jl) | `policy_causal_effects(model_or_irf, [shocks,] outcomes, instruments=[]; H=..., normalize=:none|:instrument_impact|:unit, kwargs...) -> PolicyCausalEffects` | Build `PolicyCausalEffects` from SVAR, BVAR, Arias/sign-restricted SVAR, TVP-VAR, SVARMA, LP/LP-IV, `OccBinIRF`, or HA steady states (`:unit` is an alias for `:instrument_impact`). |
| [baseline_path](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/empirical.jl) | `baseline_path(model_or_sol, nonpolicy_shock, outcomes, instruments=[]; H=..., kwargs...) -> BaselinePath` | Extract a horizon-`H` `BaselinePath` from a solved `Economy`, `DSGESolution`, `BayesianDSGE`, `HADSGESolution`, `OccBinIRF`, SVAR, or LP. |
| [wold_representation](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/empirical.jl) | `wold_representation(m::Union{VARModel,BVARPosterior}; H::Int, orthogonalize=:cholesky, max_draws=...) -> WoldRepresentation` | Compute the horizon-`H` orthonormalized Wold moving-average representation of a reduced-form `VARModel` or `BVARPosterior`. |
| [is_square](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `is_square(ce::PolicyCausalEffects) -> Bool` | Return `true` when `ce` carries a complete square policy news menu (`n_s == H` per instrument). |
| [rate_peg_rule](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/rules.jl) | `rate_peg_rule([T=Float64,] H; outcomes=[:infl, :ygap], instruments=[:rate], instrument=nothing) -> PolicyRule` | Construct a `PolicyRule` pegging a policy instrument at its baseline steady-state level ($z_k = 0$ over `1:H`). |
| [rate_target_rule](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/rules.jl) | `rate_target_rule([T=Float64,] H, path; outcomes=[:infl, :ygap], instruments=[:rate], instrument=nothing) -> PolicyRule` | Construct a `PolicyRule` fixing a policy instrument to an arbitrary length-`H` target gap trajectory `path`. |
| [inflation_target_rule](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/rules.jl) | `inflation_target_rule([T=Float64,] H; pi_var=:infl, outcomes=[:infl, :ygap], instruments=[:rate]) -> PolicyRule` | Construct a strict inflation-targeting `PolicyRule` enforcing $\pi_t = 0$ at every horizon `1:H`. |
| [output_gap_rule](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/rules.jl) | `output_gap_rule([T=Float64,] H; y_var=:ygap, outcomes=[:infl, :ygap], instruments=[:rate]) -> PolicyRule` | Construct a strict output-gap targeting `PolicyRule` enforcing $y_t = 0$ at every horizon `1:H`. |
| [ngdp_rule](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/rules.jl) | `ngdp_rule([T=Float64,] H; pi_var=:infl, y_var=:ygap, outcomes=[:infl, :ygap], instruments=[:rate]) -> PolicyRule` | Construct a nominal-GDP level-targeting `PolicyRule` imposing $\pi_t + y_t - y_{t-1} = 0$. |
| [taylor_rule](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/rules.jl) | `taylor_rule([T=Float64,] H; rho=0.5, phi_pi=1.5, phi_y=1.0, z_lag=0.0, pi_var=:infl, y_var=:ygap, outcomes=[:infl, :ygap], instruments=[:rate], instrument=nothing) -> PolicyRule` | Construct an inertial Taylor `PolicyRule` $z_t = \rho z_{t-1} + (1 - \rho)(\phi_\pi \pi_t + \phi_y y_t)$ with initial condition `z_lag`. |
| [custom_rule](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/rules.jl) | `custom_rule(A_x, A_z; outcomes, instruments, wedge=nothing, name="custom") -> PolicyRule` | Build a `PolicyRule` directly from raw `(n_r * H) × H` outcome and instrument coefficient matrices. |
| [stack_rules](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/rules.jl) | `stack_rules(r1::PolicyRule, rs::PolicyRule...; name=nothing) -> PolicyRule` | Stack multiple horizon-`H` `PolicyRule` specifications into a joint multi-instrument policy rule. |
| [n_rules](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `n_rules(r::PolicyRule) -> Int` | Return the number of stacked policy equations encoded in `r` (`1` for single-instrument rules). |
| [weight_matrix](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/loss.jl) | `weight_matrix([T=Float64,] H; lambda=1.0, beta=1.0) -> Matrix{T}` | Materialize the discounted diagonal weight block $\lambda\,\mathrm{ diag}(1, \beta, \dots, \beta^{H-1})$. |
| [policy_loss](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/loss.jl) | `policy_loss(outcomes, H; lambda, beta=1.0, instruments=Symbol[], W_z=nothing, name="discounted diagonal") -> PolicyLoss` | Construct a discounted diagonal `PolicyLoss` over `outcomes` with optional instrument penalty matrices `W_z` (finite non-negative `lambda` weights permit exact zeros when at least one outcome weight or `W_z` is strictly positive). |
| [ait_loss](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/loss.jl) | `ait_loss([T=Float64,] H; beta=1/1.01, lambda_avg=0.6, lambda_t=0.4, lambda_y=1.0, delta=0.1, K=19, pi_var=:infl, y_var=:ygap) -> PolicyLoss` | Construct an average-inflation-targeting `PolicyLoss` penalizing exponentially weighted `K`-quarter backward inflation averages. |
| [smoothing_penalty](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/loss.jl) | `smoothing_penalty([T=Float64,] H; lambda=1.0, beta=1.0, z_lag=0.0) -> (W_z, wedge_term)` | Build quadratic instrument-smoothing matrix $\lambda \sum_{t=1}^H \beta^{t-1}(z_t - z_{t-1})^2$ and initial-lag wedge term. |
| [policy_forecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/forecast.jl) | `policy_forecast(fc_or_model, outcomes; targets=[], H=..., origin="", ...)` / `policy_forecast(outcomes, values; sd=nothing, rho=0.9, n_draws=1000, cross_corr=:independent, ...)` | Convert a `VARForecast`, `BVARForecast`, `VARModel`, `BVARPosterior`, `VECMModel`, or vector of per-outcome gap path vectors into a `PolicyForecast`. |
| [interp_to_quarterly](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/forecast.jl) | `interp_to_quarterly(annual::AbstractVector, H::Int) -> Vector{Float64}` | Linearly interpolate annual central-bank projection anchors (`4k` quarters) onto a length-`H` quarterly forecast grid. |
| [lower_bound](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `lower_bound(pf::PolicyForecast; conf_level=0.68)` | Extract pointwise lower predictive confidence bounds across outcomes from `PolicyForecast` draws. |
| [upper_bound](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/types.jl) | `upper_bound(pf::PolicyForecast; conf_level=0.68)` | Extract pointwise upper predictive confidence bounds across outcomes from `PolicyForecast` draws. |

## Counterfactual solvers, diagnostics, behavioral operators, OPP, and model bank

| Symbol | Signature / Definition | Role |
|---|---|---|
| [counterfactual_rule](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/counterfactual.jl) | `counterfactual_rule(base::BaselinePath, ce::PolicyCausalEffects, rule::PolicyRule; method=:auto, mode=:news, floor=nothing, ridge=0.0, draws=:auto, ...) -> PolicyCounterfactual` | Solve for the date-0 policy-shock vector enforcing `rule` (with optional ZLB `floor` and `:news` or `:surprise` implementation). |
| [optimal_policy](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/optimal_policy.jl) | `optimal_policy(base::BaselinePath, ce::PolicyCausalEffects, loss::PolicyLoss; z_wedge=nothing, mode=:news, floor=nothing, ridge=0.0, draws=:auto, ...) -> PolicyCounterfactual` | Project `base` onto the reachable policy span minimizing quadratic `loss`. |
| [optimal_rule](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/optimal_policy.jl) | `optimal_rule(ce::PolicyCausalEffects, loss::PolicyLoss; z_wedge=nothing) -> PolicyRule` | Derive the implied McKay-Wolf first-order optimal targeting `PolicyRule` from a square causal menu `ce` and `loss`. |
| [counterfactual_forecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/historical.jl) | `counterfactual_forecast(m::Union{VARModel,BVARPosterior}, data_through_tstar, ce, policy; outcomes, instruments=[], H=ce.H, ...) -> PolicyCounterfactual` | Compute a conditional-forecast policy counterfactual at decision origin $t^*$ under `PolicyRule` or `PolicyLoss`. |
| [counterfactual_history](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/historical.jl) | `counterfactual_history(m::Union{VARModel,BVARPosterior}, data, t_range, ce, policy; outcomes, instruments=[], H=ce.H, ...) -> CounterfactualHistory` | Construct a historical-evolution counterfactual across `t_range` from sequential VAR/BVAR forecast revisions. |
| [counterfactual_moments](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/moments.jl) | `counterfactual_moments(wold::WoldRepresentation, ce::PolicyCausalEffects, policy; outcomes, instruments=[], draws=:auto, frequencies=:none, ...) -> CounterfactualMoments` | Re-solve every orthonormalized Wold column under `policy` to compute counterfactual unconditional second moments. |
| [test_modesty](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/modesty.jl) | `test_modesty(pc::PolicyCounterfactual, benchmark; threshold=2.0, shock_cov=nothing, var_map=nothing) -> ModestyDiagnostic` | Evaluate Leeper-Zha (2003) modesty ratios comparing policy-intervention forecast shifts against benchmark forecast uncertainty. |
| [lucas_wedge_decomposition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/lcp_zlb.jl) | `lucas_wedge_decomposition(base::BaselinePath, ce::PolicyCausalEffects, rule::PolicyRule; floor=nothing, method=:auto, ...) -> LucasWedgeDecomposition` | Separate an anticipated news counterfactual (`:news`) into unanticipated Sims-Zha shocks (`:surprise`) and the anticipation wedge. |
| [spanning_diagnostic](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/diagnostics.jl) | `spanning_diagnostic(base, ce_emp, ce_full, policy; draws=:auto, tol=0.1, n_sim=200, ...) -> SpanningDiagnostic` | Quantify the counterfactual discrepancy between a thin empirical menu `ce_emp` and a square model menu `ce_full`. |
| [forecast_sufficiency](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/diagnostics.jl) | `forecast_sufficiency(sol::DSGESolution, observables; H=40) -> ForecastSufficiency` | Compare `h`-step Wold innovations forecast-error variances against full-state Kalman forecast-error variances. |
| [apply_behavioral](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/behavioral.jl) | `apply_behavioral(ce::PolicyCausalEffects; m=1.0, theta=0.0, ri_gain=nothing, ri_rho=0.8, decouple=true) -> PolicyCausalEffects` | Transform a rational-expectations causal menu under cognitive discounting, sticky expectations, or `AbstractInformationStructure` objects (`decouple=true` applies open-loop $\mathcal{B}(\Theta_x \Theta_z^{-1})\Theta_z$ preserving baseline-rule immateriality; `decouple=false` applies direct monotonic menu attenuation). |
| [cognitive_discounting](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/behavioral.jl) | `cognitive_discounting(J::AbstractMatrix, m::Real) -> Matrix` | Down-weight `s - 1`-step-ahead news columns in a $T \times T$ sequence-space Jacobian `J` by Gabaix factor $m^{s-1}$. |
| [sticky_expectations](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/behavioral.jl) | `sticky_expectations(J::AbstractMatrix, theta::Real) -> Matrix` | Apply Auclert-Rognlie-Straub sticky-information attenuation (non-update probability `theta`) to a $T \times T$ Jacobian `J`. |
| [rational_inattention_jacobian](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/behavioral.jl) | `rational_inattention_jacobian(J::AbstractMatrix, kalman_gain_or_kappa::Real; mode=:gain, rho_news=0.8, units=:bits) -> Matrix` | Apply the sequence-space rational-inattention expectation filter to a $T \times T$ Jacobian `J`. |
| [opp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/opp.jl) | `opp(fc::PolicyForecast, ce::PolicyCausalEffects, loss::PolicyLoss; instrument_path=nothing, z_wedge=nothing, ridge=0.0) -> OPPResult` | Compute the Barnichon-Mesters Optimal Policy Perturbation $\delta^* = -(R_y' W R_y)^{-1} R_y' W \mathbb{E}_t Y^0$. |
| [estimate_opp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/opp.jl) | `estimate_opp(fc::PolicyForecast, ce::PolicyCausalEffects, loss::PolicyLoss; instrument_path=nothing, levels=(0.60, 0.75, 0.90), n_sim=2000, ...) -> OPPResult` | Simulate two-source OPP uncertainty propagation across forecast draws and causal-effect draws. |
| [zlb_constraint](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/constrained.jl) | `zlb_constraint(; floor=0.0, instrument=:rate, horizons=1:typemax(Int)) -> PathFloorConstraint{Float64}` | Construct a zero/effective lower-bound `PathFloorConstraint` for `constrained_opp`. |
| [constrained_opp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/constrained.jl) | `constrained_opp(fc, ce, loss, constraints; instrument_path=nothing, method=:auto, multistart=1, n_sim=0, ...) -> ConstrainedOPPResult` | Solve OPP under linear `PathFloorConstraint` bounds or nonlinear `FunctionConstraint` pledges via NLopt SLSQP (`:auto`/`:slsqp`) or floor-only `:projection` fallback. |
| [opp_sequence](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/opp_sequence.jl) | `opp_sequence(forecasts, ce, loss; dates=nothing, ce_by_date=nothing, instrument_paths=nothing, constraints=OPPConstraint[], ...) -> OPPSequence` | Evaluate unconstrained or constrained OPP across a historical sequence of policy meetings with time-consistency decomposition. |
| [opp_sensitivity](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/opp_sequence.jl) | `opp_sensitivity(forecasts, ce, H; lambda_grid, build_loss, kwargs...) -> Vector{OPPSequence}` | Sweep `opp_sequence` across a grid of central-bank preference weights `lambda_grid`. |
| [robust_weights](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/opp_sequence.jl) | `robust_weights(seq_builder::Function, theta_grid::AbstractVector) -> (theta_hat, criterion_path)` | Estimate the loss preference weight $\hat{\theta}$ minimizing average squared historical OPP deviations. |
| [stacked_irf_target](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/irf_target.jl) | `stacked_irf_target(ce::PolicyCausalEffects; order=:shock_major, scale=Dict(), drop=[], inflate=[]) -> (; theta_hat, V_bar, index)` | Stack an empirical `PolicyCausalEffects` container into a limited-information IRF-matching target vector and covariance. |
| [ctw_covariance](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/irf_target.jl) | `ctw_covariance(V_bar::AbstractMatrix, block_len::Int; bandwidth=8, eta=1.0) -> (; V, repair)` | Apply Christiano-Trabandt-Walentin (2010) triangular-kernel horizon damping and PSD repair to a stacked IRF covariance. |
| [estimate_irf_matching](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/model_bank.jl) | `estimate_irf_matching(menu_builder, target, priors, param_names; name="model", H_news=25, n_adapt=20_000, burnin=10_000, n_keep=20_000, thin=20, ...) -> ModelBankMember` | Estimate a structural model by adaptive RWMH limited-information IRF matching with Geweke harmonic-mean log marginal likelihood. |
| [posterior_model_probs](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/model_bank.jl) | `posterior_model_probs(members::AbstractVector{<:ModelBankMember}; prior=...) -> Vector{Float64}` | Compute normalized posterior model probabilities across a bank of `ModelBankMember`s via log-sum-exp over marginal likelihoods. |
| [model_average](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/structural/counterfactual/model_bank.jl) | `model_average(members, probs; n_pool=1000, subset=nothing, seed=nothing, rng=Random.default_rng()) -> PolicyCausalEffects` | Pool posterior news-menu draws across `members` weighted by `probs` into a single model-averaged `PolicyCausalEffects` container. |

# Examples

```julia
using MacroEconometricModels

nk = @model CounterfactualNK begin
    @parameters β = 0.99 κ = 0.05 σ = 1.0 φπ = 1.5 ρd = 0.70
    @variables π, y, i, d
    @shocks begin
        eps_i ~ Normal(0, 1.0)
        eps_d ~ Normal(0, 1.0)
    end
    @equations begin
        :nkpc => π[t] = β * 𝔼[π[t + 1]] + 4.0 * κ * y[t]
        :is   => y[t] = 𝔼[y[t + 1]] - (1.0 / (4.0 * σ)) * (i[t] - 𝔼[π[t + 1]]) + d[t]
        :tr   => i[t] = φπ * π[t] + eps_i[t]
        :dem  => d[t] = ρd * d[t - 1] + eps_d[t]
    end
    @steady_state begin
        π = 0.0; y = 0.0; i = 0.0; d = 0.0
    end
end

H = 16
sol  = solve(nk)
base = baseline_path(sol, :eps_d, [:infl => :π, :ygap => :y], [:rate => :i]; H=H)
ce   = policy_news_matrix(nk, :eps_i, [:infl => :π, :ygap => :y], [:rate => :i]; H=H)
pc   = counterfactual_rule(base, ce, rate_peg_rule(H))
loss = policy_loss([:infl, :ygap], H; lambda=[1.0, 0.25], beta=0.99)
po   = optimal_policy(base, ce, loss)
report(pc)
report(po)
```

# See also

* [Structural Equilibrium DSL, IR Compiler, and Presets](dsl-compiler.md) - `@model` and `Economy` specifications supplying `policy_news_matrix` and `sequence_jacobian`.
* [Heterogeneous-Agent, Labor-Search, and Sovereign-Default Economies](heterogeneous-agents.md) - HANK sequence-space Jacobians feeding `policy_causal_effects` and `estimate_irf_matching`.
* [Rational Inattention, Sticky Information, and Dispersed Information](rational-inattention.md) - Information-friction primitives passed directly to `apply_behavioral`.
* [Local Projections](../multivariate/local-projections.md) - Instrumental-variable and smooth local projections providing empirical `policy_causal_effects` menus for `opp` and `spanning_diagnostic`.
* [Economic SVAR Identification](../multivariate/svar-economic.md) - Point- and set-identified SVAR shock responses adapted by `policy_causal_effects` and `baseline_path`.

[^src-cf]: MacroEconometricModels.jl src/structural/counterfactual source
[^src-plot-cf]: MacroEconometricModels.jl src/plotting/structural/counterfactual.jl source
[^manual-seq-cf]: Sequence-Space Policy Counterfactuals manual
[^manual-opp]: Optimal Policy Perturbations manual
[^manual-mbank]: Multi-Model Robust Counterfactuals manual
[^api-structural]: Structural Macroeconomics API reference
