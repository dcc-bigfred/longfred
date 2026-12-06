# 002 — SBOM (longfred-v1)

Źródło: [001-requirements.md](001-requirements.md).  
Baza JLCPCB w Konnect: `download_jlcpcb_database` zwróciło HTTP 404 (2026-09-05). Numery LCSC z publicznych kart [LCSC](https://www.lcsc.com/) / [JLCPCB](https://jlcpcb.com/). **Przed zamówieniem PCBA sprawdzić stock i kategorię Basic/Extended w BOM Tool JLCPCB.**

Legenda montażu: **SMT** = JLCPCB assembly; **THT** = montaż ręczny lub usługa THT; **OFF** = nie na PCB.

Klasa: **B** = typowo Basic; **E** = Extended / do potwierdzenia.

## 0. Numery części u montażystów

Jeden wiersz = jedna część z footprintem z [schematics.md](schematics.md) §2. Symbol to `lib_id` na schemacie longfred-v1a.

**JLCPCB** to numer LCSC (`C…`) z ich Parts Library, sprawdzony 2026-09-25. Stock się zmienia. **Price / 1** to cena jednej sztuki w USD na LCSC (2026-09-26) przy zakupie 1 sztuki. Gdy minimum jest wyższe niż 10, w tej kolumnie jest cena tego minimum, a w nawiasie liczba sztuk. `-` tylko w **Price / 1** znaczy, że 10 sztuk da się kupić, a jednej nie (minimum 5 albo 10). **Price / 10** to cena jednej sztuki przy zakupie 10; w nawiasie koszt całych 10 sztuk. Gdy minimum jest wyższe niż 10, cena jednostkowa jest z tego minimum, a nawias i tak liczy 10 sztuk po tej cenie. Ostatni wiersz: **Price / 1** sumuje ceny jednostkowe, **Price / 10** sumuje koszty całych 10 sztuk. Po jednej na pozycję, bez mnożenia przez liczbę elementów na płytce.

C16 (DNP), pady testowe TP1–TP6, goldpiny J5, J7, J8 i J12 oraz zworki JP1–JP4 mają footprint i nie idą do montażu JLCPCB; J9 to otwory pod moduł, bez części. D3 (Kingbright L-115WEGW, C5879164) jest lutowana ręcznie i też jest poza BOM montażowym. Enkoder SW15 to Alps Alpine EC11E15244B2 (C470754): THT, w zamówieniu, lutowany ręcznie. Cena i stock z LCSC 2026-10-04 (4920 szt.). Dźwignia MTS-103 (ON-OFF-ON) jest poza płytką, na płytce złącza, i idzie na J8. FB1 (C44361), L2 (C74301) i L4 (C97029) nie mają karty cenowej na LCSC; gwiazdka to cena jednostkowa z cennika części JLCPCB, w pierwszym progu taka sama dla 1 i 10 sztuk. U4 (C604053) też ma gwiazdkę: $0,108 z bazy JLCPCB w Konnect z 2026-10-15, ta sama stawka w obu kolumnach. J1 to USB4105-GF-A-120 (C5184243); cena z katalogu montażowego JLCPCB z 2026-10-19, $0,9144 za sztukę i $0,7185 od 10 sztuk. Zaczep obudowy ma 1,20 mm. Footprint i model 3D zostają `USB4105-xx-A`. Cena wiersza 15 pF to nadal cena C1547 z 2026-09-26, a wiersza J5 — cena C492409; C1548 i C492422 nie były ponawiane. C52923 (C11, C12), C98195 (C4, C34) i C2831359 (U2) mają gwiazdkę: cena z katalogu montażowego JLCPCB z 2026-10-19, ta sama stawka w obu kolumnach. C465732, C22392222, C324727, C59205 i C57668: cena z karty produktu LCSC z 2026-10-22, klasa Extended. Minimum zakupu: C22392222 i C59205 po 20 sztuk, C57668 po 50, C324727 po 5 (stąd kreska w Price / 1).

| Part name | Montaż | Symbol on schematic | JLCPCB | Price / 1 | Price / 10 |
|-----------|--------|---------------------|--------|-----------|------------|
| 100 nF 0402 X7R 16 V (C1, C6, C9, C10, C13, C17, C26, C27, C35) | SMD | `Device:C` | C1525 | $0.0045 (100) | $0.0045 ($0.0450) |
| 10 µF 0805 X5R 10 V (C3, C5) | SMD | `Device:C` | C17024 | $0.0664 (20) | $0.0664 ($0.6640) |
| 4,7 µF 0805 X7R 25 V (C4, C34) | SMD | `Device:C` | C98195 | $0.0523* | $0.0523* ($0.5230*) |
| 15 pF 0402 C0G 50 V (C7, C8) | SMD | `Device:C` | C1548 | $0.0057 (100) | $0.0057 ($0.0570) |
| 1 µF 0402 X5R 25 V (C11, C12) | SMD | `Device:C` | C52923 | $0.0068* | $0.0068* ($0.0680*) |
| 1,5 pF 0201 C0G (C14, C15) | SMD | `Device:C` | C85897 | $0.0045 (100) | $0.0045 ($0.0450) |
| DNP 0201 (C16) | SMD | `Device:C` | - | - | - |
| 10 nF 0402 X7R 50 V (C18–C20) | SMD | `Device:C` | C15195 | $0.0050 (100) | $0.0050 ($0.0500) |
| 22 µF 0805 X5R 10 V (C21, C22, C25) | SMD | `Device:C` | C29277 | - | $0.0824 ($0.8240) |
| 4,7 µF 0603 X5R 10 V (C23, C32) | SMD | `Device:C` | C1705 | $0.0164 (50) | $0.0164 ($0.1640) |
| 47 nF 0402 X7R 25 V (C24) | SMD | `Device:C` | C77017 | $0.0074 (100) | $0.0074 ($0.0740) |
| 1 µF 0603 X5R 25 V (C2, C29–C31, C33, C36) | SMD | `Device:C` | C5673 | $0.0278 (50) | $0.0278 ($0.2780) |
| USBLC6-2SC6 (D1) | SMD | `Power_Protection:USBLC6-2SC6` | C7519 | - | $0.1778 ($1.7780) |
| LED czerwona 0402 (D2) | SMD | `Device:LED` | C74339 | $0.0314 (20) | $0.0314 ($0.3140) |
| BC857B,215 (Q2, Q3) | SMD | `Transistor_BJT:Q_PNP_BEC` | C59205 | $0.0218 (20) | $0.0218 ($0.2180) |
| BC847B,215 (Q4) | SMD | `Transistor_BJT:Q_NPN_BEC` | C57668 | $0.0087 (50) | $0.0087 ($0.0870) |
| Ferryt 0805, I_R 2 A, PZ2012U221-2R0TF (FB1) | SMD | `Device:FerriteBead` | C44361 | $0.0267* | $0.0267* ($0.2670*) |
| GCT USB4105-GF-A-120 (J1) | SMD | `Connector:USB_C_Receptacle_USB2.0_16P` | C5184243 | $0.9144 | $0.7185 ($7.1850) |
| Molex PicoBlade 53261-0371 (J2) | SMD | `Connector_Generic:Conn_01x03` | C293630 | - | $0.1486 ($1.4860) |
| Goldpin 1×3 2,54 mm pionowy (J12, DNP) | THT | `Connector_Generic:Conn_01x03` | - | - | - |
| Bossie BX-GH1.25-2PWT, zamiennik GH (J3) | SMD | `Connector_Generic:Conn_01x02` | C18077718 | $0.0655 | $0.0655 ($0.6550) |
| Hirose U.FL-R-SMT-1 (J4) | SMD | `Connector:Conn_Coaxial` | C88373 | - | $0.2240 ($2.2400) |
| Goldpin 2×5 2,54 mm pionowy (J5, DNP) | THT | `Connector_PinHeader_2.54mm:PinHeader_2x05` | C492422 | - | $0.0610 ($0.6100) |
| Goldpin 1×5 2,54 mm pionowy (J7) | THT | `Connector_Generic:Conn_01x05` | - | - | - |
| Goldpin 1×3 2,54 mm pionowy (J8) | THT | `Switch:SW_SPDT_MSM` | - | - | - |
| SHOU HAN 10×10×9-6P WX, joystick 5-way (J6) | SMD | `Connector_Generic:Conn_01x06` | C2858290 | $0.4507 | $0.3589 ($3.5890) |
| Hirose FH34SRJ-30S-0.5SH(50) (J10) | SMD | `Connector_Generic:Conn_01x30` | C324727 | - | $0.3717 ($3.7170) |
| 2,4 nH 0201 (L1) | SMD | `Device:L` | C98042 | $0.0114 (50) | $0.0114 ($0.1140) |
| 24 nH 0402 (L2) | SMD | `Device:L` | C74301 | $0.0061* | $0.0061* ($0.0610*) |
| 0 Ω 0201 (L3) | SMD | `Device:L` | C106228 | $0.0025 (100) | $0.0025 ($0.0250) |
| 1 µH 1008, I_sat 3,5 A, WPN252010H1R0MT (L4) | SMD | `Device:L` | C97029 | $0.0402* | $0.0402* ($0.4020*) |
| 5,1 kΩ 0402 1% (R1, R2) | SMD | `Device:R` | C25905 | $0.0024 (100) | $0.0024 ($0.0240) |
| 22 Ω 0402 1% (R3, R4) | SMD | `Device:R` | C25092 | $0.0028 (100) | $0.0028 ($0.0280) |
| 2,2 kΩ 0402 1% (R6, R17, R18, R46, R47) | SMD | `Device:R` | C25879 | $0.0054 (100) | $0.0054 ($0.0540) |
| 442 kΩ 0402 1% (R7, RT2, R43, R51) | SMD | `Device:R` | C5101 | $0.0014 (100) | $0.0014 ($0.0140) |
| 160 kΩ 0402 1% (R8) | SMD | `Device:R` | C25757 | $0.0015 (100) | $0.0015 ($0.0150) |
| 10 kΩ 0402 1% (R19, R20, R22, R29, R32, R38, R40–R42, R44, R45, R48, R49) | SMD | `Device:R` | C25744 | $0.0034 (100) | $0.0034 ($0.0340) |
| 0 Ω 0402 (R23–R28) | SMD | `Device:R` | C17168 | $0.0025 (100) | $0.0025 ($0.0250) |
| 100 Ω 0402 1% (R33–R35) | SMD | `Device:R` | C25076 | $0.0013 (100) | $0.0013 ($0.0130) |
| 100 kΩ 0402 1% (R36, R50) | SMD | `Device:R` | C25741 | $0.0025 (100) | $0.0025 ($0.0250) |
| 9,31 kΩ 0402 1% (RT1) | SMD | `Device:R` | C270572 | $0.0023 (100) | $0.0023 ($0.0230) |
| XYECONN TS010-TBW1EH8.0, 4,5×4,5 mm, H 8,0 mm (SW1–SW14, SW17) | SMD | `Switch:SW_Push` | C22392222 | $0.0337 (20) | $0.0337 ($0.3370) |
| Alps EC11E15244B2, wałek 20 mm (SW15) | THT | `Device:RotaryEncoder_Switch` | C470754 | $2.3980 | $2.0613 ($20.6130) |
| Pad testowy 1,5 mm (TP1–TP6) | SMD | `Connector:TestPoint` | - | - | - |
| ESP32-C6 QFN-40 (U1) | SMD | `longfred:ESP32-C6` | C5364646 | $2.6779 | $2.3485 ($23.4850) |
| GD25Q64ESIGR (U2) | SMD | `Memory_Flash:W25Q32JVSS` | C2831359 | $1.2638* | $1.2638* ($12.6380*) |
| SGM41511YTQF24G/TR (U3) | SMD | `longfred:SGM41511` | C699848 | $1.2692 | $1.0127 ($10.1270) |
| NCV8177BMX330TCG (U4) | SMD | `longfred:NCP167BMX330` | C604053 | $0.108* | $0.108* ($1.0800*) |
| TCA9555PWR (U5, U6) | SMD | `Interface_Expansion:TCA9555PWR` | C465732 | $0.7076 | $0.5644 ($5.6440) |
| 40 MHz 3225 4-pin, 12 pF, ±10 ppm (Y1) | SMD | `Device:Crystal_GND24` | C255942 | - | $0.2443 ($2.4430) |
| Suma | | | | $10.7381 | $105.9260 |

Sekcje 1–7 używają tych samych numerów LCSC. Przy rozjazdzie liczy się ta tabela.

## 1. MCU i RF (SMT)

| Ref (plan) | Value | Footprint | MPN | LCSC | Klasa | RoHS | Uwagi |
|------------|-------|-----------|-----|------|-------|------|-------|
| U1 | ESP32-C6 | QFN-40-EP 5×5 | Espressif ESP32-C6 | [C5364646](https://www.lcsc.com/product-detail/C5364646.html) | E | tak | Goły SoC, USB D−/D+ = GPIO12/13 |
| U2 | GD25Q64E 8 MB | SOIC-8 208 mil | GD25Q64ESIGR | [C2831359](https://www.lcsc.com/product-detail/C2831359.html) | E | tak | Ten sam pinout co W25Q64JVSS. Pin 7 domyślnie HOLD#. Symbol zostaje `W25Q32JVSS` |
| Y1 | 40 MHz ±10 ppm | 3225 4-pad | — | C255942 | E | tak | Tylko 40 MHz; load 12 pF |
| C_xtal | 2× **15 pF** C0G | 0402 | FH 0402CG150J500NT | C1548 | B | tak | C7, C8. CL kwarcu to 12 pF; 15 pF szeregowo daje 7,5 pF plus Cstray. Strojenie po pomiarze |
| J_UFL | u.FL / IPEX | SMD | U.FL-R-SMT-1 | C88373 | E | tak | Keepout RF; antena OFF |
| L2 | 24 nH | 0402 | — | C74301 | B/E | tak | Szeregowo na XTAL_P (checklist Espressif) |
| C14, C15 | 1,5 pF C0G | **0201** | GRM0335C1H1R5CA01D | C85897 | E | tak | Shunty CLCCL; zakres 1,2–1,8 pF |
| C16 | DNP | **0201** | — | — | — | — | Pozycja strojeniowa CLCCL, nie obsadzać |
| L1 | 2,4 nH | **0201** | LQP03TN2N4B02D | C98042 | E | tak | Szereg CLCCL; zakres 2,0–3,0 nH |
| L3 | 0 Ω | **0201** | — | C106228 | B | tak | Pozycja strojeniowa CLCCL, domyślnie zwora |

Sieć RF to pięć pozycji **CLCCL** wg Espressifa, nie jeden dławik — patrz [schematics.md § 5.1](schematics.md#51-sieć-rf-clccl). Espressif wymaga 0201; jeśli JLCPCB nie poda 0201 w Basic, brać Extended, **nie** podmieniać na 0402 (pasożytnicze indukcyjności psują dopasowanie).

Późniejszy wariant `longfred-v1-mod`: ESP32-C6-MINI-1U-H4 [C20627095](https://www.lcsc.com/product-detail/C20627095.html) zamiast U1+U2+Y1+RF matching.

## 2. Zasilanie TinyC6 (SMT)

| Ref (plan) | Value | Footprint | MPN | LCSC | Klasa | RoHS | Uwagi |
|------------|-------|-----------|-----|------|-------|------|-------|
| U3 | **SGM41511** buck 3 A, I²C | **TQFN-4×4-24L** | SGM41511YTQF24G/TR | [C699848](https://jlcpcb.com/partdetail/SGMICRO-SGM41511YTQF24GTR/C699848) | E | tak | Ładowarka przełączająca, NVDC power path, TS/JEITA, adres 0x6B. **Potwierdzone w magazynie JLCPCB: 2317 szt., Extended (+3 USD feeder), MSL 3, PCBA Economic i Standard. 1,24 USD/1 szt., 0,70 USD od 100 szt.** Raster 0,5 mm + EP → wymaga reflow |
| L4 | 1 µH ekranowany | 2520 (1008) | WPN252010H1R0MT | C97029 | B/E | tak | Dławik SW. **Ekranowany**, I_sat 3,5 A. Sufit IINDPM 1,5 A ([review.md](review.md) §22) |
| C_PMID | 22 µF X7R/X5R 10 V | 0805 | — | C29277 | B | tak | Wejście konwertera, PMID→GND, **jak najbliżej U3, bez przelotek** |
| C_SYS | 2× 22 µF X7R/X5R 10 V | 0805 | — | C29277 | B | tak | C22 i C25. Nominalnie 44 µF; pętla kompensacji zoptymalizowana pod **> 22 µF efektywne** |
| C_BAT | 10 µF X7R/X5R 10 V | 0805 | — | C17024 | B | tak | BAT→GND przy U3 |
| C_REGN | 4,7 µF X7R **10 V** | 0603 | — | C1705 | B | tak | REGN→GND, blisko układu |
| C_BTST | 47 nF X7R 25 V | 0402 | — | C77017 | B | tak | BTST→SW |
| C_VBUS | 1 µF X7R 25 V | **0603** | — | C5673 | B | tak | VBUS→GND. Nie 0402 — 1 µF/25 V X7R w 0402 praktycznie nie istnieje ([review.md](review.md) §32) |
| RT1 | **9,31 kΩ** 1% | 0402 | — | C270572 | B | tak | TS: REGN→TS. Dobrane pod **B3435**, bo błąd w stronę wyższego B **zawęża** okno (fail-safe): pakiet B3900 daje +4…42 °C zamiast 0…45 °C. Patrz [charging.md](charging.md) §D4a |
| RT2 | **442 kΩ** 1% | 0402 | 0402WGF4423TCE | C5101 | B | tak | TS: TS→GND, równolegle z NTC. Ten sam numer co R7, R43 i R51. Wyliczone E96 to 422 kΩ; 442 kΩ przesuwa okno B3435 na 1,35–44,86 °C, a B3900 na 3,97–42,35 °C, oba w 0–45 °C. Wariant dla potwierdzonego B3900: RT1 = 7,87 kΩ, RT2 = 61,9 kΩ |
| R_PSEL | 100 kΩ | 0402 | — | C25741 | B | tak | PSEL **do REGN** = sprzętowy limit 500 mA. Nie do +3V3, nie do GND ([review.md](review.md) §21) |
| R38 | 10 kΩ | 0402 | — | C25744 | B | tak | Pull-up nINT. nPG **bez** pull-upu; STAT obsługuje LED |
| FB1 | ferryt | **0805** | PZ2012U221-2R0TF | C44361 | B/E | tak | VBUS → VBUS_FILT. Nie 0402 ([review.md](review.md) §22) |
| U4 | NCV8177 3,3 V | XDFN | NCV8177BMX330TCG | [C604053](https://jlcpcb.com/partdetail/onsemi-NCV8177BMX330TCG/C604053) | E | tak | LDO 500 mA, ogranicznik od 510 mA; dropout 110/190 mV @ 500 mA; Iq 60 µA. XDFN4: 1 OUT, 2 GND, 3 EN, 4 IN. **Wejście z `SYS`**, nie z VBUS. Cena z bazy JLCPCB 2026-10-15 |
| J_USB | USB-C 16P | SMD **top-mount**, F.Cu | GCT USB4105-GF-A-120 | C5184243 | E | tak | Na stronie elektroniki, nie na licu. Czoło równo z lewą krawędzią. Zaczep 1,20 mm, ten sam footprint co USB4105-GF-A. Nie C2906290 recessed ([review.md](review.md) §23) |
| R_CC | 2× 5,1 kΩ | 0402 | — | C25905 | B | tak | CC do GND. Nie C25804 (to 10 kΩ w 0603) |
| R_CCS | 2× 10 kΩ | 0402 | — | C25744 | B | tak | Odczep CC1/CC2 → GPIO3/GPIO5 (ADC). Detekcja Rp źródła |
| R_USB | 2× 22 Ω | 0402 | — | C25092 | B | tak | szeregowo D+/D−. Nie C25104 (to 330 Ω) |
| D_ESD | USBLC6-2SC6 | SOT-23-6 | USBLC6-2SC6 | C7519 | E | tak | ESD USB |
| ~~C28~~ | ~~100 nF~~ | — | — | — | — | — | **Nie ma na płytce.** Opcja z [review-4](review-4.md) §12, zostawiona w [review-5](review-5.md) #10 |
| C11 | **1 µF** X5R 25 V | 0402 | CL05A105KA5NQNC | C52923 | B | tak | RC na `/EN` z R19 10 kΩ. Było 100 nF |
| R7, R8 | 442 kΩ / 160 kΩ | 0402 | — | C5101 / C25757 | B | tak | Dzielnik `/BAT_CELL` → IO4. **Bring-up: przeskalować `LONGFRED_BATTERY_FACTOR`** ([review.md](review.md) §5, §25) |
| ~~R9, R10~~ | ~~4,7 kΩ / 6,8 kΩ~~ | — | — | — | — | — | **USUNIĘTE** — status VBUS czytamy z `VBUS_STAT[2:0]` (REG08). GPIO10 przejmuje `/CHG_INT` (nINT z U3) |
| C13 | 100 nF | 0402 | CL05B104KO5NNNC | [C1525](https://www.lcsc.com/product-detail/C1525.html) | B | tak | Filtr `/VBAT_ADC` — bez niego odczyty szumią |
| C12 | 1 µF X5R 25 V | 0402 | CL05A105KA5NQNC | C52923 | B | tak | VDD_SPI (pin 23), wymóg checklisty. Ten sam numer co C11 |
| C17 | 100 nF | 0402 | CL05B104KO5NNNC | [C1525](https://www.lcsc.com/product-detail/C1525.html) | B | tak | VDDA1/VDDA2 (piny 37/40) |
| R32 | 10 kΩ | 0402 | — | C25744 | B | tak | Pull-up GPIO8 — warunek Joint Download Boot |
| D_STAT | LED czerwona | 0402 | — | C74339 | B | tak | STAT U3: anoda na **REGN**, R6 = 2,2 kΩ. Świeci = ładowanie także przy otwartej kołysce ([review.md](review.md) §19). Nie C72043 (to LED 0603) |
| Q2, Q3 | BC857B PNP | SOT-23 | BC857B,215 | C59205 | E | tak | Sterowanie diodą D3. Q2 czerwona, Q3 zielona. Opis: [charging-led.md](charging-led.md) |
| Q4 | BC847B NPN | SOT-23 | BC847B,215 | C57668 | E | tak | Włącza Q3, gdy `/STAT` jest w stanie wysokim |
| R46, R47 | 2,2 kΩ | 0402 | — | C25879 | B | tak | Szeregowo z anodami D3. Ten sam numer co R6 |
| R48, R49 | 10 kΩ | 0402 | — | C25744 | B | tak | R48: `/STAT` → baza Q2. R49: `/REGN` → `/STAT` |
| R50 | 100 kΩ | 0402 | — | C25741 | B | tak | `/REGN` → baza Q3. Ten sam numer co R36 |
| R51 | 442 kΩ | 0402 | — | C5101 | B | tak | `/STAT` → baza Q4. Ten sam numer co RT2 |
| D3 | L-115WEGW | THT 3 mm | Kingbright L-115WEGW | C5879164 | E | tak | **Poza BOM JLCPCB**, lutowanie ręczne. Symbol `Device:LED_Dual_AKA` |
| C_dec | 100 nF X7R 16 V | 0402 | CL05B104KO5NNNC | [C1525](https://www.lcsc.com/product-detail/C1525.html) | B | tak | przy każdym VDD |
| C_bulk | 10 µF X5R | 0805 | — | C17024 | B/E | tak | LDO out, VBUS_FILT, BAT_CELL |
| C4, C5 | 4,7 µF / 10 µF **X5R lub X7R** | 0805 | CL21B475KAFNNNE / — | C98195 / C17024 | E / B | tak | **Wymóg DS NCV8177:** X5R/X7R, min. **0,8 µF pojemności efektywnej** na wyjściu, ESR < 0,5 Ω. C4 na `/VIN_LDO` to ten sam 4,7 µF 25 V X7R co C34. **Nie schodzić na 1 µF 0402** — DC bias zje połowę i LDO traci stabilność |

JST ogniwa i kołyska — sekcja 6.

> ### Usunięte z tej sekcji przy zmianie na SGM41511 ([review.md](review.md) §18)
>
> **D3** (Schottky OR-ing), **Q1** (AO3401A load-share), **R30** (1 MΩ), **R31** (10 kΩ),
> **R_PROG** (2,32 kΩ), **R9/R10** (dzielnik VBUS).
>
> Ścieżkę mocy przejmuje wewnętrzny BATFET układu U3 (architektura NVDC), a prąd ładowania
> nie jest już ustawiany rezystorem, tylko rejestrem `ICHG[5:0]` przez I²C. Usunięcie Q1
> likwiduje przy okazji ustalenie [review.md](review.md) §16 — nie da się odwrócić S/D
> tranzystora, którego nie ma.
>
> **Bilans netto:** ~6 elementów w dół, ~13 w górę, plus większa obudowa U3 i dławik.
> Miejsce pochodziło wtedy ze zmiany obudowy ekspandera na SSOP-28. Na płytce ekspandery są teraz
> TCA9555 w TSSOP-24 (§3).

## 3. I/O (SMT)

| Ref (plan) | Value | Footprint | MPN | LCSC | Klasa | RoHS | Uwagi |
|------------|-------|-----------|-----|------|-------|------|-------|
| U5, U6 | TCA9555 | **TSSOP-24 4,4×7,8 mm** | **TCA9555PWR** | **[C465732](https://www.lcsc.com/product-detail/C465732.html)** | E | tak | 0x20 / 0x21. Wewnętrzne 100 kΩ do VCC, włączone od podania zasilania. Nie podstawiać TCA9535PWR. Raster 0,65 mm. Mapa pinów: [b2-tca9555.md](b2-tca9555.md) |
| R17, R18 | 2× **2,2 kΩ** | 0402 | — | C25879 | B | tak | Pull-upy I2C, **jedna** para na magistrali. 4,7 kΩ wypadało poza fast-mode przy OLED-zie na kablu Dupont (Cb ~100–150 pF → Rp,max 2,4–3,5 kΩ) |
| R22 | 10 kΩ | 0402 | — | C25744 | B | tak | Pull-up `/MCP_INTA`. Oba INT są open-drain i wiszą na tej sieci razem z GPIO11 |
| R42 | 10 kΩ | 0402 | — | C25744 | B | tak | Pull-up EStop na GPIO15 ([review.md](review.md) §24) |
| R33–R35 | 3× **100 Ω** | 0402 | — | C25076 | B | tak | Szereg na liniach enkodera — ochrona ESD z metalowego wałka |
| C18–C20 | 3× **10 nF** | 0402 | — | C15195 | B | tak | Filtr enkodera do GND. **10 nF, nie 100 nF** — τ 0,45 ms vs. poll 1 ms |
| C26 | 100 nF | 0402 | CL05B104KO5NNNC | [C1525](https://www.lcsc.com/product-detail/C1525.html) | B | tak | VCC U5 (pin 24) → GND. U5 jest na B.Cu |
| C27 | 100 nF | 0402 | CL05B104KO5NNNC | [C1525](https://www.lcsc.com/product-detail/C1525.html) | B | tak | VCC U6 (pin 24) → GND |

R21 (10 kΩ na `/MCP_RST`) jest usunięty: TCA9555 nie ma pinu RESET. Wolnych pinów nie zwierać do GND — każdy taki pin bierze około 33 µA z wewnętrznego 100 kΩ. U5 ma wolne P07 i P17, U6 ma wolne P00–P07 i P17.

## 4. Złącze wyświetlacza (SMT/THT) — bez taśmy FPC

Dwa sposoby podłączenia, **nie oba naraz**.

Domyślny panel na **J5**: **GDEM0097T61**, 30,0 × 14,15 × 1,0 mm, 184×88, SSD1680, 3,3 V. [Spec](https://www.good-display.com/product/486.html). Na tym samym J5, kablem: OLED **0,91" SSD1306** 128×32 I2C, 4 pin GND–VCC–SCL–SDA, adres **0x3C**. [Allegro 17416198907](https://allegro.pl/oferta/357-wyswietlacz-oled-0-91-ssd1306-arduino-i2c-17416198907).

Drugi sposób, **J9**: moduł Waveshare 0,96" 128×64 SPI (SSD1315), wlutowany w otwory dopasowane do jego pinów (RES, DC, CS, CLK, DIN, GND, VCC). Obrys płytki jest wydłużony do 144 mm właśnie pod ten moduł.

Boost SSD1680 **nie na głównej płytce** (zostaje na adapterze / module e-ink).

Trzeci sposób, w montażu SMT: **J10**, gniazdo ZIF pod szkło ER-OLED0.96-1.3W. J5 i J9 zostają DNP. Nie obsadzać dwóch wyświetlaczy naraz. Mapa pinów i pompa: [oled.md](oled.md).

| Ref (plan) | Value | Footprint | MPN | LCSC | Klasa | Montaż |
|------------|-------|-----------|-----|------|-------|--------|
| J5 | Goldpin **męski 2×5** 2,54 mm | `PinHeader_2x05_P2.54mm_Vertical` | XFCN PZ254V-12-10P | C492422 | B | **THT, DNP**. Na symbolu jest jeszcze C492406, a to 1×7 |
| J9 | Otwory pod Waveshare 0,96" | `longfred:OLED_Waveshare_0.96in_26x26mm` | — | — | — | **THT, DNP**. Moduł, nie część JLCPCB. Na B.Cu |
| J10 | ZIF 30 pin, 0,5 mm, top contact | `longfred:Hirose_FH34SRJ-30S-0.5SH_1x30-1MP_P0.50mm_Horizontal` | FH34SRJ-30S-0.5SH(50) | C324727 | E | **SMT**. Szkło ER-OLED0.96-1.3W. Nie podstawiać FH12 (bottom contact) |
| DS_EPD | GDEM0097T61 | — | Good Display | — | — | **OFF** + adapter 18p FPC→8× Dupont z boostem (DESPI-C097 / DIY) **albo** gotowy moduł 0,97" 8-pin SPI, na J5 |
| DS_OLED | SSD1306 0,91" 128×32 | 4 pin 2,54 mm | Arduino I2C module | — | — | **OFF**; kablem w J5 piny 1–4 |
| DS_WAV | Waveshare 0,96" 128×64 SPI | moduł 26×26 mm, 1×7 | Waveshare | — | — | **OFF**; w otwory J9 |

L_BST / Q_BST / D_BST / C_BST / FPC 18p — **poza BOM głównej płytki** (na adapterze e-ink, jeśli używany goły panel).

Przy J10, w BOM montażowym: C29, C30, C31, C33 i C36 to 1 µF 0603 (C5673), C32 to 4,7 µF 0603 (C1705), C34 to 4,7 µF 0805 25 V X7R (C98195), C35 to 100 nF (C1525), R43 to 442 kΩ (C5101), R44 i R45 to 10 kΩ (C25744). JP1–JP4 to zworki z miedzi, poza BOM.

## 5. UI na PCB

| Ref (plan) | Value | Footprint | MPN / źródło | LCSC | Montaż |
|------------|-------|-----------|--------------|------|--------|
| SW_F0…F8, SW_S1, SW_S2, SW_ESTOP, SW_MENU, SW_BACK (14×) + SW17 EN | Tact **TS010** 4,5×4,5 mm, wysokość 8,0 mm, 1,8 N | `longfred:SW_SPST_XYECONN_TS010_4.5x4.5mm_H9.0mm_COMPAT` | XYECONN TS010-TBW1EH8.0 | C22392222 | **SMT**. SW1–SW14 na B.Cu, SW17 na F.Cu. Land na płytce jest szerszy niż rysunek H8.0 ([review-6](review-6.md) #3) |
| SW_ENC | EC11 + przycisk | THT 3 pin + 2 SW | Alps Alpine EC11E15244B2 | C470754 | **THT** pozycja RV201. Zamówić, lutować ręcznie |
| J7 | Goldpin 1×5, odczep enkodera | `PinHeader_1x05_P2.54mm_Vertical` | — | — | **THT**. Pin 1 = B, 2 = A, 3 = GND, 4 = GND, 5 = przycisk |
| J8 | Goldpin 1×3, kierunek | `PinHeader_1x03_P2.54mm_Vertical` | — | — | **THT**. Pin 2 = COM na GND, pin 1 = przód na U6.19 (P16), pin 3 = tył na U6.18 (P15) |
| SW_JOY | SHOU HAN 10×10×9-6P WX | `longfred:SW_5way_SH_10x10x9-6P` | SHOU HAN | C2858290 | **SMD** |

## 6. Off-board / nie w PCBA JLCPCB

| Element | Spec | Źródło | Podłączenie do PCB |
|---------|------|--------|-------------------|
| Kołyska ON-OFF | 15×10 mm dwustabilna | [Allegro 13528860852](https://allegro.pl/oferta/przelacznik-kolyskowy-dwustabilny-15x10mm-on-off-b-13528860852) | złącze 2-pin SMD (JST 1,25 lub 2,0) w szeregu z **`SYS`**, nie z plusem ogniwa. Prąd ≤ 350 mA |
| Ogniwo | **Akyga LP503759**, 3,7 V / 1200 mAh, 5,0×37×59 mm, **PCM + NTC 10 kΩ**, 3 piny, złącze Molex 51021-0300. Max ład. 1C, nominalny 0,2C, cut-off 2,75 V, ładowanie 0–45 °C, R_wew < 200 mΩ, 500 cykli do 80 % | Ropla **AKY1190** (przewody 20 mm) lub **AKY2286** (100 mm, NTC udokumentowany jako B3900) | **NIE zamawiać AKY2145** — ten sam model, ale w tabeli `Zabezpieczenie: brak`. Zamawiać po indeksie dystrybutora, nie po `LP503759`. Warianty pojemnościowe przez `LONGFRED_PACK_MAH` |
| Antena | **Airgain N2420**, 2,4 GHz, zysk szczytowy 3,3 dBi, kabel mikro-coax ze złączem U.FL. Wariant z końcówką U.FL; długość kabla jeszcze nie wybrana | karta 063-02-00-001-1 rev. N, 23.08.2012 | J4 |
| E-ink, OLED 0,91" albo Waveshare 0,96" | GDEM0097T61, SSD1306 0,91" **albo** Waveshare 0,96" SPI | e-ink: AliExpress / Good Display + adapter goldpin; OLED 0,91": [Allegro 17416198907](https://allegro.pl/oferta/357-wyswietlacz-oled-0-91-ssd1306-arduino-i2c-17416198907); Waveshare: moduł 0,96" | J5 (e-ink: 1, 2, 5–10; OLED 0,91": 1–4) **albo** J9 (pinout modułu). Nie oba |
| Gałka EC11 | plastik 6 mm | standard KY-040 | na osi enkodera |
| MTS-103 | SPDT ON-OFF-ON, tuleja 1/4″-40 (seria ma też M6×0,75 — sprawdzić przy zakupie) | [AVT MTS-103](https://sklep.avt.pl/pl/products/przelacznik-on-off-on-spdt-3p-pojedynczy-mts-103-164856.html) | Lutowana na płytce złącza (H3), prosty kabel na **J8**: pin 2 COM = GND, pin 1 = przód (P16), pin 3 = tył (P15). Otwór tulei to H5. Zmiana z MTS-102: [mts_102_mts_103_change.md](mts_102_mts_103_change.md) |

Gniazdo ogniwa: **Molex PicoBlade 53261-0371** (SMT kątowe) lub **53398-0371** (SMT pionowe),
3 piny, raster 1,25 mm. Footprinty w standardowej bibliotece KiCad:
`Connector_Molex:Molex_PicoBlade_53261-0371_1x03-1MP_P1.25mm_Horizontal`.
Sitodruk `+` / `−` / `T`. Pakiet wchodzi w **J2**. **J12** to te same trzy sieci na nieobsadzanym goldpinie 1×3 2,54 mm i nie zastępuje PicoBlade.

> ### ⚠ To musi być PicoBlade, nie JST
>
> Pakiet Akyga kończy się złączem **Molex 51021-0300** (PicoBlade). Dotychczasowe J2 używało
> `JST_GH_SM02B-GHS-TB` — GH ma wprawdzie też raster 1,25 mm, ale **nie jest kompatybilny
> mechanicznie z PicoBlade**. Wcześniejszy zapis „JST-PH 3P" (raster 2,0 mm) był podwójnie
> błędny. Pomyłka tutaj oznacza pakiet, którego nie da się wpiąć.
>
> **Do potwierdzenia z kartą katalogową konkretnego indeksu Ropla:** kolejność pinów
> (zakładane 1 = +, 2 = −, 3 = T) przed pierwszym podłączeniem.
>
> **Mechanika:** pakiet ma 37 mm szerokości, a płytka **35 mm**. Ogniwo wystaje po ~1 mm
> z każdej strony przy grubości 5 mm i długości 59 mm. Do uwzględnienia w obudowie; pouch
> cell nie może opierać się o krawędź ani o nic ostrego.

### 6.1 Antena Airgain N2420

Poza płytką, na J4. Seria **N2420** (nie N2420DG3 — tamta jest dwupasmowa i ma inne wymiary). Źródło: Airgain, dokument **063-02-00-001-1, rewizja N, 23 sierpnia 2012**.

| Parametr | Wartość z karty |
|---|---|
| Pasmo | 2,4–2,49 GHz, IEEE 802.11b/g/n |
| Zysk szczytowy | 3,3 dBi |
| VSWR | 2:1 |
| Impedancja | 50 Ω |
| Moc | 30 dBm |
| Element | 47,8 × 7,4 × 0,5 mm, 0,8 g |
| Kabel | mikro-coax Ø 1,13 mm; złącze U.FL jest opcją (sufiks **U** w numerze) |
| RoHS | zgodna, deklaracja producenta |

Wzorce z karty zmierzono na płytce ABS 90 × 90 × 2,2 mm, nie w obudowie LongFred. Numer zamówienia z karty, na przykład `N2420-T-G100U`, opisuje taśmę, długość kabla i U.FL. Długości kabla jeszcze nie wybrano. Na płytkę pasuje tylko wariant z U.FL.

Montaż z sekcji 7 karty, jeśli zysk ma zostać bliski deklaracji: najniższa krawędź elementu 5 mm nad płaszczyzną PCB, 5 mm od krawędzi płytki do ścianki, na której jest antena, co najmniej 1,6 mm od ścianek i wieka, a przy montażu na wieku 5 mm od wysokich elementów.

#### RED

Goły ESP32-C6 nie ma aprobaty modułowej. Do badania idzie cały pilot z tą anteną. Zmiana modelu, długości kabla albo miejsca w obudowie zmienia konfigurację, którą laboratorium zmierzyło.

**Art. 3.2, widmo, EN 300 328.** W paśmie 2,4 GHz limit EIRP to 20 dBm. Zysk 3,3 dBi podnosi EIRP względem mocy na złączu u.FL o ten zysk, pomniejszony o tłumienie kabla. Tabela mocy w firmware nie może być ustawiona na maksimum czipa. Limit na złączu wychodzi z pomiaru gotowej obudowy. 3,3 dBi z karty jest liczbą do dossier, nie zastępuje tego pomiaru. To samo dotyczy Wi-Fi i BLE: oba są w 2,4 GHz. 

**Art. 3.1(b), EMC, EN 301 489.** Antena jest częścią zestawu pomiarowego, ale ferryt na VBUS, płaszczyzna masy i odległość przetwornicy od u.FL zostają wymogami layoutu. Karta anteny ich nie zdejmuje.

**Art. 3.1(a).** Moc 30 dBm z karty jest powyżej tego, co wysyła ESP32-C6. Nie jest ograniczeniem projektu. RoHS anteny jest deklaracją Airgain i wchodzi do dossier razem z resztą SBOM.

Impedancja 50 Ω zgadza się z J4 i z linią od sieci CLCCL. VSWR 2:1 jest parametrem samej anteny. Dopasowanie C14, L1, C15, C16 i L3 i tak stroi się na płytce.

## 7. DFM / drobnica SMT

| Element | Ilość | LCSC | Klasa |
|---------|-------|------|-------|
| 100 nF 0402 X7R | 9 (C1, C6, C9, C10, C13, C17, C26, C27, C35) | C1525 | B |
| 10 kΩ 0402 | 13 (R19, R20, R22, R29, R32, R38, R40–R42, R44, R45, R48, R49) | C25744 | B |
| 2,2 kΩ 0402 | 5 (R6, R17, R18, R46, R47) | C25879 | B |
| 100 Ω 0402 | 3 | C25076 | B |
| 10 nF 0402 X7R | 3 | C15195 | B |
| 0 Ω 0402 | 6 | C17168 | B |
| 10 µF 0805 X5R/X7R | 2 (C3, C5) | C17024 | B |
| 4,7 µF 0603 X5R 10 V | 2 (C23, C32) | C1705 | B |
| 1 µF 0603 X5R 25 V | 6 (C2, C29–C31, C33, C36) | C5673 | B |
| Fiducjał Ø 1,0 mm | 3 na F.Cu + 3 na B.Cu | — | — |
| Otwory H1, H4 M3 | 2 | NPTH 3,2 | fab |
| Otwór H5 (tuleja MTS-103) | 1 | NPTH 6,5 | fab |

**Nie w BOM:** WS2812 TinyC6.

## 8. Podział zamówienia

```
JLCPCB PCBA (SMT, 4L, ENIG)
  MCU + flash + kwarc + u.FL + power + 2× TCA9555 (C465732)
  + USB4105-GF-A-120 (C5184243) na F.Cu + PicoBlade 3P + złącze kołyski + passives
  + J10 FH34SRJ-30S (C324727) + Q2, Q3 (C59205) + Q4 (C57668)
  + 14× tact TS010 (C22392222) **na B.Cu** i SW17 na F.Cu (dwustronne SMT)
  + joystick SHOU HAN C2858290 (SMD)

THT po odbiorze (lub JLCPCB THT extra)
  EC11 C470754, goldpin J7 1×5, goldpin J8 1×3, J5 2×5 (C492422)
  D3 L-115WEGW (C5879164), lutowanie ręczne

Montaż obudowy
  GDEM0097T61 + adapter na J5  **albo**  OLED 0,91" SSD1306 na J5  **albo**  Waveshare 0,96" w J9
  **albo**  szkło ER-OLED0.96-1.3W w J10
  kołyska, ogniwo, antena Airgain N2420, gałka, dźwignia MTS-103 na J8
```
