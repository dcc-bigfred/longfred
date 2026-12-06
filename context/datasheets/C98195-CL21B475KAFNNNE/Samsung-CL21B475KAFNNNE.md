# CL21B475KAFNNNE

Kondensator MLCC 4,7 µF, 25 V, X7R, ±10 %, 0805. Na longfred-v1a to **C4** na `/VIN_LDO` i **C34** na VCOMH szkła OLED.


Producent: Samsung Electro-Mechanics. Numer fabryczny: **CL21B475KAFNNNE**. LCSC: [C98195](https://www.lcsc.com/product-detail/C98195.html).

- Katalog MLCC Samsunga z 2014 roku (84 strony, tytuł pliku MLCC_2014), ten sam PDF przy wszystkich numerach CL na LCSC. Rozdział *Part Numbering System* rozpisuje kod. Tego pełnego numeru nie ma jako wiersza w tabeli pojemności tego wydania. Polaryzacji DC dla tej sztuki katalog nie podaje.

Ta nota jest z 15 listopada 2026.

## Kod zamówienia

`CL | rozmiar | dielektryk | pojemność | tolerancja | napięcie | grubość | elektroda | produkt | sterowanie | opakowanie`

| Pole | Znak | Znaczenie |
| --- | --- | --- |
| Rozmiar | 21 | 0805, 2,0 × 1,25 mm |
| Dielektryk | B | X7R |
| Pojemność | 475 | 4,7 µF |
| Tolerancja | K | ±10 % |
| Napięcie | A | 25 V |
| Grubość | F | 1,25 mm |

Elektroda N: nikiel / miedź / bariera niklu / cyna.

X5R i X7R to klasa II. Pojemność skuteczna spada z napięciem stałym i z temperaturą. Katalog 2014 nie daje krzywej dla tego numeru. Do rachunku pętli wchodzi minimum z karty układu, który ten kondensator obsługuje. Napis na elemencie jest pojemnością nominalną.


## Wymiary

| L | 2,00 ± 0,10 mm |
| W | 1,25 ± 0,10 mm |
| T | 1,25 ± 0,10 mm |

Wiersz grubości F dla 0805.

## Na płytce

C4 jest wejściem U4. Karta NCV8177 jest mierzona przy 1,0 µF, a warunek projektu to co najmniej 0,8 µF skuteczne i ESR poniżej 0,5 Ω. 4,7 µF X7R 25 V w 0805 przy napięciu ogniwa (do 4,2 V) ma zapas napięcia 25 V i grubą elektrodę względem 1 µF w 0402.

C34 to kondensator VCOMH z rysunku pompy SSD1306, 4,7 µF X7R. Na tym pinie jest około 6 V. 25 V jest powyżej tego, X7R jest tym dielektrykiem, którego karta szkła chce.
