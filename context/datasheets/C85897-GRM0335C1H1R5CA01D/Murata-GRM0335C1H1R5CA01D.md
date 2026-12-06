# GRM0335C1H1R5CA01D

Kondensator MLCC 1,5 pF, 50 V, C0G, ±0,25 pF, 0201. Na longfred-v1a to **C14** i **C15**, shunty sieci CLCCL przy LNA_IN.

Producent: Murata. Numer fabryczny: **GRM0335C1H1R5CA01D**. LCSC: [C85897](https://www.lcsc.com/product-detail/C85897.html).

- Katalog *Chip Multilayer Ceramic Capacitors for General Purpose*. Wiersz GRM0335C1H1R5CA01 podaje ±0,25 pF. Kod C w numerze to ta tolerancja (B byłoby ±0,1 pF, W ±0,05 pF).

Ta nota jest z 15 listopada 2026.

## Kod

| Pole | Znaczenie |
| --- | --- |
| GRM | MLCC ogólnego zastosowania |
| 03 | 0,6 × 0,3 mm, EIA 0201 |
| 3 | kod grubości |
| 5C | C0G, 0 ± 30 ppm/°C, −55 °C do 125 °C |
| 1H | 50 V |
| 1R5 | 1,5 pF |
| C | ±0,25 pF |
| A01 | kod kontrolny |
| D | rolka |

Zakres temperatury C0G w katalogu Muraty to −55 °C do 125 °C. Pojemność klasy I przy 1,5 pF nie jest funkcją napięcia 3,3 V.

## Na płytce

Checklist Espressifa: shunty 1,2–1,8 pF, obudowa 0201, jak najbliżej pinu 1. 1,5 pF ± 0,25 pF mieści się w 1,2–1,8 pF także na skraju tolerancji (1,25 pF i 1,75 pF). C16, trzeci shunt, jest DNP i służy do dostrojenia.

Montaż tej pozycji na JLCPCB jest Standard, bo 0201. Zamiana na 0402 zmienia indukcyjność pętli i wypada z sieci, którą Espressif liczył na 0201.

Napięcie 50 V jest parametrem dielektryka. Na nodze RF napięcie w.cz. jest daleko poniżej.
