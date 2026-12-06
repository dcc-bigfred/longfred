# 0402WGF9311TCE

Rezystor grubowarstwowy 9,31 kΩ, 1 %, 0402. Na longfred-v1a to **RT1**, z REGN na pin TS ładowarki.

Wartość: **9,31 kΩ**.

Producent: Uni-Royal (marki RoyalOhm i UniOhm). Numer fabryczny: **0402WGF9311TCE**. LCSC: [C270572](https://www.lcsc.com/product-detail/C270572.html).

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

RT1 i RT2 (442 kΩ, ten sam numer co R7) ustawiają okno JEITA pod NTC pakietu. Progi układu to ułamki REGN. 9,31 kΩ jest najbliższym E96 do wyliczenia 9,38 kΩ pod B3435. Dobór pod niższe B zawęża okno, gdy trafi się B3900, i zostaje w 0–45 °C. Odwrotny dobór wypchnąłby B3435 poza specyfikację ogniwa. Wyliczenie jest w [charging.md](../../plans/charging.md).

Przy REGN 5 V prąd gałęzi to około 0,5 mA, moc na RT1 około 2,5 mW, przy 62,5 mW znamionowych. TCR ±100 ppm/°C przesuwa okno o ułamek stopnia, nie o dziesiątki.
