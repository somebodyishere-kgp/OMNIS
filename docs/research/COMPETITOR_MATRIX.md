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
