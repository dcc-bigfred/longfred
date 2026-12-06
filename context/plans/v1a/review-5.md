# Review 5 — longfred-v1a i płytka złącza: gotowość do produkcji, elektronika, firmware

Przegląd schematu i PCB [longfred-v1a](../longfred-v1a/longfred-v1a/) oraz płytki pomocniczej
[connector](../longfred-v1a/connector/connector/) przed zamówieniem w JLCPCB.
Odniesienia: [001](001-requirements.md), [004](004-schematic.md), [005](005-pcb-to-production.md),
[oled.md](oled.md), [charging-led.md](charging-led.md), [review-4.md](review-4.md).

Stan plików z 2026-10-18: commit `ec39428` („Add a 3 mm bi-color charge LED…”) plus **niezatwierdzone
zmiany w `longfred-v1a.kicad_pcb`** (zapis 12:58, opis niżej). Kontrole: `kicad-cli` 10.0.6 (ERC, DRC
z przelaniem stref i bez, wszystkie poziomy ważności, parytet schemat–płytka, netlista, BOM, plik
pozycji), odczyt PCB przez `pcbnew` z Pythona, Konnect MCP (`find_shorted_nets`, `run_design_review`,
`validate_for_manufacturing`, baza części JLCPCB z 2026-10-15), symulacja ngspice obwodu diody
ładowania, przegląd firmware `longfred/crates/firmware` (commit `e9b08b8`). Wszystko na kopiach
w `/tmp`. Żaden plik projektu nie był modyfikowany.

Aktualizacja 2026-10-19, po zapisie płytki z 08:46. Punkty 1 i 6 są na płytce: R48, R49 i R51 mają
wartości i numery LCSC ze schematu, a SW15, JP1–JP4, J5, J7, J8 i pady testowe są wyłączone z BOM
i z pliku pozycji. SW15 zostaje Alps EC11, bez podmiany. DRC z 18 października nie był powtarzany;
zmiana pól i flag montażu miedzi nie rusza. Magazyn JLCPCB sprawdzony tego dnia w katalogu montażowym:
46 numerów LCSC, 112 pozycji. J1 jest USB4105-GF-A-120, C5184243 (punkt 20).

Współrzędne w mm w układzie pliku PCB, jak w [review-4.md](review-4.md).

## Werdykt

| Pytanie | Odpowiedź |
|---------|-----------|
| Czy płytka jest poprawnie połączona? | **Tak.** DRC: 0 naruszeń, 0 niepołączonych, z przelaniem stref i bez. Netlista zgodna z mapą GPIO z [004](004-schematic.md) pin po pinie, J10 zgodny z [oled.md](oled.md) §3, brak zwarć sieci |
| Czy jest poprawna elektronicznie? | **Tak.** R48, R49 i R51 mają wartości z punktu 1 na schemacie i na płytce |
| Czy pilot się uruchomi i zadziała? | **Tak.** Start, programowanie przez USB, przyciski, joystick, kierunek, enkoder i OLED 0,91" na J5 działają z obecnym firmware. Ładowanie działa samodzielnie na ustawieniach domyślnych SGM41511. Firmware wymaga zmian (punkty 13–19), z czego punkt 13 wyłącza dziś uśpienie przy słabej baterii |
| Czy nadaje się do zamówienia? | **Płytka główna: tak pod względem części.** Punkty 1–7 i 20 są zamknięte. Zostaje formularz (11) i przymiarka blaszek MTS-102 (12). Punkt 8 nie blokuje. **Płytka złącza: tak — gotowa** |

## Co się zmieniło od review-4

Zatwierdzone (commity `bf65bad`, `2467fab`, `221b0b8`, `ec39428`):

- **Podarkusz `oled`:** gniazdo ZIF J10 (Hirose FH34SRJ-30S, C324727) pod szkło ER-OLED0.96-1.3W, pompa
  ładunku (C29–C31, C34, C36), C32 na `VIN_LDO`, C33/C35 na +3V3, R43 na IREF, R44/R45, zworki JP1–JP4.
  Szczelina 1,5 × 18,1 mm w `Edge.Cuts` na (139,6–141,1; 33,1–51,2) pod taśmę.
- **Podarkusz `charging-led`:** D3 (L-115WEGW, THT, B.Cu), Q2–Q4, R46–R51.
- **J5** na schemacie ma już footprint 2×5 (review-4 #3). C26/C27 przy U5/U6 są (review-4 #4).
- **Płytka złącza** `connector`: MTS-102 (H3) i listwa J8.

Niezatwierdzone (plik PCB z 2026-10-18 12:58, względem `ec39428`):

- Obrys: narożniki z R 2 mm na **R 1 mm** we wszystkich czterech rogach, górna krawędź z y = 24,0 na
  **y = 24,3**. Płytka ma teraz **144,1 × 35,0 mm** (po lewej 34,9 mm wysokości, po prawej 35,0 mm).
- Otwory: H1 (126,2; 53,3) → (128,7; 52,3), H3 (108,9; 43,16) → (109,0; 43,7), H4 (26,8; 27,8) → (26,8; 28,3).
- J4 (u.FL) (48,5; 25,9) → (48,4; 26,5), z poprawionym torem i przelotkami GND.
- SW12 (EStop) (110,7; 54,1) → (120,0; 54,5), R42 za nim, SW14 o 0,3 mm, J8 o 0,5 mm, fiducjale FP1/FP3/FP4/FP6.

## Wyniki kontroli automatycznych

- **ERC:** 0 błędów, 4 ostrzeżenia. Trzy `lib_symbol_issues` (U1, U3, U4 bez symbolu w bibliotece
  `longfred`, review-4 #9) i jedno wykluczone `lib_symbol_mismatch` U3.
- **DRC z przelaniem stref, wszystkie poziomy:** 0 naruszeń, 0 niepołączonych. **Bez przelewania:** to samo,
  więc wypełnienia zapisane w pliku są aktualne i Gerbery z nich będą zgodne.
- **Parytet schemat–płytka:** 20 ostrzeżeń.
  - H1, H4, FP1–FP6: tylko na płytce, zamierzone.
  - **D3: `extra_footprint`**, a R46.2 i R47.2: `net_conflict` (na płytce `Net-(D3-A1)`/`Net-(D3-A2)`,
    na schemacie `Net-(R46-Pad2)`/`Net-(R47-Pad2)` z jednym pinem). Zostaje celowo: D3 jest lutowana
    ręcznie i symbol nie wchodzi do netlisty (punkt 2).
  - Q2–Q4, R46–R51: różnica pola `Description` (puste na płytce). Kosmetyka, znika po `F8`.
- **Konnect `find_shorted_nets`:** 0 zwarć.
- **Konnect `run_design_review`:** status `complete`, werdykt „NOT READY” wyłącznie z dwóch heurystyk
  „brak 100 nF na VBUS przy D1” (review-4 #12, opcjonalne). Ostrzeżenia DFM o odstępach (FP1/FP4, FP2/FP5,
  FP3/FP6, TP1/SW8, C22/TP4) to elementy po przeciwnych stronach płytki; C15/C16 to para 0201 w RF.
  Brak MPN nie blokuje, JLCPCB używa `LCSC Part #`.
- **Konnect `validate_for_manufacturing` (JLCPCB):** READY dla obu płytek. Sprawdza tylko DRC, obrys
  i reguły, nie mechanikę, BOM ani formularz.
- **Próbny BOM i plik pozycji** (stan z 18 października): bez numeru LCSC wychodziły SW15 oraz JP1–JP4.
  Na schemacie wszystkie pięć zostało wykluczonych z BOM i z pliku pozycji. Od 19 października te flagi
  są też na płytce (punkt 6). D3 nie ma w BOM ani w pliku pozycji celowo: lutowanie ręczne (punkt 2).

## Co jest poprawne

Sprawdzone na netliście i w pliku PCB w tym przeglądzie:

- **ESP32-C6 (U1):** wszystkie 40 pinów zgodne z [004](004-schematic.md) §3. GPIO8 (R32), GPIO9 (R20, bez
  kondensatora) i GPIO15 (R42) podciągnięte. CHIP_PU 10 kΩ + 1 µF. Kwarc na padach 1/3, L2 na XTAL_P.
- **Flash U2:** QSPI przez R23–R28, R29 na HOLD.
- **SGM41511 (U3):** VAC/VBUS na `VBUS_FILT`, PSEL przez R36 do REGN (500 mA), nCE (9) do GND, nPG, 8 i 10 NC,
  STAT, I2C, nINT z R38, TS z RT1/RT2 i NTC z J2.3, BAT, SYS, SW, BTST, REGN, PMID jak w review-4.
- **NCV8177 (U4):** IN i EN na `VIN_LDO`, OUT na +3V3, C4 4,7 µF / 25 V X7R (C98195, ten sam co C34), C5 10 µF. Value `NCV8177BMX330TCG`, LCSC C604053. Symbol zostaje `longfred:NCP167BMX330` (ten sam pinout).
- **USB-C:** CC1/CC2 5,1 kΩ, odczepy 10 kΩ na GPIO3/GPIO5, D1 przed R3/R4, 22 Ω na D±.
- **MCP23017:** U5 A0–A2 = GND (0x20), U6 A0 = +3V3 (0x21), RESET przez R21, INTA wspólne z R22, piny
  9/10/11/14/18/19/20 zgodne z SSOP-28. Mapa przycisków, joysticka (J6.4 = GND) i kierunku (J8.2 = GPA5)
  zgodna z [004](004-schematic.md) §4 i z `config/board.rs` w firmware.
- **Enkoder:** A, B, S1 przez 100 Ω z 10 nF na GPIO1/2/0, C i S2 do GND.
- **J10 (OLED 30 pin):** wszystkie piny zgodne z [oled.md](oled.md) §3: pompa C29 (4–5), C30 (2–3), VCC (28)
  na C31 ‖ C36, VCOMH (27) na C34, IREF (26) przez R43, VBAT (6) na `VIN_LDO`, VDD (9) na +3V3, BS0/BS2,
  R/W#, E/RD#, D3–D7, VSS, VLSS i piny 1/30 do GND, pin 7 otwarty. JP1 (BS1: GND/+3V3), JP2 (D0: SCK/SCL),
  JP3 (D1: MOSI/SDA), JP4 (D1–D2) zgodnie z tabelą trybów SSD1306.
- **Napięcia kondensatorów:** C5673 (C29–C31, C33, C36, C2) to 1 µF 25 V X5R, C34 (C98195) 4,7 µF 25 V X7R —
  wytrzymują wyjście pompy ok. 7,5 V. C21 (PMID) to 22 µF 10 V X5R, przy 5 V wystarcza.
- **J10 a szczelina:** pady sygnałowe J10 są po stronie szczeliny (−X), taśma wchodzi od tej strony.
- **Produkcja:** 4 warstwy, ENIG i `dielectric_constraints` w pliku, reguły 0,15 mm, przelotki 0,6/0,3 mm,
  przelotki w padach 0,2 mm.

## Lista zaleceń

| # | Waga | Obszar | Gdzie | Zalecenie |
|---|------|--------|-------|-----------|
| 1 | zamknięte | elektronika | `charging-led` | R48 i R49 = 10 kΩ (C25744), R51 = 442 kΩ (C5101), na schemacie |
| 2 | zamknięte | montaż | D3 | Nie idzie do JLCPCB. Lutowanie ręczne, wykluczenia z BOM i pliku pozycji zostają |
| 3 | zamknięte | zaopatrzenie | U4 | NCV8177BMX330TCG C604053 na schemacie i na płytce, zamiast NCP167BMX330 C892227 |
| 4 | zamknięte | mechanika | PCB | Zmiany obrysu i otworów przyjęte |
| 5 | zamknięte | mechanika | J9 | Moduł Waveshare przymierzony, pasuje |
| 6 | zamknięte | BOM | SW15, JP1–JP4 | Wykluczone z BOM i pliku pozycji na schemacie i na płytce. SW15 zostaje EC11 |
| 7 | zamknięte | mechanika | SW15 | Wycięcie 12,3 × 12,3 mm pod enkoderem jest zamierzone |
| 8 | niska | mechanika | obrys | Skos dolnej krawędzi 0,1 mm (review-4 #1, krok 2) |
| 9 | niska | biblioteka | `longfred.kicad_sym` | Bez zmian względem review-4 #9 |
| 10 | opcjonalna | ESD | `/VBUS` | 100 nF przy D1 pin 5 — bez zmian względem review-4 #12 |
| 11 | zamówienie | formularz | JLCPCB | To zamówienie: 4 warstwy, 1,6 mm, ENIG, bez kontroli impedancji. Lista pól: [jlcpcb-order.md](jlcpcb-order.md). Stos JLC04161H-3313 zostaje na badanie RED |
| 12 | zamówienie | płytka złącza | `connector` | Gotowa. Przymiarka blaszek MTS-102; opcjonalnie oznaczenie pinu 1 J8 |
| 13 | **firmware** | zasilanie | `power/battery.rs` | GPIO10 to nINT ładowarki, nie VBUS. Dziś `charging` zawsze prawdziwe i uśpienie przy słabej baterii nie działa |
| 14 | **firmware** | ładowanie | nowy sterownik | Sterownik SGM41511: ICHG, VREG 4,112 V, TREG 80 °C, watchdog |
| 15 | firmware | ekspandery | `input/expander.rs` | `IODIR = 0x7F`; `IOCON.ODR = 1` przed włączeniem przerwań |
| 16 | firmware | wyświetlacz | `ui/display.rs` | SPI 128×64 dla J9/J10, wykrycie trybu i pompa dla J10 |
| 17 | firmware | uśpienie | `power/sleep.rs` | Sprawdzić podciągnięcie LP na GPIO0 w deep sleep |
| 18 | firmware | bateria | `longfred_v1.rs` | Kalibracja współczynnika dzielnika 442k/160k |
| 19 | firmware | opcje | — | EStop bezpośrednio z GPIO15; CC1/CC2 z ADC do podniesienia IINDPM |
| 20 | zamknięte | zaopatrzenie | J1 | USB4105-GF-A-120, C5184243. Ten sam footprint i model 3D |

Punkty 1–7 i 20 są zamknięte. Punkt 8 jest kosmetyką i nie blokuje. Przed zamówieniem zostaje
formularz (11) i przymiarka blaszek MTS-102 (12). 13–19 przy uruchomieniu.

Po zmianach:

1. Wypełnij wszystkie strefy (`B`).
2. DRC z „Przelej strefy” i „Sprawdź zgodność schematu z płytką”. Cel: 0 naruszeń, 0 niepołączonych,
   w parytecie tylko H1, H4 i FP1–FP6.
3. ERC. Cel: 0 błędów.
4. Commit przed eksportem Gerberów.

---

## Przed zamówieniem

### 1. Dioda D3 przy końcu ładowania świeci na pomarańczowo

**Waga:** zamknięte · **Gdzie:** podarkusz `charging-led`, R48, R49, R51

Na schemacie jest wariant z symulacji, w tym opcjonalne R48:

| Ref | Wartość | LCSC |
|-----|---------|------|
| R48 | 10 kΩ | C25744 |
| R49 | 10 kΩ | C25744 |
| R51 | 442 kΩ | C5101 |

Od 2026-10-19 R48 i R49 są na footprintach płytki. R51 na schemacie to 442 kΩ (C5101), ten sam numer co R7. Ścieżki i obudowy
bez zmian. BOM wyeksportowany ze schematu zamówi 10 kΩ i 442 kΩ.

Przy USB i ładowaniu ma świecić tylko czerwona, po zakończeniu tylko zielona, bez USB obie zgaszone.

### 2. D3 lutowana ręcznie

**Waga:** zamknięte · **Gdzie:** symbol D3 w `charging-led.kicad_sch`, footprint D3 na (34,2; 53,6), B.Cu

D3 nie idzie do montażu JLCPCB. Na symbolu: `in_bom no`, `in_pos_files no`, `on_board yes`.
Footprint na płytce zostaje, z wykluczeniem z BOM i z pliku pozycji, i jest
połączony miedzią: pad 1 z R46.2, pad 2 z GND, pad 3 z R47.2.

Przy „Aktualizuj PCB ze schematu” nie włączać usuwania zbędnych footprintów, bo D3 jest
`extra_footprint` i zniknie. Część (L-115WEGW, C5879164) kupić osobno. Opis montażu:
[charging-led.md](charging-led.md).

### 3. U4 — NCV8177BMX330TCG zamiast NCP167BMX330

**Waga:** zamknięte · **Gdzie:** schemat i PCB, U4, C604053

NCP167BMX330TBG (C892227) miał w bazie JLCPCB z 2026-10-15 tylko 6 sztuk, a wersja A (C603662) 4 sztuki.
Klon TECH PUBLIC TPNCP167AMX330TBG (C55191289) odpada: dropout 180 mV już przy 100 mA.

Na U4 jest **onsemi NCV8177BMX330TCG, C604053** (w tej samej bazie 5731 szt., $0,108, Extended).
Ta sama obudowa XDFN-4 1×1 mm (onsemi case 711AJ) i ten sam pinout: 1 OUT, 2 GND, 3 EN, 4 IN, EP GND.
Footprint bez zmian. C4 4,7 µF 25 V X7R i C5 10 µF spełniają kartę: ceramika, co najmniej 0,8 µF efektywne na
wyjściu, ESR poniżej 0,5 Ω.

Z karty NCV8177: 500 mA (ogranicznik prądu minimum 510 mA), dropout 110 / 190 mV przy 500 mA
(przy 350 mA około 77 / 133 mV), Iq 60 / 90 µA, VIN 1,6–5,5 V, wersja B bez rozładowania wyjścia,
θJA 223 °C/W. Przy szczycie Wi-Fi ESP32-C6 dostaje co najmniej 3,0 V aż do odcięcia baterii na 3,35 V.

Pola Value, `LCSC Part #`, Description i Datasheet są ustawione na schemacie i na płytce.
Symbol zostaje `longfred:NCP167BMX330`: pinout jest ten sam, biblioteka symboli nie była zmieniana.

### 4. Zmiany mechaniki

**Waga:** zamknięte · **Gdzie:** `longfred-v1a.kicad_pcb`

Obrys 144,1 × 35,0 mm, narożniki R 1 mm, otwory H1/H3/H4 oraz przesunięcia SW12, J4 i J8 są przyjęte.
Względem commita `ec39428` plik płytki nadal jest tylko w drzewie roboczym.

### 5. Przymiarka J9

**Waga:** zamknięte · **Gdzie:** J9 (151,5; 41,8) B.Cu

Moduł Waveshare 0,96" przymierzony do J9. Pasuje.

### 6. SW15 i JP1–JP4 w BOM

**Waga:** zamknięte · **Gdzie:** schemat i płytka

- SW15: `in_bom no`, `in_pos_files no`. Numeru C470754 na symbolu nie ma. Na płytce footprint ma
  `exclude_from_bom` i `exclude_from_pos_files`. 2026-10-19: enkoder zostaje Alps EC11, bez podmiany
  na inny model. Lutowanie ręczne, zgodnie z [002-sbom.md](002-sbom.md).
- JP1–JP4: `in_bom no`, `in_pos_files no` na schemacie. Na płytce te same wykluczenia, obok
  `allow_soldermask_bridges`. Zworki zostają na płytce.
- J5, J7, J8 i TP1–TP6 też są wyłączone z BOM i z pliku pozycji.

Przy kolejnym „Aktualizuj PCB ze schematu” nie usuwać footprintu D3 (punkt 2).

### 7. Wycięcie pod enkoderem

**Waga:** zamknięte · **Gdzie:** footprint `longfred:RotaryEncoder_Alps_EC11E-Switch_Vertical_H20mm`

Wycięcie 12,3 × 12,3 mm na `Edge.Cuts`, na płytce otwór (122,0–134,3; 35,9–48,2) pod korpusem SW15,
jest zamierzone. JLCPCB je wyfrezuje.

### 8. Skos dolnej krawędzi

Bez zmian względem review-4 #1, krok 2: odcinek (24,0; 59,2) → (150,0; 59,3). Lewy dolny łuk kończy się
na y = 59,2, prawy na 59,3. Kosmetyka, nie blokuje zamówienia.

---

## Przy zamówieniu

### 11. Formularz JLCPCB — płytka główna

Pola formularza tego zamówienia są w [jlcpcb-order.md](jlcpcb-order.md).

To zamówienie: 4 warstwy, 1,6 mm, ENIG, **Impedance Control = No**. Stos JLC04161H-3313 i kontrola
impedancji zostają na późniejszą płytkę pod badanie RED. Ścieżka 0,16 mm na zwykłym prepregu ma
około 67 Ω zamiast 50 Ω.

Montaż dwustronny (B.Cu: SW1–SW14, J6, U5, R22, R42, Q2–Q4, R46–R51). Ramki tylko na górnej i dolnej
krawędzi, uwaga: „J1 overhangs left board edge by 0.5 mm intentionally”. Ręcznie: D3 (punkt 2), SW15,
J5, J7, J8, J9, moduły wyświetlaczy. SW15 i zworki JP1–JP4 są już poza BOM i poza plikiem pozycji
(punkt 6). J1 w BOM to C5184243 (punkt 20).

### 12. Płytka złącza — gotowa

**Stan:** DRC 0, parytet 0, ERC 0, `validate_for_manufacturing` READY. 2 warstwy, 17,3 × 16,3 mm, R 3 mm,
bez montażu SMT.

- H3 (MTS-102) pady 1/2/3 → J8 piny 1/2/3. Styk wspólny (pad 2) idzie na J8.2, czyli na płytce głównej
  na GPA5 U6. Pin 1 → J8.1 płytki głównej (GND), pin 3 → J8.3 (wolny). Zgodne z [004](004-schematic.md) §4.
- Zamiana przewodów nic nie psuje: w najgorszym razie kierunek jazdy jest odwrócony, co firmware może
  skorygować.
- Pady MTS-102: otwory metalizowane 1,3 × 2,8 mm, raster 4,7 mm. Przymierz blaszki lutownicze prawdziwego
  przełącznika przed zamówieniem.
- Opcjonalnie: oznaczenie pinu 1 przy J8 na sitodruku (płytka nie ma żadnego napisu).

### 20. J1 — USB4105-GF-A-120, C5184243

**Waga:** zamknięte · **Gdzie:** J1, schemat i płytka

Wybrane **GCT USB4105-GF-A-120, C5184243** (katalog JLCPCB z 2026-10-19: 3705 sztuk, minimum 1, $0,9144).
Zaczep obudowy ma 1,20 mm. Na schemacie i na płytce: Value `USB4105-GF-A-120`, `LCSC Part #` C5184243.

Footprint zostaje `Connector_USB:USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal`. Model 3D
zostaje `Connector_USB.3dshapes/USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal.step`. Karta GCT
ma jeden wzór padów dla serii; tagi footprintu obejmują `USB4105-GF-A-120`. Zaczep wchodzi w otwór
NPTH Ø 0,65 mm i przy płytce 1,59 mm nie wychodzi spodem.

C3020560 (USB4105-GF-A, zaczep 0,65 mm) miał 5 sztuk przy minimum 7 i odpadł. C3025063 to ten sam
footprint z zaczepem 0,60 mm.

Pozostałe 45 numerów LCSC z BOM montażowego jest w magazynie, minimum 1. Najciaśniej: C2886901
(TL3305, 15 sztuk na płytkę, stan 954). D3 (C5879164) ma 126 sztuk i i tak idzie poza montażem.

---

## Uruchomienie i firmware

Stan firmware: `longfred/crates/firmware`, wariant `variant-longfred-v1`.

Działa od razu: boot z flasha, programowanie przez USB Serial/JTAG (przy włączonej kołysce), odczyt
MCP23017 przez odpytywanie co 10 ms z mapą zgodną ze sprzętem, enkoder z wewnętrznymi podciągnięciami,
OLED 0,91" SSD1306 I2C 0x3C 128×32 na J5. Ładowanie działa bez firmware: PSEL do REGN daje 500 mA z USB,
okno temperatur pilnuje TS.

### 13. GPIO10 to nINT ładowarki, nie VBUS

**Waga:** firmware (wyłącza zabezpieczenie) · **Gdzie:** `power/battery.rs`, `board/variants/longfred_v1.rs`

Firmware czyta GPIO10 jako „VBUS sense” z wewnętrznym ściąganiem w dół (`Pull::Down`). Na płytce GPIO10
to `/CHG_INT` (nINT U3, open-drain) z R38 10 kΩ do +3V3. Wejście jest więc prawie zawsze wysokie
i `charging` jest stale `true`. Warunek `&& !charging` w `battery.rs` blokuje wtedy uśpienie przy słabej
baterii (`SleepReason::Battery`). Pilot rozładuje ogniwo aż do odcięcia przez PCM pakietu.

Zmiana: GPIO10 jako wejście bez podciągnięcia (albo z pull-up), przerwanie na zboczu opadającym;
stan USB i ładowania z rejestru statusu SGM41511 (VBUS_STAT, CHRG_STAT) po I2C 0x6B.

### 14. Sterownik SGM41511

**Waga:** firmware (bezpieczeństwo ogniwa) · **Gdzie:** brak w firmware

Bez sterownika ładowarka pracuje na ustawieniach domyślnych: ICHG 2,04 A, VREG 4,208 V. Prąd ogranicza
tylko limit wejścia 500 mA, czyli ok. 0,55 A do ogniwa — dla pakietu 1200 mAh to 0,46C, dla mniejszych
za dużo. Wymagania z [001](001-requirements.md) §2:

- ICHG z `LONGFRED_PACK_MAH` (0,5C domyślnie, sufit 960 mA), ITERM, IPRECHG;
- VREG = 4,112 V;
- termoregulacja 80 °C;
- **watchdog wyłączony (WATCHDOG = 00) albo regularnie obsługiwany.** Inaczej po 40 s bez I2C (deep sleep
  z USB, zawieszenie) rejestry wracają do domyślnych. Przy wyłączonym watchdogu ustawienia trzymają się,
  dopóki układ ma zasilanie z USB albo ogniwa;
- opcjonalnie IINDPM do 1,5 A po odczycie CC1/CC2 (GPIO3/GPIO5).

Przy kołysce wyłączonej ESP32-C6 nie działa, więc pierwsze ładowanie po włożeniu ogniwa idzie na
ustawieniach domyślnych, dopóki pilot nie zostanie włączony.

### 15. MCP23017

`input/expander.rs` ustawia `IODIR = 0xFF`. GPA7/GPB7 są output-only (review-4 #17, [001](001-requirements.md)
§4.3): ustaw `0x7F`. Wiszą niepodłączone z pull-upem, więc w praktyce nie zmienią stanu, ale to wymóg
z karty. `IOCON.ODR = 1` w obu układach jest konieczne dopiero przy przejściu z odpytywania na przerwania
z GPIO11 — przy `GPINTEN = 0` oba INTA trzymają stan wysoki i nie walczą ze sobą.

### 16. Wyświetlacze SPI

Firmware obsługuje tylko SSD1306 I2C 128×32. J10 (ER-OLED, domyślnie SPI) i J9 (Waveshare SSD1315) wymagają
sterownika SPI na GPIO18 (MOSI), 19 (SCK), 20 (CS), 21 (DC), 22 (RST) i bufora 128×64. Dla J10 dochodzi
wykrycie trybu SPI/I2C i inicjalizacja pompy (`0x8D 0x14`, kontrast i pre-charge) wg [oled.md](oled.md) §5.

### 17. Wybudzanie z GPIO0

`power/sleep.rs` używa `Ext1WakeupSource` na GPIO0 ze stanem niskim. Na `ENC_SW_MCU` nie ma zewnętrznego
podciągnięcia (review-4 #18). Sprawdź pomiarem, że pull-up domeny LP jest włączony w deep sleep; inaczej
pin wisi i pilot budzi się sam albo wcale.

### 18. Współczynnik dzielnika baterii

`BATTERY_CONVERSION_FACTOR = 1.7` jest empiryczny. Dzielnik R7/R8 442k/160k daje na pinie 0,266 · V_BAT.
Skalibruj na pierwszym egzemplarzu (log `suggested_factor` w `battery.rs`).

### 19. Opcjonalnie

- EStop jest też na GPIO15 (R42) niezależnie od I2C — firmware go nie czyta.
- CC1/CC2 na GPIO3/GPIO5 nie są używane; potrzebne tylko do podniesienia IINDPM ponad 500 mA.

Punkty uruchomieniowe z review-3 #22–#31 (kolejność pinów pakietu, NTC, kołyska przy programowaniu, antena
przed startem radia, odchyłka kwarcu) — bez zmian.

---

## Stan punktów z review-4

| # review-4 | Temat | Stan w tym przeglądzie |
|------------|-------|------------------------|
| 1 | Obrys / obudowa | Narożniki R 1 mm przyjęte (punkt 4). Skos 0,1 mm zostaje (punkt 8) |
| 2 | Przymiarka J9 | Zrobione (punkt 5): moduł Waveshare przymierzony, pasuje |
| 3 | J5 1×7 / 2×5 | Zrobione: footprint 2×5 na schemacie, parytet czysty. LCSC na symbolu nadal C492406 (1×7); J5 jest DNP |
| 4 | C26/C27 | Zrobione |
| 5–7 | In1/In2, C11, D1 | Zrobione (wg review-4) |
| 9 | Symbole bez biblioteki | Bez zmian, ostrzeżenia ERC |
| 10 | SW15 bez LCSC | Wykluczony z BOM i pliku pozycji na schemacie i na płytce (punkt 6). Zostaje EC11 |
| 12 | 100 nF na VBUS | Nie dodane, opcjonalne |
| 13 | J7 a KY-040 | Opisane w [schematics.md](schematics.md): J7 nie jest złączem KY-040 |
| 14–16 | Zamówienie | Punkt 11 |
| 17–19 | Firmware / uruchomienie | Punkty 13–19 |
