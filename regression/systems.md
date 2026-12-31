---
type: Feature
title: "Seemingly Unrelated Regressions and Three-Stage Least Squares"
description: "Multi-equation Seemingly Unrelated Regressions (SUR) with optional Gaussian-MLE iteration and linear cross-equation restrictions, alongside Three-Stage Least Squares (3SLS) simultaneous-system estimation."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/systems
tags: [regression, sur, 3sls, simultaneous-equations, fgls, zellner, systems-estimation]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T08:59:45Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:22:15Z" }
sources:
  - id: src-systems
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/regression/systems
    title: "MacroEconometricModels.jl src/regression/systems source"
  - id: manual-systems
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/regression/equation_systems.md
    title: "Simultaneous Equation Systems manual"
  - id: api-regression
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/regression.md
    title: "Regression Econometrics API reference"
---

The multi-equation systems module in `src/regression/systems/` implements Zellner's Seemingly Unrelated Regressions (`estimate_sur` -> `SURModel`) and Zellner-Theil Three-Stage Least Squares (`estimate_3sls` -> `ThreeSLSModel`) for $M$-equation cross-sectional or time-series systems sharing a common sample length $T$ and correlated cross-equation disturbances $\Sigma = \mathbb{E}[\varepsilon_t \varepsilon_t']$.[^src-systems][^manual-systems] When equation-specific regressor matrices $X_1, \dots, X_M$ differ across equations—or when cross-equation linear equality restrictions $R\beta = r$ bind—feasible generalized least squares (FGLS) achieves strict asymptotic efficiency gains over equation-by-equation OLS or 2SLS in [Linear Regression, Instrumental Variables, and Sample Selection](linear-iv.md).[^manual-systems]

In `estimate_sur`, equation-by-equation OLS residuals initialize the $M \times M$ cross-equation covariance estimate $\hat{\Sigma}$; setting `iterate=true` iterates the FGLS system step and $\hat{\Sigma}$ update to convergence at the Gaussian maximum-likelihood fixed point, which ensures invariance to which equation is dropped in singular demand or portfolio share systems.[^src-systems][^manual-systems] Passing `restrict=(R, r)` enforces exact linear restrictions across stacked system coefficients via Lagrangian saddle-point projection. For simultaneous systems containing endogenous right-hand-side variables, `estimate_3sls` supports either a shared system instrument matrix (`instruments=:common`) or equation-specific instrument blocks (`instruments=:perequation`) using a whitened-QR GMM-3SLS system step.[^src-systems][^manual-systems]

Each equation in `eqs` is passed as a `(y_j, X_j)` or `(y_j, X_j, varnames_j)` tuple with an explicit intercept column included in `X_j` (and in `Z` for 3SLS) whenever an intercept is desired.[^manual-systems] Both `SURModel` and `ThreeSLSModel` report McElroy's system $R^2$ (`mcelroy_r2`), residual covariance determinant `det_sigma`, stacked `coef` and `vcov`, per-equation in-sample and out-of-sample `predict(m)` / `predict(m, Xs)` (`Xs::AbstractVector{<:AbstractMatrix}` with one design matrix per equation), and publication tables via `report([io,] m; conf_level=default_ci_level(m))` and `refs`; for overidentified nonlinear or heteroskedasticity- and autocorrelation-robust moment systems, use [Generalized and Simulated Method of Moments](gmm-smm.md), and for dynamic reduced-form or structural vector autoregressions, see [VAR and Quantile VAR Estimation](../multivariate/var.md).[^api-regression]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`SURModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/systems/types.jl) | `struct SURModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Fitted SUR system storing `eqnames`, per-equation `varnames`, `betas`, `ses`, `residuals`, and `fitted`, stacked `vcov_mat`, $M \times M$ `Sigma`, `det_sigma`, `mcelroy_r2`, `loglik`, `iterations`, and `iterated` |
| [`ThreeSLSModel`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/systems/types.jl) | `struct ThreeSLSModel{T<:AbstractFloat} <: StatsAPI.RegressionModel` | Fitted 3SLS simultaneous system storing `eqnames`, per-equation `varnames`, `betas`, `ses`, `residuals`, `fitted`, and `n_instruments`, stacked `vcov_mat`, $M \times M$ `Sigma`, `det_sigma`, and `mcelroy_r2` |
| [`estimate_sur`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/systems/sur.jl) | `estimate_sur(eqs::AbstractVector; iterate=false, tol=default_abstol(Float64), max_iter=100, restrict=nothing, eqnames=nothing) -> SURModel{Float64}` | Estimate an $M$-equation Seemingly Unrelated Regressions system via two-step or iterated Gaussian-MLE FGLS with optional `restrict=(R, r)` cross-equation constraints |
| [`estimate_3sls`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/regression/systems/threesls.jl) | `estimate_3sls(eqs::AbstractVector, Z; instruments=:common, eqnames=nothing) -> ThreeSLSModel{Float64}` | Estimate a simultaneous-equation system by Three-Stage Least Squares using a shared instrument matrix (`:common`) or per-equation instrument matrices (`:perequation`) |

# Examples

```julia
using MacroEconometricModels

pd_g = load_example(:grunfeld)
ge = group_data(pd_g, "General Electric")
wh = group_data(pd_g, "Westinghouse")

X_ge = hcat(ones(20), ge.data[:, 2], ge.data[:, 3])
X_wh = hcat(ones(20), wh.data[:, 2], wh.data[:, 3])
eqs = [
    (ge.data[:, 1], X_ge, ["const", "value", "capital"]),
    (wh.data[:, 1], X_wh, ["const", "value", "capital"]),
]

# Iterated SUR (Gaussian MLE) and cross-equation 3SLS on the two-firm investment system
m_sur  = estimate_sur(eqs; iterate=true, eqnames=["GE", "Westinghouse"])
Z_sys  = hcat(ones(20), ge.data[:, 3], wh.data[:, 3], wh.data[:, 2])
m_3sls = estimate_3sls(eqs, Z_sys; instruments=:common, eqnames=["GE", "Westinghouse"])
report(m_sur)
report(m_3sls)
```

# See also

* [Linear Regression, Instrumental Variables, and Sample Selection](linear-iv.md) - Single-equation OLS and 2SLS estimators that initialize SUR and 3SLS steps.
* [Generalized and Simulated Method of Moments](gmm-smm.md) - System moment estimation under conditional heteroskedasticity or autocorrelation.
* [Static, Dynamic, IV, Nonlinear, and Heterogeneous Panel Estimators](panel.md) - Pooled cross-entity panel estimators for stacked longitudinal systems.
* [VAR and Quantile VAR Estimation](../multivariate/var.md) - Dynamic reduced-form multivariate systems with shared lagged regressors.

[^src-systems]: MacroEconometricModels.jl src/regression/systems source
[^manual-systems]: Simultaneous Equation Systems manual
[^api-regression]: Regression Econometrics API reference
