# X1E0000210179

Kwarc 40,000000 MHz, obudowa 3,2 × 2,5 mm, cztery pady, obciążenie 12 pF. Na longfred-v1a to **Y1**, zegar główny ESP32-C6. Piny 1 i 3 to rezonator, piny 2 i 4 to pokrywa na masę.

Producent: Seiko Epson. Rodzina: **TSX-3225**. Numer produktu: **X1E0000210179**, z dwoma cyframi opakowania na końcu. Karta zaleca kod 17, czyli 4000 sztuk na rolce. LCSC: [C255942](https://www.lcsc.com/product-detail/C255942.html).

- Karta produktu TSX-3225 40,000000 MHz, 12,0 pF, +10/−10 ppm, z PDF przy C255942. Masa typowa 17 mg.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

ESP32-C6 v1.6 nie startuje bez kwarcu 40 MHz. Ten wyrób jest na 40,000000 MHz, drganie podstawowe, CL = 12 pF.

Dwa kondensatory 15 pF (C7 przy XTAL_N, C8 przy XTAL_P) w szeregu dają 7,5 pF. Reszta do 12 pF ma przyjść z pojemności pinów, ścieżek i padów. Karta kwarcu podaje też pojemność równoległą C0 typowo 1,31 pF. Strojenie jest po pomiarze częstotliwości, nie z samej arytmetyki 15 pF.

L2, 24 nH, stoi szeregowo między pinem 3 kwarcu a pinem 39 U1. Kondensator C8 jest po stronie kwarcu.

Piny 2 i 4 są zwarte z pokrywą. Karta każe je podłączyć do masy. Symbol `Crystal_GND24` to robi. Dwupinowy symbol kwarcu położyłby XTAL na padzie ekranu.

Poziom wysterowania: minimum 10 µW, typ 100 µW, maksimum 200 µW. Powyżej 200 µW kwarc jest poza specyfikacją.

## Wymiary

Jednostki z rysunku karty, milimetry.

| Wielkość | Wartość |
| --- | --- |
| Długość | 3,2 ± 0,15 |
| Szerokość | 2,5 ± 0,15 |
| Wysokość | 0,6 maks. |
| Wyprowadzenia | cztery, na obwodzie |
| Zalecany land | 1,6 mm między osiami dłuższej pary, 2,2 mm w poprzek, pady około 1,4 × 1,15 |
| Pokrywa | piny 2 i 4 |

## Częstotliwość

| Wielkość | Min | Typ | Maks | Warunki |
| --- | --- | --- | --- | --- |
| f nom | — | 40,000000 MHz | — | podstawowa |
| Tolerancja | −10 ppm | — | +10 ppm | 25 °C |
| Stabilność | −20 ppm | — | +20 ppm | −40 °C do 85 °C |
| CL | — | 12 pF | — | |
| ESR, R1 | — | — | 40 Ω | |
| C1 | — | 4,41 fF | — | |
| L1 | — | 3,59 mH | — | |
| C0 | — | 1,31 pF | — | |
| Starzenie | −2 ppm/rok | — | +2 ppm/rok | 25 °C, pierwszy rok |
| Poziom wysterowania | 10 µW | 100 µW | 200 µW | |
| Praca, tabela specyfikacji | −40 °C | — | 85 °C | |
| Praca, maksimum absolutne T_use | −40 °C | — | 105 °C | |
| Składowanie | −40 °C | — | 125 °C | |

Zakres, w którym Epson gwarantuje ±20 ppm, kończy się na 85 °C. Maksimum absolutne pracy jest 105 °C, tyle samo co obudowa ESP32-C6. Między 85 °C a 105 °C karta nie podaje stabilności.

Profil lutowania z karty: JEDEC STD-020D.01, szczyt 260 °C, 255 °C w oknie 20–40 s.

Tolerancja ±10 ppm przy 25 °C i stabilność ±20 ppm dają razem rząd ±30 ppm w temperaturze pracy tabeli specyfikacji, plus starzenie. Dla Wi-Fi 2,4 GHz to jest wewnątrz tego, czego ESP32-C6 oczekuje od kwarcu 40 MHz; pomiar na zmontowanej płytce i tak zostaje, bo CL zależy od ścieżek.
