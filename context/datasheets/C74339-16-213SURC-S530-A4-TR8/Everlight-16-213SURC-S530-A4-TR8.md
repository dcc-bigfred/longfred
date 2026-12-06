# 16-213SURC/S530-A4/TR8

LED czerwona, obudowa 0402, soczewka bezbarwna. Na longfred-v1a to **D2**, dioda STAT ładowarki. Anoda na REGN, katoda przez R6 2,2 kΩ na pin STAT.

Producent: Everlight. Numer fabryczny: **16-213SURC/S530-A4/TR8**. LCSC: [C74339](https://www.lcsc.com/product-detail/C74339.html).

- Link datasheetu na LCSC dla tego numeru zwraca pusty podgląd (stan na 15 listopada 2026). Liczby poniżej są atrybutami karty produktu LCSC, nie tabelą z PDF producenta. PDF Everlight pod typowymi ścieżkami plików zwraca 404.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

STAT ściąga katodę w dół, gdy układ ładuje. REGN to typowo 4,5–5 V. Przy Vf z przedziału 1,7–2,4 V i R6 = 2,2 kΩ prąd wychodzi około (4,7 − 2,0) / 2200 ≈ 1,2 mA. Punkt pomiaru jasności w atrybucie to 20 mA. Na płytce dioda jest wskaźnikiem, około piętnastu razy słabiej niż ten punkt.

Moc z atrybutu to 60 mW. Przy 1,2 mA i 2 V strata jest około 2,4 mW.

D3, dwukolorowa 3 mm, jest osobnym wskaźnikiem na spodzie. D2 zostaje na wierzchu, przy U3.

## Atrybuty z karty LCSC

| Wielkość | Wartość |
| --- | --- |
| Obudowa | 0402 |
| Barwa | czerwona |
| Soczewka | bezbarwna |
| Długość fali dominującej | 624 nm |
| Długość fali szczytowej | 632 nm |
| Vf | 1,7 V do 2,4 V |
| Prąd punktu pomiaru | 20 mA |
| Jasność | 36 mcd do 50 mcd |
| Kąt | 120° |
| Moc | 60 mW |
| Praca | −40 °C do +85 °C |

Obrys 0402 (1,0 × 0,5 mm) jest w footprintcie. Wysokości korpusu ten rekord LCSC nie podaje.

Polaryzacja: anoda i katoda według symbolu `Device:LED` na schemacie. Zamiana gasi diodę, bo STAT umie tylko ściągać w dół.
