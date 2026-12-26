---
type: Feature
title: "Kalman Filtering, Long-Run Variance, and Robust Covariance Kernels"
description: "Discrete algebraic Riccati steady-state Kalman filtering alongside White heteroskedasticity-consistent, Newey-West HAC, Driscoll-Kraay spatial-panel, and Andrews/VARHAC long-run covariance kernels."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/math/kalman_kernel.jl
tags: [infrastructure, kalman-filter, dare, covariance, hac, newey-west, driscoll-kraay, varhac]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:15:00Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
sources:
  - id: src-kalman-kernel
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/math/kalman_kernel.jl
    title: "MacroEconometricModels.jl src/math/kalman_kernel.jl source"
  - id: src-math-dir
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/302b4ed1/src/math
    title: "MacroEconometricModels.jl src/math directory"
  - id: src-covariance
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/covariance.jl
    title: "MacroEconometricModels.jl src/core/covariance.jl source"
  - id: src-lrvar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/lrvar.jl
    title: "MacroEconometricModels.jl src/core/lrvar.jl source"
  - id: manual-kalman
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/infrastructure/linear_kalman_kernels.md
    title: "Linear Algebra Kernels manual page"
  - id: manual-nonlin
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/infrastructure/nonlinear_optimization_quadrature.md
    title: "Nonlinear Numerical Solvers manual page"
---

Shared numerical kernels in `src/math/` and `src/core/` provide zero-weakdep linear-algebra, filtering, optimization, quadrature, and robust-covariance primitives used across every econometric and structural pillar.[^src-math-dir][^src-covariance] For linear-Gaussian state-space systems $\alpha_{t+1} = b + T_t \alpha_t + \eta_t$ ($\operatorname{Cov}(\eta_t) = R Q R'$) and $y_t = d + Z \alpha_t + \nu_t$ ($\operatorname{Cov}(\nu_t) = H$, optional cross-covariance $G = \operatorname{Cov}(\eta_t, \nu_t)$), `src/math/kalman_kernel.jl` implements Joseph-form positive-semi-definite covariance updates, per-period `NaN` row dropping, Rauch-Tung-Striebel smoothing, and Durbin-Koopman simulation smoothing.[^src-kalman-kernel][^manual-kalman] `steady_state_kalman` solves the discrete-time algebraic Riccati equation (DARE) via a four-stage escalation ladder—$2n \times 2n$ symplectic real Schur, Van Dooren QR-compressed extended pencil for singular or zero $H$, Structure-Preserving Doubling, and Newton-Kleinman Lyapunov polish—returning `SteadyStateKalman` with stabilizing closed-loop eigenvalues inside the unit circle.[^manual-kalman] Internal `src/math/` modules likewise supply `ForwardDiff`-preserving condition-guarded `robust_inv` and scale-relative `safe_cholesky_jitter`, Powell Dogleg trust-region root-finding, L-BFGS/Brent optimization, Golub-Welsch Gauss-Hermite/Gauss-Legendre quadrature, and Type-II Anderson acceleration.[^manual-kalman][^manual-nonlin]

Heteroskedasticity-, autocorrelation-, and spatial-correlation-robust sandwich covariance estimators dispatch through `AbstractCovarianceEstimator` and `robust_vcov` across [linear and IV regressions](../regression/linear-iv.md), [local projections](../multivariate/local-projections.md), [panel models](../regression/panel.md), and [GMM](../regression/gmm-smm.md).[^src-covariance] `white_vcov` (`WhiteEstimator`) implements `:hc0`, `:hc1`, leverage-adjusted `:hc2`, and jackknife-approximated `:hc3` variances; `newey_west` (`NeweyWestEstimator`) computes Bartlett, Parzen, Quadratic Spectral (`:qs`), or Tukey-Hanning kernel HAC covariances with optional VAR(1) prewhitening and automatic lag selection (`optimal_bandwidth_andrews`, `optimal_bandwidth_nw94`); `driscoll_kraay` (`DriscollKraayEstimator`) applies `lrcov` to the moment matrix `X .* u` in a single-time-series context (period-summed cross-sectional panel Driscoll-Kraay uses the internal `_panel_driscoll_kraay_vcov` helper in `src/regression/panel/covariance.jl`); and `register_cov_estimator!` registers user-defined `AbstractCovarianceEstimator` subtypes.[^src-covariance]

Complementing regression sandwich estimators, `src/core/lrvar.jl` estimates univariate and multivariate zero-frequency spectral long-run variances directly on residual or score series for [unit-root](../teststat/unit-root.md), [cointegration](../teststat/cointegration.md), and forecast-evaluation tests.[^src-lrvar] `lrvar` and `lrcov` compute symmetric two-sided kernel long-run covariance matrices $\Omega = \Gamma_0 + \sum_{j \ge 1} w_j (\Gamma_j + \Gamma_j')$, `lrcov_oneside` returns the one-sided autocovariance sum $\Lambda = \sum_{j \ge 0} w_j \Gamma_j$ needed for Phillips-Perron and FM-OLS bias corrections ($\Omega = \Lambda + \Lambda' - \Gamma_0$), and `varhac` implements Den Haan and Levin's parametric VARHAC estimator selecting a common VAR lag order across equations via `:aic` or `:bic` without kernel bandwidth tuning; note that `steady_state_kalman` throws `ArgumentError` if the state-space pair is unstabilizable or undetectable so no stabilizing PSD Riccati solution exists.[^src-lrvar][^manual-kalman]

# Functions and types

## Steady-state Kalman and covariance estimator types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [SteadyStateKalman](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/math/kalman_kernel.jl) | `struct SteadyStateKalman{T<:AbstractFloat}` | Stabilizing DARE Kalman solution storing `P_pred`, `P_filt`, `K_gain`, `F_innov`, and `closed_loop_eigs` (supports `report` and `refs`). |
| [AbstractCovarianceEstimator](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/covariance.jl) | `abstract type AbstractCovarianceEstimator end` | Abstract supertype for pluggable sandwich parameter-covariance estimators dispatched via `robust_vcov`. |
| [WhiteEstimator](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/covariance.jl) | `WhiteEstimator(; variant::Symbol=:hc0)` | Heteroskedasticity-consistent covariance specification supporting `:hc0`, `:hc1`, `:hc2`, and `:hc3`. |
| [NeweyWestEstimator](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/covariance.jl) | `NeweyWestEstimator(; bandwidth::Int=0, kernel::Symbol=:bartlett, prewhiten::Bool=false)` | HAC covariance specification (`bandwidth=0` triggers automatic Andrews AR(1) plug-in; kernels `:bartlett`, `:parzen`, `:quadratic_spectral`/`:qs`, `:tukey_hanning`). |
| [DriscollKraayEstimator](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/covariance.jl) | `DriscollKraayEstimator(; bandwidth::Int=0, kernel::Symbol=:bartlett)` | Driscoll-Kraay covariance specification (`bandwidth=0` triggers automatic Andrews AR(1) plug-in; kernels `:bartlett`, `:parzen`, `:quadratic_spectral`/`:qs`, `:tukey_hanning`). |

## Riccati Kalman, robust sandwich covariance, and long-run variance functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [steady_state_kalman](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/math/kalman_kernel.jl) | `steady_state_kalman(Z, H, Tt, RQR; G=nothing) -> SteadyStateKalman` | Solve the filtering discrete algebraic Riccati equation (supporting singular $H$ and state-measurement cross-covariance $G$). |
| [robust_vcov](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/covariance.jl) | `robust_vcov(X::AbstractMatrix, residuals::AbstractVecOrMat, estimator::AbstractCovarianceEstimator) -> Matrix` | Compute a robust parameter covariance matrix for univariate or multi-equation residuals by dispatching on `estimator`. |
| [white_vcov](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/covariance.jl) | `white_vcov(X::AbstractMatrix, residuals::AbstractVecOrMat; variant=:hc0[, XtX_inv=nothing]) -> Matrix` | Compute White heteroskedasticity-consistent sandwich covariance (`:hc0`, `:hc1`, `:hc2`, `:hc3`; `XtX_inv` on vector `residuals` only). |
| [newey_west](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/covariance.jl) | `newey_west(X::AbstractMatrix, residuals::AbstractVecOrMat; bandwidth=0, kernel=:bartlett, prewhiten=false, XtX_inv=nothing) -> Matrix` | Compute Newey-West HAC parameter covariance across `:bartlett`, `:parzen`, `:quadratic_spectral`/`:qs`, or `:tukey_hanning` kernels. |
| [driscoll_kraay](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/covariance.jl) | `driscoll_kraay(X::AbstractMatrix, u::AbstractVecOrMat; bandwidth=0, kernel=:bartlett[, XtX_inv=nothing]) -> Matrix` | Compute Driscoll-Kraay sandwich covariance via `lrcov` on `X .* u` (`XtX_inv` on vector `u` only; panel aggregation uses internal `_panel_driscoll_kraay_vcov`). |
| [optimal_bandwidth_andrews](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/covariance.jl) | `optimal_bandwidth_andrews(residuals::AbstractVecOrMat; kernel=:bartlett) -> Int` | Select data-dependent HAC lag truncation bandwidth via Andrews (1991) parametric AR(1) plug-in rules. |
| [optimal_bandwidth_nw94](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/covariance.jl) | `optimal_bandwidth_nw94(U::AbstractVecOrMat; kernel=:bartlett, prewhiten=false) -> Int` | Select nonparametric HAC lag truncation bandwidth via Newey and West (1994) autocovariance plug-in rules. |
| [register_cov_estimator!](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/covariance.jl) | `register_cov_estimator!(name::Symbol, ::Type{E}) where {E<:AbstractCovarianceEstimator}` | Register a custom `AbstractCovarianceEstimator` subtype under `name` in the package covariance registry. |
| [lrvar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/lrvar.jl) | `lrvar(U::AbstractVecOrMat; kernel=:bartlett, bandwidth=:andrews, prewhiten=false, demean=true)` | Estimate scalar (for vector input) or matrix long-run variance at frequency zero using `:andrews`, `:nw94`, or non-negative real `bandwidth`. |
| [lrcov](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/lrvar.jl) | `lrcov(U::AbstractMatrix; kernel=:bartlett, bandwidth=:andrews, prewhiten=false, demean=true) -> Matrix` | Estimate the symmetric positive-semi-definite multivariate long-run covariance matrix $\Omega$ of `U`. |
| [lrcov_oneside](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/lrvar.jl) | `lrcov_oneside(U::AbstractMatrix; kernel=:bartlett, bandwidth=:andrews, prewhiten=false, demean=true) -> Matrix` | Estimate the one-sided weighted autocovariance sum $\Lambda = \sum_{j \ge 0} w_j \Gamma_j$ for FM-OLS/Phillips-Perron corrections. |
| [varhac](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/core/lrvar.jl) | `varhac(U::AbstractVecOrMat; ic=:aic, max_lag=:auto, demean=true) -> Union{Real,Matrix}` | Estimate Den Haan-Levin parametric VARHAC long-run variance (scalar for vector `U`) or matrix $(I - \sum_k \hat{A}_k)^{-1}\hat{\Sigma}(I - \sum_k \hat{A}_k')^{-1}$. |

# Examples

```julia
using MacroEconometricModels, Random

# Steady-state DARE Kalman filter from an estimated Nile local-level state-space model
nile = load_example(:nile)
ll = estimate_local_level(nile)
ssk = steady_state_kalman(ll.Z, ll.H, ll.Tt, ll.R * ll.Q * ll.R')
report(ssk)

# Compare Newey-West HAC and Den Haan-Levin VARHAC on a simulated AR(1)-error HAC design
sim = dgp_hac(Xoshiro(42); rho=0.6, T=1500)
V_nw = robust_vcov(sim.X, sim.u, NeweyWestEstimator(; kernel=:quadratic_spectral, prewhiten=true))
omega_vh = varhac(sim.u; ic=:aic)
```

# See also

* [Core Type Hierarchy, Error Taxonomy, Serialization, and Reproducibility](core-runtime.md) - `default_abstol`, `default_reltol`, and `SingularSystemError` underpinning numerical factorizations.
* [Linear State-Space and Unobserved Components](../timeseries/statespace.md) - state-space MLE and smoothing routines built atop the consolidated Joseph Kalman kernel.
* [Local Projections](../multivariate/local-projections.md) - horizon-by-horizon impulse responses dispatching inference through `NeweyWestEstimator` and `robust_vcov`.
* [GMM and Simulated Method of Moments](../regression/gmm-smm.md) - bounded nonlinear moment optimization using `ParameterTransform` and HAC optimal weighting matrices.

[^src-kalman-kernel]: MacroEconometricModels.jl src/math/kalman_kernel.jl source
[^src-math-dir]: MacroEconometricModels.jl src/math directory
[^src-covariance]: MacroEconometricModels.jl src/core/covariance.jl source
[^src-lrvar]: MacroEconometricModels.jl src/core/lrvar.jl source
[^manual-kalman]: Linear Algebra Kernels manual page
[^manual-nonlin]: Nonlinear Numerical Solvers manual page
