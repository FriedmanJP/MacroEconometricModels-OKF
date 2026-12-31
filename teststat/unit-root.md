---
type: Feature
title: "Unit-Root, Stationarity, Variance-Ratio, and Explosive-Bubble Tests"
description: "Classical, GLS-detrended, break-robust, Fourier, and seasonal HEGY unit-root and stationarity tests, Lo-MacKinlay and Wright variance-ratio tests, Phillips-Wu-Yu and Phillips-Shi-Yu SADF/GSADF explosive-bubble dating, and VAR companion-matrix stability summaries."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/teststat/unitroot
tags: [hypothesis-testing, unit-root, stationarity, adf, kpss, dfgls, zivot-andrews, fourier-adf, hegy, variance-ratio, gsadf, bubbles]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T08:59:46Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:27:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:24:20Z" }
sources:
  - id: src-unitroot
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/teststat/unitroot
    title: "MacroEconometricModels.jl src/teststat/unitroot source"
  - id: src-teststat-types
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl
    title: "MacroEconometricModels.jl src/teststat/types.jl source"
  - id: src-teststat-conv
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/convenience.jl
    title: "MacroEconometricModels.jl src/teststat/convenience.jl source"
  - id: src-teststat-helpers
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/helpers.jl
    title: "MacroEconometricModels.jl src/teststat/helpers.jl source"
  - id: src-plot-teststat
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/plotting/timeseries/teststat.jl
    title: "MacroEconometricModels.jl src/plotting/timeseries/teststat.jl source"
  - id: src-plot-breaks
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/plotting/timeseries/teststat_breaks.jl
    title: "MacroEconometricModels.jl src/plotting/timeseries/teststat_breaks.jl source"
  - id: src-summary-refs
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/summary_refs.jl
    title: "MacroEconometricModels.jl src/reporting/summary_refs.jl source"
  - id: manual-classical-ur
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/classical_unit_root.md
    title: "Classical Unit Root Tests manual"
  - id: manual-break-ur
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/break_unit_root.md
    title: "Break-Robust Unit Root Tests manual"
  - id: manual-vr
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/variance_ratio.md
    title: "Variance Ratio Tests manual"
  - id: manual-bubbles
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/explosive_bubbles.md
    title: "Explosive Bubble Detection manual"
  - id: api-teststat
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/teststat.md
    title: "Hypothesis Testing API reference"
---

The univariate and multivariate nonstationarity battery in `src/teststat/unitroot/` (with shared result structs in `src/teststat/types.jl` and multi-series runners in `src/teststat/convenience.jl`) implements classical, GLS-detrended, break-robust, seasonal, martingale variance-ratio, and right-tailed explosive-bubble tests under a common `AbstractUnitRootTest <: StatsAPI.HypothesisTest` hierarchy.[^src-unitroot][^src-teststat-types][^src-teststat-conv][^api-teststat] Classical tests pair left-tailed unit-root-null tests—Augmented Dickey-Fuller (`test_adf`), Phillips-Perron (`test_pp`), Elliott-Rothenberg-Stock local-to-unity GLS-detrended ADF and feasible point-optimal $P_T$ (`test_dfgls`, `test_ers`), and Ng-Perron modified information criteria MGLS tests (`test_ng_perron`)—with the right-tailed Kwiatkowski-Phillips-Schmidt-Shin stationarity-null test (`test_kpss`) for confirmatory screening (`unit_root_summary`, `test_all_variables`).[^manual-classical-ur]

When structural shifts or seasonal cycles would otherwise bias classical tests toward non-rejection, `test_za` (Zivot-Andrews single break), `test_adf_2break` (Narayan-Popp two breaks), and `test_lm_unitroot` (Schmidt-Phillips and Lee-Strazicich minimum-LM with 0, 1, or 2 breaks allowed under both null and alternative) allow sharp endogenous shifts, whereas `test_fourier_adf` and `test_fourier_kpss` accommodate smooth unknown-form drift via low-frequency trigonometric expansions, and `test_hegy` tests zero, Nyquist, and complex-conjugate seasonal unit-root frequencies in quarterly (`frequency=4`) or monthly (`frequency=12`) data.[^manual-break-ur] Random-walk increment orthogonality across multiple holding horizons $q$ is evaluated by `test_variance_ratio` (Lo-MacKinlay homoskedastic and heteroskedasticity-consistent $Z(q)$/$Z^*(q)$, Chow-Denning joint maxima, Wright rank/sign statistics, and Kim wild bootstrap), while `test_sadf` and `test_gsadf` run Phillips-Wu-Yu and Phillips-Shi-Yu right-tailed recursive sup-ADF and generalized double-sup-ADF tests with backward SADF (`bsadf`) bubble episode date-stamping.[^manual-vr][^manual-bubbles]

Keep null-hypothesis polarity and input levels in mind: `test_kpss` and `test_fourier_kpss` test the **null of stationarity** (large positive statistics reject), `test_sadf` and `test_gsadf` are **right-tailed** tests of a unit root against mildly explosive alternatives ($\rho > 1$), and `test_variance_ratio` expects the **level** (e.g., log-price or log-consumption) series because it differences internally.[^manual-classical-ur][^manual-vr][^manual-bubbles] Since `v2.2.2`, shared column-equilibrated QR regression primitives in `src/teststat/helpers.jl` (`_equilibrate_columns`, `_equilibrated_qr_ols`, `_equilibrated_qr_log_sigma2`, `_equilibrated_qr_tstat`, and `_guarded_qr_ols`), along with `maximum(abs, y)` prescaling in `test_pp` (`floatmin(T)` floor on `Sll_eff`) and shift-and-scale normalization (`y .- y[1]`, then `/ maximum(abs, y_shift)`) in `test_sadf`/`test_gsadf`, make `test_adf`, `test_pp`, `test_dfgls`, `test_za`, `test_adf_2break`, `test_lm_unitroot`, `test_fourier_adf`, `test_hegy`, and bubble tests invariant to extreme series magnitudes (eliminating `1e8`-scale breakdown).[^src-teststat-helpers] Explicit `ArgumentError` trim-feasibility guards reject empty break-date grids in `test_adf_2break` (`start_idx + min_gap > end_idx`) and `test_lm_unitroot` (`breaks=1`: `start_idx > end_idx`; `breaks=2`: `start_idx + min_gap > end_idx` with `min_gap = max(2, ceil(Int, trim * n))`), and `test_hegy` throws `SingularSystemError` if every IC lag regression is rank-deficient.[^src-unitroot] For multivariate [VAR and Quantile VAR Estimation](../multivariate/var.md) systems, `stationarity_summary` inspects all companion-matrix eigenvalues against the unit circle, while longitudinal counterparts live in [Panel Unit-Root, Cointegration, and Specification Tests](panel-tests.md). `plot_result` supports BSADF sequences as well as `DFGLSResult` and `LMUnitRootResult` (see [Visualization Engine (`plot_result`)](../infrastructure/plotting.md)), and `refs()` covers `DFGLSResult`, `LMUnitRootResult`, `ADF2BreakResult`, `FourierADFResult`, and `FourierKPSSResult` alongside the classical unit-root types.[^manual-classical-ur][^src-plot-teststat][^src-plot-breaks][^src-summary-refs]

# Functions and types

## Abstract and result types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`AbstractUnitRootTest`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `abstract type AbstractUnitRootTest <: StatsAPI.HypothesisTest` | Abstract supertype for unit-root, stationarity, cointegration, structural-break, and panel nonstationarity test results |
| [`ADFResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct ADFResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Augmented Dickey-Fuller result storing `statistic`, MacKinnon `pvalue`, selected `lags`, `regression` (`:none`, `:constant`, `:trend`), `critical_values`, and `nobs` |
| [`PPResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct PPResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Phillips-Perron $Z_t$ result storing `statistic`, `pvalue`, `regression`, `critical_values`, Newey-West `bandwidth`, and `nobs` |
| [`KPSSResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct KPSSResult{T<:AbstractFloat} <: AbstractUnitRootTest` | KPSS stationarity-null LM result storing right-tailed `statistic`, `pvalue`, `regression`, `critical_values`, `bandwidth`, and `nobs` |
| [`DFGLSResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct DFGLSResult{T<:AbstractFloat} <: AbstractUnitRootTest` | ERS DF-GLS result storing `statistic`, `pvalue`, point-optimal `pt_statistic`/`pt_pvalue`, MGLS `MZa`/`MZt`/`MSB`/`MPT`, `lags`, and critical-value tables |
| [`ERSResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct ERSResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Standalone Elliott-Rothenberg-Stock feasible point-optimal test result storing `P_T`, `pvalue`, `regression`, `critical_values`, and `nobs` |
| [`NgPerronResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct NgPerronResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Ng-Perron GLS-detrended M-test result storing `MZa`, `MZt`, `MSB`, `MPT`, `regression`, `critical_values`, and `nobs` |
| [`ZAResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct ZAResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Zivot-Andrews endogenous single-break result storing minimum $t$ `statistic`, `pvalue`, `break_index`, `break_fraction`, `regression`, `lags`, and optional `dates` |
| [`ADF2BreakResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct ADF2BreakResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Additive-outlier two-break ADF result (simulated `ADF_2BREAK_SIM_CV` tables) storing `statistic`, `pvalue`, `break1`/`break2` indices and fractions, `lags`, `model`, `critical_values`, and `dates` |
| [`LMUnitRootResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct LMUnitRootResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Schmidt-Phillips / Lee-Strazicich minimum-LM result storing `statistic`, `pvalue`, `breaks` ($0, 1, 2$), `break_dates`, `break_fractions`, `lags`, and `regression` (`:level`, `:both`) |
| [`FourierADFResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct FourierADFResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Enders-Lee Fourier ADF result storing `statistic`, `pvalue`, selected integer `frequency`, nonlinearity `f_statistic`/`f_pvalue`, `lags`, and critical values |
| [`FourierKPSSResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct FourierKPSSResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Becker-Enders-Lee Fourier KPSS stationarity result storing `statistic`, `pvalue`, selected `frequency`, `f_statistic`/`f_pvalue`, and `bandwidth` |
| [`HEGYResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct HEGYResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Quarterly/monthly seasonal unit-root result storing `frequency`, `t_zero`, `t_nyquist`, complex-pair `pair_F` at `pair_freqs`, joint `F_seasonal`, and `F_all` |
| [`VarianceRatioResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct VarianceRatioResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Multi-horizon variance-ratio result storing horizons `q`, `vr`, homoskedastic `z` and robust `z_star`, Chow-Denning `cd_stat`/`cd_star_stat`, and optional Wright rank/sign statistics |
| [`BubbleResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct BubbleResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Right-tailed `:sadf` or `:gsadf` bubble-detection result storing sup `statistic`, `pvalue`, `bsadf` sequence (fixed-start `adf0` for `:sadf`, backward SADF for `:gsadf`), `cv_seq`, `cv_method` (`:asymptotic`, `:wildboot`), date-stamped `(start, stop)` `episodes`, and `dates` |
| [`VARStationarityResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct VARStationarityResult{T<:AbstractFloat,E<:Union{T,Complex{T}}}` | Multivariate VAR stability summary storing `is_stationary`, companion `eigenvalues`, `max_modulus`, and `companion_matrix` |

## Testing and convenience functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`test_adf`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/adf.jl) | `test_adf(y; lags=:aic, max_lags=nothing, trend=:constant) -> ADFResult{T}` | Augmented Dickey-Fuller unit-root test with fixed or `:aic`/`:bic`/`:hqic` lag selection and `trend` $\in \{`:none`, `:constant`, `:trend`\}$ |
| [`test_pp`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/pp.jl) | `test_pp(y; trend=:constant, bandwidth=:auto) -> PPResult{T}` | Phillips-Perron nonparametric Newey-West-corrected unit-root test |
| [`test_kpss`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/kpss.jl) | `test_kpss(y; trend=:constant, bandwidth=:auto) -> KPSSResult{T}` | Kwiatkowski-Phillips-Schmidt-Shin LM test of the level- or trend-stationarity null |
| [`test_dfgls`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/dfgls.jl) | `test_dfgls(y; trend=:constant, lags=:maic, max_lags=nothing) -> DFGLSResult{T}` | Elliott-Rothenberg-Stock GLS-detrended ADF test with Perron-Qu modified AIC (`:maic`) default lag selection |
| [`test_ers`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/dfgls.jl) | `test_ers(y; trend=:constant, lags=:maic, max_lags=nothing) -> ERSResult{T}` | Elliott-Rothenberg-Stock feasible point-optimal $P_T$ local-to-unity unit-root test |
| [`test_ng_perron`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/ngperron.jl) | `test_ng_perron(y; trend=:constant, lags=:maic, max_lags=nothing, criterion=nothing) -> NgPerronResult{T}` | Ng-Perron GLS-detrended four-statistic ($MZ_\alpha, MZ_t, MSB, MPT$) unit-root suite |
| [`test_za`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/za.jl) | `test_za(y; trend=:both, trim=0.15, lags=:aic, max_lags=nothing, outlier=:io, dates=nothing) -> ZAResult{T}` | Zivot-Andrews unit-root test with an endogenous single level, trend, or joint break (`outlier` $\in \{`:io`, `:ao`\}$) |
| [`test_adf_2break`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/adf_2break.jl) | `test_adf_2break(y; trend=:level, lags=:aic, max_lags=nothing, trim=0.10, dates=nothing) -> ADF2BreakResult{T}` | Additive-outlier two-break ADF unit-root test (Narayan-Popp framing, simulated `ADF_2BREAK_SIM_CV` tables) for two endogenous breaks in level (`:level`) or level and slope (`:both`) |
| [`test_lm_unitroot`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/lm_unitroot.jl) | `test_lm_unitroot(y; breaks=0, trend=:level, lags=:aic, max_lags=nothing, trim=0.15, dates=nothing) -> LMUnitRootResult{T}` | Schmidt-Phillips ($0$ breaks) and Lee-Strazicich ($1$ or $2$ breaks) minimum-LM unit-root test robust to breaks under $H_0$ |
| [`test_fourier_adf`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/fourier.jl) | `test_fourier_adf(y; trend=:constant, fmax=3, lags=:aic, max_lags=nothing, trim=0.0) -> FourierADFResult{T}` | Enders-Lee flexible Fourier-form ADF test selecting optimal integer frequency $k \in \{1, \dots, f_{\max}\}$ by minimum IC (when `lags` is `:aic`/`:bic`/`:hqic`) or minimum SSR (when `lags` is an `Int`) |
| [`test_fourier_kpss`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/fourier.jl) | `test_fourier_kpss(y; trend=:constant, fmax=3, bandwidth=nothing) -> FourierKPSSResult{T}` | Becker-Enders-Lee flexible Fourier-form KPSS stationarity test around smooth deterministic shifts |
| [`test_hegy`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/hegy.jl) | `test_hegy(y; frequency=4, trend=:const_trend_seas, lags=:auto) -> HEGYResult{T}` | Hylleberg-Engle-Granger-Yoo quarterly (`frequency=4`) and Beaulieu-Miron monthly (`frequency=12`) seasonal unit-root test |
| [`test_variance_ratio`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/variance_ratio.jl) | `test_variance_ratio(y; q=[2, 4, 8, 16], method=:lomackinlay, n_boot=0, robust=true, boot_weights=:rademacher, seed=nothing, rng=Random.default_rng()) -> VarianceRatioResult{T}` | Lo-MacKinlay / Chow-Denning (`:lomackinlay`) and Wright rank/sign (`:wright`) random-walk variance-ratio tests with optional Kim wild bootstrap |
| [`test_sadf`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/bubble.jl) | `test_sadf(y; r0=:auto, lags=0, n_sim=999, cv=:asymptotic, seed=nothing, rng=Random.default_rng(), dates=nothing) -> BubbleResult{T}` | Phillips-Wu-Yu fixed-origin right-tailed Sup-ADF test for single explosive bubble episodes (`cv` $\in \{`:asymptotic`, `:wildboot`\}$) |
| [`test_gsadf`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/bubble.jl) | `test_gsadf(y; r0=:auto, lags=0, n_sim=999, cv=:asymptotic, seed=nothing, rng=Random.default_rng(), dates=nothing) -> BubbleResult{T}` | Phillips-Shi-Yu rolling-origin Generalized Sup-ADF test and BSADF backward date-stamping for recurrent explosive bubbles (`cv` $\in \{`:asymptotic`, `:wildboot`\}$) |
| [`unit_root_summary`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/convenience.jl) | `unit_root_summary(y; tests=[:adf, :kpss, :pp], trend=:constant) -> NamedTuple{(:results, :conclusion)}` | Run a multi-test univariate battery on `y` and synthesize a joint stationarity / integration conclusion |
| [`test_all_variables`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/convenience.jl) | `test_all_variables(Y::AbstractMatrix; test=:adf, kwargs...) -> Vector{AbstractUnitRootTest}` | Apply one of 8 unit-root or stationarity tests (`:adf`, `:kpss`, `:pp`, `:za`, `:ng_perron`/`:ngperron`, `:fourier_adf`, `:dfgls`, `:lm_unitroot`) column-by-column across a $T \times k$ data matrix `Y` |
| [`stationarity_summary`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/unitroot/stationarity.jl) | `stationarity_summary(model::VARModel) -> VARStationarityResult{T}` | Evaluate VAR($p$) dynamic stability from companion-matrix eigenvalues and maximum modulus |

# Examples

```julia
using MacroEconometricModels

qd = load_example(:fred_qd)
lgdp = log.(filter(!isnan, to_vector(qd, "GDPC1")))
dgdp = 100.0 .* diff(lgdp)

# Confirmatory ADF + KPSS + DF-GLS screening on log real GDP levels and growth
report(test_adf(lgdp; trend=:trend, lags=:aic))
report(test_kpss(lgdp; trend=:trend))
report(test_dfgls(dgdp; trend=:constant))

# Endogenous break-robust Zivot-Andrews and Lee-Strazicich LM tests on Nile flow
y_nile = to_vector(load_example(:nile))
report(test_za(y_nile; trend=:constant, lags=:aic))
report(test_lm_unitroot(y_nile; breaks=1, trend=:level, lags=:aic))

# Variance-ratio random-walk check on log consumption levels
lpce = log.(filter(!isnan, to_vector(qd, "PCECC96")))
report(test_variance_ratio(lpce; q=[2, 4, 8, 16], robust=true))
```

# See also

* [System, Residual, and Regime-Shift Cointegration Tests](cointegration.md) - Multi-series cointegration testing once individual variables are confirmed $I(1)$.
* [Parameter Stability and Multiple Structural Break Tests](structural-breaks.md) - Regression structural-break dating (`test_andrews`, `test_bai_perron`, `test_chow`).
* [Panel Unit-Root, Cointegration, and Specification Tests](panel-tests.md) - First- and second-generation longitudinal unit-root batteries (`panel_unit_root_summary`).
* [VAR and Quantile VAR Estimation](../multivariate/var.md) - `VARModel` objects inspected by `stationarity_summary`.
* [Reversible Data Transformations](../data/transforms.md) - FRED transformation codes and differencing pipelines guided by unit-root diagnostics.

[^src-unitroot]: MacroEconometricModels.jl src/teststat/unitroot source
[^src-teststat-types]: MacroEconometricModels.jl src/teststat/types.jl source
[^src-teststat-conv]: MacroEconometricModels.jl src/teststat/convenience.jl source
[^src-teststat-helpers]: MacroEconometricModels.jl src/teststat/helpers.jl source
[^src-plot-teststat]: MacroEconometricModels.jl src/plotting/timeseries/teststat.jl source
[^src-plot-breaks]: MacroEconometricModels.jl src/plotting/timeseries/teststat_breaks.jl source
[^src-summary-refs]: MacroEconometricModels.jl src/reporting/summary_refs.jl source
[^manual-classical-ur]: Classical Unit Root Tests manual
[^manual-break-ur]: Break-Robust Unit Root Tests manual
[^manual-vr]: Variance Ratio Tests manual
[^manual-bubbles]: Explosive Bubble Detection manual
[^api-teststat]: Hypothesis Testing API reference
