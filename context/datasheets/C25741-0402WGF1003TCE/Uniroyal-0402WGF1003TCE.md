# 0402WGF1003TCE

Rezystor grubowarstwowy 100 kΩ, 1 %, 0402. Na longfred-v1a to **R36** (PSEL do REGN) i **R50** (baza Q3 z `/REGN`).

Wartość: **100 kΩ**.

Producent: Uni-Royal (marki RoyalOhm i UniOhm). Numer fabryczny: **0402WGF1003TCE**. LCSC: [C25741](https://www.lcsc.com/product-detail/C25741.html).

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

R36 trzyma PSEL w stanie wysokim względem masy logicznej pinu, bo drugi koniec jest na REGN (około 4,5–5 V). Karta SGM41511: PSEL wysoki to limit wejścia 500 mA. Prąd przez 100 kΩ to około 50 µA, moc 0,25 mW.

R50 podaje bazę Q3 z REGN, słabo, tak żeby Q4 mógł ją zdjąć, gdy `/STAT` jest wysoko. Ten sam numer co R36, żeby nie dokładać wartości.

Napięcie pracy 50 V jest powyżej REGN.
