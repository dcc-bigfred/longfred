# 005 — Kolejność elementów na sieciach (rezystory, diody, kondensatory)

Data: 2026-11-24, warstwy zaktualizowane pod 6 warstw 2026-12-03 ([007](007-six-layers.md)), port rozszerzeń po [008](008-usb-a-power-rtl-dongles.md) 2026-12-03 (R65 33 kΩ, L6 4 × 4 mm, C70 220 µF, C78). Wejście: [002-changes.md](002-changes.md) (oznaczenia, wartości), [003-schematics.md](003-schematics.md) (strefy, odległości). Oznaczenia nowych elementów są propozycją z 003 — po adnotacji KiCad liczy się rola. **D8** (klampa BAT54WS na `/TS`) nie miała numeru w 002 — nadany tutaj. Nazwy sieci i oznaczenia zgodne ze schematem KiCad z 2026-11-24 (002 §6.3).

Kolumna „Kolejność” to porządek elementów **wzdłuż ścieżki**, od strony podanej jako pierwsza. `→` znaczy „następny po drodze”, `‖` — „w tym samym miejscu, obok siebie”. Odległości są w 003 §2.

## Zasady

| Zasada | Kolejność | Dlaczego |
|---|---|---|
| Linia z zewnątrz (złącze, metal pod palcem) | złącze → klampa ESD → ferryt/rezystor → kondensator → układ | Wyładowanie ma trafić do masy przy złączu, zanim dojdzie do czegokolwiek. Rezystor dalej ogranicza resztkę prądu do diody ochronnej układu |
| Rezystor ochronny wejścia | **przy układzie**, który chroni | Ogranicza prąd do diody ochronnej pinu; ścieżka od przycisku to strona „brudna” |
| Filtr RC wejścia | … → R → C → pin (C najbliżej pinu) | Filtr działa przy odbiorniku i zbiera też to, co linia złapała po drodze |
| Rezystor szeregowy wyjścia (22 Ω) | pin nadajnika → R → linia | Tłumi zbocze u źródła; dalej od pinu nie działa |
| Odsprzęganie | pin → najmniejszy C → większy C → przelotka GND | Mały kondensator zwiera najwyższe częstotliwości — ma najkrótszą pętlę |
| Dzielnik do ADC | linia niskoimpedancyjna (długo) → R górny → węzeł (R dolny ‖ C) → pin | Węzeł wysokoimpedancyjny łapie zakłócenia — ma być krótki, przy ADC |
| Przetwornica | C wejściowy → układ → dławik → C wyjściowy, wszystko na jednej warstwie | Pętla prądu impulsowego jak najmniejsza, bez przelotek w niej |
| Pull-up / pull-down | przy pinie, którego stan ustala | Pin ma określony stan, zanim linia dojdzie do reszty |

## Port ładowania J1

| Sieć | Kolejność | Dlaczego |
|---|---|---|
| `/VBUS` (wejście ładowarki) | J1.VBUS → D1.5 ‖ 100 nF → FB1 → C1 100 nF → C2 1 µF (≤ 1 mm od U3.24) → U3.24 VBUS / U3.1 VAC | Klampa przy złączu; ferryt odcina szum bucka od kabla, C1 domyka filtr po stronie ładowarki, C2 to kondensator wejściowy U3 przy pinie. 100 nF przy D1.5 — dopisać, jeśli nie ma (002 §5.1) |
| `/VBUS` → ADC (detekcja USB0) | odczep `/VBUS` → długa ścieżka → R70 100 kΩ → węzeł ‖ R71 150 kΩ do GND → PIO0_22 (pin 78) | Długo idzie niskoimpedancyjny `/VBUS`; węzeł dzielnika ≤ 3 mm od pinu |
| CC1 | J1.CC1 → D6 → R1 5,1 kΩ do GND → długa ścieżka → R40 10 kΩ → C68 1 nF → pin 22 | D6 przy złączu; Rd przy złączu (definiuje CC dla źródła); R40 + C68 to filtr przy ADC |
| CC2 | J1.CC2 → D7 → R2 5,1 kΩ do GND → długa ścieżka → R41 10 kΩ → C69 1 nF → pin 24 | Jak CC1 |
| USB0 D+ | J1.A6 + J1.B6 (zwarte przy złączu) → D1 (kanał 1–6) → para ~75 mm → R3 0 Ω → pin 97 | Klampa przy złączu, para bez odgałęzień; R3 przy MCU (miejsce na 22–33 Ω) |
| USB0 D− | J1.A7 + J1.B7 → D1 (kanał 3–4) → para → R4 0 Ω → pin 98 | Jak D+ |
| Obudowa J1 | zaczepy → ≥ 2 przelotki GND na zaczep, przy krawędzi | Wyładowanie z kabla bezpośrednio do masy |

## Ogniwo i ładowarka

| Sieć | Kolejność | Dlaczego |
|---|---|---|
| `/BAT_CELL` | J2.1 ‖ J12.1 → C3 10 µF → U3.13/14 BAT; odczep R68 1 MΩ → bramki Q6; odczep do R7 (dzielnik ADC, długo do MCU) | C3 po stronie ładowarki, przy pinach BAT. Ścieżka szeroka (do ~1,75 A przy R65 33 kΩ, wcześniej ~1,3 A) |
| `/BAT_N` (minus ogniwa) | J2.2 ‖ J12.2 → Q6A.S (pin 1) ‖ R69 100 kΩ → Q7.G | Q6 ≤ 10 mm od złączy; pętla `/BAT_N` → Q6 → GND krótka i szeroka |
| Dren wspólny Q6 / GND | Q6B.S (pin 3) → pole GND → przelotki | Cały prąd ogniwa wraca tędy |
| `/BATP_G` (bramki Q6) | R68 → Q6.G1/G2 (piny 6, 4) ‖ Q7.D | Bramka i detektor obok siebie; węzeł wysokoimpedancyjny (1 MΩ) krótki |
| `/BAT_NTC` → `/TS` | J2.3 ‖ J12.3 / RT3 → JP5 → RT1 9,31 kΩ (do REGN) ‖ RT2 442 kΩ (do GND) → D8 BAT54WS (katoda na `/TS`) → U3.11 TS | Dzielnik TS przy U3, klampa tuż przy pinie, który chroni; RT3 przy J2, żeby mierzyć ogniwo, a nie przetwornice |
| `/PMID` | U3.23 → C21 22 µF (≤ 1 mm) → GND przy GND U3 | Pętla wejściowa bucka bez przelotek |
| `/SW` (węzeł bucka) | U3.19/20 → L4 ‖ C24 47 nF → U3.21 BTST | Węzeł SW najkrótszy; C24 między SW a BTST tuż przy pinach |
| `/SYS` | L4.2 → C22 ‖ C25 22 µF → U3.15/16 → R64 0 Ω → boost (§ niżej); → J3 kołyska | Kondensatory z masą przy masie U3/C21; od nich startuje szeroka ścieżka do boosta |
| `/REGN` | U3.22 → C23 4,7 µF → RT1, R36 (PSEL), D2 | C23 przy pinie; reszta korzysta z REGN dalej |
| `/STAT` | U3.4 → R6 2,2 kΩ → D2 (katoda) | Kolejność dowolna elektrycznie; R przy U3 ogranicza prąd, gdyby linia diody zebrała ESD z otworu LED |
| `/CHG_INT` | U3.7 ‖ R38 10 kΩ → wiązka W3 → pin 70 | Pull-up przy źródle open-drain |

## Szyna 3,3 V

| Sieć | Kolejność | Dlaczego |
|---|---|---|
| `/VIN_LDO` | J3 → C4 4,7 µF → U4.4 IN | Kondensator wejściowy przy pinie LDO |
| `/3V3_LDO` | U4.1 OUT → C56 4,7 µF (≤ 2 mm) → Q5.S | Stabilność LDO wymaga C przy OUT, przed PMOS |
| Bramka Q5 | Q5.G → C12 1 µF (do S) ‖ R61 47 kΩ (do GND) ‖ D5 BAT54WS | Węzeł bramki mały i z dala od `/SYS` i L4 — przesłuch daje szpilki na +3V3 |
| +3V3 | Q5.D → C5 10 µF → przelotki na płaszczyznę In2 | Początek szyny; dalej każdy układ ma własne odsprzęganie |

## MCU U1 — zasilanie

| Sieć | Kolejność | Dlaczego |
|---|---|---|
| VDD (×9) | pin 15/25/44/63/69/75/84/95/100 → 100 nF (C6, C10, C39–C45) → przelotka GND; C65 10 µF ≤ 5 mm od U1 | 100 nF ≤ 1 mm od każdego pinu |
| VBAT_DCDC / VBAT_PMU | piny 49–51 → C48 47 pF C0G → C47 100 nF → C46 22 µF → GND do VSS_DCDC 46/47 | Najmniejszy najbliżej; masy na jednej warstwie bez przelotek (AN12325 §3.4) |
| `/LX` | pin 48 → L5 4,7 µH (≤ 2 mm) | Węzeł impulsowy najkrótszy; pod L5 tylko GND |
| `/VDD_PMU` | L5.2 → C49 22 µF → pin 45 FB ‖ pin 39 VDD_PMU | C49 zamyka pętlę przetwornicy; jego masa do VSS_DCDC bez przelotek |
| `/VDDA` (VDDA + VREFP) | +3V3 → FB3 → C50 10 µF → C17 100 nF (≤ 1 mm) → pin 16 VDDA ‖ pin 17 VREFP → C51 100 nF (≤ 1 mm); piny 18 VREFN i 19 VSSA wprost do GND przy pinach | Ferryt najpierw, za nim duży C, potem mały przy każdym pinie. **C17 jest dziś na +3V3 (zostało po ESP32) — przepiąć na `/VDDA`**, inaczej 100 nF stoi przed ferrytem i VDDA zostaje bez odsprzęgania |
| `/USB1_3V3` | +3V3 → FB4 0 Ω → C52 10 µF → C53 100 nF → pin 38 | Jak VDDA; po stronie odwrotnej do L5 |
| USB0_3V3 | pin 96 → C54 100 nF | — |
| XTAL32K_P | pin 52 → GND przy pinie | Nieużywany RTC |

## MCU U1 — sygnały

| Sieć | Kolejność | Dlaczego |
|---|---|---|
| XTAL32M_N/P | piny 28/29 → Y1 (≤ 5 mm) ‖ C7/C8 (DNP, przy Y1) | Pętla oscylatora krótka i symetryczna, masa pod spodem, nic pod kwarcem |
| RESETN (`/RST_SW` → `/EN`) | SW17 → `/RST_SW` → R56 1 kΩ (przy SW17) → `/EN` długa linia (In3, 007 §4) → R19 10 kΩ ‖ C11 100 nF (≤ 2 mm) → pin 32; TC2030 NRST wprost na pin | R56 przy przycisku: prąd ESD nie wchodzi w długą linię. C11 przy pinie filtruje to, co linia złapała |
| ISP | pin 88 → R20 10 kΩ → TP3 | Pull-up przy pinie |
| `/VBAT_ADC` | `/BAT_CELL` (długo) → R7 442 kΩ → węzeł ‖ R8 160 kΩ ‖ C13 100 nF → pin 23 | Węzeł 117 kΩ ≤ 3 mm od ADC |
| `/SW_ESTOP` → `/ESTOP_MCU` | SW12 → [gałąź: RN2 przy U5.8, `SW_ESTOP_IO`] → długa linia → R42 10 kΩ (pull-up) → R60 1 kΩ → `/ESTOP_MCU`: C55 10 nF → pin 1 | R + C przy pinie MCU; gałąź do U5 ma własny rezystor przy U5 |
| `/ENC_A`, `/ENC_B`, `/ENC_SW` | SW15 ‖ J7 → długa linia → R33/R34/R35 1 kΩ → C18/C19/C20 10 nF → piny 9/8/7 | RC przy odbiorniku; obudowa enkodera osobno do GND przez pady `MP` |
| I²C SDA/SCL | R17/R18 2,2 kΩ ≤ 10 mm od pinów 71/72; magistrala: U3, U5 ← U1 → U6, J10, J5 | Jedna para pull-upów w środku magistrali |
| `/MCP_INTA` | U5.1 ‖ U6.1 → R22 10 kΩ → pin 73 | Pull-up open-drain; linia z wiązką I²C |
| SWD | piny 12/13/21 → J14 TC2030 (≤ 10 mm) | Bez elementów |
| UART | piny 94/92 → TP1/TP2 | Bez elementów |

## Flash U2 (HS SPI)

| Sieć | Kolejność | Dlaczego |
|---|---|---|
| SCK | pin 61 → R27 22 Ω (≤ 2 mm) → U2.6 | Tłumienie zbocza u źródła |
| CS / MOSI / MISO | pin 59 → R23 0 Ω → U2.1; pin 60 → R28 0 Ω → U2.5; U2.2 → R24 0 Ω → pin 62 | 0 Ω przy MCU — miejsce na zmianę wartości |
| VCC U2 | U2.8 → C9 100 nF (≤ 1 mm) | — |
| /WP, /HOLD | U2.3 → R57 10 kΩ; U2.7 → R29 10 kΩ (przy U2) | Pull-up przy pinie |

## Wyświetlacz

| Sieć | Kolejność | Dlaczego |
|---|---|---|
| `/EPD_SCK`, `/EPD_MOSI` | pin 89/83 (`/EPD_SCK_MCU`, `/EPD_MOSI_MCU`) → R58/R59 22 Ω (≤ 2 mm) → rozejście: w lewo J5, w prawo JP2/JP3 → J10 | Rezystor w punkcie rozejścia, przy nadajniku |
| `/EPD_CS`, `/EPD_RST` | pin 86/91 → J5 / J10, R44/R45 10 kΩ przy J10 | Pull-up przy wyświetlaczu (stan przy niezaprogramowanym MCU) |
| Pompa VCC i odsprzęganie J10 | pin J10 → C29–C36, R43 (każdy ≤ 5 mm od swojego pinu, wg v1a `oled.md`) | VCC ~7 V krótko, nie obok +3V3 |

## Przyciski, joystick, dźwignia

| Sieć | Kolejność | Dlaczego |
|---|---|---|
| Przyciski SW1–SW11, SW13, SW14 | przycisk (`SW_*`) → długa linia → RN1–RN4 1 kΩ (≤ 3 mm od pinów) → `SW_*_IO` → U5 | Rezystor przy układzie; TCA9555 ma wewnętrzny pull-up |
| Joystick J6 (5 linii) | J6 (`JOY_*`) → linia B.Cu → RN5 (U, D, L, R), RN6 (OK) 1 kΩ → `JOY_*_IO` → U6 | Jak przyciski |
| DIR_FWD / DIR_REV | J8 → C66/C67 1 nF (≤ 2 mm od J8) → linia → RN6 1 kΩ → `DIR_*_IO` → U6 | C przy wejściu kabla (kabel = antena), R przy układzie |
| VCC U5 / U6 | U5 → C26 100 nF; U6 → C27 100 nF (≤ 1 mm) | — |

## Port rozszerzeń (arkusz `usb-a`)

| Sieć | Kolejność | Dlaczego |
|---|---|---|
| Wejście boosta | `/SYS` → R64 0 Ω 0805 → C57 10 µF (≤ 1 mm od VIN–GND) → U9.VIN ‖ L6 → U9.SW | Pętla gorąca VIN-C–L–SW–GND jak najmniejsza, bez przelotek; R64 przed C57 (pomiar prądu wejściowego) |
| Wyjście boosta | U9.VOUT → C58 ‖ C59 22 µF (≤ 2 mm) → FB2 → przelotki na pas In2 | Pętla wyjściowa krótka; za FB2 linia niesie tylko DC |
| FB boosta | U9.VOUT → R62 750 kΩ ‖ C78 220 pF (DNP, C_FF) → węzeł ‖ R63 100 kΩ → U9.FB | Węzeł FB przy pinie, po stronie odwrotnej do L6; C78 tuż przy R62, ta sama para padów sieci |
| `USB_A_EN` | pin 80 → R67 100 kΩ do GND (przy U9) → U9.EN; gałąź W6 → U10.EN | Pull-down przy boostcie: wszystko wyłączone w resecie |
| Wejście klucza | pas In2 → C61 10 µF → C60 100 nF (≤ 2 mm) → U10.IN | Lokalne źródło dla udaru przy wpinaniu dongla, mały C najbliżej pinu |
| ILIM | U10.ILIM → R65 33 kΩ (≤ 2 mm) → GND | Szum na węźle ILIM zmienia próg |
| FAULT | U10.FAULT → R66 47 kΩ (przy U10) → wiązka W6 → pin 65 | Pull-up przy źródle open-drain |
| `/USB_A_5V` | J11.1 VBUS → D4.5 ‖ C64 100 nF → C70 220 µF D6,3 (+ przy VBUS) → C62 ‖ C63 22 µF → U10.OUT; odczep przy gnieździe → pin 36 | Klampa i mały C przy złączu, duże C między złączem a kluczem |
| USB1 D+/D− | pin 34/35 → para ~75 mm (W1) → D4 (pady w linii, bez odgałęzień) → J11.3/2 | Klampa przy gnieździe, nie przy MCU; bez rezystorów (terminacja w PHY) |
| Obudowa J11 | piny 5/6 → przelotki GND przy każdym zaczepie | Pierwszy punkt dotyku przy wkładaniu dongla |

## Szerokości ścieżek

Stackup 6 warstw (002 §5.5, [007](007-six-layers.md) §2, od 2026-12-03; wcześniej JLC04161H-3313): **miedź zewnętrzna 35 µm** (F.Cu, B.Cu), **wewnętrzna 15,2 µm** (In1–In4), stackup JLC06161H-3313. Role: In1 GND, In2 zasilanie (bez sygnałów), In3 sygnały wolne, In4 GND. Reguły płytki: minimum 0,15 mm, odstęp 0,15 mm, przelotka 0,3/0,6 mm. Szerokości policzone z IPC-2221 dla przyrostu temperatury 10 °C i zaokrąglone w górę z zapasem na spadek napięcia [ANALIZA]. „Pole” znaczy wypełnienie miedzią zamiast ścieżki.

Prądy maksymalne: wejście ładowarki do 1,5 A (IINDPM, v1a `charging.md` D7); `/SYS` przy ładowaniu z pełnym obciążeniem do ~1,8 A; ogniwo do ~1,75 A ciągle (klucz portu w trybie stałoprądowym przy R65 33 kΩ, 002 §4.1, 008 §2.6; wcześniej ~1,3 A) i do 0,96 A ładowania; port rozszerzeń do 0,86 A (wcześniej 0,67 A).

| Sieć | Prąd maks. | Szerokość | Warstwa | Klasa KiCad | Dlaczego |
|---|---|---|---|---|---|
| `/VBUS`, `/VBUS_FILT` (J1 → D1 → FB1 → U3) | 1,5 A | **0,8 mm** | F.Cu | VBUS (jest) | IPC: 0,8 mm × 35 µm ≈ 2,0 A przy +10 °C. Krótko, przy krawędzi |
| `/PMID` | 1,5 A | **1,0 mm / pole** | F.Cu | Power_HI | Pętla wejściowa bucka — szeroko i krótko, niska indukcyjność ważniejsza niż prąd |
| `/SW` (U3 → L4) | ~2 A szczyt | **pole ≥ 1,0 mm, jak najmniejsze** | F.Cu | Power_HI | Węzeł impulsowy: szeroki dla prądu, ale mały powierzchniowo, bo promieniuje |
| `/SYS` (L4 → C22/C25 → R64, J3) | 1,8 A | **1,0 mm** | F.Cu | Power_HI | IPC: 1,8 A wymaga ≥ 0,67 mm; 1,0 mm × 30 mm ≈ 15 mΩ → ~26 mV przy 1,8 A |
| `/BAT_CELL` (J2/J12 → C3 → U3.BAT) | 1,75 A | **1,0 mm** | F.Cu | Power_HI | IPC: ≥ ~0,7 mm przy 1,75 A (≥ 0,45 mm przy dawnym 1,3 A); szerzej, bo spadek na tej ścieżce obniża próg odcięcia Wi-Fi |
| `/BAT_N` i GND Q6B (J2.2 → Q6 → GND) | 1,75 A | **1,0 mm / pole pod Q6** | F.Cu | Power_HI | Cały prąd ogniwa; pole odprowadza ~0,1–0,2 W z Q6 (008 §2.6) |
| `/BAT_NTC`, `/TS`, `/BATP_G` | µA | 0,2 mm | dowolna | Default | Sygnały |
| `/REGN`, `/BTST`, `/STAT` | < 50 mA | 0,3 mm | F.Cu | Default | Krótkie, przy U3 |
| `/VIN_LDO` (J3 → U4, → J10 pompa) | ~0,2 A | **0,8 mm** | In2 przy dolnej krawędzi (v1a `oled.md`) | Power (jest) | Długa (~150 mm w pliku z 2026-12-01), miedź 15,2 µm: 0,8 mm × 150 mm ≈ 0,21 Ω → ~42 mV przy 0,2 A (przy 0,5 mm: 0,34 Ω, ~68 mV). Na In2 jest miejsce, bo sygnały zeszły na In3 |
| `/3V3_LDO` (U4 → C56 → Q5) | ~0,2 A | 0,4 mm | F.Cu | 3V3 (jest) | Krótka |
| +3V3 | ~0,2 A | **płaszczyzna In2**; odejścia 0,4 mm | In2 + F.Cu | 3V3 (jest) | Płaszczyzna daje niską impedancję dla wszystkich odbiorników |
| Odsprzęganie (pin → C → przelotka) | — | **szerokość padu, 0,3–0,5 mm**, ≤ 1 mm długości | F.Cu | — | Liczy się indukcyjność, nie prąd: krótko i szeroko |
| VBAT_DCDC / VBAT_PMU (piny 49–51) | ~50 mA szczyt | 0,5 mm | F.Cu | 3V3 | AN12325: „traces as thick and as short as possible” |
| `/LX` (pin 48 → L5) | ~350 mA szczyt | **0,5 mm, ≤ 2 mm** | F.Cu | Power | Węzeł impulsowy przetwornicy rdzenia; szerokość padu LX |
| `/VDD_PMU` (L5 → C49 → piny 45, 39) | ~50 mA | 0,4 mm | F.Cu | Power | Ścieżka 39↔45 obok pinów 40–43 |
| VDDA, VREFP, USB1_3V3, USB0_3V3 (za FB3/FB4) | < 10 mA | 0,3 mm | F.Cu | Default | Krótko od ferrytu do pinu |
| Wejście boosta (`/SYS` → R64 → C57 → L6 → U9.SW) | ~2,8 A szczyt | **1,0 mm / pole** | F.Cu | Power_HI | Prąd dławika przy progu klucza 0,86 A i VIN 3,0 V: ~1,75 A DC, szczyt ~2,84 A (008 §2.2; wcześniej ~1,2 A DC); pętla bez przelotek, pole lepsze niż ścieżka. L6 4 × 4 mm (`L_Sunlord_SWPA4030S`) |
| Wyjście boosta (U9.VOUT → C58/C59 → FB2) | 0,86 A | **0,8 mm** | F.Cu | Power_HI | Krótko, do przelotek pasa 5 V |
| Pas 5 V (FB2 → U10.IN) | 0,86 A | **≥ 4 mm**, ≥ 3 przelotki na każdym końcu | In2 | 5V_BUS | Miedź 15,2 µm: 4 mm × 90 mm ≈ 25 mΩ → ~22 mV przy 0,86 A; na gnieździe ≥ ~4,82 V przy 0,5 A, 4,73 V przy 0,67 A, 4,68 V przy 0,86 A z V_boost min. (002 §5.5, 007 §6, 008 §2.4). W kopii roboczej z 2026-12-03 nadal 0,8 mm × 110 mm ≈ 0,16 Ω i 2 przelotki — na gnieździe 4,64 V przy 0,67 A; **do poprawy w layoucie** |
| `/USB_A_5V` (U10.OUT → C70/C62/C63 → J11.1) | 0,86 A | **0,8 mm** | F.Cu | Power_HI | Krótko przy gnieździe |
| `/USB_A_5V` → USB1_VBUS (pin 36) | µA | 0,2 mm | In3 / F.Cu | Default | Tylko detekcja |
| `/VBUS` → R70 (detekcja USB0) | µA | 0,2 mm | In3 (nie In2) | Default | Odczep z sieci VBUS wąską ścieżką za D1 |
| USB1 D+/D− (W1, `/USB_A_DP`, `/USB_A_DM`) | — | **0,15 mm, szczelina 0,17 mm** (Z_diff ≈ 90 Ω) | F.Cu nad In1, bez przelotek | USB (jest) | Potwierdzić kalkulatorem JLCPCB **dla stackupu 6-warstwowego** i zamówić z kontrolą impedancji (004 §1, 007 §2) |
| USB0 D+/D− (W10) | — | 0,15 / 0,17 mm, parą | F.Cu (nad In1) albo B.Cu (nad In4) | USB (dopisać wzorzec nazwy) | 12 Mb/s nie wymaga 90 Ω, ale ta sama klasa nic nie kosztuje |
| Kwarc 28/29 → Y1 | — | 0,2 mm, ≤ 5 mm | F.Cu | Default | Krótko i symetrycznie |
| Sygnały: I²C, SPI ekranu i flasha, GPIO, przerwania, RESETN, SWD, UART | mA | **0,2 mm** | F.Cu, B.Cu lokalnie; długie odcinki In3 (007 §4) | Default | Minimum płytki 0,15 mm tylko przy wyprowadzaniu z pinów 0,5 mm. Na In2 nie |
| ADC (W9), CC1/CC2 | µA | 0,2 mm | In3 | Default | Szerokość bez znaczenia; liczy się odstęp od linii impulsowych |
| Przyciski, joystick, enkoder, EStop, DIR | µA | 0,2 mm | dowolna | Default | — |
| VCC pompy J10 (~7 V, C34 i okolice) | ~10 mA | 0,3 mm, krótko | F.Cu | Default | Nie obok +3V3 |
| GND | — | **pola na wszystkich warstwach**, In1 i In4 ciągłe, wypełnienie na In2 poza szynami | wszystkie | — | Szew po obwodzie co ≤ 5 mm |

**Przelotki w sieciach mocy:** przelotka 0,3/0,6 mm przyjmuje rzędu 1 A [ANALIZA]; licz **≥ 1 przelotkę na każde 0,5 A** — przejście pasa 5 V na In2: 3 przelotki na każdym końcu; `/BAT_N`, `/SYS`, GND przetwornic: po 3–4 przelotki przy padach.

**Pady na polach:** pady mocy (U3, U9, U10, Q6, L4, L6, J2) łączyć z polem bezpośrednio albo szerokimi szprychami (≥ 0,5 mm); termiczne szprychy 0,2 mm ograniczają prąd i podnoszą impedancję.

**Zmiany w klasach `longfred-v1b.kicad_pro`:**

- nowa klasa **Power_HI**, 1,0 mm: `/PMID`, `/SW`, `/SYS`, `/BAT_CELL`, `/BAT_N`, sieci wejścia i wyjścia boosta, `/USB_A_5V`;
- nowa klasa **5V_BUS**, **4,0 mm** (007 §6; wcześniej 2,5 mm): sieć między FB2 a U10.IN;
- klasa **Power** (0,5 mm) zostaje dla `/LX`, `/VDD_PMU`; `/VIN_LDO` prowadzić 0,8 mm (ręcznie albo osobna klasa), 007 §6;
- klasa **USB**: dopisać wzorce dla USB0 D+/D−; usunąć wzorzec `/USB_MCU_D*` (stary ESP);
- klasę **RF** i wzorce `/rf/*`, `/RF_ANT` usunąć razem z regułami `RF_KO` w `.kicad_dru` (003 §4).
