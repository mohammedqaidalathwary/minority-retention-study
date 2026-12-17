# Study Protocol

## Design

The study uses a family-level development–confirmation design to compare structured minority-class retention strategies with a random-retention control. The source-family is the inferential unit. Related datasets assigned to the same source-family are kept within the same study partition.

## Retention comparison

For each eligible dataset and retention condition, the structured strategy and random control retain the same number of minority-class observations. This paired construction makes retained sample size comparable across conditions.

The strategy definitions and retention levels are specified in the executable study configuration. Sensitivity conditions are distinguished from primary analyses in the protocol configuration.

## Threshold control

The principal balanced-accuracy threshold is the minority-class prior estimated from the training partition, denoted by \(t_{BA}=\pi_c\). The fixed 0.5 threshold and nested threshold selection are diagnostic conditions and are not substitutes for the principal threshold rule.

Threshold selection and model fitting must respect the training/evaluation boundary. Evaluation data are not used to select thresholds or fit preprocessing transformations.

## Development and confirmation

Development and confirmation are separated at source-family level. Development is used for protocol-governed development analyses and generation of the protocol-lock record. Confirmation uses the locked configuration and its associated fingerprint. A confirmation run must verify the expected lock digest before confirmatory inference proceeds.

## Models and computational configuration

The executable notebook and its configuration are authoritative for model parameters, preprocessing, random seeds, retention strategy definitions, eligibility gates, and analysis settings. The dependency versions are recorded in the repository-level `requirements.txt`.

## Statistical interpretation

The analysis reports paired contrasts and applies the prespecified equivalence-testing procedure and multiplicity adjustment. The equivalence margin and sensitivity margins are governed by the registered protocol. Results are classified according to the inferential procedure; failure to reject a difference is not, by itself, evidence of equivalence.

## Protocol integrity

The protocol lock records fingerprints for the relevant code, configuration, data and family registries, partition assignments, randomization settings, and analysis specification. Any mismatch between the expected and observed lock state invalidates execution under that lock and must be resolved before confirmatory analysis.
