# 0402WGF1603TCE

Rezystor grubowarstwowy 160 kΩ, 1 %, 0402. Na longfred-v1a to **R8**, dolna część dzielnika `/BAT_CELL` → IO4.

Wartość: **160 kΩ**.

Producent: Uni-Royal (marki RoyalOhm i UniOhm). Numer fabryczny: **0402WGF1603TCE**. LCSC: [C25757](https://www.lcsc.com/product-detail/C25757.html).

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

R7 = 442 kΩ na górze, R8 = 160 kΩ do masy. Stosunek (442+160)/160 = 3,7625. Przy 4,2 V na ogniwie ADC widzi około 1,12 V, wewnątrz zakresu 0–3,3 V. Firmware skaluje `LONGFRED_BATTERY_FACTOR` tym stosunkiem. Tolerancja 1 % na obu rezystorach daje błąd wzmocnienia rzędu procenta, do korekty przy bring-upie.

TCR ±100 ppm/°C na obu. Wspólny dryf w tę samą stronę prawie nie rusza stosunku. Różnica dryfu ±200 ppm na 20 °C to około 0,4 % stosunku.

Moc na R8 przy 1,1 V to poniżej 10 µW.
