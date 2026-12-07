# OMNIS Research Charter

Version: 0.1-draft  
Date: 2026-12-07  
Status: Foundational research programme; not yet a validated architecture.

## 1. Mission

Investigate and, if feasible, develop an open computational substrate that can construct, maintain, interrogate, revise, and experimentally validate executable models of bounded complex systems. The substrate should preserve the epistemic status and provenance of information while supporting system reconstruction, causal analysis, temporal state reconstruction, mathematical model discovery, counterfactual experimentation, and independent verification.

OMNIS is not defined as a chatbot, an LLM agent, a dashboard, a conventional digital-twin platform, or an AGI project. Language models may later be optional interfaces or proposal generators, but correctness must be grounded in explicit data structures, algorithms, formal semantics, executable models, and empirical validation.

## 2. North-star research question

Can a shared formal computational representation of observations, evidence, uncertainty, assumptions, system states, transitions, causal hypotheses, executable models, interventions, predictions, and verification records support reliable scientific reconstruction and experimentation across multiple bounded domains?

This is a question, not an established result.

## 3. Working conjecture

A typed, provenance-preserving, uncertainty-aware event-and-model substrate—with explicit semantics for observation, inference, intervention, simulation, and validation—may reduce the fragmentation between current tools for scientific discovery and complex-system analysis. Its value must be demonstrated against strong, domain-specific baselines. A common schema alone is insufficient; the proposed substrate must enable measurable capabilities that separate tools cannot achieve as reliably or efficiently.

## 4. Research objectives

O1. Define a minimal formal ontology and semantics for evidence-bearing computational objects.

O2. Preserve provenance, transformations, uncertainty, assumptions, conflicts, and validity conditions through computational workflows.

O3. Reconstruct system structure and behaviour from incomplete observations, with explicit uncertainty and behavioural tests.

O4. Represent causal hypotheses and interventions without conflating association with causation; encode identifiability assumptions.

O5. Reconstruct system histories and support controlled branching/replay where the execution environment permits it.

O6. Discover candidate mathematical models and governing relationships, with complexity control and out-of-sample validation.

O7. Select informative experiments that discriminate between competing hypotheses.

O8. Independently verify predictions, preserve negative results, and quantify calibration, robustness, and reproducibility.

O9. Demonstrate cross-domain reuse: the same foundational representation should support at least two materially different benchmark families without domain-specific redesign of its core semantics.

## 5. Scope boundaries

Initial validation domain: computational scientific discovery using public, reproducible datasets and simulators.

Later candidate domains: software-system reconstruction, distributed systems diagnosis, and selected physical or engineering systems that can be studied through accessible datasets or simulations.

Out of scope for initial milestones: claims of universal intelligence; unrestricted real-world causal inference; autonomous physical control; guaranteed recovery of unknowable hidden states; exact simulation of arbitrary systems; replacement of domain scientists; and unsupported claims of novelty.

## 6. Research standards

- Distinguish measured observations, transformed observations, assumptions, hypotheses, model predictions, and verified findings.
- Every causal claim must state assumptions, observational/interventional regime, and identifiability limits.
- Every model must state its domain of validity and known failure modes.
- Counterfactuals must identify the structural model and intervention semantics that license them.
- Benchmark splits must prevent leakage; use held-out regimes, noise, missingness, and distribution shifts where relevant.
- Compare against simple baselines, strong specialist tools, and ablations.
- Report failures and negative results.
- Reproducibility requires pinned data versions, software versions, seeds, parameters, and artifact hashes where possible.
- No claim is promoted to verified solely because an LLM generated it or because a benchmark was used during development.

## 7. Evidence labels

UNASSESSED — not yet investigated.  
SUPPORTED — evidence supports the claim under stated conditions; independent replication may be absent.  
REPLICATED — independently reproduced under a documented protocol.  
CONDITIONAL — valid only under explicit assumptions or a restricted domain.  
CONTRADICTED — evidence conflicts with the claim.  
REFUTED — a specified falsification criterion was met.  
OPEN — evidence is insufficient or mixed.

These labels apply to individual claims, not whole projects.

## 8. Initial research gates

### Gate 0 — Repository and research hygiene

Establish versioned charter, source register, prior-art matrix, hypotheses, decision ledger, experiment ledger, and reproducibility rules.

### Gate 1 — Prior-art and theoretical review

Map digital twins, system identification, causal discovery, symbolic regression, probabilistic programming, provenance/data lineage, event sourcing, deterministic replay, program synthesis, formal methods, and active experimental design. Identify existing systems that already integrate multiple capabilities.

Exit condition: a written novelty-gap analysis with citations and explicit overlap statements. No novelty claim before this gate.

### Gate 2 — Formal problem definition

Define object types, semantics, invariants, update rules, uncertainty representation, causal/intervention semantics, execution history, and verification obligations. Identify what must be shared and what must remain domain-specific.

Exit condition: a coherent formal specification and counterexamples to naive unification.

### Gate 3 — Benchmark design

Select small, controlled scientific discovery tasks with known ground truth, hidden parameters, noisy/incomplete observations, and reproducible simulators or datasets. Define metrics and baselines before implementation.

Exit condition: preregistered benchmark protocol and data provenance.

### Gate 4 — Minimal vertical slice

Implement the smallest end-to-end path: ingest evidence -> construct candidate model -> record assumptions/uncertainty -> propose discriminating experiment -> predict -> execute on simulator/data -> score -> update claim ledger.

Exit condition: reproducible results and comparison to baselines.

### Gate 5 — Cross-domain generalization

Apply the same core substrate to a second benchmark family with minimal core changes.

Exit condition: measurable reuse and no silent loss of semantics.

## 9. Success criteria

Success is not measured by repository size, feature count, or demonstrations alone. It requires:

- Clear improvement over relevant baselines on predefined metrics, or a rigorously demonstrated capability not supported by those baselines.
- Calibration and uncertainty quality, not only point accuracy.
- Robustness under missingness, noise, confounding, and distribution shift.
- Correct handling of provenance and semantic distinctions.
- Reproducible experiments and independent verification.
- Demonstrated transfer of the same formal core across distinct domains.

## 10. Governance

All major scope, architecture, benchmark, and claim-promotion decisions enter docs/ledgers/DECISION_LEDGER.md. All experiments enter docs/ledgers/EXPERIMENT_LEDGER.csv before execution. Sources enter docs/research/SOURCE_REGISTER.md. Changes to the charter require a decision-ledger entry.

## 11. Independence

OMNIS has a separate repository, research identity, hypotheses, benchmarks, and ledgers. It is not a subproject of UNSEEK and does not inherit AGI claims or milestones.
