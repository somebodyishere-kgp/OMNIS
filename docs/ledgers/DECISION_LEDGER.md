# Decision Ledger

| ID | Date | Decision | Rationale | Status |
|---|---|---|---|---|
| D-001 | 2026-12-07 | OMNIS is an independent open-source research programme in somebodyishere-kgp/OMNIS. | Separate identity, repository, hypotheses, benchmarks, and research records from UNSEEK AGI. | Active |
| D-002 | 2026-12-07 | Adopt a hybrid strategy: develop a universal foundation and validate it through scientific discovery first. | Scientific tasks provide measurable ground truth and reproducible experiments while exercising the shared substrate. | Active |
| D-003 | 2026-12-07 | Maximum long-horizon ambition with staged milestones. | Avoid constraining the research vision while requiring measurable intermediate evidence. | Active |
| D-004 | 2026-12-07 | Do not begin substantial implementation before prior-art review, formal problem definition, and benchmark protocol. | Prevent premature architecture lock-in and novelty-by-combination. | Active |
| D-005 | 2026-12-07 | Treat the six conceptual capabilities as research tracks, not predetermined software modules. | Architecture must emerge from formal requirements and evidence. | Active |
| D-006 | 2026-12-07 | No novelty claim is currently established. | Preliminary literature scan shows substantial overlap with existing fields and platforms. | Active |

| D-007 | 2026-12-07 | Treat Science-Gym and Causal-Nest as mandatory prior-art comparators; do not claim closed-loop equation discovery or integrated causal pipelines as novel. | Both are directly overlapping prior art identified in the second literature scan. | Active |

| D-008 | 2026-12-07 | Add a feature-level comparator matrix and make Science-Gym, Causal-Nest, and W3C PROV mandatory baseline systems for the novelty review. | These primary sources demonstrate that closed-loop scientific discovery, integrated causal pipelines, and provenance interchange already exist. | Active |

| D-009 | 2026-12-07 | Do not copy competitor implementation code into OMNIS until its license is explicitly verified and compatibility assessed. | Science-Gym declares GPL-3.0-only; Causal-Nest repository root LICENSE was not found in inspected paths. Prefer independent implementations or clean dependencies with compatible licenses. | Active |


## D-010 — Preserve epistemic distinctions as separate typed concepts

Date: 2026-12-07
Decision: Any future formal model must keep provenance, epistemic status, uncertainty, validity, and verification distinct. A single confidence field or undifferentiated claim status is unacceptable.
Rationale: Established epistemic logic, uncertainty theory, PROV/RO-Crate and workflow lineage address different questions. Collapsing them risks semantic errors and invalid inferences.
Status: Research constraint; no representation selected.

## D-011 — Treat OpenLineage and Workflow Run RO-Crate as interoperability baselines

Date: 2026-12-07
Decision: OMNIS must evaluate mapping to existing lineage standards before proposing new lineage primitives.
Rationale: OpenLineage provides run/job/dataset event and facet semantics; Workflow Run RO-Crate packages execution context and is implemented in multiple workflow systems.
Status: Accepted for research phase.


## D-012 — Do not duplicate the PCS epistemic kernel

Date: 2026-12-07
Decision: OMNIS will not independently implement a generic claim/evidence/assurance lattice, falsifier-carrying claim system, evidence-class non-promotion, claim invalidation or proof-carrying scientific package format without first demonstrating a capability gap that existing PCS and standards cannot satisfy.
Rationale: PCS ESCA/EOL and related research already cover these primitives with formal and executable artifacts. Reimplementation would be duplication, not a contribution.
Status: Accepted research constraint.

## D-013 — Narrow the active novelty search toward scientific model construction and interoperability

Date: 2026-12-07
Decision: Investigate model discovery/reconstruction, executable simulation/intervention, and cross-tool preservation of scientific model semantics while reusing existing assurance systems.
Rationale: PCS explicitly does not itself establish causal identification, continuum accuracy, empirical adequacy or scientific truth; model discovery/reconstruction may be a distinct capability, but Science-Gym, BMD, Causal-Nest and digital-twin systems are strong comparators.
Status: Provisional; subject to falsification.


## D-014 — Never force a unique reconstruction when the observations do not identify one

Date: 2026-12-07
Decision: All OMNIS reconstruction research and benchmarks must distinguish structural identifiability, practical identifiability, predictive adequacy, and observational equivalence. An explicitly ambiguous or set-valued result is valid and may be superior to a false point reconstruction.
Rationale: Mature identifiability literature and partial-observation studies show multiple internal model configurations may produce indistinguishable outputs.
Status: Accepted research constraint.


## D-015 — Separate parameter calibration, latent-state inference, and structural reconstruction

Date: 2026-12-07
Decision: OMNIS experiments must report parameter calibration, latent-state recovery, and structural model inference as separate tasks. A fixed-model parameter posterior is not evidence that the model structure has been identified.
Rationale: Current ABM literature provides direct methods for each of parameter calibration and latent-state estimation, and direct prior art for interaction-law and network reconstruction. Conflating these tasks would overstate what a successful calibration demonstrates.
Status: Accepted research constraint.


## D-016 — Do not build an ABM simulator or generic calibration engine as the OMNIS contribution

Date: 2026-12-07
Decision: Reuse established simulators and inference libraries in the research programme. Any future OMNIS contribution must first demonstrate a measurable capability beyond a composed specialist pipeline, currently focused on calibrated structural ambiguity and discriminating observations/interventions.
Rationale: Mesa, Agents.jl, ABC/pyABC, BayesFlow, data-assimilation/LBI methods, interaction-kernel estimators and joint network/kernel inference are established comparators.
Status: Accepted research constraint.
