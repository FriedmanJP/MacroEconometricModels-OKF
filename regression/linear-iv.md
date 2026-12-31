---
type: Feature
title: "Linear Regression, Instrumental Variables, and Sample Selection"
description: "Cross-sectional OLS, WLS, k-class 2SLS/LIML/Fuller instrumental variables, weak-IV Anderson-Rubin inference, wild cluster bootstrap, spatial Conley HAC covariance, and Heckman sample-selection estimators."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/linear
tags: [regression, ols, wls, instrumental-variables, 2sls, liml, anderson-rubin, wild-bootstrap, conley-se, heckman]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:25:26Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:27:48Z" }
sources:
  - id: src-reg-linear
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/linear
    title: "MacroEconometricModels.jl src/regression/linear source"
  - id: src-heckman
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/heckman.jl
    title: "MacroEconometricModels.jl src/regression/ldv/heckman.jl source"
  - id: manual-ols-wls
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/ols_wls.md
    title: "Least Squares Regression manual"
  - id: manual-iv
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/instrumental_variables.md
    title: "Instrumental Variables Regression manual"
  - id: manual-heckman
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/sample_selection.md
    title: "Sample Selection Models manual"
  - id: api-regression
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/regression.md
    title: "Regression Econometrics API reference"
---

The linear and instrumental-variables core in `src/regression/linear/` (together with sample-selection routines in `src/regression/ldv/heckman.jl`) implements cross-sectional Ordinary Least Squares (OLS), Weighted Least Squares (WLS), $k$-class Instrumental Variables (`:tsls`, `:liml`, `:fuller`, `:kclass`), and Heckman two-step and full-information maximum-likelihood (FIML) incidental-truncation estimators.[^src-reg-linear][^src-heckman] Every estimator accepts either raw numeric arrays or [Typed Data Containers](../data/containers.md) (`CrossSectionData` with symbol or string column selectors) and returns a `StatsAPI.RegressionModel` subtype (`RegModel` or `HeckmanModel`) supporting `coef`, `vcov`, `stderror`, `confint`, `predict`, `residuals`, `fitted`, `report`, and `refs` (plus `r2` on `RegModel`).[^manual-ols-wls][^api-regression] The shared `src/regression/linear/types.jl` module also defines `LogitModel`, `ProbitModel`, `MarginalEffects`, and `OddsRatio` for [Binary, Ordered, Multinomial, and Rational-Inattention Discrete Choice](discrete-choice.md), along with observation-level leverage and influence diagnostics (`vif`, `influence_stats`, `recursive_residuals`, `classification_table`).[^src-reg-linear]

Inference routines cover homoskedastic (`:ols`), White and MacKinnon-White heteroskedasticity-consistent (`:hc0`, `:hc1`, `:hc2`, `:hc3`), one-way cluster-robust (`:cluster`), and spatial or spatial-temporal Conley HAC (`:conley` / `conley_se`) covariance matrices.[^manual-ols-wls] In `:hc2`/`:hc3`, `_hat_diag` (`src/regression/linear/covariance.jl`, used by `_reg_vcov`) clamps hat diagonals to `[0, 1]`, while both `_reg_vcov` and shared `white_vcov` (`src/core/covariance.jl`, which does not clamp `h`) zero leverage-1 singleton observations (`1 - h_i <= 100 * eps(T)`) so roundoff noise is never amplified; `white_vcov(:hc1)` requires `n > k` (throwing `ArgumentError`), and `RegModel` display recovers cluster-$F$ denominator degrees of freedom in log-space (`logccdf`).[^src-reg-linear] When cluster counts are small ($G \lesssim 30$), `wild_cluster_bootstrap` computes Cameron-Gelbach-Miller and Roodman restricted wild cluster bootstrap $p$-values and test-inverted confidence intervals with `:rademacher` or six-point `:webb` auxiliary weights (with exact enumeration of all $2^G$ Rademacher sign vectors when $G \le 20$ and $2^G \le \texttt{n\_boot}$); on `PanelRegModel` fits it re-projects each bootstrap draw `y*` orthogonally to absorbed fixed effects via in-place alternating projections for FWL exactness on non-nested designs.[^manual-ols-wls] For instrumental-variables specifications with potentially weak excluded instruments, `test_anderson_rubin` and `anderson_rubin_ci` provide weak-instrument-robust Anderson-Rubin hypothesis tests (exact-size `F(q, n - m)` under `:ols` normality; asymptotic $\chi^2_{\mathrm{df}_{\mathrm{eff}}}/\mathrm{df}_{\mathrm{eff}}$ using rank-adjusted Moore-Penrose Wald forms via `_ar_psd_wald`, which drops negative and `<= eps(T)^(3/4) * λ_max` eigenvalues across all non-`:ols` covariances including `:hac`, and applies leverage-1 zeroing under `:hc2`/`:hc3`) and grid-inverted confidence sets—detecting bounded intervals, disconnected unions, empty sets, or unbounded real-line regions—on both cross-sectional `RegModel` IV fits and panel `PanelIVModel` fits.[^manual-iv]

In matrix calls `estimate_reg(y, X)` and `estimate_iv(y, X, Z; endogenous=...)`, include an explicit intercept column (`ones(n)`) in `X` (and `Z`), whereas `CrossSectionData` methods prepend an intercept automatically when `intercept=true`.[^manual-ols-wls][^manual-iv] Rank-deficient design columns are omitted cleanly by default (`collinearity=:omit`) rather than failing with singular normal equations, and Heckman sample-selection models should include at least one valid exclusion restriction in the selection matrix `Z` to avoid identification solely off functional-form nonlinearity of the inverse Mills ratio.[^manual-ols-wls][^manual-heckman] Residual heteroskedasticity, autocorrelation, and functional-form tests on a fitted `RegModel` are provided in [Residual, Distributional, and Specification Diagnostics](../teststat/diagnostics.md).

# Functions and types

## Model and result types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`RegModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/types.jl) | `struct RegModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Fitted OLS, WLS, or $k$-class IV regression model storing `beta`, `vcov_mat`, `residuals`, `fitted`, `r2`, `adj_r2`, `f_stat`, first-stage IV diagnostics, and `cov_type` |
| [`HeckmanModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/types.jl) | `struct HeckmanModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Heckman sample-selection model storing outcome slopes `beta`, selection probit parameters `gamma`, `rho`, `sigma`, `lambda`, inverse Mills ratios `mills`, `method` (`:two_step` or `:mle`), `converged` (propagating Stage-1 probit convergence in `:two_step`), and `cov_type` (backward-compatible constructors default `:ols`/`:mle`) |
| [`LogitModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/types.jl) | `struct LogitModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Binary logistic regression container populated by `estimate_logit` with `beta`, `vcov_mat`, deviance `residuals`, `fitted` probabilities, `loglik`, and McFadden `pseudo_r2` |
| [`ProbitModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/types.jl) | `struct ProbitModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Binary probit regression container populated by `estimate_probit` with `beta`, `vcov_mat`, deviance `residuals`, `fitted` probabilities, `loglik`, and McFadden `pseudo_r2` |
| [`MarginalEffects`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/types.jl) | `struct MarginalEffects{T<:AbstractFloat}` | Delta-method marginal effects table (`effects`, `se`, `z_stat`, `p_values`, `ci_lower`, `ci_upper`, `type` $\in \{`:ame`, `:mem`, `:mer`\}$) across binary, Tobit, count, and panel binary models |
| [`OddsRatio`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/types.jl) | `struct OddsRatio{T<:AbstractFloat}` | Exponentiated slope ratios (`or`, delta-method `se`, and asymmetric log-scale confidence bounds `ci_lower`, `ci_upper`) for binary logit odds ratios and count-model incidence rate ratios |
| [`AndersonRubinTest`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/anderson_rubin.jl) | `struct AndersonRubinTest{T<:AbstractFloat} <: StatsAPI.HypothesisTest` | Weak-instrument-robust Anderson-Rubin test result storing `beta0`, `statistic`, `p_value`, rank-adjusted `df1`, `df2`, `distribution`, `cov_type`, and `endog_names` (implements `pvalue`, `dof` -> `df1`, `refs`, and `plot_result`) |
| [`AndersonRubinCI`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/anderson_rubin.jl) | `struct AndersonRubinCI{T<:AbstractFloat}` | Inverted single-endogenous-regressor Anderson-Rubin confidence set storing `intervals`, `is_empty`, `is_whole_line`, `bounded`, `wald_lower`, `wald_upper`, and `critical_value` (supports `refs` and `plot_result`) |
| [`WildClusterBootstrap`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/wildboot.jl) | `struct WildClusterBootstrap{T<:AbstractFloat}` | Restricted wild cluster bootstrap result storing `t_stat`, symmetric `p_value` (`StatsAPI.pvalue`), `p_value_equaltail`, test-inverted `ci_lower`/`ci_upper`, `t_boot`, `n_boot`, and `n_clusters` (supports `refs` and `plot_result`) |
| [`InfluenceStats`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/types.jl) | `struct InfluenceStats{T<:AbstractFloat}` | Observation-level regression diagnostics storing leverage `hat`, internal/external studentized residuals, `dffits`, `cooksd`, `dfbetas`, `high_leverage`, and `influential` indices |

## Estimation, robust inference, and diagnostic functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`estimate_reg`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/estimation.jl) | `estimate_reg(y, X; cov_type=:hc1, weights=nothing, varnames=nothing, clusters=nothing, coords=nothing, cutoff=0.0, conley_kernel=:bartlett, conley_metric=:euclidean, time=nothing, time_cutoff=0, conley_psd=true, collinearity=:omit, depvar="y") -> RegModel{T}` | Estimate cross-sectional OLS or WLS (also dispatches on `CrossSectionData`) with HC0--HC3, cluster, or Conley spatial-HAC covariance |
| [`conley_se`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/covariance.jl) | `conley_se(m::RegModel; coords, cutoff, kernel=:bartlett, metric=:euclidean, time=nothing, time_cutoff=0, time_kernel=:bartlett, psd=true) -> NamedTuple{(:vcov, :se, :adjusted)}` | Compute Conley spatial or spatial-temporal HAC covariance (`:bartlett` or `:uniform` kernel; `:euclidean` or `:haversine` distance in km), standard errors, and PSD-clipping flag |
| [`wild_cluster_bootstrap`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/wildboot.jl) | `wild_cluster_bootstrap(model, coefficient, null_value=0.0; clusters=nothing, n_boot=999, weights=:rademacher, imposenull=true, ci=true, conf_level=DEFAULT_CI_MICRO, ci_gridpoints=25, enumerate=nothing, seed=nothing, rng=Random.default_rng()) -> WildClusterBootstrap{T}` | Perform few-cluster restricted wild cluster bootstrap testing and grid-inverted CIs on non-IV `RegModel` (`clusters` required) or `model=:fe` `PanelRegModel` (`clusters` defaults to entity IDs) |
| [`test_anderson_rubin`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/anderson_rubin.jl) | `test_anderson_rubin(model, beta0; cov_type=nothing, clusters=nothing) -> AndersonRubinTest{T}` | Weak-instrument-robust Anderson-Rubin joint test of $H_0: \beta_{\mathrm{endog}} = \beta_0$ on an IV `RegModel` or `PanelIVModel` |
| [`anderson_rubin_ci`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/anderson_rubin.jl) | `anderson_rubin_ci(model; conf_level=DEFAULT_CI_MICRO, n_grid=1001, span=20, grid=nothing, cov_type=nothing, clusters=nothing) -> AndersonRubinCI{T}` | Invert the Anderson-Rubin statistic over a grid around the IV point estimate for a single endogenous regressor |
| [`vif`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/diagnostics.jl) | `vif(m::RegModel) -> Vector{T}` | Compute Variance Inflation Factors $\mathrm{VIF}_j = 1 / (1 - R_j^2)$ for non-constant regressors in a fitted `RegModel` |
| [`influence_stats`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/stability.jl) | `influence_stats(m::RegModel) -> InfluenceStats{T}` | Compute hat-matrix leverage, studentized residuals, DFFITS, Cook's distance, and DFBETAS on non-omitted columns of an OLS/WLS `RegModel` (guarding exact zero-residual fits) |
| [`recursive_residuals`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/stability.jl) | `recursive_residuals(m::RegModel) -> Vector{T}` | Compute Brown-Durbin-Evans standardized one-step-ahead recursive prediction errors (length `n - k`) via Sherman-Morrison updates with subspace tracking |
| [`odds_ratio`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/margins.jl) | `odds_ratio(m::LogitModel; conf_level=DEFAULT_CI_MICRO) -> OddsRatio{T}` | Compute exponentiated odds ratios $\exp(\hat{\beta}_j)$ with delta-method standard errors for a binary `LogitModel` |
| [`classification_table`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/diagnostics.jl) | `classification_table(m::Union{LogitModel,ProbitModel}; threshold=0.5) -> Dict{String,Any}` | Tabulate confusion matrix, accuracy, sensitivity, specificity, precision, and F1 score under string keys (`"confusion"`, `"accuracy"`, etc.) at cutoff `threshold` |
| [`estimate_iv`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/iv.jl) | `estimate_iv(y, X, Z; endogenous=Int[], method=:tsls, k=nothing, fuller_a=1.0, cov_type=:hc1, clusters=nothing, varnames=nothing, depvar="y") -> RegModel{T}` | Companion $k$-class IV estimator (`:tsls`, `:liml`, `:fuller`, `:kclass`; `:ols` variance uses `ssr/(n - k_eff)` and conditional `σ² A⁻¹(W'W)A⁻¹` across $k$-class fits; also dispatched on `CrossSectionData` in `../data/containers.md`) |
| [`estimate_heckman`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/ldv/heckman.jl) | `estimate_heckman(y, X, d, Z; method=:two_step, cov_type=:mle, clusters=nothing, outcome_names=nothing, select_names=nothing, max_iter=1000, tol=default_abstol(T), depvar="y") -> HeckmanModel{T}` | Companion Heckman two-step Mills-ratio and bivariate-normal FIML sample-selection estimator (`cov_type` in `:mle`, `:ols`, `:hc0`, `:hc1`, `:cluster`; propagates Stage-1 probit convergence in `:two_step`; also dispatched on `CrossSectionData`) |

# Examples

```julia
using MacroEconometricModels

mroz = load_example(:mroz)
mroz_w = keeprows(mroz, mroz[:, "inlf"] .== 1.0)

# Heteroskedasticity-robust OLS and Variance Inflation Factors
m_ols = estimate_reg(mroz_w, :lwage, [:educ, :exper, :expersq, :city]; cov_type=:hc1)
report(m_ols)
v_ols = vif(m_ols)

# 2SLS instrumental variables with weak-IV-robust Anderson-Rubin inference
m_iv = estimate_iv(mroz_w, :lwage, [:exper, :expersq], [:educ],
                   [:motheduc, :fatheduc]; cov_type=:hc1)
report(m_iv)
report(test_anderson_rubin(m_iv, 0.05))
report(anderson_rubin_ci(m_iv))

# Heckman two-step sample-selection correction on full sample (participants + non-participants)
m_hk = estimate_heckman(mroz, :lwage, [:educ, :exper, :expersq],
                        :inlf, [:nwifeinc, :educ, :exper, :expersq, :age, :kidslt6, :kidsge6];
                        method=:two_step)
report(m_hk)
```

# See also

* [Quantile, Penalized, Robust Regression, and Variable Selection](quantile-penalized-robust.md) - Check-loss quantile regression, LASSO/ridge/elastic-net regularization, M/MM outlier-robust regression, and GETS subset selection.
* [Binary, Ordered, Multinomial, and Rational-Inattention Discrete Choice](discrete-choice.md) - `estimate_logit` and `estimate_probit` estimators returning `LogitModel` and `ProbitModel`.
* [Static, Dynamic, IV, Nonlinear, and Heterogeneous Panel Estimators](panel.md) - Panel FE/RE/HDFE regressions and `PanelIVModel` compatible with `wild_cluster_bootstrap` and `test_anderson_rubin`.
* [Parameter Stability and Multiple Structural Break Tests](../teststat/structural-breaks.md) - Chow (`test_chow` restricts to non-omitted columns when `m.omitted` is set), CUSUM, and CUSUMSQ tests built on `RegModel` and `recursive_residuals`.
* [Residual, Distributional, and Specification Diagnostics](../teststat/diagnostics.md) - White, Breusch-Pagan, Breusch-Godfrey, and Ramsey RESET tests on fitted `RegModel` objects.
* [Typed Data Containers](../data/containers.md) - `CrossSectionData` tabular dispatch wrappers for cross-sectional estimators.

[^src-reg-linear]: MacroEconometricModels.jl src/regression/linear source
[^src-heckman]: MacroEconometricModels.jl src/regression/ldv/heckman.jl source
[^manual-ols-wls]: Least Squares Regression manual
[^manual-iv]: Instrumental Variables Regression manual
[^manual-heckman]: Sample Selection Models manual
[^api-regression]: Regression Econometrics API reference
