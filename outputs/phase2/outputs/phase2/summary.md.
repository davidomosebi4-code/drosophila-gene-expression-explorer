# Phase 2 Baseline Summary (GSE232950)

* **Cohort:** 12 whole fly RNA seq samples across 4 groups (3 replicates each: `wild_type`, `park`, `sting`, `double_mutant`).
* **Validation:** 3 fold stratified CV (`0.778 +/- 0.157` mean macro F1) and pooled out of fold report (`0.83` accuracy and macro avg in the notebook preview).
* **Baselines:** Dummy (`most_frequent`) `0.100` macro F1; shuffled label check `0.111` macro F1.
* **Main error mode:** Symmetric swap between `sting` (2/3 correct, 1 predicted as `double_mutant`) and `double_mutant` (2/3 correct, 1 predicted as `sting`). `wild_type` and `park` are 3/3.
* **Limitation:** Small sample size (`p >> n`), so treat this as a pipeline and alignment check rather than a validated classifier.
