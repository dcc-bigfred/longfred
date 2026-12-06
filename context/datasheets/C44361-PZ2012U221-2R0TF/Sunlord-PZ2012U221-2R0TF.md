# PZ2012U221-2R0TF

Koralik ferrytowy 0805, 220 Ω przy 100 MHz, prąd 2 A. Na longfred-v1a to **FB1**, szeregowo między VBUS gniazda a `/VBUS_FILT`. Za nim siedzą kondensatory wejścia i piny VBUS oraz VAC ładowarki.

Producent: Sunlord. Numer fabryczny: **PZ2012U221-2R0TF**. 2012 to 0805 w milimetrach (2,0 × 1,25). U to wykonanie, 221 to 220 Ω, 2R0 to 2,0 A. LCSC: [C44361](https://www.lcsc.com/product-detail/C44361.html).

- Katalog Sunlord, Multilayer Chip Ferrite Bead, seria PZ. PDF z kopii katalogu (quick-teck, ten sam układ tabeli co u producenta). Data na stopce serii WPN z tej samej firmy bywa 2016; tabela PZ poniżej jest z tego katalogu.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

IINDPM ładowarki przy PSEL wysokim to 500 mA, a sufit firmware to 1,5 A. Prąd znamionowy koralika to 2 A, DCR maksymalny 70 mΩ. Przy 500 mA spadek stały to 35 mV. Przy 1,5 A byłby 105 mV, nadal w zapasie względem progu UVLO ładowarki przy VBUS 5 V.

0402 przy tym prądzie wchodzi w nasycenie. Dlatego obudowa zostaje 0805. Ustalenie jest w review, punkt 22.

220 Ω przy 100 MHz tłumi harmoniczne bucka 1,5 MHz i śmieci USB zanim wejdą w PMID. Przy 1,5 MHz impedancja koralika jest znacznie niższa niż 220 Ω; filtr prądu stałego i niskiej częstotliwości robią kondensatory za FB1, nie sam koralik.

## Wymiary serii PZ2012

| Wielkość | Wartość |
| --- | --- |
| L | 2,0 mm (+0,3 / −0,1) |
| W | 1,25 ± 0,2 mm |
| T | 0,85 ± 0,2 mm |
| Wyprowadzenie | 0,5 ± 0,3 mm |
| Praca | −55 °C do +125 °C |

## Wiersz PZ2012U221-2R0TF

| Wielkość | Wartość |
| --- | --- |
| Impedancja | 220 Ω ± 25 % |
| Częstotliwość pomiaru | 100 MHz |
| DCR, maksimum | 0,07 Ω |
| Prąd znamionowy | 2000 mA |
| Grubość | 0,85 ± 0,2 mm |

Krzywa deratingu w katalogu obniża prąd przy wysokiej temperaturze. 2 A jest wartością w temperaturze odniesienia tabeli, nie w 125 °C.
