---
type: Feature
title: "ARCH, GARCH, Long-Memory, and GARCH-MIDAS Volatility Models"
description: "Model symmetric, asymmetric, integrated, component, power, fractionally integrated, and mixed-frequency conditional return volatility with QML sandwich inference, stability diagnostics, and variance forecasting."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/volatility/garch
tags: [time-series, volatility, arch, garch, egarch, gjr-garch, figarch, garch-midas, qmle]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:01:01Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:23:03Z" }
sources:
  - id: src-garch
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/volatility/garch
    title: "MacroEconometricModels.jl src/timeseries/volatility/garch source"
  - id: src-arch
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/timeseries/volatility/arch
    title: "MacroEconometricModels.jl src/timeseries/volatility/arch source"
  - id: manual-garch
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/arch_garch.md
    title: "Standard GARCH Models manual"
  - id: manual-asym-garch
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/asymmetric_garch.md
    title: "Asymmetric GARCH Models manual"
  - id: manual-lm-garch
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/long_memory_garch.md
    title: "Long-Memory Volatility Models manual"
  - id: manual-garch-midas
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/timeseries/garch_midas.md
    title: "GARCH-MIDAS Models manual"
  - id: api-timeseries
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/timeseries.md
    title: "Univariate Time Series API reference"
---

The univariate conditional-volatility suite models return clustering, leverage asymmetry, long-memory persistence, and macro-driven low-frequency variance trends across ten concrete subtypes of `AbstractVolatilityModel`.[^src-arch][^src-garch][^api-timeseries] Short-memory specifications span Engle's `ARCH(q)` (`estimate_arch`), Bollerslev's `GARCH(p, q)` (`estimate_garch`), Nelson's log-variance `EGARCH(p, q)` (`estimate_egarch`, skipping pre-sample news lags `t - i < 1` with zero news contribution in both filtering and forecasting), and Glosten-Jagannathan-Runkle `GJR-GARCH(p, q)` (`estimate_gjr_garch`), with `GARCH`, `EGARCH`, and `GJR-GARCH` supporting Gaussian (`:normal`), Student-`t` (`:student_t`), and Generalized Error Distribution (`:ged`) innovation likelihoods.[^src-arch][^src-garch][^manual-garch][^manual-asym-garch] Structural extensions add unit-persistence `IGARCH(p, q)` (`estimate_igarch`, parameterized on an overflow-safe max-shifted multinomial-logit simplex so `w_i >= 0` and `sum(alpha) + sum(beta) == 1`), Engle-Lee permanent/transitory `CGARCH(1, 1)` (`estimate_cgarch` and `component_variances`, enforcing `rho > alpha + beta`), and Ding-Granger-Engle `APARCH(p, q)` (`estimate_aparch`, nesting GARCH, GJR-GARCH, and Zakoian's TARCH via `fix_delta` / `fix_gamma`).[^src-garch][^manual-asym-garch]

For hyperbolic volatility decay, `estimate_figarch` fits Baillie-Bollerslev-Mikkelsen `FIGARCH(p, d, q)` models (`d in (0, 1)`) via truncated `ARCH(infinity)` convolution of fractional-difference weights (warning rather than throwing if truncated `lambda`-weights violate non-negativity, tracked in `n_neg_lambda`), while `estimate_fiegarch` fits Bollerslev-Mikkelsen stationary `FIEGARCH(p, d, q)` models (`d in (0, 0.5)`) on unconstrained log-variance; both scale finite-difference score steps as `max(T(1e-5), cbrt(eps(T)))` and L-BFGS tolerances as `g_tol=default_abstol(T)` and `f_reltol=max(T(1e-11), T(100) * eps(T))`.[^src-garch][^manual-lm-garch] Linking daily or monthly asset volatility to macroeconomic fundamentals, `estimate_garch_midas` implements Engle-Ghysels-Sohn multiplicative `sigma^2_{i,t} = tau_t * g_{i,t}` models driven by exogenous low-frequency covariates (`rv=:macro`, sharing Beta lag weights with [MIDAS and Single-Equation Cointegrating Regressions](midas-cointreg.md)) or realized variance (`rv=:realized`) on `:fixed` calendar blocks or `:rolling` windows (`span=:rolling` ignores `rv` and always uses trailing rolling realized variance), aligning stored `GARCHMIDASModel.dates` to the post-burnin retained indices `ret_idx`.[^src-garch][^manual-garch-midas]

Every frequentist estimator rejects constant or zero/non-finite-variance series (`var <= floatmin(T)` or `!isfinite(var)`) with an `ArgumentError` (checking both `r` and retained `r[ret_idx]` in `estimate_garch_midas`), uses two-stage Nelder-Mead plus L-BFGS optimization, and computes Bollerslev-Wooldridge QML sandwich covariances `H^{-1} (S' S) H^{-1}` (`stderror(m; cov_type=:robust)` or `:hessian`; cached in `param_vcov` on all nine GARCH-family structs and recomputed on demand for `ARCHModel`, promoting sub-`Float64` models such as `Float32` to `Float64` for Hessians, score Jacobians, and delta-method transforms, and returning `NaN` rather than `0` for negative or non-finite variance diagonals).[^src-arch][^src-garch] Under `StatsAPI`, `fitted` returns `m.fitted` directly on `ARCHModel` and the eight GARCH-family models and `fill(m.mu, length(m.ret_idx))` on `GARCHMIDASModel` (whereas `predict` returns `conditional_variance`), and `report`/tidy tables route all ten volatility models through `StatsAPI.coefnames`/`coef`/`stderror` (giving `ARCHModel` populated QML SEs).[^src-arch][^src-garch] All ten models support `persistence`, Engle-Ng `test_sign_bias`, Nyblom-Hansen `test_nyblom`, `report`, `plot_result` (including `GARCHMIDASForecast`, `SignBiasTestResult`, and `NyblomTestResult`), and `forecast` (`VolatilityForecast` for the nine simulated models with `conf_level=DEFAULT_CI_MACRO, n_sim=10000`, carrying `default_ci_level(fc) == Float64(fc.conf_level)`, or point-only `GARCHMIDASForecast` from `forecast(m, h)` for `GARCHMIDASModel`), while `halflife` excludes `FIGARCHModel`/`FIEGARCHModel`, `unconditional_variance` excludes `FIGARCHModel`/`FIEGARCHModel`/`GARCHMIDASModel`, and `news_impact_curve` covers nine models (`ARCHModel` plus the eight GARCH-family models, excluding `GARCHMIDASModel` and `SVModel`).[^src-arch][^src-garch] Caveats: `IGARCHModel` has `unconditional_variance(m) == Inf`, `EGARCHModel` with `dist=:student_t` returns `unconditional_variance(m) == Inf` whenever any `alpha` or `gamma` is non-zero (Nelson 1991 Theorem 2.1: power-law Student-`t` innovations lack a finite MGF), `FIGARCH`/`FIEGARCH` `trunc_lag` defaults to `1000` because fractional weights decay slowly (`i^{-1-d}`), and multivariate conditional-covariance extensions (`CCC`, `DCC`, `BEKK`) live in [Multivariate GARCH Models](../multivariate/mgarch.md) while latent-state Bayesian volatility lives in [Bayesian Stochastic Volatility Models](sv.md).[^src-garch][^manual-lm-garch]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [ARCHModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/arch/types.jl) | `ARCHModel{T<:AbstractFloat} <: AbstractVolatilityModel` (`y`, `q`, `mu`, `omega`, `alpha`, `conditional_variance`, `standardized_residuals`, `residuals`, `fitted`, `loglik`, `aic`, `bic`, `method`, `converged`, `iterations`, `dates`) | Engle (1982) `ARCH(q)` model container |
| [GARCHModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/types.jl) | `GARCHModel{T<:AbstractFloat} <: AbstractVolatilityModel` (`y`, `p`, `q`, `mu`, `omega`, `alpha`, `beta`, `conditional_variance`, `standardized_residuals`, `residuals`, `fitted`, `loglik`, `aic`, `bic`, `method`, `converged`, `iterations`, `param_vcov`, `dist`, `shape`, `dates`) | Bollerslev (1986) `GARCH(p, q)` model container |
| [EGARCHModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/types.jl) | `EGARCHModel{T<:AbstractFloat} <: AbstractVolatilityModel` (`y`, `p`, `q`, `mu`, `omega`, `alpha`, `gamma`, `beta`, `...`, `param_vcov`, `dist`, `shape`, `dates`) | Nelson (1991) exponential log-variance `EGARCH(p, q)` container |
| [GJRGARCHModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/types.jl) | `GJRGARCHModel{T<:AbstractFloat} <: AbstractVolatilityModel` (`y`, `p`, `q`, `mu`, `omega`, `alpha`, `gamma`, `beta`, `...`, `param_vcov`, `dist`, `shape`, `dates`) | Glosten-Jagannathan-Runkle (1993) threshold `GJR-GARCH(p, q)` container |
| [IGARCHModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/types.jl) | `IGARCHModel{T<:AbstractFloat} <: AbstractVolatilityModel` (`y`, `p`, `q`, `mu`, `omega`, `alpha`, `beta`, `...`, `param_vcov`, `dates`) | Engle-Bollerslev (1986) unit-persistence `IGARCH(p, q)` container (`sum(alpha) + sum(beta) == 1`) |
| [CGARCHModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/types.jl) | `CGARCHModel{T<:AbstractFloat} <: AbstractVolatilityModel` (`y`, `mu`, `omega`, `rho`, `phi`, `alpha`, `beta`, `permanent`, `transitory`, `conditional_variance`, `...`) | Engle-Lee (1999) permanent/transitory Component-GARCH(1,1) container |
| [APARCHModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/types.jl) | `APARCHModel{T<:AbstractFloat} <: AbstractVolatilityModel` (`y`, `p`, `q`, `mu`, `omega`, `alpha`, `gamma`, `beta`, `delta`, `sigma_delta`, `...`, `fixed_delta`, `fixed_gamma`, `n_params`, `...`) | Ding-Granger-Engle (1993) Asymmetric Power `APARCH(p, q)` container |
| [FIGARCHModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/types.jl) | `FIGARCHModel{T<:AbstractFloat} <: AbstractVolatilityModel` (`y`, `p`, `q`, `mu`, `omega`, `phi`, `beta`, `d`, `lambda`, `...`, `truncation`, `n_neg_lambda`, `...`, `param_vcov`, `dates`) | Baillie-Bollerslev-Mikkelsen (1996) long-memory `FIGARCH(p, d, q)` container |
| [FIEGARCHModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/types.jl) | `FIEGARCHModel{T<:AbstractFloat} <: AbstractVolatilityModel` (`y`, `p`, `q`, `mu`, `omega`, `theta`, `gamma`, `phi`, `beta`, `d`, `psi`, `...`, `truncation`, `...`, `param_vcov`, `dates`) | Bollerslev-Mikkelsen (1996) long-memory log-variance `FIEGARCH(p, d, q)` container |
| [GARCHMIDASModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/types.jl) | `GARCHMIDASModel{T<:AbstractFloat} <: AbstractVolatilityModel` (`y`, `x_lf`, `mu`, `alpha`, `beta`, `m_const`, `theta`, `w`, `weights`, `tau`, `g`, `conditional_variance`, `ret_idx`, `...`, `variance_ratio`, `K`, `m`, `n_blocks`, `rv`, `span`, `...`, `dates`) | Engle-Ghysels-Sohn (2013) mixed-frequency `GARCH-MIDAS` container (`dates` aligned to `ret_idx`) |
| [VolatilityForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/arch/types.jl) | `VolatilityForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` (`forecast`, `ci_lower`, `ci_upper`, `se`, `horizon`, `conf_level`, `model_type`, `dates`) | Conditional-variance forecast container with simulated quantile intervals |
| [GARCHMIDASForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/types.jl) | `GARCHMIDASForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` (`forecast`, `long_run`, `short_run`, `horizon`, `dates`) | Out-of-sample `tau * g` variance forecast splitting `long_run` and `short_run` paths (plotted via `plot_result`) |
| [SignBiasTestResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/diagnostics.jl) | `SignBiasTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` (`sign_bias`, `sign_bias_t`, `sign_bias_p`, `neg_size_t`, `neg_size_p`, `pos_size_t`, `pos_size_p`, `joint_statistic`, `joint_pvalue`, `dof`) | Engle-Ng (1993) sign-bias and size-bias LM diagnostic result (supports `plot_result(; alpha=0.05, ...)`) |
| [NyblomTestResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/diagnostics.jl) | `NyblomTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` (`individual`, `joint`, `k`, `cv_individual`, `cv_joint`, `param_names`) | Nyblom (1989) / Hansen (1992) parameter-stability score test result (supports `plot_result`) |
| [estimate_arch](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/arch/estimation.jl) | `estimate_arch(y, q; method=:mle, max_iter=500, dates=nothing) -> ARCHModel` | Estimate an `ARCH(q)` model by QML |
| [estimate_garch](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/estimation.jl) | `estimate_garch(y, p=1, q=1; method=:mle, dist=:normal, max_iter=1000, dates=nothing) -> GARCHModel` | Estimate a `GARCH(p, q)` model under `:normal`, `:student_t`, or `:ged` innovations |
| [estimate_egarch](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/estimation.jl) | `estimate_egarch(y, p=1, q=1; method=:mle, dist=:normal, max_iter=1000, dates=nothing) -> EGARCHModel` | Estimate an `EGARCH(p, q)` log-variance model |
| [estimate_gjr_garch](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/estimation.jl) | `estimate_gjr_garch(y, p=1, q=1; method=:mle, dist=:normal, max_iter=1000, dates=nothing) -> GJRGARCHModel` | Estimate a threshold `GJR-GARCH(p, q)` model |
| [estimate_igarch](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/estimation.jl) | `estimate_igarch(y, p=1, q=1; method=:mle, max_iter=1000, dates=nothing) -> IGARCHModel` | Estimate a unit-persistence `IGARCH(p, q)` model via simplex logits |
| [estimate_cgarch](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/estimation.jl) | `estimate_cgarch(y; method=:mle, max_iter=1000, dates=nothing) -> CGARCHModel` | Estimate an Engle-Lee Component-GARCH(1,1) model (`rho > alpha + beta`) |
| [estimate_aparch](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/estimation.jl) | `estimate_aparch(y, p=1, q=1; fix_delta=nothing, fix_gamma=nothing, method=:mle, max_iter=1500, dates=nothing) -> APARCHModel` | Estimate an `APARCH(p, q)` model with free or fixed power `delta` and leverage `gamma` |
| [estimate_figarch](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/figarch.jl) | `estimate_figarch(r, p=1, q=1; d0=0.4, trunc_lag=1000, dist=:normal, max_iter=1000, dates=nothing) -> FIGARCHModel` | Estimate a fractionally integrated `FIGARCH(p, d, q)` model by Gaussian QMLE |
| [estimate_fiegarch](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/figarch.jl) | `estimate_fiegarch(r, p=1, q=1; d0=0.4, trunc_lag=1000, dist=:normal, max_iter=1000, dates=nothing) -> FIEGARCHModel` | Estimate a stationary `FIEGARCH(p, d, q)` model (`d in (0, 0.5)`) by Gaussian QMLE |
| [estimate_garch_midas](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/midas.jl) | `estimate_garch_midas(r, x_lf; K=12, m, rv=:macro, span=:fixed, max_iter=1000, dates=nothing) -> GARCHMIDASModel` (also `estimate_garch_midas(r; K=12, m, rv=:realized, span=:fixed, ...)`) | Estimate a mixed-frequency `GARCH-MIDAS` model driven by macro or realized variance (`span=:rolling` ignores `rv`) |
| [arch_order](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/arch/types.jl) | `arch_order(m::AbstractVolatilityModel) -> Int` | Return ARCH lag order `q` |
| [garch_order](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/types.jl) | `garch_order(m::AbstractVolatilityModel) -> Int` | Return GARCH lag order `p` |
| [persistence](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/types.jl) | `persistence(m::AbstractVolatilityModel) -> AbstractFloat` | Return volatility persistence (`sum(alpha)+sum(beta)`, `sum(beta)` for EGARCH, `rho` for CGARCH, `d` for FIGARCH/FIEGARCH) |
| [halflife](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/arch/types.jl) | `halflife(m::AbstractVolatilityModel) -> AbstractFloat` | Return shock half-life `log(0.5) / log(persistence(m))` (`Inf` if `<= 0` or `>= 1`) |
| [unconditional_variance](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/arch/types.jl) | `unconditional_variance(m::AbstractVolatilityModel) -> AbstractFloat` | Return long-run unconditional variance (`Inf` for `IGARCHModel` and for `:student_t` `EGARCHModel` with any non-zero `alpha`/`gamma`; exact Gaussian MGF adjustment for `:normal` `EGARCHModel`, Jensen adjustments for `:ged` `EGARCHModel` and `delta != 2` `APARCHModel`) |
| [component_variances](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/types.jl) | `component_variances(m::CGARCHModel) -> NamedTuple` | Return `(permanent, transitory, total)` variance vectors of a `CGARCHModel` |
| [news_impact_curve](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/diagnostics.jl) | `news_impact_curve(m; range=(-3.0, 3.0), n_points=200) -> NamedTuple` | Evaluate `(shocks, variance)` mapping `varepsilon_{t-1}` to `sigma^2_t` around unconditional variance (`ARCHModel` plus eight GARCH-family models; excludes `GARCHMIDASModel` and `SVModel`) |
| [test_sign_bias](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/diagnostics.jl) | `test_sign_bias(z_or_model) -> SignBiasTestResult` | Engle-Ng (1993) sign-bias, negative/positive size-bias, and joint `chi^2(3)` test |
| [test_nyblom](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/timeseries/volatility/garch/diagnostics.jl) | `test_nyblom(m::AbstractVolatilityModel) -> NyblomTestResult` | Nyblom-Hansen score test for martingale parameter instability |

# Examples

```julia
using MacroEconometricModels

frb = load_example(:frb_daily)
r_dts = dates(frb)[2:end]
r_jpy = 100.0 .* diff(log.(frb[:, "DEXJPUS"]))

# Student-t GJR-GARCH(1,1) with Bollerslev-Wooldridge QML SEs, diagnostics, and forecast
m_gjr = estimate_gjr_garch(r_jpy, 1, 1; dist=:student_t, dates=r_dts)
report(m_gjr)
report(test_sign_bias(m_gjr))
report(test_nyblom(m_gjr))

fc_gjr = forecast(m_gjr, 10; n_sim=2000, seed=42)
report(fc_gjr)

# Realized-variance GARCH-MIDAS (22 trading days per monthly block, K=12 lags)
m_gm = estimate_garch_midas(r_jpy; K=12, m=22, rv=:realized, span=:fixed)
report(m_gm)
```

# See also

* [Bayesian Stochastic Volatility Models](sv.md) - models log-variance as an unobserved latent AR(1) state via MCMC Gibbs sampling (`estimate_sv`).
* [Multivariate GARCH Models](../multivariate/mgarch.md) - extends conditional heteroskedasticity to dynamic conditional covariance matrices (`estimate_ccc`, `estimate_dcc`, `estimate_bekk`).
* [MIDAS and Single-Equation Cointegrating Regressions](midas-cointreg.md) - provides the Beta MIDAS weighting kernel shared by `estimate_garch_midas`.
* [Residual and Specification Diagnostics](../teststat/diagnostics.md) - supplies `test_arch_lm` and `test_ljung_box_squared` conditional-heteroskedasticity checks.

[^src-garch]: MacroEconometricModels.jl src/timeseries/volatility/garch source
[^src-arch]: MacroEconometricModels.jl src/timeseries/volatility/arch source
[^manual-garch]: Standard GARCH Models manual
[^manual-asym-garch]: Asymmetric GARCH Models manual
[^manual-lm-garch]: Long-Memory Volatility Models manual
[^manual-garch-midas]: GARCH-MIDAS Models manual
[^api-timeseries]: Univariate Time Series API reference
