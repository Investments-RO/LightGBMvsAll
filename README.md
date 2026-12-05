# LightGBM vs All

Prediction accuracy and latency benchmarks for **LightGBM**, including the native implementation evaluated in the GP benchmark. The study tables identify each method by name and document the evaluation cohort, metrics, and baseline.

| Study | Coverage |
| --- | --- |
| [GP benchmark](studies/gp.md) | 16 native models on one cohort and a two-cohort comparison of LightGBM and XGBoost |
| [Full H1 attempt log](studies/h1-evaluations.csv) | 1,404 attempts with method names and statuses, including 1,208 scored comparisons against LightGBM d1 |
| [H1 method catalog](studies/h1-methods.md) | 188 named methods, 639 individually listed compositions, and pilot results |
| [Algo1–Algo10](studies/algo1-10.md) | Model variants, paired results against LightGBM, and measured runtimes |
| [W96 archive and early MFPrediction benchmarks](studies/archive-mf.md) | Errors across consecutive blocks, request latency, and earlier native comparisons |

## GP benchmark

Across 789 candidates from 644 families, **LightGBM** delivered the largest error reductions against the constant baselines, **65.01% for Brier** and **69.98% for MAE**. **CatBoost** recorded the lowest mean inference latency at **8.52 µs per candidate**, compared with **25.77 µs** for LightGBM. In the two-cohort comparison with XGBoost, LightGBM's accuracy advantage was confirmed on 5 of 10 Brier criteria and 7 of 11 MAE criteria.

[![Brier and MAE error reductions for all 16 GP models. LightGBM leads on both metrics.](charts/gp-accuracy.png)](studies/gp.md)

<details>
<summary>Latency chart for all 16 models</summary>

[![Mean inference latency for all 16 models on a logarithmic scale. CatBoost is fastest, followed by XGBoost and LightGBM.](charts/gp-latency.png)](studies/gp.md)

</details>

[Full results, methodology, and charts by rule](studies/gp.md)

## H1 method catalog

The **LightGBM d1** baseline scored **0.03031553 macro Brier** and **0.14164624 macro MAE**. Of the **1,404 logged attempts**, **1,208** produced comparable scores on the same development set. The other **196** were screened out, duplicates, failed, diagnostic, or interrupted. No measured run improved both absolute macro errors.

[![Absolute macro errors relative to LightGBM d1 for XGBoost, CatBoost, Random Forest, scikit-learn MLP, Lasso, and two XGBoost variants.](charts/h1-error.png)](studies/h1-methods.md)

[Open all 1,404 attempts](studies/h1-evaluations.csv) · [Download the CSV](studies/h1-evaluations.csv?raw=1) · [Method catalog, compositions, and pilot comparisons](studies/h1-methods.md)

## Algo1–Algo10

The chart shows one comparison per track. Each candidate is paired with the LightGBM result from the same run. The report covers additional variants, evaluation coverage, and the differences between chronological development evaluations and diagnostics within TRAIN0.

[![Brier and MAE ratios for one variant from each of the ten Algo tracks. The Algo4 and Algo9 rows use chronological TUNE evaluations.](charts/algo1-10-error.png)](studies/algo1-10.md)

[Variants and results for all ten tracks](studies/algo1-10.md)

## W96 performance by block and request size

Across the **15,367 candidates** in the archive, LightGBM had lower Brier error in all four blocks. W96 had lower MAE in three blocks and across the full cohort. In the separate latency measurement, W96 had lower p95 latency than LightGBM Fast at all three request sizes.

[![W96 and LightGBM errors across four consecutive blocks, and p95 request latency at 1, 4, and 16 candidates per request.](charts/w96.png)](studies/archive-mf.md)

[Scores by block and p50 and p95 latency](studies/archive-mf.md)

**Reading the metrics.** Brier measures pass-probability error. MAE measures the mean absolute error of the predicted margin to the threshold. Lower errors and error ratios are better. In the GP chart, larger reductions mean the model removed a greater share of the constant baseline's error. Compare scores and runtimes within the protocol that produced them.
