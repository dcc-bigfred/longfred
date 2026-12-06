# CL05A105KA5NQNC

Kondensator MLCC 1 µF, 25 V, X5R, ±10 %, 0402. Na longfred-v1a to **C11** (RC na `/EN` z R19) i **C12** (VDD_SPI).


Producent: Samsung Electro-Mechanics. Numer fabryczny: **CL05A105KA5NQNC**. LCSC: [C52923](https://www.lcsc.com/product-detail/C52923.html).

- Katalog MLCC Samsunga z 2014 roku (84 strony, tytuł pliku MLCC_2014), ten sam PDF przy wszystkich numerach CL na LCSC. Rozdział *Part Numbering System* rozpisuje kod. Tego pełnego numeru nie ma jako wiersza w tabeli pojemności tego wydania. Polaryzacji DC dla tej sztuki katalog nie podaje.

Ta nota jest z 15 listopada 2026.

## Kod zamówienia

`CL | rozmiar | dielektryk | pojemność | tolerancja | napięcie | grubość | elektroda | produkt | sterowanie | opakowanie`

| Pole | Znak | Znaczenie |
| --- | --- | --- |
| Rozmiar | 05 | 0402, 1,00 × 0,50 mm |
| Dielektryk | A | X5R |
| Pojemność | 105 | 1 µF |
| Tolerancja | K | ±10 % |
| Napięcie | A | 25 V |
| Grubość | 5 | 0,50 mm |

Elektroda N: nikiel / miedź / bariera niklu / cyna.

X5R i X7R to klasa II. Pojemność skuteczna spada z napięciem stałym i z temperaturą. Katalog 2014 nie daje krzywej dla tego numeru. Do rachunku pętli wchodzi minimum z karty układu, który ten kondensator obsługuje. Napis na elemencie jest pojemnością nominalną.


## Wymiary

| L × W × T | 1,00 × 0,50 × 0,50 mm |
| Grubość | kod 5 |

Pozycja 9 numeru to Q. W tabeli kodów produktu katalogu Q przy 0402 jest klasą tolerancji rozmiaru ±0,10 mm. Wiersz grubości „5” podaje 0,50 mm. Przy sporze tolerancji obrysu liczy się kod Q.

## Na płytce

C12 spełnia punkt checklisty ESP32-C6: przy VDD_SPI ma być 1 µF obok 100 nF (to C9 przy flashu). Napięcie szyny 3,3 V, nominalne 25 V. 1 µF X5R w 0402 przy 3,3 V traci część pojemności; checklista i tak wymienia 1 µF, więc zostaje ta obudowa, a bulk szyny jest osobno (C5, 10 µF, 0805).

C11 z R19 10 kΩ daje stałą czasu 10 ms na `/EN`. Było 100 nF. Napięcie na C11 to 3,3 V.
