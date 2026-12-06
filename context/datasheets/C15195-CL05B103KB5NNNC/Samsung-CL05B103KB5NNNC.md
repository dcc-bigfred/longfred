# CL05B103KB5NNNC

Kondensator MLCC 10 nF, 50 V, X7R, ±10 %, 0402. Na longfred-v1a to **C18, C19 i C20**, do masy na liniach enkodera, za R33–R35.


Producent: Samsung Electro-Mechanics. Numer fabryczny: **CL05B103KB5NNNC**. LCSC: [C15195](https://www.lcsc.com/product-detail/C15195.html).

- Katalog MLCC Samsunga z 2014 roku (84 strony, tytuł pliku MLCC_2014), ten sam PDF przy wszystkich numerach CL na LCSC. Rozdział *Part Numbering System* rozpisuje kod. Tego pełnego numeru nie ma jako wiersza w tabeli pojemności tego wydania. Polaryzacji DC dla tej sztuki katalog nie podaje.

Ta nota jest z 15 listopada 2026.

## Kod zamówienia

`CL | rozmiar | dielektryk | pojemność | tolerancja | napięcie | grubość | elektroda | produkt | sterowanie | opakowanie`

| Pole | Znak | Znaczenie |
| --- | --- | --- |
| Rozmiar | 05 | 0402, 1,00 × 0,50 mm |
| Dielektryk | B | X7R |
| Pojemność | 103 | 10 nF |
| Tolerancja | K | ±10 % |
| Napięcie | B | 50 V |
| Grubość | 5 | 0,50 mm |

Elektroda N: nikiel / miedź / bariera niklu / cyna.

X5R i X7R to klasa II. Pojemność skuteczna spada z napięciem stałym i z temperaturą. Katalog 2014 nie daje krzywej dla tego numeru. Do rachunku pętli wchodzi minimum z karty układu, który ten kondensator obsługuje. Napis na elemencie jest pojemnością nominalną.


## Wymiary

| L | 1,00 ± 0,05 mm |
| W | 0,50 ± 0,05 mm |
| T | 0,50 ± 0,05 mm |

## Na płytce

Z 100 Ω daje τ = 1 µs na samym RC. 100 nF wydłużyłoby filtr do 10 µs i przy pull-upie jeszcze bardziej, w stronę okresu odpytywania 1 ms. Dlatego 10 nF, nie 100 nF.

10 nF X7R przy 3,3 V i nominale 50 V prawie nie traci pojemności na biasie. X7R ±15 % w temperaturze −55 °C do 125 °C jest tu zapasem wobec −40 °C do 85 °C enkodera.
