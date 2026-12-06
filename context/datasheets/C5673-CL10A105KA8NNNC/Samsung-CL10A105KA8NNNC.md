# CL10A105KA8NNNC

Kondensator MLCC 1 µF, 25 V, X5R, ±10 %, 0603. Na longfred-v1a sześć sztuk: **C2** na VBUS przy U3 oraz **C29, C30, C31, C33, C36** przy pompie szkła OLED.


Producent: Samsung Electro-Mechanics. Numer fabryczny: **CL10A105KA8NNNC**. LCSC: [C5673](https://www.lcsc.com/product-detail/C5673.html).

- Katalog MLCC Samsunga z 2014 roku (84 strony, tytuł pliku MLCC_2014), ten sam PDF przy wszystkich numerach CL na LCSC. Rozdział *Part Numbering System* rozpisuje kod. Tego pełnego numeru nie ma jako wiersza w tabeli pojemności tego wydania. Polaryzacji DC dla tej sztuki katalog nie podaje.

Ta nota jest z 15 listopada 2026.

## Kod zamówienia

`CL | rozmiar | dielektryk | pojemność | tolerancja | napięcie | grubość | elektroda | produkt | sterowanie | opakowanie`

| Pole | Znak | Znaczenie |
| --- | --- | --- |
| Rozmiar | 10 | 0603, 1,6 × 0,8 mm |
| Dielektryk | A | X5R |
| Pojemność | 105 | 1 µF |
| Tolerancja | K | ±10 % |
| Napięcie | A | 25 V |
| Grubość | 8 | 0,80 mm |

Elektroda N: nikiel / miedź / bariera niklu / cyna.

X5R i X7R to klasa II. Pojemność skuteczna spada z napięciem stałym i z temperaturą. Katalog 2014 nie daje krzywej dla tego numeru. Do rachunku pętli wchodzi minimum z karty układu, który ten kondensator obsługuje. Napis na elemencie jest pojemnością nominalną.


## Wymiary

| L | 1,60 ± 0,10 mm |
| W | 0,80 ± 0,10 mm |
| T | 0,80 ± 0,10 mm |

## Na płytce

C2: karta SGM41511 chce 1 µF na VBUS, przy pinie 24. 1 µF / 25 V w 0402 praktycznie nie istnieje jako X7R/X5R o użytecznej pojemności, stąd 0603. VBUS to 5 V.

Przy J10: C33 to 1 µF na VDD szkła, C29 i C30 to kondensatory latające pompy, C31 i C36 dają razem 2 µF na VCC pompy (karta szkła chce 2,2 µF). VCC pompy to około 7,25 V. Nominalne 25 V jest powyżej 7,5 V z karty szkła. X5R przy 7 V w 0603 traci część pojemności; dwa równolegle na VCC są odpowiedzią na 2,2 µF z rysunku.
