---
type: Feature
title: "Orthogonal Structural Estimation, Filtering, and Identification"
description: "Orthogonal @observe measurement models, @priors moment-matched distributions, partitioned Kalman and nonlinear particle/Gaussian-closure likelihoods, MLE, RWMH, HMC/NUTS, SMC/SMC², DSGE-VAR(λ), GMM/SMM, and Iskrev identification."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/302b4ed1/src/structural/estimation
tags: [dsge-estimation, bayesian-dsge, kalman-filter, particle-filter, hmc-nuts, smc, dsge-var, identification]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-26T13:49:13Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:27:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-26T14:00:05Z" }
sources:
  - id: src-est
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/302b4ed1/src/structural/estimation
    title: "MacroEconometricModels.jl src/structural/estimation source"
  - id: src-dsge
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/302b4ed1/src/structural/dsge
    title: "MacroEconometricModels.jl src/structural/dsge source"
  - id: src-dsgevar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/dsge_var.jl
    title: "MacroEconometricModels.jl src/structural/abcd/dsge_var.jl source"
  - id: manual-lik
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/state_space_likelihood.md
    title: "State-Space Likelihood Estimation manual"
  - id: manual-smc
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/sequential_monte_carlo.md
    title: "Sequential Monte Carlo Estimation manual"
  - id: manual-dsgevar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/dsge_var.md
    title: "DSGE-VAR Prior Estimation manual"
  - id: manual-irfmatch
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/docs/src/structural/impulse_response_matching.md
    title: "Impulse-Response Minimum-Distance Estimation manual"
---

Structural estimation in `MacroEconometricModels.jl` strictly separates economic theory (`Economy` from the [structural equilibrium DSL](dsl-compiler.md)) from empirical measurement (`@observe` / `ObservationModel`), reversible prefiltering (`PrefilterSpec`, `ObservationTrends`), prior distributions (`@priors` / `PriorSpec`), and inference (`EstimationProblem`).[^src-est][^manual-lik] `@observe` accepts both `@parameters begin ... end` blocks and space-separated single-line `@parameters` declarations, rejecting comma-separated assignments with `SpecificationError`.[^src-est] Binding an `ObservationModel` and [typed `TimeSeriesData`](../data/containers.md) against a solved model via `compile_observation` augments observation-side lags, survey expectations, and `NaN`-aware measurement equations without mutating or recompiling `Economy`; `EstimationProblem` and `compile_observation` wire higher-order `PerturbationSolution` (`order >= 2` pruned state-space and particle/Gaussian-closure likelihoods including `SMC2`), global `ProjectionSolution`, heterogeneous-agent `SSJEconomySolution`, and multi-lag `@observe` measurement equations (preserving observation-lag blocks across particle-filter initialization and transitions), while `PartitionedLikelihood` exploits the compiler's $(\theta_{\text{ss}}, \theta_{\text{dyn}}, \theta_{\text{shock}}, \theta_{\text{obs}})$ partition to skip redundant steady-state or QZ solves and evaluates exact $O(1)$-in-$d$ reverse-mode Kalman/rational-expectations adjoint gradients (`kalman_loglik_gradient`).[^src-est][^src-dsge][^manual-lik] Per-iteration linear indeterminacy warnings are automatically silenced inside likelihood, MCMC/SMC, DSGE-VAR, and identification loops.[^src-est][^src-dsge][^src-dsgevar]

A single `estimate(prob, algo)` entry point dispatches across frequentist maximum likelihood (`MLE`), Laplace posterior modes (`estimate_mode`), adaptive Random-Walk Metropolis-Hastings (`RWMH`), gradient-driven Hamiltonian Monte Carlo and No-U-Turn Sampling (`HMC`, `NUTS`), Herbst-Schorfheide tempered Sequential Monte Carlo (`SMC`), nonlinear particle-marginal `SMC2`, Del Negro-Schorfheide Bayesian `DSGEVAR` (`dsge_var_prior`, `select_dsge_var_lambda`, `estimate_dsge_var`), analytical Lyapunov autocovariance `AnalyticalGMM`, `IRFMatching`, and `SMM`.[^src-est][^src-dsgevar][^manual-smc][^manual-dsgevar][^manual-irfmatch] `PosteriorMode.is_mle` distinguishes pure `MLE()` (`prob.priors === nothing`, displayed as `DSGE Maximum Likelihood` with `Std (inverse Hessian)`) from `DSGE Posterior Mode (Laplace)`, while `estimate_mode` respects declared finite parameter bounds and shock-SD positivity.[^src-est][^src-dsge] For second- and third-order [pruned perturbation](perturbation-abcd.md) or [global projection](global-occbin.md) models (`NonlinearStateSpace`), deterministic differentiable likelihoods (`QuadraticKalmanFilter`, `CubicKalmanFilter`, `InversionFilter`) complement unbiased `TemperedParticleFilter` and `particle_smoother` inference.[^src-dsge]

Before launching long MCMC or SMC chains, run `identify` / `identification_diagnostics` to verify Iskrev (2010) analytical moment Jacobian rank, check `detect_trend` so persistent level series are modeled with measurement intercepts/trends or `apply_prefilter` (inverting forecasts back via `invert_prefilter`), and distinguish `InvGamma1MS` (`InverseGamma1`, parameterized directly on shock standard deviation $\sigma$) from `InvGamma2MS` (parameterized on variance $\sigma^2$).[^src-est][^src-dsge][^manual-lik] Post-estimation workflows inspect Vehtari split-$\hat{R}$ and ESS via `mcmc_diagnostics`, weak-identification diagnostics via `prior_posterior_overlap` and `learning_rate_check`, model comparison via `marginal_likelihood` and `bayes_factor`, and latent shock histories via `smoother` alongside `report` and `plot_result`.[^src-dsge][^manual-smc]

# Functions and types

## Observation models, prefilters, and priors

| Symbol | Signature / Definition | Role |
|---|---|---|
| [@observe](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/observation.jl) | `@observe [Name] begin ... end -> ObservationModel` | Declarative macro specifying multi-lag measurement equations across linear, higher-order perturbation, projection, and SSJ solutions, observation-only `@parameters` (space-separated or `begin ... end`; comma-separated assignments throw `SpecificationError`), `@prefilter`, and `+ Normal(0, sd)` or `@covariance` errors. |
| [ObsEquationIR](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/observation.jl) | `ObsEquationIR(name::Symbol, expr::SymExpr, noise_sd::Union{Nothing,SymExpr})` | Pure-data intermediate representation of a single observable measurement equation. |
| [ObservationModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/observation.jl) | `ObservationModel{T<:AbstractFloat}` | Immutable observation model mapping structural states, lags, survey expectations, and deterministic trends to observed series. |
| [bind_data](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/observation.jl) | `bind_data(obs::ObservationModel, data; prefilter=obs.prefilter, hp_lambda=obs.hp_lambda)` | Match `TimeSeriesData` columns by observable name (or orient matrix data) and apply `prefilter` into `(data_mat, prefilter_spec, dates)`. |
| [compile_observation](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/observation.jl) | `compile_observation(obs::ObservationModel, sol, theta_obs=Dict(); T_obs=0, econ=nothing, data=nothing) -> NamedTuple` | Compile `obs` against a solved model `sol` into observation-augmented state-space matrices without mutating `econ`. |
| [observation_param_defaults](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/observation.jl) | `observation_param_defaults(obs::ObservationModel{T}) -> Dict{Symbol,T}` | Extract finite default numeric values for all observation-only parameters declared in `obs`. |
| [ObservationTrends](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/prefilter.jl) | `ObservationTrends{T<:AbstractFloat}` | Deterministic constant, linear, and quadratic time-trend specifications $c_0 + c_1 t + c_2 t^2$ in the measurement equation. |
| [observation_trends](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/prefilter.jl) | `observation_trends([T=Float64,] userspec, observables::Vector{Symbol}) -> ObservationTrends{T}` | Construct a validated `ObservationTrends` specification across `observables`. |
| [PrefilterSpec](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/prefilter.jl) | `PrefilterSpec{T<:AbstractFloat}` | Reversible record of pre-estimation demeaning, linear detrending, first-differencing, or HP filtering applied to observables. |
| [apply_prefilter](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/prefilter.jl) | `apply_prefilter(data::AbstractMatrix, transform::Symbol; observables=Symbol[], lambda=1600) -> (Matrix, PrefilterSpec)` | Transform `n_obs × T_obs` observable data prior to estimation and return the reversible `PrefilterSpec`. |
| [invert_prefilter](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/prefilter.jl) | `invert_prefilter(pf::PrefilterSpec, y::AbstractMatrix; time_offset=0, level0=nothing) -> Matrix` | Map filtered or forecast quantities `y` back to the original observed scale recorded in `pf`. |
| [detect_trend](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/prefilter.jl) | `detect_trend(y_or_data; names=Symbol[], tstat_threshold=4.0, warn=false)` | Test observable series for deterministic linear trends using Newey-West HAC slope $t$-statistics. |
| [@priors](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/priors.jl) | `@priors begin ... end -> PriorSpec{Float64}` | Declarative macro building `PriorSpec` from univariate priors, `in (lo, hi)` truncations, and multivariate `(a, b) ~ MvNormal(...)` blocks. |
| [PriorSpec](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/priors.jl) | `PriorSpec{T<:AbstractFloat} <: AbstractPrior` | Immutable prior specification pairing independent truncated marginals and `JointPrior` blocks with unconstrained parameter bijections. |
| [JointPrior](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/priors.jl) | `JointPrior(param_names, dist::MultivariateDistribution; lower=nothing, upper=nothing)` | Multivariate prior block over an ordered subset of structural or observation parameters. |
| [NormalMS](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/priors.jl) | `NormalMS(mean, std; lower=-Inf, upper=Inf) -> Distribution` | Normal prior parameterized by `(mean, std)` with exact truncated log-normalizing constants when bounded. |
| [BetaMS](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/priors.jl) | `BetaMS(mean, std; lower=0.0, upper=1.0) -> Distribution` | Moment-matched Beta prior matching `(mean, std)` on `(0, 1)` or shifted/scaled support `(lower, upper)`. |
| [GammaMS](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/priors.jl) | `GammaMS(mean, std; lower=0.0, upper=Inf) -> Distribution` | Moment-matched Gamma prior matching `(mean, std)` with optional truncation bounds. |
| [InvGamma1MS](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/priors.jl) | `InvGamma1MS(mean, std) -> InverseGamma1{Float64}` | Moment-matched type-1 inverse-gamma prior on a shock **standard deviation** $\sigma$ ($\mathbb{E}[\sigma]=\text{mean}$, $\mathrm{SD}[\sigma]=\text{std}$). |
| [InvGamma2MS](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/priors.jl) | `InvGamma2MS(mean, std) -> InverseGamma{Float64}` | Moment-matched type-2 inverse-gamma prior on a **variance** $\sigma^2$ ($\mathbb{E}[\sigma^2]=\text{mean}$, $\mathrm{SD}[\sigma^2]=\text{std}$). |
| [UniformMS](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/priors.jl) | `UniformMS(lower, upper)` / `UniformMS(; mean, std) -> Uniform{Float64}` | Uniform prior constructed either from explicit `[lower, upper]` bounds or moment-matched from `(mean, std)`. |
| [InverseGamma1](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/priors.jl) | `InverseGamma1{T<:Real}(s, nu) <: ContinuousUnivariateDistribution` | Type-1 inverse-gamma distribution over standard deviation $\sigma > 0$ when $\sigma^2 \sim \mathrm{InverseGamma}(\nu/2, s/2)$. |
| [logprior](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/priors.jl) | `logprior(ps::PriorSpec, theta::AbstractVector) -> Real` | Evaluate the exact `ForwardDiff.Dual`-compatible joint log prior density $\log p(\theta)$. |
| [prior_mean](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/priors.jl) | `prior_mean(ps::PriorSpec{T}) -> Vector{T}` | Return the vector of marginal prior means (or interval midpoints) for all parameters in `ps`. |
| [sample_prior](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/priors.jl) | `sample_prior(rng::AbstractRNG, ps::PriorSpec{T}) -> Vector{T}` | Draw a random parameter vector from `ps` respecting truncations and multivariate `JointPrior` blocks. |

## State-space bridges, nonlinear filters, and smoothers

| Symbol | Signature / Definition | Role |
|---|---|---|
| [to_dsge_prior](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/priors.jl) | `to_dsge_prior(ps::PriorSpec{T}) -> DSGEPrior{T}` | Convert an independent-marginal `PriorSpec` into the internal `DSGEPrior` representation. |
| [DSGEStateSpace](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/bayes_types.jl) | `DSGEStateSpace{T<:AbstractFloat}(G1, impact, Z, d, H, Q)` | Linear Gaussian state space $x_{t+1} = G_1 x_t + \text{impact}\,\varepsilon_t$, $y_t = Z x_t + d + v_t$ for Kalman filtering and smoothing. |
| [NonlinearStateSpace](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/bayes_types.jl) | `NonlinearStateSpace{T<:AbstractFloat}` | Pruned higher-order perturbation state space storing order-1/2/3 tensors and observation mappings for nonlinear filtering. |
| [to_dsge_state_space](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/kalman_dsge.jl) | `to_dsge_state_space(ssm_or_abcd; kwargs...) -> DSGEStateSpace` | Convert a `StateSpaceModel` or `ABCDSystem` into a `DSGEStateSpace` sharing the Lyapunov/Kalman engine. |
| [to_state_space](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/kalman_dsge.jl) | `to_state_space(ss_or_sol; kwargs...) -> StateSpaceModel` | Convert a `DSGEStateSpace` or solved structural/rational-inattention model into a [univariate/multivariate `StateSpaceModel`](../timeseries/statespace.md). |
| [PartitionedLikelihood](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/problem.jl) | `PartitionedLikelihood(prob::EstimationProblem; n_slots=max(Threads.nthreads(), 1))` | Thread-safe callable log-likelihood evaluator caching steady-state, QZ, shock-covariance, and observation blocks across parameter sub-partitions. |
| [kalman_loglik_gradient](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/adjoint_kalman.jl) | `kalman_loglik_gradient(pl::PartitionedLikelihood, theta::AbstractVector) -> (ll, grad)` | Evaluate `(loglik, ∇_θ loglik)` via the reverse-mode Kalman filter and implicit rational-expectations QZ adjoint. |
| [KalmanSmootherResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/smoother.jl) | `KalmanSmootherResult{T<:AbstractFloat} <: AbstractAnalysisResult` | Smoothed state means, state covariances, structural shocks, and filtered states from RTS Kalman or particle smoothing. |
| [smoother](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/smoother.jl) | `smoother(prob::EstimationProblem; theta=prob.theta0)` / `smoother(sol, data, observables; measurement_error=nothing) -> KalmanSmootherResult` | Run the fixed-interval Rauch-Tung-Striebel (RTS) Kalman smoother to recover latent states and historical shocks. |
| [particle_smoother](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/smoother.jl) | `particle_smoother(nss::NonlinearStateSpace, data; n_particles=1000, n_back=100, rng=..., seed=nothing, threaded=true) -> KalmanSmootherResult` | Run forward-filtering backward-simulation (FFBSi) particle smoothing on a `NonlinearStateSpace`. |
| [QuadraticKalmanFilter](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/nonlinear_filters.jl) | `QuadraticKalmanFilter(; init=:stationary, jitter=1e-10)` | Andreasen (2013) Gaussian-closure Kalman filter descriptor on the augmented `[x_f; x_s; vech(x_f x_f')]` order-2 pruned state. |
| [quadratic_kalman_loglik](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/nonlinear_filters.jl) | `quadratic_kalman_loglik(nlss_or_sol, data, [observables]; filter=QuadraticKalmanFilter(), ...) -> Real` | Evaluate deterministic, differentiable Gaussian-closure log-likelihood for an order-2 pruned perturbation model. |
| [CubicKalmanFilter](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/nonlinear_filters.jl) | `CubicKalmanFilter(; init=:stationary, n_gh=4, jitter=1e-10)` | Order-3 pruned Gaussian-closure Kalman filter descriptor propagating third-order moments via positive-weight Gauss-Hermite cubature. |
| [cubic_kalman_loglik](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/nonlinear_filters.jl) | `cubic_kalman_loglik(nlss_or_sol, data, [observables]; filter=CubicKalmanFilter(), ...) -> Real` | Evaluate deterministic Gaussian-closure log-likelihood for an order-3 pruned perturbation model. |
| [InversionFilter](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/nonlinear_filters.jl) | `InversionFilter(; tol=1e-10, max_iter=50, damping=1.0, init_state=:steady_state)` | Differentiable nonlinear shock-inversion filter descriptor solving $y_t = h(x_{t-1}, \varepsilon_t)$ period-by-period via analytical Newton steps. |
| [inversion_filter_loglik](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/nonlinear_filters.jl) | `inversion_filter_loglik(nlss_or_sol, data, [observables]; filter=InversionFilter()) -> Real` | Evaluate exact Jacobian-adjusted shock-inversion log-likelihood when `n_obs == n_shocks` with zero measurement error. |
| [TemperedParticleFilter](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/nonlinear_filters.jl) | `TemperedParticleFilter(; n_particles=200, r_star=2.0, n_mh_steps=1, c_init=0.3, target_acc=0.4, max_stages=50)` | Herbst-Schorfheide (2019) adaptive within-period tempered particle filter descriptor. |
| [tempered_particle_filter_loglik](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/nonlinear_filters.jl) | `tempered_particle_filter_loglik(ss_or_sol, data, [observables]; filter=TemperedParticleFilter(), rng=..., seed=nothing) -> Real` | Compute an unbiased particle log-likelihood estimate via adaptive within-period likelihood tempering and Metropolis-Hastings mutation. |

## Unified estimators, DSGE-VAR, diagnostics, and identification

| Symbol | Signature / Definition | Role |
|---|---|---|
| [EstimationProblem](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/problem.jl) | `EstimationProblem(econ, obs, data; priors=nothing, moments=nothing, moments_vcov=nothing, prefilter=nothing, hp_lambda=1600.0, solver=nothing, theta0=nothing, param_names=nothing, measurement_error=nothing, ri_param_builder=nothing, ri_estimate_param=:capacity)` | Unified empirical container binding an `Economy`, `ObservationModel`, data, optional `PriorSpec`, and solver configuration. |
| [MLE](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/problem.jl) | `MLE(; optimizer=:lbfgs, transform=true, f_reltol=1e-8, max_iter=500) <: AbstractEstimator` | Frequentist maximum-likelihood and MAP estimator using exact `ForwardDiff` or adjoint gradients. |
| [RWMH](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/problem.jl) | `RWMH(; n_draws=2000, burnin=500, n_chains=1, keep_burnin=false, proposal=:adaptive, proposal_scale=0.05, adapt_interval=100, transform=true) <: AbstractEstimator` | Adaptive Random-Walk Metropolis-Hastings Bayesian MCMC estimator. |
| [HMC](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/hmc_nuts.jl) | `HMC(; n_draws=1000, burnin=500, n_warmup=nothing, n_chains=1, step_size=0.0, n_leapfrog=10, adapt_step_size=true, adapt_delta=0.65, mass_matrix=:diagonal, keep_burnin=false) <: AbstractEstimator` | Hamiltonian Monte Carlo sampler in unconstrained prior-transformed coordinates using reverse-mode Kalman/RE adjoint gradients. |
| [NUTS](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/hmc_nuts.jl) | `NUTS(; n_draws=1000, burnin=500, n_warmup=nothing, n_chains=1, step_size=0.0, adapt_delta=0.8, max_tree_depth=10, mass_matrix=:diagonal, keep_burnin=false) <: AbstractEstimator` | No-U-Turn Sampler with multinomial trajectory sampling, dual-averaging step-size adaptation, and windowed mass-matrix adaptation. |
| [SMC](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/problem.jl) | `SMC(; n_smc=500, n_mh_steps=1, ess_target=0.5, n_blocks=1, max_stages=500, min_dphi=1e-10) <: AbstractEstimator` | Herbst-Schorfheide (2014) likelihood-tempered Sequential Monte Carlo sampler yielding direct normalizing-constant marginal likelihoods. |
| [SMC2](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/problem.jl) | `SMC2(; n_smc=200, n_particles=200, n_mh_steps=1, ess_target=0.5, n_blocks=1, delayed_acceptance=false, n_screen=nothing, ...) <: AbstractEstimator` | Chopin-Jacob-Papaspiliopoulos (2013) particle-marginal $\text{SMC}^2$ sampler for higher-order nonlinear structural models. |
| [DSGEVAR](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/problem.jl) | `DSGEVAR(; p=4, lambda=1.0, method=:rwmh, include_intercept=true, measurement_jitter=1e-8, n_draws=400, burnin=150, ...) <: AbstractEstimator` | Del Negro-Schorfheide (2004) Bayesian $\text{DSGE-VAR}(\lambda)$ estimator descriptor for `estimate(prob, DSGEVAR(...))`. |
| [AnalyticalGMM](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/problem.jl) | `AnalyticalGMM(; n_lags=2, weighting=:identity, optimizer=:lbfgs, max_iter=500) <: AbstractEstimator` | Simulation-free generalized method of moments matching exact Lyapunov autocovariances to sample moments. |
| [IRFMatching](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/problem.jl) | `IRFMatching(; horizon=20, weighting=:diagonal, optimizer=:lbfgs, max_iter=500) <: AbstractEstimator` | Minimum-distance impulse-response matching estimator minimizing weighted quadratic distance to empirical SVAR/LP IRFs. |
| [SMM](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/problem.jl) | `SMM(; n_sim=5, T_sim=500, n_lags=2, burn=100, weighting=:two_step, optimizer=:nelder_mead, max_iter=500) <: AbstractEstimator` | Simulated Method of Moments estimator for nonlinear, OccBin, or heterogeneous-agent economies. |
| [estimate](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/hmc_nuts.jl) | `estimate(prob::EstimationProblem, algo::AbstractEstimator; rng=Random.default_rng(), seed=nothing, [parallel=:threads, workers=nothing])` | Unified estimation verb executing `MLE`, `RWMH`, `HMC`, `NUTS`, `SMC`, `SMC2`, `DSGEVAR`, `AnalyticalGMM`, `IRFMatching`, or `SMM` (`parallel`/`workers` apply to `RWMH`, `HMC`, `NUTS`, `SMC`, and `SMC2`). |
| [estimate_mode](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/bayes_estimation.jl) | `estimate_mode(prob::EstimationProblem; optimizer=:lbfgs, transform=true, f_reltol=1e-8, max_iter=500) -> PosteriorMode` | Maximize $\log L(\theta) + \log \pi(\theta)$ for the posterior mode, inverse-Hessian covariance, and Laplace log marginal likelihood. |
| [estimate_dsge](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/estimation.jl) | `estimate_dsge(econ::Economy, data::AbstractMatrix, param_names::Vector{Symbol}; method=:irf_matching, ...) -> DSGEEstimation` | Estimate structural deep parameters directly on `econ` via `:irf_matching`, `:euler_gmm`, `:smm`, or `:analytical_gmm`. |
| [PosteriorMode](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/bayes_types.jl) | `PosteriorMode{T<:AbstractFloat}` | Mode vector, Hessian, inverse-Hessian asymptotic covariance, log posterior, log likelihood, Laplace log marginal likelihood, and `is_mle::Bool` distinguishing pure `MLE()` (`DSGE Maximum Likelihood`) from Laplace posterior mode display (`DSGE Posterior Mode (Laplace)`). |
| [BayesianDSGE](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/bayes_types.jl) | `BayesianDSGE{T<:AbstractFloat,S,Sol} <: AbstractDSGEModel` | Bayesian structural posterior container holding `theta_draws`, `log_posterior`, `log_marginal_likelihood`, tempering schedule, and solved model. |
| [BayesianDSGESimulation](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/bayes_types.jl) | `BayesianDSGESimulation{T<:AbstractFloat}` | Posterior predictive simulation trajectories with pointwise quantile bands returned by `simulate(::BayesianDSGE, T_periods)`. |
| [DSGEVARPrior](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/dsge_var.jl) | `DSGEVARPrior{T<:AbstractFloat}` | Population-moment Normal-Inverse-Wishart dummy-observation prior and QR structural impact rotation at weight $\lambda$. |
| [DSGEVARPosterior](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/dsge_var.jl) | `DSGEVARPosterior{T<:AbstractFloat} <: AbstractBayesianResult` | Conjugate or hierarchical $(\theta, \Phi, \Sigma_u)$ posterior draws from Del Negro-Schorfheide $\text{DSGE-VAR}(\lambda)$ estimation. |
| [DSGEVARLambdaProfile](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/dsge_var.jl) | `DSGEVARLambdaProfile{T<:AbstractFloat}` | Closed-form log marginal likelihood profile across candidate prior tightness weights $\lambda$ with optimal `lambda_hat`. |
| [dsge_var_prior](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/dsge_var.jl) | `dsge_var_prior(sys_or_sol, p::Int, lambda::Real, T_obs::Int; observables=nothing, include_intercept=true, measurement_jitter=1e-8) -> DSGEVARPrior` | Construct the theoretical population-moment NIW prior for a `VAR(p)` of sample length `T_obs` from `ABCDSystem`, `DSGESolution`, `PerturbationSolution`, `HADSGESolution`, `SSJEconomySolution`, `StateSpaceModel`, `_CompiledSpec`, or `Economy`. |
| [select_dsge_var_lambda](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/dsge_var.jl) | `select_dsge_var_lambda(sol_or_sys, Y::Union{AbstractMatrix,TimeSeriesData}, p::Int; lambda_grid=nothing, observables=nothing, refine=true, ...) -> DSGEVARLambdaProfile` | Maximize closed-form $\text{DSGE-VAR}(\lambda)$ marginal likelihood over candidate prior weights $\lambda$ (including $\lambda = \infty$) on `ABCDSystem`, `DSGESolution`, `PerturbationSolution`, `HADSGESolution`, `StateSpaceModel`, `_CompiledSpec`, or `Economy` (pass `to_abcd(sol, observables)` for `SSJEconomySolution`; `TimeSeriesData` auto-matches `d.varnames` when `observables=nothing`). |
| [estimate_dsge_var](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/dsge_var.jl) | `estimate_dsge_var(sol_or_sys, Y::Union{AbstractMatrix,TimeSeriesData}, p::Int; lambda=:auto, n_draws=1000, ...) -> DSGEVARPosterior` | Draw from the conjugate fixed-$\theta$ posterior on `ABCDSystem`, `DSGESolution`, `PerturbationSolution`, `HADSGESolution`, or `StateSpaceModel` (pass `to_abcd(sol, observables)` for `SSJEconomySolution`), or the joint hierarchical $(\theta, \Phi, \Sigma_u)$ posterior on `Economy`/`_CompiledSpec` (requiring `priors`, alongside `estimate(prob, DSGEVAR(...))`); `TimeSeriesData` auto-matches `d.varnames` when `observables=nothing`. |
| [marginal_likelihood](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/abcd/dsge_var.jl) | `marginal_likelihood(res_or_prior, [Y]; method=...)` / `marginal_likelihood(sys_or_sol, Y_or_ts, p, lambda; observables=nothing, include_intercept=true, measurement_jitter=1e-8)` | Compute log marginal likelihood for a `BayesianDSGE` (`:stored` or `:bridge`, with `:normal`/`:t` proposal), `DSGEVARPrior`, or closed-form DSGE-VAR model dispatch (including `SSJEconomySolution`, `Economy`, and `TimeSeriesData` with `d.varnames` auto-matching). |
| [bayes_factor](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/bayes_estimation.jl) | `bayes_factor(r1::BayesianDSGE, r2::BayesianDSGE) -> Real` | Compute the log Bayes factor $\log p(Y \mid M_1) - \log p(Y \mid M_2)$ comparing two estimated `BayesianDSGE` models. |
| [posterior_summary](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/bayes_estimation.jl) | `posterior_summary(result::BayesianDSGE; min_ess=400, conf_level=0.68) -> Dict{Symbol,Dict{Symbol,T}}` | Compute per-parameter posterior mean, median, standard deviation, and credible interval bounds. |
| [prior_posterior_table](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/bayes_estimation.jl) | `prior_posterior_table(result::BayesianDSGE; min_ess=400, conf_level=0.68) -> Vector{NamedTuple}` | Build prior-versus-posterior comparison rows (`Tables.jl`-compatible) for publication reporting. |
| [PriorPredictiveResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/bayes_estimation.jl) | `PriorPredictiveResult{T<:AbstractFloat}` | Geweke (2005) prior predictive distribution of simulated summary statistics and determinacy pass rate `n_effective / n_draws`. |
| [prior_predictive](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/bayes_estimation.jl) | `prior_predictive(econ::Economy, priors; n_draws=500, n_periods=200, observables=Symbol[], stats=nothing, ...) -> PriorPredictiveResult` | Draw parameters from the prior, solve and simulate `econ`, and summarize implied observable moments before seeing data. |
| [PosteriorPredictiveCheck](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/bayes_estimation.jl) | `PosteriorPredictiveCheck{T<:AbstractFloat}` | Gelman-Meng-Stern posterior predictive discrepancy check storing observed statistics, replicated draws, and one-sided tail $p$-values (`P(rep ≥ obs)`). |
| [posterior_predictive_check](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/bayes_estimation.jl) | `posterior_predictive_check(result::BayesianDSGE; data=nothing, n_draws=200, stats=nothing, threaded=true, ...) -> PosteriorPredictiveCheck` | Compare sample moments against datasets replicated from posterior parameter draws. |
| [posterior_predictive](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/bayes_estimation.jl) | `posterior_predictive(result::BayesianDSGE, n_sim::Int; n_periods=100, threaded=true, seed=nothing, rng=...) -> Array{T,3}` | Simulate `n_sim × n_periods × n_vars` trajectories from the posterior predictive distribution of `result`. |
| [simulate](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/bayes_estimation.jl) | `simulate(sol_or_bayes, T_periods::Int; shock_draws=nothing, allow_indeterminate=false, kwargs...)` | Simulate synthetic paths from a solved structural model (`DSGESolution`, `PerturbationSolution`, `ProjectionSolution`, `SSJEconomySolution`) or `BayesianDSGE`; `shock_draws` are unit-variance `1σ` draws, and `DSGESolution` throws `DSGESolveError` when `!is_determined(sol)` unless `allow_indeterminate=true`. |
| [MCMCDiagnostics](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/mcmc_diagnostics.jl) | `MCMCDiagnostics{T<:AbstractFloat}` | Per-parameter rank-normalized split-$\hat{R}$, bulk ESS, tail ESS (Vehtari et al. 2021), Geweke (1992) $z$-statistics/$p$-values, posterior mean, and SD. |
| [mcmc_diagnostics](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/mcmc_diagnostics.jl) | `mcmc_diagnostics(result::BayesianDSGE) -> MCMCDiagnostics` | Compute split-$\hat{R}$ and effective sample size convergence diagnostics on retained MCMC draws. |
| [mcmc_trace](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/mcmc_diagnostics.jl) | `mcmc_trace(result::BayesianDSGE, param::Symbol) -> Vector` | Extract the retained post-burn-in MCMC draw sequence for parameter `param`. |
| [IdentificationDiagnostics](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/identification.jl) | `IdentificationDiagnostics{T<:AbstractFloat}` | Iskrev (2010) local identification rank diagnostic reporting `rank`, `n_params`, `singular_values`, `null_space`, and `identified`. |
| [identification_diagnostics](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/identification.jl) | `identification_diagnostics(prob_or_econ, [param_names]; theta=..., n_lags=5, tol_rel=1e-6) -> IdentificationDiagnostics` | Test local structural identification at `theta` via exact `ForwardDiff` Jacobians of analytical autocovariance moments. |
| [identify](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/problem.jl) | `const identify = identification_diagnostics` | Short verb alias for `identification_diagnostics` on `EstimationProblem` and `Economy`. |
| [PriorPosteriorOverlap](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/identification.jl) | `PriorPosteriorOverlap{T<:AbstractFloat}` | Per-parameter density overlap coefficients $\int \min(\pi(\theta_i), p(\theta_i \mid Y))\,d\theta_i$ flagging weakly updated parameters (`> threshold`). |
| [prior_posterior_overlap](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/identification.jl) | `prior_posterior_overlap(result::BayesianDSGE; n_grid=0, threshold=0.8) -> PriorPosteriorOverlap` | Measure marginal prior-versus-posterior density overlap across estimated parameters. |
| [LearningRateCheck](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/identification.jl) | `LearningRateCheck{T<:AbstractFloat}` | Koop-Pesaran-Smith (2013) subsample posterior-variance shrinkage slopes diagnosing asymptotic $1/T$ identification. |
| [learning_rate_check](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/dsge/identification.jl) | `learning_rate_check(result::BayesianDSGE; fractions=[0.5, 1.0], n_draws=300, threshold=0.2, ...) -> LearningRateCheck` | Re-estimate posterior variance across nested sample fractions to test whether variance contracts at the $1/T$ rate. |
| [implied_cg_slope](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/302b4ed1/src/structural/estimation/problem.jl) | `implied_cg_slope(sol::AbstractStructuralSolution; info=FullInformation()) -> Float64` | Compute the population Coibion-Gorodnichenko forecast-error-on-revision slope $\beta_{\text{CG}}$ implied by `sol` and `info`. |

# Examples

```julia
using MacroEconometricModels

as_nk = @model AS2007NK begin
    @parameters begin
        beta    = 0.99
        tau     = 2.0
        kappa   = 0.33
        psi1    = 1.50
        psi2    = 0.125
        rho_r   = 0.75
        rho_g   = 0.85
        rho_z   = 0.65
        sigma_r = 0.15
        sigma_g = 0.50
        sigma_z = 0.40
    end
    @variables y, pi, R, g, z
    @shocks begin
        eps_r ~ Normal(0, sigma_r)
        eps_g ~ Normal(0, sigma_g)
        eps_z ~ Normal(0, sigma_z)
    end
    @equations begin
        :is     => y[t] = 𝔼[y[t + 1]] - (1.0 / tau) * (R[t] - 𝔼[pi[t + 1]] - 𝔼[z[t + 1]]) + g[t] - 𝔼[g[t + 1]]
        :nkpc   => pi[t] = beta * 𝔼[pi[t + 1]] + kappa * (y[t] - g[t])
        :taylor => R[t] = rho_r * R[t - 1] + (1.0 - rho_r) * (psi1 * pi[t] + psi2 * y[t]) + eps_r[t]
        :gov    => g[t] = rho_g * g[t - 1] + eps_g[t]
        :tech   => z[t] = rho_z * z[t - 1] + eps_z[t]
    end
    @steady_state begin
        y = 0.0; pi = 0.0; R = 0.0; g = 0.0; z = 0.0
    end
end

qd  = load_example(:fred_qd)["1983Q4" => "2007Q4", ["GDPC1", "GDPCTPI", "FEDFUNDS"]]
X   = to_matrix(qd)
Y   = hcat(100.0 .* diff(log.(X[:, 1])), 400.0 .* diff(log.(X[:, 2])), X[2:end, 3])
dat = TimeSeriesData(Y; varnames=["dy_obs", "pi_obs", "ffr_obs"],
                     dates=string.(qd.dates[2:end]), frequency=Quarterly)

obs = @observe ASObs begin
    @parameters begin
        gamma_q  = 0.80
        pi_A     = 2.45
        r_A      = 2.85
        sigma_me = 0.05
    end
    dy_obs[t]  ~ (y[t] - y[t - 1]) + z[t] + gamma_q + Normal(0, sigma_me)
    pi_obs[t]  ~ 4.0 * pi[t] + pi_A + Normal(0, sigma_me)
    ffr_obs[t] ~ 4.0 * R[t] + pi_A + r_A + Normal(0, sigma_me)
end

pri = @priors begin
    tau   ~ GammaMS(2.0, 0.5)
    kappa ~ GammaMS(0.33, 0.15)
    psi1  ~ NormalMS(1.50, 0.25) in (1.15, 4.0)
    rho_r ~ BetaMS(0.75, 0.10; lower=0.05, upper=0.95)
end

prob = EstimationProblem(as_nk, obs, dat; priors=pri)
report(identify(prob))
pm = estimate_mode(prob)
report(pm)
```

# See also

* [Structural Equilibrium DSL, IR Compiler, and Presets](dsl-compiler.md) - `Economy`, `ParameterPartition`, and `AbstractEstimator` protocol powering `PartitionedLikelihood`.
* [Perturbation, Epstein-Zin Preferences, and ABCD Invertibility](perturbation-abcd.md) - First- through third-order perturbation solutions and `ABCDSystem` population moments used by `dsge_var_prior`.
* [Rational Inattention, Sticky Information, and Dispersed Information](rational-inattention.md) - Channel-expectation measurement equations (`𝔼[... | :channel]`), `whittle_loglikelihood`, and `test_coibion_gorodnichenko`.
* [Bayesian VAR, TVP-VAR, and Mixed-Frequency VAR](../multivariate/bvar.md) - Empirical Bayesian VAR priors complemented by structural `DSGEVAR` dummy-observation priors.
* [GMM and Simulated Method of Moments](../regression/gmm-smm.md) - General econometric GMM/SMM weighting and Hansen $J$-test machinery shared with `AnalyticalGMM`, `IRFMatching`, and `SMM`.

[^src-est]: MacroEconometricModels.jl src/structural/estimation source
[^src-dsge]: MacroEconometricModels.jl src/structural/dsge source
[^src-dsgevar]: MacroEconometricModels.jl src/structural/abcd/dsge_var.jl source
[^manual-lik]: State-Space Likelihood Estimation manual
[^manual-smc]: Sequential Monte Carlo Estimation manual
[^manual-dsgevar]: DSGE-VAR Prior Estimation manual
[^manual-irfmatch]: Impulse-Response Minimum-Distance Estimation manual
