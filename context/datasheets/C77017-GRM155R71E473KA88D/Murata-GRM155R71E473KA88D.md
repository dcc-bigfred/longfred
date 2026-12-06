# GRM155R71E473KA88D

Kondensator MLCC 47 nF, 25 V, X7R, ±10 %, 0402. Na longfred-v1a to **C24**, bootstrap między BTST a SW ładowarki SGM41511.

Producent: Murata. Numer fabryczny: **GRM155R71E473KA88D**. LCSC: [C77017](https://www.lcsc.com/product-detail/C77017.html).

- Arkusz odniesienia GRM155R71E473KA88, 0402, X7R, 47000 pF, 25 V DC.

Ta nota jest z 15 listopada 2026.

## Wartości z arkusza

| Wielkość | Wartość |
| --- | --- |
| L | 1,0 ± 0,05 mm |
| W | 0,5 ± 0,05 mm |
| T | 0,5 ± 0,05 mm |
| e | 0,15 mm do 0,35 mm |
| g | minimum 0,3 mm |
| Dielektryk | X7R, ±15 % |
| Zakres temperatury charakterystyki | −55 °C do 125 °C, odniesienie 25 °C |
| Napięcie | 25 V DC |
| Pojemność | 47 nF ± 10 % |
| Praca | −55 °C do 125 °C |
| Montaż | reflow |
| Opakowanie D | 10 000 sztuk na rolce Ø 180 mm |

Arkusz każe uwzględnić charakterystykę napięcia stałego, gdy kondensator pracuje przy DC. Krzywe przykładowe na dalszych stronach są dla innych wartości (między innymi 0,1 µF / 50 V i 10 µF), nie dla tego 47 nF. Przy 47 nF i 25 V w 0402 bias na kilku woltach BTST–SW jest słabszy niż przy mikrofaradach w tej samej obudowie.

## Na płytce

Karta SGM41511 chce 47 nF między SW a BTST. Ten numer jest tą wartością. Napięcie BTST względem SW ma maksimum absolutne 6 V. Nominalne 25 V jest powyżej. X7R, nie C0G: 47 nF C0G w 0402 nie jest tą częścią, a karta ładowarki i tak wpisuje ceramikę 47 nF bez żądania C0G.

C24 siedzi przy pinach 19–21, pętla krótka. Węzeł SW jest gorący przy 1,5 MHz i ma zostać mały.
