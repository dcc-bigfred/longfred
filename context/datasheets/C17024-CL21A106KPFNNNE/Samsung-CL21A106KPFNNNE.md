# CL21A106KPFNNNE

Kondensator MLCC 10 µF, 10 V, X5R, ±10 %, 0805. Na longfred-v1a to **C3** (BAT przy U3) i **C5** (bulk +3V3 przy VDDA ESP32).


Producent: Samsung Electro-Mechanics. Numer fabryczny: **CL21A106KPFNNNE**. LCSC: [C17024](https://www.lcsc.com/product-detail/C17024.html).

- Katalog MLCC Samsunga z 2014 roku (84 strony, tytuł pliku MLCC_2014), ten sam PDF przy wszystkich numerach CL na LCSC. Rozdział *Part Numbering System* rozpisuje kod. Tego pełnego numeru nie ma jako wiersza w tabeli pojemności tego wydania. Polaryzacji DC dla tej sztuki katalog nie podaje.

Ta nota jest z 15 listopada 2026.

## Kod zamówienia

`CL | rozmiar | dielektryk | pojemność | tolerancja | napięcie | grubość | elektroda | produkt | sterowanie | opakowanie`

| Pole | Znak | Znaczenie |
| --- | --- | --- |
| Rozmiar | 21 | 0805, 2,0 × 1,25 mm |
| Dielektryk | A | X5R |
| Pojemność | 106 | 10 µF |
| Tolerancja | K | ±10 % |
| Napięcie | P | 10 V |
| Grubość | F | 1,25 mm |

Elektroda N: nikiel / miedź / bariera niklu / cyna.

X5R i X7R to klasa II. Pojemność skuteczna spada z napięciem stałym i z temperaturą. Katalog 2014 nie daje krzywej dla tego numeru. Do rachunku pętli wchodzi minimum z karty układu, który ten kondensator obsługuje. Napis na elemencie jest pojemnością nominalną.


## Wymiary

| L | 2,00 ± 0,10 mm |
| W | 1,25 ± 0,10 mm |
| T | 1,25 ± 0,10 mm |

Wiersz grubości F dla 0805 w tabeli wymiarów.

## Na płytce

C3 to kondensator BAT z karty SGM41511 (tam 10 µF). Napięcie ogniwa do 4,2 V przy nominale 10 V.

C5 to 10 µF na szynie 3,3 V, którego checklista ESP32-C6 chce przy VDDA, bo przy nadawaniu prąd skacze. X5R 10 µF / 10 V w 0805 przy 3,3 V zostaje pojemnością, której 1 µF w 0402 nie zastąpi. Dokładnego procentu z krzywej DC ten katalog nie podaje.
