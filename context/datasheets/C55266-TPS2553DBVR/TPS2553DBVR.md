# TPS2553DBVR

Klucz zasilania portu USB z regulowanym ograniczeniem prądu, TI. Na longfred-v1b to **klucz VBUS portu rozszerzeń** w arkuszu `usb-a` (plan [002-changes.md](../../plans/v1b/002-changes.md) §4.1): wyjście boosta przez FB2 → TPS2553 → `/USB_A_5V`. LCSC: [C55266](https://www.lcsc.com/product-detail/C55266.html), 0,556 USD, 43 777 szt. (2026-11-21). Obudowa SOT-23-6 (DBV).

- Karta: `TPS2553-SLVS841G.pdf` — SLVS841G, listopad 2008, rew. październik 2026, 43 str., wspólna dla TPS2552/TPS2552-1/TPS2553/TPS2553-1/TPS25530-1. Pełny tekst: [TPS2553-SLVS841G.md](TPS2553-SLVS841G.md). Źródło: https://www.ti.com/lit/ds/symlink/tps2553.pdf

Ta nota jest z 21 listopada 2026.

## Warianty (tab. 4-1)

| Układ | EN | Reakcja na przeciążenie | Szybkie rozładowanie wyjścia (QOD) |
|---|---|---|---|
| TPS2552 | aktywne niskim | auto-retry | nie |
| TPS2552-1 | aktywne niskim | zatrzaśnięcie | nie |
| **TPS2553** | **aktywne wysokim** | **auto-retry** | **nie** |
| TPS2553-1 | aktywne wysokim | zatrzaśnięcie | nie |
| TPS25530-1 | aktywne wysokim | zatrzaśnięcie | tak (33 Ω) |

## Piny DBV (rys. 5-1)

| Pin | Nazwa | Funkcja |
|---|---|---|
| 1 | IN | wejście; ≥ 100 nF ceramiki blisko IN–GND |
| 2 | GND | masa |
| 3 | EN | włączenie (TPS2553: wysoki = włączony) |
| 4 | FAULT | open-drain, aktywny niskim: przeciążenie, przegrzanie, napięcie wsteczne |
| 5 | ILIM | rezystor R_ILIM do GND, zalecane 15–232 kΩ (TPS25530-1: 10–232 kΩ) |
| 6 | OUT | wyjście |

## Wartości graniczne i zalecane

| Parametr | Wartość | Źródło |
|---|---|---|
| IN, OUT, EN, ILIM, FAULT | −0,3…7 V | tab. 6.1 |
| Prąd FAULT (ciągły) | 0…25 mA maks.; zalecane ≤ 10 mA | tab. 6.1, 6.3 |
| ESD | HBM / CDM wg tab. 6.2; **IEC 61000-4-2 ±8 kV kontakt, ±15 kV powietrze** (wyjście) | tab. 6.2 |
| VIN | 2,5–6,5 V | tab. 6.3 |
| VEN | 0–6,5 V; VIH ≥ 1,1 V; VIL ≤ 0,66 V | tab. 6.3 |
| Prąd ciągły | do 1,5 A (DBV) | §1 |
| TJ | −40…125 °C | |

## Parametry elektryczne (tab. 6.5)

| Parametr | Min | Typ | Maks |
|---|---|---|---|
| rDS(on), DBV, 25 °C | — | 85 mΩ | 95 mΩ |
| rDS(on), DBV, −40…125 °C | — | — | 135 mΩ |
| Czas narastania wyjścia (CL 1 µF, RL 100 Ω), VIN 6,5 V / 2,5 V | — | 1,1 / 0,7 ms | 1,5 / 1 ms |
| Czas opadania | 0,2 ms | — | 0,5 ms |
| t_on / t_off | — | — | 3 / 3 ms |
| Próg EN | 0,66 V | — | 1,1 V |
| Prąd EN | −0,5 µA | — | 0,5 µA |
| I_OS przy R_ILIM 15 kΩ | 1610 mA | 1700 mA | 1800 mA |
| I_OS przy R_ILIM 20 kΩ | 1200 mA | 1295 mA | 1375 mA |
| I_OS przy R_ILIM 49,9 kΩ | 475 mA | 520 mA | 565 mA |
| I_OS przy R_ILIM 210 kΩ | 110 mA | 130 mA | 150 mA |
| I_OS przy ILIM zwartym do IN | 50 mA | 75 mA | 100 mA |
| Czas reakcji na zwarcie | — | 2 µs | — |
| Próg napięcia wstecznego (VOUT − VIN) | 95 mV | 135 mV | 190 mV |
| Czas do wyłączenia przy napięciu wstecznym | 3 ms | 5 ms | 7 ms |
| Prąd zasilania — wyłączony | — | 0,1 µA | 1 µA |
| **Prąd zasilania — włączony** (R_ILIM 20 / 210 kΩ) | — | 120 / 100 µA | 150 / 130 µA |
| Prąd wsteczny (VOUT 6,5 V, VIN 0 V) | — | 0,01 µA | 1 µA |
| UVLO IN, narastanie | — | 2,35 V | 2,45 V (histereza 25 mV) |
| FAULT VOL przy 1 mA | — | — | 180 mV |
| FAULT deglitch, przeciążenie | 3 ms | 7,5 ms | 11 ms |
| FAULT deglitch, napięcie wsteczne | 2 ms | 4 ms | 7 ms |
| Wyłączenie termiczne | 155 °C (w ograniczaniu prądu 135 °C, histereza 10 °C) | | |

## Ustawianie progu (§9.2.1.1, równ. 1–3)

```
IOS_max [mA] = 22980 / R_ILIM^0.94      (R_ILIM w kΩ)
IOS_nom [mA] = 23950 / R_ILIM^0.977
IOS_min [mA] = 25230 / R_ILIM^1.016
```

| R_ILIM | IOS min | IOS typ | IOS maks |
|---|---|---|---|
| 40,2 kΩ | 592 mA | 649 mA | 713 mA |
| **43,2 kΩ (LongFred)** | **550 mA** | **605 mA** | **667 mA** |

Przykłady z karty: 23,7 kΩ → min. 1 A, maks. 1172 mA; 59 kΩ → maks. 500 mA, min. 400,6 mA.

## Termika (tab. 6.4)

DBV: RθJA 182,6 °C/W, RθJB 29,4 °C/W. Straty: `PD = rDS(on) × IOUT²` (równ. 10), `TJ = PD × θJA + TA` (równ. 11). Przy 0,67 A i 135 mΩ: ~60 mW, ~11 °C przyrostu.

## USB (§9.3)

- Port hosta/hubu z zasilaniem własnym: 4,75–5,25 V na porcie, ograniczenie prądu i zgłaszanie przeciążenia do kontrolera USB.
- Urządzenie zasilane z magistrali: < 100 mA przy włączeniu, do 500 mA po enumeracji; przy obciążeniu większym niż 44 Ω ∥ 10 µF przy starcie wymagane ograniczanie prądu udarowego.

## Layout (§9.4.1)

- 100 nF przy IN–GND, krótkie połączenie.
- Przy dużych skokach prądu na wyjściu: duży kondensator + 100 nF na OUT.
- R_ILIM jak najbliżej pinu ILIM (dokładność progu).
- PowerPAD (tylko DRV) do masy szeroko i krótko.
