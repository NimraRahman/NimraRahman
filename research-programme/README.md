# Evidence-Assured AI Cyber Defence for Intelligent and Connected Systems

**Research programme | Nimra Rahman**

## Overview

My research direction investigates how AI-enabled cyber-defence systems can make reliable, explainable and safe decisions when the evidence supporting those decisions is incomplete, delayed, manipulated or constrained by privacy requirements.

The programme brings together four connected concerns:

1. **Evidence integrity and reliability** — understanding whether telemetry, sensor observations and other digital evidence are complete, timely and trustworthy.
2. **Threat detection, investigation and attribution** — using system activity and provenance context to identify and investigate potentially malicious behaviour.
3. **Decision reliability and explanation** — making model outputs interpretable, evaluating uncertainty and recognising when available evidence is insufficient.
4. **Safe response and human oversight** — deciding when to act, acquire additional evidence, abstain or request human review.

The projects linked here investigate different parts of this problem. They are separate research prototypes and empirical studies, not components of a single integrated platform.

## Central research question

> How can AI-driven cyber-defence systems preserve reliable, explainable and safe decision-making when the underlying digital evidence may be incomplete, delayed, manipulated or privacy-constrained?

## Research structure

| Research area | Main question | Existing research |
|---|---|---|
| Evidence reliability and acquisition | How do missing, delayed or unreliable observations affect the evidence available for investigation, and how should limited acquisition budgets be allocated? | [NEXUS](https://github.com/NimraRahman/NEXUS); [PRECOMMIT-TWIN](https://github.com/NimraRahman/Precommit) as a cross-domain sensor-integrity study |
| Threat attribution and investigation | How can provenance and graph context support the investigation of potentially malicious system activity? | [MIRAGE](https://github.com/NimraRahman/MIRAGE); [NEXUS](https://github.com/NimraRahman/NEXUS) |
| Privacy-aware and explainable learning | How can distributed learning and explanations support security analysis while making privacy assumptions explicit? | [FEMAIR](https://github.com/NimraRahman/FEMAIR-Federated-Explainable-Model-for-AI-Incident-Reporting); fingerprint presentation-attack detection research |
| Uncertainty and safe decision-making | When should an AI-enabled system act, seek more information or defer to a human? | [QUEST](https://github.com/NimraRahman/QUEST-Quantifying-Uncertainty-in-Emergency-System-Triage-); [MIRAGE](https://github.com/NimraRahman/MIRAGE); [PRECOMMIT-TWIN](https://github.com/NimraRahman/Precommit) |

## Flagship research direction

### Budget-constrained, evidence-assured threat attribution under incomplete provenance telemetry

The primary cybersecurity direction is to investigate whether provenance-based threat attribution can remain useful when host telemetry is missing, delayed or otherwise unreliable and when the investigation has a limited evidence-acquisition budget.

This is a proposed follow-on research study that builds on the separate NEXUS and MIRAGE experiments. It is not yet an integrated implementation or a completed unified evaluation.

The planned questions are:

- **RQ1 — Observation faults:** How do different forms of telemetry loss, delay and attribute degradation affect threat-attribution quality?
- **RQ2 — Evidence acquisition:** Which evidence-acquisition policies preserve investigation quality under equal unique-record or communication budgets?
- **RQ3 — Decision reliability:** How should uncertainty and evidence quality affect abstention, additional evidence requests and defensive intervention?
- **RQ4 — Response safety:** What trade-offs emerge between malicious-activity capture, benign false actions and analyst-review workload?

The study will require harmonised dataset versions, label semantics, temporal splits, entity definitions and baselines before results can be compared or combined.

## Project portfolio and evidence boundaries

- **NEXUS:** empirical evaluation of provenance-based analysis under incomplete and unreliable observations, including evidence-acquisition policies and budget semantics. Its current results are platform-dependent and do not establish a strong general-purpose three-platform detector.
- **MIRAGE:** provenance-guided threat-attribution and investigation experiments, plus a separate synthetic PPO cyber-deception simulator. The real-data and synthetic tracks are distinct; the simulator is not a deployed operating-system defence.
- **FEMAIR:** a federated-learning and explainability research prototype using a synthetic security dataset and simulated clients. Its secure-aggregation implementation is simplified and is not a production cryptographic protocol. It does not claim differential privacy.
- **PRECOMMIT-TWIN:** a rehabilitation-oriented wearable-sensor and virtual-score-state prototype. It is useful as cross-domain work on sensor integrity and trust-controlled updates, not as evidence of host-telemetry security performance or a clinically validated digital twin.
- **QUEST:** an uncertainty-aware, human-in-the-loop emergency-dialogue prototype. It contributes experience in uncertainty and escalation workflows, not a validated cyber-defence detector or a clinically validated triage system.
- **Fingerprint presentation-attack detection:** additional biometric-security research involving explainable model evaluation. It is a separate security application, not part of a unified cyber-defence pipeline.

Project-specific datasets, validation protocols, metrics and limitations remain documented in their respective repositories. Results from different tasks are not aggregated into a single score.

## Research principles

I use the following principles to keep the research claims auditable:

- Define the threat model, attacker capabilities, trust assumptions and protected assets.
- Record dataset provenance, label meaning, split strategy and possible leakage paths.
- Separate observed evidence from synthetic, simulated and counterfactual perturbations.
- Compare against meaningful baselines using matched data and evaluation budgets.
- Report class prevalence, calibration, error distributions and operating-point trade-offs where relevant.
- Evaluate both security effectiveness and the cost of false actions, abstentions and additional evidence collection.
- State cryptographic and privacy guarantees only when the implemented protocol and analysis justify them.
- Preserve negative, mixed and inconclusive findings alongside positive results.

## Current status

This page defines the research programme and maps existing work to it. It does not claim that the proposed NEXUS–MIRAGE study has been completed, that all projects share a codebase, or that a single end-to-end evidence-assured defence system is currently available.

For project-specific methods, results and reproduction instructions, use the linked repositories.

## Reproducibility and evidence

The [portfolio reproducibility and evidence register](reproducibility-and-evidence.md) summarises existing artefacts and outstanding validation needs across the projects. The [manuscript reproducibility notes](manuscript-reproducibility.md) cover fingerprint PAD and other academic work without a separately located public repository.

## Repository links

- [NEXUS — Budget-Aware Security Evidence Acquisition](https://github.com/NimraRahman/NEXUS)
- [MIRAGE — Provenance-Guided Threat Attribution and Experimental Cyber Defence](https://github.com/NimraRahman/MIRAGE)
- [FEMAIR — Federated Explainable Model for AI Incident Reporting](https://github.com/NimraRahman/FEMAIR-Federated-Explainable-Model-for-AI-Incident-Reporting)
- [PRECOMMIT-TWIN — Cybersecurity-Aware Rehabilitation Digital-Twin Research](https://github.com/NimraRahman/Precommit)
- [QUEST — Quantifying Uncertainty in Emergency System Triage](https://github.com/NimraRahman/QUEST-Quantifying-Uncertainty-in-Emergency-System-Triage-)
