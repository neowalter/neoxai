---
schema: 1
repo: jinheliu542-lab/bci-eeg-portfolio
summary:
  en: "Reproducible P300 EEG pipeline on BNCI2014_009: MNE preprocessing, ERP, Xdawn decoding, and session-level validation."
  zh-Hans: "基于 BNCI2014_009 的可复现 P300 EEG 流水线：预处理、ERP、Xdawn 解码与跨 session 验证。"
tasks:
  - p300-erp
  - signal-processing
  - decoding
modalities:
  - eeg
tags:
  - eeg
  - bci
  - p300
  - mne-python
  - moabb
  - scikit-learn
  - xdawn
  - reproducible-research
status: experimental
version: "1.0.0"
stack:
  frameworks:
    - name: Python
      version: "3.12"
    - name: MNE-Python
      version: "1.13.2"
    - name: MOABB
      version: "1.7.2"
    - name: scikit-learn
      version: "1.10.0"
  models:
    - name: Xdawn-2 + Logistic Regression (main decoder)
    - name: Xdawn-2 + LDA
    - name: Xdawn-4 + Logistic Regression
  datasets:
    - name: BNCI2014_009 (P300 speller)
      url: https://lampx.tugraz.at/~bci/database/009-2014
install:
  - label: Clone the repository
    command: git clone https://github.com/jinheliu542-lab/bci-eeg-portfolio.git
  - label: Create environment and install dependencies
    command: cd bci-eeg-portfolio && python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
  - label: Verify the environment and Xdawn shape convention
    command: cd bci-eeg-portfolio && .venv/bin/python scripts/check_env.py
  - label: Run the full pipeline
    command: cd bci-eeg-portfolio && .venv/bin/python scripts/run_all.py
limitations:
  - Offline analysis only; not an online, real-time, or closed-loop BCI.
  - One public dataset (BNCI2014_009) with within-subject evaluation; no cross-subject decoding.
  - No deep learning, no EEG foundation model, and no statistical significance tests.
  - The dataset is CC BY-NC-ND 4.0 and is not redistributed in the repository.
roadmap:
  - item: Add a cross-subject baseline and subject-independent evaluation
    state: planned
  - item: Add nested cross-validation or permutation tests for model comparisons
    state: planned
  - item: Document an online/LSL feasibility path
    state: planned
citation:
  cff: true
contributing:
  guide: https://github.com/jinheliu542-lab/bci-eeg-portfolio/blob/main/README.md
maintainers:
  - github: jinheliu542-lab
    role: maintainer
changelog:
  - version: "1.0.0"
    date: "2026-12-22"
    summary: "Initial public release: preprocessing, ERP, decoding, cross-session validation, ablations, figures, and Xdawn shape check."
seo:
  title: "bci-eeg-portfolio: P300 EEG decoding pipeline"
  description: "Reproducible P300 EEG decoding on BNCI2014_009 with MNE-Python, MOABB, and scikit-learn."
---

## Overview

A reproducible P300 EEG pipeline on **BNCI2014_009** (10 subjects × 3 sessions, 16 EEG channels, 256 Hz). The project loads the public dataset with MOABB, preprocesses it with MNE-Python, computes the P300 ERP, and decodes target vs non-target trials with Xdawn spatial filtering and linear classifiers.

It is an offline, single-dataset teaching and portfolio project. It is not an online BCI and does not claim cross-subject generalization.

## Quick start

```bash
git clone https://github.com/jinheliu542-lab/bci-eeg-portfolio.git
cd bci-eeg-portfolio
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python scripts/check_env.py
.venv/bin/python scripts/run_all.py
```

The environment check also verifies MNE's Xdawn convention on synthetic data. `check_env.py` prints `Environment OK` when the environment and project layout are ready.

## Pipeline

1. **Load**: MOABB downloads BNCI2014_009; 16 EEG channels + 2 stim channels, 256 Hz.
2. **Preprocess**: 50 Hz notch, 0.5–20 Hz zero-phase FIR band-pass, linked-ear reference, 0.2 s baseline, 100 µV peak-to-peak rejection.
3. **Epoch and QC**: −0.2 to 0.8 s around each flash (257 samples); 17,242 of 17,280 trials retained (0.22% rejected).
4. **Decode**: Xdawn-2 (2 components **per class**, 4 total; 1028 features after Vectorizer) → StandardScaler → Logistic Regression (α=100, balanced class weights).
5. **Evaluate**: within-subject 5-fold stratified CV and leave-one-session-out (LOSO) validation, plus ablation experiments.

## Results at a glance

| Metric (10-subject mean ± SD) | Value |
|---|---|
| Balanced accuracy, within-subject 5-fold CV | 0.874 ± 0.045 |
| ROC AUC, within-subject 5-fold CV | 0.943 ± 0.033 |
| Balanced accuracy, LOSO | 0.862 ± 0.061 |
| ROC AUC, LOSO | 0.933 ± 0.050 |
| Pz P300, 300–500 ms, target vs non-target | 1.20 ± 0.90 µV vs −0.24 ± 0.19 µV |

The main model has the highest balanced accuracy among the compared models, but not the highest ROC AUC or plain accuracy. Differences between model variants are small relative to between-subject variability and were not tested for significance.

## Repository contents

- `notebooks/`: five executed notebooks covering loading, preprocessing/QC, decoding, and sensitivity analyses.
- `src/`: reusable preprocessing, feature, pipeline, and evaluation code.
- `scripts/run_all.py`: end-to-end run script.
- `figures/` and `results/`: generated figures and numeric results.
- `README.md`, `NOTES.md`, `docs/LEARNING_GUIDE.md`: English/Chinese documentation and step-by-step explanations.

## Citation and license

Code and documentation are MIT-licensed. The dataset is **CC BY-NC-ND 4.0** and is not redistributed here. Citation metadata is provided in `CITATION.cff`; a GitHub release (`v1.0.0`) is available on the repository.
