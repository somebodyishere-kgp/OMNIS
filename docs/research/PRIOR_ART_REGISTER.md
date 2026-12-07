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
