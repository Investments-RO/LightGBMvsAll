# mvLightGBM in the mvGP benchmark

On November 30, 2026, mvGP evaluated 16 implementations on the same 789 candidates from 644 strategy families. mvLightGBM, the native mvGP implementation, achieved the largest reductions in Brier error and MAE. mvCatBoost had the lowest mean scoring latency. [Public mvGP benchmark](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/xgboost-vs-all/README.md)

## Primary cohort results

The Brier and MAE columns show how much each model reduced error relative to a constant baseline for each rule. The last two columns subtract each comparator's result from mvLightGBM's result in percentage points. Larger reductions indicate better accuracy. Shorter scoring times indicate faster inference.

| Model | Brier error reduction | MAE reduction | Mean scoring time (µs/candidate) | mvLightGBM lead in Brier (pp) | mvLightGBM lead in MAE (pp) |
| --- | ---: | ---: | ---: | ---: | ---: |
| **mvLightGBM** | **65.01%** | **69.98%** | 25.77 | — | — |
| mvXGBoost | 59.81% | 65.31% | 14.39 | +5.20 | +4.67 |
| mvCatBoost | 57.76% | 62.48% | **8.52** | +7.25 | +7.50 |
| mvMLP | 44.42% | 54.96% | 66.49 | +20.59 | +15.02 |
| mvDCNv2 | 41.47% | 63.65% | 136.22 | +23.54 | +6.33 |
| mvStrategyEncoder | 41.38% | 65.85% | 452.79 | +23.63 | +4.13 |
| mvTabM | 40.85% | 59.31% | 267.23 | +24.16 | +10.67 |
| mvIQN | 40.80% | 62.05% | 70.17 | +24.21 | +7.93 |
| mvQRDQN | 40.80% | 57.02% | 89.20 | +24.21 | +12.96 |
| mvTabR | 37.80% | 56.80% | 122.90 | +27.21 | +13.18 |
| mvLSTM | 36.96% | 60.07% | 378.44 | +28.05 | +9.91 |
| mvGNN | 35.54% | 51.55% | 245.25 | +29.47 | +18.43 |
| mvFTTransformer | 32.12% | 60.33% | 234.18 | +32.89 | +9.65 |
| mvMMoE | 31.88% | 59.00% | 76.70 | +33.13 | +10.98 |
| mvTabICLv2 | 25.95% | 52.06% | 494,627.61 | +39.06 | +17.92 |
| mvNODE | 24.49% | 55.52% | 134.35 | +40.52 | +14.46 |

[Results in the original study](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/xgboost-vs-all/README.md#overall-prediction-error) · [Brier by rule](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/research/sixteen-model-brier-by-rule.png) · [MAE by rule](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/research/sixteen-model-mae-by-rule.png) · [Scoring latency](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/research/sixteen-model-inference-speed.png)

### How the results were measured

The dataset contained 7,402 candidates from 5,133 strategy families, each with an executable strategy tree. The partitions contained 4,800 candidates for training, 845 for calibration, 968 for configuration selection, and 789 for evaluation. All candidates in a family stayed in the same partition. The table uses the base configuration for each model and initialization seed 7087. [mvGP methodology](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/research/model-comparison.md#measure-prediction-quality-offline)

- **Brier error** measures error in the predicted probability of passing. The baseline uses the pass rate in the calibration partition. All models were scored on the same 5,813 outcomes across 10 rules.
- **MAE** measures the mean absolute error in the predicted normalized distance to the threshold. The baseline uses the mean margin in the training partition. All models were scored on the same 6,102 exact margins across 11 rules.
- Each eligible rule has equal weight in the metric average. All 539 observed outcomes for the 2025 net profit rule fell below the threshold, so this rule contributes only to MAE. The eight final-stage rules had zero observed labels.
- Mean scoring time covers one inference pass per model on the same CPU and native executable. Training, feature preparation, and strategy simulation were timed separately. [Rules and metric coverage](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/xgboost-vs-all/README.md#distance-to-the-threshold-by-rule)

## mvLightGBM and mvXGBoost across two cohorts

The analysis covered 70 training runs across 16 models and two seeds. The researchers selected a configuration for each rule–target pair on the tuning partition, then evaluated it on the primary cohort and a later cohort of 962 candidates from 727 new families. Confirmation required lower error across both seeds and both cohorts, plus a positive lower bound for the 95% confidence interval on the later cohort. The researchers calculated a separate interval for each criterion, clustering by family.

mvLightGBM had a confirmed advantage over mvXGBoost on **5 of 10 Brier rules** and **7 of 11 MAE rules**. On the primary cohort, mvXGBoost had lower CPU scoring latency in both configurations.

| Configuration | mvLightGBM (µs/candidate) | mvXGBoost (µs/candidate) |
| --- | ---: | ---: |
| Base | 24.83–27.47 | 12.30–17.10 |
| Expanded | 52.33–54.64 | 25.66–32.49 |

Each range spans the two observed measurements for that model and configuration. [Public two-cohort comparison](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/xgboost-vs-all/README.md#mvlightgbm-vs-mvxgboost-on-two-cohorts)
