# Hypothesis Register

| ID | Hypothesis | Status | Required test / falsifier |
|---|---|---|---|
| H-001 | A typed, provenance-preserving representation of observations, assumptions, models, interventions, predictions, and verification records can support at least two scientific discovery workflows without changing its core semantics. | OPEN | Falsified if the shared representation requires domain-specific semantic rewrites or loses essential information compared with specialist representations. |
| H-002 | Propagating provenance and uncertainty through transformations and model outputs can improve error localization and claim calibration versus workflows that track provenance/uncertainty externally or incompletely. | OPEN | Falsified if no measurable improvement on preregistered attribution, calibration, or error-localization metrics. |
| H-003 | Selecting experiments to discriminate between competing candidate models can reduce the number/cost of experiments needed to identify the correct model compared with random, standard design, and specialist active-learning baselines. | OPEN | Falsified if OMNIS does not outperform strong baselines under controlled budgets, or gains vanish under noise/misspecification. |
| H-004 | Explicit causal/intervention semantics can prevent invalid counterfactual conclusions that arise when observational associations are treated as causal. | OPEN | Falsified if the semantics do not detect benchmarked invalid inferences or impose unacceptable loss of valid inferences. |
| H-005 | A common event/state-history representation can enable reproducible reconstruction and branching of supported computational experiments across more than one execution environment. | OPEN | Falsified if portability requires incompatible ad hoc semantics or replay is not deterministic within stated bounds. |
| H-006 | The integrated substrate can provide measurable benefits beyond the sum of specialist tools, rather than merely orchestrating them. | OPEN | Falsified if ablations show no interaction benefit and specialist pipelines perform equally well at lower complexity/cost. |

## Important distinction

These hypotheses are not claims of novelty or expected results. They are designed to be falsifiable. They should be revised only through recorded decisions supported by evidence.

## Revised hypothesis notes (2026-12-07)

The initial H-003 wording is intentionally not a novelty claim: active/optimal experiment design and closed-loop equation discovery already exist, including Science-Gym. The relevant future experiment must compare a semantics-preserving integrated substrate against a carefully assembled specialist pipeline, and measure whether the shared representation improves scientific reliability, traceability, calibration, or experiment efficiency. If not, H-006 should be rejected and OMNIS should narrow its scope.


## Critical revision after PCS audit (2026-12-07)

The broad H-001 formulation is heavily overlapped by PCS ESCA/EOL and is not a defensible standalone novelty proposition. Keep it OPEN only as an interoperability hypothesis, not a new epistemic kernel proposal. H-004's generic anti-confusion between association and causation is established causal-inference practice and is not novel by itself. H-005's generic provenance/history/replay scope overlaps PCS and event-sourcing prior art. H-003's generic experiment selection overlaps Science-Gym and Bayesian Model Discovery.

| ID | Revised hypothesis | Status | Required test / falsifier |
|---|---|---|---|
| H-007 | A scientific model-construction/reconstruction substrate can connect heterogeneous observations, candidate dynamical/causal models, executable simulations, interventions and empirical validation while interoperating with existing assurance systems (including PCS) without duplicating their epistemic kernel. | OPEN | Falsified if a composition of existing discovery, simulation, causal and assurance tools achieves equivalent model recovery, semantic preservation, reproducibility and experiment efficiency with lower complexity/cost. |
| H-008 | A cross-tool scientific model representation can preserve model semantics, identifiability assumptions, uncertainty type and experimental context across at least two heterogeneous discovery/simulation workflows. | OPEN | Falsified if existing model formats/adapters preserve these semantics equally well, or if the common representation requires lossy domain-specific rewrites. |

No positive novelty conclusion follows from these revisions. OMNIS may ultimately become an interoperability/benchmark research programme, or the evidence may justify stopping it rather than building a redundant platform.


## Model-discovery prior-art revision (2026-12-07)

BMD's implementation covers more benchmark families than initially recorded, including chemical, neural, force-law and trajectory tasks. SINDy/Ensemble-SINDy add strong dynamical-system baselines. H-007/H-008 therefore need to be tested against a broader model-class matrix, not just Science-Gym and equation discovery. Candidate model classes include state-space, causal structural models, hybrid discrete/continuous systems, latent-state models, networks and PDEs. No claim that these are uncovered by the field is made.


## Identifiability and ambiguity refinement (2026-12-07)

H-007/H-008 are refined as follows; they remain OPEN:
- The workflow must represent sets/equivalence classes of observationally compatible models, not force a unique answer where structure is unidentifiable.
- Structural identifiability, practical identifiability, and predictive adequacy are separate evaluation targets.
- Candidate value lies in a cross-model-class protocol for ambiguity reporting and experiment selection, not a universal equation-discovery claim.
- Agent-based inverse modeling and calibration remain under-reviewed and are not assumed to be a gap.


## Agent-based inverse-modelling review (2026-12-07)

H-007/H-008 remain OPEN; this review does not establish a novel capability. The ABM literature already includes ABC and amortized Bayesian parameter inference, parameter recoverability/SBC, latent-state data assimilation and likelihood-based inference, nonparametric interaction-law inference, and joint network/interaction-kernel reconstruction.

The active uncertainty is now more specific: whether a workflow can discriminate among *different agent-system structures* under partial/aggregate observations, expose structural ambiguity, and select feasible observations/interventions that reduce that ambiguity, while outperforming a composed specialist pipeline.

| ID | Additional hypothesis | Status | Required test / falsifier |
|---|---|---|---|
| H-009 | Under partial or aggregate observations, a reconstruction workflow can identify when distinct ABM rule families or design structures remain observationally compatible, and can return calibrated model sets rather than a falsely unique best-fit structure. | OPEN | Falsified if specialist model-comparison/SBI pipelines provide equivalent model-set coverage and false-unique rates, or if calibration fails under model misspecification and changed observation operators. |
| H-010 | Given observationally compatible ABM structures, selecting feasible additional observations or interventions can reduce structural ambiguity more efficiently than standard model-discrimination and optimal-design baselines. | OPEN | Falsified if gains vanish against strong specialist baselines, depend on privileged ground-truth access, or are offset by compute/experimental cost and feasibility constraints. |

H-009 concerns *structural* uncertainty, not parameter uncertainty within a fixed simulator. H-010 concerns experiment selection for distinguishing structures, not generic active learning. Both are provisional and likely overlap existing model-discrimination and optimal-design research; the next review must audit those fields directly.
