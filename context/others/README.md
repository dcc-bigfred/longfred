# context/others — dokumenty pomocnicze (poza kartami części z BOM)

Pełne teksty dokumentów, które posłużyły do decyzji w [002-changes.md](../plans/v1b/002-changes.md), ale nie są kartami części z BOM. Karty części (LPC55S69, TPS61023, TPS2553, STM32U5A5) są w [../datasheets/](../datasheets/). Aktualne 2026-11-22.

Każdy plik ma nagłówek ze źródłem, liczbą stron i SHA-256 PDF-a. Konwersja `pdftotext -layout` — **rysunki i wykresy nie są przeniesione**, tabele bywają rozbite na wiersze. Przy liczbie krytycznej sprawdzić PDF pod linkiem źródłowym. Same PDF-y nie są w workspace (poza tymi w `datasheets/`).

| Plik | Dokument | Po co | Decyzja |
|---|---|---|---|
| [RED-Guide-2014-53-EU-2018-06-05.md](RED-Guide-2014-53-EU-2018-06-05.md) | Przewodnik KE do dyrektywy RED 2014/53/UE (5.06.2018) | Czy ESP32 z wyłączonym Wi-Fi omija RED | §1.6.1, §1.6.3.9 przyp. 20, §1.7: urządzenie nadal jest radiowe, jeśli sprzęt ma radio — wyłączenie w firmware nie wystarcza → bez ESP32 |
| [LPC55S6x-fact-sheet.md](LPC55S6x-fact-sheet.md) | Fact sheet rodziny LPC55S6x (2 s.) | Przegląd, tabela wariantów | MCU wybrany: LPC55S69JBD100K |
| [AN12094-RT1050-power-Rev1.md](AN12094-RT1050-power-Rev1.md) | AN12094 Power consumption i.MX RT1050 | Pobór prądu RT1050 | Odrzucone, patrz niżej |
| [AN12245-RT1060-power.md](AN12245-RT1060-power.md) | AN12245 Power consumption RT1060 | To samo dla RT1060 (jedyny RT z imxrt-usbh HS) | Odrzucone |
| [IMXRT1020CEC-Rev0.md](IMXRT1020CEC-Rev0.md) | Karta i.MX RT1020 | Alternatywa MCU | Odrzucone |
| [IMXRT1050CEC-Rev1-partial.md](IMXRT1050CEC-Rev1-partial.md) | Karta i.MX RT1050 (**częściowa**, 26 s.) | Alternatywa MCU | Odrzucone |
| [MIMXRT1050-1060-HDG-Rev4.md](MIMXRT1050-1060-HDG-Rev4.md) | Hardware Development Guide RT1050/1060 | Zasilanie, DC/DC, layout | Odrzucone; wzór na układ DC/DC |
| [MIMXRT1050-EVK-HUG-Rev2.md](MIMXRT1050-EVK-HUG-Rev2.md) | Hardware User Guide EVK RT1050 | Schemat referencyjny | Odrzucone |
| [HPM5300-DS-Rev0.12-zh.md](HPM5300-DS-Rev0.12-zh.md) | Karta HPM5300 (po chińsku, Rev 0.12) | HPM5321/5361 jako rezerwa | Rezerwa; hpm-hal bez USB host |
| [STM32U59xxx-DS13633-Rev2.md](STM32U59xxx-DS13633-Rev2.md) | Karta STM32U59x/5Ax (386 s.) | Porównanie z U5A5 | Odrzucone (stan 15 szt., 19 USD) |

## Liczby z AN12094 (RT1050-EVK, 3,3 V, tabela 7 – `while(1)` w RAM)

| Tryb | DCDC_IN | VDD_HIGH_IN | Razem |
|---|---|---|---|
| Overdrive 600 MHz | 40,1 mA | 20,5 mA | ~60,6 mA |
| Full-speed 528 MHz | 29,9 mA | 20,4 mA | ~50,3 mA |
| Low-speed 132 MHz | 10,95 mA | 4,6 mA | ~15,6 mA |
| Low-power 24 MHz | 2,03 mA | 0,30 mA | ~2,3 mA |

CoreMark w RAM (tab. 9) przy 528 MHz: DCDC_IN 50 mA + VDD_HIGH_IN 20,4 mA. Dla porównania LPC55S69: rdzeń 3,4 mA @ 96 MHz, 6,2 mA @ 150 MHz (patrz [LPC55S69JBD100K.md](../datasheets/C5194741-LPC55S69JBD100K/LPC55S69JBD100K.md)). Tabele są na EVK, więc zawierają też pobór płytki w danych rails; USB PLL dla HS host dochodzi osobno (w poprzedniej analizie ~30–36 mA → <8 h na baterii).

## Pozostałe dokumenty w innym miejscu workspace

- LPC55S6x: datasheet, errata, AN13033, AN12325, AN12283, CIN-202108001I, CIN-202212017I — [../datasheets/C5194741-LPC55S69JBD100K/](../datasheets/C5194741-LPC55S69JBD100K/) (pełne teksty + nota `LPC55S69JBD100K.md` z tabelą pinów HLQFP100).
- TPS61023 i TPS2553 — noty z pinoutem, tabelami i wzorami w katalogach `C919459-…` i `C55266-…`.
- Brak (wymaga logowania NXP): **UM11126** (instrukcja LPC55S6x) — https://www.nxp.com/doc/UM11126 . Po pobraniu skopiować do `datasheets/C5194741-LPC55S69JBD100K/` i skonwertować `/tmp/pdfmd/pdf2md.py` (rozdział USB1 host jest tam potrzebny do sterownika PTD).
