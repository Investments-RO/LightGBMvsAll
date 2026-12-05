# LightGBM vs Algo1–Algo10

Experimentele măsoară două tipuri de predicții ale motorului mvGP. Scorul Brier măsoară eroarea probabilității de trecere. MAE măsoară eroarea absolută medie a marjei până la prag, în unitatea folosită de experiment. Pentru ambele, o valoare mai mică este mai bună. Rezultatele pe toate cele 22 de ieșiri acoperă câte 11 reguli pentru fiecare metrică, din familiile profit, tranzacții, zile și drawdown.

## Dezvoltare cronologică, TUNE (split 2)

Comparațiile folosesc banca LightGBM 4.7.0 înghețată, `3f0eefed` (încadrare `438b0179`), pe 12.339 de candidați. Referința obține Brier macro 0,030286594149 și MAE macro 0,136326846353, cu 96.493 perechi Brier și 92.190 perechi MAE. Preseturile băncii au fost alese pe TUNE. Rezultatele de aici sunt de dezvoltare, iar unitatea de comparație este perechea de modele pe același suport.

Câștigul relativ este `100 × (1 − eroare candidat / eroare LightGBM)`, calculat pe fiecare ieșire și mediat cu pondere egală între familii. Semnul pozitiv indică reducerea erorii. Garda pe ieșire admite o eroare de până la 1,05 ori cea a LightGBM.

| Pista | Candidat | Brier | MAE | Ieșiri peste gardă |
| --- | --- | ---: | ---: | ---: |
| Algo1 `256a729` | W96 e12 | −46,4281% | −29,2394% | — |
| Algo1 `256a729` | W96 cu pas constant, checkpoint e90 din 96 de epoci | −5,3867% | +1,4019% | — |
| Algo1 `256a729` | W96 numeric e94, calendar cosinusoidal | −2,8432% | +6,5524% | — |
| Algo1 `376815f` | R24 nominal e96 | −1,3965% | +10,7700% | 11/22 |
| Algo1 `376815f` | W96 e94 și R24 e96, amestec 50/50 | +5,9892% | +13,7447% | 9/22 |
| Algo1 `3c34ff8` | W96/R24 cu prefix comun | −2,4751% | +6,9506% | 11/22 |
| Algo2 `cef2976` | R24 cu noduri hinge învățate | −3,9545% | +8,8961% | 13/22 |
| Algo2 `c4dfef3` | Momente inverse supravegheate, rang 4 | −172,0499% | −95,0624% | — |
| Algo3 `3ff3ddf` | W96/R24 cu reziduu proiectat pe dezacord | −2,8271% | +6,5524% | 11/22 |
| Algo3 `3ff3ddf` | Control cu reziduu direct | −2,7726% | +6,5524% | — |
| Algo4 `9ec45d8` | W96 e94 cu reziduu M48 stratificat după disponibilitatea etichetei | −2,8432% | +9,9143% | — |
| Algo4 `7b587f1` | W96 e94 cu refacerea valorilor frunzelor M48 | −2,8432% | +10,3621% | — |
| Algo4 `c31cabf` | W96 e94 cu frunze P48 partajate și M48 complet | −2,2377% | +10,3621% | 11/22 |
| Algo5 `2cf28a5` | R32 cu regresie logistică ridge | −2,2339% | +6,5524% | — |
| Algo5 `2cf28a5` | R32 cu penalizare Jeffreys și offset e94 | −2,2060% | +6,5524% | — |
| Algo6 `26af5e2` | W96 cu ponderi de antrenare după riscul constant al ieșirii | −5,2876% | +10,5681% | — |
| Algo7 `9e4f16b` | R24 nominal W32×2 independent | −19,8174% | −6,9816% | — |
| Algo7 `9e4f16b` | W96 e94 și R24 nominal W32×2, amestec fix | +0,4238% | +6,5145% | 12/22 |
| Algo7 `5f90ffe` | W96 cu blocuri rotative 2×2 în ultima matrice | −2,5363% | +7,4878% | 12/22 |
| Algo9 `1db429e` | Lattice cu topologie aleasă genetic | −316,7598% | −143,3885% | — |
| Algo9 `1db429e` | Lattice cu topologie aleasă aleatoriu | −316,8397% | −143,5049% | — |
| Algo9 `7679c73` | Arbori vectoriali cu frunze factorizate | −189,1669% | −132,1529% | — |
| Algo9 `7679c73` | Arbori de control cu frunze vectoriale independente | −70,7793% | −61,2788% | — |
| Algo10 `d7f800a` | W96 asimetric cu prior Jeffreys pe ramura cu risc redus | −20,8632% | −0,8330% | — |

Cele două topologii Algo9 au obținut erori absolute Brier / MAE de 0,132994269 / 0,299666496 (genetică) și 0,133018719 / 0,299753730 (aleatorie). Raportul perechii are SHA-256 `76e8445064c39260297eda108b3a6adc15017d2008e67b8fcb9bc27f33d2b1a9`. Pentru amestecul e94/e96, raportul agregat are SHA-256 `38114fec94237a1fc51071658f23010d9e066d3c23b506107a337d22b21736a1`.

Pe ieșirile de drawdown, Algo4 `c31cabf` a obținut 0,032576740440 Brier P48 și 0,035665740734 MAE M48, față de 0,033049361255 și 0,030305616774 la LightGBM. Astfel, frunzele partajate au scăzut eroarea P48 față de LightGBM, iar eroarea M48 a rămas mai mare. Raport SHA-256 `cc26a4c4feb08d76efa55765d652de629dc1c1cf1a2c3ab27627c6171f222ea0`.

Algo8 `03f2134` a comparat calibrarea beta monotonă cu PAV izotonic pe predicțiile acelorași boostere LightGBM. Calibrarea beta a redus Brier cu 0,1836% în media relativă pe ieșiri, cu ponderi egale între familii. Proba evaluează probabilitățile, deci raportează Brier. Raport SHA-256 `022319c2fd1d95337b76be75956ae132333dfafc2ebba8b1089c5d61ea3a33fc`.

Algo2 `99fa08b` folosește un alt agregat relativ, calculat din raportul erorilor macro absolute. Frunzele robuste cu intercept și pante zero au obținut −40,9937% Brier și +2,3274% MAE. Frunzele afine rare pe două coordonate au obținut −41,0939% Brier și +2,4567% MAE. Pentru campania W96 pe blocuri cronologice și latența pe cerere, vezi [comparația W96](arhiva-mvmf.md#w96-pe-patru-blocuri).

## Diagnostic în interiorul TRAIN0

În probele reciproce, componentele înrudite au fost păstrate în aceeași jumătate, iar ordinea temporală a fost amestecată. `0→1` înseamnă ajustare pe grupa 0 și evaluare pe grupa 1. `1→0` inversează rolurile. Unele experimente folosesc o singură direcție sau o partiție internă de calibrare. LightGBM a fost reantrenat pe intrarea perechii cu preseturile sigilate ale băncii. Valorile de referință pot diferi între probe din cauza împărțirii, ponderării și calibrării folosite în acea probă.

Tabelul arată erorile macro absolute, în ordinea **candidat / LightGBM**. Aceste erori sunt un agregat distinct de media reducerilor relative pe ieșire.

| Pista și candidatul | Direcție | Brier | MAE |
| --- | --- | ---: | ---: |
| Algo1 `3b771ae`, citire biliniară în același an | 0→1 | 0,047441111 / 0,031368318 | 0,148352709 / 0,140724819 |
| Algo1 `3b771ae`, citire biliniară în același an | 1→0 | 0,045549643 / 0,031217599 | 0,140402721 / 0,136294147 |
| Algo2 `3c5d3e2`, W96 cu diferențe între marjele parentale din ani adiacenți | 0→1 | 0,049411451 / 0,030945146 | 0,149375002 / 0,137920524 |
| Algo2 `3c5d3e2`, W96 cu diferențe între marjele parentale din ani adiacenți | 1→0 | 0,046552533 / 0,031857877 | 0,146212219 / 0,137690173 |
| Algo3 `e5c06b6`, spline pe axa finită | 0→1 | 0,132416598 / 0,041732690 | 0,331477717 / 0,176589407 |
| Algo5 `61eae14`, R54b, model radial cu ancorare în vecini | 0→1 | 0,126861284 / 0,031087386 | 0,307664642 / 0,140658729 |
| Algo5 `61eae14`, R54b, model radial cu ancorare în vecini | 1→0 | 0,125275502 / 0,030789088 | 0,300989497 / 0,136815936 |
| Algo6 `c754708`, R24 e12 cu corecții de profit și specialist pentru P48 și M48 | 0→1 | 0,038708998 / 0,031539718 | 0,139414958 / 0,140377237 |
| Algo6 `c754708`, R24 e12 cu corecții de profit și specialist pentru P48 și M48 | 1→0 | 0,038348726 / 0,031453392 | 0,140577267 / 0,139993611 |
| Algo7 `da91ef6`, R24 W64 cu Leaky ReLU în W1 | 0→1 | 0,049009413 / 0,031659960 | 0,159482009 / 0,140658729 |
| Algo7 `da91ef6`, R24 W64 cu Leaky ReLU în W1 | 1→0 | 0,046470662 / 0,031315408 | 0,144867508 / 0,136815936 |
| Algo8 `976b5c2`, R24 cu corector de cuantila 0,25 pentru M48 | 0→1 | 0,033759047 / 0,031460067 | 0,114299652 / 0,142635014 |
| Algo8 `976b5c2`, R24 cu corector de cuantila 0,25 pentru M48 | 1→0 | 0,036134802 / 0,030832664 | 0,116071133 / 0,142767678 |
| Algo10 `379ecb4`, raw3 cu partiționare pe intervale | 0→1 | 0,141807751 / 0,031659960 | 0,322239805 / 0,140658729 |
| Algo10 `379ecb4`, raw3 cu partiționare pe intervale | 1→0 | 0,140881253 / 0,031315408 | 0,322685553 / 0,136815936 |
| Algo10 `379ecb4`, control raw3 cu partiționare pe raze | 0→1 | 0,140205481 / 0,031659960 | 0,300343077 / 0,140658729 |
| Algo10 `379ecb4`, control raw3 cu partiționare pe raze | 1→0 | 0,139397072 / 0,031315408 | 0,304478543 / 0,136815936 |

Experimentul factorial Algo1 `f6a334e` a folosit un refit LightGBM arhivat, cu echivalența perechilor verificată. Valorile sunt erorile macro ale fiecărui braț.

| Candidat | Brier HELD0 | MAE HELD0 | Brier HELD1 | MAE HELD1 |
| --- | ---: | ---: | ---: | ---: |
| R24 la 12 epoci, probabilități brute | 0,049539777 | 0,161113749 | 0,046594264 | 0,140078162 |
| R24 la 12 epoci, probabilități calibrate | 0,047409235 | 0,161113749 | 0,046568370 | 0,140078162 |
| R24 la 96 de epoci, probabilități brute | 0,035981445 | 0,116168742 | 0,033736085 | 0,114444821 |
| R24 la 96 de epoci, probabilități calibrate | 0,036134802 | 0,116168742 | 0,033759047 | 0,114444821 |
| LightGBM | 0,030832664 | 0,142767678 | 0,031460067 | 0,142635014 |

Raport SHA-256 `334abf8b2bbfc00cb233fdd96a9b3b887ee8dd1f6cd28a6ec6d027489db54e28`. Candidatul Algo1 `c77fc37`, R24 e96 cu ponderi estimate din riscul unui martor intern, a avut câștiguri relative pe HELD0/1 de −16,1476% / −21,1475% Brier și −10,0637% / −11,4189% MAE față de același reper arhivat. Garda a fost depășită pe 14/22 ieșiri în fiecare grupă. Raport SHA-256 `880e31e0a82f9f43531a106002a7a56c8535a866c8bb231b5e777a7497aa6de7`.

Pentru Algo6, specialistul a recuperat aproape jumătate din eroarea P48 și M48 față de varianta fără specialist. La media câștigurilor relative față de LightGBM, candidatul complet a rămas la −26,3981% Brier și −7,4263% MAE în direcția 0→1, respectiv −26,3695% și −9,7476% în direcția 1→0. Au depășit garda 19/22 și, respectiv, 20/22 ieșiri.

Algo7 `623b3a5` a măsurat și W48 cu punte între familii. Câștigurile relative Brier / MAE față de LightGBM au fost −65,9167% / −39,1268% în direcția 0→1 și −65,9832% / −39,5246% în direcția 1→0. În ambele direcții au depășit garda 20/22 ieșiri. Algo10 `d281806` a măsurat un ansamblu vectorial pe partiții complementare. Câștigurile au fost −297,0096% / −313,3160% în direcția 0→1 și −298,5866% / −308,5935% în direcția 1→0, cu toate cele 22 de ieșiri peste gardă în ambele direcții.

Pe partiția internă H1 folosită pentru diagnosticul de compoziție, Algo8 `790d56d` a măsurat numai M48. Corectorul bazat pe cuantila 0,25 a redus MAE de la 0,054970674 la 0,054012582 față de R24 de bază. LightGBM a obținut 0,029389538 pe aceleași observații. Raportul are SHA-256 `fb3d9b055d2e0b071700f1242f660726605374bd9b835634eec67ff59afd788e`.

A doua comparație H1 pe Algo8, `3d586cb`, a aplicat un specialist numai pe complementul celulelor parentale acoperite direct. Candidatul a obținut Brier macro 0,031492739 și MAE macro 0,254594536, față de 0,030315529 și 0,141646245 pentru LightGBM. Au trecut garda 6/22 ieșiri. Raport SHA-256 `5f583f3e2beb9e94d421742c3689e986bcde98363034e5a9784a4a8684869564`.

Repere SHA-256 ale rapoartelor TRAIN0

| Rulare | SHA-256 |
| --- | --- |
| `3b771ae` | `26f465834f016168bdb8f852a335249cd6a011f62c84c01b4ac1d72955210461` |
| `3c5d3e2` | `f951ee3d63b04c22f78b94a3ac3065b4790a446540304caa254575835145d368` |
| `e5c06b6` | `9b30ab57183483da7034db122c425145134cc0631d7a93a3e566e4c914410a60` |
| `61eae14` | `aea928bb8eaef2b12c7248b9f8e3fe50a62b7ba3d3b52f0020f3e5748284d5b5` |
| `c754708` | `800fd62553223f360c72250c9a16b9dc1534a2c1559bff457917e8c1b5a58d64` |
| `da91ef6` | `8866bbe7876a94657cb2ef826ea914f1204f188d83a4eba6d1f6821c680229e4` |
| `976b5c2` | `e26ac7d091ca9d22417c66f94ffe9bb97a51ff4b6e5dbde0744853008c175a1e` |
| `379ecb4` | `481dc660a0e786ce15cb326877a1b3296d5e54043808d2f2eb79810114bc7bcf` |

## Latență de la generarea vecinilor la clasament

Probele A/B folosesc același set de candidați pentru predictorul din rând și pentru LightGBM 4.7 Fast, cu modelele deja încărcate. Timpii sunt durate pe lot, în microsecunde. Fiecare pereche folosește propriul martor LightGBM.

| Pista și predictorul | Lot | Media candidat / LightGBM (µs) | p95 candidat / LightGBM (µs) |
| --- | ---: | ---: | ---: |
| Algo7 `43143ed`, amestec W96 e94 și R24 e96 cu encoder comun | 4 | 19,335 / 442,848 | 22,828 / 523,405 |
| Algo7 `43143ed`, amestec W96 e94 și R24 e96 cu encoder comun | 16 | 73,119 / 1.575,562 | 88,960 / 1.750,429 |
| Algo7 `2d076fe`, R24 e96 cu șapte ieșiri LightGBM | 4 | 122,130 / 443,483 | 168,030 / 528,270 |
| Algo7 `2d076fe`, R24 e96 cu șapte ieșiri LightGBM | 16 | 404,230 / 1.384,911 | 529,666 / 1.680,396 |
| Algo10 `f55e890`, R24 e96 autonom | 4 | 12,834 / 477,152 | 14,852 / 558,744 |
| Algo10 `f55e890`, R24 e96 autonom | 16 | 52,635 / 1.706,017 | 72,701 / 2.215,097 |

Șapte ieșiri ale modelului hibrid Algo7 provin din LightGBM (P0–P5 și M48). Pentru amestecul cu encoder comun, agregatul latenței are SHA-256 `71ad9d4a51ac08f3405ec237f455a5d212b0499acc2d6eb73474d88ffa025c57`.

## Costul ajustării și limitele dovezilor

În diagnosticul Algo2 `3c5d3e2`, ajustarea W96 a durat 1,307 / 1,439 s, față de 17,911 / 18,004 s pentru LightGBM (0→1 / 1→0, timp de perete). În Algo6 `c754708`, ceasul propriu al fiecărui braț a măsurat 5,00 / 4,74 s pentru candidat și 18,21 / 17,07 s pentru LightGBM. Aceste ceasuri documentează perimetrul fiecărei probe. O comparație de antrenare până la disponibilitatea efectivă a predictorului cere aceeași frontieră de la pregătire până la export și reîncărcare.

În probele de mai sus, cele două modele cu câștiguri TUNE simultane (amestecurile Algo1 și Algo7) au depășit garda pe mai multe ieșiri. Calificarea pe cohortă independentă, latența Windows în condițiile identice ale unui experiment și rata de trecere finală pe oră rămân fără rezultat verificat în această serie.
