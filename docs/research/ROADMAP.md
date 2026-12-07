# Research Roadmap

## Phase 0 — Programme setup (completed 2026-12-07)
- [x] Clone target repository and establish independent local workspace.
- [x] Create research charter, hypotheses, preliminary prior-art register, source register, architecture sketch, and ledgers.
- [ ] Commit and push initial programme baseline.

## Phase 1 — Deep prior-art investigation
- [ ] Digital twin and executable system model frameworks.
- [ ] Scientific ML, system identification, inverse problems, model discovery.
- [ ] Causal discovery, causal representation, interventions, counterfactual identification.
- [ ] Active learning and optimal experimental design.
- [ ] Data provenance, lineage, uncertainty propagation, epistemic logic and typed knowledge representations.
- [ ] Event sourcing, deterministic replay, distributed tracing, state reconstruction.
- [ ] Program synthesis, protocol inference, behavioural equivalence, formal methods.
- [ ] Existing integrated platforms and research systems; source-code-level capability matrix.
- [ ] Identify a specific gap not already solved by a combination of existing tools.

## Phase 2 — Formal foundations
- [ ] Define core object model and typed relations.
- [ ] Define provenance and identity semantics.
- [ ] Compare uncertainty formalisms; do not prematurely force one calculus.
- [ ] Define model validity, assumptions, and claim promotion semantics.
- [ ] Define causal graph and intervention semantics.
- [ ] Define state/event history and replay guarantees.
- [ ] Define experiment selection and verification contracts.
- [ ] Prove invariants or document why they are empirical rather than formal.

## Phase 3 — Scientific benchmark programme
- [ ] Choose at least three tasks with known ground truth.
- [ ] Include noisy, sparse, confounded, missing, and shifted regimes.
- [ ] Establish specialist and simple baselines.
- [ ] Pre-register metrics, splits, compute budgets, and falsification rules.
- [ ] Implement reproducible simulators/data loaders.

## Phase 4 — Minimal vertical slice
- [ ] Evidence ingestion and provenance graph.
- [ ] Candidate model registry.
- [ ] Hypothesis-discriminating experiment proposal.
- [ ] Experiment execution adapter.
- [ ] Prediction/result comparison and claim ledger update.
- [ ] Reproduce baseline results.

## Phase 5 — Cross-domain validation
- [ ] Second scientific benchmark family.
- [ ] Measure core reuse, adapter complexity, semantic loss, and performance.
- [ ] Ablate each integrated component.

## Phase 6 — Broader system reconstruction and temporal experiments
- [ ] Add computational-system benchmark.
- [ ] Test behavioural reconstruction and bounded replay.
- [ ] Evaluate causal fault hypotheses under controlled interventions.

## Phase 7 — Open research release
- [ ] Technical report and reproducibility package.
- [ ] Public benchmark suite.
- [ ] Stable API and documentation.
- [ ] Independent replication invitation.


## Agent-based inverse-modelling investigation (2026-12-07)

Active research question: Can a reconstruction workflow distinguish parameter uncertainty from latent-state and structural uncertainty in partially observed agent systems, represent observationally compatible rule families without false uniqueness, and select feasible observations/interventions that reduce structural ambiguity?

Do not implement a new ABM simulator or generic calibration engine. First:
1. Reproduce a BayesFlow parameter-recoverability case.
2. Audit and test Lang et al. ALS/ORALS and Lu et al. interaction-kernel estimators.
3. Compare EnKF/data assimilation and LBI on a latent-state task.
4. Construct a controlled structural-ambiguity benchmark.
5. Compare against model-selection, model-discrimination and optimal-design baselines.

The new question is provisional and may be rejected if specialist composition achieves equivalent performance at lower cost.
