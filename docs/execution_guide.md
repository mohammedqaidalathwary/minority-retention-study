# Execution Guide

## Computational entry point

Run the study through the executable notebook in `notebooks/` using the environment specified in `requirements.txt`.

## Execution stages

The workflow distinguishes the following profiles and stages through the notebook's execution settings:

- **Synthetic profile:** technical workflow checks using generated data.
- **OpenML profile:** study execution using the protocol-defined OpenML data population.
- **Development stage:** development-stage processing and generation of the protocol-lock artifacts.
- **Confirmation stage:** confirmatory execution under the verified protocol lock.

Synthetic-profile outputs are technical checks and are not empirical study findings.

## Development-to-confirmation sequence

1. Configure the execution profile, stage, and output directory.
2. Execute the development stage using the OpenML profile.
3. Preserve the development outputs and protocol-lock artifacts.
4. Record the resulting lock digest in the execution environment as `STUDY_LOCK_SHA256`.
5. Execute confirmation with the OpenML profile and confirmation stage.
6. Verify the execution metadata and integrity manifests before interpreting or archiving the outputs.

The exact environment-variable names and runtime controls are defined in the notebook. Do not change protocol-defining settings between the locked development record and confirmation.

## Persistent storage

Use persistent storage for outputs that must survive a notebook runtime reset. Preserve the complete output directory, including registries, stage-specific outputs, execution metadata, and SHA-256 manifests.

## Run records

Each archived run should retain the executed notebook version, dependency environment, execution metadata, protocol-lock record, and integrity manifest needed to identify the computational state.
