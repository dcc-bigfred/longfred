# 002 — Zmiany schematu: LPC55S69 i port rozszerzeń pod dongle AIC8800, RTL8811AU i RTL8852BU

Data: 2026-11-19, poprawki po review 2026-11-20, usunięcie AAA i hardening EMC/ESD 2026-11-20, review przed rysowaniem i wybór części LCSC 2026-11-21, zmiana MCU na LPC55S69 2026-11-21, mapa pinów pod rozmieszczenie, C56 i usunięcie J9 2026-11-22 (po [003](003-schematics.md)), decyzje po [004-pre-review-1](004-pre-review-1.md) 2026-11-22 (J2 na JST PH, ochrona polaryzacji ogniwa, USB0 FS na porcie ładowania, D5 Schottky, 100 µF na porcie, polityka portu). Przejście na 6 warstw 2026-12-03 (§5.5, §6.1, [007](007-six-layers.md)). Port rozszerzeń także pod RTL8811AU i RTL8852BU 2026-12-03 (§4.1: R65, L6, C70, C78; [008](008-usb-a-power-rtl-dongles.md) §6.1). Poprawka footprintu joysticka J6 2026-12-05 (§6.4). Realizacja decyzji z [001-usb-version.md](001-usb-version.md). Dotyczy schematu `boards/longfred-v1b/` (arkusze `longfred-v1b.kicad_sch`, `rf.kicad_sch`, `oled.kicad_sch`, `mcp-buttons.kicad_sch`, `mcp-ui.kicad_sch` oraz nowy `usb-a.kicad_sch`). Layout jest osobnym etapem.

Dongle, które gniazdo ma obsłużyć (od 2026-12-03, [008](008-usb-a-power-rtl-dongles.md)):
- **AIC8800DW** (Archer TX1U Nano) oraz AIC8800DC / DW / D80;
- **RTL8811AU** (Archer T2U Nano);
- **RTL8852BU / RTL8832BU** (Archer TX20U Nano) — nadawanie tylko 1SS (008 §4.3).

USB 2.0 High-Speed, urządzenie, VBUS 5 V. Do 2026-12-03 celem był tylko AIC8800. RTL8851BU i MT7921AU nie są celem tego gniazda.

**Nazewnictwo (decyzja 2026-11-21).** Pilot ma dwa porty i w tekstach dla ludzi (dokumentacja, instrukcja, sitodruk, obudowa) nazywamy je funkcją, nie typem złącza:

| Nazwa | Złącze | Rola |
|---|---|---|
| **port ładowania** | J1, USB-C | zasilanie i ładowanie ogniwa; dane USB0 Full-Speed tylko do aktualizacji firmware (§3.6) |
| **port rozszerzeń** | gniazdo USB-A (C2761501) | host USB High-Speed; dziś dongle Wi-Fi |

Identyfikatory techniczne zostają bez zmian: arkusz `usb-a.kicad_sch`, sieci `/USB_A_*`, `USB_A_EN`, `USB_A_OC`, oznaczenie J1 (port ładowania) i J11 (port rozszerzeń). Typ złącza podajemy w nawiasie tam, gdzie ma znaczenie mechaniczne albo elektryczne.

## 1. Co zostaje

Ładowarka U3 SGM41511, NTC (RT1, RT2, JP5, RT3), goldpin ogniwa J12, kołyska J3, LDO 3,3 V (U4 NCV8177), ekspandery TCA9555, I²C z R17/R18, enkoder z szeregowymi rezystorami i kondensatorami, EStop z R42, złącza wyświetlacza, port ładowania (USB-C) jako zasilanie (VBUS, CC, Rd 5,1 kΩ, pomiar CC). **Zmienia się złącze ogniwa J2 (§1.2) i dochodzi ochrona polaryzacji (§1.3).** Sieci `/I2C_SCL`, `/I2C_SDA`, `/EPD_*`, `/ENC_*`, `/SW_ESTOP`, `/CHG_INT`, `/MCP_INTA`, `/VBAT_ADC`, `/CC1_ADC`, `/CC2_ADC`, `/NTC_INT`, `/BAT_NTC` zostają. Zmienia się tylko to, do którego pinu MCU dochodzą.

Ładowanie się nie zmienia i nie musi. Prąd dongla przy wpiętym porcie ładowania idzie z buck-a SGM41511 do `/SYS`, nie przez ogniwo; J2 niesie tylko prąd ładowania. Ładowarka ≥ 1,5 A: 0,5C = 600 mA, ~1,8 h, z zapasem na pilota z Wi-Fi. Port 500 mA (albo kabel A→C) przy włączonym Wi-Fi: do ogniwa idzie ~300–350 mA zamiast ~470 mA. To nie jest błąd, tylko budżet portu.

**Szyna 3,3 V zostaje na LDO, nie na buck-boost.** Na Li-Po buck-boost dałby ~+0,5 h (zejście z progiem z 3,35 V do ~3,1–3,2 V), a dołożyłby trzecią przetwornicę i tętnienie na szynie, która zasila PHY USB HS, ADC i HSE. LDO jest tu jednocześnie filtrem: tętnienie z `/SYS` (buck U3 przy ładowaniu, pobór boosta) dochodzi do +3V3 stłumione. Rozważone i odrzucone 2026-11-20.

### 1.1 Termistor: JP5 i RT3 zostają

JP5, RT3, RT2 i J12 **nie są częścią ścieżki AAA** (poprzednia wersja tego dokumentu wrzucała je do jednej tabeli — błąd). RT1/RT2 to dzielnik TS ładowarki (`v1a/charging.md` D4). JP5 wybiera termistor: RT3 na płytce dla pakietu 2-przewodowego albo NTC pakietu / zewnętrzny na J12 (`v1a/power-options.md`, P1–P2). Zostają bez zmian. **NTC w pakiecie nie jest wymagany** (decyzja 2026-11-22): pakiet 2-przewodowy działa z JP5 na INT (RT3).

### 1.2 Złącze ogniwa J2 — JST PH 3-pin (decyzja 2026-11-22)

Powód: TPS2553 w przeciążeniu trzyma stały prąd i sam nie rozłącza (§4.1). Odbiornik na progu klucza daje z ogniwa ~1,26 A ciągle (od 2026-12-03, przy R65 33 kΩ: ~1,64–1,75 A, §4.1), a PicoBlade 53261-0371 ma 1,0 A ([004](004-pre-review-1.md) §2.1).

| | v1a | v1b |
|---|---|---|
| J2 | Molex PicoBlade 53261-0371 (C293630), 1 A, raster 1,25 mm | **JST S3B-PH-SM4-TB(LF)(SN), LCSC [C265101](https://www.lcsc.com/product-detail/C265101.html)**, 2 A, raster 2 mm, SMD kątowe z pinami pomocniczymi, 9,9 × 8,6 × 5,5 mm, 19 763 szt. (2026-11-22) |
| Wtyk pakietu | Molex 51021-0300 (Akyga) | JST PHR-3 |
| J12 | goldpin 1×3 2,54 mm, DNP | **zostaje**: alternatywne wpięcie pakietu bez gniazda, jak w v1a |

Piny J2 i J12 (te same sieci): **1 = `/BAT_CELL` (plus), 2 = `/BAT_N` (minus ogniwa, przed ochroną §1.3 — nie GND płytki), 3 = `/BAT_NTC`**. Pin 3 może zostać pusty (pakiet bez NTC, JP5 na INT).

- Pakiety PH z rynku mają różną kolejność przewodów u różnych dostawców, a goldpin J12 nie ma klucza. To jest powód ochrony z §1.3, nie tylko jej uzupełnienie.
- Kit zawiera pakiet z wtykiem PH o sprawdzonej kolejności pinów (sprawdzana na każdej partii). Dostawca pakietu: do wyboru.
- Footprint KiCad: `Connector_JST:JST_PH_S3B-PH-SM4-TB_1x03-1MP_P2.00mm_Horizontal`. Większy niż PicoBlade — położenie przy J1 do sprawdzenia w 003 §2.1.
- Sitodruk przy J2 i J12: `+`, `−`, `T` jak w v1a.

### 1.3 Ochrona przed odwrotnie wpiętym ogniwem (decyzja 2026-11-22)

**Wymagania:** przy dobrej polaryzacji przewodzi w obie strony (ładowanie do ~0,6 A, rozładowanie do ~1,3 A; od 2026-12-03 do ~1,75 A przy R65 33 kΩ — Q6 ~0,2 W, 008 §2.6); przy odwrotnej blokuje w obie strony, **także gdy port ładowania jest wpięty i U3 podaje napięcie na BAT**; nie blokuje ładowania wstępnego głęboko rozładowanego pakietu ani pakietu z otwartym PCM; pobór w spoczynku < 1 µA; obejmuje J2 i J12; żaden pin U3 nie widzi napięcia poza −0,3…6 V (karta SGM41511, wartości graniczne BAT, TS).

Dlaczego nie jeden tranzystor [ANALIZA, 004 §2.2]: PMOS w plusie z bramką na GND otwiera się, gdy U3 podaje napięcie na źródło — ładowarka ładuje wtedy odwrotne ogniwo. NMOS w minusie z bramką na plusie przewodzi przez diodę podłożową, gdy plus ogniwa trafi na jego źródło.

**Układ: dwa NMOS ze wspólnym drenem w minusie ogniwa (jak w PCM) i detektor odwrotnej polaryzacji.**

```
/BAT_CELL  (J2.1, J12.1, U3.BAT, R7)  ── R68 1 MΩ ── /BATP_G
/BATP_G    Q6A.G, Q6B.G, Q7.D
/BAT_N     (J2.2, J12.2)  Q6A.S, R69 100 kΩ ── Q7.G
Q6A.D ═ Q6B.D   wspólny dren (wewnątrz FS8205A)
GND płytki      Q6B.S, Q7.S

ogniwo (−) ── /BAT_N ── Q6A ═ Q6B ── GND płytki        ogniwo (+) ── /BAT_CELL ── U3.BAT
```

| Ref | Element | Rola |
|---|---|---|
| Q6 | **FS8205A** (FUXINSEMI, SOT-23-6, LCSC [C908265](https://www.lcsc.com/product-detail/C908265.html), 31 031 szt.; alternatywa TECH PUBLIC C2830320) — dwa NMOS 20 V, **wspólny dren** (potwierdzone w obu kartach), V_GS(th) ≤ 1,2 V, R_DS(on) ≤ 25 mΩ przy 4,5 V / ≤ 32 mΩ przy 2,5 V, V_GS ±12 V (TECH PUBLIC ±10 V). Karta i nota: `context/datasheets/C908265-FS8205A/` | Q6A: źródło S1 (pin 1) na `/BAT_N`, Q6B: źródło S2 (pin 3) na GND płytki, dreny wspólne (piny 2 i 5), bramki G1 (6) i G2 (4) na `/BATP_G`. Diody podłożowe przeciwsobnie — każdy kierunek blokuje jedna z nich |
| R68 | 1 MΩ 0402 (C26083), `/BAT_CELL` → bramki Q6 | Przy dobrej polaryzacji V_GS = napięcie ogniwa (≥ 3 V) — oba otwarte. Prądu stałego nie bierze (bramki są pojemnościowe) |
| Q7 | **2N7002** (Basic, C8545, V_GS(th) ≤ 2,5 V), źródło GND, dren na bramkach Q6 | Detektor: gdy `/BAT_N` jest powyżej GND (plus ogniwa na pinie 2), zwiera bramki Q6 do GND — oba zamknięte. Potrzebny tylko przy wpiętej ładowarce; wtedy V_GS(Q7) ≈ BAT + V_ogniwa ≥ ~6 V. Bez ładowarki Q6 i tak zostaje zamknięty (bramki na `/BAT_CELL` = minus ogniwa) |
| R69 | 100 kΩ 0402 (C25741), `/BAT_N` → bramka Q7 | Ogranicza prąd ESD do bramki. Bramka MOSFET nie bierze prądu, więc przy odwróconym ogniwie nic nie krąży przez masę płytki (z BJT krążyłby prąd bazy przez diodę ESD U3.BAT) |

Stany [ANALIZA]:

| Stan | Q7 | Q6 | Wynik |
|---|---|---|---|
| Dobra polaryzacja, praca z ogniwa | `/BAT_N` ≈ GND ± I·R (±70 mV) → zamknięty | otwarte | przewodzi w obie strony |
| Dobra polaryzacja, pakiet rozładowany albo PCM otwarty, ładowarka wpięta | zamknięty | bramki dostają napięcie BAT z U3 przez R68 → otwarte | ładowanie wstępne działa |
| Odwrotnie, bez ładowarki | `/BAT_N` = plus ogniwa → otwarty | zamknięte | płytka nie widzi napięcia ujemnego |
| Odwrotnie, ładowarka wpięta | `/BAT_N` ≈ BAT + V_ogniwa (do ~8,4 V) → otwarty | V_GS(Q6B) ≈ 0 → zamknięty; Q6A ma V_GS ujemne | blokada; Q6B widzi V_DS do ~8 V (dopuszczalne 20 V), Q7 widzi V_GS do ~8,4 V (2N7002: ±20 V) |

- Spadek (karta, V_GS 3,0–4,2 V): para w szeregu ~40–46 mΩ typ., ≤ ~64 mΩ maks. → ~17 mV typ. / ≤ 26 mV przy 0,4 A, ~55 mV typ. / ≤ 83 mV przy 1,3 A; ~0,11 W na obudowę. Wymaganie ≤ 50 mV przy prądzie typowym, ≤ 100 mV w szczycie — spełnione.
- **Karta sprawdzona 2026-11-22** (FUXINSEMI Ver2.1 i TECH PUBLIC, PDF w `context/datasheets/C908265-FS8205A/`): wspólny dren, pinout 1 S1 · 2 D · 3 S2 · 4 G2 · 5 D · 6 G1. Atrybut LCSC „Common source” dla C2830320 jest błędny. V_GS Q6A w blokadzie do ~−8,4 V mieści się w ±12 V; alternatywa TECH PUBLIC ma ±10 V — mniejszy zapas, dopuszczalna.
- **TS przy pomyłce na goldpinie**: odwrócony J12 kładzie plus ogniwa na `/BAT_NTC`, przesunięty o pin może dać napięcie ujemne na `/BAT_NTC`. Dołożyć **Schottky BAT54WS (C124205) z `/TS` do GND** (katoda na `/TS`) i sprawdzić w karcie SGM41511 prąd, który przejmie przy wtyku przesuniętym o pin. Odwrotnie wpięty pakiet z zamienionymi tylko pinami 1/2 daje na TS co najwyżej napięcie BAT (≤ 4,2 V) — w zakresie.
- `/BAT_N` to osobna sieć: J2.2, J12.2, źródło Q6A, R69. Termistor zewnętrzny na J12 (między J12.3 a J12.2) mierzy względem `/BAT_N` — błąd to I·R, pojedyncze mV.
- Pomiar `/VBAT_ADC` (R7 na `/BAT_CELL`) widzi napięcie ogniwa minus spadek na Q6 — firmware nie koryguje (≤ 75 mV w szczycie, mierzy się pod obciążeniem i tak).
- Bring-up: wpiąć pakiet odwrotnie (przez zasilacz laboratoryjny z ograniczeniem 100 mA zamiast ogniwa), z ładowarką i bez, zmierzyć `/BAT_N`, BAT, TS.

## 2. Co schodzi ze schematu

### 2.1 ESP32-C6 i radio

| Element | Dlaczego |
|---|---|
| U1 ESP32-C6, cały arkusz `rf.kicad_sch` (u.FL, dopasowanie, `/RF_ANT`) | Na płytce nie ma radia. |
| C12 przy `VDD_SPI` ESP | Pin `VDD_SPI` schodzi razem z ESP. C9 przy VCC flasha zostaje. **Sam C12 nie ginie** — 1 µF 25 V X5R (CL05A105KA5NQNC) przechodzi do układu narastania +3V3 (§3.1). |
| Y1 40 MHz, L2 24 nH, sieci `/XTAL_P`, `/XTAL_N`, `/XTAL_P_MCU` | To kwarc ESP. U1 dostaje kwarc 16 MHz (§3.2). **C7 i C8 zostają jako footprinty DNP** — LPC55 ma wewnętrzną baterię kondensatorów obciążenia. |
| R3 i R4, 22 Ω, między ESD a D+/D− MCU | **Zostają jako 0 Ω** (C17168) na D+/D− USB0 portu ładowania (§3.6) — pozycja na 22–33 Ω, jeśli UM11126 albo pomiar tego wymaga. USB1 High-Speed ma terminację w PHY — bez rezystorów szeregowych. 22 Ω (C25092) przechodzi na R27 i SPI ekranu (§3.4, §5.4). |
| Podciąganie GPIO8 do +3V3 (R32) | Tryb bootowania ESP, schodzi. **R20 (pull-up `/BOOT`) zostaje** jako pull-up 10 kΩ pinu ISP PIO0_5 (§3.1). |
| Opisy „U1.n GPIO…” na arkuszach OLED i ekspanderów | Po podmianie pinów te numery kłamią. |

Uwaga na oznaczenia: **ten dokument trzyma `U1` dla MCU** (tak jak dziś ESP). Na schemacie `U5` to TCA9555 na `mcp-buttons.kicad_sch`, a `U6` to TCA9555 na `mcp-ui.kicad_sch`.

Port ładowania (J1, USB-C) zostaje. **Jego D+ i D− idą do USB0 Full-Speed MCU** (decyzja 2026-11-22, §3.6) — tylko do aktualizacji firmware. D1 USBLC6-2SC6 zostaje na D+/D− jak w v1a; CC1/CC2 dostają osobne diody ESD (§5.1). SBU zostają niepodłączone. VBUS, CC i masa bez zmian.

### 2.2 Ścieżka AAA — usunięta

Decyzja 2026-11-20. **Powód: szum i EMC.** Żeby 3×NiMH zasiliły dongle i dały sensowny czas pracy, trzeba by zasilić boost z `/AAA_IN` i zamienić LDO 3,3 V na buck-boost (trzecia przetwornica, tętnienie na VDDUSB/VDDA). Nawet wtedy z OLED-em wychodzi ~6–7 h, poniżej 8 h. Bez tych zmian wariant AAA nie zasila dongla, czyli nie ma Wi-Fi. Dodatkowo JP6 wstawiał zworkę lutowniczą w ścieżkę zasilania systemu, a jej pomyłkowe zmostkowanie ładowało paluszki bez kontroli (`v1a/power-options.md`, „Skutki pomyłek”). Usunięcie upraszcza ścieżkę mocy i zwalnia miejsce pod LQFP-100 i port rozszerzeń.

| Element | Rola w v1a | Po usunięciu |
|---|---|---|
| J13 (DNP) | wejście koszyczka | schodzi |
| Q1 AO3401A, R52 | zabezpieczenie odwrotnej polaryzacji | schodzi |
| U7 TLV75801PDBVR, C37, C38 | limiter 3,86 V | schodzi |
| R53, R54, R55 | dzielnik FB U7 | schodzi (wartości 442 k / 160 k / 100 k zostają w BOM na innych pozycjach) |
| U8 XC61CC3002MR-G | odcięcie przy 3,0 V | schodzi |
| JP6 | wybór źródła przed kołyską | schodzi. **J3.1 wprost na `/SYS`**, sieć `/SW_IN` znika |
| JP7 | wybór źródła pomiaru | schodzi. **R7.2 wprost na `/BAT_CELL`**, sieć `/VBAT_SENSE` znika |
| Sieci `/AAA_RAW`, `/AAA_IN`, `/AAA_LIM`, `/AAA_FB`, `/AAA_EN` | — | znikają |

Bilans: 11 elementów montowanych i 2 zworki mniej. Pobór przy otwartej kołysce spada o ~35–40 µA, które dziś bierze U7 z dzielnikami (o ile koszyczek był włożony).

Poza schematem do zaktualizowania:

- `docs/src/user-guide/bateria.md` — usunąć opis koszyczka AAA, przestawiania JP6/JP7 i ostrzeżenia o zmostkowaniu.
- `v1a/power-options.md` — dopisać na górze, że sekcje AAA i JP6/JP7 nie dotyczą v1b. Sekcja JP5/RT3 nadal obowiązuje.
- Firmware — profil baterii AAA (uśpienie przy ~3,3 V) przestaje istnieć.
- Sitodruk — znikają napisy `LiPo/AAA` i „CUT 1-2 FIRST” przy JP6/JP7. Napisy `INT/EXT` przy JP5 zostają.

## 3. U1 — NXP LPC55S69JBD100K

**Decyzja 2026-11-21.** Kryteria wyboru MCU: PHY USB High-Speed host w czipie, brak radia (RED), ≥ 50 szt. na LCSC, ≤ 8 USD, czas pracy ≥ 8 h. Wbudowana przetwornica rdzenia jest **dopuszczona** pod warunkiem layoutu z §5.4–§5.5 (ekranowany dławik, mała pętla, z dala od USB i kwarcu). STM32U5A5VJT6 odpadł na stanie (15 szt.) i cenie (19,07 USD); i.MX RT1052 na baterii (AN12094: ~30–36 mA z aktywnym PLL USB + PHY z VBUS do 25 mA); HPM53xx jest rezerwą (brak hosta USB w `hpm-hal`).

LPC55S69JBD100K, LCSC [C5194741](https://www.lcsc.com/product-detail/C5194741.html), 3,84 USD, 1010 szt. (2026-11-21). Dwa rdzenie Cortex-M33 150 MHz (używamy CPU0), 320 KB SRAM, 640 KB flash, **USB1: host/urządzenie High-Speed z PHY w czipie, rejestry kontrolera zgodne z EHCI, transfery przez PTD** (karta §7.26.2.2, errata USB.7), USB0 Full-Speed, CASPER (krzywe eliptyczne/RSA), AES, SHA, PUF. Obudowa **HLQFP100 14 × 14 mm, raster 0,5 mm, pad termiczny 3,21–3,61 mm** (SOT1570-3).

Dokumenty w repo, `context/datasheets/C5194741-LPC55S69JBD100K/`: karta **LPC55S6x Rev 2.5** (29.08.2024), **AN13033 Rev 2.2** (wytyczne sprzętowe LPC55xx), **AN12325 Rev 2.0** (przetwornica DC-DC). W repo jest też **errata LPC55S6x_ES Rev 2.8** (19.12.2023). Instrukcja UM11126 wymaga zalogowania na koncie NXP (`https://www.nxp.com/doc/UM11126`) — do pobrania ręcznie. Numery stron i tabel niżej dotyczą karty Rev 2.5, chyba że napisano inaczej.

**Firmware.** `embassy-nxp` (repozytorium Embassy, zmiany z listopada 2026) obsługuje LPC55S69 CPU0: ADC, DMA, GPIO, I²C, SPI, USART, PINT, SCT, PWM, CASPER, Hashcrypt, time driver. Hosta USB nie ma — do napisania. Karta (§7.26.2.2) mówi, że **rejestry** kontrolera USB1 są zgodne z EHCI, ale errata (USB.7) pokazuje, że transfery opisuje **własny deskryptor NXP — PTD (Proprietary Transfer Descriptor)**, a nie kolejki qH/qTD z EHCI. `imxrt-usbh` (ChipIdea, pełne EHCI) nie przeniesie się więc wprost; użyteczna jest jego warstwa nad `cotton-usb-host`, a sterownik niskiego poziomu trzeba napisać z UM11126 i SDK NXP (C). USB HS wymaga taktowania rdzenia **≥ 90 MHz** (tab. 14, wiersz fclk).

**Errata LPC55S6x Rev 2.8 — punkty, które dotyczą LongFred:**

| Punkt | Rewizja krzemu | Treść | Skutek dla nas |
|---|---|---|---|
| VBAT_DCDC.1 (§3.26) | 0A, 1B | narastanie zasilania ≥ 0,5 ms (0…105 °C), ≥ 2,6 ms (−40 °C); obejścia w krzemie brak | układ narastania Q5 (§3.1) jest obowiązkowy |
| USB.7 (§3.24) | 0A, 1B | host HS: tylko jedna transakcja na mikroramkę (MULT = 01b) | ogranicza przepustowość; małe pakiety sterowania i tak czekają na mikroramkę 125 µs — bez wpływu na opóźnienie |
| USB.1 (§3.9) | 0A, 1B | host HS nie działa z urządzeniem Low-Speed | dongle AIC8800, RTL8811AU i RTL8852BU są High-Speed — bez wpływu; urządzenia LS na porcie rozszerzeń tylko przez hub |
| PLL.1 (§3.29) | 0A, 1B | bit LOCK PLL niewiarygodny | firmware: odczekać (500 µs + 400/Fref) po starcie PLL (przy 16 MHz ~525 µs), jak SDK 2.14 |
| VDD.1, USB.2, GPIO.1 (§3.8, §3.10, §3.16) | tylko 0A | min. VDD 1,85 V; PHY nie usypia się w suspend; szpilka 200 µs na PIO0_28, PIO1_1, PIO1_18, PIO1_30 przy starcie | naprawione w 1B. **Kupować rewizję 1B** (150 MHz; 0A ma tylko 100 MHz) — sprawdzić oznaczenie dostarczonych sztuk |
| USB.4–USB.6 | 0A, 1B | tryb urządzenia HS | USB1 nie pracuje jako urządzenie |

### 3.1 Zasilanie, przetwornica rdzenia, reset, ISP

Rdzeń zasila **wbudowana przetwornica DC-DC** (karta §2 „Features and benefits”: „Operating from internal DC-DC converter”). Nie da się jej obejść — karta i AN12325 nie przewidują zewnętrznego zasilania VDD_PMU.

| Pin (HLQFP100) | Sieć | Elementy |
|---|---|---|
| VDD: 15, 25, 44, 63, 69, 75, 84, 95, 100 | +3V3 | 100 nF przy każdym pinie (9 szt.), **C65 10 µF przy MCU** (AN13033 tab. 6: 10 µF na domenę). C5 10 µF zostaje na początku szyny, za Q5 |
| VBAT_DCDC 49, 50; VBAT_PMU 51 | +3V3 | **22 µF + 100 nF + 47 pF C0G** przy pinach (AN12325 rys. 1, tab. 2: C2/C3/C4) |
| LX 48 | węzeł przetwornicy | **dławik L5 4,7 µH** (AN12325 tab. 3: 3,7–5,6 µH, I_sat ≥ 350 mA, zalecane ≥ 500 mA) do węzła VDD_PMU/FB |
| VDD_PMU 39 + FB 45 | `/VDD_PMU` (~1,0–1,2 V, wyjście przetwornicy) | zwarte na płytce (tab. 3); **22 µF** (C1 w AN12325; 10–47 µF, powyżej 22 µF rośnie szum prądowy) |
| VSS_DCDC 46, 47 | GND | wspólna płaszczyzna z masami C1–C4, **bez przelotek między nimi** (AN12325 §3.4) |
| VDDA 16 | **`/VDDA`** = +3V3 przez FB3 | C50 10 µF + **C17 100 nF** za ferrytem (AN13033 §3.2, tab. 6). **C17 przepiąć z +3V3 na `/VDDA`** — w v1a odsprzęgał VDDA ESP32 wprost na +3V3 |
| VREFP 17 | `/VDDA` | C51 100 nF przy pinie |
| VREFN 18, VSSA 19 | GND | wprost przy pinach (AN13033 tab. 6: „shortened to GND at package level”) |
| VREFN 18, VSSA 19 | GND | |
| USB1_3V3 38 | +3V3 przez FB4 (0 Ω) | 10 µF + 100 nF (AN13033 tab. 6). Zakres 3,0–3,6 V (tab. 14) |
| USB1_VSS 33, 37 | GND | |
| USB0_3V3 96 | +3V3 | 100 nF (USB0 używany do aktualizacji, §3.6) |
| USB0_DP 97, USB0_DM 98 | J1 D+/D− przez R3/R4 0 Ω | §3.6 |
| USB0_VSS 99 | GND | |
| XTAL32K_P 52 | GND | RTC 32 kHz nieużywany (tab. 4: „Connect to ground”) |
| XTAL32K_N 53 | NC | |
| Pad termiczny | GND | przylutowany, przelotki do In1 |
| RESETN 32 | dotychczasowe `/EN` | R19 10 kΩ do +3V3, **C11 100 nF** przy pinie, **SW17 przez 1 kΩ** (§5.2). Pad NRST TC2030 bezpośrednio na pin |

**Narastanie zasilania — wymóg z erraty.** AN13033 §10, tab. 13: czas narastania VBAT_DCDC **≥ 0,5 ms (0…105 °C), ≥ 2,6 ms (−40 °C)**; szybciej układ „may not always start and may damage the device”. U4 NCV8177 nie ma regulowanego soft-startu. Rozwiązanie wg AN13033 §10.2, rys. 17–18:

```
U4 OUT ── /3V3_LDO ──┬──► Q5 AO3401A (S→D) ──► +3V3 (cała szyna: MCU, ekspandery, OLED, flash) ── C5 10 µF
                     │         G ── C12 1 µF do S,  R61 47 kΩ do GND,  D5 BAT54WS do szybkiego rozładowania C12
                     └── C56 4,7 µF do GND (przy U4.1 — stabilność LDO)
```

- **C56 4,7 µF 0603 10 V X5R (CL10A475KP8NNNC, C1705) na `/3V3_LDO`, ≤ 2 mm od U4.1.** Bez niego wyjście NCV8177 widziałoby tylko bramkę PMOS i ścieżkę — C5 stoi za Q5. Nota NCV8177: stabilność wymaga ≥ 0,8 µF efektywnie na OUT, ESR < 0,5 Ω; 4,7 µF 0603 przy 3,3 V daje ~2,5 µF.
- PMOS na **całej** szynie +3V3, nie tylko na MCU: wszystkie odbiorniki rosną razem, więc żaden pull-up I²C ani linia SPI nie zasila MCU od strony pinów, zanim wstanie VDD.
- AN13033 podaje typowo C1 = 1 µF, R1 = 50 kΩ i „SI2323 or similar” (nazwy z noty — na naszym schemacie C1 to kondensator VBUS przy J1). U nas: **Q5 = AO3401A** (C15127, Basic — ta sama część co usunięty Q1 z AAA), **C12 = 1 µF** (CL05A105KA5NQNC), **R61 = 47 kΩ** (C25792, jest w BOM). Wartość ma być „adjusted on different boards” — **zmierzyć narastanie oscyloskopem przy bring-upie** i dobrać R61.
- **Cel: narastanie 2–5 ms.** Spełnia też wymaganie dla −40 °C (2,6 ms) i ogranicza prąd ładowania pojemności za Q5 (~60–70 µF nominalnie): przy 0,5 ms byłoby ~0,4 A, blisko minimalnego limitu prądu NCV8177 (510 mA); przy 2 ms ~0,1 A.
- Dioda **D5** wg rys. 18 AN13033 — rozładowuje C12 po wyłączeniu kołyski, żeby szybkie ponowne włączenie też miało powolne narastanie. **Biegunowość skopiować z rys. 18**, nie z tego opisu. **D5 = Schottky BAT54WS-7-F (C124205)** zamiast 1N4148WS (decyzja 2026-11-22, [004](004-pre-review-1.md) §5.1): po wyłączeniu na C12 zostaje Vf diody, a 0,5–0,7 V z 1N4148WS to próg AO3401A (od 0,5 V) — szybkie ponowne włączenie dawałoby narastanie poniżej 0,5 ms. Schottky zostawia ~0,2–0,3 V.
- Opóźnienie włączenia ~15 ms (τ = R61·C12 = 47 ms, próg ~0,9 V), potem narastanie kilka ms — zależy od rozrzutu Vth. Bring-up: pojedyncze włączenie, szybkie wył./wł. kołyską i odbicie styków.
- TC2030 pad 1 (VCC) jest za Q5: sonda ma tylko mierzyć VTref, **nie zasilać celu** (inaczej omija układ narastania).
- Spadek na Q5 przy ~100 mA i Rds(on) ≤ 85 mΩ (V_GS = 2,5 V): < 10 mV.

**ISP (bootloader w ROM).** AN13033 §5.1, tab. 8–9: stan **PIO0_5 (pin 88)** przy resecie wybiera start. Wysoki → program z flash; **niski → ISP** przez UART0 (FC0: TXD PIO0_30, RXD PIO0_29), I²C1, SPI3, HS_SPI, USB0 albo USB1. PIO0_5 ma domyślnie wewnętrzny pull-up.

- **10 kΩ z PIO0_5 do +3V3** (zewnętrzny, dla odporności) i **TP3 na PIO0_5**. Wejście w ISP: **TP3 zwarte do GND** przy resecie (odwrotnie niż BOOT0 w STM32).
- **TP1 = PIO0_30 (FC0_TXD), TP2 = PIO0_29 (FC0_RXD)** — UART serwisowy i port ISP to ten sam port, potwierdzony w AN13033 tab. 9 (już nie zgadywany jak przy STM32).
- ISP przez USB1 wymaga kwarcu 16 MHz (karta tab. 3, opis XTAL32M) — mamy go (§3.2), ale USB1 jest portem rozszerzeń. Kabel A–A łączy dwa źródła VBUS — **tylko laboratoryjnie, z przerwanym VBUS**, nie w instrukcji.
- **Droga dla użytkownika: ISP przez USB0 na porcie ładowania** (AN13033 tab. 9: USB0_DP/DM, USB0_VBUS na PIO0_22), §3.6. UART (TP1–TP3) zostaje jako droga serwisowa.

### 3.1.1 Kondensatory i elementy zasilania — bilans

| Miejsce | Dziś (ESP) | Do zrobienia |
|---|---|---|
| VDD × 9 | C6, C10 (100 nF) | dodać siedem 100 nF |
| Szyna +3V3 | C5 10 µF | zostaje, za Q5 (początek szyny) |
| Wyjście U4 (`/3V3_LDO`) | — | **C56 4,7 µF** (C1705) przy U4.1 |
| VDD przy MCU | — | **C65 10 µF** (C17024) |
| VBAT_DCDC/VBAT_PMU | — | 22 µF (C29277), 100 nF, 47 pF C0G (C1567) |
| VDD_PMU/FB | — | 22 µF (C29277) |
| LX | — | L5 4,7 µH (C98354) |
| VDDA | C17 100 nF na +3V3 | **C17 przepiąć: pin 2 z +3V3 na nową sieć `/VDDA`** (za FB3). Dodać FB3 (+3V3 → `/VDDA`) i C50 10 µF (C17024) na `/VDDA`. VREFP: C51 100 nF na `/VDDA` |
| VREFP | — | 100 nF |
| USB1_3V3 | — | 10 µF (C17024) + 100 nF, FB4 0 Ω |
| USB0_3V3 | — | 100 nF |
| RESETN | C11 1 µF | zmienić na 100 nF |
| Narastanie +3V3 | — | Q5, C12 1 µF, R61 47 kΩ, D5 BAT54WS |
| ISP | R20 (pull-up `/BOOT` ESP) | **R20 zostaje** jako 10 kΩ pull-up PIO0_5; TP3 przepięty |

### 3.2 Kwarc 16 MHz

Karta §2 i AN13033 §4.1: kwarc 16–32 MHz; „For USB HS ISP mode, **16 MHz** crystal is required” (opis XTAL32M_N/P). Wybór 16 MHz pasuje do PHY USB1 i do ISP.

- **Y1 = YXC X322516MLB4SI, LCSC [C13738](https://www.lcsc.com/product-detail/C13738.html)**, Basic, 16 MHz ±10 ppm, CL 9 pF, ESR 50 Ω, SMD3225-4P, 362 tys. szt.
- XTAL32M_N **pin 28**, XTAL32M_P **pin 29**.
- **Kondensatory obciążenia: footprinty C7/C8, nieobsadzone (DNP).** AN13033 §4.1: LPC55 ma wewnętrzną baterię kondensatorów — „We also suggest that users keep the two stabilizing capacitors as DNP”. Pojemność ustawia firmware. Footprinty zostają na wypadek, gdyby pomiar marginesu oscylacji tego wymagał.
- Wejście kwarcu pracuje na ~1,1–1,2 V — zewnętrzny generator 3,3 V nie pasuje.
- Layout wg AN13033 §4.2.1: kwarc tuż przy pinach 28/29, masa pod spodem, bez innych ścieżek pod kwarcem.

### 3.3 USB host — tylko port rozszerzeń (USB1)

| Pin | Sieć | Uwagi |
|---|---|---|
| USB1_DP 34 | `USB_A_DP` | przez D4 do gniazda, bez rezystora szeregowego |
| USB1_DM 35 | `USB_A_DM` | j.w. |
| USB1_VBUS 36 | `/USB_A_5V` | **bezpośrednio.** Karta: „USB1_VBUS is 5 V tolerant pin regardless if the VDD supply is present or not”, maks. 5,5 V. Próg VBUS_valid 4,192–5,5 V (tab. 47) — PHY sam wykrywa obecność piątki. **Dzielnik 100 k / 150 k i sieć `USB_A_VBUS_OK` znikają** |
| USB1_3V3 38 | +3V3 przez FB4 | §3.1 |

**Pobór PHY:** IDD(USB1_3V3) = **1,2 mA typ.** w trybie aktywnym (tab. 22). Dla porównania STM32U5A5: 13,5–16 mA. Wartość typowa, w nieokreślonych warunkach ruchu — **do pomiaru** przy bring-upie razem z donglem.

**SWD: Tag-Connect TC2030, footprint `-NL` (bez otworów), kabel TC2030-CTX-NL** (003 §2.8 — otwory zabrałyby miejsce wiązkom; ujednolicone 2026-11-22):

| Pad | Sygnał | Pin LPC55 |
|---|---|---|
| 1 | VCC (+3V3) | — |
| 2 | SWDIO | PIO0_12, pin 12 (domyślnie pull-up) |
| 3 | NRST | RESETN, pin 32 |
| 4 | SWCLK | PIO0_11, pin 13 (domyślnie pull-down) |
| 5 | GND | — |
| 6 | SWO | PIO0_10, pin 21 (funkcja 6) |

### 3.4 Flash zewnętrzny U2 na HS SPI

Zostaje **GD25Q64ESIGR** (C2831359). LPC55S69 **nie ma** OCTOSPI/FlexSPI — U2 jest pamięcią danych (sterownik/firmware dongla, zasoby), czytaną po SPI, bez wykonywania kodu. Program startuje z wewnętrznej flash 640 KB.

Magistrala: **HS_SPI (Flexcomm 8), master do 50 Mbit/s** (karta §11.12), tryb jednobitowy. Ekran na FC3: SPI master do 32 Mbit/s (§11.11) — z zapasem dla OLED.

| Pin U2 | Sygnał | Pin LPC55 |
|---|---|---|
| 1 /CS | CS | **PIO1_1, pin 59, HS_SPI_SSEL1 (funkcja 5)** — sąsiad pinów 60–62, cała magistrala flasha na czterech kolejnych pinach |
| 2 DO | MISO | PIO1_3, pin 62, HS_SPI_MISO (funkcja 6) |
| 3 /WP | — | **10 kΩ do +3V3**, nie do MCU |
| 5 DI | MOSI | PIO0_26, pin 60, HS_SPI_MOSI (funkcja 9) |
| 6 CLK | SCK | PIO1_2, pin 61, HS_SPI_SCK (funkcja 6) |
| 7 /HOLD | — | R29 10 kΩ do +3V3 (jest), nie do MCU |
| 8 VCC | +3V3 | C9 100 nF |

- **R27 (CLK) = 22 Ω (C25092)** przy MCU; R23 (CS), R24 (DO), R28 (DI) zostają 0 Ω.
- **R25 i R26 schodzą** — /WP i /HOLD nie idą już do MCU, tylko do pull-upów.

### 3.5 Reszta pilota — przypisanie pinów

Funkcje i numery pinów z tab. 3 karty Rev 2.5 (HLQFP100). Przerwania przez **PINT** (8 kanałów, dowolny pin) — patrz §3.5.1.

**Zasada (2026-11-22): piny pogrupowane bokami obudowy pod wiązki, które z nich wychodzą**, tak żeby sygnały jednej wiązki szły obok siebie, bez przecięć, i żeby żadna linia od elementu pod palcem nie wchodziła na bok z kwarcem, USB1 i przetwornicą rdzenia. Orientacja U1 na płytce jest w [003](003-schematics.md) §2.7: bok 26–50 do górnej krawędzi płytki, pin 26 po prawej (od strony gniazda). Wtedy boki obudowy patrzą tak:

| Bok obudowy | Piny | Kierunek na płytce | Wiązki |
|---|---|---|---|
| górny | 26–50 | do górnej krawędzi i korytarza USB | kwarc, RESETN, **USB1**, przetwornica rdzenia. **Nic więcej** — piny 26, 27, 30, 31, 40–43 wolne |
| lewy | 51–75 | do flasha i strefy mocy | flash (59–62), USB1_OVERCURRENTN (65), I²C z przerwaniami (70–73) |
| dolny | 76–100 | do dolnej krawędzi | USB0_VBUS (78), EN portu rozszerzeń (80), ekran (83–91), ISP i UART (88, 92, 94), USB0 D+/D− (97, 98) |
| prawy | 1–25 | do TC2030, enkodera, EStop | EStop (1), enkoder (7–9), SWD (12, 13, 21), ADC (22–24) |

| Sieć | Było (ESP) | LPC55S69 | Pin | Funkcja |
|---|---|---|---|---|
| `/CHG_INT` | GPIO10 | **PIO0_24** | **70** | GPIO, PINT. Razem z I²C do U3 (lewa wiązka) |
| `/I2C_SDA` | GPIO6 | PIO0_13 | 71 | FC1_CTS_SDA_SSEL0 (f1), **prawdziwy open-drain I²C** |
| `/I2C_SCL` | GPIO7 | PIO0_14 | 72 | FC1_RTS_SCL_SSEL1 (f1), j.w. |
| `/MCP_INTA` | GPIO11 | **PIO1_28** | **73** | GPIO, PINT. Razem z I²C do U5 i U6 |
| flash U2 | OCTOSPI | §3.4 | 59–62 | HS_SPI: 59 CS (SSEL1), 60 MOSI, 61 SCK, 62 MISO |
| `USB_A_OC` | — | PIO1_30 | 65 | **USB1_OVERCURRENTN (f4)** — sprzętowe wejście przeciążenia portu, aktywne niskim jak FAULT TPS2553. Jedyne piny z tą funkcją (PIO1_1, PIO1_30) są na lewym boku; linia idzie wiązką portu rozszerzeń (003 §3) |
| `/USB0_VBUS` | — | **PIO0_22** | **78** | USB0_VBUS (f7), dzielnik z `/VBUS` J1 (§3.6). Lewy dolny narożnik — w stronę J1 |
| `USB_A_EN` | — | PIO1_29 | 80 | GPIO, 100 kΩ do GND w `usb-a`. Lewy dolny narożnik — w stronę boosta. (Funkcja f4 tego pinu, USB1_PORTPWRN, jest aktywna niskim — nie pasuje do EN aktywnego wysokim; zostaje GPIO) |
| `/EPD_MOSI` | GPIO18 | PIO0_3 | 83 | FC3_RXD_SDA_MOSI_DATA (f1), **przez 22 Ω** |
| `/EPD_DC` | GPIO21 | PIO1_27 | 85 | GPIO |
| `/EPD_CS` | GPIO20 | PIO0_4 | 86 | GPIO |
| `/ISP` (TP3) | `/BOOT` | PIO0_5 | 88 | ISP0, pull-up 10 kΩ (R20) |
| `/EPD_SCK` | GPIO19 | PIO0_6 | 89 | FC3_SCK (f1), **przez 22 Ω** |
| `/EPD_BUSY` | GPIO | PIO0_19 | 90 | GPIO, PINT |
| `/EPD_RST` | GPIO22 | PIO1_31 | 91 | GPIO |
| `/U0RXD` (TP2) | GPIO17 | PIO0_29 | 92 | FC0_RXD (f1), port ISP |
| `/U0TXD` (TP1) | GPIO16 | PIO0_30 | 94 | FC0_TXD (f1), port ISP |
| `/SW_ESTOP` | GPIO15 | **PIO1_4** | **1** | GPIO, PINT; 1 kΩ + 10 nF przy pinie (§5.2). Prawy dolny narożnik — od strony SW12 |
| `/ENC_SW_MCU` | GPIO0 | **PIO0_1** | **7** | GPIO, PINT |
| `/ENC_B_MCU` | GPIO2 | **PIO0_17** | **8** | GPIO + PINT; SCT0_GPI7 (f3) do dekodowania w SCTimer |
| `/ENC_A_MCU` | GPIO1 | **PIO1_7** | **9** | GPIO + PINT; SCT0_GPI4 (f4) |
| SWD/SWO | — | §3.3 | 12, 13, 21 | |
| `/CC1_ADC` | GPIO3 | PIO0_15 | 22 | ADC0_2 |
| `/VBAT_ADC` | GPIO4 | **PIO0_31** | **23** | ADC0_3. W środku trójki ADC — oba sąsiednie piny to też wejścia analogowe |
| `/CC2_ADC` | GPIO5 | **PIO1_8** | **24** | ADC0_4 |
| `/USB0_DP`, `/USB0_DM` | GPIO12/13 (USB ESP) | USB0_DP, USB0_DM | 97, 98 | piny dedykowane, §3.6 |

Wykorzystane: 30 z 64 GPIO (razem z SWDIO, SWCLK, SWO i PIO0_22). Wolne (34): PIO0_0, PIO0_2, PIO0_7–9, PIO0_16, PIO0_18, PIO0_20, PIO0_21, PIO0_23, PIO0_25, PIO0_27, PIO0_28; PIO1_0, PIO1_5, PIO1_6, PIO1_9–26. PIO0_2…PIO0_6 przejmuje JTAG tylko w trybie boundary scan (karta §6), w normalnej pracy to zwykłe piny.

Kolejność A/B enkodera i kolejność pinów w obrębie wiązki dopasowuje się przy layoucie: zamiana A z B to tylko kierunek obrotu w firmware, a w wiązce ekranu i flasha liczą się piny złącza/układu po drugiej stronie.

**Co zmieniło się względem wersji z 2026-11-21 i dlaczego:**

- EStop, MCP_INTA i CHG_INT schodzą z pinów 40, 41, 43 — siedziały między VDD_PMU (39) a FB (45), na boku z kwarcem, USB1 i przetwornicą rdzenia. EStop to linia od elementu pod palcem.
- Enkoder z pinów 66, 70, 79 (dwa różne boki) na trzy kolejne piny prawego boku, od strony enkodera.
- CS flasha z PIO0_20 (74, daleko od reszty magistrali) na PIO1_1 (59).
- VBAT_ADC z 20 na 23 i CC2 z 23 na 24 — ADC dostaje trzy kolejne piny, a pin 20 obok SWO (21) jest wolny. SWO sąsiaduje tylko z CC1 i pracuje tylko przy debugowaniu.
- **Koszt:** ENC_SW nie jest już na pinie WAKEUP (PIO0_28), więc wciśnięcie enkodera nie wybudzi z **deep power-down**. Wyłączanie pilota robi kołyska J3 (odcina +3V3), więc deep power-down nie jest potrzebny. Wybudzanie z płytszych trybów przez PINT — potwierdzić w UM11126. Jeśli deep power-down z enkodera będzie potrzebny, ENC_SW wraca na PIO0_28 (66) kosztem jednej linii przez lewy bok.

**Enkoder bez sprzętowego dekodera.** LPC55S69 nie ma QEI. Dekodowanie kwadraturowe w przerwaniach PINT (obie linie, obie krawędzie) albo w maszynie stanów SCTimer na SCT0_GPI4/GPI7 — wybór w firmware, schemat obsługuje oba. Filtr RC 1 kΩ / 10 nF zostaje.

### 3.5.1 Przerwania — PINT

LPC55 ma **8 kanałów PINT** (dowolny pin), plus przerwania grupowe GINT. Potrzebne zdarzenia: EStop, CHG_INT, MCP_INTA, EPD_BUSY, ENC_A, ENC_B, ENC_SW — **7 kanałów**. `USB_A_OC` nie zajmuje PINT, bo idzie na sprzętowe wejście USB1_OVERCURRENTN. Jeden kanał wolny. Przy dekodowaniu enkodera w SCTimer zwalniają się kolejne dwa.

### 3.6 USB0 Full-Speed na porcie ładowania — aktualizacja firmware (decyzja 2026-11-22)

Powód: bez tego użytkownik kitu wgrywa firmware tylko przez UART po zdjęciu skorupy, a OTA przez dongle działa dopiero wtedy, gdy działa sterownik AIC. USB0 daje drogę ratunkową niezależną od dongla i drogę aktualizacji bezpieczeństwa (000 §4, CRA). [004](004-pre-review-1.md) §7.1.

| Sygnał | Od → do | Elementy |
|---|---|---|
| D+ | J1.A6 + J1.B6 (zwarte przy złączu) → D1 → R3 0 Ω → USB0_DP (97) | D1 USBLC6-2SC6 kanał 1–6 jak w v1a |
| D− | J1.A7 + J1.B7 → D1 → R4 0 Ω → USB0_DM (98) | D1 kanał 3–4 |
| VBUS sense | `/VBUS` (J1, za FB1) → **R70 100 kΩ / R71 150 kΩ** → PIO0_22 (78) | 5,0 V → 3,0 V; 5,5 V → 3,3 V |

- **USB0_VBUS nie jest 5-woltowy** i znosi do 3,6 V **tylko przy VDD w zakresie pracy** (karta, przypis 6 do tab. 3). Przy otwartej kołysce i wpiętej ładowarce pin widzi 3 V bez zasilania — dzielnik wysokoomowy ogranicza prąd wstrzykiwany do ~20–30 µA. Sprawdzić dopuszczalny prąd wstrzykiwania w UM11126; jeśli go brak, dołożyć 10 kΩ szeregowo przy pinie albo zasilić dzielnik dopiero przy +3V3.
- R3/R4: 0 Ω (C17168), pozycja na 22–33 Ω. Rezystory szeregowe i pull-up D+ — do sprawdzenia w UM11126 (LPC55 USB0 ma pull-up wewnętrzny) [DO WERYFIKACJI].
- 12 Mb/s: bez kontroli impedancji, ale ścieżki parą, z dala od L4, L6, L5 i węzłów SW (003 §3, W10).
- Tryby: ISP z ROM (PIO0_5 niski przy resecie — TP3, albo z aplikacji wywołanie ROM API), DFU w aplikacji. USB0 tylko jako urządzenie; host USB0 (OHCI) nieużywany.
- Pobór USB0: domena wyłączana przez firmware, gdy kabel nie niesie danych (ładowarka bez danych).

## 4. Port rozszerzeń — podarkusz `usb-a`

Cały port hosta jest na osobnym arkuszu hierarchicznym. Plik `boards/longfred-v1b/usb-a.kicad_sch`, na korzeniu prostokąt `usb-a`. W środku: gniazdo portu rozszerzeń (USB-A), ESD D4, boost, ferryt FB2, klucz zasilania VBUS, pojemność portu.

| Etykieta hierarchiczna | Kierunek | Na korzeniu |
|---|---|---|
| `SYS` | wejście zasilania | `/SYS` ładowarki, przed kołyską |
| `USB_A_EN` | z MCU | PIO1_29 (pin 80). EN boosta i EN klucza USB |
| `USB_A_DP` | do MCU | USB1_DP (pin 34) |
| `USB_A_DM` | do MCU | USB1_DM (pin 35) |
| `USB_A_5V` | do MCU | USB1_VBUS (pin 36), **piątka bezpośrednio** — pin znosi 5,5 V (§3.3) |
| `USB_A_OC` | do MCU | flaga przeciążenia, PIO1_30 (pin 65), USB1_OVERCURRENTN |

`+3V3` i `GND` w podarkuszu to **globalne symbole zasilania** (`power:+3V3`, `power:GND`), nie etykiety hierarchiczne — podwójne połączenie przez pin hierarchiczny daje ostrzeżenia ERC. Pinem hierarchicznym jest tylko `SYS`, bo to sieć lokalna.

Gniazdo portu rozszerzeń jest żeńskie USB-A.

| Pin gniazda | Sieć |
|---|---|
| VBUS | `/USB_A_5V`, za kluczem, nie z `SYS` i nie z +3V3 |
| D+ | USB1_DP, przez D4 |
| D− | USB1_DM, przez D4 |
| GND | GND |
| obudowa | GND, bezpośrednio (§5.1) |

**ESD: nowy D4, USBLC6-2SC6**, przy gnieździe, pin 5 (VBUS) na `/USB_A_5V`. Pojemność linii typowo 2,5 pF, maks. 3,5 pF — wystarcza dla 480 Mb/s. D1 zostaje przy porcie ładowania.

**Bez dławika wspólnego na D+/D−** — zgodnie z 000 §6 (nic w szeregu z danymi portu rozszerzeń). Uzasadnienie poprawione 2026-11-22 ([004](004-pre-review-1.md) §6.4): rezystor 0 Ω w jednym footprincie nie robi odgałęzienia, tylko małą nieciągłość impedancji; odgałęzienie robią dopiero dwa nakładające się footprinty. Element DNP to przerwana linia. Jeśli pre-compliance pokaże emisję wspólną z dongla w 30–1000 MHz, dławik 90 Ω dla USB HS jest pierwszą opcją następnej rewizji (nie tłumi sygnału różnicowego). Bez rezystorów 22 Ω.

ID gniazda nie ma. Port jest na stałe hostem.

### 4.0 Mechanika i Wi-Fi — położenie gniazda

Położenie dongla to największy pojedynczy czynnik zasięgu na tej płytce — antena siedzi w obudowie wtyczki.

**Decyzja 2026-11-20: prawa krótka krawędź (koniec z wyświetlaczem), gniazdo na spodzie płytki — na F.Cu.**

Strony płytki (poprawka 2026-11-22): `build_case.py` liczy „+Z out of the button face (B.Cu)”. **B.Cu to lico** — przyciski, enkoder, joystick i szkło wyświetlacza, pod górną skorupą (do dachu 4,5 mm). **F.Cu to strona elektroniki**, w dolnej skorupie (~16 mm miejsca); tam stoi J1 i tam ma stać gniazdo portu rozszerzeń. „Spód” w tym dokumencie znaczy F.Cu. Wcześniejsza wersja tej sekcji podawała B.Cu — to był błąd.

Stan wyjściowy z `boards/longfred-v1a` i `mechanical/longfred-v1a/build_case.py`: płytka x 22,0–166,1 × y 24,3–59,3 mm; obudowa x 18,6–169,5 × y 21,8–61,8, promień narożnika 9 mm, ściana końcowa 2,4 mm, szew skorup na z = 0. Lewy koniec to sekcja mocy: J1 port ładowania (x 25,8), J2 ogniwo (x 26,5), U3, U4, J3. Prawy koniec to wyświetlacz: szkło na J10 (x 148,4, szczelina na taśmę x 139,6–141,1) i, w v1a, otwory J9 pod moduł Waveshare (x 151,5, moduł 26 × 26 mm).

| Wariant | Dlaczego nie / dlaczego tak |
|---|---|
| Lewy koniec obok portu ładowania | Płaska część ściany końcowej to 22 mm (35 mm minus dwa promienie 9 mm na ściance). Port ładowania (USB-C) 9 mm + port rozszerzeń (USB-A) ~13,5 mm nie mieści się z żadnym odstępem. Do tego tuż obok ogniwa i w dłoni — najgorzej dla anteny |
| Długi bok | Dongle wystaje w bok, pod palce. Odpada ergonomicznie |
| **Prawy koniec, wierzch (B.Cu)** | Korpus gniazda 7,0 mm nie mieści się pod dachem (4,5 mm od B.Cu); otwór dzielony między dwie skorupy, a nad gniazdem siedzi szkło wyświetlacza |
| **Prawy koniec, spód (F.Cu) — wybrany** | Otwór w całości w dolnej skorupie, jak dziś port ładowania. Antena na końcu przeciwnym do ogniwa i do chwytu. **Koliduje z J9** — piny J9 1–7 leżą na x = 160,9, y 33,9–49,1, w obrysie gniazda (y ~34,6–49,0, x ~154,9–169,5). Decyzja: **J9 schodzi** (§4.0.1) |

Założenie: pilot jest trzymany za lewą połowę (ogniwo, port ładowania na dole), wyświetlacz u góry. Jeśli chwyt jest odwrotny, wybór krawędzi trzeba przemyśleć.

#### 4.0.1 J9 — usunięty (decyzja wstępna 2026-11-22)

J9 (otwory pod moduł Waveshare 0,96", DNP w v1a) **schodzi z `oled.kicad_sch` i z płytki**. Montowany wyświetlacz to szkło ER-OLED0.96-1.3W na J10; moduł Waveshare da się dalej podłączyć kablem przez J5. Sieci `/EPD_*` zostają na J5 i J10.

Warianty do sprawdzenia eksperymentalnie, poza tym etapem:

| Wariant | Co trzeba sprawdzić |
|---|---|
| J9 obrócony o 180° | Piny lądują na x ≈ 142,1 (lustro względem środka modułu 151,5), y 33,9–49,1 — między szczeliną taśmy (do x 141,1) a J10 (od x 145). Pad Ø1,7 mm zostawia ~0,15 mm do krawędzi szczeliny: wymaga przesunięcia szczeliny albo J10, czyli zmiany szkła/taśmy. Moduł i szkło i tak się wykluczają (to samo okno) |
| Port rozszerzeń po lewej stronie płytki, w górnej części | Płaska część ściany końcowej to 22 mm (y 30,8–52,8), z czego wycięcie J1 zajmuje y 35,6–46,4; gniazdo potrzebuje ~14 mm otworu. Do sprawdzenia: miejsce w pionie obok J1 albo nad nim, J12, SW13, SW17 i otwór resetu w tym narożniku. Antena wypada przy ogniwie i w dłoni — zasięg zmierzyć na prototypie |

**Gniazdo: Foxconn UB1112C-4K1-4F, LCSC [C2761501](https://www.lcsc.com/product-detail/C2761501.html)** (od 2026-11-23; wcześniej Jing Extension C2346). USB-A żeńskie, kątowe, THT, długość 14,16 mm, 1,5 A, USB 2.0, −55 °C do +85 °C, 1500 cykli. Korpus na F.Cu, lutowanie od strony B.Cu jak zwykłe THT. Rysunek: [karta](../../datasheets/C2761501-UB1112C-4K1-4F/UB1112C-4K1-4F.md). Symbol `JLC-MCP-Connectors:UB1112C-4K1-4F`, footprint `JLC-MCP:USB-C-SMD_UB1112C-4K1-4F` (nazwa biblioteki mówi SMD, pady są przewlekane), model `UB1112C-4K1-4F.step`. Zalecane otwory z rysunku: sygnał 4× Ø 0,92 mm w rozstawie 2,50 / 2,00 / 2,50 mm, zaczepy 2× Ø 2,30 mm w rozstawie 13,14 mm i 2,71 mm przed rzędem pinów. Oficjalny footprint ma ten rozstaw, a otwory sygnałowe Ø 1,00 mm. Na płytce obrót tak, żeby czoło patrzyło w +X, bez odbicia na B.Cu.

Wymagania:

- Czoło gniazda wysunięte ~3 mm poza krawędź płytki, w płaszczyźnie zewnętrznej ściany obudowy (x ≈ 169,5). Z rysunku: czoło 13,10 mm przed rzędem pinów, więc **rząd pinów na x ≈ 156,4**, zaczepy na x ≈ 159,1, y = 41,8 ± 6,57. Piny THT i zaczepy zostają na płytce.
- Nóżki wystają nad B.Cu o ~1,8 mm (rysunek: 10,40 − 7,00 − 1,6) albo ~2,3 mm (model 3D), pod szkłem wyświetlacza. Szkło 1,4 mm + polaryzator 0,2 mm pod dachem (z = 4,5) kończy się na z ≈ 2,9 → zapas 0,6–1,1 mm. Sprawdzić w modelu 3D; w razie potrzeby przyciąć nóżki po lutowaniu.
- Otwór w ścianie prawej dolnej skorupy: **~14 × 7,5 mm** (13,1 × ~6,5 mm obudowy gniazda + 0,4 mm luzu z każdej strony), środek y = 41,8 (oś płytki), mieści się w płaskiej części ściany (y 30,8–52,8). Wysokość: F.Cu na z = −1,6, muszla 7,0 mm (rysunek; model 7,64 mm) → otwór z ≈ −9,0…−1,2 (z luzem 0,4 mm). Do `build_case.py`: drugi `Part.makeBox` obok wycięcia `usb`.
- Ogniwo w dolnej skorupie w lewej połowie, ≥ 40 mm od gniazda. Pod donglem i obok jego anteny: bez miedzi masy poza krawędzią płytki, bez ogniwa, bez metalu. Cały korpus dongla poza obudową (TX1U Nano wystaje ~7 mm, TX20U Nano ~15 mm — 008 §5).
- MCU **nie mieści się przy gnieździe**: na F.Cu między x 104 a 155 nie ma wolnego kwadratu 16 × 16 mm (korpus dźwigni H3 i J7 na x 104–117, piny i otwór Ø8 mm enkodera na x 117–137, szczelina taśmy x 139,6–141,1, J10 x 145–149). MCU stoi na x ≈ 84–100, a D+/D− (~75 mm) idą korytarzem wzdłuż górnej krawędzi — [003](003-schematics.md) §2.7, §3.
- Boost i jego dławik nie przy gnieździe — w strefie przetwornic na lewym końcu (003 §2.3). Tętnienie przetwornicy przechodzi nawet przez staranne filtrowanie (AoE `07-voltage-regulators.md:222-227`); dongle ma własny LDO, więc to akceptowalne, ale nie obok anteny.
- Zaczepy obudowy gniazda do GND kilkoma przelotkami przy każdym — port jest dźwignią przy wkładaniu dongla i pierwszym punktem dotyku przy ESD.

### 4.1 Piątka dla portu rozszerzeń

`SYS` to napięcie ogniwa albo 3,6 V, nie 5 V. Dongle chcą 5 V. Szacunek do zmierzenia (008 §3): AIC8800 i RTL8811AU średnio ~0,1–0,2 A z piątki, w szczycie nadawania ~0,3–0,5 A; RTL8852BU paczki 1SS ~0,45–0,51 A, 2SS 0,6–0,7 A, szpilki 0,9–1,2 A krótsze niż 0,2 ms. USB 2.0 pozwala urządzeniu na 0,5 A.

```
/SYS ──► R(0 Ω) ──► boost (EN) ──► 5,1 V ──► FB2 ──► klucz USB (EN, ILIM, FLT) ──► /USB_A_5V ──► gniazdo
                        ▲                                  ▲
                        └──────── USB_A_EN (PIO1_29) ──────┘   100 kΩ do GND

/SYS ──► J3 kołyska ──► /VIN_LDO ──► LDO 3,3 V ──► Q5 (narastanie, §3.1) ──► +3V3: MCU i reszta
```

**Sterowanie z GPIO, bez osobnego load switcha.** Jedna sieć `USB_A_EN` z PIO1_29 idzie na EN boosta i EN klucza USB, z **100 kΩ do GND**, żeby w resecie i przy otwartej kołysce wszystko było wyłączone.

- Odcięcie przy wyłączonym pilocie działa samo: przy otwartej kołysce nie ma +3V3, więc PIO1_29 nie istnieje, EN jest nisko. Z ogniwa zostaje pobór ładowarki (~20 µA) plus prąd boosta w shutdown (< 1 µA).
- Dongle i tak nie ruszy przed firmware: bez działającego hosta USB nie ma enumeracji.
- Firmware może **zrestartować zawieszony dongle** przez odcięcie zasilania, bez restartu pilota. AIC8800 najpierw zgłasza się jako pamięć masowa i dopiero potem przełącza tryb — przy problemach z tym przełączeniem restart zasilania jest jedyną drogą. To samo jest drogą powrotu po ESD, które zawiesi dongle (§5.6).
- TPS61023 w shutdown **odłącza wyjście od wejścia** („true disconnection”, karta SLVSF14B §7.3.2) — na wejściu klucza nie wisi `SYS − Vf`.
- EN boosta: maks. 7 V niezależnie od VIN, próg 1,2 V; EN klucza: maks. 6,5 V, próg 1,1 V. 3,3 V z PIO1_29 pasuje do obu.

**Boost: TI TPS61023DRLR, LCSC [C919459](https://www.lcsc.com/product-detail/C919459.html)**, SOT-563, stan ~35 tys. szt., ~0,12 USD. Dane z karty SLVSF14B:

| Parametr | Wartość | Wniosek |
|---|---|---|
| Typ | synchroniczny, 1 MHz, auto-PFM przy małym obciążeniu | spełnia wymaganie sprawności przy 45–100 mA |
| Iq | 0,9 µA z VIN + 20 µA z VOUT; shutdown 0,1 µA | bez wpływu na czas pracy |
| Limit prądu klucza (dolina) | min. 2,7 A, typ. 3,7 A | przy VIN 3,0 V daje ≥ 1,33 A wyjścia (008 §2.1) — **≥ 1,5× maksimum progu TPS2553** (859 mA przy R65 33 kΩ); kolejność ograniczeń spełniona |
| Wyjście | 2,2–5,5 V, VREF 595 mV ±2,5 %, OVP 5,5–6,0 V | |
| Start | 700 µs | |

- **Dzielnik FB: R1 = 750 kΩ, R2 = 100 kΩ** → `0,595 × (1 + 7,5) = 5,06 V` (4,93–5,19 V z tolerancją VREF). Po spadku na FB2 i kluczu (≤ ~0,15 V przy progu) gniazdo dostaje ≥ 4,78 V — w normie hosta USB 4,75–5,25 V.
- **C_FF: C78 220 pF C0G 0402 równolegle do R62, DNP** (FH 0402CG221J500NT, LCSC C39122; od 2026-12-03). Karta (§8.2.2.4) przy > 40 µF na wyjściu zaleca zero przy ~1 kHz: 1 / (2π × 1 kHz × 750 kΩ) ≈ 212 pF. Rezystancja FB2 + pas + klucz tłumi C70, więc to zapas. **Montaż zależy od próby skoku obciążenia 0,1 → 0,6 A na pierwszej płytce** (008 §2.5, §6.3 pkt 5). Bez montażu sam footprint.
- **Dławik L6: Sunlord SWPA4030S1R0NT, 1 µH ±30 %, LCSC C42193** (od 2026-12-03; wcześniej WPN252010H1R0MT C97029, ten sam co L4). Ekranowany, 4 × 4 × 3 mm, **Isat 5,7 A**, Irms 4,15 A, DCR 18 mΩ. Footprint `Inductor_SMD:L_Sunlord_SWPA4030S`. Szczyt prądu przy maksimum progu klucza (0,86 A wyjścia, VIN 3,0 V, L −30 %): ~2,84 A (008 §2.2). Zapas 2,0×. WPN252010 (Isat 3,1 A) przy progu 33 kΩ miałby tylko 1,09×. TI w karcie podaje dławiki 4 × 4 mm na 1,5 A wyjścia. Zamienniki 4 × 4 mm: DMBJ PNLS4018-1R0M (C2997600, Isat 4,5 A); XR XRNR4020-1uH/M (C53133270, Isat 5,8 A, ale Irms tylko 2,2 A).
- **Kondensatory:** wejście 10 µF (0805, X5R, przy VIN–GND), wyjście 2× 22 µF / 10 V (0805) przed FB2 — jak w schemacie aplikacyjnym karty. Karta wymaga 4–1000 µF efektywnie na wyjściu.

**FB2 — ferryt między wyjściem boosta a kluczem USB: Sunlord PZ2012U221-2R0TF, LCSC C44361** — ten sam co FB1, już w BOM. 0805, 220 Ω przy 100 MHz, 2 A, DCR ≤ 70 mΩ (≤ 50 mV przy progu klucza). Dongle z wtyczką to największa antena na pilocie; ferryt nie wpuszcza na nią harmonicznych węzła SW boosta.

**Klucz USB: TI TPS2553DBVR, LCSC [C55266](https://www.lcsc.com/product-detail/C55266.html)**, SOT-23-6, EN aktywne wysokim. Przy przeciążeniu **przechodzi w tryb stałoprądowy i sam nie rozłącza** — trzyma prąd progu aż do wyłączenia termicznego, potem pracuje cyklicznie (karta: „TPS255x parts enter constant current mode during current limit condition; TPS255x-1 parts latch off”). Odcięcie robi firmware po FAULT (polityka portu, §7). Dane z karty SLVS841G:

- **R_ILIM = R65 33 kΩ 1 %** z ILIM do GND (UNI-ROYAL 0402WGF3302TCE, LCSC C25779, Basic; od 2026-12-03, wcześniej 43,2 kΩ C25894 = 550 / 605 / 667 mA). Z równań karty (1)–(3): próg **min. 723 / typ. 786 / maks. 859 mA**. Paczki RTL8852BU 1SS (~0,45–0,51 A) i szczyty AIC8800 / RTL8811AU mają zapas ≥ 1,4× (008 §2.3, §4). Dawne kryterium „maks. ≤ 0,75 A” zastąpione: próg ogranicza szczyty paczek, nie jest budżetem ciągłym, a J2 przy 0,86 A ma ≤ 88 % (008 §2.6). Ostrożniej: 36,5 kΩ (C25887) daje 653 / 713 / 781 mA.
- FAULT open-drain, opóźnienie 3–11 ms (typ. 7,5 ms) — szpilka prądu przy wpinaniu dongla nie zgłasza fałszywego przeciążenia. **Pull-up 47 kΩ do +3V3**, na PIO1_30 (USB1_OVERCURRENTN, aktywne niskim — ta sama polaryzacja co FAULT).
- Wyjście (OUT) wytrzymuje IEC 61000-4-2 ±8 kV kontakt / ±15 kV powietrze (z kondensatorem na wyjściu) — właściwość wprost potrzebna na porcie, który dotyka palec.
- Blokada prądu wstecznego: piątka wstrzyknięta z gniazda nie wraca do boosta.
- Bez szybkiego rozładowania wyjścia (QOD ma tylko TPS25530-1). Przy restarcie dongla jego własny pobór rozładowuje 2× 22 µF; firmware trzyma EN nisko ≥ 200 ms.
- 100 nF przy IN klucza (zalecenie karty), wyjście jak niżej.
- AoE (`07-voltage-regulators.md:278`): ograniczenie prądu i ochrona termiczna to standard porządnego stopnia mocy — tu robi to klucz, nie boost.

**Pojemność na `/USB_A_5V`, przy gnieździe: C70 220 µF polimer + 2× 22 µF / 10 V X5R 0805 + 100 nF** (C70 dodany 2026-11-22 jako 100 µF; 220 µF od 2026-12-03, 008 §2.5). 22 µF w 0805 przy 5 V traci od napięcia stałego około połowy, więc same ceramiczne dawały ~20 µF efektywnie wobec ≥ 120 µF z USB 2.0 (schemat aplikacyjny TPS2553: „downstream facing ports are bypassed with at least 120 µF”). C70: **AISHI SVZ1AM221E06E00RAXXX, 220 µF / 10 V, polimer aluminiowy SMD D6,3 × 6 mm, ESR ≤ 30 mΩ, tętnienie 2,7 A, LCSC [C2939793](https://www.lcsc.com/product-detail/C2939793.html)**, 8 423 szt. (2026-12-03). Footprint `Capacitor_SMD:CP_Elec_6.3x5.9` (płytka bazowa 6,6 × 6,6 mm, karta: `context/datasheets/C2939793-SVZ1AM221E06E00RAXXX/`). Wcześniej AISHI SA11AM101A19R15XXX 100 µF, 7343, C135491. Biegunowy — sitodruk `+`. Wysokość 6 mm sprawdzić w modelu 3D pod gniazdem.

Na porcie razem ~240 µF efektywnie: zapad przy wpięciu dongla ~0,2 V zamiast ~0,38 V, szpilki TX do ~0,2 ms. **Nie dokładać kolejnego dużego C — łącznie ≤ ~300 µF za kluczem.** Start ładuje pojemność prądem progu: przy 723 mA ~1,7 ms, przy ~340 µF 2,4–3,1 ms, czyli na granicy deglitch FAULT 3 ms i fałszywy FAULT przy starcie (008 §2.5). AoE (`08-digital-electronics.md:2784`): większa pojemność tam, gdzie zasilanie wchodzi, plus małe ceramiczne lokalnie.

**Punkt pomiaru prądu: 0 Ω 0805 w szeregu z wejściem boosta.** Budżet baterii z 001 stoi na 45 mA z karty modułu, nie na pomiarze TX1U.

**USB1_VBUS** patrzy na `/USB_A_5V`, czyli za kluczem, bezpośrednio (§3.3); PHY zgłasza VBUS_valid powyżej 4,192 V. Razem z flagą OC pozwala firmware odróżnić „boost nie wstał” od „dongle przeciążył port”.

**Budżet prądowy — złącze ogniwa.** Na baterii prąd dongla płynie przez J2 (od 2026-11-22 **JST PH, 2,0 A**, §1.2; wcześniej PicoBlade 1,0 A), ochronę Q6 (§1.3), potem przez BATFET w U3 (6 A).

| Stan | Wyjście 5,1 V | Prąd z ogniwa przy 3,35 V, η = 85 % | + system ~0,1 A | J2 (2 A) |
|---|---|---|---|---|
| średnio | ~0,15 A | ~0,27 A | ~0,37 A | 19 % |
| szczyt nadawania | ~0,4 A | ~0,72 A | ~0,82 A | 41 % |
| ciągłe 0,5 A (max USB) | 0,5 A | ~0,9 A | ~1,0 A | 50 % |
| klucz w trybie stałoprądowym, próg maks. 859 mA (R65 33 kΩ) | ~0,86 A | ~1,54 A | ~1,64 A | 82 %, **ciągle** — klucz sam nie rozłącza; przy 3,1 V ogniwa ~1,75 A, 88 % (008 §2.6) |

Do 2026-12-03 (R65 43,2 kΩ) ostatni wiersz miał 0,67 A, ~1,26 A z ogniwa i 63 % J2.

Rating styku jest cieplny, więc liczy się prąd średni. Wiersz ostatni nie jest „chwilowy” (poprawka 2026-11-22): odbiornik 0,7–0,85 A nie wywoła FAULT na egzemplarzu z wysokim progiem i może trwać godzinami. Z J2 2 A mieści się, ale bez dużego zapasu. Rozładowanie ogniwa takim odbiornikiem zatrzymuje polityka portu w firmware (§7): brak enumeracji w 2 s i lista VID/PID. Nie projektować portu na 1 A. Próg 0,86 A maks. tej zasady nie łamie: to ogranicznik szczytów paczek, nie budżet ciągły (008 §2.6).

**Spadek napięcia przy szpilkach.** Opór ogniwa z PCM to < 200 mΩ; przy ~1 A szczytu `/SYS` siada o ~0,25 V. Przy końcu rozładowania LDO może wejść w dropout. Dla LPC55S69 najostrzejszy jest **USB1_3V3 ≥ 3,0 V** (tab. 14); przypis 10 do tab. 3 ostrzega, że przy **osobnym** zasilaniu USB1_3V3 spadek poniżej **2,8 V** może zawiesić PHY do resetu USB — u nas USB1_3V3 jest na tej samej szynie co VBAT_PMU (FB4 = 0 Ω), ale firmware i tak ma mieć timeout i reset USB. U4 NCV8177 daje ≥ 3,234 V, a w dropoucie ~0,38 Ω × ~0,1 A ≈ 40 mV spadku, plus < 10 mV na Q5. `/SYS` może więc chwilowo zejść do ~3,05 V, co przy szpilce −0,25 V daje ogniwo w spoczynku ≥ ~3,3 V. **Próg odcięcia Wi-Fi wraca do ~3,35 V** z mapy procentów `v1a/charging.md` (przy STM32U5 trzeba było 3,45 V przez VDDUSB ≥ 3,12 V). Firmware: pomiar ADC pod obciążeniem, wykrywacz brown-out LPC55 włączony, timeout i reset USB przy zawieszeniu PHY. Poniżej progu: odcięcie `USB_A_EN` i komunikat. Próg zależy od czipu dongla: dla RTL8852BU 3,50 V cięcie / 3,65 V powrót (008 §2.7, F4).

## 5. EMC i ESD — hardening

Cel: pilot ręczny bez uziemienia, z dwoma kablami (kabel w porcie ładowania, dongle w porcie rozszerzeń jako antena) i z metalowymi elementami pod palcami. Norma emisji typowo EN 55032, odporności EN 55035 (do potwierdzenia z laboratorium, 001 §6.1). Projektujemy z zapasem: **IEC 61000-4-2 ±8 kV kontakt na każdym metalu dostępnym dla palca, ±15 kV powietrze na szczelinach obudowy**, przy normowym minimum ±4 kV / ±8 kV.

Zasada dla każdego punktu dostępnego z zewnątrz, w tej kolejności:

1. **Metal, którego dotyka użytkownik, idzie do GND najkrótszą drogą**, zanim dotknie sygnału. Prąd wyładowania (szczyt ~30 A przy 8 kV) ma płynąć przez masę, nie przez nóżkę układu.
2. **Linia sygnałowa wychodząca do użytkownika ma rezystor szeregowy przy układzie** i, jeśli to metal albo kabel, kondensator albo TVS przy wejściu.
3. **Nic nie wisi w powietrzu**: niepodłączone pady złącz bez ścieżek, nieużywane piny skonfigurowane.

LPC55S69 (tab. 11: HBM 2000 V, CDM 500 V) i TCA9555 mają odporność rzędu HBM 2 kV na nóżce. To jest ochrona montażowa, nie ochrona przed palcem.

### 5.1 Złącza zewnętrzne

| Złącze | Dziś | Zmiana | Dlaczego |
|---|---|---|---|
| Port ładowania J1, obudowa (SH) | GND | **Bez zmian, bezpośrednio do GND**, po 2+ przelotki na każdy zaczep, przy krawędzi | Urządzenie bez uziemienia: masa płytki jest „ziemią”; RC między obudową a GND tylko podnosi impedancję drogi wyładowania |
| Port ładowania, VBUS | D1.5, FB1, C1, C2 | Bez zmian. 100 nF przy D1.5 (review-5 #10) — dopisać, jeśli nie ma | D1 klampuje szpilkę ESD, FB1 + C tłumią przewodzone śmieci U3 na kablu |
| Port ładowania, CC1/CC2 | 10 kΩ (R40/R41) do ADC, bez klampy | **D6, D7: Diodes D5V0L1B2S9-7** (SOD-923, dwukierunkowe, 5 V, 15 pF, LCSC [C508181](https://www.lcsc.com/product-detail/C508181.html), 99 265 szt.), po jednej na CC1 i CC2, przy J1 (decyzja 2026-11-22 — D1 wraca na D+/D−, §3.6) | CC to odsłonięty pin złącza. 15 pF nie przeszkadza w odczycie Rp (sink bez PD). **R40/R41 stoją przy pinach ADC MCU, z C68/C69 1 nF (C14442) do GND** — linie CC mają ~70 mm i wysoką impedancję, filtr ma być przy odbiorniku (003 §2.8) |
| Port ładowania, D+/D− | do D1 | **D1 USBLC6-2SC6 przy J1, dalej do USB0 (97/98)** przez R3/R4 0 Ω | Dane tylko do aktualizacji (§3.6). A6/B6 i A7/B7 zwarte parami przy złączu |
| Port rozszerzeń, obudowa | — | GND bezpośrednio, przelotki przy zaczepach THT | Jak port ładowania. Dongle jest wkładany ręką — pierwszy kontakt to obudowa gniazda |
| Port rozszerzeń, D+/D−/VBUS | — | D4 przy gnieździe (§4) | Jak wyżej |

### 5.2 Elementy pod palcami

| Element | Dziś | Zmiana | Dlaczego |
|---|---|---|---|
| **Enkoder SW15 (EC11), metalowy wałek i obudowa** | Footprint `RotaryEncoder_Alps_EC11E-Switch_Vertical_H20mm_Hole` ma zaczepy obudowy jako **NPTH** — obudowa i wałek pływają | **Footprint: zaczepy jako otwory metalizowane na GND**, zaczepy lutowane. Poprawić w `boards/common/footprints.pretty` (obie wersje footprintu) | Najważniejsza poprawka ESD na płytce. Pływający wałek oddaje wyładowanie przez pojemność obudowa–styki prosto na A/B/C i do MCU. Z obudową na GND prąd idzie do masy |
| Linie enkodera R33–R35 | 100 Ω + 10 nF | **R33–R35 na 1 kΩ**, C18–C20 10 nF zostają | 100 Ω z 10 nF przepuszcza do diody ochronnej MCU szczyt rzędu 1 A; 1 kΩ — około 0,1 A. Stała RC 10 µs nie przeszkadza w ręcznym kręceniu. Linie enkodera podciąga wewnętrzny pull-up LPC55 (włączany w IOCON) — spadek na 1 kΩ to dziesiątki mV |
| **EStop SW12** | `/SW_ESTOP` prosto na pin MCU i U5.8, tylko R42 do +3V3 | **1 kΩ szeregowo + 10 nF do GND przy PIO1_4 (pin 1)**; gałąź do U5.8 przez macierz z wiersza niżej | Przycisk bezpieczeństwa: wyładowanie na niego nie może zawiesić MCU ani wywołać latch-upu |
| Przyciski SW1–SW11, SW13, SW14 | prosto na U5 | **1 kΩ szeregowo przy U5**, macierze 4× 0402: UNI-ROYAL 4D02WGJ0102TCE, LCSC [C25726](https://www.lcsc.com/product-detail/C25726.html), 1 × 2 mm | Tact switch ma metalową ramkę pod plastikowym przyciskiem; wyładowanie przez szczelinę trafia na pin. TCA9555 ma wewnętrzne podciąganie ~100 kΩ, spadek na 1 kΩ pomijalny |
| Joystick J6 (SHOU HAN 10×10×9-6P WX, C2858290) | prosto na U6 | **1 kΩ szeregowo na 5 liniach** przy U6 (macierz C25726). Pokrywy nie da się uziemić — patrz niżej. Otwór w górnej skorupie wokół trzpienia jak najciaśniejszy; metalowa pokrywa nie może być osiągalna palcem ani widoczna przez szczelinę | Jak przyciski; pokrywa pływa |
| Dźwignia kierunku J8 (MTS-103 na płytce złącza, przewody) | prosto na U6 | **1 kΩ szeregowo + 1 nF do GND** na DIR_FWD i DIR_REV, w arkuszu `mcp-ui` (tam są J8 i U6): rezystory w macierzy przy U6, kondensatory 1 nF (C14442) przy J8. Na płytce złącza (`boards/connector`): metalizowany pierścień GND pod nakrętką tulei | Metalowa dźwignia jest w ręce przez cały czas jazdy. Przewody są anteną dla odporności na pole (EN 61000-4-3) |
| Kołyska J3 (przełącznik na przewodach) | C4 na `/VIN_LDO` | Bez zmian w schemacie. Przewody skręcone, krótkie | Prądowa ścieżka, plastikowy klawisz |
| **Reset SW17** | C11 1 µF, SW17 prosto na reset | **1 kΩ (C11702) między SW17 a RESETN (pin 32)**, C11 100 nF przy pinie, ścieżka NRST krótka i nie wzdłuż krawędzi | `build_case.py` wycina w dolnej skorupie otwór Ø3,2 mm pod SW17 — szpilka albo spinacz dotyka metalowej ramki przycisku, czyli ESD prosto na reset. 1 kΩ z 100 nF przy pinie tłumi to jak przy EStop. Wciśnięty przycisk ściąga RESETN do ~0,3 V (1 kΩ wobec R19 10 kΩ) — poniżej progu niskiego stanu wejścia. RESETN ma filtr szpilek 3–20 ns (tab. 3, przypis 5) |
| Wyświetlacz (J10 FPC, J5) | bez szeregowych | 22 Ω na `EPD_SCK` i `EPD_MOSI` przy MCU (§5.4) | Szkło jest za oknem obudowy; taśma to antena |

Razem: 6 macierzy rezystorów 4× (U5: 14 linii → 4 macierze; U6: 7 linii → 2 macierze, jedna sekcja wolna), dyskretnie 1 kΩ na EStop i 1 kΩ na reset, 10 nF na EStop, 2× 1 nF na DIR, zmiana wartości R33–R35. Macierze stoją przy pinach ekspanderów, nie przy przyciskach — rezystor ma ograniczać prąd do diody ochronnej układu.

**Joystick — obudowa nie jest połączona z żadnym pinem** (sprawdzone w karcie C2858290, 2026-11-20). Pokrywa jest ze stali nierdzewnej, trzpień i podstawa z PA9T (plastik). Karta, p. 6.2 i 6.3: izolacja między stykami a „innymi częściami metalowymi” > 100 MΩ, wytrzymałość 250 V AC przez 1 min. Sześć padów to pięć kierunków i wspólny (pin 4); pozostałe otwory na rysunku to kołki ustalające bez metalizacji. Pokrywa jest więc odizolowana i pływa — nie da się jej podłączyć do GND bez lutowania do blachy, czego nie robimy. Wyładowanie trafia na plastikowy trzpień i przez szczelinę na pokrywę; dalej do styków przebija tylko przy napięciu znacznie powyżej 250 V, więc część energii zostaje na pokrywie. Ochroną są rezystory 1 kΩ przy U6 i mechanika: pokrywa schowana pod dachem obudowy (otwór pod trzpień, nie pod korpus).

**Nieużywane piny TCA9555** (U5 P07, P17; U6 P00–P07, P17): zostają wejściami z wewnętrznym podciąganiem. Firmware nie ustawia ich jako wyjścia.

### 5.3 Zasilanie wrażliwych bloków MCU

- **FB3 na VDDA/VREFP: Sunlord GZ1005D601CTF, LCSC [C92621](https://www.lcsc.com/product-detail/C92621.html)**, 0402, 600 Ω przy 100 MHz, 250 mA, DCR 0,5 Ω, z 10 µF + 100 nF za ferrytem (AN13033 tab. 6). ADC 16-bit mierzy baterię i CC — ferryt odcina szum cyfrowy i przetwornicy rdzenia. Pobór VDDA to pojedyncze mA.
- **FB4 na USB1_3V3: 0 Ω (0402), footprint pod ferryt zostaje.** AN13033 tab. 6 nie przewiduje ferrytu, tylko 10 µF + 100 nF. PHY bierze 1,2 mA typ. (tab. 22). Ferryt tylko, jeśli pomiar EMC pokaże przewodzenie przez tę szynę.
- **Przetwornica rdzenia** (§3.1) ma własne kondensatory wg AN12325; jej masa nie może przechodzić przez przelotki między C1–C4 a VSS_DCDC (AN12325 §3.4).
- Szyna +3V3 zostaje na LDO U4 (§1) z układem narastania Q5 (§3.1).

### 5.4 Źródła emisji i ich tłumienie

| Źródło | Środek |
|---|---|
| Buck U3, 1,5 MHz, przy ładowaniu | Bez zmian względem v1a: FB1 + C na VBUS, layout wg `v1a/005-pcb-to-production.md` §3a |
| Boost 5 V | Dławik ekranowany, minimalna pętla VIN-C–SW–GND, FB2 przed kluczem USB (§4.1), z dala od gniazda i krawędzi |
| **Przetwornica rdzenia LPC55** (LX pin 48) | Dławik L5 **ekranowany** (C98354), pętla LX–L5–C(VDD_PMU)–VSS_DCDC jak najmniejsza na F.Cu, kondensatory VBAT_DCDC/VBAT_PMU i VDD_PMU przy pinach, wspólna masa bez przelotek (AN12325 §3.4). Pod dławikiem i pętlą: tylko GND, żadnych sygnałów. Ścieżki USB1 (piny 34/35) i kwarcu (28/29) prowadzić od strony przeciwnej do LX — wszystkie trzy grupy są na tej samej krawędzi obudowy |
| USB HS 480 Mb/s | D+/D− krótkie, 90 Ω, nad ciągłą masą, obudowy gniazd na GND, bez odgałęzień (§6.1) |
| HS SPI flash | R27 22 Ω na SCK przy MCU (§3.4), U2 blisko MCU |
| SPI ekranu | 22 Ω na `EPD_SCK` i `EPD_MOSI` przy MCU — nowe dwa 0402, ta sama pozycja BOM co R27 |
| Kwarc 16 MHz | ≤ 5 mm od pinów 28/29, masa pod spodem, bez innych ścieżek pod kwarcem (AN13033 §4.2.1), z dala od LX i krawędzi |
| Wyjścia GPIO | Firmware: bit SLEW w IOCON = 0 (standard) wszędzie; SLEW = 1 (fast) tylko jeśli SCK/MOSI ekranu albo flash nie zmieszczą się w czasach. Tab. 27: SLEW = 0 → narastanie 1,2–11 ns, SLEW = 1 → 2,0–4,0 ns. CLKOUT nieużywany |

### 5.5 Płytka (wymagania do layoutu)

- **6 warstw** (decyzja 2026-12-03, [007](007-six-layers.md); wcześniej 4 jak v1a): F.Cu sygnały – **In1 GND** – **In2 zasilanie** – **In3 sygnały wolne** – **In4 GND** – B.Cu sygnały. In1 i In4 ciągłe, bez przecięć pod USB, kwarcem, przetwornicą rdzenia, flashem i boostem. In2 = +3V3, pas 5 V i `VIN_LDO`, wypełnienie GND tam, gdzie nie ma szyn; **bez sygnałów**. In3 = długie, wolne linie przez płytkę (007 §4).
- **Szew masy wzdłuż całego obwodu płytki**, przelotki co ≤ 5 mm, łączące GND na wszystkich warstwach (F.Cu, In1, wypełnienie In2, In4, B.Cu). Brzeg płytki to miejsce, w które trafia wyładowanie przez szczelinę obudowy.
- Szyny zasilania na In2 cofnięte ~1 mm od krawędzi. Żadnych ścieżek sygnałowych na samym brzegu.
- **Odniesienia** (007 §2–§3). Stackup **JLC06161H-3313** (007 §2): F.Cu – 0,0994 – In1 – 0,55 – In2 – 0,1088 – In3 – 0,55 – In4 – 0,0994 – B.Cu.
  - **F.Cu → In1 (GND), B.Cu → In4 (GND).** Przy zmianie warstwy F.Cu ↔ B.Cu przelotka GND obok przelotki sygnałowej.
  - **In3 → głównie In2** (zasilanie, 0,1088 mm). Na In3 tylko linie wolne; prowadzić nad jednym obszarem In2 albo wzdłuż szyny, którą sterują; granice obszarów In2 przecinać pod kątem prostym przy kondensatorze 100 nF zszywającym oba obszary (AC).
  - Zastępuje regułę „B.Cu odnosi się do In2” z 2026-11-22 ([004](004-pre-review-1.md) §4.4) — na 4 warstwach (JLC04161H-3313, rdzeń In1–In2 1,265 mm) B.Cu zamykał prąd powrotny przez dzieloną In2.
- **Pas 5 V na In2 ≥ 4 mm, ≥ 3 przelotki na każdym końcu** (007 §6, 008 §6.1 #4; klasa `5V_BUS` 4,0 mm już w `longfred-v1b.kicad_pro`). Przy 15,2 µm 4 mm × 90 mm ≈ 25 mΩ. Najgorszy przypadek na gnieździe: 4,93 V − 0,5 A × (FB2 70 mΩ + In2 ~25 mΩ + TPS2553 135 mΩ) ≈ 4,82 V (norma 4,75 V); z V_boost min. 4,89 V: 4,73 V przy 0,67 A, 4,68 V przy 0,86 A (008 §2.4). Miejsce na szerszy pas jest, bo sterowanie portu i detekcja schodzą z In2 na In3. **Stan 2026-12-03: w kopii roboczej PCB pas ma nadal 0,8 mm × 110 mm i 2 przelotki** — na gnieździe 4,64 V przy 0,67 A. Do poprawy w layoucie.
- Elementy ochronne (D1, D4, kondensatory przy enkoderze i EStop) przy złączu albo przy elemencie pod palcem, z przelotką do GND tuż przy padzie masy. Droga wyładowania: palec → metal → GND, nie przez pół płytki.
- Strefa przy donglu bez miedzi poza krawędzią (§4.0).

### 5.6 Firmware — odporność

Wyładowanie albo pole mogą zresetować układ peryferyjny bez resetu MCU. Firmware ma to wykryć i naprawić bez udziału użytkownika:

- **WWDT włączony.** Wykrywacz brown-out (BOD) na VBAT_DCDC włączony (§4.1).
- **TCA9555 U5/U6: konfiguracja i polaryzacja zapisywane ponownie cyklicznie** (np. co 1 s) i po każdym błędzie I²C. Po zaniku zasilania ekspandera wraca stan domyślny.
- **SGM41511: po błędzie I²C albo nINT** pełna sekwencja z `v1a/charging.md` („Konfiguracja rejestrów”), zaczynając od `WD_RST`.
- **Wyświetlacz: ponowna inicjalizacja** po wykryciu błędu albo cyklicznie przy pełnym odświeżeniu.
- **I²C: odblokowanie magistrali** (9 impulsów SCL) po timeoucie.
- **Dongle: utrata enumeracji → odcięcie `USB_A_EN`, przerwa, ponowne włączenie** (§4.1).
- **Wejścia przycisków i EStop:** EStop wymaga stabilnego stanu przez ≥ 10 ms, zanim zostanie zgłoszony — pojedyncza szpilka po ESD nie zatrzymuje pociągu. Dekoder enkodera odrzuca nieprawidłowe przejścia Graya (jak dziś).
- **Zamrożenie zmian prędkości i kierunku na ~100 ms po wykrytym zakłóceniu** (błąd I²C, reset ekspandera, utrata USB, BOD). Odrzucanie nieprawidłowych przejść Graya nie odrzuci jednego poprawnego kroku wstrzykniętego szpilką.
- **Kryteria działania dla EN 55035** (do planu badań): ESD — kryterium B, samoczynny powrót; przerwa Wi-Fi ≤ X s (do ustalenia); **bez fałszywego EStopu; bez samoistnej zmiany prędkości ani kierunku lokomotywy**.

## 6. Arkusze

| Arkusz | Zmiana |
|---|---|
| `longfred-v1b.kicad_sch` | Podmiana U1 na LPC55S69JBD100K (symbol własny), przetwornica rdzenia (L5, 2× 22 µF, 100 nF, 47 pF), układ narastania +3V3 (Q5, C12 1 µF, R61 47 kΩ, D5 BAT54WS-7-F; nowa sieć `/3V3_LDO` między U4 a Q5, na niej **C56 4,7 µF przy U4.1**), **C65 10 µF przy MCU**, kwarc 16 MHz Y1 (C13738) z C7/C8 jako DNP, TC2030 (SWD + SWO), piny hierarchiczne `usb-a`. U2 na HS SPI; R25/R26 schodzą, /WP do pull-upu 10 kΩ, R27 22 Ω. Skasować kwarc ESP (stary Y1, L2), R32. R3/R4 zostają jako 0 Ω na D+/D− USB0 (§3.6). R20 zostaje jako pull-up ISP PIO0_5, TP3 na PIO0_5. C11 na 100 nF. Nowe: 7× 100 nF na VDD, FB3 (C92621) z +3V3 na nową sieć `/VDDA`, na niej C50 10 µF, **C17 przepięty z +3V3 na `/VDDA`** i C51 100 nF przy VREFP; FB4 (0 Ω) z +3V3 na nową sieć `/USB1_3V3` z 10 µF + 100 nF, 100 nF na USB0_3V3, XTAL32K_P do GND, TP1/TP2 na PIO0_30/PIO0_29, 2× 22 Ω na SPI ekranu, 1 kΩ + 10 nF na EStop, 1 kΩ między SW17 a RESETN, R33–R35 na 1 kΩ. CC1/CC2 przez **D6/D7 D5V0L1B2S9-7** przy J1, **C68/C69 1 nF na CC1_ADC/CC2_ADC**; D+/D− J1 przez D1 i R3/R4 do USB0_DP/DM (97/98), dzielnik R70/R71 z `/VBUS` na PIO0_22 (§3.6). **Ogniwo: J2 na JST PH (C265101), J12 zostaje, sieć `/BAT_N` na J2.2/J12.2, ochrona polaryzacji Q6 FS8205A, Q7 2N7002, R68 1 MΩ, R69 100 kΩ (§1.3), BAT54WS z `/TS` do GND.** Piny MCU według §3.5 (wersja 2026-11-22). **AAA: skasować J13, Q1, R52, U7, U8, R53–R55, C37, C38, JP6, JP7; J3.1 na `/SYS`, R7.2 na `/BAT_CELL`.** Prostokąt `rf` schodzi, w jego miejsce wchodzi `usb-a`. |
| `usb-a.kicad_sch` | Nowy. Zasilanie przez symbole globalne `+3V3`/`GND`, pin hierarchiczny tylko `SYS`. Gniazdo J11 Foxconn C2761501 (korpus na F.Cu), D4 USBLC6-2SC6, boost TPS61023DRLR (C919459) z dławikiem L6 SWPA4030S1R0NT (C42193; do 2026-12-03 WPN252010H1R0MT C97029), dzielnik FB 750 k / 100 k z **C78 220 pF DNP** równolegle do R62, 10 µF wejście, 2× 22 µF wyjście, FB2 PZ2012U221-2R0TF (C44361), klucz TPS2553DBVR (C55266) z R_ILIM R65 33 kΩ (do 2026-12-03 43,2 kΩ) i **100 nF + 10 µF (C61) na IN** — piątka dochodzi do klucza ~90 mm ścieżką (003 §3), pull-down 100 kΩ na `USB_A_EN`, pull-up 47 kΩ na FAULT, `/USB_A_5V` wyprowadzone pinem hierarchicznym do USB1_VBUS, **C70 220 µF polimer** (do 2026-12-03 100 µF) + 2× 22 µF + 100 nF przy gnieździe, 0 Ω pomiarowe na wejściu boosta. Bez load switcha i bez dławika wspólnego. |
| `rf.kicad_sch` | Usunąć z hierarchii razem z arkuszem. |
| `mcp-buttons.kicad_sch` | Macierze 1 kΩ na 14 liniach przycisków przy U5 (w tym gałąź EStop do U5.8). |
| `mcp-ui.kicad_sch` | 2 macierze 1 kΩ przy U6: 5 linii joysticka + 2 linie DIR (jedna sekcja wolna, oba końce na GND albo NC). 2× 1 nF (C14442) z DIR_FWD i DIR_REV do GND przy J8. **Tylko tu** — arkusz główny nie ma elementów DIR. |
| `oled.kicad_sch` | **Usunąć J9** (§4.0.1). Sieci `/EPD_*` i `+3V3` zostają na J5 i J10. |
| `oled.kicad_sch`, `mcp-buttons.kicad_sch`, `mcp-ui.kicad_sch` | Poprawić adnotacje z numerami pinów U1 — **nie tylko `Wiring`, także `Description`.** Zmierzone: 47 × `Wiring` (root 42, oled 1, mcp-buttons 3, mcp-ui 1) i 8 × `Description` (root 5, mcp-buttons 2, mcp-ui 1), np. „100 nF decoupling for U1.28 VDDPST2". |
| `charging-led.kicad_sch` | **Bez zmian.** `/STAT` idzie tylko do R6, D2 i pinu hierarchicznego. Dioda STAT jest na `/REGN`, więc działa przy otwartej kołysce. |
| Footprinty `boards/common/footprints.pretty` | EC11: zaczepy obudowy NPTH → metalizowane, numer padu `MP`, sieć GND. Symbol SW15: `Device:RotaryEncoder_Switch_MP` zamiast `Device:RotaryEncoder_Switch`. |
| `boards/connector` | Pierścień GND pod nakrętką tulei MTS-103. |

Symbol U1 narysować z zasilaniem jako pinami, nie jako ukrytymi power-in, żeby ERC widział VDD, VBAT_DCDC, VDD_PMU, USB1_3V3 i VDDA. VDD_PMU i FB to osobne piny zwarte siecią `/VDD_PMU`; LX jako `power_out` na własnej sieci `/LX`.

### 6.1 Przekazanie do layoutu

`boards/longfred-v1b/longfred-v1b.kicad_pcb` jest **bajt w bajt identyczny z `longfred-v1a`** — dotychczasowy layout v1b jest martwy. Etap layoutu zaczyna od nowa.

Wymagania, których schemat nie wyrazi:

- **Rozmieszczenie stref, elementów i tras między nimi: [003-schematics.md](003-schematics.md).**
- **D+/D− 90 Ω różnicowe**, jak najkrótsze, nad ciągłą masą (In1 = GND), bez odgałęzień i bez przelotek między MCU a gniazdem. USB1_DP/DM są na pinach 34/35. Bok 26–50 patrzy na górną krawędź płytki, a para idzie korytarzem y ≈ 26,5–28 (nad otworami joysticka) do gniazda (~75 mm) — położenia i trasa w [003](003-schematics.md) §2.7 i §3.
- **ESD D4 przy gnieździe**, nie przy MCU. D1 (D+/D−) i D6/D7 (CC) przy J1.
- **Para USB1 nad otworami joysticka, y ≈ 26,5–28**, kwarc Y1 i RESETN pod nią (003 §3, decyzja 2026-11-22).
- **6 warstw wg [007](007-six-layers.md)**: B.Cu nad In4 (GND), długie linie wolne na In3, In2 bez sygnałów, pas 5 V ≥ 4 mm (§5.5).
- Q6/Q7 przy J2 i J12, ścieżki `/BAT_N` szerokie jak `/BAT_CELL`. USB0 D+/D− (W10 w 003 §3) parą, z dala od węzłów SW.
- Położenie gniazda i strefa wolna od miedzi przy donglu wg §4.0.
- Wymagania EMC/ESD płytki wg §5.4–§5.5: szew masy po obwodzie, kwarc, przetwornica rdzenia, boost, ochrony przy złączach.
- **Na jednej krawędzi obudowy LPC55 są kwarc (28/29), USB1 (33–38) i przetwornica rdzenia (45–51).** Dławik L5 i jego kondensatory wyprowadzić na zewnątrz narożnika przy pinach 45–51; pary D+/D− prowadzić od pinów 34/35 prostopadle od obudowy, z dala od L5; kwarc przy 28/29 po drugiej stronie USB. Masa przetwornicy wg AN12325 rys. 2.
- Pad termiczny HLQFP100 3,21–3,61 mm (karta rys. 32): przelotki do In1.
- HLQFP-100 zajmuje ~196 mm², a QFN-40 ~25 mm² — do tego gniazdo portu rozszerzeń. Ścieżka AAA zwolniła miejsce po U7, U8, Q1, J13 i dwóch zworkach.
- **Port rozszerzeń po zmianach z 2026-12-03 (008 §6.1)** — w PCB do zrobienia (Update PCB from Schematic):
  - **L6 ma nowy footprint** `Inductor_SMD:L_Sunlord_SWPA4030S` (4 × 4 mm zamiast 2,5 × 2,0 mm). Sprawdzić miejsce przy U9, pętla gorąca VIN-C57–L6–SW jak w 005.
  - **C70 ma nowy footprint** `Capacitor_SMD:CP_Elec_6.3x5.9` (D6,3, płytka 6,6 × 6,6 mm, wysokość 6 mm zamiast 7343). Sprawdzić miejsce i wysokość przy J11.
  - **C78 nowy** (0402, DNP): przy R62 / U9.FB, krótko do węzła FB, po stronie odwrotnej do L6.
  - **Pas 5 V na In2: 4 mm, ≥ 3 przelotki na każdym końcu** (§5.5) — w kopii roboczej 0,8 mm i 2 przelotki.
- Prąd z ogniwa do ~0,8 A w szczycie, do ~1,75 A ciągle przy kluczu w trybie stałoprądowym (R65 33 kΩ, 008 §2.6; wcześniej ~1,3 A): ścieżki `J2 → U3.BAT`, `/BAT_N → Q6 → GND` i `SYS → boost` szerokie, nie 0,2 mm. Q6 przy J2, z polem miedzi pod padami (odprowadzenie ciepła ~0,1 W). `/SYS → J3` też szeroka — nie ma już przecięcia przez JP6.
- Boost, klucz USB, U3, LDO i przetwornica rdzenia grzeją się jednocześnie przy ładowaniu z włączonym Wi-Fi. Boost i klucz z dala od NTC (RT3 przy J2), od U3 i od gniazda/anteny. TREG U3 zostaje 80 °C.
- TC2030: footprint bez otworów, kabel `TC2030-CTX-NL` (decyzja 2026-11-22, zgodnie z 003 §2.8).

### 6.2 Symbole, footprinty i części (LCSC)

Stany z katalogu JLCPCB/LCSC z 2026-11-21. Reguła: każda część ≥ 50 szt. na stanie (próg obniżony ze 100, 2026-11-21). Jedyny wyjątek to MCU (§3, §7).

**Symbole i footprinty do przygotowania**

| Element | Symbol | Footprint | Uwagi |
|---|---|---|---|
| U1 LPC55S69JBD100K | **brak w bibliotece KiCad** → narysować w `longfred.kicad_sym` z tab. 3 karty Rev 2.5 (100 pinów + pad) | **własny**: HLQFP100 14 × 14 mm, raster 0,5 mm, pad termiczny ~3,4 × 3,4 mm (rys. 32: 3,21–3,61 mm). Na bazie `Package_QFP:LQFP-100_14x14mm_P0.5mm` z dodanym padem 101 = GND. KiCadowy `LQFP-100-1EP…EP6.9x6.9mm` **nie pasuje** (pad 6,9 mm) | Funkcje pinów z §3.5 wpisać jako alternatywy |
| Boost TPS61023DRLR | **brak w bibliotece KiCad** → dodać do `longfred.kicad_sym` | `Package_TO_SOT_SMD:SOT-563` | Piny (karta SLVSF14B, rys. 5-1): 1 FB, 2 EN, 3 VIN, 4 GND, 5 SW, 6 VOUT |
| Klucz TPS2553DBVR | **brak w bibliotece KiCad** → dodać do `longfred.kicad_sym` | `Package_TO_SOT_SMD:SOT-23-6` | Piny (karta SLVS841G, rys. 5-1, DBV): 1 IN, 2 GND, 3 EN, 4 FAULT, 5 ILIM, 6 OUT |
| Gniazdo portu rozszerzeń J11, Foxconn C2761501 | `JLC-MCP-Connectors:UB1112C-4K1-4F` (piny 1 VBUS, 2 D−, 3 D+, 4 GND, 5 i 6 SHELL) | `JLC-MCP:USB-C-SMD_UB1112C-4K1-4F`, model `UB1112C-4K1-4F.step` | Od 2026-11-23 zamiast C2346. Rozstaw otworów jak na rysunku Foxconna (13,14 mm i 2,71 mm). Oficjalny footprint wierci sygnał Ø 1,00 mm, rysunek podaje Ø 0,92 mm; zaczepy Ø 2,30 mm się zgadzają. Na F.Cu, bez odbicia |
| ESD D4 | `Power_Protection:USBLC6-2SC6` | `Package_TO_SOT_SMD:SOT-23-6` | Jak D1 |
| Kwarc Y1 16 MHz | `Device:Crystal_GND24` | `Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm` | C7/C8 DNP |
| Dławik L5 | `Device:L` | `Inductor_SMD:L_Sunlord_WPN252012` albo własny 2,5 × 2,0 mm (jak L4) | ekranowany |
| Q5 | `Transistor_FET:AO3401A` | `Package_TO_SOT_SMD:SOT-23` | |
| Enkoder SW15 | `Device:RotaryEncoder_Switch_MP` | poprawiony EC11 z padami `MP` (§6) | |
| SWD | `Connector:TC2030` | Tag-Connect TC2030, wersja z otworami albo `-NL` (§6.1) | Bez części w BOM |
| Macierze 1 kΩ | `Device:R_Pack04` | `Resistor_SMD:R_Array_Convex_4x0402` | |
| J2 ogniwo | `Connector_Generic:Conn_01x03` | `Connector_JST:JST_PH_S3B-PH-SM4-TB_1x03-1MP_P2.00mm_Horizontal` | 1 `/BAT_CELL`, 2 `/BAT_N`, 3 `/BAT_NTC`; pad MP bez sieci albo na `/BAT_N` |
| Q6 FS8205A | **brak w bibliotece KiCad** → `longfred.kicad_sym` (2× NMOS, wspólny dren) | `Package_TO_SOT_SMD:SOT-23-6` | 1 S1, 2 D, 3 S2, 4 G2, 5 D, 6 G1 (karta Ver2.1); piny 2 i 5 na jedno pole miedzi |
| Q7 | `Transistor_FET:2N7002` | `Package_TO_SOT_SMD:SOT-23` | |
| D6, D7 | `Device:D_TVS` | `Diode_SMD:D_SOD-923` | dwukierunkowe |
| C70 | `Device:C_Polarized` | `Capacitor_SMD:CP_Elec_6.3x5.9` (od 2026-12-03, C2939793; wcześniej `CP_EIA-7343-20_Kemet-V` dla C135491) | wysokość 6 mm pod gniazdem |
| L6 dławik boosta | `Device:L` | `Inductor_SMD:L_Sunlord_SWPA4030S` (od 2026-12-03, C42193; wcześniej `L_1008_2520Metric`) | ekranowany, 4 × 4 × 3 mm |
| C78 C_FF | `Device:C` | `Capacitor_SMD:C_0402_1005Metric` | **DNP**, równolegle do R62 |

Karty w repo: `context/datasheets/C5194741-LPC55S69JBD100K/` (karta Rev 2.5, AN13033, AN12325, errata Rev 2.8), `C919459-TPS61023DRLR/` (SLVSF14B), `C55266-TPS2553DBVR/` (SLVS841G). `C2761501-UB1112C-4K1-4F/` (rysunek wybranego gniazda). `C2939793-SVZ1AM221E06E00RAXXX/` (C70, od 2026-12-03). Karty SWPA4030S (L6, C42193) LCSC nie udostępnia — parametry z katalogu JLCPCB, footprint z biblioteki KiCad (Sunlord). `C2346-901-211A1021D10100/` zostaje jako archiwum odrzuconego Jing. Brakuje UM11126. Karta STM32U5A5 (`C22455480-STM32U5A5VJT6/`) zostaje jako archiwum decyzji.

**Części nowe w v1b**

| Rola | Część | LCSC | Stan | Ile na płytkę |
|---|---|---|---|---|
| MCU | NXP LPC55S69JBD100K | C5194741 | 1 010 (3,84 USD) | 1 |
| Boost | TI TPS61023DRLR | C919459 | 139 591 | 1 |
| Klucz portu rozszerzeń | TI TPS2553DBVR | C55266 | 43 777 | 1 |
| Gniazdo portu rozszerzeń | Foxconn UB1112C-4K1-4F | C2761501 | 2 936 | 1 |
| Kwarc 16 MHz | YXC X322516MLB4SI (Basic) | C13738 | 362 007 | 1 |
| Dławik przetwornicy rdzenia L5 | Sunlord WPN252012H4R7MT, 4,7 µH, I_sat 1,6 A, ekranowany | C98354 | 14 770 | 1 |
| 47 pF C0G 0402 | FH 0402CG470J500NT (Basic) | C1567 | 758 737 | 1 (VBAT_DCDC) |
| PMOS narastania Q5 | AO3401A (Basic) | C15127 | 1 203 732 | 1 |
| Dioda rozładowania D5 (+ klampa `/TS`) | Diodes BAT54WS-7-F | C124205 | 79 690 (2026-11-22) | 2 |
| Złącze ogniwa J2 | JST S3B-PH-SM4-TB(LF)(SN) | C265101 | 19 763 | 1 |
| Ochrona polaryzacji Q6 | FUXINSEMI FS8205A, 2× NMOS 20 V, wspólny dren (alternatywa TECH PUBLIC C2830320) | C908265 | 31 031 | 1 |
| Detektor polaryzacji Q7 | CJ 2N7002 (Basic), V_GS(th) ≤ 2,5 V, ±20 V | C8545 | 6 093 285 | 1 |
| 1 MΩ 0402 (R68) | UNI-ROYAL 0402WGF1004TCE (Basic) | C26083 | 3 455 600 | 1 |
| 150 kΩ 0402 (R71, dzielnik USB0_VBUS) | UNI-ROYAL 0402WGF1503TCE | C25755 | 960 851 | 1 |
| ESD CC1/CC2 (D6, D7) | Diodes D5V0L1B2S9-7, SOD-923 | C508181 | 99 265 | 2 |
| C70 220 µF / 10 V polimer, port rozszerzeń (od 2026-12-03; wcześniej 100 µF C135491) | AISHI SVZ1AM221E06E00RAXXX, D6,3 × 6 mm | C2939793 | 8 423 (2026-12-03) | 1 |
| Dławik boosta L6 (od 2026-12-03) | Sunlord SWPA4030S1R0NT, 1 µH, Isat 5,7 A, 4 × 4 mm | C42193 | 683 (2026-12-03) | 1 |
| 220 pF C0G 0402 (C78, C_FF) | FH 0402CG221J500NT | C39122 | 171 193 (2026-12-03) | 1 — **DNP** |
| Ferryt FB3 (VDDA) | Sunlord GZ1005D601CTF | C92621 | 45 745 | 1 |
| Macierz 1 kΩ ×4 | UNI-ROYAL 4D02WGJ0102TCE | C25726 | 77 002 | 6 |
| 1 kΩ 0402 1 % | UNI-ROYAL 0402WGF1001TCE (Basic) | C11702 | 29 486 454 | 5 (R33–R35, EStop, reset) |
| 1 nF 0402 X7R | Samsung CL05B102KB5NNNC | C14442 | 470 263 | 4 (DIR ×2, CC ADC ×2) |
| 47 kΩ 0402 1 % | UNI-ROYAL 0402WGF4702TCE (Basic) | C25792 | 5 335 086 | 2 (FAULT, bramka Q5) |
| 750 kΩ 0402 1 % | UNI-ROYAL 0402WGF7503TCE | C122545 | 189 007 | 1 (FB boosta) |
| 33 kΩ 0402 1 % (od 2026-12-03; wcześniej 43,2 kΩ C25894) | UNI-ROYAL 0402WGF3302TCE (Basic) | C25779 | 1 838 930 (2026-12-03) | 1 (R_ILIM, R65) |
| 0 Ω 0805 | UNI-ROYAL 0805W8F0000T5E (Basic) | C17477 | 4 116 041 | 1 (pomiar prądu boosta) |

**Części z BOM v1a, użyte ponownie albo w nowych miejscach**

| Rola w v1b | Część | LCSC | Stan |
|---|---|---|---|
| Dławik L4 (do 2026-12-03 także boost L6) | Sunlord WPN252010H1R0MT | C97029 | 907 |
| FB2 (+ FB1) | Sunlord PZ2012U221-2R0TF | C44361 | 5 146 |
| D4 (+ D1) | ST USBLC6-2SC6 | C7519 | 43 108 |
| Flash U2 | GigaDevice GD25Q64ESIGR | C2831359 | 37 792 |
| 22 µF / 10 V 0805 (boost, port, przetwornica rdzenia ×2) | Samsung CL21A226MPQNNNE | C29277 | 807 255 |
| 10 µF / 10 V 0805 (wejście boosta, VDDA, USB1_3V3, MCU C65, wejście klucza C61) | Samsung CL21A106KPFNNNE | C17024 | 631 531 |
| 4,7 µF / 10 V 0603 X5R (C56 na wyjściu U4; + C32 przy J10) | Samsung CL10A475KP8NNNC | C1705 | 444 377 (2026-11-22) |
| 1 µF 0402 (bramka Q5, dawny C12) | Samsung CL05A105KA5NQNC (Basic) | C52923 | 9 196 262 |
| 100 nF 0402 | Samsung CL05B104KO5NNNC (Basic) | C1525 | 33 501 442 |
| 10 nF 0402 (EStop, enkoder) | Samsung CL05B103KB5NNNC (Basic) | C15195 | 5 376 553 |
| 15 pF C0G 0402 (C7, C8 — **DNP**, tylko footprint) | FH 0402CG150J500NT (Basic) | C1548 | 1 283 452 |
| 22 Ω 0402 (R27, SPI ekranu) | UNI-ROYAL 0402WGF220JTCE (Basic) | C25092 | 7 147 453 |
| 100 kΩ 0402 (FB boosta, EN, dzielnik) | UNI-ROYAL 0402WGF1003TCE (Basic) | C25741 | 12 005 809 |
| 10 kΩ 0402 (pull-up ISP, /WP flash) | UNI-ROYAL 0402WGF1002TCE (Basic) | C25744 | 34 956 042 |
| 0 Ω 0402 (FB4) | UNI-ROYAL 0402WGF0000TCE (Basic) | C17168 | 13 928 768 |

Wszystkie części, łącznie z MCU, mają ≥ 50 szt. Najmniejszy zapas: dławik L6 C42193 (683 szt., 2026-12-03), dławik L4 C97029 (907 szt., od 2026-12-03 jedna sztuka na płytkę) i MCU C5194741 (1010). Przy zamówieniu sprawdzić ponownie; przy braku C42193 zamiennik z §4.1. Rezystor 150 kΩ (dzielnik VBUS) i 4,7 µF / 10 V 0805 (VCAP) wypadają razem z STM32; 4,7 µF 0603 (C1705) na wyjściu U4 to inna pozycja.

### 6.3 Stan schematu w KiCad (2026-11-24)

Schemat `boards/longfred-v1b/` sprawdzony netlistą z kicad-cli i ERC (Konnect MCP). Po poprawkach: **ERC 0 błędów, 2 ostrzeżenia** (U3, U4 — niżej). Wszystkie 101 pinów U1 zgadzają się z §3.5 i §3.6. Wszystkie 101 pinów U1 zgadzają się z §3.5 i §3.6.

**Poprawione 2026-11-24:**

| Co | Było | Jest |
|---|---|---|
| **L6 (dławik boosta)** | między SW a VOUT — boost nie działałby | L6.1 = `BOOST_SW` (U9.5), **L6.2 = `BOOST_IN`** (U9.3, C57, R64) |
| C17 | na +3V3 (po ESP32) | na `/VDDA`, za FB3 |
| Dwa symbole GND bez połączenia w `usb-a` (#PWR134, #PWR137) | błędy ERC | usunięte |
| C39–C45 (7 × 100 nF VDD) | brak | dodane, +3V3/GND |
| EStop | U1.1 wprost na `/SW_ESTOP` | `/SW_ESTOP` → **R60 1 kΩ** → `/ESTOP_MCU` (U1.1, **C55 10 nF**) |
| Reset | SW17.2 wprost na `/EN` | SW17.2 = `/RST_SW` → **R56 1 kΩ** → `/EN` |
| SPI ekranu | U1.89/U1.83 wprost na `/EPD_SCK`/`/EPD_MOSI` | `/EPD_SCK_MCU` → **R58 22 Ω** → `/EPD_SCK`; `/EPD_MOSI_MCU` → **R59 22 Ω** → `/EPD_MOSI` |
| CC ADC | bez filtra | **C68, C69 1 nF** na `/CC1_ADC`, `/CC2_ADC` |
| VBUS przy D1 | bez 100 nF | **C71 100 nF** na `/VBUS` |
| Przyciski → U5 (14 linii, w tym gałąź EStop) | wprost | **RN1–RN4** (C25726); strona U5 to sieci `/mcp-buttons/SW_*_IO`. RN4 sekcje 3–4 wolne (no-connect) |
| Joystick i DIR → U6 (7 linii) | wprost | **RN5, RN6**; strona U6 to `/mcp-ui/JOY_*_IO`, `/mcp-ui/DIR_*_IO`. RN6 sekcja 4 wolna |
| DIR przy J8 | bez filtra | **C66, C67 1 nF** na `DIR_FWD`, `DIR_REV` |

| U2 | symbol `Memory_Flash:W25Q32JVSS` z wartością GD25Q64ESIGR | **własny `longfred:GD25Q64ESIGR`** (pinout i położenie pinów jak W25Q32JVSS); opis `Wiring` poprawiony z pinów ESP32 na piny U1 59–62 |
| J11 | symbol JLC `UB1112C-4K1-4F`, wszystkie piny „unspecified” (6 ostrzeżeń ERC) | **własny `longfred:UB1112C-4K1-4F`**: 1 VBUS passive, 2 D− i 3 D+ bidirectional, 4 GND passive, 5 i 6 SHELL passive; piny w tych samych miejscach, footprint JLC bez zmian |
| `usb-a`: trzy stuby z etykietami `USB_A_5V`, `USB_A_DP`, `USB_A_DM` na x 340,36 | wolny koniec przewodu (3 ostrzeżenia ERC) | usunięte (przewody i etykiety); sieci mają inne etykiety na arkuszu |

Podmiana U2 i J11 oraz usunięcie stubów nie zmieniły żadnej sieci (porównanie netlist przed i po). Nowe elementy mają pola `LCSC Part #`, `Description` i `Wiring` z miejscem na płytce (005).

**Zmienione 2026-12-03 (008 §6.1 #1–#3, #5; arkusz `usb-a`, Konnect MCP):**

| Ref | Było | Jest |
|---|---|---|
| R65 | 43,2k, C25894 | **33k, C25779**, footprint bez zmian (0402) |
| L6 | 1uH, C97029, `Inductor_SMD:L_1008_2520Metric` | **1uH, C42193, `Inductor_SMD:L_Sunlord_SWPA4030S`** |
| C70 | 100uF, C135491, `Capacitor_Tantalum_SMD:CP_EIA-7343-20_Kemet-V` | **220uF, C2939793, `Capacitor_SMD:CP_Elec_6.3x5.9`** |
| C78 | — | **nowy: 220pF, C39122, `Capacitor_SMD:C_0402_1005Metric`**, pin 1 `/usb-a/BOOST_OUT`, pin 2 `/usb-a/BOOST_FB` (równolegle do R62); `Description` i `Wiring` z opisem DNP |

- Netlista przed i po: zmieniły się tylko wartości, footprinty i `LCSC Part #` tych czterech elementów oraz doszedł C78 na `BOOST_OUT` / `BOOST_FB`.
- ERC (`kicad-cli`, wszystkie poziomy): 19 naruszeń (7 błędów, 12 ostrzeżeń) przed i po — te same, bez nowych.
- **Do zrobienia ręcznie w eeschema: C78 → zaznaczyć „Nie montować” (DNP), „Wyklucz z BOM” i „Wyklucz z plików pozycji”**, jak C16. Konnect nie ustawia tych flag w schemacie, a edycja tekstowa `.kicad_sch` jest zabroniona. Do tego czasu C78 trafi do BOM jako montowany.

**Zostaje (ostrzeżenia ERC, bez wpływu na połączenia):**

- U3 (`SGM41511`) i U4 (`NCP167BMX330`) — symbole nie znalezione w bibliotece `longfred` (osadzone w schemacie są). Odświeżyć bibliotekę albo symbol.
- D3 (dwukolorowa dioda LED L-115WEGW, THT) ma DNP — **potwierdzone 2026-11-24: celowo**, lutuje ją użytkownik kitu, nie fabryka.
- Nowe elementy stoją w wolnych obszarach arkuszy (root: x 120–300, y 425–490; `mcp-buttons`/`mcp-ui`: y 127–152), nie przy swoich układach — położenie na płytce wynika z 003/005, nie z rysunku.

### 6.4 J6 — numeracja padów footprintu poprawiona (2026-12-05)

**Co znaleziono.** Na zmontowanych płytkach v1a joystick J6 (C2858290) jest elektrycznie odbity względem numeracji padów footprintu `longfred:SW_5way_SH_10x10x9-6P`. Kolumny są zamienione: pad 1↔6, 2↔5, 3↔4. Sprawdzone sondą w firmware 2026-12-05: wspólny (pin 4 karty) jest na padzie 3, F4 na padzie 4.

**Przyczyna.** Footprint był lustrem rysunku z karty: rysunek przepisano z osią Y w górę, a w KiCad Y rośnie w dół. Rysunek z karty czytany wprost jest poprawny. Pełny opis i tabela padów: [nota karty](../../datasheets/C2858290-10x10x9-6P-WX/SHOU-HAN-10x10x9-6P-WX.md).

**Co to znaczy dla v1b:**

- Footprint w `boards/common/footprints.pretty` (wspólny dla v1a i v1b) jest poprawiony. Numery padów są zamienione 1↔6, 2↔5, 3↔4, geometria bez zmian. Kropka pinu 1 na sitodruku przeszła do drugiej kolumny.
- **Płytka v1b nie jest jeszcze zaktualizowana. Przed zamówieniem trzeba to zrobić.** J6 trzeba odświeżyć z biblioteki: Konnect odmówił, więc to zostaje do zrobienia w KiCad. Potem trzeba na nowo przeprowadzić pięć linii `JOY_*` i GND przy J6. Każdy pad dostaje sieć z przeciwnej kolumny, więc obecne ścieżki trafią w złe pady. Do tego czasu DRC pokaże przy J6 zwarcia i niepołączone pady.
- Schemat się nie zmienia. Numery pinów J6 i sieci są dobre (pin 4 = GND, pin 6 = `JOY_OK`), błąd był tylko w footprincie.
- Firmware v1b nie będzie potrzebował obejścia z v1a (`LONGFRED_V1A_TCA9555`, `PinFn::Common`). Wystarczy zwykła mapa: wspólny na GND, pięć styków na liniach U6.
- **JLC i orientacja J6:** kropka pinu 1 jest teraz w drugiej kolumnie niż na v1a. Pozycja i obrót J6 się nie zmieniają, rząd też nie. Na podglądzie spodu pin 1 jest w prawej kolumnie na dole, a w v1a był w lewej ([review-12 v1a](../v1a/review-12-pre-order-placement.md)). Potwierdzić z JLC właśnie to położenie.

## 7. Czego ten etap nie robi

Firmware hosta USB, sterownik AIC8800 i suplikant 802.11k/v/r są w [001](001-usb-version.md) §7. Kontrakt firmware wynikający z tego schematu:

- `USB_A_EN` (PIO1_29) podnieść dopiero po starcie hosta USB; przy zawieszeniu dongla — odcięcie zasilania, przerwa, ponowne włączenie.
- **Polityka portu rozszerzeń (wymaganie, decyzja 2026-11-22):** (a) FAULT / USB1_OVERCURRENTN → `USB_A_EN` nisko od razu; ponowna próba najwyżej co kilka sekund, po N próbach port wyłączony do restartu; (b) brak enumeracji w ~2 s od podania zasilania → `USB_A_EN` nisko (łapie odbiorniki, które nic nie wyliczają: wentylatory, lampki); (c) zasilanie zostaje tylko dla VID/PID z listy (rodzina AIC8800, RTL8811AU, RTL8852BU — 008; ewentualnie hub). Powód: klucz w przeciążeniu trzyma stały prąd i sam nie rozłącza (§4.1).
- USB1 jako host: model portu z EHCI §2/§4 (USBCMD, USBSTS, PORTSC: PP, PR, PE, OCA/OCC, LineStatus; reset portu i nadprąd), transfery przez listy PTD zamiast qH/qTD (errata USB.7; wzorzec: sterownik IP3516HS w SDK MCUXpresso [DO WERYFIKACJI nazwy pliku]) — sterownik własny. Bez companion HC — Low-Speed tylko przez hub (errata USB.1). Bit PP ustawiać zgodnie z `USB_A_EN`. Rdzeń ≥ 90 MHz przy aktywnym USB HS (tab. 14). VBUS_valid z PHY (USB1_VBUS). Przeciążenie przez USB1_OVERCURRENTN (PIO1_30). Timeout i reset USB przy zawieszeniu PHY.
- Restart dongla: `USB_A_EN` nisko ≥ 200 ms (TPS2553 nie rozładowuje wyjścia sam).
- Enkoder: PINT na obu liniach albo SCTimer na SCT0_GPI4/GPI7 (PIO1_7, PIO0_17). Filtr cyfrowy w firmware.
- Kwarc 16 MHz: wewnętrzna bateria kondensatorów ustawiona w firmware (C7/C8 nieobsadzone). Napięcie przetwornicy rdzenia dobierane do częstotliwości (przypis 1 do tab. 16 — w SDK robi to biblioteka power, w Rust do napisania).
- BOD włączony; odcięcie Wi-Fi przy ~3,35 V ogniwa mierzonym pod obciążeniem (§4.1).
- UART serwisowy i ISP: FC0, PIO0_30 (TX) / PIO0_29 (RX).
- Aktualizacja dla użytkownika: USB0 FS na porcie ładowania (§3.6) — ISP z ROM albo DFU w aplikacji; VBUS z PIO0_22.
- Zamrożenie zmian prędkości po zakłóceniu i kryteria EN 55035: §5.6.

- Odporność na ESD i pole: §5.6. Prędkości GPIO: §5.4.
- Profil baterii AAA usunięty (§2.2).

Otwarte, bo zmieniają ten etap:

- [x] **Krawędź i otwór portu rozszerzeń** (§4.0): prawy koniec, spód płytki, gniazdo Foxconn C2761501, otwór ~14 × 7,5 mm w dolnej skorupie. Zostaje: wymiar z rysunku gniazda i z w `build_case.py`.
- [x] **Boost, klucz, ferryty** (§4.1, §5.3): TPS61023DRLR C919459, TPS2553DBVR C55266 z 33 kΩ (C25779; do 2026-12-03 43,2 kΩ), FB2 = C44361, FB3 = C92621, FB4 = 0 Ω, dławik L6 C42193 (do 2026-12-03 C97029), macierze C25726.
- [x] **Port pod RTL8811AU i RTL8852BU** (2026-12-03, 008 §6.1): w schemacie R65 33 kΩ, L6 4 × 4 mm Isat 5,7 A, C70 220 µF, C78 220 pF (DNP) — §6.3.
- [ ] **C78: flagi DNP / wykluczenie z BOM i z plików pozycji** ustawić w eeschema (§6.3).
- [ ] **PCB po 008 §6.1:** footprinty L6, C70 i nowy C78 (Update PCB from Schematic), pas 5 V na In2 4 mm z ≥ 3 przelotkami na końcach (§5.5, §6.1).
- [x] **Port bootloadera** (§3.1): ISP przez UART0 na PIO0_30/PIO0_29, wybór pinem PIO0_5 — potwierdzone w AN13033 tab. 8–9.
- [x] **Ferryt na zasilaniu PHY** (§5.3): nie — USB1_3V3 przez 0 Ω z footprintem pod ferryt. Ferryt tylko na VDDA.
- [x] **Obudowa joysticka** (§5.2): odizolowana od styków, bez pinu — pływa; ochrona przez 1 kΩ i mechanikę.
- [x] **Zmiana MCU (2026-11-21):** LPC55S69JBD100K (C5194741, 3,84 USD, 1010 szt.). Kryterium EMC złagodzone: wbudowana przetwornica rdzenia dopuszczona z layoutem §5.4–§5.5. Odrzucone: STM32U5 (stan, cena), i.MX RT1052/1021 (bateria wg AN12094), HPM53xx (rezerwa).
- [x] **Źródło MCU:** LCSC, 1010 szt. — bez zakupu u dystrybutora.
- [x] **Review przed rysowaniem (2026-11-21)**: rezystory DIR tylko w `mcp-ui`, 1 kΩ między SW17 a resetem, 22 Ω na R27 i SPI ekranu, symbole globalne zasilania w `usb-a`, tabela symboli i części (§6.2). Kwarc zmieniony z 24 na 16 MHz razem z MCU.
- [x] **Gniazdo J11 to Foxconn C2761501** (od 2026-11-23, zamiast C2346). Rysunek w `context/datasheets/C2761501-UB1112C-4K1-4F/`, symbol i footprint z biblioteki JLC-MCP, model `UB1112C-4K1-4F.step`.
- [x] **J9** usunięty (§4.0.1); obrót o 180° i port po lewej stronie zostają jako eksperymenty.
- [x] **Mapa pinów pod wiązki** (§3.5, 2026-11-22); rozmieszczenie w [003](003-schematics.md).
- [ ] **Normy i poziomy ESD z laboratorium** — potwierdzić, że EN 55032 / EN 55035 to właściwy zestaw (001 §6.1).
- [x] **Karta LPC55S6x Rev 2.5, AN13033 Rev 2.2, AN12325 Rev 2.0 w repo** (`context/datasheets/C5194741-LPC55S69JBD100K/`, 2026-11-21).
- [x] **Errata LPC55S6x_ES Rev 2.8** w repo (2026-11-21) — wnioski w §3.
- [ ] **UM11126 (instrukcja LPC55S6x/LPC55S2x/LPC552x)** — wymaga logowania: `https://www.nxp.com/doc/UM11126`. Potrzebna do sterownika hosta USB1 (PTD) i rejestrów IOCON/PINT, nie do schematu.
- [ ] **Symbol i footprint LPC55S69** (§6.2) — do narysowania z tab. 3 i rys. 31–32 karty Rev 2.5.
- [ ] **Pomiary przy bring-upie:** narastanie +3V3 (≥ 0,5 ms; ≥ 2,6 ms jeśli pilot ma pracować poniżej 0 °C), pobór USB1_3V3 z donglem, pobór całego MCU przy 96–150 MHz.
- [x] **USB0 Full-Speed na porcie ładowania** — decyzja 2026-11-22 (§3.6): D+/D− J1 przez D1 do pinów 97/98, CC na D6/D7.
- [x] **Złącze ogniwa i ochrona polaryzacji** — decyzja 2026-11-22 (§1.2, §1.3). Karta FS8205A sprawdzona tego samego dnia.
- [ ] Pakiet do kitu z wtykiem PH (NTC opcjonalny) — wybrać dostawcę, kolejność pinów sprawdzana na każdej partii.
- [ ] UM11126: rezystory szeregowe i pull-up USB0, prąd wstrzykiwania PIO0_22 przy VDD = 0 (§3.6).

### 7.1 Poprawka do 001 — budżet baterii

[001](001-usb-version.md) §5 liczy boost na 90 % sprawności. To jest osiągalne tylko z boostem synchronicznym z PFM (§4.1); z tanim asynchronicznym byłoby 70–75 %. Przy ostrożnych 80 %: 225 mW / 0,8 = 281 mW, czyli **76 mA z ogniwa** zamiast 68 mA. Suma rośnie z ~96 do ~104 mA, czyli z ~11 h na ~10,5 h; z OLED-em z ~9 h na **~8,4 h**. Wciąż powyżej progu 8 h, ale margines jest wąski. Do przeliczenia po pomiarze na rezystorze 0 Ω z §4.1.

**Przeliczenie dla LPC55S69 (2026-11-21).** W budżecie z 001 MCU z PHY to ~28 mA (rdzeń STM32U5 ~14 mA + VDDUSB 13,5–16 mA). LPC55S69 wg karty Rev 2.5: rdzeń 3,4 mA przy 96 MHz, 6,2 mA przy 150 MHz (tab. 16, CoreMark z SRAM, zasilanie 3,0 V przez wbudowaną przetwornicę) + USB1_3V3 1,2 mA typ. (tab. 22) — razem ~5–8 mA, czyli **~20 mA mniej**.

| | STM32U5A5 | LPC55S69 |
|---|---|---|
| Nasłuch (dongle 76 mA przy boost 80 % + MCU/PHY) | ~104 mA → ~10,5 h | ~84 mA → **~13 h** |
| Z OLED-em (+~20 mA) | ~124 mA → ~8,4 h | ~104 mA → **~10,5 h** |
| Próg odcięcia Wi-Fi | ~3,45 V (VDDUSB ≥ 3,12 V) | **~3,35 V** (USB1_3V3 ≥ 3,0 V, §4.1) |

**Uwaga 2026-11-22 ([004](004-pre-review-1.md) §5.3).** Oba wiersze stoją na 45 mA dongla z karty modułu FRX. Próg 8 h z OLED-em to **dongle ≤ ~60 mA średnio z 5 V** (001 §5). PHY USB1: 1,2 mA to „Active mode” bez opisu ruchu, a nadajnik HS jest źródłem ~17,8 mA do terminacji — realnie 5–15 mA więcej. Rdzeń z flash, DMA i USB realnie 8–15 mA zamiast 3,4–6,2 mA.

Wynik dla LPC55 to rachunek z wartości typowych karty, nie pomiar: prąd USB1_3V3 podano bez warunków ruchu, a rdzeń mierzono na CoreMark, nie na stosie USB + Wi-Fi. Margines nad 8 h wynosi jednak ~2,5 h, więc nawet podwojenie poboru MCU utrzymuje wymaganie. Do potwierdzenia pomiarem (§4.1, rezystor 0 Ω).

Pojemność **1100 mAh** w 001 jest poprawna: to użyteczna pojemność pakietu 1200 mAh ładowanego do 4,112 V (`v1a/charging.md`, D2). To nie jest rozjazd z `v1a/components.md` i marginesu nie przybywa.
