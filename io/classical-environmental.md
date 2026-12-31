---
type: Feature
title: "Classical Leontief and Ghosh Models, Linkages, Balancing, SDA, and EEIO"
description: "Column-oriented IOData accounting, Leontief demand and Ghosh cost-push price models, Rasmussen linkages, hypothetical extraction, RAS/GRAS matrix balancing, Dietzenbacher-Los structural decomposition, and environmentally extended footprints."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/types.jl
tags: [input-output, leontief, ghosh, linkages, ras, gras, sda, eeio, footprints]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:00:36Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:21:58Z" }
sources:
  - id: src-io-types
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/types.jl
    title: "MacroEconometricModels.jl src/io/types.jl source"
  - id: src-io-dir
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/io
    title: "MacroEconometricModels.jl src/io directory"
  - id: src-serial-registry
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/core/serial/registry.jl
    title: "MacroEconometricModels.jl src/core/serial/registry.jl source"
  - id: src-plotting-io
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/plotting/regression/io.jl
    title: "MacroEconometricModels.jl src/plotting/regression/io.jl source"
  - id: src-tables-v2
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/tables_v2.jl
    title: "MacroEconometricModels.jl src/reporting/tables_v2.jl source"
  - id: manual-leontief
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/io/leontief_demand.md
    title: "Leontief Demand-Driven Analysis manual page"
  - id: manual-ghosh
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/io/ghosh_price_models.md
    title: "Supply-Side Price Pass-Through manual page"
  - id: manual-linkages
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/io/sectoral_linkages.md
    title: "Sectoral Linkage Analysis manual page"
  - id: manual-ras
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/io/matrix_balancing.md
    title: "Biproportional Matrix Balancing manual page"
  - id: manual-sda
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/io/structural_decomposition.md
    title: "Structural Decomposition Analysis manual page"
  - id: manual-eeio
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/io/environmental_accounts.md
    title: "Environmentally Extended Accounts manual page"
---

Classical and environmentally extended input-output analysis operates on column-oriented `IOData` tables where intermediate entry $Z_{ij}$ records deliveries from supplying sector $i$ to using sector $j$, $Y$ stores final-demand columns, $V$ (`va`) stores primary value-added rows, and gross output $x = Z\mathbf{1} + Y\mathbf{1} = Z'\mathbf{1} + V'\mathbf{1}$ satisfies simultaneous row and column conservation.[^src-io-types][^manual-leontief] Demand-driven operators compute direct technical coefficients $A = Z\hat{x}^{-1}$ (`technical_coefficients`) with guarded zero-output reciprocals (`0 -> 0`), LU-based total-requirements inverses $L = (I - A)^{-1}$ (`leontief_inverse`, `leontief`) verified for Hawkins-Simon productivity ($\rho(A) < 1$), open Type I and household-closed Type II multipliers (`io_multipliers`), and exogenous demand or mixed output-constrained scenarios (`io_impact`).[^manual-leontief] Supply-side duals form Ghosh output-allocation shares $B = \hat{x}^{-1} Z$ and $G = (I - B)^{-1}$ (`allocation_coefficients`, `ghosh_inverse`, `ghosh`), while `io_price_model` propagates primary-cost (`dva`) and production-tax (`dtax`) shocks through either the Leontief price dual $L'\Delta v$ or the equivalent similarity-transformed Ghosh price dual $\hat{x}^{-1} G' \hat{x}\,\Delta v$.[^manual-ghosh]

Structural topology, table balancing, and intertemporal decomposition build directly on `IOData` and subtype `AbstractIOResult` for uniform [reporting](../infrastructure/reporting.md), [interactive/static plotting](../infrastructure/plotting.md), and `save_model` persistence (`IOData`, `ExtractionResult`, `PriceModelResult`, `ImpactResult`, `NetworkStatsResult`, and `RASResult` implement the `Tables.jl` interface; `LeontiefModel` and `GhoshModel` subtype `StatsAPI.StatisticalModel` and are registered for JLD2 v2 `save_model` serialization; `plot_result` additionally dispatches on `IOData` [`view=:flows` or `:output`], `GhoshModel`, and `FootprintResult` [`view=:by_sector` or `:by_fd`], with `save_path::Union{AbstractString,Nothing}` across all IO plotting methods including `IOMultipliers`).[^src-io-dir][^src-serial-registry][^src-plotting-io][^src-tables-v2] `io_linkages` and `key_sectors` classify industries into Rasmussen backward/forward dispersion quadrants; `hypothetical_extraction` evaluates `:complete`, `:backward`, `:forward`, and fractional `:partial` Dietzenbacher-Lahr output losses; and `io_network_stats` computes Domar weights, Herfindahl concentration, multiplier dispersion, weighted in/out-degrees of `A`, upstreamness/downstreamness, and average propagation lengths $v_{ij} = [L(L - I)]_{ij} / (L_{ij} - \delta_{ij})$ (zero when the denominator vanishes).[^manual-linkages] For table updating and vintage repair, `ras` performs non-negative Bacharach biproportional scaling, `gras` solves sign-preserving Generalized RAS via cancellation-free quadratic roots on matrices with negative inventory changes or subsidies, `io_balance` updates `io.Z` against implied intermediate margins $x - Y\mathbf{1}$ and $x - V'\mathbf{1}$ (reconciling tiny rounding gaps up to `1e-4` relative into `Y`/`va`), and `sda` executes exact zero-residual Dietzenbacher-Los two-polar additive decompositions across vintages (plus a two-factor Fisher multiplicative mode restricted to `on=:output` with strictly positive sectoral outputs).[^manual-ras][^manual-sda]

Physical satellite accounts (`IOExtension`) attach to `io.extensions[name]` via `add_extension!`, precomputing direct per-unit stressor intensities $S = F\hat{x}^{-1}$ (`intensities`) alongside optional direct final-demand stressors $F_Y$ (such as residential fuel use).[^manual-eeio] Post-multiplying by $L$ yields consumption-based total multipliers $M = S L$ (`emission_multipliers`), and `io_footprint` computes either sectoral consumption footprints (`by=:sector`, `FootprintResult`) or [multi-regional territorial-versus-consumption accounts](mrio-databases.md) (`by=:region`); note that household closure (`closed=true` in `io_multipliers` and `io_impact`) treats row 1 of `io.va` as labor compensation and requires at least two value-added rows so non-wage value added remains an exogenous leakage ($h_{\text{inc}}' L h_c < 1$).[^manual-leontief][^manual-eeio]

# Functions and types

## Input-output containers and result types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [AbstractIOResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/types.jl) | `abstract type AbstractIOResult end` | Abstract supertype for all input-output, linkage, balancing, SDA, GVC, and production-network analysis results. |
| [IOData](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/types.jl) | `IOData(Z, Y, va; ...)` / `IOData(Z, Y, x; va=nothing, sectors=String[], regions=["total"], fd_cats=String[], va_cats=String[], unit="", year=nothing, source="", meta=IOMetadata(), check=true)` | Column-oriented single- or multi-regional input-output container storing flows `(Z, Y, va, x)`, labels, `extensions`, and `IOMetadata`. |
| [IOExtension](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/types.jl) | `struct IOExtension{T<:AbstractFloat}` | Satellite stressor account storing direct industry flows `F`, final-demand flows `F_Y`, intensities `S`, `stressors`, and `unit`. |
| [IOMetadata](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/types.jl) | `IOMetadata(; source="", version="")` | Mutable provenance record tracking database source, release version, transformation `history`, and downloaded `(url => filename)` pairs. |
| [LeontiefModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/coefficients.jl) | `struct LeontiefModel{T<:AbstractFloat} <: StatsAPI.StatisticalModel` | Demand-driven Leontief model storing technical matrix `A`, total-requirements inverse `L`, gross output `x`, and source `io`. |
| [GhoshModel](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/coefficients.jl) | `struct GhoshModel{T<:AbstractFloat} <: StatsAPI.StatisticalModel` | Supply-side Ghosh model storing allocation matrix `B`, Ghosh inverse `G`, gross output `x`, and source `io`. |
| [IOMultipliers](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/multipliers.jl) | `struct IOMultipliers{T<:AbstractFloat} <: AbstractIOResult` | Sectoral multiplier vector storing `values`, target `kind` (`:output`, `:income`, `:employment`), closure `type`, and `sectors`. |
| [ImpactResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/impact.jl) | `struct ImpactResult{T<:AbstractFloat} <: AbstractIOResult` | Final-demand or mixed-constraint scenario impact holding `total`, `by_sector`, shock `dy`, `kind` (`:output`, `:va`, `:income`, `:employment`, or extension name), `type` (`:open`, `:closed`, `:mixed`, `:closed_mixed`), `sectors`, and `fixed` indices. |
| [PriceModelResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/price.jl) | `struct PriceModelResult{T<:AbstractFloat} <: AbstractIOResult` | Cost-push price pass-through result storing price changes `dp`, post-shock indices `p = 1 + dp`, combined shock `dv`, and `mode`. |
| [LinkageResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/linkages.jl) | `struct LinkageResult{T<:AbstractFloat} <: AbstractIOResult` | Rasmussen linkage table storing `backward`, `forward`, normalized `Ui` and `Uj` dispersion indices, and quadrant `classification`. |
| [ExtractionResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/extraction.jl) | `struct ExtractionResult{T<:AbstractFloat} <: AbstractIOResult` | Dietzenbacher-Lahr hypothetical extraction output recording `total_loss`, `sector_loss`, `extracted`, `mode`, `share`, `loss_pct_go`, and `loss_pct_gdp`. |
| [NetworkStatsResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/network.jl) | `struct NetworkStatsResult{T<:AbstractFloat} <: AbstractIOResult` | Network topology summary containing `domar`, `herfindahl`, `multipliers`, `multiplier_dispersion`, `apl` matrix, `in_degree`, `out_degree`, `upstreamness`, `downstreamness`, and `sectors`. |
| [RASResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/ras.jl) | `struct RASResult{T<:AbstractFloat} <: AbstractIOResult` | Biproportional matrix update result storing balanced matrix `X`, row/column multipliers `r` and `s`, `iterations`, `converged`, `method`, and residuals. |
| [SDAResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/sda.jl) | `struct SDAResult{T<:AbstractFloat} <: AbstractIOResult` | Two-polar structural decomposition result holding per-factor `effects`, `total` change or ratio, `residual`, `method`, `on`, and ordered `factors`. |
| [FootprintResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/environmental.jl) | `struct FootprintResult{T<:AbstractFloat} <: AbstractIOResult` | Sectoral consumption-based footprint storing `total` (`stressor x fd_cat`), `by_sector` (`stressor x sector`), `stressors`, and extension `name`. |

## Classical accounting, linkage, balancing, SDA, and EEIO functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [nsectors](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/types.jl) | `nsectors(io::IOData) -> Int` | Return the number of sectors per region (`length(io.sectors) ÷ max(1, length(io.regions))`). |
| [nregions](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/types.jl) | `nregions(io::IOData) -> Int` | Return the number of regions represented in `io` (`1` for national tables). |
| [labels](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/types.jl) | `labels(io::IOData) -> Vector{String}` | Return the full vector of sector (or region-sector) labels `io.sectors`. |
| [technical_coefficients](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/coefficients.jl) | `technical_coefficients(io::IOData) -> Matrix` | Compute direct input technical coefficients $A = Z\hat{x}^{-1}$ with guarded zero-output reciprocals. |
| [leontief_inverse](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/coefficients.jl) | `leontief_inverse(io::IOData; check_productive=true) -> Matrix` | Invert $I - A$ via LU factorization after optionally verifying Hawkins-Simon productivity ($\rho(A) < 1$). |
| [leontief](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/coefficients.jl) | `leontief(io::IOData; check_productive=true) -> LeontiefModel` | Construct a `LeontiefModel` precomputing technical matrix `A` and total-requirements inverse `L`. |
| [allocation_coefficients](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/coefficients.jl) | `allocation_coefficients(io::IOData) -> Matrix` | Compute supply-side Ghosh output-allocation shares $B = \hat{x}^{-1} Z$. |
| [ghosh_inverse](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/coefficients.jl) | `ghosh_inverse(io::IOData; check_productive=true) -> Matrix` | Invert $I - B$ via LU factorization with optional Hawkins-Simon spectral-radius validation. |
| [ghosh](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/coefficients.jl) | `ghosh(io::IOData; check_productive=true) -> GhoshModel` | Construct a `GhoshModel` precomputing allocation shares `B` and Ghosh inverse `G`. |
| [io_multipliers](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/multipliers.jl) | `io_multipliers(io::IOData; kind=:output, closed=false) -> IOMultipliers` | Compute open Type I or household-closed Type II sectoral multipliers for `:output`, `:income`, or `:employment`. |
| [io_impact](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/impact.jl) | `io_impact(io::IOData, dy; kind=:output, closed=false, fix=Dict(), check_productive=true) -> ImpactResult` | Propagate exogenous final-demand shock vector or `Dict` `dy` (`:output`, `:va`, `:income`, `:employment`, or extension name) under open, household-closed, or mixed output-fixed (`fix`) regimes. |
| [io_price_model](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/price.jl) | `io_price_model(io::IOData; dva=nothing, dtax=nothing, mode=:leontief, check_productive=true) -> PriceModelResult` | Evaluate sectoral price pass-through from value-added cost (`dva`) and production-tax (`dtax`) wedges under `:leontief` or `:ghosh` duals. |
| [io_linkages](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/linkages.jl) | `io_linkages(io::IOData; forward=:ghosh) -> LinkageResult` | Compute Rasmussen backward and forward (`:ghosh` or `:leontief`) dispersion indices and classify sectors into four quadrants. |
| [key_sectors](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/linkages.jl) | `key_sectors(io::IOData; forward=:ghosh) -> Vector{Symbol}` | Return per-sector Rasmussen classification tags (`:key`, `:backward`, `:forward`, `:weak`). |
| [hypothetical_extraction](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/extraction.jl) | `hypothetical_extraction(io::IOData, sectors; mode=:complete, share=1.0, region=nothing, check_productive=true) -> ExtractionResult` | Quantify economy-wide gross-output and GDP losses from extracting `sectors` (or an MRIO `region`) under `:complete`, `:backward`, `:forward`, or `:partial`. |
| [io_network_stats](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/network.jl) | `io_network_stats(io::IOData) -> NetworkStatsResult` | Compute Domar weights, Herfindahl concentration, multiplier dispersion, average propagation lengths, weighted in/out-degrees of `A`, and upstreamness/downstreamness. |
| [ras](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/ras.jl) | `ras(A0, u, v; tol=nothing, max_iter=1000) -> RASResult` | Balance a non-negative prior matrix `A0` to non-negative row sums `u` and column sums `v` via Bacharach biproportional scaling. |
| [gras](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/ras.jl) | `gras(A0, u, v; tol=nothing, max_iter=1000) -> RASResult` | Balance a signed prior matrix `A0 = P - N` to target margins `(u, v)` while preserving positive, negative, and zero signs identically. |
| [io_balance](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/ras.jl) | `io_balance(io::IOData; method=:ras, tol=(T === Float64 ? 1e-10 : default_abstol(T)), max_iter=1000) -> IOData` | Rebalance `io.Z` against implied intermediate margins $x - Y\mathbf{1}$ and $x - V'\mathbf{1}$ via `:ras` or `:gras`, preserving extensions. |
| [sda](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/sda.jl) | `sda(io0::IOData, io1::IOData; method=:additive, factors=nothing, on=:output) -> SDAResult` | Execute Dietzenbacher-Los two-polar `:additive` (any valid factor split or extension) or two-factor `:multiplicative` (`on=:output` only) structural decomposition. |
| [add_extension!](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/environmental.jl) | `add_extension!(io::IOData, name, F; stressors, unit, F_Y=nothing) -> IOData` | Attach a physical satellite account `name` with industry stressor flows `F` and optional final-demand flows `F_Y` to `io.extensions`. |
| [intensities](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/environmental.jl) | `intensities(io::IOData, name::AbstractString) -> Matrix` | Return the direct per-unit-output stressor intensity matrix $S = F\hat{x}^{-1}$ for satellite extension `name`. |
| [emission_multipliers](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/environmental.jl) | `emission_multipliers(io::IOData, name::AbstractString) -> Matrix` | Compute total (direct plus indirect) consumption-based stressor multipliers $M = S L$ for extension `name`. |
| [io_footprint](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/environmental.jl) | `io_footprint(io::IOData, name; by=:sector) -> Union{FootprintResult,RegionalFootprintResult}` | Compute consumption-based environmental or labor footprints by final-demand `:sector` or MRIO destination `:region`. |

# Examples

```julia
using MacroEconometricModels

# US BEA 15-sector 2017 and 2022 accounts: Leontief impact, price pass-through, and carbon SDA
io17 = load_example(:bea_io_2017)
io22 = load_example(:bea_io_2022)

imp = io_impact(io22, Dict("Construction" => 100_000.0); kind=:output, closed=true)
prm = io_price_model(io22; dva=Dict("Utilities" => 0.10), dtax=Dict("Mining" => 0.15))
co2_sda = sda(io17, io22; on="CO2", factors=[:intensity, :technology, :fd_level, :fd_mix])

report(imp)
report(prm)
report(co2_sda)
```

# See also

* [Multi-Regional Input-Output, Global Value Chains, and Official IO Databases](mrio-databases.md) - multi-country trade blocks, Koopman-Wang-Wei GVC decomposition, and official OECD ICIO/WIOD parsers producing `IOData`.
* [Baqaee-Farhi Nonlinear Production Networks and Misallocation](production-networks.md) - nested-CES nonlinear production networks calibrated directly from `IOData`.
* [Bundled Benchmark Datasets and Synthetic Data Generators](../data/datasets-dgp.md) - offline `:bea_io`, `:wiod_mrio`, and `:wiot` input-output tables loaded via `load_example`.
* [Interactive D3 and Static Vector/Raster Graphics Engine](../infrastructure/plotting.md) - `IOData`, `LeontiefModel`, `GhoshModel`, `FootprintResult`, Rasmussen quadrant scatterplots, and multiplier/regional-footprint figures via `plot_result`.

[^src-io-types]: MacroEconometricModels.jl src/io/types.jl source
[^src-io-dir]: MacroEconometricModels.jl src/io directory
[^src-serial-registry]: MacroEconometricModels.jl src/core/serial/registry.jl source
[^src-plotting-io]: MacroEconometricModels.jl src/plotting/regression/io.jl source
[^src-tables-v2]: MacroEconometricModels.jl src/reporting/tables_v2.jl source
[^manual-leontief]: Leontief Demand-Driven Analysis manual page
[^manual-ghosh]: Supply-Side Price Pass-Through manual page
[^manual-linkages]: Sectoral Linkage Analysis manual page
[^manual-ras]: Biproportional Matrix Balancing manual page
[^manual-sda]: Structural Decomposition Analysis manual page
[^manual-eeio]: Environmentally Extended Accounts manual page
