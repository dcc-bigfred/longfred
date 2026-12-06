# v1b-001 — Silnik wibracyjny

Plan dodatku do longfred-v1a. Nie jest jeszcze na schemacie ani na PCB.
Silnik: [Mini silnik wibracyjny 10×2,7 mm, 3 V](https://botland.com.pl/silniki-wibracyjne/17920-mini-silnik-wibracyjny-10x27mm-3v-5904422300142.html) (Botland DNG-17920). Na biegu jałowym 80 mA przy 3 V. Przy zatrzymanym wirniku prąd jest wyższy.

## Decyzja

Silnik jest poza płytką, na dwóch przewodach. Pin U6 tylko go włącza. Prąd silnika idzie z `+3V3` przez MOSFET.

Pin MCP23017 daje około 25 mA. 80 mA wprost z GPIO spali port. Wolny jest port B układu U6 (piny 1–8, GPB0–GPB7). Sterowanie: **U6.1 (GPB0)**. U6.28 (GPA7) zostaje wolny — errata Microchip, nie używać jako wejścia.

Szyna płytki to 3,3 V, silnik jest opisany jako 3,0 V. Takie silniczki zwykle to znoszą. LDO NCV8177 jest znamionowany na 500 mA (ogranicznik prądu od 510 mA). 80 mA silnika obok szczytu Wi-Fi około 350 mA mieści się w tym limicie, z zapasem około 70 mA do prądu znamionowego.

## Schemat

```
+3V3 ── J7.1 ── silnik ── J7.2 ── dren Q1
                              │
                             D3 (katoda przy +3V3)
                              │
U6.1 GPB0 ── R43 100Ω ── bramka Q1
źródło Q1 ── GND
C25 100 nF od +3V3 do GND przy J7
```

| Oznaczenie | Element | Połączenie |
|---|---|---|
| J7 | złącze 2-pin JST GH, ten sam footprint co J3 | J7.1 = `+3V3`, J7.2 = dren Q1 |
| Q1 | MOSFET N, 2N7002, SOT-23 | bramka z R43, źródło do GND, dren do J7.2 |
| R43 | 100 Ω, 0402 | U6.1 → bramka Q1 |
| D3 | 1N4148, SOD-123 | anoda przy drenie Q1, katoda przy `+3V3` |
| C25 | 100 nF, 0402, X7R | przy J7, od `+3V3` do GND |

Na v1a nie ma Q1 ani D3 (stare elementy ścieżki ładowania wypadły razem z TP4065). Te oznaczenia są wolne. Sieć bramki: lokalna, bez etykiety globalnej, chyba że firmware ma ją widzieć w netliście — wtedy `/VIB_EN`.

U6.1 dziś jest NC ([schematics.md](schematics.md), port B nieużywany). Po zmianie pin jest wyjściem.

## Firmware

Po resecie MCP23017 ma wszystkie piny jako wejścia bez pull-upu. GPB0 ustawić jako wyjście w stanie niskim przy starcie, zanim ktokolwiek dotknie rejestru. Stan wysoki włącza silnik.

## Placement

J7 przy krawędzi, przewód do silnika w obudowie. Q1, R43, D3 i C25 przy J7, nie przy torze RF. Ścieżka `+3V3` do J7 szerokości klasy `3V3` (0,4 mm). Pętla prądu silnika (J7 → Q1 → GND) krótka, z przelotką do płaszczyzny GND przy źródle Q1.
