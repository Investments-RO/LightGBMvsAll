# mvLightGBM în benchmarkul mvGP

Pe 30 noiembrie 2026, mvGP a evaluat 16 implementări pe aceiași 789 de candidați din 644 de familii de strategii. mvLightGBM, implementarea nativă din mvGP, a avut cea mai mare reducere a erorii Brier și a MAE. mvCatBoost a avut cel mai mic timp mediu de scorare. [Benchmarkul public mvGP](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/xgboost-vs-all/README.md)

## Rezultate pe cohorta principală

Procentele Brier și MAE arată reducerea erorii față de referința constantă a fiecărei reguli. Diferențele în puncte procentuale scad rezultatul fiecărui comparator din rezultatul mvLightGBM. Valori mai mari indică o reducere mai mare a erorii, iar timpii mai mici indică o scorare mai rapidă.

| Model | Reducere Brier | Reducere MAE | Scorare medie (µs/candidat) | Avantaj mvLightGBM la Brier (pp) | Avantaj mvLightGBM la MAE (pp) |
| --- | ---: | ---: | ---: | ---: | ---: |
| **mvLightGBM** | **65,01%** | **69,98%** | 25,77 | — | — |
| mvXGBoost | 59,81% | 65,31% | 14,39 | +5,20 | +4,67 |
| mvCatBoost | 57,76% | 62,48% | **8,52** | +7,25 | +7,50 |
| mvMLP | 44,42% | 54,96% | 66,49 | +20,59 | +15,02 |
| mvDCNv2 | 41,47% | 63,65% | 136,22 | +23,54 | +6,33 |
| mvStrategyEncoder | 41,38% | 65,85% | 452,79 | +23,63 | +4,13 |
| mvTabM | 40,85% | 59,31% | 267,23 | +24,16 | +10,67 |
| mvIQN | 40,80% | 62,05% | 70,17 | +24,21 | +7,93 |
| mvQRDQN | 40,80% | 57,02% | 89,20 | +24,21 | +12,96 |
| mvTabR | 37,80% | 56,80% | 122,90 | +27,21 | +13,18 |
| mvLSTM | 36,96% | 60,07% | 378,44 | +28,05 | +9,91 |
| mvGNN | 35,54% | 51,55% | 245,25 | +29,47 | +18,43 |
| mvFTTransformer | 32,12% | 60,33% | 234,18 | +32,89 | +9,65 |
| mvMMoE | 31,88% | 59,00% | 76,70 | +33,13 | +10,98 |
| mvTabICLv2 | 25,95% | 52,06% | 494.627,61 | +39,06 | +17,92 |
| mvNODE | 24,49% | 55,52% | 134,35 | +40,52 | +14,46 |

[Valorile raportate în studiul original](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/xgboost-vs-all/README.md#overall-prediction-error) · [Brier pe reguli](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/research/sixteen-model-brier-by-rule.png) · [MAE pe reguli](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/research/sixteen-model-mae-by-rule.png) · [Timpul de scorare](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/research/sixteen-model-inference-speed.png)

### Cum au fost măsurate rezultatele

Corpusul conținea 7.402 candidați din 5.133 de familii, fiecare cu un arbore de strategie executabil. Partițiile au avut 4.800 de candidați pentru antrenare, 845 pentru calibrare, 968 pentru alegerea configurațiilor și 789 pentru evaluare. Toți candidații dintr-o familie au rămas în aceeași partiție. Tabelul folosește configurația de bază pentru fiecare model și inițializarea 7087. [Metodologia mvGP](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/research/model-comparison.md#measure-prediction-quality-offline)

- **Brier** măsoară eroarea probabilităților de trecere. Referința este frecvența trecerii în partiția de calibrare. Toate modelele au acoperit aceleași 5.813 verdicte pe 10 reguli.
- **MAE** măsoară eroarea absolută medie a distanței normalizate până la prag. Referința este marja medie din partiția de antrenare. Toate modelele au acoperit aceleași 6.102 marje exacte pe 11 reguli.
- Fiecare regulă eligibilă are pondere egală în media metricii. La regula de profit net pentru 2025, toate cele 539 de verdicte observate au fost sub prag. Regula intră doar în MAE. Cele opt reguli din etapa finală au avut zero etichete observate.
- Timpul mediu acoperă inferența într-o singură trecere pentru fiecare model, cu aceeași unitate CPU și același executabil nativ. Antrenarea, pregătirea caracteristicilor și simularea strategiilor au timpi separați. [Regulile și acoperirea metricilor](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/xgboost-vs-all/README.md#distance-to-the-threshold-by-rule)

## mvLightGBM și mvXGBoost pe două cohorte

Analiza a inclus 70 de antrenări pentru 16 modele, cu două inițializări. Configurația fiecărei perechi regulă–țintă a fost aleasă pe partiția de ajustare, apoi evaluată pe cohorta principală și pe 962 de candidați din 727 de familii noi. Confirmarea a cerut o eroare mai mică la ambele inițializări, pe ambele cohorte, și o limită inferioară pozitivă a intervalului de încredere de 95% pe cohorta ulterioară, cu grupare pe familii și interval calculat pentru fiecare criteriu.

mvLightGBM a confirmat un avantaj față de mvXGBoost pentru **5 din 10 reguli la Brier** și **7 din 11 reguli la MAE**. La scorarea pe CPU a cohortei principale, mvXGBoost a fost mai rapid în ambele configurații.

| Configurație | mvLightGBM (µs/candidat) | mvXGBoost (µs/candidat) |
| --- | ---: | ---: |
| De bază | 24,83–27,47 | 12,30–17,10 |
| Extinsă | 52,33–54,64 | 25,66–32,49 |

Intervalele din tabel sunt minimul și maximul celor două măsurători ale fiecărui model pentru configurația respectivă. [Comparația publică pe două cohorte](https://github.com/Investments-RO/mvgp/blob/8a45bb99abb86e9462a2ab605e8141e8f63df3a5/docs/xgboost-vs-all/README.md#mvlightgbm-vs-mvxgboost-on-two-cohorts)
