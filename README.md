# ImmuneAI

**Using tumor gene-expression data to study cancer immunotherapy response**

ImmuneAI is an independent computational research project. I'm exploring whether information in a tumor's gene-expression profile can help predict immunotherapy response, and whether it adds anything beyond established biomarkers such as PD-L1 and tumor mutational burden (TMB).

This is a research project, not a clinical tool.

## Research question

> Can a tumor's molecular expression profile provide useful predictive information about immunotherapy response beyond PD-L1 and TMB?

## What I'm investigating

- Which gene-expression features are associated with immunotherapy response?
- Whether biologically informed features are useful for prediction.
- How models compare with conventional biomarkers.
- Whether results hold up across independent patient cohorts.
- How robust the models are and where bias might enter.

## Methods

The project uses publicly available molecular and clinical datasets, pathway-informed feature engineering, machine-learning classification, cross-validation, independent-cohort validation, and statistical benchmarking. Reproducibility and research integrity are also part of the work.

## Project history

ImmuneAI has gone through several experimental versions, starting with baseline models and progressing through Version 8. The research documentation records the methods, experiments, results, limitations, and validation work.

## Repository layout

| Folder | What it contains |
| :--- | :--- |
| `models/` | Model implementations |
| `notebooks/` | Research notebooks |
| `results/` | Experimental results |
| `docs/` | Methods and research documentation |
| `data/` | Dataset references and access information |

## Current research status

**Version 8 — Frozen science fair research archive**

The Version 8 science fair research archive is frozen. Some documentation and figures are available here, while the complete Version 8 archive is preserved separately. Any future experiments will be kept separate from this frozen version.

## Selected figures

### Research framework

![Research Framework](results/figures/Figure_01_Research_Framework.png)

### Cohort distribution

![Cohort Distribution](results/figures/Figure_03_Final_Cohort_Distribution.png)

### Cross-validation design

![Cross-Validation Design](results/figures/Figure_06_Cross_Validation_Design.png)

### Primary log-loss comparison

![Primary Log-Loss Comparison](results/figures/Figure_07_Primary_LogLoss_Comparison.png)

## V8 GRFS statistical validation

The frozen V8 GRFS analysis included 234 patients in the development cohort. It used 50 repetitions of five-fold cross-validation, with 250 fold checkpoints verified.

Within-patient conditional ablation effects were larger than batch-relative effects for all 234 patients.

- [Integrated statistical validation](results/V8_GRFS/GRFS_FINAL_INTEGRATED_VALIDATION.json)
- [Decomposition summary](results/V8_GRFS/DECOMPOSITION_SUMMARY.json)

These results describe model sensitivity in the development cohort. They do not prove causality, independent external validation, clinical usefulness, or superiority over TMB or PD-L1.

## Reproducibility

I aim to keep the methods, validation process, model development, and research artifacts transparent so the work can be checked and understood.

## Citation and archive

The Version 8.0.0 research documentation release is archived on Zenodo.

**DOI:** [10.5281/zenodo.25558844](https://doi.org/10.5281/zenodo.25558844)

**Citation:**

Shah Kashyap, R. (2026). *ImmuneAI: Computational Research on Molecular Predictors of Cancer Immunotherapy Response* (Version 8.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25558844

This is an archive of a specific research version. Future experimental work is separate from the frozen Version 8 research.

## Disclaimer

ImmuneAI is an experimental research project. It has not been clinically validated and is not a medical device. It should not be used to make diagnosis or treatment decisions.

---

## Author

**Ruhaan Shah Kashyap**  
Independent Student Researcher