# Study Overview

## Title

Which Positives Should Be Kept? Structured versus Random Retention under a Fixed Minority-Instance Budget

## Research question

When a fixed, limited number of minority-class observations can be retained for training, does selecting those observations by a structural criterion improve generalization compared with retaining the same number at random?

## Experimental conditions

The study compares:
- RANDOM: paired random-retention reference;
- REPRESENTATIVE: selection based on representativeness;
- BOUNDARY: selection based on boundary proximity;
- COVERAGE: selection intended to improve feature-space coverage.

The learners are Logistic Regression (LR) and HistGradientBoosting (HGB). The minority-instance budgets are 20, 50, and 100. Balanced accuracy is the primary outcome, evaluated under the registered prior-based threshold.

## Dataset population and inferential unit

The final cohort contains 68 eligible binary tabular datasets grouped into 48 independent source families. Source family is the inferential unit. Twelve families form the development partition and 36 form the independent confirmation partition.

## Development and confirmation

Development data are used to derive learner-specific equivalence margins from the random-retention learning curve. The confirmation analysis evaluates the structured strategies against the paired RANDOM condition under the locked protocol. The preregistered protocol and the confirmatory results are separately archived on Zenodo.

## Confirmatory findings

REPRESENTATIVE and BOUNDARY were inferior to RANDOM for both learners. COVERAGE was inconclusive for LR and equivalent to RANDOM within the registered margin for HGB. The manipulation checks confirmed the intended selection properties of all three structured strategies.

## Persistent records

- Confirmatory results and reproducibility package: https://doi.org/10.5281/zenodo.25626172
- Preregistered protocol: https://doi.org/10.5281/zenodo.25620062
- Protocol lock SHA-256: `3401303ab008da775ad5c820694b45428f853575f76db270426f66cbd07d685b`
