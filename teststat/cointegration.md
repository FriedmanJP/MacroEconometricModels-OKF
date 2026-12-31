---
type: Feature
title: "System, Residual, and Regime-Shift Cointegration Tests"
description: "Johansen reduced-rank trace and maximum-eigenvalue cointegration tests, Engle-Granger and Phillips-Ouliaris residual cointegration tests, Gregory-Hansen regime-shift cointegration tests, and Hansen Lc and Park added-variables confirmatory tests."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/teststat/cointegration
tags: [hypothesis-testing, cointegration, johansen, engle-granger, phillips-ouliaris, gregory-hansen, hansen-lc, vecm]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T08:59:46Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:24:20Z" }
sources:
  - id: src-coint
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/teststat/cointegration
    title: "MacroEconometricModels.jl src/teststat/cointegration source"
  - id: src-teststat-types
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl
    title: "MacroEconometricModels.jl src/teststat/types.jl source"
  - id: src-vecm-types
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/types.jl
    title: "MacroEconometricModels.jl src/multivariate/vecm/types.jl source"
  - id: src-teststat-helpers
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/helpers.jl
    title: "MacroEconometricModels.jl src/teststat/helpers.jl source"
  - id: src-core-statsapi
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/statsapi.jl
    title: "MacroEconometricModels.jl src/core/statsapi.jl source"
  - id: src-summary-refs
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/summary_refs.jl
    title: "MacroEconometricModels.jl src/reporting/summary_refs.jl source"
  - id: manual-johansen
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/johansen_cointegration.md
    title: "System Cointegration Tests manual"
  - id: manual-residual-coint
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/residual_cointegration.md
    title: "Single-Equation Cointegration Tests manual"
  - id: manual-gh
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/regime_shift_cointegration.md
    title: "Regime-Shift Cointegration Tests manual"
  - id: api-teststat
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/teststat.md
    title: "Hypothesis Testing API reference"
---

The cointegration testing suite in `src/teststat/cointegration/` tests for long-run equilibrium relationships among $I(1)$ variables across full multivariate systems, single-equation static regressions, regime-shifting equilibria, and fitted cointegrating regression models.[^src-coint][^src-teststat-types][^api-teststat] For $k$-variable systems in levels, `test_johansen(Y, p)` performs reduced-rank canonical-correlation ML estimation across all five Johansen deterministic cases (`:none`, restricted `:constant`, `:unrestricted_constant`, restricted `:trend`, and `:unrestricted_trend`), reporting sequential trace and maximum-eigenvalue statistics, MacKinnon-Haug-Michelis response-surface $p$-values, cointegrating eigenvectors $\beta$, adjustment loadings $\alpha$, and selected `rank`—feeding directly into [VECM, SVEC, and Granger Representation](../multivariate/vecm.md) (where `cointegrating_rank(vecm)` retrieves the imposed rank).[^src-vecm-types][^manual-johansen]

For single-equation cointegrating regressions $y_t = d_t'\delta + x_t'\beta + u_t$, `test_engle_granger` (residual ADF) and `test_phillips_ouliaris` (semiparametric long-run-variance-corrected $\hat{Z}_t$ and $\hat{Z}_\alpha$) test the null of **no cointegration** using MacKinnon cointegration response surfaces indexed by the total number of $I(1)$ variables $N = k + 1$ rather than univariate ADF critical values.[^src-coint][^manual-residual-coint] When an unmodeled structural break in the cointegrating intercept or slope would cause classical residual tests to under-reject, `test_gregory_hansen` scans candidate break dates across the trimmed interior of the sample under level-shift (`:const`), level-shift-with-trend (`:const_trend`), or full intercept-and-slope regime-shift (`:regime_shift`) specifications, reporting $\inf \mathrm{ADF}^*$, $\inf Z_t^*$, and $\inf Z_\alpha^*$ statistics and estimated break dates.[^manual-gh]

Complementing no-cointegration-null tests, `test_hansen_instability` (Hansen's $L_c$ Nyblom-type martingale parameter-instability statistic) and `test_park_added` (Park's $H(p, q)$ superfluous polynomial time-trends Wald statistic) take a fitted `CointRegModel` from [MIDAS and Cointegrating Regression](../timeseries/midas-cointreg.md) and test the reverse null hypothesis of **stable cointegration**, enabling confirmatory joint inference alongside Engle-Granger or Phillips-Ouliaris.[^src-coint][^manual-residual-coint] Notice that `p` in `test_johansen(Y, p)` denotes the **VAR lag order in levels** (corresponding to $p - 1$ lagged differences in VECM form), and single-equation mixed $I(0)/I(1)$ bounds testing is provided via Pesaran-Shin-Smith bounds tests in [ARDL, NARDL, and Bounds Cointegration](../timeseries/ardl.md).[^manual-johansen]

Since `v2.2.2`, column-equilibrated QR primitives (`_equilibrate_columns`, `_equilibrated_qr_log_sigma2`, `_equilibrated_qr_tstat`) stabilize the level regressions and residual ADF tests across `test_engle_granger`, `test_phillips_ouliaris` (via shared `_coint_levels_resid`), and `test_gregory_hansen` (which also floors residual long-run variance at `sigma2 * 1e-6`), while `test_hansen_instability` column-equilibrates `Zfm` and cumulative scores `f` inline.[^src-teststat-helpers][^src-coint] Exact collinear fits (`norm(resid_vec) <= 100 * eps(T) * y_scale`) and zero-variance residual series (`Sll <= 0` or `s2 <= 0` / `sigma2 <= 0`) short-circuit to statistic `-Inf` (`pvalue = 0.0`) rather than dividing by numerical noise; `StatsAPI.dof` is defined on `EngleGrangerResult` (`k`), `PhillipsOuliarisResult` (`k`), `ParkAddedResult` (`q_add`), and `HansenInstabilityResult` (`nparam`), and `refs()` supports `GregoryHansenResult`.[^src-core-statsapi][^src-summary-refs]

# Functions and types

## Result types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`JohansenResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct JohansenResult{T<:AbstractFloat} <: AbstractUnitRootTest` | System cointegration result storing `trace_stats`, `trace_pvalues`, `max_eigen_stats`, `max_eigen_pvalues`, selected `rank`, cointegrating `eigenvectors`, `adjustment`, `eigenvalues`, `deterministic`, and `lags` |
| [`EngleGrangerResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct EngleGrangerResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Two-step residual-ADF cointegration result storing left-tailed `statistic`, MacKinnon cointegration `pvalue`, `lags`, `regression`, regressor count `k`, total $I(1)$ count `N`, and `nobs` |
| [`PhillipsOuliarisResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct PhillipsOuliarisResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Semiparametric residual cointegration result storing $\hat{Z}_t$ `statistic`/`pvalue`, normalized-bias `z_alpha`/`z_alpha_pvalue`, `regression`, `kernel`, `bandwidth`, `k`, and `N` |
| [`GregoryHansenResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct GregoryHansenResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Endogenous single-break cointegration result storing minimum `adf_statistic`, `zt_statistic`, `za_statistic`, their $p$-values and break indices (`adf_break`, `zt_break`, `za_break`), and `model` (`:const`, `:const_trend`, `:regime_shift`) |
| [`HansenInstabilityResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct HansenInstabilityResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Hansen (1992) $L_c$ confirmatory cointegration-stability test result storing right-tailed `statistic`, `pvalue`, estimator `regression`, `trend`, `nparam`, `k`, and `nobs` |
| [`ParkAddedResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct ParkAddedResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Park (1990) $H(p, q)$ superfluous-trends confirmatory cointegration result storing $\chi^2(q_{\mathrm{add}})$ `statistic`, `pvalue`, `q_add`, `base_order`, `regression`, and `trend` |

## Testing and accessor functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`test_johansen`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/cointegration/johansen.jl) | `test_johansen(Y::AbstractMatrix, p::Int; trend=:constant, alpha=0.05, cv_source=:mackinnon) -> JohansenResult{T}` | Reduced-rank system cointegration test across Johansen Cases 1--5 (`trend` $\in \{`:none`, `:constant`, `:unrestricted_constant`, `:trend`, `:unrestricted_trend`\}$ or `1:5`) |
| [`test_engle_granger`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/cointegration/engle_granger.jl) | `test_engle_granger(y, X; trend=:constant, lags=:aic, max_lags=nothing) -> EngleGrangerResult{T}` (also `test_engle_granger(Y; ...)`) | Two-step residual-ADF test of $H_0$: no cointegration with $N$-variable MacKinnon response-surface $p$-values |
| [`test_phillips_ouliaris`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/cointegration/phillips_ouliaris.jl) | `test_phillips_ouliaris(y, X; trend=:constant, kernel=:bartlett, bandwidth=:auto) -> PhillipsOuliarisResult{T}` (also `test_phillips_ouliaris(Y; ...)`) | Semiparametric kernel-HAC residual cointegration test reporting both $\hat{Z}_t$ and $\hat{Z}_\alpha$ statistics |
| [`test_gregory_hansen`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/cointegration/gregory_hansen.jl) | `test_gregory_hansen(Y::AbstractMatrix; trend=:const, lags=:aic, max_lags=nothing, trim=0.15, dates=nothing) -> GregoryHansenResult{T}` | Residual cointegration test allowing an endogenous regime shift (`trend` $\in \{`:const`, `:const_trend`, `:regime_shift`\}$) |
| [`test_hansen_instability`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/cointegration/hansen_instability.jl) | `test_hansen_instability(m::CointRegModel) -> HansenInstabilityResult{T}` | Hansen $L_c$ parameter-stability test of $H_0$: stable cointegration on a fitted FMOLS/CCR/DOLS `CointRegModel` |
| [`test_park_added`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/cointegration/park_added.jl) | `test_park_added(m::CointRegModel; q_add=2, kernel=:bartlett, bandwidth=:auto) -> ParkAddedResult{T}` | Park $H(p, q)$ added-deterministic-trends Wald test of $H_0$: genuine cointegration against spurious $I(1)$ regression |
| [`cointegrating_rank`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/types.jl) | `cointegrating_rank(m::VECMModel) -> Int` | Return the imposed cointegrating rank $r$ of a fitted `VECMModel` |

# Examples

```julia
using MacroEconometricModels

den = load_example(:denmark)
y_lrm = to_vector(den, "LRM")
X_den = hcat(to_vector(den, "LRY"), to_vector(den, "IBO"), to_vector(den, "IDE"))
Y_den = hcat(y_lrm, X_den)

# System Johansen trace/max-eigenvalue test (Case 2 restricted constant, VAR lags p = 2)
report(test_johansen(Y_den, 2; trend=:constant))

# Residual Engle-Granger & Phillips-Ouliaris (H0: no cointegration) + Hansen Lc (H0: stable coint)
report(test_engle_granger(y_lrm, X_den; trend=:constant, lags=:aic))
report(test_phillips_ouliaris(y_lrm, X_den; trend=:constant, kernel=:bartlett))
cm = estimate_cointreg(y_lrm, X_den; method=:fmols, trend=:const)
report(test_hansen_instability(cm))
report(test_park_added(cm; q_add=2))
```

# See also

* [VECM, SVEC, and Granger Representation](../multivariate/vecm.md) - Vector error-correction models estimated at the rank selected by `test_johansen` and queried via `cointegrating_rank`.
* [MIDAS and Cointegrating Regression](../timeseries/midas-cointreg.md) - FMOLS, CCR, and DOLS `CointRegModel` estimators consumed by `test_hansen_instability` and `test_park_added`.
* [ARDL, NARDL, and Bounds Cointegration](../timeseries/ardl.md) - Pesaran-Shin-Smith bounds cointegration testing for mixed $I(0)/I(1)$ regressors.
* [Unit-Root, Stationarity, Variance-Ratio, and Explosive-Bubble Tests](unit-root.md) - Univariate order-of-integration pre-testing prior to cointegration analysis.
* [Panel Unit-Root, Cointegration, and Specification Tests](panel-tests.md) - Longitudinal cointegration tests (`test_pedroni`, `test_kao`, `test_westerlund`, `test_fisher_johansen`).

[^src-coint]: MacroEconometricModels.jl src/teststat/cointegration source
[^src-teststat-types]: MacroEconometricModels.jl src/teststat/types.jl source
[^src-vecm-types]: MacroEconometricModels.jl src/multivariate/vecm/types.jl source
[^src-teststat-helpers]: MacroEconometricModels.jl src/teststat/helpers.jl source
[^src-core-statsapi]: MacroEconometricModels.jl src/core/statsapi.jl source
[^src-summary-refs]: MacroEconometricModels.jl src/reporting/summary_refs.jl source
[^manual-johansen]: System Cointegration Tests manual
[^manual-residual-coint]: Single-Equation Cointegration Tests manual
[^manual-gh]: Regime-Shift Cointegration Tests manual
[^api-teststat]: Hypothesis Testing API reference
