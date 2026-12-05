# Comparații arhivate mvMFPrediction

## W96 pe patru blocuri

Arhiva din 1 decembrie 2026 compară W96 și LightGBM pe 15.367 de candidați grupați în patru blocuri consecutive. În fiecare bloc, Brier și MAE sunt medii cu pondere egală pe cele 11 reguli ale metricii. Rândul pentru întreaga cohortă folosește agregatele pe regulă ale cohortei complete. Valorile mai mici indică erori mai mici.

| Bloc | Candidați | Perechi Brier | Brier W96 | Brier LightGBM | Perechi MAE | MAE W96 | MAE LightGBM |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 3.791 | 26.097 | 0,030620 | 0,027965 | 24.862 | 0,146770 | 0,151372 |
| 2 | 3.856 | 30.001 | 0,030793 | 0,027883 | 28.603 | 0,152716 | 0,151451 |
| 3 | 3.863 | 29.745 | 0,028136 | 0,026564 | 28.311 | 0,137002 | 0,143971 |
| 4 | 3.857 | 29.784 | 0,032967 | 0,028241 | 28.346 | 0,145745 | 0,149733 |
| **Întreaga cohortă** | **15.367** | **115.627** | **0,030627** | **0,027653** | **110.122** | **0,145533** | **0,149065** |

LightGBM a avut Brier mai mic în toate cele patru blocuri. W96 a avut MAE mai mic în trei blocuri și pe întreaga cohortă.

## Latență W96 și LightGBM Fast

Cronometrarea arhivată a înregistrat 400 de perechi pentru fiecare mărime de cerere. Timpii sunt în microsecunde pe cerere. Percentilele sunt calculate prin rangul cel mai apropiat în sus, separat pentru fiecare metodă și mărime de lot.

| Candidați pe cerere | W96 p50 (µs) | LightGBM Fast p50 (µs) | W96 p95 (µs) | LightGBM Fast p95 (µs) |
| --- | ---: | ---: | ---: | ---: |
| 1 | 6,217 | 216,440 | 7,056 | 277,080 |
| 4 | 11,192 | 374,995 | 14,676 | 479,342 |
| 16 | 42,367 | 1.419,395 | 51,404 | 1.694,700 |

Arhiva de latență identifică brațul de referință ca **LightGBM Fast**. Rezultatele se aplică traseelor și mărimilor de cerere cronometrate.

## Prima rundă nativă

Pe cohorta de dezvoltare de 440.702 de candidați, studiul a evaluat patru configurații pentru fiecare dintre următoarele metode, cu aceleași caracteristici. Tabelul arată de câte ori metoda a furnizat configurația cu eroarea minimă dintre cele 22 de ținte eligibile pe validare.

| Metodă | Ținte câștigate |
| --- | ---: |
| LightGBM oficial | 11 |
| XGBoost oficial | 5 |
| mvXGBoost | 4 |
| mvLightGBM | 2 |

În aceeași etapă, **trunchiul neuronal mvMFPrediction** a fost comparat direct cu **mvLightGBM, configurația 0**, pentru latența completă. Măsurarea include construcția caracteristicilor, predicția și ordonarea candidaților. Fiecare lot are 200 de perechi pe aceiași candidați și aceleași ținte, cu ordine AB/BA după încălzire.

| Candidați pe lot | Media mvMFPrediction (µs) | Media mvLightGBM (µs) | p95 mvMFPrediction (µs) | p95 mvLightGBM (µs) |
| --- | ---: | ---: | ---: | ---: |
| 4 | 6,55 | 8,22 | 7,11 | 9,47 |
| 16 | 32,84 | 40,84 | 38,64 | 49,08 |

În diagnosticul ulterior de drawdown, rețeaua de lățime 96 cu **specialistul de drawdown 64×4** a redus deficitul față de LightGBM pe regula 48. Excesul de eroare a scăzut de la 58,89% la 1,99% la Brier și de la 87,15% la 14,31% la MAE, pe cohorta recentă de dezvoltare.

## Proveniență

| Arhivă | Identificator |
| --- | --- |
| W96, scoruri pe blocuri | SHA-256 f23350409f1e48bbb6c3fb8f5ae7bb0c13fa171cbea21b88e94c85b75c8f982b |
| W96, latențe pe cerere | SHA-256 1bd69e03e6fcfd60ee2a6c47fc54081cab07c2319f18e4265b5adeb19f722bc1 |
| Prima rundă mvMFPrediction | Revizie 5de14afbbcee1716ab8e1140e27d8a2a9d279a24 |
