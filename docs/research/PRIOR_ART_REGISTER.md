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


## Additional findings — epistemic semantics and provenance interoperability (2026-12-07)

- **Epistemic logic** has a mature formal tradition for knowledge, belief, possible-world semantics and dynamic information change. OMNIS must not claim novelty for representing knowledge/belief states at a high level. The harder question is connecting these logics to empirical artifacts, measurement uncertainty, model validity and reproducible computation. Source: Stanford Encyclopedia of Philosophy, https://plato.stanford.edu/entries/logic-epistemic/ (E1 introductory synthesis).
- **Uncertainty theory** is not reducible to a single confidence scalar. Cuzzolin's 2025 critical survey reviews multiple mathematical approaches and epistemic uncertainty modeling. This makes semantic type distinctions a core design requirement, not a cosmetic schema choice. DOI: 10.1016/j.inffus.2024.102609 (E0/E1; publisher page abstract/metadata reviewed).
- **Workflow Run RO-Crate** is implemented by multiple workflow management systems and is aligned with W3C PROV. It packages inputs, outputs, code and execution context; it weakens any claim that OMNIS can uniquely solve cross-workflow provenance packaging. Source: https://pmc.ncbi.nlm.nih.gov/articles/PMC11386446/ (E0/E1; abstract/index record reviewed).
- **MLflow2PROV** proposes end-to-end PROV-compliant traces for ML pipeline artifacts and Git activities, while identifying incomplete traces, coarse granularity and limited query capabilities in prior ML provenance tools. This suggests measurable operational gaps, but not yet a new formal theory. DOI: 10.1016/j.is.2024.102495 (E0/E1; abstract/search record reviewed).
- **Bayesian Model Discovery with Language Models (BMD, 2026 preprint)** integrates LLM hypothesis generation, model-family Bayesian evidence, parameter posteriors, model averaging, residual diagnostics and joint model/parameter expected information gain for experiment selection. It directly overlaps OMNIS's generic scientific-discovery loop. It also explicitly notes model-pool truncation and dependence on candidate model families, providing concrete evaluation questions rather than a novelty claim. https://arxiv.org/abs/2610.25747 (E1; full arXiv HTML reviewed).
- **Active experimental design for practical identifiability** is an active specialist field; experiment selection to resolve parameter identifiability is already studied. https://pmc.ncbi.nlm.nih.gov/articles/PMC12661452/ (E0/E1; search result record reviewed).

### Updated novelty posture

The hypothesis that OMNIS can contribute a common semantic layer remains unproven. The review now needs to test whether existing formal combinations (epistemic/dynamic logic + PROV/RO-Crate + Bayesian or imprecise uncertainty + causal semantics + verification contracts) already provide the required guarantees. A new ontology alone is unlikely to be sufficient. A contribution would need a formal property and benchmark showing that semantics survive heterogeneous transformations and revision, with fewer silent category errors than strong composed baselines.

- **Dynamic epistemic logic** formally studies information-changing actions and model updates, with connections to belief revision and nonmonotonic reasoning. This is relevant prior art for changing epistemic states; scientific artifact semantics remain a separate integration question. https://plato.stanford.edu/entries/dynamic-epistemic/.
- **OpenLineage** already standardizes run/job/dataset lineage events and extensible facets. Its lineage facet can encode explicit source-to-target edges and field-level lineage. OMNIS must treat it as an existing interoperability substrate, not design a parallel generic job-lineage protocol. https://openlineage.io/docs/spec/facets/; https://openlineage.io/docs/spec/facets/job-facets/lineage/.
- **Correction:** Leo et al. (2024), Workflow Run RO-Crate, canonical DOI is 10.1371/journal.pone.0309210 (PLOS ONE 19(9): e0309210). The earlier draft contained an invalid placeholder DOI; corrected in the source register.


## Critical comparator finding: Proof-Carrying Science (2026-12-07)

A direct source-level documentation and selected implementation audit of Proof-Carrying Science (PCS) materially changes the novelty assessment. PCS already has:
- proof-carrying scientific workflow packages with exact artifacts, assumptions, independently replayable evidence and explicit trust boundaries;
- ESCA v1: a typed assurance lattice spanning integrity, computational, formal, continuum, empirical and causal strata; non-promotion, compositional meet, residual obligations and artifact-driven invalidation;
- EOL v1: falsifier-carrying claims, exact evidence-class matching, receiver-recomputed statuses, support/refutation/open/unsound states and dependency reopening;
- additional work on claim invalidation, epistemic composition, scientific history, and rival-model dialectic/discriminating experiments.

This directly overlaps the original OMNIS proposition of a universal epistemic/assurance kernel. That broad proposition is no longer a defensible novelty claim and should not be implemented independently. PCS itself explicitly states that these research layers do not establish causal identification, continuum accuracy, empirical adequacy or scientific truth. Potential differentiation must therefore be in scientific model construction/reconstruction, model discovery, executable intervention/simulation, or cross-tool interoperability that preserves scientific model semantics while reusing existing assurance systems. These possibilities remain unverified.

Audit evidence: repository README, research guide, Lean kernel status, ESCA specification, EOL specification, assurance-lattice specification, selected Python implementations, and claim-invalidation research at pinned Git commit bc78660b5fac857fce3873eb6cda0445d1903da1. This was not an independent checkout/build/test audit.

A separate 2026-11-16 individual IETF Internet-Draft, draft-watts-scientific-data-record-00, proposes a claim/source digest/evidence tier/falsifier/typed-check/provenance/append-only record. It is explicitly unreviewed and Informational, and excludes truth certification and statistical/experimental methods. Treat as work in progress only.


## Model discovery comparator update (2026-12-07)

BMD's public implementation reveals broader coverage than the initial paper-only reconnaissance: SynthCount, ChemBench, BoxingGym, NeuronBench, NewtonBench adapter and ForceBench. It implements LLM-proposed candidate families, SMC fitting, Bayesian model evidence, a capped candidate pool, model averaging and joint EIG experiment design. Therefore the generic discovery loop is strongly occupied. Candidate-pool truncation, grammar/prior assumptions, structure-class limits and benchmark-specific validity are concrete audit targets, not novelty assertions.

Science-Gym's paper explicitly identifies limitations around discovering new observables/actions, fixed action spaces, equation-only outputs, and poor baseline behavior under noisy/sparse rewards. These provide useful stress-test dimensions. Its package metadata declares GPL-3.0-only; no code reuse should occur without a separate license compatibility decision.

SINDy/Ensemble-SINDy and Dysts establish a further mature baseline for sparse dynamical-system identification, including chaotic systems, low-data/high-noise robustness and active learning. OMNIS cannot claim generic data-driven dynamical model identification as novel.


## Partial-observation and identifiability review (2026-12-07)

The literature already covers partial-observation equation discovery, structural identifiability mappings, practical identifiability, hybrid continuous/discrete identification, PDE discovery, topology-aware/multi-system identification and sparse/noisy data methods. These are not OMNIS novelty claims. The 2026 system-identification survey is especially broad and should be treated as a required map of the field.

The most important methodological constraint is to avoid false uniqueness: partially observed systems may admit multiple internal models with identical observable outputs. Structural identifiability (ideal uniqueness), practical identifiability (finite/noisy precision) and predictive adequacy must be evaluated separately. A credible reconstruction benchmark must reward calibrated ambiguity/abstention rather than force one model answer.

A provisional OMNIS question is whether a common reconstruction workflow can expose identifiability and observational equivalence, select feasible discriminating experiments, and preserve semantics across heterogeneous model classes while delegating assurance to existing tools. This remains unproven and overlaps active learning, optimal experiment design, model discrimination and identifiability theory.


## Agent-based inverse modelling (2026-12-07)

ABM calibration is mature: ABC/ABC-SMC, simulation-based inference and amortized BayesFlow workflows already estimate parameter posteriors and diagnose recoverability. Latent-state estimation has direct DA-versus-LBI comparisons. Nonparametric interaction-law inference from trajectories dates at least to Lu et al. (2019), and Lang et al. (2026) address joint inference of network topology and interaction kernels with identifiability results. Recent work also directly studies the calibration penalty introduced by heterogeneous agents.

Therefore OMNIS must not claim novelty for ABM parameter calibration, Bayesian uncertainty quantification, latent-state inference, interaction-law learning, or joint topology/kernel estimation in general. The narrower question is whether competing *structural* explanations under partial/aggregate observation can be represented as calibrated compatible model sets, and whether feasible additional observations/interventions can discriminate them better than specialist model-comparison and optimal-design pipelines. This is an open research question only, not an established gap.
