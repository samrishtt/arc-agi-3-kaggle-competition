# ARC-AGI-3 Kaggle Archive Dataset
CREDITS GOES TO tufa labs
This repository contains the `archive/` dataset bundle used by a Kaggle notebook to run and score an ARC-AGI-3 solver.

The bundle is intended to be attached to a Kaggle notebook as an input dataset. It includes the source code, framework files, run metadata, and benchmark artifacts needed by the notebook to execute the solver against ARC-AGI-3 tasks and produce scores.

## What Is In This Repository

- `archive/` - the Kaggle dataset bundle.
- `archive/src/ARC3-Inference/` - the ARC3 inference harness and agent code.
- `archive/src/tufa-arc-agi-framework/` - the bundled TAAF framework used by the harness.
- `archive/benchmark_initial.pkl` - serialized benchmark state used by the run.
- `archive/deploy_target.pkl` - serialized deployment target metadata.
- `archive/setup_commands.json` and `archive/teardown_commands.json` - setup and cleanup instructions for the Kaggle run.
- `archive/taaf-kaggle-bundle.json` - bundle metadata.

## Purpose

This is not the main development repository for a notebook or web app. It is a clean archive of the dataset files required by the Kaggle notebook workflow.

Use this repository when you need the dataset input that supports ARC-AGI-3 benchmark execution and scoring.

## Notes

- Kaggle credentials are not included.
- The bundle is meant to be consumed by the notebook/runtime, not edited directly during normal use.
- Research notes and architecture documentation are included inside `archive/src/ARC3-Inference/docs/`.
