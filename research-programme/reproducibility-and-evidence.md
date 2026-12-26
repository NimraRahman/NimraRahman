# Reproducibility and Evidence Register

This register records the reproducibility evidence currently present across the research portfolio, the limitations visible in existing documentation, and the next checks required before stronger claims are made.

It distinguishes existing artefacts from future validation work. Adding this register does not mean that experiments have been rerun, independently reproduced or upgraded to a stronger validation level.

## Portfolio-wide evidence standard

Each project should make the following inspectable:

1. Research question, task definition, intended use and non-goals.
2. Dataset source, release/version, access date, licence, file manifest/checksum, filtering and label-generation rules.
3. Train/validation/test partitions, grouping unit, chronology, duplicate handling, leakage checks and threshold-selection rules.
4. Threat or failure model, attacker capabilities, trusted components, assumptions and out-of-scope cases.
5. Meaningful baselines with matched data, features, partitions, tuning budgets and operating points.
6. Independent seeds or repetitions at the correct unit; distinguish seeds, folds, corruption episodes and repeated orderings.
7. Confidence intervals and statistical tests appropriate to the sampling/dependence structure, plus calibration and error distributions where relevant.
8. Controlled ablations that isolate individual components.
9. Robustness tests that distinguish observed faults, synthetic faults and adversarial manipulation.
10. Executable source, environment record, configuration, run manifest, logs, result tables and reproduction commands.
11. Failure analysis covering false positives, false negatives, abstentions, harmful actions and platform/domain variation.
12. Limitations stating what the evidence does not establish.

### Reporting rules

- A cross-validation fold is not an independent random-seed repetition.
- Multiple random orderings inside one episode are not independent episodes.
- A fixed seed makes a run repeatable under matching conditions; it does not quantify seed sensitivity.
- Confidence intervals must reflect the correct independent unit. Do not bootstrap rows when the independent unit is a patient, host, campaign, episode or capture session.
- Select thresholds on validation data and preserve test data for final evaluation.
- Do not compare methods unless data splits, labels, features, budget definitions and metric calculations are aligned.
- Do not imply formal cryptographic security from a functional test, or differential privacy from secure aggregation.

## Current portfolio audit

| Project | Evidence already documented | Main gap to close |
|---|---|---|
| **NEXUS** | Scripts and notebooks; dataset populations and temporal splits; endpoint-proxy label semantics; multiple observation-fault families; 25 corruption repetitions per dataset/fault/severity in RQ3A/RQ3B (675 episodes); 20 node orderings averaged within an episode; bootstrap and Holm-adjusted comparisons; exact chronological pagination replay. | Resolve two p-value/confidence-interval discrepancies; distinguish corruption repetitions from independent model seeds; add complete run manifests and historical environment records; verify seed coverage for each model stage; strengthen correlated/adversarial fault and external validation. |
| **MIRAGE** | Methodology, dataset/protocol, results and limitation documents; two cross-campaign directions; aggregate and graph-context Random Forest baselines; safety-policy comparisons; separate requirement files for real-data and PPO tracks. | Clean P1 baseline run once and non-zero random-dropout settings three times per fold; no seed-level confidence intervals documented. Exact source for the recorded PPO v2 run is not recovered. Expand fault models, calibration and external validation. |
| **PRECOMMIT-TWIN** | T1/T2/T3 notebooks; five-fold StratifiedGroupKFold grouped by assessment folder; configuration snapshots; dataset, methodology, results, limitations and reproduction documents; sensor/model comparisons; counterfactual integrity perturbations and virtual-state update experiments. | Assessment-folder grouping is not verified patient-level separation; folds are not repeated-seed stability. Config snapshots may not parameterise every notebook cell; historical environment is not fully locked; standalone package/tests absent. Add independent seeds, patient-level grouping if a verified crosswalk becomes available, and stronger temporal/adversarial sensor tests. |
| **FEMAIR** | Two experiment implementations and output directories; Experiment A and B configuration descriptions; seed 42 in both; centralized and federated comparisons; FedAvg versus secure-aggregation output comparisons; arithmetic verification logs; SHAP and incident-report outputs. | Synthetic data and simulated clients; A/B change several factors simultaneously; only one seed documented. Add independent seeds, data-generation/split manifests, IID and non-IID client tests, dropout/collusion/malicious-client tests, overhead measurement and explicit privacy assumptions. |
| **QUEST** | Source files, requirements, Dockerfile and application components; MC Dropout configuration (20 passes, dropout 0.3); three-turn example; threshold logic; README flags a variance-reporting inconsistency. | Three dialogue turns do not establish dataset-level performance. Exact dataset release, preprocessing, label mapping, split and sample-level outputs need a manifest. Verify zero-variance report; evaluate calibration, risk–coverage and errors across independent seeds and held-out data. |
| **Fingerprint presentation-attack detection** | Manuscript-level record of LivDet 2015 data, preprocessing, model branches, validation-calibrated threshold, test metrics and explainability evaluation. | A separate public GitHub repository was not identified in the connected repository inventory. Prepare exact data manifest/splits, environment, seed repeats, matched baselines, ablations, sensor/domain analysis and appropriately clustered confidence intervals. Do not expose restricted fingerprint images. |

## Project-specific audits

- [NEXUS](https://github.com/NimraRahman/NEXUS/blob/main/docs/Reproducibility%20Audit.md)
- [MIRAGE](https://github.com/NimraRahman/MIRAGE/blob/main/docs/reproducibility-audit.md)
- [PRECOMMIT-TWIN](https://github.com/NimraRahman/Precommit/blob/main/Documents/reproducibility-audit.md)
- [FEMAIR](https://github.com/NimraRahman/FEMAIR-Federated-Explainable-Model-for-AI-Incident-Reporting/blob/main/REPRODUCIBILITY.md)
- [QUEST](https://github.com/NimraRahman/QUEST-Quantifying-Uncertainty-in-Emergency-System-Triage-/blob/main/REPRODUCIBILITY.md)
- [Fingerprint PAD and other manuscript-level work](manuscript-reproducibility.md)

Run-manifest templates: [NEXUS](https://github.com/NimraRahman/NEXUS/blob/main/run-manifest.template.yaml) · [MIRAGE](https://github.com/NimraRahman/MIRAGE/blob/main/run-manifest.template.yaml) · [PRECOMMIT-TWIN](https://github.com/NimraRahman/Precommit/blob/main/run-manifest.template.yaml) · [FEMAIR](https://github.com/NimraRahman/FEMAIR-Federated-Explainable-Model-for-AI-Incident-Reporting/blob/main/run-manifest.template.yaml) · [QUEST](https://github.com/NimraRahman/QUEST-Quantifying-Uncertainty-in-Emergency-System-Triage-/blob/main/run-manifest.template.yaml) · [Fingerprint PAD](fingerprint-pad-run-manifest.template.yaml)

## Priority order

### 1. Resolve existing evidence-integrity issues
- NEXUS: audit the two pagination comparisons where Holm-adjusted p-values and supplied bootstrap intervals disagree.
- MIRAGE: retain the PPO v2 source limitation until its generating source is recovered or the result is rerun from a complete script.
- QUEST: check the zero-variance report against the MC Dropout inference implementation.
- PRECOMMIT-TWIN: keep assessment-folder validation separate from patient-level generalisation.

### 2. Add repeatability and uncertainty
Inventory which experiments have independent seeds and which only have a fixed seed or repeated perturbation episodes. Run independent seeds for model-training results where possible. Save per-seed and per-fold results and use confidence intervals based on the correct independent unit.

### 3. Strengthen baselines and ablations
Define a baseline matrix before new experiments. Match partitions, features, training budgets and threshold selection. Separate architecture changes from training-schedule changes. Remove one component at a time for controlled ablations.

### 4. Expand robustness and failure analysis
Test correlated, temporal, replay, reordering and targeted manipulation where relevant. Measure false actions, false acceptance, abstention and evidence-recovery burden, not just detection scores. Preserve failure cases.

### 5. Make reproducible releases
Associate each completed study with a tagged code release or immutable commit containing the exact scripts, configuration, environment record, output tables and run manifest.

## Scope note

This register covers the six research projects featured in the research portfolio. The published EEG imagined-speech systematic review and undergraduate thought-to-text design project are separate academic works, not components of this cyber-defence programme. Their methods artefacts should be retained with their academic records.
