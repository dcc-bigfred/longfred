# 0402WGF1000TCE

Rezystor grubowarstwowy 100 Ω, 1 %, 0402. Na longfred-v1a to **R33, R34 i R35**, szeregowo na fazach i przycisku enkodera.

Wartość: **100 Ω**.

Producent: Uni-Royal (marki RoyalOhm i UniOhm). Numer fabryczny: **0402WGF1000TCE**. LCSC: [C25076](https://www.lcsc.com/product-detail/C25076.html).

- Karta *Thick Film Chip Resistors*, 12 lutego 2019, V.3. Ten sam PDF jest przy wszystkich 0402 z tej serii na LCSC. 0402 nie ma nadruku.

Ta nota jest z 15 listopada 2026.

## Obudowa 0402

| Wielkość | mm |
| --- | --- |
| L | 1,00 ± 0,10 |
| W | 0,50 ± 0,05 |
| H | 0,35 ± 0,05 |
| A, czoło | 0,20 ± 0,10 |
| B, spód | 0,25 ± 0,10 |

Land z karty: A 0,50 ± 0,05, B 0,45 ± 0,05, C 0,50 ± 0,05, D 1,4 ± 0,05.

## Elektryka serii, 0402

Moc 1/16 W przy temperaturze otoczenia do 70 °C. Powyżej 70 °C krzywa deratingu schodzi do zera przy 155 °C. Napięcie pracy to pierwiastek z mocy razy rezystancja, nie więcej niż 50 V.

| Wielkość | Wartość |
| --- | --- |
| Moc | 62,5 mW do 70 °C |
| Napięcie pracy | 50 V maks. |
| Napięcie przeciążenia | 100 V |
| Próba napięciowa | 100 V |
| TCR, R > 10 Ω | ±100 ppm/°C |
| TCR, 1 Ω do 10 Ω | ±200 ppm/°C |
| Tolerancja tego numeru | ±1 % (kod F), poza zworką |
| Zakres rezystancji 1 % | 1 Ω do 10 MΩ |
| Praca | −55 °C do 155 °C |
| Zworka 0 Ω | poniżej 50 mΩ, prąd 1 A, przeciążenie 2 A |

Przeciążenie krótkie: 2,5 raza napięcia pracy albo 100 V, co niższe, przez 5 s. Zmiana rezystancji dla 1 %: ±(1,0 % + 0,05 Ω).

## Na płytce

Wałek EC11 jest metalowy i wychodzi z obudowy. 100 Ω ogranicza prąd udaru ESD zanim dojdzie do GPIO. Razem z C18–C20 (10 nF) daje filtr. Przy samym RC stała to 1 µs. Z pull-upem jest dłuższa. 100 nF w tym miejscu wydłużało filtr do czasu porównywalnego z okresem odpytywania, dlatego kondensator został 10 nF.

Prąd przez 100 Ω przy 3,3 V to 33 mA w zwarciu, moc 0,1 W chwilowo, powyżej 62,5 mW. To jest udar, nie praca ciągła. W pracy ciągłej styk enkodera ciągnie pull-up, mikroampery albo ułamek miliampera.

TCR ±100 ppm/°C. Na filtrze ESD procent rezystancji nie jest krytyczny.
