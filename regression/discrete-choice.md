---
type: Feature
title: "Binary, Ordered, Multinomial, and Rational-Inattention Discrete Choice"
description: "Binary logit and probit, cumulative-link ordered logit and probit with Brant parallel-regression tests, unordered multinomial logit with Hausman-McFadden IIA diagnostics, and Matejka-McKay rational-inattention discrete-choice solvers and MLE."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/ldv
tags: [regression, discrete-choice, logit, probit, ordered-logit, ordered-probit, multinomial-logit, rational-inattention, iia, brant-test]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T08:59:45Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:22:15Z" }
sources:
  - id: src-ldv
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/ldv
    title: "MacroEconometricModels.jl src/regression/ldv source"
  - id: manual-binary
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/binary_choice.md
    title: "Binary Choice Models manual"
  - id: manual-ordered
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/ordered_choice.md
    title: "Ordered Choice Models manual"
  - id: manual-multinomial
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/multinomial_choice.md
    title: "Multinomial Choice Models manual"
  - id: api-regression
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/regression.md
    title: "Regression Econometrics API reference"
---

The discrete-choice estimators in `src/regression/ldv/` model binary, ordinal, and unordered categorical outcomes by maximum likelihood alongside Shannon-entropy rational-inattention (RI) discrete choice.[^src-ldv][^api-regression] Binary outcomes ($y_i \in \{0, 1\}$) are estimated via Fisher-scoring IRLS in `estimate_logit` and `estimate_probit`, returning `LogitModel` and `ProbitModel` containers defined in [Linear Regression, Instrumental Variables, and Sample Selection](linear-iv.md) with information-matrix (`:ols`/`:mle`), sandwich (`:hc0`--`:hc3`), or cluster-robust (`:cluster`) standard errors; separation (including constant binary outcomes) sets `converged = false` with a warning, and `StatsAPI.r2` returns `.pseudo_r2` across binary, ordered, and multinomial choice models (plus `RILogitModel`).[^manual-binary] Ordinal outcomes ($J \ge 3$ ordered categories) are fit via Newton-Raphson cumulative-link MLE $P(y_i \le j \mid x_i) = F(\alpha_j - x_i'\beta)$ in `estimate_ologit` and `estimate_oprobit`, accompanied by cutpoint extraction (`thresholds`), Gourieroux-Monfort-Renault-Trognon score residuals (`generalized_residuals`), and Brant's omnibus and per-regressor Wald test of the parallel-regression assumption (`test_brant`).[^manual-ordered]

Unordered categorical choices ($J \ge 3$ alternatives normalized to base category $\beta_1 = 0$) are estimated via Newton-Raphson MLE in `estimate_mlogit`, with category-by-covariate average marginal effects (`MultinomialMarginalEffects` via `marginal_effects` in [Censored, Truncated, and Count Data Regression](ldv-count.md)) and the Hausman-McFadden specification test of Independence of Irrelevant Alternatives (`test_hausman_iia`).[^manual-multinomial] Relaxing IIA endogenously, `solve_ri_discrete`, `test_ri_iia`, and `estimate_ri_logit` implement the Matějka-McKay (2015) and Caplin-Dean-Leahy (2019) discrete-choice Rational Inattention framework—bridging empirical discrete choice with [Rational Inattention and Sticky Information](../structural/rational-inattention.md)—using a safeguarded SQUAREM Blahut-Arimoto and active-set simplex Newton solver with Caplin-Dean-Leahy KKT consideration-set pruning/revival and joint MLE via `ForwardDiff` implicit differentiation over taste parameters $\beta$ and Shannon information cost $\omega$.[^src-ldv][^manual-multinomial]

Note two identification conventions across choice families: `estimate_logit`, `estimate_probit`, and `estimate_mlogit` expect an intercept column in raw design matrices `X` (`intercept=true` on `CrossSectionData`), whereas `estimate_ologit` and `estimate_oprobit` identify $J - 1$ threshold cutpoints $\alpha_1 < \dots < \alpha_{J-1}$ and therefore **must not** include an intercept column in `X` (`intercept=false` on `CrossSectionData`).[^manual-binary][^manual-ordered] In `estimate_ri_logit`, when only `menu_attributes` are supplied without a fixed-unit `base_payoff`, scale between $\beta$ and $\omega$ is normalized via `normalize=:omega_one` by default.[^src-ldv]

# Functions and types

## Model and diagnostic result types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`OrderedLogitModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ordered.jl) | `struct OrderedLogitModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Cumulative-logit ordered-choice model storing slopes `beta`, threshold `cutpoints`, joint $(K + J - 1) \times (K + J - 1)$ `vcov_mat`, $n \times J$ `fitted` probabilities, `loglik`, and `pseudo_r2` |
| [`OrderedProbitModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ordered.jl) | `struct OrderedProbitModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Cumulative-normal ordered-choice model storing slopes `beta`, threshold `cutpoints`, joint `vcov_mat`, $n \times J$ `fitted` probabilities, `loglik`, and `pseudo_r2` |
| [`BrantTestResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ordered.jl) | `struct BrantTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Brant parallel-regression test result storing omnibus Wald `statistic`, `pvalue`, `df` (`StatsAPI.dof`), `per_variable` p-values, and $K \times (J - 1)$ cumulative `binary_coefs` (supports `refs` and `plot_result`) |
| [`MultinomialLogitModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/multinomial.jl) | `struct MultinomialLogitModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Unordered multinomial logit model storing $K \times (J - 1)$ non-base coefficient matrix `beta`, joint `vcov_mat`, $n \times J$ `fitted` probabilities, `categories`, `loglik`, and `pseudo_r2` |
| [`MultinomialMarginalEffects`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/multinomial.jl) | `struct MultinomialMarginalEffects{T<:AbstractFloat}` | $K \times J$ category-probability average marginal effects (`effects` and optional delta-method `se::Union{Matrix{T},Nothing}`) whose rows sum to zero across alternatives; `plot_result` includes baseline category 1 (accepting `Integer`/`AbstractString`/`Symbol` `category` and `conf_level=nothing` forwarding `me.conf_level`), and supports `refs` |
| [`HausmanIIAResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/multinomial.jl) | `struct HausmanIIAResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Hausman-McFadden IIA specification test result storing `statistic`, `pvalue`, `df` (`StatsAPI.dof`), and `omitted_category` (supports `refs` and `plot_result`) |
| [`RIDiscreteChoiceSolution`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ri_discrete.jl) | `struct RIDiscreteChoiceSolution{T<:AbstractFloat}` | Matějka-McKay RI choice solution storing $J \times S$ `cond_probs`, `uncond_probs`, active `consideration_set`, CDL `kkt_multipliers`, `omega`, `mutual_info_bits`/`mutual_info_nats`, and `net_welfare` |
| [`RIIIADiagnostic`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ri_discrete.jl) | `struct RIIIADiagnostic{T<:AbstractFloat}` | Menu-expansion IIA diagnostic comparing `base_solution` and `expanded_solution` via `uncond_odds_ratio_shift`, `cond_odds_ratio_max_diff`, and `max_iia_violation` |
| [`RILogitModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ri_discrete.jl) | `struct RILogitModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Structural RI logit MLE model storing taste parameters `beta`, information cost `omega`, `vcov_mat`, per-environment `solutions`, `loglik`, benchmark `loglik_mnl`, and `lr_vs_mnl` (nested Wilks LR for $M=1$; Vuong $Z$ for $M>1$); supports `residuals(m; kind=:response)` and `report([io,] m; conf_level=default_ci_level(m), repro=false)` |

## Estimation, solver, diagnostic, and accessor functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`estimate_logit`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/logit.jl) | `estimate_logit(y, X; cov_type=:ols, varnames=nothing, clusters=nothing, max_iter=100, tol=default_abstol(T), depvar="y") -> LogitModel{T}` | Estimate binary logistic regression via IRLS/Fisher scoring (also dispatches on `CrossSectionData`) |
| [`estimate_probit`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/probit.jl) | `estimate_probit(y, X; cov_type=:ols, info_type=:eim, varnames=nothing, clusters=nothing, max_iter=100, tol=default_abstol(T), depvar="y") -> ProbitModel{T}` | Estimate binary probit regression via IRLS with expected (`:eim`) or observed (`:oim`) information covariance (also dispatches on `CrossSectionData`) |
| [`estimate_ologit`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ordered.jl) | `estimate_ologit(y, X; cov_type=:ols, varnames=nothing, clusters=nothing, max_iter=200, tol=default_abstol(T), depvar="y") -> OrderedLogitModel{T}` | Estimate cumulative-logit ordered choice via Newton-Raphson MLE on intercept-free `X` (also dispatches on `CrossSectionData`) |
| [`estimate_oprobit`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ordered.jl) | `estimate_oprobit(y, X; cov_type=:ols, varnames=nothing, clusters=nothing, max_iter=200, tol=default_abstol(T), depvar="y") -> OrderedProbitModel{T}` | Estimate cumulative-normal ordered probit via Newton-Raphson MLE on intercept-free `X` (also dispatches on `CrossSectionData`) |
| [`estimate_mlogit`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/multinomial.jl) | `estimate_mlogit(y, X; cov_type=:ols, varnames=nothing, clusters=nothing, max_iter=200, tol=default_abstol(T), depvar="y") -> MultinomialLogitModel{T}` | Estimate unordered multinomial logit via Newton-Raphson MLE with base-category normalization $\beta_1 = 0$ (also dispatches on `CrossSectionData`) |
| [`solve_ri_discrete`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ri_discrete.jl) | `solve_ri_discrete(U::AbstractMatrix, mu::AbstractVector; channel=nothing, omega=nothing, capacity=nothing, units=nothing, tol=1e-12, max_iter=5000) -> RIDiscreteChoiceSolution{T}` | Solve the Matějka-McKay discrete-choice RI problem for $J \times S$ payoff matrix `U` and prior `mu` under marginal cost `omega` or fixed Shannon `capacity` |
| [`estimate_ri_logit`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ri_discrete.jl) | `estimate_ri_logit(choices, menu_attributes, env_id; state_id=nothing, priors=nothing, base_payoff=nothing, normalize=(base_payoff === nothing ? :omega_one : :none), cov_type=:hessian, varnames=nothing, tol=1e-10, max_iter=400) -> RILogitModel{T}` | Estimate structural RI discrete-choice parameters $(\beta, \omega)$ across menus/environments by maximum likelihood |
| [`test_brant`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ordered.jl) | `test_brant(m::OrderedLogitModel) -> BrantTestResult{T}` | Test the proportional-odds (parallel-regression) assumption across the $J - 1$ cumulative binary logit splits |
| [`test_hausman_iia`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/multinomial.jl) | `test_hausman_iia(m::MultinomialLogitModel; omit_category::Int, clusters=nothing) -> HausmanIIAResult{T}` | Test Independence of Irrelevant Alternatives by comparing full-menu MLE against the restricted subsample omitting `omit_category` |
| [`test_ri_iia`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ri_discrete.jl) | `test_ri_iia(U::AbstractMatrix, mu::AbstractVector, new_option_payoffs::AbstractVector; channel=nothing, omega=nothing, capacity=nothing, units=nothing, tol=1e-12) -> RIIIADiagnostic{T}` | Quantify unconditional prior-driven IIA violations versus state-conditional Luce invariance when adding an option to menu `U` |
| [`thresholds`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ordered.jl) | `thresholds(m::Union{OrderedLogitModel,OrderedProbitModel}) -> Vector{T}` | Return the estimated ordered threshold cutpoints $(\alpha_1, \dots, \alpha_{J-1})$ |
| [`generalized_residuals`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ordered.jl) | `generalized_residuals(m::Union{OrderedLogitModel,OrderedProbitModel}) -> Vector{T}` | Compute Gourieroux-Monfort-Renault-Trognon score-based generalized residuals for ordered-choice models |
| [`coef`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ordered.jl) | `coef(m::StatsAPI.StatisticalModel)` (`coef(m::Union{OrderedLogitModel,OrderedProbitModel}; include_thresholds=true)`) | Re-exported `StatsAPI.coef` returning estimated parameter vectors across regression models (with optional cutpoint exclusion on ordered models) |
| [`fitted`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/ri_discrete.jl) | `fitted(m::StatsAPI.StatisticalModel)` (`fitted(m::RILogitModel) -> Matrix{T}`) | Re-exported `StatsAPI.fitted` returning fitted values or $N \times J$ predicted choice-probability matrices across choice and regression models (`residuals(m::RILogitModel; kind=:response)` returns $N \times J$ zero-row-sum `1{choice == j} - P_ij`) |

# Examples

```julia
using MacroEconometricModels

mroz = load_example(:mroz)

# Binary logit with HC1 standard errors, average marginal effects, and odds ratios
m_lg = estimate_logit(mroz, :inlf, [:nwifeinc, :educ, :exper, :age, :kidslt6]; cov_type=:hc1)
report(m_lg)
report(marginal_effects(m_lg; type=:ame))
report(odds_ratio(m_lg))

# Ordered logit across 4 annual-hours brackets (no intercept column in X_ord) + Brant test
supply = [h == 0 ? 1 : h < 1000 ? 2 : h < 2000 ? 3 : 4 for h in mroz[:, "hours"]]
X_ord  = hcat(mroz[:, "nwifeinc"], mroz[:, "educ"], mroz[:, "exper"], mroz[:, "kidslt6"])
m_ol   = estimate_ologit(supply, X_ord; cov_type=:hc1,
                         varnames=["nwifeinc", "educ", "exper", "kidslt6"])
report(m_ol)
report(test_brant(m_ol))

# Matejka-McKay rational-inattention discrete choice under Shannon cost omega = 0.3
sol_ri = solve_ri_discrete([0.6 0.6; 1.0 0.0], [0.5, 0.5]; omega=0.3)
report(sol_ri)
```

# See also

* [Linear Regression, Instrumental Variables, and Sample Selection](linear-iv.md) - Defines `LogitModel`, `ProbitModel`, `MarginalEffects`, `OddsRatio`, `odds_ratio`, and `classification_table`.
* [Censored, Truncated, and Count Data Regression](ldv-count.md) - Defines the generic `marginal_effects` function dispatched across binary, ordered, multinomial, Tobit, count, and panel choice models.
* [Static, Dynamic, IV, Nonlinear, and Heterogeneous Panel Estimators](panel.md) - Longitudinal binary-choice counterparts `estimate_panel_logit` and `estimate_panel_probit`.
* [Rational Inattention and Sticky Information](../structural/rational-inattention.md) - `Shannon` channel primitives and dynamic LQG rational-inattention equilibrium solvers.

[^src-ldv]: MacroEconometricModels.jl src/regression/ldv source
[^manual-binary]: Binary Choice Models manual
[^manual-ordered]: Ordered Choice Models manual
[^manual-multinomial]: Multinomial Choice Models manual
[^api-regression]: Regression Econometrics API reference
