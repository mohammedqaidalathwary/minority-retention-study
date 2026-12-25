# Registered Study Protocol

The authoritative protocol is deposited at [Zenodo: 10.5281/zenodo.25620062](https://doi.org/10.5281/zenodo.25620062). Its protocol record and notebook are preserved in that registration.

## Design

A paired, repeated stratified hold-out experiment compares three structured minority-instance retention strategies with RANDOM retention at identical minority-instance budgets. The source family is the inferential unit.

## Conditions and learners

- Strategies: RANDOM, REPRESENTATIVE, BOUNDARY, COVERAGE.
- Learners: Logistic Regression (LR) and HistGradientBoosting (HGB).
- Minority-instance budgets: 20, 50, and 100.
- Primary outcome: balanced accuracy under the registered prior-based threshold.

## Cohort and partition

The final cohort contains 68 eligible datasets in 48 independent source families. The family-level partition comprises 12 development families and 36 confirmation families. Related datasets are assigned to the same partition.

## Development-derived equivalence margins

The development stage uses RANDOM-only learning-curve contrasts to derive separate equivalence margins for LR and HGB. The registered margins are:
- LR: 0.007129551038402885 (one-sided bootstrap lower bound: 0.006072173492143322).
- HGB: 0.01994993973346918 (one-sided bootstrap lower bound: 0.011959630925498602).

Both margins passed the registered defensibility criterion on 12 development families.

## Confirmatory inference

The primary estimand averages paired structured-minus-random balanced-accuracy contrasts over the three budgets at the family level. The twelve superiority and equivalence hypotheses (three strategies × two learners × two test types) are adjusted jointly using Holm's procedure at alpha 0.05. Budget-specific contrasts and other analyses are reported as secondary or descriptive results according to the registered analysis plan.

## Protocol integrity

- Lock timestamp: `2026-12-25T03:53:40.840589+00:00`
- Protocol SHA-256: `3401303ab008da775ad5c820694b45428f853575f76db270426f66cbd07d685b`
- Notebook source SHA-256: `363810c63f6c90482b4cca5db64a5d98a87b24a65a9da9ee2737bc84d53df92f`
- Preregistration DOI: https://doi.org/10.5281/zenodo.25620062
- Results DOI: https://doi.org/10.5281/zenodo.25626172
