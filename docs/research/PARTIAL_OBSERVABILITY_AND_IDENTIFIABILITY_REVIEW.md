# Partial Observability, Identifiability and Complex-System Reconstruction

Date: 2026-12-07
Status: targeted literature synthesis; research hypotheses only.
Evidence level: E2 for published surveys/papers and E1 for abstracts/search-indexed summaries where full text was not inspected. No experiment or independent reproduction has been run.

## 1. Central correction: reconstruction is not the same as recovering the true hidden system

When only outputs are observed, multiple internal mechanisms can produce identical or nearly identical observations. A reconstruction system must therefore represent equivalence classes of observationally compatible models, not force a unique hidden explanation when the data do not identify one.

Three questions must be kept separate:
- Structural identifiability: under ideal noise-free observations and a specified model/measurement setup, is a parameter or structure uniquely recoverable in principle?
- Practical identifiability: with finite, noisy, incomplete data, can it be estimated with useful precision?
- Predictive adequacy: does the fitted model predict the observed or held-out outputs? Predictive success does not prove that the internal mechanism is correct.

This distinction is a possible organizing principle for the reconstruction benchmark, not a new concept. Structural and practical identifiability are mature topics. A 2022 review surveys practical-identifiability methods and limitations; a 2026 IEEE Transactions on Cybernetics paper explicitly connects structural identifiability mappings to partially observed dynamical systems and ML generalization.

## 2. System identification is already a broad and active field

Zhang et al. (2026) survey complex-system identification across regularized and Bayesian parameter estimation; filtering and recursive identification; single-system and multi-system identification; sparse ODE/PDE equation discovery; hybrid and topology-aware models; meta-learning across related systems; and LLM-assisted symbolic regression and scientific modeling.

Their review identifies limited/biased data, uncertainty-aware modeling, reproducible benchmarks, interpretability, and integration of identification with experiment design/control as open challenges. This means OMNIS cannot claim a general data-to-model pipeline as novel.

Source: Zhang et al., System identification for complex dynamical systems: a survey, Complex Engineering Systems (2026), DOI 10.20517/ces.2026.12.

## 3. Model-class-specific findings

### 3.1 Partially observed dynamical systems
Lu et al. (2022), Discovering sparse interpretable dynamics from partial observations, directly addresses discovery when not all state variables are measured. This rules out any novelty claim based simply on sparse equation discovery from partial observations.

A 2026 IEEE Transactions on Cybernetics study, Structure Is Information: Structural Identifiability Mappings for Machine Learning With Partially Observed Dynamical Systems, uses equivalence relations between parameter configurations producing identical outputs and reports improved generalization when such mappings are accounted for. The key implication is methodological: a system should expose non-identifiability rather than hiding it behind a point estimate.

### 3.2 Hybrid dynamical systems
Moradvandi et al. (2023) systematically survey hybrid system identification: recovering both continuous dynamics and discrete switching patterns. Hybrid identification is established prior art. OMNIS cannot claim the combination of discrete mode discovery and continuous parameter fitting as novel.

### 3.3 PDEs and spatially distributed systems
PDE-FIND (Rudy et al., 2017) established data-driven PDE discovery through candidate-term libraries and sparse regression. Weak/integral formulations and subsequent robust variants extend this area. A 2026 preprint studies dynamics-aware interpolation/upsampling before sparse ODE/PDE identification under sparse and noisy sampling. PDE discovery is an established, evolving area; any claimed contribution needs strong baselines and careful sampling/noise conditions.

### 3.4 Practical identifiability
Lam et al. (2022) review practical identifiability and emphasize the role of both experimental design and model structure. An experiment can fail to identify a model not because the optimiser is weak but because the measurement design provides insufficient information.

### 3.5 Networked and multi-system reconstruction
The 2026 system-identification survey covers networked and multi-system identification, topology-aware modeling, and adaptation across related subsystems. This is another established field; OMNIS should compare against specialist topology/network reconstruction methods rather than claim generality.

### 3.6 Agent-based models
No sufficiently complete source-level audit was performed in this pass for agent-based model inference. Keep this class in the research matrix as an unresolved comparator category; do not infer a capability gap from the absence of reviewed sources.

## 4. Implications for OMNIS

A credible reconstruction experiment must make the following explicit before model fitting:
1. The observation operator: what is measured, at what cadence, with what noise/missingness/censoring?
2. Candidate model class and its expressiveness assumptions.
3. Structural identifiability status or a documented reason it cannot yet be determined.
4. Observational equivalence: which model variants cannot be distinguished with the current observations?
5. Practical identifiability under the actual finite/noisy data.
6. Intervention access: which inputs or experimental controls can be changed?
7. Experiment design: which feasible measurement/intervention best separates the remaining candidate models?
8. Validation target: prediction, state reconstruction, parameter recovery, structural recovery, causal effect or intervention response. These are not interchangeable.
9. Out-of-distribution and regime-change tests.
10. An assurance handoff to PCS or another existing system rather than a duplicate assurance kernel.

## 5. Stronger research question (still provisional)

Can a reconstruction workflow reliably determine what is identifiable, what remains observationally ambiguous, and which feasible experiment would reduce that ambiguity across heterogeneous scientific model classes, while producing executable models and preserving assumptions/uncertainty through handoff to existing assurance systems?

This question is not yet novel. Active learning, optimal experiment design, structural identifiability and model discrimination already exist. The possible contribution would have to be a demonstrated cross-model-class capability or measurable improvement over specialist methods and their composition.

## 6. Required benchmark protocol

Use synthetic ground-truth systems first, then selected real datasets:
- Generate known models with known hidden state, parameters, topology, modes and intervention responses.
- Vary observation operators, sample cadence, missingness, noise, confounding, hidden variables and regime shifts independently.
- Include cases where multiple models are observationally equivalent.
- Measure model-set coverage and calibration, false uniqueness, structural and parameter recovery, multi-step predictive error, intervention error, experiment cost, robustness, compute and human intervention.
- Include specialist baselines for each class and a composed baseline (best discovery tool + simulator + causal tool + PCS assurance).
- Score abstention correctly: returning an equivalence class or “not identifiable” should outperform a confidently wrong unique model.
- Pre-register seeds, metrics, baselines and stop criteria.

## 7. Decision gate

Do not build a universal model language yet. First determine whether a shared experiment protocol and ambiguity/identifiability interface can be layered over existing model-class-specific representations without erasing their semantics. If this layer adds no measurable benefit over adapters and specialist tools, stop the universal substrate direction.

## 8. Sources

- Zhang et al. (2026), System identification for complex dynamical systems: a survey, https://doi.org/10.20517/ces.2026.12
- Lam, Docherty & Murray (2022), Practical identifiability of parametrised models: a review of benefits and limitations of various approaches, https://doi.org/10.1016/j.matcom.2022.03.020
- Moradvandi et al. (2023), Models and methods for hybrid system identification: a systematic survey, https://doi.org/10.1016/j.ifacol.2023.10.1553
- Lu, Ariño Bernad & Soljačić (2022), Discovering sparse interpretable dynamics from partial observations, https://doi.org/10.1038/s42005-022-00987-z
- Structure Is Information (2026), https://doi.org/10.1109/TCYB.2026.3694145
- Rudy et al. (2017), Data-driven discovery of partial differential equations, https://doi.org/10.1126/sciadv.1602614
- Thanasutives & Kawahara (2026 preprint), Dynamics-aware identification of governing equations from sparse and noisy data, https://arxiv.org/abs/2607.29036
- North, Wikle & Schliep (2023), A Review of Data-Driven Discovery for Dynamic Systems, https://doi.org/10.1111/insr.12554
