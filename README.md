# Which Positives Should Be Kept? Structured versus Random Retention under a Fixed Minority-Instance Budget

**Author:** Mohammed Qaid Al-Athwary  
**Study:** Structured versus random retention under a fixed minority-instance budget  
**Results record:** [Zenodo DOI: 10.5281/zenodo.25626172](https://doi.org/10.5281/zenodo.25626172)  
**Preregistration:** [Zenodo DOI: 10.5281/zenodo.25620062](https://doi.org/10.5281/zenodo.25620062)

## Research question

When only a limited number of minority-class observations can be retained for model training, does the choice of retained observations matter compared with random retention under the same fixed budget?

The study compares three structured retention strategies—REPRESENTATIVE, BOUNDARY, and COVERAGE—with a paired RANDOM control. The comparison uses Logistic Regression (LR) and HistGradientBoosting (HGB), at minority-instance budgets of 20, 50, and 100.

## Study design

The study uses 68 eligible binary tabular datasets grouped into 48 independent source families. The family-level partition contains 12 development families and 36 confirmation families. Development data determine learner-specific equivalence margins; confirmatory inference is conducted on the separate confirmation families.

The primary outcome is balanced accuracy under the registered prior-based threshold. The primary estimand averages the paired structured-minus-random contrasts over the three budgets, with source family as the inferential unit. The twelve superiority and equivalence hypotheses (three strategies × two learners × two test types) are adjusted jointly using Holm's procedure.

## Confirmatory findings

- REPRESENTATIVE was inferior to RANDOM for both LR and HGB.
- BOUNDARY was inferior to RANDOM for both LR and HGB.
- COVERAGE was inconclusive for LR: neither a difference nor equivalence was established.
- COVERAGE was equivalent to RANDOM for HGB within the learner-specific registered margin.
- All three manipulation checks supported the intended selection properties of their respective strategies.

The primary results and budget-specific descriptive contrasts are reported in [the archived results summary](results/confirmatory/results_summary.md). The complete reproducibility package is deposited on Zenodo.

## Repository structure

- `notebooks/`: executable study notebook and preregistration notebook.
- `docs/`: study description, protocol record, execution and reproducibility documentation.
- `data/`: data provenance and handling documentation; source datasets remain with their original providers.
- `results/`: confirmatory results summary and links to the complete Zenodo package.
- `requirements.txt`: computational dependencies.

## Research records and reproducibility

- Results and complete output package: [10.5281/zenodo.25626172](https://doi.org/10.5281/zenodo.25626172)
- Registered protocol: [10.5281/zenodo.25620062](https://doi.org/10.5281/zenodo.25620062)
- Protocol SHA-256: `3401303ab008da775ad5c820694b45428f853575f76db270426f66cbd07d685b`
- Results archive: `retention_study_20261225T024841Z.zip`
- Results archive SHA-256: `cdecc1792c83726c98c58999b2ad4473705f9ee0dd7f36ec8474134fb0d0695f`
- Locked protocol timestamp: `2026-12-25T03:53:40.840589+00:00`

The [complete results archive (ZIP)](https://zenodo.org/records/25626172/files/retention_study_20261225T024841Z.zip?download=1) is available directly from Zenodo. It contains confirmatory and development result tables, cohort and partition records, source-family links, the OpenML listing snapshot, exclusion records, diagnostics, sensitivity analyses, figures, the protocol record, and external registration metadata.

## Citation

Al-Athwary, M. Q. (2026). *Structured versus random retention under a fixed minority-instance budget: Confirmatory results and reproducibility package*. Zenodo. https://doi.org/10.5281/zenodo.25626172

## Licensing

The scholarly records and deposited materials are distributed under the license stated in the corresponding Zenodo record. This repository does not introduce a separate license for third-party datasets or materials.
