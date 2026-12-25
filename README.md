# ImmuneAI

**A student research project using machine learning to study cancer immunotherapy response**

ImmuneAI is my independent computational research project. I'm investigating whether gene-expression data from tumors can provide useful information about a patient's response to immunotherapy, beyond established biomarkers such as PD-L1 and tumor mutational burden (TMB).

The project uses public molecular and clinical datasets, biologically informed features, machine-learning models, and statistical validation. A major part of the work is checking whether findings hold up across independent patient cohorts.

## Research question

> Can a tumor's molecular expression profile provide predictive information about immunotherapy response beyond established biomarkers such as PD-L1 and TMB?

## What I'm trying to evaluate

- Which gene-expression patterns are associated with immunotherapy response?
- Whether biologically informed features are useful for prediction.
- How the models compare with conventional biomarkers.
- Whether performance generalizes across independent patient cohorts.
- How robust the results are and where possible bias may enter.

## Methods

The project uses publicly available molecular and clinical datasets, pathway-informed feature engineering, machine-learning classification, cross-validation, independent-cohort validation, statistical benchmarking, and reproducibility checks.

## Project history and current status

ImmuneAI has gone through several experimental versions, from early baseline models through Version 8.

**Current milestone: Version 8 — Frozen Science Fair Research.**

The V8 science-fair research archive is frozen. Selected documentation and figures are available in this repository, while the complete V8 archive is preserved separately. Any future experiments will stay separate from this frozen research version.

## Repository structure

| Folder | Contents |
|---|---|
| `models/` | Model implementations |
| `notebooks/` | Research notebooks |
| `results/` | Experimental results |
| `docs/` | Methods and research documentation |
| `data/` | Dataset references and access information |

## Selected research figures

### Research framework

![Research Framework](results/figures/Figure_01_Research_Framework.png)

### Cohort distribution

![Cohort Distribution](results/figures/Figure_03_Final_Cohort_Distribution.png)

### Cross-validation design

![Cross-Validation Design](results/figures/Figure_06_Cross_Validation_Design.png)

### Primary log-loss comparison

![Primary Log-Loss Comparison](results/figures/Figure_07_Primary_LogLoss_Comparison.png)

## V8 GRFS statistical validation

The frozen V8 GRFS analysis included 234 patients in the development cohort. It used 50 repetitions of five-fold cross-validation, giving 250 verified fold checkpoints.

Within-patient conditional ablation effects were larger than batch-relative effects in all 234 patients.

- [Integrated statistical validation](results/V8_GRFS/GRFS_FINAL_INTEGRATED_VALIDATION.json)
- [Decomposition summary](results/V8_GRFS/DECOMPOSITION_SUMMARY.json)

These findings describe model sensitivity within the development cohort. They do **not** establish causality, independent external validation, clinical usefulness, or superiority over TMB or PD-L1.

## Reproducibility, citation, and archive

The project is intended to make its methods, validation procedures, and research artifacts traceable.

The Version 8.0.0 research documentation is archived on Zenodo.

**DOI:** [10.5281/zenodo.25558844](https://doi.org/10.5281/zenodo.25558844)

**Citation:**

Shah Kashyap, R. (2026). *ImmuneAI: Computational Research on Molecular Predictors of Cancer Immunotherapy Response* (Version 8.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25558844

The Zenodo record is the archive for Version 8.0.0. Future experimental work is separate from the frozen V8 research.

## Disclaimer

ImmuneAI is an experimental research project, not a clinically validated medical device. It must not be used for clinical diagnosis or treatment decisions.

## Author

**Ruhaan Shah Kashyap**  
Independent Student Researcher