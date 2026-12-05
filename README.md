# LightGBM vs All

Comparații de precizie și latență pentru **LightGBM** și implementarea nativă **mvLightGBM**. Tabelele de studiu identifică metodele pe nume și descriu cohorta, metricile și referința fiecărei evaluări.

| Studiu | Ce găsești în raport |
| --- | --- |
| [Benchmarkul mvGP](studii/mvgp.md) | 16 modele native pe aceeași cohortă și comparația mvLightGBM–mvXGBoost pe două cohorte |
| [Catalogul H1](studii/h1-metode.md) | 187 de metode denumite, 639 de compoziții identificate individual și rezultate pilot |
| [Algo1–Algo10](studii/algo1-10.md) | Variante, rezultate pereche față de LightGBM și timpi măsurați |
| [Arhiva W96 și prima rundă mvMFPrediction](studii/arhiva-mvmf.md) | Erori pe blocuri consecutive, latență pe cerere și comparații native istorice |

## Benchmarkul mvGP

Pe 789 de candidați din 644 de familii, **mvLightGBM** a avut cea mai mare reducere a erorii față de referințele constante, **65,01% la Brier** și **69,98% la MAE**. **mvCatBoost** a avut cea mai mică latență medie de predicție, **8,52 µs/candidat**, față de **25,77 µs** pentru mvLightGBM. În comparația cu mvXGBoost pe două cohorte, avantajul de precizie al mvLightGBM s-a confirmat pentru 5 din 10 reguli la Brier și 7 din 11 la MAE.

[![Reducerea Brier și MAE pentru toate cele 16 modele mvGP. mvLightGBM conduce pe ambele metrici.](grafice/mvgp-precizie.png)](studii/mvgp.md#rezultate-pe-cohorta-principală)

<details>
<summary>Graficul de latență pentru toate cele 16 modele</summary>

[![Timpul mediu de predicție pentru toate cele 16 modele, pe scară logaritmică. mvCatBoost este primul, urmat de mvXGBoost și mvLightGBM.](grafice/mvgp-latenta.png)](studii/mvgp.md#rezultate-pe-cohorta-principală)

</details>

[Vezi tabelul complet, metodologia și graficele pe reguli](studii/mvgp.md)

## Catalogul H1

Referința **LightGBM d1** a obținut **0,03031553 Brier macro** și **0,14164624 MAE macro**. Dintre cele **1.207 evaluări** din căutarea principală pe setul de dezvoltare, niciuna nu a redus simultan ambele erori macro absolute. Catalogul indică rularea reprezentativă și numărul de evaluări pentru fiecare dintre cele 187 de metode și listează individual cele 639 de compoziții.

[![Raportul erorilor absolute față de LightGBM d1. Graficul arată comparația cu XGBoost, CatBoost, Random Forest, MLP scikit-learn, Lasso și două variante de XGBoost.](grafice/h1-eroare.png)](studii/h1-metode.md)

[Deschide catalogul metodelor, al compozițiilor și al comparațiilor pilot](studii/h1-metode.md)

## Algo1–Algo10

Graficul arată câte o comparație din fiecare pistă. Fiecare candidat folosește măsurarea LightGBM din aceeași probă. Raportul include și celelalte variante comparate, acoperirea și diferențele dintre probele de dezvoltare cronologică și cele din interiorul TRAIN0.

[![Raportul Brier și MAE pentru câte o variantă din fiecare dintre cele zece piste Algo. Rândurile Algo4 și Algo9 folosesc evaluări TUNE.](grafice/algo1-10-eroare.png)](studii/algo1-10.md)

[Vezi variantele și rezultatele pe toate cele zece piste](studii/algo1-10.md)

## W96 pe blocuri și latență pe cerere

Pe cei **15.367 de candidați** din arhivă, LightGBM a avut Brier mai mic în fiecare dintre cele patru blocuri. W96 a avut MAE mai mic în trei blocuri și pe întreaga cohortă. În măsurarea separată a latenței, W96 a avut p95 mai mic decât LightGBM Fast pentru toate cele trei mărimi de cerere.

[![Erorile W96 și LightGBM pe patru blocuri consecutive și latența p95 pentru cereri cu 1, 4 și 16 candidați.](grafice/w96.png)](studii/arhiva-mvmf.md)

[Vezi scorurile pe blocuri și timpii p50 și p95](studii/arhiva-mvmf.md)

**Cum se citesc metricile.** Brier măsoară eroarea probabilităților de trecere, iar MAE măsoară eroarea absolută medie a marjei până la prag. Erorile și rapoartele de eroare mai mici sunt preferabile. În graficul mvGP, reducerile mai mari înseamnă că modelul a eliminat o parte mai mare din eroarea referinței constante. Clasamentele și timpii se interpretează în protocolul în care au fost măsurați.
