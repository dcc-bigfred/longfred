# 003 — Plan schematu i rozmieszczenia v1b

Data: 2026-11-22, przejście na 6 warstw 2026-12-03 (§0.2, [007](007-six-layers.md)). Wejście: [002-changes.md](002-changes.md). Ten dokument mówi, gdzie na płytce ma stać każdy element i którędy idą wiązki sygnałów między strefami. Rozmieszczenie wpłynęło na schemat — zmiany są już w 002 (§0).

Źródła położeń: `boards/longfred-v1a/longfred-v1a.kicad_pcb` (pozycje elementów, które obudowa trzyma na stałe), `mechanical/longfred-v1a/build_case.py` (otwory w obudowie), rysunek gniazda Foxconn C2761501 (`context/datasheets/C2761501-UB1112C-4K1-4F/`). Współrzędne w układzie KiCad v1a, w mm: płytka x 22,0–166,1, y 24,3–59,3; „góra” to y = 24,3. Pozycje z §2 są **orientacyjne (±3–5 mm)** — do potwierdzenia DRC i modelem 3D.

## 0. Stan po review 2026-11-22

002 jest gotowe do rysowania schematu. Zmiany wniesione do 002 po przymiarce do płytki:

| # | Zmiana | Gdzie w 002 |
|---|---|---|
| 1 | **C56 4,7 µF** (C1705) na `/3V3_LDO` przy U4.1 — Q5 odcinał C5 od wyjścia LDO; NCV8177 wymaga ≥ 0,8 µF efektywnie na OUT | §3.1, §3.1.1, §6, §6.2 |
| 2 | **J9 usunięty** — jego piny leżały w obrysie gniazda portu rozszerzeń. Obrót J9 o 180° i port po lewej stronie zostają jako eksperymenty | §4.0, §4.0.1, §6 |
| 3 | **Mapa pinów pod wiązki** — każdy bok obudowy MCU obsługuje jedną stronę płytki; z boku z kwarcem, USB1 i przetwornicą rdzenia zeszły EStop, MCP_INTA, CHG_INT | §3.4, §3.5 |
| 4 | Gniazdo na **F.Cu**, nie B.Cu (B.Cu to lico z przyciskami); MCU nie przy gnieździe, tylko na x ≈ 84–100; USB1 „rejestry EHCI, transfery PTD”; nazwy C12/R61/D5 w układzie narastania; cel narastania 2–5 ms | §3, §3.1, §4.0, §6.1, §7 |
| 5 | Dodatki: **C65 10 µF przy MCU**, **C61 10 µF na wejściu TPS2553**, **C68/C69 1 nF na CC ADC** (R40/R41 przy MCU) — wszystkie z pozycji BOM, które już są | §3.1, §5.1, §6 |
| 6 | Gniazdo Foxconn C2761501: rysunek, footprint `JLC-MCP:USB-C-SMD_UB1112C-4K1-4F` i model `UB1112C-4K1-4F.step` (§2.12). Otwory sygnałowe we footprincie Ø 1,00 mm, na rysunku Ø 0,92 mm | §4.0, §6.2 |

### 0.1 Zmiany po pre-review 1 ([004](004-pre-review-1.md), 2026-11-22)

| # | Zmiana | Gdzie |
|---|---|---|
| 1 | **Para USB1 (W1) na y ≈ 26,5–28, nad otworami joysticka** — stary korytarz y 30,5–32 przechodził przez obrys Y1 | §2.8, §3 |
| 2 | U2 o 2 mm niżej (y 38–48) — reguła ≥ 5 mm od L5 | §2.5 |
| 3 | J2 na JST PH 3-pin (większy footprint), ochrona polaryzacji Q6/Q7 przy J2/J12 | §2.1, 002 §1.2–§1.3 |
| 4 | USB0 D+/D− z J1 do pinów 97/98 (W10), D6/D7 na CC, dzielnik R70/R71 przy pinie 78 | §2.1, §3, 002 §3.6 |
| 5 | C70 100 µF polimer przy J11; D5 Schottky | §2.2, §2.12 |
| 6 | Pas 5 V na In2 ≥ 2,5 mm (41 mΩ przy 15,2 µm); reguły dla B.Cu nad dzieloną In2 — **zastąpione przez §0.2 (6 warstw)** | §3 |

### 0.2 Przejście na 6 warstw ([007](007-six-layers.md), 2026-12-03)

| # | Zmiana | Gdzie |
|---|---|---|
| 1 | **6 warstw:** F.Cu – In1 GND – In2 zasilanie – **In3 sygnały wolne** – **In4 GND** – B.Cu. B.Cu odnosi się do In4, nie do dzielonej In2 | §3, 002 §5.5 |
| 2 | **Na In2 tylko zasilanie**: W6, `/USB_A_5V` (detekcja) i odczep `/VBUS` → R70 schodzą na In3 | §3 |
| 3 | **In3 dla długich linii:** W3, prawa gałąź W4 (bez SCK/MOSI przy SLEW = 1), W6, W9, RESETN, `/LN_*` | §3, 007 §4 |
| 4 | Pas 5 V na In2 **≥ 4 mm** (~25 mΩ) | §3, 005 |
| 5 | Para W1 wraca na F.Cu bez przelotek — w pliku z 2026-12-01 szła ~60 mm po B.Cu z 8–9 przelotkami (007 §1) | §3 |
| 6 | SW17, R56 i J14 mają być w obrysie — w pliku z 2026-12-01 leżą poza płytką (007 §1) | §2.8, §3 |

Zostaje jako zalecenie, bo zmienia obudowę: **SW17 bliżej MCU** przy projektowaniu nowej obudowy (otwór w dolnej skorupie i tak się zmienia pod USB-A). RESETN (pin 32) leży między kwarcem a USB1, a dziś przycisk jest na x = 38,9 — 55 mm linii od elementu dostępnego szpilką. Jeśli SW17 zostaje: R56 1 kΩ przy SW17, C11 przy pinie (§2.8).

Otwarte, ale nie blokuje schematu: symbol i footprint LPC55S69 (część pracy nad schematem), UM11126 (firmware), wysokość nóżek gniazda pod szkłem OLED w modelu 3D (§2.12).

## 1. Strony i strefy

**F.Cu = strona elektroniki** (dolna skorupa, ~16 mm miejsca). **B.Cu = lico** (przyciski, enkoder, joystick, szkło OLED; do dachu 4,5 mm). Nowe elementy idą na F.Cu. Na B.Cu zostaje to, co było (U5, układ diody stanu, przyciski).

Elementy, których położenie trzyma obudowa (nie przesuwać bez zmiany `build_case.py`): J1, SW1–SW14, D3, J6 (joystick), H3 (dźwignia DIR), SW15 (enkoder, oś 128,15/42,0), szkło OLED i szczelina na taśmę (x 139,6–141,1, y 32,5–51,2), H1, H4, SW17.

```
 y=24,3 ┌──────────────────────────────────────── korytarz USB HS (y≈27), F.Cu ────────────────────────────────────┐
        │ J1  D1  U3 L4  │ U4 C56 Q5 │ U9 L6 FB2 │ U2 │ L5┐ U1 ┌Y1 │TC2030│ H3   J7 │  SW15 (enkoder)  │▌ J10 │ D4  J11 ▶ dongle
        │ J2 RT3 J3      │           │ 5 V→In2 ══╪════╪════════════╪══════╪══ 5 V (In2) ════════════════╪══════╪═► U10 │
        │ (strefa przetwornic)       │ J5   TP1–3 │  pod U1: SW1–SW3 na B.Cu │ J8  U6 │ SW12 EStop  H1    │      │
 y=59,3 └────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
        x=22             50          58          70   76  84            100           117                 139  141    150      166
```

Zasada EMC, z której wynika podział: **przetwornice (buck U3, boost U9) w jednej strefie na lewym końcu**, przy ogniwie i porcie ładowania; **MCU z kwarcem i PHY w środku**; **antena (dongle) na prawym końcu**, 90+ mm od węzłów SW. Między strefą przetwornic a anteną przechodzi tylko filtrowana piątka (DC) na In2 i para USB nad ciągłą masą.

### 1.1 Orientacja MCU i boki obudowy

**U1 obrócony tak, że bok z pinami 26–50 patrzy na górną krawędź płytki (y = 24,3), pin 26 po prawej, pin 1 w prawym dolnym narożniku.** Każdy bok obsługuje jedną stronę płytki (002 §3.5):

| Bok | Piny | Patrzy na | Co wychodzi | Wiązka |
|---|---|---|---|---|
| górny | 26 (prawo) … 50 (lewo) | górną krawędź | kwarc 28–29 (prawy narożnik), RESETN 32, USB1 33–38 (środek), VDD_PMU 39, przetwornica 45–51 (lewy narożnik). Piny 26, 27, 30, 31, 40–43 wolne | W1 USB |
| lewy | 51 (góra) … 75 (dół) | flash i strefę przetwornic | flash 59–62, OC 65, I²C z przerwaniami 70–73 | W2 flash, W3 I²C lewa, W6 port |
| dolny | 76 (lewo) … 100 (prawo) | dolną krawędź | EN portu 80 (lewy narożnik), ekran 83–91, ISP 88, UART 92/94 | W4 wyświetlacz, W6 port, W8 serwis |
| prawy | 1 (dół) … 25 (góra) | TC2030, U6, enkoder, EStop | EStop 1, enkoder 7–9, SWD 12/13, SWO 21, ADC 22–24 | W5 enkoder+EStop, W7 SWD, W9 ADC |

## 2. Elementy — według stref, od lewego końca

W każdej grupie pierwszy wiersz to **kotwica** (element, wokół którego grupa się układa). Pozostałe wiersze są posortowane według dopuszczalnej odległości od kotwicy, od najbliższego. Oznaczenia nowych elementów są propozycją — po adnotacji KiCad mogą się zmienić, liczy się rola.

### 2.1 Port ładowania i ładowarka (zostaje z v1a) — x 22–56

| Ref | Element | Odległość od kotwicy | Miejsce | EMC | Praktyka |
|---|---|---|---|---|---|
| **J1** | USB-C, port ładowania | kotwica | F.Cu, lewa krawędź, x 25,8, y 41 | Obudowa na GND, ≥ 2 przelotki na zaczep, przy krawędzi — pierwsza droga wyładowania z kabla | Wycięcie w dolnej skorupie już jest |
| D1 | USBLC6, VBUS + D+/D− (USB0) | ≤ 3 mm od pinów D+/D−/VBUS J1 | F.Cu, między J1 a resztą | Klampa przed wszystkim innym; przelotka GND przy pinie 2 | A6/B6 i A7/B7 zwarte parami przy złączu |
| D6, D7 | ESD CC1/CC2, D5V0L1B2S9-7 (SOD-923) | ≤ 2 mm od pinów CC J1 | F.Cu, przy J1 | Przelotka GND przy każdej | — |
| R70, R71 | dzielnik 100 k / 150 k `/VBUS` → PIO0_22 | R71 i węzeł ≤ 3 mm od pinu 78 | F.Cu, lewy dolny narożnik U1 | Długo idzie `/VBUS`, węzeł wysokoimpedancyjny krótki przy MCU | — |
| R1, R2 | Rd 5,1 kΩ | ≤ 3 mm od J1 | F.Cu przy D1 | Krótka gałąź CC | — |
| FB1, C1 | ferryt + 100 nF na VBUS | ≤ 5 mm od J1 | F.Cu | Zatrzymuje przewodzony szum bucka przed kablem (kabel = antena) | — |
| C2 | 1 µF przy U3.24 | ≤ 1 mm od U3.24 | F.Cu | — | — |
| **U3** | SGM41511 | ~20 mm od J1 | F.Cu, x ~46, y ~43 | Pętla wejściowa PMID (C21) bez przelotek; węzeł SW krótki | Termika: TREG 80 °C |
| C21 | 22 µF PMID | ≤ 1 mm od U3.23 | F.Cu | Pętla gorąca bucka | — |
| C24, L4 | BTST, dławik 1 µH | ≤ 2 mm od U3.19–21 | F.Cu | Węzeł SW najmniejszy możliwy; pod nim tylko GND | — |
| C22, C25 | 22 µF SYS | ≤ 3 mm od L4/U3.15–16 | F.Cu | Masa przy masie U3 i C21 | Stąd startuje `/SYS` do boosta (§2.3) |
| C23, C3, R36 | REGN, BAT, PSEL | ≤ 3 mm od U3 | F.Cu | — | — |
| R38 | pull-up nINT | ≤ 5 mm od U3.7 | F.Cu | — | `/CHG_INT` idzie wiązką W3 do pinu 70 |
| J2 | ogniwo, **JST PH 3-pin S3B-PH-SM4-TB** (9,9 × 8,6 × 5,5 mm) | ~25 mm | F.Cu, x ~26,5, y ~53 — większe niż PicoBlade: **sprawdzić miejsce przy J1, H4 i krawędzi** | Ścieżki J2→U3.BAT i `/BAT_N` szerokie (do ~1,3 A) | Przewody ogniwa w lewej połowie obudowy |
| Q6, Q7, R68, R69 | ochrona polaryzacji (002 §1.3) | ≤ 10 mm od J2 i J12 | F.Cu, między J2/J12 a U3 | Pętla `/BAT_N` → Q6 → GND krótka; pole miedzi pod Q6 | Dostęp do pomiaru `/BAT_N` przy bring-upie |
| RT1, RT2, JP5, RT3, J12 | NTC; J12 = goldpin ogniwa (alternatywa J2) | RT3 przy J2 | F.Cu | Klampa BAT54WS `/TS`→GND przy U3.11 | RT3 mierzy ogniwo, nie przetwornice: boost ≥ 20 mm od RT3 |
| J3, C4 | kołyska, wejście LDO | przy U4 | F.Cu, x ~52, y ~54 | Przewody skręcone | — |
| D2, R6, TP4 | dioda STAT, nQON | ≤ 10 mm od U3 | F.Cu | — | TP4 dostępny po zdjęciu dolnej skorupy |
| D3, Q2–Q4, R46–R51 | `charging-led` | bez zmian | B.Cu, x 24–32 | — | Otwór LED w obudowie |

### 2.2 Szyna 3,3 V z narastaniem — x 50–58

| Ref | Element | Odległość od kotwicy | Miejsce | EMC | Praktyka |
|---|---|---|---|---|---|
| **U4** | NCV8177 | kotwica | F.Cu, x ~52,5, y ~47,5 (jak v1a) | LDO jest filtrem między brudnym `/SYS` a +3V3 | — |
| C56 | 4,7 µF na `/3V3_LDO` | ≤ 2 mm od U4.1 | F.Cu | Stabilność LDO | — |
| C4 | 4,7 µF na `/VIN_LDO` | ≤ 2 mm od U4.4 | F.Cu | — | jest |
| Q5 | AO3401A | ≤ 5 mm od U4 | F.Cu | `/3V3_LDO` krótka — to jedyny odcinek przed PMOS | — |
| C12, R61, D5 | 1 µF G–S, 47 kΩ G–GND, BAT54WS (Schottky) | ≤ 2 mm od bramki Q5 | F.Cu | Węzeł bramki mały, z dala od `/SYS` i L4 — przesłuch na bramkę daje szpilki na +3V3 | R61 do strojenia przy bring-upie: dostęp do padu |
| C5 | 10 µF, początek +3V3 | ≤ 2 mm od drenu Q5 | F.Cu | Stąd +3V3 wchodzi na płaszczyznę In2 | — |

### 2.3 Boost 5 V portu rozszerzeń (arkusz `usb-a`, część mocy) — x 58–70, y 44–58

Miejsce po ESP32 i torze RF.

| Ref | Element | Odległość od kotwicy | Miejsce | EMC | Praktyka |
|---|---|---|---|---|---|
| **U9** | TPS61023 | kotwica | F.Cu, x ~63, y ~50 | Węzeł SW 1 MHz w strefie przetwornic: ~95 mm od anteny, ~30 mm od kwarcu, masa powrotna w tej samej strefie co U3 | `/SYS` od C22/C25 krótka i szeroka (0,8 A szczytowo) |
| C57 | 10 µF VIN | ≤ 1 mm od VIN–GND U9 | F.Cu | Pętla gorąca VIN-C–SW–GND jak najmniejsza, bez przelotek | — |
| L6 | 1 µH WPN252010H1R0MT | ≤ 2 mm od pinu SW | F.Cu | Ekranowany; pod nim tylko GND | — |
| C58, C59 | 2× 22 µF VOUT | ≤ 2 mm od VOUT | F.Cu | Pętla wyjściowa krótka | — |
| R62, R63 | FB 750 k / 100 k | ≤ 2 mm od pinu FB | F.Cu, po stronie odwrotnej do L6 | Węzeł FB wysokoimpedancyjny — z dala od SW | — |
| R67 | 100 kΩ pull-down EN | ≤ 5 mm od U9.EN | F.Cu | — | `USB_A_EN` z pinu 80 (W6) i dalej do U10 |
| FB2 | PZ2012U221 | ≤ 5 mm od C58/C59 | F.Cu, na wyjściu strefy | **Za FB2 piątka jest już tylko DC** — długa linia do gniazda nie niesie harmonicznych SW | Stąd przelotki na In2 (W6) |
| R64 | 0 Ω 0805, pomiar prądu | na `/SYS` przed C57, ≤ 10 mm | F.Cu, przy krawędzi strefy | — | Dostęp do wylutowania i amperomierza |

Odległości termiczne: U9 ≥ 15 mm od U3, ≥ 20 mm od RT3 (002 §6.1).

### 2.4 Ekspander przycisków U5 — B.Cu, x 55–68, y 25–35

| Ref | Element | Odległość od kotwicy | Miejsce | EMC | Praktyka |
|---|---|---|---|---|---|
| **U5** | TCA9555 | kotwica | B.Cu, x ~61, y ~30 (jak v1a) | — | Na końcu wiązki W3 (I²C + MCP_INTA) |
| C26 | 100 nF | ≤ 1 mm od VCC U5 | B.Cu | — | — |
| RN1–RN4 | macierze 4× 1 kΩ (C25726) | ≤ 3 mm od pinów P0x/P1x | B.Cu | Rezystor przy układzie: ogranicza prąd do diody ochronnej. Ścieżka od przycisku to strona „brudna” | — |

### 2.5 Flash U2 — x 76–84, y 36–46

| Ref | Element | Odległość od kotwicy | Miejsce | EMC | Praktyka |
|---|---|---|---|---|---|
| **U2** | GD25Q64ESIGR | kotwica, ≤ 15 mm od pinów 59–62 | F.Cu, na lewo od MCU, **x 76–84, y 38–48** (o 2 mm niżej, decyzja 2026-11-22 — przy y 36 było ~3 mm do L5) | HS SPI 50 Mbit/s: krótko, nad ciągłą masą; ≥ 5 mm od L5 | Cztery kolejne piny MCU → cztery równoległe ścieżki (W2); obrót U2 dobrać tak, żeby się nie krzyżowały |
| C9 | 100 nF | ≤ 1 mm od VCC U2 | F.Cu | — | — |
| R27 | 22 Ω SCK | ≤ 2 mm od pinu 61 MCU | F.Cu | Tłumienie zbocza u źródła | — |
| R23, R24, R28 | 0 Ω CS/DO/DI | przy MCU | F.Cu | — | Miejsce na zmianę wartości |
| R29, R57 | 10 kΩ /HOLD, /WP | ≤ 3 mm od U2 | F.Cu | — | — |

### 2.6 Złącze J5 i serwis — x 70–98, y 51–58

| Ref | Element | Odległość od kotwicy | Miejsce | EMC | Praktyka |
|---|---|---|---|---|---|
| **J5** | 2×5 goldpin (e-ink, Waveshare kablem), DNP | kotwica | F.Cu, x ~72–84, y ~51–57 (przeniesiony z x 122, y 30 — tam blokował korytarz USB) | Wiązka W4 z dolnego boku MCU rozchodzi się w lewo do J5 i w prawo do J10 od pinów (22 Ω na SCK/MOSI stoją w punkcie rozejścia) | Kabel do okna wyświetlacza ma zapas długości |
| TP1, TP2 | UART0 PIO0_30/29 | ≤ 15 mm od pinów 94/92 | F.Cu, pod MCU, x ~88–98, y ~54–57 | — | Dostęp po zdjęciu dolnej skorupy |
| TP3 | ISP (PIO0_5) | ≤ 10 mm od pinu 88 | F.Cu, obok TP1/TP2 | — | Zwieranie do GND przy resecie — obok padu GND |

### 2.7 MCU — zasilanie i przetwornica rdzenia — x 84–100, y 34–50

Orientacja wg §1.1. Pod U1 na B.Cu są przyciski SW1–SW3 (x 90) — **wszystkie kondensatory MCU na F.Cu**. Przelotki pod padem termicznym zakryte soldermaską od strony B.Cu.

| Ref | Element | Odległość od kotwicy | Miejsce | EMC | Praktyka |
|---|---|---|---|---|---|
| **U1** | LPC55S69JBD100K | kotwica | F.Cu, środek x ~92, y ~42 | — | — |
| pad | pad termiczny = GND | pod U1 | F.Cu | Przelotki do In1 | — |
| C48 | 47 pF C0G VBAT_DCDC | ≤ 1 mm od pinów 49–50 | F.Cu, lewy górny narożnik | Najmniejszy kondensator najbliżej pinu | — |
| C47 | 100 nF VBAT_DCDC/PMU | ≤ 1,5 mm od 49–51 | F.Cu | — | — |
| C46 | 22 µF VBAT_DCDC | ≤ 3 mm od 49–50 | F.Cu | — | — |
| L5 | 4,7 µH ekranowany (C98354) | ≤ 2 mm od LX (48) | F.Cu, **na zewnątrz lewego górnego narożnika**, x ~80–86, y ~27–33 | Pętla LX–L5–C49–VSS_DCDC (46–47) na jednej warstwie, bez przelotek (AN12325 §3.4). Pod L5 tylko GND. Najdalej od pary USB i kwarcu, jakie daje ta obudowa | — |
| C49 | 22 µF VDD_PMU | ≤ 3 mm od L5 i pinu 45 | F.Cu | Zamyka pętlę przetwornicy; ścieżka VDD_PMU 39↔45 biegnie obok wolnych pinów 40–43 | — |
| C6, C10, C39–C45 | 9× 100 nF VDD | ≤ 1 mm od pinów 15, 25, 44, 63, 69, 75, 84, 95, 100 | F.Cu | Przelotka GND przy każdym | — |
| C65 | 10 µF +3V3 | ≤ 5 mm od U1 | F.Cu | Lokalny zapas dla domeny VDD | — |
| FB4, C52, C53 | 0 Ω, 10 µF, 100 nF USB1_3V3 | ≤ 2 mm od pinu 38 | F.Cu, nad górnym bokiem, między L5 a parą USB | Zasilanie PHY nie dzieli przelotek z przetwornicą | — |
| FB3, C50, C17 | ferryt, 10 µF, 100 nF VDDA | ≤ 2 mm od pinu 16 | F.Cu, prawy bok | ADC odcięty od szumu cyfrowego i przetwornicy | — |
| C51 | 100 nF VREFP | ≤ 1 mm od pinu 17 | F.Cu | — | — |
| C54 | 100 nF USB0_3V3 | ≤ 1 mm od pinu 96 | F.Cu | — | — |
| — | XTAL32K_P (52) do GND | przy pinie | — | — | XTAL32K_N (53) NC |

### 2.8 MCU — kwarc, reset, ISP, SWD, ADC, ekran, przyciski

| Ref | Element | Odległość od kotwicy | Miejsce | EMC | Praktyka |
|---|---|---|---|---|---|
| Y1 | 16 MHz 3225 | **≤ 5 mm** od pinów 28–29 | F.Cu, **na zewnątrz prawego górnego narożnika U1**, x ~99–102,5, y ~31,5–34,5 | Pętla oscylatora krótka i symetryczna; pod kwarcem masa, bez ścieżek (AN13033 §4.2.1); ~12 mm od L5 (przeciwny narożnik); para USB ≥ 2,5 mm z masą między — **para idzie nad kwarcem na y ≈ 26,5–28** (§3, W1) | W pasie y 29,8–33,5 obok Y1: ścieżki 28/29, C11, R19, przelotka RESETN |
| C7, C8 | DNP | przy Y1 | F.Cu | — | Footprinty na wypadek pomiaru marginesu |
| C11 | 100 nF RESETN | ≤ 2 mm od pinu 32 | F.Cu | Filtr szpilek z długiej linii resetu | — |
| R19 | 10 kΩ pull-up RESETN | ≤ 3 mm od pinu 32 | F.Cu | — | — |
| R56 | 1 kΩ do SW17 | przy SW17 | F.Cu, x ~39, y ~28 | Ogranicza prąd ESD **zanim** wejdzie w długą linię | Linia resetu na In3 (007 §4), przelotka ≤ 3 mm od pinu 32 |
| R20 | 10 kΩ pull-up ISP | ≤ 5 mm od pinu 88 | F.Cu, dolny bok | — | — |
| R7, R8, C13 | dzielnik i filtr VBAT_ADC | ≤ 3 mm od pinu 23 | F.Cu, prawy bok, x ~100–104, y ~35,5–39 (pod kwarcem) | **Węzeł 117 kΩ krótki przy ADC**, długo idzie tylko niskoimpedancyjny `/BAT_CELL` | Przeniesione spod ładowarki |
| R40, R41, C68, C69 | 10 kΩ + 1 nF CC1/CC2 | ≤ 3 mm od pinów 22, 24 | F.Cu, prawy bok, obok R7/R8 | Filtr przy odbiorniku | Trzy wejścia ADC obok siebie (W9) |
| J14 | TC2030 | ≤ 10 mm od pinów 12, 13, 21 | F.Cu, na prawo od U1, x ~100,5–104, y ~40–44 | Krótkie SWD | Wersja `-NL` (bez nóżek) — otwory zabrałyby miejsce wiązkom W5/W9 |
| R33–R35, C18–C20 | 1 kΩ + 10 nF enkodera | ≤ 3 mm od pinów 7–9 | F.Cu, prawy bok, y ~44–46 | Rezystor i filtr przy odbiorniku | Przeniesione spod enkodera |
| R60, C55, R42 | 1 kΩ + 10 nF EStop, pull-up 10 kΩ | ≤ 2 mm od pinu 1 | F.Cu, prawy dolny narożnik | Wyładowanie z przycisku EStop dochodzi do pinu przez R stłumione | Pin 1 patrzy w stronę SW12 |
| R58, R59 | 22 Ω EPD_SCK/MOSI | ≤ 2 mm od pinów 89, 83 | F.Cu, dolny bok | Zbocza tłumione u źródła; taśma/kabel ekranu to antena | — |
| R17, R18 | 2,2 kΩ I²C | ≤ 10 mm od pinów 71–72 | F.Cu, lewy dolny narożnik | — | MCU w środku magistrali (U3, U5 na lewo; U6, J10, J5 na prawo/dół) |

### 2.9 Ekspander U6, dźwignia DIR, joystick — x 100–115

| Ref | Element | Odległość od kotwicy | Miejsce | EMC | Praktyka |
|---|---|---|---|---|---|
| **U6** | TCA9555 | kotwica | F.Cu, x ~105–114, y ~51,5–57,5 (z x 91,6 — tam stoi teraz MCU). Pod H3 nie: H3 zajmuje y 36,7–50,7; od otworu enkodera Ø2,75 na (116,8; 50,4) ≥ 1 mm | — | Na końcu wiązki W3 (I²C + MCP_INTA) |
| C27 | 100 nF | ≤ 1 mm od VCC U6 | F.Cu | — | — |
| RN5, RN6 | macierze 1 kΩ (joystick 5 linii + DIR 2) | ≤ 3 mm od pinów U6 | F.Cu | Rezystor przy układzie | — |
| J8 | DIR, 1×3 | ≤ 10 mm od U6 | F.Cu, x ~100–103, y ~51–56 | — | Kabel do płytki dźwigni (H3 obok) |
| C66, C67 | 1 nF DIR_FWD/REV | ≤ 2 mm od J8 | F.Cu | Kondensator przy wejściu kabla (kabel = antena dla EN 61000-4-3) | — |
| J6 | joystick | bez zmian | B.Cu, x 104, y 31,6 | Otwory NPTH Ø0,75 mm na y = 29,4 ograniczają korytarz USB od góry | 5 linii idzie z padów J6 (x ~98 i ~110) w dół do U6. **Od 2026-12-05 numeracja padów footprintu jest odwrócona między kolumnami. Linie J6 trzeba przeprowadzić na nowo ([002](002-changes.md) §6.4)** |

### 2.10 Enkoder i EStop — x 116–137

| Ref | Element | Odległość od kotwicy | Miejsce | EMC | Praktyka |
|---|---|---|---|---|---|
| **SW15** | EC11 z padami `MP` na GND | kotwica | B.Cu, bez zmian | **Zaczepy obudowy metalizowane, każdy z ≥ 2 przelotkami do In1** — wałek pod palcem idzie do masy najkrótszą drogą | — |
| J7 | równoległe złącze enkodera | bez zmian | F.Cu, x 115,8 | — | Na drodze wiązki W5 |
| SW12 | EStop | bez zmian | B.Cu, x 122,4, y 53,8 | — | Linia do pinu 1 (W5) i gałąź do U5.8 (RN) |

### 2.11 Wyświetlacz J10 — x 141–150

| Ref | Element | Odległość od kotwicy | Miejsce | EMC | Praktyka |
|---|---|---|---|---|---|
| **J10** | ZIF FH34SRJ-30S | kotwica, przy szczelinie | F.Cu, x 145–149,3, y 33,4–50,9 (jak v1a) | — | Położenie trzyma szkło i szczelina na taśmę |
| C29–C36, R43–R45 | pompa VCC, VCOMH, IREF, odsprzęganie | ≤ 5 mm od pinów J10 | F.Cu, **x 141–149** (z x 150–155 przesunięte w lewo) | VCC ~7 V z pompy: krótko, nie obok +3V3 | Od x ≈ 154,9 zaczyna się obrys gniazda |
| JP1–JP4 | wybór SPI/I²C | ≤ 10 mm od J10 | F.Cu, y 51–58 albo przy J10 | — | JP2, JP3 opuszczają górny pas (y < 32) — tam idzie para USB |

### 2.12 Port rozszerzeń — x 150–169,5

Gniazdo Foxconn UB1112C-4K1-4F, LCSC C2761501 (od 2026-11-23; nota `UB1112C-4K1-4F.md`). Symbol `longfred:UB1112C-4K1-4F` (kopia symbolu JLC z typami pinów, 2026-11-24), footprint `JLC-MCP:USB-C-SMD_UB1112C-4K1-4F`, model `UB1112C-4K1-4F.step`. Z rysunku:

- rysunek: sygnał 4× Ø 0,92 mm na 2,50 / 2,00 / 2,50 mm, zaczepy Ø 2,30 mm na ±6,57 mm i +2,71 mm ku czołu;
- oficjalny footprint ma ten rozstaw i zaczepy Ø 2,30 mm, a otwory sygnałowe Ø 1,00 mm; pady sygnałowe 1,6 mm, zaczepy 3,0 mm;
- piny symbolu: 1 VBUS, 2 D−, 3 D+, 4 GND, 5 i 6 SHELL (oba na GND);
- model `UB1112C-4K1-4F.step` jest w bibliotece JLC-MCP;
- na płytce obrót tak, żeby czoło patrzyło w +X, bez odbicia na B.Cu.

| Ref | Element | Odległość od kotwicy | Miejsce | EMC | Praktyka |
|---|---|---|---|---|---|
| **J11** | gniazdo USB-A Foxconn C2761501 | kotwica | **F.Cu**, czoło na x ≈ 169,5 (3,4 mm poza krawędzią), **rząd pinów x ≈ 156,4**, piny na y = 41,8 ± 1,0 / ± 3,5, zaczepy x ≈ 159,1, y = 41,8 ± 6,57. Dziedziniec od x ≈ 154,9, y 33,1–50,5 | Zaczepy obudowy (piny 5 i 6) do GND — pierwszy punkt dotyku przy wkładaniu dongla | Otwór ~14 × 7,5 mm w dolnej skorupie; długość korpusu 14,16 mm. Otwory sygnałowe we footprincie Ø 1,00 mm |
| D4 | USBLC6 | ≤ 3 mm od pinów 2–3 J11 | F.Cu, x ~150–154, między J10 a gniazdem | Klampa przed wszystkim; przelotka GND przy pinie 2; para przechodzi przez pady D4 bez odgałęzień | — |
| C70, C62, C63, C64 | 100 µF polimer 7343 + 2× 22 µF + 100 nF `/USB_A_5V` | ≤ 5 mm od pinu 1 J11 | F.Cu | Zapas przy wpinaniu dongla (USB 2.0: ≥ 120 µF); warunek odporności ESD wyjścia TPS2553 | C70 biegunowy; wysokość pod obrysem gniazda sprawdzić w 3D |
| U10 | TPS2553 | ≤ 10 mm od pinu 1 J11 | F.Cu, pod obrysem gniazda, y ~51–58 | Ograniczenie prądu przy złączu, które dotyka palec | — |
| R65 | 43,2 kΩ ILIM | ≤ 2 mm od pinu ILIM | F.Cu | Krótki węzeł ILIM — szum zmienia próg | — |
| C60, C61 | 100 nF + 10 µF IN | ≤ 2 mm od pinu IN | F.Cu | Lokalne źródło dla udaru | Tu kończy się piątka z In2 |
| R66 | 47 kΩ pull-up FAULT | przy U10 | F.Cu | — | `USB_A_OC` wiązką W6 do pinu 65 |

Nóżki gniazda wystają nad B.Cu o ~1,8 mm (rysunek) albo ~2,3 mm (model), pod szkłem wyświetlacza. Szkło 1,4 mm + polaryzator 0,2 mm pod dachem (z = 4,5) kończy się na z ≈ 2,9 → zapas 0,6–1,1 mm. Sprawdzić w złożeniu 3D; w razie potrzeby przyciąć nóżki po lutowaniu.

## 3. Wiązki i trasy między strefami

Każda wiązka wychodzi z jednego boku MCU (§1.1), więc jej sygnały idą obok siebie bez przecięć. Kolejność sygnałów w wiązce dopasowuje się do pinów po drugiej stronie; enkoder A/B można zamienić w firmware.

| Wiązka | Piny MCU | Od → do | Długość | Warstwa i trasa | Dlaczego |
|---|---|---|---|---|---|
| **W1 USB1_DP/DM** | 34, 35 (górny) | U1 → D4 → J11 | ~75 mm | **F.Cu, 90 Ω różnicowo, nad In1 bez przerw.** Z pinów prosto w górę do **y ≈ 26,5–28**, w prawo **nad otworami NPTH joysticka** (101,9/106,3; 29,4, Ø0,75 — ≥ 1 mm od krawędzi otworu), ~2,7 mm od górnej krawędzi płytki, przy x ≈ 150 w dół do D4 i J11 (decyzja 2026-11-22, [004](004-pre-review-1.md) §4.1 — stary korytarz y 30,5–32 przechodził przez Y1). **W pasie y 26–29 żadnych przelotek J6** | Bez przelotek i odgałęzień; łuki 45°. Przelotki GND wzdłuż pary co ~3 mm. Długość w normie USB 2.0 dla płytki; ważniejsze są ciągła masa i brak skosu |
| W2 flash | 59–62 (lewy) | U1 → U2 | ≤ 15 mm | F.Cu | Cztery kolejne piny |
| W3 I²C + przerwania | 70 CHG_INT, 71 SDA, 72 SCL, 73 MCP_INTA (lewy dolny narożnik) | w lewo do U3 i U5 (z CHG_INT); w prawo do U6, J10, J5 (z MCP_INTA) | ~110 mm całość | **In3**, odejścia do U5 (B.Cu) i U3/U6 (F.Cu) przelotkami z przelotką GND obok | Przerwanie biegnie razem z magistralą do swojego układu |
| W4 wyświetlacz | 83 MOSI, 85 DC, 86 CS, 89 SCK, 90 BUSY, 91 RST (dolny) | w lewo do J5, w prawo do J10 | ~15 / ~55 mm | F.Cu dolnym pasem; prawa gałąź (DC, CS, RST, BUSY) na **In3**, SCK/MOSI na F.Cu nad In1, a jeśli nie da się — In3 tylko przy SLEW = 0 (002 §5.4); przelotka GND obok każdej zmiany warstwy; omija H1 i otwory enkodera | 22 Ω w punkcie rozejścia przy MCU |
| W5 enkoder + EStop | 1 EStop, 7 SW, 8 B, 9 A (prawy dolny) | → J7, SW15, SW12 | ~30–40 mm | pod H3 albo dołem przez y ~51–52, potem w górę do pinów SW15 | RC przy MCU; linie od elementów pod palcem nie przechodzą przez bok USB/kwarc/przetwornica |
| W6 port rozszerzeń | 80 EN (dolny lewy), 65 OC (lewy) | ↔ U9 (lewo) i U10 (prawo) | ~30 / ~80 mm | **In3, pod pasem 5 V** (In2), wzdłuż dolnej krawędzi | Sterowanie biegnie przy linii mocy, którą steruje; In2 zostaje bez sygnałów |
| 5 V boost → U10 | — | FB2 → C60/C61 | ~90 mm | **In2**, **≥ 4 mm** szerokości, wzdłuż dolnej krawędzi obok `VIN_LDO` (v1a `oled.md`), cofnięta ≥ 1 mm od krawędzi | Za FB2 to już DC; In1 i In4 = GND nietknięte. Miedź wewnętrzna 15,2 µm: 4 mm × 90 mm ≈ 25 mΩ → ~13 mV przy 0,5 A; na gnieździe ≥ ~4,82 V (007 §6) |
| `/USB_A_5V` (pomiar) | 36 (górny) | J11 → U1 | ~75 mm | wąska, **In3**, przy W6; do pinu 36 przelotką obok U1 | Tylko detekcja VBUS_valid |
| W7 SWD | 12, 13, 21 (prawy) | → J14 | ≤ 10 mm | F.Cu | — |
| W8 serwis | 88, 92, 94 (dolny) | → TP1–TP3 | ≤ 15 mm | F.Cu | — |
| W9 ADC | 22 CC1, 23 VBAT, 24 CC2 (prawy górny) | `/BAT_CELL` od J2/U3, CC1/CC2 od D1 | ~65–70 mm | **In3**, pod MCU, z dala od L5 (rzut ≥ 5 mm) | Linie niskoimpedancyjne; dzielnik i filtry przy pinach (§2.8) |
| W10 USB0 D+/D− | 97, 98 (dolny, prawy narożnik) | J1 → D1 → R3/R4 → U1 | ~75 mm | parą, F.Cu (nad In1) albo B.Cu (nad In4); z dala od L4, L6, L5 i węzłów SW (≥ 5 mm), nie wzdłuż krawędzi; zmiana warstwy z przelotką GND obok | 12 Mb/s — bez kontroli impedancji; R3/R4 0 Ω przy MCU. `/VBUS` do R70 osobno, wąska |
| RESETN | 32 (górny) | SW17 → R56 → pin 32 | ~55 mm | **In3**, ostatnie ≤ 3 mm na F.Cu | Nie wzdłuż krawędzi, nie równolegle do W1 |
| `/SYS` | — | C22/C25 → R64 → U9 | ~15 mm | F.Cu, szeroka | Prąd ogniwa do 0,8 A |
| +3V3 | — | Q5 → wszystko | — | płaszczyzna In2 (z wypełnieniem GND tam, gdzie nie ma szyn), cofnięta ~1 mm od krawędzi | In2 bez sygnałów |
| Szew masy | — | cały obwód | — | przelotki co ≤ 5 mm, wszystkie warstwy GND (F.Cu, In1, wypełnienie In2, In4, B.Cu) | Brzeg płytki to miejsce, w które trafia wyładowanie przez szczelinę obudowy |

W1 wymaga przeniesienia J5, JP2 i JP3 z górnego pasa (y < 33) — w §2 już przeniesione — oraz pasa y 26–29 bez przelotek joysticka J6 (pady J6 są SMD na B.Cu, linie idą B.Cu w dół do U6).

**Odniesienia warstw (6 warstw, [007](007-six-layers.md) §3):** F.Cu → In1 (GND), B.Cu → In4 (GND), In3 → głównie In2 (zasilanie, 0,1088 mm). Ścieżki **In3** prowadzić nad jednym obszarem In2 albo wzdłuż szyny, którą sterują; granice +3V3 / 5 V / GND na In2 przecinać pod kątem prostym przy kondensatorze 100 nF zszywającym oba obszary. Na B.Cu zostają linie lokalne lica (przyciski → RN → U5, J6 → U6, enkoder, dioda stanu). Do 2026-12-03 (4 warstwy) B.Cu odnosił się do dzielonej In2 — ta reguła nie obowiązuje.

## 4. Do zrobienia przy rysowaniu schematu (poza 002)

- **Opisy `Wiring`/`Description`:** R7, R8, C13, R40, R41, R33–R35, C18–C20 opisać jako „przy U1”, nie przy źródle. To informacja dla layoutu, nie zmiana połączeń.
- Plik `longfred-v1b.kicad_dru`: reguły `RF_KO` i `RF` dotyczą usuniętego toru ESP — do usunięcia na etapie layoutu.

## 5. Kolejność rysowania

1. Symbol LPC55S69 (`longfred.kicad_sym`) z pinami według tab. 3 karty Rev 2.5, z przypisaniem z 002 §3.5 (wersja 2026-11-22). Symbole TPS61023, TPS2553 i FS8205A (pinout z `context/datasheets/C908265-FS8205A/FS8205A.md`).
2. `longfred-v1b.kicad_sch`: usunąć ESP, RF, AAA; U1 z zasilaniem i przetwornicą (§2.7), szyna 3,3 V z Q5 i C56 (§2.2), kwarc, reset, ISP, SWD, flash, ADC, EStop; J2 (JST PH) + J12 z ochroną polaryzacji Q6/Q7 (002 §1.3), USB0 z J1 (002 §3.6), D6/D7 na CC.
3. `usb-a.kicad_sch`: boost, FB2, klucz, gniazdo J11, D4 (§2.3, §2.12).
4. `oled.kicad_sch`: bez J9; adnotacje pinów U1.
5. `mcp-buttons.kicad_sch`, `mcp-ui.kicad_sch`: macierze 1 kΩ, 1 nF na DIR, adnotacje.
6. ERC. Potem eksport netlisty i porównanie z tabelą pinów 002 §3.5 (skryptem, jak przy v1a).
7. Footprinty: HLQFP100 z padem ~3,4 mm, EC11 z `MP`, TC2030-NL, JST PH S3B-PH-SM4-TB, C70 7343. Gniazdo J11 to Foxconn C2761501.
