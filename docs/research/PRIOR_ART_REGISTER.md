# Prior-Art Register

Last updated: 2026-12-07  
Status: Preliminary scan; not exhaustive; no novelty conclusion.

| Area | Established work / evidence | Implication for OMNIS | Open question to investigate |
|---|---|---|---|
| Digital twins | Open-source frameworks and domain-specific twin architectures are surveyed; no single universal reference architecture is established in the reviewed literature. | “A universal digital twin” is not a novel claim. OMNIS must distinguish itself from digital-twin integration and simulation platforms. | Is there a formal computational substrate with explicit epistemic, causal, temporal, and experimental semantics that yields measurable cross-domain capabilities? |
| Causal inference / causal discovery | Mature methods estimate causal structures under assumptions; discovery differs from treatment-effect estimation and requires careful assumptions. | A causal graph module is not novel. | Can evidence/provenance and experiment selection be integrated with explicit identifiability and intervention semantics in a reusable substrate? |
| Symbolic regression | Broad families of methods discover mathematical expressions from data; active research includes robustness, scalability, interpretability, and validation. | Equation discovery alone is not novel. | Can model discovery be coupled to uncertainty-aware experiment design and auditable evidence lineage with improved scientific reliability? |
| Scientific ML / system identification | Physics-informed, data-driven, reduced-order, and hybrid models are established. | A model-building engine is not novel. | Can the substrate preserve semantic contracts across heterogeneous models and update them under new evidence without hiding assumptions? |
| Data provenance / lineage | Provenance, workflow tracking, content hashes, and cryptographic integrity are established concepts. | “Every fact has provenance” is not sufficient novelty. Integrity does not prove truth. | Can provenance semantics propagate through inference, causal claims, model transformations, and counterfactual outputs in a machine-checkable way? |
| Event sourcing / deterministic replay | Event logs, replay, and deterministic execution techniques exist in specific environments. | Generic time-travel or replay claims are not novel. | What portable semantics are possible across heterogeneous scientific workflows and partially observed systems? |
| Program synthesis / reverse engineering | Program analysis, protocol inference, synthesis, and behavioural equivalence are established research areas. | Reconstructing software behaviour is not novel by itself. | Can reconstructed behaviour be represented as evidence-bearing hypotheses and tested through a unified experiment protocol? |
| Formal verification | Model checking, contracts, proof systems, and runtime verification provide strong established foundations. | A generic “verification engine” is not novel. | What verification obligations can be shared between data lineage, scientific models, causal assumptions, and execution histories? |

## Preliminary conclusion

The proposed OMNIS combination overlaps strongly with digital twins, scientific ML, causal modelling, provenance systems, symbolic regression, event-sourced systems, and formal verification. The initial scan does not justify claiming that a unified architecture is new. The strongest potential research gap is not the aggregation of modules, but a precise formal semantics and demonstrated algorithmic benefit arising from shared representations and closed-loop experiment selection across evidence, models, interventions, execution histories, and verification.

This is a working gap statement and must be tested through deeper paper and implementation review.

## Additional high-impact overlap identified in second scan

- **Closed-loop scientific discovery is already benchmarked.** Science-Gym explicitly evaluates data collection, experimental design, and equation discovery together. OMNIS cannot claim that combining experiment selection with symbolic equation discovery is itself new. A potential distinction would need to concern a formally shared evidence/model/intervention/verification substrate, and show benefits beyond this existing benchmark and its methods.
- **Integrated causal workflows already exist.** Causal-Nest is reported to combine causal discovery, effect estimation, refutation, parallelism, and time-series support. A generic end-to-end causal pipeline is not a defensible novelty claim.
- **Scientific provenance is mature.** Workflow provenance and lineage have decades of research. The open question is not whether provenance can be recorded, but whether semantics can be propagated and checked across claims, model assumptions, causal interventions, execution branches, and verification outcomes in a way that materially improves scientific inference.
- **Event sourcing plus tracing is established.** Existing research combines event logs and distributed tracing; event replay is costly and may still omit untracked external events. OMNIS must state exactly what additional execution semantics it can guarantee.

### Revised novelty posture

The most plausible research opportunity is a **cross-domain semantics and verification problem**, not a feature-integration problem: can one formal kernel preserve the meaning and lineage of evidence as it is transformed into models, causal hypotheses, interventions, counterfactual predictions, and experimentally checked claims, while enabling reusable experiment selection across domains? This remains a hypothesis. It must be tested against Science-Gym, Causal-Nest, workflow provenance systems, digital-twin frameworks, and specialist libraries.

### Specific findings from primary-source review

- **Science-Gym (2026)** is a particularly close comparator for the first validation domain. It supplies seven physics/epidemiology simulators and requires agents to perform data collection, experimental design, and equation discovery. Its paper explicitly leaves epistemological and knowledge-representation topics to future work. This creates a concrete question for OMNIS: can a formal evidence/claim/model/intervention semantics layer make scientific discovery more auditable, calibrated, and transferable? It does not establish that no other epistemic or provenance systems address this.
- **Causal-Nest (2026)** is a stronger comparator than a generic causal-library list. It integrates 12 causal-discovery algorithms, effect estimation, refutation, graph-quality metrics, and algorithm execution management. Its paper states current assumptions and limits: observational cross-sectional tabular data, DAG output, and no interventional or time-series data in the current implementation. A possible research gap could concern richer data regimes and explicit semantics for evidence, intervention, uncertainty, and model revision, but these are not yet established as novel.
- **W3C PROV** is a formal provenance family designed for interchange. OMNIS must not equate a provenance graph with an epistemic theory. The research must determine whether the missing contribution is semantic propagation and validation of claims and models, rather than a new provenance vocabulary.
