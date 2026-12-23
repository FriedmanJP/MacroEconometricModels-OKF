# Bundle history

## 2026-12-23

* **Rebuild (OKF v0.3 & upstream v2.2.0)**: Rebuilt the entire knowledge bundle from scratch against the official [Open Knowledge Format v0.3](https://github.com/open-knowledge-format/open-knowledge-format/blob/dfef2d15/SPEC.md) specification (`okf-generate` skill) and upstream `MacroEconometricModels.jl` `v2.2.0` (commit `5b436053`).
* **Structure**: Replaced the legacy 12-directory v0.2 (`v1.0.1`) layout with an 8-domain, 59-concept hierarchy (`overview.md` plus 58 `type: Feature` concepts across `data/`, `timeseries/`, `multivariate/`, `regression/`, `teststat/`, `structural/`, `io/`, and `infrastructure/`) aligned with upstream's 11-pillar `src/` architecture and 1,620 exported/`public` symbols.
* **OKF v0.3 conformance**: Upgraded root `index.md` metadata (`okf_version: "0.3"`, `title`, `description`, `license: Apache-2.0`), removed frontmatter from `log.md`, switched lifecycle vocabulary to OKF v0.3 (`stable` default), and added per-claim `[^source-id]` provenance footnotes matching `sources[].id`.
* **3-tier swarm verification**: Audited and cross-checked all 59 concepts line-by-line against upstream `src/` and `docs/src/` (`5b436053`) using a 15-worker `Gemini Helium (XHigh)` execution tier, 5 `Gemini Neon (XHigh)` shard verifiers, and a `Gemini Carbon (High)` principal auditor, stamping current `verified` events (`antigravity/gemini-helium-xhigh`, OKF v0.3 `machine-confirmed` trust tier) across all 59 concepts.
* **Tooling & viewer**: Upgraded `scripts/validate_okf.py` and re-vendored `site/vendor/` from `open-knowledge-format` (`dfef2d15`) with OKF v0.3 trust-tier, freshness, provenance, footnote, and domain-filtering support.
