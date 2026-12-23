---
type: Feature
title: "Economic SVAR Identification"
description: "Theory-driven structural VAR identification spanning recursive Cholesky, Blanchard-Quah long-run, Amisano-Giannini AB-models, Haar and Arias zero-and-sign restrictions, Uhlig penalty, Antolin-Diaz-Rubio-Ramirez narrative, Giacomini-Kitagawa robust Bayes, proxy SVAR, and max-share FEVD."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5b436053/src/multivariate/svar
tags: [svar, zero-restrictions, sign-restrictions, arias, narrative-restrictions, robust-bayes, proxy-svar, max-share]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:25:00Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:26:00Z" }
sources:
  - id: src-svar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5b436053/src/multivariate/svar
    title: "MacroEconometricModels.jl src/multivariate/svar source"
  - id: manual-svar-zero
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/docs/src/multivariate/svar_zero_restrictions.md
    title: "Zero-Restriction SVAR manual"
  - id: manual-svar-sign
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/docs/src/multivariate/svar_sign_restrictions.md
    title: "Sign-Restricted SVAR manual"
  - id: manual-svar-narrative
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/docs/src/multivariate/svar_narrative_restrictions.md
    title: "Narrative Sign Restrictions manual"
  - id: manual-svar-proxy
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/docs/src/multivariate/svar_proxy.md
    title: "Proxy SVAR manual"
  - id: manual-svar-maxshare
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/docs/src/multivariate/svar_max_share.md
    title: "Max-Share FEVD Identification manual"
  - id: api-multivariate
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/docs/src/api/multivariate.md
    title: "Multivariate Time Series API reference"
---

Economic Structural VAR (SVAR) identification maps reduced-form residuals $u_t \sim (0, \Sigma_u)$ from a [reduced-form VAR](var.md) or posterior draws from a [Bayesian VAR](bvar.md) into economically interpretable structural shocks $\varepsilon_t$ using theoretical restrictions or external instruments.[^src-svar][^api-multivariate] For point-identified and overidentified exclusion restrictions, `SVARPattern` builders (`recursive_pattern`, `blanchard_quah_pattern`, `a_model_pattern`, `b_model_pattern`, `ab_model_pattern`), `check_identification` (verifying both order and local Jacobian rank conditions), and `estimate_svar` implement closed-form Cholesky (`identify_cholesky`), Blanchard-Quah (`identify_long_run`), and multi-start Amisano-Giannini concentrated maximum likelihood with exact overidentifying LR tests.[^manual-svar-zero] Point identification without exclusion restrictions is provided by external-instrument `identify_proxy` (with Montiel Olea-Stock-Watson weak-IV-robust `proxy_ar_band`) and time- or frequency-domain `identify_max_share` (with sequential `previous` orthogonalization for Barsky-Sims news shocks and Angeletos-Collard-Dellas business-cycle shocks).[^manual-svar-proxy][^manual-svar-maxshare]

For set-identified models, `SVARRestrictions` composes typed linear null-space constraints (`ZeroRestriction`, `LongRunZeroRestriction`, `A0ZeroRestriction`, `AplusZeroRestriction`) with inequality and historical event constraints (`SignRestriction`, `A0SignRestriction`, `AplusSignRestriction`, `CumulativeRestriction`, `ElasticityBound`, `MagnitudeBound`, `FEVDShareRestriction`, `NarrativeShockRestriction`, `NarrativeContributionRestriction`).[^manual-svar-sign][^manual-svar-narrative] `identify_sign` performs Haar-QR rejection sampling; `identify_arias` and `identify_arias_bayesian` compute Arias-Rubio-Ramirez-Waggoner volume-element and Antolin-Diaz-Rubio-Ramirez $1/\hat{\omega}$ narrative importance weights; `identify_uhlig` minimizes the Mountford-Uhlig penalty function; and `identify_robust_bayes` (`identified_set_bounds`) computes Giacomini-Kitagawa prior-robust Bayesian credible sets and prior informativeness $\kappa$.[^manual-svar-sign][^manual-svar-narrative]

To avoid the Fry-Pagan critique of mixing distinct structural models in pointwise medians, set-identified containers (`SignIdentifiedSet`, `AriasSVARResult`, `BayesianSetIdentifiedSVAR`) support single-draw selectors (`median_target`, `modal_model`), simultaneous bands (`joint_band`, `sup_t_band`), and weighted summaries (`irf_bounds`, `irf_percentiles`, `irf_mean`, `irf_median`), while `IDENTIFICATION_REGISTRY` (`register_identification!`, `compute_Q`) routes all built-in and user-registered schemes seamlessly into [innovation accounting](innovation-accounting.md).[^manual-svar-sign][^api-multivariate] Note the RWZ row-equation distinction: `a0_zero_restriction(eq, shock)` constrains $A_0 = L^{-T} Q$ in $y_t' A_0 = x_t' A_+ + \varepsilon_t'$, whereas `zero_restriction(var, shock; horizon=0)` constrains impact responses in $B_0 = A_0^{-T} = L Q$.[^manual-svar-sign]

# Functions and types

## Zero and AB-model identification

| Symbol | Signature / Definition | Role |
|---|---|---|
| [SVARPattern](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/ab.jl) | `SVARPattern(A::AbstractMatrix, B::AbstractMatrix; long_run=nothing)` | AB-model restriction mask (`NaN` for free entries, finite scalars such as `0.0` or `1.0` for fixed constraints, optional `long_run` mask on $C(1) A^{-1} B$). |
| [SVARModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/ab.jl) | `struct SVARModel{T<:AbstractFloat} <: AbstractAnalysisResult` | Concentrated-MLE AB-model result storing `A`, `B`, `Q`, optional `vcov`/`se`, `loglik`, overidentifying `lr_stat`, `lr_df`, `lr_pvalue`, `pattern`, `identification`, `varnames`, `shock_names`, `model`, and `dates`. |
| [IdentificationStatus](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct IdentificationStatus` | Rank-and-order diagnostic returned by `check_identification` holding `status` (`:exact`, `:over`, `:under`, `:set`), `ranks`, `orders`, and `n_overidentifying`. |
| [recursive_pattern](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/ab.jl) | `recursive_pattern(n::Integer) -> SVARPattern` | Construct the just-identified recursive Cholesky AB pattern (`A` unit lower-triangular, `B` diagonal). |
| [blanchard_quah_pattern](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/ab.jl) | `blanchard_quah_pattern(n::Integer) -> SVARPattern` | Construct the just-identified Blanchard-Quah pattern with lower-triangular cumulative long-run multiplier matrix $C(1) B_0$. |
| [a_model_pattern](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/ab.jl) | `a_model_pattern(A::AbstractMatrix) -> SVARPattern` | Construct an A-model pattern ($A u_t = \varepsilon_t$) with fixed identity $B = I_n$. |
| [b_model_pattern](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/ab.jl) | `b_model_pattern(B::AbstractMatrix) -> SVARPattern` | Construct a B-model pattern ($u_t = B \varepsilon_t$) with fixed identity $A = I_n$. |
| [ab_model_pattern](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/ab.jl) | `ab_model_pattern(A::AbstractMatrix, B::AbstractMatrix; long_run=nothing) -> SVARPattern` | Construct a general Amisano-Giannini AB pattern ($A u_t = B \varepsilon_t$) with optional `long_run` zero mask. |
| [check_identification](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/ab.jl) | `check_identification(model::VARModel, pattern_or_restrictions; n_points::Int=10, rng=Random.default_rng(), seed=nothing, long_run_matrix=nothing)` / `check_identification(n::Integer, pattern::SVARPattern; n_points::Int=10, rng=Xoshiro(0x5a4152), seed=nothing)` / `check_identification(n::Integer, restrictions::SVARRestrictions) -> IdentificationStatus` | Check order and local Jacobian/RWZ rank conditions for an `SVARPattern` (`long_run_matrix` on `model` overload only) or `SVARRestrictions`. |
| [estimate_svar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/ab.jl) | `estimate_svar(model::VARModel, pattern::SVARPattern; n_starts::Int=5, max_iter::Int=400, rng=Random.default_rng(), seed=nothing, long_run_matrix=nothing, shock_names=nothing, dates=nothing) -> SVARModel` | Fit an exact or overidentified AB-model SVAR by closed-form Cholesky/Blanchard-Quah or multi-start LBFGS concentrated Gaussian MLE. |
| [identify_cholesky](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `identify_cholesky(model::VARModel{T}) -> Matrix{T}` | Return the identity rotation $Q = I_n$ corresponding to lower-triangular Cholesky impact identification $B_0 = \operatorname{chol}(\Sigma_u)$. |
| [identify_long_run](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `identify_long_run(model::VARModel{T}) -> Matrix{T}` | Compute the Blanchard-Quah orthogonal rotation $Q$ making the long-run multiplier $C(1) L Q$ lower-triangular. |

## Typed restriction algebra

| Symbol | Signature / Definition | Role |
|---|---|---|
| [AbstractSVARRestriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `abstract type AbstractSVARRestriction end` | Supertype for all linear null-space zero restrictions and inequality, bound, or narrative SVAR restrictions. |
| [SVARRestrictions](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `SVARRestrictions(n_vars::Int; zeros=ZeroRestriction[], signs=SignRestriction[])` | Composite restriction specification grouping linear zero constraints `zeros` and inequality/narrative constraints `signs` for an `n_vars`-variable system. |
| [ZeroRestriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct ZeroRestriction <: AbstractSVARRestriction` | Finite-horizon IRF zero restriction $\Theta_h[\mathrm{variable}, \mathrm{shock}] = 0$. |
| [LongRunZeroRestriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct LongRunZeroRestriction <: AbstractSVARRestriction` | Cumulative long-run multiplier zero restriction $[C(1) B_0][\mathrm{variable}, \mathrm{shock}] = 0$. |
| [A0ZeroRestriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct A0ZeroRestriction <: AbstractSVARRestriction` | Contemporaneous structural-equation exclusion $A_0[\mathrm{variable}, \mathrm{shock}] = 0$ where $A_0 = L^{-T} Q$. |
| [AplusZeroRestriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct AplusZeroRestriction <: AbstractSVARRestriction` | Lagged structural-equation exclusion on $A_+ = B A_0$ at specified `variable`, `shock`, and `lag` (`0` for intercept, `1..p` for lags). |
| [SignRestriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct SignRestriction <: AbstractSVARRestriction` | Finite-horizon IRF sign constraint on `variable` in response to `shock` at `horizon`. |
| [A0SignRestriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct A0SignRestriction <: AbstractSVARRestriction` | Contemporaneous structural-equation sign constraint on $A_0[\mathrm{variable}, \mathrm{shock}]$. |
| [AplusSignRestriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct AplusSignRestriction <: AbstractSVARRestriction` | Lagged structural-equation sign constraint on $A_+ = B A_0$ at `variable`, `shock`, and `lag`. |
| [CumulativeRestriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct CumulativeRestriction <: AbstractSVARRestriction` | Sign constraint on the cumulative impulse response $\sum_{h \in \mathrm{horizons}} \Theta_h[\mathrm{variable}, \mathrm{shock}]$. |
| [ElasticityBound](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct ElasticityBound <: AbstractSVARRestriction` | Ratio bound requiring $\Theta_h[\mathrm{numerator\_var}, \mathrm{shock}] / \Theta_h[\mathrm{denominator\_var}, \mathrm{shock}] \in [\mathrm{lower}, \mathrm{upper}]$. |
| [MagnitudeBound](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct MagnitudeBound <: AbstractSVARRestriction` | Interval bound requiring $\Theta_h[\mathrm{variable}, \mathrm{shock}] \in [\mathrm{lower}, \mathrm{upper}]$. |
| [FEVDShareRestriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct FEVDShareRestriction <: AbstractSVARRestriction` | Forecast-error variance share bound requiring $\mathrm{FEVD}[\mathrm{variable}, \mathrm{shock}, h] \in [\mathrm{lower}, \mathrm{upper}]$. |
| [NarrativeShockRestriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct NarrativeShockRestriction <: AbstractSVARRestriction` | Antolin-Diaz-Rubio-Ramirez constraint requiring recovered structural `shock` to carry `sign` at effective sample indices `dates`. |
| [NarrativeContributionRestriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct NarrativeContributionRestriction <: AbstractSVARRestriction` | Historical-contribution dominance constraint over `window` with `kind` `:most_important` (Type A), `:overwhelming` (Type B), or `:least_important`. |
| [is_linear_zero](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `is_linear_zero(r::AbstractSVARRestriction) -> Bool` | Return `true` if `r` is enforced by linear null-space projection on a column of $Q$, and `false` for rejection inequalities. |
| [zero_restriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `zero_restriction(variable::Int, shock::Int; horizon::Union{Int,Symbol}=0) -> Union{ZeroRestriction,LongRunZeroRestriction}` | Construct a finite-horizon `ZeroRestriction` (`horizon >= 0`) or `LongRunZeroRestriction` (`horizon=:long_run`). |
| [a0_zero_restriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `a0_zero_restriction(equation::Int, shock::Int) -> A0ZeroRestriction` | Construct a contemporaneous structural-equation zero restriction on $A_0[\mathrm{equation}, \mathrm{shock}]$. |
| [aplus_zero_restriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `aplus_zero_restriction(equation::Int, shock::Int; lag::Int=1) -> AplusZeroRestriction` | Construct a lagged structural-equation zero restriction on $A_+$ at `lag`. |
| [add_zero!](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `add_zero!(restr::SVARRestrictions, mat::Symbol, var::Integer, shock::Integer; horizon=0) -> SVARRestrictions` | Mutate `restr.zeros` in place by appending a zero restriction on `:A`/`:A0` ($A_0$), `:Ap`/`:Aplus` (lag-1 $A_+$), or `:B`/`:L`/`:C` (IRF at `horizon >= 0` or `:long_run`). |
| [sign_restriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `sign_restriction(variable::Int, shock::Int, sign::Symbol; horizon::Int=0, horizons=nothing) -> Union{SignRestriction,Vector{SignRestriction}}` | Construct one (`horizon`) or a vector (`horizons=a:b`) of IRF sign restrictions (`:positive` or `:negative`). |
| [a0_sign_restriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `a0_sign_restriction(equation::Int, shock::Int, sign::Symbol) -> A0SignRestriction` | Construct a sign restriction on structural-equation matrix entry $A_0[\mathrm{equation}, \mathrm{shock}]$. |
| [aplus_sign_restriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `aplus_sign_restriction(equation::Int, shock::Int, sign::Symbol; lag::Int=1) -> AplusSignRestriction` | Construct a sign restriction on lagged structural-equation matrix $A_+$ at `lag`. |
| [cumulative_restriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `cumulative_restriction(variable::Int, shock::Int, sign::Symbol; horizons::AbstractUnitRange{<:Integer}) -> CumulativeRestriction` | Construct a cumulative IRF sign restriction summed over `horizons`. |
| [elasticity_bound](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `elasticity_bound(numerator_var::Int, denominator_var::Int, shock::Int; horizon::Int=0, lower::Real, upper::Real) -> ElasticityBound` | Construct a two-variable response-ratio elasticity bound at `horizon`. |
| [magnitude_bound](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `magnitude_bound(variable::Int, shock::Int; horizon::Int=0, lower::Real, upper::Real) -> MagnitudeBound` | Construct a scalar impulse-response interval bound `[lower, upper]` at `horizon`. |
| [fevd_share_restriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `fevd_share_restriction(variable::Int, shock::Int; horizon::Int=0, lower::Real, upper::Real) -> FEVDShareRestriction` | Construct a forecast-error variance share interval bound `[lower, upper]` at `horizon`. |
| [narrative_shock_restriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `narrative_shock_restriction(shock::Int, dates, sign::Symbol; model=nothing, dates_ref=nothing, lags::Int=0) -> NarrativeShockRestriction` | Construct a narrative shock-sign constraint at integer effective indices or calendar `dates` resolved against `model` / `dates_ref`. |
| [narrative_contribution_restriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `narrative_contribution_restriction(variable::Int, shock::Int, window::AbstractUnitRange{<:Integer}; kind::Symbol=:most_important) -> NarrativeContributionRestriction` | Construct an ADRR historical-decomposition dominance constraint over `window` (`:most_important`, `:overwhelming`, `:least_important`). |
| [sign_check](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `sign_check(r::SVARRestrictions) -> Function` | Compile `SVARRestrictions` (without $A_0$/$A_+$ or narrative shock clauses) into a fast `irf_array -> Bool` predicate for `identify_sign` and `StructuralDFM`. |

## Sign, Arias, Uhlig, narrative, and robust-Bayes identification

| Symbol | Signature / Definition | Role |
|---|---|---|
| [AriasSVARResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct AriasSVARResult{T<:AbstractFloat}` | Importance-weighted zero/sign/narrative identified-set result storing `Q_draws`, `irf_draws`, `weights`, `acceptance_rate`, `ess`, `ess_fraction`, and `restrictions`. |
| [BayesianSetIdentifiedSVAR](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `struct BayesianSetIdentifiedSVAR{T<:AbstractFloat}` | Joint posterior-and-rotation set-identified result from `identify_arias_bayesian` storing `Q_draws`, `irf_draws`, `weights`, `ess`, `irf_quantiles`, `irf_mean`, and `n_unidentified`. |
| [UhligSVARResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/uhlig.jl) | `struct UhligSVARResult{T<:AbstractFloat}` | Mountford-Uhlig penalty-function point selection storing optimal `Q`, `irf`, total `penalty`, `shock_penalties`, `converged`, and `id_status`. |
| [RobustBayesResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/robust_bayes.jl) | `struct RobustBayesResult{T<:AbstractFloat} <: AbstractAnalysisResult` | Giacomini-Kitagawa prior-robust Bayesian set-identification result storing posterior mean bounds `lower`/`upper`, `robust_lower`/`robust_upper`, `single_prior_lower`/`single_prior_upper`, `informativeness`, and `empty_set_prob`. |
| [identify_sign](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `identify_sign(model::VARModel, check_func::Function, horizon::Int; max_draws::Int=1000, store_all::Bool=false, shock_names=nothing, seed=nothing, rng=Random.default_rng())` | Sample uniform Haar rotations via QR and return the first valid `(Q, irf)` (`store_all=false`) or full `SignIdentifiedSet` (`store_all=true`). |
| [identify_arias](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `identify_arias(model::VARModel, restrictions::SVARRestrictions, horizon::Int; n_draws::Int=1000, n_rotations::Int=1000, compute_weights::Bool=true, normalize_weights::Bool=true, setup=nothing, rng=Random.default_rng(), seed=nothing, check_id::Bool=true, n_narrative_sims::Int=1000, shock_names=nothing) -> AriasSVARResult` | Sample null-space rotations satisfying zero, sign, bound, and narrative restrictions with exact Arias et al. volume-element and ADRR narrative importance weights. |
| [identify_arias_bayesian](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `identify_arias_bayesian(post::BVARPosterior, restrictions::SVARRestrictions, horizon::Int; data=nothing, n_rotations::Int=100, quantiles=[0.16, 0.5, 0.84], compute_weights::Bool=true, rng=Random.default_rng(), seed=nothing, n_narrative_sims::Int=1000) -> BayesianSetIdentifiedSVAR` | Propagate `BVARPosterior` parameter draws through unnormalized per-draw Arias importance sampling before global posterior weight normalization. |
| [identify_narrative](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `identify_narrative(model::VARModel, restrictions_or_sign_check, args...; kwargs...)` | Dispatch typed `SVARRestrictions` to ADRR-weighted `identify_arias` or closure pairs `(sign_check, narrative_check, horizon)` to Haar rejection sampling. |
| [identify_uhlig](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/uhlig.jl) | `identify_uhlig(model::VARModel, restrictions::SVARRestrictions, horizon::Int; shock_names=nothing, n_starts::Int=50, n_refine::Int=10, max_iter_coarse::Int=500, max_iter_fine::Int=2000, tol_coarse=1e-4, tol_fine=1e-8, penalty_weight::Real=100, scale=:diff, seed=nothing, rng=Random.default_rng()) -> UhligSVARResult` | Select a unique orthogonal rotation minimizing the Mountford-Uhlig asymmetric sign-violation penalty over spherical null-space coordinates. |
| [identified_set_bounds](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/robust_bayes.jl) | `identified_set_bounds(model::VARModel, restrictions::SVARRestrictions, horizon::Int; solver::Symbol=:draws, n_draws::Int=1000, rng=Random.default_rng(), seed=nothing, n_starts::Int=4, n_rotations::Int=200, threaded::Bool=true) -> Tuple{Array,Array}` | Compute cellwise lower and upper identified-set IRF extrema via draw envelopes (`:draws`) or exact trigonometric/spherical optimization (`:optimize`). |
| [identify_robust_bayes](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/robust_bayes.jl) | `identify_robust_bayes(post::BVARPosterior, restrictions::SVARRestrictions, horizon::Int; shock_names=nothing, conf_level::Real=0.68, solver::Symbol=:optimize, n_draws::Int=200, n_rotations::Int=100, rng=Random.default_rng(), seed=nothing, data=nothing) -> RobustBayesResult` | Compute Giacomini-Kitagawa prior-robust Bayesian credible intervals containing the entire identified set with posterior probability `conf_level`. |
| [irf_bounds](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `irf_bounds(s; quantiles=[0.16, 0.84]) -> Tuple{Array,Array}` | Extract `(lower, upper)` pointwise (importance-weighted) IRF quantile arrays from `SignIdentifiedSet`, `AriasSVARResult`, or `BayesianSetIdentifiedSVAR`. |
| [irf_percentiles](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `irf_percentiles(s; quantiles::Vector{Float64}=[0.16, 0.5, 0.84]) -> Array{T,4}` | Compute `(horizon × n × n × n_q)` importance-weighted IRF percentiles over an identified set. |
| [irf_mean](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `irf_mean(result) -> Array{T,3}` | Compute the pointwise importance-weighted mean IRF across accepted draws in `AriasSVARResult` or `BayesianSetIdentifiedSVAR`. |
| [irf_median](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/arias.jl) | `irf_median(s) -> Array{T,3}` | Compute the pointwise (weighted) median IRF across accepted draws in `SignIdentifiedSet` or `BayesianSetIdentifiedSVAR`. |
| [median_target](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `median_target(s) -> NamedTuple{(:Q, :irf, :index)}` | Select the single admissible Fry-Pagan rotation draw closest to the pointwise median in standardized Euclidean distance. |
| [modal_model](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `modal_model(s; bandwidth=nothing) -> NamedTuple{(:Q, :irf, :index)}` | Select the single admissible Inoue-Kilian rotation draw maximizing weighted Gaussian kernel density over standardized IRFs. |
| [joint_band](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `joint_band(s; conf_level::Real=0.68, loss::Symbol=:absolute) -> Tuple{Array,Array}` | Construct Inoue-Kilian simultaneous HPD credible bands enveloping the lowest-loss admissible draws summing to `conf_level` (`:absolute`, `:quadratic`, or `:squared` loss). |
| [sup_t_band](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `sup_t_band(s; conf_level::Real=0.68) -> Tuple{Array,Array}` | Construct Montiel Olea-Plagborg-Moller simultaneous `sup-t` uniform bands over the identified set. |

## Proxy, max-share, and shock-recovery utilities

| Symbol | Signature / Definition | Role |
|---|---|---|
| [ProxySVARResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `struct ProxySVARResult{T<:AbstractFloat} <: AbstractAnalysisResult` | External-instrument SVAR result storing `Q`, `B0`, `k` identified shocks, `first_stage_F`, Mertens-Ravn `reliability`, `instrument_names`, `shock_names`, and `is_partial`. |
| [MaxShareResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/maxshare.jl) | `struct MaxShareResult{T<:AbstractFloat} <: AbstractAnalysisResult` | Time- or frequency-domain max-share identification result storing full `Q`, identified `q`, `target`, `horizons`, `band`, explained `share`, `eigvals`, and `is_partial`. |
| [IdentificationMethod](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `IdentificationMethod(name::Symbol, needs_residuals::Bool, is_set_identified::Bool, is_partial::Bool; compute_fn=nothing)` | Registry descriptor encoding residual dependence, set/partial identification flags, and custom `compute_fn` for `IDENTIFICATION_REGISTRY`. |
| [register_identification!](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `register_identification!(m::IdentificationMethod) -> IdentificationMethod` | Register a built-in or custom `IdentificationMethod` in `IDENTIFICATION_REGISTRY` for dispatch through `compute_Q`, `irf`, `fevd`, and `historical_decomposition`. |
| [identify_proxy](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `identify_proxy(model::VARModel, Z::AbstractMatrix; shocks=1:size(Z, 2), normalize::Symbol=:unit_effect, align::Bool=true, normalize_var::Int=1, normalize_value::Real=1, instrument_names=nothing, shock_names=nothing) -> ProxySVARResult` / `identify_proxy(model::VARModel, z::AbstractVector; normalize::Int=1, normalize_value::Real=1) -> NamedTuple` | Identify `k` structural shocks using external proxy matrix `Z` (or `instrument=`/`instruments=` keywords) under `:unit_effect` or `:unit_variance` scaling; the 1D vector `z` overload returns `(Q, b1, first_stage_F, z_eff)`. |
| [proxy_ar_band](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `proxy_ar_band(model::VARModel, z; horizon::Int=0, normalize_var::Int=1, conf_level::Real=0.68, n_grid::Int=401, span::Real=20, bandwidth::Int=0, responses=nothing) -> LPIVARBand` | Compute weak-instrument-robust Montiel Olea-Stock-Watson Anderson-Rubin confidence sets for single-instrument proxy SVAR relative IRFs. |
| [identify_max_share](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/maxshare.jl) | `identify_max_share(model::VARModel; target, horizons=nothing, band=nothing, cumulative::Bool=false, n_shocks::Int=1, previous=nothing, n_quad::Int=32, shock_names=nothing) -> MaxShareResult` | Extract `n_shocks` orthogonal shocks maximizing forecast-error variance of `target` over `horizons` or angular frequency `band` orthogonal to `previous`. |
| [generate_Q](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `generate_Q(n::Int, ::Type{T}=Float64; rng=Random.default_rng(), seed=nothing) -> Matrix{T}` | Draw a random $n \times n$ Haar-uniform orthogonal matrix $Q \in O(n)$ via sign-normalized QR factorization of an i.i.d. Gaussian matrix. |
| [compute_Q](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `compute_Q(model::VARModel, method::Symbol; horizon::Int=1, restrictions=nothing, check_func=nothing, narrative_check=nothing, instruments=nothing, instrument=nothing, pattern=nothing, target=nothing, max_draws::Int=1000, transition_var=nothing, regime_indicator=nothing, Q=nothing, rng=Random.default_rng(), seed=nothing, kwargs...)` | Unified internal and user-facing identification router computing rotation matrix `Q` for any registered economic or statistical `method`. |
| [compute_irf](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `compute_irf(model::VARModel{T}, Q::AbstractMatrix{T}, horizon::Int) -> Array{T,3}` | Evaluate the `(horizon × n × n)` structural moving-average IRF array $\Theta_h = \Phi_h \operatorname{chol}(\Sigma_u) Q$ for a given rotation `Q`. |
| [structural_shocks](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `structural_shocks(model::VARModel, Q_or_set; quantiles=[0.16, 0.5, 0.84])` / `structural_shocks(result::AbstractNonGaussianSVAR)` / `structural_shocks(sdfm::StructuralDFM)` | Recover structural shock series $\varepsilon_t = B_0^{-1} u_t$ from a rotation `Q`, weighted-quantile summaries from `SignIdentifiedSet` / `AriasSVARResult` / `UhligSVARResult`, or stored shocks (or `B_0 \ U'`) from [statistical SVAR](svar-statistical.md) and `StructuralDFM` results (types without stored shocks/residuals require `structural_shocks(model, result.Q)`). |
| [label_shocks](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/multivariate/svar/identification.jl) | `label_shocks(result::AbstractNonGaussianSVAR; by::Symbol=:restrictions, restrictions=nothing, B_ref=nothing, variables=nothing, shock_names=nothing, sign_convention::Symbol=:positive_diagonal) -> typeof(result)` | Resolve signed column permutation indeterminacy on a statistically identified SVAR using economic `restrictions`, reference `B_ref`, or dominant impact `variables`. |

# Examples

```julia
using MacroEconometricModels, Random

rng = Xoshiro(20260411)
mp = load_example(:mp_shocks)
mp_rr = dropna(mp[:, ["ygap", "infl", "ffr", "rr"]])
var_mp = estimate_var(mp_rr[:, ["ygap", "infl", "ffr"]], 2)

# Zero-and-sign Arias importance-sampled monetary shock + Fry-Pagan median target
rest = SVARRestrictions(3;
    zeros=[zero_restriction(1, 1; horizon=0)],
    signs=[sign_restriction(3, 1, :positive; horizons=0:1),
           sign_restriction(2, 1, :negative; horizons=0:1)])
arias = identify_arias(var_mp, rest, 12; n_draws=80, n_rotations=200,
                       shock_names=["Monetary", "Demand", "Supply"], rng=rng)
mt = median_target(arias)
report(arias)

# External-instrument Proxy SVAR with weak-IV-robust Anderson-Rubin bands
z_rr = vec(to_matrix(mp_rr[:, ["rr"]]))
px = identify_proxy(var_mp, reshape(z_rr, :, 1); normalize=:unit_effect, normalize_var=3,
                    instrument_names=["Romer-Romer"], shock_names=["Monetary", "U1", "U2"])
ar = proxy_ar_band(var_mp, z_rr; horizon=8, normalize_var=3, n_grid=121)
report(px)
```

# See also

* [Statistical SVAR Identification](svar-statistical.md) - data-driven non-Gaussian and heteroskedasticity-based SVAR identification paired with `label_shocks`.
* [Structural Innovation Accounting](innovation-accounting.md) - `irf`, `fevd`, and `historical_decomposition` accepting every registered `method`.
* [Bayesian VAR, TVP-VAR, and Mixed-Frequency VAR](bvar.md) - `BVARPosterior` inputs for `identify_arias_bayesian` and `identify_robust_bayes`.
* [Vector Error Correction and Structural VECM](vecm.md) - permanent-versus-transitory `identify_svec` on cointegrated $I(1)$ systems.
* [Local Projections](local-projections.md) - `estimate_lp_iv`, `lp_iv_ar_band`, and `estimate_structural_lp` bridging SVAR identification to direct projections.

[^src-svar]: MacroEconometricModels.jl src/multivariate/svar source
[^manual-svar-zero]: Zero-Restriction SVAR manual
[^manual-svar-sign]: Sign-Restricted SVAR manual
[^manual-svar-narrative]: Narrative Sign Restrictions manual
[^manual-svar-proxy]: Proxy SVAR manual
[^manual-svar-maxshare]: Max-Share FEVD Identification manual
[^api-multivariate]: Multivariate Time Series API reference
