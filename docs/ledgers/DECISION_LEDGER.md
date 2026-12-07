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
