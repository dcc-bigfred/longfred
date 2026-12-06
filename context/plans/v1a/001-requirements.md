# 001 — Wymagania i założenia (longfred-v1)

Status: zamknięty na czas etapów 001–003. Zmiany firmware są dozwolone; mapa pinów LongFred / TinyC6 **nie** jest wiążąca.

## 1. Produkt

Ręczny manipulator DCC Wi‑Fi (LongFred) w obudowie typu [wiFred](https://github.com/HeikoRosemann). Jedna płytka PCB zamawiana jako zmontowany zestaw SMT z JLCPCB; kilka elementów mechanicznych montowanych przy składaniu obudowy.

Projekt KiCad: `longfred-v1a` ([longfred-v1a/](../longfred-v1a/)). Katalog `longfred-v1/` to archiwum poprzedniej płytki.

## 2. Decyzje zamknięte

| Temat | Decyzja |
|-------|---------|
| MCU v1 | Goły **ESP32-C6** QFN-40 + zewnętrzny flash + kwarc 40 MHz + **u.FL**, jak TinyC6 |
| MCU później | Wariant **`longfred-v1-mod`**: ESP32-C6-MINI-1U (łatwiejsza ścieżka RED). Nie projektujemy teraz. |
| Zasilanie | **SGM41511** (buck 3 A, I²C 0x6B, ścieżka mocy NVDC) + LDO NCV8177BMX330TCG 3,3 V, USB-C. Ładowarka zasila `SYS`, LDO siedzi na `SYS`. **Dyskretny load-share (D3, Q1, R30, R31) usunięty** — zastąpiony wewnętrznym BATFET-em. Patrz [charging.md](charging.md) i [review.md](review.md) §18 |
| Ładowanie a wyłącznik | **Ładowarka jest przed kołyską** (`U3.BAT` na `/BAT_CELL`), więc ogniwo ładuje się także przy wyłączonym pilocie. Kołyska siedzi na gałęzi `SYS → VIN_LDO` i odcina od systemu, nie od ładowarki. Patrz [review.md](review.md) §1 |
| Ogniwo | **Wymagany pakiet z PCM** (over-discharge / over-current / short-circuit) — na płytce nie ma ani bezpiecznika, ani ochrony odwrotnej polaryzacji. **Wymagany pakiet 3-przewodowy z NTC** (patrz niżej) |
| Prąd ładowania | **Sterowany programowo: 0,5C (domyślnie) lub 0,9C**, `ICHG = 60·n mA`, **sufit n = 16 (960 mA)** bo PicoBlade 1 A / styk. Dla 1200 mAh: 600 mA / 960 mA. Nigdy powyżej 1C chemicznie i nigdy powyżej 1 A złączem. Rzeczywisty prąd dławi DPM wg możliwości portu. **IINDPM ≤ 1,5 A** nawet gdy CC reklamuje 3 A. **Tryb 0,9C wolno udostępnić tylko dla pakietu z deklarowanym maksimum ≥ 1C** — „ten sam" LP503759 od niektórych producentów ma maksimum 600 mA |
| Napięcie końcowe | **4,112 V** (VREG = 01000), nie 4,208 V — ~2× dłuższe życie cykliczne kosztem ~8 % pojemności |
| Temperatura ładowania | **Okno 0–45 °C egzekwowane sprzętowo** przez pin TS + JEITA. Wymóg IEC 62368-1 Annex M |
| Limit poboru z USB | PSEL **do REGN** → 500 mA bez udziału firmware'u, także przy otwartej kołysce. Podniesienie tylko po odczycie CC1/CC2 z ADC (GPIO3, GPIO5), **IINDPM ≤ 1,5 A**. VINDPM 4,5 V jako zabezpieczenie przed słabym portem |
| Wyświetlacz | Jeden wyświetlacz naraz. **J5**: goldpin męski **2×5** 2,54 mm — e-ink SPI kablem albo OLED 0,91" SSD1306 I2C w piny 1–4. **J9**: otwory pod moduł Waveshare 0,96" 128×64 SPI (SSD1315), pin po pinie tego modułu. Obrys wydłużony pod J9. **J10**: ZIF Hirose FH34SRJ-30S (C324727) pod szkło ER-OLED0.96-1.3W, w montażu SMT |
| Ekspandery | 2× **TCA9555PWR** (C465732), I²C 0x20 / 0x21, wewnętrzne pull-upy 100 kΩ |
| Warstwy | **4** (RF + USB). Domyślne 2 warstwy Konnect nie obowiązują |
| Finisz | **ENIG**, bezołowiowy, RoHS |
| Passives | 0402 (decoupling, pull-up); bulk 10 µF w 0805 |

Źródło schematu zasilania/MCU: [TinyC6 Schematic P1](https://github.com/UnexpectedMaker/esp32c6/blob/main/TinyC6/TinyC6_Schematic_P1.pdf). TinyC6 **nie** publikuje PCB — layout RF według [Espressif ESP32-C6 Hardware Design Guidelines](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c6/pcb-layout-design.html), nie zgadujemy ścieżek RF.

## 3. Mechanika

Wymiary obrysu są dobrane do obudowy Strapubox 2090, tej samej, której używa wiFred.
Geometria nie pochodzi z pliku `wfred_rev6.kicad_pcb`. Pierwszy obrys miał **119 × 35,2 mm**,
potem został **wydłużony do 144,15 × 35,35 mm**, żeby na licu zmieścił się moduł OLED J9.
Edge.Cuts od (22; 24) do (166,1; 59,3). Lewy koniec (USB, ogniwo) zostaje przy układzie wiFred.
Propozycja z [003](003-placement.md) liczona dla 124 mm jest **archiwalna**.

- Lewe narożniki mają promień **2 mm**. Prawe są ostre, a dolna krawędź ma skos 0,1 mm — [review-4](review-4.md) §1
- Wcięcie pod oś regulatora prędkości (jak wiFred przy RV201) — do odwzorowania w etapie layoutu
- **2× otwór M3 NPTH Ø 3,2 mm** (H1, H4) + **H5 Ø 6,5 mm** na tuleję MTS-103.
  H2/H3 nie są wykonywane — decyzja [005](005-pcb-to-production.md) §1c
- Grubość 1,6 mm

Elementy w **tych samych miejscach** co wiFred:

| Funkcja wiFred | Ref. wiFred | Funkcja longfred-v1 |
|----------------|-------------|---------------------|
| Potencjometr prędkości | RV201 | Enkoder EC11 (elektrycznie KY-040) |
| ESTOP (czerwony) | SW204 | EStop |
| Kierunek SPDT | SW216 | Przełącznik dźwigniowy ON-OFF-ON 3 pin (MTS-103): przód / STOP / tył |
| USB na lewej krawędzi | J101 | USB-C SMD, GCT USB4105-GF-A-120 (C5184243) top-mount na F.Cu |

Wyświetlacz na licu, po stronie enkodera. Dwa złącza, **nie oba naraz** i bez taśmy FPC: goldpin dwurzędowy `J5` albo otwory `J9` pod moduł Waveshare. Kołyska ON/OFF **poza płytką** (tylko złącze). Ogniwo 103665 w obudowie, nie na PCB.

## 4. Wejścia i wyjścia

### 4.1 Tact 4,5×4,5 — 14 sztuk

| # | Funkcja |
|---|---------|
| 9 | F0–F8 |
| 2 | Shift1, Shift2 |
| 1 | EStop |
| 1 | Menu |
| 1 | Back |

Razem 14. Część to XYECONN TS010-TBW1EH8.0 (C22392222), wysokość 8,0 mm. Ten sam tact jest na SW17 (reset `/EN`, na F.Cu). Kierunek **nie** jest tactem.

### 4.2 Pozostałe

| Element | Rola | Montaż |
|---------|------|--------|
| Thumb joystick 5-way 10×10×9 | Menu / kursor (góra/dół/lewo/prawo + środek) | SMD, SHOU HAN C2858290, na licu (B.Cu, footprint odbity) |
| EC11 (KY-040 bez płytki modułu) | Prędkość; SW = wake z deep sleep (GPIO 0–7) | THT, oś jak RV201 |
| SPDT ON-OFF-ON 3 pin (MTS-103) | Kierunek pojazdu; środkowa pozycja zatrzymuje pojazd (firmware) | THT, pozycja SW216. COM na GND, ramiona na U6 P16 (przód) i P15 (tył) — [mts_102_mts_103_change.md](mts_102_mts_103_change.md) |
| Kołyska 15×10 ON-OFF | **Gałąź `SYS → VIN_LDO`** (nie plus ogniwa) — niesie tylko prąd systemu ≤ 350 mA | Off-board, złącze 2-pin na PCB |
| GDEM0097T61 | UI e-ink | Off-board; SPI kablem na `J5` (adapter FPC→goldpin z boostem, albo moduł 8-pin) |
| OLED 0,91" SSD1306 | UI OLED I2C | Off-board; kablem Dupont w piny 1–4 `J5` (GND, 3V3, SCL, SDA) |
| Waveshare 0,96" SSD1315 | UI OLED SPI | Moduł w otworach `J9`, od lica. Kolejność pinów modułu, nie J5 |

USB podłączony: urządzenie działa i ładuje niezależnie od kołyski. Kołyska OFF odcina **system**
od `SYS`, a nie ogniwo od ładowarki — ładowanie działa przy wyłączonym pilocie z definicji
topologii. Pobór spoczynkowy z ogniwa przy otwartej kołysce: **20 µA typ / 40 µA max**
(`IBQ_HIZ_BON`), czyli ~1,2 %/miesiąc na pakiecie 1200 mAh.

### 4.3 Magistrale

- **I2C 3,3 V:** 2× TCA9555PWR **oraz opcjonalny OLED SSD1306 @ 0x3C** (J5 albo J10). Jedna para pull-upów **2,2 kΩ** na płytce (R17, R18). 4,7 kΩ wypada poza fast-mode, gdy OLED idzie kablem Dupont: przy Cb ~100–150 pF Rp,max to 2,4–3,5 kΩ (patrz [review.md](review.md) §6). Adresy: U5 A0=A1=A2 = GND → 0x20, U6 A0 = +3V3 i A1=A2 = GND → 0x21. Ładowarka zostaje na 0x6B. Moduł OLED często ma własne 4,7 k — nie dublować trzeciej pary.
- **Pull-upy pinów I/O są w TCA9555:** 100 kΩ do VCC, włączone od podania zasilania. Rejestru `GPPU` ten układ nie ma. Wolnych pinów nie zwierać do masy: każdy taki pin bierze około 33 µA. U5 ma wolne P07 i P17, U6 ma wolne P00–P07 i P17.
- **TCA9555 nie ma pinu RESET.** R21 i sieć `/MCP_RST` są usunięte. Powrót po zawieszeniu magistrali to zdjęcie +3V3, czyli wyłączenie kołyski. Errata GPA7/GPB7 i zapis `IODIR = 0x7F` dotyczyły MCP23017 i tego układu nie obejmują. Po starcie wystarczy zapis rejestru konfiguracji 0x06 wartością 0xFF. Mapa pinów: [b2-tca9555.md](b2-tca9555.md).
- **Obudowa ekspanderów: TSSOP-24** (TCA9555PWR, C465732). Nie podstawiać TCA9535PWR: ten wariant nie ma wewnętrznych pull-upów. Numeracja pinów nie jest numeracją MCP23017 w SSOP-28.
- **U5 na licu (B.Cu).** Enkoder stoi bliżej przycisków, bo tam jest miejsce, a ekspander na drugiej stronie płytki potrzebuje dużo mniej przelotek. U6 zostaje na F.Cu.
- **100 nF przy VCC każdego TCA9555** (C26 przy U5 pin 24, C27 przy U6 pin 24). **C28, 100 nF na surowym VBUS przy D1, nie jest na płytce** — opcja z [review-4](review-4.md) §12, zostawiona w [review-5](review-5.md) #10.
- **J5 i J9 są DNP**, lutowane przy składaniu, zasilane z 3,3 V. **J10 jest w montażu SMT.** Nie podłączać dwóch wyświetlaczy naraz.

**J5 — goldpin męski 2×5**, raster 2,54 mm (`PinHeader_2x05_P2.54mm_Vertical`). Kabel Dupont: e-ink albo OLED 0,91". Numery pinów jak w listwie 1×10; na płytce nieparzyste i parzyste leżą w dwóch rzędach.

| Pin | Net | E-ink (SPI) | OLED 0,91" I2C |
|-----|-----|-------------|----------------|
| 1 | GND | GND | GND |
| 2 | 3V3 | VCC | VCC |
| 3 | I2C_SCL | — | SCL |
| 4 | I2C_SDA | — | SDA |
| 5 | EPD_SCK | SCK/CLK | — |
| 6 | EPD_MOSI | MOSI/DIN | — |
| 7 | EPD_CS | CS | — |
| 8 | EPD_DC | DC | — |
| 9 | EPD_RST | RST | — |
| 10 | EPD_BUSY | BUSY | — |

- **E-ink na J5:** 4-wire SPI + BUSY + RST na pinach 5–10. Boost SSD1680 (10 µH, MOS, Schottky, C ≥ 25 V) **nie na głównej płytce** — na adapterze FPC 18p → goldpin (DESPI-C097 / równoważny) albo na gotowym module 8-pin. Główna PCB nie ma gniazda taśmy e-ink 18 pin. J10 to osobne gniazdo 30 pin, 0,5 mm, pod szkło OLED.
- **OLED 0,91" na J5:** piny 1–4 = kolejność typowego modułu Arduino **GND–VCC–SCL–SDA**, kablem, bo przy 2×5 te piny nie leżą w jednym rzędzie. Firmware: wyłączyć driver e-ink, włączyć SSD1306 na I2C 0x3C (ta sama magistrala co TCA9555).

**J9 — otwory pod moduł Waveshare 0,96"** (`longfred:OLED_Waveshare_0.96in_26x26mm`), od lica. To nie jest część do kupienia w JLCPCB: lutuje się gotowy moduł. Kolejność jest kolejnością tego modułu (RES, DC, CS, CLK, DIN, GND, VCC), a sieci są wspólne z J5:

| Pin J9 | Nazwa modułu | Net |
|--------|--------------|-----|
| 1 | RES | EPD_RST |
| 2 | DC | EPD_DC |
| 3 | CS | EPD_CS |
| 4 | CLK | EPD_SCK |
| 5 | DIN | EPD_MOSI |
| 6 | GND | GND |
| 7 | VCC | +3V3 |
- **USB Serial/JTAG:** D+/D− natywne ESP32-C6 (GPIO12/13), rezystory szeregowe 22 Ω, CC1/CC2 = 5,1 kΩ do GND.
- **Detekcja Rp na CC1/CC2:** odczep przez 10 kΩ szeregowo na **GPIO3 i GPIO5** (jedyne wolne
  kanały ADC1; w ESP32-C6 przetwornik obsługuje wyłącznie GPIO0–GPIO6). Progi: 0,25–0,61 V =
  default, 0,70–1,16 V = 1,5 A, 1,31–2,04 V = 3,0 A. Bez dzielnika — mieści się w atenuacji 11 dB.
- Przyciski, joystick i kierunek: **TCA9555** (active-low, wewnętrzny pull-up). Enkoder A/B/SW na GPIO ESP.
  **EStop dodatkowo na GPIO15** (R42 10 kΩ) — niezależny od I²C ([review.md](review.md) §24).

Mapa bitów ekspanderów i numerów GPIO SPI — etap schematu, nie 001. W firmware: feature/wariant `display-eink` vs `display-oled`.

## 5. Zasilanie

```
USB-C VBUS ──► ferryt ──► VBUS_FILT ──► SGM41511 (buck 1,5 MHz, NVDC)
                                            │  BAT ◄──► ogniwo LiPo 1S (PicoBlade 3-pin: +, −, T)
                                            │  TS  ◄──── NTC ogniwa (RT1/RT2 → okno 0–45 °C)
                                            └► SYS ──► kołyska ──► VIN_LDO ──► NCV8177 3V3
                                                                               ──► MCU, flash, MCP, J5, J9
```

**Architektura NVDC.** `SYS` trzyma się na `max(V_BAT, VSYS_MIN = 3,6 V)`. Ogniwo ładuje się
„obok" przez wewnętrzny BATFET, a przy przeciążeniu portu **dopycha** brakującą moc do `SYS`
(supplement mode). Ogniwo nigdy nie widzi VBUS bezpośrednio — pilnuje tego pętla CC/CV
ładowarki, a nie dyskretna dioda czy PMOS.

- Ogniwo: LiPo 1S 3,7 V, warianty pojemnościowe. Referencyjny: **Akyga LP503759**, 1200 mAh,
  5,0 × 37 × 59 mm, PCM + NTC 10 kΩ, max ładowania 1C, nominalny 0,2C, cut-off 2,75 V,
  ładowanie 0–45 °C, R_wew < 200 mΩ. Dystrybucja: Ropla **AKY1190** / **AKY2286**.
  **Nie zamawiać AKY2145** — ten sam model, ale bez PCM.
  **Uwaga mechaniczna:** 37 mm szerokości vs płytka 35 mm — ogniwo wystaje po ~1 mm z każdej
  strony, do uwzględnienia w obudowie.
- **Złącze ogniwa J2: Molex PicoBlade 1,25 mm, 3 piny** (53261-0371 SMT kątowe), pod złącze
  pakietu **Molex 51021-0300**. **Nie JST GH ani JST-PH** — niekompatybilne mechanicznie.
  **J12** to te same trzy sieci na nieobsadzanym goldpinie 1×3 2,54 mm. Pakiet nadal wchodzi w J2.
- **NTC ogniwa podłączony do pinu TS** — bez niego nie ma jak wykazać zgodności z Annex M.
  Dzielnik RT1 = 9,31 kΩ / RT2 = 442 kΩ (C5101) dobrany pod **B3435**. Najbliższe E96 to 422 kΩ;
  442 kΩ jest na płytce, bo ten numer jest już na R7. Okno zostaje w 0–45 °C, a błąd w stronę wyższego B
  **zawęża** je (pakiet B3900 daje około +4…42 °C) — kierunek fail-safe,
  więc pomiar termistora nie jest wymagany. Uzasadnienie: [charging.md](charging.md) §D4a.
- Pojemność pakietu jako konfiguracja firmware'u (`LONGFRED_PACK_MAH`) — steruje ICHG,
  ITERM i IPRECHG. **Parametr bezpieczeństwa:** zawyżenie oznacza ładowanie powyżej 1C.
- Pomiar baterii: dzielnik na pin analogowy jak TinyC6 IO4. Mapa procentów dostosowana do
  napięcia końcowego 4,11 V i dolnego progu 3,35 V — patrz [charging.md](charging.md).
- `/VBUS_ADC` (GPIO10, R9/R10) **usunięty** — status VBUS z rejestru `VBUS_STAT`.
  GPIO10 przejmuje `/CHG_INT` (nINT).
- NeoPixel TinyC6 **pomijamy**. LED STAT ładowarki — zostaje (pin STAT, open-drain).

## 6. Produkcja JLCPCB

- SMT: elektronika na **F.Cu**, 14 tact SMD na **B.Cu** (lico) i SW17 na F.Cu = **dwustronne SMT** u JLCPCB
  ([review.md](review.md) §27). THT tam, gdzie mechanika wymusza (EC11, dźwignia, `J5`, `J9`, D3). Joystick SHOU HAN jest SMD.
  Tact: XYECONN TS010-TBW1EH8.0 (C22392222), 4,5×4,5 mm, wysokość 8,0 mm. Wysokość vs obudowa wiFred — sprawdzić przy składaniu.
- Fiducjały pod montaż SMT **na obu stronach**.
- Minimalne reguły JLCPCB Standard: rast 0,15 mm, via drill ≥ 0,3 mm.
- Części **Basic** tam gdzie się da; Extended OK dla MCU, SGM41511, LDO, TCA9555, złączy.
- **U3 w TQFN-4×4-24L (raster 0,5 mm, exposed pad) wymaga reflow** — nie da się go polutować
  ręcznie jak dotychczasowego SOT-23-5. Wiąże projekt z montażem u producenta.
- BOM JLCPCB: kolumny `Designator`, `Comment`, `Footprint`, `LCSC Part #`.

## 7. RoHS i certyfikacja EU

| Wymaganie | Jak spełniamy w v1 |
|-----------|-------------------|
| RoHS / REACH | Wyłącznie części deklarowane RoHS (LCSC). Finisz ENIG. Dokumentacja dostawców w SBOM |
| RED (radio) | Goły ESP32-C6 = **pełne badanie** (RF, EMC, artykuł 3.2). Antena **Airgain N2420**, zysk szczytowy 3,3 dBi — [002-sbom.md](002-sbom.md) §6.1. Wariant MINI-1U później korzysta z aprobaty modułowej |
| EMC | 4 warstwy, GND ciągły, ESD USB, ferryt/filtr VBUS jak TinyC6, osobna strefa RF |
| Bezpieczeństwo baterii | Ogniwo z PCM + **NTC na pinie TS**, okno ładowania 0–45 °C egzekwowane sprzętowo (JEITA) → dowód pod **IEC 62368-1 Annex M**. CC/CV 4,112 V, prąd ≤ 1C. Ogniwo certyfikowane wg **IEC 62133-2**; UN38.3 po stronie ogniwa |
| Temperatura dotykowa | EN IEC 62368-1 Tabela 38, części trzymane w dłoni (ok. 48 °C metal / 60 °C plastik — **potwierdzić w aktualnym wydaniu**). Ciepło wewnątrz obudowy ~0,6–0,8 W zamiast ~1,5–2,0 W; termoregulacja U3 ustawiona na 80 °C, nie 120 °C |
| Wspólna ładowarka | Dyrektywa (UE) 2022/2380 **nie obejmuje** tej kategorii produktu (lista zamknięta). USB-C PD nieobowiązkowe — świadoma decyzja, nie przeoczenie |
| GPSR / WEEE | Produkt jako zestaw do dalszego montażu w obudowie; dokumentacja użytkownika na etapie obudowy |

v1 jest **gotowy pod** ścieżkę certyfikacji (BOM RoHS, stackup, antena, ESD), ale sam goły czip **nie** dziedziczy CE TinyC6 ani MINI-1U.

## 8. Poza zakresem 001–003

Schemat, netlista, routing, DRC, firmware, obudowa 3D, panelizacja.

## 9. Otwarte na później (nie blokują 001–003)

- Dokładne odwzorowanie wcięcia enkodera (łuki Edge.Cuts wiFred)
- 4 warstwy w pliku KiCad: dodać w GUI / IPC — narzędzie `add_layer` MCP psuje S-expr (nie używać)
- Wariant `longfred-v1-mod`
- Sitodruk kolejności pinów na konkretnym egzemplarzu OLED 0,91" (standard GND–VCC–SCL–SDA; niektóre moduły mają VCC–GND)
