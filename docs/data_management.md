# Data Management

## Data provenance

The study population is assembled from the sources and eligibility rules implemented in the executable protocol. Dataset identifiers, source-family assignments, eligibility decisions, and partition membership are represented through the study registries.

## Data separation

Raw and processed datasets are kept outside version control by default. The repository stores documentation and code required to describe and reproduce the data workflow; it does not treat locally cached dataset files as source-controlled research artifacts.

## Identity and lineage

Dataset identity and source-family lineage must be preserved throughout acquisition, preprocessing, retention, model evaluation, and analysis. Family-level partition assignments are recorded to support independence between development and confirmation.

## Transformations

Preprocessing transformations are fitted using the appropriate training data only and then applied to the corresponding evaluation data. Transformation settings and category-handling rules are governed by the executable protocol.

## Storage conventions

- `data/raw/`: locally acquired source data, excluded from version control.
- `data/processed/`: locally derived data, excluded from version control.
- `data/external/`: locally maintained external data files, excluded from version control.
- `results/`: generated study records and analytical outputs.

Dataset redistribution must follow the terms and access conditions of each original source.
