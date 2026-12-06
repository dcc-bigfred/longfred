# Review 4 — longfred-v1a: połączenia, elektronika, uruchomienie, gotowość do produkcji

Przegląd schematu i PCB [longfred-v1a](../longfred-v1a/longfred-v1a/) pilota LongFred (ręczny throttle
DCC Wi‑Fi dla WiThrottle/Z21 na ESP32-C6) przed zamówieniem w JLCPCB.
Odniesienia: [001](001-requirements.md), [002](002-sbom.md), [004](004-schematic.md),
[005](005-pcb-to-production.md), [nets.md](nets.md), [review-3.md](review-3.md).

Stan plików z 2026-10-12: commit `865adfe` („Consolidate hardware design under longfred-v1a…”),
drzewo robocze czyste (plik PCB zapisany 20:37, KiCad otwarty). Kontrole: `kicad-cli` 10.0.6
(ERC, DRC z przelaniem stref, wszystkimi poziomami ważności i parytetem schemat–płytka, netlista,
BOM, eksport warstw do SVG/PNG, render 3D), odczyt PCB przez `pcbnew` z Pythona (tylko odczyt, na kopii
w `/tmp`), Konnect MCP (`run_design_review`, `find_shorted_nets`, `validate_for_manufacturing`) oraz
[ESP32-C6 Schematic Checklist](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c6/schematic-checklist.html).
Żaden plik projektu nie był modyfikowany.

**Aktualizacja 2026-10-18:** U4 na płytce to NCV8177BMX330TCG (C604053). Poniższy przegląd opisuje stan z NCP167. Symbol w bibliotece nadal nazywa się `NCP167BMX330`.

Współrzędne w mm są w układzie pliku PCB, tak jak w [review-3.md](review-3.md). Obrys zaczyna się
w (22, 24).

## Werdykt


| Pytanie                              | Odpowiedź                                                                                                                                                                                                                              |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Czy płytka jest poprawnie połączona? | **Tak.** DRC: 0 naruszeń, 0 niepołączonych. Netlista zgadza się z mapą GPIO z [004](004-schematic.md) pin po pinie, brak zwarć sieci                                                                                                   |
| Czy jest poprawna elektronicznie?    | **Tak, z uwagami.** Nie ma błędu, który psuje działanie. Brakuje odsprzęgania MCP23017 (punkt 4), a kilka miejsc layoutu warto poprawić pod EMC (punkty 5–7)                                                                           |
| Czy pilot się uruchomi?              | **Tak.** Ogniwo → BATFET SGM41511 → SYS → kołyska → NCP167 → +3V3 → CHIP_PU z RC 10 ms → boot z flasha SPI (GPIO8 = GPIO9 = 1). Programowanie przez USB Serial/JTAG przy włączonej kołysce                                             |
| Czy nadaje się do zamówienia?        | **Jeszcze nie — NEEDS ATTENTION.** Najpierw potwierdzić nową mechanikę płytki (punkty 1–2) i ujednolicić J5 między schematem a płytką (punkt 3). Punkt 4 dodać przed eksportem. Reszta to poprawki zalecane albo ustawienia formularza |


Od review-3 płytka zmieniła się bardziej, niż sugeruje opis commita: obrys urósł o 25 mm, doszedł
moduł OLED J9, J5 zmienił kształt, przesunięto u.FL i tor RF, U5 przeszedł na lico, a na warstwach
wewnętrznych pojawiły się ścieżki sygnałowe. Żadna z tych zmian nie jest opisana w `plans/`.

## Co się zmieniło od review-3

- **Obrys:** 144,15 × 35,35 mm (było 119 × 35,2). Prawa część x = 150–166,1 ma ostre narożniki.
- **J9:** nowy moduł OLED Waveshare 0,96" SPI (SSD1315, 7 pinów) na B.Cu, x ≈ 138–165. DNP, poza BOM i CPL.
Linie RES, DC, CS, CLK i DIN idą równolegle z J5 na `EPD_RST`, `EPD_DC`, `EPD_CS`, `EPD_SCK` i `EPD_MOSI`, do tego GND i +3V3.
- **J5:** na płytce listwa **2×5** (`PinHeader_2x05`), DNP. Na schemacie pole footprintu to **1×7**, LCSC C492406.
- **J4 (u.FL):** przesunięty z x ≈ 55,8 na (48,5; 25,9). Tor RF poprowadzony od nowa.
- **U5:** przeniesiony na B.Cu (61,5; 30,6), tak samo R22, R42 i TP4.
- **H3 (MTS-102):** teraz na (108,9; 43,16).
- **Warstwy wewnętrzne:** na In1 (GND) leży ok. 108 mm ścieżek, a na In2 (+3V3) ok. 96 mm (punkt 5).
- **Biblioteki:** w projekcie jest nowa lokalna biblioteka `longfred.kicad_sym` z samym symbolem OLED.
Stare drzewa `longfred-v1/` i `longfred-v1-err/` usunięto razem z poprzednią biblioteką `longfred`.



## Wyniki kontroli automatycznych

- **ERC:** 0 błędów, 4 ostrzeżenia. Trzy `lib_symbol_issues` (U1, U3, U4 nie istnieją w bibliotece `longfred` — punkt 9)
i jedno wykluczone `lib_symbol_mismatch` dla U3.
- **DRC (strefy przelane, wszystkie poziomy):** 0 naruszeń, 0 niepołączonych. Bez przelewania stref wynik ten sam,
więc wypełnienia zapisane w pliku są aktualne.
- **Parytet schemat–płytka:** 9 ostrzeżeń. H1, H4 i FP1–FP6 istnieją tylko na płytce (zamierzone).
**J5 ma inny footprint na schemacie (1×7) i na płytce (2×5)** — punkt 3.
- **Konnect** `find_shorted_nets`**:** 0 zwarć.
- **Konnect** `run_design_review`**:** status `complete`, werdykt „NOT READY” z dwóch heurystycznych błędów
„brak kondensatora na VBUS przy D1” — ocena w punkcie 12. Ostrzeżenia DFM o odstępach (TP1/SW8, C22/TP4,
FP1/FP4…) dotyczą elementów po przeciwnych stronach płytki albo par 0201 w sieci RF, czyli nie są problemem.
Ostrzeżenia o braku pola MPN nie blokują zamówienia, bo JLCPCB korzysta z `LCSC Part #`.
- **Konnect** `validate_for_manufacturing` **(JLCPCB):** READY, 0 uwag. To narzędzie sprawdza tylko DRC, obrys i reguły,
nie mechanikę ani formularz zamówienia.



## Co jest poprawne

Sprawdzone na netliście i w pliku PCB w tym przeglądzie:

- **ESP32-C6 (U1, QFN-40, C5364646):** wszystkie piny zgodne z tabelą pinów Espressif i z [004](004-schematic.md) §3.
GPIO8 (R32) i GPIO9 (R20) podciągnięte, GPIO9 bez kondensatora. GPIO15 (pin strappingu, EStop) ma R42 do 3V3,
więc przy starcie jest wysoki. VDD_SPI jest zwarte z +3V3 — Espressif dopuszcza zasilanie VDD_SPI z zewnątrz.
CHIP_PU: 10 kΩ + 1 µF, tak jak zaleca Espressif. Kwarc 40 MHz: pady 1/3 to kwarc, 2/4 to GND, L2 24 nH na XTAL_P, C7/C8 15 pF.
- **Flash W25Q64JV (U2):** CS, DO, WP, HOLD, CLK i DI przez 0 Ω (R23–R28) do właściwych pinów SPI, R29 na HOLD.
- **SGM41511 (U3):** rozkład pinów zgodny z BQ25601/SGM41511 (VAC 1, PSEL 2, nPG 3 NC, STAT 4, SCL 5, SDA 6,
nINT 7, nCE 9 do GND, TS 11, nQON 12, BAT 13/14, SYS 15/16, GND 17/18/EP, SW 19/20, BTST 21, REGN 22, PMID 23,
VBUS 24). PSEL przez 100 kΩ do REGN daje 500 mA. BTST 47 nF, REGN 4,7 µF, PMID 22 µF, SYS 2 × 22 µF,
BAT 10 µF, L4 1 µH (I_sat 3,5 A). TS: RT1 9,31 k do REGN, RT2 422 k do GND, NTC z J2.3.
- **NCP167 (U4):** OUT 1 → +3V3, GND 2 i EP do GND, EN 3 i IN 4 na `VIN_LDO`. C4 1 µF na wejściu, C5 10 µF na wyjściu.
- **USB-C (J1):** CC1/CC2 przez 5,1 kΩ do GND, odczepy 10 kΩ na GPIO3/GPIO5 (ADC1), D+/D− przez 22 Ω na GPIO13/GPIO12,
USBLC6-2SC6 na liniach danych i VBUS, ferryt 2 A na VBUS.
- **MCP23017 (U5 0x20, U6 0x21):** adresy, RESET (R21), wspólne INTA z R22, przyciski F0–F8, Shift, EStop, Menu, Back,
joystick i kierunek zgodnie z [004](004-schematic.md) §4. GPA7/GPB7 wolne.
- **I2C:** jedna para 2,2 kΩ. Adresy 0x20, 0x21, 0x3C (OLED), 0x6B (SGM41511) — bez konfliktów.
- **Enkoder:** A, B i S1 przez 100 Ω z 10 nF do GND po stronie MCU, C i S2 do GND.
- **Tor RF:** C14 (bocznik przy pinie ANT) → L1 2,4 nH → C15/C16 (C16 DNP) → L3 0 Ω → J4. Ścieżka 0,16 mm,
ok. 17 mm, tylko F.Cu, klasa `RF`. 19 przelotek GND w pasie 1,6 mm wzdłuż toru. Pady GND u.FL mają przelotki
0,2–0,3 mm od krawędzi, C14/C15/C16 ≤ 0,05 mm. Pod torem RF płaszczyzna In1 jest ciągła.
- **Odsprzęganie U1, U2, U3, U4:** każdy kondensator ma przelotkę GND ≤ 0,6 mm od pada GND.
- **Ścieżki mocy** zgodne z [nets.md](nets.md) albo szersze: VBUS 0,8 mm, VBUS_FILT 0,7–0,8 mm, SW 0,8 mm,
SYS 0,6 mm, BAT_CELL 0,5 mm, VIN_LDO 0,5–0,8 mm.
- **Produkcja:** stackup JLC04161H-3313 i ENIG wpisane w plik, przelotki zakryte maską z obu stron, 0,6/0,3 mm,
reguły minimalne 0,15 mm ścieżka/odstęp. Fiducjale po 3 na stronę. Napis wersji
„longfred-v1a rev1, railcraft.tech” na F.Silkscreen.
- **BOM:** każdy element SMD ma `LCSC Part #` zgodny z [002-sbom.md](002-sbom.md). Elementy DNP (C16, J5, J7, J8, J9)
są poza BOM i CPL.



## Lista zaleceń


| #   | Waga           | Obszar       | Gdzie                | Zalecenie                                                                            |
| --- | -------------- | ------------ | -------------------- | ------------------------------------------------------------------------------------ |
| 1   | **wysoka**     | mechanika    | obrys / obudowa      | Potwierdzić płytkę 144 mm z obudową; poprawić narożniki i skos dolnej krawędzi       |
| 2   | **wysoka**     | mechanika    | przymiarka J9        | Wydruk 1:1 i przymiarka modułu Waveshare przed wierceniem otworów                    |
| 3   | **wysoka**     | schemat      | schemat (J5)         | Ujednolicić footprint J5: na schemacie 1×7, na płytce 2×5 [ZROBIONE]                 |
| 4   | średnia        | elektronika  | schemat / PCB        | 100 nF przy VDD U5 i U6 [ZROBIONE]                                                   |
| 5   | średnia        | EMC          | PCB, In1/In2         | Zdjąć ścieżki sygnałowe z płaszczyzny GND In1 (SPICLK przecina szczelinę) [ZROBIONE] |
| 6   | średnia        | reset        | PCB                  | C11 (i R19) przy pinie CHIP_PU, ścieżka nie pod L4 [Zrobione]                        |
| 7   | niska          | ESD          | PCB                  | D1 przed R3/R4 na drodze od gniazda USB [ZROBIONE]                                   |
| 8   | —              | zasilanie    | PCB                  | Druga przelotka na przejściach VBUS_FILT [OK, NIE TRZEBA]                            |
| 9   | niska          | biblioteka   | `longfred.kicad_sym` | Zapisać symbole ESP32-C6, SGM41511, NCP167BMX330 do biblioteki projektu              |
| 10  | niska          | BOM          | schemat (SW15)       | SW15: dopisać C470754 albo wyłączyć z BOM/CPL                                        |
| 11  | niska          | dokumentacja | `plans/`, README     | Opisać zmiany z `865adfe` i zaktualizować SBOM [ZROBIONE]                            |
| 12  | opcjonalna     | ESD          | schemat / PCB        | 100 nF na surowym VBUS przy D1                                                       |
| 13  | do sprawdzenia | enkoder      | J7                   | Kolejność pinów J7 a płytka KY-040                                                   |
| 14  | zamówienie     | PCB          | formularz JLCPCB     | Kontrola impedancji, JLC04161H-3313, ENIG (review-3 #17)                             |
| 15  | zamówienie     | montaż       | formularz JLCPCB     | Ramki tylko na długich krawędziach, J1 wystaje 0,47 mm (review-3 #18)                |
| 16  | zamówienie     | montaż       | formularz JLCPCB     | Montaż dwustronny i lista części ręcznych                                            |
| 17  | **firmware**   | UI           | `expander.rs`        | `IOCON.ODR = 1` w obu MCP przed włączeniem przerwania na GPIO11                      |
| 18  | firmware       | enkoder      | konfiguracja GPIO    | Wewnętrzne podciągnięcia GPIO0–2, także w deep sleep                                 |
| 19  | uruchomienie   | —            | —                    | Punkty review-3 #22–#31 bez zmian                                                    |


Punkty 1–3 trzeba rozstrzygnąć przed eksportem Gerberów, 4 dodać w tej samej rundzie poprawek.
Punkt 8 po ponownym sprawdzeniu nie wymaga zmiany. Punkty 9–13 to porządki i weryfikacja. 14–16 przy składaniu zamówienia, 17–19
przy uruchomieniu.

Po zmianach, tak jak w review-3:

1. Wypełnij wszystkie strefy (`B`).
2. DRC z „Przelej strefy” i „Sprawdź zgodność schematu z płytką”. Cel: 0 naruszeń, 0 niepołączonych,
  w parytecie tylko H1, H4 i FP1–FP6.
3. ERC. Cel: 0 błędów; jedyne dopuszczalne ostrzeżenie to wykluczone `lib_symbol_mismatch` U3.
4. Commit przed eksportem Gerberów.

---



## Przed zamówieniem



### 1. Obrys 144 mm a obudowa

**Waga:** wysoka · **Gdzie:** Edge.Cuts, model obudowy `longfred-3d`

**Problem.** [001](001-requirements.md) §3 zakłada obrys 1:1 z wiFred, 119 × 35 mm, i na tym oparty jest
projekt obudowy. Płytka ma teraz 144,15 × 35,35 mm: górna krawędź biegnie do x = 166,1, prawa krawędź
x = 166,1 od y = 24,0 do 59,3. Dodatkowo:

- prawe narożniki są ostre, lewe mają promień 2 mm;
- dolna krawędź jest lekko skośna: odcinek (24,0; 59,2) → (150,0; 59,3), dalej (150,0; 59,3) → (166,1; 59,3).
Płytka ma po lewej 35,2 mm wysokości, a po prawej 35,3 mm;
- na dokładanych 28 mm (x ≈ 138–166) nie ma otworu montażowego płytki. Otwory 2,5 mm J9 trzymają moduł OLED,
nie płytkę w obudowie. Najbliższy otwór to H1 na (126,2; 53,3).

To może być świadoma decyzja (miejsce na OLED obok enkodera), ale nigdzie nie jest zapisana, a zamówiona
płytka 144 mm nie wejdzie do obudowy 119 mm.

**Kroki:**

1. Potwierdź, że obudowa jest (albo będzie) przerobiona na 144 mm z miejscem na moduł J9 na licu.
  Wysokości elementów na licu: enkoder 11,5 mm, tacty 7 mm ([spacing.md](spacing.md)), moduł OLED na goldpinach
   ok. 10–12 mm (listwa 8,5 mm + PCB modułu + szkło) — do potwierdzenia na prawdziwym module.
2. Dolną krawędź wyprostuj: oba odcinki na y = 59,2 albo oba na 59,3 (łuk lewego dolnego narożnika musi
  kończyć się na tym samym y).
3. Prawe narożniki zaokrąglij tak jak lewe (R 2 mm). Rozważ też docelowe R 5,5 mm z 001, jeśli obudowa
  ma takie promienie.
4. Jeśli obudowa ma podpierać prawy koniec płytki, dodaj otwór M3 NPTH w strefie x ≈ 136–166, poza obrysem J9
  (np. przy dolnej krawędzi), albo zapisz, że płytkę trzymają otwory modułu.
5. Zaktualizuj [001](001-requirements.md) §3 (wymiary) i [003](003-placement.md).
6. DRC — odsunięcie miedzi od krawędzi 0,5 mm.

**Sprawdzenie:** obrys to jeden zamknięty kontur bez skosów, wymiary zgodne z modelem obudowy.

### 2. Przymiarka modułu OLED J9 przed wierceniem

**Waga:** wysoka · **Gdzie:** footprint `longfred:OLED_Waveshare_0.96in_26x26mm`, J9 na B.Cu w (151,47; 41,70), obrót 90°

**Problem.** Otwory i rząd pinów J9 zostaną wywiercone w płytce. Opis footprintu mówi wprost, że Waveshare
nie publikuje rysunku ani STEP: lewy otwór jest „zmierzony”, prawy „z wymiaru”, a odległość rzędu pinów od
krawędzi „ok. 3,6 mm ze zdjęcia produktu”. Pomyłka o 0,5 mm w rzędzie pinów albo otworach oznacza
moduł na krzywo albo odginanie pinów. Do tego kolejność pinów: footprint ma 1 RES, 2 DC, 3 CS, 4 CLK, 5 DIN,
6 GND, 7 VCC (pin 1 na (160,88; 49,32), VCC na (160,88; 34,08)). Zamiana stron modułu da VCC na RES i GND na DC.

Skrypt `[tools/export-to-a4-pdf.sh](../tools/export-to-a4-pdf.sh)` rysuje tylko `Edge.Cuts`, `F.Fab` i `F.CrtYd`.
Na wydruku są otwory i pady J9, ale nie ma obrysu modułu, joysticka, tactów ani enkodera, bo leżą na B.Cu.

**Kroki:**

1. Do skryptu (albo jednorazowo w „Plik → Drukuj”) dodaj warstwy `B.Fab` i `B.CrtYd`. Dla widoku od lica
  wydrukuj osobną stronę z lustrem (`--mirror`).
2. Wydrukuj 1:1, zmierz długość płytki na wydruku (144,15 mm), żeby wykluczyć skalowanie.
3. Przyłóż prawdziwy moduł Waveshare od strony lica: otwory 2,5 mm, rząd 7 pinów, kolejność VCC/GND na
  sitodruku modułu względem pinów 6/7 na płytce.
4. Jeśli coś się nie zgadza — popraw footprint w bibliotece `longfred` przez Konnect albo w edytorze
  footprintów i „Aktualizuj footprint z biblioteki” dla J9.

**Sprawdzenie:** moduł wchodzi bez odginania pinów, otwory pokrywają się, VCC modułu trafia w pin 7 (+3V3).

### 3. Footprint J5: 1×7 na schemacie, 2×5 na płytce

**Waga:** wysoka (przed każdym `F8`) · **Gdzie:** schemat, J5 (`J_DISP`)

**Problem.** Symbol J5 ma 10 pinów (GND, +3V3, SCL, SDA, SCK, MOSI, CS, DC, RST, BUSY). Na płytce stoi
`PinHeader_2x05_P2.54mm_Vertical` z poprawnymi sieciami na wszystkich 10 padach. Na schemacie pole
`Footprint` to `PinHeader_1x07_P2.54mm_Vertical`, a LCSC zmieniono z C492409 (1×10) na C492406.
DRC zgłasza `footprint_symbol_mismatch`. Przy następnym „Aktualizuj PCB ze schematu” z zaznaczoną
zamianą footprintów KiCad wstawi listwę 1×7 — piny 8–10 (`EPD_DC`, `EPD_RST`, `EPD_BUSY`) stracą pady
i e-ink przestanie działać.

Przy 2×5 piny 1–4 nie leżą w jednym rzędzie (1 GND i 3 SCL w rzędzie y = 30,48, 2 +3V3 i 4 SDA w rzędzie
y = 27,93). OLED 0,91" z [001](001-requirements.md) da się podłączyć tylko kablem Dupont, nie wprost.

**Kroki:**

1. Zdecyduj, który kształt jest docelowy. Jeśli 2×5 (jak na płytce): na schemacie J5, `E`, pole `Footprint`
  = `Connector_PinHeader_2.54mm:PinHeader_2x05_P2.54mm_Vertical`, `LCSC Part #` = numer listwy 2×5
   (J5 jest DNP, więc numer służy tylko dokumentacji).
2. Jeśli docelowo ma być 1×10 albo inna listwa — zmień footprint na płytce, nie na schemacie, i przeprowadź
  ścieżki do nowych padów.
3. Na F.Silkscreen przy J5 dopisz opis pinów (np. `1 GND 3 SCL 5 SCK 7 CS 9 RST` przy jednym rzędzie i
  `2 3V3 4 SDA 6 MOSI 8 DC 10 BUSY` przy drugim). Przy 2×5 i kablach Dupont to jedyna ochrona przed pomyłką.
4. Zaktualizuj [001](001-requirements.md) §4.3 i [004](004-schematic.md) §1, §5 (tam nadal 1×10).
5. DRC z parytetem — wpis o J5 ma zniknąć.

**Sprawdzenie:** parytet bez J5, netlista J5 bez zmian (10 sieci).

### 4. Brak kondensatorów odsprzęgających przy U5 i U6

**Waga:** średnia · **Gdzie:** schemat (sekcja MCP23017), PCB przy U5 (B.Cu) i U6 (F.Cu)

**Problem.** Na +3V3 są tylko C5, C6, C9, C10, C12 i C17, wszystkie przy U1, U2 i U4. Najbliższy kondensator
do U6.9 (VDD) to C9 przy flashu, 7,8 mm. Do U5.9 — C17 przy U1, 14,6 mm i po drugiej stronie płytki.
Płaszczyzny In1 i In2 dzieli rdzeń 1,265 mm, więc ich pojemność międzywarstwowa niczego tu nie zastępuje.
MCP23017 pobiera mało prądu, ale przy przełączaniu SDA/INTA i wyładowaniach z przycisków na licu brak
lokalnego 100 nF to ryzyko zakłóceń I2C i resetów ekspandera.

**Kroki:**

1. Na schemacie dodaj dwa kondensatory 100 nF 0402 (C1525, ten sam co reszta) między +3V3 a GND, po jednym
  na U5 i U6. Nowe numery np. C26 i C27.
2. `F8`. C26 postaw na **B.Cu** przy U5: piny 9 (VDD) na (58,00; 29,62) i 10 (VSS) na (58,00; 28,98) —
  kondensator przy końcu tych padów, pad GND z przelotką GND ≤ 0,6 mm.
3. C27 na F.Cu przy U6: piny 9 na (88,30; 47,67) i 10 na (88,30; 48,33).
4. Opcjonalnie trzeci 100 nF przy U6.15 (A0 = +3V3, (95,30; 50,92)) nie jest potrzebny — to wejście adresowe.
5. `B`, DRC. Dopisz C26/C27 do [002-sbom.md](002-sbom.md).

**Sprawdzenie:** każdy MCP23017 ma 100 nF ≤ 2 mm od pinu 9, na tej samej stronie płytki.

### 5. Ścieżki sygnałowe na płaszczyznach In1 i In2

**Waga:** średnia · **Gdzie:** PCB, In1.Cu (GND) i In2.Cu (+3V3)

**Problem.** Review-3 zakładał ciągłą płaszczyznę GND na In1. Teraz na In1 leżą:


| Sieć            | Długość | Przebieg                                                                 |
| --------------- | ------- | ------------------------------------------------------------------------ |
| `/MCP_INTA`     | 34 mm   | (67,5; 28,9) → (73,5; 28,9) → (79,8; 35,3) → (91,9; 47,7) → (93,7; 47,7) |
| `Net-(U5-GPA6)` | 14 mm   | (70,9; 35,2) → (73,7; 39,6) → (73,7; 46,0) → (75,0; 47,3)                |
| `/EPD_SCK`      | 50 mm   | od J5 górą płytki do J9                                                  |
| `/EPD_BUSY`     | 9 mm    | przy J5                                                                  |


a na In2: `/EPD_MOSI` (46 mm) i `/EPD_DC` (50 mm), od J5 do J9.

Każda taka ścieżka wycina w płaszczyźnie szczelinę. Sygnały z F.Cu, które ją przecinają, tracą prąd powrotny
bezpośrednio pod sobą. Najgorszy przypadek: `Net-(U1-SPICLK)` **(zegar flasha, 40–80 MHz) przecina szczelinę**
`U5-GPA6` **w (73,7; 43,6)**. Szczelinę `MCP_INTA` przecinają `EPD_SCK`, `EPD_MOSI`, `EPD_CS`, `EPD_DC`,
`EPD_RST`, `I2C_SCL`, `I2C_SDA` i `U5-GPB6`. Pętla wokół szczeliny promieniuje harmoniczne zegara SPI, które
lądują w paśmie 2,4 GHz (desensytyzacja odbiornika) i w pomiarach EMC. Ścieżki EPD przy J5/J9 są
z dala od radia i mniej groźne.

**Kroki:**

1. `Net-(U5-GPA6)`: przenieś odcinek z In1 na B.Cu (U5 i SW7 są na B.Cu) albo poprowadź go tak, żeby nie
  przechodził pod `SPICLK`. To najważniejsza zmiana w tym punkcie.
2. `MCP_INTA`: przenieś na F.Cu albo B.Cu. Jeśli brak miejsca — zostaw na In1, ale sprawdź, że żadna
  szybka sieć (SPI flash, USB, kwarc) jej nie przecina. Obecnie przecinają ją tylko wolne linie.
3. Ścieżki EPD do J9 na In1/In2 można zostawić, jeśli obszar x > 120 nie ma sygnałów szybszych niż SPI
  wyświetlacza. Lepiej jednak przenieść `EPD_SCK` z In1 na In2 obok `EPD_MOSI`/`EPD_DC`, żeby In1 zostało
   w całości płaszczyzną odniesienia dla F.Cu.
4. W miejscach, gdzie ścieżka zostaje na płaszczyźnie, dodaj przelotki GND po obu stronach szczeliny w pobliżu
  miejsc przecięcia (zszycie F.Cu ↔ In1), żeby skrócić drogę powrotu.
5. `B`, DRC, a potem wizualnie: In1 bez szczelin w obszarze x = 45–95.

**Sprawdzenie:** na In1 brak ścieżek innych niż GND w obszarze MCU/flash/RF; `SPICLK` nie przecina szczeliny.

### 6. C11 daleko od CHIP_PU

**Waga:** średnia · **Gdzie:** PCB, C11 (53,60; 40,20), R19 (53,60; 41,20), U1.4 (59,55; 48,00)

**Problem.** Sieć `/EN` ma 30 mm. C11 (1 µF) i R19 stoją przy ładowarce, ok. 10 mm od pinu CHIP_PU.
Odcinek C11 → U1.4 biegnie na B.Cu skosem (52,25; 40,65) → (56,6; 45,0) → (57,38; 47,85), pod dławikiem L4
przetwornicy 1,5 MHz (pady L4 na (50,3; 39,0–41,2)). Płaszczyzny In1/In2 ekranują pole elektryczne,
ale 10 mm ścieżki o wysokiej impedancji między kondensatorem a pinem to dokładnie to, przed czym Espressif
ostrzega: „make the CHIP_PU trace as short as possible” — zakłócenia na tej ścieżce dają przypadkowe resety.
Część od C11 do SW17 (reset) może zostać długa, bo zakłócenia z niej zbiera C11.

**Kroki:**

1. Przenieś C11 i R19 na F.Cu jak najbliżej U1.4, np. w okolicę C6 (55,7; 48,6), pad GND C11 z własną
  przelotką GND.
2. Połącz pin 4 z C11 krótkim odcinkiem na F.Cu (≤ 3 mm). Dalszą część do SW17 poprowadź od C11,
  z dala od L4 i węzła SW.
3. `B`, DRC.

**Sprawdzenie:** C11 ≤ 3 mm od U1.4, ścieżka `/EN` między nimi nie przechodzi pod L4.

### 7. Dioda ESD D1 za rezystorami USB [ZROBIONE]

**Waga:** niska · **Gdzie:** PCB, D1 teraz na (32,60; 41,50)

**Stan 2026-10-13 (plik PCB z 08:11).** D1 stoi między gniazdem a rezystorami 22 Ω. D+ idzie J1 → D1 pin 3 → D1 pin 4 → R3. D− idzie J1 → D1 pin 1 → D1 pin 6 → R4. Wyładowanie trafia w diodę, zanim dojdzie do rezystora i do ESP32-C6.

Reszta sekcji USB i zasilania po tym przeniesieniu:

- VBUS z J1 do FB1 zostaje ścieżką 0,8 mm (szyjka 0,6 mm na landzie gniazda, jak w [nets.md](nets.md)). Pin 5 D1 jest wpięty w pętlę spinającą oba rzędy VBUS, nie w szereg z FB1. `/VBUS_FILT`, U3, L4 i kondensatory ładowarki bez zmian.
- CC1/CC2: R1 i R2 nadal 5,1 kΩ do GND, R40 i R41 nadal 10 kΩ na ADC. CC2 schodzi na B.Cu na odcinku około 2 mm.
- DRC tej płytki: 0 niepołączonych. Odstęp ścieżki VBUS 0,8 mm przy pinie 5 D1 od padów D+ i D− to 0,25 mm, przy minimum 0,15 mm.
- Masa D1 pin 2 ma przelotkę GND 1,1 mm dalej, na (32,6; 41,5).
- D− łączy piny A7 i B7 pętlą po lewej stronie padów gniazda (x ≈ 27,8). To odnoga około 4 mm, nie droga sygnału, gdy wtyczka siedzi na B7. Dla USB full-speed bez znaczenia. D+ i D− po stronie MCU różnią się o około 4 mm.

### 8. VBUS_FILT: pojedyncze przelotki na zmianie warstwy [OK, NIE TRZEBA]

**Waga:** wycofane · **Gdzie:** PCB, przelotki `/VBUS_FILT` na (35,2; 35,5) i (42,4; 42,5)

**Ponowne sprawdzenie 2026-10-13, także po przeniesieniu D1 (plik PCB z 08:13).** Przelotki `/VBUS_FILT` bez zmian: (35,20; 35,50) i (42,40; 42,50), pad 0,8 mm, otwór 0,3 mm. Cały prąd tej sieci przechodzi przez nie szeregowo. Odcinek na B.Cu ma 11,2 mm i szerokość 0,8 mm. Nowa pętla VBUS przy pinie 5 D1 jest przed FB1, na `/VBUS`, i nie dokłada przelotki ani zwężenia na drodze do tych dwóch.

Druga przelotka nie jest potrzebna. Przy metalizacji otworu 18 µm (typowy dolny zakres JLCPCB) przekrój
ścianki to π · 0,3 mm · 0,018 mm ≈ 0,017 mm², rezystancja odcinka 1,6 mm to około 1,6 mΩ. Przy 1,5 A
(sufit IINDPM z [001](001-requirements.md)) spadek na jednej przelotce to około 2,4 mV, a moc około 4 mW.
Przy sprzętowym limicie 500 mA (PSEL do REGN) jest to trzy razy mniej.

Węższe od tej przelotki są już zaakceptowane szyjki tej samej sieci na F.Cu: 0,35 mm przy U3
(0,35 · 0,035 mm ≈ 0,012 mm²) i krótkie 0,2 mm przy padach. [nets.md](nets.md) przewiduje szyjkę 0,35 mm
właśnie tam. Przelotka ma więcej miedzi niż ta szyjka.

### 9. Symbole ESP32-C6, SGM41511 i NCP167BMX330 bez biblioteki

**Waga:** niska · **Gdzie:** `longfred-v1a/longfred-v1a/longfred.kicad_sym`, `sym-lib-table`

**Problem.** Commit `865adfe` dodał projektową tablicę `sym-lib-table` z biblioteką `longfred` zawierającą tylko
`OLED_Waveshare_0.96in_26x26mm`. Globalny wpis `longfred` wskazywał na `longfred-v1/longfred.kicad_sym`,
które ten sam commit usunął. U1, U3 i U4 istnieją więc tylko jako kopie wbudowane w schemat. Schemat
i netlista są poprawne, ale „Uaktualnij symbol z biblioteki” albo ponowne wstawienie tych układów się nie uda,
a ERC pokazuje 3 ostrzeżenia `lib_symbol_issues`.

**Kroki:**

1. Zapisz wbudowane symbole U1, U3 i U4 do `longfred.kicad_sym` w projekcie (Konnect, toolset `library`,
  albo w edytorze symboli: otwórz U1 ze schematu, „Zapisz jako…” do biblioteki `longfred`, to samo dla U3 i U4).
   Dla U3 zapisz **kopię ze schematu** — jest sprawdzona z kartą (review-3 #14).
2. Usuń z globalnej tablicy symboli martwy wpis `longfred` → `longfred-v1/longfred.kicad_sym`
  (Preferencje → Zarządzaj bibliotekami symboli), żeby inne projekty nie zgłaszały brakującej biblioteki.
3. ERC — `lib_symbol_issues` mają zniknąć.



### 10. SW15 bez numeru LCSC

**Waga:** niska · **Gdzie:** schemat, SW15 (EC11)

**Problem.** [002-sbom.md](002-sbom.md) mówi, że enkoder EC11E15244B2 (C470754) idzie w zamówieniu i jest lutowany
ręcznie. Na schemacie SW15 nie ma `LCSC Part #`, ale jest w BOM i w pliku pozycji. JLCPCB zgłosi pozycję
bez numeru.

**Kroki:** albo wpisz `LCSC Part #` = `C470754` (jeśli JLCPCB ma go dostarczyć lub wlutować w usłudze THT),
albo zaznacz „Wyklucz z listy materiałowej” i „Wyklucz z plików położeń”, jeśli kupujesz i lutujesz sam.
`F8`, próbny eksport BOM/CPL.

### 11. Dokumentacja nie nadąża za płytką [ZROBIONE]

**Waga:** niska · **Gdzie:** `plans/`, `README.md`

Zapisane w [README](../README.md), [001](001-requirements.md), [004](004-schematic.md), [002](002-sbom.md)
i [components.md](components.md):

- projekt KiCad to `longfred-v1a/`, nie `longfred-v1-err/`;
- obrys **144,15 × 35,35 mm**, wydłużony pod J9;
- **J5** to goldpin 2×5 (e-ink albo OLED 0,91" kablem), **J9** to otwory pod moduł Waveshare 0,96" SPI, nie oba naraz;
- **U5 na B.Cu**, żeby enkoder stał bliżej przycisków: jest tam miejsce, a na drugiej stronie potrzeba dużo mniej przelotek;
- C7/C8 = 15 pF / C1548, C11 = 1 µF / C52923, C25 w wierszu 22 µF, C26 i C27 = 100 nF przy VDD U5 i U6, C28 = 100 nF na `/VBUS` przy D1.

Zostaje poza dokumentacją: na symbolu J5 jest jeszcze LCSC **C492406** (goldpin 1×7); docelowy 2×5 to **C492422**. C28 jest w SBOM, na schemacie go nie ma. Opisy C26 i C27 na schemacie są skopiowane z C10 i nadal mówią o U1.28, choć sieci to +3V3 i GND.



### 12. 100 nF na surowym VBUS przy D1 (opcjonalne)

**Waga:** opcjonalna · **Gdzie:** schemat, sieć `/VBUS` (przed FB1)

Konnect zgłasza jako „błąd” brak kondensatora na `/VBUS`. To heurystyka: wejście ładowarki ma C1 100 nF
i C2 1 µF na `VBUS_FILT`, a za RBFET-em 22 µF na PMID, więc ładowarka jest poprawnie odsprzęgnięta. Typowa
aplikacja USBLC6-2SC6 ma jednak 100 nF między VBUS a GND tuż przy pinie 5, co poprawia skuteczność ochrony.
Jeśli jest miejsce przy D1 (38,5; 36,5) — dodaj 100 nF 0402. Sumaryczna pojemność na VBUS pozostaje
daleko poniżej limitu 10 µF z USB.

### 13. Kolejność pinów J7 a płytka KY-040 (do sprawdzenia)

**Waga:** do sprawdzenia · **Gdzie:** J7 (115,8; 35,3–45,46)

J7 ma kolejność 1 B, 2 A, 3 GND, 4 GND, 5 SW. Typowa listwa KY-040 to CLK (A), DT (B), SW, +, GND —
nie pasuje w żadnej orientacji. Jeśli moduł KY-040 ma być wpięty w J7 swoją listwą, przewody trzeba skrzyżować,
a pin „+” modułu (zasila jego rezystory podciągające 10 kΩ) trafiłby na GND — rezystory stałyby się
ściągającymi i enkoder by nie działał. W review-3 #8 przymiarka potwierdziła tylko otwory montażowe.
Sprawdź, jak J7 ma być używany; jeśli z KY-040 przez listwę — pin 4 powinien być na +3V3, a kolejność
dopasowana do modułu.

---



## Przy zamówieniu



### 14. Kontrola impedancji i stackup

Bez zmian względem review-3 #17: Layers 4, 1,6 mm, **Impedance Control = Yes**, stackup **JLC04161H-3313**,
ENIG. Tor RF 0,16 mm z odstępem 0,3 mm na prepregu 0,0994 mm — sprawdzić w kalkulatorze JLCPCB
(CPWG, L1 odniesienie L2, cel 50 Ω). Przelotki w padach termicznych U1 (0,2 mm) i U3 są otwarte — JLCPCB
zwykle to akceptuje; „Epoxy Filled & Capped” jest opcją, nie wymogiem.

### 15. Ramki technologiczne a J1

Bez zmian względem review-3 #18. Obrys J1 wychodzi 0,47 mm poza lewą krawędź (x = 21,53 wobec 22,0).
Ramki tylko na **górnej i dolnej** krawędzi, w uwagach: „J1 overhangs left board edge by 0.5 mm intentionally;
please add rails only on top and bottom edges”.

### 16. Montaż dwustronny i części ręczne

- SMT na obu stronach: F.Cu (elektronika) i B.Cu (SW1–SW14, J6, U5, R22, R42). JLCPCB liczy to jako dwie strony
montażu.
- Montaż ręczny (DNP lub THT): SW15 (punkt 10), J5, J7, J8, J9, moduł OLED, przełącznik MTS-102 przy H3.
- Fiducjale FP3/FP6 i FP2/FP5 leżą ok. 2 mm od prawej krawędzi. Przy ramkach dodanych przez JLCPCB
i tak dostaną fiducjale na ramkach; jeśli DFM zgłosi uwagę, można je przesunąć o 1–2 mm do środka.

---



## Uruchomienie i firmware



### 17. Wspólne INTA obu MCP23017: `IOCON.ODR = 1` obowiązkowo

**Waga:** firmware (warunek poprawnej pracy) · **Gdzie:** `input/expander.rs`

U5.20 i U6.20 są zwarte na `/MCP_INTA` z R22 10 kΩ do 3V3 (GPIO11). Po resecie wyjścia INT MCP23017 są
push-pull. Gdy jeden układ ściągnie linię, a drugi trzyma stan wysoki, wyjścia walczą ze sobą. Przy starcie
**najpierw** w obu układach `IOCON.ODR = 1` (open-drain), dopiero potem `GPINTEN` i przerwanie na GPIO11.
Do tego, jak w review-3 #29: `GPPU = 0xFF`, `IODIR = 0x7F` dla portów z GPx7. Po każdym resecie ESP32-C6
konfigurować od nowa (MCP nie resetuje się razem z procesorem, chyba że firmware przełączy `MCP_RST`).

### 18. Enkoder bez zewnętrznych podciągnięć

**Waga:** firmware · **Gdzie:** konfiguracja GPIO0, GPIO1, GPIO2

Na `ENC_A`, `ENC_B` i `ENC_SW_MCU` nie ma rezystorów podciągających na płytce. Styki enkodera zwierają do GND,
więc firmware musi włączyć wewnętrzne podciągnięcia ESP32-C6 na GPIO0–2. Z 10 nF i ok. 45 kΩ stała czasowa
narastania to ok. 0,45 ms — wystarcza przy normalnym kręceniu, przy bardzo szybkim obrocie możliwe gubienie
kroków. Do wybudzania z deep sleep GPIO0 musi mieć włączone podciągnięcie domeny LP (`rtc_gpio_pullup_en`
lub odpowiednik w esp-hal), inaczej pin zostanie wiszący i urządzenie obudzi się samo albo wcale.
Jeśli w testach enkoder będzie gubił kroki, w następnej rewizji dodać 10 kΩ do 3V3 na A/B.

### 19. Punkty uruchomieniowe z review-3

Bez zmian i nadal aktualne: #22 kolejność pinów pakietu (płytka nie ma ochrony przed odwrotną polaryzacją),
#23 NTC pakietu (bez niego brak ładowania), #24 kołyska musi być włączona przy programowaniu,
#25 antena przed startem radia, #26 montaż J5/J9 i kolejność VCC/GND modułu, #27 pomiar odchyłki kwarcu,
#28 watchdog i rejestry SGM41511 (punkt bezpieczeństwa: po wygaśnięciu watchdoga ICHG = 2040 mA,
VREG = 4,208 V), #30 wybudzanie tylko z GPIO0–7, #31 współczynnik dzielnika baterii.

---



## Stan punktów z review-3


| # review-3    | Temat                                            | Stan w tym przeglądzie                                                                                         |
| ------------- | ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| 1             | Przelotki GND przy u.FL                          | OK po przeniesieniu J4: (45,9; 26,3) i (51,0; 26,3), 0,2–0,3 mm od padów                                       |
| 2             | Przelotki przy C14/C15/C16                       | OK, ≤ 0,05 mm, poza padami                                                                                     |
| 3             | Płotek przelotek wzdłuż RF                       | OK, nowy tor ma 19 przelotek GND w pasie 1,6 mm                                                                |
| 4             | Zszycie wylewek                                  | Bez zmian, zaakceptowane                                                                                       |
| 5             | C7/C8 15 pF                                      | OK na schemacie i płytce; SBOM nieaktualny (punkt 11)                                                          |
| 6             | C25 na SYS                                       | OK; SBOM bez C25 (punkt 11)                                                                                    |
| 7             | Przelotki w padach                               | OK; Y1.2 nachodzi pierścieniem 0,05 mm, C7.2 i C14.2 ~0,01–0,02 mm — przelotki zakryte maską, otwór poza padem |
| 8             | Footprint EC11                                   | Zamknięte przymiarką; J7 — punkt 13                                                                            |
| 9             | Nakrętka MTS-102 przy H3                         | Poprawione: H3 na (108,9; 43,16), ok. 6,7 mm do narożnika korpusu J6. Przymiarka nakrętki nadal zalecana       |
| 10–13, 15, 16 | Sitodruk, DNP C16, biblioteki J7/J8, przewód, TP | OK                                                                                                             |
| 14            | Symbol U3                                        | Ostrzeżenie wykluczone w ERC; teraz U3 nie ma w ogóle źródła w bibliotece (punkt 9)                            |
| 17, 18        | Impedancja, ramki                                | Nadal do zrobienia przy zamówieniu (punkty 14, 15)                                                             |
| 19, 21        | Filtr LC VDDA3P3, ESD anteny                     | Odłożone na rev2, bez zmian                                                                                    |
| 20            | C11 1 µF                                         | OK wartościowo; położenie — punkt 6                                                                            |
| 29            | INTA U6                                          | Podłączone sprzętowo; wymóg `ODR = 1` — punkt 17                                                               |


