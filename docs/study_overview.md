# Study Overview

## Full title

Structured versus Random Minority-Class Retention in Imbalanced Tabular Classification: A Family-Level Development–Confirmation Study with Threshold Control and Equivalence Testing

## Research objective

The study examines whether structured selection of minority-class observations changes generalization performance relative to random retention when the retained minority-class sample size is held constant.

## Comparative framework

Structured retention strategies are evaluated against a paired random-retention control. Matching retained minority-class counts isolates the contribution associated with the selection strategy from differences attributable solely to sample size.

## Design principles

1. **Family-level independence:** source-family membership defines the unit used to separate development and confirmation data and to structure inference.
2. **Threshold control:** the principal balanced-accuracy threshold is derived from the class prior in the training data. Alternative threshold settings are retained as diagnostic analyses.
3. **Stage separation:** development and confirmation are distinct analytical stages, with confirmation governed by the locked protocol.
4. **Paired comparison:** structured and random conditions are compared under matched retention counts.
5. **Reproducibility:** computational settings, data registries, partitions, and analysis specifications are recorded and fingerprinted.
6. **Equivalence-aware inference:** interpretation distinguishes evidence of difference, evidence compatible with equivalence under the prespecified margin, and inconclusive evidence.

## Scope

The study concerns imbalanced tabular classification and the generalization behavior of minority-class retention strategies. Claims are restricted to the evaluated datasets, model configurations, retention conditions, threshold rules, and inferential design.
