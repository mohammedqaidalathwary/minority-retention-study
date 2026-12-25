# Confirmatory Results Summary

**Study:** Which Positives Should Be Kept? Structured versus Random Retention under a Fixed Minority-Instance Budget  
**Results DOI:** https://doi.org/10.5281/zenodo.25626172  
**Preregistered protocol DOI:** https://doi.org/10.5281/zenodo.25620062

## Cohort

The final cohort contains 68 eligible binary tabular datasets in 48 independent source families: 12 development families and 36 confirmation families. The source family is the inferential unit.

## Primary confirmatory results

Differences are structured strategy minus RANDOM; negative values indicate lower balanced accuracy under the structured strategy. Estimates are averaged over the three budgets.

| Learner | Strategy | Mean difference | 95% confidence interval | Confirmatory interpretation |
|---|---|---:|---:|---|
| LR | REPRESENTATIVE | -0.0476 | [-0.0620, -0.0332] | Inferior to RANDOM |
| LR | BOUNDARY | -0.0393 | [-0.0532, -0.0255] | Inferior to RANDOM |
| LR | COVERAGE | -0.0049 | [-0.0109, +0.0010] | Inconclusive |
| HGB | REPRESENTATIVE | -0.0775 | [-0.1029, -0.0521] | Inferior to RANDOM |
| HGB | BOUNDARY | -0.0452 | [-0.0675, -0.0229] | Inferior to RANDOM |
| HGB | COVERAGE | +0.0012 | [-0.0040, +0.0065] | Equivalent to RANDOM within the registered margin |

The primary estimand averages over budgets. Budget-specific estimates are descriptive and are reported in the complete results package.

## Budget-specific descriptive contrasts

| Learner | Strategy | Budget 20 | Budget 50 | Budget 100 |
|---|---|---:|---:|---:|
| LR | REPRESENTATIVE | -0.0335 [-0.0468, -0.0201] | -0.0521 [-0.0674, -0.0367] | -0.0573 [-0.0732, -0.0414] |
| LR | BOUNDARY | -0.0500 [-0.0697, -0.0302] | -0.0392 [-0.0542, -0.0243] | -0.0288 [-0.0400, -0.0176] |
| LR | COVERAGE | -0.0007 [-0.0097, +0.0084] | -0.0060 [-0.0119, -0.0001] | -0.0081 [-0.0140, -0.0022] |
| HGB | REPRESENTATIVE | -0.0537 [-0.0778, -0.0296] | -0.0808 [-0.1091, -0.0525] | -0.0980 [-0.1257, -0.0703] |
| HGB | BOUNDARY | -0.0427 [-0.0676, -0.0178] | -0.0484 [-0.0741, -0.0228] | -0.0445 [-0.0690, -0.0200] |
| HGB | COVERAGE | +0.0065 [-0.0017, +0.0147] | +0.0009 [-0.0043, +0.0060] | -0.0037 [-0.0088, +0.0014] |

## Manipulation checks

All three structured strategies exhibited their intended selection property relative to RANDOM:

- BOUNDARY: boundary-distance difference -0.2036 (95% CI [-0.2253, -0.1819]).
- COVERAGE: coverage-distance difference -0.4622 (95% CI [-0.6117, -0.3127]).
- REPRESENTATIVE: centroid-distance difference -1.7625 (95% CI [-2.0896, -1.4354]).

## Interpretation

Under the evaluated fixed minority-instance budgets, REPRESENTATIVE and BOUNDARY did not improve balanced accuracy over random retention for either learner; both were inferior in the primary confirmatory comparison. COVERAGE produced an inconclusive result for LR and an equivalence result for HGB within the registered learner-specific margin. These findings concern the registered cohort, models, budgets, threshold rule, and family-level estimand.

## Complete outputs

The full reproducibility package is deposited at Zenodo:

https://doi.org/10.5281/zenodo.25626172

Archive filename: `retention_study_20261225T024841Z.zip`  
Archive SHA-256: `cdecc1792c83726c98c58999b2ad4473705f9ee0dd7f36ec8474134fb0d0695f`

The archive contains 28 files: primary and secondary result tables, confirmatory and development result records, selection diagnostics, manipulation checks, budget and sensitivity analyses, cohort and partition tables, family links, exclusions, OpenML listing snapshot, figures, protocol record, and external registration metadata.

## Protocol identity

- Protocol SHA-256: `3401303ab008da775ad5c820694b45428f853575f76db270426f66cbd07d685b`
- Notebook source SHA-256: `363810c63f6c90482b4cca5db64a5d98a87b24a65a9da9ee2737bc84d53df92f`
- Lock timestamp: `2026-12-25T03:53:40.840589+00:00`
