---
type: Feature
title: "Vector Error Correction and Structural VECM"
description: "Johansen reduced-rank and Engle-Granger VECM estimation, linear likelihood-ratio tests on cointegrating and adjustment spaces, error-correction Granger causality, and permanent-transitory SVEC identification."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/multivariate/vecm
tags: [vecm, svec, cointegration, johansen, permanent-transitory, granger-causality]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:25:26Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:27:41Z" }
sources:
  - id: src-vecm
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/multivariate/vecm
    title: "MacroEconometricModels.jl src/multivariate/vecm source"
  - id: manual-vecm
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/vecm.md
    title: "Vector Error Correction Models manual"
  - id: manual-svec
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/multivariate/svec.md
    title: "Structural VECM manual"
  - id: api-multivariate
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/api/multivariate.md
    title: "Multivariate Time Series API reference"
---

Vector Error Correction Models (VECMs) represent non-stationary $I(1)$ systems of lag order $p$ in levels through reduced-rank long-run equilibrium matrices $\Pi = \alpha \beta'$ of rank $r \in \{0, \dots, n\}$ and $p - 1$ short-run first-difference matrices $\Gamma_i$.[^src-vecm][^manual-vecm] `select_vecm_rank` selects the cointegrating rank automatically using Johansen trace or maximum-eigenvalue tests from [system cointegration testing](../teststat/cointegration.md), while `estimate_vecm` fits either full Johansen reduced-rank maximum likelihood (`method=:johansen` across deterministic specifications `:none`, `:constant`, `:unrestricted_constant`, `:trend`, `:unrestricted_trend`, or Johansen cases `1`–`5`) or rank-1 two-step Engle-Granger OLS for $n \ge 2$ variables (`method=:engle_granger`).[^manual-vecm]

Hypothesis testing on the estimated cointegrating and adjustment spaces is handled by closed-form or switching-MLE Johansen likelihood-ratio tests (`test_beta_restriction`, `test_alpha_restriction`, `test_weak_exogeneity`, `test_known_beta`, `test_joint_restriction`), each validating that restriction matrices `H`, `A`, and `b` have full column rank with $r \le \text{cols} \le n$ (throwing `ArgumentError` otherwise) and returning a `VECMRestrictionTest` (supporting `StatsAPI.pvalue` and `StatsAPI.dof`) that retains the re-estimated `restricted_model` for immediate downstream use, alongside three-way short-run, long-run, and strong error-correction causality tests (`test_granger`).[^manual-vecm] For structural identification, `identify_svec` separates $n - r$ permanent common-trend shocks from $r$ transitory shocks with zero long-run multiplier columns ($\Xi B_0 = [C_{\mathrm{perm}}\; 0]$) via the nonsingular Gonzalo-Ng transformation $G = [\alpha_\perp'; \alpha']$ or concentrated MLE under custom `long_run_zeros` and `short_run_zeros` masks, complemented by historical `permanent_transitory` level decompositions.[^manual-svec]

`VECMModel` converts losslessly into a levels `VARModel` via `to_var` and dispatches directly to equilibrium-preserving levels `forecast` (`VECMForecast`, whose `invert_transform` reconstructs `differences` directly from inverted `levels` under cumulative `tcode` transforms including `tcode = 7` when `kind == :levels`, while under `kind == :irf` `differences` receives only `:scale`/`:rebase` multipliers and `tcode = 7` uses double-`cumsum` inversion on `levels`/IRF arrays) and [innovation accounting](innovation-accounting.md) (`irf`, `fevd`, `historical_decomposition`, `report`, `plot_result`).[^manual-vecm][^manual-svec][^api-multivariate] Two caveats apply: non-trivial permanent-transitory separation in `identify_svec` requires an interior cointegrating rank $0 < r < n$ (in `src/multivariate/vecm/svec.jl`, boundary ranks `r == 0` and `r == n` are handled as degenerate all-permanent or all-transitory cases rather than throwing), and `irf(vecm, H; method=:svec)` (as well as `method=:long_run` and `irf(svec, H)`) forbids both `ci_method=:bootstrap` and `ci_method=:theoretical` (throwing `ArgumentError`) because those bands would reuse a frozen SVEC rotation rather than re-identifying each draw.[^src-vecm][^manual-svec]

# Functions and types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [VECMModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/types.jl) | `struct VECMModel{T<:AbstractFloat} <: AbstractVARModel` | Fitted VECM storing levels `Y`, levels lag `p`, `rank`, adjustment `alpha`, Phillips-normalized `beta`, `Pi`, short-run `Gamma`, `mu`, `trend`, `U`, `Sigma`, `loglik`, `deterministic`, `method`, and `johansen_result`. |
| [VECMForecast](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/types.jl) | `struct VECMForecast{T<:AbstractFloat} <: AbstractForecastResult{T}` | Equilibrium-preserving multi-step VECM forecast storing projected `levels`, `differences`, `ci_lower`, `ci_upper`, `horizon`, `ci_method` (`:none`, `:bootstrap`, `:simulation`), `conf_level`, `varnames`, and `dates`. |
| [VECMRestrictionTest](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/types.jl) | `struct VECMRestrictionTest{T<:AbstractFloat}` | Johansen LR test result on $\alpha$ and/or $\beta$ (supporting `StatsAPI.pvalue` and `StatsAPI.dof`) storing `kind`, `lr_stat`, `df`, `pvalue`, `rank`, `beta_restricted`, `eigenvalues_restricted`, `converged`, and re-estimated `restricted_model`. |
| [VECMGrangerResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/types.jl) | `struct VECMGrangerResult{T<:AbstractFloat}` | Error-correction Granger causality summary holding `short_run_stat`/`short_run_pvalue`, `long_run_stat`/`long_run_pvalue`, `strong_stat`/`strong_pvalue`, degrees of freedom, `cause_var`, and `effect_var`. |
| [SVECResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/svec.jl) | `struct SVECResult{T<:AbstractFloat} <: AbstractAnalysisResult` | Structural VECM identification result storing impact matrix `B0`, rotation `Q`, reduced-form long-run multiplier `Xi`, `n_permanent`, `vecm`, `identification`, and `shock_names`. |
| [select_vecm_rank](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/estimation.jl) | `select_vecm_rank(Y, p::Int; criterion::Symbol=:trace, significance::Real=0.05, deterministic=:constant) -> Int` | Determine cointegrating rank $r \in 0:n$ sequentially via Johansen `:trace` or `:max_eigen` tests at `significance`. |
| [estimate_vecm](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/estimation.jl) | `estimate_vecm(Y, p::Int; rank=:auto, deterministic=:constant, method::Symbol=:johansen, significance::Real=0.05, varnames=["y1", ..., "yn"], dates=nothing) -> VECMModel` | Estimate a `VECM(p)` (with $p - 1$ difference lags) on a matrix or `TimeSeriesData` via `:johansen` reduced-rank MLE or rank-1 `:engle_granger` two-step OLS ($n \ge 2$). |
| [test_beta_restriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/analysis.jl) | `test_beta_restriction(m::VECMModel, H::AbstractMatrix) -> VECMRestrictionTest` | Johansen LR test of linear cointegrating-space restrictions $\beta = H \varphi$ where full-column-rank $H$ is $n \times s$ ($r \le s \le n$; `s = n` is non-binding with `df = 0`). |
| [test_alpha_restriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/analysis.jl) | `test_alpha_restriction(m::VECMModel, A::AbstractMatrix) -> VECMRestrictionTest` | Johansen LR test of linear adjustment-speed restrictions $\alpha = A \psi$ where full-column-rank $A$ is $n \times m$ ($r \le m \le n$; `m = n` is non-binding with `df = 0`). |
| [test_weak_exogeneity](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/analysis.jl) | `test_weak_exogeneity(m::VECMModel, vars) -> VECMRestrictionTest` | Test whether one or more variables (index, name, or vector) have zero error-correction adjustment rows in $\alpha$. |
| [test_known_beta](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/analysis.jl) | `test_known_beta(m::VECMModel, b::AbstractMatrix) -> VECMRestrictionTest` | Test whether full-column-rank known theoretical cointegrating vectors $b$ ($n \times r$) are contained in $\operatorname{span}(\beta)$. |
| [test_joint_restriction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/analysis.jl) | `test_joint_restriction(m::VECMModel, H::AbstractMatrix, A::AbstractMatrix; max_iter::Int=1000, tol::Real=default_abstol(T)) -> VECMRestrictionTest` | Test simultaneous full-column-rank linear restrictions $\beta = H \varphi$ and $\alpha = A \psi$ ($r \le s, a \le n$) via alternating switching reduced-rank MLE. |
| [test_granger](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/granger.jl) | `test_granger(vecm::VECMModel, cause::Int, effect::Int) -> VECMGrangerResult` | Compute short-run ($\Gamma_i$), long-run ($\alpha \beta'$), and strong joint Wald causality tests from variable `cause` to `effect`. |
| [identify_svec](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/svec.jl) | `identify_svec(vecm::VECMModel; shock_names=nothing, long_run_zeros=nothing, short_run_zeros=nothing, pattern=nothing, n_starts::Int=5, max_iter::Int=400, rng=Random.default_rng(), seed=nothing) -> SVECResult` | Identify permanent common-trend and transitory shocks via nonsingular Gonzalo-Ng triangularization ($G = [\alpha_\perp'; \alpha']$) or concentrated MLE under `0.0`/`NaN` long-run and short-run zero masks. |
| [permanent_transitory](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/multivariate/vecm/svec.jl) | `permanent_transitory(vecm::VECMModel; method::Symbol=:gonzalo_ng) -> NamedTuple` | Decompose observed historical levels via `:gonzalo_ng` or King-Plosser-Stock-Watson (`:kpsw`), returning `(permanent, transitory, method, n_permanent)`. |

# Examples

```julia
using MacroEconometricModels

den = load_example(:denmark)
den_md = den[:, ["LRM", "LRY", "IBO", "IDE"]]

# Johansen rank selection, VECM estimation, and weak-exogeneity LR test
r_hat = select_vecm_rank(to_matrix(den_md), 2; criterion=:trace, deterministic=:constant)
vecm = estimate_vecm(den_md, 2; rank=1, deterministic=:constant)
we_lry = test_weak_exogeneity(vecm, "LRY")
gc_ibo = test_granger(vecm, 3, 1)
report(vecm)
report(we_lry)

# Permanent-transitory SVEC identification and levels impulse responses
svec = identify_svec(vecm; shock_names=["Perm1", "Perm2", "Perm3", "Trans"])
ir_svec = irf(svec, 16)
pt = permanent_transitory(vecm; method=:gonzalo_ng)
report(svec)
```

# See also

* [Vector Autoregression, Quantile VAR, and Conditional Forecasting](var.md) - stationary levels `VARModel` target of `to_var(vecm)`.
* [Cointegration Tests](../teststat/cointegration.md) - standalone Johansen, Engle-Granger, Phillips-Ouliaris, Gregory-Hansen, and Wright tests.
* [MIDAS and Cointegrating Regression](../timeseries/midas-cointreg.md) - single-equation FMOLS, CCR, and DOLS cointegrating estimators.
* [Economic SVAR Identification](svar-economic.md) - Blanchard-Quah long-run zero restrictions and `SVARPattern` masks on stationary VARs.
* [Structural Innovation Accounting](innovation-accounting.md) - `irf`, `fevd`, and `historical_decomposition` dispatch on `VECMModel` and `SVECResult`.

[^src-vecm]: MacroEconometricModels.jl src/multivariate/vecm source
[^manual-vecm]: Vector Error Correction Models manual
[^manual-svec]: Structural VECM manual
[^api-multivariate]: Multivariate Time Series API reference
