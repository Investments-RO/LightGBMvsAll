# LightGBM vs All

One benchmark study covering every model, method, and run in the published comparisons with LightGBM.

[GP models](#gp-benchmark) · [H1 methods](#h1-benchmark) · [Full H1 attempt log](#full-h1-attempt-log) · [Algo1–Algo10](#algo1-through-algo10) · [W96 and earlier benchmarks](#w96-and-earlier-native-benchmarks)

## How to read the comparisons

A **cohort** is the group of candidates used to calculate the scores. Models in a paired comparison are evaluated on the same eligible observations. The candidate groups differ across evaluations. A **baseline** is the prediction used as the reference for a score or relative gain.

| Evaluation | Candidates or split | Baseline and reported result |
| --- | --- | --- |
| GP benchmark | 789 held-out candidates in the main cohort and 962 candidates in the later cohort | The main tables report error reductions against constant predictions. The two-cohort comparison pairs LightGBM with XGBoost. |
| H1 benchmark | 3,449 candidates on CAL-composition for the main search | The frozen LightGBM d1 model bank provides the baseline for absolute macro errors and normalized gains. |
| Algo1–Algo10 | Chronological TUNE with 12,339 candidates, plus separate TRAIN0 and H1 diagnostics | TUNE uses frozen LightGBM 4.7.0. Internal diagnostics use the LightGBM result from the corresponding run. |
| W96 archive | 15,367 candidates in four consecutive blocks | LightGBM provides the accuracy baseline. The latency comparison uses LightGBM Fast. |

The Brier score measures errors in pass probabilities. Mean absolute error (MAE) measures errors in predicted margins to the threshold. Compare scores and timings within their evaluation protocol. The tables identify whether the score is an absolute error, an error reduction, or a normalized gain.

## GP benchmark

On November 30, 2026, GP evaluated 16 implementations on the same 789 candidates from 644 strategy families. LightGBM, the native GP implementation, achieved the largest reductions in Brier error and MAE. CatBoost had the lowest mean scoring latency. [Public GP benchmark](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/xgboost-vs-all/README.md)

![Brier and MAE error reductions for all 16 GP models. LightGBM leads on both metrics.](charts/gp-accuracy.png)

<details>
<summary>Mean inference latency for all 16 GP models</summary>

![Mean inference latency on a logarithmic scale. CatBoost is fastest, followed by XGBoost and LightGBM.](charts/gp-latency.png)

</details>

### Primary cohort results

The Brier and MAE columns show how much each model reduced error relative to a constant baseline for each rule. The last two columns subtract each comparator's result from LightGBM's result in percentage points. Larger reductions indicate better accuracy. Shorter scoring times indicate faster inference.

| Model | Brier error reduction | MAE reduction | Mean scoring time (µs/candidate) | LightGBM lead in Brier (pp) | LightGBM lead in MAE (pp) |
| --- | ---: | ---: | ---: | ---: | ---: |
| **LightGBM** | **65.01%** | **69.98%** | 25.77 | — | — |
| XGBoost | 59.81% | 65.31% | 14.39 | +5.20 | +4.67 |
| CatBoost | 57.76% | 62.48% | **8.52** | +7.25 | +7.50 |
| MLP | 44.42% | 54.96% | 66.49 | +20.59 | +15.02 |
| DCNv2 | 41.47% | 63.65% | 136.22 | +23.54 | +6.33 |
| StrategyEncoder | 41.38% | 65.85% | 452.79 | +23.63 | +4.13 |
| TabM | 40.85% | 59.31% | 267.23 | +24.16 | +10.67 |
| IQN | 40.80% | 62.05% | 70.17 | +24.21 | +7.93 |
| QRDQN | 40.80% | 57.02% | 89.20 | +24.21 | +12.96 |
| TabR | 37.80% | 56.80% | 122.90 | +27.21 | +13.18 |
| LSTM | 36.96% | 60.07% | 378.44 | +28.05 | +9.91 |
| GNN | 35.54% | 51.55% | 245.25 | +29.47 | +18.43 |
| FTTransformer | 32.12% | 60.33% | 234.18 | +32.89 | +9.65 |
| MMoE | 31.88% | 59.00% | 76.70 | +33.13 | +10.98 |
| TabICLv2 | 25.95% | 52.06% | 494,627.61 | +39.06 | +17.92 |
| NODE | 24.49% | 55.52% | 134.35 | +40.52 | +14.46 |

[Results in the original study](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/xgboost-vs-all/README.md#overall-prediction-error) · [Brier by rule](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/research/sixteen-model-brier-by-rule.png) · [MAE by rule](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/research/sixteen-model-mae-by-rule.png) · [Scoring latency](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/research/sixteen-model-inference-speed.png)

#### How the results were measured

The dataset contained 7,402 candidates from 5,133 strategy families, each with an executable strategy tree. The partitions contained 4,800 candidates for training, 845 for calibration, 968 for configuration selection, and 789 for evaluation. All candidates in a family stayed in the same partition. The table uses the base configuration for each model and initialization seed 7087. [GP methodology](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/research/model-comparison.md#measure-prediction-quality-offline)

- **Brier error** measures error in the predicted probability of passing. The baseline uses the pass rate in the calibration partition. All models were scored on the same 5,813 outcomes across 10 rules.
- **MAE** measures the mean absolute error in the predicted normalized distance to the threshold. The baseline uses the mean margin in the training partition. All models were scored on the same 6,102 exact margins across 11 rules.
- Each eligible rule has equal weight in the metric average. All 539 observed outcomes for the 2025 net profit rule fell below the threshold, so this rule contributes only to MAE. The eight final-stage rules had zero observed labels.
- Mean scoring time covers one inference pass per model on the same CPU and native executable. The timer covers prediction only. [Rules and metric coverage](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/xgboost-vs-all/README.md#distance-to-the-threshold-by-rule)

### LightGBM and XGBoost across two cohorts

The analysis covered 70 training runs across 16 models and two seeds. The researchers selected a configuration for each rule–target pair on the tuning partition, then evaluated it on the primary cohort and a later cohort of 962 candidates from 727 new families. Confirmation required lower error across both seeds and both cohorts, plus a positive lower bound for the 95% confidence interval on the later cohort. The researchers calculated a separate interval for each criterion, clustering by family.

LightGBM had a confirmed advantage over XGBoost on **5 of 10 Brier rules** and **7 of 11 MAE rules**. On the primary cohort, XGBoost had lower CPU scoring latency in both configurations.

| Configuration | LightGBM (µs/candidate) | XGBoost (µs/candidate) |
| --- | ---: | ---: |
| Base | 24.83–27.47 | 12.30–17.10 |
| Expanded | 52.33–54.64 | 25.66–32.49 |

Each range spans the two observed measurements for that model and configuration. [Public two-cohort comparison](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/xgboost-vs-all/README.md#mvlightgbm-vs-mvxgboost-on-two-cohorts)

## H1 benchmark

The main H1 search recorded **1,404 attempts** through December 5, 2026 at 02:35:33 UTC. Of these, **1,208** produced a direct comparison with LightGBM d1, covering 188 named methods (569 runs) and 639 generated ensemble configurations. Ten measured runs had positive normalized gains on both metrics. Every measured run matched or exceeded the baseline error on at least one absolute macro metric and exceeded the 5% error allowance on at least one target.

[Browse all 1,404 attempts below](#full-h1-attempt-log) · [Download the scoring data](studies/h1-evaluations.csv?raw=1)

### Protocol and baseline

The baseline is the frozen LightGBM d1 model bank, with a **macro Brier score of 0.03031552902** and **macro MAE of 0.14164624466**. Training uses 26,368 H1 FIT rows, calibration uses 3,303 CAL-stock rows, and the comparison uses 3,449 CAL-composition rows. The three roles use disjoint data components. CAL-composition is a development set that had already been examined. An independent final evaluation remains outside the scope of these results.

The 22 targets comprise 11 probabilities evaluated with the Brier score and 11 continuous values evaluated with mean absolute error (MAE). For each target, losses are averaged within each data component, then across components. Each macro metric weights the four target families equally. Lower errors are better.

Normalized gain starts with the ratio of candidate error to LightGBM error for each target. The ratios are aggregated using the macro weights, and the gain is `100 × (1 − macro ratio)`. A positive gain can coexist with a higher absolute macro error. The last column counts targets where the candidate error is at most 105% of the baseline error on the same target.

![Absolute macro errors relative to LightGBM d1 for XGBoost, CatBoost, Random Forest, scikit-learn MLP, Lasso, and two XGBoost variants.](charts/h1-error.png)

### Six-model comparison

The five numbered runs form the dedicated six-model comparison alongside LightGBM d1. The H1 tables use the same baseline.

| Model | Run ID | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Frozen LightGBM d1 | — | 0.03031553 | 0.14164624 | 0.00% | 0.00% | 22/22 |
| XGBoost | 384 | 0.04548737 | 0.20627555 | -40.26% | -37.17% | 1/22 |
| CatBoost | 385 | 0.04469857 | 0.20975411 | -37.87% | -38.24% | 2/22 |
| Random Forest | 386 | 0.06240217 | 0.22483246 | -90.32% | -47.34% | 0/22 |
| Lasso | 387 | 0.07766663 | 0.29239494 | -134.47% | -93.11% | 0/22 |
| scikit-learn MLP (64, 32) | 388 | 0.06006834 | 0.20580384 | -84.42% | -37.82% | 1/22 |

### Results by method

For each method, the table shows the run that maximizes the smaller of its normalized Brier and MAE gains. Ties go to the lower run ID. The Evaluations column shows how many runs were considered. Selection took place on CAL-composition, so the scores describe exploratory performance on that set. Method names identify the implementations or adapters evaluated under the H1 protocol.

#### Trees and boosting

| Method | Run ID | Evaluations | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| adaptive boosting | 556 | 1 | 0.11726629 | 0.33689012 | -575.59% | -122.76% | 0/22 |
| BART | 548 | 1 | 0.08023862 | 0.26829288 | -146.37% | -79.17% | 0/22 |
| CatBoost | 304 | 39 | 0.03727279 | 0.19451939 | -20.64% | -29.51% | 1/22 |
| Decision Tree | 403 | 1 | 0.06198280 | 0.21586495 | -87.22% | -41.51% | 1/22 |
| Extra Trees | 392 | 1 | 0.08566338 | 0.25941233 | -166.15% | -75.00% | 0/22 |
| Histogram Gradient Boosting | 118 | 43 | 0.06525816 | 0.22061100 | -96.92% | -48.68% | 1/22 |
| Oblique Forest | 413 | 1 | 0.08888082 | 0.28680317 | -171.69% | -94.53% | 0/22 |
| Optimal sparse tree | 552 | 1 | 0.13266115 | 0.28231841 | -319.72% | -112.15% | 0/22 |
| Random Forest | 386 | 1 | 0.06240217 | 0.22483246 | -90.32% | -47.34% | 0/22 |
| RuleFit | 398 | 1 | 0.07161246 | 0.25070267 | -117.70% | -60.71% | 0/22 |
| scikit-learn Gradient Boosting | 419 | 1 | 0.08009646 | 0.24824328 | -141.47% | -73.05% | 0/22 |
| XGBoost | 197 | 39 | 0.03340806 | 0.15951152 | -8.88% | -11.94% | 7/22 |

#### Linear and additive models

| Method | Run ID | Evaluations | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Constrained GAM | 402 | 1 | 0.09078875 | 0.24760165 | -183.79% | -76.25% | 0/22 |
| EBM | 393 | 1 | 0.07103734 | 0.27099659 | -110.93% | -78.11% | 0/22 |
| Elastic Net | 404 | 1 | 0.09778605 | 0.29249719 | -206.57% | -93.34% | 0/22 |
| Generalized Additive Models | 390 | 1 | 0.09409160 | 0.24125484 | -192.94% | -69.96% | 0/22 |
| Generalized linear mixed model | 537 | 1 | 0.09551037 | 0.29906503 | -198.47% | -100.89% | 0/22 |
| Huber regression | 406 | 1 | 0.12542943 | 0.25072801 | -270.59% | -65.09% | 0/22 |
| Lasso | 387 | 1 | 0.07766663 | 0.29239494 | -134.47% | -93.11% | 0/22 |
| Logistic regression | 411 | 1 | 0.08810385 | 0.29268663 | -172.27% | -93.62% | 1/22 |
| MARS splines | 545 | 1 | 0.08121025 | 0.23567212 | -169.97% | -54.59% | 0/22 |
| orthogonal matching pursuit | 560 | 1 | 0.09885583 | 0.29709144 | -206.98% | -93.84% | 0/22 |
| passive aggressive learning | 561 | 1 | 0.12025831 | 0.26324307 | -496.98% | -78.09% | 0/22 |
| Projected ridge logistic and robust regression | 110 | 45 | 0.08363239 | 0.24540431 | -158.86% | -61.57% | 0/22 |
| Quantile regression | 415 | 1 | 0.09025856 | 0.25456476 | -177.85% | -67.41% | 0/22 |
| Ridge | 417 | 1 | 0.09659481 | 0.29268663 | -200.37% | -93.62% | 0/22 |
| Robust regression | 418 | 1 | 0.08810385 | 0.25098625 | -172.27% | -65.59% | 1/22 |

#### Local and kernel methods

| Method | Run ID | Evaluations | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Approximate k-NN | 401 | 1 | 0.08257992 | 0.21943622 | -151.98% | -46.52% | 0/22 |
| Distance-weighted k-NN | 264 | 45 | 0.08610138 | 0.22516971 | -160.50% | -51.63% | 0/22 |
| k-NN | 407 | 1 | 0.08273181 | 0.21960020 | -152.48% | -46.52% | 0/22 |
| Kernel Ridge | 408 | 1 | 0.09018719 | 0.27507030 | -183.37% | -79.83% | 0/22 |
| Local regression | 410 | 1 | 0.08451754 | 0.24229850 | -158.06% | -63.02% | 0/22 |
| nearest centroid | 565 | 1 | 0.17163541 | 0.28974698 | -413.52% | -105.73% | 0/22 |
| nearest shrunken centroids | 961 | 1 | 0.10481402 | 0.27066301 | -237.29% | -105.65% | 0/22 |
| neighborhood components analysis | 559 | 1 | 0.08210018 | 0.21179607 | -151.44% | -40.86% | 0/22 |
| Nystrom approximation | 400 | 1 | 0.08106923 | 0.26238635 | -157.95% | -78.86% | 0/22 |
| Random Fourier Features | 416 | 1 | 0.09537064 | 0.24807169 | -199.13% | -65.29% | 0/22 |
| Sparse Gaussian Process | 391 | 1 | 0.09490415 | 0.29456688 | -205.42% | -129.43% | 0/22 |
| SVM classifier | 396 | 1 | 0.12319970 | 0.23203351 | -602.52% | -62.84% | 0/22 |
| SVR | 420 | 1 | 0.09686869 | 0.23203351 | -224.65% | -62.84% | 0/22 |

#### Neural networks

| Method | Run ID | Evaluations | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Attentional factorization machine | 542 | 1 | 0.13552770 | 0.30062409 | -370.97% | -149.93% | 0/22 |
| DCNv2 low-rank cross network | 534 | 1 | 0.06588626 | 0.21529554 | -115.19% | -74.37% | 0/22 |
| Deep Lattice Network | 989 | 1 | 0.10159408 | 0.27530496 | -247.84% | -124.01% | 0/22 |
| DeepFM | 953 | 1 | 0.08799292 | 0.24989749 | -177.81% | -98.70% | 0/22 |
| FT-Transformer | 389 | 1 | 0.13556448 | 0.30263636 | -371.03% | -151.44% | 0/22 |
| Highway Network | 954 | 1 | 0.08646614 | 0.23117981 | -178.68% | -79.75% | 0/22 |
| Joint extreme learning machine | 549 | 1 | 0.09055911 | 0.29195544 | -184.57% | -129.31% | 0/22 |
| Joint mixture density network | 550 | 1 | 0.08892725 | 0.27106857 | -176.92% | -131.90% | 0/22 |
| Joint neural additive model | 538 | 1 | 0.08414842 | 0.24559109 | -165.04% | -90.68% | 0/22 |
| Joint radial basis function network | 554 | 1 | 0.09548633 | 0.31866394 | -205.06% | -194.79% | 0/22 |
| Joint sparse attentive feature masks inspired by TabNet | 532 | 1 | 0.11912020 | 0.26025813 | -293.30% | -108.91% | 0/22 |
| Joint tabular BatchEnsemble | 543 | 1 | 0.09041348 | 0.22891750 | -206.80% | -78.53% | 0/22 |
| Residual MLP trained separately for each target | 126 | 45 | 0.07750989 | 0.21540235 | -140.29% | -44.27% | 0/22 |
| scikit-learn MLP (64, 32) | 388 | 1 | 0.06006834 | 0.20580384 | -84.42% | -37.82% | 1/22 |
| Neural Decision Forest | 1396 | 1 | 0.13494632 | 0.29203568 | -369.03% | -145.48% | 0/22 |
| Random Fourier Feature Network | 1397 | 1 | 0.11066516 | 0.25024067 | -257.38% | -95.54% | 0/22 |
| Wide and Deep | 959 | 1 | 0.08126107 | 0.22203433 | -160.78% | -80.45% | 0/22 |

#### Probabilistic and calibration methods

| Method | Run ID | Evaluations | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| automatic relevance determination | 960 | 1 | 0.09865433 | 0.29656397 | -205.84% | -93.00% | 0/22 |
| Bayesian logistic regression | 395 | 1 | 0.09447625 | 0.29572543 | -196.97% | -96.33% | 0/22 |
| Beta calibration | 524 | 1 | 0.09615715 | 0.25739484 | -201.51% | -70.29% | 0/22 |
| Distributional boosting | 536 | 1 | 0.06965674 | 0.22977793 | -107.64% | -57.02% | 0/22 |
| Hierarchical Bayesian regression | 405 | 1 | 0.09130677 | 0.29563632 | -184.77% | -96.09% | 0/22 |
| Isotonic calibration | 544 | 1 | 0.08902091 | 0.25820382 | -175.91% | -72.02% | 0/22 |
| Linear discriminant analysis | 409 | 1 | 0.09842527 | 0.25611364 | -214.08% | -85.90% | 0/22 |
| Naive Bayes | 412 | 1 | 0.21223742 | 0.29593141 | -609.43% | -134.19% | 0/22 |
| NGBoost | 551 | 1 | 0.07199841 | 0.23869919 | -115.00% | -60.73% | 0/22 |
| Quadratic discriminant analysis | 414 | 1 | 0.12088145 | 0.25713553 | -295.83% | -82.37% | 0/22 |
| Quantile forests | 539 | 1 | 0.07090153 | 0.21566734 | -113.64% | -44.02% | 0/22 |

#### Ensembles

| Method | Run ID | Evaluations | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Independent bagging | 527 | 1 | 0.09935670 | 0.25703680 | -220.88% | -69.52% | 0/22 |
| Equal-weight average of in-house models | 311 | 45 | 0.07251199 | 0.23746641 | -118.66% | -57.24% | 0/22 |
| Mixture by regime | 397 | 1 | 0.09516371 | 0.27938479 | -198.39% | -92.10% | 0/22 |
| Out-of-fold stacking | 394 | 1 | 0.09160985 | 0.24681644 | -184.20% | -62.16% | 0/22 |
| Per-head expert routing | 531 | 1 | 0.09387494 | 0.24669835 | -196.31% | -61.94% | 0/22 |
| Robust rank ensemble | 546 | 1 | 0.08881956 | 0.28013200 | -174.28% | -78.05% | 0/22 |

#### Symbolic methods

| Method | Run ID | Evaluations | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Decision lists | 525 | 1 | 0.08030984 | 0.23877927 | -139.09% | -57.33% | 0/22 |
| Grammar-guided search | 222 | 44 | 0.08868095 | 0.30797101 | -178.31% | -177.06% | 0/22 |
| Piecewise symbolic regression | 553 | 1 | 0.08066340 | 0.24790593 | -139.24% | -61.84% | 0/22 |
| Sparse interaction search | 18 | 45 | 0.08310085 | 0.23943898 | -155.34% | -55.39% | 0/22 |
| Sparse rational equations | 547 | 1 | 0.08837523 | 0.23620119 | -174.71% | -55.59% | 0/22 |
| Symbolic regression via genetic programming | 555 | 1 | 0.09690884 | 0.25744250 | -212.99% | -67.12% | 0/22 |

#### Representations and dimensionality reduction

| Method | Run ID | Evaluations | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Clustering feature map | 533 | 1 | 0.11429165 | 0.28449165 | -281.14% | -133.71% | 0/22 |
| Dictionary learning | 535 | 1 | 0.10264593 | 0.28003658 | -243.97% | -124.44% | 0/22 |
| factor analysis | 563 | 1 | 0.10884418 | 0.26959472 | -258.30% | -88.26% | 0/22 |
| Gaussian mixture regimes | 399 | 1 | 0.12704994 | 0.37871213 | -339.62% | -315.14% | 0/22 |
| gaussian random projection | 564 | 1 | 0.10705840 | 0.26258389 | -308.35% | -79.91% | 0/22 |
| ICA | 526 | 1 | 0.09854902 | 0.27565665 | -233.51% | -114.22% | 0/22 |
| Isolation scores | 528 | 1 | 0.13407705 | 0.30667331 | -340.91% | -161.60% | 0/22 |
| landmark isomap | 557 | 1 | 0.10423512 | 0.26373471 | -261.14% | -79.96% | 0/22 |
| landmark locally linear embedding | 558 | 1 | 0.13403746 | 0.29341241 | -365.00% | -131.98% | 0/22 |
| Nonnegative matrix factorization | 529 | 1 | 0.10864713 | 0.28164045 | -254.52% | -126.78% | 0/22 |
| PCA | 530 | 1 | 0.09785807 | 0.27565665 | -218.60% | -114.22% | 0/22 |
| random tree embedding | 562 | 1 | 0.08825083 | 0.24808916 | -172.36% | -76.53% | 0/22 |
| Robust PCA | 540 | 1 | 0.09977706 | 0.26407999 | -237.63% | -89.01% | 0/22 |
| Supervised projection | 541 | 1 | 0.09157626 | 0.25976091 | -208.44% | -87.81% | 0/22 |
| ward feature agglomeration | 566 | 1 | 0.10262616 | 0.26333869 | -244.58% | -84.30% | 0/22 |

#### Implementations evaluated through external adapters

| Method | Run ID | Evaluations | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Adaptive Best Subset Selection | 1337 | 1 | 0.07406443 | 0.26935284 | -127.37% | -111.77% | 1/22 |
| Bayesian Network | 1220 | 1 | 0.08919625 | 0.27706086 | -172.96% | -91.04% | 0/22 |
| Bayesian Symbolic Regression | 1226 | 1 | 0.10302536 | 0.31658279 | -234.57% | -135.19% | 0/22 |
| Centered Alignment Multiple Kernel Learning | 1338 | 1 | 0.10411553 | 0.28685331 | -243.03% | -139.89% | 0/22 |
| Chaid | 1143 | 1 | 0.07079944 | 0.26099661 | -111.41% | -82.34% | 0/22 |
| Conditional Normalizing Flow | 1139 | 1 | 0.07330955 | 0.30951714 | -121.78% | -188.89% | 1/22 |
| Coral Ordinal Network | 1367 | 1 | 0.08130026 | 0.23919570 | -154.39% | -79.71% | 1/22 |
| Cubist | 1329 | 1 | 0.04374363 | 0.18104136 | -36.78% | -24.02% | 2/22 |
| Danet | 1361 | 1 | 0.07938488 | 0.28135115 | -154.24% | -145.80% | 0/22 |
| Evolutionary Forest | 1293 | 1 | 0.11430488 | 0.36470650 | -284.97% | -231.35% | 0/22 |
| Extended Recursive Feature Machine | 1340 | 1 | 0.09699133 | 0.25185817 | -210.06% | -77.56% | 0/22 |
| Fast Interpretable Greedy Tree Sums | 1343 | 1 | 0.06366951 | 0.24844528 | -93.61% | -62.65% | 0/22 |
| Gandalf | 1342 | 1 | 0.07080603 | 0.24328756 | -128.23% | -106.28% | 0/22 |
| Gaussian Mixture Regression | 1398 | 1 | 0.12498214 | 0.31320354 | -281.77% | -105.39% | 0/22 |
| Gaussian RBFNN | 1402 | 1 | 0.09334246 | 0.30181876 | -195.62% | -160.09% | 0/22 |
| Gaussian Process Boosting | 1327 | 1 | 0.07752311 | 0.24401845 | -141.45% | -76.01% | 0/22 |
| Gmdh Polynomial Network | 1328 | 1 | 0.08429125 | 0.25841815 | -162.49% | -77.96% | 0/22 |
| Grande | 1341 | 1 | 0.06958685 | 0.22149539 | -123.78% | -67.35% | 0/22 |
| Group Lasso | 1140 | 1 | 0.09448514 | 0.27161932 | -204.97% | -120.52% | 0/22 |
| Honest Local Linear Forest | 1368 | 1 | 0.05854464 | 0.21520085 | -82.64% | -49.32% | 0/22 |
| Hsic Lasso Feature Selection | 1339 | 1 | 0.09820011 | 0.25791105 | -219.98% | -81.35% | 0/22 |
| Large Margin Nearest Neighbor | 1150 | 1 | 0.11636815 | 0.27507623 | -287.76% | -108.69% | 0/22 |
| Lassonet | 1366 | 1 | 0.09224149 | 0.25920158 | -202.05% | -92.15% | 0/22 |
| Learning Vector Quantization | 1221 | 1 | 0.15718584 | 0.33933964 | -410.24% | -154.90% | 0/22 |
| Locally Weighted Pls | 1365 | 1 | 0.12089907 | 0.31181233 | -310.05% | -144.31% | 0/22 |
| Mapper Regression | 1231 | 1 | 0.09613965 | 0.23907448 | -212.68% | -76.69% | 0/22 |
| Muggeo Segmented Regression | 1369 | 1 | 0.07998319 | 0.24225473 | -142.80% | -62.12% | 0/22 |
| Multivariate Adaptive Regression Splines | 1300 | 1 | 0.08092824 | 0.25933184 | -153.61% | -78.39% | 0/22 |
| Neural Tangent Kernel | 1149 | 1 | 0.10467101 | 0.32751457 | -237.43% | -193.24% | 0/22 |
| Node | 1362 | 1 | 0.05188935 | 0.20438605 | -73.68% | -87.20% | 0/22 |
| Optimal Binary Decision Tree | 1297 | 1 | 0.08270833 | 0.24674089 | -146.74% | -67.27% | 0/22 |
| Optimal Monotone Binning | 1349 | 1 | 0.06827946 | 0.25416450 | -112.22% | -95.11% | 0/22 |
| Piecewise Linear Embedding Network | 1151 | 1 | 0.05855131 | 0.28895889 | -86.41% | -128.69% | 0/22 |
| Principal Covariates Regression | 1155 | 1 | 0.10483018 | 0.27489856 | -243.40% | -114.09% | 0/22 |
| Probabilistic Gradient Boosting | 1353 | 1 | 0.11269561 | 0.31088558 | -259.15% | -158.75% | 0/22 |
| Progressive Forest Transfer | 1351 | 1 | 0.10344888 | 0.27881094 | -221.76% | -107.29% | 0/22 |
| Realmlp | 1344 | 1 | 0.08364154 | 0.29588314 | -159.23% | -136.85% | 0/22 |
| Regularized Greedy Forest | 1399 | 1 | 0.06168071 | 0.22969782 | -86.75% | -65.11% | 0/22 |
| Relieff Feature Selection | 1331 | 1 | 0.09194923 | 0.26456645 | -191.15% | -91.64% | 0/22 |
| Residual Mlp | 1332 | 1 | 0.10845773 | 0.25948039 | -252.53% | -100.56% | 0/22 |
| Ripper | 1333 | 1 | 0.06337401 | 0.24491522 | -97.86% | -102.61% | 0/22 |
| Saint | 1357 | 1 | 0.11689964 | 0.33493599 | -261.88% | -178.19% | 0/22 |
| Self Organizing Map | 1228 | 1 | 0.11520591 | 0.31880938 | -282.82% | -156.10% | 0/22 |
| Sparse Group Lasso | 1350 | 1 | 0.09805924 | 0.26603624 | -224.09% | -101.07% | 0/22 |
| Spectral Mixture Gaussian Process | 1354 | 1 | 0.11220714 | 0.33441844 | -269.20% | -194.33% | 0/22 |
| Sum Product Network | 1400 | 1 | 0.12584453 | 0.25806003 | -306.05% | -84.33% | 0/22 |
| Supervised Item Response | 1352 | 1 | 0.09271707 | 0.26571869 | -201.09% | -118.05% | 0/22 |
| Supervised Subgroup Discovery | 1336 | 1 | 0.11142536 | 0.37932099 | -270.71% | -249.60% | 0/22 |
| T2G Former | 1360 | 1 | 0.06457540 | 0.22994060 | -112.02% | -100.72% | 0/22 |
| Tabm | 1164 | 1 | 0.08798071 | 0.24825249 | -175.02% | -89.17% | 0/22 |
| Takagi Sugeno Fuzzy Regression | 1230 | 1 | 0.08887498 | 0.30214345 | -197.71% | -172.37% | 0/22 |
| Tangos | 1359 | 1 | 0.08428334 | 0.30742428 | -171.38% | -185.69% | 0/22 |
| Tensor Train Readout | 1355 | 1 | 0.10039750 | 0.31962904 | -218.31% | -169.98% | 0/22 |
| Theil Sen Regression | 682 | 1 | 0.11816092 | 0.31680506 | -284.08% | -176.35% | 0/22 |
| Tsetlin Machine | 1316 | 1 | 0.08952318 | 0.25565386 | -208.18% | -88.25% | 0/22 |
| Tweedie Glm | 1358 | 1 | 0.09799500 | 0.28986373 | -229.31% | -147.43% | 0/22 |
| Universal Kriging | 1356 | 1 | 0.11186979 | 0.32243987 | -254.24% | -187.02% | 0/22 |
| Variational Bayesian Regression | 1236 | 1 | 0.09190467 | 0.32229496 | -193.15% | -191.22% | 0/22 |
| Vine Copula Regression | 1334 | 1 | 0.07850421 | 0.25012929 | -148.92% | -79.40% | 0/22 |
| Xcsf | 1401 | 1 | 0.10445682 | 0.30260417 | -229.78% | -128.22% | 0/22 |
| Xdeepfm | 1335 | 1 | 0.11286552 | 0.33019845 | -246.52% | -154.86% | 0/22 |

#### Methods and variants evaluated separately

| Method | Run ID | Evaluations | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Local Linear Model Tree | 955 | 1 | 0.07951939 | 0.23424743 | -137.57% | -52.46% | 0/22 |
| Ordered Probit | 956 | 1 | 0.09610332 | 0.25886864 | -199.73% | -83.24% | 0/22 |
| Parent-Margin Newton Boosting - Affine Split | 1370 | 1 | 0.07490854 | 0.25556498 | -122.89% | -80.18% | 0/22 |
| Parent-Margin Newton Boosting - Constant Split | 1371 | 1 | 0.07510547 | 0.25575966 | -123.81% | -80.22% | 0/22 |
| Projection Pursuit | 957 | 1 | 0.08822813 | 0.27775544 | -169.14% | -85.28% | 0/22 |
| Student-t Location and Scale | 958 | 1 | 0.09628608 | 0.26527735 | -201.10% | -83.92% | 0/22 |
| Vector Boosting, Mean Split | 1363 | 1 | 0.05324106 | 0.22433639 | -62.70% | -59.58% | 0/22 |
| Vector Boosting, Regret Split | 1364 | 1 | 0.06058229 | 0.23456537 | -82.68% | -67.32% | 1/22 |
| XGBoost - Annual Atom Median | 1383 | 1 | 0.03065399 | 0.17848443 | -0.74% | -129.10% | 13/22 |
| XGBoost - Annual Cross-Fit Disagreement | 1378 | 1 | 0.03065399 | 0.13337581 | -0.74% | -0.20% | 15/22 |
| XGBoost - Annual Monotone LAD | 1385 | 1 | 0.03063187 | 0.13460230 | +0.11% | -2.83% | 15/22 |
| XGBoost - Annual Native-Loss Screening | 1389 | 1 | 0.03062883 | 0.13185740 | +0.85% | +5.02% | 18/22 |
| XGBoost - Annual Parent Residual CDF | 1376 | 1 | 0.03330170 | 0.15045997 | -7.39% | -60.96% | 8/22 |
| XGBoost - Annual Vector and Drawdown Rank | 1386 | 1 | 0.03063187 | 0.13201491 | +0.11% | +3.84% | 16/22 |
| XGBoost - Annual Vector Brier | 1384 | 1 | 0.03063187 | 0.13318035 | +0.11% | -0.12% | 15/22 |
| XGBoost - Atom-Aware CDF Median | 1375 | 1 | 0.03330170 | 0.15311990 | -7.39% | -68.37% | 8/22 |
| XGBoost - Cross-Fit Parent Prior | 1372 | 1 | 0.03333199 | 0.15362154 | -10.48% | -8.52% | 3/22 |
| XGBoost - Cross-Fit Pooled Prior | 1373 | 1 | 0.03366054 | 0.15108478 | -10.42% | -7.17% | 2/22 |
| XGBoost - Curvature-Matched Metric Loss | 1374 | 1 | 0.03330170 | 0.17304705 | -7.39% | -26.81% | 4/22 |
| XGBoost - Empirical Rank LAD | 1382 | 1 | 0.03065399 | 0.13438489 | -0.74% | -3.85% | 14/22 |
| XGBoost - Family-Shrunk Brier Calibration | 1377 | 1 | 0.03065399 | 0.13341315 | -0.74% | -0.26% | 14/22 |
| XGBoost - GP Materialized Rank | 1394 | 1 | 0.03053097 | 0.13177692 | +0.38% | +5.12% | 19/22 |
| XGBoost - Native Annual Residual Provider | 1388 | 1 | 0.03063187 | 0.13177692 | +0.11% | +5.12% | 19/22 |
| XGBoost - Native Days CDF | 1380 | 1 | 0.03065399 | 0.13318035 | -0.74% | -0.12% | 14/22 |
| XGBoost - Packed Native Days CDF | 1381 | 1 | 0.03065399 | 0.13318035 | -0.74% | -0.12% | 14/22 |
| XGBoost - Paired Annual Residuals | 1395 | 1 | 0.03053097 | 0.13208742 | +0.38% | +4.78% | 16/22 |
| XGBoost - Paired Masked CDF | 1379 | 1 | 0.03065399 | 0.13412065 | -0.74% | -0.41% | 14/22 |
| XGBoost - Paired Vector Brier | 1391 | 1 | 0.03053097 | 0.13177692 | +0.38% | +5.12% | 19/22 |
| XGBoost - Parent Affine Residual LAD | 1387 | 1 | 0.03063187 | 0.13177692 | +0.11% | +5.12% | 19/22 |
| XGBoost - Reloaded Native Artifact | 1392 | 1 | 0.03053097 | 0.13177692 | +0.38% | +5.12% | 19/22 |
| XGBoost - Two-Slope Brier Calibration | 1390 | 1 | 0.03062410 | 0.13177692 | +0.12% | +5.12% | 19/22 |
| XGBoost - Windows GP Provider | 1393 | 1 | 0.03053097 | 0.13177692 | +0.38% | +5.12% | 19/22 |

### Generated ensembles

For each ensemble type, the table shows the number of configurations evaluated and the representative run, selected using the same rule as the method tables.

| Ensemble type | Run ID | Evaluations | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Conditional model selection | 1144 | 367 | 0.07437105 | 0.23185006 | -122.53% | -53.52% | 0/22 |
| Mean ensembles | 626 | 192 | 0.07814900 | 0.23457646 | -133.68% | -58.51% | 0/22 |
| Median ensembles | 1094 | 80 | 0.07846529 | 0.23609465 | -135.37% | -56.78% | 0/22 |

The full H1 attempt log lists all 639 scored ensemble configurations by name and run ID.

### H1 pilot comparisons

These pilot implementations were evaluated earlier on the same 22 targets against the same baseline. The names summarize the structure of each pilot method.

| Pilot method | Run ID | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Piecewise linear functions with a monotonic effect | 1 | 0.08171277 | 0.29636308 | -142.69% | -126.25% | 0/22 |
| Beta calibration without time lags | 2 | 0.11177179 | 0.31340396 | -1028.30% | -138.28% | 0/22 |
| Additive model with rational functions | 3 | 0.07453484 | 0.30738020 | -130.10% | -147.47% | 0/22 |
| Model with two bilinear terms | 4 | 0.10734610 | 0.31150531 | -940.46% | -139.94% | 0/22 |
| Main effects and sparse interactions | 5 | 0.09089339 | 0.29271853 | -485.71% | -107.20% | 0/22 |
| Mixture of two regime-specific experts | 6 | 0.08015943 | 0.32837518 | -150.83% | -188.42% | 0/22 |
| Splines for pairwise interactions | 7 | 0.08347998 | 0.27843146 | -243.53% | -91.30% | 0/22 |
| Second-degree Bernstein surface | 8 | 0.08846683 | 0.31484257 | -193.52% | -132.23% | 0/22 |
| Empirical Bayes model on quantile bins | 9 | 0.09891305 | 0.29526185 | -197.11% | -134.39% | 0/22 |
| Sign-preserving power transform | 10 | 0.07533833 | 0.30992550 | -135.51% | -136.09% | 0/22 |

### Continuous H1 search

The earlier search evaluated 538 configurations for selection on CAL-stock. The last recorded direct LightGBM comparison on CAL-composition uses a Bernstein polynomial basis and calibration on CAL-stock.

| Method | Seed | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Bernstein polynomial basis | 95 | 0.06686068 | 0.23380865 | -102.00% | -62.27% | 0/22 |

## Algo1 through Algo10

The experiments measure two kinds of predictions from the GP engine. The Brier score measures errors in predicted pass probabilities. Mean absolute error (MAE) measures the error in the predicted margin to the threshold, in the unit used by the experiment. Lower values are better for both metrics. Results spanning all 22 outputs cover 11 rules per metric across four families: profit, trades, trading days, and drawdown.

![Brier and MAE ratios for one variant from each of the ten Algo tracks. The Algo4 and Algo9 rows use chronological TUNE evaluations.](charts/algo1-10-error.png)

### Chronological development on TUNE (split 2)

The comparisons use the frozen LightGBM 4.7.0 model bank, `3f0eefed` (framing `438b0179`), on 12,339 candidates. The reference achieves a macro Brier score of 0.030286594149 and a macro MAE of 0.136326846353, with 96,493 Brier pairs and 92,190 MAE pairs. The bank's presets were selected on TUNE. These development results compare each pair of models on the same set of eligible observations.

Relative gain is `100 × (1 − candidate error / LightGBM error)`, computed per output and averaged with equal weights across families. A positive gain indicates lower error. The per-output limit allows up to 1.05 times the LightGBM error.

| Track | Candidate | Brier gain | MAE gain | Outputs above the limit |
| --- | --- | ---: | ---: | ---: |
| Algo1 `256a729` | W96 e12 | −46.4281% | −29.2394% | — |
| Algo1 `256a729` | W96 with a constant step size, e90 checkpoint from a 96-epoch run | −5.3867% | +1.4019% | — |
| Algo1 `256a729` | Numeric W96 e94 with a cosine schedule | −2.8432% | +6.5524% | — |
| Algo1 `376815f` | Nominal R24 e96 | −1.3965% | +10.7700% | 11/22 |
| Algo1 `376815f` | 50/50 blend of W96 e94 and R24 e96 | +5.9892% | +13.7447% | 9/22 |
| Algo1 `3c34ff8` | W96/R24 with a shared prefix | −2.4751% | +6.9506% | 11/22 |
| Algo2 `cef2976` | R24 with learned hinge knots | −3.9545% | +8.8961% | 13/22 |
| Algo2 `c4dfef3` | Supervised inverse moments, rank 4 | −172.0499% | −95.0624% | — |
| Algo3 `3ff3ddf` | W96/R24 with the residual projected onto the disagreement | −2.8271% | +6.5524% | 11/22 |
| Algo3 `3ff3ddf` | Direct residual control | −2.7726% | +6.5524% | — |
| Algo4 `9ec45d8` | W96 e94 with M48 residuals stratified by label availability | −2.8432% | +9.9143% | — |
| Algo4 `7b587f1` | W96 e94 with refitted M48 leaf values | −2.8432% | +10.3621% | — |
| Algo4 `c31cabf` | W96 e94 with shared P48 leaves and full M48 | −2.2377% | +10.3621% | 11/22 |
| Algo5 `2cf28a5` | R32 with ridge logistic regression | −2.2339% | +6.5524% | — |
| Algo5 `2cf28a5` | R32 with a Jeffreys penalty and an e94 offset | −2.2060% | +6.5524% | — |
| Algo6 `26af5e2` | W96 with training weights based on each output's constant-predictor risk | −5.2876% | +10.5681% | — |
| Algo7 `9e4f16b` | Standalone nominal R24 W32×2 | −19.8174% | −6.9816% | — |
| Algo7 `9e4f16b` | Fixed blend of W96 e94 and nominal R24 W32×2 | +0.4238% | +6.5145% | 12/22 |
| Algo7 `5f90ffe` | W96 with 2×2 rotation blocks in the final matrix | −2.5363% | +7.4878% | 12/22 |
| Algo9 `1db429e` | Lattice with topology selected by genetic search | −316.7598% | −143.3885% | — |
| Algo9 `1db429e` | Lattice with randomly selected topology | −316.8397% | −143.5049% | — |
| Algo9 `7679c73` | Vector trees with factorized leaves | −189.1669% | −132.1529% | — |
| Algo9 `7679c73` | Control trees with independent vector leaves | −70.7793% | −61.2788% | — |
| Algo10 `d7f800a` | Asymmetric W96 with a Jeffreys prior on the low-risk branch | −20.8632% | −0.8330% | — |

The two Algo9 topologies produced absolute Brier / MAE values of 0.132994269 / 0.299666496 for genetic selection and 0.133018719 / 0.299753730 for random selection. The paired report has SHA-256 `76e8445064c39260297eda108b3a6adc15017d2008e67b8fcb9bc27f33d2b1a9`. The aggregate report for the e94/e96 blend has SHA-256 `38114fec94237a1fc51071658f23010d9e066d3c23b506107a337d22b21736a1`.

On the drawdown outputs, Algo4 `c31cabf` scored 0.032576740440 on P48 Brier and 0.035665740734 on M48 MAE, compared with LightGBM's 0.033049361255 and 0.030305616774. The shared-leaf variant had lower P48 error and higher M48 error. The report has SHA-256 `cc26a4c4feb08d76efa55765d652de629dc1c1cf1a2c3ab27627c6171f222ea0`.

Algo8 `03f2134` compared monotone beta calibration with isotonic PAV on predictions from the same LightGBM boosters. Beta calibration reduced Brier error by 0.1836% on average across outputs, with equal weights across families. This run measures the quality of probability estimates using Brier. The report has SHA-256 `022319c2fd1d95337b76be75956ae132333dfafc2ebba8b1089c5d61ea3a33fc`.

Algo2 `99fa08b` computes relative gain from the ratio of absolute macro errors. Robust leaves with an intercept and zero slopes recorded −40.9937% Brier and +2.3274% MAE. Sparse affine leaves on two coordinates recorded −41.0939% Brier and +2.4567% MAE. The archived W96 comparison covers consecutive blocks and per-request timing. [W96 comparison](#w96-across-four-blocks)

### Diagnostics within TRAIN0

In the reciprocal runs, related components stayed in the same half and temporal ordering was shuffled. `0→1` means fitting on group 0 and evaluating on group 1. `1→0` reverses those roles. Some runs use a single direction or an internal calibration split. LightGBM was refit on the inputs for each pair using the frozen model-bank presets. The split, weighting, and calibration used in a run can affect its baseline values.

The table reports absolute macro errors in **candidate / LightGBM** order. These macro errors aggregate the absolute errors directly. The TUNE gain table averages relative reductions per output.

| Track and candidate | Direction | Brier | MAE |
| --- | --- | ---: | ---: |
| Algo1 `3b771ae`, same-year bilinear readout | 0→1 | 0.047441111 / 0.031368318 | 0.148352709 / 0.140724819 |
| Algo1 `3b771ae`, same-year bilinear readout | 1→0 | 0.045549643 / 0.031217599 | 0.140402721 / 0.136294147 |
| Algo2 `3c5d3e2`, W96 with differences between parent margins in adjacent years | 0→1 | 0.049411451 / 0.030945146 | 0.149375002 / 0.137920524 |
| Algo2 `3c5d3e2`, W96 with differences between parent margins in adjacent years | 1→0 | 0.046552533 / 0.031857877 | 0.146212219 / 0.137690173 |
| Algo3 `e5c06b6`, finite-axis spline | 0→1 | 0.132416598 / 0.041732690 | 0.331477717 / 0.176589407 |
| Algo5 `61eae14`, R54b radial model anchored to neighbors | 0→1 | 0.126861284 / 0.031087386 | 0.307664642 / 0.140658729 |
| Algo5 `61eae14`, R54b radial model anchored to neighbors | 1→0 | 0.125275502 / 0.030789088 | 0.300989497 / 0.136815936 |
| Algo6 `c754708`, R24 e12 with profit corrections and a P48/M48 specialist | 0→1 | 0.038708998 / 0.031539718 | 0.139414958 / 0.140377237 |
| Algo6 `c754708`, R24 e12 with profit corrections and a P48/M48 specialist | 1→0 | 0.038348726 / 0.031453392 | 0.140577267 / 0.139993611 |
| Algo7 `da91ef6`, R24 W64 with Leaky ReLU in W1 | 0→1 | 0.049009413 / 0.031659960 | 0.159482009 / 0.140658729 |
| Algo7 `da91ef6`, R24 W64 with Leaky ReLU in W1 | 1→0 | 0.046470662 / 0.031315408 | 0.144867508 / 0.136815936 |
| Algo8 `976b5c2`, R24 with a 0.25-quantile correction for M48 | 0→1 | 0.033759047 / 0.031460067 | 0.114299652 / 0.142635014 |
| Algo8 `976b5c2`, R24 with a 0.25-quantile correction for M48 | 1→0 | 0.036134802 / 0.030832664 | 0.116071133 / 0.142767678 |
| Algo10 `379ecb4`, interval-partitioned raw3 | 0→1 | 0.141807751 / 0.031659960 | 0.322239805 / 0.140658729 |
| Algo10 `379ecb4`, interval-partitioned raw3 | 1→0 | 0.140881253 / 0.031315408 | 0.322685553 / 0.136815936 |
| Algo10 `379ecb4`, ray-partitioned raw3 control | 0→1 | 0.140205481 / 0.031659960 | 0.300343077 / 0.140658729 |
| Algo10 `379ecb4`, ray-partitioned raw3 control | 1→0 | 0.139397072 / 0.031315408 | 0.304478543 / 0.136815936 |

The Algo1 `f6a334e` factorial experiment used an archived LightGBM refit and verified that the paired observations matched. The values are absolute macro errors for each arm.

| Candidate | Brier HELD0 | MAE HELD0 | Brier HELD1 | MAE HELD1 |
| --- | ---: | ---: | ---: | ---: |
| R24 at 12 epochs, raw probabilities | 0.049539777 | 0.161113749 | 0.046594264 | 0.140078162 |
| R24 at 12 epochs, calibrated probabilities | 0.047409235 | 0.161113749 | 0.046568370 | 0.140078162 |
| R24 at 96 epochs, raw probabilities | 0.035981445 | 0.116168742 | 0.033736085 | 0.114444821 |
| R24 at 96 epochs, calibrated probabilities | 0.036134802 | 0.116168742 | 0.033759047 | 0.114444821 |
| LightGBM | 0.030832664 | 0.142767678 | 0.031460067 | 0.142635014 |

The factorial report has SHA-256 `334abf8b2bbfc00cb233fdd96a9b3b887ee8dd1f6cd28a6ec6d027489db54e28`. The Algo1 `c77fc37` candidate used R24 e96 with weights estimated from the risk of an internal control. Its relative gains on HELD0/1 against the same archived baseline were −16.1476% / −21.1475% for Brier and −10.0637% / −11.4189% for MAE. The error limit was exceeded on 14/22 outputs in each group. The report has SHA-256 `880e31e0a82f9f43531a106002a7a56c8535a866c8bb231b5e777a7497aa6de7`.

For Algo6, the specialist reduced P48 and M48 errors by nearly half compared with the variant without a specialist. Averaged across outputs, the full candidate's relative gains against LightGBM were −26.3981% Brier and −7.4263% MAE in the 0→1 direction, and −26.3695% Brier and −9.7476% MAE in the 1→0 direction. The respective counts above the error limit were 19/22 and 20/22.

Algo7 `623b3a5` also evaluated W48 with a cross-family bridge. Its Brier / MAE gains against LightGBM were −65.9167% / −39.1268% in the 0→1 direction and −65.9832% / −39.5246% in the 1→0 direction. In both directions, 20/22 outputs exceeded the error limit. Algo10 `d281806` evaluated a vector ensemble on complementary partitions. Gains were −297.0096% / −313.3160% in the 0→1 direction and −298.5866% / −308.5935% in the 1→0 direction. All 22 outputs exceeded the error limit in both directions.

On the internal H1 split used for the composition diagnostic, Algo8 `790d56d` measured M48 only. The 0.25-quantile correction reduced MAE from 0.054970674 for the R24 baseline to 0.054012582. LightGBM scored 0.029389538 on the same observations. The report has SHA-256 `fb3d9b055d2e0b071700f1242f660726605374bd9b835634eec67ff59afd788e`.

The second Algo8 H1 comparison, `3d586cb`, applied a specialist only to cells without direct parent coverage. The candidate recorded a macro Brier score of 0.031492739 and a macro MAE of 0.254594536, compared with 0.030315529 and 0.141646245 for LightGBM. The candidate met the error limit on 6/22 outputs. The report has SHA-256 `5f583f3e2beb9e94d421742c3689e986bcde98363034e5a9784a4a8684869564`.

#### TRAIN0 report hashes

| Run | SHA-256 |
| --- | --- |
| `3b771ae` | `26f465834f016168bdb8f852a335249cd6a011f62c84c01b4ac1d72955210461` |
| `3c5d3e2` | `f951ee3d63b04c22f78b94a3ac3065b4790a446540304caa254575835145d368` |
| `e5c06b6` | `9b30ab57183483da7034db122c425145134cc0631d7a93a3e566e4c914410a60` |
| `61eae14` | `aea928bb8eaef2b12c7248b9f8e3fe50a62b7ba3d3b52f0020f3e5748284d5b5` |
| `c754708` | `800fd62553223f360c72250c9a16b9dc1534a2c1559bff457917e8c1b5a58d64` |
| `da91ef6` | `8866bbe7876a94657cb2ef826ea914f1204f188d83a4eba6d1f6821c680229e4` |
| `976b5c2` | `e26ac7d091ca9d22417c66f94ffe9bb97a51ff4b6e5dbde0744853008c175a1e` |
| `379ecb4` | `481dc660a0e786ce15cb326877a1b3296d5e54043808d2f2eb79810114bc7bcf` |

### Latency from neighbor generation to ranking

The A/B runs apply the predictor in each row and LightGBM 4.7 Fast to the same set of candidates, with both models already loaded. Timings are batch durations in microseconds. Each pair uses its own LightGBM measurement.

| Track and predictor | Batch size | Mean candidate / LightGBM (µs) | p95 candidate / LightGBM (µs) |
| --- | ---: | ---: | ---: |
| Algo7 `43143ed`, W96 e94 and R24 e96 blend with a shared encoder | 4 | 19.335 / 442.848 | 22.828 / 523.405 |
| Algo7 `43143ed`, W96 e94 and R24 e96 blend with a shared encoder | 16 | 73.119 / 1,575.562 | 88.960 / 1,750.429 |
| Algo7 `2d076fe`, R24 e96 with seven LightGBM outputs | 4 | 122.130 / 443.483 | 168.030 / 528.270 |
| Algo7 `2d076fe`, R24 e96 with seven LightGBM outputs | 16 | 404.230 / 1,384.911 | 529.666 / 1,680.396 |
| Algo10 `f55e890`, standalone R24 e96 | 4 | 12.834 / 477.152 | 14.852 / 558.744 |
| Algo10 `f55e890`, standalone R24 e96 | 16 | 52.635 / 1,706.017 | 72.701 / 2,215.097 |

Seven outputs of the Algo7 hybrid come from LightGBM (P0–P5 and M48). The aggregate latency report for the shared-encoder blend has SHA-256 `71ad9d4a51ac08f3405ec237f455a5d212b0499acc2d6eb73474d88ffa025c57`.

### Fitting costs and limits of the evidence

In the Algo2 `3c5d3e2` diagnostic, fitting W96 took 1.307 / 1.439 s, compared with 17.911 / 18.004 s for LightGBM (0→1 / 1→0, wall-clock time). In Algo6 `c754708`, the timers for the individual arms reported 5.00 / 4.74 s for the candidate and 18.21 / 17.07 s for LightGBM. These timings cover the work within each run. Measuring training through predictor readiness requires a common timing boundary from preparation through export and reload.

In these runs, the two models that improved both TUNE metrics (the Algo1 and Algo7 blends) exceeded the error limit on several outputs. This series has no verified results for qualification on an independent cohort, Windows latency under matched experimental conditions, or the number of final passes per hour.

## W96 and earlier native benchmarks

![W96 and LightGBM errors across four consecutive blocks and p95 request latency at 1, 4, and 16 candidates per request.](charts/w96.png)

### W96 across four blocks

The December 1, 2026 archive compares W96 and LightGBM on 15,367 candidates in four consecutive blocks. Each block gives equal weight to all 11 rules for each metric when averaging Brier and MAE. The full-cohort row uses the per-rule aggregates for the entire cohort. Lower values indicate lower error.

| Block | Candidates | Brier pairs | W96 Brier | LightGBM Brier | MAE pairs | W96 MAE | LightGBM MAE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 3,791 | 26,097 | 0.030620 | 0.027965 | 24,862 | 0.146770 | 0.151372 |
| 2 | 3,856 | 30,001 | 0.030793 | 0.027883 | 28,603 | 0.152716 | 0.151451 |
| 3 | 3,863 | 29,745 | 0.028136 | 0.026564 | 28,311 | 0.137002 | 0.143971 |
| 4 | 3,857 | 29,784 | 0.032967 | 0.028241 | 28,346 | 0.145745 | 0.149733 |
| **Full cohort** | **15,367** | **115,627** | **0.030627** | **0.027653** | **110,122** | **0.145533** | **0.149065** |

LightGBM had lower Brier error in all four blocks. W96 had lower MAE in three blocks and across the full cohort.

### W96 and LightGBM Fast latency

The archive records 400 paired measurements at each request size. Times are in microseconds per request. Percentiles use the nearest-rank method, calculated separately for each model and batch size.

| Candidates per request | W96 p50 (µs) | LightGBM Fast p50 (µs) | W96 p95 (µs) | LightGBM Fast p95 (µs) |
| --- | ---: | ---: | ---: | ---: |
| 1 | 6.217 | 216.440 | 7.056 | 277.080 |
| 4 | 11.192 | 374.995 | 14.676 | 479.342 |
| 16 | 42.367 | 1,419.395 | 51.404 | 1,694.700 |

The latency archive identifies the reference implementation as **LightGBM Fast**. These measurements apply to the execution paths and request sizes timed in the benchmark.

### Initial native benchmark

The study ran four configurations per method on the same features in a development cohort of 440,702 candidates. The table counts the validation targets on which a method produced the lowest-error configuration, out of 22 eligible targets.

| Method | Targets won |
| --- | ---: |
| Official LightGBM | 11 |
| Official XGBoost | 5 |
| XGBoost | 4 |
| LightGBM | 2 |

The same round compared the **MFPrediction neural backbone** directly with **LightGBM, configuration 0**, on end-to-end latency. The measurement covered feature construction, prediction, and candidate ranking. Each batch size used 200 paired measurements on the same candidates and targets, with AB/BA ordering after warmup.

| Candidates per batch | MFPrediction mean (µs) | LightGBM mean (µs) | MFPrediction p95 (µs) | LightGBM p95 (µs) |
| --- | ---: | ---: | ---: | ---: |
| 4 | 6.55 | 8.22 | 7.11 | 9.47 |
| 16 | 32.84 | 40.84 | 38.64 | 49.08 |

In a later drawdown diagnostic on the recent development cohort, a width-96 network with a **64×4 drawdown specialist** narrowed the gap to LightGBM on rule 48. Excess error fell from 58.89% to 1.99% for Brier and from 87.15% to 14.31% for MAE.

### Provenance

| Archive | Identifier |
| --- | --- |
| W96 scores by block | SHA-256 f23350409f1e48bbb6c3fb8f5ae7bb0c13fa171cbea21b88e94c85b75c8f982b |
| W96 latency by request size | SHA-256 1bd69e03e6fcfd60ee2a6c47fc54081cab07c2319f18e4265b5adeb19f722bc1 |
| Initial MFPrediction benchmark | Revision 5de14afbbcee1716ab8e1140e27d8a2a9d279a24 |

## Full H1 attempt log

[Download the CSV with full precision and timestamps](studies/h1-evaluations.csv?raw=1)

There is one row per attempt, with its original run ID, method name, and status. The source run IDs contain gaps. Measured rows include candidate errors, normalized gains against LightGBM d1, and the number of targets within 5% of the baseline. The same LightGBM d1 scores apply to these rows. Duplicate rows identify the measured run with matching predictions. A dash marks an entry with no separately recorded CAL-composition score.

| Status | Attempts | What the entry records |
| --- | ---: | --- |
| Measured | 1,208 | Brier and MAE comparison with LightGBM d1 on CAL-composition |
| Screened out on FIT | 97 | FIT screening ended the attempt before CAL-composition scoring |
| Duplicate predictions | 83 | Predictions matched a measured run |
| Failed | 11 | A benchmark error ended the attempt |
| Diagnostic only | 3 | A diagnostic with no paired CAL-composition score |
| Interrupted | 2 | The attempt ended before scoring |

<details>
<summary>Show all 1,404 H1 attempts</summary>

| Run ID | Method | Family or ensemble type | Status | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets within 5% |
| ---: | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 0 | Residual MLP trained separately for each target | Neural | Measured | 0.08737749 | 0.24528925 | -170.18% | -60.69% | 0/22 |
| 1 | Histogram Gradient Boosting | Trees | Measured | 0.07387551 | 0.23966026 | -124.06% | -62.45% | 0/22 |
| 2 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08694008 | 0.24899950 | -169.16% | -64.34% | 0/22 |
| 3 | Distance-weighted k-NN | Local kernel | Measured | 0.09057381 | 0.23239328 | -171.46% | -55.57% | 0/22 |
| 4 | Sparse interaction search | Symbolic | Measured | 0.08597528 | 0.24601489 | -163.87% | -62.65% | 0/22 |
| 5 | Equal-weight average of in-house models | Ensembles | Measured | 0.07644345 | 0.24101733 | -132.31% | -60.93% | 0/22 |
| 6 | Grammar-guided search | Symbolic | Measured | 0.08896999 | 0.30660022 | -180.23% | -178.10% | 0/22 |
| 7 | Residual MLP trained separately for each target | Neural | Measured | 0.08690038 | 0.22871953 | -167.54% | -50.44% | 0/22 |
| 8 | Histogram Gradient Boosting | Trees | Measured | 0.07069209 | 0.22417631 | -114.03% | -51.13% | 0/22 |
| 9 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08569512 | 0.24803503 | -164.00% | -63.68% | 0/22 |
| 10 | Distance-weighted k-NN | Local kernel | Measured | 0.08708894 | 0.22569463 | -164.26% | -51.54% | 0/22 |
| 11 | Sparse interaction search | Symbolic | Measured | 0.08559832 | 0.24597417 | -175.37% | -61.72% | 0/22 |
| 12 | Equal-weight average of in-house models | Ensembles | Measured | 0.08487409 | 0.23020753 | -160.34% | -53.69% | 0/22 |
| 13 | Grammar-guided search | Symbolic | Measured | 0.08829581 | 0.30888320 | -177.67% | -183.00% | 0/22 |
| 14 | Residual MLP trained separately for each target | Neural | Measured | 0.08567286 | 0.24069865 | -165.12% | -58.86% | 0/22 |
| 15 | Histogram Gradient Boosting | Trees | Measured | 0.07122508 | 0.24000211 | -116.46% | -62.40% | 0/22 |
| 16 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08624912 | 0.24730425 | -176.79% | -65.15% | 0/22 |
| 17 | Distance-weighted k-NN | Local kernel | Measured | 0.09012353 | 0.23217947 | -170.15% | -53.25% | 0/22 |
| 18 | Sparse interaction search | Symbolic | Measured | 0.08310085 | 0.23943898 | -155.34% | -55.39% | 0/22 |
| 19 | Equal-weight average of in-house models | Ensembles | Measured | 0.07477696 | 0.24058410 | -128.30% | -61.98% | 0/22 |
| 20 | Grammar-guided search | Symbolic | Measured | 0.08811990 | 0.30752960 | -178.19% | -182.83% | 0/22 |
| 21 | Residual MLP trained separately for each target | Neural | Measured | 0.08195511 | 0.21849652 | -152.33% | -44.24% | 0/22 |
| 22 | Histogram Gradient Boosting | Trees | Measured | 0.06944898 | 0.22206633 | -108.34% | -49.84% | 1/22 |
| 23 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08563851 | 0.24539823 | -174.92% | -61.59% | 0/22 |
| 24 | Distance-weighted k-NN | Local kernel | Measured | 0.08700128 | 0.22474361 | -163.91% | -50.91% | 0/22 |
| 25 | Sparse interaction search | Symbolic | Measured | 0.08681002 | 0.25091582 | -168.15% | -74.74% | 0/22 |
| 26 | Equal-weight average of in-house models | Ensembles | Measured | 0.08570500 | 0.23283137 | -162.76% | -61.13% | 0/22 |
| 27 | Grammar-guided search | Symbolic | Measured | 0.10987119 | 0.29215147 | -257.10% | -147.49% | 0/22 |
| 28 | Residual MLP trained separately for each target | Neural | Measured | 0.08208989 | 0.22027258 | -152.55% | -45.78% | 0/22 |
| 29 | Histogram Gradient Boosting | Trees | Measured | 0.06994046 | 0.23910237 | -110.55% | -61.15% | 0/22 |
| 30 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08428101 | 0.24518333 | -159.00% | -60.92% | 0/22 |
| 31 | Distance-weighted k-NN | Local kernel | Measured | 0.09040590 | 0.23216505 | -171.51% | -53.70% | 0/22 |
| 32 | Sparse interaction search | Symbolic | Measured | 0.08422978 | 0.24398687 | -160.95% | -62.44% | 0/22 |
| 33 | Equal-weight average of in-house models | Ensembles | Measured | 0.07439350 | 0.24041171 | -128.57% | -62.41% | 0/22 |
| 34 | Grammar-guided search | Symbolic | Measured | 0.08702514 | 0.31126102 | -174.31% | -190.46% | 0/22 |
| 35 | Residual MLP trained separately for each target | Neural | Measured | 0.07837559 | 0.21199954 | -143.36% | -39.85% | 0/22 |
| 36 | Histogram Gradient Boosting | Trees | Measured | 0.06929003 | 0.22069149 | -108.01% | -48.92% | 1/22 |
| 37 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08579499 | 0.24619200 | -166.15% | -63.69% | 0/22 |
| 38 | Distance-weighted k-NN | Local kernel | Measured | 0.08712713 | 0.22559922 | -164.63% | -51.70% | 0/22 |
| 39 | Sparse interaction search | Symbolic | Measured | 0.08715858 | 0.25414837 | -169.04% | -81.21% | 0/22 |
| 40 | Equal-weight average of in-house models | Ensembles | Measured | 0.08397194 | 0.22908733 | -161.95% | -52.59% | 0/22 |
| 41 | Grammar-guided search | Symbolic | Measured | 0.11128831 | 0.29398446 | -269.49% | -153.99% | 0/22 |
| 42 | Residual MLP trained separately for each target | Neural | Measured | 0.08428805 | 0.22965820 | -160.31% | -51.73% | 0/22 |
| 43 | Histogram Gradient Boosting | Trees | Measured | 0.06999437 | 0.23910203 | -110.62% | -61.15% | 0/22 |
| 44 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08453487 | 0.24562225 | -172.09% | -62.36% | 0/22 |
| 45 | Distance-weighted k-NN | Local kernel | Measured | 0.09039278 | 0.23303332 | -170.53% | -53.87% | 0/22 |
| 46 | Sparse interaction search | Symbolic | Measured | 0.08638538 | 0.25283248 | -178.13% | -81.71% | 0/22 |
| 47 | CatBoost | Trees | Measured | 0.04131515 | 0.20846891 | -29.92% | -38.85% | 2/22 |
| 48 | XGBoost | Trees | Measured | 0.04199117 | 0.20693270 | -34.59% | -36.69% | 0/22 |
| 49 | Grammar-guided search | Symbolic | Measured | 0.08896622 | 0.30672958 | -180.15% | -178.34% | 0/22 |
| 50 | Equal-weight average of in-house models | Ensembles | Measured | 0.08520122 | 0.23210757 | -161.66% | -59.61% | 0/22 |
| 51 | Grammar-guided search | Symbolic | Measured | 0.10593677 | 0.29323878 | -249.99% | -152.60% | 0/22 |
| 52 | CatBoost | Trees | Measured | 0.05790352 | 0.20559130 | -79.09% | -37.44% | 1/22 |
| 53 | XGBoost | Trees | Measured | 0.05585706 | 0.18862962 | -74.37% | -26.21% | 0/22 |
| 54 | Residual MLP trained separately for each target | Neural | Measured | 0.08521267 | 0.23876885 | -164.08% | -57.84% | 0/22 |
| 56 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08545796 | 0.24637747 | -175.12% | -64.01% | 0/22 |
| 57 | Distance-weighted k-NN | Local kernel | Measured | 0.09082475 | 0.23204546 | -171.99% | -53.93% | 0/22 |
| 58 | Sparse interaction search | Symbolic | Measured | 0.08375806 | 0.24209983 | -170.18% | -58.87% | 0/22 |
| 59 | Equal-weight average of in-house models | Ensembles | Measured | 0.07385031 | 0.23869971 | -124.56% | -59.47% | 0/22 |
| 60 | Grammar-guided search | Symbolic | Measured | 0.08722962 | 0.30866929 | -175.52% | -193.05% | 0/22 |
| 61 | CatBoost | Trees | Measured | 0.04149842 | 0.21026662 | -29.68% | -39.10% | 1/22 |
| 62 | XGBoost | Trees | Measured | 0.04226448 | 0.20540755 | -35.56% | -36.39% | 0/22 |
| 63 | Residual MLP trained separately for each target | Neural | Measured | 0.07886223 | 0.21209794 | -144.60% | -39.87% | 0/22 |
| 64 | Histogram Gradient Boosting | Trees | Measured | 0.06929373 | 0.22066525 | -108.02% | -48.87% | 1/22 |
| 65 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08549377 | 0.24587363 | -166.65% | -62.99% | 0/22 |
| 66 | Distance-weighted k-NN | Local kernel | Measured | 0.08717466 | 0.22516234 | -164.00% | -51.25% | 0/22 |
| 67 | Sparse interaction search | Symbolic | Measured | 0.08632556 | 0.24659092 | -167.20% | -67.84% | 0/22 |
| 68 | Equal-weight average of in-house models | Ensembles | Measured | 0.08536860 | 0.23164000 | -162.88% | -58.68% | 0/22 |
| 69 | Grammar-guided search | Symbolic | Measured | 0.10582686 | 0.29219780 | -240.50% | -152.47% | 0/22 |
| 70 | CatBoost | Trees | Measured | 0.03739998 | 0.19551490 | -19.01% | -30.42% | 1/22 |
| 71 | XGBoost | Trees | Measured | 0.03334168 | 0.16521746 | -8.51% | -13.93% | 5/22 |
| 72 | Residual MLP trained separately for each target | Neural | Measured | 0.08461358 | 0.23963833 | -163.05% | -59.41% | 0/22 |
| 73 | Histogram Gradient Boosting | Trees | Measured | 0.07046000 | 0.23869192 | -110.79% | -60.99% | 0/22 |
| 74 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08547723 | 0.24653445 | -175.51% | -64.36% | 0/22 |
| 75 | Distance-weighted k-NN | Local kernel | Measured | 0.09053806 | 0.23217250 | -170.84% | -53.07% | 0/22 |
| 76 | Sparse interaction search | Symbolic | Measured | 0.08462474 | 0.24555686 | -162.40% | -67.17% | 0/22 |
| 77 | Equal-weight average of in-house models | Ensembles | Measured | 0.07282962 | 0.23752498 | -123.84% | -57.69% | 0/22 |
| 78 | Grammar-guided search | Symbolic | Measured | 0.08650438 | 0.31015755 | -173.22% | -191.23% | 0/22 |
| 79 | CatBoost | Trees | Measured | 0.04161838 | 0.20978600 | -31.88% | -39.12% | 1/22 |
| 80 | XGBoost | Trees | Measured | 0.04204657 | 0.20656057 | -35.14% | -36.46% | 0/22 |
| 81 | Residual MLP trained separately for each target | Neural | Measured | 0.08655131 | 0.25642443 | -167.44% | -81.52% | 0/22 |
| 82 | Histogram Gradient Boosting | Trees | Measured | 0.06784342 | 0.22074204 | -104.10% | -48.91% | 1/22 |
| 83 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08664969 | 0.25355360 | -168.40% | -78.91% | 0/22 |
| 84 | Distance-weighted k-NN | Local kernel | Measured | 0.08675684 | 0.22539375 | -163.10% | -51.45% | 0/22 |
| 85 | Sparse interaction search | Symbolic | Measured | 0.08520815 | 0.24738399 | -163.58% | -69.47% | 0/22 |
| 86 | Equal-weight average of in-house models | Ensembles | Measured | 0.08488188 | 0.23211364 | -159.69% | -59.86% | 0/22 |
| 87 | Grammar-guided search | Symbolic | Measured | 0.11318950 | 0.29358542 | -275.00% | -151.83% | 0/22 |
| 88 | CatBoost | Trees | Measured | 0.03753150 | 0.19411292 | -19.61% | -29.71% | 3/22 |
| 89 | XGBoost | Trees | Measured | 0.03306863 | 0.16092895 | -8.37% | -12.13% | 4/22 |
| 90 | Residual MLP trained separately for each target | Neural | Measured | 0.08423970 | 0.22937053 | -160.81% | -53.30% | 0/22 |
| 91 | Histogram Gradient Boosting | Trees | Measured | 0.07045490 | 0.23804160 | -110.63% | -60.78% | 0/22 |
| 92 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08660067 | 0.25201576 | -169.39% | -76.12% | 0/22 |
| 93 | Distance-weighted k-NN | Local kernel | Measured | 0.09019927 | 0.23168516 | -170.39% | -53.50% | 0/22 |
| 94 | Sparse interaction search | Symbolic | Measured | 0.08331267 | 0.24047683 | -168.10% | -56.85% | 0/22 |
| 95 | Equal-weight average of in-house models | Ensembles | Measured | 0.07323879 | 0.24126207 | -122.94% | -64.77% | 0/22 |
| 96 | Grammar-guided search | Symbolic | Measured | 0.08699076 | 0.31047661 | -175.06% | -194.07% | 0/22 |
| 97 | CatBoost | Trees | Measured | 0.05881404 | 0.21549511 | -82.63% | -42.77% | 0/22 |
| 98 | XGBoost | Trees | Measured | 0.05964066 | 0.21205420 | -82.68% | -39.20% | 0/22 |
| 99 | Residual MLP trained separately for each target | Neural | Measured | 0.07951842 | 0.21599160 | -148.98% | -42.40% | 0/22 |
| 100 | Histogram Gradient Boosting | Trees | Measured | 0.06810630 | 0.22064471 | -104.65% | -48.81% | 1/22 |
| 101 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08577143 | 0.24846906 | -165.95% | -68.55% | 0/22 |
| 102 | Distance-weighted k-NN | Local kernel | Measured | 0.08748344 | 0.22516265 | -165.07% | -51.71% | 0/22 |
| 103 | Sparse interaction search | Symbolic | Measured | 0.08267636 | 0.24082196 | -157.74% | -56.62% | 0/22 |
| 104 | Equal-weight average of in-house models | Ensembles | Measured | 0.08505565 | 0.23043749 | -160.43% | -56.72% | 0/22 |
| 105 | Grammar-guided search | Symbolic | Measured | 0.10746570 | 0.29261875 | -251.60% | -146.67% | 0/22 |
| 106 | CatBoost | Trees | Measured | 0.03739491 | 0.19613984 | -19.62% | -31.02% | 2/22 |
| 107 | XGBoost | Trees | Measured | 0.03345733 | 0.16309369 | -9.28% | -13.01% | 4/22 |
| 108 | Residual MLP trained separately for each target | Neural | Measured | 0.08658746 | 0.25393419 | -169.36% | -76.26% | 0/22 |
| 109 | Histogram Gradient Boosting | Trees | Measured | 0.07035064 | 0.23792324 | -109.89% | -60.71% | 0/22 |
| 110 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08363239 | 0.24540431 | -158.86% | -61.57% | 0/22 |
| 111 | Distance-weighted k-NN | Local kernel | Measured | 0.08968286 | 0.23282912 | -169.23% | -53.26% | 0/22 |
| 112 | Sparse interaction search | Symbolic | Measured | 0.08563431 | 0.24816252 | -172.22% | -73.60% | 0/22 |
| 113 | Equal-weight average of in-house models | Ensembles | Measured | 0.07303255 | 0.23732848 | -123.31% | -57.92% | 0/22 |
| 114 | Grammar-guided search | Symbolic | Measured | 0.08664276 | 0.30895645 | -173.00% | -191.94% | 0/22 |
| 115 | CatBoost | Trees | Measured | 0.04206189 | 0.21032890 | -33.23% | -38.59% | 1/22 |
| 116 | XGBoost | Trees | Measured | 0.04194835 | 0.20608259 | -34.60% | -36.17% | 0/22 |
| 117 | Residual MLP trained separately for each target | Neural | Measured | 0.08584803 | 0.24676147 | -166.58% | -64.07% | 0/22 |
| 118 | Histogram Gradient Boosting | Trees | Measured | 0.06525816 | 0.22061100 | -96.92% | -48.68% | 1/22 |
| 119 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08393541 | 0.24526405 | -168.51% | -61.27% | 0/22 |
| 120 | Distance-weighted k-NN | Local kernel | Measured | 0.08718958 | 0.22512757 | -163.67% | -51.18% | 0/22 |
| 121 | Sparse interaction search | Symbolic | Measured | 0.08431298 | 0.24331373 | -172.16% | -61.15% | 0/22 |
| 122 | Equal-weight average of in-house models | Ensembles | Measured | 0.08509849 | 0.23252808 | -160.07% | -60.79% | 0/22 |
| 123 | Grammar-guided search | Symbolic | Measured | 0.10455472 | 0.29652391 | -237.32% | -153.96% | 0/22 |
| 124 | CatBoost | Trees | Measured | 0.03776293 | 0.19675321 | -20.11% | -30.79% | 3/22 |
| 125 | XGBoost | Trees | Measured | 0.03345925 | 0.16338535 | -9.88% | -12.89% | 3/22 |
| 126 | Residual MLP trained separately for each target | Neural | Measured | 0.07750989 | 0.21540235 | -140.29% | -44.27% | 0/22 |
| 127 | Histogram Gradient Boosting | Trees | Measured | 0.07036622 | 0.23790345 | -111.46% | -60.67% | 0/22 |
| 128 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08597697 | 0.24967915 | -167.58% | -71.24% | 0/22 |
| 129 | Distance-weighted k-NN | Local kernel | Measured | 0.09064451 | 0.23265178 | -171.47% | -53.14% | 0/22 |
| 130 | Sparse interaction search | Symbolic | Measured | 0.08389332 | 0.24249157 | -159.87% | -60.31% | 0/22 |
| 131 | Equal-weight average of in-house models | Ensembles | Measured | 0.07291025 | 0.23736096 | -125.29% | -57.90% | 0/22 |
| 132 | Grammar-guided search | Symbolic | Measured | 0.10950958 | 0.29040259 | -261.59% | -137.90% | 0/22 |
| 133 | CatBoost | Trees | Measured | 0.04161411 | 0.21012911 | -30.29% | -38.57% | 1/22 |
| 134 | XGBoost | Trees | Measured | 0.04217566 | 0.20606815 | -36.15% | -35.91% | 0/22 |
| 135 | Residual MLP trained separately for each target | Neural | Measured | 0.09011839 | 0.24137162 | -171.34% | -56.12% | 0/22 |
| 136 | Histogram Gradient Boosting | Trees | Measured | 0.07892508 | 0.24045319 | -134.26% | -60.23% | 0/22 |
| 137 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.09190436 | 0.25418659 | -190.25% | -66.05% | 0/22 |
| 138 | Distance-weighted k-NN | Local kernel | Measured | 0.08965915 | 0.23620809 | -169.80% | -54.76% | 0/22 |
| 139 | Sparse interaction search | Symbolic | Measured | 0.09154264 | 0.25069312 | -176.42% | -62.43% | 0/22 |
| 140 | Equal-weight average of in-house models | Ensembles | Measured | 0.09047432 | 0.24268840 | -173.09% | -61.41% | 0/22 |
| 141 | Grammar-guided search | Symbolic | Measured | 0.09208031 | 0.30375463 | -203.03% | -164.64% | 0/22 |
| 142 | CatBoost | Trees | Measured | 0.05733267 | 0.20721679 | -77.88% | -37.80% | 1/22 |
| 143 | XGBoost | Trees | Measured | 0.05586940 | 0.18767867 | -74.33% | -26.00% | 0/22 |
| 144 | Residual MLP trained separately for each target | Neural | Measured | 0.09406333 | 0.25988013 | -183.96% | -77.71% | 0/22 |
| 145 | Histogram Gradient Boosting | Trees | Measured | 0.08053683 | 0.24499187 | -137.21% | -65.37% | 0/22 |
| 146 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.09425738 | 0.25841480 | -196.17% | -78.28% | 0/22 |
| 147 | Distance-weighted k-NN | Local kernel | Measured | 0.09068240 | 0.23219188 | -171.82% | -53.71% | 0/22 |
| 148 | Sparse interaction search | Symbolic | Measured | 0.09435542 | 0.25537676 | -191.54% | -76.65% | 0/22 |
| 149 | Equal-weight average of in-house models | Ensembles | Measured | 0.08384449 | 0.24757227 | -149.02% | -65.62% | 0/22 |
| 150 | Grammar-guided search | Symbolic | Measured | 0.09567009 | 0.28338431 | -209.92% | -134.02% | 0/22 |
| 151 | CatBoost | Trees | Measured | 0.04114933 | 0.21068108 | -30.72% | -39.26% | 1/22 |
| 152 | XGBoost | Trees | Measured | 0.04201104 | 0.20454813 | -34.35% | -36.58% | 0/22 |
| 153 | Residual MLP trained separately for each target | Neural | Measured | 0.09258440 | 0.26364237 | -181.16% | -88.84% | 0/22 |
| 154 | Histogram Gradient Boosting | Trees | Measured | 0.07802279 | 0.23399867 | -131.98% | -57.23% | 0/22 |
| 155 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.09235892 | 0.25468372 | -188.35% | -73.64% | 0/22 |
| 156 | Distance-weighted k-NN | Local kernel | Measured | 0.08947875 | 0.22893304 | -168.61% | -51.94% | 0/22 |
| 157 | Sparse interaction search | Symbolic | Measured | 0.09230274 | 0.25278450 | -191.19% | -69.91% | 0/22 |
| 158 | Equal-weight average of in-house models | Ensembles | Measured | 0.08988005 | 0.23627142 | -173.36% | -58.42% | 0/22 |
| 159 | Grammar-guided search | Symbolic | Measured | 0.09396341 | 0.28697583 | -208.67% | -136.72% | 0/22 |
| 160 | CatBoost | Trees | Measured | 0.03728966 | 0.19557815 | -18.01% | -29.85% | 4/22 |
| 161 | XGBoost | Trees | Measured | 0.03319988 | 0.16432009 | -8.60% | -13.64% | 3/22 |
| 162 | Residual MLP trained separately for each target | Neural | Measured | 0.08717785 | 0.23575857 | -163.66% | -53.71% | 0/22 |
| 163 | Histogram Gradient Boosting | Trees | Measured | 0.07732408 | 0.24255903 | -131.23% | -64.34% | 0/22 |
| 164 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.09017989 | 0.25405594 | -175.14% | -70.27% | 0/22 |
| 165 | Distance-weighted k-NN | Local kernel | Measured | 0.09128872 | 0.23215456 | -173.51% | -53.40% | 0/22 |
| 166 | Sparse interaction search | Symbolic | Measured | 0.08888819 | 0.24691046 | -175.99% | -60.14% | 0/22 |
| 167 | Equal-weight average of in-house models | Ensembles | Measured | 0.07891286 | 0.24347653 | -134.84% | -60.63% | 0/22 |
| 168 | Grammar-guided search | Symbolic | Measured | 0.09024906 | 0.29986354 | -185.90% | -158.64% | 0/22 |
| 169 | CatBoost | Trees | Measured | 0.04126256 | 0.21082486 | -30.06% | -38.58% | 0/22 |
| 170 | XGBoost | Trees | Measured | 0.04220185 | 0.20295134 | -34.98% | -35.37% | 0/22 |
| 171 | Residual MLP trained separately for each target | Neural | Measured | 0.09003958 | 0.26211038 | -175.66% | -85.58% | 0/22 |
| 172 | Histogram Gradient Boosting | Trees | Measured | 0.07515823 | 0.23060384 | -126.29% | -55.94% | 0/22 |
| 173 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08845095 | 0.25124424 | -181.87% | -64.47% | 0/22 |
| 174 | Distance-weighted k-NN | Local kernel | Measured | 0.08682118 | 0.22497991 | -163.33% | -51.15% | 0/22 |
| 175 | Sparse interaction search | Symbolic | Measured | 0.09039189 | 0.26143398 | -177.52% | -88.01% | 0/22 |
| 176 | Equal-weight average of in-house models | Ensembles | Measured | 0.08635901 | 0.23291675 | -170.22% | -56.74% | 0/22 |
| 177 | Grammar-guided search | Symbolic | Measured | 0.09737879 | 0.28697374 | -216.71% | -138.70% | 0/22 |
| 178 | CatBoost | Trees | Measured | 0.03735737 | 0.19728220 | -21.00% | -30.47% | 1/22 |
| 179 | XGBoost | Trees | Measured | 0.03349377 | 0.16548333 | -9.97% | -14.03% | 1/22 |
| 180 | Residual MLP trained separately for each target | Neural | Measured | 0.08874453 | 0.25533268 | -173.39% | -68.38% | 0/22 |
| 181 | Histogram Gradient Boosting | Trees | Measured | 0.07614630 | 0.24229150 | -129.04% | -64.06% | 0/22 |
| 182 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08862188 | 0.25299624 | -172.98% | -67.90% | 0/22 |
| 183 | Distance-weighted k-NN | Local kernel | Measured | 0.09083261 | 0.23221850 | -171.83% | -53.65% | 0/22 |
| 184 | Sparse interaction search | Symbolic | Measured | 0.08883333 | 0.25517090 | -173.32% | -80.15% | 0/22 |
| 185 | Equal-weight average of in-house models | Ensembles | Measured | 0.07738955 | 0.24967518 | -132.24% | -74.29% | 0/22 |
| 186 | Grammar-guided search | Symbolic | Measured | 0.09332564 | 0.28764145 | -201.79% | -142.94% | 0/22 |
| 187 | CatBoost | Trees | Measured | 0.05905739 | 0.21560976 | -81.85% | -43.11% | 0/22 |
| 188 | XGBoost | Trees | Measured | 0.05974225 | 0.21378102 | -82.84% | -40.16% | 0/22 |
| 189 | Residual MLP trained separately for each target | Neural | Measured | 0.08610012 | 0.22915360 | -162.63% | -49.39% | 0/22 |
| 190 | Histogram Gradient Boosting | Trees | Measured | 0.07335298 | 0.22738472 | -121.73% | -54.00% | 0/22 |
| 191 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08739896 | 0.24975702 | -180.20% | -63.80% | 0/22 |
| 192 | Distance-weighted k-NN | Local kernel | Measured | 0.08715171 | 0.22527923 | -163.41% | -51.88% | 0/22 |
| 193 | Sparse interaction search | Symbolic | Measured | 0.08884107 | 0.25189763 | -178.04% | -71.04% | 0/22 |
| 194 | Equal-weight average of in-house models | Ensembles | Measured | 0.08595165 | 0.23227383 | -163.59% | -56.71% | 0/22 |
| 195 | Grammar-guided search | Symbolic | Measured | 0.08892523 | 0.30830929 | -178.90% | -173.02% | 0/22 |
| 196 | CatBoost | Trees | Measured | 0.03743734 | 0.19547746 | -19.80% | -30.14% | 2/22 |
| 197 | XGBoost | Trees | Measured | 0.03340806 | 0.15951152 | -8.88% | -11.94% | 7/22 |
| 198 | Residual MLP trained separately for each target | Neural | Measured | 0.08789982 | 0.25362680 | -171.00% | -68.87% | 0/22 |
| 199 | Histogram Gradient Boosting | Trees | Measured | 0.07430943 | 0.23990192 | -125.44% | -62.53% | 0/22 |
| 200 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08845182 | 0.25467723 | -180.86% | -78.01% | 0/22 |
| 201 | Distance-weighted k-NN | Local kernel | Measured | 0.09128322 | 0.23217354 | -173.27% | -54.52% | 0/22 |
| 202 | Sparse interaction search | Symbolic | Measured | 0.08828010 | 0.26335796 | -173.28% | -99.68% | 0/22 |
| 203 | Equal-weight average of in-house models | Ensembles | Measured | 0.07630242 | 0.24098201 | -135.67% | -60.39% | 0/22 |
| 204 | Grammar-guided search | Symbolic | Measured | 0.10145914 | 0.28521583 | -228.50% | -134.69% | 0/22 |
| 205 | CatBoost | Trees | Measured | 0.04110296 | 0.21065051 | -29.44% | -39.47% | 1/22 |
| 206 | XGBoost | Trees | Measured | 0.04201879 | 0.20686112 | -33.67% | -37.50% | 0/22 |
| 207 | Residual MLP trained separately for each target | Neural | Measured | 0.08845366 | 0.25930965 | -172.31% | -82.97% | 0/22 |
| 208 | Histogram Gradient Boosting | Trees | Measured | 0.07294515 | 0.22692136 | -120.91% | -53.52% | 0/22 |
| 209 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08687549 | 0.24887812 | -172.71% | -62.98% | 0/22 |
| 210 | Distance-weighted k-NN | Local kernel | Measured | 0.08686065 | 0.22481486 | -163.21% | -51.22% | 0/22 |
| 211 | Sparse interaction search | Symbolic | Measured | 0.08541691 | 0.24468383 | -161.31% | -58.41% | 0/22 |
| 212 | Equal-weight average of in-house models | Ensembles | Measured | 0.08535890 | 0.23099259 | -163.74% | -54.25% | 0/22 |
| 213 | Grammar-guided search | Symbolic | Measured | 0.09338243 | 0.29127427 | -203.72% | -143.34% | 0/22 |
| 214 | CatBoost | Trees | Measured | 0.03793343 | 0.19620258 | -21.05% | -30.31% | 3/22 |
| 215 | XGBoost | Trees | Measured | 0.03382819 | 0.16257493 | -10.43% | -12.40% | 5/22 |
| 216 | Residual MLP trained separately for each target | Neural | Measured | 0.08865459 | 0.25774799 | -174.11% | -81.02% | 0/22 |
| 217 | Histogram Gradient Boosting | Trees | Measured | 0.07387758 | 0.23974642 | -123.52% | -62.67% | 0/22 |
| 218 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08827467 | 0.25444955 | -177.71% | -77.73% | 0/22 |
| 219 | Distance-weighted k-NN | Local kernel | Measured | 0.09062401 | 0.23361854 | -171.92% | -53.65% | 0/22 |
| 220 | Sparse interaction search | Symbolic | Measured | 0.08510140 | 0.24170356 | -161.22% | -56.47% | 0/22 |
| 221 | Equal-weight average of in-house models | Ensembles | Measured | 0.07523879 | 0.24514437 | -129.61% | -68.91% | 0/22 |
| 222 | Grammar-guided search | Symbolic | Measured | 0.08868095 | 0.30797101 | -178.31% | -177.06% | 0/22 |
| 223 | CatBoost | Trees | Measured | 0.04144602 | 0.21186785 | -29.86% | -39.93% | 2/22 |
| 224 | XGBoost | Trees | Measured | 0.04182171 | 0.20627820 | -35.21% | -37.55% | 0/22 |
| 225 | Residual MLP trained separately for each target | Neural | Measured | 0.08540623 | 0.22524895 | -162.16% | -47.99% | 0/22 |
| 226 | Histogram Gradient Boosting | Trees | Measured | 0.07208442 | 0.22521722 | -116.37% | -52.49% | 0/22 |
| 227 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08755393 | 0.24926826 | -170.50% | -66.48% | 0/22 |
| 228 | Distance-weighted k-NN | Local kernel | Measured | 0.08682873 | 0.22553342 | -163.40% | -51.61% | 0/22 |
| 229 | Sparse interaction search | Symbolic | Measured | 0.08701204 | 0.24721932 | -168.45% | -64.17% | 0/22 |
| 230 | Equal-weight average of in-house models | Ensembles | Measured | 0.08419693 | 0.22979707 | -157.54% | -53.30% | 0/22 |
| 231 | Grammar-guided search | Symbolic | Measured | 0.09556624 | 0.28844857 | -214.13% | -138.78% | 0/22 |
| 232 | CatBoost | Trees | Measured | 0.05790801 | 0.20625812 | -79.36% | -37.57% | 1/22 |
| 233 | XGBoost | Trees | Measured | 0.05522601 | 0.18748150 | -72.86% | -25.94% | 0/22 |
| 234 | Residual MLP trained separately for each target | Neural | Measured | 0.08576623 | 0.24623743 | -166.03% | -61.53% | 0/22 |
| 235 | Histogram Gradient Boosting | Trees | Measured | 0.07253240 | 0.23920665 | -120.64% | -61.89% | 0/22 |
| 236 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08672001 | 0.25128387 | -169.60% | -70.30% | 0/22 |
| 237 | Distance-weighted k-NN | Local kernel | Measured | 0.09059634 | 0.23279293 | -171.45% | -53.41% | 0/22 |
| 238 | Sparse interaction search | Symbolic | Measured | 0.08390823 | 0.24198539 | -158.47% | -56.90% | 0/22 |
| 239 | Equal-weight average of in-house models | Ensembles | Measured | 0.07531008 | 0.24187348 | -130.67% | -62.86% | 0/22 |
| 240 | Grammar-guided search | Symbolic | Measured | 0.10054401 | 0.29299437 | -224.88% | -149.15% | 0/22 |
| 241 | CatBoost | Trees | Measured | 0.04195515 | 0.21147364 | -32.20% | -39.65% | 1/22 |
| 242 | XGBoost | Trees | Measured | 0.04221731 | 0.20501685 | -36.09% | -35.80% | 0/22 |
| 243 | Residual MLP trained separately for each target | Neural | Measured | 0.08171145 | 0.21854045 | -151.02% | -43.53% | 0/22 |
| 245 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08551012 | 0.24763222 | -166.27% | -62.49% | 0/22 |
| 246 | Distance-weighted k-NN | Local kernel | Measured | 0.08689388 | 0.22463513 | -163.44% | -51.13% | 0/22 |
| 247 | Sparse interaction search | Symbolic | Measured | 0.08576862 | 0.24613047 | -175.84% | -62.02% | 0/22 |
| 248 | Equal-weight average of in-house models | Ensembles | Measured | 0.08439129 | 0.23021797 | -162.93% | -53.80% | 0/22 |
| 249 | Grammar-guided search | Symbolic | Measured | 0.08874450 | 0.30677815 | -179.76% | -176.53% | 0/22 |
| 250 | CatBoost | Trees | Measured | 0.03765510 | 0.19652112 | -20.83% | -31.03% | 1/22 |
| 251 | XGBoost | Trees | Measured | 0.03330087 | 0.16470688 | -9.64% | -13.24% | 3/22 |
| 252 | Residual MLP trained separately for each target | Neural | Measured | 0.08497570 | 0.22510510 | -162.49% | -48.37% | 0/22 |
| 253 | Histogram Gradient Boosting | Trees | Measured | 0.07191883 | 0.23952907 | -118.77% | -62.12% | 0/22 |
| 254 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08456581 | 0.24741815 | -159.58% | -62.19% | 0/22 |
| 255 | Distance-weighted k-NN | Local kernel | Measured | 0.09116355 | 0.23158221 | -172.10% | -53.35% | 0/22 |
| 256 | Sparse interaction search | Symbolic | Measured | 0.08366670 | 0.24108741 | -157.16% | -56.35% | 0/22 |
| 257 | Equal-weight average of in-house models | Ensembles | Measured | 0.07416647 | 0.23969125 | -132.05% | -59.13% | 0/22 |
| 258 | Grammar-guided search | Symbolic | Measured | 0.10424861 | 0.29040292 | -235.06% | -146.23% | 0/22 |
| 259 | CatBoost | Trees | Measured | 0.04204977 | 0.20900045 | -32.04% | -38.72% | 2/22 |
| 260 | XGBoost | Trees | Measured | 0.04126543 | 0.20431387 | -31.11% | -36.38% | 0/22 |
| 261 | Residual MLP trained separately for each target | Neural | Measured | 0.08493633 | 0.22421390 | -161.65% | -48.02% | 0/22 |
| 262 | Histogram Gradient Boosting | Trees | Measured | 0.06966761 | 0.22234976 | -111.74% | -50.05% | 0/22 |
| 263 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08582544 | 0.24666195 | -175.78% | -62.22% | 0/22 |
| 264 | Distance-weighted k-NN | Local kernel | Measured | 0.08610138 | 0.22516971 | -160.50% | -51.63% | 0/22 |
| 265 | Sparse interaction search | Symbolic | Measured | 0.08582111 | 0.24566939 | -167.44% | -62.39% | 0/22 |
| 266 | Equal-weight average of in-house models | Ensembles | Measured | 0.08539348 | 0.22993179 | -166.86% | -53.21% | 0/22 |
| 267 | Grammar-guided search | Symbolic | Measured | 0.09634887 | 0.28921348 | -206.36% | -136.39% | 0/22 |
| 268 | CatBoost | Trees | Measured | 0.03775902 | 0.19479092 | -20.02% | -30.23% | 2/22 |
| 269 | XGBoost | Trees | Measured | 0.03355938 | 0.16620848 | -10.13% | -14.43% | 4/22 |
| 270 | Residual MLP trained separately for each target | Neural | Measured | 0.08697366 | 0.25643526 | -169.33% | -80.23% | 0/22 |
| 271 | Histogram Gradient Boosting | Trees | Measured | 0.07122508 | 0.23998943 | -116.46% | -62.39% | 0/22 |
| 272 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08624458 | 0.24836478 | -168.49% | -66.30% | 0/22 |
| 273 | Distance-weighted k-NN | Local kernel | Measured | 0.09060343 | 0.23347916 | -172.41% | -54.14% | 0/22 |
| 274 | Sparse interaction search | Symbolic | Measured | 0.08330400 | 0.24042922 | -162.83% | -56.14% | 0/22 |
| 275 | Equal-weight average of in-house models | Ensembles | Measured | 0.07381986 | 0.23876944 | -124.57% | -58.25% | 0/22 |
| 276 | Grammar-guided search | Symbolic | Measured | 0.08705918 | 0.30881812 | -175.08% | -182.92% | 0/22 |
| 277 | CatBoost | Trees | Measured | 0.05925551 | 0.21559796 | -83.10% | -43.04% | 0/22 |
| 278 | XGBoost | Trees | Measured | 0.05925509 | 0.21317475 | -82.36% | -39.81% | 0/22 |
| 279 | Residual MLP trained separately for each target | Neural | Measured | 0.07930021 | 0.21152967 | -146.37% | -39.56% | 0/22 |
| 280 | Histogram Gradient Boosting | Trees | Measured | 0.06969356 | 0.22204291 | -109.17% | -49.86% | 1/22 |
| 281 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08654243 | 0.24667371 | -168.16% | -64.38% | 0/22 |
| 282 | Distance-weighted k-NN | Local kernel | Measured | 0.08665923 | 0.22632188 | -162.85% | -51.27% | 0/22 |
| 283 | Sparse interaction search | Symbolic | Measured | 0.08561900 | 0.24500897 | -163.52% | -62.77% | 0/22 |
| 284 | Equal-weight average of in-house models | Ensembles | Measured | 0.08333011 | 0.22758372 | -154.56% | -51.77% | 0/22 |
| 285 | Grammar-guided search | Symbolic | Measured | 0.10811483 | 0.29235536 | -256.27% | -151.37% | 0/22 |
| 286 | CatBoost | Trees | Measured | 0.03738592 | 0.19555632 | -20.41% | -30.87% | 2/22 |
| 287 | XGBoost | Trees | Measured | 0.03317449 | 0.16544941 | -10.36% | -13.82% | 3/22 |
| 288 | Residual MLP trained separately for each target | Neural | Measured | 0.08698696 | 0.25816500 | -171.06% | -85.12% | 0/22 |
| 289 | Histogram Gradient Boosting | Trees | Measured | 0.06997391 | 0.23993701 | -113.12% | -61.66% | 0/22 |
| 290 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08540982 | 0.24663760 | -163.06% | -63.58% | 0/22 |
| 291 | Distance-weighted k-NN | Local kernel | Measured | 0.09040000 | 0.23149559 | -170.43% | -52.55% | 0/22 |
| 292 | Sparse interaction search | Symbolic | Measured | 0.08418422 | 0.24366004 | -160.99% | -60.93% | 0/22 |
| 293 | Equal-weight average of in-house models | Ensembles | Measured | 0.07329685 | 0.23831677 | -121.87% | -57.64% | 0/22 |
| 294 | Grammar-guided search | Symbolic | Measured | 0.09882894 | 0.29065331 | -220.65% | -144.12% | 0/22 |
| 295 | CatBoost | Trees | Measured | 0.04227496 | 0.20864066 | -31.54% | -38.80% | 2/22 |
| 296 | XGBoost | Trees | Measured | 0.04167554 | 0.20489709 | -33.39% | -36.15% | 0/22 |
| 297 | Residual MLP trained separately for each target | Neural | Measured | 0.08174197 | 0.21701216 | -151.98% | -42.56% | 0/22 |
| 298 | Histogram Gradient Boosting | Trees | Measured | 0.06944898 | 0.22076723 | -108.34% | -49.17% | 1/22 |
| 299 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08530305 | 0.24562146 | -163.25% | -62.26% | 0/22 |
| 300 | Distance-weighted k-NN | Local kernel | Measured | 0.08711048 | 0.22484371 | -165.31% | -50.76% | 0/22 |
| 301 | Sparse interaction search | Symbolic | Measured | 0.08565644 | 0.24423556 | -165.37% | -62.46% | 0/22 |
| 302 | Equal-weight average of in-house models | Ensembles | Measured | 0.08438032 | 0.22853750 | -164.88% | -52.54% | 0/22 |
| 303 | Grammar-guided search | Symbolic | Measured | 0.08791241 | 0.30899335 | -178.16% | -189.89% | 0/22 |
| 304 | CatBoost | Trees | Measured | 0.03727279 | 0.19451939 | -20.64% | -29.51% | 1/22 |
| 305 | XGBoost | Trees | Measured | 0.03349368 | 0.16441737 | -10.21% | -13.18% | 3/22 |
| 306 | Residual MLP trained separately for each target | Neural | Measured | 0.08620777 | 0.25245109 | -168.17% | -71.82% | 0/22 |
| 307 | Histogram Gradient Boosting | Trees | Measured | 0.06978088 | 0.23910203 | -110.22% | -61.15% | 0/22 |
| 308 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08434230 | 0.24560771 | -160.76% | -62.31% | 0/22 |
| 309 | Distance-weighted k-NN | Local kernel | Measured | 0.09062625 | 0.23208846 | -172.96% | -53.04% | 0/22 |
| 310 | Sparse interaction search | Symbolic | Measured | 0.08339936 | 0.24068691 | -167.42% | -56.83% | 0/22 |
| 311 | Equal-weight average of in-house models | Ensembles | Measured | 0.07251199 | 0.23746641 | -118.66% | -57.24% | 0/22 |
| 312 | Grammar-guided search | Symbolic | Measured | 0.11030335 | 0.29282960 | -259.70% | -149.92% | 0/22 |
| 313 | CatBoost | Trees | Measured | 0.04071584 | 0.20963496 | -28.14% | -38.56% | 1/22 |
| 314 | XGBoost | Trees | Measured | 0.04207544 | 0.20338351 | -34.81% | -35.42% | 0/22 |
| 315 | Residual MLP trained separately for each target | Neural | Measured | 0.08732868 | 0.25673553 | -170.50% | -82.20% | 0/22 |
| 316 | Histogram Gradient Boosting | Trees | Measured | 0.06929373 | 0.22069073 | -108.02% | -48.91% | 1/22 |
| 317 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08527176 | 0.24510189 | -173.51% | -61.30% | 0/22 |
| 318 | Distance-weighted k-NN | Local kernel | Measured | 0.08664221 | 0.22507509 | -162.76% | -50.96% | 0/22 |
| 319 | Sparse interaction search | Symbolic | Measured | 0.08597749 | 0.24513096 | -165.56% | -64.85% | 0/22 |
| 320 | Equal-weight average of in-house models | Ensembles | Measured | 0.08376951 | 0.22860231 | -156.27% | -51.80% | 0/22 |
| 321 | Grammar-guided search | Symbolic | Measured | 0.10696806 | 0.29294673 | -249.25% | -143.93% | 0/22 |
| 322 | CatBoost | Trees | Measured | 0.05798123 | 0.20625679 | -79.29% | -37.51% | 1/22 |
| 323 | XGBoost | Trees | Measured | 0.05567222 | 0.18857998 | -73.57% | -26.35% | 1/22 |
| 324 | Residual MLP trained separately for each target | Neural | Measured | 0.08398944 | 0.22655860 | -158.53% | -51.21% | 0/22 |
| 325 | Histogram Gradient Boosting | Trees | Measured | 0.07046000 | 0.23870426 | -110.79% | -61.03% | 0/22 |
| 326 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08611351 | 0.24973808 | -170.33% | -71.60% | 0/22 |
| 327 | Distance-weighted k-NN | Local kernel | Measured | 0.08991378 | 0.23316592 | -169.69% | -54.13% | 0/22 |
| 328 | Sparse interaction search | Symbolic | Measured | 0.08323736 | 0.24004318 | -162.93% | -56.30% | 0/22 |
| 329 | Equal-weight average of in-house models | Ensembles | Measured | 0.07406926 | 0.24006036 | -127.72% | -62.32% | 0/22 |
| 330 | Grammar-guided search | Symbolic | Measured | 0.08645515 | 0.30898505 | -172.77% | -192.81% | 0/22 |
| 331 | CatBoost | Trees | Measured | 0.04128818 | 0.21143983 | -31.60% | -39.92% | 0/22 |
| 332 | XGBoost | Trees | Measured | 0.04215865 | 0.20587390 | -36.00% | -36.95% | 0/22 |
| 333 | Residual MLP trained separately for each target | Neural | Measured | 0.08454542 | 0.23428260 | -162.37% | -54.36% | 0/22 |
| 334 | Histogram Gradient Boosting | Trees | Measured | 0.06788637 | 0.22067851 | -104.22% | -48.90% | 1/22 |
| 335 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08694021 | 0.25356485 | -173.69% | -78.94% | 0/22 |
| 336 | Distance-weighted k-NN | Local kernel | Measured | 0.08698925 | 0.22515430 | -163.93% | -51.63% | 0/22 |
| 337 | Sparse interaction search | Symbolic | Measured | 0.08519130 | 0.24588134 | -163.31% | -66.41% | 0/22 |
| 338 | Equal-weight average of in-house models | Ensembles | Measured | 0.08268101 | 0.22782856 | -155.65% | -51.74% | 0/22 |
| 339 | Grammar-guided search | Symbolic | Measured | 0.09766334 | 0.29419173 | -215.84% | -152.45% | 0/22 |
| 340 | CatBoost | Trees | Measured | 0.03754182 | 0.19649112 | -19.68% | -30.52% | 3/22 |
| 341 | XGBoost | Trees | Measured | 0.03309392 | 0.16619401 | -8.79% | -13.64% | 4/22 |
| 342 | Residual MLP trained separately for each target | Neural | Measured | 0.08631336 | 0.25295777 | -168.83% | -72.71% | 0/22 |
| 343 | Histogram Gradient Boosting | Trees | Measured | 0.07046000 | 0.23867846 | -110.79% | -60.98% | 0/22 |
| 344 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08587700 | 0.24879312 | -166.95% | -69.40% | 0/22 |
| 345 | Distance-weighted k-NN | Local kernel | Measured | 0.09081669 | 0.23168355 | -171.76% | -53.10% | 0/22 |
| 346 | Sparse interaction search | Symbolic | Measured | 0.08288153 | 0.23940196 | -161.27% | -55.69% | 0/22 |
| 347 | Equal-weight average of in-house models | Ensembles | Measured | 0.07246665 | 0.24328457 | -120.52% | -67.41% | 0/22 |
| 348 | Grammar-guided search | Symbolic | Measured | 0.09859160 | 0.29293597 | -218.95% | -142.53% | 0/22 |
| 349 | CatBoost | Trees | Measured | 0.04157446 | 0.20944358 | -29.51% | -38.55% | 3/22 |
| 350 | XGBoost | Trees | Measured | 0.04168543 | 0.20587367 | -34.01% | -36.38% | 0/22 |
| 351 | Residual MLP trained separately for each target | Neural | Measured | 0.08659700 | 0.25980060 | -168.13% | -88.31% | 0/22 |
| 352 | Histogram Gradient Boosting | Trees | Measured | 0.06810630 | 0.22048215 | -104.65% | -48.76% | 1/22 |
| 353 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08418495 | 0.24526773 | -170.22% | -61.45% | 0/22 |
| 354 | Distance-weighted k-NN | Local kernel | Measured | 0.08619553 | 0.22565777 | -161.48% | -52.05% | 0/22 |
| 355 | Sparse interaction search | Symbolic | Measured | 0.08599378 | 0.25291611 | -166.06% | -79.46% | 0/22 |
| 356 | Equal-weight average of in-house models | Ensembles | Measured | 0.08588835 | 0.23227573 | -162.83% | -60.01% | 0/22 |
| 357 | Grammar-guided search | Symbolic | Measured | 0.08642859 | 0.31062834 | -171.70% | -192.83% | 0/22 |
| 358 | CatBoost | Trees | Measured | 0.03751870 | 0.19759011 | -20.63% | -30.82% | 2/22 |
| 359 | XGBoost | Trees | Measured | 0.03369457 | 0.16408619 | -10.40% | -13.18% | 4/22 |
| 360 | Residual MLP trained separately for each target | Neural | Measured | 0.07780774 | 0.21606868 | -140.30% | -45.68% | 0/22 |
| 361 | Histogram Gradient Boosting | Trees | Measured | 0.07035465 | 0.23802871 | -109.94% | -60.76% | 0/22 |
| 362 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08461354 | 0.24558987 | -172.36% | -62.00% | 0/22 |
| 363 | Distance-weighted k-NN | Local kernel | Measured | 0.09028059 | 0.23145163 | -170.28% | -53.56% | 0/22 |
| 364 | Sparse interaction search | Symbolic | Measured | 0.08470031 | 0.24498902 | -173.48% | -65.99% | 0/22 |
| 365 | Equal-weight average of in-house models | Ensembles | Measured | 0.07260659 | 0.23725563 | -124.52% | -57.64% | 0/22 |
| 366 | Grammar-guided search | Symbolic | Measured | 0.10412117 | 0.29356488 | -246.41% | -154.39% | 0/22 |
| 367 | CatBoost | Trees | Measured | 0.05913771 | 0.21679973 | -82.64% | -43.18% | 1/22 |
| 368 | XGBoost | Trees | Measured | 0.05936221 | 0.21269209 | -82.49% | -39.13% | 0/22 |
| 369 | Residual MLP trained separately for each target | Neural | Measured | 0.07767009 | 0.21351481 | -142.18% | -40.48% | 0/22 |
| 370 | Histogram Gradient Boosting | Trees | Measured | 0.06526633 | 0.22059745 | -96.97% | -48.65% | 1/22 |
| 371 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08420187 | 0.24573021 | -159.12% | -62.30% | 0/22 |
| 372 | Distance-weighted k-NN | Local kernel | Measured | 0.08730009 | 0.22566800 | -164.20% | -51.33% | 0/22 |
| 373 | Sparse interaction search | Symbolic | Measured | 0.08605260 | 0.25587587 | -166.51% | -84.23% | 0/22 |
| 374 | Equal-weight average of in-house models | Ensembles | Measured | 0.08277249 | 0.22795755 | -156.76% | -51.84% | 0/22 |
| 375 | Grammar-guided search | Symbolic | Measured | 0.10338069 | 0.28973971 | -236.06% | -138.28% | 0/22 |
| 376 | CatBoost | Trees | Measured | 0.03801234 | 0.19459707 | -22.69% | -30.47% | 1/22 |
| 377 | XGBoost | Trees | Measured | 0.03352354 | 0.16585835 | -10.07% | -13.45% | 5/22 |
| 378 | Residual MLP trained separately for each target | Neural | Measured | 0.08690806 | 0.25989248 | -170.13% | -89.05% | 0/22 |
| 379 | Histogram Gradient Boosting | Trees | Measured | 0.07036635 | 0.23791469 | -111.46% | -60.70% | 0/22 |
| 380 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.08600601 | 0.24817045 | -177.38% | -67.86% | 0/22 |
| 381 | Distance-weighted k-NN | Local kernel | Measured | 0.09104108 | 0.23182372 | -172.65% | -53.58% | 0/22 |
| 382 | Sparse interaction search | Symbolic | Measured | 0.08458172 | 0.24537669 | -162.58% | -67.25% | 0/22 |
| 383 | Equal-weight average of in-house models | Ensembles | Measured | 0.07349660 | 0.23775308 | -122.58% | -58.64% | 0/22 |
| 384 | XGBoost | Trees | Measured | 0.04548737 | 0.20627555 | -40.26% | -37.17% | 1/22 |
| 385 | CatBoost | Trees | Measured | 0.04469857 | 0.20975411 | -37.87% | -38.24% | 2/22 |
| 386 | Random Forest | Trees | Measured | 0.06240217 | 0.22483246 | -90.32% | -47.34% | 0/22 |
| 387 | Lasso | Linear additive | Measured | 0.07766663 | 0.29239494 | -134.47% | -93.11% | 0/22 |
| 388 | scikit-learn MLP (64, 32) | Neural | Measured | 0.06006834 | 0.20580384 | -84.42% | -37.82% | 1/22 |
| 389 | FT-Transformer | Neural | Measured | 0.13556448 | 0.30263636 | -371.03% | -151.44% | 0/22 |
| 390 | Generalized Additive Models | Linear additive | Measured | 0.09409160 | 0.24125484 | -192.94% | -69.96% | 0/22 |
| 391 | Sparse Gaussian Process | Local kernel | Measured | 0.09490415 | 0.29456688 | -205.42% | -129.43% | 0/22 |
| 392 | Extra Trees | Trees | Measured | 0.08566338 | 0.25941233 | -166.15% | -75.00% | 0/22 |
| 393 | EBM | Linear additive | Measured | 0.07103734 | 0.27099659 | -110.93% | -78.11% | 0/22 |
| 394 | Out-of-fold stacking | Ensembles | Measured | 0.09160985 | 0.24681644 | -184.20% | -62.16% | 0/22 |
| 395 | Bayesian logistic regression | Probabilistic | Measured | 0.09447625 | 0.29572543 | -196.97% | -96.33% | 0/22 |
| 396 | SVM classifier | Local kernel | Measured | 0.12319970 | 0.23203351 | -602.52% | -62.84% | 0/22 |
| 397 | Mixture by regime | Ensembles | Measured | 0.09516371 | 0.27938479 | -198.39% | -92.10% | 0/22 |
| 398 | RuleFit | Trees | Measured | 0.07161246 | 0.25070267 | -117.70% | -60.71% | 0/22 |
| 399 | Gaussian mixture regimes | Unsupervised | Measured | 0.12704994 | 0.37871213 | -339.62% | -315.14% | 0/22 |
| 400 | Nystrom approximation | Local kernel | Measured | 0.08106923 | 0.26238635 | -157.95% | -78.86% | 0/22 |
| 401 | Approximate k-NN | Local kernel | Measured | 0.08257992 | 0.21943622 | -151.98% | -46.52% | 0/22 |
| 402 | Constrained GAM | Linear additive | Measured | 0.09078875 | 0.24760165 | -183.79% | -76.25% | 0/22 |
| 403 | Decision Tree | Trees | Measured | 0.06198280 | 0.21586495 | -87.22% | -41.51% | 1/22 |
| 404 | Elastic Net | Linear additive | Measured | 0.09778605 | 0.29249719 | -206.57% | -93.34% | 0/22 |
| 405 | Hierarchical Bayesian regression | Probabilistic | Measured | 0.09130677 | 0.29563632 | -184.77% | -96.09% | 0/22 |
| 406 | Huber regression | Linear additive | Measured | 0.12542943 | 0.25072801 | -270.59% | -65.09% | 0/22 |
| 407 | k-NN | Local kernel | Measured | 0.08273181 | 0.21960020 | -152.48% | -46.52% | 0/22 |
| 408 | Kernel Ridge | Local kernel | Measured | 0.09018719 | 0.27507030 | -183.37% | -79.83% | 0/22 |
| 409 | Linear discriminant analysis | Probabilistic | Measured | 0.09842527 | 0.25611364 | -214.08% | -85.90% | 0/22 |
| 410 | Local regression | Local kernel | Measured | 0.08451754 | 0.24229850 | -158.06% | -63.02% | 0/22 |
| 411 | Logistic regression | Linear additive | Measured | 0.08810385 | 0.29268663 | -172.27% | -93.62% | 1/22 |
| 412 | Naive Bayes | Probabilistic | Measured | 0.21223742 | 0.29593141 | -609.43% | -134.19% | 0/22 |
| 413 | Oblique Forest | Trees | Measured | 0.08888082 | 0.28680317 | -171.69% | -94.53% | 0/22 |
| 414 | Quadratic discriminant analysis | Probabilistic | Measured | 0.12088145 | 0.25713553 | -295.83% | -82.37% | 0/22 |
| 415 | Quantile regression | Linear additive | Measured | 0.09025856 | 0.25456476 | -177.85% | -67.41% | 0/22 |
| 416 | Random Fourier Features | Local kernel | Measured | 0.09537064 | 0.24807169 | -199.13% | -65.29% | 0/22 |
| 417 | Ridge | Linear additive | Measured | 0.09659481 | 0.29268663 | -200.37% | -93.62% | 0/22 |
| 418 | Robust regression | Linear additive | Measured | 0.08810385 | 0.25098625 | -172.27% | -65.59% | 1/22 |
| 419 | scikit-learn Gradient Boosting | Trees | Measured | 0.08009646 | 0.24824328 | -141.47% | -73.05% | 0/22 |
| 420 | SVR | Local kernel | Measured | 0.09686869 | 0.23203351 | -224.65% | -62.84% | 0/22 |
| 421 | Distance-weighted k-NN | Local kernel | Measured | 0.09182698 | 0.23332995 | -177.79% | -55.08% | 0/22 |
| 422 | Equal-weight average of in-house models | Ensembles | Measured | 0.08167842 | 0.24199626 | -155.27% | -61.26% | 0/22 |
| 423 | Residual MLP trained separately for each target | Neural | Measured | 0.08879186 | 0.24458150 | -175.83% | -65.13% | 0/22 |
| 424 | Histogram Gradient Boosting | Trees | Measured | 0.07818856 | 0.23977863 | -139.66% | -62.14% | 0/22 |
| 425 | Projected ridge logistic and robust regression | Linear additive | Measured | 0.09172018 | 0.25033713 | -194.55% | -66.04% | 0/22 |
| 426 | Sparse interaction search | Symbolic | Measured | 0.08951502 | 0.24721869 | -178.69% | -63.53% | 0/22 |
| 427 | XGBoost | Trees | Screened out on FIT | — | — | — | — | — |
| 428 | CatBoost | Trees | Screened out on FIT | — | — | — | — | — |
| 429 | Random Forest | Trees | Screened out on FIT | — | — | — | — | — |
| 430 | Lasso | Linear additive | Screened out on FIT | — | — | — | — | — |
| 431 | scikit-learn MLP (64, 32) | Neural | Screened out on FIT | — | — | — | — | — |
| 432 | FT-Transformer | Neural | Screened out on FIT | — | — | — | — | — |
| 433 | Generalized Additive Models | Linear additive | Screened out on FIT | — | — | — | — | — |
| 434 | Sparse Gaussian Process | Local kernel | Screened out on FIT | — | — | — | — | — |
| 435 | Extra Trees | Trees | Screened out on FIT | — | — | — | — | — |
| 436 | EBM | Linear additive | Screened out on FIT | — | — | — | — | — |
| 437 | Out-of-fold stacking | Ensembles | Screened out on FIT | — | — | — | — | — |
| 438 | Bayesian logistic regression | Probabilistic | Screened out on FIT | — | — | — | — | — |
| 439 | SVM classifier | Local kernel | Screened out on FIT | — | — | — | — | — |
| 440 | Mixture by regime | Ensembles | Screened out on FIT | — | — | — | — | — |
| 441 | RuleFit | Trees | Screened out on FIT | — | — | — | — | — |
| 442 | Gaussian mixture regimes | Unsupervised | Screened out on FIT | — | — | — | — | — |
| 443 | Nystrom approximation | Local kernel | Screened out on FIT | — | — | — | — | — |
| 444 | Approximate k-NN | Local kernel | Screened out on FIT | — | — | — | — | — |
| 445 | Constrained GAM | Linear additive | Screened out on FIT | — | — | — | — | — |
| 446 | Decision Tree | Trees | Screened out on FIT | — | — | — | — | — |
| 447 | Elastic Net | Linear additive | Screened out on FIT | — | — | — | — | — |
| 448 | Hierarchical Bayesian regression | Probabilistic | Screened out on FIT | — | — | — | — | — |
| 449 | Huber regression | Linear additive | Screened out on FIT | — | — | — | — | — |
| 450 | k-NN | Local kernel | Screened out on FIT | — | — | — | — | — |
| 451 | Kernel Ridge | Local kernel | Screened out on FIT | — | — | — | — | — |
| 452 | Linear discriminant analysis | Probabilistic | Screened out on FIT | — | — | — | — | — |
| 453 | Local regression | Local kernel | Screened out on FIT | — | — | — | — | — |
| 454 | Logistic regression | Linear additive | Screened out on FIT | — | — | — | — | — |
| 455 | Naive Bayes | Probabilistic | Screened out on FIT | — | — | — | — | — |
| 456 | Oblique Forest | Trees | Screened out on FIT | — | — | — | — | — |
| 457 | Quadratic discriminant analysis | Probabilistic | Screened out on FIT | — | — | — | — | — |
| 458 | Quantile regression | Linear additive | Screened out on FIT | — | — | — | — | — |
| 459 | Random Fourier Features | Local kernel | Screened out on FIT | — | — | — | — | — |
| 460 | Ridge | Linear additive | Screened out on FIT | — | — | — | — | — |
| 461 | Robust regression | Linear additive | Screened out on FIT | — | — | — | — | — |
| 462 | scikit-learn Gradient Boosting | Trees | Screened out on FIT | — | — | — | — | — |
| 463 | SVR | Local kernel | Screened out on FIT | — | — | — | — | — |
| 464 | Distance-weighted k-NN | Local kernel | Screened out on FIT | — | — | — | — | — |
| 465 | Equal-weight average of in-house models | Ensembles | Screened out on FIT | — | — | — | — | — |
| 466 | Residual MLP trained separately for each target | Neural | Screened out on FIT | — | — | — | — | — |
| 467 | Histogram Gradient Boosting | Trees | Screened out on FIT | — | — | — | — | — |
| 468 | Projected ridge logistic and robust regression | Linear additive | Screened out on FIT | — | — | — | — | — |
| 469 | Sparse interaction search | Symbolic | Screened out on FIT | — | — | — | — | — |
| 470 | XGBoost | Trees | Screened out on FIT | — | — | — | — | — |
| 471 | CatBoost | Trees | Screened out on FIT | — | — | — | — | — |
| 472 | Random Forest | Trees | Screened out on FIT | — | — | — | — | — |
| 473 | Lasso | Linear additive | Screened out on FIT | — | — | — | — | — |
| 474 | scikit-learn MLP (64, 32) | Neural | Screened out on FIT | — | — | — | — | — |
| 475 | FT-Transformer | Neural | Screened out on FIT | — | — | — | — | — |
| 476 | Generalized Additive Models | Linear additive | Screened out on FIT | — | — | — | — | — |
| 477 | Sparse Gaussian Process | Local kernel | Screened out on FIT | — | — | — | — | — |
| 478 | Extra Trees | Trees | Screened out on FIT | — | — | — | — | — |
| 479 | EBM | Linear additive | Screened out on FIT | — | — | — | — | — |
| 480 | Out-of-fold stacking | Ensembles | Screened out on FIT | — | — | — | — | — |
| 481 | Bayesian logistic regression | Probabilistic | Screened out on FIT | — | — | — | — | — |
| 482 | SVM classifier | Local kernel | Screened out on FIT | — | — | — | — | — |
| 483 | Mixture by regime | Ensembles | Screened out on FIT | — | — | — | — | — |
| 484 | RuleFit | Trees | Screened out on FIT | — | — | — | — | — |
| 485 | Gaussian mixture regimes | Unsupervised | Screened out on FIT | — | — | — | — | — |
| 486 | Nystrom approximation | Local kernel | Screened out on FIT | — | — | — | — | — |
| 487 | Approximate k-NN | Local kernel | Screened out on FIT | — | — | — | — | — |
| 488 | Constrained GAM | Linear additive | Screened out on FIT | — | — | — | — | — |
| 489 | Decision Tree | Trees | Screened out on FIT | — | — | — | — | — |
| 490 | Elastic Net | Linear additive | Screened out on FIT | — | — | — | — | — |
| 491 | Hierarchical Bayesian regression | Probabilistic | Screened out on FIT | — | — | — | — | — |
| 492 | Huber regression | Linear additive | Screened out on FIT | — | — | — | — | — |
| 493 | k-NN | Local kernel | Screened out on FIT | — | — | — | — | — |
| 494 | Kernel Ridge | Local kernel | Screened out on FIT | — | — | — | — | — |
| 495 | Linear discriminant analysis | Probabilistic | Screened out on FIT | — | — | — | — | — |
| 496 | Local regression | Local kernel | Screened out on FIT | — | — | — | — | — |
| 497 | Logistic regression | Linear additive | Screened out on FIT | — | — | — | — | — |
| 498 | Naive Bayes | Probabilistic | Screened out on FIT | — | — | — | — | — |
| 499 | Oblique Forest | Trees | Screened out on FIT | — | — | — | — | — |
| 500 | Quadratic discriminant analysis | Probabilistic | Screened out on FIT | — | — | — | — | — |
| 501 | Quantile regression | Linear additive | Screened out on FIT | — | — | — | — | — |
| 502 | Random Fourier Features | Local kernel | Screened out on FIT | — | — | — | — | — |
| 503 | Ridge | Linear additive | Screened out on FIT | — | — | — | — | — |
| 504 | Robust regression | Linear additive | Screened out on FIT | — | — | — | — | — |
| 505 | scikit-learn Gradient Boosting | Trees | Screened out on FIT | — | — | — | — | — |
| 506 | SVR | Local kernel | Screened out on FIT | — | — | — | — | — |
| 507 | Distance-weighted k-NN | Local kernel | Screened out on FIT | — | — | — | — | — |
| 508 | Equal-weight average of in-house models | Ensembles | Screened out on FIT | — | — | — | — | — |
| 509 | Residual MLP trained separately for each target | Neural | Screened out on FIT | — | — | — | — | — |
| 510 | Histogram Gradient Boosting | Trees | Screened out on FIT | — | — | — | — | — |
| 511 | Projected ridge logistic and robust regression | Linear additive | Screened out on FIT | — | — | — | — | — |
| 512 | Sparse interaction search | Symbolic | Screened out on FIT | — | — | — | — | — |
| 513 | XGBoost | Trees | Screened out on FIT | — | — | — | — | — |
| 514 | CatBoost | Trees | Screened out on FIT | — | — | — | — | — |
| 515 | Random Forest | Trees | Screened out on FIT | — | — | — | — | — |
| 516 | Lasso | Linear additive | Screened out on FIT | — | — | — | — | — |
| 517 | scikit-learn MLP (64, 32) | Neural | Screened out on FIT | — | — | — | — | — |
| 518 | FT-Transformer | Neural | Screened out on FIT | — | — | — | — | — |
| 519 | Generalized Additive Models | Linear additive | Screened out on FIT | — | — | — | — | — |
| 520 | Sparse Gaussian Process | Local kernel | Screened out on FIT | — | — | — | — | — |
| 521 | Extra Trees | Trees | Screened out on FIT | — | — | — | — | — |
| 522 | EBM | Linear additive | Screened out on FIT | — | — | — | — | — |
| 523 | Out-of-fold stacking | Ensembles | Screened out on FIT | — | — | — | — | — |
| 524 | Beta calibration | Probabilistic | Measured | 0.09615715 | 0.25739484 | -201.51% | -70.29% | 0/22 |
| 525 | Decision lists | Symbolic | Measured | 0.08030984 | 0.23877927 | -139.09% | -57.33% | 0/22 |
| 526 | ICA | Unsupervised | Measured | 0.09854902 | 0.27565665 | -233.51% | -114.22% | 0/22 |
| 527 | Independent bagging | Ensembles | Measured | 0.09935670 | 0.25703680 | -220.88% | -69.52% | 0/22 |
| 528 | Isolation scores | Unsupervised | Measured | 0.13407705 | 0.30667331 | -340.91% | -161.60% | 0/22 |
| 529 | Nonnegative matrix factorization | Unsupervised | Measured | 0.10864713 | 0.28164045 | -254.52% | -126.78% | 0/22 |
| 530 | PCA | Unsupervised | Measured | 0.09785807 | 0.27565665 | -218.60% | -114.22% | 0/22 |
| 531 | Per-head expert routing | Ensembles | Measured | 0.09387494 | 0.24669835 | -196.31% | -61.94% | 0/22 |
| 532 | Joint sparse attentive feature masks inspired by TabNet | Neural | Measured | 0.11912020 | 0.26025813 | -293.30% | -108.91% | 0/22 |
| 533 | Clustering feature map | Unsupervised | Measured | 0.11429165 | 0.28449165 | -281.14% | -133.71% | 0/22 |
| 534 | DCNv2 low-rank cross network | Neural | Measured | 0.06588626 | 0.21529554 | -115.19% | -74.37% | 0/22 |
| 535 | Dictionary learning | Unsupervised | Measured | 0.10264593 | 0.28003658 | -243.97% | -124.44% | 0/22 |
| 536 | Distributional boosting | Probabilistic | Measured | 0.06965674 | 0.22977793 | -107.64% | -57.02% | 0/22 |
| 537 | Generalized linear mixed model | Linear additive | Measured | 0.09551037 | 0.29906503 | -198.47% | -100.89% | 0/22 |
| 538 | Joint neural additive model | Neural | Measured | 0.08414842 | 0.24559109 | -165.04% | -90.68% | 0/22 |
| 539 | Quantile forests | Probabilistic | Measured | 0.07090153 | 0.21566734 | -113.64% | -44.02% | 0/22 |
| 540 | Robust PCA | Unsupervised | Measured | 0.09977706 | 0.26407999 | -237.63% | -89.01% | 0/22 |
| 541 | Supervised projection | Unsupervised | Measured | 0.09157626 | 0.25976091 | -208.44% | -87.81% | 0/22 |
| 542 | Attentional factorization machine | Neural | Measured | 0.13552770 | 0.30062409 | -370.97% | -149.93% | 0/22 |
| 543 | Joint tabular BatchEnsemble | Neural | Measured | 0.09041348 | 0.22891750 | -206.80% | -78.53% | 0/22 |
| 544 | Isotonic calibration | Probabilistic | Measured | 0.08902091 | 0.25820382 | -175.91% | -72.02% | 0/22 |
| 545 | MARS splines | Linear additive | Measured | 0.08121025 | 0.23567212 | -169.97% | -54.59% | 0/22 |
| 546 | Robust rank ensemble | Ensembles | Measured | 0.08881956 | 0.28013200 | -174.28% | -78.05% | 0/22 |
| 547 | Sparse rational equations | Symbolic | Measured | 0.08837523 | 0.23620119 | -174.71% | -55.59% | 0/22 |
| 548 | BART | Trees | Measured | 0.08023862 | 0.26829288 | -146.37% | -79.17% | 0/22 |
| 549 | Joint extreme learning machine | Neural | Measured | 0.09055911 | 0.29195544 | -184.57% | -129.31% | 0/22 |
| 550 | Joint mixture density network | Neural | Measured | 0.08892725 | 0.27106857 | -176.92% | -131.90% | 0/22 |
| 551 | NGBoost | Probabilistic | Measured | 0.07199841 | 0.23869919 | -115.00% | -60.73% | 0/22 |
| 552 | Optimal sparse tree | Trees | Measured | 0.13266115 | 0.28231841 | -319.72% | -112.15% | 0/22 |
| 553 | Piecewise symbolic regression | Symbolic | Measured | 0.08066340 | 0.24790593 | -139.24% | -61.84% | 0/22 |
| 554 | Joint radial basis function network | Neural | Measured | 0.09548633 | 0.31866394 | -205.06% | -194.79% | 0/22 |
| 555 | Symbolic regression via genetic programming | Symbolic | Measured | 0.09690884 | 0.25744250 | -212.99% | -67.12% | 0/22 |
| 556 | adaptive boosting | Trees | Measured | 0.11726629 | 0.33689012 | -575.59% | -122.76% | 0/22 |
| 557 | landmark isomap | Unsupervised | Measured | 0.10423512 | 0.26373471 | -261.14% | -79.96% | 0/22 |
| 558 | landmark locally linear embedding | Unsupervised | Measured | 0.13403746 | 0.29341241 | -365.00% | -131.98% | 0/22 |
| 559 | neighborhood components analysis | Local kernel | Measured | 0.08210018 | 0.21179607 | -151.44% | -40.86% | 0/22 |
| 560 | orthogonal matching pursuit | Linear additive | Measured | 0.09885583 | 0.29709144 | -206.98% | -93.84% | 0/22 |
| 561 | passive aggressive learning | Linear additive | Measured | 0.12025831 | 0.26324307 | -496.98% | -78.09% | 0/22 |
| 562 | random tree embedding | Unsupervised | Measured | 0.08825083 | 0.24808916 | -172.36% | -76.53% | 0/22 |
| 563 | factor analysis | Unsupervised | Measured | 0.10884418 | 0.26959472 | -258.30% | -88.26% | 0/22 |
| 564 | gaussian random projection | Unsupervised | Measured | 0.10705840 | 0.26258389 | -308.35% | -79.91% | 0/22 |
| 565 | nearest centroid | Local kernel | Measured | 0.17163541 | 0.28974698 | -413.52% | -105.73% | 0/22 |
| 566 | ward feature agglomeration | Unsupervised | Measured | 0.10262616 | 0.26333869 | -244.58% | -84.30% | 0/22 |
| 567 | Mean Ensemble - Missingness Weighted KNN and Histogram Tree | Mean ensemble | Measured | 0.08361821 | 0.23311984 | -152.44% | -55.76% | 0/22 |
| 568 | Median Ensemble - Missingness Weighted KNN and Projected Linear and Fourier Features | Median ensemble | Measured | 0.09404311 | 0.24878220 | -190.06% | -64.02% | 0/22 |
| 569 | Missingness Gated - Projected Linear or Signed Log Symbolic Regression | Conditional selection | Measured | 0.08418837 | 0.24243918 | -160.49% | -57.57% | 0/22 |
| 570 | Winsorized Mean Ensemble - Weighted KNN and Fourier Features | Mean ensemble | Measured | 0.08770843 | 0.23482330 | -166.23% | -54.40% | 0/22 |
| 571 | Mean Ensemble - Row Energy Gated - Fourier Features or Histogram Tree and Weighted KNN | Mean ensemble | Measured | 0.08487735 | 0.23492135 | -157.32% | -55.18% | 0/22 |
| 572 | Row Energy Gated - Mean Ensemble - Histogram Tree and Projected Linear or Fourier Features | Conditional selection | Measured | 0.08544309 | 0.24588641 | -160.94% | -61.96% | 0/22 |
| 573 | Winsorized Median Ensemble - Histogram Tree and Weighted KNN and Ridge | Median ensemble | Measured | 0.08381116 | 0.23893933 | -157.22% | -57.29% | 0/22 |
| 574 | Mean Ensemble - Rank Gaussian Histogram Tree and Winsorized Symbolic Regression | Mean ensemble | Measured | 0.08316804 | 0.24433867 | -157.66% | -62.02% | 0/22 |
| 575 | Missingness Gated - Fourier Projection Ridge Symbolic | Conditional selection | Measured | 0.09074274 | 0.24747934 | -182.40% | -60.97% | 0/22 |
| 576 | Rank Gaussian Row Energy Gated - Histogram Tree or Ridge | Conditional selection | Measured | 0.07730578 | 0.24760797 | -132.77% | -73.10% | 0/22 |
| 577 | Row Energy Gated - Missingness Projected Linear or Histogram Tree | Conditional selection | Measured | 0.08436169 | 0.25327352 | -157.15% | -66.15% | 0/22 |
| 578 | Row Energy Gated - Missingness Fourier Features or Signed Log Projected Linear | Conditional selection | Measured | 0.08861608 | 0.24667041 | -172.25% | -59.46% | 0/22 |
| 579 | Row Energy Gated - KNN Fourier Trees Projection Ridge | Conditional selection | Measured | 0.08585726 | 0.24486718 | -165.46% | -61.64% | 0/22 |
| 580 | Mean Ensemble - Trees KNN Fourier | Mean ensemble | Measured | 0.07952443 | 0.23898287 | -141.48% | -59.59% | 0/22 |
| 581 | Rank Gaussian Mean Ensemble - Winsorized Ridge and Weighted KNN | Mean ensemble | Measured | 0.07859144 | 0.23740142 | -134.02% | -61.64% | 0/22 |
| 582 | Mean Ensemble - Missingness Projected Linear and Histogram Tree | Mean ensemble | Measured | 0.08502284 | 0.24580346 | -158.98% | -63.62% | 0/22 |
| 583 | Median Ensemble - Missingness Ridge and Projected Linear and Fourier Features | Median ensemble | Measured | 0.09534105 | 0.25417652 | -195.46% | -68.54% | 0/22 |
| 584 | Missingness Gated - Fourier Features or Signed Log Histogram Tree | Conditional selection | Measured | 0.07443111 | 0.23168356 | -123.51% | -53.34% | 0/22 |
| 585 | Winsorized Mean Ensemble - Weighted KNN and Ridge | Mean ensemble | Measured | 0.08904163 | 0.23787550 | -175.96% | -56.17% | 0/22 |
| 586 | Mean Ensemble - Row Energy Gated - Fourier Features or Projected Linear and Weighted KNN | Mean ensemble | Measured | 0.08803300 | 0.23423092 | -168.24% | -53.84% | 0/22 |
| 587 | Row Energy Gated - Mean Ensemble - Histogram Tree and Projected Linear or Ridge | Conditional selection | Measured | 0.08751126 | 0.25056668 | -184.80% | -67.22% | 0/22 |
| 588 | Winsorized Median Ensemble - Histogram Tree and Weighted KNN and Symbolic Regression | Median ensemble | Measured | 0.08394310 | 0.23735958 | -157.72% | -56.89% | 0/22 |
| 589 | Mean Ensemble - Rank Gaussian Weighted KNN and Winsorized Projected Linear | Mean ensemble | Measured | 0.08348062 | 0.23583095 | -151.64% | -55.12% | 0/22 |
| 590 | Missingness Gated - Trees Fourier Ridge Symbolic | Conditional selection | Measured | 0.09121312 | 0.24705839 | -184.03% | -63.65% | 0/22 |
| 591 | Rank Gaussian Row Energy Gated - Histogram Tree or Symbolic Regression | Conditional selection | Measured | 0.07739095 | 0.24625505 | -143.96% | -69.29% | 0/22 |
| 592 | Row Energy Gated - Missingness Projected Linear or Weighted KNN | Conditional selection | Measured | 0.09153020 | 0.25184694 | -176.79% | -61.30% | 0/22 |
| 593 | Row Energy Gated - Missingness Fourier Features or Signed Log Ridge | Conditional selection | Measured | 0.08967296 | 0.25005954 | -176.12% | -63.07% | 0/22 |
| 594 | Row Energy Gated - KNN Fourier Trees Projection Symbolic | Conditional selection | Measured | 0.08612716 | 0.24378728 | -166.03% | -60.07% | 0/22 |
| 595 | Mean Ensemble - Missingness Histogram Tree and Row Energy Gated - Weighted KNN or Ridge | Mean ensemble | Measured | 0.08028930 | 0.24128451 | -151.14% | -62.00% | 0/22 |
| 596 | Rank Gaussian Mean Ensemble - Winsorized Symbolic Regression and Weighted KNN | Mean ensemble | Measured | 0.07867517 | 0.23399913 | -134.02% | -58.97% | 0/22 |
| 597 | Mean Ensemble - Missingness Fourier Features and Histogram Tree | Mean ensemble | Measured | 0.08537699 | 0.24488746 | -159.95% | -63.75% | 0/22 |
| 598 | Median Ensemble - Symbolic Projection Fourier | Median ensemble | Measured | 0.09428983 | 0.25118908 | -191.51% | -65.93% | 0/22 |
| 599 | Missingness Gated - Fourier Features or Signed Log Weighted KNN | Conditional selection | Measured | 0.07746197 | 0.22009010 | -136.61% | -43.43% | 0/22 |
| 600 | Winsorized Mean Ensemble - Weighted KNN and Symbolic Regression | Mean ensemble | Measured | 0.08716096 | 0.23543468 | -168.65% | -54.49% | 0/22 |
| 601 | Mean Ensemble - Row Energy Gated - Fourier Features or Ridge and Weighted KNN | Mean ensemble | Measured | 0.08863136 | 0.23605044 | -175.65% | -55.73% | 0/22 |
| 602 | Row Energy Gated - Trees Projection Symbolic | Conditional selection | Measured | 0.08717195 | 0.24748664 | -178.45% | -61.69% | 0/22 |
| 603 | Winsorized Median Ensemble - Histogram Tree and Projected Linear and Fourier Features | Median ensemble | Measured | 0.09187678 | 0.24886945 | -183.46% | -62.45% | 0/22 |
| 604 | Mean Ensemble - Rank Gaussian Weighted KNN and Winsorized Fourier Features | Mean ensemble | Measured | 0.08357980 | 0.23411220 | -150.94% | -54.59% | 0/22 |
| 605 | Missingness Gated - KNN Fourier Ridge Symbolic | Conditional selection | Measured | 0.09098003 | 0.24598002 | -183.13% | -61.62% | 0/22 |
| 606 | Rank Gaussian Row Energy Gated - Weighted KNN or Histogram Tree | Conditional selection | Measured | 0.07732066 | 0.24648706 | -135.49% | -63.89% | 0/22 |
| 607 | Row Energy Gated - Missingness Projected Linear or Fourier Features | Conditional selection | Measured | 0.08997796 | 0.25117687 | -175.49% | -64.04% | 0/22 |
| 608 | Row Energy Gated - Missingness Fourier Features or Signed Log Symbolic Regression | Conditional selection | Measured | 0.08971626 | 0.24794898 | -186.95% | -60.45% | 0/22 |
| 609 | Row Energy Gated - KNN Fourier Trees Ridge Symbolic | Conditional selection | Measured | 0.08707111 | 0.24564388 | -179.22% | -61.35% | 0/22 |
| 610 | Mean Ensemble - Trees KNN Symbolic | Mean ensemble | Measured | 0.08030553 | 0.23977639 | -150.02% | -59.66% | 0/22 |
| 611 | Rank Gaussian Mean Ensemble - Winsorized Histogram Tree and Projected Linear | Mean ensemble | Measured | 0.07855913 | 0.24436703 | -136.63% | -65.21% | 0/22 |
| 612 | Mean Ensemble - Missingness Ridge and Histogram Tree | Mean ensemble | Measured | 0.08678930 | 0.24755934 | -165.43% | -65.76% | 0/22 |
| 613 | Median Ensemble - Missingness Histogram Tree and Projected Linear and Ridge | Median ensemble | Measured | 0.09359822 | 0.25301105 | -189.14% | -67.46% | 0/22 |
| 614 | Missingness Gated - Fourier Features or Signed Log Projected Linear | Conditional selection | Measured | 0.08429919 | 0.24389450 | -159.30% | -55.47% | 0/22 |
| 615 | Winsorized Mean Ensemble - Projected Linear and Fourier Features | Mean ensemble | Measured | 0.09299668 | 0.25041197 | -185.90% | -63.00% | 0/22 |
| 616 | Mean Ensemble - Fourier Symbolic KNN | Mean ensemble | Measured | 0.08859245 | 0.23481297 | -174.31% | -53.97% | 0/22 |
| 617 | Row Energy Gated - Mean Ensemble - Histogram Tree and Fourier Features or Weighted KNN | Conditional selection | Measured | 0.08714294 | 0.24504591 | -163.18% | -58.72% | 0/22 |
| 618 | Winsorized Median Ensemble - Histogram Tree and Projected Linear and Ridge | Median ensemble | Measured | 0.09226507 | 0.25167442 | -186.97% | -63.86% | 0/22 |
| 619 | Mean Ensemble - Rank Gaussian Weighted KNN and Winsorized Ridge | Mean ensemble | Measured | 0.08483386 | 0.23712351 | -160.39% | -56.31% | 0/22 |
| 620 | Missingness Gated - Projection Fourier Ridge Symbolic | Conditional selection | Measured | 0.09118043 | 0.24492940 | -185.21% | -60.34% | 0/22 |
| 621 | Rank Gaussian Row Energy Gated - Weighted KNN or Projected Linear | Conditional selection | Measured | 0.07631541 | 0.24346607 | -130.00% | -64.89% | 0/22 |
| 622 | Row Energy Gated - Missingness Projected Linear or Ridge | Conditional selection | Measured | 0.09204614 | 0.25585715 | -199.34% | -69.31% | 0/22 |
| 623 | Row Energy Gated - Missingness Ridge or Signed Log Histogram Tree | Conditional selection | Measured | 0.08664554 | 0.25430619 | -165.25% | -66.72% | 0/22 |
| 624 | Row Energy Gated - KNN Fourier Projection Ridge Symbolic | Conditional selection | Measured | 0.08718829 | 0.24532257 | -180.09% | -61.44% | 0/22 |
| 625 | Mean Ensemble - Trees Projection KNN | Mean ensemble | Measured | 0.08318143 | 0.24339022 | -151.47% | -60.04% | 0/22 |
| 626 | Rank Gaussian Mean Ensemble - Winsorized Weighted KNN and Projected Linear | Mean ensemble | Measured | 0.07814900 | 0.23457646 | -133.68% | -58.51% | 0/22 |
| 627 | Mean Ensemble - Missingness Symbolic Regression and Histogram Tree | Mean ensemble | Measured | 0.08478870 | 0.24421166 | -163.52% | -63.07% | 0/22 |
| 628 | Median Ensemble - Missingness Weighted KNN and Projected Linear and Ridge | Median ensemble | Measured | 0.09468353 | 0.25211511 | -192.99% | -66.19% | 0/22 |
| 629 | Missingness Gated - Fourier Features or Signed Log Ridge | Conditional selection | Measured | 0.08742708 | 0.24725198 | -170.98% | -57.68% | 0/22 |
| 630 | Winsorized Mean Ensemble - Projected Linear and Ridge | Mean ensemble | Measured | 0.09488881 | 0.25430082 | -198.32% | -65.35% | 0/22 |
| 631 | Mean Ensemble - Row Energy Gated - Ridge or Histogram Tree and Weighted KNN | Mean ensemble | Measured | 0.08553403 | 0.23646909 | -159.22% | -55.78% | 0/22 |
| 632 | Row Energy Gated - Mean Ensemble - Histogram Tree and Fourier Features or Projected Linear | Conditional selection | Measured | 0.08601246 | 0.24467724 | -164.43% | -60.61% | 0/22 |
| 633 | Winsorized Median Ensemble - Histogram Tree and Projected Linear and Symbolic Regression | Median ensemble | Measured | 0.09039194 | 0.24932015 | -180.35% | -62.58% | 0/22 |
| 634 | Mean Ensemble - Rank Gaussian Weighted KNN and Winsorized Symbolic Regression | Mean ensemble | Measured | 0.08302244 | 0.23476364 | -153.33% | -54.71% | 0/22 |
| 635 | Row Energy Gated - Fourier Trees KNN Projection | Conditional selection | Measured | 0.08673300 | 0.24723584 | -165.63% | -60.52% | 0/22 |
| 636 | Rank Gaussian Row Energy Gated - Weighted KNN or Fourier Features | Conditional selection | Measured | 0.07673268 | 0.24313890 | -131.08% | -64.54% | 0/22 |
| 637 | Row Energy Gated - Missingness Projected Linear or Symbolic Regression | Conditional selection | Measured | 0.09170683 | 0.25277711 | -193.00% | -63.78% | 0/22 |
| 638 | Row Energy Gated - Missingness Ridge or Signed Log Weighted KNN | Conditional selection | Measured | 0.09126363 | 0.25277016 | -177.10% | -62.19% | 0/22 |
| 639 | Row Energy Gated - KNN Ridge Trees Projection Fourier | Conditional selection | Measured | 0.08604763 | 0.24484763 | -164.38% | -60.90% | 0/22 |
| 640 | Mean Ensemble - Trees Projection Fourier | Mean ensemble | Measured | 0.08247466 | 0.24328630 | -150.27% | -61.39% | 0/22 |
| 641 | Rank Gaussian Mean Ensemble - Winsorized Fourier Features and Projected Linear | Mean ensemble | Measured | 0.07950405 | 0.24928896 | -138.22% | -71.15% | 0/22 |
| 642 | Mean Ensemble - Missingness Histogram Tree and Weighted KNN | Ensemble composition | Duplicate of 567 | — | — | — | — | — |
| 643 | Median Ensemble - Missingness Fourier Features and Projected Linear and Ridge | Ensemble composition | Duplicate of 583 | — | — | — | — | — |
| 644 | Missingness Gated - Fourier Features or Signed Log Symbolic Regression | Conditional selection | Measured | 0.08386437 | 0.24226310 | -158.54% | -56.55% | 0/22 |
| 645 | Winsorized Mean Ensemble - Projected Linear and Symbolic Regression | Mean ensemble | Measured | 0.09194400 | 0.25107153 | -186.96% | -62.89% | 0/22 |
| 646 | Mean Ensemble - Row Energy Gated - Ridge or Projected Linear and Weighted KNN | Mean ensemble | Measured | 0.08868969 | 0.23577866 | -170.14% | -54.44% | 0/22 |
| 647 | Row Energy Gated - Mean Ensemble - Histogram Tree and Fourier Features or Ridge | Conditional selection | Measured | 0.08765888 | 0.24905612 | -185.73% | -66.73% | 0/22 |
| 648 | Winsorized Median Ensemble - Histogram Tree and Fourier Features and Ridge | Median ensemble | Measured | 0.09195008 | 0.24978096 | -185.81% | -63.93% | 0/22 |
| 649 | Mean Ensemble - Rank Gaussian Projected Linear and Winsorized Fourier Features | Mean ensemble | Measured | 0.08499917 | 0.24927556 | -157.22% | -64.89% | 0/22 |
| 650 | Row Energy Gated - Ridge Trees KNN Projection | Conditional selection | Measured | 0.08869015 | 0.25110127 | -171.75% | -62.03% | 0/22 |
| 651 | Rank Gaussian Row Energy Gated - Weighted KNN or Ridge | Conditional selection | Measured | 0.07659930 | 0.24750513 | -131.24% | -71.63% | 0/22 |
| 652 | Row Energy Gated - Missingness Fourier Features or Histogram Tree | Conditional selection | Measured | 0.08470322 | 0.25036263 | -159.38% | -65.11% | 0/22 |
| 653 | Row Energy Gated - Missingness Ridge or Signed Log Projected Linear | Conditional selection | Measured | 0.09057323 | 0.25053584 | -178.38% | -60.96% | 0/22 |
| 654 | Row Energy Gated - KNN Ridge Trees Projection Symbolic | Conditional selection | Measured | 0.08676741 | 0.24550451 | -167.93% | -60.68% | 0/22 |
| 655 | Mean Ensemble - Trees Projection Ridge | Mean ensemble | Measured | 0.08323953 | 0.24558794 | -159.93% | -63.79% | 0/22 |
| 656 | Rank Gaussian Mean Ensemble - Winsorized Ridge and Projected Linear | Mean ensemble | Measured | 0.07971917 | 0.25417383 | -139.10% | -75.60% | 0/22 |
| 657 | Mean Ensemble - Missingness Projected Linear and Weighted KNN | Mean ensemble | Measured | 0.09044722 | 0.23789988 | -175.87% | -56.53% | 0/22 |
| 658 | Median Ensemble - Missingness Symbolic Regression and Projected Linear and Ridge | Median ensemble | Measured | 0.09503226 | 0.25422934 | -194.42% | -68.13% | 0/22 |
| 659 | Missingness Gated - Ridge or Signed Log Histogram Tree | Conditional selection | Measured | 0.07475443 | 0.23218752 | -125.71% | -55.39% | 0/22 |
| 660 | Winsorized Mean Ensemble - Fourier Features and Ridge | Mean ensemble | Measured | 0.09486789 | 0.25196801 | -195.76% | -64.40% | 0/22 |
| 661 | Mean Ensemble - Row Energy Gated - Ridge or Fourier Features and Weighted KNN | Mean ensemble | Measured | 0.08859842 | 0.23553069 | -169.35% | -54.46% | 0/22 |
| 662 | Row Energy Gated - Trees Fourier Symbolic | Conditional selection | Measured | 0.08731957 | 0.24597608 | -179.39% | -61.20% | 0/22 |
| 663 | Winsorized Median Ensemble - Histogram Tree and Fourier Features and Symbolic Regression | Median ensemble | Measured | 0.09024475 | 0.24771141 | -179.64% | -61.96% | 0/22 |
| 664 | Mean Ensemble - Rank Gaussian Projected Linear and Winsorized Ridge | Mean ensemble | Measured | 0.08633421 | 0.25296006 | -166.70% | -67.30% | 0/22 |
| 665 | Row Energy Gated - Symbolic Trees KNN Projection | Conditional selection | Measured | 0.08605582 | 0.24841277 | -162.99% | -60.98% | 0/22 |
| 666 | Rank Gaussian Row Energy Gated - Weighted KNN or Symbolic Regression | Conditional selection | Measured | 0.07668447 | 0.24615221 | -142.43% | -67.83% | 0/22 |
| 667 | Row Energy Gated - Missingness Fourier Features or Weighted KNN | Conditional selection | Measured | 0.09187173 | 0.24893605 | -179.02% | -60.26% | 0/22 |
| 668 | Row Energy Gated - Missingness Ridge or Signed Log Fourier Features | Conditional selection | Measured | 0.09110003 | 0.25036472 | -179.72% | -61.45% | 0/22 |
| 669 | Row Energy Gated - KNN Ridge Trees Fourier Symbolic | Conditional selection | Measured | 0.08614068 | 0.24527391 | -165.58% | -60.68% | 0/22 |
| 670 | Mean Ensemble - Trees Projection Symbolic | Mean ensemble | Measured | 0.08325576 | 0.24407982 | -158.81% | -61.45% | 0/22 |
| 671 | Rank Gaussian Mean Ensemble - Winsorized Symbolic Regression and Projected Linear | Mean ensemble | Measured | 0.07954749 | 0.25000040 | -138.20% | -72.69% | 0/22 |
| 672 | Mean Ensemble - Missingness Fourier Features and Weighted KNN | Mean ensemble | Measured | 0.09074908 | 0.23678683 | -176.60% | -56.07% | 0/22 |
| 673 | Median Ensemble - Missingness Histogram Tree and Projected Linear and Symbolic Regression | Median ensemble | Measured | 0.09220378 | 0.24940796 | -187.57% | -64.60% | 0/22 |
| 674 | Missingness Gated - Ridge or Signed Log Weighted KNN | Conditional selection | Measured | 0.07778528 | 0.22059406 | -138.81% | -45.49% | 0/22 |
| 675 | Winsorized Mean Ensemble - Fourier Features and Symbolic Regression | Mean ensemble | Measured | 0.09197110 | 0.24917795 | -184.88% | -62.20% | 0/22 |
| 676 | Mean Ensemble - Row Energy Gated - Ridge or Symbolic Regression and Weighted KNN | Mean ensemble | Measured | 0.08924913 | 0.23636070 | -176.20% | -54.56% | 0/22 |
| 677 | Row Energy Gated - Mean Ensemble - Histogram Tree and Ridge or Weighted KNN | Conditional selection | Measured | 0.08786291 | 0.24676566 | -165.37% | -59.34% | 0/22 |
| 678 | Winsorized Median Ensemble - Histogram Tree and Ridge and Symbolic Regression | Median ensemble | Measured | 0.09049766 | 0.25089037 | -186.89% | -63.69% | 0/22 |
| 679 | Mean Ensemble - Rank Gaussian Projected Linear and Winsorized Symbolic Regression | Mean ensemble | Measured | 0.08420130 | 0.25023761 | -158.48% | -65.83% | 0/22 |
| 680 | Row Energy Gated - Projection Trees KNN Fourier | Conditional selection | Measured | 0.08647191 | 0.25053944 | -163.51% | -62.28% | 0/22 |
| 681 | Rank Gaussian Row Energy Gated - Projected Linear or Histogram Tree | Conditional selection | Measured | 0.07925031 | 0.25216359 | -142.01% | -67.52% | 0/22 |
| 682 | Theil Sen Regression | External | Measured | 0.11816092 | 0.31680506 | -284.08% | -176.35% | 0/22 |
| 683 | Row Energy Gated - Missingness Fourier Features or Projected Linear | Conditional selection | Measured | 0.09074125 | 0.24856739 | -180.26% | -62.15% | 0/22 |
| 684 | Row Energy Gated - Missingness Ridge or Signed Log Symbolic Regression | Conditional selection | Measured | 0.09167341 | 0.25181441 | -193.07% | -61.96% | 0/22 |
| 685 | Row Energy Gated - KNN Ridge Projection Fourier Symbolic | Conditional selection | Measured | 0.08691964 | 0.24534719 | -167.47% | -60.89% | 0/22 |
| 686 | Mean Ensemble - Trees Fourier KNN | Mean ensemble | Measured | 0.08326138 | 0.24183875 | -152.22% | -59.48% | 0/22 |
| 687 | Rank Gaussian Mean Ensemble - Winsorized Histogram Tree and Fourier Features | Mean ensemble | Measured | 0.07896698 | 0.24273688 | -137.69% | -64.55% | 0/22 |
| 688 | Mean Ensemble - Missingness Ridge and Weighted KNN | Mean ensemble | Measured | 0.09209634 | 0.23942393 | -181.84% | -57.93% | 0/22 |
| 689 | Median Ensemble - Missingness Weighted KNN and Projected Linear and Symbolic Regression | Median ensemble | Measured | 0.09270494 | 0.24783150 | -186.71% | -62.78% | 0/22 |
| 690 | Missingness Gated - Ridge or Signed Log Projected Linear | Conditional selection | Measured | 0.08462251 | 0.24439846 | -161.51% | -57.52% | 0/22 |
| 691 | Winsorized Mean Ensemble - Ridge and Symbolic Regression | Mean ensemble | Measured | 0.09378872 | 0.25306299 | -199.79% | -64.49% | 0/22 |
| 692 | Mean Ensemble - Row Energy Gated - Symbolic Regression or Histogram Tree and Weighted KNN | Mean ensemble | Measured | 0.08453148 | 0.23563870 | -155.99% | -55.53% | 0/22 |
| 693 | Row Energy Gated - Mean Ensemble - Histogram Tree and Ridge or Projected Linear | Conditional selection | Measured | 0.08673243 | 0.24639699 | -166.62% | -61.23% | 0/22 |
| 694 | Winsorized Median Ensemble - Weighted KNN and Projected Linear and Fourier Features | Median ensemble | Measured | 0.09205223 | 0.24739535 | -182.69% | -61.23% | 0/22 |
| 695 | Mean Ensemble - Rank Gaussian Fourier Features and Winsorized Ridge | Mean ensemble | Measured | 0.08688591 | 0.25052388 | -168.20% | -65.97% | 0/22 |
| 696 | Row Energy Gated - Ridge Trees KNN Fourier | Conditional selection | Measured | 0.08877059 | 0.25149399 | -171.85% | -62.75% | 0/22 |
| 697 | Rank Gaussian Row Energy Gated - Projected Linear or Weighted KNN | Conditional selection | Measured | 0.08173601 | 0.25557457 | -144.00% | -66.21% | 0/22 |
| 698 | Row Energy Gated - Missingness Fourier Features or Ridge | Conditional selection | Measured | 0.09238767 | 0.25294626 | -201.57% | -68.27% | 0/22 |
| 699 | Row Energy Gated - Missingness Symbolic Regression or Signed Log Histogram Tree | Conditional selection | Measured | 0.08401121 | 0.25161769 | -156.49% | -65.68% | 0/22 |
| 700 | Row Energy Gated - KNN Symbolic Trees Projection Fourier | Conditional selection | Measured | 0.08514723 | 0.24393627 | -161.39% | -60.55% | 0/22 |
| 701 | Mean Ensemble - Trees Fourier Projection | Mean ensemble | Measured | 0.08268117 | 0.24184582 | -152.10% | -60.33% | 0/22 |
| 702 | Rank Gaussian Mean Ensemble - Winsorized Weighted KNN and Fourier Features | Mean ensemble | Measured | 0.07837763 | 0.23280441 | -134.29% | -57.41% | 0/22 |
| 703 | Mean Ensemble - Missingness Symbolic Regression and Weighted KNN | Mean ensemble | Measured | 0.09030220 | 0.23639036 | -179.47% | -55.62% | 0/22 |
| 704 | Median Ensemble - Fourier Projection Symbolic | Ensemble composition | Duplicate of 598 | — | — | — | — | — |
| 705 | Missingness Gated - Ridge or Signed Log Fourier Features | Conditional selection | Measured | 0.08558312 | 0.23919710 | -165.28% | -56.49% | 0/22 |
| 706 | Mean Ensemble - Symbolic Projection KNN | Mean ensemble | Measured | 0.08768713 | 0.23494826 | -166.91% | -54.19% | 0/22 |
| 707 | Row Energy Gated - Mean Ensemble - Histogram Tree and Ridge or Fourier Features | Conditional selection | Measured | 0.08631068 | 0.24609559 | -164.07% | -62.08% | 0/22 |
| 708 | Winsorized Median Ensemble - Weighted KNN and Projected Linear and Ridge | Median ensemble | Measured | 0.09288858 | 0.25051827 | -187.36% | -62.87% | 0/22 |
| 709 | Mean Ensemble - Rank Gaussian Fourier Features and Winsorized Symbolic Regression | Mean ensemble | Measured | 0.08464326 | 0.24813532 | -159.60% | -64.84% | 0/22 |
| 710 | Row Energy Gated - Symbolic Trees KNN Fourier | Conditional selection | Measured | 0.08613626 | 0.24880549 | -163.09% | -61.70% | 0/22 |
| 711 | Rank Gaussian Row Energy Gated - Projected Linear or Fourier Features | Conditional selection | Measured | 0.07866232 | 0.24881543 | -137.60% | -68.17% | 0/22 |
| 712 | Row Energy Gated - Missingness Fourier Features or Symbolic Regression | Conditional selection | Measured | 0.09204836 | 0.24986622 | -195.22% | -62.74% | 0/22 |
| 713 | Row Energy Gated - Missingness Symbolic Regression or Signed Log Weighted KNN | Conditional selection | Measured | 0.08862929 | 0.25008166 | -168.34% | -61.14% | 0/22 |
| 714 | Row Energy Gated - KNN Symbolic Trees Projection Ridge | Conditional selection | Measured | 0.08559711 | 0.24567305 | -164.38% | -61.90% | 0/22 |
| 715 | Mean Ensemble - Trees Fourier Ridge | Mean ensemble | Measured | 0.08331949 | 0.24403647 | -160.68% | -63.23% | 0/22 |
| 716 | Rank Gaussian Mean Ensemble - Winsorized Projected Linear and Fourier Features | Mean ensemble | Measured | 0.07970940 | 0.24912768 | -138.62% | -70.79% | 0/22 |
| 717 | Mean Ensemble - Missingness Histogram Tree and Projected Linear | Ensemble composition | Duplicate of 582 | — | — | — | — | — |
| 718 | Median Ensemble - Missingness Ridge and Projected Linear and Symbolic Regression | Ensemble composition | Duplicate of 658 | — | — | — | — | — |
| 719 | Missingness Gated - Ridge or Signed Log Symbolic Regression | Conditional selection | Measured | 0.08418769 | 0.24276706 | -160.74% | -58.60% | 0/22 |
| 720 | Mean Ensemble - Symbolic Fourier KNN | Mean ensemble | Measured | 0.08759586 | 0.23470029 | -166.12% | -54.21% | 0/22 |
| 721 | Row Energy Gated - Mean Ensemble - Histogram Tree and Ridge or Symbolic Regression | Conditional selection | Measured | 0.08803955 | 0.24769583 | -181.58% | -61.82% | 0/22 |
| 722 | Winsorized Median Ensemble - Weighted KNN and Projected Linear and Symbolic Regression | Median ensemble | Measured | 0.09055227 | 0.24757476 | -178.97% | -60.45% | 0/22 |
| 723 | Mean Ensemble - Rank Gaussian Ridge and Winsorized Symbolic Regression | Mean ensemble | Measured | 0.08472249 | 0.25312297 | -160.43% | -68.87% | 0/22 |
| 724 | Row Energy Gated - Projection Trees KNN Ridge | Conditional selection | Measured | 0.08636814 | 0.25178776 | -164.35% | -63.51% | 0/22 |
| 725 | Rank Gaussian Row Energy Gated - Projected Linear or Ridge | Conditional selection | Measured | 0.07852895 | 0.25318166 | -137.76% | -75.27% | 0/22 |
| 726 | Row Energy Gated - Missingness Symbolic Regression or Signed Log Projected Linear | Conditional selection | Measured | 0.08793889 | 0.24784734 | -169.62% | -59.92% | 0/22 |
| 727 | Row Energy Gated - KNN Symbolic Trees Fourier Ridge | Conditional selection | Measured | 0.08491667 | 0.24548796 | -161.69% | -62.47% | 0/22 |
| 728 | Mean Ensemble - Trees Fourier Symbolic | Mean ensemble | Measured | 0.08333572 | 0.24252835 | -159.56% | -60.89% | 0/22 |
| 729 | Rank Gaussian Mean Ensemble - Winsorized Ridge and Fourier Features | Mean ensemble | Measured | 0.08009599 | 0.25160799 | -140.07% | -73.81% | 0/22 |
| 730 | Mean Ensemble - Missingness Weighted KNN and Projected Linear | Ensemble composition | Duplicate of 657 | — | — | — | — | — |
| 731 | Median Ensemble - Missingness Histogram Tree and Fourier Features and Ridge | Median ensemble | Measured | 0.09368091 | 0.25133385 | -189.38% | -67.52% | 0/22 |
| 732 | Missingness Gated - Symbolic Regression or Signed Log Histogram Tree | Conditional selection | Measured | 0.07473177 | 0.23216310 | -124.14% | -54.49% | 0/22 |
| 733 | Mean Ensemble - Row Energy Gated - Symbolic Regression or Ridge and Weighted KNN | Mean ensemble | Measured | 0.08828548 | 0.23676778 | -174.31% | -56.09% | 0/22 |
| 734 | Row Energy Gated - Mean Ensemble - Histogram Tree and Symbolic Regression or Weighted KNN | Conditional selection | Measured | 0.08697400 | 0.24574878 | -162.47% | -59.07% | 0/22 |
| 735 | Winsorized Median Ensemble - Weighted KNN and Fourier Features and Ridge | Median ensemble | Measured | 0.09270356 | 0.24771712 | -185.54% | -62.45% | 0/22 |
| 736 | Row Energy Gated - Fourier Trees KNN Ridge | Conditional selection | Measured | 0.08670967 | 0.24887688 | -166.57% | -62.47% | 0/22 |
| 737 | Rank Gaussian Row Energy Gated - Projected Linear or Symbolic Regression | Conditional selection | Measured | 0.07861412 | 0.25182874 | -148.95% | -71.46% | 0/22 |
| 738 | Row Energy Gated - Missingness Ridge or Weighted KNN | Conditional selection | Measured | 0.09382888 | 0.25280148 | -185.14% | -61.77% | 0/22 |
| 739 | Row Energy Gated - Missingness Symbolic Regression or Signed Log Fourier Features | Conditional selection | Measured | 0.08846569 | 0.24767622 | -170.96% | -60.40% | 0/22 |
| 740 | Row Energy Gated - KNN Symbolic Projection Fourier Ridge | Conditional selection | Measured | 0.08598160 | 0.24510079 | -164.64% | -61.58% | 0/22 |
| 741 | Mean Ensemble - Missingness Histogram Tree and Row Energy Gated - Ridge or Weighted KNN | Mean ensemble | Measured | 0.08408282 | 0.24360199 | -154.73% | -60.19% | 0/22 |
| 742 | Rank Gaussian Mean Ensemble - Winsorized Symbolic Regression and Fourier Features | Mean ensemble | Measured | 0.07993545 | 0.24796688 | -139.29% | -72.14% | 0/22 |
| 743 | Mean Ensemble - Missingness Fourier Features and Projected Linear | Mean ensemble | Measured | 0.09477057 | 0.25197621 | -192.93% | -66.38% | 0/22 |
| 744 | Median Ensemble - Missingness Weighted KNN and Fourier Features and Ridge | Median ensemble | Measured | 0.09496399 | 0.24997367 | -193.37% | -66.05% | 0/22 |
| 745 | Missingness Gated - Symbolic Regression or Signed Log Weighted KNN | Conditional selection | Measured | 0.07776263 | 0.22056965 | -137.25% | -44.59% | 0/22 |
| 746 | Mean Ensemble - Row Energy Gated - Histogram Tree or Weighted KNN and Projected Linear | Mean ensemble | Measured | 0.08628408 | 0.24502551 | -162.80% | -59.87% | 0/22 |
| 747 | Row Energy Gated - Trees Symbolic Projection | Conditional selection | Measured | 0.08584352 | 0.24538012 | -163.72% | -60.96% | 0/22 |
| 748 | Winsorized Median Ensemble - Weighted KNN and Fourier Features and Symbolic Regression | Median ensemble | Measured | 0.09041368 | 0.24624174 | -177.33% | -59.95% | 0/22 |
| 749 | Row Energy Gated - Symbolic Trees KNN Ridge | Conditional selection | Measured | 0.08603249 | 0.25005381 | -163.93% | -62.93% | 0/22 |
| 750 | Rank Gaussian Row Energy Gated - Fourier Features or Histogram Tree | Conditional selection | Measured | 0.07838261 | 0.25133913 | -138.26% | -70.42% | 0/22 |
| 751 | Row Energy Gated - Missingness Ridge or Projected Linear | Conditional selection | Measured | 0.09269840 | 0.25243282 | -186.38% | -63.66% | 0/22 |
| 752 | Row Energy Gated - Missingness Symbolic Regression or Signed Log Ridge | Conditional selection | Measured | 0.08899578 | 0.25123647 | -173.48% | -63.53% | 0/22 |
| 753 | Row Energy Gated - Projection Fourier Trees KNN Ridge | Conditional selection | Measured | 0.08637477 | 0.24986446 | -164.95% | -62.76% | 0/22 |
| 754 | Mean Ensemble - Trees Ridge Projection | Mean ensemble | Measured | 0.08350260 | 0.24360906 | -154.61% | -61.04% | 0/22 |
| 755 | Rank Gaussian Mean Ensemble - Winsorized Histogram Tree and Ridge | Mean ensemble | Measured | 0.07897635 | 0.24658274 | -138.18% | -67.69% | 0/22 |
| 756 | Mean Ensemble - Missingness Ridge and Projected Linear | Mean ensemble | Measured | 0.09673264 | 0.25557002 | -200.58% | -69.20% | 0/22 |
| 757 | Median Ensemble - Missingness Projected Linear and Fourier Features and Ridge | Ensemble composition | Duplicate of 583 | — | — | — | — | — |
| 758 | Missingness Gated - Symbolic Regression or Signed Log Projected Linear | Conditional selection | Measured | 0.08459985 | 0.24437405 | -159.94% | -56.62% | 0/22 |
| 759 | Mean Ensemble - Row Energy Gated - Histogram Tree or Fourier Features and Projected Linear | Mean ensemble | Measured | 0.08668703 | 0.24595118 | -166.31% | -62.70% | 0/22 |
| 760 | Row Energy Gated - Trees Symbolic Fourier | Conditional selection | Measured | 0.08542176 | 0.24507872 | -161.16% | -61.80% | 0/22 |
| 761 | Winsorized Median Ensemble - Weighted KNN and Ridge and Symbolic Regression | Median ensemble | Measured | 0.09115962 | 0.24893030 | -189.34% | -61.32% | 0/22 |
| 762 | Row Energy Gated - Projection Trees KNN Symbolic | Conditional selection | Measured | 0.08649832 | 0.25111001 | -164.79% | -62.74% | 0/22 |
| 763 | Rank Gaussian Row Energy Gated - Fourier Features or Weighted KNN | Conditional selection | Measured | 0.08086832 | 0.25475011 | -140.25% | -69.11% | 0/22 |
| 764 | Row Energy Gated - Missingness Ridge or Fourier Features | Conditional selection | Measured | 0.09227665 | 0.25213142 | -183.83% | -64.50% | 0/22 |
| 765 | Row Energy Gated - Missingness Histogram Tree or Winsorized Weighted KNN | Conditional selection | Measured | 0.08321373 | 0.24442747 | -150.14% | -59.37% | 0/22 |
| 766 | Row Energy Gated - Projection Fourier Trees KNN Symbolic | Conditional selection | Measured | 0.08650495 | 0.24918671 | -165.39% | -61.98% | 0/22 |
| 767 | Mean Ensemble - Trees Ridge Fourier | Mean ensemble | Measured | 0.08337605 | 0.24349807 | -153.53% | -61.54% | 0/22 |
| 768 | Rank Gaussian Mean Ensemble - Winsorized Weighted KNN and Ridge | Mean ensemble | Measured | 0.07844103 | 0.23663140 | -134.80% | -61.14% | 0/22 |
| 769 | Mean Ensemble - Missingness Symbolic Regression and Projected Linear | Mean ensemble | Measured | 0.09383031 | 0.25161916 | -193.03% | -65.69% | 0/22 |
| 770 | Median Ensemble - Missingness Symbolic Regression and Fourier Features and Ridge | Median ensemble | Measured | 0.09525375 | 0.25236553 | -195.04% | -67.63% | 0/22 |
| 771 | Missingness Gated - Symbolic Regression or Signed Log Fourier Features | Conditional selection | Measured | 0.08556047 | 0.23917269 | -163.71% | -55.60% | 0/22 |
| 772 | Missingness Mean Ensemble - Weighted KNN and Projected Linear | Ensemble composition | Duplicate of 657 | — | — | — | — | — |
| 773 | Mean Ensemble - Row Energy Gated - Histogram Tree or Ridge and Projected Linear | Mean ensemble | Measured | 0.08754303 | 0.24837795 | -174.15% | -65.32% | 0/22 |
| 774 | Row Energy Gated - Mean Ensemble - Histogram Tree and Symbolic Regression or Ridge | Conditional selection | Measured | 0.08748994 | 0.24975899 | -185.02% | -67.07% | 0/22 |
| 775 | Winsorized Median Ensemble - Projected Linear and Fourier Features and Ridge | Median ensemble | Measured | 0.09356859 | 0.25232360 | -189.30% | -64.65% | 0/22 |
| 776 | Row Energy Gated - Fourier Trees KNN Symbolic | Conditional selection | Measured | 0.08683985 | 0.24819912 | -167.01% | -61.70% | 0/22 |
| 777 | Rank Gaussian Row Energy Gated - Fourier Features or Projected Linear | Conditional selection | Measured | 0.07737737 | 0.24831815 | -132.78% | -71.42% | 0/22 |
| 778 | Row Energy Gated - Missingness Ridge or Symbolic Regression | Conditional selection | Measured | 0.09400551 | 0.25373165 | -201.34% | -64.24% | 0/22 |
| 779 | Row Energy Gated - Missingness Histogram Tree or Winsorized Projected Linear | Conditional selection | Measured | 0.08340690 | 0.24299945 | -154.81% | -58.82% | 0/22 |
| 780 | Row Energy Gated - Projection Fourier Trees Ridge Symbolic | Conditional selection | Measured | 0.09129965 | 0.25155276 | -192.16% | -64.06% | 0/22 |
| 781 | Mean Ensemble - Trees Ridge Symbolic | Mean ensemble | Measured | 0.08415716 | 0.24429159 | -162.07% | -61.61% | 0/22 |
| 782 | Rank Gaussian Mean Ensemble - Winsorized Projected Linear and Ridge | Mean ensemble | Measured | 0.07974226 | 0.25408789 | -139.20% | -75.31% | 0/22 |
| 783 | Median Ensemble - Missingness Histogram Tree and Fourier Features and Symbolic Regression | Median ensemble | Measured | 0.09215897 | 0.24886433 | -187.32% | -64.69% | 0/22 |
| 784 | Row Energy Gated - Mean Ensemble - Weighted KNN and Projected Linear or Histogram Tree | Conditional selection | Measured | 0.07998551 | 0.24701183 | -143.85% | -63.23% | 0/22 |
| 785 | Missingness Gated - Symbolic Regression or Signed Log Ridge | Conditional selection | Measured | 0.08772774 | 0.24773152 | -171.61% | -58.83% | 0/22 |
| 786 | Missingness Mean Ensemble - Weighted KNN and Fourier Features | Ensemble composition | Duplicate of 672 | — | — | — | — | — |
| 787 | Winsorized Median Ensemble - Projected Linear and Fourier Features and Symbolic Regression | Median ensemble | Measured | 0.09250476 | 0.24998565 | -185.49% | -62.60% | 0/22 |
| 788 | Rank Gaussian Row Energy Gated - Fourier Features or Ridge | Conditional selection | Measured | 0.07766126 | 0.25235720 | -134.02% | -78.17% | 0/22 |
| 789 | Mean Ensemble - Missingness Histogram Tree and Fourier Features | Ensemble composition | Duplicate of 597 | — | — | — | — | — |
| 790 | Mean Ensemble - Trees Symbolic Projection | Mean ensemble | Measured | 0.08744444 | 0.24682685 | -172.60% | -62.65% | 0/22 |
| 791 | Missingness Gated - Histogram Tree or Winsorized Weighted KNN | Conditional selection | Measured | 0.08012527 | 0.22586883 | -145.25% | -52.12% | 0/22 |
| 792 | Median Ensemble - Missingness Weighted KNN and Fourier Features and Symbolic Regression | Median ensemble | Measured | 0.09291654 | 0.24760785 | -186.94% | -63.18% | 0/22 |
| 793 | Missingness Gated - Histogram Tree or Winsorized Projected Linear | Conditional selection | Measured | 0.08757516 | 0.24927196 | -169.95% | -63.64% | 0/22 |
| 794 | Missingness Mean Ensemble - Weighted KNN and Ridge | Ensemble composition | Duplicate of 688 | — | — | — | — | — |
| 795 | Rank Gaussian Mean Ensemble - Winsorized Symbolic Regression and Ridge | Mean ensemble | Measured | 0.07994983 | 0.25269729 | -139.74% | -75.50% | 0/22 |
| 796 | Median Ensemble - Projection Fourier Symbolic | Ensemble composition | Duplicate of 598 | — | — | — | — | — |
| 797 | Winsorized Median Ensemble - Projected Linear and Ridge and Symbolic Regression | Median ensemble | Measured | 0.09336339 | 0.25293626 | -197.36% | -64.16% | 0/22 |
| 798 | Row Energy Gated - Missingness Histogram Tree or Winsorized Fourier Features | Conditional selection | Measured | 0.08292960 | 0.24275371 | -152.39% | -59.48% | 0/22 |
| 799 | Row Energy Gated - Missingness Symbolic Regression or Weighted KNN | Conditional selection | Measured | 0.09119455 | 0.25011298 | -176.38% | -60.72% | 0/22 |
| 800 | Mean Ensemble - Signed Log Weighted KNN and Missingness Projected Linear | Mean ensemble | Measured | 0.08700973 | 0.23688723 | -164.07% | -56.19% | 0/22 |
| 801 | Mean Ensemble - Missingness Weighted KNN and Fourier Features | Ensemble composition | Duplicate of 672 | — | — | — | — | — |
| 802 | Row Energy Gated - Missingness Histogram Tree or Winsorized Ridge | Conditional selection | Measured | 0.08484731 | 0.24685974 | -173.29% | -62.61% | 0/22 |
| 803 | Mean Ensemble - Missingness Projected Linear and Fourier Features | Ensemble composition | Duplicate of 743 | — | — | — | — | — |
| 804 | Rank Gaussian Row Energy Gated - Fourier Features or Symbolic Regression | Conditional selection | Measured | 0.07774643 | 0.25100428 | -145.21% | -74.36% | 0/22 |
| 805 | Missingness Gated - Histogram Tree or Winsorized Fourier Features | Conditional selection | Measured | 0.08794588 | 0.24520569 | -172.17% | -63.10% | 0/22 |
| 806 | Winsorized Median Ensemble - Fourier Features and Ridge and Symbolic Regression | Median ensemble | Measured | 0.09335165 | 0.25101236 | -197.29% | -64.02% | 0/22 |
| 807 | Mean Ensemble - Signed Log Weighted KNN and Missingness Fourier Features | Mean ensemble | Measured | 0.08726467 | 0.23580965 | -164.72% | -55.95% | 0/22 |
| 808 | Median Ensemble - Missingness Ridge and Fourier Features and Symbolic Regression | Ensemble composition | Duplicate of 770 | — | — | — | — | — |
| 809 | Mean Ensemble - Row Energy Gated - Weighted KNN or Histogram Tree and Projected Linear | Mean ensemble | Measured | 0.08282445 | 0.24526735 | -153.35% | -61.88% | 0/22 |
| 810 | Missingness Mean Ensemble - Weighted KNN and Symbolic Regression | Ensemble composition | Duplicate of 703 | — | — | — | — | — |
| 811 | Rank Gaussian Mean Ensemble - Winsorized Histogram Tree and Symbolic Regression | Mean ensemble | Measured | 0.07915822 | 0.24265738 | -138.41% | -64.93% | 0/22 |
| 812 | Rank Gaussian Mean Ensemble - Winsorized Fourier Features and Ridge | Mean ensemble | Measured | 0.07990250 | 0.25162968 | -139.72% | -73.80% | 0/22 |
| 813 | Row Energy Gated - Missingness Symbolic Regression or Projected Linear | Conditional selection | Measured | 0.09006407 | 0.24974432 | -177.63% | -62.61% | 0/22 |
| 814 | Row Energy Gated - Mean Ensemble - Weighted KNN and Projected Linear or Ridge | Conditional selection | Measured | 0.08766996 | 0.24959545 | -186.04% | -66.38% | 0/22 |
| 815 | Rank Gaussian Row Energy Gated - Ridge or Histogram Tree | Conditional selection | Measured | 0.07953725 | 0.25483218 | -143.01% | -70.58% | 0/22 |
| 816 | Mean Ensemble - Missingness Ridge and Fourier Features | Mean ensemble | Measured | 0.09693623 | 0.25405675 | -200.85% | -68.77% | 0/22 |
| 817 | Row Energy Gated - Missingness Histogram Tree or Winsorized Symbolic Regression | Conditional selection | Measured | 0.08448996 | 0.24379657 | -169.80% | -59.88% | 0/22 |
| 818 | Missingness Median Ensemble - Histogram Tree and Weighted KNN and Projected Linear | Median ensemble | Measured | 0.08601532 | 0.23908130 | -162.07% | -58.28% | 0/22 |
| 819 | Missingness Mean Ensemble - Projected Linear and Fourier Features | Ensemble composition | Duplicate of 743 | — | — | — | — | — |
| 820 | Rank Gaussian Mean Ensemble - Winsorized Weighted KNN and Symbolic Regression | Mean ensemble | Measured | 0.07851619 | 0.23289338 | -134.74% | -58.03% | 0/22 |
| 821 | Row Energy Gated - Missingness Symbolic Regression or Fourier Features | Conditional selection | Measured | 0.08964231 | 0.24944292 | -175.07% | -63.46% | 0/22 |
| 822 | Row Energy Gated - Ridge Trees KNN Symbolic | Conditional selection | Measured | 0.08879700 | 0.25206455 | -173.13% | -63.20% | 0/22 |
| 823 | Row Energy Gated - Projection Fourier KNN Ridge Symbolic | Conditional selection | Measured | 0.09141681 | 0.25089080 | -192.46% | -63.03% | 0/22 |
| 824 | Mean Ensemble - Trees Symbolic KNN | Mean ensemble | Measured | 0.08314594 | 0.24264949 | -151.72% | -59.85% | 0/22 |
| 825 | Row Energy Gated - Mean Ensemble - Weighted KNN and Projected Linear or Fourier Features | Conditional selection | Measured | 0.08560178 | 0.24491518 | -162.19% | -61.11% | 0/22 |
| 826 | Row Energy Gated - KNN Trees Projection Fourier | Conditional selection | Measured | 0.08353616 | 0.24329680 | -156.21% | -60.48% | 0/22 |
| 827 | Row Energy Gated - Projection Ridge Trees KNN Fourier | Conditional selection | Measured | 0.08750887 | 0.25073025 | -167.28% | -62.38% | 0/22 |
| 828 | Mean Ensemble - Trees Symbolic Projection | Mean ensemble | Measured | 0.08256572 | 0.24265656 | -151.60% | -60.70% | 0/22 |
| 829 | Mean Ensemble - Row Energy Gated - Weighted KNN or Fourier Features and Projected Linear | Mean ensemble | Measured | 0.08676033 | 0.24467159 | -167.26% | -61.60% | 0/22 |
| 830 | Median Ensemble - Missingness Histogram Tree and Ridge and Symbolic Regression | Median ensemble | Measured | 0.09231677 | 0.25090163 | -187.99% | -65.83% | 0/22 |
| 831 | Row Energy Gated - Ridge Trees Projection Fourier | Conditional selection | Measured | 0.09192797 | 0.25191713 | -183.16% | -64.21% | 0/22 |
| 832 | Mean Ensemble - Signed Log Weighted KNN and Missingness Symbolic Regression | Mean ensemble | Measured | 0.08684025 | 0.23541293 | -167.53% | -55.59% | 0/22 |
| 833 | Rank Gaussian Row Energy Gated - Ridge or Projected Linear | Conditional selection | Measured | 0.07853200 | 0.25181120 | -137.53% | -71.58% | 0/22 |
| 834 | Mean Ensemble - Missingness Symbolic Regression and Fourier Features | Mean ensemble | Measured | 0.09406106 | 0.25034384 | -193.49% | -65.48% | 0/22 |
| 835 | Missingness Median Ensemble - Histogram Tree and Weighted KNN and Fourier Features | Median ensemble | Measured | 0.08602576 | 0.23851003 | -161.82% | -58.66% | 0/22 |
| 836 | Row Energy Gated - Projection Ridge Trees KNN Symbolic | Conditional selection | Measured | 0.08753528 | 0.25130082 | -168.56% | -62.84% | 0/22 |
| 837 | Mean Ensemble - Trees Symbolic Fourier | Mean ensemble | Measured | 0.08243917 | 0.24254557 | -150.53% | -61.20% | 0/22 |
| 838 | Mean Ensemble - Row Energy Gated - Weighted KNN or Ridge and Projected Linear | Mean ensemble | Measured | 0.08761633 | 0.24709835 | -175.09% | -64.22% | 0/22 |
| 839 | Row Energy Gated - KNN Projection Symbolic | Conditional selection | Measured | 0.08733065 | 0.24651542 | -179.70% | -60.85% | 0/22 |
| 840 | Missingness Gated - Histogram Tree or Winsorized Ridge | Conditional selection | Measured | 0.09160376 | 0.25268727 | -184.92% | -66.52% | 0/22 |
| 841 | Mean Ensemble - Signed Log Weighted KNN and Missingness Ridge | Mean ensemble | Measured | 0.08856450 | 0.23849881 | -169.71% | -57.98% | 0/22 |
| 842 | Row Energy Gated - Symbolic Trees Projection Fourier | Conditional selection | Measured | 0.08929363 | 0.24922863 | -174.40% | -63.16% | 0/22 |
| 843 | Rank Gaussian Row Energy Gated - Ridge or Weighted KNN | Conditional selection | Measured | 0.08202295 | 0.25824316 | -145.00% | -69.27% | 0/22 |
| 844 | Missingness Gated - Histogram Tree or Winsorized Symbolic Regression | Conditional selection | Measured | 0.08741889 | 0.24671535 | -170.96% | -62.29% | 0/22 |
| 845 | Missingness Mean Ensemble - Projected Linear and Symbolic Regression | Ensemble composition | Duplicate of 769 | — | — | — | — | — |
| 846 | Mean Ensemble - Signed Log Projected Linear and Missingness Fourier Features | Mean ensemble | Measured | 0.09165853 | 0.24967996 | -184.24% | -62.48% | 0/22 |
| 847 | Row Energy Gated - Missingness Weighted KNN or Winsorized Histogram Tree | Conditional selection | Measured | 0.07825676 | 0.24558423 | -138.34% | -62.92% | 0/22 |
| 848 | Row Energy Gated - Projection Ridge Trees Fourier Symbolic | Conditional selection | Measured | 0.09075929 | 0.25157967 | -179.79% | -63.62% | 0/22 |
| 849 | Mean Ensemble - Trees Symbolic Ridge | Mean ensemble | Measured | 0.08320404 | 0.24484721 | -160.18% | -63.61% | 0/22 |
| 850 | Missingness Mean Ensemble - Projected Linear and Ridge | Ensemble composition | Duplicate of 756 | — | — | — | — | — |
| 851 | Mean Ensemble - KNN Symbolic Projection | Mean ensemble | Measured | 0.08751773 | 0.24554725 | -173.54% | -61.55% | 0/22 |
| 852 | Row Energy Gated - Mean Ensemble - Weighted KNN and Fourier Features or Histogram Tree | Conditional selection | Measured | 0.08013979 | 0.24544134 | -144.81% | -62.70% | 0/22 |
| 853 | Median Ensemble - Missingness Projected Linear and Ridge and Symbolic Regression | Ensemble composition | Duplicate of 658 | — | — | — | — | — |
| 854 | Missingness Gated - Weighted KNN or Winsorized Histogram Tree | Conditional selection | Measured | 0.07454889 | 0.23304876 | -123.42% | -55.72% | 0/22 |
| 855 | Rank Gaussian Row Energy Gated - Ridge or Fourier Features | Conditional selection | Measured | 0.07894926 | 0.25148402 | -138.60% | -71.22% | 0/22 |
| 856 | Missingness Median Ensemble - Histogram Tree and Weighted KNN and Symbolic Regression | Median ensemble | Measured | 0.08614818 | 0.23847310 | -165.10% | -58.72% | 0/22 |
| 857 | Rank Gaussian Mean Ensemble - Winsorized Projected Linear and Symbolic Regression | Mean ensemble | Measured | 0.07963132 | 0.24969088 | -138.36% | -71.84% | 0/22 |
| 858 | Missingness Median Ensemble - Histogram Tree and Weighted KNN and Ridge | Median ensemble | Measured | 0.08584173 | 0.24000667 | -161.39% | -59.52% | 0/22 |
| 859 | Missingness Gated - Weighted KNN or Winsorized Projected Linear | Conditional selection | Measured | 0.08734206 | 0.24819359 | -169.05% | -61.60% | 0/22 |
| 860 | Rank Gaussian Row Energy Gated - Ridge or Symbolic Regression | Conditional selection | Measured | 0.07890106 | 0.25449734 | -149.95% | -74.52% | 0/22 |
| 861 | Mean Ensemble - Missingness Histogram Tree and Ridge | Ensemble composition | Duplicate of 612 | — | — | — | — | — |
| 862 | Median Ensemble - Missingness Weighted KNN and Ridge and Symbolic Regression | Median ensemble | Measured | 0.09342193 | 0.24911686 | -189.38% | -64.31% | 0/22 |
| 863 | Mean Ensemble - Row Energy Gated - Fourier Features or Histogram Tree and Projected Linear | Mean ensemble | Measured | 0.08711900 | 0.24904685 | -167.27% | -63.60% | 0/22 |
| 864 | Rank Gaussian Mean Ensemble - Winsorized Fourier Features and Symbolic Regression | Mean ensemble | Measured | 0.07980007 | 0.24770221 | -139.01% | -71.60% | 0/22 |
| 865 | Row Energy Gated - KNN Trees Projection Ridge | Conditional selection | Measured | 0.08398604 | 0.24503358 | -159.20% | -61.84% | 0/22 |
| 866 | Median Ensemble - Missingness Fourier Features and Ridge and Symbolic Regression | Ensemble composition | Duplicate of 770 | — | — | — | — | — |
| 867 | Row Energy Gated - Rank Gaussian Histogram Tree or Weighted KNN | Conditional selection | Measured | 0.08477694 | 0.24412884 | -154.97% | -58.88% | 0/22 |
| 868 | Missingness Mean Ensemble - Fourier Features and Ridge | Ensemble composition | Duplicate of 816 | — | — | — | — | — |
| 869 | Row Energy Gated - Rank Gaussian Histogram Tree or Projected Linear | Conditional selection | Measured | 0.08364645 | 0.24376018 | -156.21% | -60.77% | 0/22 |
| 870 | Mean Ensemble - Missingness Weighted KNN and Ridge | Ensemble composition | Duplicate of 688 | — | — | — | — | — |
| 871 | Rank Gaussian Row Energy Gated - Symbolic Regression or Histogram Tree | Conditional selection | Measured | 0.07931833 | 0.25217798 | -140.94% | -71.31% | 0/22 |
| 872 | Mean Ensemble - Signed Log Projected Linear and Missingness Ridge | Mean ensemble | Measured | 0.09341709 | 0.25312682 | -190.66% | -65.06% | 0/22 |
| 873 | Row Energy Gated - Rank Gaussian Histogram Tree or Fourier Features | Conditional selection | Measured | 0.08322470 | 0.24345878 | -153.66% | -61.62% | 0/22 |
| 874 | Mean Ensemble - Missingness Projected Linear and Ridge | Ensemble composition | Duplicate of 756 | — | — | — | — | — |
| 875 | Missingness Median Ensemble - Histogram Tree and Projected Linear and Fourier Features | Median ensemble | Measured | 0.09353161 | 0.24998955 | -188.92% | -65.80% | 0/22 |
| 876 | Rank Gaussian Mean Ensemble - Winsorized Ridge and Symbolic Regression | Mean ensemble | Measured | 0.08001447 | 0.25253852 | -139.83% | -75.18% | 0/22 |
| 877 | Missingness Gated - Weighted KNN or Winsorized Fourier Features | Conditional selection | Measured | 0.08771279 | 0.24412731 | -171.27% | -61.06% | 0/22 |
| 878 | Row Energy Gated - Symbolic Trees Projection Ridge | Conditional selection | Measured | 0.08974351 | 0.25096541 | -177.39% | -64.52% | 0/22 |
| 879 | Median Ensemble - Rank Gaussian Projected Linear and Histogram Tree and Weighted KNN | Median ensemble | Measured | 0.08105960 | 0.23772859 | -144.14% | -58.67% | 0/22 |
| 880 | Missingness Mean Ensemble - Fourier Features and Symbolic Regression | Ensemble composition | Duplicate of 834 | — | — | — | — | — |
| 881 | Row Energy Gated - Missingness Symbolic Regression or Ridge | Conditional selection | Measured | 0.09171049 | 0.25412319 | -198.93% | -68.73% | 0/22 |
| 882 | Mean Ensemble - Missingness Fourier Features and Ridge | Ensemble composition | Duplicate of 816 | — | — | — | — | — |
| 883 | Row Energy Gated - KNN Trees Projection Symbolic | Conditional selection | Measured | 0.08425594 | 0.24395367 | -159.76% | -60.26% | 0/22 |
| 884 | Mean Ensemble - Signed Log Fourier Features and Missingness Ridge | Mean ensemble | Measured | 0.09372610 | 0.25040120 | -189.23% | -63.43% | 0/22 |
| 885 | Rank Gaussian Row Energy Gated - Symbolic Regression or Weighted KNN | Conditional selection | Measured | 0.08180403 | 0.25558896 | -142.93% | -70.00% | 0/22 |
| 886 | Missingness Median Ensemble - Histogram Tree and Projected Linear and Ridge | Ensemble composition | Duplicate of 613 | — | — | — | — | — |
| 887 | Row Energy Gated - KNN Fourier Symbolic | Conditional selection | Measured | 0.08748493 | 0.24494493 | -180.65% | -60.33% | 0/22 |
| 888 | Missingness Gated - Weighted KNN or Winsorized Ridge | Conditional selection | Measured | 0.09137066 | 0.25160890 | -184.02% | -64.49% | 0/22 |
| 889 | Mean Ensemble - Fourier Symbolic Projection | Mean ensemble | Measured | 0.09181229 | 0.24932675 | -187.46% | -63.27% | 0/22 |
| 890 | Mean Ensemble - Signed Log Projected Linear and Missingness Symbolic Regression | Mean ensemble | Measured | 0.09077582 | 0.24950433 | -182.51% | -62.24% | 0/22 |
| 891 | Median Ensemble - Rank Gaussian Fourier Features and Histogram Tree and Weighted KNN | Median ensemble | Measured | 0.08140766 | 0.23648119 | -144.66% | -57.18% | 0/22 |
| 892 | Missingness Mean Ensemble - Ridge and Symbolic Regression | Mean ensemble | Measured | 0.09595097 | 0.25386080 | -200.79% | -68.18% | 0/22 |
| 893 | Row Energy Gated - Missingness Weighted KNN or Winsorized Projected Linear | Conditional selection | Measured | 0.08382575 | 0.24290045 | -157.01% | -57.83% | 0/22 |
| 894 | Missingness Median Ensemble - Histogram Tree and Projected Linear and Symbolic Regression | Ensemble composition | Duplicate of 673 | — | — | — | — | — |
| 895 | Row Energy Gated - Mean Ensemble - Weighted KNN and Fourier Features or Ridge | Conditional selection | Measured | 0.08782423 | 0.24802496 | -187.00% | -65.85% | 0/22 |
| 896 | Signed Log Mean Ensemble - Missingness Weighted KNN and Histogram Tree | Mean ensemble | Measured | 0.08040318 | 0.23244064 | -142.22% | -55.72% | 0/22 |
| 897 | Row Energy Gated - Projection Ridge KNN Fourier Symbolic | Conditional selection | Measured | 0.09104166 | 0.25083773 | -179.60% | -62.61% | 0/22 |
| 898 | Signed Log Mean Ensemble - Missingness Projected Linear and Histogram Tree | Mean ensemble | Measured | 0.08241811 | 0.24380024 | -152.03% | -60.49% | 0/22 |
| 899 | Mean Ensemble - KNN Trees Projection | Mean ensemble | Measured | 0.08477025 | 0.23264667 | -156.98% | -53.49% | 0/22 |
| 900 | Missingness Gated - Weighted KNN or Winsorized Symbolic Regression | Conditional selection | Measured | 0.08718579 | 0.24563698 | -170.06% | -60.26% | 0/22 |
| 901 | Row Energy Gated - Fourier Trees Projection Ridge | Conditional selection | Measured | 0.09042070 | 0.24978848 | -180.03% | -64.06% | 0/22 |
| 902 | Median Ensemble - Rank Gaussian Ridge and Histogram Tree and Weighted KNN | Median ensemble | Measured | 0.08114191 | 0.23907438 | -144.49% | -59.69% | 0/22 |
| 903 | Mean Ensemble - Signed Log Fourier Features and Missingness Symbolic Regression | Mean ensemble | Measured | 0.09109282 | 0.24723015 | -183.29% | -60.85% | 0/22 |
| 904 | Row Energy Gated - Mean Ensemble - Weighted KNN and Fourier Features or Projected Linear | Conditional selection | Measured | 0.08617781 | 0.24364609 | -165.70% | -59.74% | 0/22 |
| 905 | Mean Ensemble - Missingness Symbolic Regression and Ridge | Ensemble composition | Duplicate of 892 | — | — | — | — | — |
| 906 | Row Energy Gated - Missingness Weighted KNN or Winsorized Fourier Features | Conditional selection | Measured | 0.08334845 | 0.24265471 | -154.58% | -58.49% | 0/22 |
| 907 | Rank Gaussian Mean Ensemble - Histogram Tree and Weighted KNN | Mean ensemble | Measured | 0.07874529 | 0.23166436 | -136.49% | -55.76% | 0/22 |
| 908 | Row Energy Gated - Projection Symbolic Trees KNN Fourier | Conditional selection | Measured | 0.08622187 | 0.24936055 | -163.03% | -61.80% | 0/22 |
| 909 | Signed Log Mean Ensemble - Missingness Fourier Features and Histogram Tree | Mean ensemble | Measured | 0.08276338 | 0.24188920 | -151.15% | -59.38% | 0/22 |
| 910 | Rank Gaussian Row Energy Gated - Symbolic Regression or Projected Linear | Conditional selection | Measured | 0.07831308 | 0.24915699 | -135.45% | -72.31% | 0/22 |
| 911 | Missingness Median Ensemble - Histogram Tree and Fourier Features and Ridge | Ensemble composition | Duplicate of 731 | — | — | — | — | — |
| 912 | Missingness Gated - Projected Linear or Winsorized Histogram Tree | Conditional selection | Measured | 0.07474929 | 0.23199814 | -125.49% | -54.45% | 0/22 |
| 913 | Row Energy Gated - Mean Ensemble - Weighted KNN and Ridge or Fourier Features | Conditional selection | Measured | 0.08639631 | 0.24506192 | -165.04% | -61.20% | 0/22 |
| 914 | Mean Ensemble - Missingness Histogram Tree and Symbolic Regression | Ensemble composition | Duplicate of 627 | — | — | — | — | — |
| 915 | Median Ensemble - Rank Gaussian Symbolic Regression and Histogram Tree and Weighted KNN | Median ensemble | Measured | 0.08093972 | 0.23737642 | -143.39% | -58.04% | 0/22 |
| 916 | Mean Ensemble - Row Energy Gated - Fourier Features or Ridge and Projected Linear | Mean ensemble | Measured | 0.09191088 | 0.25087785 | -189.01% | -65.94% | 0/22 |
| 917 | Mean Ensemble - Signed Log Ridge and Missingness Symbolic Regression | Mean ensemble | Measured | 0.09254316 | 0.25144703 | -196.55% | -63.63% | 0/22 |
| 918 | Row Energy Gated - Rank Gaussian Weighted KNN or Histogram Tree | Conditional selection | Measured | 0.07627719 | 0.24253046 | -131.95% | -61.30% | 0/22 |
| 919 | Signed Log Mean Ensemble - Missingness Ridge and Histogram Tree | Mean ensemble | Measured | 0.08382621 | 0.24523498 | -160.95% | -61.55% | 0/22 |
| 920 | Rank Gaussian Row Energy Gated - Symbolic Regression or Fourier Features | Conditional selection | Measured | 0.07873034 | 0.24882981 | -136.53% | -71.96% | 0/22 |
| 921 | Mean Ensemble - Missingness Weighted KNN and Symbolic Regression | Ensemble composition | Duplicate of 703 | — | — | — | — | — |
| 922 | Row Energy Gated - Rank Gaussian Histogram Tree or Ridge | Conditional selection | Measured | 0.08529288 | 0.24813905 | -177.51% | -66.88% | 0/22 |
| 923 | Missingness Median Ensemble - Histogram Tree and Fourier Features and Symbolic Regression | Ensemble composition | Duplicate of 783 | — | — | — | — | — |
| 924 | Row Energy Gated - Mean Ensemble - Weighted KNN and Ridge or Projected Linear | Conditional selection | Measured | 0.08681807 | 0.24536332 | -167.60% | -60.35% | 0/22 |
| 925 | Signed Log Mean Ensemble - Missingness Symbolic Regression and Histogram Tree | Mean ensemble | Measured | 0.08173304 | 0.24370684 | -152.94% | -61.73% | 0/22 |
| 926 | Row Energy Gated - Rank Gaussian Weighted KNN or Projected Linear | Conditional selection | Measured | 0.08231522 | 0.24073521 | -152.83% | -58.34% | 0/22 |
| 927 | Missingness Gated - Projected Linear or Winsorized Weighted KNN | Conditional selection | Measured | 0.08009257 | 0.22373983 | -146.42% | -48.82% | 0/22 |
| 928 | Row Energy Gated - Rank Gaussian Histogram Tree or Symbolic Regression | Conditional selection | Measured | 0.08495357 | 0.24505902 | -171.17% | -61.35% | 0/22 |
| 929 | Median Ensemble - Rank Gaussian Weighted KNN and Histogram Tree and Projected Linear | Median ensemble | Measured | 0.08063861 | 0.23841247 | -142.74% | -58.27% | 0/22 |
| 930 | Mean Ensemble - Missingness Projected Linear and Symbolic Regression | Ensemble composition | Duplicate of 769 | — | — | — | — | — |
| 931 | Row Energy Gated - KNN Trees Fourier Ridge | Conditional selection | Measured | 0.08330560 | 0.24484848 | -156.51% | -62.41% | 0/22 |
| 932 | Signed Log Missingness Gated - Histogram Tree or Weighted KNN | Conditional selection | Measured | 0.07773483 | 0.22360842 | -136.83% | -48.67% | 0/22 |
| 933 | Mean Ensemble - Row Energy Gated - Ridge or Fourier Features and Projected Linear | Mean ensemble | Measured | 0.09194827 | 0.25047201 | -183.91% | -64.11% | 0/22 |
| 934 | Missingness Median Ensemble - Histogram Tree and Ridge and Symbolic Regression | Ensemble composition | Duplicate of 830 | — | — | — | — | — |
| 935 | Mean Ensemble - Row Energy Gated - Fourier Features or Weighted KNN and Projected Linear | Mean ensemble | Measured | 0.09065194 | 0.24752541 | -177.66% | -60.49% | 0/22 |
| 936 | Signed Log Mean Ensemble - Missingness Histogram Tree and Weighted KNN | Ensemble composition | Duplicate of 896 | — | — | — | — | — |
| 937 | Rank Gaussian Row Energy Gated - Symbolic Regression or Ridge | Conditional selection | Measured | 0.07859697 | 0.25319605 | -136.69% | -79.05% | 0/22 |
| 938 | Missingness Gated - Projected Linear or Winsorized Fourier Features | Conditional selection | Measured | 0.08791319 | 0.24307669 | -173.34% | -59.79% | 0/22 |
| 939 | Row Energy Gated - Mean Ensemble - Weighted KNN and Ridge or Histogram Tree | Conditional selection | Measured | 0.08078004 | 0.24715856 | -146.71% | -63.31% | 0/22 |
| 940 | Median Ensemble - Rank Gaussian Fourier Features and Histogram Tree and Projected Linear | Median ensemble | Measured | 0.08246860 | 0.24571053 | -148.51% | -61.84% | 0/22 |
| 941 | Row Energy Gated - Missingness Weighted KNN or Winsorized Ridge | Conditional selection | Measured | 0.08526616 | 0.24676074 | -175.48% | -61.61% | 0/22 |
| 942 | Mean Ensemble - Missingness Fourier Features and Symbolic Regression | Ensemble composition | Duplicate of 834 | — | — | — | — | — |
| 943 | Missingness Median Ensemble - Weighted KNN and Projected Linear and Fourier Features | Ensemble composition | Duplicate of 568 | — | — | — | — | — |
| 944 | Mean Ensemble - KNN Trees Fourier | Mean ensemble | Measured | 0.08467899 | 0.23239870 | -156.19% | -53.50% | 0/22 |
| 945 | Signed Log Missingness Gated - Histogram Tree or Projected Linear | Conditional selection | Measured | 0.08455329 | 0.24604769 | -159.63% | -59.58% | 0/22 |
| 946 | Row Energy Gated - Mean Ensemble - Weighted KNN and Ridge or Symbolic Regression | Conditional selection | Measured | 0.08812518 | 0.24666215 | -182.56% | -60.93% | 0/22 |
| 947 | Signed Log Mean Ensemble - Missingness Projected Linear and Weighted KNN | Mean ensemble | Measured | 0.08494598 | 0.23549631 | -158.71% | -54.47% | 0/22 |
| 948 | Row Energy Gated - Symbolic Trees Fourier Ridge | Conditional selection | Measured | 0.08906307 | 0.25078032 | -174.70% | -65.09% | 0/22 |
| 949 | Median Ensemble - Rank Gaussian Ridge and Histogram Tree and Projected Linear | Median ensemble | Measured | 0.08237200 | 0.25077503 | -148.64% | -65.70% | 0/22 |
| 950 | Row Energy Gated - Missingness Weighted KNN or Winsorized Symbolic Regression | Conditional selection | Measured | 0.08490881 | 0.24369756 | -171.99% | -58.89% | 0/22 |
| 951 | Missingness Gated - Projected Linear or Winsorized Ridge | Conditional selection | Measured | 0.09157106 | 0.25055828 | -186.09% | -63.22% | 0/22 |
| 952 | Row Energy Gated - Mean Ensemble - Weighted KNN and Symbolic Regression or Histogram Tree | Conditional selection | Measured | 0.07987964 | 0.24624720 | -143.73% | -62.95% | 0/22 |
| 953 | DeepFM | Neural | Measured | 0.08799292 | 0.24989749 | -177.81% | -98.70% | 0/22 |
| 954 | Highway Network | Neural | Measured | 0.08646614 | 0.23117981 | -178.68% | -79.75% | 0/22 |
| 955 | Local Linear Model Tree | Discovered | Measured | 0.07951939 | 0.23424743 | -137.57% | -52.46% | 0/22 |
| 956 | Ordered Probit | Discovered | Measured | 0.09610332 | 0.25886864 | -199.73% | -83.24% | 0/22 |
| 957 | Projection Pursuit | Discovered | Measured | 0.08822813 | 0.27775544 | -169.14% | -85.28% | 0/22 |
| 958 | Student-t Location and Scale | Discovered | Measured | 0.09628608 | 0.26527735 | -201.10% | -83.92% | 0/22 |
| 959 | Wide and Deep | Neural | Measured | 0.08126107 | 0.22203433 | -160.78% | -80.45% | 0/22 |
| 960 | automatic relevance determination | Probabilistic | Measured | 0.09865433 | 0.29656397 | -205.84% | -93.00% | 0/22 |
| 961 | nearest shrunken centroids | Local kernel | Measured | 0.10481402 | 0.27066301 | -237.29% | -105.65% | 0/22 |
| 962 | Mean Ensemble - Missingness Ridge and Symbolic Regression | Ensemble composition | Duplicate of 892 | — | — | — | — | — |
| 963 | Row Energy Gated - Rank Gaussian Weighted KNN or Fourier Features | Conditional selection | Measured | 0.08189346 | 0.24043381 | -150.28% | -59.19% | 0/22 |
| 964 | Rank Gaussian Mean Ensemble - Weighted KNN and Projected Linear | Mean ensemble | Measured | 0.07847035 | 0.23580375 | -133.69% | -59.44% | 0/22 |
| 965 | Row Energy Gated - Projection Symbolic Trees KNN Ridge | Conditional selection | Measured | 0.08611810 | 0.25060887 | -163.87% | -63.03% | 0/22 |
| 966 | Missingness Median Ensemble - Weighted KNN and Projected Linear and Ridge | Ensemble composition | Duplicate of 628 | — | — | — | — | — |
| 967 | Signed Log Missingness Gated - Histogram Tree or Fourier Features | Conditional selection | Measured | 0.08548479 | 0.24114399 | -163.36% | -58.77% | 0/22 |
| 968 | Mean Ensemble - Row Energy Gated - Ridge or Weighted KNN and Projected Linear | Mean ensemble | Measured | 0.09154533 | 0.24954634 | -180.40% | -61.29% | 0/22 |
| 969 | Signed Log Mean Ensemble - Missingness Fourier Features and Weighted KNN | Mean ensemble | Measured | 0.08520449 | 0.23347905 | -157.34% | -53.13% | 0/22 |
| 970 | Median Ensemble - Symbolic Trees Projection | Median ensemble | Measured | 0.08169149 | 0.24621204 | -145.84% | -62.74% | 0/22 |
| 971 | Row Energy Gated - Missingness Fourier Features or Winsorized Weighted KNN | Conditional selection | Measured | 0.09006724 | 0.24908337 | -173.17% | -60.60% | 0/22 |
| 972 | Missingness Gated - Projected Linear or Winsorized Symbolic Regression | Conditional selection | Measured | 0.08738619 | 0.24458636 | -172.13% | -58.98% | 0/22 |
| 973 | Row Energy Gated - Rank Gaussian Weighted KNN or Ridge | Conditional selection | Measured | 0.08396164 | 0.24511408 | -174.14% | -64.45% | 0/22 |
| 974 | Rank Gaussian Mean Ensemble - Weighted KNN and Fourier Features | Mean ensemble | Measured | 0.07871907 | 0.23412450 | -134.35% | -58.44% | 0/22 |
| 975 | Signed Log Missingness Gated - Histogram Tree or Ridge | Conditional selection | Measured | 0.08768885 | 0.24935391 | -171.33% | -61.85% | 0/22 |
| 976 | Row Energy Gated - Ridge Trees Projection Symbolic | Conditional selection | Measured | 0.09264775 | 0.25257401 | -186.71% | -63.98% | 0/22 |
| 977 | Missingness Median Ensemble - Weighted KNN and Projected Linear and Symbolic Regression | Ensemble composition | Duplicate of 689 | — | — | — | — | — |
| 978 | Signed Log Mean Ensemble - Missingness Ridge and Weighted KNN | Mean ensemble | Measured | 0.08614770 | 0.23672751 | -165.46% | -55.34% | 0/22 |
| 979 | Row Energy Gated - Fourier Trees Projection Symbolic | Conditional selection | Measured | 0.09069059 | 0.24870858 | -180.59% | -62.48% | 0/22 |
| 980 | Signed Log Missingness Gated - Histogram Tree or Symbolic Regression | Conditional selection | Measured | 0.08406279 | 0.24449048 | -158.68% | -60.86% | 0/22 |
| 981 | Rank Gaussian Mean Ensemble - Weighted KNN and Ridge | Mean ensemble | Measured | 0.07876721 | 0.23784380 | -134.80% | -62.06% | 0/22 |
| 982 | Row Energy Gated - Missingness Projected Linear or Winsorized Fourier Features | Conditional selection | Measured | 0.08944156 | 0.25032050 | -173.19% | -61.75% | 0/22 |
| 983 | Median Ensemble - Rank Gaussian Weighted KNN and Histogram Tree and Fourier Features | Median ensemble | Measured | 0.08078840 | 0.23795961 | -142.98% | -58.56% | 0/22 |
| 984 | Row Energy Gated - Missingness Projected Linear or Winsorized Ridge | Conditional selection | Measured | 0.09135927 | 0.25442652 | -194.09% | -64.88% | 0/22 |
| 985 | Mean Ensemble - Signed Log Weighted KNN and Rank Gaussian Projected Linear | Mean ensemble | Measured | 0.08055286 | 0.23640520 | -141.08% | -58.97% | 0/22 |
| 986 | Row Energy Gated - Ridge Trees Fourier Symbolic | Conditional selection | Measured | 0.09202101 | 0.25234341 | -184.36% | -63.99% | 0/22 |
| 987 | Missingness Median Ensemble - Weighted KNN and Fourier Features and Ridge | Ensemble composition | Duplicate of 744 | — | — | — | — | — |
| 988 | Mean Ensemble - Symbolic Trees Projection | Mean ensemble | Measured | 0.08672222 | 0.24977805 | -165.76% | -63.92% | 0/22 |
| 989 | Deep Lattice Network | Neural | Measured | 0.10159408 | 0.27530496 | -247.84% | -124.01% | 0/22 |
| 990 | Missingness Gated - Fourier Features or Winsorized Weighted KNN | Conditional selection | Measured | 0.07976858 | 0.22356375 | -144.47% | -47.79% | 0/22 |
| 991 | Mean Ensemble - Row Energy Gated - Ridge or Histogram Tree and Projected Linear | Mean ensemble | Measured | 0.08801240 | 0.25106777 | -170.00% | -64.39% | 0/22 |
| 992 | Signed Log Mean Ensemble - Missingness Symbolic Regression and Weighted KNN | Mean ensemble | Measured | 0.08429260 | 0.23518928 | -158.35% | -55.22% | 0/22 |
| 993 | Median Ensemble - Rank Gaussian Projected Linear and Histogram Tree and Fourier Features | Median ensemble | Measured | 0.08186427 | 0.24718400 | -146.52% | -63.86% | 0/22 |
| 994 | Row Energy Gated - Mean Ensemble - Weighted KNN and Symbolic Regression or Ridge | Conditional selection | Measured | 0.08756409 | 0.24883083 | -185.92% | -66.11% | 0/22 |
| 995 | Rank Gaussian Mean Ensemble - Weighted KNN and Symbolic Regression | Mean ensemble | Measured | 0.07887380 | 0.23423584 | -134.77% | -59.05% | 0/22 |
| 996 | Row Energy Gated - Projection Trees Fourier Ridge | Conditional selection | Measured | 0.08939872 | 0.25251427 | -175.12% | -65.67% | 0/22 |
| 997 | Signed Log Missingness Gated - Weighted KNN or Histogram Tree | Conditional selection | Measured | 0.07446315 | 0.23285075 | -123.11% | -55.61% | 0/22 |
| 998 | Mean Ensemble - Row Energy Gated - Ridge or Symbolic Regression and Projected Linear | Mean ensemble | Measured | 0.09270568 | 0.25134767 | -190.19% | -64.06% | 0/22 |
| 999 | Missingness Median Ensemble - Weighted KNN and Fourier Features and Symbolic Regression | Ensemble composition | Duplicate of 792 | — | — | — | — | — |
| 1000 | Row Energy Gated - Rank Gaussian Projected Linear or Histogram Tree | Conditional selection | Measured | 0.07999238 | 0.25064767 | -148.43% | -65.33% | 0/22 |
| 1001 | Mean Ensemble - Signed Log Weighted KNN and Rank Gaussian Fourier Features | Mean ensemble | Measured | 0.08081214 | 0.23465691 | -141.78% | -58.10% | 0/22 |
| 1002 | Row Energy Gated - Missingness Projected Linear or Winsorized Symbolic Regression | Conditional selection | Measured | 0.09100193 | 0.25136335 | -190.60% | -62.15% | 0/22 |
| 1003 | Missingness Gated - Fourier Features or Winsorized Projected Linear | Conditional selection | Measured | 0.08721847 | 0.24696689 | -169.17% | -59.30% | 0/22 |
| 1004 | Row Energy Gated - Rank Gaussian Weighted KNN or Symbolic Regression | Conditional selection | Measured | 0.08362233 | 0.24203405 | -167.79% | -58.93% | 0/22 |
| 1005 | Signed Log Mean Ensemble - Missingness Histogram Tree and Projected Linear | Ensemble composition | Duplicate of 898 | — | — | — | — | — |
| 1006 | Median Ensemble - Rank Gaussian Ridge and Histogram Tree and Fourier Features | Median ensemble | Measured | 0.08243027 | 0.24970075 | -148.64% | -65.46% | 0/22 |
| 1007 | Row Energy Gated - Missingness Projected Linear or Winsorized Weighted KNN | Conditional selection | Measured | 0.08972570 | 0.25199425 | -170.95% | -61.64% | 0/22 |
| 1008 | Rank Gaussian Mean Ensemble - Projected Linear and Fourier Features | Mean ensemble | Measured | 0.07989929 | 0.24979468 | -139.41% | -71.91% | 0/22 |
| 1009 | Row Energy Gated - KNN Trees Ridge Symbolic | Conditional selection | Measured | 0.08519990 | 0.24581027 | -172.96% | -61.55% | 0/22 |
| 1010 | Missingness Median Ensemble - Weighted KNN and Ridge and Symbolic Regression | Ensemble composition | Duplicate of 862 | — | — | — | — | — |
| 1011 | Row Energy Gated - Mean Ensemble - Projected Linear and Fourier Features or Histogram Tree | Conditional selection | Measured | 0.08436832 | 0.25135022 | -157.75% | -65.40% | 0/22 |
| 1012 | Signed Log Missingness Gated - Weighted KNN or Projected Linear | Conditional selection | Measured | 0.08430202 | 0.24493234 | -158.90% | -57.51% | 0/22 |
| 1013 | Row Energy Gated - Fourier Trees Ridge Symbolic | Conditional selection | Measured | 0.09163455 | 0.25056517 | -193.79% | -63.77% | 0/22 |
| 1014 | Mean Ensemble - Signed Log Weighted KNN and Rank Gaussian Ridge | Mean ensemble | Measured | 0.08082822 | 0.23833941 | -142.09% | -61.42% | 0/22 |
| 1015 | Row Energy Gated - Projection Trees Fourier Symbolic | Conditional selection | Measured | 0.08972233 | 0.25138886 | -176.02% | -63.52% | 0/22 |
| 1016 | Median Ensemble - Symbolic Trees Fourier | Ensemble composition | Interrupted | — | — | — | — | — |
| 1017 | Signed Log Mean Ensemble - Missingness Weighted KNN and Projected Linear | Ensemble composition | Interrupted | — | — | — | — | — |
| 1018 | Missingness Gated - Fourier Features or Winsorized Ridge | Conditional selection | Measured | 0.09124707 | 0.25038220 | -184.14% | -62.19% | 0/22 |
| 1019 | Row Energy Gated - KNN Symbolic Projection | Conditional selection | Measured | 0.08591766 | 0.24445196 | -164.62% | -60.00% | 0/22 |
| 1020 | Rank Gaussian Mean Ensemble - Projected Linear and Ridge | Mean ensemble | Measured | 0.07994024 | 0.25491467 | -140.09% | -76.80% | 0/22 |
| 1021 | Row Energy Gated - KNN Trees Fourier Symbolic | Conditional selection | Measured | 0.08362921 | 0.24372308 | -157.41% | -60.26% | 0/22 |
| 1022 | Signed Log Missingness Gated - Weighted KNN or Fourier Features | Conditional selection | Measured | 0.08523352 | 0.24002863 | -162.63% | -56.70% | 0/22 |
| 1023 | Mean Ensemble - Row Energy Gated - Symbolic Regression or Ridge and Projected Linear | Mean ensemble | Measured | 0.09151410 | 0.25160905 | -187.49% | -66.26% | 0/22 |
| 1024 | Missingness Median Ensemble - Projected Linear and Fourier Features and Ridge | Ensemble composition | Duplicate of 583 | — | — | — | — | — |
| 1025 | Mean Ensemble - Signed Log Weighted KNN and Rank Gaussian Symbolic Regression | Mean ensemble | Measured | 0.08086564 | 0.23473815 | -141.82% | -58.58% | 0/22 |
| 1026 | Row Energy Gated - Missingness Fourier Features or Winsorized Projected Linear | Conditional selection | Measured | 0.09026040 | 0.24765535 | -177.84% | -60.05% | 0/22 |
| 1027 | Median Ensemble - Rank Gaussian Weighted KNN and Histogram Tree and Ridge | Median ensemble | Measured | 0.08070084 | 0.23940227 | -142.96% | -59.50% | 0/22 |
| 1028 | Signed Log Mean Ensemble - Missingness Fourier Features and Projected Linear | Mean ensemble | Measured | 0.08986545 | 0.24732791 | -177.59% | -59.68% | 0/22 |
| 1029 | Mean Ensemble - Symbolic Fourier Projection | Mean ensemble | Measured | 0.09065810 | 0.24918228 | -179.66% | -63.64% | 0/22 |
| 1030 | Missingness Gated - Fourier Features or Winsorized Symbolic Regression | Conditional selection | Measured | 0.08706220 | 0.24441028 | -170.18% | -57.95% | 0/22 |
| 1031 | Row Energy Gated - Rank Gaussian Projected Linear or Weighted KNN | Conditional selection | Measured | 0.08716089 | 0.24922109 | -168.07% | -60.48% | 0/22 |
| 1032 | Rank Gaussian Mean Ensemble - Projected Linear and Symbolic Regression | Mean ensemble | Measured | 0.07980172 | 0.25033649 | -139.15% | -72.84% | 0/22 |
| 1033 | Row Energy Gated - Missingness Fourier Features or Winsorized Ridge | Conditional selection | Measured | 0.09170081 | 0.25151564 | -196.32% | -63.84% | 0/22 |
| 1034 | Signed Log Missingness Gated - Weighted KNN or Ridge | Conditional selection | Measured | 0.08743758 | 0.24823856 | -170.60% | -59.78% | 0/22 |
| 1035 | Row Energy Gated - Rank Gaussian Projected Linear or Fourier Features | Conditional selection | Measured | 0.08560865 | 0.24855102 | -166.76% | -63.22% | 0/22 |
| 1036 | Missingness Median Ensemble - Projection Fourier Symbolic | Ensemble composition | Duplicate of 598 | — | — | — | — | — |
| 1037 | Mean Ensemble - Signed Log Projected Linear and Rank Gaussian Fourier Features | Mean ensemble | Measured | 0.08414479 | 0.24802955 | -157.05% | -64.91% | 0/22 |
| 1038 | Row Energy Gated - Missingness Ridge or Winsorized Weighted KNN | Conditional selection | Measured | 0.09202439 | 0.25294880 | -179.29% | -62.10% | 0/22 |
| 1039 | Signed Log Mean Ensemble - Missingness Ridge and Projected Linear | Mean ensemble | Measured | 0.09123611 | 0.25138912 | -184.47% | -62.65% | 0/22 |
| 1040 | Row Energy Gated - Rank Gaussian Fourier Features or Histogram Tree | Conditional selection | Measured | 0.07960008 | 0.24927216 | -141.72% | -65.18% | 0/22 |
| 1041 | Median Ensemble - Rank Gaussian Projected Linear and Histogram Tree and Ridge | Median ensemble | Measured | 0.08175460 | 0.24906846 | -146.40% | -65.44% | 0/22 |
| 1042 | Row Energy Gated - KNN Symbolic Fourier | Conditional selection | Measured | 0.08549591 | 0.24415056 | -162.06% | -60.84% | 0/22 |
| 1043 | Mean Ensemble - Rank Gaussian Projected Linear and Weighted KNN | Mean ensemble | Measured | 0.08293240 | 0.23708417 | -149.18% | -58.48% | 0/22 |
| 1044 | Row Energy Gated - Missingness Fourier Features or Winsorized Symbolic Regression | Conditional selection | Measured | 0.09134346 | 0.24845247 | -192.83% | -61.11% | 0/22 |
| 1045 | Rank Gaussian Mean Ensemble - Fourier Features and Ridge | Mean ensemble | Measured | 0.08031411 | 0.25215605 | -140.97% | -74.57% | 0/22 |
| 1046 | Mean Ensemble - Missingness Weighted KNN and Row Energy Gated - Histogram Tree or Ridge | Mean ensemble | Measured | 0.08536861 | 0.23446619 | -164.38% | -55.38% | 0/22 |
| 1047 | Missingness Median Ensemble - Projected Linear and Ridge and Symbolic Regression | Ensemble composition | Duplicate of 658 | — | — | — | — | — |
| 1048 | Mean Ensemble - Row Energy Gated - Histogram Tree or Weighted KNN and Fourier Features | Mean ensemble | Measured | 0.08665636 | 0.24379439 | -163.72% | -59.61% | 0/22 |
| 1049 | Mean Ensemble - Signed Log Projected Linear and Rank Gaussian Ridge | Mean ensemble | Measured | 0.08417964 | 0.25293330 | -157.19% | -69.06% | 0/22 |
| 1050 | Row Energy Gated - Projection Symbolic Trees Fourier Ridge | Conditional selection | Measured | 0.08914868 | 0.25133538 | -174.64% | -65.19% | 0/22 |
| 1051 | Signed Log Missingness Gated - Weighted KNN or Symbolic Regression | Conditional selection | Measured | 0.08381152 | 0.24337512 | -157.95% | -58.79% | 0/22 |
| 1052 | Mean Ensemble - Row Energy Gated - Histogram Tree or Projected Linear and Fourier Features | Mean ensemble | Measured | 0.08718007 | 0.24469234 | -168.14% | -61.96% | 0/22 |
| 1053 | Missingness Gated - Trees KNN Projection Fourier Ridge | Conditional selection | Measured | 0.09089553 | 0.24842908 | -182.14% | -63.99% | 0/22 |
| 1054 | Mean Ensemble - KNN Trees Symbolic | Mean ensemble | Measured | 0.08532970 | 0.23322872 | -163.04% | -53.61% | 0/22 |
| 1055 | Median Ensemble - Rank Gaussian Fourier Features and Histogram Tree and Ridge | Median ensemble | Measured | 0.08255704 | 0.24620779 | -148.86% | -62.92% | 0/22 |
| 1056 | Signed Log Mean Ensemble - Missingness Symbolic Regression and Projected Linear | Mean ensemble | Measured | 0.08828384 | 0.24925036 | -173.23% | -62.17% | 0/22 |
| 1057 | Mean Ensemble - KNN Projection Symbolic | Mean ensemble | Measured | 0.08845007 | 0.23613810 | -173.34% | -54.44% | 0/22 |
| 1058 | Mean Ensemble - Rank Gaussian Fourier Features and Weighted KNN | Mean ensemble | Measured | 0.08321673 | 0.23548219 | -149.97% | -57.65% | 0/22 |
| 1059 | Row Energy Gated - Projection Trees Ridge Symbolic | Conditional selection | Measured | 0.09129302 | 0.25347606 | -191.56% | -64.81% | 0/22 |
| 1060 | Row Energy Gated - Projection Symbolic KNN Fourier Ridge | Conditional selection | Measured | 0.08961974 | 0.25038649 | -175.04% | -63.85% | 0/22 |
| 1061 | Missingness Gated - Ridge or Winsorized Weighted KNN | Conditional selection | Measured | 0.08009189 | 0.22406771 | -146.67% | -49.84% | 0/22 |
| 1062 | Rank Gaussian Mean Ensemble - Fourier Features and Symbolic Regression | Mean ensemble | Measured | 0.08018961 | 0.24816306 | -140.20% | -72.14% | 0/22 |
| 1063 | Row Energy Gated - Missingness Ridge or Winsorized Projected Linear | Conditional selection | Measured | 0.09221755 | 0.25152078 | -183.96% | -61.56% | 0/22 |
| 1064 | Missingness Median Ensemble - Fourier Features and Ridge and Symbolic Regression | Ensemble composition | Duplicate of 770 | — | — | — | — | — |
| 1065 | Mean Ensemble - Signed Log Projected Linear and Rank Gaussian Symbolic Regression | Mean ensemble | Measured | 0.08393739 | 0.24844895 | -155.95% | -65.75% | 0/22 |
| 1066 | Row Energy Gated - Missingness Ridge or Winsorized Fourier Features | Conditional selection | Measured | 0.09174025 | 0.25127504 | -181.54% | -62.21% | 0/22 |
| 1067 | Signed Log Missingness Gated - Projected Linear or Histogram Tree | Conditional selection | Measured | 0.07441131 | 0.23195400 | -123.23% | -53.89% | 0/22 |
| 1068 | Row Energy Gated - Rank Gaussian Fourier Features or Weighted KNN | Conditional selection | Measured | 0.08676859 | 0.24784558 | -161.37% | -60.33% | 0/22 |
| 1069 | Missingness Gated - Trees KNN Projection Fourier Symbolic | Conditional selection | Measured | 0.08975363 | 0.24546696 | -178.46% | -61.43% | 0/22 |
| 1070 | Mean Ensemble - KNN Projection Trees | Mean ensemble | Measured | 0.08473498 | 0.23624648 | -156.36% | -55.65% | 0/22 |
| 1071 | Median Ensemble - Rank Gaussian Symbolic Regression and Histogram Tree and Ridge | Median ensemble | Measured | 0.08175208 | 0.24722760 | -146.19% | -64.22% | 0/22 |
| 1072 | Mean Ensemble - KNN Projection Fourier | Mean ensemble | Measured | 0.08779936 | 0.23530808 | -166.49% | -54.33% | 0/22 |
| 1073 | Signed Log Mean Ensemble - Missingness Histogram Tree and Fourier Features | Ensemble composition | Duplicate of 909 | — | — | — | — | — |
| 1074 | Row Energy Gated - Rank Gaussian Projected Linear or Ridge | Conditional selection | Measured | 0.08767683 | 0.25323130 | -190.61% | -68.49% | 0/22 |
| 1075 | Missingness Gated - Ridge or Winsorized Projected Linear | Conditional selection | Measured | 0.08754179 | 0.24747085 | -171.38% | -61.35% | 0/22 |
| 1076 | Mean Ensemble - Trees Symbolic Fourier | Mean ensemble | Measured | 0.08777266 | 0.24552133 | -173.34% | -62.40% | 0/22 |
| 1077 | Mean Ensemble - Rank Gaussian Ridge and Weighted KNN | Mean ensemble | Measured | 0.08319592 | 0.23918860 | -150.13% | -61.05% | 0/22 |
| 1078 | Row Energy Gated - Fourier Ridge Trees KNN Projection | Conditional selection | Measured | 0.08746863 | 0.24871699 | -167.88% | -61.03% | 0/22 |
| 1079 | Rank Gaussian Median Ensemble - Histogram Tree and Weighted KNN and Projected Linear | Median ensemble | Measured | 0.07840824 | 0.23694743 | -135.52% | -57.87% | 0/22 |
| 1080 | Row Energy Gated - Missingness Ridge or Winsorized Symbolic Regression | Conditional selection | Measured | 0.09330061 | 0.25231790 | -198.95% | -62.62% | 0/22 |
| 1081 | Signed Log Missingness Gated - Projected Linear or Weighted KNN | Conditional selection | Measured | 0.07743172 | 0.22159632 | -136.21% | -44.88% | 0/22 |
| 1082 | Rank Gaussian Mean Ensemble - Ridge and Symbolic Regression | Mean ensemble | Measured | 0.08021665 | 0.25308794 | -140.75% | -75.73% | 0/22 |
| 1083 | Row Energy Gated - Trees KNN Projection Fourier | Conditional selection | Measured | 0.08331906 | 0.24262503 | -154.56% | -60.15% | 0/22 |
| 1084 | Mean Ensemble - Signed Log Fourier Features and Rank Gaussian Ridge | Mean ensemble | Measured | 0.08443311 | 0.25045469 | -155.71% | -67.32% | 0/22 |
| 1085 | Row Energy Gated - Fourier Ridge Trees KNN Symbolic | Conditional selection | Measured | 0.08757548 | 0.24968028 | -169.26% | -62.20% | 0/22 |
| 1086 | Median Ensemble - Rank Gaussian Weighted KNN and Histogram Tree and Symbolic Regression | Median ensemble | Measured | 0.08052675 | 0.23758468 | -144.94% | -58.39% | 0/22 |
| 1087 | Missingness Gated - Ridge or Winsorized Fourier Features | Conditional selection | Measured | 0.08791251 | 0.24340457 | -173.60% | -60.81% | 0/22 |
| 1088 | Row Energy Gated - Mean Ensemble - Projected Linear and Fourier Features or Ridge | Conditional selection | Measured | 0.09205277 | 0.25393385 | -199.94% | -68.56% | 0/22 |
| 1089 | Signed Log Mean Ensemble - Missingness Weighted KNN and Fourier Features | Ensemble composition | Duplicate of 969 | — | — | — | — | — |
| 1090 | Row Energy Gated - Rank Gaussian Projected Linear or Symbolic Regression | Conditional selection | Measured | 0.08733752 | 0.25015126 | -184.27% | -62.96% | 0/22 |
| 1091 | Missingness Gated - Trees KNN Projection Ridge Symbolic | Conditional selection | Measured | 0.09093708 | 0.24918139 | -182.43% | -64.15% | 0/22 |
| 1092 | Mean Ensemble - Rank Gaussian Symbolic Regression and Weighted KNN | Mean ensemble | Measured | 0.08327192 | 0.23567405 | -149.97% | -58.17% | 0/22 |
| 1093 | Mean Ensemble - Missingness Weighted KNN and Row Energy Gated - Projected Linear or Ridge | Mean ensemble | Measured | 0.08848898 | 0.23737556 | -174.68% | -56.20% | 0/22 |
| 1094 | Rank Gaussian Median Ensemble - Histogram Tree and Weighted KNN and Fourier Features | Median ensemble | Measured | 0.07846529 | 0.23609465 | -135.37% | -56.78% | 0/22 |
| 1095 | Row Energy Gated - Mean Ensemble - Projected Linear and Ridge or Symbolic Regression | Conditional selection | Measured | 0.09274379 | 0.25296792 | -196.77% | -63.88% | 0/22 |
| 1096 | Signed Log Missingness Gated - Projected Linear or Fourier Features | Conditional selection | Measured | 0.08518167 | 0.23913189 | -162.75% | -54.98% | 0/22 |
| 1097 | Mean Ensemble - Signed Log Fourier Features and Rank Gaussian Symbolic Regression | Mean ensemble | Measured | 0.08423024 | 0.24648809 | -154.64% | -64.23% | 0/22 |
| 1098 | Row Energy Gated - Trees KNN Projection Ridge | Conditional selection | Measured | 0.08384191 | 0.24407766 | -156.80% | -61.11% | 0/22 |
| 1099 | Median Ensemble - Projection Trees Symbolic | Median ensemble | Measured | 0.08161991 | 0.24650823 | -148.69% | -63.35% | 0/22 |
| 1100 | Mean Ensemble - Missingness Weighted KNN and Row Energy Gated - Fourier Features or Ridge | Ensemble composition | Duplicate of 601 | — | — | — | — | — |
| 1101 | Missingness Gated - Trees KNN Fourier Ridge Symbolic | Conditional selection | Measured | 0.09105077 | 0.24645536 | -183.28% | -62.50% | 0/22 |
| 1102 | Signed Log Mean Ensemble - Missingness Projected Linear and Fourier Features | Ensemble composition | Duplicate of 1028 | — | — | — | — | — |
| 1103 | Row Energy Gated - Fourier Ridge Trees Projection Symbolic | Conditional selection | Measured | 0.09142623 | 0.25018973 | -182.84% | -62.99% | 0/22 |
| 1104 | Missingness Gated - Ridge or Winsorized Symbolic Regression | Conditional selection | Measured | 0.08738552 | 0.24491424 | -172.38% | -60.01% | 0/22 |
| 1105 | Row Energy Gated - Mean Ensemble - Projected Linear and Fourier Features or Weighted KNN | Conditional selection | Measured | 0.09153683 | 0.24992364 | -177.39% | -60.55% | 0/22 |
| 1106 | Rank Gaussian Median Ensemble - Histogram Tree and Weighted KNN and Ridge | Median ensemble | Measured | 0.07852916 | 0.23835974 | -135.99% | -58.83% | 0/22 |
| 1107 | Row Energy Gated - Projection Fourier Symbolic | Conditional selection | Measured | 0.09171346 | 0.25085381 | -193.59% | -63.03% | 0/22 |
| 1108 | Mean Ensemble - Signed Log Ridge and Rank Gaussian Symbolic Regression | Mean ensemble | Measured | 0.08529375 | 0.25035270 | -162.99% | -67.24% | 0/22 |
| 1109 | Signed Log Missingness Gated - Projected Linear or Ridge | Conditional selection | Measured | 0.08738573 | 0.24734181 | -170.72% | -58.06% | 0/22 |
| 1110 | Mean Ensemble - Row Energy Gated - Weighted KNN or Histogram Tree and Fourier Features | Mean ensemble | Measured | 0.08313161 | 0.24415735 | -154.09% | -61.84% | 0/22 |
| 1111 | Median Ensemble - Fourier Trees Symbolic | Median ensemble | Measured | 0.08243307 | 0.24466653 | -151.46% | -61.46% | 0/22 |
| 1112 | Mean Ensemble - Missingness Weighted KNN and Row Energy Gated - Ridge or Projected Linear | Ensemble composition | Duplicate of 646 | — | — | — | — | — |
| 1113 | Signed Log Mean Ensemble - Missingness Ridge and Fourier Features | Mean ensemble | Measured | 0.09151811 | 0.24879438 | -185.00% | -60.75% | 0/22 |
| 1114 | Row Energy Gated - Trees KNN Projection Symbolic | Conditional selection | Measured | 0.08395758 | 0.24317512 | -156.84% | -59.66% | 0/22 |
| 1115 | Missingness Gated - Trees Projection KNN Fourier Ridge | Conditional selection | Measured | 0.08927827 | 0.24092014 | -177.54% | -59.29% | 0/22 |
| 1116 | Mean Ensemble - Rank Gaussian Weighted KNN and Projected Linear | Mean ensemble | Measured | 0.08402814 | 0.23607855 | -153.48% | -56.18% | 0/22 |
| 1117 | Row Energy Gated - Fourier Ridge KNN Projection Symbolic | Conditional selection | Measured | 0.09154671 | 0.24931218 | -182.11% | -61.40% | 0/22 |
| 1118 | Rank Gaussian Median Ensemble - Histogram Tree and Weighted KNN and Symbolic Regression | Median ensemble | Measured | 0.07868182 | 0.23643640 | -136.25% | -57.18% | 0/22 |
| 1119 | Row Energy Gated - Mean Ensemble - Projected Linear and Ridge or Fourier Features | Conditional selection | Measured | 0.09101493 | 0.25136768 | -179.26% | -64.14% | 0/22 |
| 1120 | Mean Ensemble - Signed Log Histogram Tree and Winsorized Weighted KNN | Mean ensemble | Measured | 0.08096389 | 0.23219580 | -144.72% | -55.21% | 0/22 |
| 1121 | Row Energy Gated - Rank Gaussian Fourier Features or Projected Linear | Conditional selection | Measured | 0.08563811 | 0.24747691 | -162.61% | -62.22% | 0/22 |
| 1122 | Signed Log Missingness Gated - Projected Linear or Symbolic Regression | Conditional selection | Measured | 0.08375967 | 0.24247838 | -158.06% | -57.07% | 0/22 |
| 1123 | Mean Ensemble - Row Energy Gated - Histogram Tree or Ridge and Fourier Features | Mean ensemble | Measured | 0.08784222 | 0.24700013 | -174.71% | -65.01% | 0/22 |
| 1124 | Signed Log Mean Ensemble - Missingness Symbolic Regression and Fourier Features | Mean ensemble | Measured | 0.08855420 | 0.24721269 | -173.91% | -60.77% | 0/22 |
| 1125 | Row Energy Gated - Rank Gaussian Ridge or Histogram Tree | Conditional selection | Measured | 0.08017276 | 0.25307143 | -148.94% | -66.71% | 0/22 |
| 1126 | Missingness Gated - Trees Projection KNN Fourier Symbolic | Conditional selection | Measured | 0.08793786 | 0.23973552 | -173.27% | -57.74% | 0/22 |
| 1127 | Mean Ensemble - KNN Fourier Trees | Ensemble composition | Duplicate of 571 | — | — | — | — | — |
| 1128 | Median Ensemble - Rank Gaussian Ridge and Histogram Tree and Symbolic Regression | Median ensemble | Measured | 0.08221751 | 0.24922581 | -150.95% | -64.94% | 0/22 |
| 1129 | Mean Ensemble - KNN Fourier Projection | Ensemble composition | Duplicate of 586 | — | — | — | — | — |
| 1130 | Mean Ensemble - Rank Gaussian Fourier Features and Projected Linear | Mean ensemble | Measured | 0.08563676 | 0.24937901 | -160.22% | -66.28% | 0/22 |
| 1131 | Missingness Gated - Symbolic Regression or Winsorized Weighted KNN | Conditional selection | Measured | 0.08006924 | 0.22404330 | -145.11% | -48.95% | 0/22 |
| 1132 | Row Energy Gated - Missingness Symbolic Regression or Winsorized Weighted KNN | Conditional selection | Measured | 0.08939005 | 0.25026030 | -170.53% | -61.06% | 0/22 |
| 1133 | Signed Log Mean Ensemble - Histogram Tree and Ridge | Ensemble composition | Duplicate of 919 | — | — | — | — | — |
| 1134 | Row Energy Gated - Symbolic KNN Projection Fourier | Conditional selection | Measured | 0.08949538 | 0.24845786 | -174.95% | -61.84% | 0/22 |
| 1135 | Row Energy Gated - Fourier Symbolic Trees KNN Projection | Conditional selection | Measured | 0.08622021 | 0.24743445 | -163.75% | -60.52% | 0/22 |
| 1136 | Mean Ensemble - Symbolic KNN Projection | Mean ensemble | Measured | 0.09025515 | 0.24825661 | -176.15% | -60.81% | 0/22 |
| 1137 | Row Energy Gated - Fourier Symbolic Trees KNN Ridge | Conditional selection | Measured | 0.08619688 | 0.24907549 | -164.69% | -62.47% | 0/22 |
| 1138 | Row Energy Gated - Fourier Symbolic Trees Projection Ridge | Conditional selection | Measured | 0.08990790 | 0.24998709 | -178.15% | -64.05% | 0/22 |
| 1139 | Conditional Normalizing Flow | External | Measured | 0.07330955 | 0.30951714 | -121.78% | -188.89% | 1/22 |
| 1140 | Group Lasso | External | Measured | 0.09448514 | 0.27161932 | -204.97% | -120.52% | 0/22 |
| 1141 | Rank Gaussian Median Ensemble - Histogram Tree and Projected Linear and Fourier Features | Median ensemble | Measured | 0.07943895 | 0.24702931 | -138.25% | -68.13% | 0/22 |
| 1142 | Mean Ensemble - KNN Ridge Symbolic | Ensemble composition | Duplicate of 676 | — | — | — | — | — |
| 1143 | Chaid | External | Measured | 0.07079944 | 0.26099661 | -111.41% | -82.34% | 0/22 |
| 1144 | Signed Log Missingness Gated - Fourier Features or Histogram Tree | Conditional selection | Measured | 0.07437105 | 0.23185006 | -122.53% | -53.52% | 0/22 |
| 1145 | Mean Ensemble - Rank Gaussian Ridge and Projected Linear | Mean ensemble | Measured | 0.08564957 | 0.25451781 | -160.67% | -70.78% | 0/22 |
| 1146 | Row Energy Gated - Missingness Symbolic Regression or Winsorized Fourier Features | Conditional selection | Measured | 0.08910592 | 0.24858654 | -172.78% | -61.17% | 0/22 |
| 1147 | Median Ensemble - Rank Gaussian Histogram Tree and Weighted KNN and Projected Linear | Median ensemble | Measured | 0.08566747 | 0.23919935 | -160.75% | -58.32% | 0/22 |
| 1148 | Row Energy Gated - Missingness Symbolic Regression or Winsorized Ridge | Conditional selection | Measured | 0.09102363 | 0.25269257 | -193.68% | -64.30% | 0/22 |
| 1149 | Neural Tangent Kernel | External | Measured | 0.10467101 | 0.32751457 | -237.43% | -193.24% | 0/22 |
| 1150 | Large Margin Nearest Neighbor | External | Measured | 0.11636815 | 0.27507623 | -287.76% | -108.69% | 0/22 |
| 1151 | Piecewise Linear Embedding Network | External | Measured | 0.05855131 | 0.28895889 | -86.41% | -128.69% | 0/22 |
| 1152 | Missingness Gated - Trees Projection KNN Ridge Symbolic | Conditional selection | Measured | 0.09003207 | 0.24402701 | -180.37% | -60.30% | 0/22 |
| 1153 | Mean Ensemble - Signed Log Histogram Tree and Winsorized Projected Linear | Mean ensemble | Measured | 0.08369509 | 0.24532426 | -155.44% | -61.94% | 0/22 |
| 1154 | Row Energy Gated - Rank Gaussian Fourier Features or Ridge | Conditional selection | Measured | 0.08728453 | 0.25185579 | -183.91% | -68.33% | 0/22 |
| 1155 | Principal Covariates Regression | External | Measured | 0.10483018 | 0.27489856 | -243.40% | -114.09% | 0/22 |
| 1156 | Rank Gaussian Median Ensemble - Histogram Tree and Projected Linear and Ridge | Median ensemble | Measured | 0.07938773 | 0.25222702 | -138.06% | -73.43% | 0/22 |
| 1157 | Signed Log Missingness Gated - Fourier Features or Weighted KNN | Conditional selection | Measured | 0.07739145 | 0.22149238 | -135.52% | -44.51% | 0/22 |
| 1158 | Mean Ensemble - KNN Fourier Symbolic | Ensemble composition | Duplicate of 616 | — | — | — | — | — |
| 1159 | Signed Log Mean Ensemble - Histogram Tree and Symbolic Regression | Ensemble composition | Duplicate of 925 | — | — | — | — | — |
| 1160 | Row Energy Gated - Ridge KNN Projection Fourier | Conditional selection | Measured | 0.09212971 | 0.25114636 | -183.71% | -62.88% | 0/22 |
| 1161 | Missingness Gated - Symbolic Regression or Winsorized Projected Linear | Conditional selection | Measured | 0.08751913 | 0.24744643 | -169.81% | -60.46% | 0/22 |
| 1162 | Mean Ensemble - Row Energy Gated - Weighted KNN or Ridge and Fourier Features | Mean ensemble | Measured | 0.08788111 | 0.24573177 | -175.55% | -63.91% | 0/22 |
| 1163 | Scad Regression | External | Failed | — | — | — | — | — |
| 1164 | Tabm | External | Measured | 0.08798071 | 0.24825249 | -175.02% | -89.17% | 0/22 |
| 1165 | Mean Ensemble - Signed Log Histogram Tree and Winsorized Fourier Features | Mean ensemble | Measured | 0.08386212 | 0.24358553 | -154.34% | -61.43% | 0/22 |
| 1166 | Row Energy Gated - Symbolic KNN Projection Ridge | Conditional selection | Measured | 0.09001823 | 0.24991049 | -177.19% | -62.80% | 0/22 |
| 1167 | Missingness Gated - Trees Projection Fourier Ridge Symbolic | Conditional selection | Measured | 0.09113887 | 0.24585295 | -183.80% | -61.64% | 0/22 |
| 1168 | Row Energy Gated - Fourier Symbolic KNN Projection Ridge | Conditional selection | Measured | 0.09018262 | 0.24893218 | -177.94% | -62.33% | 0/22 |
| 1169 | Median Ensemble - Rank Gaussian Fourier Features and Weighted KNN and Projected Linear | Median ensemble | Measured | 0.08549098 | 0.24326000 | -158.85% | -58.64% | 0/22 |
| 1170 | Mean Ensemble - Signed Log Histogram Tree and Winsorized Ridge | Mean ensemble | Measured | 0.08525397 | 0.24684007 | -165.81% | -63.27% | 0/22 |
| 1171 | Missingness Gated - Symbolic Regression or Winsorized Fourier Features | Conditional selection | Measured | 0.08788985 | 0.24338016 | -172.03% | -59.92% | 0/22 |
| 1172 | Row Energy Gated - Mean Ensemble - Projected Linear and Ridge or Histogram Tree | Conditional selection | Measured | 0.08539866 | 0.25346433 | -160.93% | -66.25% | 0/22 |
| 1173 | Rank Gaussian Median Ensemble - Trees Projection Symbolic | Median ensemble | Measured | 0.07934885 | 0.24737149 | -137.68% | -69.07% | 0/22 |
| 1174 | Signed Log Mean Ensemble - Missingness Weighted KNN and Ridge | Ensemble composition | Duplicate of 978 | — | — | — | — | — |
| 1175 | Mean Ensemble - Missingness Weighted KNN and Row Energy Gated - Ridge or Fourier Features | Ensemble composition | Duplicate of 661 | — | — | — | — | — |
| 1176 | Signed Log Missingness Gated - Fourier Features or Projected Linear | Conditional selection | Measured | 0.08420991 | 0.24393165 | -158.32% | -55.42% | 0/22 |
| 1177 | Row Energy Gated - Rank Gaussian Ridge or Weighted KNN | Conditional selection | Measured | 0.08734127 | 0.25164485 | -168.59% | -61.86% | 0/22 |
| 1178 | Mean Ensemble - Rank Gaussian Symbolic Regression and Projected Linear | Mean ensemble | Measured | 0.08547471 | 0.24974292 | -159.61% | -66.77% | 0/22 |
| 1179 | Row Energy Gated - Trees KNN Fourier Ridge | Conditional selection | Measured | 0.08335781 | 0.24399860 | -154.72% | -62.06% | 0/22 |
| 1180 | Signed Log Mean Ensemble - Weighted KNN and Projected Linear | Ensemble composition | Duplicate of 947 | — | — | — | — | — |
| 1181 | Row Energy Gated - Rank Gaussian Fourier Features or Symbolic Regression | Conditional selection | Measured | 0.08694522 | 0.24877575 | -177.57% | -62.80% | 0/22 |
| 1182 | Rank Gaussian Median Ensemble - Histogram Tree and Fourier Features and Ridge | Median ensemble | Measured | 0.07989493 | 0.24811581 | -139.91% | -68.62% | 0/22 |
| 1183 | Mean Ensemble - KNN Symbolic Projection | Ensemble composition | Duplicate of 706 | — | — | — | — | — |
| 1184 | Missingness Gated - Trees Fourier KNN Projection Ridge | Conditional selection | Measured | 0.08938353 | 0.24563317 | -176.89% | -61.01% | 0/22 |
| 1185 | Signed Log Mean Ensemble - Missingness Projected Linear and Ridge | Ensemble composition | Duplicate of 1039 | — | — | — | — | — |
| 1186 | Median Ensemble - Rank Gaussian Ridge and Weighted KNN and Projected Linear | Median ensemble | Measured | 0.08558413 | 0.24923183 | -159.25% | -61.89% | 0/22 |
| 1187 | Mean Ensemble - Missingness Weighted KNN and Row Energy Gated - Ridge or Histogram Tree | Ensemble composition | Duplicate of 631 | — | — | — | — | — |
| 1188 | Missingness Gated - Symbolic Regression or Winsorized Ridge | Conditional selection | Measured | 0.09154773 | 0.25086174 | -184.78% | -63.35% | 0/22 |
| 1189 | Signed Log Mean Ensemble - Weighted KNN and Fourier Features | Ensemble composition | Duplicate of 969 | — | — | — | — | — |
| 1190 | Row Energy Gated - Missingness Symbolic Regression or Winsorized Projected Linear | Conditional selection | Measured | 0.08958322 | 0.24883228 | -175.20% | -60.51% | 0/22 |
| 1191 | Mean Ensemble - Rank Gaussian Weighted KNN and Fourier Features | Mean ensemble | Measured | 0.08427147 | 0.23511471 | -154.12% | -56.16% | 0/22 |
| 1192 | Median Ensemble - Rank Gaussian Symbolic Regression and Weighted KNN and Projected Linear | Median ensemble | Measured | 0.08520111 | 0.24292164 | -157.71% | -58.66% | 0/22 |
| 1193 | Signed Log Missingness Gated - Fourier Features or Ridge | Conditional selection | Measured | 0.08734547 | 0.24723787 | -170.02% | -57.69% | 0/22 |
| 1194 | Row Energy Gated - Mean Ensemble - Fourier Features and Ridge or Histogram Tree | Conditional selection | Measured | 0.08543886 | 0.25184379 | -161.62% | -65.62% | 0/22 |
| 1195 | Signed Log Mean Ensemble - Missingness Fourier Features and Ridge | Ensemble composition | Duplicate of 1113 | — | — | — | — | — |
| 1196 | Row Energy Gated - Rank Gaussian Symbolic Regression or Histogram Tree | Conditional selection | Measured | 0.07980211 | 0.25005299 | -142.53% | -65.98% | 0/22 |
| 1197 | Missingness Gated - Trees Fourier KNN Projection Symbolic | Conditional selection | Measured | 0.08826924 | 0.24205970 | -173.68% | -57.86% | 0/22 |
| 1198 | Row Energy Gated - Ridge Symbolic Trees KNN Projection | Conditional selection | Measured | 0.08726702 | 0.24952515 | -167.01% | -61.36% | 0/22 |
| 1199 | Rank Gaussian Median Ensemble - Trees Fourier Symbolic | Median ensemble | Measured | 0.07949200 | 0.24660423 | -138.25% | -70.36% | 0/22 |
| 1200 | Signed Log Mean Ensemble - Weighted KNN and Ridge | Ensemble composition | Duplicate of 978 | — | — | — | — | — |
| 1201 | Row Energy Gated - Mean Ensemble - Projected Linear and Ridge or Weighted KNN | Conditional selection | Measured | 0.09256716 | 0.25203775 | -180.57% | -61.40% | 0/22 |
| 1202 | Signed Log Missingness Gated - Fourier Features or Symbolic Regression | Conditional selection | Measured | 0.08371941 | 0.24237444 | -157.36% | -56.70% | 0/22 |
| 1203 | Row Energy Gated - Rank Gaussian Ridge or Projected Linear | Conditional selection | Measured | 0.08621079 | 0.25127618 | -169.83% | -63.75% | 0/22 |
| 1204 | Mean Ensemble - Signed Log Weighted KNN and Winsorized Projected Linear | Mean ensemble | Measured | 0.08639669 | 0.23675977 | -162.00% | -55.54% | 0/22 |
| 1205 | Row Energy Gated - Rank Gaussian Ridge or Fourier Features | Conditional selection | Measured | 0.08578903 | 0.25097478 | -167.28% | -64.60% | 0/22 |
| 1206 | Missingness Gated - Trees Fourier KNN Ridge Symbolic | Conditional selection | Measured | 0.08985384 | 0.24393175 | -179.51% | -59.85% | 0/22 |
| 1207 | Row Energy Gated - Ridge Symbolic Trees KNN Fourier | Conditional selection | Measured | 0.08734746 | 0.24991787 | -167.10% | -62.08% | 0/22 |
| 1208 | Median Ensemble - Rank Gaussian Histogram Tree and Weighted KNN and Fourier Features | Median ensemble | Measured | 0.08566709 | 0.23860947 | -160.48% | -58.66% | 0/22 |
| 1209 | Signed Log Mean Ensemble - Missingness Symbolic Regression and Ridge | Mean ensemble | Measured | 0.08988329 | 0.25115256 | -186.58% | -63.51% | 0/22 |
| 1210 | Row Energy Gated - Mean Ensemble - Projected Linear and Symbolic Regression or Ridge | Conditional selection | Measured | 0.09179610 | 0.25467825 | -198.86% | -68.82% | 0/22 |
| 1211 | Rank Gaussian Median Ensemble - Histogram Tree and Ridge and Symbolic Regression | Median ensemble | Measured | 0.07968479 | 0.24938201 | -139.00% | -69.96% | 0/22 |
| 1212 | Mean Ensemble - Row Energy Gated - Weighted KNN or Projected Linear and Fourier Features | Mean ensemble | Measured | 0.08721896 | 0.24342399 | -168.97% | -60.86% | 0/22 |
| 1213 | Mean Ensemble - Rank Gaussian Projected Linear and Fourier Features | Mean ensemble | Measured | 0.08534765 | 0.25050909 | -159.24% | -67.46% | 0/22 |
| 1214 | Row Energy Gated - Ridge Symbolic Trees Projection Fourier | Conditional selection | Measured | 0.09050483 | 0.25034101 | -178.42% | -63.54% | 0/22 |
| 1215 | Signed Log Mean Ensemble - Weighted KNN and Symbolic Regression | Ensemble composition | Duplicate of 992 | — | — | — | — | — |
| 1216 | Row Energy Gated - Rank Gaussian Histogram Tree or Missingness Projected Linear | Conditional selection | Measured | 0.08467038 | 0.24587117 | -158.87% | -61.42% | 0/22 |
| 1217 | Dynamic Ensemble Selection | External | Failed | — | — | — | — | — |
| 1218 | Signed Log Missingness Gated - Ridge or Histogram Tree | Conditional selection | Measured | 0.07440866 | 0.23247909 | -123.22% | -54.80% | 0/22 |
| 1219 | Median Ensemble - Rank Gaussian Projected Linear and Weighted KNN and Fourier Features | Median ensemble | Measured | 0.08481466 | 0.24568584 | -156.49% | -60.59% | 0/22 |
| 1220 | Bayesian Network | External | Measured | 0.08919625 | 0.27706086 | -172.96% | -91.04% | 0/22 |
| 1221 | Learning Vector Quantization | External | Measured | 0.15718584 | 0.33933964 | -410.24% | -154.90% | 0/22 |
| 1222 | Mean Ensemble - Signed Log Weighted KNN and Winsorized Fourier Features | Mean ensemble | Measured | 0.08648983 | 0.23497957 | -161.29% | -54.85% | 0/22 |
| 1223 | Row Energy Gated - Rank Gaussian Ridge or Symbolic Regression | Conditional selection | Measured | 0.08751790 | 0.25257502 | -184.79% | -64.33% | 0/22 |
| 1224 | Missingness Gated - Trees Fourier Projection Ridge Symbolic | Conditional selection | Measured | 0.09084694 | 0.24848371 | -182.08% | -62.84% | 0/22 |
| 1225 | Mean Ensemble - Rank Gaussian Ridge and Fourier Features | Mean ensemble | Measured | 0.08586232 | 0.25322461 | -161.14% | -70.47% | 0/22 |
| 1226 | Bayesian Symbolic Regression | External | Measured | 0.10302536 | 0.31658279 | -234.57% | -135.19% | 0/22 |
| 1227 | Row Energy Gated - Ridge Symbolic KNN Projection Fourier | Conditional selection | Measured | 0.09070657 | 0.24957025 | -178.96% | -62.21% | 0/22 |
| 1228 | Self Organizing Map | External | Measured | 0.11520591 | 0.31880938 | -282.82% | -156.10% | 0/22 |
| 1229 | Rank Gaussian Median Ensemble - Weighted KNN and Projected Linear and Fourier Features | Median ensemble | Measured | 0.07928672 | 0.24525604 | -137.19% | -65.94% | 0/22 |
| 1230 | Takagi Sugeno Fuzzy Regression | External | Measured | 0.08887498 | 0.30214345 | -197.71% | -172.37% | 0/22 |
| 1231 | Mapper Regression | External | Measured | 0.09613965 | 0.23907448 | -212.68% | -76.69% | 0/22 |
| 1232 | Signed Log Missingness Gated - Ridge or Weighted KNN | Conditional selection | Measured | 0.07742907 | 0.22212141 | -136.20% | -45.79% | 0/22 |
| 1233 | Row Energy Gated - Projection Symbolic Trees | Conditional selection | Measured | 0.08411165 | 0.25209462 | -156.67% | -65.67% | 0/22 |
| 1234 | Signed Log Mean Ensemble - Projected Linear and Fourier Features | Ensemble composition | Duplicate of 1028 | — | — | — | — | — |
| 1235 | Row Energy Gated - Rank Gaussian Symbolic Regression or Weighted KNN | Conditional selection | Measured | 0.08697062 | 0.24862641 | -162.17% | -61.13% | 0/22 |
| 1236 | Variational Bayesian Regression | External | Measured | 0.09190467 | 0.32229496 | -193.15% | -191.22% | 0/22 |
| 1237 | Mean Ensemble - Signed Log Weighted KNN and Winsorized Ridge | Mean ensemble | Measured | 0.08776105 | 0.23801115 | -170.81% | -56.63% | 0/22 |
| 1238 | Row Energy Gated - Rank Gaussian Histogram Tree or Missingness Fourier Features | Conditional selection | Measured | 0.08407667 | 0.24607524 | -155.71% | -62.43% | 0/22 |
| 1239 | Median Ensemble - Rank Gaussian Ridge and Weighted KNN and Fourier Features | Median ensemble | Measured | 0.08559972 | 0.24791962 | -159.44% | -61.94% | 0/22 |
| 1240 | Mean Ensemble - Projection Trees Symbolic | Ensemble composition | Duplicate of 790 | — | — | — | — | — |
| 1241 | Missingness Gated - Trees Ridge KNN Projection Fourier | Conditional selection | Measured | 0.08776781 | 0.24134989 | -172.07% | -59.23% | 0/22 |
| 1242 | Signed Log Mean Ensemble - Missingness Weighted KNN and Symbolic Regression | Ensemble composition | Duplicate of 992 | — | — | — | — | — |
| 1243 | Mean Ensemble - KNN Symbolic Trees | Ensemble composition | Duplicate of 692 | — | — | — | — | — |
| 1244 | Mean Ensemble - Rank Gaussian Symbolic Regression and Fourier Features | Mean ensemble | Measured | 0.08574244 | 0.24866291 | -160.35% | -66.74% | 0/22 |
| 1245 | Mean Ensemble - KNN Symbolic Fourier | Ensemble composition | Duplicate of 720 | — | — | — | — | — |
| 1246 | Rank Gaussian Median Ensemble - Weighted KNN and Projected Linear and Ridge | Median ensemble | Measured | 0.07935182 | 0.25051436 | -137.94% | -72.34% | 0/22 |
| 1247 | Row Energy Gated - Fourier Symbolic Trees | Conditional selection | Measured | 0.08419043 | 0.25056125 | -157.49% | -65.11% | 0/22 |
| 1248 | Signed Log Missingness Gated - Ridge or Projected Linear | Conditional selection | Measured | 0.08424753 | 0.24456068 | -159.01% | -56.70% | 0/22 |
| 1249 | Mean Ensemble - KNN Symbolic Fourier | Mean ensemble | Measured | 0.08781155 | 0.24425297 | -174.17% | -61.30% | 0/22 |
| 1250 | Signed Log Mean Ensemble - Projected Linear and Ridge | Ensemble composition | Duplicate of 1039 | — | — | — | — | — |
| 1251 | Row Energy Gated - Trees KNN Fourier Symbolic | Conditional selection | Measured | 0.08349273 | 0.24308013 | -155.03% | -60.24% | 0/22 |
| 1252 | Mean Ensemble - Signed Log Weighted KNN and Winsorized Symbolic Regression | Mean ensemble | Measured | 0.08592467 | 0.23560924 | -163.67% | -55.01% | 0/22 |
| 1253 | Row Energy Gated - Rank Gaussian Histogram Tree or Missingness Ridge | Conditional selection | Measured | 0.08631393 | 0.24998936 | -180.17% | -67.46% | 0/22 |
| 1254 | Median Ensemble - Rank Gaussian Symbolic Regression and Weighted KNN and Fourier Features | Median ensemble | Measured | 0.08524333 | 0.24321417 | -157.98% | -59.57% | 0/22 |
| 1255 | Mean Ensemble - Projection Trees Ridge | Ensemble composition | Duplicate of 773 | — | — | — | — | — |
| 1256 | Missingness Gated - Trees Ridge KNN Projection Symbolic | Conditional selection | Measured | 0.08844672 | 0.24226978 | -174.65% | -58.69% | 0/22 |
| 1257 | Signed Log Mean Ensemble - Missingness Projected Linear and Symbolic Regression | Ensemble composition | Duplicate of 1056 | — | — | — | — | — |
| 1258 | Row Energy Gated - Fourier KNN Projection Ridge | Conditional selection | Measured | 0.09069542 | 0.24873356 | -179.82% | -62.34% | 0/22 |
| 1259 | Signed Log Mean Ensemble - Projected Linear and Symbolic Regression | Ensemble composition | Duplicate of 1056 | — | — | — | — | — |
| 1260 | Mean Ensemble - KNN Symbolic Ridge | Ensemble composition | Duplicate of 733 | — | — | — | — | — |
| 1261 | Rank Gaussian Median Ensemble - Weighted KNN and Projected Linear and Symbolic Regression | Median ensemble | Measured | 0.07934951 | 0.24532155 | -137.26% | -67.28% | 0/22 |
| 1262 | Signed Log Missingness Gated - Ridge or Fourier Features | Conditional selection | Measured | 0.08517902 | 0.23965697 | -162.73% | -55.89% | 0/22 |
| 1263 | Mean Ensemble - Row Energy Gated - Ridge or Histogram Tree and Fourier Features | Mean ensemble | Measured | 0.08835273 | 0.24967697 | -170.87% | -64.20% | 0/22 |
| 1264 | Mean Ensemble - Signed Log Projected Linear and Winsorized Fourier Features | Mean ensemble | Measured | 0.09120482 | 0.24868917 | -181.80% | -60.68% | 0/22 |
| 1265 | Row Energy Gated - Rank Gaussian Histogram Tree or Missingness Symbolic Regression | Conditional selection | Measured | 0.08590301 | 0.24705026 | -173.61% | -61.97% | 0/22 |
| 1266 | Missingness Gated - Trees Ridge KNN Fourier Symbolic | Conditional selection | Measured | 0.08793711 | 0.23985033 | -173.37% | -58.11% | 0/22 |
| 1267 | Mean Ensemble - Projection Trees KNN | Ensemble composition | Duplicate of 746 | — | — | — | — | — |
| 1268 | Median Ensemble - Rank Gaussian Histogram Tree and Weighted KNN and Ridge | Median ensemble | Measured | 0.08548938 | 0.24023793 | -160.02% | -59.55% | 0/22 |
| 1269 | Signed Log Mean Ensemble - Missingness Fourier Features and Symbolic Regression | Ensemble composition | Duplicate of 1124 | — | — | — | — | — |
| 1270 | Row Energy Gated - Projection Symbolic Fourier | Conditional selection | Measured | 0.08972792 | 0.24999798 | -175.01% | -63.56% | 0/22 |
| 1271 | Rank Gaussian Median Ensemble - Weighted KNN and Fourier Features and Ridge | Median ensemble | Measured | 0.07987988 | 0.24593089 | -139.35% | -66.08% | 0/22 |
| 1272 | Missingness Gated - Histogram Tree or Missingness Weighted KNN | Conditional selection | Measured | 0.08125351 | 0.22581160 | -151.74% | -53.63% | 0/22 |
| 1273 | Winsorized Missingness Gated - Weighted KNN or Fourier Features | Conditional selection | Measured | 0.08772082 | 0.24409655 | -170.98% | -60.99% | 0/22 |
| 1274 | Missingness Gated - Missingness Projected Linear or Symbolic Regression | Conditional selection | Measured | 0.09008237 | 0.24479055 | -181.66% | -59.83% | 0/22 |
| 1275 | Missingness Gated - Winsorized Ridge or Missingness Weighted KNN | Conditional selection | Measured | 0.08112911 | 0.22422681 | -151.53% | -50.03% | 0/22 |
| 1276 | Missingness Gated - Histogram Tree or Missingness Projected Linear | Conditional selection | Measured | 0.08981917 | 0.24981944 | -178.19% | -65.17% | 0/22 |
| 1277 | Winsorized Missingness Gated - Weighted KNN or Ridge | Conditional selection | Measured | 0.09115972 | 0.25153499 | -183.00% | -64.39% | 0/22 |
| 1278 | Missingness Gated - Missingness Fourier Features or Histogram Tree | Conditional selection | Measured | 0.07440664 | 0.23171380 | -123.49% | -53.39% | 0/22 |
| 1279 | Missingness Gated - Winsorized Ridge or Missingness Projected Linear | Conditional selection | Measured | 0.08969477 | 0.24823464 | -177.98% | -61.57% | 0/22 |
| 1280 | Missingness Gated - Histogram Tree or Missingness Fourier Features | Conditional selection | Measured | 0.08992030 | 0.24505022 | -179.40% | -63.87% | 0/22 |
| 1281 | Winsorized Missingness Gated - Weighted KNN or Symbolic Regression | Conditional selection | Measured | 0.08704705 | 0.24562103 | -169.22% | -60.26% | 0/22 |
| 1282 | Missingness Gated - Missingness Fourier Features or Weighted KNN | Conditional selection | Measured | 0.08089682 | 0.22350653 | -150.96% | -49.29% | 0/22 |
| 1283 | Missingness Gated - Winsorized Ridge or Missingness Fourier Features | Conditional selection | Measured | 0.08979590 | 0.24346543 | -179.19% | -60.27% | 0/22 |
| 1284 | Missingness Gated - Histogram Tree or Missingness Ridge | Conditional selection | Measured | 0.09444410 | 0.25318164 | -195.33% | -67.93% | 0/22 |
| 1285 | Winsorized Missingness Gated - Projected Linear or Histogram Tree | Conditional selection | Measured | 0.07472184 | 0.23225071 | -123.80% | -53.44% | 0/22 |
| 1286 | Missingness Gated - Missingness Fourier Features or Projected Linear | Conditional selection | Measured | 0.08946248 | 0.24751436 | -177.41% | -60.83% | 0/22 |
| 1287 | Missingness Gated - Winsorized Ridge or Missingness Symbolic Regression | Conditional selection | Measured | 0.08999066 | 0.24533475 | -180.28% | -59.54% | 0/22 |
| 1288 | Missingness Gated - Histogram Tree or Missingness Symbolic Regression | Conditional selection | Measured | 0.09011506 | 0.24691955 | -180.49% | -63.14% | 0/22 |
| 1289 | Winsorized Missingness Gated - Projected Linear or Weighted KNN | Conditional selection | Measured | 0.07979410 | 0.22437322 | -144.20% | -48.57% | 0/22 |
| 1290 | Missingness Gated - Missingness Fourier Features or Ridge | Conditional selection | Measured | 0.09408741 | 0.25087657 | -194.55% | -63.59% | 0/22 |
| 1291 | Missingness Gated - Winsorized Symbolic Regression or Missingness Histogram Tree | Conditional selection | Measured | 0.07457182 | 0.23235162 | -123.11% | -53.90% | 0/22 |
| 1292 | Leshy Feature Selection | External | Failed | — | — | — | — | — |
| 1293 | Evolutionary Forest | External | Measured | 0.11430488 | 0.36470650 | -284.97% | -231.35% | 0/22 |
| 1294 | Winsorized Missingness Gated - Projected Linear or Fourier Features | Conditional selection | Measured | 0.08793221 | 0.24330921 | -171.32% | -58.77% | 0/22 |
| 1295 | Missingness Gated - Missingness Fourier Features or Symbolic Regression | Conditional selection | Measured | 0.08975837 | 0.24461447 | -179.71% | -58.80% | 0/22 |
| 1296 | Missingness Gated - Winsorized Symbolic Regression or Missingness Weighted KNN | Conditional selection | Measured | 0.08106199 | 0.22414435 | -150.58% | -49.80% | 0/22 |
| 1297 | Optimal Binary Decision Tree | External | Measured | 0.08270833 | 0.24674089 | -146.74% | -67.27% | 0/22 |
| 1298 | Missingness Gated - Weighted KNN or Missingness Projected Linear | Conditional selection | Measured | 0.08958607 | 0.24874106 | -177.29% | -63.13% | 0/22 |
| 1299 | Quantile Regression Forest | External | Failed | — | — | — | — | — |
| 1300 | Multivariate Adaptive Regression Splines | External | Measured | 0.08092824 | 0.25933184 | -153.61% | -78.39% | 0/22 |
| 1301 | Winsorized Missingness Gated - Projected Linear or Ridge | Conditional selection | Measured | 0.09137111 | 0.25074765 | -183.33% | -62.16% | 0/22 |
| 1302 | Missingness Gated - Missingness Ridge or Histogram Tree | Conditional selection | Measured | 0.07472996 | 0.23221776 | -125.70% | -55.44% | 0/22 |
| 1303 | Missingness Gated - Winsorized Symbolic Regression or Missingness Projected Linear | Conditional selection | Measured | 0.08962766 | 0.24815218 | -177.03% | -61.35% | 0/22 |
| 1304 | Missingness Gated - Weighted KNN or Missingness Fourier Features | Conditional selection | Measured | 0.08968720 | 0.24397185 | -178.49% | -61.83% | 0/22 |
| 1305 | Winsorized Missingness Gated - Projected Linear or Symbolic Regression | Conditional selection | Measured | 0.08725844 | 0.24483369 | -169.55% | -58.04% | 0/22 |
| 1306 | Missingness Gated - Missingness Ridge or Weighted KNN | Conditional selection | Measured | 0.08122014 | 0.22401049 | -153.16% | -51.34% | 0/22 |
| 1307 | Missingness Gated - Winsorized Symbolic Regression or Missingness Fourier Features | Conditional selection | Measured | 0.08972878 | 0.24338297 | -178.24% | -60.04% | 0/22 |
| 1308 | Missingness Gated - Weighted KNN or Missingness Ridge | Conditional selection | Measured | 0.09421100 | 0.25210327 | -194.43% | -65.90% | 0/22 |
| 1309 | Winsorized Missingness Gated - Fourier Features or Histogram Tree | Conditional selection | Measured | 0.07472244 | 0.23212418 | -123.33% | -53.23% | 0/22 |
| 1310 | Missingness Gated - Missingness Ridge or Projected Linear | Conditional selection | Measured | 0.08978580 | 0.24801832 | -179.61% | -62.88% | 0/22 |
| 1311 | Missingness Gated - Winsorized Symbolic Regression or Missingness Ridge | Conditional selection | Measured | 0.09425258 | 0.25151439 | -194.18% | -64.11% | 0/22 |
| 1312 | Rotation Forest | External | Failed | — | — | — | — | — |
| 1313 | Missingness Gated - Weighted KNN or Missingness Symbolic Regression | Conditional selection | Measured | 0.08988197 | 0.24584117 | -179.59% | -61.10% | 0/22 |
| 1314 | Winsorized Missingness Gated - Fourier Features or Weighted KNN | Conditional selection | Measured | 0.07979470 | 0.22424669 | -143.73% | -48.36% | 0/22 |
| 1315 | Missingness Gated - Missingness Ridge or Fourier Features | Conditional selection | Measured | 0.08988692 | 0.24324911 | -180.82% | -61.58% | 0/22 |
| 1316 | Tsetlin Machine | External | Measured | 0.08952318 | 0.25565386 | -208.18% | -88.25% | 0/22 |
| 1317 | Winsorized Missingness Gated - Fourier Features or Projected Linear | Conditional selection | Measured | 0.08741914 | 0.24716356 | -168.18% | -59.04% | 0/22 |
| 1318 | Missingness Gated - Missingness Ridge or Symbolic Regression | Conditional selection | Measured | 0.09008169 | 0.24511843 | -181.91% | -60.85% | 0/22 |
| 1319 | Missingness Gated - Projected Linear or Missingness Weighted KNN | Conditional selection | Measured | 0.08122081 | 0.22368261 | -152.91% | -50.32% | 0/22 |
| 1320 | Winsorized Missingness Gated - Fourier Features or Ridge | Conditional selection | Measured | 0.09137171 | 0.25062112 | -182.86% | -61.95% | 0/22 |
| 1321 | Missingness Gated - Missingness Symbolic Regression or Histogram Tree | Conditional selection | Measured | 0.07470730 | 0.23219334 | -124.13% | -54.55% | 0/22 |
| 1322 | Missingness Gated - Projected Linear or Missingness Fourier Features | Conditional selection | Measured | 0.08988760 | 0.24292123 | -180.57% | -60.56% | 0/22 |
| 1323 | Winsorized Missingness Gated - Fourier Features or Symbolic Regression | Conditional selection | Measured | 0.08725904 | 0.24470716 | -169.08% | -57.83% | 0/22 |
| 1324 | Missingness Gated - Missingness Symbolic Regression or Weighted KNN | Conditional selection | Measured | 0.08119748 | 0.22398607 | -151.60% | -50.45% | 0/22 |
| 1325 | Missingness Gated - Projected Linear or Missingness Ridge | Conditional selection | Measured | 0.09441140 | 0.25105264 | -196.50% | -64.62% | 0/22 |
| 1326 | Fuzzy Rough Nearest Neighbor | External | Failed | — | — | — | — | — |
| 1327 | Gaussian Process Boosting | External | Measured | 0.07752311 | 0.24401845 | -141.45% | -76.01% | 0/22 |
| 1328 | Gmdh Polynomial Network | External | Measured | 0.08429125 | 0.25841815 | -162.49% | -77.96% | 0/22 |
| 1329 | Cubist | External | Measured | 0.04374363 | 0.18104136 | -36.78% | -24.02% | 2/22 |
| 1330 | Relevance Vector Machine | External | Failed | — | — | — | — | — |
| 1331 | Relieff Feature Selection | External | Measured | 0.09194923 | 0.26456645 | -191.15% | -91.64% | 0/22 |
| 1332 | Residual Mlp | External | Measured | 0.10845773 | 0.25948039 | -252.53% | -100.56% | 0/22 |
| 1333 | Ripper | External | Measured | 0.06337401 | 0.24491522 | -97.86% | -102.61% | 0/22 |
| 1334 | Vine Copula Regression | External | Measured | 0.07850421 | 0.25012929 | -148.92% | -79.40% | 0/22 |
| 1335 | Xdeepfm | External | Measured | 0.11286552 | 0.33019845 | -246.52% | -154.86% | 0/22 |
| 1336 | Supervised Subgroup Discovery | External | Measured | 0.11142536 | 0.37932099 | -270.71% | -249.60% | 0/22 |
| 1337 | Adaptive Best Subset Selection | External | Measured | 0.07406443 | 0.26935284 | -127.37% | -111.77% | 1/22 |
| 1338 | Centered Alignment Multiple Kernel Learning | External | Measured | 0.10411553 | 0.28685331 | -243.03% | -139.89% | 0/22 |
| 1339 | Hsic Lasso Feature Selection | External | Measured | 0.09820011 | 0.25791105 | -219.98% | -81.35% | 0/22 |
| 1340 | Extended Recursive Feature Machine | External | Measured | 0.09699133 | 0.25185817 | -210.06% | -77.56% | 0/22 |
| 1341 | Grande | External | Measured | 0.06958685 | 0.22149539 | -123.78% | -67.35% | 0/22 |
| 1342 | Gandalf | External | Measured | 0.07080603 | 0.24328756 | -128.23% | -106.28% | 0/22 |
| 1343 | Fast Interpretable Greedy Tree Sums | External | Measured | 0.06366951 | 0.24844528 | -93.61% | -62.65% | 0/22 |
| 1344 | Realmlp | External | Measured | 0.08364154 | 0.29588314 | -159.23% | -136.85% | 0/22 |
| 1345 | Field Aware Factorization Machine | External | Failed | — | — | — | — | — |
| 1346 | Copula Tail Regression | External | Failed | — | — | — | — | — |
| 1347 | Laplace Last Layer Network | External | Failed | — | — | — | — | — |
| 1348 | Aggregated Mondrian Forest | External | Failed | — | — | — | — | — |
| 1349 | Optimal Monotone Binning | External | Measured | 0.06827946 | 0.25416450 | -112.22% | -95.11% | 0/22 |
| 1350 | Sparse Group Lasso | External | Measured | 0.09805924 | 0.26603624 | -224.09% | -101.07% | 0/22 |
| 1351 | Progressive Forest Transfer | External | Measured | 0.10344888 | 0.27881094 | -221.76% | -107.29% | 0/22 |
| 1352 | Supervised Item Response | External | Measured | 0.09271707 | 0.26571869 | -201.09% | -118.05% | 0/22 |
| 1353 | Probabilistic Gradient Boosting | External | Measured | 0.11269561 | 0.31088558 | -259.15% | -158.75% | 0/22 |
| 1354 | Spectral Mixture Gaussian Process | External | Measured | 0.11220714 | 0.33441844 | -269.20% | -194.33% | 0/22 |
| 1355 | Tensor Train Readout | External | Measured | 0.10039750 | 0.31962904 | -218.31% | -169.98% | 0/22 |
| 1356 | Universal Kriging | External | Measured | 0.11186979 | 0.32243987 | -254.24% | -187.02% | 0/22 |
| 1357 | Saint | External | Measured | 0.11689964 | 0.33493599 | -261.88% | -178.19% | 0/22 |
| 1358 | Tweedie Glm | External | Measured | 0.09799500 | 0.28986373 | -229.31% | -147.43% | 0/22 |
| 1359 | Tangos | External | Measured | 0.08428334 | 0.30742428 | -171.38% | -185.69% | 0/22 |
| 1360 | T2G Former | External | Measured | 0.06457540 | 0.22994060 | -112.02% | -100.72% | 0/22 |
| 1361 | Danet | External | Measured | 0.07938488 | 0.28135115 | -154.24% | -145.80% | 0/22 |
| 1362 | Node | External | Measured | 0.05188935 | 0.20438605 | -73.68% | -87.20% | 0/22 |
| 1363 | Vector Boosting, Mean Split | Discovered | Measured | 0.05324106 | 0.22433639 | -62.70% | -59.58% | 0/22 |
| 1364 | Vector Boosting, Regret Split | Discovered | Measured | 0.06058229 | 0.23456537 | -82.68% | -67.32% | 1/22 |
| 1365 | Locally Weighted Pls | External | Measured | 0.12089907 | 0.31181233 | -310.05% | -144.31% | 0/22 |
| 1366 | Lassonet | External | Measured | 0.09224149 | 0.25920158 | -202.05% | -92.15% | 0/22 |
| 1367 | Coral Ordinal Network | External | Measured | 0.08130026 | 0.23919570 | -154.39% | -79.71% | 1/22 |
| 1368 | Honest Local Linear Forest | External | Measured | 0.05854464 | 0.21520085 | -82.64% | -49.32% | 0/22 |
| 1369 | Muggeo Segmented Regression | External | Measured | 0.07998319 | 0.24225473 | -142.80% | -62.12% | 0/22 |
| 1370 | Parent-Margin Newton Boosting - Affine Split | Discovered | Measured | 0.07490854 | 0.25556498 | -122.89% | -80.18% | 0/22 |
| 1371 | Parent-Margin Newton Boosting - Constant Split | Discovered | Measured | 0.07510547 | 0.25575966 | -123.81% | -80.22% | 0/22 |
| 1372 | XGBoost - Cross-Fit Parent Prior | Discovered | Measured | 0.03333199 | 0.15362154 | -10.48% | -8.52% | 3/22 |
| 1373 | XGBoost - Cross-Fit Pooled Prior | Discovered | Measured | 0.03366054 | 0.15108478 | -10.42% | -7.17% | 2/22 |
| 1374 | XGBoost - Curvature-Matched Metric Loss | Discovered | Measured | 0.03330170 | 0.17304705 | -7.39% | -26.81% | 4/22 |
| 1375 | XGBoost - Atom-Aware CDF Median | Discovered | Measured | 0.03330170 | 0.15311990 | -7.39% | -68.37% | 8/22 |
| 1376 | XGBoost - Annual Parent Residual CDF | Discovered | Measured | 0.03330170 | 0.15045997 | -7.39% | -60.96% | 8/22 |
| 1377 | XGBoost - Family-Shrunk Brier Calibration | Discovered | Measured | 0.03065399 | 0.13341315 | -0.74% | -0.26% | 14/22 |
| 1378 | XGBoost - Annual Cross-Fit Disagreement | Discovered | Measured | 0.03065399 | 0.13337581 | -0.74% | -0.20% | 15/22 |
| 1379 | XGBoost - Paired Masked CDF | Discovered | Measured | 0.03065399 | 0.13412065 | -0.74% | -0.41% | 14/22 |
| 1380 | XGBoost - Native Days CDF | Discovered | Measured | 0.03065399 | 0.13318035 | -0.74% | -0.12% | 14/22 |
| 1381 | XGBoost - Packed Native Days CDF | Discovered | Measured | 0.03065399 | 0.13318035 | -0.74% | -0.12% | 14/22 |
| 1382 | XGBoost - Empirical Rank LAD | Discovered | Measured | 0.03065399 | 0.13438489 | -0.74% | -3.85% | 14/22 |
| 1383 | XGBoost - Annual Atom Median | Discovered | Measured | 0.03065399 | 0.17848443 | -0.74% | -129.10% | 13/22 |
| 1384 | XGBoost - Annual Vector Brier | Discovered | Measured | 0.03063187 | 0.13318035 | +0.11% | -0.12% | 15/22 |
| 1385 | XGBoost - Annual Monotone LAD | Discovered | Measured | 0.03063187 | 0.13460230 | +0.11% | -2.83% | 15/22 |
| 1386 | XGBoost - Annual Vector and Drawdown Rank | Discovered | Measured | 0.03063187 | 0.13201491 | +0.11% | +3.84% | 16/22 |
| 1387 | XGBoost - Parent Affine Residual LAD | Discovered | Measured | 0.03063187 | 0.13177692 | +0.11% | +5.12% | 19/22 |
| 1388 | XGBoost - Native Annual Residual Provider | Discovered | Measured | 0.03063187 | 0.13177692 | +0.11% | +5.12% | 19/22 |
| 1389 | XGBoost - Annual Native-Loss Screening | Discovered | Measured | 0.03062883 | 0.13185740 | +0.85% | +5.02% | 18/22 |
| 1390 | XGBoost - Two-Slope Brier Calibration | Discovered | Measured | 0.03062410 | 0.13177692 | +0.12% | +5.12% | 19/22 |
| 1391 | XGBoost - Paired Vector Brier | Discovered | Measured | 0.03053097 | 0.13177692 | +0.38% | +5.12% | 19/22 |
| 1392 | XGBoost - Reloaded Native Artifact | Discovered | Measured | 0.03053097 | 0.13177692 | +0.38% | +5.12% | 19/22 |
| 1393 | XGBoost - Windows GP Provider | Discovered | Measured | 0.03053097 | 0.13177692 | +0.38% | +5.12% | 19/22 |
| 1394 | XGBoost - GP Materialized Rank | Discovered | Measured | 0.03053097 | 0.13177692 | +0.38% | +5.12% | 19/22 |
| 1395 | XGBoost - Paired Annual Residuals | Discovered | Measured | 0.03053097 | 0.13208742 | +0.38% | +4.78% | 16/22 |
| 1396 | Neural Decision Forest | Neural | Measured | 0.13494632 | 0.29203568 | -369.03% | -145.48% | 0/22 |
| 1397 | Random Fourier Feature Network | Neural | Measured | 0.11066516 | 0.25024067 | -257.38% | -95.54% | 0/22 |
| 1398 | Gaussian Mixture Regression | External | Measured | 0.12498214 | 0.31320354 | -281.77% | -105.39% | 0/22 |
| 1399 | Regularized Greedy Forest | External | Measured | 0.06168071 | 0.22969782 | -86.75% | -65.11% | 0/22 |
| 1400 | Sum Product Network | External | Measured | 0.12584453 | 0.25806003 | -306.05% | -84.33% | 0/22 |
| 1401 | Xcsf | External | Measured | 0.10445682 | 0.30260417 | -229.78% | -128.22% | 0/22 |
| 1402 | Gaussian RBFNN | External | Measured | 0.09334246 | 0.30181876 | -195.62% | -160.09% | 0/22 |
| 1403 | Censored Drawdown FIT Check | Protocol checks | Diagnostic only | — | — | — | — | — |
| 1404 | LightGBM Windows Reference | Protocol checks | Diagnostic only | — | — | — | — | — |
| 1405 | Drawdown FIT Check with Zero Drawdown | Protocol checks | Diagnostic only | — | — | — | — | — |

</details>
