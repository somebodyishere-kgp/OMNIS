# Initial Architecture: Research Sketch

Status: Conceptual only. Not an implementation specification.

## Core design tension

The architecture must unify enough semantics to support cross-domain reasoning while preserving distinctions that cannot safely be collapsed. In particular, observation != inference != hypothesis != model output != intervention result != verified claim.

## Candidate foundational objects

- Entity: a system, component, variable, dataset, instrument, actor, or modelled object.
- Observation: a measured or directly recorded event/value, with source, time, units, uncertainty, and acquisition context.
- Artifact: a dataset, code object, binary, document, configuration, or output with content identity and provenance.
- Transformation: a versioned operation mapping input artifacts/observations to outputs.
- Claim: a proposition with scope, status, supporting/contradicting evidence, assumptions, and validity conditions.
- Assumption: an explicit condition required by an inference or model.
- Model: a formal, statistical, mechanistic, or executable representation with parameters and validity domain.
- State: a model-relative description of a system at a specified time or event position.
- Transition: a state change with triggering event, mechanism, and evidence.
- CausalHypothesis: a proposed causal relation/structure with assumptions and identifiability notes.
- Intervention: a precisely defined modification under a stated intervention semantics.
- Prediction: a model-derived expectation with uncertainty and conditions.
- Experiment: a protocol that distinguishes hypotheses or evaluates a model.
- Result: an observed experiment outcome linked to protocol, data, and environment.
- Verification: an evaluation record against an explicit criterion.

## Candidate core services

1. Evidence/provenance graph and content-addressed artifact registry.
2. Typed schema and semantic validation.
3. Uncertainty and assumption propagation interfaces.
4. Model registry and executable adapter protocol.
5. Event/state history and replay adapter protocol.
6. Causal model and intervention interface.
7. Experiment design, execution, and scoring protocol.
8. Claim ledger and verification engine.

## Non-goals for the first architecture

- One universal solver for every scientific domain.
- One universal uncertainty calculus before use cases are formalized.
- One universal causal discovery algorithm.
- Transparent replay of arbitrary external side effects.
- Automatic truth certification from cryptographic integrity.
- A monolithic model that silently mixes incompatible semantics.

## Architectural principle

Prefer a small semantic kernel plus explicit domain adapters over a giant universal ontology. The kernel should define identity, provenance, typed relations, claim status, uncertainty references, model validity, intervention records, experiment lineage, and verification. Domain adapters may provide specialized mathematics and simulators while preserving the kernel's contracts.
