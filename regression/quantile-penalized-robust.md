---
type: Feature
title: "Quantile, Penalized, Robust Regression, and Variable Selection"
description: "Conditional quantile regression, elastic-net/LASSO/ridge coordinate-descent regularization, Huber/Tukey M- and MM-robust regression, and stepwise/GETS automated variable selection."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/linear
tags: [regression, quantile-regression, lasso, ridge, elastic-net, robust-regression, m-estimation, mm-estimation, gets, variable-selection]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T08:59:45Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:27:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:22:15Z" }
sources:
  - id: src-reg-linear
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/linear
    title: "MacroEconometricModels.jl src/regression/linear source"
  - id: manual-quantile
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/quantile_regression.md
    title: "Quantile Regression manual"
  - id: manual-penalized
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/penalized_regression.md
    title: "Penalized Regression manual"
  - id: manual-robust
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/robust_regression.md
    title: "Outlier-Robust Regression manual"
  - id: manual-ols-wls
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/ols_wls.md
    title: "Least Squares Regression manual"
  - id: api-regression
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/regression.md
    title: "Regression Econometrics API reference"
---

Beyond least-squares conditional means in [Linear Regression, Instrumental Variables, and Sample Selection](linear-iv.md), `src/regression/linear/` provides four cross-sectional alternatives tailored to distributional heterogeneity, high-dimensional predictor screening, heavy-tailed contamination, and general-to-specific model reduction.[^src-reg-linear][^api-regression] Koenker-Bassett conditional quantile regression (`QuantileRegModel`, fitted via `estimate_qreg`) minimizes asymmetric check loss across single or multiple quantile levels $\tau \in (0, 1)$ using either a primal-dual interior-point linear program (`:ipm`) or IRLS smoothing (`:irls`), with i.i.d. sparsity (`:iid`), Powell kernel sandwich (`:sandwich`), or $xy$-pair bootstrap (`:bootstrap`) covariance estimation.[^manual-quantile]

High-dimensional $\ell_1/\ell_2$ shrinkage (`PenalizedRegModel`) is implemented through `estimate_elastic_net` and its specializations `estimate_lasso` ($\alpha = 1$) and `estimate_ridge` ($\alpha = 0$).[^manual-penalized] Ridge paths solve in closed form, whereas LASSO and elastic-net paths run warm-started cyclic coordinate descent with soft-thresholding, active-set cycling, and strong-rule screening across log-spaced penalty grids, supporting $K$-fold or expanding time-series cross-validation (`:cv`), information criteria (`:aic`, `:bic`, `:ebic`), Zou adaptive weights (`adaptive=true`), and Belloni-Chernozhukov post-LASSO OLS refitting (`post=true`).[^manual-penalized] Outlier-resistant estimation (`RobustRegModel`, fitted via `estimate_robust`) implements Huber and Tukey bisquare IRLS M-estimation (`method=:m`) as well as high-breakdown Yohai MM-estimation (`method=:mm`, forcing `psi=:bisquare`) seeded by fast-S subsampling.[^manual-robust] For automated subset reduction on top of `estimate_reg`, `select_variables` supports forward, backward, bidirectional stepwise, exhaustive best-subset, and Hendry-Krolzig LSE general-to-specific (`:gets`) multi-path search gated by Breusch-Godfrey serial-correlation and Jarque-Bera normality tests, with a post-selection parsimonious-encompassing $F$-test against the GUM stored whenever a strict subset is selected.[^manual-ols-wls]

Because `estimate_elastic_net`, `estimate_lasso`, and `estimate_ridge` center `y` and fit an unpenalized intercept `beta0` internally, callers passing a raw design matrix `X` should omit any constant column of ones (and `CrossSectionData` methods default to `intercept=false` accordingly).[^manual-penalized] All fitted models integrate with `StatsAPI` (`coef`, `fitted`, `residuals`, `predict`), `report`, and `refs`, and `SelectionResult.final` stores a refitted `RegModel` ready for downstream inference or [Typed Data Containers](../data/containers.md) workflows.[^src-reg-linear]

# Functions and types

## Model and result types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`QuantileRegModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/quantile.jl) | `struct QuantileRegModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Single- or multi-quantile regression container storing `taus`, $k \times Q$ `beta` and `stderr` matrices, per-quantile `vcov_mats`, `fitted`, `residuals`, Koenker-Machado `pseudo_r2`, and `se_type` (`:iid` sparsity excludes up to `k` interpolated zero-residual LP basis points) |
| [`PenalizedRegModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/types.jl) | `struct PenalizedRegModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Regularized regression container storing selected slopes `beta`, unpenalized intercept `beta0`, mixing `alpha`, selected `lambda`, full `lambda_path`/`coef_path`, `active_set`, and `df_star` (`StatsAPI.adjr2` uses `df_star` in its residual denominator) |
| [`RobustRegModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/types.jl) | `struct RobustRegModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Outlier-robust regression container storing `beta`, Huber-Ronchetti sandwich `vcov_mat`, `scale` (normalized MAD or Proposal-2 scale for `:m`; S-scale for `:mm`), final IRLS `weights`, `psi` (`:huber` or `:bisquare`), `method` (`:m` or `:mm`), and `robust_r2` (supports `StatsAPI.predict(m, X_new)`) |
| [`SelectionResult`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/types.jl) | `struct SelectionResult{T<:AbstractFloat}` | Variable-selection output storing `method`, effective `criterion` (`:bic` when `:best_subset`/`:gets` is called with default `:pvalue`), `selected` column indices, forced nonzero-constant `keep` indices, step or multi-size best-subset `path`, GETS `terminal_models` and encompassing $F$-test, and refitted `final::RegModel{T}` |

## Estimation and selection functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`estimate_elastic_net`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/penalized.jl) | `estimate_elastic_net(y, X; alpha=1.0, lambda=:cv, nlambda=100, lambda_min_ratio=1e-4, select=:cv, cv=:kfold, nfolds=10, adaptive=false, adaptive_gamma=1.0, post=false, standardize=true, varnames=nothing, seed=nothing, rng=nothing, tol=1e-9, maxit=100_000, depvar="y") -> PenalizedRegModel{T}` | Fit an elastic-net regularization path ($\alpha \in [0, 1]$) with CV or IC tuning, optional adaptive weights, and optional post-selection OLS refit (also dispatches on `CrossSectionData`) |
| [`estimate_lasso`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/penalized.jl) | `estimate_lasso(y, X; kwargs...) -> PenalizedRegModel{T}` | Fit an $\ell_1$-penalized LASSO path (`alpha=1`), forwarding all tuning, adaptive-LASSO, and post-LASSO keywords to `estimate_elastic_net` (also dispatches on `CrossSectionData`) |
| [`estimate_ridge`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/penalized.jl) | `estimate_ridge(y, X; kwargs...) -> PenalizedRegModel{T}` | Fit a closed-form $\ell_2$-penalized ridge path (`alpha=0`) with CV or IC penalty selection (also dispatches on `CrossSectionData`) |
| [`select_variables`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/selection.jl) | `select_variables(y, X; method=:bidirectional, criterion=:pvalue, p_enter=0.05, p_remove=0.10, p_gets=0.05, diag_level=0.05, bg_lags=1, keep=nothing, varnames=nothing) -> SelectionResult{T}` | Automated subset selection via `:forward`, `:backward`, `:bidirectional`, `:best_subset` (recording best IC per subset size `0:m` in `path`), or `:gets` general-to-specific multi-path reduction (defaulting `:pvalue` to `:bic` for `:best_subset`/`:gets`) |
| [`estimate_qreg`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/quantile.jl) | `estimate_qreg(y, X, tau=0.5; cov_type=:iid, solver=:ipm, varnames=nothing, n_boot=500, seed=nothing, rng=Random.default_rng(), conf_level=DEFAULT_CI_MICRO, max_iter=nothing) -> QuantileRegModel{T}` | Companion conditional quantile regression estimator for scalar or vector `tau` (`:robust` aliases `:sandwich`; also dispatched on `CrossSectionData` in `../data/containers.md`) |
| [`estimate_robust`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/linear/robust.jl) | `estimate_robust(y, X; psi=:huber, method=:m, k=nothing, max_iter=50, tol=max(T(1e-6), default_abstol(T)), scale_update=:mad, rng=Random.default_rng(), seed=nothing, n_resample=500, varnames=nothing, depvar="y") -> RobustRegModel{T}` | Companion Huber/bisquare M-estimator and fast-S/bisquare MM-estimator (also dispatched on `CrossSectionData` in `../data/containers.md`) |

# Examples

```julia
using MacroEconometricModels, Random

rng = Xoshiro(20260504)
mroz = load_example(:mroz)
mroz_w = keeprows(mroz, mroz[:, "inlf"] .== 1.0)

# Multi-quantile log-wage regression at 25th, 50th, and 75th percentiles
m_qr = estimate_qreg(mroz_w, :lwage, [:educ, :exper, :expersq, :city],
                     [0.25, 0.50, 0.75]; cov_type=:sandwich)
report(m_qr)

# BIC-tuned LASSO and 10-fold CV elastic net (no explicit constant column needed)
preds = [:educ, :exper, :expersq, :age, :kidslt6, :kidsge6, :city, :unem, :nwifeinc]
m_las = estimate_lasso(mroz_w, :lwage, preds; select=:bic)
m_en  = estimate_elastic_net(mroz_w, :lwage, preds; alpha=0.5, select=:cv, rng=rng)
report(m_las)

# High-breakdown MM robust regression on Brownlee stack-loss data
sl = load_example(:stackloss)
m_mm = estimate_robust(sl, Symbol("stack.loss"),
                       [Symbol("Air.Flow"), Symbol("Water.Temp"), Symbol("Acid.Conc.")];
                       method=:mm, rng=rng)
report(m_mm)
```

# See also

* [Linear Regression, Instrumental Variables, and Sample Selection](linear-iv.md) - Baseline OLS/WLS `RegModel` wrapped by `select_variables` and post-LASSO refits.
* [Kernel Density, Local Polynomial, LOWESS, Binscatter, and Spline Nonparametrics](nonparametric.md) - Penalized B-spline series smoothing composing `bspline_basis` with `estimate_ridge`.
* [VAR and Quantile VAR Estimation](../multivariate/var.md) - Multivariate quantile autoregressions extending check-loss estimation to dynamic systems.
* [Residual, Distributional, and Specification Diagnostics](../teststat/diagnostics.md) - Residual diagnostics (`test_breusch_godfrey`, `test_jarque_bera`) gating `:gets` reductions.
* [Typed Data Containers](../data/containers.md) - `CrossSectionData` dispatch methods for `estimate_qreg`, `estimate_robust`, and penalized estimators.

[^src-reg-linear]: MacroEconometricModels.jl src/regression/linear source
[^manual-quantile]: Quantile Regression manual
[^manual-penalized]: Penalized Regression manual
[^manual-robust]: Outlier-Robust Regression manual
[^manual-ols-wls]: Least Squares Regression manual
[^api-regression]: Regression Econometrics API reference
