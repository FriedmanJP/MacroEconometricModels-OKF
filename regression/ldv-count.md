---
type: Feature
title: "Censored, Truncated, and Count Data Regression"
description: "Type-I censored Tobit and Hausman-Wise truncated-normal regression with McDonald-Moffitt marginal effects, alongside Poisson pseudo-MLE and Negative Binomial 2 count models with overdispersion tests and incidence rate ratios."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/ldv
tags: [regression, tobit, censored-regression, truncated-regression, poisson, negative-binomial, count-data, overdispersion, marginal-effects]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T08:59:45Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:22:15Z" }
sources:
  - id: src-ldv
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/ldv
    title: "MacroEconometricModels.jl src/regression/ldv source"
  - id: manual-censored
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/censored_regression.md
    title: "Censored Regression Models manual"
  - id: manual-truncated
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/truncated_regression.md
    title: "Truncated Regression Models manual"
  - id: manual-count
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/count_regression.md
    title: "Count Data Regression manual"
  - id: api-regression
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/regression.md
    title: "Regression Econometrics API reference"
---

The limited-dependent-variable and count modules in `src/regression/ldv/{tobit,count}.jl` address corner-solution censoring, sample truncation, and non-negative integer outcomes where linear OLS is inconsistent or inefficient.[^src-ldv][^api-regression] Type-I censored regression (`estimate_tobit` -> `TobitModel`) supports left, right, or two-sided censoring thresholds `[lower, upper]` under Gaussian (`:normal`, solved in Olsen's globally concave $(\delta = \beta/\sigma, \log \gamma = -\log \sigma)$ parameterization before delta-method back-transformation), logistic (`:logistic`), or extreme-value (`:extreme_value`) disturbances.[^manual-censored] When observations outside `(lower, upper)` are unobserved altogether rather than piled at boundary mass points, `estimate_truncreg` maximizes the Hausman-Wise truncated-normal log-likelihood (`TruncRegModel`); when censoring is driven by a separate binary selection equation, use `estimate_heckman` in [Linear Regression, Instrumental Variables, and Sample Selection](linear-iv.md).[^manual-truncated]

For count outcomes $y_i \in \{0, 1, 2, \dots\}$, `estimate_poisson` fits canonical log-link Poisson quasi-maximum likelihood (`PoissonModel`) via IRLS—defaulting to Gourieroux-Monfort-Trognon heteroskedasticity-consistent pseudo-ML standard errors (`cov_type=:hc0`), which remain consistent under arbitrary variance misspecification whenever $\mathbb{E}[y_i \mid x_i] = \exp(x_i'\beta + \text{offset}_i)$ holds.[^src-ldv][^manual-count] `test_dispersion` runs Cameron-Trivedi auxiliary NB2 ($\mathrm{Var}(y \mid x) = \mu + \alpha \mu^2$) and NB1 ($\mathrm{Var}(y \mid x) = \mu + \alpha \mu$) equidispersion tests on a `PoissonModel`, and `estimate_negbin` jointly estimates $(\beta, \log \alpha)$ under the NB2 Gamma-Poisson mixture (`NegBinModel`), with `incidence_rate_ratio` reporting multiplicative rate ratios $\exp(\hat{\beta}_j)$ as an `OddsRatio` table.[^manual-count]

The generic `marginal_effects` function computes delta-method partial effects across `TobitModel`—implementing the three McDonald-Moffitt targets `:unconditional` ($\partial \mathbb{E}[y \mid x]/\partial x$), `:conditional` ($\partial \mathbb{E}[y \mid x, y \in (a, b)]/\partial x$), and `:probability` ($\partial P(y \in (a, b) \mid x)/\partial x$)—as well as `PoissonModel`, `NegBinModel`, binary and multinomial/ordered models in [Binary, Ordered, Multinomial, and Rational-Inattention Discrete Choice](discrete-choice.md), and longitudinal choice models in [Static, Dynamic, IV, Nonlinear, and Heterogeneous Panel Estimators](panel.md).[^manual-censored][^manual-count] Centering or rescaling large continuous covariates (e.g., income in $\$10{,}000$s or hours in thousands) keeps observed Hessians well-conditioned during Tobit, truncated-normal, and NB2 optimization.[^manual-censored][^manual-truncated]

# Functions and types

## Model and diagnostic result types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`TobitModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/tobit.jl) | `struct TobitModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Type-I censored regression model storing `beta`, `sigma`, `vcov_mat`, `sigma_se`, `lower`, `upper`, left/right censoring counts, `fitted`, `residuals`, `loglik`, and `cov_type` (backward-compatible constructors default `:mle`) |
| [`TruncRegModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/tobit.jl) | `struct TruncRegModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Hausman-Wise truncated-normal regression model storing `beta`, `sigma`, `vcov_mat`, `sigma_se`, truncation bounds `lower`/`upper`, `n_truncated` (observed count inside `(lower, upper)`), `loglik`, and `cov_type` (backward-compatible constructors default `:mle`) |
| [`PoissonModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/count.jl) | `struct PoissonModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Log-link Poisson QMLE model storing `beta`, `vcov_mat`, signed-root deviance `residuals`, `fitted` means $\hat{\mu}_i$, optional `offset`, `deviance`, `null_deviance`, and `pseudo_r2` |
| [`NegBinModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/count.jl) | `struct NegBinModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Negative Binomial 2 ($\mu + \alpha\mu^2$) model storing `beta`, overdispersion `alpha`, `vcov_mat`, `alpha_se`, deviance `residuals`, `fitted`, `offset`, `deviance`, and `null_deviance` |
| [`DispersionTest`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/count.jl) | `struct DispersionTest{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Cameron-Trivedi auxiliary equidispersion test result storing quadratic `nb2` and linear `nb1` `(alpha, se, t_stat, p_value)` named tuples (two-sided `p_value`; halve for one-sided) and sample size `n` (implements `StatsAPI.nobs` and `plot_result(::DispersionTest; alpha=0.05)`) |

## Estimation, post-estimation, and `StatsAPI` functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`estimate_tobit`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/tobit.jl) | `estimate_tobit(y, X; lower=0.0, upper=Inf, dist=:normal, cov_type=:mle, clusters=nothing, varnames=nothing, max_iter=1000, tol=default_abstol(T), depvar="y") -> TobitModel{T}` | Estimate left-, right-, or two-sided Type-I censored Tobit regression (`dist` $\in \{`:normal`, `:logistic`, `:extreme_value`\}$; `cov_type` in `:mle`, `:ols`, `:hc0`, `:hc1`, `:cluster`; also dispatches on `CrossSectionData`) |
| [`estimate_truncreg`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/tobit.jl) | `estimate_truncreg(y, X; lower=0.0, upper=Inf, cov_type=:mle, clusters=nothing, varnames=nothing, max_iter=1000, tol=default_abstol(T), depvar="y") -> TruncRegModel{T}` | Estimate truncated-normal regression by MLE on observations strictly inside `(lower, upper)` (`cov_type` in `:mle`, `:ols`, `:hc0`, `:hc1`, `:cluster`; also dispatches on `CrossSectionData`) |
| [`estimate_poisson`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/count.jl) | `estimate_poisson(y, X; offset=nothing, exposure=nothing, cov_type=:hc0, varnames=nothing, clusters=nothing, max_iter=100, tol=default_abstol(T), depvar="y") -> PoissonModel{T}` | Estimate log-link Poisson QMLE via IRLS with optional `offset` or strictly positive `exposure` ($\log \text{exposure}$; `predict` also requires finite positive values) and robust `:hc0` default covariance (also dispatches on `CrossSectionData`) |
| [`estimate_negbin`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/count.jl) | `estimate_negbin(y, X; offset=nothing, exposure=nothing, cov_type=:mle, clusters=nothing, varnames=nothing, max_iter=1000, tol=default_abstol(T), depvar="y") -> NegBinModel{T}` | Estimate Negative Binomial 2 count regression jointly in $(\beta, \log \alpha)$ by MLE with optional `offset` or strictly positive `exposure` (`predict` also requires finite positive values; also dispatches on `CrossSectionData`) |
| [`test_dispersion`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/count.jl) | `test_dispersion(m::PoissonModel) -> DispersionTest{T}` | Test Poisson equidispersion ($H_0: \alpha = 0$) against NB2 ($\mu + \alpha\mu^2$) and NB1 ($\mu + \alpha\mu$) overdispersion |
| [`incidence_rate_ratio`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/count.jl) | `incidence_rate_ratio(m::Union{PoissonModel,NegBinModel}; conf_level=DEFAULT_CI_MICRO) -> OddsRatio{T}` | Compute exponentiated incidence rate ratios $\mathrm{IRR}_j = \exp(\hat{\beta}_j)$ with delta-method standard errors and log-scale confidence intervals |
| [`marginal_effects`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/count.jl) | `marginal_effects(m; conf_level=DEFAULT_CI_MICRO, ...)` (`type=:ame`, `target=:unconditional`, `at::Union{Nothing,AbstractDict}` accepting `Integer`/`AbstractString`/`Symbol` keys on binary/`TobitModel`; `n_quadrature=12` on panel choice) | Compute delta-method marginal effects (`MarginalEffects` or `MultinomialMarginalEffects`) across binary, ordered, multinomial, Tobit, count, and panel logit/probit models |
| [`deviance`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/count.jl) | `deviance(m::Union{PoissonModel,NegBinModel}) -> T` | Re-exported `StatsAPI.deviance` returning goodness-of-fit deviance $2(\ell_{\mathrm{sat}} - \ell(\hat{\beta}))$ |
| [`nulldeviance`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/count.jl) | `nulldeviance(m::Union{PoissonModel,NegBinModel}) -> T` | Re-exported `StatsAPI.nulldeviance` returning intercept-only null model deviance |
| [`nullloglikelihood`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/count.jl) | `nullloglikelihood(m::StatsAPI.RegressionModel) -> T` | Re-exported `StatsAPI.nullloglikelihood` returning intercept-only null log-likelihood across count and discrete-choice models |

# Examples

```julia
using MacroEconometricModels

# Poisson QMLE, Cameron-Trivedi overdispersion test, NegBin2, and IRRs on US counties
cnty = load_example(:us_counties)
pop  = cnty[:, "population"]
m_ps = estimate_poisson(cnty, :mfg_plants, [:log_pc_income, :unemp_rate];
                        exposure=pop, cov_type=:hc0)
report(m_ps)
report(test_dispersion(m_ps))

m_nb = estimate_negbin(cnty, :mfg_plants, [:log_pc_income, :unemp_rate]; exposure=pop)
report(m_nb)
report(incidence_rate_ratio(m_nb))
report(marginal_effects(m_nb))
```

# See also

* [Linear Regression, Instrumental Variables, and Sample Selection](linear-iv.md) - `HeckmanModel` two-step and FIML incidental-truncation estimators and shared `MarginalEffects`/`OddsRatio` structs.
* [Binary, Ordered, Multinomial, and Rational-Inattention Discrete Choice](discrete-choice.md) - Binary, ordered, and multinomial discrete-choice models sharing `marginal_effects` and `nullloglikelihood`.
* [Static, Dynamic, IV, Nonlinear, and Heterogeneous Panel Estimators](panel.md) - Panel binary-choice models supporting quadrature-averaged `marginal_effects`.
* [Typed Data Containers](../data/containers.md) - `CrossSectionData` dispatch wrappers for `estimate_tobit`, `estimate_truncreg`, `estimate_poisson`, and `estimate_negbin`.

[^src-ldv]: MacroEconometricModels.jl src/regression/ldv source
[^manual-censored]: Censored Regression Models manual
[^manual-truncated]: Truncated Regression Models manual
[^manual-count]: Count Data Regression manual
[^api-regression]: Regression Econometrics API reference
