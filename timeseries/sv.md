---
type: Feature
title: "Bayesian Stochastic Volatility Models"
description: "Estimate latent autoregressive log-volatility models with Gaussian or Student-t innovations and return-volatility leverage via Kim-Shephard-Chib and Omori mixture Gibbs sampling."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5b436053/src/timeseries/volatility/sv
tags: [time-series, volatility, stochastic-volatility, bayesian, mcmc, gibbs-sampler, ffbs]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:15:00Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
sources:
  - id: src-sv
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5b436053/src/timeseries/volatility/sv
    title: "MacroEconometricModels.jl src/timeseries/volatility/sv source"
  - id: manual-sv
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/docs/src/timeseries/stochastic_volatility.md
    title: "Stochastic Volatility Models manual"
  - id: api-timeseries
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/docs/src/api/timeseries.md
    title: "Univariate Time Series API reference"
---

Bayesian stochastic volatility modeling treats conditional log-variance `h_t = ln sigma^2_t` as an unobserved autoregressive latent process `h_t = mu + phi (h_{t-1} - mu) + sigma_eta eta_t` with its own innovation shock `eta_t`, decoupling variance dynamics from deterministic functions of past squared returns.[^src-sv][^manual-sv] `estimate_sv` transforms squared observations via `y^*_t = ln(y_t^2 + 10^{-5})` and runs the Kim-Shephard-Chib (1998) blocked Gibbs sampler augmented with the Omori, Chib, Shephard, and Nakajima (2007) ten-component Gaussian mixture approximation to `ln chi^2_1`.[^src-sv][^manual-sv] Conditional on discrete mixture indicators `s_{1:T}`, the entire latent log-volatility path `h_{1:T}` is drawn jointly in `O(T)` time via pre-allocated Forward-Filtering Backward-Sampling (FFBS).[^src-sv]

`estimate_sv` supports three structural configurations that can be combined freely: standard Gaussian innovations (`dist=:normal`), heavy-tailed Student-`t` return innovations (`dist=:student_t`, transforming `y^*_t = ln(lambda_t y_t^2 + 10^{-5})` with Gamma precision scale-mixture variables `lambda_{1:T}`—conjugate when `leverage=false`, with an independence-MH leverage-transition correction when `leverage=true`—and log-normal Metropolis-Hastings updates for degrees of freedom `nu > 2`), and return-volatility leverage (`leverage=true`, using Omori et al.'s exact correlated bivariate mixture FFBS and `atanh(rho)` Metropolis-Hastings updates for `rho in (-1, 1)`).[^src-sv][^manual-sv] Post-burn-in draws automatically undergo split-`Rhat` and effective-sample-size MCMC health checks, and passing `seed=` attaches a `ReproManifest` from [Core Runtime, Serialization, and Provenance](../infrastructure/core-runtime.md) for deterministic `reproduce(sv)` replay.[^src-sv][^manual-sv]

`SVModel` subtypes `AbstractVolatilityModel` alongside [ARCH, GARCH, Long-Memory, and GARCH-MIDAS Volatility Models](garch.md), implementing `StatsAPI` (`coef` posterior means, `stderror` posterior standard deviations, `vcov` posterior covariance, `residuals`, `predict`, `nobs`), `persistence(sv) == mean(sv.phi_post)`, `unconditional_variance(sv) == exp(mu + sigma_eta^2 / (2 * (1 - phi^2)))` evaluated at the posterior means (or `Inf` when `|phi| >= 1`), `test_sign_bias`, `test_arch_lm`, `test_ljung_box_squared`, `report(sv; conf_level=..., repro=...)`, `plot_result`, and posterior predictive `forecast(sv, h)` returning `VolatilityForecast`.[^src-sv][^api-timeseries] Caveat: calling `test_nyblom` on an `SVModel` raises an `ArgumentError` because Nyblom-Hansen stability testing requires frequentist per-observation MLE score contributions.[^src-sv]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [SVModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/timeseries/volatility/sv/types.jl) | `SVModel{T<:AbstractFloat} <: AbstractVolatilityModel` (`y`, `h_draws`, `mu_post`, `phi_post`, `sigma_eta_post`, `volatility_mean`, `volatility_quantiles`, `quantile_levels`, `dist`, `leverage`, `n_samples`, `rho_post`, `nu_post`, `dates`, `manifest`) | Posterior container storing MCMC parameter draws, latent `h_draws` (`n_samples x T_obs`), and posterior volatility summaries |
| [estimate_sv](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5b436053/src/timeseries/volatility/sv/estimation.jl) | `estimate_sv(y; n_draws=2000, burnin=1000, dist=:normal, leverage=false, quantiles=DEFAULT_QUANTILES_MACRO, dates=nothing, seed=nothing, rng=Random.default_rng()) -> SVModel` | Estimate a Gaussian, Student-`t`, and/or leverage stochastic volatility model via 10-component KSC/Omori FFBS Gibbs sampling |

# Examples

```julia
using MacroEconometricModels

qd = load_example(:fred_qd)
qd_p = qd["1960Q1" => "2019Q4", ["GDPCTPI"]]
dpi = diff(400.0 .* diff(log.(qd_p[:, 1])))
dpi_dts = dates(qd_p)[3:end]

# Student-t stochastic volatility with leverage and reproducible provenance seed
sv = estimate_sv(dpi; n_draws=4000, burnin=1000, dist=:student_t,
                 leverage=true, dates=dpi_dts, seed=103)
report(sv; conf_level=0.68)

fc_sv = forecast(sv, 6; seed=104)
report(fc_sv)
```

# See also

* [ARCH, GARCH, Long-Memory, and GARCH-MIDAS Volatility Models](garch.md) - defines `VolatilityForecast`, `persistence`, `unconditional_variance`, and `test_sign_bias` shared by `SVModel`.
* [Linear-Gaussian State-Space and Unobserved Components Models](statespace.md) - provides frequentist Kalman filtering and Durbin-Koopman simulation smoothing for linear-Gaussian latent-state models.
* [Residual and Specification Diagnostics](../teststat/diagnostics.md) - supplies `test_arch_lm` and `test_ljung_box_squared` diagnostics supported on `SVModel` standardized residuals.
* [Core Runtime, Serialization, and Provenance](../infrastructure/core-runtime.md) - implements `ReproManifest` and `reproduce` for seeded MCMC runs.

[^src-sv]: MacroEconometricModels.jl src/timeseries/volatility/sv source
[^manual-sv]: Stochastic Volatility Models manual
[^api-timeseries]: Univariate Time Series API reference
