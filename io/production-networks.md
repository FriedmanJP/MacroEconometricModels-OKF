---
type: Feature
title: "Baqaee-Farhi Nonlinear Production Networks and Misallocation"
description: "Nested-CES production network calibration, Hulten Domar weights, second-order macroeconomic curvature and factor-price incidence, exact sparse nonlinear equilibrium, and distorted markup-wedge misallocation."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_network.jl
tags: [input-output, production-networks, baqaee-farhi, domar-weights, ces, misallocation, markups]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:00:36Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:21:58Z" }
sources:
  - id: src-bf-network
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_network.jl
    title: "MacroEconometricModels.jl src/io/bf_network.jl source"
  - id: src-bf-hessian
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_hessian.jl
    title: "MacroEconometricModels.jl src/io/bf_hessian.jl source"
  - id: src-bf-equilibrium
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_equilibrium.jl
    title: "MacroEconometricModels.jl src/io/bf_equilibrium.jl source"
  - id: src-bf-wedges
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_wedges.jl
    title: "MacroEconometricModels.jl src/io/bf_wedges.jl source"
  - id: src-bf-misalloc
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_misalloc.jl
    title: "MacroEconometricModels.jl src/io/bf_misalloc.jl source"
  - id: src-bf-domar
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/baqaee_farhi.jl
    title: "MacroEconometricModels.jl src/io/baqaee_farhi.jl source"
  - id: src-tables-v2
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/tables_v2.jl
    title: "MacroEconometricModels.jl src/reporting/tables_v2.jl source"
  - id: manual-bf-agg
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/io/baqaee_farhi_aggregation.md
    title: "Macroeconomic Production Networks manual page"
  - id: manual-bf-eq
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/io/nonlinear_network_equilibrium.md
    title: "Nonlinear Network Equilibrium manual page"
  - id: manual-bf-misalloc
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/io/network_misallocation.md
    title: "Distorted Network Misallocation manual page"
---

Macroeconomic production-network routines generalize Hulten's first-order aggregation theorem (`domar_weights`) to nonlinear nested-CES input reallocation, general-equilibrium factor-price incidence, and markup-distorted misallocation following Baqaee and Farhi (2019, 2020).[^src-bf-domar][^manual-bf-agg][^manual-bf-misalloc] `production_network` converts a column-oriented [`IOData` table](classical-environmental.md) once into Baqaee-Farhi row orientation—where sparse cost-share entry $\tilde{\Omega}_{ij}$ records buyer $i$'s expenditure share on supplier $j$—and inserts standard-form CES nodes for either single-nest (`nests=:single`, $M = n$) or Atalay two-nest (`nests=:two`, $M = 3n$ separating value-added-versus-intermediates $\varepsilon$, intermediate bundle $\theta$, and across-factor $\eta$) technologies with arbitrary primary-factor partitions and sectoral markups $\mu_i \ge 1$ (`ProductionNetwork`).[^src-bf-network][^manual-bf-agg]

In efficient competitive networks, `baqaee_farhi` solves sparse UMFPACK linear systems on $I - \tilde{\Omega}$ without materializing dense $N \times N$ inverses to compute first-order Hulten elasticities, the symmetric $n \times n$ second-order GDP Hessian $\partial^2 \log Y / (\partial \log A_j \partial \log A_k)$ (`BFLocal`), and general-equilibrium factor-wage and sectoral-price incidence matrices (`bf_elasticities`, `BFElasticities`), while `bf_quadratic` evaluates directional curvature $v' H v$ matrix-free for large [multi-regional networks](mrio-databases.md) (`n > 500`).[^src-bf-hessian][^manual-bf-agg] For finite productivity (`dlogA`), factor-supply (`dlogL`), and markup (`dlogmu`) shocks under nominal GDP numéraire $E = 1$, `bf_equilibrium` solves the exact nonlinear equilibrium via inner sparse Newton/Picard unit-cost iteration and outer damped Broyden factor-market clearing (`BFEquilibrium`), and `bf_shock_curve` sweeps single-sector shocks against Hulten linear and second-order Taylor benchmarks (`BFShockCurve`).[^src-bf-equilibrium][^manual-bf-eq]

When markups or tax wedges distort marginal-cost pricing ($\mu_i > 1$), double marginalization drives `cost_based_domar` weights weakly above `revenue_based_domar` sales-to-GDP shares (strictly above for inputs supplying marked-up producers, while equality holds in horizontal economies buying only primary factors), breaking Hulten's theorem.[^src-bf-wedges][^manual-bf-misalloc] `bf_wedge_decomp` implements Baqaee-Farhi (2020) Theorem 1 growth accounting (`BFWedgeDecomp`), separating pure cost-Domar-weighted technology gains from markup and factor-share allocative efficiency shifts, while `bf_misallocation` evaluates Proposition 5 exact nonlinear distance to the efficient twin frontier $\log(Y^*/Y)$ alongside Harberger second-order markup curvature and Hessian `H_mu` (`BFMisallocation`), and matrix-free `bf_wedge_quadratic` evaluates directional curvature $v' H_\mu v$ without forming `H_mu`.[^src-bf-misalloc] Note two practical caveats: calling `baqaee_farhi` or `bf_shock_curve` on a distorted network (`any(net.mu .> 1 + 1e-14)`) emits a warning because those expansions use the efficient 2019 cost-share formula (use `bf_wedge_decomp` and `bf_misallocation` instead), and `point=:efficient` in `bf_misallocation` computes the Harberger welfare approximation (`first_order = 0`, $L \approx -\tfrac{1}{2}\Delta\log\mu' H_\mu \Delta\log\mu$) whereas `point=:observed` evaluates local comparative-static curvature around current distorted markups.[^manual-bf-agg][^manual-bf-misalloc] All seven production-network container and result types (`ProductionNetwork`, `BFLocal`, `BFElasticities`, `BFEquilibrium`, `BFShockCurve`, `BFWedgeDecomp`, and `BFMisallocation`) implement the `Tables.jl` source interface (`istable`, `columnaccess`, `rowaccess`, `columns`, `rows`, `schema`).[^src-tables-v2]

# Functions and types

## Production-network containers and result types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [ProductionNetwork](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_network.jl) | `struct ProductionNetwork{T<:AbstractFloat}` | Calibrated row-oriented sparse nested-CES network storing `Omega::SparseMatrixCSC`, `theta`, cost/revenue Domar weights, `mu`, factors, and `outer_nodes`. |
| [BFLocal](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_hessian.jl) | `struct BFLocal{T<:AbstractFloat} <: AbstractIOResult` | Local efficient-economy expansion holding Hulten `first_order`, $n \times n$ `second_order` Hessian, node Domar weights, factor shares `Lambda`, and `elasticities`. |
| [BFElasticities](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_hessian.jl) | `struct BFElasticities{T<:AbstractFloat} <: AbstractIOResult` | General-equilibrium comparative-statics matrices `dlogw_dlogA`, `dlogp_dlogA`, and Domar-share derivatives `dlambda_dlogA`. |
| [BFEquilibrium](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_equilibrium.jl) | `struct BFEquilibrium{T<:AbstractFloat} <: AbstractIOResult` | Exact nonlinear nested-CES general-equilibrium solution storing `dlogY`, prices `p`, wages `w`, post-shock `Omega`, `hulten`, `technology`, `allocative`, and convergence status. |
| [BFShockCurve](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_hessian.jl) | `struct BFShockCurve{T<:AbstractFloat} <: AbstractIOResult` | Single-sector productivity shock grid pairing `shocks` with `exact` nonlinear, `hulten` first-order, and `second_order` quadratic $\Delta \log Y$ curves. |
| [BFWedgeDecomp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_wedges.jl) | `struct BFWedgeDecomp{T<:AbstractFloat} <: AbstractIOResult` | Baqaee-Farhi (2020) Theorem 1 decomposition of `dlogY` into `technology`, `allocative` (`allocative_mu` + `allocative_factor`), and `factor_supply`. |
| [BFMisallocation](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_misalloc.jl) | `struct BFMisallocation{T<:AbstractFloat} <: AbstractIOResult` | Proposition 5 misallocation audit storing exact frontier `distance` $\log(Y^*/Y)$, `first_order`, Harberger `second_order`, and markup Hessian `H_mu`. |

## Calibration, curvature, nonlinear equilibrium, and wedge functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [domar_weights](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/baqaee_farhi.jl) | `domar_weights(io::IOData) -> Vector` | Compute Hulten/Domar sales-to-GDP weights $\lambda_i = x_i / \sum V$ directly from an `IOData` table. |
| [production_network](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_network.jl) | `production_network(io::IOData; theta=1.0, sigma=1.0, epsilon=1.0, eta=1.0, nests=:single, factors=:single, mu=1.0, check=true) -> ProductionNetwork` | Calibrate a `:single` or `:two`-nest row-oriented sparse CES `ProductionNetwork` with primary factors and sectoral markups `mu >= 1`. |
| [baqaee_farhi](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_hessian.jl) | `baqaee_farhi(net::ProductionNetwork; hessian=:auto, elasticities=true) -> BFLocal` | Compute first-order Domar elasticities, second-order GDP Hessian (`:auto`, `:full`, or `:none`), and optional `BFElasticities`. |
| [bf_elasticities](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_hessian.jl) | `bf_elasticities(net::ProductionNetwork) -> BFElasticities` | Solve linear factor-market clearing for general-equilibrium wage, goods-price, and Domar-share incidence matrices with respect to $\log A$. |
| [bf_quadratic](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_hessian.jl) | `bf_quadratic(net::ProductionNetwork, v::AbstractVector) -> Real` | Evaluate directional second-order productivity curvature $v' H v$ matrix-free via sparse linear solves without forming $H$. |
| [bf_equilibrium](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_equilibrium.jl) | `bf_equilibrium(net::ProductionNetwork; dlogA=nothing, dlogL=nothing, dlogmu=nothing, method=:newton, tol=(T === Float64 ? 1e-10 : default_abstol(T)), max_iter=500, damping=0.5) -> BFEquilibrium` | Solve the exact nonlinear nested-CES equilibrium under finite productivity, factor-supply, and markup shocks (`:newton` or `:fixedpoint`). |
| [bf_shock_curve](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_hessian.jl) | `bf_shock_curve(net::ProductionNetwork, sector; range=(-0.5, 0.5), n_points=41, kwargs...) -> BFShockCurve` | Sweep `n_points` productivity shocks on `sector` comparing exact nonlinear GDP against Hulten linear and second-order quadratic approximations. |
| [cost_based_domar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_wedges.jl) | `cost_based_domar(net::ProductionNetwork) -> Vector` | Extract real-sector cost-based Domar weights $\tilde{\lambda}_P$ from $e_1'(I - \tilde{\Omega})^{-1}$. |
| [revenue_based_domar](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_wedges.jl) | `revenue_based_domar(net::ProductionNetwork) -> Vector` | Extract real-sector revenue-based Domar weights $\lambda_P$ (sales-to-GDP shares) from $e_1'(I - \Omega)^{-1}$ where $\Omega_{ij} = \tilde{\Omega}_{ij}/\mu_i$ on producer rows. |
| [bf_wedge_decomp](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_wedges.jl) | `bf_wedge_decomp(net::ProductionNetwork; dlogA=nothing, dlogL=nothing, dlogmu=nothing, kwargs...) -> BFWedgeDecomp` | Decompose distorted-network GDP growth into cost-Domar technology, markup-wedge allocative, factor-reallocation, and factor-supply terms. |
| [bf_misallocation](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_misalloc.jl) | `bf_misallocation(net::ProductionNetwork; point=:efficient, hessian=:auto) -> BFMisallocation` | Compute exact nonlinear distance $\log(Y^*/Y)$ (independent of `point`), `first_order` (`0` at `:efficient`; eq. 14 $g'\Delta\log\mu$ at `:observed`), Harberger `second_order` (frontier approx only at `:efficient`), and markup Hessian `H_mu`. |
| [bf_wedge_quadratic](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/bf_misalloc.jl) | `bf_wedge_quadratic(net::ProductionNetwork, v::AbstractVector; point=:efficient) -> Real` | Evaluate directional markup curvature $v' H_\mu v$ matrix-free at `:efficient` (Harberger) or `:observed` shares. |

# Examples

```julia
using MacroEconometricModels

# Gross-complements US BEA 2022 production network: curvature, nonlinear shock, and markup misallocation
io = load_example(:bea_io)
mu_us = [1.02, 1.12, 1.10, 1.04, 1.15, 1.06, 1.06, 1.05,
         1.25, 1.20, 1.15, 1.08, 1.05, 1.04, 1.00]

net_eff = production_network(io; theta=0.5, sigma=0.9)
report(baqaee_farhi(net_eff))
report(bf_shock_curve(net_eff, "Manufacturing"; range=(-0.3, 0.3), n_points=7))

net_w = production_network(io; theta=0.5, sigma=0.9, mu=mu_us)
dlogA = zeros(15); dlogA[5] = 0.05
report(bf_wedge_decomp(net_w; dlogA=dlogA))
report(bf_misallocation(net_w; point=:efficient))
```

# See also

* [Classical Leontief and Ghosh Models, Linkages, Balancing, SDA, and EEIO](classical-environmental.md) - linear fixed-coefficient Leontief/Ghosh duals and `io_network_stats` Domar/APL metrics on `IOData`.
* [Multi-Regional Input-Output, Global Value Chains, and Official IO Databases](mrio-databases.md) - global MRIO tables where matrix-free `bf_quadratic` and `bf_wedge_quadratic` avoid dense Hessian allocation.
* [Interactive D3 and Static Vector/Raster Graphics Engine](../infrastructure/plotting.md) - `plot_result` visualizations for `BFLocal`, `BFElasticities`, `BFShockCurve`, `BFWedgeDecomp`, and `BFMisallocation`.
* [Publication Tables, Tidy Result Extraction, and Runtime Citations](../infrastructure/reporting.md) - `report` and `refs` dispatch on all Baqaee-Farhi result structs.

[^src-bf-network]: MacroEconometricModels.jl src/io/bf_network.jl source
[^src-bf-hessian]: MacroEconometricModels.jl src/io/bf_hessian.jl source
[^src-bf-equilibrium]: MacroEconometricModels.jl src/io/bf_equilibrium.jl source
[^src-bf-wedges]: MacroEconometricModels.jl src/io/bf_wedges.jl source
[^src-bf-misalloc]: MacroEconometricModels.jl src/io/bf_misalloc.jl source
[^src-bf-domar]: MacroEconometricModels.jl src/io/baqaee_farhi.jl source
[^src-tables-v2]: MacroEconometricModels.jl src/reporting/tables_v2.jl source
[^manual-bf-agg]: Macroeconomic Production Networks manual page
[^manual-bf-eq]: Nonlinear Network Equilibrium manual page
[^manual-bf-misalloc]: Distorted Network Misallocation manual page
