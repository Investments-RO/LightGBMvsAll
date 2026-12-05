# LightGBM d1 vs. the methods evaluated on H1

The main H1 search recorded **1,404 attempts** through December 5, 2026 at 02:35:33 UTC. Of these, **1,208** produced a direct comparison with LightGBM d1, covering 188 named methods (569 runs) and 639 generated ensemble configurations. Ten measured runs had positive normalized gains on both metrics. Every measured run matched or exceeded the baseline error on at least one absolute macro metric and exceeded the 5% error allowance on at least one target.

## Full attempt log

[Open the full attempt log](h1-evaluations.csv) · [Download the CSV](h1-evaluations.csv?raw=1)

There is one row per attempt, with its original run ID, method name, and status. The source run IDs contain gaps. Measured rows include Brier and MAE scores for the candidate and LightGBM d1, plus normalized gains and the number of targets within 5% of the baseline. Duplicate rows identify the measured run with matching predictions. Score fields are blank for entries without a separately recorded CAL-composition score.

| Status | Attempts | What the entry records |
| --- | ---: | --- |
| Measured | 1,208 | Brier and MAE comparison with LightGBM d1 on CAL-composition |
| Screened out on FIT | 97 | FIT screening ended the attempt before CAL-composition scoring |
| Duplicate predictions | 83 | Predictions matched a measured run |
| Failed | 11 | A benchmark error ended the attempt |
| Diagnostic only | 3 | A diagnostic with no paired CAL-composition score |
| Interrupted | 2 | The attempt ended before scoring |

## Protocol and baseline

The baseline is the frozen LightGBM d1 model bank, with a **macro Brier score of 0.03031552902** and **macro MAE of 0.14164624466**. Training uses 26,368 H1 FIT rows, calibration uses 3,303 CAL-stock rows, and the comparison uses 3,449 CAL-composition rows. The three roles use disjoint data components. CAL-composition is a development set that had already been examined. An independent final evaluation remains outside the scope of these results.

The 22 targets comprise 11 probabilities evaluated with the Brier score and 11 continuous values evaluated with mean absolute error (MAE). For each target, losses are averaged within each data component, then across components. Each macro metric weights the four target families equally. Lower errors are better.

Normalized gain starts with the ratio of candidate error to LightGBM error for each target. The ratios are aggregated using the macro weights, and the gain is `100 × (1 − macro ratio)`. A positive gain can coexist with a higher absolute macro error. The last column counts targets where the candidate error is at most 105% of the baseline error on the same target.

## Six-model comparison

The five numbered runs form the dedicated six-model comparison alongside LightGBM d1. All tables on this page use the same baseline.

| Model | Run ID | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Frozen LightGBM d1 | — | 0.03031553 | 0.14164624 | 0.00% | 0.00% | 22/22 |
| XGBoost | 384 | 0.04548737 | 0.20627555 | -40.26% | -37.17% | 1/22 |
| CatBoost | 385 | 0.04469857 | 0.20975411 | -37.87% | -38.24% | 2/22 |
| Random Forest | 386 | 0.06240217 | 0.22483246 | -90.32% | -47.34% | 0/22 |
| Lasso | 387 | 0.07766663 | 0.29239494 | -134.47% | -93.11% | 0/22 |
| scikit-learn MLP (64, 32) | 388 | 0.06006834 | 0.20580384 | -84.42% | -37.82% | 1/22 |

## Results by method

For each method, the table shows the run that maximizes the smaller of its normalized Brier and MAE gains. Ties go to the lower run ID. The Evaluations column shows how many runs were considered. Selection took place on CAL-composition, so the scores describe exploratory performance on that set. Method names identify the implementations or adapters evaluated under the H1 protocol.

### Trees and boosting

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

### Linear and additive models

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

### Local and kernel methods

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

### Neural networks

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

### Probabilistic and calibration methods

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

### Ensembles

| Method | Run ID | Evaluations | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Independent bagging | 527 | 1 | 0.09935670 | 0.25703680 | -220.88% | -69.52% | 0/22 |
| Equal-weight average of in-house models | 311 | 45 | 0.07251199 | 0.23746641 | -118.66% | -57.24% | 0/22 |
| Mixture by regime | 397 | 1 | 0.09516371 | 0.27938479 | -198.39% | -92.10% | 0/22 |
| Out-of-fold stacking | 394 | 1 | 0.09160985 | 0.24681644 | -184.20% | -62.16% | 0/22 |
| Per-head expert routing | 531 | 1 | 0.09387494 | 0.24669835 | -196.31% | -61.94% | 0/22 |
| Robust rank ensemble | 546 | 1 | 0.08881956 | 0.28013200 | -174.28% | -78.05% | 0/22 |

### Symbolic methods

| Method | Run ID | Evaluations | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Decision lists | 525 | 1 | 0.08030984 | 0.23877927 | -139.09% | -57.33% | 0/22 |
| Grammar-guided search | 222 | 44 | 0.08868095 | 0.30797101 | -178.31% | -177.06% | 0/22 |
| Piecewise symbolic regression | 553 | 1 | 0.08066340 | 0.24790593 | -139.24% | -61.84% | 0/22 |
| Sparse interaction search | 18 | 45 | 0.08310085 | 0.23943898 | -155.34% | -55.39% | 0/22 |
| Sparse rational equations | 547 | 1 | 0.08837523 | 0.23620119 | -174.71% | -55.59% | 0/22 |
| Symbolic regression via genetic programming | 555 | 1 | 0.09690884 | 0.25744250 | -212.99% | -67.12% | 0/22 |

### Representations and dimensionality reduction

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

### Implementations evaluated through external adapters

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

### Methods and variants evaluated separately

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

## Generated ensembles

For each ensemble type, the table shows the number of configurations evaluated and the representative run, selected using the same rule as the method tables.

| Ensemble type | Run ID | Evaluations | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Conditional model selection | 1144 | 367 | 0.07437105 | 0.23185006 | -122.53% | -53.52% | 0/22 |
| Mean ensembles | 626 | 192 | 0.07814900 | 0.23457646 | -133.68% | -58.51% | 0/22 |
| Median ensembles | 1094 | 80 | 0.07846529 | 0.23609465 | -135.37% | -56.78% | 0/22 |

### Results for all ensemble configurations

All 639 configurations are listed by run ID. Configurations with the same name have distinct run IDs.

| Run ID | Method | Type | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| ---: | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 567 | Mean Ensemble - Missingness Weighted KNN and Histogram Tree | Mean | 0.08361821 | 0.23311984 | -152.44% | -55.76% | 0/22 |
| 568 | Median Ensemble - Missingness Weighted KNN and Projected Linear and Fourier Features | Median | 0.09404311 | 0.24878220 | -190.06% | -64.02% | 0/22 |
| 569 | Missingness Gated - Projected Linear or Signed Log Symbolic Regression | Conditional selection | 0.08418837 | 0.24243918 | -160.49% | -57.57% | 0/22 |
| 570 | Winsorized Mean Ensemble - Weighted KNN and Fourier Features | Mean | 0.08770843 | 0.23482330 | -166.23% | -54.40% | 0/22 |
| 571 | Mean Ensemble - Row Energy Gated - Fourier Features or Histogram Tree and Weighted KNN | Mean | 0.08487735 | 0.23492135 | -157.32% | -55.18% | 0/22 |
| 572 | Row Energy Gated - Mean Ensemble - Histogram Tree and Projected Linear or Fourier Features | Conditional selection | 0.08544309 | 0.24588641 | -160.94% | -61.96% | 0/22 |
| 573 | Winsorized Median Ensemble - Histogram Tree and Weighted KNN and Ridge | Median | 0.08381116 | 0.23893933 | -157.22% | -57.29% | 0/22 |
| 574 | Mean Ensemble - Rank Gaussian Histogram Tree and Winsorized Symbolic Regression | Mean | 0.08316804 | 0.24433867 | -157.66% | -62.02% | 0/22 |
| 575 | Missingness Gated - Fourier Projection Ridge Symbolic | Conditional selection | 0.09074274 | 0.24747934 | -182.40% | -60.97% | 0/22 |
| 576 | Rank Gaussian Row Energy Gated - Histogram Tree or Ridge | Conditional selection | 0.07730578 | 0.24760797 | -132.77% | -73.10% | 0/22 |
| 577 | Row Energy Gated - Missingness Projected Linear or Histogram Tree | Conditional selection | 0.08436169 | 0.25327352 | -157.15% | -66.15% | 0/22 |
| 578 | Row Energy Gated - Missingness Fourier Features or Signed Log Projected Linear | Conditional selection | 0.08861608 | 0.24667041 | -172.25% | -59.46% | 0/22 |
| 579 | Row Energy Gated - KNN Fourier Trees Projection Ridge | Conditional selection | 0.08585726 | 0.24486718 | -165.46% | -61.64% | 0/22 |
| 580 | Mean Ensemble - Trees KNN Fourier | Mean | 0.07952443 | 0.23898287 | -141.48% | -59.59% | 0/22 |
| 581 | Rank Gaussian Mean Ensemble - Winsorized Ridge and Weighted KNN | Mean | 0.07859144 | 0.23740142 | -134.02% | -61.64% | 0/22 |
| 582 | Mean Ensemble - Missingness Projected Linear and Histogram Tree | Mean | 0.08502284 | 0.24580346 | -158.98% | -63.62% | 0/22 |
| 583 | Median Ensemble - Missingness Ridge and Projected Linear and Fourier Features | Median | 0.09534105 | 0.25417652 | -195.46% | -68.54% | 0/22 |
| 584 | Missingness Gated - Fourier Features or Signed Log Histogram Tree | Conditional selection | 0.07443111 | 0.23168356 | -123.51% | -53.34% | 0/22 |
| 585 | Winsorized Mean Ensemble - Weighted KNN and Ridge | Mean | 0.08904163 | 0.23787550 | -175.96% | -56.17% | 0/22 |
| 586 | Mean Ensemble - Row Energy Gated - Fourier Features or Projected Linear and Weighted KNN | Mean | 0.08803300 | 0.23423092 | -168.24% | -53.84% | 0/22 |
| 587 | Row Energy Gated - Mean Ensemble - Histogram Tree and Projected Linear or Ridge | Conditional selection | 0.08751126 | 0.25056668 | -184.80% | -67.22% | 0/22 |
| 588 | Winsorized Median Ensemble - Histogram Tree and Weighted KNN and Symbolic Regression | Median | 0.08394310 | 0.23735958 | -157.72% | -56.89% | 0/22 |
| 589 | Mean Ensemble - Rank Gaussian Weighted KNN and Winsorized Projected Linear | Mean | 0.08348062 | 0.23583095 | -151.64% | -55.12% | 0/22 |
| 590 | Missingness Gated - Trees Fourier Ridge Symbolic | Conditional selection | 0.09121312 | 0.24705839 | -184.03% | -63.65% | 0/22 |
| 591 | Rank Gaussian Row Energy Gated - Histogram Tree or Symbolic Regression | Conditional selection | 0.07739095 | 0.24625505 | -143.96% | -69.29% | 0/22 |
| 592 | Row Energy Gated - Missingness Projected Linear or Weighted KNN | Conditional selection | 0.09153020 | 0.25184694 | -176.79% | -61.30% | 0/22 |
| 593 | Row Energy Gated - Missingness Fourier Features or Signed Log Ridge | Conditional selection | 0.08967296 | 0.25005954 | -176.12% | -63.07% | 0/22 |
| 594 | Row Energy Gated - KNN Fourier Trees Projection Symbolic | Conditional selection | 0.08612716 | 0.24378728 | -166.03% | -60.07% | 0/22 |
| 595 | Mean Ensemble - Missingness Histogram Tree and Row Energy Gated - Weighted KNN or Ridge | Mean | 0.08028930 | 0.24128451 | -151.14% | -62.00% | 0/22 |
| 596 | Rank Gaussian Mean Ensemble - Winsorized Symbolic Regression and Weighted KNN | Mean | 0.07867517 | 0.23399913 | -134.02% | -58.97% | 0/22 |
| 597 | Mean Ensemble - Missingness Fourier Features and Histogram Tree | Mean | 0.08537699 | 0.24488746 | -159.95% | -63.75% | 0/22 |
| 598 | Median Ensemble - Symbolic Projection Fourier | Median | 0.09428983 | 0.25118908 | -191.51% | -65.93% | 0/22 |
| 599 | Missingness Gated - Fourier Features or Signed Log Weighted KNN | Conditional selection | 0.07746197 | 0.22009010 | -136.61% | -43.43% | 0/22 |
| 600 | Winsorized Mean Ensemble - Weighted KNN and Symbolic Regression | Mean | 0.08716096 | 0.23543468 | -168.65% | -54.49% | 0/22 |
| 601 | Mean Ensemble - Row Energy Gated - Fourier Features or Ridge and Weighted KNN | Mean | 0.08863136 | 0.23605044 | -175.65% | -55.73% | 0/22 |
| 602 | Row Energy Gated - Trees Projection Symbolic | Conditional selection | 0.08717195 | 0.24748664 | -178.45% | -61.69% | 0/22 |
| 603 | Winsorized Median Ensemble - Histogram Tree and Projected Linear and Fourier Features | Median | 0.09187678 | 0.24886945 | -183.46% | -62.45% | 0/22 |
| 604 | Mean Ensemble - Rank Gaussian Weighted KNN and Winsorized Fourier Features | Mean | 0.08357980 | 0.23411220 | -150.94% | -54.59% | 0/22 |
| 605 | Missingness Gated - KNN Fourier Ridge Symbolic | Conditional selection | 0.09098003 | 0.24598002 | -183.13% | -61.62% | 0/22 |
| 606 | Rank Gaussian Row Energy Gated - Weighted KNN or Histogram Tree | Conditional selection | 0.07732066 | 0.24648706 | -135.49% | -63.89% | 0/22 |
| 607 | Row Energy Gated - Missingness Projected Linear or Fourier Features | Conditional selection | 0.08997796 | 0.25117687 | -175.49% | -64.04% | 0/22 |
| 608 | Row Energy Gated - Missingness Fourier Features or Signed Log Symbolic Regression | Conditional selection | 0.08971626 | 0.24794898 | -186.95% | -60.45% | 0/22 |
| 609 | Row Energy Gated - KNN Fourier Trees Ridge Symbolic | Conditional selection | 0.08707111 | 0.24564388 | -179.22% | -61.35% | 0/22 |
| 610 | Mean Ensemble - Trees KNN Symbolic | Mean | 0.08030553 | 0.23977639 | -150.02% | -59.66% | 0/22 |
| 611 | Rank Gaussian Mean Ensemble - Winsorized Histogram Tree and Projected Linear | Mean | 0.07855913 | 0.24436703 | -136.63% | -65.21% | 0/22 |
| 612 | Mean Ensemble - Missingness Ridge and Histogram Tree | Mean | 0.08678930 | 0.24755934 | -165.43% | -65.76% | 0/22 |
| 613 | Median Ensemble - Missingness Histogram Tree and Projected Linear and Ridge | Median | 0.09359822 | 0.25301105 | -189.14% | -67.46% | 0/22 |
| 614 | Missingness Gated - Fourier Features or Signed Log Projected Linear | Conditional selection | 0.08429919 | 0.24389450 | -159.30% | -55.47% | 0/22 |
| 615 | Winsorized Mean Ensemble - Projected Linear and Fourier Features | Mean | 0.09299668 | 0.25041197 | -185.90% | -63.00% | 0/22 |
| 616 | Mean Ensemble - Fourier Symbolic KNN | Mean | 0.08859245 | 0.23481297 | -174.31% | -53.97% | 0/22 |
| 617 | Row Energy Gated - Mean Ensemble - Histogram Tree and Fourier Features or Weighted KNN | Conditional selection | 0.08714294 | 0.24504591 | -163.18% | -58.72% | 0/22 |
| 618 | Winsorized Median Ensemble - Histogram Tree and Projected Linear and Ridge | Median | 0.09226507 | 0.25167442 | -186.97% | -63.86% | 0/22 |
| 619 | Mean Ensemble - Rank Gaussian Weighted KNN and Winsorized Ridge | Mean | 0.08483386 | 0.23712351 | -160.39% | -56.31% | 0/22 |
| 620 | Missingness Gated - Projection Fourier Ridge Symbolic | Conditional selection | 0.09118043 | 0.24492940 | -185.21% | -60.34% | 0/22 |
| 621 | Rank Gaussian Row Energy Gated - Weighted KNN or Projected Linear | Conditional selection | 0.07631541 | 0.24346607 | -130.00% | -64.89% | 0/22 |
| 622 | Row Energy Gated - Missingness Projected Linear or Ridge | Conditional selection | 0.09204614 | 0.25585715 | -199.34% | -69.31% | 0/22 |
| 623 | Row Energy Gated - Missingness Ridge or Signed Log Histogram Tree | Conditional selection | 0.08664554 | 0.25430619 | -165.25% | -66.72% | 0/22 |
| 624 | Row Energy Gated - KNN Fourier Projection Ridge Symbolic | Conditional selection | 0.08718829 | 0.24532257 | -180.09% | -61.44% | 0/22 |
| 625 | Mean Ensemble - Trees Projection KNN | Mean | 0.08318143 | 0.24339022 | -151.47% | -60.04% | 0/22 |
| 626 | Rank Gaussian Mean Ensemble - Winsorized Weighted KNN and Projected Linear | Mean | 0.07814900 | 0.23457646 | -133.68% | -58.51% | 0/22 |
| 627 | Mean Ensemble - Missingness Symbolic Regression and Histogram Tree | Mean | 0.08478870 | 0.24421166 | -163.52% | -63.07% | 0/22 |
| 628 | Median Ensemble - Missingness Weighted KNN and Projected Linear and Ridge | Median | 0.09468353 | 0.25211511 | -192.99% | -66.19% | 0/22 |
| 629 | Missingness Gated - Fourier Features or Signed Log Ridge | Conditional selection | 0.08742708 | 0.24725198 | -170.98% | -57.68% | 0/22 |
| 630 | Winsorized Mean Ensemble - Projected Linear and Ridge | Mean | 0.09488881 | 0.25430082 | -198.32% | -65.35% | 0/22 |
| 631 | Mean Ensemble - Row Energy Gated - Ridge or Histogram Tree and Weighted KNN | Mean | 0.08553403 | 0.23646909 | -159.22% | -55.78% | 0/22 |
| 632 | Row Energy Gated - Mean Ensemble - Histogram Tree and Fourier Features or Projected Linear | Conditional selection | 0.08601246 | 0.24467724 | -164.43% | -60.61% | 0/22 |
| 633 | Winsorized Median Ensemble - Histogram Tree and Projected Linear and Symbolic Regression | Median | 0.09039194 | 0.24932015 | -180.35% | -62.58% | 0/22 |
| 634 | Mean Ensemble - Rank Gaussian Weighted KNN and Winsorized Symbolic Regression | Mean | 0.08302244 | 0.23476364 | -153.33% | -54.71% | 0/22 |
| 635 | Row Energy Gated - Fourier Trees KNN Projection | Conditional selection | 0.08673300 | 0.24723584 | -165.63% | -60.52% | 0/22 |
| 636 | Rank Gaussian Row Energy Gated - Weighted KNN or Fourier Features | Conditional selection | 0.07673268 | 0.24313890 | -131.08% | -64.54% | 0/22 |
| 637 | Row Energy Gated - Missingness Projected Linear or Symbolic Regression | Conditional selection | 0.09170683 | 0.25277711 | -193.00% | -63.78% | 0/22 |
| 638 | Row Energy Gated - Missingness Ridge or Signed Log Weighted KNN | Conditional selection | 0.09126363 | 0.25277016 | -177.10% | -62.19% | 0/22 |
| 639 | Row Energy Gated - KNN Ridge Trees Projection Fourier | Conditional selection | 0.08604763 | 0.24484763 | -164.38% | -60.90% | 0/22 |
| 640 | Mean Ensemble - Trees Projection Fourier | Mean | 0.08247466 | 0.24328630 | -150.27% | -61.39% | 0/22 |
| 641 | Rank Gaussian Mean Ensemble - Winsorized Fourier Features and Projected Linear | Mean | 0.07950405 | 0.24928896 | -138.22% | -71.15% | 0/22 |
| 644 | Missingness Gated - Fourier Features or Signed Log Symbolic Regression | Conditional selection | 0.08386437 | 0.24226310 | -158.54% | -56.55% | 0/22 |
| 645 | Winsorized Mean Ensemble - Projected Linear and Symbolic Regression | Mean | 0.09194400 | 0.25107153 | -186.96% | -62.89% | 0/22 |
| 646 | Mean Ensemble - Row Energy Gated - Ridge or Projected Linear and Weighted KNN | Mean | 0.08868969 | 0.23577866 | -170.14% | -54.44% | 0/22 |
| 647 | Row Energy Gated - Mean Ensemble - Histogram Tree and Fourier Features or Ridge | Conditional selection | 0.08765888 | 0.24905612 | -185.73% | -66.73% | 0/22 |
| 648 | Winsorized Median Ensemble - Histogram Tree and Fourier Features and Ridge | Median | 0.09195008 | 0.24978096 | -185.81% | -63.93% | 0/22 |
| 649 | Mean Ensemble - Rank Gaussian Projected Linear and Winsorized Fourier Features | Mean | 0.08499917 | 0.24927556 | -157.22% | -64.89% | 0/22 |
| 650 | Row Energy Gated - Ridge Trees KNN Projection | Conditional selection | 0.08869015 | 0.25110127 | -171.75% | -62.03% | 0/22 |
| 651 | Rank Gaussian Row Energy Gated - Weighted KNN or Ridge | Conditional selection | 0.07659930 | 0.24750513 | -131.24% | -71.63% | 0/22 |
| 652 | Row Energy Gated - Missingness Fourier Features or Histogram Tree | Conditional selection | 0.08470322 | 0.25036263 | -159.38% | -65.11% | 0/22 |
| 653 | Row Energy Gated - Missingness Ridge or Signed Log Projected Linear | Conditional selection | 0.09057323 | 0.25053584 | -178.38% | -60.96% | 0/22 |
| 654 | Row Energy Gated - KNN Ridge Trees Projection Symbolic | Conditional selection | 0.08676741 | 0.24550451 | -167.93% | -60.68% | 0/22 |
| 655 | Mean Ensemble - Trees Projection Ridge | Mean | 0.08323953 | 0.24558794 | -159.93% | -63.79% | 0/22 |
| 656 | Rank Gaussian Mean Ensemble - Winsorized Ridge and Projected Linear | Mean | 0.07971917 | 0.25417383 | -139.10% | -75.60% | 0/22 |
| 657 | Mean Ensemble - Missingness Projected Linear and Weighted KNN | Mean | 0.09044722 | 0.23789988 | -175.87% | -56.53% | 0/22 |
| 658 | Median Ensemble - Missingness Symbolic Regression and Projected Linear and Ridge | Median | 0.09503226 | 0.25422934 | -194.42% | -68.13% | 0/22 |
| 659 | Missingness Gated - Ridge or Signed Log Histogram Tree | Conditional selection | 0.07475443 | 0.23218752 | -125.71% | -55.39% | 0/22 |
| 660 | Winsorized Mean Ensemble - Fourier Features and Ridge | Mean | 0.09486789 | 0.25196801 | -195.76% | -64.40% | 0/22 |
| 661 | Mean Ensemble - Row Energy Gated - Ridge or Fourier Features and Weighted KNN | Mean | 0.08859842 | 0.23553069 | -169.35% | -54.46% | 0/22 |
| 662 | Row Energy Gated - Trees Fourier Symbolic | Conditional selection | 0.08731957 | 0.24597608 | -179.39% | -61.20% | 0/22 |
| 663 | Winsorized Median Ensemble - Histogram Tree and Fourier Features and Symbolic Regression | Median | 0.09024475 | 0.24771141 | -179.64% | -61.96% | 0/22 |
| 664 | Mean Ensemble - Rank Gaussian Projected Linear and Winsorized Ridge | Mean | 0.08633421 | 0.25296006 | -166.70% | -67.30% | 0/22 |
| 665 | Row Energy Gated - Symbolic Trees KNN Projection | Conditional selection | 0.08605582 | 0.24841277 | -162.99% | -60.98% | 0/22 |
| 666 | Rank Gaussian Row Energy Gated - Weighted KNN or Symbolic Regression | Conditional selection | 0.07668447 | 0.24615221 | -142.43% | -67.83% | 0/22 |
| 667 | Row Energy Gated - Missingness Fourier Features or Weighted KNN | Conditional selection | 0.09187173 | 0.24893605 | -179.02% | -60.26% | 0/22 |
| 668 | Row Energy Gated - Missingness Ridge or Signed Log Fourier Features | Conditional selection | 0.09110003 | 0.25036472 | -179.72% | -61.45% | 0/22 |
| 669 | Row Energy Gated - KNN Ridge Trees Fourier Symbolic | Conditional selection | 0.08614068 | 0.24527391 | -165.58% | -60.68% | 0/22 |
| 670 | Mean Ensemble - Trees Projection Symbolic | Mean | 0.08325576 | 0.24407982 | -158.81% | -61.45% | 0/22 |
| 671 | Rank Gaussian Mean Ensemble - Winsorized Symbolic Regression and Projected Linear | Mean | 0.07954749 | 0.25000040 | -138.20% | -72.69% | 0/22 |
| 672 | Mean Ensemble - Missingness Fourier Features and Weighted KNN | Mean | 0.09074908 | 0.23678683 | -176.60% | -56.07% | 0/22 |
| 673 | Median Ensemble - Missingness Histogram Tree and Projected Linear and Symbolic Regression | Median | 0.09220378 | 0.24940796 | -187.57% | -64.60% | 0/22 |
| 674 | Missingness Gated - Ridge or Signed Log Weighted KNN | Conditional selection | 0.07778528 | 0.22059406 | -138.81% | -45.49% | 0/22 |
| 675 | Winsorized Mean Ensemble - Fourier Features and Symbolic Regression | Mean | 0.09197110 | 0.24917795 | -184.88% | -62.20% | 0/22 |
| 676 | Mean Ensemble - Row Energy Gated - Ridge or Symbolic Regression and Weighted KNN | Mean | 0.08924913 | 0.23636070 | -176.20% | -54.56% | 0/22 |
| 677 | Row Energy Gated - Mean Ensemble - Histogram Tree and Ridge or Weighted KNN | Conditional selection | 0.08786291 | 0.24676566 | -165.37% | -59.34% | 0/22 |
| 678 | Winsorized Median Ensemble - Histogram Tree and Ridge and Symbolic Regression | Median | 0.09049766 | 0.25089037 | -186.89% | -63.69% | 0/22 |
| 679 | Mean Ensemble - Rank Gaussian Projected Linear and Winsorized Symbolic Regression | Mean | 0.08420130 | 0.25023761 | -158.48% | -65.83% | 0/22 |
| 680 | Row Energy Gated - Projection Trees KNN Fourier | Conditional selection | 0.08647191 | 0.25053944 | -163.51% | -62.28% | 0/22 |
| 681 | Rank Gaussian Row Energy Gated - Projected Linear or Histogram Tree | Conditional selection | 0.07925031 | 0.25216359 | -142.01% | -67.52% | 0/22 |
| 683 | Row Energy Gated - Missingness Fourier Features or Projected Linear | Conditional selection | 0.09074125 | 0.24856739 | -180.26% | -62.15% | 0/22 |
| 684 | Row Energy Gated - Missingness Ridge or Signed Log Symbolic Regression | Conditional selection | 0.09167341 | 0.25181441 | -193.07% | -61.96% | 0/22 |
| 685 | Row Energy Gated - KNN Ridge Projection Fourier Symbolic | Conditional selection | 0.08691964 | 0.24534719 | -167.47% | -60.89% | 0/22 |
| 686 | Mean Ensemble - Trees Fourier KNN | Mean | 0.08326138 | 0.24183875 | -152.22% | -59.48% | 0/22 |
| 687 | Rank Gaussian Mean Ensemble - Winsorized Histogram Tree and Fourier Features | Mean | 0.07896698 | 0.24273688 | -137.69% | -64.55% | 0/22 |
| 688 | Mean Ensemble - Missingness Ridge and Weighted KNN | Mean | 0.09209634 | 0.23942393 | -181.84% | -57.93% | 0/22 |
| 689 | Median Ensemble - Missingness Weighted KNN and Projected Linear and Symbolic Regression | Median | 0.09270494 | 0.24783150 | -186.71% | -62.78% | 0/22 |
| 690 | Missingness Gated - Ridge or Signed Log Projected Linear | Conditional selection | 0.08462251 | 0.24439846 | -161.51% | -57.52% | 0/22 |
| 691 | Winsorized Mean Ensemble - Ridge and Symbolic Regression | Mean | 0.09378872 | 0.25306299 | -199.79% | -64.49% | 0/22 |
| 692 | Mean Ensemble - Row Energy Gated - Symbolic Regression or Histogram Tree and Weighted KNN | Mean | 0.08453148 | 0.23563870 | -155.99% | -55.53% | 0/22 |
| 693 | Row Energy Gated - Mean Ensemble - Histogram Tree and Ridge or Projected Linear | Conditional selection | 0.08673243 | 0.24639699 | -166.62% | -61.23% | 0/22 |
| 694 | Winsorized Median Ensemble - Weighted KNN and Projected Linear and Fourier Features | Median | 0.09205223 | 0.24739535 | -182.69% | -61.23% | 0/22 |
| 695 | Mean Ensemble - Rank Gaussian Fourier Features and Winsorized Ridge | Mean | 0.08688591 | 0.25052388 | -168.20% | -65.97% | 0/22 |
| 696 | Row Energy Gated - Ridge Trees KNN Fourier | Conditional selection | 0.08877059 | 0.25149399 | -171.85% | -62.75% | 0/22 |
| 697 | Rank Gaussian Row Energy Gated - Projected Linear or Weighted KNN | Conditional selection | 0.08173601 | 0.25557457 | -144.00% | -66.21% | 0/22 |
| 698 | Row Energy Gated - Missingness Fourier Features or Ridge | Conditional selection | 0.09238767 | 0.25294626 | -201.57% | -68.27% | 0/22 |
| 699 | Row Energy Gated - Missingness Symbolic Regression or Signed Log Histogram Tree | Conditional selection | 0.08401121 | 0.25161769 | -156.49% | -65.68% | 0/22 |
| 700 | Row Energy Gated - KNN Symbolic Trees Projection Fourier | Conditional selection | 0.08514723 | 0.24393627 | -161.39% | -60.55% | 0/22 |
| 701 | Mean Ensemble - Trees Fourier Projection | Mean | 0.08268117 | 0.24184582 | -152.10% | -60.33% | 0/22 |
| 702 | Rank Gaussian Mean Ensemble - Winsorized Weighted KNN and Fourier Features | Mean | 0.07837763 | 0.23280441 | -134.29% | -57.41% | 0/22 |
| 703 | Mean Ensemble - Missingness Symbolic Regression and Weighted KNN | Mean | 0.09030220 | 0.23639036 | -179.47% | -55.62% | 0/22 |
| 705 | Missingness Gated - Ridge or Signed Log Fourier Features | Conditional selection | 0.08558312 | 0.23919710 | -165.28% | -56.49% | 0/22 |
| 706 | Mean Ensemble - Symbolic Projection KNN | Mean | 0.08768713 | 0.23494826 | -166.91% | -54.19% | 0/22 |
| 707 | Row Energy Gated - Mean Ensemble - Histogram Tree and Ridge or Fourier Features | Conditional selection | 0.08631068 | 0.24609559 | -164.07% | -62.08% | 0/22 |
| 708 | Winsorized Median Ensemble - Weighted KNN and Projected Linear and Ridge | Median | 0.09288858 | 0.25051827 | -187.36% | -62.87% | 0/22 |
| 709 | Mean Ensemble - Rank Gaussian Fourier Features and Winsorized Symbolic Regression | Mean | 0.08464326 | 0.24813532 | -159.60% | -64.84% | 0/22 |
| 710 | Row Energy Gated - Symbolic Trees KNN Fourier | Conditional selection | 0.08613626 | 0.24880549 | -163.09% | -61.70% | 0/22 |
| 711 | Rank Gaussian Row Energy Gated - Projected Linear or Fourier Features | Conditional selection | 0.07866232 | 0.24881543 | -137.60% | -68.17% | 0/22 |
| 712 | Row Energy Gated - Missingness Fourier Features or Symbolic Regression | Conditional selection | 0.09204836 | 0.24986622 | -195.22% | -62.74% | 0/22 |
| 713 | Row Energy Gated - Missingness Symbolic Regression or Signed Log Weighted KNN | Conditional selection | 0.08862929 | 0.25008166 | -168.34% | -61.14% | 0/22 |
| 714 | Row Energy Gated - KNN Symbolic Trees Projection Ridge | Conditional selection | 0.08559711 | 0.24567305 | -164.38% | -61.90% | 0/22 |
| 715 | Mean Ensemble - Trees Fourier Ridge | Mean | 0.08331949 | 0.24403647 | -160.68% | -63.23% | 0/22 |
| 716 | Rank Gaussian Mean Ensemble - Winsorized Projected Linear and Fourier Features | Mean | 0.07970940 | 0.24912768 | -138.62% | -70.79% | 0/22 |
| 719 | Missingness Gated - Ridge or Signed Log Symbolic Regression | Conditional selection | 0.08418769 | 0.24276706 | -160.74% | -58.60% | 0/22 |
| 720 | Mean Ensemble - Symbolic Fourier KNN | Mean | 0.08759586 | 0.23470029 | -166.12% | -54.21% | 0/22 |
| 721 | Row Energy Gated - Mean Ensemble - Histogram Tree and Ridge or Symbolic Regression | Conditional selection | 0.08803955 | 0.24769583 | -181.58% | -61.82% | 0/22 |
| 722 | Winsorized Median Ensemble - Weighted KNN and Projected Linear and Symbolic Regression | Median | 0.09055227 | 0.24757476 | -178.97% | -60.45% | 0/22 |
| 723 | Mean Ensemble - Rank Gaussian Ridge and Winsorized Symbolic Regression | Mean | 0.08472249 | 0.25312297 | -160.43% | -68.87% | 0/22 |
| 724 | Row Energy Gated - Projection Trees KNN Ridge | Conditional selection | 0.08636814 | 0.25178776 | -164.35% | -63.51% | 0/22 |
| 725 | Rank Gaussian Row Energy Gated - Projected Linear or Ridge | Conditional selection | 0.07852895 | 0.25318166 | -137.76% | -75.27% | 0/22 |
| 726 | Row Energy Gated - Missingness Symbolic Regression or Signed Log Projected Linear | Conditional selection | 0.08793889 | 0.24784734 | -169.62% | -59.92% | 0/22 |
| 727 | Row Energy Gated - KNN Symbolic Trees Fourier Ridge | Conditional selection | 0.08491667 | 0.24548796 | -161.69% | -62.47% | 0/22 |
| 728 | Mean Ensemble - Trees Fourier Symbolic | Mean | 0.08333572 | 0.24252835 | -159.56% | -60.89% | 0/22 |
| 729 | Rank Gaussian Mean Ensemble - Winsorized Ridge and Fourier Features | Mean | 0.08009599 | 0.25160799 | -140.07% | -73.81% | 0/22 |
| 731 | Median Ensemble - Missingness Histogram Tree and Fourier Features and Ridge | Median | 0.09368091 | 0.25133385 | -189.38% | -67.52% | 0/22 |
| 732 | Missingness Gated - Symbolic Regression or Signed Log Histogram Tree | Conditional selection | 0.07473177 | 0.23216310 | -124.14% | -54.49% | 0/22 |
| 733 | Mean Ensemble - Row Energy Gated - Symbolic Regression or Ridge and Weighted KNN | Mean | 0.08828548 | 0.23676778 | -174.31% | -56.09% | 0/22 |
| 734 | Row Energy Gated - Mean Ensemble - Histogram Tree and Symbolic Regression or Weighted KNN | Conditional selection | 0.08697400 | 0.24574878 | -162.47% | -59.07% | 0/22 |
| 735 | Winsorized Median Ensemble - Weighted KNN and Fourier Features and Ridge | Median | 0.09270356 | 0.24771712 | -185.54% | -62.45% | 0/22 |
| 736 | Row Energy Gated - Fourier Trees KNN Ridge | Conditional selection | 0.08670967 | 0.24887688 | -166.57% | -62.47% | 0/22 |
| 737 | Rank Gaussian Row Energy Gated - Projected Linear or Symbolic Regression | Conditional selection | 0.07861412 | 0.25182874 | -148.95% | -71.46% | 0/22 |
| 738 | Row Energy Gated - Missingness Ridge or Weighted KNN | Conditional selection | 0.09382888 | 0.25280148 | -185.14% | -61.77% | 0/22 |
| 739 | Row Energy Gated - Missingness Symbolic Regression or Signed Log Fourier Features | Conditional selection | 0.08846569 | 0.24767622 | -170.96% | -60.40% | 0/22 |
| 740 | Row Energy Gated - KNN Symbolic Projection Fourier Ridge | Conditional selection | 0.08598160 | 0.24510079 | -164.64% | -61.58% | 0/22 |
| 741 | Mean Ensemble - Missingness Histogram Tree and Row Energy Gated - Ridge or Weighted KNN | Mean | 0.08408282 | 0.24360199 | -154.73% | -60.19% | 0/22 |
| 742 | Rank Gaussian Mean Ensemble - Winsorized Symbolic Regression and Fourier Features | Mean | 0.07993545 | 0.24796688 | -139.29% | -72.14% | 0/22 |
| 743 | Mean Ensemble - Missingness Fourier Features and Projected Linear | Mean | 0.09477057 | 0.25197621 | -192.93% | -66.38% | 0/22 |
| 744 | Median Ensemble - Missingness Weighted KNN and Fourier Features and Ridge | Median | 0.09496399 | 0.24997367 | -193.37% | -66.05% | 0/22 |
| 745 | Missingness Gated - Symbolic Regression or Signed Log Weighted KNN | Conditional selection | 0.07776263 | 0.22056965 | -137.25% | -44.59% | 0/22 |
| 746 | Mean Ensemble - Row Energy Gated - Histogram Tree or Weighted KNN and Projected Linear | Mean | 0.08628408 | 0.24502551 | -162.80% | -59.87% | 0/22 |
| 747 | Row Energy Gated - Trees Symbolic Projection | Conditional selection | 0.08584352 | 0.24538012 | -163.72% | -60.96% | 0/22 |
| 748 | Winsorized Median Ensemble - Weighted KNN and Fourier Features and Symbolic Regression | Median | 0.09041368 | 0.24624174 | -177.33% | -59.95% | 0/22 |
| 749 | Row Energy Gated - Symbolic Trees KNN Ridge | Conditional selection | 0.08603249 | 0.25005381 | -163.93% | -62.93% | 0/22 |
| 750 | Rank Gaussian Row Energy Gated - Fourier Features or Histogram Tree | Conditional selection | 0.07838261 | 0.25133913 | -138.26% | -70.42% | 0/22 |
| 751 | Row Energy Gated - Missingness Ridge or Projected Linear | Conditional selection | 0.09269840 | 0.25243282 | -186.38% | -63.66% | 0/22 |
| 752 | Row Energy Gated - Missingness Symbolic Regression or Signed Log Ridge | Conditional selection | 0.08899578 | 0.25123647 | -173.48% | -63.53% | 0/22 |
| 753 | Row Energy Gated - Projection Fourier Trees KNN Ridge | Conditional selection | 0.08637477 | 0.24986446 | -164.95% | -62.76% | 0/22 |
| 754 | Mean Ensemble - Trees Ridge Projection | Mean | 0.08350260 | 0.24360906 | -154.61% | -61.04% | 0/22 |
| 755 | Rank Gaussian Mean Ensemble - Winsorized Histogram Tree and Ridge | Mean | 0.07897635 | 0.24658274 | -138.18% | -67.69% | 0/22 |
| 756 | Mean Ensemble - Missingness Ridge and Projected Linear | Mean | 0.09673264 | 0.25557002 | -200.58% | -69.20% | 0/22 |
| 758 | Missingness Gated - Symbolic Regression or Signed Log Projected Linear | Conditional selection | 0.08459985 | 0.24437405 | -159.94% | -56.62% | 0/22 |
| 759 | Mean Ensemble - Row Energy Gated - Histogram Tree or Fourier Features and Projected Linear | Mean | 0.08668703 | 0.24595118 | -166.31% | -62.70% | 0/22 |
| 760 | Row Energy Gated - Trees Symbolic Fourier | Conditional selection | 0.08542176 | 0.24507872 | -161.16% | -61.80% | 0/22 |
| 761 | Winsorized Median Ensemble - Weighted KNN and Ridge and Symbolic Regression | Median | 0.09115962 | 0.24893030 | -189.34% | -61.32% | 0/22 |
| 762 | Row Energy Gated - Projection Trees KNN Symbolic | Conditional selection | 0.08649832 | 0.25111001 | -164.79% | -62.74% | 0/22 |
| 763 | Rank Gaussian Row Energy Gated - Fourier Features or Weighted KNN | Conditional selection | 0.08086832 | 0.25475011 | -140.25% | -69.11% | 0/22 |
| 764 | Row Energy Gated - Missingness Ridge or Fourier Features | Conditional selection | 0.09227665 | 0.25213142 | -183.83% | -64.50% | 0/22 |
| 765 | Row Energy Gated - Missingness Histogram Tree or Winsorized Weighted KNN | Conditional selection | 0.08321373 | 0.24442747 | -150.14% | -59.37% | 0/22 |
| 766 | Row Energy Gated - Projection Fourier Trees KNN Symbolic | Conditional selection | 0.08650495 | 0.24918671 | -165.39% | -61.98% | 0/22 |
| 767 | Mean Ensemble - Trees Ridge Fourier | Mean | 0.08337605 | 0.24349807 | -153.53% | -61.54% | 0/22 |
| 768 | Rank Gaussian Mean Ensemble - Winsorized Weighted KNN and Ridge | Mean | 0.07844103 | 0.23663140 | -134.80% | -61.14% | 0/22 |
| 769 | Mean Ensemble - Missingness Symbolic Regression and Projected Linear | Mean | 0.09383031 | 0.25161916 | -193.03% | -65.69% | 0/22 |
| 770 | Median Ensemble - Missingness Symbolic Regression and Fourier Features and Ridge | Median | 0.09525375 | 0.25236553 | -195.04% | -67.63% | 0/22 |
| 771 | Missingness Gated - Symbolic Regression or Signed Log Fourier Features | Conditional selection | 0.08556047 | 0.23917269 | -163.71% | -55.60% | 0/22 |
| 773 | Mean Ensemble - Row Energy Gated - Histogram Tree or Ridge and Projected Linear | Mean | 0.08754303 | 0.24837795 | -174.15% | -65.32% | 0/22 |
| 774 | Row Energy Gated - Mean Ensemble - Histogram Tree and Symbolic Regression or Ridge | Conditional selection | 0.08748994 | 0.24975899 | -185.02% | -67.07% | 0/22 |
| 775 | Winsorized Median Ensemble - Projected Linear and Fourier Features and Ridge | Median | 0.09356859 | 0.25232360 | -189.30% | -64.65% | 0/22 |
| 776 | Row Energy Gated - Fourier Trees KNN Symbolic | Conditional selection | 0.08683985 | 0.24819912 | -167.01% | -61.70% | 0/22 |
| 777 | Rank Gaussian Row Energy Gated - Fourier Features or Projected Linear | Conditional selection | 0.07737737 | 0.24831815 | -132.78% | -71.42% | 0/22 |
| 778 | Row Energy Gated - Missingness Ridge or Symbolic Regression | Conditional selection | 0.09400551 | 0.25373165 | -201.34% | -64.24% | 0/22 |
| 779 | Row Energy Gated - Missingness Histogram Tree or Winsorized Projected Linear | Conditional selection | 0.08340690 | 0.24299945 | -154.81% | -58.82% | 0/22 |
| 780 | Row Energy Gated - Projection Fourier Trees Ridge Symbolic | Conditional selection | 0.09129965 | 0.25155276 | -192.16% | -64.06% | 0/22 |
| 781 | Mean Ensemble - Trees Ridge Symbolic | Mean | 0.08415716 | 0.24429159 | -162.07% | -61.61% | 0/22 |
| 782 | Rank Gaussian Mean Ensemble - Winsorized Projected Linear and Ridge | Mean | 0.07974226 | 0.25408789 | -139.20% | -75.31% | 0/22 |
| 783 | Median Ensemble - Missingness Histogram Tree and Fourier Features and Symbolic Regression | Median | 0.09215897 | 0.24886433 | -187.32% | -64.69% | 0/22 |
| 784 | Row Energy Gated - Mean Ensemble - Weighted KNN and Projected Linear or Histogram Tree | Conditional selection | 0.07998551 | 0.24701183 | -143.85% | -63.23% | 0/22 |
| 785 | Missingness Gated - Symbolic Regression or Signed Log Ridge | Conditional selection | 0.08772774 | 0.24773152 | -171.61% | -58.83% | 0/22 |
| 787 | Winsorized Median Ensemble - Projected Linear and Fourier Features and Symbolic Regression | Median | 0.09250476 | 0.24998565 | -185.49% | -62.60% | 0/22 |
| 788 | Rank Gaussian Row Energy Gated - Fourier Features or Ridge | Conditional selection | 0.07766126 | 0.25235720 | -134.02% | -78.17% | 0/22 |
| 790 | Mean Ensemble - Trees Symbolic Projection | Mean | 0.08744444 | 0.24682685 | -172.60% | -62.65% | 0/22 |
| 791 | Missingness Gated - Histogram Tree or Winsorized Weighted KNN | Conditional selection | 0.08012527 | 0.22586883 | -145.25% | -52.12% | 0/22 |
| 792 | Median Ensemble - Missingness Weighted KNN and Fourier Features and Symbolic Regression | Median | 0.09291654 | 0.24760785 | -186.94% | -63.18% | 0/22 |
| 793 | Missingness Gated - Histogram Tree or Winsorized Projected Linear | Conditional selection | 0.08757516 | 0.24927196 | -169.95% | -63.64% | 0/22 |
| 795 | Rank Gaussian Mean Ensemble - Winsorized Symbolic Regression and Ridge | Mean | 0.07994983 | 0.25269729 | -139.74% | -75.50% | 0/22 |
| 797 | Winsorized Median Ensemble - Projected Linear and Ridge and Symbolic Regression | Median | 0.09336339 | 0.25293626 | -197.36% | -64.16% | 0/22 |
| 798 | Row Energy Gated - Missingness Histogram Tree or Winsorized Fourier Features | Conditional selection | 0.08292960 | 0.24275371 | -152.39% | -59.48% | 0/22 |
| 799 | Row Energy Gated - Missingness Symbolic Regression or Weighted KNN | Conditional selection | 0.09119455 | 0.25011298 | -176.38% | -60.72% | 0/22 |
| 800 | Mean Ensemble - Signed Log Weighted KNN and Missingness Projected Linear | Mean | 0.08700973 | 0.23688723 | -164.07% | -56.19% | 0/22 |
| 802 | Row Energy Gated - Missingness Histogram Tree or Winsorized Ridge | Conditional selection | 0.08484731 | 0.24685974 | -173.29% | -62.61% | 0/22 |
| 804 | Rank Gaussian Row Energy Gated - Fourier Features or Symbolic Regression | Conditional selection | 0.07774643 | 0.25100428 | -145.21% | -74.36% | 0/22 |
| 805 | Missingness Gated - Histogram Tree or Winsorized Fourier Features | Conditional selection | 0.08794588 | 0.24520569 | -172.17% | -63.10% | 0/22 |
| 806 | Winsorized Median Ensemble - Fourier Features and Ridge and Symbolic Regression | Median | 0.09335165 | 0.25101236 | -197.29% | -64.02% | 0/22 |
| 807 | Mean Ensemble - Signed Log Weighted KNN and Missingness Fourier Features | Mean | 0.08726467 | 0.23580965 | -164.72% | -55.95% | 0/22 |
| 809 | Mean Ensemble - Row Energy Gated - Weighted KNN or Histogram Tree and Projected Linear | Mean | 0.08282445 | 0.24526735 | -153.35% | -61.88% | 0/22 |
| 811 | Rank Gaussian Mean Ensemble - Winsorized Histogram Tree and Symbolic Regression | Mean | 0.07915822 | 0.24265738 | -138.41% | -64.93% | 0/22 |
| 812 | Rank Gaussian Mean Ensemble - Winsorized Fourier Features and Ridge | Mean | 0.07990250 | 0.25162968 | -139.72% | -73.80% | 0/22 |
| 813 | Row Energy Gated - Missingness Symbolic Regression or Projected Linear | Conditional selection | 0.09006407 | 0.24974432 | -177.63% | -62.61% | 0/22 |
| 814 | Row Energy Gated - Mean Ensemble - Weighted KNN and Projected Linear or Ridge | Conditional selection | 0.08766996 | 0.24959545 | -186.04% | -66.38% | 0/22 |
| 815 | Rank Gaussian Row Energy Gated - Ridge or Histogram Tree | Conditional selection | 0.07953725 | 0.25483218 | -143.01% | -70.58% | 0/22 |
| 816 | Mean Ensemble - Missingness Ridge and Fourier Features | Mean | 0.09693623 | 0.25405675 | -200.85% | -68.77% | 0/22 |
| 817 | Row Energy Gated - Missingness Histogram Tree or Winsorized Symbolic Regression | Conditional selection | 0.08448996 | 0.24379657 | -169.80% | -59.88% | 0/22 |
| 818 | Missingness Median Ensemble - Histogram Tree and Weighted KNN and Projected Linear | Median | 0.08601532 | 0.23908130 | -162.07% | -58.28% | 0/22 |
| 820 | Rank Gaussian Mean Ensemble - Winsorized Weighted KNN and Symbolic Regression | Mean | 0.07851619 | 0.23289338 | -134.74% | -58.03% | 0/22 |
| 821 | Row Energy Gated - Missingness Symbolic Regression or Fourier Features | Conditional selection | 0.08964231 | 0.24944292 | -175.07% | -63.46% | 0/22 |
| 822 | Row Energy Gated - Ridge Trees KNN Symbolic | Conditional selection | 0.08879700 | 0.25206455 | -173.13% | -63.20% | 0/22 |
| 823 | Row Energy Gated - Projection Fourier KNN Ridge Symbolic | Conditional selection | 0.09141681 | 0.25089080 | -192.46% | -63.03% | 0/22 |
| 824 | Mean Ensemble - Trees Symbolic KNN | Mean | 0.08314594 | 0.24264949 | -151.72% | -59.85% | 0/22 |
| 825 | Row Energy Gated - Mean Ensemble - Weighted KNN and Projected Linear or Fourier Features | Conditional selection | 0.08560178 | 0.24491518 | -162.19% | -61.11% | 0/22 |
| 826 | Row Energy Gated - KNN Trees Projection Fourier | Conditional selection | 0.08353616 | 0.24329680 | -156.21% | -60.48% | 0/22 |
| 827 | Row Energy Gated - Projection Ridge Trees KNN Fourier | Conditional selection | 0.08750887 | 0.25073025 | -167.28% | -62.38% | 0/22 |
| 828 | Mean Ensemble - Trees Symbolic Projection | Mean | 0.08256572 | 0.24265656 | -151.60% | -60.70% | 0/22 |
| 829 | Mean Ensemble - Row Energy Gated - Weighted KNN or Fourier Features and Projected Linear | Mean | 0.08676033 | 0.24467159 | -167.26% | -61.60% | 0/22 |
| 830 | Median Ensemble - Missingness Histogram Tree and Ridge and Symbolic Regression | Median | 0.09231677 | 0.25090163 | -187.99% | -65.83% | 0/22 |
| 831 | Row Energy Gated - Ridge Trees Projection Fourier | Conditional selection | 0.09192797 | 0.25191713 | -183.16% | -64.21% | 0/22 |
| 832 | Mean Ensemble - Signed Log Weighted KNN and Missingness Symbolic Regression | Mean | 0.08684025 | 0.23541293 | -167.53% | -55.59% | 0/22 |
| 833 | Rank Gaussian Row Energy Gated - Ridge or Projected Linear | Conditional selection | 0.07853200 | 0.25181120 | -137.53% | -71.58% | 0/22 |
| 834 | Mean Ensemble - Missingness Symbolic Regression and Fourier Features | Mean | 0.09406106 | 0.25034384 | -193.49% | -65.48% | 0/22 |
| 835 | Missingness Median Ensemble - Histogram Tree and Weighted KNN and Fourier Features | Median | 0.08602576 | 0.23851003 | -161.82% | -58.66% | 0/22 |
| 836 | Row Energy Gated - Projection Ridge Trees KNN Symbolic | Conditional selection | 0.08753528 | 0.25130082 | -168.56% | -62.84% | 0/22 |
| 837 | Mean Ensemble - Trees Symbolic Fourier | Mean | 0.08243917 | 0.24254557 | -150.53% | -61.20% | 0/22 |
| 838 | Mean Ensemble - Row Energy Gated - Weighted KNN or Ridge and Projected Linear | Mean | 0.08761633 | 0.24709835 | -175.09% | -64.22% | 0/22 |
| 839 | Row Energy Gated - KNN Projection Symbolic | Conditional selection | 0.08733065 | 0.24651542 | -179.70% | -60.85% | 0/22 |
| 840 | Missingness Gated - Histogram Tree or Winsorized Ridge | Conditional selection | 0.09160376 | 0.25268727 | -184.92% | -66.52% | 0/22 |
| 841 | Mean Ensemble - Signed Log Weighted KNN and Missingness Ridge | Mean | 0.08856450 | 0.23849881 | -169.71% | -57.98% | 0/22 |
| 842 | Row Energy Gated - Symbolic Trees Projection Fourier | Conditional selection | 0.08929363 | 0.24922863 | -174.40% | -63.16% | 0/22 |
| 843 | Rank Gaussian Row Energy Gated - Ridge or Weighted KNN | Conditional selection | 0.08202295 | 0.25824316 | -145.00% | -69.27% | 0/22 |
| 844 | Missingness Gated - Histogram Tree or Winsorized Symbolic Regression | Conditional selection | 0.08741889 | 0.24671535 | -170.96% | -62.29% | 0/22 |
| 846 | Mean Ensemble - Signed Log Projected Linear and Missingness Fourier Features | Mean | 0.09165853 | 0.24967996 | -184.24% | -62.48% | 0/22 |
| 847 | Row Energy Gated - Missingness Weighted KNN or Winsorized Histogram Tree | Conditional selection | 0.07825676 | 0.24558423 | -138.34% | -62.92% | 0/22 |
| 848 | Row Energy Gated - Projection Ridge Trees Fourier Symbolic | Conditional selection | 0.09075929 | 0.25157967 | -179.79% | -63.62% | 0/22 |
| 849 | Mean Ensemble - Trees Symbolic Ridge | Mean | 0.08320404 | 0.24484721 | -160.18% | -63.61% | 0/22 |
| 851 | Mean Ensemble - KNN Symbolic Projection | Mean | 0.08751773 | 0.24554725 | -173.54% | -61.55% | 0/22 |
| 852 | Row Energy Gated - Mean Ensemble - Weighted KNN and Fourier Features or Histogram Tree | Conditional selection | 0.08013979 | 0.24544134 | -144.81% | -62.70% | 0/22 |
| 854 | Missingness Gated - Weighted KNN or Winsorized Histogram Tree | Conditional selection | 0.07454889 | 0.23304876 | -123.42% | -55.72% | 0/22 |
| 855 | Rank Gaussian Row Energy Gated - Ridge or Fourier Features | Conditional selection | 0.07894926 | 0.25148402 | -138.60% | -71.22% | 0/22 |
| 856 | Missingness Median Ensemble - Histogram Tree and Weighted KNN and Symbolic Regression | Median | 0.08614818 | 0.23847310 | -165.10% | -58.72% | 0/22 |
| 857 | Rank Gaussian Mean Ensemble - Winsorized Projected Linear and Symbolic Regression | Mean | 0.07963132 | 0.24969088 | -138.36% | -71.84% | 0/22 |
| 858 | Missingness Median Ensemble - Histogram Tree and Weighted KNN and Ridge | Median | 0.08584173 | 0.24000667 | -161.39% | -59.52% | 0/22 |
| 859 | Missingness Gated - Weighted KNN or Winsorized Projected Linear | Conditional selection | 0.08734206 | 0.24819359 | -169.05% | -61.60% | 0/22 |
| 860 | Rank Gaussian Row Energy Gated - Ridge or Symbolic Regression | Conditional selection | 0.07890106 | 0.25449734 | -149.95% | -74.52% | 0/22 |
| 862 | Median Ensemble - Missingness Weighted KNN and Ridge and Symbolic Regression | Median | 0.09342193 | 0.24911686 | -189.38% | -64.31% | 0/22 |
| 863 | Mean Ensemble - Row Energy Gated - Fourier Features or Histogram Tree and Projected Linear | Mean | 0.08711900 | 0.24904685 | -167.27% | -63.60% | 0/22 |
| 864 | Rank Gaussian Mean Ensemble - Winsorized Fourier Features and Symbolic Regression | Mean | 0.07980007 | 0.24770221 | -139.01% | -71.60% | 0/22 |
| 865 | Row Energy Gated - KNN Trees Projection Ridge | Conditional selection | 0.08398604 | 0.24503358 | -159.20% | -61.84% | 0/22 |
| 867 | Row Energy Gated - Rank Gaussian Histogram Tree or Weighted KNN | Conditional selection | 0.08477694 | 0.24412884 | -154.97% | -58.88% | 0/22 |
| 869 | Row Energy Gated - Rank Gaussian Histogram Tree or Projected Linear | Conditional selection | 0.08364645 | 0.24376018 | -156.21% | -60.77% | 0/22 |
| 871 | Rank Gaussian Row Energy Gated - Symbolic Regression or Histogram Tree | Conditional selection | 0.07931833 | 0.25217798 | -140.94% | -71.31% | 0/22 |
| 872 | Mean Ensemble - Signed Log Projected Linear and Missingness Ridge | Mean | 0.09341709 | 0.25312682 | -190.66% | -65.06% | 0/22 |
| 873 | Row Energy Gated - Rank Gaussian Histogram Tree or Fourier Features | Conditional selection | 0.08322470 | 0.24345878 | -153.66% | -61.62% | 0/22 |
| 875 | Missingness Median Ensemble - Histogram Tree and Projected Linear and Fourier Features | Median | 0.09353161 | 0.24998955 | -188.92% | -65.80% | 0/22 |
| 876 | Rank Gaussian Mean Ensemble - Winsorized Ridge and Symbolic Regression | Mean | 0.08001447 | 0.25253852 | -139.83% | -75.18% | 0/22 |
| 877 | Missingness Gated - Weighted KNN or Winsorized Fourier Features | Conditional selection | 0.08771279 | 0.24412731 | -171.27% | -61.06% | 0/22 |
| 878 | Row Energy Gated - Symbolic Trees Projection Ridge | Conditional selection | 0.08974351 | 0.25096541 | -177.39% | -64.52% | 0/22 |
| 879 | Median Ensemble - Rank Gaussian Projected Linear and Histogram Tree and Weighted KNN | Median | 0.08105960 | 0.23772859 | -144.14% | -58.67% | 0/22 |
| 881 | Row Energy Gated - Missingness Symbolic Regression or Ridge | Conditional selection | 0.09171049 | 0.25412319 | -198.93% | -68.73% | 0/22 |
| 883 | Row Energy Gated - KNN Trees Projection Symbolic | Conditional selection | 0.08425594 | 0.24395367 | -159.76% | -60.26% | 0/22 |
| 884 | Mean Ensemble - Signed Log Fourier Features and Missingness Ridge | Mean | 0.09372610 | 0.25040120 | -189.23% | -63.43% | 0/22 |
| 885 | Rank Gaussian Row Energy Gated - Symbolic Regression or Weighted KNN | Conditional selection | 0.08180403 | 0.25558896 | -142.93% | -70.00% | 0/22 |
| 887 | Row Energy Gated - KNN Fourier Symbolic | Conditional selection | 0.08748493 | 0.24494493 | -180.65% | -60.33% | 0/22 |
| 888 | Missingness Gated - Weighted KNN or Winsorized Ridge | Conditional selection | 0.09137066 | 0.25160890 | -184.02% | -64.49% | 0/22 |
| 889 | Mean Ensemble - Fourier Symbolic Projection | Mean | 0.09181229 | 0.24932675 | -187.46% | -63.27% | 0/22 |
| 890 | Mean Ensemble - Signed Log Projected Linear and Missingness Symbolic Regression | Mean | 0.09077582 | 0.24950433 | -182.51% | -62.24% | 0/22 |
| 891 | Median Ensemble - Rank Gaussian Fourier Features and Histogram Tree and Weighted KNN | Median | 0.08140766 | 0.23648119 | -144.66% | -57.18% | 0/22 |
| 892 | Missingness Mean Ensemble - Ridge and Symbolic Regression | Mean | 0.09595097 | 0.25386080 | -200.79% | -68.18% | 0/22 |
| 893 | Row Energy Gated - Missingness Weighted KNN or Winsorized Projected Linear | Conditional selection | 0.08382575 | 0.24290045 | -157.01% | -57.83% | 0/22 |
| 895 | Row Energy Gated - Mean Ensemble - Weighted KNN and Fourier Features or Ridge | Conditional selection | 0.08782423 | 0.24802496 | -187.00% | -65.85% | 0/22 |
| 896 | Signed Log Mean Ensemble - Missingness Weighted KNN and Histogram Tree | Mean | 0.08040318 | 0.23244064 | -142.22% | -55.72% | 0/22 |
| 897 | Row Energy Gated - Projection Ridge KNN Fourier Symbolic | Conditional selection | 0.09104166 | 0.25083773 | -179.60% | -62.61% | 0/22 |
| 898 | Signed Log Mean Ensemble - Missingness Projected Linear and Histogram Tree | Mean | 0.08241811 | 0.24380024 | -152.03% | -60.49% | 0/22 |
| 899 | Mean Ensemble - KNN Trees Projection | Mean | 0.08477025 | 0.23264667 | -156.98% | -53.49% | 0/22 |
| 900 | Missingness Gated - Weighted KNN or Winsorized Symbolic Regression | Conditional selection | 0.08718579 | 0.24563698 | -170.06% | -60.26% | 0/22 |
| 901 | Row Energy Gated - Fourier Trees Projection Ridge | Conditional selection | 0.09042070 | 0.24978848 | -180.03% | -64.06% | 0/22 |
| 902 | Median Ensemble - Rank Gaussian Ridge and Histogram Tree and Weighted KNN | Median | 0.08114191 | 0.23907438 | -144.49% | -59.69% | 0/22 |
| 903 | Mean Ensemble - Signed Log Fourier Features and Missingness Symbolic Regression | Mean | 0.09109282 | 0.24723015 | -183.29% | -60.85% | 0/22 |
| 904 | Row Energy Gated - Mean Ensemble - Weighted KNN and Fourier Features or Projected Linear | Conditional selection | 0.08617781 | 0.24364609 | -165.70% | -59.74% | 0/22 |
| 906 | Row Energy Gated - Missingness Weighted KNN or Winsorized Fourier Features | Conditional selection | 0.08334845 | 0.24265471 | -154.58% | -58.49% | 0/22 |
| 907 | Rank Gaussian Mean Ensemble - Histogram Tree and Weighted KNN | Mean | 0.07874529 | 0.23166436 | -136.49% | -55.76% | 0/22 |
| 908 | Row Energy Gated - Projection Symbolic Trees KNN Fourier | Conditional selection | 0.08622187 | 0.24936055 | -163.03% | -61.80% | 0/22 |
| 909 | Signed Log Mean Ensemble - Missingness Fourier Features and Histogram Tree | Mean | 0.08276338 | 0.24188920 | -151.15% | -59.38% | 0/22 |
| 910 | Rank Gaussian Row Energy Gated - Symbolic Regression or Projected Linear | Conditional selection | 0.07831308 | 0.24915699 | -135.45% | -72.31% | 0/22 |
| 912 | Missingness Gated - Projected Linear or Winsorized Histogram Tree | Conditional selection | 0.07474929 | 0.23199814 | -125.49% | -54.45% | 0/22 |
| 913 | Row Energy Gated - Mean Ensemble - Weighted KNN and Ridge or Fourier Features | Conditional selection | 0.08639631 | 0.24506192 | -165.04% | -61.20% | 0/22 |
| 915 | Median Ensemble - Rank Gaussian Symbolic Regression and Histogram Tree and Weighted KNN | Median | 0.08093972 | 0.23737642 | -143.39% | -58.04% | 0/22 |
| 916 | Mean Ensemble - Row Energy Gated - Fourier Features or Ridge and Projected Linear | Mean | 0.09191088 | 0.25087785 | -189.01% | -65.94% | 0/22 |
| 917 | Mean Ensemble - Signed Log Ridge and Missingness Symbolic Regression | Mean | 0.09254316 | 0.25144703 | -196.55% | -63.63% | 0/22 |
| 918 | Row Energy Gated - Rank Gaussian Weighted KNN or Histogram Tree | Conditional selection | 0.07627719 | 0.24253046 | -131.95% | -61.30% | 0/22 |
| 919 | Signed Log Mean Ensemble - Missingness Ridge and Histogram Tree | Mean | 0.08382621 | 0.24523498 | -160.95% | -61.55% | 0/22 |
| 920 | Rank Gaussian Row Energy Gated - Symbolic Regression or Fourier Features | Conditional selection | 0.07873034 | 0.24882981 | -136.53% | -71.96% | 0/22 |
| 922 | Row Energy Gated - Rank Gaussian Histogram Tree or Ridge | Conditional selection | 0.08529288 | 0.24813905 | -177.51% | -66.88% | 0/22 |
| 924 | Row Energy Gated - Mean Ensemble - Weighted KNN and Ridge or Projected Linear | Conditional selection | 0.08681807 | 0.24536332 | -167.60% | -60.35% | 0/22 |
| 925 | Signed Log Mean Ensemble - Missingness Symbolic Regression and Histogram Tree | Mean | 0.08173304 | 0.24370684 | -152.94% | -61.73% | 0/22 |
| 926 | Row Energy Gated - Rank Gaussian Weighted KNN or Projected Linear | Conditional selection | 0.08231522 | 0.24073521 | -152.83% | -58.34% | 0/22 |
| 927 | Missingness Gated - Projected Linear or Winsorized Weighted KNN | Conditional selection | 0.08009257 | 0.22373983 | -146.42% | -48.82% | 0/22 |
| 928 | Row Energy Gated - Rank Gaussian Histogram Tree or Symbolic Regression | Conditional selection | 0.08495357 | 0.24505902 | -171.17% | -61.35% | 0/22 |
| 929 | Median Ensemble - Rank Gaussian Weighted KNN and Histogram Tree and Projected Linear | Median | 0.08063861 | 0.23841247 | -142.74% | -58.27% | 0/22 |
| 931 | Row Energy Gated - KNN Trees Fourier Ridge | Conditional selection | 0.08330560 | 0.24484848 | -156.51% | -62.41% | 0/22 |
| 932 | Signed Log Missingness Gated - Histogram Tree or Weighted KNN | Conditional selection | 0.07773483 | 0.22360842 | -136.83% | -48.67% | 0/22 |
| 933 | Mean Ensemble - Row Energy Gated - Ridge or Fourier Features and Projected Linear | Mean | 0.09194827 | 0.25047201 | -183.91% | -64.11% | 0/22 |
| 935 | Mean Ensemble - Row Energy Gated - Fourier Features or Weighted KNN and Projected Linear | Mean | 0.09065194 | 0.24752541 | -177.66% | -60.49% | 0/22 |
| 937 | Rank Gaussian Row Energy Gated - Symbolic Regression or Ridge | Conditional selection | 0.07859697 | 0.25319605 | -136.69% | -79.05% | 0/22 |
| 938 | Missingness Gated - Projected Linear or Winsorized Fourier Features | Conditional selection | 0.08791319 | 0.24307669 | -173.34% | -59.79% | 0/22 |
| 939 | Row Energy Gated - Mean Ensemble - Weighted KNN and Ridge or Histogram Tree | Conditional selection | 0.08078004 | 0.24715856 | -146.71% | -63.31% | 0/22 |
| 940 | Median Ensemble - Rank Gaussian Fourier Features and Histogram Tree and Projected Linear | Median | 0.08246860 | 0.24571053 | -148.51% | -61.84% | 0/22 |
| 941 | Row Energy Gated - Missingness Weighted KNN or Winsorized Ridge | Conditional selection | 0.08526616 | 0.24676074 | -175.48% | -61.61% | 0/22 |
| 944 | Mean Ensemble - KNN Trees Fourier | Mean | 0.08467899 | 0.23239870 | -156.19% | -53.50% | 0/22 |
| 945 | Signed Log Missingness Gated - Histogram Tree or Projected Linear | Conditional selection | 0.08455329 | 0.24604769 | -159.63% | -59.58% | 0/22 |
| 946 | Row Energy Gated - Mean Ensemble - Weighted KNN and Ridge or Symbolic Regression | Conditional selection | 0.08812518 | 0.24666215 | -182.56% | -60.93% | 0/22 |
| 947 | Signed Log Mean Ensemble - Missingness Projected Linear and Weighted KNN | Mean | 0.08494598 | 0.23549631 | -158.71% | -54.47% | 0/22 |
| 948 | Row Energy Gated - Symbolic Trees Fourier Ridge | Conditional selection | 0.08906307 | 0.25078032 | -174.70% | -65.09% | 0/22 |
| 949 | Median Ensemble - Rank Gaussian Ridge and Histogram Tree and Projected Linear | Median | 0.08237200 | 0.25077503 | -148.64% | -65.70% | 0/22 |
| 950 | Row Energy Gated - Missingness Weighted KNN or Winsorized Symbolic Regression | Conditional selection | 0.08490881 | 0.24369756 | -171.99% | -58.89% | 0/22 |
| 951 | Missingness Gated - Projected Linear or Winsorized Ridge | Conditional selection | 0.09157106 | 0.25055828 | -186.09% | -63.22% | 0/22 |
| 952 | Row Energy Gated - Mean Ensemble - Weighted KNN and Symbolic Regression or Histogram Tree | Conditional selection | 0.07987964 | 0.24624720 | -143.73% | -62.95% | 0/22 |
| 963 | Row Energy Gated - Rank Gaussian Weighted KNN or Fourier Features | Conditional selection | 0.08189346 | 0.24043381 | -150.28% | -59.19% | 0/22 |
| 964 | Rank Gaussian Mean Ensemble - Weighted KNN and Projected Linear | Mean | 0.07847035 | 0.23580375 | -133.69% | -59.44% | 0/22 |
| 965 | Row Energy Gated - Projection Symbolic Trees KNN Ridge | Conditional selection | 0.08611810 | 0.25060887 | -163.87% | -63.03% | 0/22 |
| 967 | Signed Log Missingness Gated - Histogram Tree or Fourier Features | Conditional selection | 0.08548479 | 0.24114399 | -163.36% | -58.77% | 0/22 |
| 968 | Mean Ensemble - Row Energy Gated - Ridge or Weighted KNN and Projected Linear | Mean | 0.09154533 | 0.24954634 | -180.40% | -61.29% | 0/22 |
| 969 | Signed Log Mean Ensemble - Missingness Fourier Features and Weighted KNN | Mean | 0.08520449 | 0.23347905 | -157.34% | -53.13% | 0/22 |
| 970 | Median Ensemble - Symbolic Trees Projection | Median | 0.08169149 | 0.24621204 | -145.84% | -62.74% | 0/22 |
| 971 | Row Energy Gated - Missingness Fourier Features or Winsorized Weighted KNN | Conditional selection | 0.09006724 | 0.24908337 | -173.17% | -60.60% | 0/22 |
| 972 | Missingness Gated - Projected Linear or Winsorized Symbolic Regression | Conditional selection | 0.08738619 | 0.24458636 | -172.13% | -58.98% | 0/22 |
| 973 | Row Energy Gated - Rank Gaussian Weighted KNN or Ridge | Conditional selection | 0.08396164 | 0.24511408 | -174.14% | -64.45% | 0/22 |
| 974 | Rank Gaussian Mean Ensemble - Weighted KNN and Fourier Features | Mean | 0.07871907 | 0.23412450 | -134.35% | -58.44% | 0/22 |
| 975 | Signed Log Missingness Gated - Histogram Tree or Ridge | Conditional selection | 0.08768885 | 0.24935391 | -171.33% | -61.85% | 0/22 |
| 976 | Row Energy Gated - Ridge Trees Projection Symbolic | Conditional selection | 0.09264775 | 0.25257401 | -186.71% | -63.98% | 0/22 |
| 978 | Signed Log Mean Ensemble - Missingness Ridge and Weighted KNN | Mean | 0.08614770 | 0.23672751 | -165.46% | -55.34% | 0/22 |
| 979 | Row Energy Gated - Fourier Trees Projection Symbolic | Conditional selection | 0.09069059 | 0.24870858 | -180.59% | -62.48% | 0/22 |
| 980 | Signed Log Missingness Gated - Histogram Tree or Symbolic Regression | Conditional selection | 0.08406279 | 0.24449048 | -158.68% | -60.86% | 0/22 |
| 981 | Rank Gaussian Mean Ensemble - Weighted KNN and Ridge | Mean | 0.07876721 | 0.23784380 | -134.80% | -62.06% | 0/22 |
| 982 | Row Energy Gated - Missingness Projected Linear or Winsorized Fourier Features | Conditional selection | 0.08944156 | 0.25032050 | -173.19% | -61.75% | 0/22 |
| 983 | Median Ensemble - Rank Gaussian Weighted KNN and Histogram Tree and Fourier Features | Median | 0.08078840 | 0.23795961 | -142.98% | -58.56% | 0/22 |
| 984 | Row Energy Gated - Missingness Projected Linear or Winsorized Ridge | Conditional selection | 0.09135927 | 0.25442652 | -194.09% | -64.88% | 0/22 |
| 985 | Mean Ensemble - Signed Log Weighted KNN and Rank Gaussian Projected Linear | Mean | 0.08055286 | 0.23640520 | -141.08% | -58.97% | 0/22 |
| 986 | Row Energy Gated - Ridge Trees Fourier Symbolic | Conditional selection | 0.09202101 | 0.25234341 | -184.36% | -63.99% | 0/22 |
| 988 | Mean Ensemble - Symbolic Trees Projection | Mean | 0.08672222 | 0.24977805 | -165.76% | -63.92% | 0/22 |
| 990 | Missingness Gated - Fourier Features or Winsorized Weighted KNN | Conditional selection | 0.07976858 | 0.22356375 | -144.47% | -47.79% | 0/22 |
| 991 | Mean Ensemble - Row Energy Gated - Ridge or Histogram Tree and Projected Linear | Mean | 0.08801240 | 0.25106777 | -170.00% | -64.39% | 0/22 |
| 992 | Signed Log Mean Ensemble - Missingness Symbolic Regression and Weighted KNN | Mean | 0.08429260 | 0.23518928 | -158.35% | -55.22% | 0/22 |
| 993 | Median Ensemble - Rank Gaussian Projected Linear and Histogram Tree and Fourier Features | Median | 0.08186427 | 0.24718400 | -146.52% | -63.86% | 0/22 |
| 994 | Row Energy Gated - Mean Ensemble - Weighted KNN and Symbolic Regression or Ridge | Conditional selection | 0.08756409 | 0.24883083 | -185.92% | -66.11% | 0/22 |
| 995 | Rank Gaussian Mean Ensemble - Weighted KNN and Symbolic Regression | Mean | 0.07887380 | 0.23423584 | -134.77% | -59.05% | 0/22 |
| 996 | Row Energy Gated - Projection Trees Fourier Ridge | Conditional selection | 0.08939872 | 0.25251427 | -175.12% | -65.67% | 0/22 |
| 997 | Signed Log Missingness Gated - Weighted KNN or Histogram Tree | Conditional selection | 0.07446315 | 0.23285075 | -123.11% | -55.61% | 0/22 |
| 998 | Mean Ensemble - Row Energy Gated - Ridge or Symbolic Regression and Projected Linear | Mean | 0.09270568 | 0.25134767 | -190.19% | -64.06% | 0/22 |
| 1000 | Row Energy Gated - Rank Gaussian Projected Linear or Histogram Tree | Conditional selection | 0.07999238 | 0.25064767 | -148.43% | -65.33% | 0/22 |
| 1001 | Mean Ensemble - Signed Log Weighted KNN and Rank Gaussian Fourier Features | Mean | 0.08081214 | 0.23465691 | -141.78% | -58.10% | 0/22 |
| 1002 | Row Energy Gated - Missingness Projected Linear or Winsorized Symbolic Regression | Conditional selection | 0.09100193 | 0.25136335 | -190.60% | -62.15% | 0/22 |
| 1003 | Missingness Gated - Fourier Features or Winsorized Projected Linear | Conditional selection | 0.08721847 | 0.24696689 | -169.17% | -59.30% | 0/22 |
| 1004 | Row Energy Gated - Rank Gaussian Weighted KNN or Symbolic Regression | Conditional selection | 0.08362233 | 0.24203405 | -167.79% | -58.93% | 0/22 |
| 1006 | Median Ensemble - Rank Gaussian Ridge and Histogram Tree and Fourier Features | Median | 0.08243027 | 0.24970075 | -148.64% | -65.46% | 0/22 |
| 1007 | Row Energy Gated - Missingness Projected Linear or Winsorized Weighted KNN | Conditional selection | 0.08972570 | 0.25199425 | -170.95% | -61.64% | 0/22 |
| 1008 | Rank Gaussian Mean Ensemble - Projected Linear and Fourier Features | Mean | 0.07989929 | 0.24979468 | -139.41% | -71.91% | 0/22 |
| 1009 | Row Energy Gated - KNN Trees Ridge Symbolic | Conditional selection | 0.08519990 | 0.24581027 | -172.96% | -61.55% | 0/22 |
| 1011 | Row Energy Gated - Mean Ensemble - Projected Linear and Fourier Features or Histogram Tree | Conditional selection | 0.08436832 | 0.25135022 | -157.75% | -65.40% | 0/22 |
| 1012 | Signed Log Missingness Gated - Weighted KNN or Projected Linear | Conditional selection | 0.08430202 | 0.24493234 | -158.90% | -57.51% | 0/22 |
| 1013 | Row Energy Gated - Fourier Trees Ridge Symbolic | Conditional selection | 0.09163455 | 0.25056517 | -193.79% | -63.77% | 0/22 |
| 1014 | Mean Ensemble - Signed Log Weighted KNN and Rank Gaussian Ridge | Mean | 0.08082822 | 0.23833941 | -142.09% | -61.42% | 0/22 |
| 1015 | Row Energy Gated - Projection Trees Fourier Symbolic | Conditional selection | 0.08972233 | 0.25138886 | -176.02% | -63.52% | 0/22 |
| 1018 | Missingness Gated - Fourier Features or Winsorized Ridge | Conditional selection | 0.09124707 | 0.25038220 | -184.14% | -62.19% | 0/22 |
| 1019 | Row Energy Gated - KNN Symbolic Projection | Conditional selection | 0.08591766 | 0.24445196 | -164.62% | -60.00% | 0/22 |
| 1020 | Rank Gaussian Mean Ensemble - Projected Linear and Ridge | Mean | 0.07994024 | 0.25491467 | -140.09% | -76.80% | 0/22 |
| 1021 | Row Energy Gated - KNN Trees Fourier Symbolic | Conditional selection | 0.08362921 | 0.24372308 | -157.41% | -60.26% | 0/22 |
| 1022 | Signed Log Missingness Gated - Weighted KNN or Fourier Features | Conditional selection | 0.08523352 | 0.24002863 | -162.63% | -56.70% | 0/22 |
| 1023 | Mean Ensemble - Row Energy Gated - Symbolic Regression or Ridge and Projected Linear | Mean | 0.09151410 | 0.25160905 | -187.49% | -66.26% | 0/22 |
| 1025 | Mean Ensemble - Signed Log Weighted KNN and Rank Gaussian Symbolic Regression | Mean | 0.08086564 | 0.23473815 | -141.82% | -58.58% | 0/22 |
| 1026 | Row Energy Gated - Missingness Fourier Features or Winsorized Projected Linear | Conditional selection | 0.09026040 | 0.24765535 | -177.84% | -60.05% | 0/22 |
| 1027 | Median Ensemble - Rank Gaussian Weighted KNN and Histogram Tree and Ridge | Median | 0.08070084 | 0.23940227 | -142.96% | -59.50% | 0/22 |
| 1028 | Signed Log Mean Ensemble - Missingness Fourier Features and Projected Linear | Mean | 0.08986545 | 0.24732791 | -177.59% | -59.68% | 0/22 |
| 1029 | Mean Ensemble - Symbolic Fourier Projection | Mean | 0.09065810 | 0.24918228 | -179.66% | -63.64% | 0/22 |
| 1030 | Missingness Gated - Fourier Features or Winsorized Symbolic Regression | Conditional selection | 0.08706220 | 0.24441028 | -170.18% | -57.95% | 0/22 |
| 1031 | Row Energy Gated - Rank Gaussian Projected Linear or Weighted KNN | Conditional selection | 0.08716089 | 0.24922109 | -168.07% | -60.48% | 0/22 |
| 1032 | Rank Gaussian Mean Ensemble - Projected Linear and Symbolic Regression | Mean | 0.07980172 | 0.25033649 | -139.15% | -72.84% | 0/22 |
| 1033 | Row Energy Gated - Missingness Fourier Features or Winsorized Ridge | Conditional selection | 0.09170081 | 0.25151564 | -196.32% | -63.84% | 0/22 |
| 1034 | Signed Log Missingness Gated - Weighted KNN or Ridge | Conditional selection | 0.08743758 | 0.24823856 | -170.60% | -59.78% | 0/22 |
| 1035 | Row Energy Gated - Rank Gaussian Projected Linear or Fourier Features | Conditional selection | 0.08560865 | 0.24855102 | -166.76% | -63.22% | 0/22 |
| 1037 | Mean Ensemble - Signed Log Projected Linear and Rank Gaussian Fourier Features | Mean | 0.08414479 | 0.24802955 | -157.05% | -64.91% | 0/22 |
| 1038 | Row Energy Gated - Missingness Ridge or Winsorized Weighted KNN | Conditional selection | 0.09202439 | 0.25294880 | -179.29% | -62.10% | 0/22 |
| 1039 | Signed Log Mean Ensemble - Missingness Ridge and Projected Linear | Mean | 0.09123611 | 0.25138912 | -184.47% | -62.65% | 0/22 |
| 1040 | Row Energy Gated - Rank Gaussian Fourier Features or Histogram Tree | Conditional selection | 0.07960008 | 0.24927216 | -141.72% | -65.18% | 0/22 |
| 1041 | Median Ensemble - Rank Gaussian Projected Linear and Histogram Tree and Ridge | Median | 0.08175460 | 0.24906846 | -146.40% | -65.44% | 0/22 |
| 1042 | Row Energy Gated - KNN Symbolic Fourier | Conditional selection | 0.08549591 | 0.24415056 | -162.06% | -60.84% | 0/22 |
| 1043 | Mean Ensemble - Rank Gaussian Projected Linear and Weighted KNN | Mean | 0.08293240 | 0.23708417 | -149.18% | -58.48% | 0/22 |
| 1044 | Row Energy Gated - Missingness Fourier Features or Winsorized Symbolic Regression | Conditional selection | 0.09134346 | 0.24845247 | -192.83% | -61.11% | 0/22 |
| 1045 | Rank Gaussian Mean Ensemble - Fourier Features and Ridge | Mean | 0.08031411 | 0.25215605 | -140.97% | -74.57% | 0/22 |
| 1046 | Mean Ensemble - Missingness Weighted KNN and Row Energy Gated - Histogram Tree or Ridge | Mean | 0.08536861 | 0.23446619 | -164.38% | -55.38% | 0/22 |
| 1048 | Mean Ensemble - Row Energy Gated - Histogram Tree or Weighted KNN and Fourier Features | Mean | 0.08665636 | 0.24379439 | -163.72% | -59.61% | 0/22 |
| 1049 | Mean Ensemble - Signed Log Projected Linear and Rank Gaussian Ridge | Mean | 0.08417964 | 0.25293330 | -157.19% | -69.06% | 0/22 |
| 1050 | Row Energy Gated - Projection Symbolic Trees Fourier Ridge | Conditional selection | 0.08914868 | 0.25133538 | -174.64% | -65.19% | 0/22 |
| 1051 | Signed Log Missingness Gated - Weighted KNN or Symbolic Regression | Conditional selection | 0.08381152 | 0.24337512 | -157.95% | -58.79% | 0/22 |
| 1052 | Mean Ensemble - Row Energy Gated - Histogram Tree or Projected Linear and Fourier Features | Mean | 0.08718007 | 0.24469234 | -168.14% | -61.96% | 0/22 |
| 1053 | Missingness Gated - Trees KNN Projection Fourier Ridge | Conditional selection | 0.09089553 | 0.24842908 | -182.14% | -63.99% | 0/22 |
| 1054 | Mean Ensemble - KNN Trees Symbolic | Mean | 0.08532970 | 0.23322872 | -163.04% | -53.61% | 0/22 |
| 1055 | Median Ensemble - Rank Gaussian Fourier Features and Histogram Tree and Ridge | Median | 0.08255704 | 0.24620779 | -148.86% | -62.92% | 0/22 |
| 1056 | Signed Log Mean Ensemble - Missingness Symbolic Regression and Projected Linear | Mean | 0.08828384 | 0.24925036 | -173.23% | -62.17% | 0/22 |
| 1057 | Mean Ensemble - KNN Projection Symbolic | Mean | 0.08845007 | 0.23613810 | -173.34% | -54.44% | 0/22 |
| 1058 | Mean Ensemble - Rank Gaussian Fourier Features and Weighted KNN | Mean | 0.08321673 | 0.23548219 | -149.97% | -57.65% | 0/22 |
| 1059 | Row Energy Gated - Projection Trees Ridge Symbolic | Conditional selection | 0.09129302 | 0.25347606 | -191.56% | -64.81% | 0/22 |
| 1060 | Row Energy Gated - Projection Symbolic KNN Fourier Ridge | Conditional selection | 0.08961974 | 0.25038649 | -175.04% | -63.85% | 0/22 |
| 1061 | Missingness Gated - Ridge or Winsorized Weighted KNN | Conditional selection | 0.08009189 | 0.22406771 | -146.67% | -49.84% | 0/22 |
| 1062 | Rank Gaussian Mean Ensemble - Fourier Features and Symbolic Regression | Mean | 0.08018961 | 0.24816306 | -140.20% | -72.14% | 0/22 |
| 1063 | Row Energy Gated - Missingness Ridge or Winsorized Projected Linear | Conditional selection | 0.09221755 | 0.25152078 | -183.96% | -61.56% | 0/22 |
| 1065 | Mean Ensemble - Signed Log Projected Linear and Rank Gaussian Symbolic Regression | Mean | 0.08393739 | 0.24844895 | -155.95% | -65.75% | 0/22 |
| 1066 | Row Energy Gated - Missingness Ridge or Winsorized Fourier Features | Conditional selection | 0.09174025 | 0.25127504 | -181.54% | -62.21% | 0/22 |
| 1067 | Signed Log Missingness Gated - Projected Linear or Histogram Tree | Conditional selection | 0.07441131 | 0.23195400 | -123.23% | -53.89% | 0/22 |
| 1068 | Row Energy Gated - Rank Gaussian Fourier Features or Weighted KNN | Conditional selection | 0.08676859 | 0.24784558 | -161.37% | -60.33% | 0/22 |
| 1069 | Missingness Gated - Trees KNN Projection Fourier Symbolic | Conditional selection | 0.08975363 | 0.24546696 | -178.46% | -61.43% | 0/22 |
| 1070 | Mean Ensemble - KNN Projection Trees | Mean | 0.08473498 | 0.23624648 | -156.36% | -55.65% | 0/22 |
| 1071 | Median Ensemble - Rank Gaussian Symbolic Regression and Histogram Tree and Ridge | Median | 0.08175208 | 0.24722760 | -146.19% | -64.22% | 0/22 |
| 1072 | Mean Ensemble - KNN Projection Fourier | Mean | 0.08779936 | 0.23530808 | -166.49% | -54.33% | 0/22 |
| 1074 | Row Energy Gated - Rank Gaussian Projected Linear or Ridge | Conditional selection | 0.08767683 | 0.25323130 | -190.61% | -68.49% | 0/22 |
| 1075 | Missingness Gated - Ridge or Winsorized Projected Linear | Conditional selection | 0.08754179 | 0.24747085 | -171.38% | -61.35% | 0/22 |
| 1076 | Mean Ensemble - Trees Symbolic Fourier | Mean | 0.08777266 | 0.24552133 | -173.34% | -62.40% | 0/22 |
| 1077 | Mean Ensemble - Rank Gaussian Ridge and Weighted KNN | Mean | 0.08319592 | 0.23918860 | -150.13% | -61.05% | 0/22 |
| 1078 | Row Energy Gated - Fourier Ridge Trees KNN Projection | Conditional selection | 0.08746863 | 0.24871699 | -167.88% | -61.03% | 0/22 |
| 1079 | Rank Gaussian Median Ensemble - Histogram Tree and Weighted KNN and Projected Linear | Median | 0.07840824 | 0.23694743 | -135.52% | -57.87% | 0/22 |
| 1080 | Row Energy Gated - Missingness Ridge or Winsorized Symbolic Regression | Conditional selection | 0.09330061 | 0.25231790 | -198.95% | -62.62% | 0/22 |
| 1081 | Signed Log Missingness Gated - Projected Linear or Weighted KNN | Conditional selection | 0.07743172 | 0.22159632 | -136.21% | -44.88% | 0/22 |
| 1082 | Rank Gaussian Mean Ensemble - Ridge and Symbolic Regression | Mean | 0.08021665 | 0.25308794 | -140.75% | -75.73% | 0/22 |
| 1083 | Row Energy Gated - Trees KNN Projection Fourier | Conditional selection | 0.08331906 | 0.24262503 | -154.56% | -60.15% | 0/22 |
| 1084 | Mean Ensemble - Signed Log Fourier Features and Rank Gaussian Ridge | Mean | 0.08443311 | 0.25045469 | -155.71% | -67.32% | 0/22 |
| 1085 | Row Energy Gated - Fourier Ridge Trees KNN Symbolic | Conditional selection | 0.08757548 | 0.24968028 | -169.26% | -62.20% | 0/22 |
| 1086 | Median Ensemble - Rank Gaussian Weighted KNN and Histogram Tree and Symbolic Regression | Median | 0.08052675 | 0.23758468 | -144.94% | -58.39% | 0/22 |
| 1087 | Missingness Gated - Ridge or Winsorized Fourier Features | Conditional selection | 0.08791251 | 0.24340457 | -173.60% | -60.81% | 0/22 |
| 1088 | Row Energy Gated - Mean Ensemble - Projected Linear and Fourier Features or Ridge | Conditional selection | 0.09205277 | 0.25393385 | -199.94% | -68.56% | 0/22 |
| 1090 | Row Energy Gated - Rank Gaussian Projected Linear or Symbolic Regression | Conditional selection | 0.08733752 | 0.25015126 | -184.27% | -62.96% | 0/22 |
| 1091 | Missingness Gated - Trees KNN Projection Ridge Symbolic | Conditional selection | 0.09093708 | 0.24918139 | -182.43% | -64.15% | 0/22 |
| 1092 | Mean Ensemble - Rank Gaussian Symbolic Regression and Weighted KNN | Mean | 0.08327192 | 0.23567405 | -149.97% | -58.17% | 0/22 |
| 1093 | Mean Ensemble - Missingness Weighted KNN and Row Energy Gated - Projected Linear or Ridge | Mean | 0.08848898 | 0.23737556 | -174.68% | -56.20% | 0/22 |
| 1094 | Rank Gaussian Median Ensemble - Histogram Tree and Weighted KNN and Fourier Features | Median | 0.07846529 | 0.23609465 | -135.37% | -56.78% | 0/22 |
| 1095 | Row Energy Gated - Mean Ensemble - Projected Linear and Ridge or Symbolic Regression | Conditional selection | 0.09274379 | 0.25296792 | -196.77% | -63.88% | 0/22 |
| 1096 | Signed Log Missingness Gated - Projected Linear or Fourier Features | Conditional selection | 0.08518167 | 0.23913189 | -162.75% | -54.98% | 0/22 |
| 1097 | Mean Ensemble - Signed Log Fourier Features and Rank Gaussian Symbolic Regression | Mean | 0.08423024 | 0.24648809 | -154.64% | -64.23% | 0/22 |
| 1098 | Row Energy Gated - Trees KNN Projection Ridge | Conditional selection | 0.08384191 | 0.24407766 | -156.80% | -61.11% | 0/22 |
| 1099 | Median Ensemble - Projection Trees Symbolic | Median | 0.08161991 | 0.24650823 | -148.69% | -63.35% | 0/22 |
| 1101 | Missingness Gated - Trees KNN Fourier Ridge Symbolic | Conditional selection | 0.09105077 | 0.24645536 | -183.28% | -62.50% | 0/22 |
| 1103 | Row Energy Gated - Fourier Ridge Trees Projection Symbolic | Conditional selection | 0.09142623 | 0.25018973 | -182.84% | -62.99% | 0/22 |
| 1104 | Missingness Gated - Ridge or Winsorized Symbolic Regression | Conditional selection | 0.08738552 | 0.24491424 | -172.38% | -60.01% | 0/22 |
| 1105 | Row Energy Gated - Mean Ensemble - Projected Linear and Fourier Features or Weighted KNN | Conditional selection | 0.09153683 | 0.24992364 | -177.39% | -60.55% | 0/22 |
| 1106 | Rank Gaussian Median Ensemble - Histogram Tree and Weighted KNN and Ridge | Median | 0.07852916 | 0.23835974 | -135.99% | -58.83% | 0/22 |
| 1107 | Row Energy Gated - Projection Fourier Symbolic | Conditional selection | 0.09171346 | 0.25085381 | -193.59% | -63.03% | 0/22 |
| 1108 | Mean Ensemble - Signed Log Ridge and Rank Gaussian Symbolic Regression | Mean | 0.08529375 | 0.25035270 | -162.99% | -67.24% | 0/22 |
| 1109 | Signed Log Missingness Gated - Projected Linear or Ridge | Conditional selection | 0.08738573 | 0.24734181 | -170.72% | -58.06% | 0/22 |
| 1110 | Mean Ensemble - Row Energy Gated - Weighted KNN or Histogram Tree and Fourier Features | Mean | 0.08313161 | 0.24415735 | -154.09% | -61.84% | 0/22 |
| 1111 | Median Ensemble - Fourier Trees Symbolic | Median | 0.08243307 | 0.24466653 | -151.46% | -61.46% | 0/22 |
| 1113 | Signed Log Mean Ensemble - Missingness Ridge and Fourier Features | Mean | 0.09151811 | 0.24879438 | -185.00% | -60.75% | 0/22 |
| 1114 | Row Energy Gated - Trees KNN Projection Symbolic | Conditional selection | 0.08395758 | 0.24317512 | -156.84% | -59.66% | 0/22 |
| 1115 | Missingness Gated - Trees Projection KNN Fourier Ridge | Conditional selection | 0.08927827 | 0.24092014 | -177.54% | -59.29% | 0/22 |
| 1116 | Mean Ensemble - Rank Gaussian Weighted KNN and Projected Linear | Mean | 0.08402814 | 0.23607855 | -153.48% | -56.18% | 0/22 |
| 1117 | Row Energy Gated - Fourier Ridge KNN Projection Symbolic | Conditional selection | 0.09154671 | 0.24931218 | -182.11% | -61.40% | 0/22 |
| 1118 | Rank Gaussian Median Ensemble - Histogram Tree and Weighted KNN and Symbolic Regression | Median | 0.07868182 | 0.23643640 | -136.25% | -57.18% | 0/22 |
| 1119 | Row Energy Gated - Mean Ensemble - Projected Linear and Ridge or Fourier Features | Conditional selection | 0.09101493 | 0.25136768 | -179.26% | -64.14% | 0/22 |
| 1120 | Mean Ensemble - Signed Log Histogram Tree and Winsorized Weighted KNN | Mean | 0.08096389 | 0.23219580 | -144.72% | -55.21% | 0/22 |
| 1121 | Row Energy Gated - Rank Gaussian Fourier Features or Projected Linear | Conditional selection | 0.08563811 | 0.24747691 | -162.61% | -62.22% | 0/22 |
| 1122 | Signed Log Missingness Gated - Projected Linear or Symbolic Regression | Conditional selection | 0.08375967 | 0.24247838 | -158.06% | -57.07% | 0/22 |
| 1123 | Mean Ensemble - Row Energy Gated - Histogram Tree or Ridge and Fourier Features | Mean | 0.08784222 | 0.24700013 | -174.71% | -65.01% | 0/22 |
| 1124 | Signed Log Mean Ensemble - Missingness Symbolic Regression and Fourier Features | Mean | 0.08855420 | 0.24721269 | -173.91% | -60.77% | 0/22 |
| 1125 | Row Energy Gated - Rank Gaussian Ridge or Histogram Tree | Conditional selection | 0.08017276 | 0.25307143 | -148.94% | -66.71% | 0/22 |
| 1126 | Missingness Gated - Trees Projection KNN Fourier Symbolic | Conditional selection | 0.08793786 | 0.23973552 | -173.27% | -57.74% | 0/22 |
| 1128 | Median Ensemble - Rank Gaussian Ridge and Histogram Tree and Symbolic Regression | Median | 0.08221751 | 0.24922581 | -150.95% | -64.94% | 0/22 |
| 1130 | Mean Ensemble - Rank Gaussian Fourier Features and Projected Linear | Mean | 0.08563676 | 0.24937901 | -160.22% | -66.28% | 0/22 |
| 1131 | Missingness Gated - Symbolic Regression or Winsorized Weighted KNN | Conditional selection | 0.08006924 | 0.22404330 | -145.11% | -48.95% | 0/22 |
| 1132 | Row Energy Gated - Missingness Symbolic Regression or Winsorized Weighted KNN | Conditional selection | 0.08939005 | 0.25026030 | -170.53% | -61.06% | 0/22 |
| 1134 | Row Energy Gated - Symbolic KNN Projection Fourier | Conditional selection | 0.08949538 | 0.24845786 | -174.95% | -61.84% | 0/22 |
| 1135 | Row Energy Gated - Fourier Symbolic Trees KNN Projection | Conditional selection | 0.08622021 | 0.24743445 | -163.75% | -60.52% | 0/22 |
| 1136 | Mean Ensemble - Symbolic KNN Projection | Mean | 0.09025515 | 0.24825661 | -176.15% | -60.81% | 0/22 |
| 1137 | Row Energy Gated - Fourier Symbolic Trees KNN Ridge | Conditional selection | 0.08619688 | 0.24907549 | -164.69% | -62.47% | 0/22 |
| 1138 | Row Energy Gated - Fourier Symbolic Trees Projection Ridge | Conditional selection | 0.08990790 | 0.24998709 | -178.15% | -64.05% | 0/22 |
| 1141 | Rank Gaussian Median Ensemble - Histogram Tree and Projected Linear and Fourier Features | Median | 0.07943895 | 0.24702931 | -138.25% | -68.13% | 0/22 |
| 1144 | Signed Log Missingness Gated - Fourier Features or Histogram Tree | Conditional selection | 0.07437105 | 0.23185006 | -122.53% | -53.52% | 0/22 |
| 1145 | Mean Ensemble - Rank Gaussian Ridge and Projected Linear | Mean | 0.08564957 | 0.25451781 | -160.67% | -70.78% | 0/22 |
| 1146 | Row Energy Gated - Missingness Symbolic Regression or Winsorized Fourier Features | Conditional selection | 0.08910592 | 0.24858654 | -172.78% | -61.17% | 0/22 |
| 1147 | Median Ensemble - Rank Gaussian Histogram Tree and Weighted KNN and Projected Linear | Median | 0.08566747 | 0.23919935 | -160.75% | -58.32% | 0/22 |
| 1148 | Row Energy Gated - Missingness Symbolic Regression or Winsorized Ridge | Conditional selection | 0.09102363 | 0.25269257 | -193.68% | -64.30% | 0/22 |
| 1152 | Missingness Gated - Trees Projection KNN Ridge Symbolic | Conditional selection | 0.09003207 | 0.24402701 | -180.37% | -60.30% | 0/22 |
| 1153 | Mean Ensemble - Signed Log Histogram Tree and Winsorized Projected Linear | Mean | 0.08369509 | 0.24532426 | -155.44% | -61.94% | 0/22 |
| 1154 | Row Energy Gated - Rank Gaussian Fourier Features or Ridge | Conditional selection | 0.08728453 | 0.25185579 | -183.91% | -68.33% | 0/22 |
| 1156 | Rank Gaussian Median Ensemble - Histogram Tree and Projected Linear and Ridge | Median | 0.07938773 | 0.25222702 | -138.06% | -73.43% | 0/22 |
| 1157 | Signed Log Missingness Gated - Fourier Features or Weighted KNN | Conditional selection | 0.07739145 | 0.22149238 | -135.52% | -44.51% | 0/22 |
| 1160 | Row Energy Gated - Ridge KNN Projection Fourier | Conditional selection | 0.09212971 | 0.25114636 | -183.71% | -62.88% | 0/22 |
| 1161 | Missingness Gated - Symbolic Regression or Winsorized Projected Linear | Conditional selection | 0.08751913 | 0.24744643 | -169.81% | -60.46% | 0/22 |
| 1162 | Mean Ensemble - Row Energy Gated - Weighted KNN or Ridge and Fourier Features | Mean | 0.08788111 | 0.24573177 | -175.55% | -63.91% | 0/22 |
| 1165 | Mean Ensemble - Signed Log Histogram Tree and Winsorized Fourier Features | Mean | 0.08386212 | 0.24358553 | -154.34% | -61.43% | 0/22 |
| 1166 | Row Energy Gated - Symbolic KNN Projection Ridge | Conditional selection | 0.09001823 | 0.24991049 | -177.19% | -62.80% | 0/22 |
| 1167 | Missingness Gated - Trees Projection Fourier Ridge Symbolic | Conditional selection | 0.09113887 | 0.24585295 | -183.80% | -61.64% | 0/22 |
| 1168 | Row Energy Gated - Fourier Symbolic KNN Projection Ridge | Conditional selection | 0.09018262 | 0.24893218 | -177.94% | -62.33% | 0/22 |
| 1169 | Median Ensemble - Rank Gaussian Fourier Features and Weighted KNN and Projected Linear | Median | 0.08549098 | 0.24326000 | -158.85% | -58.64% | 0/22 |
| 1170 | Mean Ensemble - Signed Log Histogram Tree and Winsorized Ridge | Mean | 0.08525397 | 0.24684007 | -165.81% | -63.27% | 0/22 |
| 1171 | Missingness Gated - Symbolic Regression or Winsorized Fourier Features | Conditional selection | 0.08788985 | 0.24338016 | -172.03% | -59.92% | 0/22 |
| 1172 | Row Energy Gated - Mean Ensemble - Projected Linear and Ridge or Histogram Tree | Conditional selection | 0.08539866 | 0.25346433 | -160.93% | -66.25% | 0/22 |
| 1173 | Rank Gaussian Median Ensemble - Trees Projection Symbolic | Median | 0.07934885 | 0.24737149 | -137.68% | -69.07% | 0/22 |
| 1176 | Signed Log Missingness Gated - Fourier Features or Projected Linear | Conditional selection | 0.08420991 | 0.24393165 | -158.32% | -55.42% | 0/22 |
| 1177 | Row Energy Gated - Rank Gaussian Ridge or Weighted KNN | Conditional selection | 0.08734127 | 0.25164485 | -168.59% | -61.86% | 0/22 |
| 1178 | Mean Ensemble - Rank Gaussian Symbolic Regression and Projected Linear | Mean | 0.08547471 | 0.24974292 | -159.61% | -66.77% | 0/22 |
| 1179 | Row Energy Gated - Trees KNN Fourier Ridge | Conditional selection | 0.08335781 | 0.24399860 | -154.72% | -62.06% | 0/22 |
| 1181 | Row Energy Gated - Rank Gaussian Fourier Features or Symbolic Regression | Conditional selection | 0.08694522 | 0.24877575 | -177.57% | -62.80% | 0/22 |
| 1182 | Rank Gaussian Median Ensemble - Histogram Tree and Fourier Features and Ridge | Median | 0.07989493 | 0.24811581 | -139.91% | -68.62% | 0/22 |
| 1184 | Missingness Gated - Trees Fourier KNN Projection Ridge | Conditional selection | 0.08938353 | 0.24563317 | -176.89% | -61.01% | 0/22 |
| 1186 | Median Ensemble - Rank Gaussian Ridge and Weighted KNN and Projected Linear | Median | 0.08558413 | 0.24923183 | -159.25% | -61.89% | 0/22 |
| 1188 | Missingness Gated - Symbolic Regression or Winsorized Ridge | Conditional selection | 0.09154773 | 0.25086174 | -184.78% | -63.35% | 0/22 |
| 1190 | Row Energy Gated - Missingness Symbolic Regression or Winsorized Projected Linear | Conditional selection | 0.08958322 | 0.24883228 | -175.20% | -60.51% | 0/22 |
| 1191 | Mean Ensemble - Rank Gaussian Weighted KNN and Fourier Features | Mean | 0.08427147 | 0.23511471 | -154.12% | -56.16% | 0/22 |
| 1192 | Median Ensemble - Rank Gaussian Symbolic Regression and Weighted KNN and Projected Linear | Median | 0.08520111 | 0.24292164 | -157.71% | -58.66% | 0/22 |
| 1193 | Signed Log Missingness Gated - Fourier Features or Ridge | Conditional selection | 0.08734547 | 0.24723787 | -170.02% | -57.69% | 0/22 |
| 1194 | Row Energy Gated - Mean Ensemble - Fourier Features and Ridge or Histogram Tree | Conditional selection | 0.08543886 | 0.25184379 | -161.62% | -65.62% | 0/22 |
| 1196 | Row Energy Gated - Rank Gaussian Symbolic Regression or Histogram Tree | Conditional selection | 0.07980211 | 0.25005299 | -142.53% | -65.98% | 0/22 |
| 1197 | Missingness Gated - Trees Fourier KNN Projection Symbolic | Conditional selection | 0.08826924 | 0.24205970 | -173.68% | -57.86% | 0/22 |
| 1198 | Row Energy Gated - Ridge Symbolic Trees KNN Projection | Conditional selection | 0.08726702 | 0.24952515 | -167.01% | -61.36% | 0/22 |
| 1199 | Rank Gaussian Median Ensemble - Trees Fourier Symbolic | Median | 0.07949200 | 0.24660423 | -138.25% | -70.36% | 0/22 |
| 1201 | Row Energy Gated - Mean Ensemble - Projected Linear and Ridge or Weighted KNN | Conditional selection | 0.09256716 | 0.25203775 | -180.57% | -61.40% | 0/22 |
| 1202 | Signed Log Missingness Gated - Fourier Features or Symbolic Regression | Conditional selection | 0.08371941 | 0.24237444 | -157.36% | -56.70% | 0/22 |
| 1203 | Row Energy Gated - Rank Gaussian Ridge or Projected Linear | Conditional selection | 0.08621079 | 0.25127618 | -169.83% | -63.75% | 0/22 |
| 1204 | Mean Ensemble - Signed Log Weighted KNN and Winsorized Projected Linear | Mean | 0.08639669 | 0.23675977 | -162.00% | -55.54% | 0/22 |
| 1205 | Row Energy Gated - Rank Gaussian Ridge or Fourier Features | Conditional selection | 0.08578903 | 0.25097478 | -167.28% | -64.60% | 0/22 |
| 1206 | Missingness Gated - Trees Fourier KNN Ridge Symbolic | Conditional selection | 0.08985384 | 0.24393175 | -179.51% | -59.85% | 0/22 |
| 1207 | Row Energy Gated - Ridge Symbolic Trees KNN Fourier | Conditional selection | 0.08734746 | 0.24991787 | -167.10% | -62.08% | 0/22 |
| 1208 | Median Ensemble - Rank Gaussian Histogram Tree and Weighted KNN and Fourier Features | Median | 0.08566709 | 0.23860947 | -160.48% | -58.66% | 0/22 |
| 1209 | Signed Log Mean Ensemble - Missingness Symbolic Regression and Ridge | Mean | 0.08988329 | 0.25115256 | -186.58% | -63.51% | 0/22 |
| 1210 | Row Energy Gated - Mean Ensemble - Projected Linear and Symbolic Regression or Ridge | Conditional selection | 0.09179610 | 0.25467825 | -198.86% | -68.82% | 0/22 |
| 1211 | Rank Gaussian Median Ensemble - Histogram Tree and Ridge and Symbolic Regression | Median | 0.07968479 | 0.24938201 | -139.00% | -69.96% | 0/22 |
| 1212 | Mean Ensemble - Row Energy Gated - Weighted KNN or Projected Linear and Fourier Features | Mean | 0.08721896 | 0.24342399 | -168.97% | -60.86% | 0/22 |
| 1213 | Mean Ensemble - Rank Gaussian Projected Linear and Fourier Features | Mean | 0.08534765 | 0.25050909 | -159.24% | -67.46% | 0/22 |
| 1214 | Row Energy Gated - Ridge Symbolic Trees Projection Fourier | Conditional selection | 0.09050483 | 0.25034101 | -178.42% | -63.54% | 0/22 |
| 1216 | Row Energy Gated - Rank Gaussian Histogram Tree or Missingness Projected Linear | Conditional selection | 0.08467038 | 0.24587117 | -158.87% | -61.42% | 0/22 |
| 1218 | Signed Log Missingness Gated - Ridge or Histogram Tree | Conditional selection | 0.07440866 | 0.23247909 | -123.22% | -54.80% | 0/22 |
| 1219 | Median Ensemble - Rank Gaussian Projected Linear and Weighted KNN and Fourier Features | Median | 0.08481466 | 0.24568584 | -156.49% | -60.59% | 0/22 |
| 1222 | Mean Ensemble - Signed Log Weighted KNN and Winsorized Fourier Features | Mean | 0.08648983 | 0.23497957 | -161.29% | -54.85% | 0/22 |
| 1223 | Row Energy Gated - Rank Gaussian Ridge or Symbolic Regression | Conditional selection | 0.08751790 | 0.25257502 | -184.79% | -64.33% | 0/22 |
| 1224 | Missingness Gated - Trees Fourier Projection Ridge Symbolic | Conditional selection | 0.09084694 | 0.24848371 | -182.08% | -62.84% | 0/22 |
| 1225 | Mean Ensemble - Rank Gaussian Ridge and Fourier Features | Mean | 0.08586232 | 0.25322461 | -161.14% | -70.47% | 0/22 |
| 1227 | Row Energy Gated - Ridge Symbolic KNN Projection Fourier | Conditional selection | 0.09070657 | 0.24957025 | -178.96% | -62.21% | 0/22 |
| 1229 | Rank Gaussian Median Ensemble - Weighted KNN and Projected Linear and Fourier Features | Median | 0.07928672 | 0.24525604 | -137.19% | -65.94% | 0/22 |
| 1232 | Signed Log Missingness Gated - Ridge or Weighted KNN | Conditional selection | 0.07742907 | 0.22212141 | -136.20% | -45.79% | 0/22 |
| 1233 | Row Energy Gated - Projection Symbolic Trees | Conditional selection | 0.08411165 | 0.25209462 | -156.67% | -65.67% | 0/22 |
| 1235 | Row Energy Gated - Rank Gaussian Symbolic Regression or Weighted KNN | Conditional selection | 0.08697062 | 0.24862641 | -162.17% | -61.13% | 0/22 |
| 1237 | Mean Ensemble - Signed Log Weighted KNN and Winsorized Ridge | Mean | 0.08776105 | 0.23801115 | -170.81% | -56.63% | 0/22 |
| 1238 | Row Energy Gated - Rank Gaussian Histogram Tree or Missingness Fourier Features | Conditional selection | 0.08407667 | 0.24607524 | -155.71% | -62.43% | 0/22 |
| 1239 | Median Ensemble - Rank Gaussian Ridge and Weighted KNN and Fourier Features | Median | 0.08559972 | 0.24791962 | -159.44% | -61.94% | 0/22 |
| 1241 | Missingness Gated - Trees Ridge KNN Projection Fourier | Conditional selection | 0.08776781 | 0.24134989 | -172.07% | -59.23% | 0/22 |
| 1244 | Mean Ensemble - Rank Gaussian Symbolic Regression and Fourier Features | Mean | 0.08574244 | 0.24866291 | -160.35% | -66.74% | 0/22 |
| 1246 | Rank Gaussian Median Ensemble - Weighted KNN and Projected Linear and Ridge | Median | 0.07935182 | 0.25051436 | -137.94% | -72.34% | 0/22 |
| 1247 | Row Energy Gated - Fourier Symbolic Trees | Conditional selection | 0.08419043 | 0.25056125 | -157.49% | -65.11% | 0/22 |
| 1248 | Signed Log Missingness Gated - Ridge or Projected Linear | Conditional selection | 0.08424753 | 0.24456068 | -159.01% | -56.70% | 0/22 |
| 1249 | Mean Ensemble - KNN Symbolic Fourier | Mean | 0.08781155 | 0.24425297 | -174.17% | -61.30% | 0/22 |
| 1251 | Row Energy Gated - Trees KNN Fourier Symbolic | Conditional selection | 0.08349273 | 0.24308013 | -155.03% | -60.24% | 0/22 |
| 1252 | Mean Ensemble - Signed Log Weighted KNN and Winsorized Symbolic Regression | Mean | 0.08592467 | 0.23560924 | -163.67% | -55.01% | 0/22 |
| 1253 | Row Energy Gated - Rank Gaussian Histogram Tree or Missingness Ridge | Conditional selection | 0.08631393 | 0.24998936 | -180.17% | -67.46% | 0/22 |
| 1254 | Median Ensemble - Rank Gaussian Symbolic Regression and Weighted KNN and Fourier Features | Median | 0.08524333 | 0.24321417 | -157.98% | -59.57% | 0/22 |
| 1256 | Missingness Gated - Trees Ridge KNN Projection Symbolic | Conditional selection | 0.08844672 | 0.24226978 | -174.65% | -58.69% | 0/22 |
| 1258 | Row Energy Gated - Fourier KNN Projection Ridge | Conditional selection | 0.09069542 | 0.24873356 | -179.82% | -62.34% | 0/22 |
| 1261 | Rank Gaussian Median Ensemble - Weighted KNN and Projected Linear and Symbolic Regression | Median | 0.07934951 | 0.24532155 | -137.26% | -67.28% | 0/22 |
| 1262 | Signed Log Missingness Gated - Ridge or Fourier Features | Conditional selection | 0.08517902 | 0.23965697 | -162.73% | -55.89% | 0/22 |
| 1263 | Mean Ensemble - Row Energy Gated - Ridge or Histogram Tree and Fourier Features | Mean | 0.08835273 | 0.24967697 | -170.87% | -64.20% | 0/22 |
| 1264 | Mean Ensemble - Signed Log Projected Linear and Winsorized Fourier Features | Mean | 0.09120482 | 0.24868917 | -181.80% | -60.68% | 0/22 |
| 1265 | Row Energy Gated - Rank Gaussian Histogram Tree or Missingness Symbolic Regression | Conditional selection | 0.08590301 | 0.24705026 | -173.61% | -61.97% | 0/22 |
| 1266 | Missingness Gated - Trees Ridge KNN Fourier Symbolic | Conditional selection | 0.08793711 | 0.23985033 | -173.37% | -58.11% | 0/22 |
| 1268 | Median Ensemble - Rank Gaussian Histogram Tree and Weighted KNN and Ridge | Median | 0.08548938 | 0.24023793 | -160.02% | -59.55% | 0/22 |
| 1270 | Row Energy Gated - Projection Symbolic Fourier | Conditional selection | 0.08972792 | 0.24999798 | -175.01% | -63.56% | 0/22 |
| 1271 | Rank Gaussian Median Ensemble - Weighted KNN and Fourier Features and Ridge | Median | 0.07987988 | 0.24593089 | -139.35% | -66.08% | 0/22 |
| 1272 | Missingness Gated - Histogram Tree or Missingness Weighted KNN | Conditional selection | 0.08125351 | 0.22581160 | -151.74% | -53.63% | 0/22 |
| 1273 | Winsorized Missingness Gated - Weighted KNN or Fourier Features | Conditional selection | 0.08772082 | 0.24409655 | -170.98% | -60.99% | 0/22 |
| 1274 | Missingness Gated - Missingness Projected Linear or Symbolic Regression | Conditional selection | 0.09008237 | 0.24479055 | -181.66% | -59.83% | 0/22 |
| 1275 | Missingness Gated - Winsorized Ridge or Missingness Weighted KNN | Conditional selection | 0.08112911 | 0.22422681 | -151.53% | -50.03% | 0/22 |
| 1276 | Missingness Gated - Histogram Tree or Missingness Projected Linear | Conditional selection | 0.08981917 | 0.24981944 | -178.19% | -65.17% | 0/22 |
| 1277 | Winsorized Missingness Gated - Weighted KNN or Ridge | Conditional selection | 0.09115972 | 0.25153499 | -183.00% | -64.39% | 0/22 |
| 1278 | Missingness Gated - Missingness Fourier Features or Histogram Tree | Conditional selection | 0.07440664 | 0.23171380 | -123.49% | -53.39% | 0/22 |
| 1279 | Missingness Gated - Winsorized Ridge or Missingness Projected Linear | Conditional selection | 0.08969477 | 0.24823464 | -177.98% | -61.57% | 0/22 |
| 1280 | Missingness Gated - Histogram Tree or Missingness Fourier Features | Conditional selection | 0.08992030 | 0.24505022 | -179.40% | -63.87% | 0/22 |
| 1281 | Winsorized Missingness Gated - Weighted KNN or Symbolic Regression | Conditional selection | 0.08704705 | 0.24562103 | -169.22% | -60.26% | 0/22 |
| 1282 | Missingness Gated - Missingness Fourier Features or Weighted KNN | Conditional selection | 0.08089682 | 0.22350653 | -150.96% | -49.29% | 0/22 |
| 1283 | Missingness Gated - Winsorized Ridge or Missingness Fourier Features | Conditional selection | 0.08979590 | 0.24346543 | -179.19% | -60.27% | 0/22 |
| 1284 | Missingness Gated - Histogram Tree or Missingness Ridge | Conditional selection | 0.09444410 | 0.25318164 | -195.33% | -67.93% | 0/22 |
| 1285 | Winsorized Missingness Gated - Projected Linear or Histogram Tree | Conditional selection | 0.07472184 | 0.23225071 | -123.80% | -53.44% | 0/22 |
| 1286 | Missingness Gated - Missingness Fourier Features or Projected Linear | Conditional selection | 0.08946248 | 0.24751436 | -177.41% | -60.83% | 0/22 |
| 1287 | Missingness Gated - Winsorized Ridge or Missingness Symbolic Regression | Conditional selection | 0.08999066 | 0.24533475 | -180.28% | -59.54% | 0/22 |
| 1288 | Missingness Gated - Histogram Tree or Missingness Symbolic Regression | Conditional selection | 0.09011506 | 0.24691955 | -180.49% | -63.14% | 0/22 |
| 1289 | Winsorized Missingness Gated - Projected Linear or Weighted KNN | Conditional selection | 0.07979410 | 0.22437322 | -144.20% | -48.57% | 0/22 |
| 1290 | Missingness Gated - Missingness Fourier Features or Ridge | Conditional selection | 0.09408741 | 0.25087657 | -194.55% | -63.59% | 0/22 |
| 1291 | Missingness Gated - Winsorized Symbolic Regression or Missingness Histogram Tree | Conditional selection | 0.07457182 | 0.23235162 | -123.11% | -53.90% | 0/22 |
| 1294 | Winsorized Missingness Gated - Projected Linear or Fourier Features | Conditional selection | 0.08793221 | 0.24330921 | -171.32% | -58.77% | 0/22 |
| 1295 | Missingness Gated - Missingness Fourier Features or Symbolic Regression | Conditional selection | 0.08975837 | 0.24461447 | -179.71% | -58.80% | 0/22 |
| 1296 | Missingness Gated - Winsorized Symbolic Regression or Missingness Weighted KNN | Conditional selection | 0.08106199 | 0.22414435 | -150.58% | -49.80% | 0/22 |
| 1298 | Missingness Gated - Weighted KNN or Missingness Projected Linear | Conditional selection | 0.08958607 | 0.24874106 | -177.29% | -63.13% | 0/22 |
| 1301 | Winsorized Missingness Gated - Projected Linear or Ridge | Conditional selection | 0.09137111 | 0.25074765 | -183.33% | -62.16% | 0/22 |
| 1302 | Missingness Gated - Missingness Ridge or Histogram Tree | Conditional selection | 0.07472996 | 0.23221776 | -125.70% | -55.44% | 0/22 |
| 1303 | Missingness Gated - Winsorized Symbolic Regression or Missingness Projected Linear | Conditional selection | 0.08962766 | 0.24815218 | -177.03% | -61.35% | 0/22 |
| 1304 | Missingness Gated - Weighted KNN or Missingness Fourier Features | Conditional selection | 0.08968720 | 0.24397185 | -178.49% | -61.83% | 0/22 |
| 1305 | Winsorized Missingness Gated - Projected Linear or Symbolic Regression | Conditional selection | 0.08725844 | 0.24483369 | -169.55% | -58.04% | 0/22 |
| 1306 | Missingness Gated - Missingness Ridge or Weighted KNN | Conditional selection | 0.08122014 | 0.22401049 | -153.16% | -51.34% | 0/22 |
| 1307 | Missingness Gated - Winsorized Symbolic Regression or Missingness Fourier Features | Conditional selection | 0.08972878 | 0.24338297 | -178.24% | -60.04% | 0/22 |
| 1308 | Missingness Gated - Weighted KNN or Missingness Ridge | Conditional selection | 0.09421100 | 0.25210327 | -194.43% | -65.90% | 0/22 |
| 1309 | Winsorized Missingness Gated - Fourier Features or Histogram Tree | Conditional selection | 0.07472244 | 0.23212418 | -123.33% | -53.23% | 0/22 |
| 1310 | Missingness Gated - Missingness Ridge or Projected Linear | Conditional selection | 0.08978580 | 0.24801832 | -179.61% | -62.88% | 0/22 |
| 1311 | Missingness Gated - Winsorized Symbolic Regression or Missingness Ridge | Conditional selection | 0.09425258 | 0.25151439 | -194.18% | -64.11% | 0/22 |
| 1313 | Missingness Gated - Weighted KNN or Missingness Symbolic Regression | Conditional selection | 0.08988197 | 0.24584117 | -179.59% | -61.10% | 0/22 |
| 1314 | Winsorized Missingness Gated - Fourier Features or Weighted KNN | Conditional selection | 0.07979470 | 0.22424669 | -143.73% | -48.36% | 0/22 |
| 1315 | Missingness Gated - Missingness Ridge or Fourier Features | Conditional selection | 0.08988692 | 0.24324911 | -180.82% | -61.58% | 0/22 |
| 1317 | Winsorized Missingness Gated - Fourier Features or Projected Linear | Conditional selection | 0.08741914 | 0.24716356 | -168.18% | -59.04% | 0/22 |
| 1318 | Missingness Gated - Missingness Ridge or Symbolic Regression | Conditional selection | 0.09008169 | 0.24511843 | -181.91% | -60.85% | 0/22 |
| 1319 | Missingness Gated - Projected Linear or Missingness Weighted KNN | Conditional selection | 0.08122081 | 0.22368261 | -152.91% | -50.32% | 0/22 |
| 1320 | Winsorized Missingness Gated - Fourier Features or Ridge | Conditional selection | 0.09137171 | 0.25062112 | -182.86% | -61.95% | 0/22 |
| 1321 | Missingness Gated - Missingness Symbolic Regression or Histogram Tree | Conditional selection | 0.07470730 | 0.23219334 | -124.13% | -54.55% | 0/22 |
| 1322 | Missingness Gated - Projected Linear or Missingness Fourier Features | Conditional selection | 0.08988760 | 0.24292123 | -180.57% | -60.56% | 0/22 |
| 1323 | Winsorized Missingness Gated - Fourier Features or Symbolic Regression | Conditional selection | 0.08725904 | 0.24470716 | -169.08% | -57.83% | 0/22 |
| 1324 | Missingness Gated - Missingness Symbolic Regression or Weighted KNN | Conditional selection | 0.08119748 | 0.22398607 | -151.60% | -50.45% | 0/22 |
| 1325 | Missingness Gated - Projected Linear or Missingness Ridge | Conditional selection | 0.09441140 | 0.25105264 | -196.50% | -64.62% | 0/22 |

## H1 pilot comparisons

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

## Continuous H1 search

The earlier search evaluated 538 configurations for selection on CAL-stock. The last recorded direct LightGBM comparison on CAL-composition uses a Bernstein polynomial basis and calibration on CAL-stock.

| Method | Seed | Macro Brier | Macro MAE | Brier gain | MAE gain | Targets no more than 5% worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Bernstein polynomial basis | 95 | 0.06686068 | 0.23380865 | -102.00% | -62.27% | 0/22 |
