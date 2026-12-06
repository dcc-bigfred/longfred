# TS010-TBW1EH8.0

Tact SPST, korpus 4,5 × 4,5 mm, wysokość 8,0 mm, wyprowadzenia gull wing, bez wsporników. Na longfred-v1a to **SW1–SW14** na B.Cu i **SW17** (EN) na F.Cu.

Producent: XYECONN (Xiamen XinYi). Numer fabryczny: **TS010-TBW1EH8.0**. Rodzina na rysunku: TS010-TBW1EHX, kolumna H = 8,0. LCSC: [C22392222](https://www.lcsc.com/product-detail/C22392222.html).

- Rysunek klienta, jedna strona, rew. A, format A4. Tekstu w warstwie PDF prawie nie ma; liczby są z rysunku i z atrybutów karty LCSC.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

Czternaście sztuk na spodzie to klawisze funkcyjne, i dwa systemowe. SW17 na wierzchu zwierze `/EN` do masy, równolegle z RC na CHIP_PU. Wysokość 8,0 mm wychodzi ponad laminat 1,6 mm w stronę, po której stoi przycisk. Na B.Cu to jest w stronę obudowy od spodu, na F.Cu w stronę licza.

Land na płytce jest szerszy niż land z rysunku H8.0. Ustalenie jest w review-6, punkt 3. Rysunek i tak zostaje źródłem obrysu części.

Siła z atrybutu LCSC: **1,8 N**. Na rysunku komórka siły jest w gram-sile, z tolerancją ±30 gf. Bazowej liczby z tego skanu nie da się oddzielić pewnie od samej tolerancji, więc do zamówienia zostaje 1,8 N.

## Wymiary z rysunku

Milimetry.

| Wielkość | Wartość |
| --- | --- |
| Korpus | 4,50 ± 0,1 × 4,50 ± 0,1 |
| Szerokość z wyprowadzeniami | 6,80 ± 0,2 |
| Wysokość zamówiona | 8,0, z sufiksu H8.0 |
| Skok | 0,20 ± 0,10 |
| Wyprowadzenia | 4 × gull wing |
| Land na rysunku | rozstaw 4,50 i 7,20, pady około 1,50 × 0,90 |

Tabela wysokości na rysunku ma kolumny 3,5 / 5,5 / 8,0. Ta część jest w kolumnie 8,0.

## Elektryka z tabeli rysunku

| Wielkość | Wartość |
| --- | --- |
| Napięcie i prąd | 12 V DC, 50 mA |
| Rezystancja styku | poniżej 100 mΩ |
| Rezystancja izolacji | powyżej 100 MΩ |
| Wytrzymałość | powyżej 250 V AC, 1 minuta |
| Układ | SPST |

Prąd 50 mA jest parametrem styku. Klawisze funkcyjne zwierają port TCA9555 do masy przez wewnętrzne 100 kΩ, czyli około 33 µA. SW17 zwierze EN do masy; prąd tam jest prądem dzielnika R19 10 kΩ z +3V3, około 0,3 mA.
