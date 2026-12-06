# LPC55S69JBD100K

MCU longfred-v1b, **U1** (decyzja 2026-11-21, plan [002-changes.md](../../plans/v1b/002-changes.md) §3). NXP LPC55S69, dwa rdzenie Arm Cortex-M33 do 150 MHz (CPU0 z FPU/DSP/TrustZone, CPU1 bez), 320 KB SRAM, 640 KB flash, USB1 High-Speed z PHY w czipie (host/urządzenie), USB0 Full-Speed, CASPER, PowerQuad, AES-256, SHA, PUF, PRINCE. Obudowa **HLQFP100 14 × 14 mm, raster 0,5 mm, pad termiczny 3,21–3,61 mm** (SOT1570-3). LCSC: [C5194741](https://www.lcsc.com/product-detail/C5194741.html), 3,84 USD, 1010 szt. (2026-11-21).

Ta nota jest z 21 listopada 2026. Zbiera fakty z dokumentów niżej, z numerami tabel i rozdziałów; pełne teksty są w plikach `.md` obok.

## Dokumenty w tym folderze

| PDF | Pełny tekst | Dokument | Źródło |
|---|---|---|---|
| `LPC55S6x-DS-Rev2.5.pdf` | [md](LPC55S6x-DS-Rev2.5.md) | karta LPC55S6x Rev 2.5, 29.08.2024, 135 str. | https://www.nxp.com/docs/en/data-sheet/LPC55S6x.pdf |
| `LPC55S6x_ES-Rev2.8-errata.pdf` | [md](LPC55S6x_ES-Rev2.8-errata.md) | errata Rev 2.8, 19.12.2023, 25 str. | https://www.nxp.com/docs/en/nxp/errata/LPC55S6x_ES.pdf |
| `AN13033-Rev2.2-HW-design-guidelines.pdf` | [md](AN13033-Rev2.2-HW-design-guidelines.md) | Hardware Design Guidelines for LPC55(S)xx, Rev 2.2, 11.06.2025 | https://www.nxp.com/docs/en/application-note/AN13033.pdf |
| `AN12325-Rev2.0-DCDC.pdf` | [md](AN12325-Rev2.0-DCDC.md) | Using the DC-DC feature, Rev 2.0, 17.02.2025 | https://www.nxp.com/docs/en/application-note/AN12325.pdf |
| `AN12283-Rev2-secure-boot.pdf` | [md](AN12283-Rev2-secure-boot.md) | LPC55Sxx Secure Boot, Rev 2, 11/2020 | https://www.nxp.com/docs/en/application-note/AN12283.pdf |
| `CIN-202108001I-VBAT_DCDC-ramp.pdf` | [md](CIN-202108001I-VBAT_DCDC-ramp.md) | NXP CIN: dodanie VBAT_DCDC.1 do errat i kart | https://www.farnell.com/datasheets/3540267.pdf |
| `CIN-202212017I-datasheet-updates.pdf` | [md](CIN-202212017I-datasheet-updates.md) | NXP CIN: aktualizacje kart LPC55S6x/S2x | https://www.farnell.com/datasheets/3902690.pdf |

**Brakuje:** UM11126 (instrukcja LPC55S6x/LPC55S2x/LPC552x, ~1200 str.) — wymaga logowania: https://www.nxp.com/doc/UM11126. Potrzebna do firmware (USB1 host/PTD, IOCON, PINT, SYSCON, PMC), nie do schematu.

## Najważniejsze liczby

| Temat | Wartość | Źródło |
|---|---|---|
| Taktowanie | do 150 MHz (rewizja 1B; 0A do 100 MHz) | karta tab. 14 przypis 2 |
| Taktowanie przy USB HS | ≥ 90 MHz (host i urządzenie) | karta tab. 14 |
| Taktowanie przy USB FS | ≥ 12 MHz | karta tab. 14 |
| VDD, VBAT_DCDC, VBAT_PMU, VDDA | 1,8–3,6 V | karta tab. 14 |
| USB0_3V3, USB1_3V3 | 3,0–3,6 V | karta tab. 14 |
| VDD_PMU (wyjście DC-DC) | 1,0–1,2 V | karta tab. 14 |
| Vrefp | 0,985 V … VDDA | karta tab. 14 |
| ESD | HBM 2000 V, CDM 500 V, wszystkie piny | karta tab. 11 |
| Prąd na pin zasilania | maks. 256 mA (HLQFP100, VFBGA98) | karta tab. 11 |
| Pobór, CoreMark z SRAMX, 3,0 V | 0,9 mA @ 12 MHz; 2,1 @ 48; 2,3 @ 60; 3,4 @ 96; 3,5 @ 100; **6,2 mA @ 150 MHz** (typ.) | karta tab. 16 |
| Pobór, CoreMark z flash | 0,95 @ 12; 2,4 @ 48; 2,6 @ 60; 3,4 @ 96; 3,5 @ 100; 5,9 mA @ 150 MHz | karta tab. 16 |
| Pobór, z temperaturą (typ./maks.) | 96 MHz z SRAM: 3,4/6,5 mA (25 °C), 3,9/6,9 (85 °C), 4,4/7,5 (105 °C) | karta tab. 17 |
| Sleep (CPU0 śpi) | 0,7 mA @ 12 MHz, 2,7 mA @ 96 MHz | karta tab. 19 |
| Deep-sleep, cała SRAM | 110 µA typ. / 135 µA maks. (25 °C, 3,0 V) | karta tab. 20 |
| Power-down, 4 KB SRAM | 3,9 µA typ. / 4,5 µA maks. (25 °C, 3,0 V) | karta tab. 20 |
| USB1 PHY (USB1_3V3) | **1,2 mA typ.**, tryb aktywny | karta tab. 22 |
| VBUS USB1 w power-down | 6 µA | karta tab. 22 |
| ADC | 16-bit, do 1 Msps; VDDA 0,2 mA w spoczynku, 0,7 mA przy konwersji (tryb niskiego poboru) | karta §1, tab. 21 |
| Opór termiczny HLQFP100 | Rth(j-a) i Rth(j-c) — karta tab. 12 (JESD51-9, 2s2p) | karta tab. 12 |
| Narastanie VBAT_DCDC | ≥ 0,5 ms (0…105 °C), ≥ 2,6 ms (−40 °C) | errata VBAT_DCDC.1; karta §11.1 tab. 25; AN13033 §10 |

## Zasilanie

- **Rdzeń zasila wbudowana przetwornica DC-DC obniżająca** (karta §2: „Operating from internal DC-DC converter”). Nie ma trybu z zewnętrznym zasilaniem rdzenia.
- Piny przetwornicy w HLQFP100 (AN12325 tab. 1): VBAT_DCDC 49, 50; VBAT_PMU 51; VDD_PMU 39; FB 45; LX 48; VSS_DCDC 46, 47. Przy przetwornicy VDD_PMU i FB są zwarte na płytce.
- Elementy zewnętrzne (AN12325 rys. 1, tab. 2–3):

| Element | Min | Typ | Maks | Uwagi |
|---|---|---|---|---|
| C1 (wyjście, VDD_PMU) | 10 µF | 22 µF X5R/X7R | 47 µF | < 10 µF — za duże tętnienie dla wewnętrznego LDO; > 22 µF — więcej szumu prądowego |
| C2 (wejście VBAT_DCDC) | 10 µF | 22 µF | 47 µF | |
| C3 | 80 nF | 100 nF | 120 nF | |
| C4 | 38,7 pF | 47 pF C0G | 56,2 pF | |
| L1 | 3,7 µH | 4,7 µH | 5,6 µH | I_sat min. 350 mA, zalecane ≥ 500 mA |

- Layout (AN12325 §3.4): ścieżki do dławika grube i krótkie; masy C2, C3, C4, padów DC-DC i C1 na **jednej płaszczyźnie, bez przelotek i mostków** (rys. 2).
- Odsprzęganie (AN13033 §3.2, tab. 6), HLQFP100: VDD — 10 µF na domenę + 100 nF na pin; USB0_3V3, USB1_3V3 — 10 µF + 100 nF; VDDA, VREFP — 10 µF + 100 nF; VBAT_PMU/VBAT_DCDC i VDD_PMU — 22 µF + 100 nF + 47 pF. VSS, VSSA, VREFN zwarte do GND przy obudowie.
- Piny VDD (HLQFP100): 15, 25, 44, 63, 69, 75, 84, 95, 100. VDDA 16, VREFP 17, VREFN 18, VSSA 19. Pad termiczny = VSS.
- **Narastanie zasilania** (errata VBAT_DCDC.1, obie rewizje): przy szybszym narastaniu układ „might not always start-up”; AN13033 §10 dodaje „and may damage the device”. Obejścia w krzemie brak. Rozwiązania z AN13033: §10.1 — LDO/DC-DC z soft-startem (pin SS); §10.2 — PMOS z kondensatorem i rezystorem, typowo C1 = 1 µF X7R, R1 = 50 kΩ, PMOS „SI2323 or similar”, opcjonalnie dioda do szybkiego rozładowania (rys. 17–18). Forum NXP: przy niespełnieniu wymagania odzyskanie = wyłączenie i włączenie zasilania.
- **Kolejność zasilań** (karta tab. 4 i AN13033 §9.2): nieużywane USBn_3V3, VREFP, VDDA podłączyć do VBAT_DCDC; nieużywany USB1_VBUS można zostawić niepodłączony.

## Zegary

- Kwarc główny 16–32 MHz (karta §2: „16 MHz to 32 MHz”; AN13033 §4.1: „16 MHz or 32 MHz”); obejście zewnętrznym zegarem do 24 MHz. **Do ISP przez USB HS wymagany kwarc 16 MHz** (karta tab. 3, opis XTAL32M_N/P). Piny XTAL32M_N 28, XTAL32M_P 29. Wejście kwarcu na poziomie ~1,1–1,2 V (karta tab. 14 w Rev 1.6).
- **Wewnętrzna bateria kondensatorów obciążenia** dla kwarcu 32 MHz i 32 kHz — AN13033 §4.1: kondensatory zewnętrzne można pominąć, zalecane footprinty DNP.
- RTC 32,768 kHz: XTAL32K_P 52, XTAL32K_N 53; nieużywany — XTAL32K_P do GND, XTAL32K_N wolny (karta tab. 4).
- Wewnętrzne: FRO 96 MHz (±2 %), FRO 12 MHz, FRO 1 MHz (±15 %), FRO 32 kHz; PLL0, PLL1. Errata PLL.1: bitowi LOCK nie wierzyć — czekać (500 µs + 400/Fref).
- Layout kwarcu: AN13033 §4.2.1 i §4.4 (kwarc tuż przy pinach, masa pod spodem, brak ścieżek pod kwarcem).

## Start, ISP, debug

- Wybór startu: **PIO0_5 (ISP0) przy resecie** — wysoki: start z flash, a przy braku poprawnego obrazu ISP wg DEFAULT_ISP_MODE; **niski: ISP** (AN13033 §5.1, tab. 8). PIO0_5 ma domyślnie włączony pull-up (karta §6.1).
- Piny ISP (AN13033 tab. 9): UART — FC0_TXD PIO0_30, FC0_RXD PIO0_29; I²C, SPI3, HS_SPI; USB0 — USB0_VBUS PIO0_22; USB1 — dedykowane piny.
- SWD: SWCLK PIO0_11 (domyślnie pull-down), SWDIO PIO0_12 (domyślnie pull-up), SWO PIO0_10 lub PIO0_8 (funkcja 6 / 4). JTAG (TRST, TCK, TMS, TDI, TDO) na PIO0_2…PIO0_6 tylko w trybie boundary scan — nie do debugowania (karta §6.1).
- Reset: RESETN pin 32, filtr szpilek 3–20 ns (tab. 3 przypis 5).
- Po resecie pull-upy/pull-downy wyłączone na wszystkich pinach poza PIO0_2, PIO0_5, PIO0_11, PIO0_12, PIO0_13, PIO0_14 (karta §6.1).
- Bezpieczny start, klucze PUF, PRINCE: AN12283.

## USB

- **USB1 High-Speed**: host i urządzenie, PHY w czipie. Piny HLQFP100: USB1_VSS 33, USB1_DP 34, USB1_DM 35, USB1_VBUS 36, USB1_VSS 37, USB1_3V3 38.
- Host USB1: rejestry zgodne z EHCI, dwa porty, przełączanie zasilania per port (karta §7.26.2.2). Transfery przez **PTD — Proprietary Transfer Descriptor** (errata USB.7), nie przez standardowe qH/qTD.
- USB1_VBUS: „5 V tolerant pin regardless if the VDD supply is present or not”, maks. 5,5 V; progi: VBUS_valid 4,192–5,5 V, Votg_sess_valid 0,8–4,0 V (karta tab. 47, §13.6).
- Funkcje pomocnicze USB1 na GPIO: USB1_OVERCURRENTN (PIO1_1 f7, PIO1_30 f4), USB1_PORTPWRN (PIO1_2 f7, PIO1_29 f4), USB1_FRAME (PIO1_29 f5), USB1_LEDN (PIO1_30 f5).
- **USB0 Full-Speed**: host (OHCI) i urządzenie, praca bez kwarcu w trybie urządzenia (biblioteka kalibracji FRO, TN00063). Piny: USB0_3V3 96, USB0_DP 97, USB0_DM 98, USB0_VSS 99; USB0_VBUS na PIO0_22 (f7) albo PIO1_11 (f4). Uwaga z karty §13.5 (rozwiązania USB FS): USB0_VBUS tylko 5 V tolerant przy obecnym VDD (skrócenie żywotności przy 5 V bez VDD).
- Errata USB: USB.1 — host HS nie obsługuje urządzeń Low-Speed (obejście: hub albo USB0); USB.2 — PHY nie usypia się w suspend (tylko 0A); USB.3 — automatyczna regulacja FRO od USB nie działa przez kilka hubów; USB.4–USB.6 — tryb urządzenia HS; USB.7 — host HS: tylko jedna transakcja na mikroramkę.

## Peryferia komunikacyjne

- 8 Flexcomm (FC0–FC7): każdy USART, SPI albo I²C (I²S na wybranych). SPI na FC0–FC7: master do **32 Mbit/s** (karta §11.11, tab. 36). **FC8 = HS_SPI**: master do **50 Mbit/s** (karta §11.12, tab. 37). Oba przy CL = 10 pF i SLEW = fast.
- I²C Fast-mode Plus: prawdziwe piny open-drain PIO0_13 (FC1_CTS_SDA_SSEL0) i PIO0_14 (FC1_RTS_SCL_SSEL1); bez zasilania nie obciążają magistrali (karta tab. 3 przypis 3).
- HS_SPI: SCK PIO1_2 (f6), MISO PIO1_3 (f6), MOSI PIO0_26 (f9), SSEL0 PIO0_20 (f8), SSEL1 PIO1_1 (f5), SSEL2 PIO1_12 (f5), SSEL3 PIO1_26 (f5).
- **Brak** OCTOSPI/FlexSPI (brak wykonywania kodu z zewnętrznej flash), **brak** QEI.

## Przerwania i wybudzanie

- PINT: 8 kanałów z dowolnego pinu; GINT: przerwania grupowe.
- Piny wybudzania z deep power-down: **PIO0_28, PIO1_1, PIO1_30** (karta §6.1, tab. 3). Krótki impuls niski ≥ 50 ns wybudza.
- Errata GPIO.1 (tylko 0A): szpilka niska ~200 µs na PIO0_28, PIO1_1, PIO1_18, PIO1_30 przy narastaniu VDD.

## Rewizje krzemu

| Rewizja | Taktowanie | Błędy tylko tej rewizji |
|---|---|---|
| 0A | do 100 MHz | VDD.1 (min. VDD 1,85 V), USB.2, GPIO.1, ROM.6 |
| 1B | do 150 MHz | — |

Kupować 1B i sprawdzić oznaczenie.

## Errata — pełna lista punktów (Rev 2.8)

Funkcjonalne (tab. 1): ROM.1–ROM.5, CMP.1, ROM.6, VDD.1, USB.1, USB.2, USB.3, USB.4, ADC.1, ADC.2, ADC.3, GPIO.1, I2S.1, AES.1, Powerquad.1, Powerquad.2, WAKEIO.1, USB.5, USB.6, USB.7, DM-AP.1, VBAT_DCDC.1, ROM.8, ROM.9, PLL.1, ROM.13. Odchylenia AC/DC (tab. 2) i uwagi (§5): ISP.1 (runBootloader API), ROM.7, ROM.10, ROM.11, ROM.12. Pełny opis każdego punktu: [errata md](LPC55S6x_ES-Rev2.8-errata.md).

## Przypisanie w LongFred v1b

Zob. 002 §3.5 (wersja 2026-11-22, piny pogrupowane bokami obudowy pod wiązki z 003 §1.1). Skrót: I²C PIO0_13/14 (71/72) z CHG_INT PIO0_24 (70) i MCP_INTA PIO1_28 (73); ekran FC3 (PIO0_6 SCK, PIO0_3 MOSI) i GPIO 85–91; flash U2 HS_SPI na 59–62 (CS = PIO1_1, HS_SPI_SSEL1); ADC: CC1 PIO0_15 (22, ADC0_2), VBAT PIO0_31 (23, ADC0_3), CC2 PIO1_8 (24, ADC0_4); EStop PIO1_4 (1); enkoder PIO0_1/PIO0_17/PIO1_7 (7–9); UART/ISP PIO0_30/29; ISP0 PIO0_5; SWD PIO0_11/12, SWO PIO0_10; port rozszerzeń: EN PIO1_29 (80), OC PIO1_30 (65, USB1_OVERCURRENTN).

## Tabela pinów GPIO, HLQFP100

Z karty Rev 2.5 tab. 3, wygenerowane automatycznie z tekstu karty. Kolumna „Funkcje” to numer funkcji IOCON i nazwa; funkcja 0 to zawsze GPIO; funkcje zarezerwowane pominięte. Kolumna „Analogowe/specjalne” — funkcje wybierane bitami DIGIMODE/ANAMODE albo stałe (ADC, komparator, WAKEUP).

| Pin | GPIO | Analogowe/specjalne | Funkcje |
|---|---|---|---|
| 1 | PIO1_4 |  | 1: FC0_SCK; 3: CTIMER2_MAT1; 4: SCT0_OUT0; 5: FREQME_GPIO_CLK_A |
| 2 | PIO1_13 |  | 2: FC6_RXD_SDA_MOSI_DATA; 3: CTIMER_INP6; 4: USB0_OVERCURRENTN; 5: USB0_FRAME; 7: SD0_CARD_DET_N |
| 3 | PIO1_24 |  | 1: FC2_RXD_SDA_MOSI_DATA; 2: SCT0_OUT1; 5: FC3_SSEL3; 7: PLU_OUT6 |
| 4 | PIO1_20 |  | 1: FC7_RTS_SCL_SSEL1; 3: CTIMER_INP14; 5: FC4_TXD_SCL_MISO_WS; 7: PLU_OUT2 |
| 5 | PIO1_6 |  | 1: FC0_TXD_SCL_MISO_WS; 3: CTIMER2_MAT1; 4: SCT0_GPI3 |
| 6 | PIO0_7 |  | 1: FC3_RTS_SCL_SSEL1; 2: SD0_CLK; 3: FC5_SCK; 4: FC1_SCK |
| 7 | PIO0_1 |  | 2: FC3_CTS_SDA_SSEL0; 3: CTIMER_INP0; 4: SCT0_GPI1; 6: SD1_CLK; 7: CMP0_OUT |
| 8 | PIO0_17 |  | 1: FC4_SSEL2; 2: SD0_CARD_DET_N; 3: SCT0_GPI7; 4: SCT0_OUT0; 8: SD0_CARD_INT_N; 9: PLU_INPUT2 |
| 9 | PIO1_7 |  | 1: FC0_RTS_SCL_SSEL1; 3: CTIMER2_MAT2; 4: SCT0_GPI4 |
| 10 | PIO1_9 | ADC0_12 | 2: FC1_SCK; 3: CTIMER_INP4; 4: SCT0_OUT2; 5: FC4_CTS_SDA_SSEL0 |
| 11 | PIO1_0 | ADC0_11 | 1: FC0_RTS_SCL_SSEL1; 3: CTIMER_INP2; 4: SCT0_GPI4; 9: PLU_OUT3 |
| 12 | PIO0_12 | ADC0_10 | 1: FC3_TXD_SCL_MISO_WS; 2: SD1_BACKEND_PWR; 3: FREQME_GPIO_CLK_B; 4: SCT0_GPI7; 5: SD0_POW_EN; 6: SWDIO; 7: FC6_TXD_SCL_MISO_WS |
| 13 | PIO0_11 | ADC0_9 | 1: FC6_RXD_SDA_MOSI_DATA; 2: CTIMER2_MAT2; 3: FREQME_GPIO_CLK_A; 6: SWCLK |
| 14 | PIO0_16 | ADC0_8 | 1: FC4_TXD_SCL_MISO_WS; 2: CLKOUT; 3: CTIMER_INP4 |
| 20 | PIO0_23 | ADC0_0 | 1: MCLK; 2: CTIMER1_MAT2; 3: CTIMER3_MAT3; 4: SCT0_OUT4; 5: FC0_CTS_SDA_SSEL0 |
| 21 | PIO0_10 | ADC0_1 | 1: FC6_SCK; 2: CTIMER_INP10; 3: CTIMER2_MAT0; 4: FC1_TXD_SCL_MISO_WS; 5: SCT0_OUT2; 6: SWO |
| 22 | PIO0_15 | ADC0_2 | 1: FC6_CTS_SDA_SSEL0; 2: UTICK_CAP2; 3: CTIMER_INP16; 4: SCT0_OUT2; 5: SD0_WR_PRT |
| 23 | PIO0_31 | ADC0_3 | 1: FC0_CTS_SDA_SSEL0; 3: CTIMER0_MAT1; 4: SCT0_OUT3 |
| 24 | PIO1_8 | ADC0_4 | 1: FC0_CTS_SDA_SSEL0; 2: SD0_CLK; 4: SCT0_OUT1; 5: FC4_SSEL2 |
| 26 | PIO0_8 |  | 1: FC3_SSEL3; 2: SD0_CMD; 3: FC5_RXD_SDA_MOSI_DATA; 4: SWO |
| 27 | PIO0_27 |  | 1: FC2_TXD_SCL_MISO_WS; 3: CTIMER3_MAT2; 4: SCT0_OUT6; 7: FC7_RXD_SDA_MOSI_DATA; 9: PLU_OUT0 |
| 30 | PIO1_21 |  | 1: FC7_CTS_SDA_SSEL0; 3: CTIMER3_MAT2; 5: FC4_RXD_SDA_MOSI_DATA; 7: PLU_OUT3 |
| 31 | PIO1_5 |  | 1: FC0_RXD_SDA_MOSI_DATA; 3: CTIMER2_MAT0; 4: SCT0_GPI0 |
| 40 | PIO1_10 |  | 2: FC1_RXD_SDA_MOSI_DATA; 3: CTIMER1_MAT0; 4: SCT0_OUT3 |
| 41 | PIO1_22 |  | 2: SD0_CMD; 3: CTIMER2_MAT3; 4: SCT0_GPI5; 5: FC4_SSEL3; 7: PLU_OUT4 |
| 42 | PIO1_23 |  | 1: FC2_SCK; 2: SCT0_OUT0; 5: FC3_SSEL2; 7: PLU_OUT5 |
| 43 | PIO1_17 |  | 3: FC6_RTS_SCL_SSEL1; 4: SCT0_OUT4; 7: SD1_CARD_INT_N; 9: SD1_CARD_DET_N |
| 54 | PIO0_0 | ACMP0_A | 2: FC3_SCK; 3: CTIMER0_MAT0; 4: SCT0_GPI0; 6: SD1_CARD_INT_N |
| 55 | PIO0_9 | ACMP0_B | 1: FC3_SSEL2; 2: SD0_POW_EN; 3: FC5_TXD_SCL_MISO_WS |
| 56 | PIO0_18 | ACMP0_C | 1: FC4_CTS_SDA_SSEL0; 2: SD0_WR_PRT; 3: CTIMER1_MAT0; 4: SCT0_OUT1; 9: PLU_INPUT3 |
| 57 | PIO1_14 | ACMP0_D | 2: UTICK_CAP2; 3: CTIMER1_MAT2; 4: FC5_CTS_SDA_SSEL0; 5: USB0_LEDN; 7: SD1_CMD |
| 58 | PIO1_19 | ACMPVREF | 2: SCT0_OUT7; 3: CTIMER3_MAT1; 4: SCT0_GPI7; 5: FC4_SCK; 7: PLU_OUT1 |
| 59 | PIO1_1 | WAKEUP | 1: FC3_RXD_SDA_MOSI_DATA; 3: CTIMER_INP3; 4: SCT0_GPI5; 5: HS_SPI_SSEL1; 7: USB1_OVERCURRENTN; 9: PLU_OUT4 |
| 60 | PIO0_26 |  | 1: FC2_RXD_SDA_MOSI_DATA; 2: CLKOUT; 3: CTIMER_INP14; 4: SCT0_OUT5; 7: USB0_IDVALUE; 8: FC0_SCK; 9: HS_SPI_MOSI |
| 61 | PIO1_2 |  | 3: CTIMER0_MAT3; 4: SCT0_GPI6; 6: HS_SPI_SCK; 7: USB1_PORTPWRN; 9: PLU_OUT5 |
| 62 | PIO1_3 |  | 4: SCT0_OUT4; 6: HS_SPI_MISO; 7: USB0_PORTPWRN; 9: PLU_OUT6 |
| 64 | PIO1_18 |  | 1: SD1_POW_EN; 4: SCT0_OUT5; 7: PLU_OUT0 |
| 65 | PIO1_30 | WAKEUP | 1: FC7_TXD_SCL_MISO_WS; 3: SCT0_GPI7; 4: USB1_OVERCURRENTN; 5: USB1_LEDN; 7: PLU_INPUT1 |
| 66 | PIO0_28 | WAKEUP | 1: FC0_SCK; 2: SD1_CMD; 3: CTIMER_INP11; 4: SCT0_OUT7; 7: USB0_OVERCURRENTN; 9: PLU_OUT1 |
| 67 | PIO1_12 |  | 2: FC6_SCK; 3: CTIMER1_MAT1; 4: USB0_PORTPWRN; 5: HS_SPI_SSEL2 |
| 68 | PIO1_26 |  | 1: FC2_CTS_SDA_SSEL0; 2: SCT0_OUT3; 3: CTIMER_INP3; 4: UTICK_CAP1; 5: HS_SPI_SSEL3; 7: PLU_INPUT5 |
| 70 | PIO0_24 |  | 1: FC0_RXD_SDA_MOSI_DATA; 3: CTIMER_INP8; 4: SCT0_GPI0 |
| 71 | PIO0_13 |  | 1: FC1_CTS_SDA_SSEL0; 2: UTICK_CAP0; 3: CTIMER_INP0; 4: SCT0_GPI0; 5: FC1_RXD_SDA_MOSI_DATA; 9: PLU_INPUT0 |
| 72 | PIO0_14 |  | 1: FC1_RTS_SCL_SSEL1; 2: UTICK_CAP1; 3: CTIMER_INP1; 4: SCT0_GPI1; 6: FC1_TXD_SCL_MISO_WS; 9: PLU_INPUT1 |
| 73 | PIO1_28 |  | 1: FC7_SCK; 3: CTIMER_INP2; 7: PLU_INPUT3 |
| 74 | PIO0_20 |  | 1: FC3_CTS_SDA_SSEL0; 2: CTIMER1_MAT1; 3: CTIMER_INP15; 4: SCT0_GPI2; 7: FC7_RXD_SDA_MOSI_DATA; 8: HS_SPI_SSEL0; 9: PLU_INPUT5 |
| 76 | PIO0_21 |  | 1: FC3_RTS_SCL_SSEL1; 2: UTICK_CAP3; 3: CTIMER3_MAT3; 4: SCT0_GPI3; 7: FC7_SCK; 9: PLU_CLKIN |
| 77 | PIO1_25 |  | 1: FC2_TXD_SCL_MISO_WS; 2: SCT0_OUT2; 4: UTICK_CAP0; 7: PLU_CLKIN |
| 78 | PIO0_22 |  | 1: FC6_TXD_SCL_MISO_WS; 2: UTICK_CAP1; 3: CTIMER_INP15; 4: SCT0_OUT3; 7: USB0_VBUS; 9: PLU_OUT7 |
| 79 | PIO0_25 |  | 1: FC0_TXD_SCL_MISO_WS; 3: CTIMER_INP9; 4: SCT0_GPI1 |
| 80 | PIO1_29 |  | 1: FC7_RXD_SDA_MOSI_DATA; 3: SCT0_GPI6; 4: USB1_PORTPWRN; 5: USB1_FRAME; 7: PLU_INPUT2 |
| 81 | PIO0_2 |  | 1: FC3_TXD_SCL_MISO_WS; 2: CTIMER_INP1; 3: SCT0_OUT0; 4: SCT0_GPI2 |
| 82 | PIO1_15 |  | 2: UTICK_CAP3; 3: CTIMER_INP7; 4: FC5_RTS_SCL_SSEL1; 5: FC4_RTS_SCL_SSEL1 |
| 83 | PIO0_3 |  | 1: FC3_RXD_SDA_MOSI_DATA; 2: CTIMER0_MAT1; 3: SCT0_OUT1; 4: SCT0_GPI3 |
| 85 | PIO1_27 |  | 1: FC2_RTS_SCL_SSEL1; 3: CTIMER0_MAT3; 4: CLKOUT; 7: PLU_INPUT4 |
| 86 | PIO0_4 |  | 2: FC4_SCK; 3: CTIMER_INP12; 4: SCT0_GPI4; 8: FC3_CTS_SDA_SSEL0 |
| 87 | PIO1_16 |  | 2: FC6_TXD_SCL_MISO_WS; 3: CTIMER1_MAT3; 4: SD0_CMD |
| 88 | PIO0_5 |  | 2: FC4_RXD_SDA_MOSI_DATA; 3: CTIMER3_MAT0; 4: SCT0_GPI5; 8: FC3_RTS_SCL_SSEL1; 9: MCLK |
| 89 | PIO0_6 |  | 1: FC3_SCK; 2: CTIMER_INP13; 3: CTIMER4_MAT0; 4: SCT0_GPI6 |
| 90 | PIO0_19 |  | 1: FC4_RTS_SCL_SSEL1; 2: UTICK_CAP0; 3: CTIMER0_MAT2; 4: SCT0_OUT2; 7: FC7_TXD_SCL_MISO_WS; 9: PLU_INPUT4 |
| 91 | PIO1_31 | ACMP0_A, ACMP0_B, ACMP0_C, ACMP0_D, ACMP0_E, ACMPVREF | 1: MCLK; 2: SD1_CLK; 3: CTIMER0_MAT2; 4: SCT0_OUT6; 7: PLU_INPUT0 |
| 92 | PIO0_29 |  | 1: FC0_RXD_SDA_MOSI_DATA; 3: CTIMER2_MAT3; 4: SCT0_OUT8; 7: CMP0_OUT; 9: PLU_OUT2 |
| 93 | PIO1_11 |  | 2: FC1_TXD_SCL_MISO_WS; 3: CTIMER_INP5; 4: USB0_VBUS |
| 94 | PIO0_30 |  | 1: FC0_TXD_SCL_MISO_WS; 3: CTIMER0_MAT0; 4: SCT0_OUT9 |

Piny niebędące GPIO (HLQFP100): USB1_VSS 33, 37; USB1_DP 34; USB1_DM 35; USB1_VBUS 36; USB1_3V3 38; VDD_PMU 39; FB 45; VSS_DCDC 46, 47; LX 48; VBAT_DCDC 49, 50; VBAT_PMU 51; XTAL32K_P 52; XTAL32K_N 53; XTAL32M_N 28; XTAL32M_P 29; RESETN 32; VDD 15, 25, 44, 63, 69, 75, 84, 95, 100; VDDA 16; VREFP 17; VREFN 18; VSSA 19; USB0_3V3 96; USB0_DP 97; USB0_DM 98; USB0_VSS 99; pad termiczny VSS.
