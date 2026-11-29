# Topological Experiments

A collection of experiments applying topological data analysis (TDA) and topological methods to autoregressive policies, robotic manipulation rollouts, wearable time-series, and sequence models. The shared idea is to use persistent homology, Betti numbers, and simplicial-complex structure as signals for detecting hallucination, drift, and macro-state transitions, and for regularizing learning.

## Project context

This work is part of ongoing research on **topological detection of model drift**. The goal is a detector that identifies drift and breach from the intrinsic topological geometry of a model's internal states, before an action is committed. It is part of a paper in preparation on reducing AI's dependence on data in non-verified, non-deterministic domains.

This repo combines several previously separate repositories. Each one lives in its own folder with its full commit history preserved.

## Repository layout

| Folder | What it covers |
| :--- | :--- |
| [`experiment_1_subgoal_verification.py/`](experiment_1_subgoal_verification.py/) | Verifies task sub-goals with $H_1$ persistent-homology barcodes before a policy advances its context window. |
| [`experiment_2_persistent_entropy.py/`](experiment_2_persistent_entropy.py/) | Detects hallucinated rollouts (jitter, mode collapse) using persistent entropy. |
| [`experiment_4_betti_numbers.py/`](experiment_4_betti_numbers.py/) | Classifies manipulation phases from multi-scale Betti curves ($\beta_0$, $\beta_1$). |
| [`experiment_c_topological_ood.py/`](experiment_c_topological_ood.py/) | Out-of-distribution generalization in $SE(2)$: zero-shot rerouting around new obstacles using simplicial filtration, without retraining. |
| [`topological_modelling_and_learning/`](topological_modelling_and_learning/) | TCLA: a hybrid architecture combining frozen LLM backbones, state-space filtering, and topological regularization for constant-memory inference and reduced forgetting. |
| [`topological_overfitting_experiment/`](topological_overfitting_experiment/) | Separates true state transitions from micro-artifacts in non-stationary wearable signals (e-textiles, EMG, kinematics). |
| [`topological_reward_calibration/`](topological_reward_calibration/) | Placeholder. The source repo had no commits, so there is nothing here yet. |

Each folder's README is the authoritative reference for its experiment: setup, how to run it, and results.

## Getting started

1. Clone the repo:

   ```powershell
   git clone https://github.com/navienpotheri/Topological-detector.git
   cd Topological-detector
   ```

2. Open the folder for the experiment you want and follow its README. Scripts are meant to be run from inside their own folder, because they use relative paths to their own files.

3. Install dependencies from the folder's `requirements.txt` where one exists. Currently only `experiment_1_subgoal_verification.py/` has one.

**Windows note:** some files sit in deeply nested paths. If checkout fails with "Filename too long", enable long paths first:

```powershell
git config --global core.longpaths true
```

## Notes on this repo

- Identical files that were copied into several experiment folders were reduced to one copy each, so some folders may no longer contain a file they once had. If a script can't find a file, check the other folders or the git history.
- The `topological_state_experiment` folder is no longer in the repo. All of its files were identical copies of files kept in other folders, so it was removed in the deduplication. Its code is still in `experiment_1_subgoal_verification.py/` (`topological_state_experiment.py`), and its README is identical to `topological_overfitting_experiment/README.md`.
- Some nested folders (for example `topological-etextile-filter/`) are leftovers from earlier copies of the project. They're kept for now.
