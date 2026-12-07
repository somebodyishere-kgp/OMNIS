# Scientific Model Discovery Comparator Review

Date: 2026-12-07
Status: targeted primary-source and repository documentation audit.
Evidence level: E2 for BMD README/package metadata and Science-Gym README/pyproject; E1 for the cited paper text. No local builds, tests or benchmark executions performed.

## 1. Bayesian Model Discovery (BMD)

Paper: Yuh et al., *Bayesian Model Discovery with Language Models: Closing the Loop between Hypotheses and Experiments*, arXiv:2610.25747, submitted 2026-10-19.
Paper: https://arxiv.org/abs/2610.25747
Repository: https://github.com/JooKyung-Yuh/bayesian-model-discovery
Repository license declared in README: MIT.
Pinned external benchmark dependencies are listed by commit in the repository README. BMD itself requires Python 3.12 and PyMC/SMC numerical inference.

### Mechanism
- LLM proposes candidate model families from a belief packet containing observations, candidate expressions, evidence, parameter summaries and prediction errors.
- A numerical engine fits each candidate using sequential Monte Carlo.
- Candidate families are ranked by Bayesian model evidence; the pool is capped at twelve.
- Predictions are combined using Bayesian model averaging.
- Next experimental conditions are selected using joint expected information gain over model families and their parameters.
- Residual diagnostics and updated beliefs are returned to the LLM for the next proposal round.

### Benchmark coverage declared in repository
- SynthCount: dose-response law for binomial/count outcomes.
- ChemBench: chemical rate law over seven named inputs.
- BoxingGym: ten simulated environments with count, binary, positive, real-valued or trajectory outcomes.
- NeuronBench: simulated neuron ion-channel mechanism from voltage response, six worlds.
- NewtonBench: adapter for counterfactual physical-law benchmark; paper reports nine laws at medium difficulty.
- ForceBench: force law from simulated trajectories, five worlds.

This is materially broader than the four benchmark families initially captured in the OMNIS reconnaissance. It is a strong direct comparator for iterative model discovery, model comparison, uncertainty over candidate models, and active experiment design.

### Important limits to test
- Model search is over a candidate family pool, with a maximum of twelve retained models. Candidate-generation grammar, proposal validation, priors and model-pool truncation can bound the discovered hypothesis space.
- The released README describes functional-form/model-family discovery; it does not establish general recovery of arbitrary causal graphs, latent-variable structures, hybrid discrete-continuous mechanisms, spatial fields, or a complete executable simulator from arbitrary multimodal observations.
- Performance is benchmark-specific; repository README describes research code and warns interfaces/formats can change.
- The reported results are from the paper's selected benchmark settings and baselines. They are not proof of general scientific understanding or universal model discovery.
- The repository has reproducibility controls and a mock proposer, but no independent OMNIS execution or reproduction has been performed.

### OMNIS implication
Generic LLM + Bayesian model fitting + model evidence + model averaging + information-gain experiment selection is already implemented. OMNIS must not claim novelty for this loop. Remaining questions concern representation and recovery of broader system structure, semantic interoperability, model identifiability, causal mechanism validity, and whether a common scientific model substrate adds value over BMD plus existing assurance tools.

## 2. Science-Gym

Paper: Rohr et al., *Science-Gym: a simple testbed for AI-driven scientific discovery*, DOI 10.1007/s10994-025-06914-x.
Paper: https://doi.org/10.1007/s10994-025-06914-x
Repository: https://github.com/Pibborn/Science-gym
Package version observed: 0.3.0.
License: GPL-3.0-only, as declared in pyproject.toml.
Python: >=3.9.

### Capability and scope
Gym-compatible experimental environments for autonomous data collection, experimental design and equation discovery. Seven physics/epidemiology simulations are described: law of lever, projectile motion, inclined plane, Lagrangian points, brachistochrone, SIRV and droplet friction.

### Explicit limitations in paper
- Does not explicitly support discovering new observational tools/variables or a custom experiment DSL.
- Fixed action spaces; no general action discovery or embodied agent actuator discovery.
- Expects and evaluates equations as discovery outputs.
- Complex systems may not admit a single compact equation system.
- In noisy/sparse reward regimes, the simple baseline often fails to collect useful data and discovers poorly generalizing or degenerate equations.
- The authors explicitly leave epistemological and knowledge-representation topics to future work.

### OMNIS implication
Science-Gym is a discovery benchmark, not a universal scientific reconstruction substrate. Its stated limitations provide concrete benchmark dimensions: discovering variables/actions, representing non-equation models, sparse/noisy observation regimes, and generalization beyond task-specific equation outputs. These are opportunities to test, not evidence that OMNIS solves them.

## 3. Emerging candidate differentiation dimensions

The following dimensions should be evaluated across BMD, Science-Gym, Causal-Nest, digital-twin frameworks, PCS and specialist system-identification tools:

1. **Structure class:** equations, state-space models, causal DAG/SCM, hybrid automata, agent-based models, PDEs, networks, latent-state models.
2. **Observation regime:** multimodal, irregular, sparse, missing, censored, noisy, partially observed and nonstationary.
3. **Identification:** parameter identifiability, structural identifiability, observational equivalence, model-set ambiguity and experiment requirements.
4. **Intervention:** action/actuator discovery, controlled interventions, feedback policies, counterfactual prediction and intervention validity.
5. **Model execution:** model-to-simulator compilation, executable semantics, calibration, numerical stability and bounded validity.
6. **Epistemic handoff:** model assumptions, candidate-set coverage, uncertainty semantics, residual diagnostics, and exact evidence artifacts passed to an assurance framework such as PCS.
7. **Cross-domain reuse:** unchanged core semantics, adapter complexity, semantic preservation, reproducibility and performance.

## 4. Current conclusion

BMD and Science-Gym already occupy the central loop of scientific discovery. PCS covers proof-carrying assurance and epistemic obligations. OMNIS's possible research contribution, if any, is more likely in the scientifically faithful reconstruction and execution of complex systems across model classes and observation regimes, with interoperable assurance—not in inventing a generic scientific agent loop.

This is still a research hypothesis. It must be compared against SINDy and its extensions, system identification, causal discovery, digital-twin frameworks, scientific ML, simulators, and multi-modal scientific model discovery before an architecture is chosen.
