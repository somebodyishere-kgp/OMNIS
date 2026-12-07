# Prior-Art Capability Matrix

**Updated:** 2026-12-07  
**Status:** Preliminary, literature-level matrix. “Not established” means not confirmed from the sources reviewed; it does not mean a system lacks the capability.

| System / line of work | Scientific experiment design | Mathematical discovery | Causal discovery / inference | Provenance / epistemic status | Temporal reconstruction / branching | Verification / refutation | Key scope or limitation observed |
|---|---|---|---|---|---|---|---|
| Science-Gym (Cerrato et al., 2026) | Yes; agents collect data and design experiments | Yes; equation discovery | Not core contribution | Paper identifies epistemological and knowledge-representation topics as future work | Not core contribution | Benchmark evaluates discovery tasks | Seven simulator environments; first comparator for closed-loop discovery. |
| Causal-Nest (de Oliveira et al., 2026) | Not a primary contribution | No | Yes; 12 discovery algorithms, effect estimation, refutation | Domain constraints and graph-integrity metrics; not a general evidence ontology | Not core contribution | Yes; graph diagnostics and refutation | Cross-sectional observational tabular data, DAG output; excludes interventional and time-series data in current version. |
| Open-source digital-twin frameworks (Gil et al., 2024 survey) | Varies by framework | Varies | Varies | Metadata/interoperability varies; no universal epistemic semantics established by this survey | Varies | Varies | 14 frameworks surveyed; domain-specificity and composability are major considerations. |
| W3C PROV family | Workflow-dependent | No | No | Yes; interoperable provenance model for entities, activities, agents | Can record temporal activities, not a general replay semantics | Provenance validation, not truth verification | Provenance describes derivation/history; it does not prove the truth of source claims. |
| Scientific workflow provenance literature | Workflow execution dependent | No | No | Yes; data and process lineage | Execution traces can reconstruct workflow dependencies | Reproducibility support | Longstanding field; lineage alone is not OMNIS novelty. |
| Event sourcing + distributed tracing | No | No | Operational causal traces, not general causal discovery | Event and trace metadata | Yes, within instrumented applications; replay has costs and external events can be missed | Audit/debugging support | Existing work combines event logs and traces; arbitrary cross-system replay is not solved. |
| Symbolic regression / scientific ML libraries | Usually supplied data; some active-learning extensions | Yes | Not generally | Varies by library | No general cross-domain execution history | Statistical/model evaluation varies | Strong specialist baselines; OMNIS must not reimplement them without a measured systems-level advantage. |

## Implications for OMNIS

1. Science-Gym already couples experiment design and equation discovery. OMNIS must demonstrate something more than a closed-loop scientific agent.
2. Causal-Nest already provides an integrated causal discovery, estimation, and refutation pipeline. OMNIS must demonstrate more than combining causal libraries.
3. W3C PROV and scientific workflow provenance mean provenance graphs and lineage are established. OMNIS must specify semantics beyond recording origin and transformations.
4. Event sourcing and tracing already support history and debugging in bounded software contexts. OMNIS must not promise arbitrary reversible execution.
5. The most promising gap to investigate is the **formal continuity of epistemic semantics**: preserving the distinction and dependency structure between observation, derivation, assumption, model, causal claim, intervention, counterfactual prediction, and validation across heterogeneous scientific workflows. Science-Gym explicitly notes that epistemological and knowledge-representation topics are outside its current scope; this is a useful lead, not proof of novelty.

## Next required audit

- Inspect Science-Gym implementation, benchmark APIs, agent loop, reward design, and baseline methods.
- Inspect Causal-Nest implementation and compare its graph, metrics, refutation, and assumption handling.
- Audit W3C PROV-O and existing workflow provenance implementations for semantic coverage.
- Compare OMNIS candidate object semantics against PROV, RO-Crate, OpenLineage, MLflow, DVC, and workflow systems before proposing a new schema.
- Find a second scientific discovery benchmark with materially different data/model assumptions.

## Source-code and license audit (2026-12-07)

- **Science-Gym repository:** public GitHub implementation; README describes Gym-like physical-system environments. Package metadata declares version 0.3.0 and GPL-3.0-only, with Gym/Gymnasium, NumPy, pandas, PyTorch, SymPy, PySR, and optional RL/GUI dependencies. Treat it as a benchmark/dependency candidate, not code to copy into OMNIS without an explicit GPL compatibility decision.
- **Causal-Nest repository:** README shows a modular pipeline with dataset handling, discovery models, estimation, prior knowledge, refutation, results, and statistics. Its package metadata constrains Python to >=3.9 and <3.12. A LICENSE file was not found at repository root in the inspected paths; do not reuse or redistribute its code unless licensing is clarified by the authors.
- **W3C PROV:** formal provenance model, ontology, constraints, formal semantics, and interchange documents already exist. OMNIS should investigate whether to extend/map to PROV rather than create a competing provenance vocabulary.

This is a targeted repository-level inspection, not a full code audit or legal opinion.


## Additional semantic and lineage comparators (2026-12-07)

| Comparator | What it already provides | What it does not establish by itself | OMNIS implication |
|---|---|---|---|
| Epistemic logic / dynamic epistemic logic | Formal knowledge/belief operators, possible-world semantics, information updates and belief revision traditions | Empirical measurement provenance, numerical uncertainty propagation, executable scientific workflows | Must compare any claim-state model to established logics; avoid reinventing belief revision |
| Workflow Run RO-Crate | Packaging workflow plans/runs, inputs, outputs, code and execution context; implementation in multiple workflow systems; alignment to PROV | A complete formal theory of scientific claim truth, causal validity or uncertainty | Prefer compatibility/mapping; test where package semantics stop |
| OpenLineage | Run/job/dataset events, extensible facets, explicit lineage edges, field-level lineage | A full scientific epistemology or causal model semantics | Use as a lineage adapter/baseline rather than duplicate generic lineage |
| Bayesian Model Discovery (2026 preprint) | LLM-proposed model families, Bayesian evidence and parameter posteriors, model averaging, residual-guided proposal, joint EIG experiment selection | General provenance/claim lifecycle across heterogeneous scientific tools; guarantees beyond its benchmark setup | Strong comparator for scientific discovery; generic closed-loop discovery is not novel |
| MLflow2PROV (2025) | End-to-end PROV-compliant ML pipeline traces with artifacts and Git activities | General scientific claim/causal/epistemic semantics | Include in workflow provenance implementation audit |

Evidence level varies: the BMD paper was reviewed as full arXiv HTML; OpenLineage official specifications were reviewed; RO-Crate and MLflow2PROV were reviewed from article/index records. Source-level audit remains outstanding.


## Critical comparator: Proof-Carrying Science (PCS)

PCS is now the closest direct comparator for OMNIS's initial formal semantic kernel. Its ESCA v1 provides typed epistemic strata, anti-promotion, compositional assurance, residual obligations and invalidation. Its EOL v1 adds mandatory falsifiers, exact evidence-class matching, defeasible support/refutation and dependency reopening. Additional PCS work covers claim invalidation, epistemic composition, scientific history and rival-model/discriminating-experiment semantics. The repository has Lean reference theory and executable Python receiving paths, with explicit non-claims and authority boundaries.

| OMNIS component | PCS overlap | Required OMNIS response |
|---|---|---|
| Epistemic/assurance kernel | Direct, high | Do not duplicate; investigate reuse/interoperability |
| Provenance and scientific history | High | Map to PROV/RO-Crate/PCS; identify only demonstrated semantic loss |
| Claim composition/invalidation | Direct | Treat PCS as baseline and compare adversarially |
| Falsifiers/defeasible evidence | Direct | No novelty claim for these primitives |
| Causal assurance status | High, but PCS explicitly does not prove causal identification | Investigate scientific causal model construction, not another causal badge |
| Model discovery/system identification | Not established as PCS core production capability in reviewed docs | Audit Science-Gym, BMD, Causal-Nest and specialist tools |
| General executable scientific reconstruction | Unresolved | Define measurable tasks and compare composed systems |

PCS source audit is E2: architecture/docs and selected Python files inspected at pinned commit bc78660b5fac857fce3873eb6cda0445d1903da1. No independent local build/test or full code audit has been run.

## IETF Scientific Data Record draft

An individual unreviewed Informational Internet-Draft (2026-11-16) already proposes claim/source digest/evidence tier/falsifier/typed checks/PROV provenance/append-only history. It is a work-in-progress proposal, not an RFC. Its scope explicitly excludes truth certification and statistical/experimental methods. It further reduces novelty of a generic claim-record format.


## Model-discovery systems and methods

| Comparator | Existing capabilities | Known scope/limits to test | OMNIS implication |
|---|---|---|---|
| Bayesian Model Discovery (BMD, 2026) | LLM candidate families, SMC, Bayesian evidence, max-12 model pool, BMA, joint EIG; six benchmark adapters/families | Candidate grammar/pool truncation, benchmark coverage, model class and identifiability assumptions | Generic discovery loop is not novel; investigate broader model structures and semantic handoff |
| Science-Gym | Autonomous experiment/data collection/equation discovery in seven simulations | Fixed action space; no new observable/action discovery; equation-only outputs; sparse/noisy reward baseline failures | Useful benchmark stress dimensions; GPL-3.0-only |
| SINDy / Ensemble-SINDy / Dysts | Sparse dynamical equation identification, ensemble uncertainty, active learning, chaotic-system benchmarks | Candidate library bias, noise, partial observability, structural identifiability and model class | Required specialist baselines for dynamical-system reconstruction |
| PCS | Proof-carrying scientific artifacts, epistemic assurance, claim composition/invalidation | Does not itself establish causal identification or empirical adequacy | Reuse assurance boundary; do not recreate it |


## Partial observability and model-class comparators

| Area | Established prior art | OMNIS research consequence |
|---|---|---|
| Partially observed dynamics | Sparse interpretable equation discovery from partial observations; structural identifiability mappings for output-equivalent models | Must model equivalence classes and avoid false unique reconstructions |
| Practical identifiability | Statistical/experimental methods for parameter trade-offs and finite/noisy data | Report uncertainty and experimental limits separately from structural identifiability |
| Hybrid systems | Systematic identification of continuous dynamics plus discrete switching patterns | No novelty for combining mode discovery and continuous parameter fitting alone |
| PDEs / spatial fields | PDE-FIND and weak/integral/sparse/noisy extensions | Require PDE-specific specialist baselines and measurement-operator controls |
| Networked systems | Topology-aware and multi-system identification in current surveys | Compare with network reconstruction methods; no generic network-recovery novelty claim |
| Agent-based models | Not fully audited in this pass | Explicitly unresolved; investigate ABM calibration/inverse problems next |

Reference set and limitations are documented in PARTIAL_OBSERVABILITY_AND_IDENTIFIABILITY_REVIEW.md.


## Agent-based inverse modelling comparators (2026-12-07)

| Comparator | Target | Evidence reviewed | OMNIS boundary |
|---|---|---|---|
| De Visscher et al. 2024 ABC review; pyABC; Agents.jl | Fixed-structure parameter calibration | Review and current pyABC documentation | Calibration and likelihood-free inference are established |
| Renzini 2026 / BayesFlow | Amortized joint parameter posterior, recoverability, SBC | Full-text JASSS article; two illustrative ABMs | Strong baseline; conditions on a fixed model design |
| Kolic et al. 2026 | Latent state inference via DA vs LBI | PNAS Nexus abstract/full indexed content and release metadata | Microstate and aggregate performance must be reported separately |
| Olukan et al. 2026 | Heterogeneity and parameter identification | JASSS article metadata and abstract | Heterogeneity is a stressor, not an automatic improvement |
| Lu et al. 2019 | Nonparametric interaction kernels from trajectories | PNAS article abstract/full indexed content | No generic novelty in interaction-law learning |
| Lang et al. 2026 | Joint weighted network and interaction-kernel inference | Paper metadata/abstract; mathematical claims as reported by authors | Direct baseline for topology-plus-rule inference |
| Mesa / Agents.jl / NetLogo | Agent-based simulation | Project documentation | Reuse simulators; do not build a replacement simulator |

### Research boundary

Parameter calibration, latent-state estimation, interaction-law learning and network reconstruction are already represented by strong methods. The remaining hypothesis under examination is *structural model-set discrimination under partial observation plus selection of feasible observations/interventions to resolve ambiguity*. This still overlaps model selection, Bayesian model comparison, optimal experimental design and active learning. No novelty claim is warranted until direct comparison with those fields is complete.
