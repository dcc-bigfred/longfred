# 0402WGF1002TCE

Rezystor grubowarstwowy 10 kΩ, 1 %, 0402. Na longfred-v1a trzynaście sztuk: **R19, R20, R22, R29, R32, R38, R40–R42, R44, R45, R48, R49**.

Wartość: **10 kΩ**.

Producent: Uni-Royal (marki RoyalOhm i UniOhm). Numer fabryczny: **0402WGF1002TCE**. LCSC: [C25744](https://www.lcsc.com/product-detail/C25744.html).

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

| Ref | Rola |
| --- | --- |
| R19 | pull-up `/EN` z C11, stała czasowa startu |
| R20 | przy BOOT |
| R22 | pull-up `/MCP_INTA` |
| R29 | pull-up HOLD# flasha |
| R32 | pull-up GPIO8, Joint Download Boot |
| R38 | pull-up nINT ładowarki |
| R40, R41 | odczep CC1/CC2 na ADC |
| R42 | pull-up EStop, GPIO15 |
| R44, R45 | pull-up CS# i RES# przy J10 |
| R48 | `/STAT` na bazę Q2 |
| R49 | `/REGN` na `/STAT` |

Przy 3,3 V i linii na masie moc to 1,1 mW. Przy 5 V na CC przez R40/R41 prąd idzie głównie w Rd 5,1 kΩ, nie w te 10 kΩ. Napięcie pracy 50 V obejmuje oba przypadki.

GPIO8 bez R32 nie ma sprzętowej jedynki pod Joint Download Boot. HOLD# bez R29 może wpaść w HOLD przy starcie Quad.
