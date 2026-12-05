# LightGBM vs. Algo1–Algo10

The experiments measure two kinds of predictions from the mvGP engine. The Brier score measures errors in predicted pass probabilities. Mean absolute error (MAE) measures the error in the predicted margin to the threshold, in the unit used by the experiment. Lower values are better for both metrics. Results spanning all 22 outputs cover 11 rules per metric across four families: profit, trades, trading days, and drawdown.

## Chronological development on TUNE (split 2)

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

Algo2 `99fa08b` computes relative gain from the ratio of absolute macro errors. Robust leaves with an intercept and zero slopes recorded −40.9937% Brier and +2.3274% MAE. Sparse affine leaves on two coordinates recorded −41.0939% Brier and +2.4567% MAE. The archived W96 comparison covers consecutive blocks and per-request timing. [W96 comparison](archive-mvmf.md#w96-across-four-blocks)

## Diagnostics within TRAIN0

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

### TRAIN0 report hashes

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

## Latency from neighbor generation to ranking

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

## Fitting costs and limits of the evidence

In the Algo2 `3c5d3e2` diagnostic, fitting W96 took 1.307 / 1.439 s, compared with 17.911 / 18.004 s for LightGBM (0→1 / 1→0, wall-clock time). In Algo6 `c754708`, the timers for the individual arms reported 5.00 / 4.74 s for the candidate and 18.21 / 17.07 s for LightGBM. These timings cover the work within each run. Measuring training through predictor readiness requires a common timing boundary from preparation through export and reload.

In these runs, the two models that improved both TUNE metrics (the Algo1 and Algo7 blends) exceeded the error limit on several outputs. This series has no verified results for qualification on an independent cohort, Windows latency under matched experimental conditions, or the number of final passes per hour.
