# CL05B104KO5NNNC

Kondensator MLCC 100 nF, 16 V, X7R, ±10 %, 0402. Na longfred-v1a dziewięć sztuk: **C1, C6, C9, C10, C13, C17, C26, C27, C35**.


Producent: Samsung Electro-Mechanics. Numer fabryczny: **CL05B104KO5NNNC**. LCSC: [C1525](https://www.lcsc.com/product-detail/C1525.html).

- Katalog MLCC Samsunga z 2014 roku (84 strony, tytuł pliku MLCC_2014), ten sam PDF przy wszystkich numerach CL na LCSC. Rozdział *Part Numbering System* rozpisuje kod. Tego pełnego numeru nie ma jako wiersza w tabeli pojemności tego wydania. Polaryzacji DC dla tej sztuki katalog nie podaje.

Ta nota jest z 15 listopada 2026.

## Kod zamówienia

`CL | rozmiar | dielektryk | pojemność | tolerancja | napięcie | grubość | elektroda | produkt | sterowanie | opakowanie`

| Pole | Znak | Znaczenie |
| --- | --- | --- |
| Rozmiar | 05 | 0402, 1,00 × 0,50 mm |
| Dielektryk | B | X7R |
| Pojemność | 104 | 100 nF |
| Tolerancja | K | ±10 % |
| Napięcie | O | 16 V |
| Grubość | 5 | 0,50 mm |

Elektroda N: nikiel / miedź / bariera niklu / cyna.

X5R i X7R to klasa II. Pojemność skuteczna spada z napięciem stałym i z temperaturą. Katalog 2014 nie daje krzywej dla tego numeru. Do rachunku pętli wchodzi minimum z karty układu, który ten kondensator obsługuje. Napis na elemencie jest pojemnością nominalną.


## Wymiary

| L | 1,00 ± 0,05 mm |
| W | 0,50 ± 0,05 mm |
| T | 0,50 ± 0,05 mm |
| BW | 0,25 ± 0,10 mm |

Wiersz grubości „5” w tabeli wymiarów katalogu, rozmiar 05.

## Na płytce

C6 przy VDDPST1, C10 przy VDDPST2, C9 przy VCC flasha (i jako 100 nF dla VDD_SPI), C17 przy VDDA1/VDDA2, C26 i C27 przy VCC ekspanderów, C13 filtr `/VBAT_ADC`, C1 na `/VBUS_FILT`, C35 przy +3V3 gniazda OLED.

100 nF X7R w 0402 przy 3,3 V traci mało pojemności względem 10 µF w tej samej obudowie. Do odsprzężenia pinu to jest właściwa wartość. Napięcie 16 V jest powyżej 3,3 V i powyżej REGN tylko tam, gdzie ten numer na REGN nie stoi. C1 jest na VBUS 5 V, nadal poniżej 16 V.
