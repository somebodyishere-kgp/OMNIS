# OMNIS Systematic Review Protocol

Date initiated: 2026-12-07
Status: active; protocol is a working plan, not a completed systematic review.

## 1. Review objective

Determine whether a technically and scientifically meaningful gap exists for a software-only, open computational substrate that preserves the semantics, provenance, uncertainty, assumptions, validity conditions, and verification status of scientific claims as they evolve through data processing, model construction, causal reasoning, intervention, prediction, and empirical testing.

The review must be capable of concluding that the proposed gap is already covered, too broad to be useful, or not worth pursuing.

## 2. Research questions

- RQ1: Which established formalisms represent provenance, knowledge, belief, uncertainty, evidence, assumptions, contradictions, and claim validity?
- RQ2: Which software systems operationalize these formalisms, and at what granularity?
- RQ3: Can semantics be preserved when artifacts cross system boundaries (workflow engines, model libraries, causal tools, simulators, notebooks, and experiment platforms)?
- RQ4: How do existing systems represent model revision, conflicting evidence, failed predictions, interventions, counterfactuals, and claim withdrawal?
- RQ5: Which properties are absent in practice, rather than merely absent from a selected schema?
- RQ6: Would a common formal kernel produce measurable benefits over composition of existing standards and specialist tools?

## 3. Search strategy

Search scholarly indexes, publisher pages, standards bodies, project documentation, source repositories, issue trackers, and benchmark papers. Use backward and forward citation chasing from foundational and recent sources.

Search clusters:
1. Epistemic logic, dynamic epistemic logic, belief revision, justification logic, argumentation and defeasible reasoning.
2. Uncertainty: Bayesian probability, imprecise probability, possibility theory, Dempster-Shafer evidence theory, interval analysis, conformal prediction, aleatoric and epistemic uncertainty.
3. Provenance and research objects: W3C PROV, PROV-O, RO-Crate, Workflow Run RO-Crate, OpenLineage, MLflow, DVC, ProvLake, workflow provenance.
4. Scientific discovery: system identification, symbolic regression, Bayesian model comparison, active learning, autonomous experimentation, scientific agents.
5. Causal reasoning: structural causal models, potential outcomes, causal discovery, intervention semantics, counterfactual identification, causal model revision.
6. Formal verification: proof-carrying data, proof-carrying code, model checking, refinement types, contracts, executable specifications, assurance cases.
7. Interoperability: typed knowledge graphs, ontologies, semantic mappings, schema evolution, cross-system identity and lineage.

## 4. Inclusion and exclusion

Include:
- Peer-reviewed papers and technically detailed preprints.
- Standards and specifications with formal semantics or implementation profiles.
- Maintained open-source projects with inspectable source, tests and license.
- Benchmarks that evaluate scientific or epistemic properties.

Exclude or separately label:
- Marketing-only claims.
- Abstract-only sources where implementation details are required.
- Projects without inspectable implementation evidence.
- Papers that merely mention a capability without defining or evaluating it.

## 5. Evidence grading

- E0: search result, abstract, or secondary mention only.
- E1: full paper/specification reviewed.
- E2: implementation documentation and architecture reviewed.
- E3: source code and tests inspected at a pinned revision.
- E4: reproducible execution or independent replication completed.

No capability should be marked implemented solely from a paper abstract. Record version, commit, access date, license evidence, and limitations for software audits.

## 6. Comparator analysis template

For every comparator record:
- Representation primitives and formal semantics.
- Supported epistemic states and transitions.
- Provenance granularity and query model.
- Uncertainty representation and propagation.
- Contradiction and belief-revision behavior.
- Model assumptions and validity scope.
- Intervention and counterfactual support.
- Verification and falsification support.
- Interoperability and export formats.
- Reproducibility, execution trace, and identity model.
- Extensibility, performance, license, maintenance and test coverage.
- Demonstrated use cases versus aspirational roadmap.

## 7. Novelty and falsification gates

Reject the OMNIS novelty hypothesis if a maintained, general-purpose system already demonstrates the same semantic guarantees across at least two heterogeneous scientific workflows, or if a thin adapter layer over existing standards achieves equivalent results without a meaningful loss of correctness, auditability, or usability.

A positive result requires:
1. A precise formal property, not a feature list.
2. A counterexample showing a failure mode in existing approaches.
3. A minimal implementation or formal model that addresses it.
4. An adversarial benchmark and strong baselines.
5. Measured improvement in correctness, calibration, reproducibility, error localization, or researcher effort.
6. Independent replication.

## 8. Current limitations

This review is still targeted reconnaissance. Search coverage is not exhaustive, several sources have only abstract/search-result-level review, and no competitor has yet undergone a complete pinned-commit code-and-test audit. Do not describe this work as a completed PRISMA review.
