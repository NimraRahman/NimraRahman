# Research Questions

This document specifies the working questions for the Evidence-Assured AI Cyber Defence research programme. The questions are an agenda for coordinated investigation; they should not be read as claims that all experiments have already been implemented.

## Central question

How can AI-driven cyber-defence systems preserve reliable, explainable and safe decision-making when the underlying digital evidence may be incomplete, delayed, manipulated or privacy-constrained?

## RQ1 — Observation integrity and evidence reliability

**Question:** How do missing, delayed, reordered or degraded observations affect the reliability of provenance-based threat analysis?

**Possible experiments**
- Establish clean-telemetry baselines with documented data versions and temporal splits.
- Evaluate random, burst, source-specific and event-type-specific loss separately.
- Evaluate delay, clock drift, missing attributes and pagination or retrieval-order effects.
- Distinguish simulated observation faults from naturally occurring data gaps and adversarial suppression.

**Candidate measures:** Average Precision, ROC-AUC, precision/recall at fixed operating points, calibration, and performance degradation relative to the clean baseline.

**Existing foundation:** NEXUS; PRECOMMIT-TWIN offers a separate sensor-integrity setting.

## RQ2 — Budget-aware evidence acquisition

**Question:** Which evidence-acquisition policies preserve investigation quality when the investigator has a constrained inspection or communication budget?

**Possible experiments**
- Compare random, activity-based, reliability-aware and combined policies.
- Use matched unique-record budgets as well as clearly distinguished query-count budgets.
- Measure acquisition cost and marginal recovery as the budget increases.
- Examine sensitivity to pagination order and record duplication.

**Candidate measures:** Recall at a fixed unique-record budget, precision, normalized recovery AUC, unique records inspected, queries issued, bytes transferred and runtime.

**Existing foundation:** NEXUS.

## RQ3 — Attribution reliability and uncertainty-aware abstention

**Question:** How should attribution confidence and evidence quality influence whether a system reports a threat candidate, requests more evidence or abstains?

**Possible experiments**
- Compare aggregate and graph-context attribution under the same split and label definition.
- Evaluate predictive calibration and selective prediction.
- Plot risk–coverage curves and compare abstention policies.
- Evaluate whether evidence acquisition changes confidence in a way that is calibrated against held-out labels.

**Candidate measures:** Average Precision, ROC-AUC, Precision@K, Recall@K, Brier score, expected calibration error, risk–coverage area and analyst-review rate.

**Existing foundation:** MIRAGE and NEXUS. QUEST provides cross-domain experience with uncertainty-triggered human review, not a cyber-attribution result.

## RQ4 — Safe response under uncertain or incomplete evidence

**Question:** How should defensive intervention policies balance malicious-activity capture against benign false actions and human-review workload?

**Possible experiments**
- Compare no-action, heuristic, uncertainty-gated and human-authorised policies.
- Separate offline graph counterfactuals from actual intervention experiments.
- Evaluate abstention, additional evidence requests and intervention thresholds.
- Include benign workload and false-termination scenarios.

**Candidate measures:** malicious capture, benign false-action rate, abstention rate, intervention latency, review workload and utility under explicitly stated cost assumptions.

**Existing foundation:** MIRAGE's intervention-safety experiments and synthetic PPO simulator. The PPO environment is not a real operating-system defence.

## Cross-cutting requirements

Before combining results across NEXUS and MIRAGE, harmonise:
- Dataset revisions and source provenance.
- Event, node and campaign definitions.
- Ground-truth semantics and label availability.
- Temporal and entity-level split rules.
- Feature availability at decision time.
- Baseline models and threshold-selection procedures.
- Budget definitions and duplicated-record handling.

Do not combine numerical results across different datasets, tasks or validation protocols into a single performance claim.

## Expected research outputs

A coordinated study should produce a threat-model document, pre-specified evaluation protocol, reproducible scripts, machine-readable results, uncertainty and safety analyses, and a limitations statement. Any claims of generalisation must be supported by genuinely held-out campaigns, hosts or datasets appropriate to the claim.
