# Archived mvMFPrediction comparisons

## W96 across four blocks

The December 1, 2026 archive compares W96 and LightGBM on 15,367 candidates in four consecutive blocks. Each block gives equal weight to all 11 rules for each metric when averaging Brier and MAE. The full-cohort row uses the per-rule aggregates for the entire cohort. Lower values indicate lower error.

| Block | Candidates | Brier pairs | W96 Brier | LightGBM Brier | MAE pairs | W96 MAE | LightGBM MAE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 3,791 | 26,097 | 0.030620 | 0.027965 | 24,862 | 0.146770 | 0.151372 |
| 2 | 3,856 | 30,001 | 0.030793 | 0.027883 | 28,603 | 0.152716 | 0.151451 |
| 3 | 3,863 | 29,745 | 0.028136 | 0.026564 | 28,311 | 0.137002 | 0.143971 |
| 4 | 3,857 | 29,784 | 0.032967 | 0.028241 | 28,346 | 0.145745 | 0.149733 |
| **Full cohort** | **15,367** | **115,627** | **0.030627** | **0.027653** | **110,122** | **0.145533** | **0.149065** |

LightGBM had lower Brier error in all four blocks. W96 had lower MAE in three blocks and across the full cohort.

## W96 and LightGBM Fast latency

The archive records 400 paired measurements at each request size. Times are in microseconds per request. Percentiles use the nearest-rank method, calculated separately for each model and batch size.

| Candidates per request | W96 p50 (µs) | LightGBM Fast p50 (µs) | W96 p95 (µs) | LightGBM Fast p95 (µs) |
| --- | ---: | ---: | ---: | ---: |
| 1 | 6.217 | 216.440 | 7.056 | 277.080 |
| 4 | 11.192 | 374.995 | 14.676 | 479.342 |
| 16 | 42.367 | 1,419.395 | 51.404 | 1,694.700 |

The latency archive identifies the reference implementation as **LightGBM Fast**. These measurements apply to the execution paths and request sizes timed in the benchmark.

## Initial native benchmark

The study ran four configurations per method on the same features in a development cohort of 440,702 candidates. The table counts the validation targets on which a method produced the lowest-error configuration, out of 22 eligible targets.

| Method | Targets won |
| --- | ---: |
| Official LightGBM | 11 |
| Official XGBoost | 5 |
| mvXGBoost | 4 |
| mvLightGBM | 2 |

The same round compared the **mvMFPrediction neural backbone** directly with **mvLightGBM, configuration 0**, on end-to-end latency. The measurement covered feature construction, prediction, and candidate ranking. Each batch size used 200 paired measurements on the same candidates and targets, with AB/BA ordering after warmup.

| Candidates per batch | mvMFPrediction mean (µs) | mvLightGBM mean (µs) | mvMFPrediction p95 (µs) | mvLightGBM p95 (µs) |
| --- | ---: | ---: | ---: | ---: |
| 4 | 6.55 | 8.22 | 7.11 | 9.47 |
| 16 | 32.84 | 40.84 | 38.64 | 49.08 |

In a later drawdown diagnostic on the recent development cohort, a width-96 network with a **64×4 drawdown specialist** narrowed the gap to LightGBM on rule 48. Excess error fell from 58.89% to 1.99% for Brier and from 87.15% to 14.31% for MAE.

## Provenance

| Archive | Identifier |
| --- | --- |
| W96 scores by block | SHA-256 f23350409f1e48bbb6c3fb8f5ae7bb0c13fa171cbea21b88e94c85b75c8f982b |
| W96 latency by request size | SHA-256 1bd69e03e6fcfd60ee2a6c47fc54081cab07c2319f18e4265b5adeb19f722bc1 |
| Initial mvMFPrediction benchmark | Revision 5de14afbbcee1716ab8e1140e27d8a2a9d279a24 |
