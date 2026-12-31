---
type: Feature
title: "Panel Unit-Root, Cointegration, and Specification Tests"
description: "First-generation (LLC, IPS, Breitung, Fisher, Hadri) and second-generation CSD-robust (Pesaran CIPS, Bai-Ng PANIC, Moon-Perron) panel unit-root tests, Pedroni, Kao, Westerlund, and Fisher-Johansen panel cointegration tests, Dumitrescu-Hurlin causality, and static/dynamic panel diagnostics."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/teststat/panel
tags: [hypothesis-testing, panel-unit-root, panel-cointegration, llc, ips, pesaran-cips, panic, pedroni, westerlund, hausman-test, pesaran-cd, arellano-bond]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T08:59:46Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:27:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:24:20Z" }
sources:
  - id: src-teststat-panel
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/teststat/panel
    title: "MacroEconometricModels.jl src/teststat/panel source"
  - id: src-reg-panel-tests
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/tests.jl
    title: "MacroEconometricModels.jl src/regression/panel/tests.jl source"
  - id: src-teststat-types
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl
    title: "MacroEconometricModels.jl src/teststat/types.jl source"
  - id: src-core-statsapi
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/statsapi.jl
    title: "MacroEconometricModels.jl src/core/statsapi.jl source"
  - id: src-plot-teststat
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/plotting/timeseries/teststat.jl
    title: "MacroEconometricModels.jl src/plotting/timeseries/teststat.jl source"
  - id: src-summary-refs
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/summary_refs.jl
    title: "MacroEconometricModels.jl src/reporting/summary_refs.jl source"
  - id: manual-panel-ur
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/panel_unit_root.md
    title: "Panel Unit Root Tests manual"
  - id: manual-panel-coint
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/panel_cointegration.md
    title: "Panel Cointegration Tests manual"
  - id: manual-panel-diag
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/panel_dependence_diagnostics.md
    title: "Panel Regression Diagnostics manual"
  - id: api-teststat
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/teststat.md
    title: "Hypothesis Testing API reference"
---

The longitudinal hypothesis-testing suite in `src/teststat/panel/` and `src/regression/panel/tests.jl` spans first- and second-generation panel nonstationarity tests, panel cointegration tests, heterogeneous Granger causality, and static or dynamic panel regression diagnostics.[^src-teststat-panel][^src-reg-panel-tests][^src-teststat-types][^api-teststat] Accepting either $T \times N$ matrices or `PanelData` containers from [Typed Data Containers](../data/containers.md), first-generation unit-root and stationarity tests under cross-sectional independence comprise Levin-Lin-Chu (`test_llc`), Im-Pesaran-Shin (`test_ips`), bias-free Breitung (`test_breitung`), Maddala-Wu / Choi $p$-value combination (`test_fisher_panel`), and the right-tailed stationarity-null Hadri LM test (`test_hadri`).[^manual-panel-ur] When common shocks induce cross-sectional dependence (detectable via `test_pesaran_cd`), second-generation tests account for factor structure directly via Pesaran's cross-sectionally augmented CADF/CIPS test (`test_pesaran_cips`), Bai-Ng principal-component common/idiosyncratic decomposition (`test_panic`), and Moon-Perron factor-projected $t_a^*, t_b^*$ tests (`test_moon_perron`), with `panel_unit_root_summary` running all eight tests in a single summary table.[^manual-panel-ur]

Long-run panel equilibrium and dynamic causality tests on `PanelData` include Pedroni's seven heterogeneous within- and between-dimension residual statistics (`test_pedroni`), Kao's five homogeneous-slope pooled DF/ADF statistics (`test_kao`), Westerlund's four structural error-correction statistics ($G_t, G_a, P_t, P_a$) with optional cross-sectional-dependence-robust bootstrap $p$-values (`test_westerlund`), Maddala-Wu / Choi Fisher-combined per-unit Johansen rank tests (`test_fisher_johansen`), and Dumitrescu-Hurlin heterogeneous panel Granger non-causality (`test_dh_causality`).[^src-teststat-panel][^manual-panel-coint]

On fitted `PanelRegModel` and `PMGModel` objects from [Static, Dynamic, IV, Nonlinear, and Heterogeneous Panel Estimators](../regression/panel.md), specification and residual tests evaluate pooled-vs-FE joint fixed effects (`test_fixed_effects`), RE variance components (`test_breusch_pagan_lm`), FE-vs-RE or PMG-vs-MG consistency (`test_hausman`), Pesaran pairwise residual cross-sectional correlation (`test_pesaran_cd`), Wooldridge first-differenced FE autocorrelation (`test_wooldridge_ar`), Greene modified Wald groupwise heteroskedasticity (`test_modified_wald`), and Arellano-Bond differenced-residual serial correlation (`test_arellano_bond_ar`, also dispatched on GMM `PVARModel` fits from [Panel VAR (FD-GMM and System GMM)](../multivariate/pvar.md)).[^src-reg-panel-tests][^src-teststat-panel][^manual-panel-diag] Note two critical interpretation rules: `test_hadri` tests the **null of stationarity across all units** (unlike the other seven unit-root-null tests in `panel_unit_root_summary`), and in dynamic panel GMM (`model=:ab` or `:bb`, or PVAR `:fd_gmm` / `:system_gmm`) first-differenced errors follow an MA(1) process under i.i.d. level innovations—so `test_arellano_bond_ar(m; order=1)` is *expected* to reject, whereas validity of lagged level instruments requires non-rejection at `order=2`.[^src-teststat-panel][^manual-panel-diag] Since `v2.2.2`, `test_modified_wald` uses $\sqrt{T_i / (T_i - 1)}$-rescaled pooled fourth moments with exact finite-$T$ variance $V_i = \hat{\kappa}_4 / T_i + 2\hat{\sigma}^4 / (T_i(T_i - 1))$, tests against $\chi^2(N_{\mathrm{used}} - 1)$, and requires $N_{\mathrm{used}} \ge 2$; `StatsAPI.pvalue` and `StatsAPI.dof` are defined on `PanelTestResult` and `PVARTestResult`; `refs()` covers `ArellanoBondARTestResult`; and `plot_result` dispatches cover `DumitrescuHurlinResult`, `FisherJohansenResult`, `PanelUnitRootSummary`, and `ArellanoBondARTestResult`.[^src-reg-panel-tests][^src-core-statsapi][^src-plot-teststat][^src-summary-refs]

# Functions and types

## Result types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`LLCResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct LLCResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Levin-Lin-Chu homogeneous-AR panel unit-root result storing bias-adjusted `statistic`, `pvalue`, `t_unadjusted`, `delta`, `lags`, `deterministic`, `nobs`, and `n_units` |
| [`IPSResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct IPSResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Im-Pesaran-Shin heterogeneous-AR $W_{\bar{t}}$ result storing standardized `statistic`, `pvalue`, raw `tbar`, `individual_t`, moment adjustments `E_mean`/`V_mean`, and per-unit `lags` |
| [`BreitungPanelResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct BreitungPanelResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Breitung bias-free variance-ratio panel unit-root result storing left-tailed `statistic`, `pvalue`, `lags`, `deterministic`, `nobs`, and `n_units` |
| [`FisherPanelResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct FisherPanelResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Maddala-Wu / Choi Fisher combination result storing primary `statistic`/`pvalue` plus all four combinations (`P`, inverse-normal `Z`, logit `Lstar`, modified `Pm`) and `individual_pvalues` |
| [`HadriResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct HadriResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Hadri LM panel **stationarity-null** result storing right-tailed standardized `statistic`, `pvalue`, raw `LM`, `hetero`, `deterministic`, `nobs`, and `n_units` |
| [`PesaranCIPSResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct PesaranCIPSResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Pesaran CSD-robust CIPS result storing `cips_statistic`, `pvalue`, per-unit `individual_cadf_stats`, `critical_values`, `lags`, `deterministic`, `nobs`, and `n_units` |
| [`PANICResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct PANICResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Bai-Ng PANIC common/idiosyncratic decomposition result storing `factor_adf_stats`/`factor_adf_pvalues`, idiosyncratic `pooled_statistic`/`pooled_pvalue`, `individual_stats`, and `n_factors` |
| [`MoonPerronResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct MoonPerronResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Moon-Perron factor-debiased panel unit-root result storing `t_a_statistic`, `t_b_statistic`, `pvalue_a`, `pvalue_b`, `n_factors`, `nobs`, and `n_units` |
| [`PanelUnitRootSummary`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/moon_perron.jl) | `struct PanelUnitRootSummary` | Unified container holding `panic`, `cips`, `moon_perron`, `llc`, `ips`, `breitung`, `fisher`, and `hadri` results plus any per-test `errors` |
| [`PedroniResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct PedroniResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Pedroni seven-statistic panel cointegration result storing `names` (panel $v, \rho, PP, ADF$; group $\rho, PP, ADF$), `raw`, standardized `statistics`, `pvalues`, `trend`, and `adf_lags` |
| [`KaoResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct KaoResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Kao five-statistic homogeneous-slope panel cointegration result storing `names` ($DF_\rho, DF_t, DF_\rho^*, DF_t^*, ADF$), `statistics`, `pvalues`, `rho`, and `lags` |
| [`WesterlundResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct WesterlundResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Westerlund ECM panel cointegration result storing `names` ($G_t, G_a, P_t, P_a$), `raw`, standardized `statistics`, asymptotic `pvalues`, optional CSD `bootstrap_pvalues`, `lags`, and `leads` |
| [`FisherJohansenResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct FisherJohansenResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Maddala-Wu / Choi Fisher-combined Johansen panel cointegration result storing `ranks`, combined `trace_statistics`/`trace_pvalues`, `max_statistics`/`max_pvalues`, and selected `rank` |
| [`DumitrescuHurlinResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct DumitrescuHurlinResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Dumitrescu-Hurlin panel Granger non-causality result storing average Wald `Wbar`, asymptotic `Zbar`/`Zbar_pvalue`, semi-asymptotic `Ztilde`/`Ztilde_pvalue`, unit `W_i`, and `bootstrap_pvalue` |
| [`PanelTestResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/types.jl) | `struct PanelTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Static panel specification and diagnostic test container storing `test_name`, `statistic`, `pvalue`, `df`, and `description` |
| [`ArellanoBondARTestResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/pvar_ar_test.jl) | `struct ArellanoBondARTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Arellano-Bond differenced-residual autocorrelation test result storing standard-normal `statistic`, two-sided `pvalue`, and tested `order` |

## Panel unit-root, cointegration, causality, and diagnostic functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`test_llc`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/llc.jl) | `test_llc(X; trend=:constant, lags=:auto, max_lags=nothing, criterion=:aic, cs_demean=false) -> LLCResult{T}` (also `test_llc(pd::PanelData; var=nothing, ...)`) | Levin-Lin-Chu first-generation common-AR panel unit-root test |
| [`test_ips`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/ips.jl) | `test_ips(X; trend=:constant, lags=:auto, max_lags=nothing, criterion=:aic, cs_demean=false) -> IPSResult{T}` (also `test_ips(pd::PanelData; var=nothing, ...)`) | Im-Pesaran-Shin heterogeneous-AR standardized $t$-bar panel unit-root test |
| [`test_breitung`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/breitung_panel.jl) | `test_breitung(X; trend=:constant, lags=0, cs_demean=false) -> BreitungPanelResult{T}` (also `test_breitung(pd::PanelData; var=nothing, ...)`) | Breitung forward-orthogonal-detrended bias-free panel unit-root test |
| [`test_fisher_panel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/fisher_panel.jl) | `test_fisher_panel(X; base=:adf, combine=:mw, lags=:auto, trend=:constant, cs_demean=false) -> FisherPanelResult{T}` (also `test_fisher_panel(pd::PanelData; ...)`) | Maddala-Wu (`:mw`) and Choi (`:choi`, `:logit`, `:pm`) panel combination of per-unit `:adf` or `:pp` $p$-values |
| [`test_hadri`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/hadri.jl) | `test_hadri(X; trend=:constant, hetero=true, cs_demean=false, kernel=:qs, bandwidth=:auto) -> HadriResult{T}` (also `test_hadri(pd::PanelData; ...)`) | Hadri KPSS-type LM panel test of the joint stationarity null across all units |
| [`test_pesaran_cips`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/pesaran_cips.jl) | `test_pesaran_cips(X; lags=:auto, trend=:constant) -> PesaranCIPSResult{T}` (also `test_pesaran_cips(pd::PanelData; var=nothing, ...)`) | Pesaran second-generation cross-sectionally augmented IPS (CIPS) panel unit-root test |
| [`test_panic`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/panic.jl) | `test_panic(X; r=:auto, method=:pooled, lags=:auto, trend=:constant) -> PANICResult{T}` (also `test_panic(pd::PanelData; var=nothing, ...)`) | Bai-Ng PANIC principal-components panel unit-root test separating common factors from idiosyncratic errors |
| [`test_moon_perron`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/moon_perron.jl) | `test_moon_perron(X; r=:auto, trend=:constant) -> MoonPerronResult{T}` (also `test_moon_perron(pd::PanelData; var=nothing, ...)`) | Moon-Perron second-generation factor-projected modified $t_a^*$ and $t_b^*$ panel unit-root test |
| [`panel_unit_root_summary`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/moon_perron.jl) | `panel_unit_root_summary(X; r=:auto, lags=:auto) -> PanelUnitRootSummary` (also `panel_unit_root_summary(pd::PanelData; var=nothing, ...)`) | Run all eight first- and second-generation panel unit-root and stationarity tests and return a `PanelUnitRootSummary` |
| [`test_pedroni`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/pedroni.jl) | `test_pedroni(pd::PanelData, y, xs...; trend=:constant, bandwidth=:auto, lags=2) -> PedroniResult{T}` | Pedroni seven-statistic residual panel cointegration test allowing unit-specific cointegrating vectors |
| [`test_kao`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/kao.jl) | `test_kao(pd::PanelData, y, xs...; lags=:auto, bandwidth=:auto) -> KaoResult{T}` | Kao five-statistic homogeneous-slope residual panel cointegration test |
| [`test_westerlund`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/westerlund.jl) | `test_westerlund(pd::PanelData, y, xs...; trend=:constant, lags=1, leads=0, bandwidth=2, n_boot=0, seed=nothing, rng=Random.default_rng()) -> WesterlundResult{T}` | Westerlund four-statistic error-correction panel cointegration test ($G_t, G_a, P_t, P_a$) with optional CSD bootstrap |
| [`test_fisher_johansen`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/fisher_johansen.jl) | `test_fisher_johansen(pd::PanelData, ys...; trend=:constant, lags=2, combine=:mw) -> FisherJohansenResult{T}` | Maddala-Wu (`:mw`) or Choi (`:choi`) Fisher combination of per-unit Johansen trace and max-eigenvalue $p$-values |
| [`test_dh_causality`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/dumitrescu_hurlin.jl) | `test_dh_causality(pd::PanelData, cause, effect; lags=1, n_boot=0, seed=nothing, rng=Random.default_rng()) -> DumitrescuHurlinResult{T}` | Dumitrescu-Hurlin heterogeneous panel Granger non-causality test reporting $\bar{W}$, $\bar{Z}$, $\tilde{Z}$, and optional block bootstrap |
| [`test_hausman`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/tests.jl) | `test_hausman(fe::PanelRegModel, re::PanelRegModel) -> PanelTestResult{T}` (also `test_hausman(eff::PMGModel, con::PMGModel)`) | Hausman $\chi^2$ specification test comparing consistent FE vs efficient RE (or efficient PMG/DFE vs consistent MG long-run slopes) |
| [`test_breusch_pagan_lm`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/tests.jl) | `test_breusch_pagan_lm(re::PanelRegModel) -> PanelTestResult{T}` | Breusch-Pagan Lagrange Multiplier test of $H_0: \sigma_u^2 = 0$ (no random individual effects vs pooled OLS) |
| [`test_fixed_effects`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/tests.jl) | `test_fixed_effects(fe::PanelRegModel) -> PanelTestResult{T}` | Joint $F$-test that all entity fixed effects are equal ($H_0: \alpha_1 = \dots = \alpha_N$) |
| [`test_pesaran_cd`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/tests.jl) | `test_pesaran_cd(m::PanelRegModel) -> PanelTestResult{T}` | Pesaran (2004) pairwise residual correlation test for cross-sectional error dependence |
| [`test_wooldridge_ar`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/tests.jl) | `test_wooldridge_ar(fe::PanelRegModel) -> PanelTestResult{T}` | Wooldridge (2002) / Drukker first-differenced residual test for AR(1) serial correlation in linear panel models |
| [`test_modified_wald`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/panel/tests.jl) | `test_modified_wald(fe::PanelRegModel) -> PanelTestResult{T}` | Greene modified Wald $\chi^2(N_{\mathrm{used}} - 1)$ test (`N_used >= 2`) for groupwise heteroskedasticity in FE residuals using $\sqrt{T_i/(T_i - 1)}$-rescaled fourth moments |
| [`test_arellano_bond_ar`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/panel/pvar_ar_test.jl) | `test_arellano_bond_ar(m::PanelRegModel; order=2) -> ArellanoBondARTestResult{T}` (also `test_arellano_bond_ar(m::PVARModel; order=2)`) | Arellano-Bond (1991) $m_{\text{order}}$ test for autocorrelation (`order` $\in \{1, 2\}$) in first-differenced dynamic-panel GMM (`:ab` / `:bb`) or calendar-aligned `PVARModel` (`:fd_gmm` / `:system_gmm`, over `active_groups`) residuals |

# Examples

```julia
using MacroEconometricModels

# Static panel specification and dependence diagnostics on Grunfeld investment panel
grun = load_example(:grunfeld)
m_fe = estimate_panel_reg(grun, :invest, [:value, :capital]; model=:fe, cov_type=:ols)
m_re = estimate_panel_reg(grun, :invest, [:value, :capital]; model=:re, cov_type=:ols)

report(test_fixed_effects(m_fe))
report(test_breusch_pagan_lm(m_re))
report(test_hausman(m_fe, m_re))
report(test_pesaran_cd(m_fe))
report(test_wooldridge_ar(m_fe))

# Second-generation Pesaran CIPS and unified 8-test panel unit-root battery on Grunfeld invest
report(test_pesaran_cips(grun; var=:invest, lags=1))
report(panel_unit_root_summary(grun; var=:invest, r=1, lags=1))
```

# See also

* [Static, Dynamic, IV, Nonlinear, and Heterogeneous Panel Estimators](../regression/panel.md) - Produces `PanelRegModel`, `PMGModel`, and `PanelCointRegModel` fits diagnosed by these tests.
* [Panel VAR (FD-GMM and System GMM)](../multivariate/pvar.md) - Multivariate dynamic panel systems paired with `test_hansen_j` in [Generalized and Simulated Method of Moments](../regression/gmm-smm.md).
* [Unit-Root, Stationarity, Variance-Ratio, and Explosive-Bubble Tests](unit-root.md) - Single-series unit-root and stationarity tests aggregated or augmented by panel tests.
* [System, Residual, and Regime-Shift Cointegration Tests](cointegration.md) - Time-series Johansen and residual cointegration foundations for `test_pedroni`, `test_kao`, and `test_fisher_johansen`.
* [Typed Data Containers](../data/containers.md) - `PanelData` structure and `xtset` panel indexing.

[^src-teststat-panel]: MacroEconometricModels.jl src/teststat/panel source
[^src-reg-panel-tests]: MacroEconometricModels.jl src/regression/panel/tests.jl source
[^src-teststat-types]: MacroEconometricModels.jl src/teststat/types.jl source
[^src-core-statsapi]: MacroEconometricModels.jl src/core/statsapi.jl source
[^src-plot-teststat]: MacroEconometricModels.jl src/plotting/timeseries/teststat.jl source
[^src-summary-refs]: MacroEconometricModels.jl src/reporting/summary_refs.jl source
[^manual-panel-ur]: Panel Unit Root Tests manual
[^manual-panel-coint]: Panel Cointegration Tests manual
[^manual-panel-diag]: Panel Regression Diagnostics manual
[^api-teststat]: Hypothesis Testing API reference
