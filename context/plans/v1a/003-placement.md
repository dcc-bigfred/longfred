# 003 — Rozmieszczenie i wymiarowanie (longfred-v1)

> **⚠ ARCHIWALNY SNAPSHOT ETAPU 003. Nie używać jako źródła prawdy o placemencie.**
>
> Ten dokument opisuje *wstępną propozycję* rozmieszczenia, liczoną z bounding boxa wiFred
> 124 × 35 mm. Realna płytka ma **119 × 35 mm** i inne pozycje kluczowych elementów.
> Aktualny stan: [005-pcb-to-production.md](005-pcb-to-production.md) + [current.md](current.md).
>
> Rozjazdy wobec archiwalnego `longfred-v1.kicad_pcb` (sprawdzone 2026-09-19). Bieżący projekt to `longfred-v1a`; jego `.kicad_pcb` jest pusty:
>
> | Element | tutaj | realne PCB |
> |---------|-------|------------|
> | Obrys | 124 × 35 | **119 × 35** |
> | EC11 (SW15) | 107,0 / 17,5 | **106,50 / 10,25** |
> | Kierunek (SW16) | 86,0 / 17,5 | **111,50 / 4,50** |
> | H1 | 13,3 / 6,8 | **14,00 / 3,00** |
> | H4 | 110,7 / 28,2 | **110,70 / 30,50** |
> | H2, H3 | w tabeli | **nie istnieją** (decyzja 005 §1c) |
> | H5 (tuleja MTS-102) | brak | **94,00 / 17,50** |
>
> Przeliczenie `x_local = x_wifred − 86,5` z sekcji 1 było liczone dla boxa 124 mm
> i **już nie obowiązuje**. Szczegóły: [review.md](review.md) §3.

Wymagania: [001](001-requirements.md). SBOM: [002](002-sbom.md).  
Projekt KiCad: [../longfred-v1a/](../longfred-v1a/).

## 1. Układ współrzędnych

Nowa płytka ma origin **(0, 0)** w lewym górnym narożniku bounding boxa (KiCad: +X w prawo, +Y w dół).

Przeliczenie z `wfred_rev6.kicad_pcb`:

```
x_local = x_wifred − 86,5
y_local = y_wifred − 87,5
```

Bounding box wiFred: 86,5–210,5 × 87,5–122,5 → **124 × 35 mm**.

## 2. Obrys

Docelowo 1:1 z wiFred (narożniki R=5,5 mm + wcięcie enkodera + dwa wycięcia Ø 6 mm przy 92,8/115,7 i 204,2/94,3 w raw).

Na etapie 003 MCP `add_board_outline` kładzie **prostokąt 124×35 mm** (narzędzie nie rysuje łuków). Wcięcie i R=5,5 dodać w etapie layoutu (KiCad GUI / IPC).

Otwory M3 NPTH Ø 3,2 (już w PCB):

| Ref | x_wifred | y_wifred | x_local | y_local |
|-----|----------|----------|---------|---------|
| H1 | 99,8 | 94,3 | 13,3 | 6,8 |
| H2 | 99,8 | 115,7 | 13,3 | 28,2 |
| H3 | 197,2 | 94,3 | 110,7 | 6,8 |
| H4 | 197,2 | 115,7 | 110,7 | 28,2 |

## 3. Kotwice z wiFred (nie ruszać)

| Strefa | Ref wiFred | x_local | y_local | Uwaga |
|--------|------------|---------|---------|-------|
| USB-C (zamiast micro USB) | J101 | ~2,0 | 17,5 | lewa krawędź, środek wysokości |
| EC11 | RV201 | **107,0** | **17,5** | `193,5 / 105` |
| Kierunek | SW216 | **86,0** | **17,5** | `172,5 / 105` |
| EStop | SW204 | **90,25** | **28,25** | `176,75 / 115,75` |
| Shift1 | SW215 | **83,75** | **6,75** | `170,25 / 94,25` (było SHIFT żółty) |

## 4. Siatka F0–F8 z wiFred

Tact 6×6, raster ~10 mm, strona lica (w wiFred B.Cu). Dwa rzędy + dwa „górne” F3/F6:

| Funkcja | Ref wiFred | x_local | y_local |
|---------|------------|---------|---------|
| F7 | SW203 | 45,25 | 25,25 |
| F8 | SW208 | 45,25 | 15,25 |
| F6 | SW214 | 48,75 | 9,75 |
| F4 | SW202 | 55,25 | 25,25 |
| F5 | SW207 | 55,25 | 15,25 |
| F3 | SW213 | 58,75 | 9,75 |
| F1 | SW201 | 65,25 | 25,25 |
| F2 | SW206 | 65,25 | 15,25 |
| F0 | SW205 | 75,25 | 15,25 |

## 5. Nowe elementy (propozycja 003)

| Strefa | x_local | y_local | Keepout / gabaryt |
|--------|---------|---------|-------------------|
| Joystick 10×10 | 24,0 | 17,5 | 12×12 mm courtyard; raster pinów 3 mm |
| Menu | 24,0 | 8,0 | tact 6×6 przy joysticku |
| Back | 24,0 | 27,0 | tact 6×6 przy joysticku |
| Shift2 | 83,75 | 28,25 | lustrzane Shift1, obok EStop |
| E-ink GDEM0097T61 | środek ~107, 8 | — | obrys **30,0 × 14,15 mm**, dłuższy bok wzdłuż X, **nad enkoderem** |
| OLED 0,91" (opcja) | ten sam keepout | — | moduł ~**38 × 12 mm**; keepout wspólny **38 × 15 mm** nad enkoderem |
| J_DISP 1×10 2,54 mm | ~90, 8 | oś wzdłuż X | THT, pin 1 = GND od strony środka płytki. OLED wpinany w 1–4. Długość listwy ~23 mm. **Bez FPC 0,5 mm** |
| ESP32-C6 + flash | ~32, 20 | — | strona elektroniki (odwrotna do lica przycisków) |
| u.FL | 20, 6 | — | krawędź górna; keepout RF ≥ 5 mm **tylko mechaniczny** — masa pod linią 50 Ω **zostaje**, patrz niżej |
| MCP23017 ×2 | pod siatką F / środek | — | **SSOP-28 5,3 × 10,2 mm**, strona elektroniki (było SOIC-28W 7,5 × 17,9) |
| JST 1,25 | ~12, 32 | — | krawędź dolna, kabel do ogniwa w obudowie |
| Złącze kołyski | przy ścieżce VBAT+, nie przy RF | — | 2-pin |

Ogniwo 103665 (~65 × 36 × 10 mm) **nie mieści się na 35 mm szerokości** — leży w obudowie za/obok PCB.

## 6. Szkic (lico, USB z lewej, enkoder z prawej)

```
0                         62                        124
+------+-----------------------------------------------+ 0
| RF   |     F6  F3          S1     | DISP keepout 38x15 |
| u.FL |  F8 F5 F2 F0               | J_DISP 1x10       | 8
|USB   |  MENU   F7 F4 F1     DIR   |      EC11       | 17.5
| JOY  |  Fkeys                     | ESTOP  S2       | 28
|      |  BACK              JST     |                 |
+------+-----------------------------------------------+ 35
 H1                H2                      H3      H4
(13.3,6.8)    (13.3,28.2)            (110.7,6.8) (110.7,28.2)
```

## 7. Warstwy i strony

| Strona | Zawartość |
|--------|-----------|
| Lico (B.Cu w konwencji wiFred) | 14 tact, joystick SHOU HAN (footprint `longfred:SW_5way_SH_10x10x9-6P` jest natywnie F.Cu — na licu **odbity**, bo drążek jest po stronie przycisków), EC11, dźwignia kierunku, wyświetlacz klejony nad enkoderem, `J_DISP` |
| Elektronika (F.Cu) | ESP32-C6, flash, kwarc, u.FL, LDO, **USB4105 top-mount** (czoło na lewej krawędzi, nie odbijać na B.Cu), MCP×2, passives |
| Wewnętrzne (docelowo 4L) | In1 GND, In2 3V3/GND — **ustawić w KiCad Board Setup**. `add_layer` MCP (2026-09) wstawia tokeny w `gr_line` i psuje plik; nie używać. |

USB D+/D−: para 90 Ω, krótko do U1. Strefa RF z dala od USB i JST.

> **⚠ Poprawka: „bez GND pod anteną” NIE dotyczy u.FL.**
>
> Reguła Espressifa o usunięciu masy pod anteną dotyczy anteny **PCB / modułowej** —
> obszaru, w którym promieniuje sama miedź. Przy u.FL antena jest **poza płytką**;
> na płytce zostaje linia transmisyjna 50 Ω do złącza, która **wymaga ciągłej
> płaszczyzny odniesienia**. Wycięcie masy pod nią albo obok niej rozjedzie impedancję
> i wprowadzi straty odbiciowe.
>
> Keepout wokół u.FL ma być **mechaniczny/sygnałowy**: bez obcych footprintów, bez ścieżek
> i przelotek obcych sieci. Masa (In1.Cu oraz koplanarna na F.Cu) **zostaje**, plus via
> fencing wzdłuż linii RF.
>
> Potwierdzenie z drugiej strony: w *KiCad Like a Pro* autor rysuje keepout anteny
> z **odznaczonym** „keep out zone fills”
> (`knowledge-sources/kicad-like-a-pro/04-esp32-clone.md:585`) — więc nawet dla anteny
> modułowej nie wycina miedzi, tylko zabrania footprintów, ścieżek i przelotek.
>
> Szczegóły: [review.md](review.md) §2.

## 8. Stan pliku KiCad

Bieżąca płytka to [longfred-v1a.kicad_pcb](../longfred-v1a/longfred-v1a/longfred-v1a.kicad_pcb) i jest pusta. Następny krok: Board Setup i Update PCB from Schematic, opisane w [005](005-pcb-to-production.md).

Plik [longfred-v1.kicad_pcb](../longfred-v1/longfred-v1.kicad_pcb) to archiwum etapu 003 (obrys 0,0–124,35, otwory H1–H4, brak footprintów UI). Nie importować go do v1a.
