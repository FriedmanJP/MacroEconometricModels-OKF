---
type: Feature
title: "Parameter Stability and Multiple Structural Break Tests"
description: "Known-date Chow breakpoint and forecast tests, recursive-residual CUSUM and CUSUM-of-squares paths, Andrews and Andrews-Ploberger unknown-break sup/exp/mean-Wald tests, Bai-Perron dynamic-programming multiple break dating, and factor-loading break tests."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/teststat/breaks
tags: [hypothesis-testing, structural-breaks, parameter-stability, chow-test, cusum, andrews-ploberger, bai-perron, factor-breaks]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T08:59:46Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:24:20Z" }
sources:
  - id: src-breaks
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/teststat/breaks
    title: "MacroEconometricModels.jl src/teststat/breaks source"
  - id: src-stability
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/stability.jl
    title: "MacroEconometricModels.jl src/regression/linear/stability.jl source"
  - id: src-teststat-types
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl
    title: "MacroEconometricModels.jl src/teststat/types.jl source"
  - id: src-core-statsapi
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/statsapi.jl
    title: "MacroEconometricModels.jl src/core/statsapi.jl source"
  - id: manual-stability
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/parameter_stability.md
    title: "Parameter Instability Tests manual"
  - id: manual-bai-perron
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/multiple_break_dating.md
    title: "Multiple Structural Break Dating manual"
  - id: api-teststat
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/teststat.md
    title: "Hypothesis Testing API reference"
---

The parameter-stability and structural-break suite spans `src/teststat/breaks/` and `src/regression/linear/stability.jl`, covering pre-specified break dates, continuous recursive-residual monitoring, unknown single-break supremum/average functionals, globally optimal multiple-break segmentation, and high-dimensional factor-loading instability.[^src-breaks][^src-stability][^src-teststat-types][^api-teststat] On a fitted OLS `RegModel` from [Linear Regression, Instrumental Variables, and Sample Selection](../regression/linear-iv.md), `test_chow` evaluates either the multi-regime subsample breakpoint $F$-test (`type=:breakpoint`, accepting one or multiple sorted break indices) or the out-of-sample predictive-failure $F$-test (`type=:forecast`, valid even when the post-break window has fewer than $k$ observations), while `test_cusum` and `test_cusumsq` compute Brown-Durbin-Evans recursive-residual CUSUM and CUSUM-of-squares trajectories and critical corridors (`StabilityResult`).[^src-stability][^manual-stability]

When the candidate break date is unknown *a priori*, `test_andrews` scans trimmed interior split fractions $\pi \in [\pi_0, 1 - \pi_0]$ to form Andrews (1993) `:supwald` / `:suplr` / `:suplm` and Andrews-Ploberger (1994) `:expwald` / `:explr` / `:explm` / `:meanwald` / `:meanlr` / `:meanlm` statistics with Hansen (1997) non-standard asymptotic $p$-values (`AndrewsResult`).[^src-breaks][^manual-stability] For multiple unknown regime shifts ($m = 1, \dots, M$), `test_bai_perron` runs the Bai-Perron (1998, 2003) $O(T^2)$ dynamic-programming global sum-of-squared-residuals partition, reporting $\sup F_T(\ell)$ tests against zero breaks, sequential $\sup F_T(\ell + 1 \mid \ell)$ tests, BIC and Liu-Wu-Zidek (`:lwz`) break-count selection, regime-specific slope estimates and standard errors, and symmetric Picard/Bai (1997) break-date confidence intervals (clipped to $[1, n]$) (`BaiPerronResult`).[^manual-bai-perron]

In large macroeconomic panels modeled via [Static, Dynamic, Generalized, and Quantile Factor Models & Growth-at-Risk](../multivariate/factors.md), `test_factor_break` detects structural instability in factor loadings or factor dimension using Breitung-Eickmeier (2011) pooled loading-break LM tests (`:breitung_eickmeier`), Chen-Dolado-Gonzalo (2014) big-break factor-regression tests (`:chen_dolado_gonzalo`, requiring no pre-specified factor count $r$), or Han-Inoue (2015) second-moment sup-Wald tests (`:han_inoue`).[^src-breaks][^manual-stability] Since `v2.2.2`, `test_andrews` equilibrates `y` and `X` columns by `maximum(abs, ...)` and `test_bai_perron` column-equilibrates `X` across Givens-QR SSR, DP segmentation, and Bai break-date CIs (rescaling `regime_coefs` and `regime_ses` back to original units); `test_chow` excludes collinearly omitted columns (`m.omitted`); `StatsAPI.nobs` (`r.n`) and `StatsAPI.dof` (`r.k`) are defined on `StabilityResult`; and `test_factor_break` forwards optional `seed::Union{Integer,Nothing}=nothing` and `rng::Random.AbstractRNG=Random.default_rng()` (accepting `nsim >= 0` in `:han_inoue` so explicit `nsim=0` keeps the analytic Andrews null, while `:chen_dolado_gonzalo` accepts and ignores `nsim`/`nboot`/`seed`/`rng`).[^src-breaks][^src-stability][^src-core-statsapi] Never pass a break date discovered by visually inspecting the series or maximizing an $F$-sequence into `test_chow`, whose standard $F$ critical values are severely oversized under endogenous date mining; use `test_andrews` or `test_bai_perron` instead, and render CUSUM corridors or Bai-Perron segmentations via `plot_result` in [Visualization Engine (`plot_result`)](../infrastructure/plotting.md).[^manual-stability][^manual-bai-perron]

# Functions and types

## Result types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`StabilityResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/types.jl) | `struct StabilityResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Recursive-residual stability trajectory (`kind` $\in \{`:cusum`, `:cusumsq`\}$) storing `tindex`, `stat_path`, `upper`/`lower` critical boundaries, `crossed`, `first_crossing`, and `recursive_resid` |
| [`AndrewsResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct AndrewsResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Unknown single-break result storing `statistic`, Hansen `pvalue`, argmax `break_index` and `break_fraction`, `test_type`, full `stat_sequence`, `trimming`, and optional `dates` |
| [`BaiPerronResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct BaiPerronResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Multiple-break dating result storing selected `n_breaks`, `break_dates`, `break_cis`, `regime_coefs`/`regime_ses`, `supf_stats`/`supf_pvalues`, `sequential_stats`, and `bic_values`/`lwz_values` |
| [`FactorBreakResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct FactorBreakResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Factor-loading break test result storing `statistic`, `pvalue`, estimated `break_date`, `method`, `n_factors`, `nobs`, `n_vars`, optional per-series break stats, and `dates` |

## Testing functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`test_chow`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/stability.jl) | `test_chow(m::RegModel, break_index; type=:breakpoint, alpha=0.05) -> RegDiagnosticResult{T}` | Chow (1960) known-date structural-change $F$-test (`:breakpoint` for single or vector break dates; `:forecast` for out-of-sample predictive failure) |
| [`test_cusum`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/stability.jl) | `test_cusum(m::RegModel; alpha=0.05) -> StabilityResult{T}` | Brown-Durbin-Evans cumulative sum of recursive residuals test for systematic parameter drift |
| [`test_cusumsq`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/stability.jl) | `test_cusumsq(m::RegModel; alpha=0.05) -> StabilityResult{T}` | Brown-Durbin-Evans cumulative sum of squared recursive residuals test for variance or episodic parameter instability |
| [`test_andrews`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/breaks/andrews.jl) | `test_andrews(y, X; test=:supwald, trimming=0.15, dates=nothing) -> AndrewsResult{T}` | Unknown single-break parameter instability test (`test` $\in \{`:supwald`, `:suplr`, `:suplm`, `:expwald`, `:explr`, `:explm`, `:meanwald`, `:meanlr`, `:meanlm`\}$) |
| [`test_bai_perron`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/breaks/bai_perron.jl) | `test_bai_perron(y, X; max_breaks=5, trimming=0.15, criterion=:bic, conf_level=DEFAULT_CI_MACRO, dates=nothing) -> BaiPerronResult{T}` | Globally optimal dynamic-programming multiple structural break estimation and testing (`criterion` $\in \{`:bic`, `:lwz`\}$) |
| [`test_factor_break`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/breaks/factor_break.jl) | `test_factor_break(X, r; method=:breitung_eickmeier, dates=nothing, kwargs...)` (also `(fm::FactorModel; ...)` and `(X; method=:chen_dolado_gonzalo, ...)`) | Test factor-loading stability in high-dimensional panels via `:breitung_eickmeier`, `:chen_dolado_gonzalo`, or `:han_inoue` |

# Examples

```julia
using MacroEconometricModels

# Multiple break dating and unknown single-break sup-Wald on annual Nile River flow
y_nile = to_vector(load_example(:nile))
X_nile = ones(length(y_nile), 1)
nile_dates = [string(1870 + t) for t in 1:length(y_nile)]

report(test_andrews(y_nile, X_nile; test=:supwald, trimming=0.15, dates=nile_dates))
report(test_bai_perron(y_nile, X_nile; max_breaks=3, criterion=:bic, dates=nile_dates))

# Known-date Chow test and recursive-residual CUSUM / CUSUMSQ on fitted RegModel
m_nile = estimate_reg(y_nile, X_nile; varnames=["const"])
report(test_chow(m_nile, 28; type=:breakpoint))
report(test_cusum(m_nile))
report(test_cusumsq(m_nile))
```

# See also

* [Linear Regression, Instrumental Variables, and Sample Selection](../regression/linear-iv.md) - `RegModel` and `recursive_residuals` underlying `test_chow`, `test_cusum`, and `test_cusumsq`.
* [Unit-Root, Stationarity, Variance-Ratio, and Explosive-Bubble Tests](unit-root.md) - Break-robust unit-root tests (`test_za`, `test_adf_2break`, `test_lm_unitroot`, `test_fourier_adf`).
* [System, Residual, and Regime-Shift Cointegration Tests](cointegration.md) - Gregory-Hansen regime-shift cointegration (`test_gregory_hansen`) and Hansen $L_c$ cointegration stability (`test_hansen_instability`).
* [Static, Dynamic, Generalized, and Quantile Factor Models & Growth-at-Risk](../multivariate/factors.md) - `FactorModel` objects accepted directly by `test_factor_break`.
* [ARCH, GARCH, EGARCH, GJR-GARCH, APARCH, CGARCH, and GARCH-MIDAS](../timeseries/garch.md) - Nyblom volatility MLE parameter-constancy diagnostics (`test_nyblom`).

[^src-breaks]: MacroEconometricModels.jl src/teststat/breaks source
[^src-stability]: MacroEconometricModels.jl src/regression/linear/stability.jl source
[^src-teststat-types]: MacroEconometricModels.jl src/teststat/types.jl source
[^src-core-statsapi]: MacroEconometricModels.jl src/core/statsapi.jl source
[^manual-stability]: Parameter Instability Tests manual
[^manual-bai-perron]: Multiple Structural Break Dating manual
[^api-teststat]: Hypothesis Testing API reference
