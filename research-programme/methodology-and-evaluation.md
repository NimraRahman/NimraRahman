# Methodology and Evaluation Principles

These principles guide future work within the Evidence-Assured AI Cyber Defence programme. They are intended to make claims auditable and avoid combining incomparable experiments.

## 1. Threat model first

For each study, document:
- Protected assets and security objectives.
- Adversary capabilities, access and knowledge.
- Trusted and untrusted components.
- Whether the adversary can manipulate, suppress, delay, replay or reorder observations.
- Collusion assumptions and participant trust where federated learning is involved.
- System boundaries and actions that are outside the threat model.

Do not use a general claim such as "secure against attackers" without specifying the attacker model and supported guarantee.

## 2. Evidence provenance and data integrity

For every dataset and result, record:
- Original source, version, licence and retrieval date.
- Preprocessing and filtering decisions.
- Label provenance, label coverage and the meaning of positive and negative classes.
- Entity and temporal split strategy.
- Potential overlap, leakage and confounding.
- Which fields would realistically be available at the time of a decision.

Separate observed faults from injected or simulated faults. Identify whether each perturbation represents random loss, burst loss, source-specific loss, delay, clock drift, attribute removal, reordering or adversarial manipulation.

## 3. Fair and interpretable comparisons

- Use matched train/validation/test partitions when comparing models or policies.
- Keep threshold selection on validation data; do not tune on test labels.
- Compare against simple and meaningful baselines.
- State class prevalence when reporting Average Precision.
- Report per-platform and per-campaign results when aggregation could conceal heterogeneous behaviour.
- Distinguish query count, unique records inspected, bytes transferred and runtime as different resource budgets.
- Record seeds, configurations, software versions and hardware where they affect reproducibility.

## 4. Reliability, calibration and uncertainty

Where appropriate, report:
- Discrimination: Average Precision and ROC-AUC.
- Operating-point performance: precision, recall, F1 and balanced accuracy.
- Calibration: Brier score, expected calibration error and reliability diagrams.
- Selective prediction: risk–coverage curves, coverage and error among accepted cases.
- Uncertainty behaviour under clean, shifted and corrupted observations.

Uncertainty estimates should be evaluated against observed errors or a clearly defined risk target. A threshold alone does not prove that a system is safe.

## 5. Response safety and human oversight

Evaluate the consequences of both action and inaction:
- Malicious-activity capture.
- Benign false-action and false-termination rates.
- Abstention and escalation rates.
- Additional evidence requests and investigation workload.
- Decision latency and response cost.

State the cost assumptions behind any combined utility score. Keep simulated interventions, offline graph counterfactuals and real deployed interventions clearly separate.

## 6. Privacy and cryptographic claims

For federated-learning experiments, document the aggregation protocol, threat model, collusion assumptions, dropout handling, malicious-client assumptions and communication overhead.

Secure aggregation and differential privacy are not interchangeable. Do not claim differential privacy without an implemented mechanism, a stated privacy definition and valid privacy accounting (including epsilon, delta, sampling and composition assumptions where applicable). Do not imply a formal cryptographic proof from empirical tests alone.

## 7. Statistical interpretation

- Use paired comparisons where the same test episodes, entities or seeds support pairing.
- Report confidence intervals and multiple-comparison procedures where appropriate.
- Investigate inconsistencies between p-values and confidence intervals.
- Preserve negative, mixed and inconclusive results.
- Avoid claims of superiority where improvements are not robust or statistically supported.

## 8. Reproducibility artefacts

Each study should provide, where licensing and data access permit:
- Environment and dependency specifications.
- Configuration files and random seeds.
- Scripts or notebooks for the reported experiments.
- Machine-readable result tables.
- Figure-generation code.
- A reproduction guide and known limitations.
- A version or commit reference associated with the reported result.

Raw datasets, personal information and restricted data should not be committed when licences or privacy obligations prohibit redistribution.
