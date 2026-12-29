# drosophila-gene-expression-explorer
Scope: First reproducible exploration notebook on a DGET Drosophila receptor table (01_dget_receptor_explorer.ipynb).

What I fixed: Google Drive mount hiccup, and a tab separated .csv file requiring sep="\t" to plot finite log1p values.

Key chart: log1p_distribution.png showing a heavy spike near zero and a right skewed tail.

Honest limitation: Exploration only no sample group labels yet, so no classifier or prediction claims.


## Phase 2 Baseline (`GSE232950`)

* Summary: [outputs/phase2/summary.md](outputs/phase2/summary.md)
* Metrics: [outputs/phase2/metrics.json](outputs/phase2/metrics.json)
* Confusion matrix: ![Phase 2 OOF Confusion Matrix](outputs/phase2/phase2_oof_confusion_matrix.png)
* Note: 3 fold CV macro F1 is `0.778 +/- 0.157` (vs. `0.100` dummy and `0.111` shuffled), while the pooled out of fold report in `02_geo_baseline_predictor.ipynb` reads `0.83`. Small sample size (`n = 12`, `p >> n`) with a symmetric `sting` / `double_mutant` swap means this is a pipeline and alignment check, not a validated classifier.



## Phase 1 Exploration (DGET Receptor Table)

* **Scope:** Reproducible exploration only on `drosophilla receptor data.csv` (no group labels, no classifier).
* **Updates:** Re edited exploration and parsing cells to align paths and column handling; documented fixes for Drive mounting, runtime `NameError`, and tab separated `sep="\t"` loading.
* **Artifact:** `log1p` distribution histogram stored under `MyDrive/drosophila_ml/outputs/phase1/` (full notes in [docs/phase1_notes.md](docs/phase1_notes.md)).
