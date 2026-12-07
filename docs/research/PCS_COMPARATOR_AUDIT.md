# Direct Comparator Audit: Proof-Carrying Science (PCS)

Audit date: 2026-12-07
Repository: https://github.com/Tommaso-R-Marena/proof-carrying-science
Pinned review reference: `bc78660b5fac857fce3873eb6cda0445d1903da1` (source files fetched at this commit)
Evidence level: E2 for repository architecture/docs and selected implementation files; E3 not yet achieved because no independent checkout/build/test execution was performed.

## 1. Why PCS is a critical comparator

PCS is not merely a provenance package. It explicitly targets computational scientific claims, exact artifacts, assumptions, replayable evidence, formal assurance boundaries, scientific history, and epistemic composition. It is the closest comparator encountered so far to OMNIS's proposed shared semantic/assurance kernel.

The repository has 924 commits at the reviewed GitHub snapshot and an Apache-2.0 first-party license. Its README distinguishes mathematical proof, implementation correspondence, scientific assumptions, and independent empirical evidence. It explicitly states that package validity, scientific claim status, reviewer acceptance, and deployment readiness are distinct results.

## 2. Relevant existing capabilities

### 2.1 Production proof-carrying workflow
- Exact canonical package bytes, artifact hashes, signed packages, verification receipts and independently replayable evidence.
- Lean 4.28.0 authority for scoped package/archive assurance.
- Explicitly bounded external trust assumptions: runtime, toolchain, OS, external validators, empirical adequacy, and scientific assumptions.
- Production claims are carefully scoped; the repository explicitly does not claim arbitrary-program correctness, clinical validity, or universal scientific truth.

### 2.2 Epistemic Stratification & Compositional Assurance (ESCA v1)
Source: `docs/PCS_EPISTEMIC_STRATIFICATION_V1.md`; implementation: `pcs/epistemic_kernel_v1.py`; Lean reference theory under `formal/PCSEpistemic/`.

- Ordered strata: integrity < computational < formal < continuum < empirical < causal.
- Assurance judgment `Assures Γ s C E`.
- Non-promotion: evidence must be at least as strong as the claim under the declared order.
- Composition takes a meet and unions residual obligations; composition cannot raise assurance.
- Changed artifacts invalidate citing evidence and reopen dependent claims.
- Continuum, empirical and causal residuals remain open where discrete verification cannot discharge them.
- Explicit non-claims: no continuum PDE accuracy theorem, no empirical dataset validation, no causal identification result, and no production authority change.
- Lean theorems and executable Python checks are documented, with an isolated verification script and adversarial controls.

### 2.3 Epistemic Obligation Lattice (EOL v1)
Source: `docs/PCS_EPISTEMIC_OBLIGATION_LATTICE_V1.md`; implementation: `pcs/epistemic_lattice_v1.py`.

- Claims have dependencies, falsifiers and support conditions.
- Evidence classes are exact-matched; no silent class promotion.
- Receiver recomputes statuses from canonical package bytes rather than trusting producer-declared statuses.
- Statuses include unsound, open, supported and refuted.
- A matching falsifying observation changes support to refutation; dependent claims reopen.
- Cycles, unresolved dependencies and fuel exhaustion are handled fail-closed.
- Explicit limitations: Boolean observation atoms are declared rather than sensed; no statistical estimation, causal identification, or scientific truth is established.

### 2.4 Formal composition, invalidation and dialectic research
The repository contains additional work on:
- typed assurance composition and bridge morphisms;
- claim invalidation and dependency-completeness assumptions;
- rival-model agreement cores, dispute frontiers and distinguishing experiments;
- scientific history and witness protocols;
- formal and empirical authority boundaries.

The epistemic calculus theory explicitly notes that declared graph non-reachability does not establish real-world non-impact unless dependency completeness is assumed. It also treats rival models and distinguishing experiments as first-class concepts.

## 3. Direct overlap with OMNIS

| OMNIS proposal | PCS prior art | Overlap assessment |
|---|---|---|
| Provenance-preserving claim/evidence representation | Proof-carrying packages, exact artifact identity, provenance and history | High |
| Separate evidence, assumptions, validity and verification | ESCA strata and explicit residual obligations | High |
| No silent promotion between evidence classes | ESCA/EOL non-promotion rules and Lean theorems | Direct |
| Claim composition across workflows | ESCA and assurance-lattice composition | Direct |
| Invalidation after changed upstream artifacts | ESCA/EOL and claim-invalidation research | Direct |
| Falsifiers and defeasible empirical support | EOL v1 | Direct |
| Causal status distinct from empirical/formal status | ESCA causal stratum and explicit non-claim of causal identification | High |
| Reproducible scientific history/replay | Production PCS history and scientific authority research | High |
| Rival models and distinguishing experiments | Incubating epistemic calculus dialectic layer | High |
| General scientific model discovery / system identification | Not established as PCS's central production capability in reviewed docs | Unresolved; inspect against Science-Gym, BMD and specialist tools |
| General-purpose simulation/reconstruction substrate across scientific domains | Not established by reviewed PCS materials | Unresolved; requires broader comparator audit |

## 4. The IETF Scientific Data Record draft

A separate individual IETF Internet-Draft, `draft-watts-scientific-data-record-00`, published 2026-11-16, specifies a JSON record binding a claim to an immutable source digest, claim class, evidence tier, mandatory falsifier, typed checks, PROV-O-style provenance, state and record digest.

Important features:
- Claim classes: ESTABLISHED, DERIVED, CONJECTURE, ANOMALY.
- Evidence tiers: T1 empirical, T2 derived, T3 rigorous conjecture, T4 speculative.
- Typed check authority classes: structural, integrity, diagnostic, admissibility, governance, provenance.
- Fail-closed admissibility and append-only correction history.
- Explicitly does not certify truth or define statistical methods/experimental design.

Critical status caveat: this is an individual, unreviewed Informational Internet-Draft, not an RFC or validated standard. Treat as a proposal and work in progress only. It is not evidence of a consensus standard.

## 5. What may remain distinct for OMNIS

PCS materially falsifies the broad novelty proposition that OMNIS needs to invent a general epistemic/assurance kernel for scientific claims. OMNIS must not duplicate ESCA, EOL, PROV packaging, claim invalidation or proof-carrying scientific workflows.

Potentially distinct scope still requiring evidence:
1. A general scientific model-construction and system-reconstruction environment that connects heterogeneous observations to candidate dynamical/causal models, executable simulations, interventions and validation.
2. Cross-tool interoperability that preserves model semantics, identifiability conditions, uncertainty representations, and experimental context while delegating assurance to systems such as PCS.
3. Benchmarks that measure whether a composed discovery-and-assurance workflow can reconstruct correct mechanisms under sparse, noisy, confounded, partially observed and distribution-shifted conditions.
4. A formal bridge between model-discovery artifacts and proof-carrying assurance artifacts, without reimplementing the latter.

These are candidate directions, not novelty claims. Science-Gym, Bayesian Model Discovery, Causal-Nest, digital-twin frameworks and specialist system-identification tools remain mandatory comparators.

## 6. Falsification criteria for OMNIS

Abandon the idea of a new epistemic kernel if:
- PCS or another existing system already provides the required semantics and adapters can preserve them;
- a composition of Science-Gym/BMD/specialist causal or system-identification tools plus PCS achieves equivalent outcomes;
- a proposed common model representation requires domain-specific rewrites that erase interoperability benefits;
- no measurable improvement appears in model recovery, causal validity, experiment efficiency, semantic preservation, reproducibility or researcher effort.

A positive OMNIS contribution must show a measurable scientific capability not supplied by the existing composition, not merely a cleaner API or a broader list of features.

## 7. Audit limitations and next actions

- The source audit reviewed README, research guide, Lean kernel status, formal build instructions, ESCA, EOL, assurance-lattice theory, selected Python implementation files and claim-invalidation research.
- No local clone, Lean build, Python test execution, dependency audit or independent replication was performed.
- The reviewed source snapshot is a GitHub commit reference, not a claim that every current branch/PR is integrated.
- Next: inspect PCS model-discovery/reconstruction boundaries; audit Science-Gym and BMD; map PCS interfaces to scientific model formats; build a failure-mode benchmark proposal; only then decide whether OMNIS has a defensible scope.
