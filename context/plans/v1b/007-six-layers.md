# 007 — Przejście na 6 warstw

Data: 2026-12-03. Wejście: [002-changes.md](002-changes.md) §5.5 (wymagania do layoutu), [003-schematics.md](003-schematics.md) §3 (wiązki), [004-pre-review-1.md](004-pre-review-1.md) §4.4–§4.5 (stackup, pas 5 V), [005-nets.md](005-nets.md) (szerokości), [006-loconet-optional-port.md](006-loconet-optional-port.md) (trasa `/LN_*`). Stan płytki: `boards/longfred-v1b/longfred-v1b.kicad_pcb` z 2026-12-01, DRC `kicad-cli` z 2026-12-03.

Pewność jak w 004: **[SPRAWDZONE]** — w pliku płytki albo w karcie; **[ANALIZA]** — rachunek z danych w repo; **[DO WERYFIKACJI]** — wiedza spoza repo, do potwierdzenia przed zamówieniem.

## 0. Decyzja (2026-12-03)

| # | Decyzja | Dlaczego |
|---|---|---|
| 1 | **Płytka v1b ma 6 warstw**, grubość 1,6 mm, ENIG — jak dotąd | Mechanika (obudowa, złącza THT, wysokości nad B.Cu) bez zmian |
| 2 | Układ **SIG / GND / PWR / SIG / GND / SIG**: F.Cu – In1 GND – In2 zasilanie – **In3 sygnały (nowa)** – **In4 GND (nowa)** – B.Cu | Zawartość In1 i In2 zostaje na miejscu; KiCad dokłada In3 i In4 między In2 a B.Cu |
| 3 | **B.Cu odnosi się do In4 (GND)**, nie do dzielonej In2 | Zamyka problem z 004 §4.4 u źródła, zamiast obchodzić go regułami |
| 4 | **In3 to warstwa długich, wolnych linii** przez całą płytkę (§4) | Brakujące połączenia to w połowie właśnie takie linie; na 4 warstwach nie mają gdzie iść bez cięcia In2 albo B.Cu |
| 5 | Zastępuje decyzję z 004 §10 („§4.4–§4.5 warstwy … Inny stackup — nie”) | Stan płytki z 2026-12-01 pokazał, że reguły z 002 §5.5 nie dały się dotrzymać przy dokańczaniu routingu (§1) |

Priorytety z 000 §2 bez zmian. Koszt PCB rośnie, montaż ten sam; mieści się w 000 §6 („optymalizacje, które zwiększają koszt kitu, są dopuszczalne, jeśli poprawiają … odporność ESD”), a do tego odblokowuje routing.

## 1. Stan płytki przed zmianą (2026-12-01)

[SPRAWDZONE] w `longfred-v1b.kicad_pcb`:

| Co | Stan | Wymaganie | Skutek |
|---|---|---|---|
| Stackup | JLC04161H-3313: F.Cu – 0,0994 – In1 – 1,265 rdzeń – In2 – 0,0994 – B.Cu | — | B.Cu ma najbliżej In2 |
| In1 | strefa GND; jedna ścieżka `/FLASH_CS` 6,8 mm | ciągła GND (002 §5.5) | OK, do usunięcia ta ścieżka |
| In2 | strefa +3V3 (priorytet 1) + **~310 mm ścieżek**: `/VIN_LDO` 151 mm (0,5 mm), `/usb-a/USB_5V_SW` 110 mm (**0,8 mm**), `/VBUS` 48 mm (0,4–0,8 mm, odczep do detekcji USB0) | +3V3 z wypełnieniem GND, pas 5 V ≥ 2,5 mm | Płaszczyzna pocięta na pasy wzdłuż płytki |
| B.Cu nad szczelinami In2 | **46 przecięć** ścieżek B.Cu ze ścieżkami In2: I²C (10), EPD (10), przyciski i joystick (9), `MCP_INTA`, `SW_ESTOP`, CC1/CC2, flash, USB0, **USB1** | B.Cu nad jednym obszarem In2, granice pod kątem prostym przy 100 nF (002 §5.5) | Przerwy w drodze powrotnej → prąd wspólny (004 §4.4) |
| **Para USB1 (W1)** | `/USB_A_DP` 40,6 mm F.Cu + **59,0 mm B.Cu**, `/USB_A_DM` 36,7 + **63,1 mm B.Cu**; **9 i 8 przelotek**; obie linie przecinają `/VIN_LDO` na In2 | F.Cu nad In1, bez przelotek (003 §3 W1) | Największe odstępstwo EMC na płytce |
| Pas 5 V | 0,8 mm × ~110 mm na 15,2 µm ≈ **0,16 Ω** [ANALIZA] | ≥ 2,5 mm (~41 mΩ) | Na gnieździe w najgorszym razie 4,93 V − 0,5 A × (0,070 + 0,156 + 0,135 Ω) ≈ **4,75 V** — na samej granicy normy |
| Niepołączone | **26** (DRC) | 0 | §1.1 |
| Poza obrysem | **SW17** (74,6; 17,9), **R56** (79,9; 17,1), **J14** TC2030 (115,7; 188,3) | SW17 x ≈ 38,9 (obudowa), J14 przy U1 (W7) | Linie RESETN i SWD nie mają celu |

DRC zgłasza też 134 błędy clearance, 38 hole_clearance, 199 solder_mask_bridge i 5 copper_edge_clearance — **6 warstw ich nie usuwa**, to osobna praca.

### 1.1 Niepołączone sieci i co z nimi robi In3

| Grupa | Sieci | Na 6 warstwach |
|---|---|---|
| Długie, wolne, przez płytkę | `/USB_A_EN` (U9 x 55 ↔ U1 ↔ U10 x 162), `/USB_A_OC` (U10 x 158 → U1, ~80 mm), `/LN_RX`, `/LN_TX` (U11/C75 x 34–56 → U1), `/BAT_CELL` (R7 → strefa ogniwa), `/USB_A_5V` detekcja (J11 x 155 → pin 36) | **In3** (§4) |
| RESETN, SWD | `/EN` (R56 → pin 32, → J14), `/SWDIO`, `/SWCLK`, `/SWO` | najpierw **rozmieścić SW17, R56, J14** w obrysie; potem RESETN na In3, SWD F.Cu (W7) |
| +3V3 przy U1 | pady 15, 25, 95, 96, 100, FB3, odcinki przy U1 | przelotki do In2 jak dotąd — liczba warstw nic nie zmienia |
| Serwis | `/U0RXD`, `/U0TXD` → TP1/TP2 (B.Cu) | lokalnie, F.Cu albo B.Cu |
| GND | SW17, J14, zszycie stref F.Cu ↔ B.Cu przy x 22 | po rozmieszczeniu; In4 dokłada drogę GND |

## 2. Stackup

**JLC06161H-3313** — [SPRAWDZONE 2026-12-03] na `jlcpcb.com/impedance` (sekcja „6-Layer Impedance Control Stackup”): F.Cu 0,035 – prepreg 3313 **0,0994** (εr 4,1) – In1 0,0152 – rdzeń **0,55** (εr 4,6) – In2 0,0152 – prepreg 2116 **0,1088** (εr 4,16) – In3 0,0152 – rdzeń **0,55** – In4 0,0152 – prepreg 3313 **0,0994** – B.Cu 0,035 mm. Suma ~1,54 mm (rachunek); strona nie mówi wprost, że to stack 1,6 mm — potwierdzić przy zamówieniu (tolerancja grubości ±10 %). Prepreg zewnętrzny jest ten sam co w JLC04161H-3313, więc para USB nad In1 ma tę samą geometrię co dziś.

| # | Warstwa | Dielektryk pod spodem | Rola | Odniesienie dla |
|---|---|---|---|---|
| L1 | **F.Cu** (35 µm) | prepreg 3313 0,0994 mm | sygnały, MCU, przetwornice, para USB1 | — |
| L2 | **In1** (15,2 µm) | rdzeń 0,55 mm | **GND ciągła** | F.Cu |
| L3 | **In2** | prepreg 2116 0,1088 mm | **zasilanie**: +3V3 płaszczyzna, pas 5 V, `/VIN_LDO`; reszta wypełniona GND | In3 (blisko) |
| L4 | **In3** (nowa) | rdzeń 0,55 mm | **sygnały wolne, długie** (§4) | — |
| L5 | **In4** (nowa) | prepreg 3313 0,0994 mm | **GND ciągła** | B.Cu, In3 (dalej) |
| L6 | **B.Cu** (35 µm) | — | lico: przyciski, enkoder, joystick, U5, dioda stanu; sygnały lokalne | — |

- **Grubość miedzi wewnętrznej**: kalkulator impedancji podaje 0,0152 mm, strona 6-layer — „0,5 oz / 1 oz / 2 oz (17,5 / 35 / 70 µm)” [DO WERYFIKACJI, która wartość jest domyślna]. Rachunki niżej zakładają 15,2 µm. Przy 1 oz wewnątrz spadki na In2 maleją ~2×.
- **In3 leży ~5× bliżej In2 (zasilanie, 0,109 mm) niż In4 (GND, 0,55 mm).** Prąd powrotny linii In3 płynie głównie w In2. Stąd reguły w §3.
- **Para USB1 na F.Cu nad In1**: prepreg zewnętrzny ten sam typ co dziś, więc geometria klasy `USB` 0,15 / 0,17 mm powinna zostać. Potwierdzić kalkulatorem dla stackupu 6-warstwowego przed zamówieniem z kontrolą impedancji (004 §1).

## 3. Reguły na warstwę

**F.Cu**
- Para USB1 (W1) **wraca na F.Cu, bez przelotek**, korytarzem y ≈ 26,5–28 (003 §3). Długie linie, które dziś zajmują F.Cu, schodzą na In3 — to robi miejsce na korytarz.
- Przetwornice, odsprzęganie, kwarc — bez zmian (002 §5.4).

**In1 — GND**
- Ciągła, bez ścieżek. Usunąć 6,8 mm `/FLASH_CS`.

**In2 — zasilanie**
- +3V3 płaszczyzna od Q5/C5 (003 §2.2). Pas 5 V **≥ 4 mm** (§6), `/VIN_LDO` 0,5–0,8 mm — oba wzdłuż dolnej krawędzi, cofnięte ≥ 1 mm od brzegu.
- **Na In2 nie ma sygnałów.** `/USB_A_EN`, `/USB_A_OC`, `/USB_A_5V` (detekcja), odczep `/VBUS` → R70 schodzą na In3.
- Obszar poza szynami wypełniony GND, zszyty przelotkami z In1/In4.

**In3 — sygnały wolne**
- Tylko linie z §4: GPIO, I²C, przerwania, ADC, RESETN, LocoNet, sterowanie portu. **Żadnych linii z SPI ekranu ani flasha z SLEW = 1, żadnych zegarów, żadnej pary USB.**
- Linia In3 biegnie **nad jednym obszarem In2** (+3V3 albo GND-wypełnienie) albo **wzdłuż pasa, którym steruje** (W6 pod pasem 5 V — 003 §3). Granicę obszarów In2 przecinać pod kątem prostym, przy kondensatorze 100 nF między obszarami.
- Kierunek główny: wzdłuż płytki (x). Krótkie odcinki w poprzek.
- ≥ 5 mm od rzutu węzłów SW (U3/L4, U9/L6, L5) — przetwornice są na F.Cu, ale ich pole przechodzi przez płytkę.
- Odstęp ≥ 1 mm od krawędzi płytki.

**In4 — GND**
- Ciągła pod całą płytką; wycięcia tylko na otwory THT i NPTH.

**B.Cu**
- Odniesienie: In4. Przejścia F.Cu ↔ B.Cu: przelotka GND obok przelotki sygnałowej (oba odniesienia to GND).
- Zostają linie lokalne lica: przyciski → RN1–RN4 → U5, joystick J6 → RN5/RN6 → U6, enkoder, EStop, dioda stanu. Długie odcinki I²C i EPD schodzą na In3.

**Wszystkie warstwy**
- Szew masy po obwodzie co ≤ 5 mm łączy F.Cu, In1, In4, B.Cu i wypełnienie GND In2.
- Przelotki zszywające GND przy każdym przejściu sygnału F.Cu/B.Cu ↔ In3.

## 4. Co idzie na In3

| Wiązka / sieć | Od → do | Długość | Dziś | Na 6 warstwach |
|---|---|---|---|---|
| W3 `/I2C_SDA`, `/I2C_SCL`, `/CHG_INT`, `/MCP_INTA` | U1 piny 70–73 → U3, U5 (lewo); U6, J10, J5 (prawo) | ~110 mm | B.Cu, przecina In2 12× | In3, odejścia do U5 (B.Cu) i U3/U6 (F.Cu) przelotkami |
| W4 EPD (prawa gałąź) `/EPD_DC`, `/EPD_CS`, `/EPD_RST`, `/EPD_BUSY`; SCK/MOSI tylko przy SLEW = 0 | punkt rozejścia przy U1 → J10 | ~55 mm | F.Cu + B.Cu | In3; SCK/MOSI najlepiej F.Cu nad In1 (004 §4.4), In3 dopuszczalne przy SLEW = 0 (002 §5.4) |
| W6 `/USB_A_EN`, `/USB_A_OC` | U1 80/65 ↔ U9, U10 | ~30 / ~80 mm | **niepołączone** (plan: In2) | In3, pod pasem 5 V |
| `/USB_A_5V` detekcja | J11 → pin 36 | ~75 mm | **niepołączone** (plan: In2) | In3, przelotka obok U1 |
| W9 `/BAT_CELL` (odczep do R7), `/CC1`, `/CC2` | strefa ogniwa / J1 → U1 22–24 | ~65–70 mm | `BAT_CELL` niepołączony, CC na B.Cu | In3, dzielniki i filtry przy pinach (005) |
| `/VBUS` → R70 (detekcja USB0) | odczep za D1 → R70 przy pinie 78 | ~45 mm | In2, 0,4–0,8 mm | In3, 0,2 mm |
| RESETN `/EN` | R56 przy SW17 → pin 32 | ~55 mm | **niepołączone**, SW17/R56 poza obrysem | In3, ostatnie ≤ 3 mm F.Cu (003 §3) |
| `/LN_RX`, `/LN_TX` | U11, C75 → U1 74/77 | ~50 mm | **niepołączone** | In3, ≥ 5 mm od rzutu L4/L6, nie w poprzek pasa 5 V (006 §6) |
| W5 `/SW_ESTOP` (długi odcinek) | SW12 → pin 1, gałąź do U5 | ~40 mm | B.Cu | In3 albo B.Cu nad In4 — oba dobre |

Kolejność wejścia na In3 (z lewej): `/LN_RX`, `/LN_TX` i `/VBUS` → R70 przy strefie przetwornic; W3 i W9 przez środek; W6 i `/USB_A_5V` wzdłuż dolnej krawędzi pod pasem 5 V.

### 4.1 Lista robocza — sieć po sieci (stan pliku 2026-12-03 08:39)

[SPRAWDZONE] długości z `longfred-v1b.kicad_pcb`, niepołączone z DRC `kicad-cli` z wypełnieniem stref. Współrzędne w mm (KiCad). Szerokość „klasa” = z klasy sieci w `.kicad_pro`.

**A. Do poprawy — łamią reguły `6L:` (75 zgłoszeń DRC)**

| # | Sieć | Od → do | Dziś | Docelowo | Szerokość | Uwagi |
|---|---|---|---|---|---|---|
| A1 | `/USB_A_DP`, `/USB_A_DM` | U1.34/35 → D4 → J11 | F.Cu 41/37 mm + **B.Cu 59/63 mm**, **9/8 przelotek** | **F.Cu, 0 przelotek** | klasa USB, para 0,15 / 0,17 | Korytarz y ≈ 26,5–28 nad otworami J6, przy x ≈ 150 w dół do D4/J11 (003 §3 W1). Przelotki GND wzdłuż pary co ~3 mm |
| A2 | `/VBUS` (odczep do detekcji USB0) | za D1 → R70 przy U1.78 (~x 40 → 84, y 51–54) | **In2 48 mm**, 0,8 mm | **In3** | 0,2 mm (ręcznie; klasa VBUS daje 0,8) | Tor mocy VBUS (J1 → D1 → FB1 → U3) zostaje na F.Cu |
| A3 | `/FLASH_CS` | U1 → U2 | F.Cu 5,6 + B.Cu 8,1 + **In1 6,8 mm** | **F.Cu** (W2), ewentualnie odcinek B.Cu | 0,2 | In1 ma być bez ścieżek |

**B. Do poprawy — zasilanie na In2**

| # | Sieć | Od → do | Dziś | Docelowo | Szerokość | Uwagi |
|---|---|---|---|---|---|---|
| B1 | `/usb-a/USB_5V_SW` (pas 5 V) | FB2.2 → C61/C60 → U10.1 | In2 110 mm, **0,8 mm** | **In2** | **4,0 mm** (klasa `5V_BUS`) | Już dziś 7 błędów clearance 0,2 mm: przelotki `EPD_SCK`, `EPD_DC`, `MCP_INTA`, `SW_F1`, `SW_S1`, `SW_S2` stoją w pasie. Po poszerzeniu do 4 mm przelotki innych sieci muszą wyjść z pasa — planować je przy przenoszeniu C1–C5 na In3. ≥ 3 przelotki na końcach; port do 0,86 A od 2026-12-03 (008 §6.1 #4) |
| B2 | `/VIN_LDO` | J3 → U4, → J10 | In2 151 mm, 0,5 mm | **In2** | **0,8 mm** | Obok pasa 5 V przy dolnej krawędzi, ≥ 1 mm od brzegu |

**C. Do poprawy — długie linie z B.Cu na In3 (§4)**

| # | Sieć | Od → do | Dziś | Docelowo | Szerokość | Uwagi |
|---|---|---|---|---|---|---|
| C1 | `/I2C_SDA`, `/I2C_SCL` | U1.71/72 → U3, U5 (lewo); U6, J10, J5 (prawo) | F.Cu 55/64 + **B.Cu 92/88 mm**, 10/6 przelotek | **In3** (pień), odejścia F.Cu (U3, U6) i B.Cu (U5) | 0,2 | Przelotka GND przy każdej przelotce sygnałowej |
| C2 | `/CHG_INT`, `/MCP_INTA` | U1.70 → U3; U1.73 → U5/U6 | B.Cu 25 / 47 mm | **In3**, razem z C1 | 0,2 | Przelotka `MCP_INTA` dziś koliduje z pasem 5 V (B1) |
| C3 | `/EPD_DC`, `/EPD_CS`, `/EPD_RST`, `/EPD_BUSY` | rozejście przy U1 → J10 (prawa gałąź) | B.Cu 66 / 49 / 52 / 59 mm | **In3** | 0,2 | Lewa gałąź do J5 (~15 mm) zostaje na F.Cu. Przelotka `EPD_DC` koliduje z pasem 5 V |
| C4 | `/EPD_SCK`, `/EPD_MOSI` | R (22 Ω) przy U1 → J10, J5 | F.Cu 62/60 + B.Cu 34/36 mm | **F.Cu nad In1**; In3 tylko przy SLEW = 0 | 0,2 | Zegar SPI — najlepiej bez zmiany warstwy. Przelotka `EPD_SCK` koliduje z pasem 5 V |
| C5 | `/CC1`, `/CC2` (W9) | J1 → D6/D7 → R1/R2 → R40/R41 → U1.22/24 | F.Cu 72/69 + B.Cu 25/19 mm | **In3** (długi odcinek), końce F.Cu | 0,2 | Filtr R40/C68, R41/C69 przy U1 (005) |
| C6 | `/SW_ESTOP` | SW12 → U1.1, gałąź → U5 | B.Cu 42 mm | **B.Cu** zostaje (teraz nad In4 GND) albo In3 | 0,2 | Element pod palcem — R42 przy U1 |
| C7 | `/USB_DP`, `/USB_DN` (USB0, W10) | J1 → D1 → R3/R4 → U1.97/98 | F.Cu 52/40 + B.Cu 17/33 mm, 4/6 przelotek | **F.Cu albo B.Cu, parą** — dopuszczalne jak jest | klasa USB | Teraz B.Cu ma GND In4 pod spodem. Ograniczyć przelotki; przy każdej przelotce GND obok |
| C8 | linie lokalne lica: przyciski → RN1–RN4 → U5, `JOY_*` → RN5/RN6 → U6, enkoder, dioda stanu | — | B.Cu | **B.Cu** zostaje | 0,2 | Bez zmian; In4 pod spodem |

**D. Do podłączenia — 27 niepołączonych**

| # | Sieć | Od → do (mm) | Długość | Warstwa | Szerokość | Uwagi |
|---|---|---|---|---|---|---|
| D1 | — | **rozmieszczenie: SW17 (dziś 74,6; 17,9), R56 (79,9; 17,1), J14 (115,7; 188,3)** | — | — | — | Poza obrysem. SW17 na x ≈ 38,9 (obudowa, 003 §0), R56 przy SW17, J14 ≤ 10 mm od U1.12/13/21. **Blokuje D2–D4** |
| D2 | `/EN` (RESETN) | R56 → U1.32 (89,1; 30,7); U1 → J14.3 | ~55 mm / ≤ 10 mm | **In3**, ostatnie ≤ 3 mm F.Cu; do J14 F.Cu | 0,2 | Po D1. Nie równolegle do pary W1 |
| D3 | `/SWDIO`, `/SWCLK`, `/SWO` | U1 (92,7; 42,7) / (94,1; 41,8) / (90,9; 39,9) → J14 | ≤ 10 mm | **F.Cu** (W7) | 0,2 | Po D1 |
| D4 | GND, +3V3 do SW17 / J14 | pady SW17.1, J14.5, J14.1 | — | przelotka do In1/In4 (GND), do In2 (+3V3) | — | Po D1 |
| D5 | +3V3 przy U1 (6 przerw) | (74,3–75,7; 47,9–49,6), (80,7–83,5; 31,8–32,6), (86,4–90,5; 49,5–53,0), pady U1.95/96/100, U1.25 (94,1; 35,8) ↔ (94,1; 40,8) | 1–5 mm | **F.Cu** + przelotka do płaszczyzny In2 przy każdym kondensatorze | 0,4 (klasa 3V3) | Pin → C 100 nF → przelotka (005) |
| D6 | +3V3 FB3 | FB3.1 (100,8; 38,1) → (95,0; 40,8) | ~6 mm | **F.Cu** albo przelotka do In2 | 0,4 | Przed ferrytem VDDA (002 §5.4) |
| D7 | `/BAT_CELL` (pomiar) | strefa ogniwa (66,0; 51,5) → R7 przy U1 (99,5; 35,1) | ~38 mm | **In3** | 0,2–0,5 | Odczep do ADC — prąd µA; tor mocy `/BAT_CELL` zostaje F.Cu 1,0 mm |
| D8 | `/USB_A_5V` (detekcja VBUS) | U1.36 (87,5; 32,4) → gniazdo (153,7; 34,2) | ~66 mm | **In3** | 0,2 (ręcznie) | Tor mocy przy J11 (U10.OUT → C70 → J11) zostaje F.Cu 0,8 mm |
| D9 | `/USB_A_OC` | przelotka przy U1 (80,1; 42,8) → R66/U10 (158,2; 31,8) | ~80 mm | **In3**, pod pasem 5 V | 0,2 | W6 |
| D10 | `/USB_A_EN` | U9.2 (55,7; 33,0) → U1.80 (82,5; 49,5) → U10.3 (161,8; 31,9) | ~30 + ~80 mm | **In3**, pod pasem 5 V | 0,2 | W6 |
| D11 | `/LN_RX` | U1.74 (78,8; 47,3) → U11.1 (34,0; 28,0) | ~50 mm | **In3** | 0,2 | ≥ 5 mm od rzutu L4/L6; nie w poprzek pasa 5 V (006) |
| D12 | `/LN_TX` | R77 (80,9; 52,2) → C75 (56,4; 28,7, B.Cu) | ~35 mm | **In3** | 0,2 | Obok `/LN_RX` |
| D13 | `/U0RXD`, `/U0TXD` | U1 (88,5; 50,8) / (89,5; 50,6) → TP2 (94,7; 55,4) / TP1 (97,2; 55,4), B.Cu | ~8 mm | **F.Cu** + przelotka przy TP | 0,2 | W8 |
| D14 | GND — wyspy wylewki F.Cu | strefa GND F.Cu ↔ In1, ↔ B.Cu, wyspy między sobą | — | przelotki zszywające F.Cu–In1–In4–B.Cu | — | Szew masy co ≤ 5 mm; wyspy bez przelotki usunąć albo zszyć |

**Kolejność:** D1 → A1 (korytarz W1 zanim F.Cu się zapełni) → A2, A3 → C1–C5 (zwalniają B.Cu, przelotki poza pasem 5 V) → B1, B2 → D2–D14 → D14 szew masy → DRC.

## 5. Co się nie zmienia

- Rozmieszczenie stref (003 §1): przetwornice z lewej, MCU w środku, gniazdo z prawej.
- Kolejność elementów na sieciach (005).
- Przelotki 0,3/0,6 mm, przelotowe przez wszystkie 6 warstw — nie ma ślepych ani zagrzebanych. **Wyprowadzanie pinów LQFP-100 (raster 0,5 mm) jest tak samo ciasne jak na 4 warstwach**; zyskuje się tylko więcej miejsca za przelotką.
- Reguła `.kicad_dru` „pth hole to inner copper 0,3 mm” obejmie In3 i In4 bez zmian w pliku.

## 6. Zasilanie na In2 — liczby

[ANALIZA], miedź 15,2 µm, ρ = 1,72·10⁻⁸ Ω·m:

| Szyna | Szerokość × długość | R | Spadek |
|---|---|---|---|
| Pas 5 V dziś | 0,8 mm × 110 mm | 0,156 Ω | 104 mV przy 0,67 A |
| Pas 5 V wg 005 | 2,5 mm × 90 mm | 41 mΩ | 27 mV |
| **Pas 5 V na 6 warstwach** | **4 mm × 90 mm** | **25 mΩ** | **17 mV** |
| `/VIN_LDO` dziś | 0,5 mm × 151 mm | 0,34 Ω | 68 mV przy 0,2 A |
| `/VIN_LDO` na 6 warstwach | 0,8 mm × 150 mm | 0,21 Ω | 42 mV |

Napięcie na gnieździe J11 w najgorszym razie przy 4 mm: 4,93 V − 0,5 A × (FB2 70 mΩ + 25 mΩ + TPS2553 135 mΩ) ≈ **4,82 V** (norma 4,75 V). Pas mieści się, bo sterowanie portu i detekcja schodzą z In2 na In3.

Przejścia pasa 5 V: ≥ 3 przelotki na każdym końcu (005). Klasa `5V_BUS` w `longfred-v1b.kicad_pro`: **4,0 mm**.

Od 2026-12-03 port do 0,86 A (R65 33 kΩ, [008](008-usb-a-power-rtl-dongles.md) §6.1): pas 4 mm daje ~22 mV, a na gnieździe z V_boost min. 4,89 V zostaje 4,73 V przy 0,67 A i 4,68 V przy 0,86 A. Pas 0,8 mm daje tylko 4,64 V i 4,57 V (008 §2.4). **Pas 4 mm i ≥ 3 przelotki na każdym końcu są warunkiem; w kopii roboczej z 2026-12-03 pas ma nadal 0,8 mm i 2 przelotki.**

## 7. EMC i ESD — co daje zmiana

| Co | 4 warstwy (stan) | 6 warstw |
|---|---|---|
| Odniesienie B.Cu | dzielona In2 (+3V3, 5 V, `VIN_LDO`) | **ciągła GND In4**, 0,1 mm |
| Zmiana warstwy F.Cu ↔ B.Cu | prąd powrotny przechodzi GND → +3V3 przez kondensator | przelotka GND obok wystarcza |
| Długie linie (I²C 110 mm, W6 80 mm, RESETN 55 mm) | na warstwie zewnętrznej, pod palcem / przy szczelinie obudowy | **między płaszczyznami**, mniej promieniują i słabiej zbierają ESD (EN 55032 / EN 55035, 61000-4-2) |
| Para USB1 | B.Cu, 8–9 przelotek, przecina szczelinę In2 | F.Cu nad In1, bez przelotek |
| Szew masy na brzegu | jedna płaszczyzna GND (In1) + wylewki F.Cu i B.Cu | **dwie płaszczyzny GND (In1, In4)** + wylewki F.Cu, B.Cu i wypełnienie In2 |
| Pas 5 V | 0,8 mm, razem z `VIN_LDO` i `VBUS` tnie +3V3 na pasy | ≥ 4 mm wzdłuż krawędzi, In2 bez sygnałów |

**Granica tego wniosku:** 6 warstw nie jest wymagane do CE. Samodzielna ocena (000 §4) da się obronić także na 4 warstwach, jeśli para USB1 wróci na F.Cu i B.Cu nie przecina szczelin In2. Na 4 warstwach te dwa warunki zabierają jednak miejsce, którego brakuje na niepołączone linie z §1.1; 6 warstw daje oba naraz.

## 8. Kolejność prac w KiCad

Zmiany przez Konnect MCP (README), nie przez edycję tekstu `.kicad_pcb`.

1. **Snapshot** płytki przed zmianą.
2. **Rozmieszczenie w obrysie:** SW17 (x ≈ 38,9, położenie z obudowy — 003 §0), R56 przy SW17, J14 przy U1 (W7 ≤ 10 mm).
3. **Board Setup:** 6 warstw miedzi, stackup z kalkulatora JLC (§2), nazwy ról: In1 „GND”, In2 „PWR”, In3 „SIG”, In4 „GND”.
4. **Strefy:** In4 GND na całą płytkę (priorytet 0). In2: +3V3 (priorytet 1) + wypełnienie GND (priorytet 0) poza szynami.
5. **In2 czyszczenie:** pas 5 V poszerzyć do 4 mm; `/VBUS` → R70 zdjąć z In2 (na In3, 0,2 mm); `/FLASH_CS` z In1 przenieść.
6. **Para USB1:** zerwać odcinki B.Cu, poprowadzić na F.Cu korytarzem W1 bez przelotek.
7. **In3:** linie z §4, od lewej. Potem niepołączone z §1.1.
8. **B.Cu:** zdjąć długie odcinki I²C i EPD, zostawić linie lokalne lica.
9. **Szew masy** i przelotki zszywające przy przejściach na In3.
10. **Klasy i reguły:** `5V_BUS` 4,0 mm; sprawdzić impedancję klasy `USB` dla nowego stackupu.
11. **DRC** (refill stref) — 0 niepołączonych; osobno rozliczyć clearance, hole_clearance i solder_mask_bridge z §1.
12. Testy `pcbcraft` (grupa `pcb`), eksport, przegląd przed zamówieniem.

## 9. Zamówienie

[DO WERYFIKACJI] w kalkulatorze JLCPCB:

- cena 6 warstw dla 144 × 35 mm przy 5 / 10 / 30 szt. wobec 4 warstw; płytka nie mieści się w promocji 100 × 100 mm;
- czas produkcji;
- grubość miedzi wewnętrznej (0,5 / 1 oz) i jej koszt;
- przelotki w padach: strona 6-layer podaje „Via In Pad — Yes, free of charge” [SPRAWDZONE 2026-12-03]; nie są potrzebne w tym projekcie, ale ułatwiłyby wyprowadzenie spod U1;
- kod stackupu do kontroli impedancji: JLC06161H-3313 (§2).

Montaż SMT i BOM bez zmian.

## 10. Zmiany w innych planach (2026-12-03)

| Plik | Co zmienione |
|---|---|
| [000-intro.md](000-intro.md) | Tabela plików (005, 007), §5 — EMC i ESD |
| [002-changes.md](002-changes.md) | §5.5 — stackup 6 warstw, odniesienia, pas 5 V; §6.1 — wymagania do layoutu |
| [003-schematics.md](003-schematics.md) | §0.1 pkt 6 oznaczony jako zastąpiony; §0.2 nowy; §2.8 R56 (linia resetu); §3 tabela wiązek i akapit o odniesieniach warstw |
| [004-pre-review-1.md](004-pre-review-1.md) | §4.4, §4.5, §9, §10 — dopiski „zastąpione przez 007” (treść review bez zmian) |
| [005-nets.md](005-nets.md) | RESETN, `/VIN_LDO`, pas 5 V, detekcja, ADC, GND, przelotki, klasa `5V_BUS` |
| [006-loconet-optional-port.md](006-loconet-optional-port.md) | `/LN_RX`, `/LN_TX` na In3; bramka wydania |

Poza planami v1b: `longfred-hardware/README.md` mówi o 4 warstwach (opis v1) — do aktualizacji przy wydaniu v1b.
