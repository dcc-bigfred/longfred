# Review 6 — longfred-v1a po wymianie ekspanderów i przycisków: gotowość do zamówienia

Przegląd schematu i PCB [longfred-v1a](../longfred-v1a/longfred-v1a/) przed zamówieniem w JLCPCB,
po zmianach od [review-5.md](review-5.md): TCA9555 zamiast MCP23017 ([b2-tca9555.md](b2-tca9555.md)),
podarkusze `mcp-buttons` i `mcp-ui`, przyciski XYECONN TS010 zamiast TL3305.
Odniesienia: [001](001-requirements.md), [002-sbom.md](002-sbom.md), [jlcpcb-order.md](jlcpcb-order.md).

Stan plików z 2026-10-21: commit `d8b548b` („Add the TS010 H8.0 mm footprint…”) plus **niezatwierdzona
zmiana** `LCSC Part #` przycisków SW1–SW14 i SW17 z C2886901 na C22392222, na schemacie i na płytce
(zapis płytki 23:18). Autozapis otwartego KiCada (23:25) różni się od zapisanego pliku tylko kolejnością
odcinków `Net-(J8-B)` (te same UUID), DRC na nim też 0/0.

Kontrole: `kicad-cli` 10.0.6 (ERC, DRC z przelaniem stref i bez, wszystkie poziomy ważności, parytet
schemat–płytka, netlista, BOM, plik pozycji, Gerbery, wiercenia), odczyt PCB przez `pcbnew` z Pythona,
Konnect MCP (`find_shorted_nets`, `run_design_review`, `validate_for_manufacturing`), magazyn JLCPCB/LCSC
na żywo z 2026-10-21 dla wszystkich 44 numerów z BOM, karta XYECONN TS010-TBW1EHX, przegląd firmware
`longfred/crates/firmware` (commit `e9b08b8`). Wszystko na kopiach w `/tmp`. Żaden plik projektu nie był
modyfikowany.

Współrzędne w mm w układzie pliku PCB, jak w [review-5.md](review-5.md).

## Werdykt

| Pytanie | Odpowiedź |
|---------|-----------|
| Czy SBOM się zgadza? | **Pliki JLCPCB tak, dokument nie.** BOM w `build/jlcpcb` zgodny ze schematem i płytką, ale CPL ma dwa R22 (punkt 1). [002-sbom.md](002-sbom.md) nieaktualny (punkt 7) |
| Czy płytka jest poprawna elektrycznie? | **Tak.** DRC 0/0, ERC 0 błędów, 0 zwarć, TCA9555 zgodny z [b2-tca9555.md](b2-tca9555.md) pin po pinie, pinout TS010 zgodny z kartą |
| Czy pilot się uruchomi i zadziała? | **Uruchomi się, ale wejścia nie zadziałają.** Firmware nadal steruje MCP23017, więc 14 przycisków, joystick i kierunek milczą (punkt 8). Punkty 13 i 14 z review-5 nadal otwarte |
| Czy nadaje się do zamówienia? | **Jeszcze nie.** Blokuje tylko zdublowany R22 w CPL (punkt 1). Po jego usunięciu i ponownym eksporcie — tak |

## Wyniki kontroli automatycznych

- **ERC:** 0 błędów, 4 ostrzeżenia. Trzy `lib_symbol_issues` (U1, U3, U4 bez symbolu w bibliotece
  `longfred`) i jedno `lib_symbol_mismatch` U3. Bez zmian względem review-5.
- **DRC z przelaniem stref i bez, wszystkie poziomy:** 0 naruszeń, 0 niepołączonych.
- **Parytet schemat–płytka:** 25 ostrzeżeń.
  - H1, H4, FP1–FP6: tylko na płytce, zamierzone.
  - **`duplicate_footprints` R22** — punkt 1.
  - **`footprint_symbol_mismatch` SW1–SW14, SW17**: na płytce `longfred:SW_SPST_XYECONN_TS010_4.5x4.5mm_H9.0mm_COMPAT`,
    na schemacie `longfred:SW_SPST_TL3305C` — punkt 2.
  - `footprint_symbol_field_mismatch` SW17: pole `Wiring` na płytce skopiowane z innego przycisku — punkt 6.
- **Konnect `find_shorted_nets`:** 0 zwarć.
- **Konnect `validate_for_manufacturing` (JLCPCB):** READY, 136 footprintów, 4 warstwy, 121 sieci.
- **Konnect `run_design_review`:** status `complete`, 6 arkuszy, 213 symboli. Werdykt „NOT READY” wyłącznie
  z heurystyki „brak 100 nF na VBUS przy D1” (review-5 #10, opcjonalne). Pozostałe ustalenia są fałszywe
  albo znane: brak pull-upów I2C przy U5/U6 (R17/R18 są na arkuszu głównym), brak bulk na +3V3 w podarkuszach
  (C5 jest na arkuszu głównym), brak MPN (JLCPCB używa `LCSC Part #`), odstępy FP1/FP4, FP2/FP5, FP3/FP6
  (przeciwne strony), TP1/SW8, C22/TP4, C15/C16, RT1/RT2 jak w review-5.
- **BOM i CPL** odtworzone tak samo jak w `tools/export-sbom.sh`: BOM identyczny z `build/jlcpcb/longfred-v1a-bom.csv`
  (poza kolumną `Comment` przerabianą przez skrypt), 44 pozycje, 111 elementów. Numery LCSC identyczne na
  schemacie i na płytce. CPL: 112 wierszy, 84 Top / 28 Bottom.
- **Gerbery:** `build/longfred-v1a-gerbers.zip` (23:20) identyczny ze świeżym eksportem z zapisanej płytki,
  plik po pliku, bez linii z datą. 4 warstwy miedzi, maski, pasty, sitodruki, `Edge.Cuts`, `.drl`, `.gbrjob`.

## Co jest poprawne

Sprawdzone na netliście i w pliku PCB w tym przeglądzie:

- **U5 (TCA9555, 0x20, B.Cu):** INT (1) na `/MCP_INTA`, A1/A2 (2/3) i A0 (21) do GND, GND (12), VCC (24) na +3V3,
  SCL/SDA (22/23). P10–P16 (13–19) = F0–F6, P00–P06 (4–10) = F7, F8, Shift1, Shift2, EStop, Menu, Back.
  P07 (11) i P17 (20) wolne.
- **U6 (TCA9555, 0x21, F.Cu):** A0 (21) na +3V3, A1/A2 do GND. P10–P14 (13–17) = joystick góra, dół, lewo,
  prawo, środek, P15 (18) = `Net-(J8-B)` (kierunek). P00–P07, P16, P17 wolne.
- **Przerwanie:** `/MCP_INTA` = U5.1, U6.1, U1.17 (GPIO11), R22 do +3V3. TCA9555 ma INT open-drain, więc
  połączenie obu wyjść jest dozwolone bez konfiguracji.
- **EStop:** `/SW_ESTOP` = SW12.2, U5.8, U1.27 (GPIO15), R42 do +3V3.
- **I2C:** U1.12/13, U3.5/6, U5, U6, R17/R18 2,2 kΩ, J5.3/4, JP2/JP3. Adresy 0x20, 0x21, 0x3C (OLED), 0x6B (U3)
  się nie pokrywają.
- **`/MCP_RST` i R21** usunięte, jak w planie. Brak sieci z jednym pinem.
- **Odsprzęganie:** C26 przy U5.24 (1,6–2,5 mm, B.Cu), C27 przy U6.24 (1,5 mm, F.Cu).
- **Przyciski:** SW1–SW8 sygnał na pinie 1, GND na pinie 2; SW9–SW14 i SW17 odwrotnie, zgodnie z
  [b2-tca9555.md](b2-tca9555.md). SW17 (Reset): pin 2 na `/EN`, pin 1 GND.
- **Pinout TS010 a footprint:** z karty XYECONN TS010-TBW1EHX piny 1–2 i 3–4 są zwarte wewnętrznie, a leżą
  naprzeciw siebie w poprzek obudowy (raster 3,00 mm w Y). Footprint ma pad „1” w (±3,4; +1,75) i pad „2” w
  (±3,4; −1,75), czyli te same pary. Żaden przycisk nie jest zwarty na stałe; SW17 nie trzyma `/EN` na masie.

## Magazyn JLCPCB/LCSC (2026-10-21)

Wszystkie 44 numery z BOM są w magazynie. Najciaśniej, w przeliczeniu na płytki:

| Część | LCSC | Na płytkę | Stan |
|-------|------|-----------|------|
| XYECONN TS010-TBW1EH8.0 | C22392222 | 15 | 974 (ok. 64 płytki) |
| WPN252010H1R0MT (L4) | C97029 | 1 | 1418 |
| Epson 40 MHz (Y1) | C255942 | 1 | 1436 |
| ESP32-C6 (U1) | C5364646 | 1 | 1928 |
| USB4105-GF-A-120 (J1) | C5184243 | 1 | 2925 |
| SGM41511 (U3) | C699848 | 1 | 3335 |
| TCA9555PWR (U5, U6) | C465732 | 2 | 34126 |

C85897, C98042 i C106228 (0201) są „standard-only”, co zgadza się z PCBA Standard z
[jlcpcb-order.md](jlcpcb-order.md).

## Lista zaleceń

| # | Waga | Obszar | Gdzie | Zalecenie |
|---|------|--------|-------|-----------|
| 1 | **blokuje** | BOM / CPL | R22 na B.Cu (58,8; 34,6) | Usunąć footprint bez powiązania ze schematem, przelać strefy, DRC, `make sbom`, `tools/gerbers.sh` |
| 2 | średnia | schemat | SW1–SW14, SW17 | Ustawić na symbolach footprint TS010, żeby „Aktualizuj PCB ze schematu” nie wrócił do TL3305C |
| 3 | następna rewizja | montaż | footprint przycisków | COMPAT zostaje w tym zamówieniu. Dokładny land `..._H8.0mm` (pady 1,35 × 1,1 mm) przy następnej rewizji płytki |
| 4 | niska | mechanika | przyciski | Wysokość 8,0 mm zamiast TL3305; model 3D na płytce jest od H9.0. Przymierzyć obudowę |
| 5 | niska | Gerbery | `tools/gerbers.sh` | Dodać `--excellon-separate-th`, osobne pliki PTH i NPTH |
| 6 | kosmetyka | płytka | SW17 | Nieaktualne pole `Wiring`, znika po aktualizacji ze schematu |
| 7 | dokumentacja | SBOM | [002-sbom.md](002-sbom.md), [001](001-requirements.md) | Przepisać na faktyczny BOM |
| 8 | **firmware** | ekspandery | `input/expander.rs` | Sterownik TCA9555 zamiast MCP23017 |
| 9 | firmware | zasilanie, ładowanie | review-5 #13, #14 | Bez zmian, nadal otwarte |

Przed zamówieniem zostaje punkt 1. Punkt 3 jest na następną rewizję płytki. Punkty 2 i 4–7 nie blokują. Punkty 8 i 9 przy uruchomieniu.

Po zmianach:

1. Wypełnij wszystkie strefy (`B`).
2. DRC z „Przelej strefy” i „Sprawdź zgodność schematu z płytką”. Cel: 0 naruszeń, 0 niepołączonych,
   w parytecie bez `duplicate_footprints`.
3. `make sbom` i `tools/gerbers.sh`. Cel: CPL ma 111 wierszy, R22 raz, na F.Cu (87,0; 44,1).
4. Commit przed wgraniem plików do JLCPCB.

---

## Przed zamówieniem

### 1. Zdublowany R22

**Waga:** blokuje · **Gdzie:** `longfred-v1a.kicad_pcb`, R22 na B.Cu (58,8; 34,6)

Na płytce są dwa footprinty R22, 10 kΩ, C25744:

| Strona | Pozycja | Powiązanie |
|--------|---------|------------|
| F.Cu | (87,0; 44,1), −90° | arkusz `/mcp-buttons/`, symbol R22 |
| B.Cu | (58,8; 34,6), 0° | **brak** (pusta ścieżka symbolu) |

Oba mają pady na `/MCP_INTA` i +3V3. Elektrycznie leżą równolegle, więc pull-up przerwania ma 5 kΩ zamiast
10 kΩ — to nie szkodzi. Ale `kicad-cli pcb export pos` wypisuje oba, więc `longfred-v1a-cpl.csv` ma 112 wierszy
przy 111 elementach BOM, a grupa C25744 ma w BOM 13 sztuk i 14 pozycji w CPL. JLCPCB zatrzyma to przy
dopasowaniu BOM do pliku pozycji.

Usunąć footprint z B.Cu (ten bez powiązania). Po usunięciu sprawdzić DRC, czy nie zostały wiszące ścieżki.

### 2. Footprint przycisków na schemacie

**Waga:** średnia · **Gdzie:** symbole SW1–SW14 (`mcp-buttons.kicad_sch`) i SW17 (`longfred-v1a.kicad_sch`)

Pole `Footprint` symboli nadal wskazuje `longfred:SW_SPST_TL3305C`, a na płytce jest
`longfred:SW_SPST_XYECONN_TS010_4.5x4.5mm_H9.0mm_COMPAT`. JLCPCB dopasowuje części po `LCSC Part #`, więc
zamówienie przejdzie, ale BOM ma w kolumnie `Footprint` TL3305C, a „Aktualizuj PCB ze schematu” podmieni
przyciski z powrotem na land TL3305C, z innym położeniem padów.

### 3. Land TS010: COMPAT a H8.0

**Waga:** następna rewizja · **Gdzie:** `footprints.pretty`

To zamówienie zostaje na `..._H9.0mm_COMPAT`. Nóżka H8.0 mieści się na padzie, a cztery jednakowe wyprowadzenia nie wstają przy rozpływie. Dokładny land `..._H8.0mm` przesuwa pady pod piętnastoma przyciskami i wymaga poprawienia ścieżek, więc idzie na następną rewizję płytki.

Zamawiana część C22392222 to **TS010-TBW1EH8.0**, wysokość 8,0 mm. Land z karty XYECONN TS010-TBW1EHX:
obrys 7,20 × 4,10 mm, okno 4,50 × 1,90 mm, czyli pad 1,35 × 1,1 mm w (±2,925; ±1,5). Nóżka ma 0,70 mm
szerokości, końcówki na 6,80 mm.

| Footprint | Pad | Środki | Model 3D |
|-----------|-----|--------|----------|
| `..._H8.0mm` | 1,35 × 1,1 | (±2,925; ±1,5) | H8.0 |
| `..._H9.0mm_COMPAT` (na płytce) | 2,0 × 1,9 | (±3,4; ±1,75) | H9.0 |
| `..._H9.0mm` | 1,6 × 0,9 | (±3,6; ±2,25) | H9.0 |

COMPAT obejmuje nóżki obu wersji, więc H8.0 się na nim przylutuje. Pady są jednak około 2,5 raza większe od
zalecanych: więcej pasty, większe ryzyko przekrzywienia i podciągnięcia cyny. Pady są symetryczne, więc
siły przy rozpływie się znoszą. Footprint `..._H8.0mm` jest w bibliotece i zgadza się z kartą, ale ma inne
położenie padów — po podmianie trzeba poprawić ścieżki i powtórzyć DRC.

### 4. Wysokość przycisków

**Waga:** niska · **Gdzie:** obudowa

TS010-TBW1EH8.0 ma 8,0 mm od płytki, a [002-sbom.md](002-sbom.md) liczył TL3305 z trzpieniem 7 mm.
Model 3D na płytce jest od wersji H9.0, więc eksport 3D do obudowy pokaże przyciski o 1 mm za wysokie.
Przymierzyć klawisze w obudowie z prawdziwą wysokością.

### 5. Plik wierceń

**Waga:** niska · **Gdzie:** `tools/gerbers.sh`

`kicad-cli pcb export drill` bez opcji zapisuje jeden `longfred-v1a.drl` z `MixedPlating`. Otwory NPTH
(0,65; 0,8; 2,5; 2,75; 3,2; 6,5 mm) mają atrybut `NonPlated`, ale JLCPCB w instrukcji dla KiCada zakłada
osobne pliki. `--excellon-separate-th` daje `-PTH.drl` i `-NPTH.drl` i zdejmuje ryzyko metalizacji H1, H4,
H5 i kołków J1.

### 6. Pole `Wiring` SW17

**Waga:** kosmetyka · **Gdzie:** footprint SW17 (38,0; 28,3) F.Cu

Na płytce pole opisuje `/SW_S2` i U5.4, na schemacie `/EN`. Pady SW17 są poprawne (1 = GND, 2 = `/EN`).
Znika po aktualizacji pól ze schematu.

### 7. Dokument SBOM

**Waga:** dokumentacja · **Gdzie:** [002-sbom.md](002-sbom.md), [001-requirements.md](001-requirements.md)

[002-sbom.md](002-sbom.md) §0 i §3 nie odpowiada BOM z płytki:

- U5, U6: jest MCP23017-E/SS C506653, powinno być **TCA9555PWR C465732**, `Package_SO:TSSOP-24_4.4x7.8mm_P0.65mm`.
- SW1–SW14, SW17: jest TL3305CF160QG C2886901, powinno być **XYECONN TS010-TBW1EH8.0 C22392222**.
- 100 nF: jest C1, C6, C9, C10, C13, C17, C26–C28. Na płytce C1, C6, C9, C10, C13, C17, C26, C27, **C35**;
  C28 nie ma.
- 10 kΩ: jest R19–R22, R29, R32, R38, R40–R42. Na płytce R19, R20, R22, R29, R32, R38, R40–R42, **R44, R45,
  R48, R49**; R21 usunięty.
- 1 µF 0603: jest C2. Na płytce C2, **C29–C31, C33, C36**.
- 4,7 µF 0603: jest C23. Na płytce C23, **C32**.
- 2,2 kΩ: jest R6, R17, R18. Na płytce także **R46, R47**.
- 100 kΩ: jest R36. Na płytce także **R50**.
- Brak wierszy: **J10** (FH34SRJ-30S, C324727), **Q2, Q3** (BC857B, C59205), **Q4** (BC847B, C57668).

[001-requirements.md](001-requirements.md) §2 i §4.3 nadal opisuje 2× MCP23017, rejestry `GPPU` i `IODIR`
oraz C28 na VBUS.

---

## Uruchomienie i firmware

Stan firmware: `longfred/crates/firmware`, commit `e9b08b8`, bez zmian od review-5.

Działa od razu: boot z flasha, programowanie przez USB Serial/JTAG (przy włączonej kołysce), enkoder na
GPIO0–2, OLED 0,91" SSD1306 I2C 0x3C na J5. Ładowanie działa bez firmware na ustawieniach domyślnych
SGM41511.

### 8. Sterownik TCA9555

**Waga:** firmware (wejścia nie działają) · **Gdzie:** `input/expander.rs`

`mcp_init` zapisuje `[0x00, 0xFF, 0xFF]` (IODIRA) i `[0x0C, 0xFF, 0xFF]` (GPPUA), a `mcp_read` czyta dwa
bajty od 0x12 (GPIOA). TCA9555 ma tylko rejestry 0x00–0x07: 0x00/0x01 wejścia (tylko odczyt), 0x02/0x03
wyjścia, 0x04/0x05 odwrócenie polaryzacji, 0x06/0x07 konfiguracja. Firmware nie odczyta stanu żadnego pinu,
więc 14 przycisków, joystick i kierunek nie dadzą zdarzeń.

Zmiana, zgodnie z [b2-tca9555.md](b2-tca9555.md):

- init: zapis `[0x06, 0xFF, 0xFF]` (wszystkie wejścia) jako sprawdzenie obecności układu; bez GPPU, pull-upy
  100 kΩ są wewnętrzne;
- odczyt: dwa bajty od 0x00 (P0, potem P1), oddane jako (P1, P0) — wtedy `BUTTON_MAP` i
  `MCP_DIR_PORT_A_BIT = 5` zostają bez zmian;
- adresy `MCP_ADDRESSES` 0x20/0x21 bez zmian;
- komunikaty logu „MCP23017” na „TCA9555”.

### 9. Punkty z review-5

- **#13 GPIO10:** `power/battery.rs` nadal czyta GPIO10 jako VBUS z `Pull::Down`. Na płytce to `/CHG_INT`
  z R38 do +3V3, więc `charging` jest stale prawdziwe i uśpienie przy słabej baterii nie działa.
- **#14 SGM41511:** brak sterownika. Ładowarka pracuje na VREG 4,208 V zamiast 4,112 V, ICHG ogranicza tylko
  limit wejścia 500 mA.
- **#15:** nieaktualny — dotyczył MCP23017. TCA9555 nie ma erraty GPA7/GPB7 ani bitu `IOCON.ODR`.
- **#16–#19:** bez zmian.

---

## Stan punktów z review-5

| # review-5 | Temat | Stan w tym przeglądzie |
|------------|-------|------------------------|
| 1–7, 20 | elektronika, montaż, zaopatrzenie, mechanika | Zamknięte, bez zmian |
| 8 | Skos dolnej krawędzi | Bez zmian, nie blokuje |
| 9 | Symbole bez biblioteki | Bez zmian, ostrzeżenia ERC |
| 10 | 100 nF na VBUS | Nie dodane, opcjonalne |
| 11 | Formularz JLCPCB | [jlcpcb-order.md](jlcpcb-order.md) bez zmian. J1 w BOM to C5184243. D3, SW15, J5, J7, J8, J9, C16, TP1–TP6, JP1–JP4 poza BOM i CPL |
| 12 | Płytka złącza | Nie sprawdzana w tym przeglądzie |
| 13, 14 | Firmware: GPIO10, SGM41511 | Otwarte (punkt 9) |
| 15 | Firmware: MCP23017 | Zastąpione punktem 8 |
| 16–19 | Firmware: wyświetlacze SPI, GPIO0, dzielnik, opcje | Bez zmian |
