# longfred-v1 — katalog komponentów

Płytka: `longfred-hardware/longfred-v1a/`. Mapa GPIO i MCP: [004-schematic.md](004-schematic.md).  
Połączenia pin-do-pinu: [schematics.md](schematics.md).  
Wartości i LCSC: [002-sbom.md](002-sbom.md) §0.
Zasilanie: [charging.md](charging.md). Ustalenia #19–#32: [review.md](review.md).

**Zależy od** = bez czego dany element nie pełni swojej roli (sieć, sąsiad, szyna zasilania). Nie enumeruję każdego pinu GND.

| Ref | Grupa | Krótko |
|-----|--------|--------|
| U1 | MCU | ESP32-C6 QFN-40 |
| U2 | MCU | Flash QSPI GD25Q64E |
| Y1, C7, C8, L2 | Zegar | Kwarc 40 MHz, Cload, dławik szeregowy XTAL_P |
| C14, L1, C15, C16, L3, J4 | RF | Sieć CLCCL przy LNA_IN i gniazdo u.FL |
| J1, D1, R1–R4, FB1 | USB | Złącze, ESD, CC, szereg 22 Ω, ferryt |
| U3, U4, D2, R6, C1, C2, C4, C5, J2, J3, L4, RT1, RT2, R_PSEL | Zasilanie | USB/LiPo → 3,3 V, SGM41511 NVDC, LED STAT na REGN |
| R7, R8, C13 | Pomiary | Dzielnik VBAT na `/BAT_CELL`, filtr ADC |
| U5, U6, R17, R18, R21, R22, R42 | I2C / MCP | Ekspandery 0x20/0x21, pull-upy, INT, RESET, EStop GPIO15 |
| J5 | Wyświetlacz | Listwa 1×10 OLED I2C / e-ink SPI |
| SW1–SW14, J6, SW15, J7, J8 | Wejścia | F-klawisze, joy, enkoder, odczep enkodera, złącze kierunku |
| R33–R35, C18–C20 | Wejścia | Filtr ESD/EMI linii enkodera (100 Ω + 10 nF ×3) |
| R19, R20, R32, C6, C9–C12, C17, R23–R29, SW17, TP1–TP6 | MCU — wsparcie | EN/BOOT, GPIO8, decoupling, 0 Ω QSPI, pady UART / nQON / I2C |
| H1, H4 | Mechanika | Otwory M3 |
| H5 | Mechanika | Otwór tulei MTS-103 1/4″ |

---

## MCU i flash

### U1 — ESP32-C6

- **Grupa:** MCU
- **Rola:** SoC: Wi-Fi 6 / BLE, USB Serial/JTAG, I2C do MCP, OLED i SGM41511, SPI e-ink, ADC baterii i CC, enkoder na GPIO0–2, EStop na GPIO15, wake z deep-sleep (tylko ENC_SW).
- **Zależy od:** **+3V3** (U4), **GND**, kwarcu **Y1**, flash **U2** (QSPI), **EN** (R19 / SW17 / C11). USB programowania: **J1 → D1 → R3/R4**. RF: **L1 → J4**. Bez **U5/U6** nie ma klawiatury/joy; bez **J5** nie ma wyświetlacza.

### U2 — GD25Q64ESIGR

- **Grupa:** MCU
- **Rola:** 8 MB flash programu (SPI, 64 Mbit, SOIC-8 208 mil). Linie CS/Q/WP/HD/CLK/D przez zwory **R23–R28**. Pin 7 domyślnie jest HOLD#.
- **Zależy od:** **U1** (QSPI), **+3V3**, **GND**, pull-upu **R29** na FLASH_HD. Bez U1 i 3,3 V nie startuje.

### R23, R24, R25, R26, R27, R28 — 0 Ω (QSPI)

- **Grupa:** MCU
- **Rola:** Szeregowe zwory Espressif na SPICS0, SPIQ, SPIWP, SPIHD, SPICLK, SPID. Pozwalają odciąć flash przy debugowaniu.
- **Zależy od:** **U1** (piny 20, 21, 22, 24, 25, 26) i **U2** (1, 2, 3, 7, 6, 5). Muszą być 0 Ω (lub zwarte) przy normalnym bootcie.

### R29 — 10 kΩ

- **Grupa:** MCU
- **Rola:** Pull-up FLASH_HD (~HOLD/IO3) do **+3V3**.
- **Zależy od:** **U2** pin 7 i szyny **+3V3**.

### C6, C9, C10, C12, C17 — odsprzęganie U1 i U2

- **Grupa:** MCU
- **Rola:** Wszystkie wiszą na **+3V3** i **GND** — liczy się wyłącznie fizyczne umiejscowienie przy konkretnym pinie:

| Ref | Wartość | Przy którym pinie | Skąd wymóg |
|-----|---------|-------------------|------------|
| C6 | 100 nF | U1.5 VDDPST1 | checklist: 0,1 µF przy każdym VDDPST |
| C10 | 100 nF | U1.28 VDDPST2 | jak wyżej |
| C12 | 1 µF | U1.23 VDD_SPI | checklist: 0,1 µF **i** 1 µF przy VDD_SPI |
| C9 | 100 nF | U2.8 VCC flash | pełni też rolę 0,1 µF dla VDD_SPI |
| C17 | 100 nF | U1.37 / U1.40 VDDA1/VDDA2 | dobra praktyka, nie wymóg checklisty |
| C5 | 10 µF | szyna przy U1.2 / U1.3 VDDA3P3 | checklist: 10 µF na szynie — przy TX prąd skacze i szyna siada |

- **Zależy od:** szyny **+3V3** (U4) i **GND**.

### R32 — 10 kΩ

- **Grupa:** MCU — wsparcie
- **Rola:** Pull-up GPIO8 (pin 14) do +3V3. GPIO8 to pin strappingu: SPI boot działa przy dowolnym jego stanie, ale **Joint Download Boot wymaga GPIO8 = 1**. Bez pull-upu nie ma sprzętowej ścieżki ratunkowej do UART / USB download boot.
- **Zależy od:** **U1** pin 14 i **+3V3**.

---

## Zegar

### Y1 — 40 MHz (3225)

- **Grupa:** Zegar
- **Rola:** Oscylator główny ESP32-C6 (XTAL_N / XTAL_P). Częstotliwość tylko 40 MHz.
- **Symbol:** `Device:Crystal_GND24` — piny **1 i 3** to kwarc, **2 i 4** to ekran na GND. Footprint `Crystal_SMD_3225-4Pin` ma pady rozmieszczone po obwodzie, więc końcówki kwarcu leżą po skosie (1 i 3). Dwupinowy `Device:Crystal` **nie pasuje**: wsadziłby XTAL_P na pad ekranu, a prawdziwą drugą końcówkę zostawił w powietrzu — kwarc by nie zadrgał.
- **Zależy od:** **U1** pin 38 (XTAL_N) i pin 39 przez **L2** (XTAL_P), kondensatorów **C7/C8**, **GND** na padach 2 i 4.

### C7, C8 — 12 pF

- **Grupa:** Zegar
- **Rola:** Cload kwarcu (startowo 12 pF; strojenie wg DS Y1 + Cstray PCB, cel ±10 ppm).
- **Zależy od:** **Y1** (C7 przy XTAL_N na pinie 1, C8 przy XTAL_P na pinie 3 — po stronie kwarcu, nie za L2) i **GND**.

### L2 — 24 nH

- **Grupa:** Zegar
- **Rola:** Dławik szeregowy na torze XTAL_P między kwarcem a pinem 39 U1. Tłumi harmoniczne kwarcu wchodzące w pasmo RF (wymóg checklisty Espressif). Rozbija net na `/XTAL_P` (strona Y1 + C8) i `/XTAL_P_MCU` (pin 39).
- **Zależy od:** **Y1** pin 3 i **U1** pin 39. Wartość startowa, do korekty po teście RF.

---

## RF

### C14, L1, C15, C16, L3 — sieć CLCCL

- **Grupa:** RF
- **Rola:** Filtr pasmowy i dopasowanie impedancji przy **LNA_IN**, wymagane przez Espressif (struktura C shunt – L szereg – C shunt – C shunt – L szereg). Kolejno: **C14** 1,5 pF shunt przy pinie 1, **L1** 2,4 nH szeregowo do `/RF_M`, **C15** 1,5 pF shunt, **C16** shunt DNP i **L3** 0 Ω szeregowo do `/ANT` — te dwie ostatnie to pozycje strojeniowe.
- **Zakresy Espressifa:** kondensatory 1,2–1,8 pF, dławik 2,0–3,0 nH. Wartości tutaj są startowe; docelowe po pomiarze S11/S21 (cel: S11 blisko 35+j0, S21 < −35 dB przy 4,8 i 7,2 GHz).
- **Wymogi montażu:** **0201**, jak najbliżej pinu 1, stub przy C14 (pierwszy kondensator od strony czipa). Ścieżka 50 Ω, keep-out wokół, nie krzyżować z USB ani torem kwarcu.
- **Zależy od:** **U1** pin 1 (LNA_IN) i **J4**.

### J4 — u.FL

- **Grupa:** RF
- **Rola:** Gniazdo anteny 2,4 GHz (antena off-board).
- **Zależy od:** **L3** (sygnał, koniec sieci CLCCL) i **GND** (obudowa). Bez anteny na u.FL zasięg Wi-Fi/BLE jest zły, a Espressif ostrzega, że praca bez anteny może uszkodzić tor RF.

---

## USB

### J1 — USB-C (16P, GCT USB4105-GF-A-120, C5184243, top-mount)

- **Grupa:** USB
- **Rola:** Zasilanie VBUS, enumeracja USB 2.0 Full Speed (CDC / Serial-JTAG), CC1/CC2 dla źródła 5 V.
- **Część:** GCT USB4105-GF-A-120, LCSC C5184243. Zaczep obudowy 1,20 mm, złoto flash. Ten sam wzór padów co USB4105-GF-A.
- **Footprint:** `Connector_USB:USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal` na **F.Cu** (elektronika). Model 3D: `Connector_USB.3dshapes/USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal.step`. Nie odwracać na B.Cu — lico z przyciskami ma zostać płaskie. Czoło gniazda równo z lewą krawędzią płytki; otwór w obudowie jest przesunięty w stronę F.Cu, nie w osi laminatu 1,6 mm ([review.md](review.md) §23).
- **Zależy od:** **R1/R2** (CC do GND), **D1** (ESD na D+/D−), **R3/R4** i **U1** (USB_D−/D+), **FB1** na VBUS. Mechanicznie: krawędź lewa płytki.

### D1 — USBLC6-2SC6

- **Grupa:** USB
- **Rola:** Ogranicznik ESD na D+ / D− i VBUS (SOT-23-6). Strona złącza: piny 1/3; strona MCU: 6/4.
- **Zależy od:** **J1** (`/USB_DP`, `/USB_DN`, `/VBUS`), **GND**, dalej **R3/R4**. Bez D1 port jest podatny na ESD.

### R3, R4 — 22 Ω

- **Grupa:** USB
- **Rola:** Rezystory szeregowe USB: R3 na D+, R4 na D−, między D1 a U1.
- **Zależy od:** **D1** (piny 4 i 6) i **U1** (piny 19 i 18). Klasa sieci USB, para różnicowa.

### R1, R2 — 5,1 kΩ

- **Grupa:** USB
- **Rola:** Pull-down CC1 i CC2 do GND (urządzenie USB-C, żądanie 5 V).
- **Zależy od:** **J1** (A5 / B5) i **GND**. Bez nich host może nie podać VBUS.

### FB1 — ferryt

- **Grupa:** USB
- **Rola:** Filtr VBUS → `/VBUS_FILT` (szum USB vs. ładowarka i LDO).
- **Zależy od:** **J1** (VBUS) po stronie wejścia; **C1**, **C_VBUS**, **U3.VBUS/VAC** po stronie filtracji. Obudowa **0805, I_R ≥ 2 A** — 0402 nasyci się przy IINDPM 1,5 A ([review.md](review.md) §22).

---

## Zasilanie i ładowanie

```
J1 VBUS ── FB1 ── VBUS_FILT ── U3 (SGM41511, buck 1,5 MHz, NVDC)
                                 │  BAT ◄──► J2 LiPo+ (ogniwo, przed kołyską)
                                 │  TS  ◄─── J2 NTC (RT1/RT2 → okno 0–45 °C)
                                 └► SYS ── J3 kołyska ── VIN_LDO ── U4.IN (NCV8177) ── +3V3
```

**To nie jest OR-owanie dwóch źródeł.** Wewnętrzny BATFET łączy BAT z SYS, a konwerter buck
zasila SYS z VBUS (architektura **NVDC**). `SYS` = `max(V_BAT, VSYS_MIN = 3,6 V)`, ogniwo
ładuje się „obok", a przy przeciążeniu portu dopycha moc do SYS (supplement mode).
Pełne wyliczenia i mapa rejestrów: [charging.md](charging.md), [review.md](review.md) §18.

**Kołyska siedzi na gałęzi `SYS → VIN_LDO`, nie na plusie ogniwa.** Ładowanie działa
niezależnie od położenia kołyski **z definicji topologii** — pin BAT jest przed nią.
Kołyska odcina tylko *system*. Ustalenie [review.md](review.md) §1 nie ma już jak wrócić.

### U3 — SGM41511

- **Grupa:** Zasilanie
- **Rola:** Ładowarka przełączająca 1S, buck 1,5 MHz, do 3 A, ze ścieżką mocy NVDC i sterowaniem po I²C (**adres 0x6B**). Zastępuje TP4065 **i** dyskretny load-share (D3, Q1, R30, R31). VBUS/VAC = `/VBUS_FILT`, BAT = `/BAT_CELL` (przed kołyską), SYS zasila system, TS mierzy temperaturę ogniwa.
- **Obudowa:** TQFN-4×4-24L, **θ_JA = 37 °C/W**, Tj(max) 150 °C. Raster 0,5 mm + exposed pad → **wymaga reflow**, nie da się polutować ręcznie.
- **Zależy od:** **FB1/J1** (wejście USB), ogniwa i termistora przez **J2**, **L4 + komplet kondensatorów** (C_PMID, C_SYS, C_BAT, C_REGN, C_BTST, C_VBUS), **RT1/RT2** (okno temperatur), **R_PSEL**, magistrali I²C (wspólnej z MCP23017 i OLED), **D2/R6** (LED STAT).
- **Termika:** P_strat 0,30 W przy 0,5C i 0,50 W przy 0,9C → Tj **51–59 °C** przy Ta 40 °C. Dla porównania TP4065 przy 500 mA dawał 0,93 W i Tj ~123 °C. Termoregulację ustawić na **80 °C**, nie 120 °C — ze względu na temperaturę obudowy trzymanej w dłoni (EN 62368-1).
- **Do sprawdzenia przy rysowaniu:** `VAC (pin 1)` **musi** być zwarte z `VBUS (pin 24)`; piny 8 i 10 (NC) zostawić niepodłączone; exposed pad na GND przez macierz przelotek.
- **⚠ Trzy kontrakty niewidoczne dla ERC/DRC:**
  1. **Watchdog I²C.** Najpierw `WD_RST = 1`, potem konfiguracja, potem `WATCHDOG[1:0] = 00`. Wygaśnięcie bez tego przywraca ICHG = 2040 mA i VREG = 4,208 V. [review.md](review.md) §20.
  2. **PSEL do REGN.** W trybie domyślnym PSEL steruje IINDPM w czasie rzeczywistym i twardo ogranicza pobór do 500 mA. **Nie do +3V3, nie do masy.** [review.md](review.md) §21.
  3. **Sufity:** ICHG ≤ 960 mA, IINDPM ≤ 1,5 A, TREG = 80 °C, `BATFET_DIS = 0`. [review.md](review.md) §22, §31.
- **EMC:** węzeł SW przełącza z 1,5 MHz kilkanaście mm od sekcji 2,4 GHz. Radia to nie dotyka bezpośrednio (3,3 V robi nadal NCV8177 — kaskada buck + LDO), ale layout musi to wesprzeć: patrz [005](005-pcb-to-production.md) etap 3a.

### L4 — 1 µH ekranowany

- **Grupa:** Zasilanie
- **Rola:** Dławik wyjściowy konwertera. SW (piny 19/20) → SYS (piny 15/16).
- **Wymagania:** **ekranowany** (nieekranowany rozsiewa pole w płaszczyznę GND), **I_sat ≥ 3 A**, niskie DCR i niskie straty rdzenia przy 1,5 MHz. Umieścić **tuż przy pinach SW**, powierzchnia węzła SW minimalna. [review.md](review.md) §22.
- **Zależy od:** **U3**, **C_SYS**.

### RT1 — 9,31 kΩ, RT2 — 442 kΩ

- **Grupa:** Zasilanie / bezpieczeństwo
- **Rola:** Dzielnik biasujący pin TS. RT1 z REGN do TS, RT2 z TS do GND równolegle z termistorem ogniwa. Wyznaczają **okno ładowania 0–45 °C** zgodne ze specyfikacją ogniwa.
- **Dobór:** progi układu to `V_T1 = 73,2 %` i `V_T4 = 34,1 %` napięcia REGN. Dla termistora **B3435** (10 kΩ @ 25 °C; R(0 °C) = 27,28 kΩ, R(45 °C) ≈ 4,91 kΩ) wychodzi RT1 = 9,38 kΩ, RT2 = 420 kΩ → najbliższe E96 to **9,31 kΩ / 422 kΩ**. Na płytce RT2 to **442 kΩ, C5101**, ten sam numer co R7, R43 i R51. Okno B3435 przechodzi wtedy w 1,35–44,86 °C, a B3900 w 3,97–42,35 °C. Oba zostają w 0–45 °C.
- **Dlaczego akurat pod B3435, skoro pakiet może mieć B3900:** to samo oznaczenie LP503759 bywa dostarczane z B3435 albo B3900. Termistor o wyższym B ma stromszą charakterystykę, więc przy dzielniku dobranym pod niższe B te same progi rezystancji wypadają bliżej 25 °C i **okno się zawęża** — pakiet B3900 dostaje +4…42 °C zamiast 0…45 °C. Odwrotny wybór (dzielnik pod B3900, pakiet B3435) rozszerzyłby okno do −3…48 °C, czyli **poza specyfikację ogniwa**. Reguła: **dobierać pod najniższe B, jakie może się trafić.** Wariant dla potwierdzonego B3900: RT1 = 7,87 kΩ, RT2 = 61,9 kΩ.
- **Weryfikacja bez przyrządów:** w temperaturze pokojowej ładowanie ma ruszyć normalnie (LED STAT świeci ciągle). **Miganie 1 Hz** oznacza TS poza oknem, czyli inny termistor albo zła kolejność przewodów. Stan TS czyta się też z `NTC_FAULT[2:0]` w REG09.
- **Ucieczka awaryjna:** datasheet dopuszcza wyłączenie TS dzielnikiem 10 k / 10 k. Wyłącznie do debugowania — traci się wtedy dowód zgodności z Annex M.
- **Zależy od:** **U3.11 (TS)**, **U3.22 (REGN)**, **J2.3** (termistor), **GND**.

### R_PSEL — 100 kΩ

- **Grupa:** Zasilanie / bezpieczeństwo
- **Rola:** Podciąga PSEL do **REGN** → domyślny limit wejściowy **500 mA (USB 2.0)**, obowiązujący zanim host cokolwiek powie po I²C i **także wtedy, gdy firmware jest martwy oraz gdy kołyska jest otwarta**. Jedyna warstwa zgodności z USB, która nie zależy od kodu.
- **Zamknięte:** tylko REGN. `+3V3` przy otwartej kołysce jest zerem → PSEL niski → limit 2,4 A. [review.md](review.md) §21.
- **Zależy od:** **U3.2 (PSEL)**, **U3.22 (REGN)**.

### R_CCS1, R_CCS2 — 2× 10 kΩ

- **Grupa:** Zasilanie / USB
- **Rola:** Odczep CC1 → GPIO3 (ADC1_CH3) i CC2 → GPIO5 (ADC1_CH5). Firmware odczytuje napięcie na CC i rozpoznaje, ile prądu reklamuje źródło (0,42 V = default, 0,94 V = 1,5 A, 1,69 V = 3,0 A), po czym ustawia IINDPM **z sufitem 1,5 A**. Bez odczepu formalnie wolno nam tylko 500 mA.
- **Dlaczego bez dzielnika:** napięcia mieszczą się w zakresie ADC przy atenuacji 11 dB. Rezystory są ochroną pinu; upływ ADC jest pomijalny wobec 5,1 kΩ Rd, więc reklamowanie prądu nie jest zaburzone.
- **Zależy od:** **J1.A5/B5** (CC1/CC2), **R1/R2** (5,1 kΩ Rd), **U1.9/U1.11**.

### D2 — LED STAT

- **Grupa:** Zasilanie
- **Rola:** Dioda stanu ładowania (anoda **REGN**, katoda przez R6 na STAT). Wyjście STAT U3 jest open-drain: **niskie = ładowanie** (LED świeci), wysokie = zakończone lub sleep (LED zgaszona), **miganie 1 Hz = błąd** (np. ogniwo poza oknem 0–45 °C). Anoda na REGN, nie na `+3V3` — inaczej dioda jest martwa przy otwartej kołysce ([review.md](review.md) §19).
- **Zależy od:** **R6**, **U3.STAT**, **REGN**. Działa przy ładowaniu wyłączonego pilota.

### R6 — 2,2 kΩ

- **Grupa:** Zasilanie
- **Rola:** Ograniczenie prądu LED STAT. 2,2 kΩ przy REGN 4,65 V / Vf 2,0 V ≈ 1,2 mA. 1 kΩ z poprzedniej rewizji było liczone na 3,3 V.
- **Zależy od:** **U3.STAT** i **D2**.

### ~~D3, Q1, R30, R31~~ — usunięte

Dyskretne OR-owanie zasilania (Schottky D3 + load-share na PMOS Q1 z dzielnikiem R30/R31)
zastąpione **wewnętrznym BATFET-em U3** i architekturą NVDC. Analiza tego układu była
poprawna — orientacja S/D, kierunek diody pasożytniczej i dobór `R30 ≥ 13 · R31` sprawdzone
i opisane w [review.md](review.md) §16 — ale najpewniejszy sposób na nieodwrócenie
tranzystora to nie mieć tranzystora, którego ERC i DRC i tak by nie sprawdziły.

Przy okazji znika spadek 0,35 V na D3, dzięki czemu wejście LDO idzie z `SYS` (3,6–4,2 V)
zamiast z `VBUS − Vf` (4,4–4,95 V) — to jest mechanizm, który zamyka [review.md](review.md) §4.

### U4 — NCV8177BMX330TCG

- **Grupa:** Zasilanie
- **Rola:** LDO 3,3 V z `/VIN_LDO`. IN i EN na VIN_LDO (zawsze on), OUT = **+3V3**, EP/GND = GND.
- **Część:** onsemi **NCV8177BMX330TCG**, LCSC **C604053**. Zastępuje NCP167BMX330TBG (C892227), którego w bazie JLCPCB z 2026-10-15 było 6 sztuk. Ta sama obudowa XDFN-4 1×1 mm (onsemi case 711AJ) i ten sam pinout, więc footprint się nie zmienia. Symbol na schemacie zostaje `longfred:NCP167BMX330`.
- **Pinout (potwierdzony z [DS onsemi](https://www.onsemi.com/pdf/datasheet/ncv8177-d.pdf)):** XDFN4 pin 1 = OUT, 2 = GND, 3 = EN, 4 = IN, EPAD = GND. Wersja B, bez rozładowania wyjścia.
- **Zależy od:** **VIN_LDO** (za kołyską, z `/SYS`), **C4** (wejście), **C5** (wyjście). Cała logika (U1, U2, U5, U6, J5) stoi na tym 3,3 V. LED STAT **nie** — siedzi na REGN.
- **Parametry.** 500 mA (ogranicznik prądu minimum 510 mA), VIN 1,6–5,5 V, Iq 60 µA typ / 90 µA max. θ_JA (XDFN4 1×1 mm) = **223 °C/W**, Tj(max) = 125 °C. Wejście LDO to `SYS` = 3,6–4,2 V, spadek 0,3–0,9 V, Tj przy 350 mA **63–110 °C** przy Ta 40 °C. **EPAD obowiązkowo na płaszczyznę GND przez macierz przelotek.** Wyspę cieplną rozdzielić od U3 z powodu EMI węzła SW, nie ciepła.
- **Dropout:** 110 mV typ / 190 mV max @ 500 mA (dla VOUT 3,0–3,6 V). Przy 350 mA ≈ 77–133 mV → **minimum ~3,43 V na wejściu** dla twardych 3,3 V pod obciążeniem TX. To LDO, a nie chemia ogniwa, wyznacza próg odcięcia baterii (~3,35 V, nie 3,25 V). Q1 nie istnieje, nie doliczać Rds(on).

### C1 — 100 nF, C2 — 1 µF / 25 V (C_VBUS)

- **Grupa:** Zasilanie
- **Rola:** C1 ceramiczny na `/VBUS_FILT` za ferrytem; C2 = **C_VBUS 1 µF X7R 25 V w 0603** bezpośrednio przy U3.24. Nie 0402 — 1 µF/25 V X7R w 0402 praktycznie nie istnieje ([review.md](review.md) §32).
- **Zależy od:** **FB1** / **U3.VBUS** i **GND**.

### C3 — 10 µF

- **Grupa:** Zasilanie
- **Rola:** Bulk na `/BAT_CELL` przy ogniwie / pinach BAT U3 (przed kołyską, po stronie ładowarki). Rolę tę przejmuje **C_BAT 10 µF** — patrz sekcja U3.
- **Zależy od:** **BAT_CELL** i **GND**.

### C4 — 4,7 µF

- **Grupa:** Zasilanie
- **Rola:** Wejście LDO (`/VIN_LDO` przy U4).
- **Dielektryk:** **X7R 25 V**, Samsung CL21B475KAFNNNE, **C98195**, ten sam co C34. Spełnia wymóg datasheetu NCV8177 dla CIN (X5R albo X7R).
- **Zależy od:** **U4.IN** i **GND**.

### C5 — 10 µF

- **Grupa:** Zasilanie
- **Rola:** Bulk wyjścia **+3V3**.
- **Dielektryk:** **X5R lub X7R**. NCV8177 jest stabilny przy **minimum 0,8 µF pojemności efektywnej** i ESR poniżej 0,5 Ω; datasheet ostrzega, że w małych obudowach (0201) pojemność efektywna gwałtownie spada od DC bias. 10 µF 0805 daje ogromny zapas — **nie schodzić na 1 µF w 0402**, tam DC bias zje połowę i LDO może stracić stabilność.
- **Umieszczenie:** fizycznie **przy pinach zasilania U1**, nie przy LDO. Przy skoku prądu 350 mA (Wi-Fi TX) liczy się lokalny zbiornik ładunku, a U4 i U1 są ~8 mm od siebie — to jest lekcja o „lokalnej beczce ładunku” z `knowledge-sources/art-of-electronics/05-feedback-filters-oscillators.md:1026`.
- **Zależy od:** **U4.OUT** i **GND**.

### J2 — BAT (Molex PicoBlade 1,25 mm, 3 piny)

- **Grupa:** Zasilanie
- **Rola:** Gniazdo ogniwa LiPo: pin 1 = `/BAT_CELL` (plus), pin 2 = **GND**, pin 3 = `/BAT_NTC` (termistor).
- **Zależy od:** ogniwa off-board, **U3.BAT** (ładowarka jest tu, przed kołyską), **U3.TS** + **RT1/RT2** (termistor).
- **⚠ Typ złącza jest krytyczny:** pakiet kończy się **Molex 51021-0300 (PicoBlade)**, więc na płytce ma być **53261-0371** (SMT kątowe) lub **53398-0371** (SMT pionowe). **JST GH ma ten sam raster 1,25 mm, ale nie jest kompatybilny mechanicznie**, a JST-PH to w ogóle 2,0 mm. Pomyłka tutaj oznacza pakiet, którego nie da się wpiąć. Footprint: `Connector_Molex:Molex_PicoBlade_53261-0371_1x03-1MP_P1.25mm_Horizontal`. **Rating styku 1,0 A → ICHG ≤ 960 mA** ([review.md](review.md) §22).
- **Ogniwo:** **Akyga LP503759** — 3,7 V / 1200 mAh, 5,0 × 37 × 59 mm, PCM + NTC 10 kΩ, max ładowania **1C**, nominalny 0,2C, cut-off 2,75 V, ładowanie **0–45 °C**, R_wew < 200 mΩ, 500 cykli do 80 % przy 4,2 V. Dystrybucja: Ropla **AKY1190** (przewody 20 mm) lub **AKY2286** (100 mm). Pojemność konfigurowana w firmwarze jako `LONGFRED_PACK_MAH` — **parametr bezpieczeństwa**, bo steruje ICHG.
- **⚠ Nie zamawiać indeksu AKY2145** — ten sam model i tytuł „PCM+NTC", ale w tabeli parametrów `Zabezpieczenie: brak`. **Zamawiać po indeksie dystrybutora, nie po oznaczeniu `LP503759`.**
- **Maksymalny prąd zależy od dostawcy:** Akyga dopuszcza 1C, ale „ten sam" LP503759 od LiPol Battery ma maksimum 600 mA (0,5C). Dlatego **tryb 0,9C wolno udostępnić tylko dla pakietu z deklarowanym maksimum ≥ 1C**, a domyślne 0,5C jest bezpieczne dla każdego wariantu.
- **Mechanika:** pakiet ma **37 mm szerokości, a płytka 35 mm** — ogniwo wystaje po ~1 mm z każdej strony. Do uwzględnienia w obudowie; pouch cell nie może opierać się o krawędź ani o nic ostrego.
- **Bezpieczeństwo:** `/BAT_CELL` nie ma na płytce ani zabezpieczenia odwrotnej polaryzacji, ani bezpiecznika. Ogniwo potrafi oddać kilkadziesiąt amperów w zwarcie. **Wymagany pakiet z układem PCM** (over-discharge / over-current / short-circuit) i certyfikatem **IEC 62133-2**. Trzeci przewód (NTC) daje dodatkowo zgodność z **IEC 62368-1 Annex M** — patrz [005-pcb-to-production.md](005-pcb-to-production.md) §8.
- **Do potwierdzenia:** kolejność pinów w złączu z kartą katalogową konkretnego indeksu Ropla przed pierwszym podłączeniem.

### J12 — odczep ogniwa (goldpin 1×3, DNP)

- **Grupa:** Zasilanie
- **Rola:** Trzy otwory przewlekane równolegle do J2. Pin 1 = `/BAT_CELL`, pin 2 = **GND**, pin 3 = `/BAT_NTC`. Nieobsadzane; można wlutować goldpin 2,54 mm.
- **Footprint:** `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical`. Same otwory, bez kołków montażowych. Poza BOM i poza plikiem pozycji.
- **J2 zostaje gniazdem pakietu.** J12 nie jest drugim ogniwem ani wejściem paluszków: koszyczek 3×AAA ma w [power-options.md](power-options.md) osobne wejście J13.
- **Prowadzenie:** krótki mostek J12.1 do miedzi `/BAT_CELL` przy J2, klasa 0,4 mm. Nie ciągnąć drugiej pętli ładowania przez płytkę. `/BAT_NTC` zostaje 0,2 mm, GND to strefa. Pin 1 footprintu (kwadratowy pad) to plus.

### J3 — ROCKER (GH 1,25 mm 2P)

- **Grupa:** Zasilanie
- **Rola:** Złącze kołyski ON-OFF na gałęzi **`SYS → VIN_LDO`**: pin 1 `/SYS`, pin 2 `/VIN_LDO`. **Nie na plusie ogniwa.**
- **Zależy od:** **U3.SYS** i kołyski 15×10 mm (off-board). Rozwarcie odcina **system** od SYS, ale ogniwo zostaje podpięte do ładowarki, więc ładowanie działa przy wyłączonym pilocie — tym razem z definicji topologii, a nie dzięki zabiegowi z umiejscowieniem pinu BAT.
- **Prąd:** tylko prąd systemu (≤350 mA), nigdy prąd ładowania. Pętla ładowania to teraz krótkie `J2 → U3`, więc znika problem ~75 mm pętli obok sekcji RF.
- **Pobór spoczynkowy przy rozwartej kołysce:** **20 µA typ / 40 µA max** (`IBQ_HIZ_BON` układu U3), czyli ~1,2 %/miesiąc na pakiecie 1200 mAh. Ship mode (10 µA) wymagałby impulsu na nQON do wybudzenia — przy kołysce bistabilnej nietrywialne, odłożone na v2.

---

## Pomiary ADC

### R7 — 442 kΩ, R8 — 160 kΩ, C13 — 100 nF

- **Grupa:** Pomiary
- **Rola:** Dzielnik `/BAT_CELL` → `/VBAT_ADC` na GPIO4 (ADC1_CH4), jak TinyC6. **C13** filtruje węzeł do GND — 602 kΩ wprost na wejście ADC ESP32 daje szumiące odczyty. Stała czasowa τ = R_th · C = 117 kΩ · 100 nF ≈ 12 ms, czyli bez wpływu na okres próbkowania firmware. **R7 od `/BAT_CELL`, nie od `/SYS`** — przy USB SYS = VSYS_MIN + 190 mV i nie jest napięciem ogniwa ([review.md](review.md) §25).
- **Impedancja źródła:** R_th = 442k ∥ 160k = **117,5 kΩ**. To łamie regułę „R_out ≤ 1/10 R_in” (`knowledge-sources/art-of-electronics/01-foundations.md:750`), ale C13 rozwiązuje settling. **Zostawiamy 442k/160k** dla zgodności z TinyC6. Pobór 7 µA jest stały (przed kołyską); alternatywa 100k/36k (34 µA) nie jest już „za darmo”.
- **Firmware:** ignorować procenty gdy `VBUS_STAT ≠ 0`. Mapa `(V − 3,35) / 0,76`.
- **⚠ Bring-up:** `BATTERY_CONVERSION_FACTOR` w firmware ma domyślnie `1.7`, odziedziczone z innej płytki. Dla 442k/160k (przekładnia 0,2658) przy atenuacji 11 dB teoretyczna wartość to **2,30–2,85**. Przy 1,7 pełne ogniwo raportuje ~3,11 V → 0 % → urządzenie **natychmiast zasypia**. Przeskalować przez `LONGFRED_BATTERY_FACTOR` wg `suggested_factor` z logu. Patrz [review.md](review.md) §5.
- **⚠ Mapa procentów:** przy napięciu końcowym **4,112 V** stara mapa `(V − 3,2) / 1,0` raportowałaby dla pełnego ogniwa **91 %** — użytkownik nigdy nie zobaczyłby 100 %. Nowa mapa: **`(V − 3,35) / 0,76`**, gdzie 3,35 V to próg podyktowany dropoutem LDO (§7), a nie chemią ogniwa. `USE_BATTERY_SLEEP_AT_PERCENT` wraca przy niej do 3–5 %. Patrz [charging.md](charging.md).
- **Zależy od:** **`/BAT_CELL`** (przed kołyską), **U1** pin 10, **GND** (R8, C13). Firmware: `BATTERY_ADC` / współczynnik konwersji wariantu v1.

### ~~R9 — 4,7 kΩ, R10 — 6,8 kΩ~~ — usunięte

Dzielnik `/VBUS → /VBUS_ADC` na GPIO10 był obejściem faktu, że GPIO10 nie ma kanału ADC
na ESP32-C6 (ADC1 obsługuje tylko GPIO0–6) — służył jako cyfrowa flaga „USB wpięte".
Po zmianie U3 na SGM41511 status wejścia czytamy z rejestru **`VBUS_STAT[2:0]` (REG08)**,
i to z większą rozdzielczością: nie tylko „jest / nie ma", ale też typ źródła i to, czy
układ jest w IINDPM lub VINDPM.

**GPIO10 przejmuje `/CHG_INT`** — wyjście nINT układu U3 (open-drain, pull-up 10 kΩ).
Układ wysyła impuls 256 µs przy zmianie statusu lub błędzie, więc firmware nie musi
odpytywać magistrali w pętli. Bilans pinów bez zmian, dwa rezystory mniej.

---

## I2C i ekspandery

Magistrala: GPIO6/7, pull-upy **jedna para** R17/R18 do +3V3. Adresy: U5 **0x20**, U6 **0x21**, OLED **0x3C** na J5.

### U5 — MCP23017 (0x20)

- **Grupa:** I2C / MCP
- **Rola:** Klawiatura: GPA0–6 = F0–F6, GPB0–6 = F7, F8, Shift1, Shift2, EStop, Menu, Back. INTA → MCU. GPA7/GPB7 **nie jako wejścia** — patrz ostrzeżenie pod U6.
- **Obudowa: SSOP-28** (`Package_SO:SSOP-28_5.3x10.2mm_P0.65mm`, MPN **MCP23017-E/SS**), nie SOIC-28W. Korpus 5,3 × 10,2 = 54 mm² zamiast 7,5 × 17,9 = 134 mm². Numeracja pinów SPDIP/SOIC/SSOP jest identyczna, więc symbol i netlista bez zmian. **QFN-28 ma inny pinout** (GPA0 = 17) — nie podstawiać.
- **Wykorzystanie: 14 z 14 dostępnych wejść.** Ten układ jest pełny. GPIO3/5 są na CC, GPIO15 na EStop — wolnego GPIO MCU już nie ma.
- **Zależy od:** **+3V3**, **GND**, **R17/R18** (I2C), **R21** (RESET), **R22** + **U1.GPIO11** (INTA), **SW1–SW14**. A0=A1=A2 = GND.

### U6 — MCP23017 (0x21)

- **Grupa:** I2C / MCP
- **Rola:** Joystick GPA0–4, kierunek GPA5 (tył) i GPA6 (przód). Port B i GPA7 nieużywane. Po wymianie na TCA9555: P10–P14, P15 i P16 — [b2-tca9555.md](b2-tca9555.md).
- **Obudowa: SSOP-28**, jak U5 — patrz wyżej.
- **⚠ Dlaczego dwa układy, a nie jeden.** Wejść jest 21 (14 przycisków + 5 joystick + 2 kierunek), a MCP23017 daje **14**, nie 16. GPIO3/5 są na CC, GPIO15 na EStop — rezerwy GPIO nie ma. Jeden układ dałby się domknąć drabinką rezystorową joysticka na ADC, ale to refaktor `power/battery.rs` i utrata skosów — rozwiązanie opisane i odrzucone w [review.md](review.md) §17.
- **⚠ GPA7/GPB7 są output-only — `IODIRA/B = 0x7F`.** Datasheet DS20001952 **Rev D** podaje to w liście cech na pierwszej stronie: *„Pins GPA7, GPB7 are output only for MCP23017”*, tabela 2-1 powtarza „Output only (MCP23017)”. Zmiana poziomu na tych pinach **w trakcie odczytu rejestru GPIO może uszkodzić dane na SDA**, a zgłaszano też zawieszanie hosta I2C — więc to ryzyko dla **całej magistrali**, nie dla samego układu. U nas oba są NC z pull-upem, czyli stabilnie wysoko i bug się nie odpala, ale to zbieg okoliczności, nie projekt.
- **⚠ 10 nieużywanych pinów — firmware musi włączyć pull-upy.** MCP23017 po resecie ma `IODIR = 0xFF` (wejścia) i `GPPU = 0x00` (**pull-upy wyłączone**), co dałoby 10 wiszących wejść CMOS. AoE: wiszące wejście CMOS wprowadza oba tranzystory wyjściowe w częściowe przewodzenie — „wastes considerable power … can overheat and damage the device” (`knowledge-sources/art-of-electronics/08-digital-electronics.md:1115`). `mcp_init` ustawia `GPPU = 0xFF`, więc jest dobrze, ale **to jest wymóg projektu sprzętowego, nie wybór firmware'u**.
- **Zależy od:** **+3V3**, **GND**, tej samej magistrali I2C, **R21** (RESET wspólny), **J6**, **J8**. A0 = +3V3, A1=A2 = GND.

### R17 — 2,2 kΩ (SCL), R18 — 2,2 kΩ (SDA)

- **Grupa:** I2C / MCP
- **Rola:** Pull-upy I2C. Jedna para na całą magistralę (MCP ×2 + OLED).
- **Dobór — dlaczego 2,2 kΩ, a nie 4,7 kΩ:** OLED idzie **kablem Dupont** (patrz J5), a 15–20 cm nieekranowanej taśmy to ~50–100 pF. Łączna pojemność magistrali dochodzi do ~100–150 pF, a fast-mode (400 kHz) wymaga tr ≤ 300 ns, czyli Rp,max = 300 ns / (0,8473 · Cb) = **2,4–3,5 kΩ**. 4,7 kΩ wypadało poza spec i działało tylko dzięki własnym pull-upom modułu OLED — czyli poprawność zależała od tego, jaki moduł ktoś wetknie. 2,2 kΩ wyrabia się samo przy 150 pF (tr ≈ 280 ns), a z modułem równolegle daje 1,5 kΩ → pobór 1,9 mA, w limicie 3 mA dla MCP23017 i C6. Alternatywa bez zmiany BOM: `I2C_FREQ_KHZ = 100`.
- **Zależy od:** **+3V3** oraz netów `/I2C_SCL`, `/I2C_SDA` (**U1** piny 13/12, **U5/U6**, **J5** 3/4).

### R21 — 10 kΩ

- **Grupa:** I2C / MCP
- **Rola:** Pull-up `/MCP_RST` (RESET obu MCP) do +3V3.
- **Zależy od:** **U5** i **U6** pin 18, **+3V3**.

### R22 — 10 kΩ

- **Grupa:** I2C / MCP
- **Rola:** Pull-up open-drain **INTA** (U5) do +3V3.
- **Zależy od:** **U5** pin 20, **U1** pin 17, **+3V3**.

### C11 — 1 µF

- **Grupa:** MCU — wsparcie
- **Rola:** RC na `/EN` (CHIP_PU) do GND — opóźnienie włączenia. R19 10 kΩ i C11 1 µF (C52923), τ ≈ 10 ms, zgodnie z checklistą Espressif.
- **Zależy od:** netu **EN** (R19, SW17, U1 pin 4) i **GND**.

### C26, C27 — 100 nF

- **Grupa:** I2C / MCP
- **Rola:** Odsprzęganie VDD. C26 przy U5 pin 9, C27 przy U6 pin 9, drugi pin na GND. Obudowa 0402, C1525.
- **Zależy od:** **+3V3** i **GND**.

### C28 — 100 nF

- **Grupa:** USB / zasilanie
- **Rola:** Kondensator na surowym `/VBUS`, między pinem 5 D1 a GND, przed FB1. C1525. [review-4](review-4.md) §12. Na schemacie jeszcze go nie ma.
- **Zależy od:** **J1** (VBUS), **D1** pin 5, **GND**.

---

## Wyświetlacz

### J5 — goldpin męski 2×5, 2,54 mm

- **Grupa:** Wyświetlacz
- **Rola:** Jeden z dwóch sposobów podłączenia wyświetlacza. Listwa **PinHeader_2x05_P2.54mm_Vertical** na **F.Cu**, DNP, lutowana ręcznie. Docelowo XFCN PZ254V-12-10P, **C492422**. Numery pinów jak w dawnej listwie 1×10: 1–4 to GND, +3V3, SCL, SDA (OLED 0,91" SSD1306, kablem — przy 2×5 nie leżą w jednym rzędzie), 5–10 to SPI e-ink. Nie montować razem z J9. Boost SSD1680 poza płytką.
- **Zależy od:** **+3V3** (U4), **GND**, I2C (**R17/R18**, U1), GPIO18–23 (**U1**) dla e-ink.

### J9 — moduł Waveshare 0,96" SPI

- **Grupa:** Wyświetlacz
- **Rola:** Drugi sposób. Footprint `longfred:OLED_Waveshare_0.96in_26x26mm` na **B.Cu**, DNP. Otwory są pod konkretny moduł Waveshare 0,96" 128×64 (SSD1315): 1 RES, 2 DC, 3 CS, 4 CLK, 5 DIN, 6 GND, 7 VCC, na sieciach `EPD_RST`, `EPD_DC`, `EPD_CS`, `EPD_SCK`, `EPD_MOSI`, GND i +3V3. Obrys płytki jest wydłużony do 144 mm, żeby ten moduł się zmieścił. Nie montować razem z J5.
- **Zależy od:** **+3V3**, **GND**, GPIO18–22 (**U1**). BUSY zostaje tylko na J5.

---

## Wejścia użytkownika

Tact i joy: jedna strona net MCP, druga **GND**. Pull-upy wewnętrzne MCP (active-low).

### SW1 … SW9 — F0 … F8

- **Grupa:** Wejścia
- **Rola:** Klawisze funkcyjne F0–F8. **TL3305C** (E-Switch, 4,5×4,5 mm, siłownik C = 7 mm), lico = B.Cu. Footprint `Button_Switch_SMD:SW_SPST_TL3305C`.
- **Zależy od:** **U5** (SW1–7 → GPA0–6, SW8–9 → GPB0–1) i **GND**. Firmware czyta je tylko przez MCP 0x20.

### SW10, SW11 — Shift1, Shift2

- **Grupa:** Wejścia
- **Rola:** Modyfikatory (ten sam **TL3305C** co F-klawisze). Shift1 + Back (8 s) = akord programowania firmware v1.
- **Zależy od:** **U5** GPB2/GPB3 i **GND**.

### SW12 — EStop

- **Grupa:** Wejścia
- **Rola:** Stop awaryjny (net `/SW_ESTOP`). Równolegle na **U5.GPB4** (UI) i **GPIO15** (sprzętowy, niezależny od I²C). [review.md](review.md) §24.
- **Zależy od:** **U5** GPB4, **U1.27**, **R42**, **GND**.

### R42 — 10 kΩ

- **Grupa:** Wejścia
- **Rola:** Pull-up `/SW_ESTOP` do +3V3 po stronie MCU. Po resecie MCP ma `GPPU = 0x00`, więc bez R42 GPIO15 pływa aż do `mcp_init`.
- **Zależy od:** **SW12**, **U1** pin 27, **+3V3**. Nie spalać eFuse `JTAG_SEL_ENABLE`.

### SW13 — Menu, SW14 — Back

- **Grupa:** Wejścia
- **Rola:** Nawigacja UI. Back = Stop w mapie przycisków v1.
- **Zależy od:** **U5** GPB5/GPB6 i **GND**.

### J6 — JOY (5-way 10×10)

- **Grupa:** Wejścia
- **Rola:** Joystick THT: U/D/L/R/OK + GND.
- **Zależy od:** **U6** GPA0–4 i **GND**. PTH przechodzi przez płytkę — nie kłaść SMT na padach od strony elektroniki.
- **⚠ Footprint odbity na wyprodukowanych płytkach (2026-12-05).** Na zmontowanych v1a (JLC 13649432A) styki J6 leżą na padach w lustrzanym odbiciu: kolumny zamienione, pad 1↔6, 2↔5, 3↔4. Sprawdzone sondą w firmware: wspólny (pin 4 karty, Public) jest na padzie 3, czyli na `/mcp-ui/JOY_D` (U6.P11), a F4 na padzie 4 (GND).
  - **Przyczyna:** numeracja padów footprintu `longfred:SW_5way_SH_10x10x9-6P` była lustrem rysunku z karty. Rysunek przepisano z osią Y w górę, a w KiCad Y rośnie w dół. Układ padów jest symetryczny, więc część pasuje mechanicznie. Kontrola orientacji w JLC po kropce pinu 1 łapie tylko obrót, nie lustro.
  - **Skutek:** płytki v1a zostają takie, jakie są. Firmware obchodzi to mapą `LONGFRED_V1A_TCA9555` z `PinFn::Common` i wszystkie kierunki działają. Footprint w bibliotece jest poprawiony 2026-12-05. Instancja J6 na płytce v1a nie jest jeszcze odświeżona z biblioteki: Konnect odmówił. Tabela padów i styków: [nota karty](../../datasheets/C2858290-10x10x9-6P-WX/SHOU-HAN-10x10x9-6P-WX.md).

### SW15 — EC11

- **Grupa:** Wejścia
- **Rola:** Enkoder prędkości + przycisk (wake GPIO0). A/B/C + S1/S2.
- **Zależy od:** **U1** GPIO1/2/0 przez filtr **R33–R35 / C18–C20** i **GND** (C, S2). THT; wcięcie obrysu pod wałek — w GUI. **J7** jest równolegle, po stronie enkodera.
- **Uziemienie korpusu:** ramiona montażowe EC11 przylutować do padów GND. Metalowy korpus bez masy jest anteną wprost przy sekcji RF.

### J7 — odczep enkodera (goldpin 1×5)

- **Grupa:** Wejścia
- **Rola:** Złącze równoległe do SW15, po stronie enkodera rezystorów 100 Ω. Pin 1 = B, pin 2 = A, piny 3 i 4 = GND, pin 5 = przycisk. Nie ma pinu zasilania.
- **Zależy od:** **SW15**, **R33**, **R34**, **R35**, **GND**.
- **Footprint:** `Connector_PinHeader_2.54mm:PinHeader_1x05_P2.54mm_Vertical`. Kolejność nie jest kolejnością modułu KY-040.

### R33, R34, R35 — 100 Ω; C18, C19, C20 — 10 nF

- **Grupa:** Wejścia
- **Rola:** Filtr ESD/EMI na trzech liniach enkodera: R w serii przy SW15, C do GND po stronie MCU. Nety rozbite na `/ENC_*` (enkoder) i `/ENC_*_MCU` (U1).
- **Po co — nie dla debounce'u.** Debounce jest w firmware i jest dobry: dekoder kwadraturowy odrzuca nieprawidłowe przejścia Graya, przycisk ma 50 ms. Problem jest inny: **EC11 ma metalowy wałek, którego użytkownik dotyka**, a linie idą wprost na GPIO0/1/2 z samym wewnętrznym pull-upem ~45 kΩ. USB ma ESD (D1), a najczęściej dotykany element płytki nie miał nic. AoE o prądzie wstrzykniętym poza szyny zasilania: „Destructive” (`knowledge-sources/art-of-electronics/06-fet-switches.md:820`). Filtr tłumi przy okazji EMI od nadajnika na tej samej płytce.
- **Dlaczego 10 nF, a nie 100 nF:** z pull-upem 45 kΩ 10 nF daje τ = 0,45 ms, a 100 nF aż 4,5 ms. Firmware odpytuje A/B **co 1 ms**, więc 100 nF rozmyłoby szybkie kręcenie i gubiłoby detenty.
- **Zależy od:** **SW15**, **U1** piny 6/7/8, **GND**.

### J8 — DIR (goldpin 1×3 pod MTS-103)

- **Grupa:** Wejścia
- **Rola:** Złącze kierunku jazdy, dźwignia ON-OFF-ON: przód / STOP / tył. Pin 2 (COM) na GND. Pin 1 na U6.19 P16 (`/mcp-ui/DIR_FWD`), pin 3 na U6.18 P15 (`/mcp-ui/DIR_REV`). Oba wejścia na wewnętrznym 100 kΩ TCA9555. Środkowa pozycja zostawia oba wysokie, co firmware traktuje jako STOP. Zmiana z MTS-102: [mts_102_mts_103_change.md](mts_102_mts_103_change.md).
- **Zależy od:** **U6** piny 18 i 19 oraz **GND**. Dźwignia MTS-103 jest na płytce złącza (`connector`, H3) i idzie prostym kablem 1:1 na te trzy piny.
- **Montaż:** goldpin na płytce. Otwór tulei (**H5**, NPTH Ø6,5, 1/4″) zostaje pod gwint dźwigni.
- **Źródło dźwigni:** [AVT MTS-103](https://sklep.avt.pl/pl/products/przelacznik-on-off-on-spdt-3p-pojedynczy-mts-103-164856.html). Przy zakupie sprawdzić gwint 1/4″-40; seria ma też wersje z gwintem M6×0,75.
- **Footprint:** `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical`. Symbol na schemacie: `Switch:SW_SPDT_MSM` (center OFF).

### Płytka złącza (`connector`) — H3 MTS-103 i J8

- **Rola:** Nośnik dźwigni. H3 (`Switch:SW_SPDT_MSM`, Value **MTS-103**, footprint `connector:SW_MTS-102_Solder`) łączy pady 1/2/3 z J8 pinami 1/2/3: `DIR_FWD`, `DIR_COM`, `DIR_REV`.
- **Footprint bez zmian:** MTS-103 ma ten sam korpus, trzy blaszki w rastrze 4,7 mm i tuleję 1/4″ co MTS-102.
- **Zależy od:** J8 płytki głównej, kabel prosty 1:1.

---

## MCU — EN, BOOT, UART

### R19 — 10 kΩ

- **Grupa:** MCU — wsparcie
- **Rola:** Pull-up CHIP_PU (`/EN`) do +3V3.
- **Zależy od:** **U1** pin 4, **+3V3**, **SW17**, **C11**.

### SW17 — EN

- **Grupa:** MCU — wsparcie
- **Rola:** Przycisk resetu: zwiera `/EN` do GND. Ten sam **TL3305C**, ale na **F.Cu** (elektronika), nie na licu.
- **Zależy od:** **R19**, **U1.CHIP_PU**, **GND**.

### R20 — 10 kΩ

- **Grupa:** MCU — wsparcie
- **Rola:** Pull-up GPIO9 `/BOOT` do +3V3 (strapping).
- **Zależy od:** **U1** pin 15, **+3V3**, **TP3**.

### TP1, TP2, TP3, TP4 — U0TXD, U0RXD, BOOT, nQON

- **Grupa:** Debug
- **Rola:** Pola testowe UART0 (GPIO16/17), BOOT (GPIO9) i nQON (U3.12). Programowanie produkcyjne idzie USB; pady do recovery / logów / wyjścia z ship mode po BATFET OCP ([review.md](review.md) §31).
- **Zależy od:** **U1** piny 29, 30, 15; **U3** pin 12.

### TP5, TP6 — I2C SDA, I2C SCL

- **Grupa:** Debug
- **Rola:** Pady pomiarowe magistrali. TP5 na `/I2C_SDA`, TP6 na `/I2C_SCL`.
- **Zależy od:** **U1** piny 12 i 13, **R18**, **R17**.
- **Footprint:** `TestPoint:TestPoint_Pad_D1.5mm`, jak TP1–TP4.

---

## Mechanika

### H1, H4 — otwory M3 (NPTH 3,2 mm)

- **Grupa:** Mechanika
- **Rola:** Mocowanie do obudowy. H1 = **(14; 3)** lewy górny, H4 = **(110,7; 30,5)** prawy dolny. H2 i H3 usunięte. Ø3,2 mm ze środkiem 3 mm od krawędzi zostawia 1,4 mm laminatu — łeb M3 wystaje poza obrys; sprawdzić z obudową ([review.md](review.md) §32).
- **Zależy od:** obrysu 119×35 mm. Nie niosą netu.

### H5 — tuleja MTS-103 (NPTH Ø6,5 mm)

- **Grupa:** Mechanika
- **Rola:** Otwór pod gwint 1/4″ dźwigni MTS-103. Board-only. Przewody dźwigni idą na **J8**.
- **Zależy od:** **J8**.

Fiducjały SMT **FP1–FP3** (plan 004) — na razie nieposadzone; potrzebne do PCBA JLCPCB.

---

## Off-board (nie na PCB, ale od tego zależy działanie)

| Element | Po co | Zależy od złącza |
|---------|--------|------------------|
| Ogniwo LiPo 3,7 V | Praca bez USB | **J2** |
| Kołyska ON-OFF | Odcięcie **systemu** od SYS (nie plusa ogniwa) | **J3** |
| Antena Airgain N2420, 2,4 GHz, U.FL | Wi-Fi / BLE | **J4** |
| OLED 0,91" SSD1306 | UI firmware v1 | **J5** piny 1–4 |
| E-ink GDEM0097T61 + boost | Późniejszy panel SPI | **J5** piny 1–2 i 5–10 |
| Gałka EC11 | Enkoder | **SW15** |
| MTS-103 (ON-OFF-ON) | Kierunek jazdy i STOP, poza płytką | **J8** (pin 2 COM = GND, pin 1 = przód na P16, pin 3 = tył na P15) |
| Enkoder zewnętrzny | Odczep A/B/przycisk/GND, bez zasilania | **J7** |
