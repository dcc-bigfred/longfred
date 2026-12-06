# TPS61023DRLR

Przetwornica podwyższająca (boost), synchroniczna, TI. Na longfred-v1b to **boost portu rozszerzeń** w arkuszu `usb-a` (plan [002-changes.md](../../plans/v1b/002-changes.md) §4.1): `/SYS` → 5,06 V → FB2 → klucz TPS2553 → gniazdo USB-A dongla. LCSC: [C919459](https://www.lcsc.com/product-detail/C919459.html), 0,233 USD, 139 591 szt. (2026-11-21). Obudowa SOT-563 (DRL), 6 pinów.

- Karta: `TPS61023-SLVSF14B.pdf` — SLVSF14B, wrzesień 2019, rew. sierpień 2020, 28 str. Pełny tekst: [TPS61023-SLVSF14B.md](TPS61023-SLVSF14B.md). Źródło: https://www.ti.com/lit/ds/symlink/tps61023.pdf

Ta nota jest z 21 listopada 2026.

## Piny (rys. 5-1, widok z góry)

| Pin | Nazwa | Funkcja |
|---|---|---|
| 1 | FB | sprzężenie zwrotne, dzielnik z VOUT |
| 2 | EN | wysoki = praca, niski = wyłączenie (true disconnect) |
| 3 | VIN | zasilanie |
| 4 | GND | masa |
| 5 | SW | węzeł przełączający (dren dolnego, źródło górnego MOSFET) |
| 6 | VOUT | wyjście |

## Wartości graniczne i zalecane (tab. 6.1, 6.3)

| Parametr | Wartość |
|---|---|
| VIN, EN, FB, SW, VOUT — maks. bezwzględne | −0,3…7 V |
| SW — szpilki | do 8 V przez 10 ns, do 9 V przez 1 ns |
| ESD | HBM ±2000 V, CDM ±500 V |
| VIN pracy | 0,5–5,5 V (start ≥ 1,8 V; UVLO narastanie 1,7/1,8 V, opadanie 0,4/0,5 V) |
| VOUT | 2,2–5,5 V |
| L efektywne | 0,37–2,9 µH (nom. 1,0) |
| C_IN efektywne | ≥ 1,0 µF (nom. 4,7) |
| C_OUT efektywne | 4–1000 µF (nom. 10) |
| TJ | −40…125 °C |

## Parametry elektryczne (tab. 6.5; VIN 3,6 V, VOUT 5,0 V, TJ 25 °C typ.)

| Parametr | Min | Typ | Maks |
|---|---|---|---|
| Iq z VIN (bez przełączania, do 85 °C) | — | 0,9 µA | 3,0 µA |
| Iq z VOUT | — | 20 µA | 30 µA |
| Prąd wyłączenia (VIN + SW) | — | 0,1 µA | 0,2 µA |
| VREF (PWM) | 580 mV | 595 mV | 610 mV |
| VREF (PFM) | 585 mV | 601 mV | — |
| OVP VOUT narastanie | 5,5 V | 5,7 V | 6,0 V (histereza 0,1 V) |
| Upływ FB | — | 4 nA | 20 nA |
| Upływ VOUT przy wyłączeniu (VIN 0 V, VOUT 5,5 V) | — | 1 µA | 3 µA |
| Soft-start (VIN 2,5 V, COUT 10 µF, bez obciążenia) | — | 700 µs | — |
| Rds(on) górny / dolny | — | 68 / 47 mΩ | — |
| f_SW (PWM) | — | 1,0 MHz (VIN 3,6 V); 0,5 MHz (VIN 1,0 V) | — |
| t_ON min / t_OFF min | 40 ns | 96 / 80 ns | 130 / 120 ns |
| Limit prądu (dolina) | 2,7 A | 3,7 A | — |
| Prąd ładowania wstępnego (VOUT < 0,4 V) | 200 mA | 350 mA | — |
| EN wysoki | — | — | 1,2 V |
| EN niski | 0,35 V | 0,42 V | 0,45 V |
| Wyłączenie termiczne | — | 150 °C (histereza 20 °C) | — |

## Zachowanie (§7.3)

- Lekkie obciążenie: auto-PFM (power-save), wysoka sprawność w całym zakresie.
- Start: najpierw ładowanie wyjścia stałym prądem ~350 mA do 0,4 V, potem wyjście jak rezystor 2 Ω do VIN, potem przełączanie i soft-start (§7.3.2).
- EN < 0,4 V: wyłączenie, **wyjście odłączone od wejścia** („true disconnection”).
- Ochrona przed zwarciem wyjścia, OVP, wyłączenie termiczne.

## Termika (tab. 6.4)

RθJA 142,7 °C/W (standard), 91,4 °C/W (EVM, 4 warstwy, 2 oz); RθJB 31 °C/W.

## Projekt (§8.2)

- Dzielnik FB: `R1 = (VOUT / VREF − 1) × R2`, R2 < 300 kΩ (równ. 4). Przykład z karty: R1 = 732 kΩ, R2 = 100 kΩ → 5 V. **LongFred: 750 kΩ / 100 kΩ → 5,06 V.**
- Dławik: liczyć szczyt prądu z równań 5–7 z tolerancją −30 % i niską sprawnością; tętnienie ≲ 40 % prądu średniego. Przykłady z karty: XEL4030-102ME, 74438357010, HBME042A-1R0MS-99 (1 µH, 4 × 4 mm, I_sat 7–9,6 A — dobrane pod 1,5 A wyjścia). **LongFred: WPN252010H1R0MT (C97029), I_sat 3,1 A**, bo klucz USB tnie przy ≤ 0,67 A.
- C_OUT: `COUT ≥ IOUT × DMAX / (fSW × VRIPPLE)` (równ. 8); X5R/X7R z zapasem napięcia (DC bias zjada > 50 %). Schemat aplikacyjny: C_IN 10 µF, C_OUT 2 × 22 µF.

## Layout (§10.1)

- Minimalna długość i powierzchnia ścieżek na SW; płaszczyzna masy pod układem.
- C_IN blisko VIN **i** GND.
- Najbardziej krytyczna pętla: dolny FET → górny FET → C_OUT → masa dolnego FET (zbocza ns) — C_OUT blisko VOUT i GND.
- Duże pola miedzi na pinach dla odprowadzania ciepła.
