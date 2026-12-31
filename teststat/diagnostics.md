---
type: Feature
title: "Residual, Distributional, and Specification Diagnostics"
description: "Ljung-Box, Box-Pierce, Durbin-Watson, and Breusch-Godfrey autocorrelation tests, White/Breusch-Pagan/Glejser/Harvey and ARCH-LM heteroskedasticity tests, univariate EDF and multivariate VAR normality batteries, BDS and RESET nonlinearity tests, VAR Granger causality, nested LR/LM comparisons, and grouped equality and correlation tests."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/teststat/specification
tags: [hypothesis-testing, diagnostics, serial-correlation, heteroskedasticity, normality, bds, reset, granger-causality, edf, lr-test]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T08:59:46Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:24:20Z" }
sources:
  - id: src-spec
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/teststat/specification
    title: "MacroEconometricModels.jl src/teststat/specification source"
  - id: src-reg-diag
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/diagnostics.jl
    title: "MacroEconometricModels.jl src/regression/linear/diagnostics.jl source"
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
  - id: manual-serial
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/serial_correlation_tests.md
    title: "Serial Correlation Diagnostics manual"
  - id: manual-hetero
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/heteroskedasticity_tests.md
    title: "Heteroskedasticity Diagnostics manual"
  - id: manual-normality
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/normality_tests.md
    title: "Distributional Goodness-of-Fit Tests manual"
  - id: manual-funcform
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/teststat/functional_form_tests.md
    title: "Functional Form Diagnostics manual"
  - id: api-teststat
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/teststat.md
    title: "Hypothesis Testing API reference"
---

The residual, distributional, and model-specification battery in `src/teststat/specification/` and `src/regression/linear/diagnostics.jl` audits linear and nonlinear dependence, variance misspecification, Gaussian and parametric distributional fit, nested likelihood restrictions, and multi-group location/scale equality across fitted models and raw series.[^src-spec][^src-reg-diag][^src-teststat-types][^api-teststat] Serial-correlation and dynamic-predictability checks combine Ljung-Box (`test_ljung_box`), Box-Pierce (`test_box_pierce`), Durbin-Watson (`test_durbin_watson`), and Breusch-Godfrey LM (`test_breusch_godfrey`, valid in the presence of lagged dependent variables) with full-system pairwise VAR Granger non-causality screening (`test_granger_all` on `VARModel` from [VAR and Quantile VAR Estimation](../multivariate/var.md)).[^manual-serial] Cross-sectional variance constancy on `RegModel` from [Linear Regression, Instrumental Variables, and Sample Selection](../regression/linear-iv.md) is tested via White's quadratic test (`test_white`), Koenker-studentized or classical Breusch-Pagan (`test_breusch_pagan`), Glejser absolute-residual (`test_glejser`), and Harvey log-squared-residual (`test_harvey`) auxiliary regressions (`RegDiagnosticResult`), while conditional volatility clustering in time series and [ARCH, GARCH, EGARCH, GJR-GARCH, APARCH, CGARCH, and GARCH-MIDAS](../timeseries/garch.md) models is diagnosed via Engle's ARCH-LM (`test_arch_lm`) and squared-residual portmanteau (`test_ljung_box_squared`) statistics.[^manual-hetero]

Functional-form and i.i.d. adequacy tests pair Ramsey's fitted-power RESET $F$-test (`test_reset`) and nested Likelihood Ratio / Score model comparisons (`test_lr`, `test_lm` across ARIMA, VAR, and volatility models) with the Brock-Dechert-Scheinkman-LeBaron correlation-integral test (`test_bds`), which detects arbitrary nonlinear dependence or chaos missed by linear portmanteau statistics.[^manual-funcform] Distributional and cross-group inference spans four multivariate VAR normality tests (`test_jarque_bera`, `test_mardia`, `test_doornik_hansen`, `test_henze_zirkler`, bundled in `normality_summary` -> `NormalityTestSuite`), univariate empirical-distribution-function goodness-of-fit (`test_edf` supporting Kolmogorov-Smirnov `:ks`, Lilliefors `:lilliefors`, Cramér-von Mises `:cvm`, Anderson-Darling `:ad`, and Watson `:watson` against `:normal`, `:exponential`, `:logistic`, `:gumbel`, `:gamma`, `:weibull`, or `:chisq`), parametric and nonparametric grouped location/scale equality (`test_equality`, `test_t`, `test_anova`), and Pearson, Spearman, and Kendall (`:kendall`, reporting $\tau_a$ exact or $\tau_b$ tie-adjusted normal) correlation tests (`test_cor`).[^src-spec][^manual-normality]

When applying `test_ljung_box` or `test_box_pierce` to residuals of an estimated ARMA($p, q$) model from [AR, ARMA, ARIMA, SARIMA, and ARFIMA](../timeseries/arima.md), pass `fitdf = p + q` so the $\chi^2(\text{lags} - \text{fitdf})$ reference distribution accounts for estimated autoregressive and moving-average degrees of freedom; similarly, avoid `test_durbin_watson` when `X` contains lagged dependent variables and use `test_breusch_godfrey` instead.[^manual-serial] In `test_edf`, leaving `params=:estimate` applies Stephens / Lilliefors parameter-estimated critical values (`Case 3`) for `:normal` so $p$-values are not conservatively distorted (non-normal families return `pvalue = NaN` under `params=:estimate` because no published null table is tabulated).[^src-spec][^manual-normality]

Since `v2.2.2`, `test_ljung_box_squared` and `test_arch_lm` prescale series and standardized residuals by `maximum(abs, ...)` before squaring (preventing `1e-5`-scale underflow and returning `(statistic=0, pvalue=1)` on sub-`floatmin` or constant squared series); `test_ljung_box`, `test_box_pierce`, and `test_durbin_watson` likewise replace raw `1e-15` variance floors with `maximum(abs, ...)` rescaling and `floatmin(T)` / `100 * eps(T) * scale_y` guards; and `normality.jl` standardizers (`_standardize_residuals`, `_corr_standardize`) replace `eps(T)` variance floors with `floatmin(T)`.[^src-spec] `StatsAPI` completeness adds `pvalue` (`GrangerCausalityResult`, `LRTestResult`, `LMTestResult`, `RegDiagnosticResult`), `nobs` (`NormalityTestResult` via `n_obs`, `RegDiagnosticResult` via `n`), and `dof` (`NormalityTestResult`, `RegDiagnosticResult`, `CorTestResult`); `plot_result` dispatches cover `EDFTestResult`, `NormalityTestSuite`, and `CorTestResult`; and `refs()` supports `LjungBoxResult`, `BoxPierceResult`, and `DurbinWatsonResult`.[^src-core-statsapi][^src-plot-teststat][^src-summary-refs]

# Functions and types

## Result types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`LjungBoxResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/portmanteau.jl) | `struct LjungBoxResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Ljung-Box finite-sample-corrected portmanteau $Q$ result storing `statistic`, `pvalue`, `df`, `lags`, and `nobs` |
| [`BoxPierceResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/portmanteau.jl) | `struct BoxPierceResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Box-Pierce portmanteau $Q$ result storing `statistic`, `pvalue`, `df`, `lags`, and `nobs` |
| [`DurbinWatsonResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/portmanteau.jl) | `struct DurbinWatsonResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Durbin-Watson first-order residual autocorrelation result storing $DW \in [0, 4]$ `statistic`, normal-approximation `pvalue`, and `nobs` |
| [`GrangerCausalityResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/granger.jl) | `struct GrangerCausalityResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Pairwise or block VAR Granger causality Wald test result storing `statistic`, `pvalue`, `df`, `cause` indices, `effect` index, `p`, and `test_type` |
| [`RegDiagnosticResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/diagnostics.jl) | `struct RegDiagnosticResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Regression specification diagnostic container storing `test_name`, `h0`, LM/$F$ `statistic`, `pvalue`, `df`, companion `f_stat`/`f_pvalue`, `aux_r2`, and `n` |
| [`BDSResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct BDSResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Brock-Dechert-Scheinkman i.i.d. test result over embedding dimensions `m` and tolerances `eps`, storing `statistic`, asymptotic `pvalue`, optional `boot_pvalue`, and correlation integrals `C` |
| [`LRTestResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/model_comparison.jl) | `struct LRTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Nested Likelihood Ratio test result storing $-2(\ell_R - \ell_U)$ `statistic`, `pvalue`, `df`, restricted/unrestricted log-likelihoods, DOFs, and sample sizes |
| [`LMTestResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/model_comparison.jl) | `struct LMTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Nested Lagrange Multiplier / score test result storing `statistic`, `pvalue`, `df`, `nobs`, and `score_norm` |
| [`NormalityTestResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/normality.jl) | `struct NormalityTestResult{T<:AbstractFloat} <: AbstractNormalityTest` | Univariate/multivariate normality test result (`:jarque_bera`, `:mardia_skewness`, `:mardia_kurtosis`, `:mardia_both`, `:doornik_hansen`, `:henze_zirkler`) with `statistic`, `pvalue`, `df`, and optional per-component breakdowns |
| [`NormalityTestSuite`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/normality.jl) | `struct NormalityTestSuite{T<:AbstractFloat}` | Bundled seven-entry multivariate normality battery (`results::Vector{NormalityTestResult{T}}`, `residuals`, `n_vars`, `n_obs`) returned by `normality_summary` |
| [`EDFTestResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct EDFTestResult{T<:AbstractFloat} <: AbstractUnitRootTest` | Empirical-distribution goodness-of-fit result storing `test` (`:ks`, `:lilliefors`, `:cvm`, `:ad`, `:watson`), `dist`, `params`, Stephens-modified `statistic`, `raw_statistic`, `pvalue`, `theta`, and `case` |
| [`EqualityTestResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct EqualityTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Multi-group location or scale equality test result storing `test_name`, `statistic`, `pvalue`, `df1`, `df2`, `n_groups`, `group_sizes`, `exact`, and `detail` |
| [`CorTestResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/types.jl) | `struct CorTestResult{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Pairwise association test result (`:pearson`, `:spearman`, `:kendall`) storing `estimate`, `statistic`, `pvalue`, `n`, `ci_lower`, `ci_upper`, and `exact` |

## Serial-correlation, heteroskedasticity, functional-form, normality, and equality functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`test_ljung_box`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/portmanteau.jl) | `test_ljung_box(y; lags=0, fitdf=0) -> LjungBoxResult{T}` | Ljung-Box finite-sample-corrected portmanteau test for autocorrelation up to `lags` (`0` selects $\min(T - 1, \operatorname{round}(10 \log_{10} T))$) |
| [`test_box_pierce`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/portmanteau.jl) | `test_box_pierce(y; lags=0, fitdf=0) -> BoxPierceResult{T}` | Box-Pierce unweighted portmanteau $Q$-test for autocorrelation up to `lags` (`0` selects $\min(T - 1, \operatorname{round}(10 \log_{10} T))$) |
| [`test_durbin_watson`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/portmanteau.jl) | `test_durbin_watson(resid) -> DurbinWatsonResult{T}` | Durbin-Watson statistic testing first-order serial correlation in static regression residuals |
| [`test_breusch_godfrey`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/diagnostics.jl) | `test_breusch_godfrey(m::RegModel; lags=1) -> RegDiagnosticResult{T}` (also `test_breusch_godfrey(resid, X; lags=1)`) | Breusch-Godfrey $TR^2$ LM and finite-sample $F$ test for order-$p$ serial correlation (valid with lagged dependent regressors) |
| [`test_granger_all`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/granger.jl) | `test_granger_all(model::VARModel) -> Matrix{Union{Nothing,GrangerCausalityResult{T}}}` | Evaluate all $n(n - 1)$ off-diagonal pairwise Granger non-causality Wald tests in a fitted `VARModel` |
| [`test_white`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/diagnostics.jl) | `test_white(m::RegModel; cross_terms=true) -> RegDiagnosticResult{T}` (also `test_white(resid, X; cross_terms=true)`) | White's general auxiliary-regression $nR^2$ test for heteroskedasticity using levels, squares, and optional cross-products |
| [`test_breusch_pagan`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/diagnostics.jl) | `test_breusch_pagan(m::RegModel; studentized=true, het_regressors=nothing) -> RegDiagnosticResult{T}` (also `test_breusch_pagan(resid, X; ...)`) | Koenker studentized (`studentized=true`) or classical Gaussian Breusch-Pagan LM test for linear variance dependence |
| [`test_glejser`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/diagnostics.jl) | `test_glejser(m::RegModel) -> RegDiagnosticResult{T}` (also `test_glejser(resid, X)`) | Glejser auxiliary regression of $|\hat{e}_i|$ on `X` testing proportional residual scale heteroskedasticity |
| [`test_harvey`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/diagnostics.jl) | `test_harvey(m::RegModel) -> RegDiagnosticResult{T}` (also `test_harvey(resid, X)`) | Harvey-Godfrey auxiliary regression of $\log(\hat{e}_i^2)$ on `X` testing multiplicative exponential heteroskedasticity |
| [`test_arch_lm`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/arch_diagnostics.jl) | `test_arch_lm(y_or_model, q::Int=5) -> NamedTuple{(:statistic, :pvalue, :q)}` | Engle's $TR^2$ ARCH(q) Lagrange Multiplier test on raw returns or standardized `AbstractVolatilityModel` innovations |
| [`test_ljung_box_squared`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/arch_diagnostics.jl) | `test_ljung_box_squared(z_or_model; lags=10) -> NamedTuple{(:statistic, :pvalue, :lags)}` | McLeod-Li / Ljung-Box portmanteau test on squared series or squared standardized volatility residuals |
| [`test_reset`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/diagnostics.jl) | `test_reset(m::RegModel; powers=2:4) -> RegDiagnosticResult{T}` | Ramsey's Regression Specification Error Test augmenting `X` with powers $\hat{y}^p$ (`powers`) via joint $F$-test |
| [`test_bds`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/bds.jl) | `test_bds(y_or_model; m=2:6, eps_frac=0.7, n_boot=0, seed=nothing, rng=Random.default_rng()) -> BDSResult{T}` | Brock-Dechert-Scheinkman correlation-integral test of i.i.d. independence on series, `AbstractARIMAModel`, or `AbstractVolatilityModel` |
| [`test_lr`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/model_comparison.jl) | `test_lr(m1, m2) -> LRTestResult{T}` | Generic nested Likelihood Ratio test ordering restricted vs unrestricted models automatically by `dof` |
| [`test_lm`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/model_comparison.jl) | `test_lm(m1, m2) -> LMTestResult{T}` | Nested Lagrange Multiplier / score test evaluated at the restricted fit (ARIMA, VAR, or ARCH/GARCH/EGARCH/GJR-GARCH volatility model pairs) |
| [`test_jarque_bera`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/normality.jl) | `test_jarque_bera(model_or_U; method=:multivariate) -> NormalityTestResult{T}` | Symmetric permutation-invariant orthogonalized multivariate (`:multivariate`) or per-series (`:component`) Jarque-Bera skewness-kurtosis normality test |
| [`test_mardia`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/normality.jl) | `test_mardia(model_or_U; type=:both) -> NormalityTestResult{T}` | Mardia affine-invariant multivariate `:skewness`, `:kurtosis`, or combined `:both` normality test on a `VARModel` or $T \times k$ matrix |
| [`test_doornik_hansen`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/normality.jl) | `test_doornik_hansen(model_or_U) -> NormalityTestResult{T}` | Doornik-Hansen correlation-orthogonalized Shenton-Bowman small-sample multivariate normality test |
| [`test_henze_zirkler`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/normality.jl) | `test_henze_zirkler(model_or_U) -> NormalityTestResult{T}` | Henze-Zirkler empirical-characteristic-function consistent omnibus multivariate normality test |
| [`normality_summary`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/normality.jl) | `normality_summary(model_or_U) -> NormalityTestSuite{T}` | Run Jarque-Bera (multivariate and component-wise), Mardia (skewness, kurtosis, combined), Doornik-Hansen, and Henze-Zirkler in one `NormalityTestSuite` |
| [`test_edf`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/edf.jl) | `test_edf(y; dist=:normal, test=:ad, params=:estimate, theta=nothing) -> EDFTestResult{T}` | Univariate EDF goodness-of-fit test (`:ks`, `:lilliefors`, `:cvm`, `:ad`, `:watson`) against seven parametric continuous distributions |
| [`test_equality`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/equality.jl) | `test_equality(y, g; test::Symbol, equal_var=true, mu=0.0, alpha=0.05) -> EqualityTestResult{T}` (also `(d::Union{CrossSectionData,PanelData}, response, class; ...)`) | Grouped equality battery across location (`:t` / `:ttest`, `:anova`, `:mann_whitney`, `:wilcoxon`, `:kruskal_wallis`, `:median`, `:van_der_waerden`) and scale (`:f`, `:bartlett`, `:levene`, `:brown_forsythe`, `:siegel_tukey`) |
| [`test_t`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/equality.jl) | `test_t(x; mu=0.0)` or `test_t(x, y; paired=false, equal_var=true, mu=0.0) -> EqualityTestResult{T}` | One-sample, paired, or two-sample pooled/Welch Student $t$-test of mean equality |
| [`test_anova`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/equality.jl) | `test_anova(y, g; equal_var=true) -> EqualityTestResult{T}` | Classic one-way ANOVA $F$-test (`equal_var=true`) or Welch heteroskedastic multi-group $F$-test (`equal_var=false`) |
| [`test_cor`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/teststat/specification/equality.jl) | `test_cor(x, y; method=:pearson, alpha=0.05, conf_level=nothing) -> CorTestResult{T}` (also `(d::Union{CrossSectionData,PanelData}, x::Symbol, y::Symbol; ...)`) | Pairwise association test via `:pearson` (Fisher-$z$ CI), `:spearman` rank correlation, or `:kendall` ($\tau_a$ exact / $\tau_b$ tie-adjusted normal) concordance |

# Examples

```julia
using MacroEconometricModels

# Cross-sectional heteroskedasticity and RESET functional-form tests on Mroz wage regression
mroz_w = keeprows(load_example(:mroz), load_example(:mroz)[:, "inlf"] .== 1.0)
m_ols = estimate_reg(mroz_w, :lwage, [:educ, :exper]; cov_type=:hc1)
report(test_white(m_ols; cross_terms=true))
report(test_breusch_pagan(m_ols; studentized=true))
report(test_reset(m_ols; powers=2:3))

# Multivariate VAR residual normality suite, Granger causality matrix, and Anderson-Darling EDF
qd = load_example(:fred_qd)
gdp, cpi, ffr = to_vector(qd, "GDPC1"), to_vector(qd, "CPIAUCSL"), to_vector(qd, "FEDFUNDS")
ok = .!isnan.(gdp) .& .!isnan.(cpi) .& .!isnan.(ffr)
Y = hcat(400.0 .* diff(log.(gdp[ok])), 400.0 .* diff(log.(cpi[ok])), diff(ffr[ok]))
m_var = estimate_var(Y, 2)

report(normality_summary(m_var))
gc_mat = test_granger_all(m_var)
report(test_edf(residuals(m_var)[:, 1]; dist=:normal, test=:ad, params=:estimate))
```

# See also

* [Linear Regression, Instrumental Variables, and Sample Selection](../regression/linear-iv.md) - `RegModel`, `vif`, and `influence_stats` paired with `test_white`, `test_breusch_pagan`, `test_breusch_godfrey`, and `test_reset`.
* [VAR and Quantile VAR Estimation](../multivariate/var.md) - `VARModel` systems diagnosed by `normality_summary`, `test_granger_all`, and `test_lr`/`test_lm`.
* [AR, ARMA, ARIMA, SARIMA, and ARFIMA](../timeseries/arima.md) - Univariate ARIMA models checked with `test_ljung_box(..., fitdf=p+q)`, `test_bds`, and `test_lr`.
* [ARCH, GARCH, EGARCH, GJR-GARCH, APARCH, CGARCH, and GARCH-MIDAS](../timeseries/garch.md) - Conditional volatility models checked with `test_arch_lm`, `test_ljung_box_squared`, `test_bds`, and `test_sign_bias`.
* [Statistical SVAR Identification (ICA, Non-Gaussian ML, GARCH, Markov-Switching)](../multivariate/svar-statistical.md) - Non-Gaussian SVAR identification motivated when `normality_summary` rejects Gaussianity.

[^src-spec]: MacroEconometricModels.jl src/teststat/specification source
[^src-reg-diag]: MacroEconometricModels.jl src/regression/linear/diagnostics.jl source
[^src-teststat-types]: MacroEconometricModels.jl src/teststat/types.jl source
[^src-core-statsapi]: MacroEconometricModels.jl src/core/statsapi.jl source
[^src-plot-teststat]: MacroEconometricModels.jl src/plotting/timeseries/teststat.jl source
[^src-summary-refs]: MacroEconometricModels.jl src/reporting/summary_refs.jl source
[^manual-serial]: Serial Correlation Diagnostics manual
[^manual-hetero]: Heteroskedasticity Diagnostics manual
[^manual-normality]: Distributional Goodness-of-Fit Tests manual
[^manual-funcform]: Functional Form Diagnostics manual
[^api-teststat]: Hypothesis Testing API reference
