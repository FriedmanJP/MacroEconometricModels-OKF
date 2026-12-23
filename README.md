# MacroEconometricModels-OKF

An [Open Knowledge Format (OKF v0.3)](https://github.com/open-knowledge-format/open-knowledge-format)
knowledge bundle documenting every feature area, estimator, solver, test, and
public API symbol of
[MacroEconometricModels.jl](https://github.com/FriedmanJP/MacroEconometricModels.jl)
(`v2.2.0`, commit `5b436053`).

## Status

Rebuilt from scratch for **OKF v0.3** and **MacroEconometricModels.jl v2.2.0**
using the official Google `okf-generate` skill:

- **59 concepts** (`1` `type: Package` overview + `58` `type: Feature` concepts)
  across **8 domain directories** aligned with upstream's 11-pillar `src/`
  architecture (`1,617` exported symbols + `3` `public` contract bindings +
  `MacroEconometricModels.Presets`).
- **Provenance & trust**: Every concept pins `resource` and `sources` to
  upstream `5b436053` (`v2.2.0`), attributes claims via `[^source-id]`
  footnotes, and is `machine-confirmed` (`verified` by
  `antigravity/gemini-helium-xhigh` after a 3-tier Helium XHigh → Neon XHigh →
  Carbon High line-by-line audit against upstream `src/` and `docs/src/`).

Browse the rendered bundle at
<https://api.friedman.jp/MacroEconometricModels-OKF/> — a self-contained
OKF v0.3 viewer (concept graph, domain/type filters, search, provenance &
trust badges, and detail panels) built with the vendored `reference_agent`
visualizer from
[open-knowledge-format](https://github.com/open-knowledge-format/open-knowledge-format)
(see [site/vendor/ATTRIBUTION.md](site/vendor/ATTRIBUTION.md)).

## Layout

This repository is itself the OKF v0.3 bundle (bundle at repo root):

```text
index.md                  # bundle root index (okf_version: "0.3", title, description, license)
log.md                    # bundle update history (frontmatter-free per OKF v0.3 §9)
overview.md               # type: Package — v2.2.0 overview, extensions, 11-pillar map
data/                     # containers, transforms, preprocessing, cleaning-imputation, datasets-dgp
timeseries/               # filters, x13, spectral, arima, statespace, garch, sv, regime-switching, ardl, midas-cointreg, forecast-evaluation
multivariate/             # var, bvar, vecm, pvar, svar-economic, svar-statistical, svarma, innovation-accounting, local-projections, factors, favar-nowcast, mgarch
regression/               # linear-iv, quantile-penalized-robust, systems, discrete-choice, ldv-count, panel, causal, gmm-smm, nonparametric
teststat/                 # unit-root, cointegration, structural-breaks, panel-tests, diagnostics
structural/               # dsl-compiler, perturbation-abcd, global-occbin, heterogeneous-agents, continuous-time, olg, rational-inattention, estimation, counterfactuals
io/                       # classical-environmental, mrio-databases, production-networks
infrastructure/           # core-runtime, numerical-kernels, reporting, plotting
scripts/validate_okf.py   # OKF v0.3 strict conformance checker (runs in CI)
site/                     # static OKF v0.3 viewer builder + vendored reference_agent viewer
```

## Validate and build locally

```bash
python3 scripts/validate_okf.py --strict
python3 site/build.py
```

## Sources of truth

- OKF v0.3 specification: <https://github.com/open-knowledge-format/open-knowledge-format/blob/dfef2d15/SPEC.md>
- Upstream package: <https://github.com/FriedmanJP/MacroEconometricModels.jl/tree/5b436053> (`v2.2.0`)

## License

Apache License, Version 2.0 — see [LICENSE](LICENSE).
Copyright 2026 Wookyung Chung.
