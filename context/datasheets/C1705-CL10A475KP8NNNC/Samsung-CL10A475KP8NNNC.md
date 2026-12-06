# CL10A475KP8NNNC

Kondensator MLCC 4,7 µF, 10 V, X5R, ±10 %, 0603. Na longfred-v1a to **C23** (REGN przy U3) i **C32** (VBAT szkła OLED, pin 6).


Producent: Samsung Electro-Mechanics. Numer fabryczny: **CL10A475KP8NNNC**. LCSC: [C1705](https://www.lcsc.com/product-detail/C1705.html).

- Katalog MLCC Samsunga z 2014 roku (84 strony, tytuł pliku MLCC_2014), ten sam PDF przy wszystkich numerach CL na LCSC. Rozdział *Part Numbering System* rozpisuje kod. Tego pełnego numeru nie ma jako wiersza w tabeli pojemności tego wydania. Polaryzacji DC dla tej sztuki katalog nie podaje.

Ta nota jest z 15 listopada 2026.

## Kod zamówienia

`CL | rozmiar | dielektryk | pojemność | tolerancja | napięcie | grubość | elektroda | produkt | sterowanie | opakowanie`

| Pole | Znak | Znaczenie |
| --- | --- | --- |
| Rozmiar | 10 | 0603, 1,6 × 0,8 mm |
| Dielektryk | A | X5R |
| Pojemność | 475 | 4,7 µF |
| Tolerancja | K | ±10 % |
| Napięcie | P | 10 V |
| Grubość | 8 | 0,80 mm |

Elektroda N: nikiel / miedź / bariera niklu / cyna.

X5R i X7R to klasa II. Pojemność skuteczna spada z napięciem stałym i z temperaturą. Katalog 2014 nie daje krzywej dla tego numeru. Do rachunku pętli wchodzi minimum z karty układu, który ten kondensator obsługuje. Napis na elemencie jest pojemnością nominalną.


## Wymiary

| L | 1,60 ± 0,10 mm |
| W | 0,80 ± 0,10 mm |
| T | 0,80 ± 0,10 mm |

Wiersz grubości 8 dla 0603.

## Na płytce

C23: karta SGM41511 chce 4,7 µF na 10 V między REGN a masę, blisko pinu 22. Ten numer jest dokładnie tą wartością i tym napięciem. REGN to 4,5–5 V, nominalne 10 V jest nad tym z zapasem jednego razu. X5R przy 5 V w 0603 traci pojemność; 4,7 µF napisu jest tym, co karta wpisuje wprost.

C32: rysunek pompy szkła chce 1 µF na VBAT. Na płytce jest 4,7 µF, bo `VIN_LDO` idzie przez całą płytkę, nie jest lokalnym pinem. Napięcie do 4,2 V, nominalne 10 V. Dolna granica VBAT szkła to 3,5 V, nie parametr tego kondensatora.
