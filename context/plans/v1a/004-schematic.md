# 004 — Schemat i mapa GPIO (longfred-v1)

Wymagania: [001](001-requirements.md). SBOM: [002](002-sbom.md). Placement: [003](003-placement.md).  
Pełna lista połączeń pin-do-pinu: [schematics.md](schematics.md).  
Projekt KiCad: [../longfred-v1a/](../longfred-v1a/).

Status: mapa GPIO/MCP zablokowana. Firmware w `longfred/` **nie** jest zmieniany w tym etapie.

Źródła wartości: [TinyC6 Schematic P1](https://github.com/UnexpectedMaker/esp32c6/blob/main/TinyC6/TinyC6_Schematic_P1.pdf), [Espressif ESP32-C6 schematic checklist](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c6/schematic-checklist.html).

## 1. Decyzje 004

| Temat | Decyzja |
|-------|---------|
| Wyświetlacz | Dwa złącza, nie oba naraz. **J5**: goldpin męski **2×5** `PinHeader_2x05_P2.54mm_Vertical` (e-ink kablem albo OLED 0,91" I2C). **J9**: otwory `longfred:OLED_Waveshare_0.96in_26x26mm` pod moduł Waveshare 0,96" SPI. Oba DNP. Pinout w §5 |
| Tact 6×6 | **SMD** `SW_SPST_TL3305C` (TL3305C 4,5×4,5 mm), montaż JLCPCB |
| NeoPixel | pominięty |
| Kwarc 32 kHz | brak (GPIO0/1 = enkoder) |
| Pull-upy przycisków | wewnętrzne MCP23017; na PCB tylko I2C 2,2 kΩ i RESET/BOOT/EN 10 kΩ |
| Linie enkodera | **100 Ω szereg + 10 nF do GND** (R33–R35, C18–C20) — ESD z metalowego wałka i EMI od nadajnika. Nie dla debounce'u, ten jest w firmware. **J7** jest równolegle po stronie enkodera: pin 1 = B, 2 = A, 3 = GND, 4 = GND, 5 = przycisk |

## 2. Zasilanie

Architektura ładowania i lista połączeń nie są w tym pliku. Źródła: [charging.md](charging.md) i [schematics.md](schematics.md) §3. U3 to SGM41511, nie TP4065. D3, Q1, R30 i R31 nie ma na płytce.

## 3. GPIO ESP32-C6 QFN-40

GPIO24–30 = Quad-SPI flash. Nie używać do I/O.

| GPIO | Net | Rola |
|------|-----|------|
| 0 | ENC_SW | przycisk enkodera, wake LP |
| 1 | ENC_A | enkoder A |
| 2 | ENC_B | enkoder B |
| 3 | CC1_ADC | odczep CC1, detekcja Rp |
| 4 | VBAT_ADC | dzielnik 442k/160k na `/BAT_CELL` |
| 5 | CC2_ADC | odczep CC2, detekcja Rp |
| 6 | I2C_SDA | MCP ×2 + OLED + SGM41511; pad **TP5** |
| 7 | I2C_SCL | MCP ×2 + OLED + SGM41511; pad **TP6** |
| 8 | (strapping) | R32 10 kΩ do 3V3; Joint Download Boot |
| 9 | BOOT | 10 kΩ do 3V3 + test pad |
| 10 | CHG_INT | nINT U3, open-drain + 10 kΩ |
| 11 | MCP_INTA | open-drain + 10 kΩ do 3V3 |
| 12 | USB_D- | natywny USB, 22 Ω szeregowo |
| 13 | USB_D+ | natywny USB, 22 Ω szeregowo |
| 15 | SW_ESTOP | równolegle z U5.GPB4 + R42 10 kΩ |
| 16 | U0TXD | test pad |
| 17 | U0RXD | test pad |
| 18 | EPD_MOSI | J5 pin 6 |
| 19 | EPD_SCK | J5 pin 5 |
| 20 | EPD_CS | J5 pin 7 |
| 21 | EPD_DC | J5 pin 8 |
| 22 | EPD_RST | J5 pin 9 |
| 23 | EPD_BUSY | J5 pin 10 |
| CHIP_EN | EN | 10 kΩ do 3V3 |

I2C: adresy 0x20 (U5), 0x21 (U6), 0x3C (OLED). Jedna para **2,2 kΩ** SCL/SDA do 3V3 (4,7 kΩ wypadało poza fast-mode przy OLED-zie na kablu Dupont — [review.md](review.md) §6).

## 4. MCP23017

Active-low. Pull-upy wewnętrzne. RESET obu: 10 kΩ do 3V3.

MCP23017: **GPA7 i GPB7 nie mogą być wejściami** (errata Microchip). Przyciski tylko na GPA0–6 / GPB0–6.

### U5 — 0x20 (A2=A1=A0=GND)

| Port | Bit | Net | Funkcja |
|------|-----|-----|---------|
| A | 0–6 | SW_F0 … SW_F6 | F0–F6 |
| A | 7 | — | NC (output-only) |
| B | 0 | SW_F7 | F7 |
| B | 1 | SW_F8 | F8 |
| B | 2 | SW_S1 | Shift1 |
| B | 3 | SW_S2 | Shift2 |
| B | 4 | SW_ESTOP | EStop (**także GPIO15 + R42**) |
| B | 5 | SW_MENU | Menu |
| B | 6 | SW_BACK | Back |
| B | 7 | — | NC (output-only) |

INTA → `MCP_INTA`. INTB NC.

U5 jest na **licu (B.Cu)**. Enkoder stoi bliżej przycisków, bo tam jest miejsce, a ekspander na drugiej stronie płytki potrzebuje dużo mniej przelotek. Przy VDD (pin 9) stoi **C26** 100 nF do GND.

### U6 — 0x21 (A0=3V3, A1=A2=GND)

| Port | Bit | Net | Funkcja |
|------|-----|-----|---------|
| A | 0 | JOY_U | joystick góra |
| A | 1 | JOY_D | dół |
| A | 2 | JOY_23 | lewo (F2) |
| A | 3 | JOY_R | prawo |
| A | 4 | JOY_OK | środek |
| A | 5 | DIR_REV | Kierunek „tył”: ramię J8.3 dźwigni MTS-103 (COM J8.2 na GND) |
| A | 6 | DIR_FWD | Kierunek „przód”: ramię J8.1. Oba wysokie = środek dźwigni = STOP |
| A | 7 | — | NC (output-only) |
| B | 0–7 | — | NC |

INTA zwarty z U5 na `/MCP_INTA` (GPIO11, R22). INTB NC. Zanim firmware włączy przerwanie, oba MCP muszą mieć `IOCON.ODR = 1`. Przy VDD (pin 9) stoi **C27** 100 nF do GND.

Tact i joystick: jedna strona net MCP, druga GND.

## 5. Wyświetlacz — J5 albo J9, nie oba naraz

### J5 — goldpin męski 2×5

`Connector_PinHeader_2.54mm:PinHeader_2x05_P2.54mm_Vertical`, DNP, lutowany ręcznie. Docelowy LCSC to **C492422** (XFCN PZ254V-12-10P, 2×5). Na symbolu jest jeszcze C492406, a to goldpin **1×7**.

Numery pinów są jak w dawnej listwie 1×10. W obudowie 2×5 nieparzyste i parzyste leżą w dwóch rzędach, więc OLED 0,91" wchodzi tylko kablem Dupont.

| Pin | Net | E-ink (SPI) | OLED 0,91" I2C |
|-----|-----|-------------|----------------|
| 1 | GND | GND | GND |
| 2 | +3V3 | VCC | VCC |
| 3 | I2C_SCL | — | SCL |
| 4 | I2C_SDA | — | SDA |
| 5 | EPD_SCK | SCK/CLK | — |
| 6 | EPD_MOSI | MOSI/DIN | — |
| 7 | EPD_CS | CS | — |
| 8 | EPD_DC | DC | — |
| 9 | EPD_RST | RST | — |
| 10 | EPD_BUSY | BUSY | — |

E-ink: piny 1, 2 i 5–10. OLED 0,91": piny 1–4. Boost SSD1680 poza tą płytką.

### J9 — moduł Waveshare 0,96" SPI

`longfred:OLED_Waveshare_0.96in_26x26mm` na B.Cu, DNP, poza BOM. Otwory i rząd 7 pinów są pod ten konkretny moduł (SSD1315, 128×64), nie pod złącze uniwersalne. Sieci SPI są wspólne z J5:

| Pin | Nazwa modułu | Net |
|-----|--------------|-----|
| 1 | RES | EPD_RST |
| 2 | DC | EPD_DC |
| 3 | CS | EPD_CS |
| 4 | CLK | EPD_SCK |
| 5 | DIN | EPD_MOSI |
| 6 | GND | GND |
| 7 | VCC | +3V3 |

## 6. MCU / RF / flash

- ESP32-C6 QFN-40, GD25Q64E na VDD_SPI, szeregowe 0 Ω na liniach QSPI (R23–R28, guideline Espressif), pull-up R29 10 kΩ na FLASH_HD.
- Kwarc **40 MHz** 3225 ±10 ppm w symbolu `Device:Crystal_GND24` — footprint 3225 ma 4 pady, z których 1 i 3 (po skosie) to kwarc, a 2 i 4 to ekran na GND. Symbol dwupinowy `Device:Crystal` **nie pasuje**: wsadza XTAL_P na pad ekranu i zostawia drugą końcówkę kwarcu w powietrzu.
- Szeregowo na XTAL_P dławik **24 nH (L2)** wg checklisty — rozbija net na `XTAL_P` (strona kwarcu, z Cload) i `XTAL_P_MCU` (pin 39). C7 i C8 to **15 pF** (C1548): CL kwarcu to 12 pF, a 15 pF szeregowo daje 7,5 pF plus pojemność pasożytnicza. Strojenie po pomiarze odchyłki.
- **C11** na `/EN`: **1 µF** (C52923) i R19 10 kΩ. **C28** 100 nF między `/VBUS` a GND przy D1 pin 5 ([review-4](review-4.md) §12; na schemacie jeszcze go nie ma).
- RF: pełna **CLCCL** przy padzie LNA_IN wg Espressif — pięć pozycji (C14, L1, C15, C16, L3), obsadzone C-L-C, dwie pozycje DNP na strojenie. Zakresy z tabeli Espressifa: C 1,2–1,8 pF, L 2,0–3,0 nH. **0201**, stub przy pierwszym kondensatorze od strony czipa. Ścieżka 50 Ω, u.FL.
- Odsprzęganie zasilania U1 wg checklisty: 100 nF przy pinie 5 (VDDPST1) i 28 (VDDPST2), **1 µF (C12)** przy pinie 23 (VDD_SPI) obok 100 nF, 10 µF na szynie przy pinach 2/3 (VDDA3P3), 100 nF (C17) przy 37/40 (VDDA1/2).
- **GPIO8 (pin 14) z pull-upem 10 kΩ (R32).** SPI boot działa przy dowolnym stanie GPIO8, ale Joint Download Boot wymaga GPIO8 = 1 — bez pull-upu nie ma sprzętowego wejścia w tryb download. GPIO9 ma pull-up R20 i **żadnego kondensatora** (checklist: pojemność na GPIO9 wpycha czip w download mode).
- USB: CC1/CC2 = 5,1 kΩ do GND; 22 Ω na D+/D−; USBLC6-2SC6 po stronie gniazda, przed rezystorami serii.

## 7. Odniesienia schematu KiCad

Schemat jest w [longfred-v1a](../longfred-v1a/longfred-v1a/longfred-v1a.kicad_sch). Sieć RF jest na arkuszu hierarchicznym `rf.kicad_sch`. Numery LCSC: [002-sbom.md](002-sbom.md) §0.

## 8. Stan schematu

Liczy się arkusz v1a, nie `longfred-v1`. U3 to `longfred:SGM41511`, nie TP4065.

## 9. Posadzenie PCB

Kotwice z etapu 003 nie są pozycjami v1a. Obrys v1a ma **144,15 × 35,35 mm**, wydłużony po stronie enkodera pod J9.

U5 (przyciski, 0x20) jest na **B.Cu**, w (61,5; 30,6). Enkoder SW15 też jest na B.Cu i stoi bliżej pola przycisków: jest tam miejsce, a ekspander na drugiej stronie potrzebuje dużo mniej przelotek niż na F.Cu. U6 zostaje na F.Cu, w (91,8; 46,7). J5 (2×5) jest na F.Cu, J9 na B.Cu.
