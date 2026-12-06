# schematics — pełna lista połączeń pin-do-pinu (longfred-v1a)

Dokument do **rysowania schematu od zera**. Każdy wiersz = jedno połączenie: konkretny pin do konkretnego pinu.

Podstawa: schemat [longfred-v1a](../longfred-v1a/longfred-v1a/longfred-v1a.kicad_sch), plus poprawki z sekcji [1](#1-co-jest-poprawione-wobec-longfred-v1).
Mapa GPIO / MCP: [004-schematic.md](004-schematic.md). Role elementów: [components.md](components.md). SBOM: [002-sbom.md](002-sbom.md).

Weryfikacja pinoutów (2026-09-19):

- `longfred:ESP32-C6` — **zgodny** z [Espressif ESP32-C6 schematic checklist](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c6/schematic-checklist.html), tabela QFN40, pin po pinie.
- Symbol `longfred:NCP167BMX330`, Value **NCV8177BMX330TCG** (LCSC C604053) — pinout XDFN4 zgodny z [NCV8177 datasheet](https://www.onsemi.com/pdf/datasheet/ncv8177-d.pdf): pin 1 = OUT, 2 = GND, 3 = EN, 4 = IN, EPAD = GND. Footprint bez zmian. Symbol nie był przemianowywany, bo pinout jest ten sam co u NCP167.
- `Device:Crystal_GND24` na `Crystal_SMD_3225-4Pin` — piny 1/3 = kwarc, 2/4 = ekran na GND. Zgodne z footprintem (pady 1 i 3 po skosie).

---

## 1. Co jest poprawione wobec longfred-v1

| # | Problem w longfred-v1 | Poprawka tutaj |
|---|------------------------|----------------|
| 1 | **D3 podawał ~4,65 V wprost na ogniwo.** Katoda Schottky'ego siedziała na `/VBAT` razem z ogniwem i wyjściem BAT ładowarki. Przy wpiętym USB ogniwo ładowało się poza kontrolą TP4065 i podciągało powyżej 4,2 V; ładowarka widziała gotowe napięcie na BAT i kończyła cykl. | **Rozwiązane docelowo zmianą topologii** (wiersz 9): D3, Q1, R30 i R31 wypadają, ścieżkę mocy przejmuje wewnętrzny BATFET SGM41511. |
| 9 | **Ładowarka liniowa nie mogła być jednocześnie szybsza i chłodniejsza** (`P = (V_IN − V_BAT)·I_CHG`), a TP4065 nie miał wejścia NTC, mimo że pakiet ogniwa udostępnia termistor na trzecim przewodzie. | **U3 → SGM41511** (buck 3 A, I²C 0x6B, NVDC power path, TS/JEITA). Prąd 0,5C/0,9C sterowany programowo, napięcie końcowe 4,112 V, okno 0–45 °C sprzętowo. Zamyka też [review.md](review.md) §4 i §16. Szczegóły: [charging.md](charging.md), [sekcja 3](#3-zasilanie--ładowarka-sgm41511-i-ścieżka-mocy-nvdc). |
| 2 | Sieć RF = jeden szeregowy dławik 2,4 nH. Espressif wymaga struktury **CLCCL** blisko czipa. | Pięć pozycji CLCCL: C14, L1, C15, C16, L3. Obsadzone C-L-C, dwie pozycje jako DNP do strojenia. |
| 3 | Brak szeregowego elementu na `XTAL_P` (checklist: dławik ~24 nH przeciw harmonicznym kwarcu). | **L2** 24 nH między kwarcem a pinem 39; net rozbity na `/XTAL_P` (strona kwarcu) i `/XTAL_P_MCU`. |
| 4 | Dzielnik VBAT 442 k / 160 k wprost na ADC, bez filtra. | **C13** 100 nF na `/VBAT_ADC` do GND (τ ≈ 12 ms przy R_th 117 kΩ). |
| 5 | VDD_SPI (pin 23) tylko z 100 nF współdzielonym z flashem. Checklist: 0,1 µF **i** 1 µF. | **C12** 1 µF przy pinie 23 (C9 100 nF zostaje przy U2). |
| 6 | Piny VDDA1/VDDA2 (37/40) bez lokalnego kondensatora. | **C17** 100 nF. Dobra praktyka, nie wymóg checklisty. |
| 7 | GPIO8 (pin 14) wisiał w powietrzu. SPI boot działa („any value”), ale **Joint Download Boot wymaga GPIO8 = 1** — bez pull-upu nie ma sprzętowej ścieżki ratunkowej do UART/USB download boot. | **R32** 10 kΩ do +3V3. |

Poprawki z [review.md](review.md) (2026-09-19):

| # | Problem | Poprawka tutaj |
|---|---------|----------------|
| 8 | **`U3.3 BAT` wisiał za kołyską** → przy otwartej kołysce USB zasilało LDO, ale ogniwo się nie ładowało. Dodatkowo prąd ładowania robił pętlę ~150 mm przez całą płytkę (J2 na x≈5, J3 na x≈80). | `U3.3` przeniesione na **`/BAT_CELL`**, przed kołyskę. Ładowanie działa niezależnie od kołyski, a przez kołyskę idzie już tylko prąd systemu. |
| 9 | `ENC_A/B/SW` z **metalowego wałka** wprost na GPIO0/1/2, bez ESD ani filtra, tylko wewnętrzny pull-up 45 kΩ. | **R33–R35** 100 Ω w serii + **C18–C20** 10 nF do GND. Filtr ESD/EMI; 10 nF, **nie** 100 nF (τ = 0,45 ms vs. poll 1 ms). |
| 10 | Pull-upy I2C 4,7 kΩ wypadają poza fast-mode, gdy OLED idzie kablem Dupont (Cb ~100–150 pF → Rp,max 2,4–3,5 kΩ). | **R17, R18 = 2,2 kΩ**. |
| 11 | Dzielnik VBUS 2k/3,3k dawał 3,27 V przy VBUS 5,25 V — powyżej szyny 3V3, dioda klampująca GPIO przewodzi. | **R9 = 4,7 kΩ, R10 = 6,8 kΩ** → 2,96 V przy 5,0 V, powyżej VIH i poniżej VDD. |
| 12 | Brak wymogu dielektryka i minimalnej pojemności efektywnej C4/C5. Datasheet NCV8177: X5R/X7R, min. **0,8 µF efektywnej** na wyjściu, ESR < 0,5 Ω. | Zapisane w [sekcji 3.2](#32-połączenia--ldo-i-szyna-3v3) i w SBOM. |
| 13 | Termika U4 nieopisana: θJA XDFN4 = **223 °C/W**. | Sekcja [3.3](#33-termika-u4--ncv8177-w-xdfn4). |

Bez zmian, bo już są poprawne w aktualnym schemacie: `Y1` = `Device:Crystal_GND24` (piny 1/3 kwarc), prawdziwy symbol `longfred:ESP32-C6`, zwory 0 Ω na QSPI (R23–R28), pull-up R29 na FLASH_HD, przycisk resetu SW17.

---

## 2. Komponenty — symbol i footprint

Elementy **pogrubione** są nowe względem longfred-v1.

| Ref | Value | Symbol | Footprint |
|-----|-------|--------|-----------|
| C1, C6, C9, C10, C11 | 100nF | `Device:C` | `Capacitor_SMD:C_0402_1005Metric` |
| C5 | 10uF | `Device:C` | `Capacitor_SMD:C_0805_2012Metric` |
| C4 | 4.7uF | `Device:C` | `Capacitor_SMD:C_0805_2012Metric` |
| C7, C8 | 12pF | `Device:C` | `Capacitor_SMD:C_0402_1005Metric` |
| **C12** | **1uF** | `Device:C` | `Capacitor_SMD:C_0402_1005Metric` |
| **C13, C17** | **100nF** | `Device:C` | `Capacitor_SMD:C_0402_1005Metric` |
| **C14, C15** | **1.5pF** | `Device:C` | `Capacitor_SMD:C_0201_0603Metric` |
| **C16** | **DNP** | `Device:C` | `Capacitor_SMD:C_0201_0603Metric` |
| **C18, C19, C20** | **10nF** | `Device:C` | `Capacitor_SMD:C_0402_1005Metric` |
| D1 | USBLC6-2SC6 | `Power_Protection:USBLC6-2SC6` | `Package_TO_SOT_SMD:SOT-23-6` |
| D2 | STAT | `Device:LED` | `LED_SMD:LED_0402_1005Metric` |
| ~~D3~~ | ~~Schottky~~ | **USUNIĘTY** — ścieżkę mocy przejmuje BATFET U3 | — |
| FB1 | Ferrite | `Device:FerriteBead` | `Inductor_SMD:L_0805_2012Metric` — **I_R ≥ 2 A**, nie 0402 |
| J1 | USB4105-GF-A-120 | `Connector:USB_C_Receptacle_USB2.0_16P` | `Connector_USB:USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal` na **F.Cu** (strona elektroniki, nie lico z przyciskami). C5184243, zaczep 1,20 mm, model `USB4105-xx-A`. Czoło równo z lewą krawędzią. [review.md](review.md) §23 |
| **J2** | **BAT 3-pin** (+, −, T) | `Connector_Generic:Conn_01x03` | `Connector_Molex:Molex_PicoBlade_53261-0371_1x03-1MP_P1.25mm_Horizontal` — **PicoBlade, nie JST GH/PH** |
| **J12** | **BAT_DNP** (+, −, T) | `Connector_Generic:Conn_01x03` | `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical`. DNP, poza BOM. Trzy otwory, ta sama kolejność co J2 |
| J3 | ROCKER | `Connector_Generic:Conn_01x02` | `Connector_JST:JST_GH_SM02B-GHS-TB_1x02-1MP_P1.25mm_Horizontal` |
| J4 | u.FL | `Connector:Conn_Coaxial` | `Connector_Coaxial:U.FL_Hirose_U.FL-R-SMT-1_Vertical` |
| J5 | J_DISP | `Connector_Generic:Conn_01x10` | `Connector_PinHeader_2.54mm:PinHeader_1x10_P2.54mm_Vertical` |
| J6 | JOY | `Connector_Generic:Conn_01x06` | `longfred:SW_5way_SH_10x10x9-6P` — SHOU HAN 10×10×9-6P WX, LCSC C2858290, SMD. Na licu (B.Cu) footprint odbity |
| L1 | 2.4nH | `Device:L` | `Inductor_SMD:L_0201_0603Metric` |
| **L2** | **24nH** | `Device:L` | `Inductor_SMD:L_0402_1005Metric` |
| **L3** | **0R / DNP** | `Device:L` | `Inductor_SMD:L_0201_0603Metric` |
| ~~Q1~~ | ~~AO3401A~~ | **USUNIĘTY** — load-share w wewnętrznym BATFET U3; znika [review.md](review.md) §16 | — |
| R1, R2 | 5.1k | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| R3, R4 | 22 | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| ~~R5~~ | ~~2.32k~~ | **USUNIĘTY** — prąd ładowania z rejestru `ICHG[5:0]`, nie z rezystora | — |
| R6 | **2.2k** | `Device:R` | `Resistor_SMD:R_0402_1005Metric` — LED STAT, anoda na REGN |
| R7 | 442k | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| R8 | 160k | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| ~~R9, R10~~ | ~~4.7k / 6.8k~~ | **USUNIĘTE** — status VBUS z rejestru `VBUS_STAT`; GPIO10 przejmuje `/CHG_INT` | — |
| R17, R18 | **2.2k** | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| R19–R22 | 10k | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| R23–R28 | 0 | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| R29 | 10k | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| ~~R30, R31~~ | ~~1M / 10k~~ | **USUNIĘTE** — sterowanie bramką Q1 zbędne | — |
| **R32** | **10k** | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| **R33, R34, R35** | **100** | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| SW1–SW14, SW17 | F0–F8, Shift1/2, EStop, Menu, Back, EN | `Switch:SW_Push` | `Button_Switch_SMD:SW_SPST_TL3305C` |
| SW15 | EC11 | `Device:RotaryEncoder_Switch` | `longfred:RotaryEncoder_Alps_EC11E-Switch_Vertical_H20mm` |
| J7 | Conn_01x05 | `Connector_Generic:Conn_01x05` | `Connector_PinHeader_2.54mm:PinHeader_1x05_P2.54mm_Vertical` — odczep enkodera, równolegle do SW15, po stronie enkodera rezystorów 100 Ω |
| J8 | DIR | `Switch:SW_SPDT_MSM` | `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical` — złącze dźwigni MTS-103 ON-OFF-ON; symbol przełącznika z pozycją środkową OFF, footprint to goldpin 1×3 |
| TP1–TP4 | U0TXD, U0RXD, BOOT, nQON | `Connector:TestPoint` | `TestPoint:TestPoint_Pad_D1.5mm` |
| TP5, TP6 | I2C SDA, I2C SCL | `Connector:TestPoint` | `TestPoint:TestPoint_Pad_D1.5mm` |
| U1 | ESP32-C6 | `longfred:ESP32-C6` | `Package_DFN_QFN:QFN-40-1EP_5x5mm_P0.4mm_EP3.6x3.6mm_ThermalVias` |
| U2 | GD25Q64ESIGR | `Memory_Flash:W25Q32JVSS` | `Package_SO:SOIC-8_5.3x5.3mm_P1.27mm` |
| **U3** | **SGM41511** | `longfred:SGM41511` | `Package_DFN_QFN:TQFN-24-1EP_4x4mm_P0.5mm_EP2.6x2.6mm_ThermalVias` (pad 25 = EP) |
| **L4** | **1uH** ekranowany, **I_sat ≥ 3 A** | `Device:L` | `Inductor_SMD:L_1008_2520Metric` |
| **C21 (C_PMID), C22 (C_SYS)** | **22uF** X7R/X5R 10V | `Device:C` | `Capacitor_SMD:C_0805_2012Metric` |
| **C3 (C_BAT)** | **10uF** X7R/X5R 10V | `Device:C` | `Capacitor_SMD:C_0805_2012Metric` |
| **C23 (C_REGN)** | **4.7uF** X7R 10V | `Device:C` | `Capacitor_SMD:C_0603_1608Metric` |
| **C24 (C_BTST)** | **47nF** X7R 25V | `Device:C` | `Capacitor_SMD:C_0402_1005Metric` |
| **C2 (C_VBUS)** | **1uF** X7R 25V | `Device:C` | `Capacitor_SMD:C_0603_1608Metric` — nie 0402 |
| **RT1** | **9.31k** 1% | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| **RT2** | **442k** 1% | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| **R36 (R_PSEL)** | **100k** | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| **R38 (nINT)** | **10k** | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| ~~R37 (nPG), R39 (STAT)~~ | ~~10k~~ | **USUNIĘTE** — nPG nieużywany (bez pull-upu); STAT obsługuje LED | — |
| **R40 (R_CCS1), R41 (R_CCS2)** | **10k** | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| **R42** | **10k** | `Device:R` | `Resistor_SMD:R_0402_1005Metric` — pull-up EStop na GPIO15 |
| U4 | NCV8177BMX330TCG | `longfred:NCP167BMX330` | `Package_DFN_QFN:OnSemi_XDFN4-1EP_1.0x1.0mm_EP0.52x0.52mm` |
| U5, U6 | MCP23017 | `Interface_Expansion:MCP23017x-x-SO` | **`Package_SO:SSOP-28_5.3x10.2mm_P0.65mm`** |
| Y1 | 40MHz | `Device:Crystal_GND24` | `Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm` |

`U2`: KiCad nie ma symbolu GD25Q64ESIGR. `Memory_Flash:W25Q32JVSS` ma identyczny pinout SOIC-8 — zostaje, w polu Value wpisane `GD25Q64ESIGR`. Pin 7 domyślnie jest HOLD#.
`U5`/`U6`: MPN **MCP23017-E/SS** (SSOP-28), nie `-E/SO`. SPDIP, SOIC i SSOP mają **identyczną numerację pinów** (GPB0 = 1, VDD = 9, SCL = 12, SDA = 13, A0–A2 = 15–17, RESET = 18, INTB/INTA = 19/20, GPA0 = 21, GPA7 = 28), więc symbol `Interface_Expansion:MCP23017x-x-SO` i cała netlista zostają bez zmian — wymienia się tylko footprint. Zysk: 54 mm² zamiast 134 mm² na układ. **Nie brać QFN-28** — tam numeracja jest inna (GPA0 = 17, GPB0 = 25) i wymagałaby innego symbolu.

Mechanika bez netu: H1, H4 (M3 NPTH 3,2), H5 (tuleja MTS-103 NPTH Ø6,5), FP1–FP3 (fiducjały).

---

## 3. Zasilanie — ładowarka SGM41511 i ścieżka mocy NVDC

```
J1 VBUS ─ FB1 ─ /VBUS_FILT ─┬─ U3.24 VBUS ─┬─ U3.1 VAC        (VAC musi być zwarte z VBUS)
                            │              └─ C_VBUS 1µF
                            └─ U3.23 PMID ─── C_PMID 22µF      (pętla wejściowa, bez przelotek)

                              U3.19/20 SW ─ L4 1µH ─┬─ U3.15/16 SYS ─ C_SYS 22µF
                              U3.21 BTST ─ 47nF ──── SW        │
                              U3.22 REGN ─ C_REGN 4,7µF/10V    │
                                                               │
J2.1 LiPo+ ─ /BAT_CELL ─ U3.13/14 BAT ─ C_BAT 10µF             │
J2.3 LiPo T ─ /BAT_NTC ─ U3.11 TS ─┬─ RT1 9,31k ─ REGN         │
                                   └─ RT2 442k ─ GND           │
J2.2 LiPo− ─ GND                                               │
J12.1 ─ /BAT_CELL   goldpin 1×3, DNP, równolegle do J2         │
J12.2 ─ GND                                                    │
J12.3 ─ /BAT_NTC                                               │
                                                               │
                  /BAT_CELL ─ R7 442k (dzielnik /VBAT_ADC)     │
                  /SYS ──────────────────────────────────────┘
                     └─ J3 kołyska ─ /VIN_LDO ─ U4.4 IN ─ U4.1 OUT ─ +3V3
```

**To nie jest już OR-owanie dwóch źródeł.** Wewnętrzny BATFET (Q4) łączy BAT z SYS, a konwerter
buck zasila SYS z VBUS. Architektura **NVDC** (Narrow Voltage DC): SYS trzyma się na
`max(V_BAT, VSYS_MIN = 3,6 V)`, ogniwo ładuje się „obok", a przy przeciążeniu portu ogniwo
**dopycha** brakującą moc do SYS (supplement mode). Pełne uzasadnienie i mapa rejestrów:
[charging.md](charging.md), [review.md](review.md) §18.

**Kołyska J3 siedzi na gałęzi `SYS → VIN_LDO`**, nie na plusie ogniwa:

| Kołyska | USB | Ogniwo | Szyna +3V3 |
|---------|-----|--------|------------|
| otwarta | brak | odcięte od systemu (BATFET on, tylko Iq) | brak — wszystko śpi |
| otwarta | jest | **ładuje się** | brak — kołyska rozwarta |
| zamknięta | brak | zasila system przez BATFET | z ogniwa (SYS = V_BAT) |
| zamknięta | jest | **ładuje się** | z USB (SYS = max(V_BAT, 3,6 V)) |

Ładowanie przy wyłączonym pilocie działa **z definicji topologii** — pin BAT jest przed
kołyską, więc ustalenie [review.md](review.md) §1 nie ma już jak wrócić. Pobór spoczynkowy
przy otwartej kołysce: **20 µA typ / 40 µA max** (`IBQ_HIZ_BON`), czyli ~1,2 %/miesiąc
na pakiecie 1200 mAh.

**Trzy rzeczy, które ta topologia naprawia poza samym ładowaniem:**

1. **Wejście LDO schodzi z 4,4–4,95 V na 3,6–4,2 V.** Spadek na U4 maleje z 1,1–1,65 V do
   0,3–0,9 V, więc Tj spada ze 116–154 °C na 61–103 °C — zamyka [review.md](review.md) §4.
   Dodatkowo VSYS_MIN = 3,6 V oznacza, że **przy wpiętym USB LDO nigdy nie widzi mniej niż
   3,6 V, nawet przy rozładowanym ogniwie.** Na samej baterii SYS = V_BAT, więc próg
   odcięcia z §7 obowiązuje bez zmian.
2. **Q1, R30, R31 i D3 znikają.** Znika z nimi cała analiza orientacji S/D i ustalenie §16 —
   najpewniejszy sposób na nieodwrócenie tranzystora to nie mieć tranzystora.
3. **Ogniwo dostaje sprzężenie termiczne.** Pin TS + termistor na trzecim przewodzie pakietu
   egzekwują okno **0–45 °C** sprzętowo (JEITA). To jest dowód pod IEC 62368-1 Annex M,
   którego przy TP4065 nie było czym zrobić — patrz §9.

> ### ⚠ Kontrakty niewidoczne dla ERC i DRC
>
> **1. Watchdog I²C.** Pola VREG, ICHG, ITERM i IPRECHG mają w datasheecie
> „RESET BY: REG_RST or **Watchdog**". Wygaśnięcie watchdoga przywraca **ICHG = 2040 mA
> i VREG = 4,208 V** — dla pakietu 1200 mAh to **1,7C, powyżej dopuszczalnego 1C**.
> Firmware **musi** najpierw zapisać `WD_RST = 1` (wejście w host mode), potem resztę
> pól, potem `WATCHDOG[1:0] = 00`. Patrz [charging.md](charging.md) i [review.md](review.md) §20.
>
> **2. PSEL do REGN** (nie do `+3V3`, nie do masy). W trybie domyślnym PSEL steruje
> IINDPM w czasie rzeczywistym i twardo ogranicza pobór do 500 mA. Podciągnięcie do
> `+3V3` przy otwartej kołysce daje limit 2,4 A. [review.md](review.md) §21.
>
> **3. Sufity prądu.** ICHG ≤ 960 mA (PicoBlade 1 A), IINDPM ≤ 1,5 A, TREG = 80 °C,
> `BATFET_DIS = 0`. [review.md](review.md) §22, §31.
>
> Te kontrakty są tej samej natury co rejestry MCP23017 z [review.md](review.md) §12:
> poprawność zależy od kodu, nie od schematu.

**VAC (pin 1) musi być zwarte z VBUS (pin 24)** — datasheet wymaga tego wprost. VAC jest
wejściem pomiarowym napięcia wejściowego i to od niego zależy start REGN.

### 3.1 Połączenia — wejście USB i ładowarka

| Net | Z pinu | Do pinu | Uwagi |
|-----|--------|---------|-------|
| /VBUS | J1.A4 (VBUS) | J1.B4 (VBUS) | cztery piny VBUS gniazda zwarte |
| /VBUS | J1.A4 | J1.A9 (VBUS) | |
| /VBUS | J1.A4 | J1.B9 (VBUS) | |
| /VBUS | J1.A4 | FB1.1 | ferryt |
| /VBUS | J1.A4 | D1.5 (VBUS) | ESD |
| /VBUS_FILT | FB1.2 | **U3.24 (VBUS)** | wejście ładowarki |
| /VBUS_FILT | FB1.2 | **U3.1 (VAC)** | **VAC zwarte z VBUS — wymóg datasheetu** |
| /VBUS_FILT | FB1.2 | C1.2 (100nF) | |
| /VBUS_FILT | FB1.2 | C_VBUS.2 (1uF) | blisko U3.24 |
| /PMID | **U3.23 (PMID)** | C_PMID.2 (22uF) | **bezpośrednio przy układzie, bez przelotek** |
| /SW | **U3.19 (SW)** | **U3.20 (SW)** | dwa piny zwarte |
| /SW | U3.19 | L4.1 (1uH) | dławik ekranowany, tuż przy pinach |
| /SW | U3.19 | C_BTST.1 (47nF) | → BTST |
| /BTST | **U3.21 (BTST)** | C_BTST.2 | |
| /REGN | **U3.22 (REGN)** | C_REGN.2 (4,7uF/10V) | blisko układu |
| /REGN | U3.22 | RT1.2 (9,31k) | bias dzielnika TS |
| /SYS | **U3.15 (SYS)** | **U3.16 (SYS)** | dwa piny zwarte |
| /SYS | U3.15 | L4.2 | wyjście filtra LC |
| /SYS | U3.15 | C_SYS.2 (22uF) | **GND tego kondensatora przy pinie GND układu, bez przelotek** |
| /SYS | U3.15 | J3.1 | → kołyska |
| /BAT_CELL | J2.1 | **U3.13 (BAT)** | **ładowarka przed kołyską** |
| /BAT_CELL | J2.1 | **U3.14 (BAT)** | dwa piny zwarte |
| /BAT_CELL | J2.1 | C_BAT.2 (10uF) | bulk przy ogniwie, po stronie ładowarki |
| /BAT_CELL | J2.1 | **R7.2 (442k)** | dzielnik `/VBAT_ADC` — na ogniwie, nie na SYS ([review.md](review.md) §25) |
| /BAT_CELL | J2.1 | **J12.1** | odczep DNP; krótki mostek przy J2, nie druga pętla ładowania |
| /BAT_NTC | **J2.3** | **U3.11 (TS)** | termistor pakietu |
| /BAT_NTC | J2.3 | **J12.3** | odczep DNP, 0,2 mm |
| /BAT_NTC | J2.3 | RT1.1 (9,31k) | → REGN |
| /BAT_NTC | J2.3 | RT2.2 (442k) | → GND |
| GND | RT2.1 | GND | |
| GND | J2.2 | GND | minus ogniwa |
| GND | J2.2 | **J12.2** | odczep DNP, strefa GND |
| /VIN_LDO | **J3.2** | **U4.4 (IN)** | wejście LDO, za kołyską |
| /VIN_LDO | J3.2 | **U4.3 (EN)** | EN zwarte z IN → LDO zawsze on |
| /VIN_LDO | J3.2 | C4.2 (4.7uF) | kondensator wejściowy LDO |
| /PSEL | **U3.2 (PSEL)** | R_PSEL.1 (100k) | → **REGN**. **Wysoko = limit 500 mA. Nie do +3V3, nie do masy** ([review.md](review.md) §21) |
| /CHG_SCL | **U3.5 (SCL)** | /I2C_SCL | wspólna magistrala, adres 0x6B |
| /CHG_SDA | **U3.6 (SDA)** | /I2C_SDA | |
| /CHG_INT | **U3.7 (nINT)** | U1.16 (GPIO10) | open-drain + pull-up 10k (R38). Zastępuje `/VBUS_ADC` |
| — | **U3.3 (nPG)** | NC | nieużywany; **bez pull-upu** ([review.md](review.md) §32) |
| /CHG_CE | **U3.9 (nCE)** | GND | ładowanie włączone sprzętowo; sterowanie przez `CHG_CONFIG` |
| /CHG_QON | **U3.12 (nQON)** | **TP4.1** | pad recovery z ship mode; wewnętrzny pull-up. [review.md](review.md) §31 |
| — | **U3.8, U3.10 (NC)** | — | **zostawić niepodłączone** (wymóg datasheetu) |
| GND | **U3.17, U3.18 (GND)** | GND | + **exposed pad na GND przez macierz przelotek** |
| /STAT | **U3.4 (STAT)** | R6.1 (2.2k) | świeci = ładowanie, gaśnie = koniec, 1 Hz = błąd |
| Net-(D2-K) | R6.2 | D2.1 (K) | |
| /REGN | D2.2 (A) | U3.22 (REGN) | LED świeci przy STAT = low **także przy otwartej kołysce** ([review.md](review.md) §19) |
| /CC1 | J1.A5 (CC1) | R_CCS1.1 (10k) | → GPIO3 (ADC1_CH3), detekcja Rp |
| /CC2 | J1.B5 (CC2) | R_CCS2.1 (10k) | → GPIO5 (ADC1_CH5), detekcja Rp |
| GND | C1.1 | GND | |
| GND | C_VBUS.1, C_PMID.1, C_SYS.1, C_BAT.1, C_REGN.1 | GND | |

### 3.2 Połączenia — LDO i szyna +3V3

| Net | Z pinu | Do pinu | Uwagi |
|-----|--------|---------|-------|
| +3V3 | U4.1 (OUT) | C5.2 (10uF) | bulk wyjścia, **X5R/X7R**, fizycznie przy pinach U1 2/3 — nie przy LDO |
| GND | U4.2 (GND) | GND | |
| GND | U4.5 (EP) | GND | **pad termiczny — macierz przelotek do płaszczyzny GND, wymóg datasheetu** |
| +3V3 | U4.1 | U1.2 (VDDA3P3) | |
| +3V3 | U4.1 | U1.3 (VDDA3P3) | |
| +3V3 | U4.1 | U1.5 (VDDPST1) | |
| +3V3 | U4.1 | U1.23 (VDD_SPI) | zasilanie zewnętrzne, nie z wewnętrznego LDO |
| +3V3 | U4.1 | U1.28 (VDDPST2) | |
| +3V3 | U4.1 | U1.37 (VDDA1) | |
| +3V3 | U4.1 | U1.40 (VDDA2) | |
| +3V3 | U4.1 | U2.8 (VCC) | flash |
| +3V3 | U4.1 | U5.9 (VDD) | MCP 0x20 |
| +3V3 | U4.1 | U6.9 (VDD) | MCP 0x21 |
| +3V3 | U4.1 | J5.2 | J_DISP |
| +3V3 | U4.1 | R17.2, R18.2 | pull-upy I2C |
| +3V3 | U4.1 | R19.2, R20.2, R21.2, R22.2, R29.2, **R42.2** | pull-upy EN / BOOT / MCP_RST / INTA / FLASH_HD / **EStop GPIO15** |
| +3V3 | U4.1 | **R32.2 (10k)** | pull-up GPIO8 |
| +3V3 | U4.1 | C6.2, C10.2, **C12.2**, **C17.2**, C9.2 | decoupling, rozmieszczenie niżej |
| GND | — | C5.1, C6.1, C9.1, C10.1, **C12.1**, **C17.1** | |

Rozmieszczenie odsprzęgania (nety te same, liczy się fizyczna bliskość pinu):

| Kondensator | Do którego pinu przylega | Źródło wymogu |
|-------------|--------------------------|---------------|
| C6 100 nF | U1.5 VDDPST1 | checklist: 0,1 µF przy każdym VDDPST |
| C10 100 nF | U1.28 VDDPST2 | jak wyżej |
| **C12 1 µF** | U1.23 VDD_SPI | checklist: 0,1 µF **i** 1 µF przy VDD_SPI |
| C9 100 nF | U2.8 VCC flash — pełni też rolę 0,1 µF dla VDD_SPI | |
| **C17 100 nF** | U1.37 / U1.40 VDDA1/VDDA2 | dobra praktyka |
| C5 10 µF | szyna przy U1.2 / U1.3 VDDA3P3 | checklist: 10 µF na szynie, zapad przy TX |

**Kondensatory LDO — wymóg datasheetu NCV8177, nie do „optymalizacji”:**

- C4 (wejście) i C5 (wyjście) muszą być **X5R lub X7R**.
- Układ jest stabilny przy **minimum 0,8 µF pojemności efektywnej** na wyjściu
  i ESR poniżej 0,5 Ω. Datasheet ostrzega wprost, że w małych obudowach (0201)
  pojemność efektywna gwałtownie spada od DC bias.
- C5 = 10 µF 0805 daje ogromny zapas. **Nie schodzić na 1 µF w 0402** — tam DC bias zje
  połowę i LDO może stracić stabilność.
- C5 umieścić fizycznie przy pinach zasilania U1, nie przy LDO. Przy skoku prądu 350 mA
  (Wi-Fi TX) liczy się lokalny zbiornik ładunku, a U4 i U1 są ~8 mm od siebie.

### 3.3 Termika U4 — NCV8177 w XDFN4

Datasheet: **θJA (XDFN4 1×1 mm) = 223 °C/W**, Tj(max) = 125 °C.
Po zmianie U3 na SGM41511 wejście LDO siedzi na `/SYS` = `max(V_BAT, VSYS_MIN = 3,6 V)`,
czyli 3,6–4,2 V, a nie na `VBUS − Vf(D3)` ≈ 4,4–4,95 V. Spadek na LDO: **0,3–0,9 V**.

| Prąd | P_diss (było / jest) | Tj przy Ta = 40 °C (było / jest) |
|------|----------------------|----------------------------------|
| 150 mA (średnio) | 0,17–0,25 W / 0,05–0,14 W | 73–89 °C / **50–70 °C** |
| 350 mA (Wi-Fi TX) | 0,39–0,58 W / 0,10–0,32 W | **116–154 °C** / **63–110 °C** |

**To zamyka [review.md](review.md) §4** — problem był konsekwencją zasilania LDO wprost
z 5 V i znika razem z tą ścieżką. Przy wpiętym USB VSYS_MIN gwarantuje ≥ 3,6 V na wejściu
LDO **nawet przy rozładowanym ogniwie**, czego dyskretny load-share nie zapewniał.
Na samej baterii `SYS = V_BAT` przez BATFET, więc punkt 3 poniżej obowiązuje bez zmian.

Wymagania dla layoutu:

1. `U4.5 (EP)` na płaszczyznę GND przez macierz przelotek. Datasheet: „Exposed pad should be
   tied to ground plane for better power dissipation”.
2. Wyspę cieplną U4 **rozdzielić od wyspy U3**. U3 grzeje teraz znacznie mniej (0,30–0,50 W
   przy θJA = 37 °C/W), ale jego węzeł SW jest źródłem EMI — separacja pozostaje wymogiem,
   tyle że z powodu zaburzeń, nie ciepła. Patrz [005](005-pcb-to-production.md) etap 3a.
3. Dropout: 110 mV typ / 190 mV max @ 500 mA. Przy 350 mA ≈ 77–133 mV (bez Rds(on) Q1,
   bo Q1 nie istnieje) → **minimum ~3,43 V na wejściu** dla twardych 3,3 V pod obciążeniem TX.
   Dlatego próg odcięcia baterii wyznacza LDO, nie chemia ogniwa (~3,35 V, nie 3,25 V).
   Przy napięciu końcowym 4,112 V przekłada się to na mapę `(V − 3,35) / 0,76` —
   patrz [charging.md](charging.md).

### 3.4 Pomiary ADC

| Net | Z pinu | Do pinu | Uwagi |
|-----|--------|---------|-------|
| /VBAT_ADC | R7.1 (442k) | R8.2 (160k) | dzielnik 442k/160k jak TinyC6; **R7 od `/BAT_CELL`** |
| /VBAT_ADC | R7.1 | U1.10 (GPIO4 / ADC1_CH4) | firmware `BATTERY_ADC` |
| /VBAT_ADC | R7.1 | **C13.2 (100nF)** | filtr; R_th 117 kΩ → τ ≈ 12 ms |
| GND | R8.1 | GND | |
| GND | **C13.1** | GND | |
| /CC1 | J1.A5 (CC1) | R_CCS1.2 (10k) | odczep detekcji Rp |
| /CC1_ADC | R_CCS1.1 | **U1.9 (GPIO3 / ADC1_CH3)** | 0,42 V = default, 0,94 V = 1,5 A, 1,69 V = 3,0 A |
| /CC2 | J1.B5 (CC2) | R_CCS2.2 (10k) | druga orientacja wtyku |
| /CC2_ADC | R_CCS2.1 | **U1.11 (GPIO5 / ADC1_CH5)** | firmware czyta obie i bierze wyższą |

Bez dzielników — napięcia mieszczą się w zakresie ADC przy atenuacji 11 dB. Rezystory 10 kΩ
są ochroną pinu; upływ ADC jest pomijalny wobec 5,1 kΩ Rd, więc reklamowanie prądu przez
CC nie jest zaburzone. `/VBUS_ADC` (R9, R10) **usunięty** — status VBUS czytamy z rejestru
`VBUS_STAT[2:0]`, a GPIO10 przejmuje `/CHG_INT`.

**Dzielnik VBUS — dobór.** Stare 2k/3,3k dawało 3,27 V przy VBUS = 5,25 V, czyli **powyżej
szyny 3V3**; gdy szyna siada pod TX do 3,2 V, dioda klampująca GPIO przewodzi (prąd
ograniczony do ~35 µA, nieszkodliwie, ale niepotrzebnie). 4,7k/6,8k trafia w okno:
poniżej VDD i powyżej VIH = 0,75 · VDD = 2,48 V z zapasem ~0,5 V. Przy minimum USB 4,75 V
wychodzi 2,81 V, nadal pewny stan wysoki.

**Dzielnik VBAT — świadoma decyzja.** R_Th = 442k ∥ 160k = **117,5 kΩ**. To łamie regułę
1/10 dla wejścia próbkującego (`knowledge-sources/art-of-electronics/01-foundations.md:750`),
ale **C13 rozwiązuje settling**: jest lokalnym zbiornikiem ładunku dla pojemności
próbkującej SAR, o 4–5 rzędów większym — to dokładnie lekcja o bypassowaniu miękkiego
źródła Thevenina z `01-foundations.md:3744`. Pomiar jest raz na 10 s, więc τ = 12 ms nie
przeszkadza. Zostawiamy 442k/160k dla zgodności z TinyC6. Dzielnik wisi na `/BAT_CELL`
(przed kołyską) — 7 µA stałego poboru wobec 20–40 µA Iq U3, do przyjęcia.
Firmware **ignoruje procenty gdy `VBUS_STAT ≠ 0`**: przy USB `/SYS` ≠ V_BAT, a i samo
napięcie ładowanego ogniwa nie jest SoC. [review.md](review.md) §25.
Gdyby po bring-upie pomiar okazał się nieliniowy, alternatywa 100k/36k (R_Th 26 kΩ, 34 µA)
przestaje być „za darmo”, bo pobór jest stały.

> **⚠ Bring-up: przeskalować `BATTERY_CONVERSION_FACTOR`.**
> Firmware ma domyślnie `1.7` (odziedziczone z innej płytki). Dla 442k/160k przekładnia to
> 0,2658, a teoretyczny współczynnik przy atenuacji 11 dB wynosi **2,30–2,85**.
> Przy 1,7 pełne ogniwo 4,2 V raportuje ~3,11 V → `volts_to_percent` zwraca **0%** →
> `USE_BATTERY_SLEEP_AT_PERCENT = 5` **natychmiast usypia urządzenie na pełnej baterii**.
> Firmware loguje `suggested_factor`; nadpisać przez `LONGFRED_BATTERY_FACTOR`.
> Patrz [review.md](review.md) §5.

---

## 4. USB-C

| Net | Z pinu | Do pinu | Uwagi |
|-----|--------|---------|-------|
| /CC1 | J1.A5 (CC1) | R1.2 (5.1k) | |
| GND | R1.1 | GND | urządzenie USB-C, żądanie 5 V |
| /CC2 | J1.B5 (CC2) | R2.2 (5.1k) | |
| GND | R2.1 | GND | |
| /USB_DP | J1.A6 (D+) | J1.B6 (D+) | |
| /USB_DP | J1.A6 | D1.3 (I/O2) | ESD **przed** rezystorem serii |
| /USB_DP | J1.A6 | D1.4 (I/O2) | |
| /USB_DP | J1.A6 | R3.1 (22R) | |
| /USB_DP_MCU | R3.2 | U1.19 (USB_D+ / GPIO13) | |
| /USB_DN | J1.A7 (D−) | J1.B7 (D−) | |
| /USB_DN | J1.A7 | D1.1 (I/O1) | |
| /USB_DN | J1.A7 | D1.6 (I/O1) | |
| /USB_DN | J1.A7 | R4.1 (22R) | |
| /USB_DN_MCU | R4.2 | U1.18 (USB_D− / GPIO12) | |
| GND | D1.2 (GND) | GND | |
| GND | J1.A1 (GND) | GND | |
| GND | J1.B1 (GND) | GND | |
| GND | J1.A12 (GND) | GND | |
| GND | J1.B12 (GND) | GND | |
| GND | J1.SH (SHIELD) | GND | ekran wprost na GND |
| — | J1.A8 (SBU1) | NC | |
| — | J1.B8 (SBU2) | NC | |

Para różnicowa `/USB_DP_MCU` + `/USB_DN_MCU`: własna klasa sieci, 90 Ω, routing parą.

---

## 5. MCU — reset, boot, zegar, RF, UART

| Net | Z pinu | Do pinu | Uwagi |
|-----|--------|---------|-------|
| /EN | U1.4 (CHIP_PU) | R19.1 (10k) | pull-up do +3V3 |
| /EN | U1.4 | C11.2 (100nF) | RC resetu. Checklista Espressif podaje 1 µF; **zostaje 100 nF** jak TinyC6 ([review.md](review.md) §29) |
| /EN | U1.4 | SW17.1 | przycisk reset |
| GND | C11.1 | GND | |
| GND | SW17.2 | GND | |
| /BOOT | U1.15 (GPIO9) | R20.1 (10k) | strapping: GPIO9 = 1 dla SPI boot |
| /BOOT | U1.15 | TP3.1 | pole testowe |
| **—** | **U1.14 (GPIO8)** | **R32.1 (10k)** | pull-up; GPIO8 = 1 umożliwia Joint Download Boot |
| /XTAL_N | U1.38 (XTAL_N) | Y1.1 | |
| /XTAL_N | U1.38 | C7.2 (12pF) | Cload |
| GND | C7.1 | GND | |
| **/XTAL_P** | **Y1.3** | **C8.1 (12pF)** | strona kwarcu |
| **/XTAL_P** | **Y1.3** | **L2.1 (24nH)** | |
| **/XTAL_P_MCU** | **L2.2** | **U1.39 (XTAL_P)** | dławik szeregowy wg checklisty |
| GND | C8.2 | GND | |
| GND | Y1.2 (G) | GND | ekran kwarcu |
| GND | Y1.4 (G) | GND | ekran kwarcu |
| /U0TXD | U1.29 (GPIO16) | TP1.1 | pole testowe |
| /U0RXD | U1.30 (GPIO17) | TP2.1 | pole testowe |
| GND | U1.41 (GND / EP) | GND | **jedyne GND czipa** — wymaga thermal vias |
| /CC1_ADC | U1.9 (GPIO3) | R_CCS1.1 (10k) | detekcja Rp — patrz §3.4 |
| /CC2_ADC | U1.11 (GPIO5) | R_CCS2.1 (10k) | detekcja Rp — patrz §3.4 |
| — | U1.27 (GPIO15) | /SW_ESTOP | SW12, R42; strapping JTAG, floating-default zostaje (pull-up) |

### 5.1 Sieć RF CLCCL

Struktura wg checklisty: C shunt – L szereg – C shunt – C shunt – L szereg. Obsadzone są C14 / L1 / C15 (zakresy z tabeli Espressifa), C16 i L3 to pozycje strojeniowe.

| Net | Z pinu | Do pinu | Uwagi |
|-----|--------|---------|-------|
| /RF_ANT | U1.1 (LNA_IN / ANT) | **C14.1 (1.5pF)** | pierwszy shunt, **stub przy tym kondensatorze** |
| /RF_ANT | U1.1 | L1.1 (2.4nH) | szeregowy, zakres 2,0–3,0 nH |
| GND | **C14.2** | GND | |
| **/RF_M** | **L1.2** | **C15.1 (1.5pF)** | drugi shunt, zakres 1,2–1,8 pF |
| **/RF_M** | **L1.2** | **C16.1 (DNP)** | pozycja strojeniowa |
| **/RF_M** | **L1.2** | **L3.1 (0R / DNP)** | pozycja strojeniowa |
| GND | **C15.2** | GND | |
| GND | **C16.2** | GND | |
| /ANT | **L3.2** | J4.1 (In) | |
| GND | J4.2 (Ext) | GND | korpus u.FL |

Wszystkie elementy RF w **0201**, jak najbliżej pinu 1. Ścieżka 50 Ω. Docelowe wartości po pomiarze S11/S21 na pierwszych sztukach — cel: S11 blisko 35+j0, S21 < −35 dB przy 4,8 i 7,2 GHz.

---

## 6. Flash QSPI

Zwory 0 Ω na wszystkich sześciu liniach (guideline Espressif: pozwalają odciąć flash i podstroić drive strength / EMC).

| Net | Z pinu | Do pinu |
|-----|--------|---------|
| Net-(U1-SPICS0) | U1.20 (SPICS0) | R23.1 (0R) |
| /FLASH_CS | R23.2 | U2.1 (/CS) |
| Net-(U1-SPIQ) | U1.21 (SPIQ) | R24.1 (0R) |
| /FLASH_Q | R24.2 | U2.2 (DO / IO1) |
| Net-(U1-SPIWP) | U1.22 (SPIWP) | R25.1 (0R) |
| /FLASH_WP | R25.2 | U2.3 (/WP / IO2) |
| Net-(U1-SPIHD) | U1.24 (SPIHD) | R26.1 (0R) |
| /FLASH_HD | R26.2 | U2.7 (/HOLD / IO3) |
| /FLASH_HD | R26.2 | R29.1 (10k) → +3V3 |
| Net-(U1-SPICLK) | U1.25 (SPICLK) | R27.1 (0R) |
| /FLASH_CLK | R27.2 | U2.6 (CLK) |
| Net-(U1-SPID) | U1.26 (SPID) | R28.1 (0R) |
| /FLASH_D | R28.2 | U2.5 (DI / IO0) |
| GND | U2.4 (GND) | GND |

---

## 7. I2C

Jedna para pull-upów na całą magistralę: MCP 0x20, MCP 0x21, SGM41511 0x6B, OLED 0x3C na J5.

**Dlaczego 2,2 kΩ, a nie 4,7 kΩ.** OLED podłączany jest **kablem Dupont** (patrz J5 w
[components.md](components.md)), a 15–20 cm nieekranowanej taśmy to ~50–100 pF. Łączna
pojemność magistrali dochodzi do ~100–150 pF, a fast-mode wymaga tr ≤ 300 ns, czyli
Rp,max = 300 ns / (0,8473 · Cb) = **2,4–3,5 kΩ**. 4,7 kΩ wypadało poza specyfikację i
działało tylko dzięki temu, że typowy moduł OLED ma własne 4,7 k (wypadkowa 2,35 kΩ) —
czyli poprawność zależała od tego, jaki moduł ktoś wetknie.

2,2 kΩ wyrabia się samo przy 150 pF (tr ≈ 280 ns), a z pull-upami modułu równolegle daje
1,5 kΩ → pobór 1,9 mA, w limicie 3 mA dla MCP23017 i C6. Alternatywa bez zmiany BOM:
`I2C_FREQ_KHZ = 100`.

| Net | Z pinu | Do pinu |
|-----|--------|---------|
| /I2C_SCL | U1.13 (GPIO7) | U5.12 (SCK) |
| /I2C_SCL | U1.13 | U6.12 (SCK) |
| /I2C_SCL | U1.13 | **U3.5 (SCL)** |
| /I2C_SCL | U1.13 | J5.3 |
| /I2C_SCL | U1.13 | R17.1 (2.2k) → +3V3 |
| /I2C_SDA | U1.12 (GPIO6) | U5.13 (SDA) |
| /I2C_SDA | U1.12 | U6.13 (SDA) |
| /I2C_SDA | U1.12 | **U3.6 (SDA)** |
| /I2C_SDA | U1.12 | J5.4 |
| /I2C_SDA | U1.12 | R18.1 (2.2k) → +3V3 |
| /I2C_SCL | U1.13 | **TP6.1** (pad pomiarowy) |
| /I2C_SDA | U1.12 | **TP5.1** (pad pomiarowy) |

---

## 8. MCP23017 — zasilanie, adresowanie, RESET, INT

| Net | Z pinu | Do pinu | Uwagi |
|-----|--------|---------|-------|
| +3V3 | U5.9 (VDD) | +3V3 | |
| GND | U5.10 (VSS) | GND | |
| GND | U5.15 (A0) | GND | |
| GND | U5.16 (A1) | GND | |
| GND | U5.17 (A2) | GND | A2A1A0 = 000 → **0x20** |
| +3V3 | U6.9 (VDD) | +3V3 | |
| GND | U6.10 (VSS) | GND | |
| +3V3 | U6.15 (A0) | +3V3 | |
| GND | U6.16 (A1) | GND | |
| GND | U6.17 (A2) | GND | A2A1A0 = 001 → **0x21** |
| /MCP_RST | U5.18 (/RESET) | U6.18 (/RESET) | wspólny |
| /MCP_RST | U5.18 | R21.1 (10k) → +3V3 | |
| /MCP_INTA | U5.20 (INTA) | U1.17 (GPIO11) | |
| /MCP_INTA | U5.20 | R22.1 (10k) → +3V3 | INTA jest open-drain |
| — | U5.8 (GPB7), U5.28 (GPA7) | NC | **errata Microchip: nie jako wejścia** |
| — | U5.11 (NC), U5.14 (NC), U5.19 (INTB) | NC | |
| — | U6.1–U6.8 (GPB0–GPB7) | NC | port B U6 nieużywany |
| — | U6.27 (GPA6), U6.28 (GPA7) | NC | GPA6 spare, GPA7 errata |
| — | U6.11, U6.14, U6.19 (INTB), U6.20 (INTA) | NC | |

> **Kontrakt firmware'u dla nieużywanych pinów — wymóg, nie detal implementacyjny.**
> U6 ma 15 nieużywanych pinów GPIO, a MCP23017 po resecie ma `IODIR = 0xFF` (wszystko
> wejścia) i `GPPU = 0x00` (**pull-upy wyłączone**). Zostawienie tego stanu daje 15
> wiszących wejść CMOS. *Art of Electronics* ostrzega, że wiszące wejście CMOS wprowadza
> oba tranzystory wyjściowe w stan częściowego przewodzenia — „wastes considerable power …
> can overheat and damage the device”
> (`knowledge-sources/art-of-electronics/08-digital-electronics.md:1115`).
>
> `mcp_init` w `input/expander.rs` ustawia `GPPU = 0xFF`, więc dziś jest dobrze — ale
> **to jest wymóg projektu sprzętowego**, nie wybór firmware'u. Nie zmieniać na `0x00`.
>
> **GPA7/GPB7 są output-only — ustawić `IODIRA/B = 0x7F`, nie `0xFF`.**
> To nie jest kosmetyka. Datasheet MCP23017 (DS20001952 Rev D, czerwiec 2022) podaje to już
> na pierwszej stronie w liście cech: *„16-Bit Remote Bidirectional I/O Port (Pins GPA7,
> GPB7 **are output only** for MCP23017)”*, a tabela 2-1 powtarza „Output only (MCP23017)”
> przy obu pinach. Mechanizm awarii: jeśli poziom na GPA7/GPB7 zmieni się **w trakcie
> odczytu rejestru GPIO, może uszkodzić dane na SDA** — a zgłaszano też przypadki
> zawieszenia hosta I2C. To nie jest uszkodzenie układu, to **ryzyko dla całej magistrali**.
>
> U nas oba piny są NC z włączonym pull-upem, więc siedzą stabilnie wysoko i bug się nie
> odpala — ale to zbieg okoliczności, nie projekt. `IODIR` musi mieć bit 7 = 0.
>
> Konsekwencja pojemnościowa: **MCP23017 ma 14, nie 16 pinów wejściowych.** Dlatego dwa
> układy są konieczne przy 21 wejściach (14 przycisków + 5 joystick + 2 kierunek) — patrz
> [review.md](review.md) §17.

---

## 9. Przyciski F0–F8, Shift, EStop, Menu, Back → U5 (0x20)

Każdy przycisk: pin 1 na net MCP, pin 2 na GND. Pull-upy wewnętrzne MCP, logika active-low. Bez rezystorów i kondensatorów na PCB.

| Net | Z pinu | Do pinu | Bit MCP | Funkcja | Drugi pin |
|-----|--------|---------|---------|---------|-----------|
| /SW_F0 | SW1.1 | U5.21 | GPA0 | F0 | SW1.2 → GND |
| /SW_F1 | SW2.1 | U5.22 | GPA1 | F1 | SW2.2 → GND |
| /SW_F2 | SW3.1 | U5.23 | GPA2 | F2 | SW3.2 → GND |
| /SW_F3 | SW4.1 | U5.24 | GPA3 | F3 | SW4.2 → GND |
| /SW_F4 | SW5.1 | U5.25 | GPA4 | F4 | SW5.2 → GND |
| /SW_F5 | SW6.1 | U5.26 | GPA5 | F5 | SW6.2 → GND |
| /SW_F6 | SW7.1 | U5.27 | GPA6 | F6 | SW7.2 → GND |
| /SW_F7 | SW8.1 | U5.1 | GPB0 | F7 | SW8.2 → GND |
| /SW_F8 | SW9.1 | U5.2 | GPB1 | F8 | SW9.2 → GND |
| /SW_S1 | SW10.1 | U5.3 | GPB2 | Shift1 | SW10.2 → GND |
| /SW_S2 | SW11.1 | U5.4 | GPB3 | Shift2 | SW11.2 → GND |
| /SW_ESTOP | SW12.1 | U5.5 | GPB4 | EStop | SW12.2 → GND |
| /SW_ESTOP | SW12.1 | **U1.27 (GPIO15)** | — | EStop sprzętowy | **R42 10k → +3V3** ([review.md](review.md) §24) |
| /SW_MENU | SW13.1 | U5.6 | GPB5 | Menu | SW13.2 → GND |
| /SW_BACK | SW14.1 | U5.7 | GPB6 | Back | SW14.2 → GND |

Akord programowania firmware v1: **Shift1 + Back** trzymane 8 s.

---

## 10. Joystick i kierunek → U6 (0x21)

| Net | Z pinu | Do pinu | Bit MCP |
|-----|--------|---------|---------|
| /JOY_U | J6.1 (F3) | U6.21 | GPA0 |
| JOY_23 | J6.2 (F2, lewo) | U6.23 | GPA2 |
| /JOY_D | J6.3 (F4) | U6.22 | GPA1 |
| GND | J6.4 (公共) | GND | wspólny joysticka |
| /JOY_R | J6.5 (F5) | U6.24 | GPA3 |
| /JOY_OK | J6.6 (F1, środek) | U6.25 | GPA4 |
| /mcp-ui/DIR_REV | J8.3 (ramię „tył”) | U6.26 | GPA5 |
| /mcp-ui/DIR_FWD | J8.1 (ramię „przód”) | U6.27 | GPA6 |
| GND | J8.2 (COM) | GND | wspólny dźwigni |

Numery pinów i bity w tej tabeli są w numeracji MCP23017. Na TCA9555: DIR_REV = U6.18 P15, DIR_FWD = U6.19 P16 ([b2-tca9555.md](b2-tca9555.md)).

J8 zastępuje pady SW16. Symbol to `Switch:SW_SPDT_MSM` (center OFF), footprint to goldpin 1×3. Dźwignia MTS-103 ON-OFF-ON jest poza płytką, na płytce złącza, i idzie prostym kablem 1:1 na J8: pin 2 to COM na masie, pin 1 to ramię „przód”, pin 3 to ramię „tył”. Pozycja „przód” zwiera DIR_FWD do GND, „tył” zwiera DIR_REV do GND. W środku oba wejścia zostają na pull-upie: STOP. Otwór tulei H5 zostaje pod gwint 1/4″. Zmiana z MTS-102: [mts_102_mts_103_change.md](mts_102_mts_103_change.md).

---

## 11. Enkoder EC11

Każda z trzech linii ma filtr RC: **100 Ω w serii + 10 nF do GND**. Nety rozbite na stronę
enkodera (`/ENC_*`) i stronę MCU (`/ENC_*_MCU`).

| Net | Z pinu | Do pinu | Uwagi |
|-----|--------|---------|-------|
| /ENC_A | SW15.A | R33.1 (100R) | |
| /ENC_A_MCU | R33.2 | U1.7 (GPIO1) | pull-up wewnętrzny ESP w firmware |
| /ENC_A_MCU | R33.2 | C18.2 (10nF) | filtr ESD/EMI |
| /ENC_B | SW15.B | R34.1 (100R) | |
| /ENC_B_MCU | R34.2 | U1.8 (GPIO2) | |
| /ENC_B_MCU | R34.2 | C19.2 (10nF) | |
| GND | SW15.C | GND | wspólny enkodera |
| /ENC_SW | SW15.S1 | R35.1 (100R) | |
| /ENC_SW_MCU | R35.2 | U1.6 (GPIO0) | wake z deep-sleep (LP GPIO) |
| /ENC_SW_MCU | R35.2 | C20.2 (10nF) | |
| GND | SW15.S2 | GND | |
| GND | C18.1, C19.1, C20.1 | GND | |
| /ENC_A | J7.2 | SW15.A | odczep, ta sama strona co R33.1 |
| Net-(J7-Pin_1) | J7.1 | SW15.B | odczep B, ta sama strona co R34.1 |
| Net-(J7-Pin_5) | J7.5 | SW15.S1 | odczep przycisku, ta sama strona co R35.1 |
| GND | J7.3 | GND | |
| GND | J7.4 | GND | |

J7 to goldpin 1×5 równolegle do SW15, po stronie enkodera rezystorów 100 Ω. Kolejność pinów: **1 = B, 2 = A, 3 = GND, 4 = GND, 5 = przycisk**. Nie ma pinu zasilania. To nie jest kolejność złącza modułu KY-040 (tam jest GND, +, SW, DT, CLK).

**Po co ten RC — nie dla debounce'u.** Debounce jest w firmware i jest dobry: A/B idą przez
dekoder kwadraturowy, który odrzuca nieprawidłowe przejścia Graya, a przycisk ma 50 ms
(`input/encoder.rs`). RC jest tu po to, że **EC11 ma metalowy wałek, którego użytkownik
dotyka**, a linie idą wprost na GPIO0/1/2 z samym wewnętrznym pull-upem ~45 kΩ. USB ma ESD
(D1), a najczęściej dotykany element płytki nie miał nic. AoE o wstrzyknięciu prądu poza
szyny zasilania: „Destructive”
(`knowledge-sources/art-of-electronics/06-fet-switches.md:820`). Filtr robi przy okazji
drugą robotę — tłumi EMI od nadajnika na tej samej płytce.

**10 nF, nie 100 nF.** Z pull-upem 45 kΩ: 10 nF → τ = 0,45 ms, 100 nF → τ = 4,5 ms.
Firmware odpytuje A/B **co 1 ms**, więc 100 nF rozmyłoby szybkie kręcenie i gubiłoby detenty.
Kondensator jest po stronie MCU, za rezystorem — tak, żeby R ograniczał prąd ESD,
a C zbierał ładunek.

---

## 12. J_DISP (listwa 1×10)

| Z pinu | Net | Do pinu | OLED 0,91" | E-ink SPI |
|--------|-----|---------|------------|-----------|
| J5.1 | GND | GND | GND | GND |
| J5.2 | +3V3 | U4.1 (OUT) | VCC | VCC |
| J5.3 | /I2C_SCL | U1.13 (GPIO7) | SCL | — |
| J5.4 | /I2C_SDA | U1.12 (GPIO6) | SDA | — |
| J5.5 | /EPD_SCK | U1.32 (GPIO19) | — | SCK |
| J5.6 | /EPD_MOSI | U1.31 (GPIO18) | — | MOSI |
| J5.7 | /EPD_CS | U1.33 (GPIO20) | — | CS |
| J5.8 | /EPD_DC | U1.34 (GPIO21) | — | DC |
| J5.9 | /EPD_RST | U1.35 (GPIO22) | — | RST |
| J5.10 | /EPD_BUSY | U1.36 (GPIO23) | — | BUSY |

Nie wpinać OLED i e-ink naraz. Boost SSD1680 poza tą płytką.

---

## 13. Mapa pinów U1 — kontrola kompletności

Wiersz po wierszu cały QFN-40. Nazwy pinów z checklisty Espressifa, w nawiasie numer GPIO tam gdzie się różni.

| Pin | Nazwa | Net | Dokąd |
|-----|-------|-----|-------|
| 1 | LNA_IN / ANT | /RF_ANT | C14, L1 |
| 2 | VDDA3P3 | +3V3 | |
| 3 | VDDA3P3 | +3V3 | |
| 4 | CHIP_PU | /EN | R19, C11, SW17 |
| 5 | VDDPST1 | +3V3 | C6 blisko |
| 6 | XTAL_32K_P (GPIO0) | /ENC_SW_MCU | R35 (100R) + C20 → SW15.S1 |
| 7 | XTAL_32K_N (GPIO1) | /ENC_A_MCU | R33 (100R) + C18 → SW15.A |
| 8 | GPIO2 | /ENC_B_MCU | R34 (100R) + C19 → SW15.B |
| 9 | GPIO3 (ADC1_CH3) | /CC1_ADC | R_CCS1 |
| 10 | MTMS (GPIO4) | /VBAT_ADC | R7, R8, C13 |
| 11 | MTDI (GPIO5, ADC1_CH5) | /CC2_ADC | R_CCS2 |
| 12 | MTCK (GPIO6) | /I2C_SDA | U5.13, U6.13, J5.4, R18 |
| 13 | MTDO (GPIO7) | /I2C_SCL | U5.12, U6.12, J5.3, R17 |
| 14 | GPIO8 | — | **R32 10k → +3V3** |
| 15 | GPIO9 | /BOOT | R20, TP3 |
| 16 | GPIO10 | /CHG_INT | U3.7 (nINT) + pull-up 10k |
| 17 | GPIO11 | /MCP_INTA | U5.20, R22 |
| 18 | GPIO12 | /USB_DN_MCU | R4 |
| 19 | GPIO13 | /USB_DP_MCU | R3 |
| 20 | SPICS0 (GPIO24) | Net-(U1-SPICS0) | R23 |
| 21 | SPIQ (GPIO25) | Net-(U1-SPIQ) | R24 |
| 22 | SPIWP (GPIO26) | Net-(U1-SPIWP) | R25 |
| 23 | VDD_SPI (GPIO27) | +3V3 | C12 1 µF blisko |
| 24 | SPIHD (GPIO28) | Net-(U1-SPIHD) | R26 |
| 25 | SPICLK (GPIO29) | Net-(U1-SPICLK) | R27 |
| 26 | SPID (GPIO30) | Net-(U1-SPID) | R28 |
| 27 | GPIO15 | /SW_ESTOP | SW12 + R42 10k → +3V3; równolegle U5.5. **Nie spalać eFuse `JTAG_SEL_ENABLE`** |
| 28 | VDDPST2 | +3V3 | C10 blisko |
| 29 | U0TXD (GPIO16) | /U0TXD | TP1 |
| 30 | U0RXD (GPIO17) | /U0RXD | TP2 |
| 31 | SDIO_CMD (GPIO18) | /EPD_MOSI | J5.6 |
| 32 | SDIO_CLK (GPIO19) | /EPD_SCK | J5.5 |
| 33 | SDIO_DATA0 (GPIO20) | /EPD_CS | J5.7 |
| 34 | SDIO_DATA1 (GPIO21) | /EPD_DC | J5.8 |
| 35 | SDIO_DATA2 (GPIO22) | /EPD_RST | J5.9 |
| 36 | SDIO_DATA3 (GPIO23) | /EPD_BUSY | J5.10 |
| 37 | VDDA1 | +3V3 | C17 blisko |
| 38 | XTAL_N | /XTAL_N | Y1.1, C7 |
| 39 | XTAL_P | /XTAL_P_MCU | L2.2 |
| 40 | VDDA2 | +3V3 | C17 blisko |
| 41 | GND (EP) | GND | thermal vias |

GPIO24–30 to Quad-SPI flash — nie ruszać jako I/O. GPIO14 nie jest wyprowadzony w QFN40.

---

## 14. Kolejność rysowania w KiCad

1. Zasilanie: J1, FB1, C1, **C_VBUS, U3 (SGM41511), C_PMID, L4, C_SYS, C_BAT, C_REGN, C_BTST, RT1, RT2, R_PSEL, R38 (nINT)**, R6, D2, **J2 (3-pin)**, **J12 (goldpin 1×3, DNP, równolegle do J2)**, J3, C4, U4, C5. Etykiety globalne `+3V3`, `GND`, `/VBUS`, `/VBUS_FILT`, `/PMID`, `/SW`, `/BTST`, `/REGN`, **`/SYS`**, **`/BAT_CELL`**, **`/BAT_NTC`**, `/VIN_LDO`.
   **Do sprawdzenia przy rysowaniu:** `U3.1 (VAC)` zwarte z `U3.24 (VBUS)`; `U3.8` i `U3.10` zostawione jako NC; exposed pad na GND; **PSEL do REGN, nie do +3V3 ani do masy**; kołyska J3 na gałęzi `/SYS → /VIN_LDO`; **R7 na `/BAT_CELL`**; **D2 anoda na REGN**; **nPG NC bez pull-upu**; TP4 na nQON.
2. MCU: U1 z odsprzęganiem (C6, C10, C12, C17), EN (R19, C11, SW17), BOOT (R20, TP3), **R32 na GPIO8**, Y1 + C7 + C8 + **L2**.
3. RF: **C14, L1, C15, C16, L3**, J4.
4. Flash: U2, R23–R28, R29, C9.
5. USB: D1, R3, R4, R1, R2.
6. I2C i MCP: R17, R18, U5, U6, R21, R22, **TP5 na SDA, TP6 na SCL**.
7. Wejścia: SW1–SW14, SW15 + **R33–R35 i C18–C20**, **J7**, **J8**, J6, **R42 na `/SW_ESTOP`**.
8. J5, TP1–TP4, pomiary R7/R8 + **C13**, odczepy CC **R40/R41**.
9. `PWR_FLAG` na `+3V3`, `GND`, `/VBUS`, `/BAT_CELL` — bez tego ERC krzyczy o niesterowanych szynach.
10. ERC do zera, potem *Tools → Update PCB from Schematic*.

Klasy sieci do ustawienia przed routingiem:

| Klasa | Nety | Uwaga |
|-------|------|-------|
| `USB` | /USB_DP_MCU, /USB_DN_MCU | para 90 Ω |
| `RF` | /RF_ANT, /RF_M, /ANT | 50 Ω, **ciągła GND pod ścieżką** (nie wycinać!), via fencing |
| `Power` | +3V3, /BAT_CELL, /SYS, /VBUS, /VBUS_FILT, /VIN_LDO, /PMID | szersze ścieżki, ≥ 0,4 mm; VBUS 0,8 mm |
| `Default` | reszta | |

Szerokości linii `USB` i `RF` **nie da się podać, dopóki nie przypnie się stackupu** —
patrz [005-pcb-to-production.md](005-pcb-to-production.md) §2a i [review.md](review.md) §11.

---

## 15. Zostaje do zrobienia poza tym dokumentem

- Strojenie RF (C14/L1/C15, ewentualnie C16/L3) na analizatorze — wartości tutaj są startowe.
- Cload kwarcu 12 pF do korekty po pomiarze offsetu częstotliwości (±10 ppm).
- Opcjonalnie 499 Ω szeregowo na U0TXD (checklist, tłumienie harmonicznych) — TP1 to tylko pad, więc pomijalne.
- LCSC / Basic-Extended dla nowych pozycji: **U3 (SGM41511), L4, C_PMID/C_SYS/C_BAT/C_REGN/C_BTST/C_VBUS, RT1, RT2, R_PSEL, R38, R42, R_CCS1/2, J2 3-pin**, R32–R35, C12–C20, L2, L3, FB1 0805 — [002-sbom.md](002-sbom.md).
- Symbol `longfred:SGM41511` jest w bibliotece `longfred` (24 piny + EP). Footprint na instancji U3: `Package_DFN_QFN:TQFN-24-1EP_4x4mm_P0.5mm_EP2.6x2.6mm_ThermalVias`.
- Przypięcie stackupu (dielektryki) i z niego szerokości 50 Ω / 90 Ω — [review.md](review.md) §11.
- Kalibracja `LONGFRED_BATTERY_FACTOR` przy bring-upie — [review.md](review.md) §5.
- Próg odcięcia baterii z 5 % na ~15 % (dropout LDO, nie chemia ogniwa) — [review.md](review.md) §7.
- J1 to GCT USB4105 top-mount na F.Cu, czoło na lewej krawędzi — [review.md](review.md) §23.
- Placement U3/L4/J2 w +X od U1 przed routingiem — [review.md](review.md) §26.
