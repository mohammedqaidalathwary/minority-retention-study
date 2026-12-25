# Data Provenance and Management

## Dataset source

The study cohort was acquired from OpenML under the eligibility and exclusion rules implemented in the registered notebook. The complete OpenML listing snapshot, cohort table, exclusions, and source-family linkage records are included in the results archive deposited at Zenodo.

## Cohort

The final cohort contains 68 eligible binary tabular datasets grouped into 48 independent source families. The partition is performed at family level: 12 development families and 36 confirmation families.

## Provenance records

The archived package contains:
- `openml_listing_snapshot.json`: acquisition-frame snapshot;
- `candidate_cohort.csv` and `cohort.csv`: cohort records;
- `exclusions.csv`: exclusion decisions;
- `family_links.csv`: source-family linkage evidence;
- `partition.csv`: family-level development/confirmation assignments;
- `protocol_record.json`: configuration, data hashes, family assignments, partition, and lock metadata.

## Data handling

The repository does not redistribute the underlying OpenML datasets as a separate collection. Dataset identifiers and provenance are preserved, and datasets remain available from their original sources subject to those sources' access terms.

## Complete archive

The full provenance and result package is available at https://doi.org/10.5281/zenodo.25626172.
