# ImmuneAI

**Transcriptomic Machine Learning for Cancer Immunotherapy Response Prediction**

---

## Project Description

ImmuneAI is an independent computational research study testing the hypothesis that tumor gene expression can provide predictive information about cancer immunotherapy response beyond established biomarkers.

The project explores biologically informed machine learning, statistical validation, and generalizability across independent clinical datasets.

## Research Question

> Does a tumor's molecular expression profile provide predictive information about immunotherapy response beyond established biomarkers such as PD-L1 and tumor mutational burden (TMB)?

## Research Objectives

- Identify transcriptomic predictors of immunotherapy response.
- Evaluate biologically informed feature representations.
- Compare predictive performance against conventional biomarkers.
- Assess generalizability across independent patient cohorts.
- Evaluate model robustness and potential sources of bias.

## Methods and Approaches

- Publicly available molecular and clinical datasets
- Pathway-informed feature engineering
- Machine learning classification
- Cross-validation and independent cohort validation
- Statistical performance benchmarking
- Research integrity and reproducibility verification

## Project History

ImmuneAI has undergone several experimental iterations, from initial baseline models through Version 8.

The development history will document methodological changes, experiments, findings, limitations, and validation procedures.

## Repository Structure

| Directory | Description |
| :--- | :--- |
| `models/` | Model implementations |
| `notebooks/` | Research Jupyter notebooks |
| `results/` | Experimental results |
| `docs/` | Methodology and research documentation |
| `data/` | Dataset references and access information |

## Research Status

**Current milestone: Version 8 — Frozen Science Fair Research**

The Version 8 science fair research archive has been frozen.

Selected research documentation and figures are publicly available. The complete Version 8 research archive remains preserved separately.

Future experimental development will remain separate from the frozen science fair research archive.

## Selected Research Figures

### Research Framework

![Research Framework](results/figures/Figure_01_Research_Framework.png)

### Cohort Distribution

![Cohort Distribution](results/figures/Figure_03_Final_Cohort_Distribution.png)

### Cross-Validation Design

![Cross-Validation Design](results/figures/Figure_06_Cross_Validation_Design.png)

### Primary Log-Loss Comparison

![Primary Log-Loss Comparison](results/figures/Figure_07_Primary_LogLoss_Comparison.png)

## V8 GRFS Statistical Validation

The frozen V8 GRFS analysis evaluated 234 development-cohort patients using 50 repetitions of five-fold cross-validation, comprising 250 verified fold checkpoints.

Within-patient conditional ablation effects exceeded batch-relative effects in all 234 patients.

- [Integrated statistical validation](results/V8_GRFS/GRFS_FINAL_INTEGRATED_VALIDATION.json)
- [Decomposition summary](results/V8_GRFS/DECOMPOSITION_SUMMARY.json)

These findings describe model sensitivity within the development cohort. They do not establish causality, independent external validation, clinical utility, or superiority over TMB or PD-L1.

## Reproducibility

This project emphasizes transparency in methodology, validation procedures, model development, and research artifact integrity.
## Citation and Archive

The Version 8.0.0 research documentation release is archived on Zenodo.

**DOI:** [10.5281/zenodo.25558844](https://doi.org/10.5281/zenodo.25558844)

**Citation:**

Shah Kashyap, R. (2026). *ImmuneAI: Computational Research on Molecular Predictors of Cancer Immunotherapy Response* (Version 8.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25558844

The archived release is preserved as a version-specific research record. Future experimental development is separate from the frozen Version 8 research.

## Disclaimer

ImmuneAI is an experimental research project. It is not a clinically validated medical device and should not be used for clinical diagnosis or treatment decisions.

---

## Author

**Ruhaan Shah Kashyap**  
Independent Student Researcher
