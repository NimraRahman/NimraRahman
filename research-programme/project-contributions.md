# Project Contributions and Scope

This map describes how each existing project relates to the broader Evidence-Assured AI Cyber Defence research direction. The projects remain independent implementations and experiments.

## NEXUS — core evidence-reliability research

**Repository:** https://github.com/NimraRahman/NEXUS

**Role:** Studies how missing, delayed and unreliable host telemetry affects provenance-based analysis and post-alert evidence acquisition across Windows, Linux and FreeBSD DARPA Transparent Computing E3 datasets.

**Evidence currently available:** Observation-fault experiments, event/node/window ranking, fixed node-query and equal unique-record acquisition budgets, and pagination-order sensitivity.

**Boundaries:** Labels include endpoint-touch proxies; platform results are mixed; transfer results are uneven. Current results do not establish a strong general-purpose detector or prove that reliability-aware acquisition is universally superior.

## MIRAGE — core attribution and response-safety research

**Repository:** https://github.com/NimraRahman/MIRAGE

**Role:** Investigates cross-campaign provenance attribution, graph context, resource-mediated investigation, static graph counterfactuals and defensive intervention trade-offs.

**Evidence currently available:** Real-data provenance experiments on THEIA_E3 and a separate synthetic Gymnasium/PPO cyber-deception experiment.

**Boundaries:** The real-data track and synthetic PPO track are distinct. Static graph reachability is not proof of real-world attack prevention. The synthetic PPO experiment is not trained on THEIA_E3 and does not control an operating system.

## FEMAIR — supporting privacy-aware and explainable learning

**Repository:** https://github.com/NimraRahman/FEMAIR-Federated-Explainable-Model-for-AI-Incident-Reporting

**Role:** Explores federated learning, a simplified secure-aggregation implementation using pairwise masking and additive secret-sharing concepts, SHAP explanations and structured incident reporting.

**Evidence currently available:** A synthetic security dataset and simulated federated clients.

**Boundaries:** Results on synthetic data do not establish performance on real compromised-agent datasets. The implementation is a research/teaching prototype, not a production cryptographic protocol. Secure aggregation is not differential privacy; no differential-privacy guarantee should be claimed without an implemented mechanism and valid privacy accounting.

## PRECOMMIT-TWIN — cross-domain sensor-integrity research

**Repository:** https://github.com/NimraRahman/Precommit

**Role:** Investigates multimodal wearable-sensor assessment, controlled sensor manipulation, uncertainty and trust-controlled updates to a rehabilitation-oriented virtual movement-score state.

**Evidence currently available:** Offline experiments using public REHAB wearable-sensor data, grouped assessment-folder validation, counterfactual sensor perturbations and virtual-state update analysis.

**Boundaries:** Results are not verified patient-independent results; the integrity manipulations are controlled counterfactuals. The system is not a complete anatomical or biomechanical digital twin and has not been clinically validated. This project is a cross-domain sensor-integrity study, not a host-telemetry experiment.

## QUEST — cross-domain uncertainty and human-oversight research

**Repository:** https://github.com/NimraRahman/QUEST-Quantifying-Uncertainty-in-Emergency-System-Triage-

**Role:** Explores Monte Carlo Dropout, predictive entropy, uncertainty-aware gating and human-in-the-loop escalation for emergency-dialogue processing.

**Evidence currently available:** An experimental dialogue-processing prototype and configured uncertainty-gating workflow.

**Boundaries:** The prototype is not a clinically validated medical device and does not establish the safety of autonomous triage. Its contribution to this programme is methodological experience with uncertainty and deferral, not cyber-threat detection.

## Fingerprint presentation-attack detection — additional security research

**Role:** Biometric-security research using a residual spatial-frequency model and multiple explainability methods.

**Relationship:** This is an additional security application demonstrating work on presentation-attack detection and model explanations. It remains a separate task and is not presented as part of the provenance-based cyber-defence pipeline.

## Relationship between projects

NEXUS and MIRAGE are the primary foundation for the proposed cybersecurity study. FEMAIR contributes a separate privacy-aware learning direction. PRECOMMIT-TWIN and QUEST provide cross-domain experience with observation integrity, uncertainty and human oversight. Fingerprint PAD remains an adjacent biometric-security contribution.

No project should inherit another project's performance metrics, security guarantees or validation claims.

For the evidence currently available, known gaps and project-specific repeatability requirements, see the [portfolio reproducibility and evidence register](reproducibility-and-evidence.md).
