# Notebooks

This directory contains the executable computational notebook associated with the study.

The notebook is the computational entry point for the documented workflow. Its protocol-defining cells, configuration, stage controls, and lock-generation logic should remain synchronized with the study protocol described in `docs/protocol.md`.

Notebook outputs should be treated as run artifacts. Preserve the executed notebook alongside the corresponding execution metadata when a notebook snapshot is required for an auditable run. Do not edit protocol-defining cells after a protocol lock has been generated for a confirmation stage.
