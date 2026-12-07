# Experiment Protocol

Every experiment must have a unique ID and a ledger row before execution. Record:

- Research question and hypothesis ID.
- Benchmark and dataset version/source/license.
- Train/validation/test split and leakage controls.
- Baselines and ablations.
- Parameters, seeds, compute budget, environment and dependency lockfile.
- Expected outcomes and explicit falsification criteria.
- Metrics, uncertainty intervals, calibration and robustness checks.
- Artifact paths and SHA-256 hashes.
- Results, deviations, limitations and decision.

A successful run is not automatically evidence for a general claim. Replication, held-out testing and domain limits must be recorded separately.
