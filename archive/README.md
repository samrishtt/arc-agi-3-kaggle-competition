# Archive Dataset

This folder is the ARC-AGI-3 Kaggle dataset bundle used by the notebook to run and score the solver.

It contains the bundled source code, benchmark metadata, and deployment files needed for the Kaggle runtime. The notebook uses these files as an attached dataset so it can set up the environment, run the ARC3 inference harness, and evaluate performance against ARC-AGI-3 tasks.

## Key Contents

- `src/ARC3-Inference/` - solver harness, agent runtime, tools, configs, and research docs.
- `src/tufa-arc-agi-framework/` - bundled TAAF framework used to run benchmarks.
- `benchmark_initial.pkl` - initial benchmark object.
- `deploy_target.pkl` - deployment target object.
- `setup_commands.json` - setup commands for the Kaggle environment.
- `teardown_commands.json` - cleanup commands.
- `taaf-kaggle-bundle.json` - bundle metadata.
- `README.dataset.md` - original generated dataset note.

## How It Is Used

1. The Kaggle notebook attaches this folder as an input dataset.
2. The notebook runs the setup commands.
3. The ARC3 inference harness loads the benchmark/deployment artifacts.
4. The solver plays ARC-AGI-3 games through the bundled framework.
5. The run produces benchmark outputs and scores.

## Important

This folder is a dataset bundle, not a general-purpose source checkout. Keep its structure intact so the notebook can find the files it expects.
