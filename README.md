# OMNIS

**OMNIS** is an open research programme exploring a universal computational foundation for reconstructing, explaining, experimentally probing, and verifying bounded complex systems. Its first validation domain is scientific discovery.

> Research status: programme initialized; novelty is unestablished. No breakthrough or capability is claimed at this stage.

## Research north star

Develop a domain-general substrate in which observations, evidence, assumptions, uncertainty, system state, causal hypotheses, executable models, interventions, predictions, and verification records can be represented and related without collapsing their distinct semantics.

The long-term ambition is a general-purpose computational instrument for building and testing models of complex systems. The near-term strategy is staged, falsifiable research using scientific benchmark problems.

## Principles

1. Evidence before assertion. Separate observations, derived values, hypotheses, model outputs, and verified claims.
2. Explicit uncertainty. Preserve uncertainty, missingness, assumptions, provenance, conflicts, and validity scope.
3. Causal discipline. Never equate correlation, temporal order, or predictive utility with causation.
4. Executable models, bounded claims. Simulations are conditional on assumptions and validated domains.
5. Reproducibility. Every experiment records code, data, parameters, environment, seeds, outputs, and artifact hashes.
6. Novelty discipline. Combining existing components is not itself a research contribution.
7. Open science. Publish methods, negative results, benchmarks, and reproducibility materials where licensing permits.
8. Research independence. OMNIS is independent of UNSEEK AGI research.

## Initial research tracks

- FOUNDATION: formal representation and interoperability across evidence, state, models, interventions, and verification.
- DISCOVERY: scientific system identification, mathematical model discovery, and experiment selection.
- CAUSAL: causal structure, interventions, identifiability, and counterfactual semantics.
- RECONSTRUCTION: behavioural reconstruction of partially observed computational systems.
- TEMPORAL: event histories, state reconstruction, deterministic replay, and branched execution.
- VERIFICATION: provenance, integrity, model checking, predictive validation, and claim status.
- BENCHMARKS: domain-general and domain-specific evaluation protocols.

These are research tracks, not committed software modules. Their boundaries may change as evidence develops.

## First milestone

Complete a prior-art and theory map; define a narrow scientific benchmark suite; formulate competing hypotheses and falsification criteria; only then freeze an initial architecture and implement a minimal vertical slice.

## Repository map

- docs/research/ — charter, hypotheses, literature and prior-art registers.
- docs/architecture/ — evolving conceptual and technical architecture.
- docs/ledgers/ — append-only decision, experiment, and claim ledgers.
- benchmarks/ — benchmark specifications and later datasets/scripts.
- src/ — implementation, created only after the initial research gate.
- papers/ — manuscripts and technical reports.

## Current evidence status

The initial literature scan confirms substantial prior work in digital twins, causal inference, symbolic regression, and scientific machine learning. It does not establish whether OMNIS's proposed shared formal substrate is novel. That question remains open and is the first research objective.
