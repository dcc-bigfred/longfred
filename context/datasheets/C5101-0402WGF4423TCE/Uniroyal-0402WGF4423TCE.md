# 0402WGF4423TCE

Rezystor grubowarstwowy 442 kΩ, 1 %, 0402. Na longfred-v1a: **R7** w dzielniku ogniwa, **RT2** w dzielniku NTC, **R43** jako IREF szkła OLED, **R51** w bazie Q4.

Wartość: **442 kΩ**.

Producent: Uni-Royal (marki RoyalOhm i UniOhm). Numer fabryczny: **0402WGF4423TCE**. LCSC: [C5101](https://www.lcsc.com/product-detail/C5101.html).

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

Ten sam numer w czterech miejscach, bo tak wychodzi E96 i magazyn.

R7 z R8 (160 kΩ) dzieli `/BAT_CELL` na ADC. 442 kΩ od ogniwa ogranicza prąd dzielnika do około 10 µA przy 4,2 V.

RT2 leży równolegle z NTC, od TS do masy. Wyliczone E96 pod B3435 to 422 kΩ; 442 kΩ przesuwa okno i zostaje w 0–45 °C. Liczby są w [charging.md](../../plans/charging.md).

R43 to rezystor IREF szkła. Karta szkła chce 390 kΩ i prąd IREF poniżej 12,5 µA. 442 kΩ ten prąd obniża.

R51 prowadzi `/STAT` na bazę Q4. Przy 5 V prąd bazy to około 10 µA.

Moc wszędzie jest poniżej 0,1 mW.
