# Manuscript and Non-Repository Reproducibility Notes

This document records how reproducibility should be assessed for research outputs that are not currently represented by a separately located public GitHub research repository.

## Fingerprint presentation-attack detection

### Current experiment record

The manuscript describes a residual spatial-frequency fingerprint presentation-attack detection model using LivDet 2015.

The experiment record available for this audit includes:
- 17,914 readable images in the training pool, divided into 14,331 training and 3,583 validation images using an 80:20 stratified split with seed 42.
- An official test set of 10,443 images.
- Recorded sensor partitions: CrossMatch 2,948; Digital Persona 2,500; GreenBit 2,495; Hi-Scan 2,500.
- Grayscale resizing to 160 × 160, CLAHE and moderate geometric augmentation.
- A residual spatial branch, fixed one-level Haar DWT representation, squeeze-and-excitation attention and feature fusion.
- A validation-selected operating threshold constrained by the APCER target.
- Reported test metrics: accuracy 90.29%, ROC-AUC 96.30%, ACER 9.97%, APCER 8.12% and BPCER 11.81%.
- Sensor-specific ACER variation from 6.10% on CrossMatch to 17.57% on Digital Persona.
- Explainability experiments using Grad-CAM, Integrated Gradients, LIME and SHAP on a 100-example subset. Recorded Integrated Gradients positive-evidence deletion/insertion AUC values are 0.0501/0.9198 and stability values are 0.9738/0.9742.

These are recorded manuscript experiment details. This document does not claim independent reproduction or availability of repeated-seed confidence intervals.

### Reproducibility gaps

1. Preserve per-image split manifests and source file hashes, subject to dataset licensing.
2. Seed 42 describes the recorded split; it does not measure model-initialisation or training-seed variability.
3. Provide a full environment lock, hardware/software record and executable end-to-end script.
4. Match baselines on official split, image resolution, training data, augmentation budget and validation-only threshold selection.
5. Ablate the residual spatial branch, Haar subbands, SE attention and fusion mechanism separately.
6. Report per-sensor results and intervals using an appropriate capture/session grouping unit where metadata supports it.
7. Evaluate cross-sensor and, where compatible data/protocols permit, cross-dataset generalisation. These are different claims.
8. Test capture-quality changes and image perturbations without test-set threshold tuning.
9. Evaluate XAI faithfulness/stability across repeated runs, model randomisation checks and representative error categories.

**Run record:** use the [fingerprint PAD run-manifest template](fingerprint-pad-run-manifest.template.yaml) to capture split hashes, model seeds, environment, threshold selection, per-sensor outputs and explainability-subset provenance.

### Next validation sequence

Freeze the official LivDet 2015 protocol and a versioned per-image manifest. Reproduce the recorded seed-42 split and operating point before changing the method. Repeat training with independent model seeds while leaving the official test set untouched. Add matched baselines and one-factor ablations. Report per-sensor metrics with intervals and error analysis. Evaluate cross-sensor transfer and controlled capture/image robustness. Repeat XAI checks on a pre-specified test subset.

**Repository status:** a separate fingerprint PAD repository was not identified in the connected GitHub repository inventory during this update. The plan is recorded here rather than creating or altering an unverified repository.

## EEG imagined-speech systematic review

The published systematic review is a literature-synthesis output rather than a model-training experiment. Its reproducibility should be judged against review methodology.

Retain database names and exact search dates; complete search strings and filters; inclusion/exclusion criteria; deduplication method; screening stages; reviewer count and disagreement resolution where applicable; study-selection flow and exclusion reasons; data-extraction form and evidence table; quality/risk-of-bias appraisal procedure; and a versioned bibliography and analysis scripts.

Do not retrospectively claim a preregistered protocol, independent screeners or a PRISMA-compliant flow unless original records substantiate those statements.

## Undergraduate thought-to-text design project

The EEG imagined-speech hardware/software prototype should have a separate technical record if used as engineering evidence. Retain hardware bill of materials, firmware/model versions, data collection protocol, ethics/consent records where relevant, signal-processing configuration, application build instructions and hardware integration tests. Do not upload identifiable EEG or participant data to a public repository.
