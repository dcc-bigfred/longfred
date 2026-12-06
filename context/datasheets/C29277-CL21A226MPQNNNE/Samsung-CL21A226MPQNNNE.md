# CL21A226MPQNNNE

Kondensator MLCC 22 µF, 10 V, X5R, ±20 %, 0805. Na longfred-v1a trzy sztuki: **C21** na PMID, **C22** i **C25** na SYS.


Producent: Samsung Electro-Mechanics. Numer fabryczny: **CL21A226MPQNNNE**. LCSC: [C29277](https://www.lcsc.com/product-detail/C29277.html).

- Katalog MLCC Samsunga z 2014 roku (84 strony, tytuł pliku MLCC_2014), ten sam PDF przy wszystkich numerach CL na LCSC. Rozdział *Part Numbering System* rozpisuje kod. Tego pełnego numeru nie ma jako wiersza w tabeli pojemności tego wydania. Polaryzacji DC dla tej sztuki katalog nie podaje.

Ta nota jest z 15 listopada 2026.

## Kod zamówienia

`CL | rozmiar | dielektryk | pojemność | tolerancja | napięcie | grubość | elektroda | produkt | sterowanie | opakowanie`

| Pole | Znak | Znaczenie |
| --- | --- | --- |
| Rozmiar | 21 | 0805, 2,0 × 1,25 mm |
| Dielektryk | A | X5R |
| Pojemność | 226 | 22 µF |
| Tolerancja | M | ±20 % |
| Napięcie | P | 10 V |
| Grubość | Q | 1,25 mm |

Elektroda N: nikiel / miedź / bariera niklu / cyna.

X5R i X7R to klasa II. Pojemność skuteczna spada z napięciem stałym i z temperaturą. Katalog 2014 nie daje krzywej dla tego numeru. Do rachunku pętli wchodzi minimum z karty układu, który ten kondensator obsługuje. Napis na elemencie jest pojemnością nominalną.


## Wymiary

| L | 2,00 ± 0,15 mm |
| W | 1,25 ± 0,15 mm |
| T | 1,25 ± 0,15 mm |

Wiersz grubości Q dla 0805. Kod napięcia P to 10 V, kod tolerancji M to ±20 %.

## Na płytce

Karta SGM41511 chce 10 µF na PMID i 20 µF na SYS, blisko pinów, bez długiej pętli. Na płytce PMID ma jedno 22 µF, SYS dwa razy 22 µF.

22 µF / 10 V w 0805 przy 4 V na SYS oddaje wyraźnie mniej niż napis. Katalog 2014 nie podaje procentu. Dwa równolegle na SYS są odpowiedzią na to, że jedno 22 µF po biasie może zejść w okolice minimum pętli, a pętla jest liczona na pojemność skuteczną powyżej 20 µF. C21 na PMID jest bliżej 10 µF z karty niż 22 µF z napisu, po tym samym efekcie.

Napięcie 10 V jest powyżej 4,2 V ogniwa i powyżej 5 V na PMID przy USB. Nie jest powyżej 13,5 V, które ładowarka znosi na VBUS. PMID po RBFET przy 5 V zostaje przy 5 V.
