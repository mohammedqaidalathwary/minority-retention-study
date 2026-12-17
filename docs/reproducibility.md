# Reproducibility and Integrity

## Reproducibility records

A reproducible run is identified by its code version, dependency versions, configuration, data population, source-family registry, partition assignments, randomization settings, and analysis specification.

## Protocol lock

The development-stage protocol record and configuration lock establish the computational specification used for confirmation. The lock digest is supplied to the confirmation execution through `STUDY_LOCK_SHA256`.

## Integrity manifests

SHA-256 manifests provide file-level integrity checks for the generated artifacts. Preserve the manifests with the outputs they describe. A manifest should be regenerated only as part of a documented execution or artifact-management operation.

## Confirmation requirements

Before confirmatory inference, verify:
- the expected protocol-lock digest;
- consistency of the code and configuration fingerprints;
- consistency of the dataset and source-family registries;
- consistency of the development/confirmation partition;
- the expected dependency environment;
- completeness and integrity of required run artifacts.

## Evidence hierarchy

Empirical claims must be supported by the corresponding OpenML execution records and confirmatory outputs. Synthetic-profile and mocked-path checks support technical validation of computational behavior; they do not constitute empirical evidence for the study hypotheses.
