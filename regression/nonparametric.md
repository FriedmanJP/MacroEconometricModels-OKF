---
type: Feature
title: "Kernel Density, Local Polynomial, LOWESS, Binscatter, and Spline Nonparametrics"
description: "Univariate kernel density estimation with Silverman and Sheather-Jones bandwidths, Nadaraya-Watson and local-polynomial kernel regression, Cleveland robust LOWESS smoothing, and compositions with covariate-adjusted binscatter and B-spline series regression."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/302b4ed1/src/regression/nonparametric
tags: [regression, nonparametrics, kde, kernel-regression, local-polynomial, lowess, binscatter, b-splines]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:26:00Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:27:00Z" }
sources:
  - id: src-nonparametric
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/302b4ed1/src/regression/nonparametric
    title: "MacroEconometricModels.jl src/regression/nonparametric source"
  - id: manual-kde
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/regression/kernel_density.md
    title: "Kernel Density Estimation manual"
  - id: manual-lpoly
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/regression/local_polynomial_regression.md
    title: "Local Polynomial Regression manual"
  - id: manual-binscatter
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/regression/binscatter.md
    title: "Covariate-Adjusted Binscatter manual"
  - id: manual-spline
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/regression/spline_regression.md
    title: "Spline Series Regression manual"
  - id: api-regression
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/api/regression.md
    title: "Regression Econometrics API reference"
---

The nonparametric estimation module in `src/regression/nonparametric/` provides distribution-free density and conditional-mean smoothers without imposing global parametric functional forms.[^src-nonparametric][^api-regression] `estimate_kde` evaluates univariate kernel density estimates (`KernelDensity`) on an equally spaced `npoints` grid using `:gaussian`, `:epanechnikov`, `:triangular`, or `:uniform` kernels and either Silverman's rule-of-thumb (`:silverman`), the Sheather-Jones solve-the-equation plug-in selector (`:sj`), or a fixed positive scalar bandwidth.[^src-nonparametric][^manual-kde] For bivariate conditional expectations $\mathbb{E}[y \mid x]$, `estimate_kernel_reg` fits Nadaraya-Watson local-constant (`:nw`), Fan-Gijbels boundary-bias-corrected local-linear (`:ll`), or arbitrary degree-$p$ local-polynomial (`:lp`) regressions (`KernelRegression`) with leave-one-out cross-validated (`:cv`) or rule-of-thumb (`:rot`) bandwidths and pointwise standard errors, while `estimate_lowess` implements Cleveland's tricube-weighted local linear scatterplot smoother (`LowessFit`) with iterative bisquare outlier downweighting and fast `delta`-grid interpolation.[^manual-lpoly]

Two companion semiparametric workflows in the regression manual compose directly with package graphics and series-basis primitives rather than introducing separate standalone estimator names.[^manual-binscatter][^manual-spline] First, Cattaneo-Crump-Farrell-Feng canonical covariate-adjusted binscatter is exposed natively through `plot_result(data; view=:binscatter, x=..., y=..., controls=..., n_bins=0, fit=:ols)` in [Visualization Engine (`plot_result`)](../infrastructure/plotting.md) on `CrossSectionData`, `PanelData` (which also accepts `demean=:none` or `:within` for fixed-effects binscatter), and `TimeSeriesData`: quantile bins are formed on the un-residualized running covariate `x` and estimated jointly with additive linear `controls` via semi-linear least squares so nonlinear curvature in $\mu(x)$ is not distorted by pre-residualizing `x`, while the `fit=:ols` overlay matches the exact Frisch-Waugh-Lovell slope from `estimate_reg` or `estimate_panel_reg`.[^manual-binscatter] Second, global B-spline series regression composes clamped Cox-de Boor bases `bs = bspline_basis(horizons, degree, n_interior_knots)` from [Local Projections](../multivariate/local-projections.md) with `estimate_reg` in [Linear Regression, Instrumental Variables, and Sample Selection](linear-iv.md) or `estimate_ridge` in [Quantile, Penalized, Robust Regression, and Variable Selection](quantile-penalized-robust.md).[^manual-spline]

When forming unpenalized OLS regressions on `bs.basis_matrix`, omit any separate intercept column because clamped B-splines satisfy the partition-of-unity identity $\sum_{j=1}^K B_{j,p}(x) = 1$ across the entire domain (`bs.basis_matrix[:, 2:end]` is passed to `estimate_ridge`, which centers the response internally).[^manual-spline] All `KernelDensity`, `KernelRegression`, and `LowessFit` results subtype `AbstractAnalysisResult` and dispatch directly to `report`, `refs`, and `plot_result`.[^src-nonparametric]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [`KernelDensity`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/regression/nonparametric/types.jl) | `struct KernelDensity{T<:AbstractFloat} <: AbstractAnalysisResult` | Univariate kernel density estimate storing evaluation grid `x`, estimated `density`, `bandwidth`, `kernel`, `bw_method`, `data`, and `nobs` |
| [`KernelRegression`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/regression/nonparametric/types.jl) | `struct KernelRegression{T<:AbstractFloat} <: AbstractAnalysisResult` | Nonparametric kernel regression result storing sorted evaluation abscissae `x`, `fitted` conditional means, pointwise `se`, `bandwidth`, `method`, `degree`, `kernel`, `bw_method`, `sigma2`, and `nobs` |
| [`LowessFit`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/regression/nonparametric/types.jl) | `struct LowessFit{T<:AbstractFloat} <: AbstractAnalysisResult` | Cleveland robust LOWESS fit storing sorted `x`, `fitted` smoothed values, aligned `ydata`, neighborhood fraction `span`, robustness iterations `iter`, and `nobs` |
| [`estimate_kde`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/regression/nonparametric/density.jl) | `estimate_kde(y::AbstractVector{<:Real}; kernel=:gaussian, bw=:silverman, npoints=512, cut=3.0) -> KernelDensity{T}` | Estimate univariate kernel density over `[min(y) - cut*h, max(y) + cut*h]` with `:silverman`, `:sj`, or numeric `bw` |
| [`estimate_kernel_reg`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/regression/nonparametric/kernel_reg.jl) | `estimate_kernel_reg(y::AbstractVector{<:Real}, x::AbstractVector{<:Real}; method=:ll, degree=1, bw=:cv, kernel=:gaussian) -> KernelRegression{T}` | Estimate Nadaraya-Watson (`:nw`), local-linear (`:ll`), or degree-$p$ local-polynomial (`:lp`) regression with `:cv`, `:rot`, or scalar bandwidth |
| [`estimate_lowess`](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/regression/nonparametric/lowess.jl) | `estimate_lowess(y::AbstractVector{<:Real}, x::AbstractVector{<:Real}; f=2//3, iter=3, delta=nothing) -> LowessFit{T}` | Fit Cleveland's tricube-weighted local linear LOWESS smoother with `iter` bisquare robustness passes |

# Examples

```julia
using MacroEconometricModels

mroz = load_example(:mroz)
mroz_w = keeprows(mroz, mroz[:, "inlf"] .== 1.0)
lwage = mroz_w[:, "lwage"]
exper = mroz_w[:, "exper"]

# Sheather-Jones kernel density, CV local-linear regression, and robust LOWESS
kd = estimate_kde(lwage; kernel=:epanechnikov, bw=:sj)
kr = estimate_kernel_reg(lwage, exper; method=:ll, bw=:cv)
lf = estimate_lowess(lwage, exper; f=0.4, iter=3)
report(kd)
report(kr)
report(lf)

# Covariate-adjusted binscatter via plot_result and cubic B-spline series OLS
p_bin = plot_result(mroz_w; view=:binscatter, x="educ", y="lwage",
                    controls=["exper", "expersq"], n_bins=12, fit=:ols)
bs = bspline_basis(round.(Int, exper), 3, 3)
m_spline = estimate_reg(lwage, bs.basis_matrix; cov_type=:hc1,
                        varnames=["B$j" for j in 1:size(bs.basis_matrix, 2)])
report(m_spline)
```

# See also

* [Visualization Engine (`plot_result`)](../infrastructure/plotting.md) - Hosts `plot_result(...; view=:binscatter)` for cross-sectional, time-series, and within-panel covariate-adjusted binscatter.
* [Local Projections](../multivariate/local-projections.md) - Defines `BSplineBasis` and `bspline_basis` used for smooth local projections and spline series regression.
* [Linear Regression, Instrumental Variables, and Sample Selection](linear-iv.md) - Provides `estimate_reg` for partially linear spline series and FWL binscatter slope verification.
* [Quantile, Penalized, Robust Regression, and Variable Selection](quantile-penalized-robust.md) - Provides `estimate_ridge` for penalized B-spline series smoothing.
* [Difference-in-Differences, Event-Study LP, and Regression Discontinuity](causal.md) - Boundary local-polynomial regression for sharp and fuzzy RDD (`estimate_rdd`).

[^src-nonparametric]: MacroEconometricModels.jl src/regression/nonparametric source
[^manual-kde]: Kernel Density Estimation manual
[^manual-lpoly]: Local Polynomial Regression manual
[^manual-binscatter]: Covariate-Adjusted Binscatter manual
[^manual-spline]: Spline Series Regression manual
[^api-regression]: Regression Econometrics API reference
