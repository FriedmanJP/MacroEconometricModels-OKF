---
type: Feature
title: "Multi-Regional Input-Output, Global Value Chains, and Official IO Databases"
description: "Region-blocked MRIO trade accounting, vertical specialization, nine-term Koopman-Wang-Wei gross-export decomposition, flow-conserving aggregation, and checksum-verified OECD ICIO, WIOD, EXIOBASE 3, and GLORIA loaders."
resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/mrio.jl
tags: [input-output, mrio, gvc, koopman-wang-wei, wiod, oecd-icio, exiobase, gloria]
generated: { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:00:36Z" }
verified:
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-23T14:20:00Z" }
  - { by: "antigravity/gemini-helium-xhigh", at: "2026-12-31T09:21:58Z" }
sources:
  - id: src-mrio
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/mrio.jl
    title: "MacroEconometricModels.jl src/io/mrio.jl source"
  - id: src-io-parse
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/parse.jl
    title: "MacroEconometricModels.jl src/io/parse.jl source"
  - id: src-io-download
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5581f91e/src/io/download
    title: "MacroEconometricModels.jl src/io/download directory"
  - id: src-tables-v2
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/reporting/tables_v2.jl
    title: "MacroEconometricModels.jl src/reporting/tables_v2.jl source"
  - id: manual-mrio
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/io/mrio_systems.md
    title: "Multi-Regional Input-Output Systems manual page"
  - id: manual-gvc
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/io/gvc_decomposition.md
    title: "Global Value Chain Decomposition manual page"
  - id: manual-io-db
    resource: https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/docs/src/io/official_io_databases.md
    title: "Official Input-Output Databases manual page"
---

Multi-regional input-output (MRIO) accounting extends [classical `IOData` containers](classical-environmental.md) across $G$ countries and $N$ sectors per country ($n = G \cdot N$ industries ordered region-major) with destination-blocked final-demand columns.[^src-mrio][^manual-mrio] `region_indices` and `region_block` address country sub-blocks $Z^{rs}$ directly, `bilateral_trade` separates cross-border intermediate supply-chain deliveries from final-goods shipments, `gross_exports` totals sectoral exports across all foreign partners, and `io_aggregate` collapses regions and/or sector types by summing intermediate flows, final demand, value added, and attached satellite accounts directly—never averaging technical coefficients—so global GDP and environmental mass are conserved identically, handling 1-to-1 region renames (re-tagging both leading `"Region_"` prefixes and trailing `"_Region"` suffixes on blocked layouts) and label-aware collapse when non-blocked layouts contain unassigned final-demand columns (e.g., `ALL_DISC`) or unequal per-region column counts while remapping extension `F_Y` columns through the same mapping.[^src-mrio][^manual-mrio] When `io_footprint(io, name; by=:region)` runs on an MRIO table, it returns a `RegionalFootprintResult` contrasting territorial production emissions against destination consumption footprints.[^src-mrio]

Global value chain (GVC) routines trace value-added origin and absorption through the global Leontief inverse $B = (I - A)^{-1}$.[^manual-gvc] `vertical_specialization` evaluates Hummels-Ishii-Yi and Koopman-Wang-Wei backward GVC participation (`vs`, `vs_share`), domestic export content (`domestic_content`, `dc_share`), and forward GVC participation (`vs1`: domestic value added embodied in trading partners' gross exports) in a `VerticalSpecialization` result.[^src-mrio][^manual-gvc] `export_decomposition` partitions total gross exports exhaustively into the nine closed-form terms $T_1, \dots, T_9$ of Koopman, Wang, and Wei (2014, eq. 36), grouping them into domestic value added absorbed abroad (`dva` $= T_1 + T_2 + T_3$), returned domestic value added (`rdv` $= T_4 + T_5$), foreign value added (`fva` $= T_7 + T_8$), pure cross-border double counting (`pdc` $= T_6 + T_9$), the `vax_ratio`, and sectoral breakdowns (`ExportDecomposition`).[^manual-gvc] Both `VerticalSpecialization` and `ExportDecomposition` implement the `Tables.jl` source interface (`istable`, `columnaccess`, `rowaccess`, `columns`, `rows`, `schema`).[^src-tables-v2]

For external empirical data pipelines beyond the bundled offline `:wiod_mrio` and `:bea_io` [benchmark datasets](../data/datasets-dgp.md), `src/io/download/` and `src/io/parse.jl` decouple archive fetching and SHA-256 verification from table parsing.[^src-io-download][^src-io-parse] `list_io_sources` (`IOSourceTable`) catalogs four credential-free public databases fetched via `download_io` (`download_icio`, `download_wiod`, `download_exiobase3`, `download_gloria`) with injectable `fetch` transports and `io_file_digest` SHA-256 verification against `IO_CHECKSUMS` (empty by default, so unregistered URLs emit a warning and download unverified until populated).[^manual-io-db] `parse_io` dispatches OECD ICIO files (collapsing `CN1`/`CN2` and `MX1`/`MX2` processing-trade splits when `aggregate_cn_mx=true` via `parse_icio`, requiring `ZipFile` for `.zip` archives), WIOD 2013 Excel workbooks (`parse_wiod`, requiring the optional `XLSX` extension), and generic delimited, `.xlsx` (`XLSX` extension; legacy `.xls` is unsupported), or `.zip` tables (`ZipFile` extension with a 1 GB `max_uncompressed` zip-bomb guard); note that `parse_icio` and `parse_wiod` default to `check=false` for raw publisher rounding and pair with `io_balance` when strict accounting closure is needed, while EXIOBASE 3 and GLORIA are downloader-only and parse extracted numeric blocks via `source=:generic`.[^manual-io-db]

# Functions and types

## MRIO, GVC, and source-registry types

| Symbol | Signature / Definition | Role |
|---|---|---|
| [RegionalFootprintResult](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/mrio.jl) | `struct RegionalFootprintResult{T<:AbstractFloat} <: AbstractIOResult` | Multi-regional territorial (`production`) versus destination (`consumption`) satellite stressor account returned by `io_footprint(...; by=:region)`. |
| [VerticalSpecialization](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/mrio.jl) | `struct VerticalSpecialization{T<:AbstractFloat} <: AbstractIOResult` | HIY/KWW GVC participation summary storing `vs`, `vs_share`, `vs1`, `domestic_content`, `dc_share`, `gross_exports`, `region`, and `by_sector`. |
| [ExportDecomposition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/mrio.jl) | `struct ExportDecomposition{T<:AbstractFloat} <: AbstractIOResult` | Koopman-Wang-Wei gross-export decomposition holding `dva`, `rdv`, `fva`, `pdc`, `gross_exports`, `vax_ratio`, `region`, 9-element `terms`, `by_sector` matrix, and `sectors`. |
| [IOSourceTable](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/download/registry.jl) | `struct IOSourceTable` | Printable registry table of built-in credential-free MRIO sources (`:icio`, `:wiod`, `:exiobase3`, `:gloria`) returned by `list_io_sources`. |

## Multi-regional trade, GVC decomposition, download, and parser functions

| Symbol | Signature / Definition | Role |
|---|---|---|
| [region_indices](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/mrio.jl) | `region_indices(io::IOData, region) -> Vector{Int}` | Return the 1-based contiguous industry indices belonging to `region` (by region name or integer index). |
| [region_block](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/mrio.jl) | `region_block(io::IOData, r, s) -> Matrix` | Extract the $N \times N$ intermediate-flow submatrix $Z^{rs}$ from supplying region `r` to using region `s`. |
| [bilateral_trade](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/mrio.jl) | `bilateral_trade(io::IOData, exporter, importer; kind=:total) -> NamedTuple` | Decompose bilateral trade from `exporter` to `importer` into `(intermediate, final, total, by_sector)`. |
| [gross_exports](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/mrio.jl) | `gross_exports(io::IOData, region) -> Vector` | Compute total sectoral gross exports (intermediate plus final shipments to all foreign destinations) for `region`. |
| [io_aggregate](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/mrio.jl) | `io_aggregate(io::IOData; region_map=nothing, sector_map=nothing) -> IOData` | Aggregate regions and/or sector types by exact flow summation across `Z`, `Y`, `va`, `x`, and all attached `IOExtension`s. |
| [vertical_specialization](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/mrio.jl) | `vertical_specialization(io::IOData, region=nothing) -> VerticalSpecialization` | Compute backward (`vs`) and forward (`vs1`) GVC vertical specialization and domestic content shares for `region`. |
| [export_decomposition](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/mrio.jl) | `export_decomposition(io::IOData, region=nothing) -> ExportDecomposition` | Execute the exact nine-term Koopman-Wang-Wei (2014) multilateral gross-export decomposition (`DVA + RDV + FVA + PDC`). |
| [list_io_sources](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/download/registry.jl) | `list_io_sources() -> IOSourceTable` | Return the catalog of registered official MRIO databases, available versions, credential requirements, and source notes. |
| [io_file_digest](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/download/registry.jl) | `io_file_digest(path::AbstractString) -> String` | Compute the 64-character lowercase hexadecimal SHA-256 digest of an archive file on disk. |
| [download_io](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/download/sources.jl) | `download_io(source::Symbol, folder; years=nothing, overwrite=false, version=nothing, kwargs...) -> IOMetadata` | Unified fetch-only downloader dispatching `:icio`, `:wiod`, `:exiobase3`, or `:gloria` with SHA-256 verification. |
| [download_icio](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/download/sources.jl) | `download_icio(folder; version="v2023", years=nothing, overwrite=false, fetch=..., verify=true) -> IOMetadata` | Download OECD Inter-Country Input-Output (`v2016`, `v2018`, `v2021`, `v2023`) archive bundles into `folder`. |
| [download_wiod](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/download/sources.jl) | `download_wiod(folder; years=nothing, overwrite=false, fetch=..., fetch_text=..., verify=true) -> IOMetadata` | Download World Input-Output Database (WIOD) release archives into `folder` and record provenance in `IOMetadata`. |
| [download_exiobase3](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/download/sources.jl) | `download_exiobase3(folder; years=nothing, system=:pxp, overwrite=false, fetch=..., fetch_text=..., verify=true) -> IOMetadata` | Download Zenodo EXIOBASE 3 product-by-product (`:pxp`) or industry-by-industry (`:ixi`) MRIO archives. |
| [download_gloria](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/download/sources.jl) | `download_gloria(folder; years=nothing, overwrite=false, fetch=..., verify=true) -> IOMetadata` | Download Global Resource Input-Output Assessment (GLORIA) release-053 MRIO archives (5 representative years: 1997, 2006, 2007, 2012, 2013) into `folder`. |
| [parse_io](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/parse.jl) | `parse_io(path; source=:generic, year=nothing, kwargs...) -> IOData` | Parse an input-output table via `:icio`, `:wiod`, or extension-dispatched `:generic` (`.csv`, `.tsv`, `.txt`, `.zip`, `.xlsx`). |
| [parse_icio](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/parse.jl) | `parse_icio(path; year=nothing, member="", aggregate_cn_mx=true, check=false, unit="Million USD") -> IOData` | Parse OECD ICIO CSV/ZIP archives (`ZipFile` extension for `.zip`) into region-major `IOData`, optionally unifying `CN*`/`MX*` processing-trade blocks into `CHN`/`MEX`. |
| [parse_wiod](https://github.com/FriedmanJP/MacroEconometricModels.jl/blob/5581f91e/src/io/parse.jl) | `parse_wiod(path; year=nothing, sheet=1, last_interind_code="c35", check=false, names=:isic) -> IOData` | Parse WIOD 2013 Excel worksheets (`XLSX` extension) with `:isic`, `:full`, or `:c_codes` naming and `ROM -> ROU` normalization. |

# Examples

```julia
using MacroEconometricModels

# Global WIOD 2009 MRIO: Koopman-Wang-Wei export decomposition, regional CO2 footprint, and aggregation
mrio = load_example(:wiod_mrio)
ed_chn = export_decomposition(mrio, "CHN")
vs_chn = vertical_specialization(mrio, "CHN")
rfp    = io_footprint(mrio, "CO2"; by=:region)
mrio_4 = io_aggregate(mrio; region_map=Dict("CHN" => "EastAsia", "JPN" => "EastAsia"))

report(ed_chn)
report(vs_chn)
report(rfp)
report(mrio_4)
```

# See also

* [Classical Leontief and Ghosh Models, Linkages, Balancing, SDA, and EEIO](classical-environmental.md) - `IOData`, `io_balance`, `io_footprint`, and `hypothetical_extraction(; region=...)` shared across MRIO systems.
* [Baqaee-Farhi Nonlinear Production Networks and Misallocation](production-networks.md) - sparse nested-CES production network equilibrium and matrix-free `bf_quadratic` scaling to large MRIO tables.
* [Bundled Benchmark Datasets and Synthetic Data Generators](../data/datasets-dgp.md) - offline `:wiod_mrio` and `:bea_io` datasets for zero-network GVC and MRIO replication.
* [Core Type Hierarchy, Error Taxonomy, Serialization, and Reproducibility](../infrastructure/core-runtime.md) - `DataValidationError` checksum/zip-bomb guards and `save_model` persistence for parsed `IOData`.

[^src-mrio]: MacroEconometricModels.jl src/io/mrio.jl source
[^src-io-parse]: MacroEconometricModels.jl src/io/parse.jl source
[^src-io-download]: MacroEconometricModels.jl src/io/download directory
[^src-tables-v2]: MacroEconometricModels.jl src/reporting/tables_v2.jl source
[^manual-mrio]: Multi-Regional Input-Output Systems manual page
[^manual-gvc]: Global Value Chain Decomposition manual page
[^manual-io-db]: Official Input-Output Databases manual page
