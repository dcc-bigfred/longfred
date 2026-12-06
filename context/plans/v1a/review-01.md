# Review elektryczny i reliability — longfred-v1

Przegląd dokumentów w `plans/` pod kątem poprawności elektrycznej, niezawodności i spójności.
Baza wiedzy: [`knowledge-sources/art-of-electronics/`](../../knowledge-sources/art-of-electronics/)
(Hayes & Horowitz, *Student Manual*) oraz [`knowledge-sources/kicad-like-a-pro/`](../../knowledge-sources/kicad-like-a-pro/)
(Dalmaris, vol. 2, KiCad 8) + datasheety NCP167, SGM41511, ESP32-C6, MCP23017.

Weryfikowane wobec **dokumentów w `plans/`** (2026-09-20) oraz wcześniej wobec
plików `longfred-v1.kicad_pcb` / `.kicad_sch` (2026-09-19). KiCad nie był
otwierany przy ustaleniach #19–#32.

**Aktualizacja 2026-10-18:** U4 na płytce to NCV8177BMX330TCG (C604053). Liczby poniżej
opisują NCP167 z dnia tego przeglądu.

## Zakres bazy wiedzy — czego tam nie ma

Ważne, żeby nie udawać, że wszystko jest „wg książki”. `art-of-electronics` to **lab manual**,
nie sam podręcznik, i kurs pomija rozdział 7 (precision / low-noise). Nie ma tam:
ESD, stabilności LDO i ESR kondensatora wyjściowego, Schottky'ego i OR-owania zasilań,
load-share na PMOS, utraty pojemności ceramiki od DC bias, gruntowania AGND/DGND.
`kicad-like-a-pro` klonuje **modułowy** DevKitC (WROOM), nie chip-down QFN — nie ma tam
kwarcu, flasha, u.FL, USB-C, LiPo ani fiducialów/CPL.

Wnioski dotyczące tych obszarów pochodzą z datasheetów i wytycznych Espressifa,
i są poniżej oznaczone jako takie.

## Lista ustaleń

| # | Waga | Obszar | Ustalenie |
|---|------|--------|-----------|
| 1 | **blocker** | zasilanie | `U3.3 BAT` za kołyską → ładowanie nie działa przy wyłączonej kołysce |
| 2 | **blocker** | RF | „bez GND pod anteną” zastosowane do u.FL — rozjedzie linię 50 Ω |
| 3 | **wysoka** | dokumentacja | `003-placement.md` nieaktualny: 124 mm vs realne 119 mm, wszystkie kotwice rozjechane |
| 4 | **wysoka** | termika | NCP167 XDFN4 θJA = 198 °C/W — plany milczą, przy USB + Wi-Fi TX przekracza Tj(max) |
| 5 | **wysoka** | bring-up | `BATTERY_CONVERSION_FACTOR = 1.7` → pełne ogniwo raportuje 0% i urządzenie zasypia |
| 6 | średnia | I2C | 4,7 kΩ poza specyfikacją fast-mode, gdy OLED idzie kablem Dupont |
| 7 | średnia | zasilanie | próg odcięcia 5% (3,25 V) poniżej dropoutu LDO przy szczycie TX |
| 8 | średnia | ESD | `ENC_A/B/SW` z metalowego wałka wprost na GPIO, bez żadnej ochrony |
| 9 | średnia | termika | radiator TP4065 skierowany w stronę ogniwa, a TP4065 nie ma NTC |
| 10 | średnia | placement | pętla prądu ładowania 150 mm przez całą płytkę (znika po poprawce #1) |
| 11 | średnia | produkcja | stackup nieprzypięty, a plany wymagają 50 Ω i 90 Ω |
| 12 | niska | firmware | kontrakt rejestrów MCP23017 nieudokumentowany + errata GPA7/GPB7 |
| 13 | niska | ADC | dzielnik VBAT R_Th = 117 kΩ łamie regułę 1/10 |
| 14 | niska | zasilanie | dzielnik VBUS daje 3,27 V przy 5,25 V — powyżej VDD |
| 15 | niska | BOM | brak wymogu dielektryka i minimalnej pojemności efektywnej dla C4/C5 |
| 16 | niska | dokumentacja | orientacja S/D Q1 nieoznaczona jako krytyczna |
| 17 | **wysoka** | I2C / obudowy | GPA7/GPB7 są **output-only** (ryzyko uszkodzenia SDA), więc MCP ma 14 pinów wejściowych — dwa układy są konieczne. Obudowa zmieniona na SSOP-28 |
| 18 | **wysoka** | ładowanie | Topologia liniowa nie może być jednocześnie szybsza i chłodniejsza. Ogniwo ma NTC (3. przewód), którego TP4065 nie umie wykorzystać. **U3 → SGM41511**; zamyka też #4 i #16 |
| 19 | **wysoka** | zasilanie | LED STAT na `+3V3` jest martwa przy otwartej kołysce — anoda D2 na **REGN** |
| 20 | **wysoka** | firmware | Konfiguracja U3 (VREG 4,112 V, TREG 80 °C) nie obowiązuje, dopóki MCU nie zapisze rejestrów. **`WD_RST = 1` przed resztą**; pierwsze ładowanie przy włączonej kołysce |
| 21 | **wysoka** | zasilanie | PSEL **tylko do REGN**, nie do `+3V3`. `+3V3` przy otwartej kołysce = PSEL niski = 2,4 A |
| 22 | **wysoka** | BOM | PicoBlade 1 A, L4 I_sat ≥ 2 A i FB1 0402 są poniżej prądów planu. **ICHG ≤ 960 mA, IINDPM ≤ 1,5 A, L4 I_sat ≥ 3 A, FB1 0805 ≥ 2 A** |
| 23 | zamknięte | produkcja | J1 to **GCT USB4105 top-mount na F.Cu**, nie recessed C2906290 i nie lico z przyciskami |
| 24 | **wysoka** | bezpieczeństwo | EStop wyłącznie przez I²C. **GPIO15 równolegle z U5.GPB4** + R42 10 kΩ |
| 25 | średnia | ADC | Dzielnik VBAT wisi na `/SYS`, nie na ogniwie — przy USB pokazuje VSYS_MIN, nie SoC. **R7 na `/BAT_CELL`** |
| 26 | średnia | placement | Wymóg „U3/L4 na przeciwnym końcu niż u.FL” koliduje z obecnym skupieniem mocy+RF+USB w lewych 25 mm |
| 27 | średnia | produkcja | 14 tact SMD na B.Cu = **dwustronne SMT**; 001 mówi „jedna strona elektroniki” |
| 28 | średnia | EMC | PSRR NCP167 przy 1,5 MHz to ~20–30 dB — kaskada buck+LDO nie zeruje sprzężenia do radia |
| 29 | niska | MCU | RC na CHIP_PU to 100 nF, checklista Espressif podaje 1 µF. Świadoma decyzja: zostaje 100 nF jak TinyC6 |
| 30 | niska | firmware | Wybudzanie z deep sleep tylko z ENC_SW (GPIO0). `/CHG_INT` i `/MCP_INTA` nie są LP GPIO |
| 31 | niska | zasilanie | BATFET OCP wchodzi w ship mode; nQON jest NC, odzysk tylko przez USB. Pad testowy TP4 |
| 32 | niska | dokumentacja | Stare D3/Q1/R9 w `components.md` i 004, nPG bez odbiorcy, C_VBUS 0402/25 V, H1 rozjechane między audytem a §1c |

---

## 1. Ładowanie nie działa przy otwartej kołysce (blocker)

**Dowód.** `schematics.md` sekcja 3.1: `/VBAT | J3.2 | U3.3 (BAT)`, przy `/BAT_CELL | J2.1 | J3.1`.
Pin BAT ładowarki wisi **za** kołyską.

**Skutek.** Wpięcie USB przy otwartej kołysce zasila LDO przez D3 (urządzenie wstaje i działa),
ale ogniwo nie dostaje prądu. Użytkownik odkłada pilot „wyłączony” na ładowarkę i wraca do
pustej baterii. Dodatkowo kołyska przestaje być wyłącznikiem, gdy USB jest wpięte.

**Poprawka.** `U3.3 (BAT)` przenieść na `/BAT_CELL` — przed kołyskę.

Cztery kombinacje po poprawce:

| Kołyska | USB | Ogniwo | Szyna +3V3 |
|---------|-----|--------|------------|
| otwarta | brak | odcięte | brak (wszystko śpi) |
| otwarta | jest | **ładuje się** | z USB przez D3 |
| zamknięta | brak | zasila system przez Q1 | z ogniwa |
| zamknięta | jest | **ładuje się**, odcięte od szyny przez Q1 | z USB przez D3 |

Q1 nadal odcina ogniwo od szyny przy obecnym USB, więc sens load-share'u zostaje zachowany.
Koszt: stały pobór spoczynkowy pinu BAT TP4065 (~2–3 µA) niezależnie od kołyski,
czyli ~2 mAh/miesiąc z ogniwa 3000 mAh. Nieistotne.

**Efekt ubocznie dobry.** W realnym PCB `J2` (ogniwo) leży na (5,5; 31), a `J3` (kołyska) na
(80,5; 30) — 75 mm. Dziś prąd ładowania 500 mA robi pętlę ~150 mm przez całą płytkę:
przy ścieżce 0,5 mm / 1 oz to ~146 mΩ, ~73 mV spadku i duża pętla prądowa obok sekcji RF.
Spadek zaniża też napięcie końcowe CV (ogniwo kończy na ~4,13 V zamiast 4,2 V).
Po poprawce prąd ładowania płynie tylko `J2 → U3` (~14 mm), a przez kołyskę idzie już
wyłącznie prąd systemu (≤350 mA). To rozwiązuje ustalenie #10.

## 2. „Bez GND pod anteną” jest błędne dla u.FL (blocker)

**Dowód.** `003-placement.md`: „u.FL … keepout RF ≥ 5 mm, **bez GND pod anteną** wg Espressif”.
`005-pcb-to-production.md`: „RF keepout: `add_zone` na F.Cu wokół u.FL — no-fill, promień 5 mm”.

**Dlaczego to błąd.** Reguła „no ground under antenna” dotyczy anteny **PCB / modułowej** —
obszaru, w którym promieniuje sama miedź. Przy u.FL antena jest **poza płytką**; na płytce
zostaje linia transmisyjna 50 Ω do złącza, która **wymaga ciągłej płaszczyzny odniesienia**.
Usunięcie masy pod nią albo obok niej rozjedzie impedancję i wprowadzi straty odbiciowe.

Potwierdzenie z drugiej strony: w *KiCad Like a Pro* autor rysuje keepout anteny z
**odznaczonym** „keep out zone fills” (`04-esp32-clone.md:585-598`) — więc nawet dla anteny
modułowej nie wycina miedzi, tylko zabrania footprintów, ścieżek i przelotek.

**Poprawka.** Keepout wokół u.FL ma być **mechaniczny/sygnałowy**: bez obcych footprintów,
bez ścieżek i przelotek obcych sieci. Masa (In1.Cu i koplanarna na F.Cu) **zostaje**,
plus via fencing wzdłuż linii RF co ≤ λ/20.

## 3. `003-placement.md` jest nieaktualny (wysoka)

Realny obrys z `Edge.Cuts`: **119 × 35 mm** (sprawdzone w `longfred-v1` i `longfred-v1-err`).
`001`, `003` i `004` mówią 124 × 35. Ale sam wymiar to najmniejszy problem — cała tabela
kotwic w `003` nie zgadza się z PCB:

| Element | `003-placement.md` | realne PCB | Δ |
|---------|--------------------|------------|---|
| EC11 (SW15) | 107,0 / 17,5 | **106,50 / 10,25** | y −7,25 |
| Kierunek (SW16) | 86,0 / 17,5 | **111,50 / 4,50** | inny narożnik |
| H1 | 13,3 / 6,8 | **14,00 / 3,00** | |
| H4 | 110,7 / 28,2 | **110,70 / 30,50** | y +2,3 |
| H2, H3 | w tabeli | **nie istnieją** (decyzja z `005` §1c) | |
| H5 (tuleja MTS-102) | brak | **94,00 / 17,50** | |

Przeliczenie `x_local = x_wifred − 86,5` z sekcji 1 było liczone dla boxa 124 mm i już
nie obowiązuje. Ktokolwiek zacznie layout od `003`, rozjedzie płytkę.

**Poprawka.** `003` oznaczyć jako **archiwalny snapshot etapu 003** i skierować do
`005-pcb-to-production.md` + `current.md` jako źródła prawdy o placemencie.

## 4. Termika NCP167 — luka w planach (wysoka)

> **Status po ustaleniu #18: rozwiązane zmianą architektury.** Po przejściu na SGM41511
> wejście LDO siedzi na SYS (`max(V_BAT, 3,6 V)` ≈ 3,6–4,2 V), a nie na `VBUS − Vf(D3)`
> ≈ 4,4–4,95 V. Spadek na U4 maleje z 1,1–1,65 V do 0,3–0,9 V, czyli Tj z **116–154 °C
> na 61–103 °C**. Poprawki 1–3 poniżej zostają w mocy jako dobra praktyka, ale przestają
> być ratunkiem — problem znika u źródła. Szczegóły: [charging.md](charging.md).

`charging.md` bardzo dobrze rozlicza termikę TP4065, ale o **U4 nie ma ani słowa**,
a to jest gorszy przypadek, bo obudowa jest mniejsza.

Z datasheetu NCP167: **θJA (XDFN4 1×1 mm) = 198 °C/W**, Tj(max) = 125 °C.
Przy zasilaniu z USB `VIN_LDO = VBUS − Vf(D3)` ≈ 4,4–4,95 V, czyli spadek na LDO 1,1–1,65 V:

| Prąd | P_diss | ΔT | Tj przy Ta = 40 °C |
|------|--------|----|--------------------|
| 150 mA (średnio) | 0,17–0,25 W | 33–49 °C | 73–89 °C |
| 350 mA (Wi-Fi TX) | 0,39–0,58 W | 76–114 °C | **116–154 °C** |

Ciągłe 350 mA przy USB przekracza Tj(max). Szczyty TX są milisekundowe, a stała czasowa
cieplna obudowy z miedzią jest dziesiątki ms, więc realnie liczy się średnia — ale margines
jest cienki i zależy od duty cycle nadawania. Na baterii jest wyraźnie lepiej
(spadek 0,2–0,9 V), więc **to jest problem wyłącznie trybu USB**.

**Poprawki.**
1. `U4.5 (EP)` na płaszczyznę GND przez macierz przelotek — datasheet wymaga tego wprost
   („Expose pad should be tied to ground plane for better power dissipation”) i podaje
   wykres θJA vs. pole miedzi (Figure 23).
2. Pomiar temperatury U4 dopisać do test planu: USB wpięte, Wi-Fi w ruchu, 10 min.
3. Uwzględnić sprzężenie z U3 — patrz #9.

## 5. Bring-up wywali się na pierwszym uruchomieniu z baterii (wysoka)

`BATTERY_CONVERSION_FACTOR = 1.7` (`board/variants/longfred_v1.rs:37`) jest odziedziczone
z innej płytki — komentarz w kodzie mówi „Same TinyC6 divider; empirical scale, not 3.76”.

Dla dzielnika 442k/160k przekładnia to 160/602 = **0,2658**. Przy atenuacji 11 dB i pełnej
skali ~2,5–3,1 V teoretyczny współczynnik to **2,30–2,85**, nie 1,7.

Skutek przy 1,7: ogniwo 4,2 V → 1,116 V na pinie → ~1828 counts → raport **3,11 V** →
`volts_to_percent` zwraca **0%** → `USE_BATTERY_SLEEP_AT_PERCENT = 5` **natychmiast usypia
urządzenie na pełnej baterii**.

Firmware loguje `suggested_factor` i wartość da się nadpisać przez `LONGFRED_BATTERY_FACTOR`
(build-time, `build.rs`), więc to jest kalibracja, nie błąd projektu — ale **żaden plan tego
kroku nie wymienia**. Dopisane do checklisty bring-upu poniżej.

## 6. I2C 4,7 kΩ vs. OLED na kablu Dupont (średnia)

`components.md` §J5 zakłada, że OLED idzie **kablem z wtykiem żeńskim Dupont**.
15–20 cm nieekranowanej taśmy to ~50–100 pF, więc łączna pojemność magistrali rośnie do
~100–150 pF. Fast-mode wymaga tr ≤ 300 ns, czyli Rp,max = 300 ns / (0,8473 · Cb) =
**2,4–3,5 kΩ** — 4,7 kΩ wypada poza specyfikację.

Działa to dziś tylko dlatego, że typowy moduł OLED ma własne 4,7 kΩ i wypadkowa 2,35 kΩ
wraca w spec. Czyli poprawność magistrali zależy od tego, jaki moduł ktoś wetknie.

**Poprawka.** `R17/R18 = 2,2 kΩ`. Samo 2,2 kΩ wyrabia się przy 150 pF (tr ≈ 280 ns),
a z pull-upami modułu równolegle daje 1,5 kΩ → pobór 1,9 mA, w limicie 3 mA dla
MCP23017 i C6. Alternatywa bez zmiany BOM: `I2C_FREQ_KHZ = 100`.

## 7. Próg odcięcia baterii vs. dropout LDO (średnia)

Dropout NCP167 przy 3,3 V: **210 mV typ / 290 mV max @ 700 mA**. Skalując do 350 mA
(szczyt Wi-Fi TX) ≈ 105 mV typ / 145 mV max, plus Rds(on) Q1 (AO3401A ~60 mΩ → 21 mV).
Minimalne napięcie wejściowe dla twardych 3,3 V pod obciążeniem TX: **≈ 3,47 V**.

`USE_BATTERY_SLEEP_AT_PERCENT = 5` przy mapie `(V − 3,2) / 1,0` to **3,25 V** — poniżej tego
progu. Szyna usiądzie do ~3,08 V w trakcie nadawania. Przeżywalne (C6 działa od 3,0 V,
flash od 2,7 V), ale margines 80 mV i przesuwa się odniesienie ADC.

**Poprawka.** Próg ~15 % (≈ 3,35 V) → Vout ≥ 3,18 V pod TX. Udokumentowane jako ograniczenie
LDO, nie chemii ogniwa.

## 8. Brak ochrony wejść enkodera (średnia)

`ENC_A / ENC_B / ENC_SW` idą z **metalowego wałka, którego użytkownik dotyka**, wprost na
GPIO0/1/2, z samym wewnętrznym pull-upem ~45 kΩ. USB ma ESD (D1), a najczęściej dotykany
element płytki nie ma nic. AoE ostrzega o latch-upie przy wstrzyknięciu prądu poza szyny
zasilania — „Destructive” (`06-fet-switches.md:820-823`).

**Poprawka.** 100 Ω w serii + 10 nF do GND na każdej z trzech linii (R33–R35, C18–C20).
RC robi podwójną robotę jako filtr EMI wobec nadajnika na tej samej płytce.

**Uwaga do wartości.** W `schematics.md` był zapis „100 nF do GND, jeśli enkoder gubi
detenty”. **100 nF to zła wartość**: z pull-upem 45 kΩ daje τ = 4,5 ms, a firmware odpytuje
A/B co 1 ms (`input/encoder.rs:12`), więc szybkie kręcenie zostałoby rozmyte.
10 nF → τ = 0,45 ms.

Sam debounce jest w porządku i **nie** jest powodem tej poprawki: dekoder kwadraturowy
odrzuca nieprawidłowe przejścia Graya, a przycisk ma 50 ms w firmware. AoE podaje
< 20 ms jako górną granicę normalnego drgania styków (`10-microcomputers.md:4938`).

## 9. Radiator TP4065 vs. ogniwo bez NTC (średnia)

`charging.md` §A.1 słusznie każe rozlać miedź przy U3, żeby zejść z θJA z ~250 do ~80–100 °C/W.
Ale w realnym PCB U3 leży na (19; 18), U4 na (24; 22) — **6,4 mm od siebie** — a złącze ogniwa
J2 na (5,5; 31), czyli ~14 mm od U3. u.FL jest na (19,5; 5,5), 12,5 mm nad U3.

Trzy konsekwencje:
1. Wylewka chłodząca U3 podgrzeje U4, którego własny budżet cieplny (#4) jest ciasny.
2. TP4065 **nie ma wejścia NTC** (`charging.md` §10), więc nie ma żadnego sprzężenia
   zwrotnego od temperatury ogniwa. Kierowanie radiatora w stronę ogniwa jest złym
   pomysłem — LiPo powyżej 45 °C to kwestia bezpieczeństwa, nie wydajności.
3. Wylewka U3 konkuruje o ten sam narożnik ze strefą RF u.FL.

**Poprawka.** Wylewkę U3 kierować w **+X** (w stronę pustego środka płytki), nie w −X (J2)
ani +Y. Rozdzielić wyspy cieplne U3 i U4. Dopisać do `005` §3 jako wymóg stref miedzi.

> **Status po ustaleniu #18: problem przestał istnieć w tej formie.** Wylewka jako namiastka
> sprzężenia termicznego była leczeniem objawu. SGM41511 ma pin TS, ogniwo ma termistor na
> trzecim przewodzie, więc temperaturę ogniwa **mierzymy**, zamiast zgadywać kierunkiem miedzi.
> Przy tym P_strat spada z 0,93 W na 0,30–0,50 W, a θJA z ~90 na **37 °C/W**, więc nie ma już
> czego rozlewać. Zostaje wymóg trzymania węzła SW z dala od u.FL i od torów analogowych —
> ale to jest wymóg EMC, nie termiczny. Patrz [charging.md](charging.md) i #18.

## 11. Stackup nieprzypięty (średnia)

`005` wymaga „USB diff pair 90 ohm” i „RF … 50 ohm”, ale sekcja 2a ustala tylko
In1.Cu = GND i In2.Cu = PWR — **bez dielektryków**. Bez grubości prepregu F.Cu→In1.Cu
szerokość linii 50 Ω jest niezdefiniowana.

To zresztą dokładnie luka książki: *KiCad Like a Pro* też konfiguruje 4 warstwy wyłącznie
liczbą warstw miedzi, bez impedancji (`04-esp32-clone.md:342-344`).

**Poprawka.** Przypiąć konkretny stos JLCPCB (np. JLC04161H-7628: prepreg 0,2 mm F→In1)
i z niego policzyć szerokości w kalkulatorze KiCad (Transmission Lines), zanim zacznie się
routing RF.

## 12. Kontrakt rejestrów MCP23017 (niska)

`mcp_init` (`input/expander.rs:47-51`) ustawia `IODIR = 0xFF` i `GPPU = 0xFF`, więc
**wszystkie** piny obu ekspanderów są wejściami z pull-upami — w tym nieużywane.
Ostrzeżenie AoE o wiszących wejściach CMOS („wastes considerable power … can overheat and
damage the device”, `08-digital-electronics.md:1115-1141`) jest więc zaadresowane. Dobrze.

Dwie rzeczy do poprawy:
1. To trzyma się na jednej linijce firmware'u i **nie jest zapisane w `plans/` jako wymóg**.
   Gdyby ktoś kiedyś ustawił `GPPU = 0x00`, 10 nieużywanych pinów U6 zostałoby wiszącymi
   wejściami CMOS. Dopisane do `schematics.md` §8 jako kontrakt.
2. `IODIRA/B` musi być `0x7F`, nie `0xFF`, bo GPA7/GPB7 są **output-only** — i stawka jest
   wyższa, niż początkowo zakładałem: nie chodzi o wiszące wejście CMOS, a o **uszkodzenie
   danych na SDA i możliwe zawieszenie hosta I2C**. Rozwinięte z cytatem z datasheetu
   w §17, razem z konsekwencją „14, nie 16 wejść na układ”.

## 13. Dzielnik VBAT vs. reguła 1/10 (niska)

AoE stawia zasadę `R_out ≤ 1/10 · R_in` przy łączeniu stopni (`01-foundations.md:750-772`).
R_Th dzielnika 442k/160k = **117,5 kΩ** — dla wejścia próbkującego SAR to dużo.

**C13 100 nF rozwiązuje problem settlingu** i jest to dokładnie lekcja z książki o
bypassowaniu miękkiego źródła Thevenina (`01-foundations.md:3744-3754`): kondensator jest
lokalnym zbiornikiem ładunku dla pojemności próbkującej, o 4–5 rzędów większym.
τ = 11,75 ms, a pomiar jest raz na 10 s, więc nie przeszkadza.

Czego C13 **nie** usuwa: błędu DC od prądu wejściowego ADC przez 117 kΩ.
Dzielnik jest za kołyską, więc pobór spoczynkowy nie ma znaczenia (7,0 µA przy 4,2 V,
tylko przy włączonym urządzeniu) — można by zejść na **100k/36k** (R_Th 26 kΩ, 34 µA)
i mieć lepszą dokładność praktycznie za darmo.

**Decyzja: zostawiamy 442k/160k.** Powód: zgodność z TinyC6, wartości są już w schemacie
i SBOM, a settling jest rozwiązany przez C13. Zapisane tu jako świadoma decyzja z opcją
zmiany, gdyby pomiar po bring-upie okazał się nieliniowy.

## 14. Dzielnik VBUS powyżej VDD (niska)

R9/R10 = 2k/3,3k daje przy VBUS = 5,25 V napięcie **3,27 V** na GPIO10 — powyżej szyny
3V3. Gdy szyna usiądzie pod TX do 3,2 V, dioda klampująca GPIO przewodzi, prąd ograniczony
dzielnikiem do ~35 µA. Nieszkodliwe, ale niepotrzebne.

**Poprawka.** 4,7k / 6,8k → 2,96 V przy 5,0 V i 3,10 V przy 5,25 V: poniżej VDD,
a jednocześnie powyżej VIH = 0,75 · VDD = 2,48 V z zapasem 0,5 V. Przy minimum USB 4,75 V
wychodzi 2,81 V, nadal OK.

## 15. Dielektryk i pojemność efektywna C4/C5 (niska)

Datasheet NCP167 wymaga **X7R lub X5R** dla CIN i COUT i podaje, że układ jest stabilny przy
**minimum 0,7 µF pojemności efektywnej** na wyjściu, z ostrzeżeniem: „Especially for small
package size capacitors such as 0201 the effective capacitance drops rapidly with the
applied DC bias”.

C5 = 10 µF 0805 daje ogromny zapas, C4 = 1 µF też jest OK — ale nie jest to zapisane,
więc ktoś może kiedyś „zoptymalizować” C5 do 1 µF w 0402, gdzie DC bias zje połowę
i LDO straci stabilność. Wpisane do SBOM jako wymóg.

To jest obszar, którego lab manual AoE nie pokrywa — nie ma tam DC bias ceramiki ani ESR
kondensatora wyjściowego LDO. Źródłem jest datasheet.

## 16. Orientacja S/D Q1 jest krytyczna (niska, ale groźna)

Load-share jest elektrycznie poprawny — sprawdzone: source na `/VIN_LDO`, drain na `/VBAT`,
dioda pasożytnicza PMOS przewodzi drain→source, czyli VBAT→VIN_LDO, i blokuje kierunek
odwrotny. Warunek AoE, żeby body było zawsze wstecznie lub zerowo spolaryzowane wobec
drain i source (`06-fet-switches.md:781-783`), jest spełniony, bo source jest wyższym
z dwóch potencjałów.

**Ale** przestawienie S/D odtwarza dokładnie ten błąd, który naprawiamy (USB wprost na
ogniwo przez diodę pasożytniczą), i **ani ERC, ani DRC tego nie zobaczą**.
W *KiCad Like a Pro* autor dwukrotnie, w dwóch wydaniach, przeoczył przewrócony
tranzystor Q2 skopiowany z referencji Espressifa (`04-esp32-clone.md:754-763`) — dokładnie
ten failure mode. Oznaczone w `schematics.md` i `components.md` jako punkt do weryfikacji
przy rysowaniu i przy review schematu.

> **Status po ustaleniu #18: Q1 wypada z projektu.** SGM41511 ma wewnętrzny BATFET i ścieżkę
> mocy NVDC, więc dyskretny load-share (Q1, R30, R31, D3) przestaje być potrzebny. Najlepszy
> sposób na uniknięcie błędu orientacji S/D to nie mieć tranzystora, który można odwrócić.
> Wypada też punkt 7 z checklisty bring-upu.

## 17. Ile MCP23017 jest potrzebnych i w jakiej obudowie (wysoka)

Pytanie: czy wystarczyłby **jeden** ekspander? Odpowiedź: **nie**, i to z powodu erraty.

**Errata jest twardsza, niż zakładały nasze dokumenty.** Datasheet MCP23017 DS20001952
**Rev D (czerwiec 2022)** podaje na pierwszej stronie: *„16-Bit Remote Bidirectional I/O Port
(Pins GPA7, GPB7 **are output only** for MCP23017)”*, a tabela 2-1 powtarza
„Output only (MCP23017)” przy obu pinach. Mechanizm: zmiana poziomu na tych pinach
**w trakcie odczytu rejestru GPIO może uszkodzić dane na SDA**, a zgłaszano też zawieszanie
hosta I2C. Nie chodzi więc o uszkodzenie układu (jak sugerowała wcześniejsza notka o
wiszących wejściach CMOS), a o **ryzyko dla całej magistrali**.

Wniosek pojemnościowy: **14 pinów wejściowych na układ, nie 16.**

**Bilans wejść:**

| Pozycja | Liczba |
|---------|--------|
| Przyciski F0–F8 | 9 |
| Shift1, Shift2, EStop, Menu, Back | 5 |
| Joystick 5-kierunkowy | 5 |
| Dźwignia kierunku (MTS-102) | 1 |
| **Razem** | **20** |

Podaż przy jednym MCP: 14 (ekspander) + 3 wolne GPIO C6 (GPIO3 pin 9, GPIO5 pin 11,
GPIO15 pin 27) = **17**. Brakuje trzech.

Jeden MCP dałoby się domknąć **drabinką rezystorową joysticka na ADC** (5 zwieraczy → 1 pin,
np. pull-up 10 kΩ i 470 Ω / 2,2k / 4,7k / 10k / 22k → 0,15 / 0,60 / 1,06 / 1,65 / 2,27 V,
odstępy ≥ 0,45 V). Nie wybrano tej drogi, bo:

- ADC1 jest dziś na wyłączność zadania baterii (`Adc::new(adc1, adc_config)`) — dodanie
  drugiego kanału to refaktor `power/battery.rs` plus uwaga, żeby joystick nie odziedziczył
  `ADC_SETTLE_MS = 5` i ośmiu odczytów jałowych (te istnieją dla dzielnika 117 kΩ).
- Joystick traci możliwość przerwania (dziś bez regresji — jest odpytywany, wake siedzi
  na ENC_SW).
- Skosy stają się nieczytelne: dwa rezystory równolegle dają napięcie mylące się
  z pojedynczym kierunkiem.
- Zużyłoby wszystkie trzy wolne GPIO, bez rezerwy.

**Wybrane rozwiązanie: zostają dwa układy, zmienia się obudowa na SSOP-28.**
Jeśli motywacją było miejsce na płytce, to ta droga daje więcej za mniej:

| Wariant | Powierzchnia | Zysk | Zmiany w firmware |
|---------|--------------|------|-------------------|
| 2× SOIC-28W (7,5 × 17,9) | 268 mm² | — | — |
| **2× SSOP-28 (5,3 × 10,2)** | **108 mm²** | **160 mm²** | **brak** |
| 2× QFN-28 6×6 | 72 mm² | 196 mm² | brak, ale **inny pinout** |
| 1× SOIC-28W + drabinka | ~142 mm² | ~126 mm² | refaktor ADC |

**SSOP-28 jest drop-inem:** SPDIP, SOIC i SSOP mają **identyczną numerację pinów**
(GPB0 = 1, VDD = 9, SCL = 12, SDA = 13, A0–A2 = 15–17, RESET = 18, INTB/INTA = 19/20,
GPA0 = 21, GPA7 = 28), więc symbol `Interface_Expansion:MCP23017x-x-SO` i cała netlista
zostają bez zmian — wymienia się tylko footprint na
`Package_SO:SSOP-28_5.3x10.2mm_P0.65mm`. Raster 0,65 mm, czyli nadal do ręcznej przeróbki.

**QFN-28 odrzucony** mimo większego zysku: tam numeracja jest inna (GPA0 = 17, GPB0 = 25),
co wymagałoby innego symbolu i przemapowania całej sekcji 9–10 w `schematics.md`.

**MCP23017-E/SS** to **C506653** w LCSC/JLCPCB.

## 18. Ładowarka liniowa jest ślepą uliczką, a ogniwo ma NTC (wysoka)

Pytanie: jak ładować **szybciej, chłodniej, bezpieczniej i zgodnie z RED**? Odpowiedź wymaga
zmiany topologii, bo trzy pierwsze cele są w topologii liniowej wzajemnie sprzeczne.

**Dowód sprzeczności.** W ładowarce liniowej `P = (V_IN − V_BAT) × I_CHG`, więc ciepło jest
wprost proporcjonalne do prądu ładowania. Nie ma layoutu, który to obejdzie. AoE opisuje ten
sam mechanizm przy 78L05: układ liniowy pilnuje `I×(V_in − V_out)` i sam się dławi, „co może
nastąpić nawet gdy prąd pozostaje poniżej wartości granicznej" (`07-voltage-regulators.md:277-281`).
Dla TP4065 przy V_BAT = 3,0 V i 500 mA wychodzi 0,93 W i Tj ≈ 123 °C, czyli powyżej progu
termoregulacji — **deklarowane 500 mA nigdy nie było realnymi 500 mA.**

**Nowy fakt, który zmienia wnioski z #9.** Specyfikacja ogniwa podaje „zakończenie: 3 przewody".
Na pakiecie 1S nie ma czego balansować, więc trzeci przewód to **termistor**. Blokada z #9
(„brak jakiegokolwiek sprzężenia od temperatury ogniwa") była ograniczeniem TP4065, nie ogniwa.

**Decyzja: U3 → SGM41511** — buck 3 A, I²C (0x6B), pin TS z profilem JEITA, programowalny
limit prądu wejściowego, ścieżka mocy NVDC. θJA obudowy TQFN-4×4-24L = **37 °C/W**.

Zmiana zamyka cztery ustalenia naraz:

| | było | jest |
|---|---|---|
| #4 termika NCP167 | Tj 116–154 °C (LDO z 4,4–4,95 V) | Tj 61–103 °C (LDO z SYS 3,6–4,2 V) |
| #9 radiator vs ogniwo | brak NTC, wylewka jako namiastka | NTC na TS, okno 0–45 °C egzekwowane sprzętowo |
| #16 orientacja S/D Q1 | krytyczna, niewidoczna dla ERC/DRC | Q1 usunięty (wewnętrzny BATFET) |
| zgodność USB | 650 mA poboru przy deklaracji 500 mA | PSEL + IINDPM z detekcji CC + VINDPM |

Przy tym prąd ładowania rośnie z realnych ~250 mA do 600 mA (0,5C) lub do sufitu złącza
960 mA (tryb 0,9C, [review.md](review.md) §22), a Tj układu ładującego spada ze 123 °C
do 51–57 °C.

**Nowe ryzyko wprowadzone tą zmianą — uczciwie.** Węzeł SW przełącza z częstotliwością 1,5 MHz
kilkanaście milimetrów od sekcji 2,4 GHz. AoE ostrzega wprost, że „część tych
wysokoczęstotliwościowych śmieci przetrwa nawet najstaranniejsze filtrowanie"
(`07-voltage-regulators.md:221-227`). Odpowiedź: radio nie jest zasilane ze switchera —
3,3 V nadal robi NCP167, czyli kaskada buck + LDO. Plus wymogi layoutu w `005`.

**Drugie nowe ryzyko: kontrakt watchdoga I²C.** Pola VREG, ICHG, ITERM i IPRECHG mają
w datasheecie „RESET BY: REG_RST or **Watchdog**". Wygaśnięcie watchdoga przywraca
ICHG = 2040 mA i VREG = 4,208 V, co dla pakietu 1200 mAh oznacza **1,7C**. Firmware musi
wyłączyć watchdog (`WATCHDOG[1:0] = 00`), a PSEL podciągnięty wysoko stanowi niezależny
sprzętowy limit 500 mA na wejściu. Jak #12, jest to kontrakt niewidoczny dla ERC i DRC.

Pełne wyliczenia, mapa rejestrów, dobór dzielnika TS i analiza RED: [charging.md](charging.md).

## 19. LED STAT nie świeci przy otwartej kołysce (wysoka)

**Dowód.** [schematics.md](schematics.md) 233–235: anoda D2 na `+3V3`, katoda przez R6 na STAT.
`+3V3` jest za kołyską (`SYS → VIN_LDO → U4`).

**Skutek.** Główny scenariusz z 001 i [charging.md](charging.md) — pilot wyłączony, USB
wpięte, ogniwo się ładuje — zostawia diodę bez zasilania. Test bring-upowy „LED świeci
ciągle / miga 1 Hz = TS poza oknem” też zakłada włączoną kołyskę.

**Poprawka.** Anoda D2 na **`REGN`** (4,35–4,95 V, dostępny zawsze gdy jest VBUS,
IREGN do 20 mA). Datasheet wprost dopuszcza „LED + a resistor” na STAT. R6 = **2,2 kΩ**
→ ~1,2 mA przy Vf ≈ 2,0 V. Pull-up 10 kΩ na STAT odpada — LED go zastępuje.

## 20. Konfiguracja U3 zależy od włączonej kołyski (wysoka)

**Dowód.** Kołyska odcina MCU. Dopóki host nie zapisze I²C, SGM41511 jest w trybie
domyślnym: VREG **4,208 V**, ICHG 2040 mA (realnie ~470 mA przez PSEL), TREG **120 °C**,
JEITA_ISET 20 %, safety timer 6 h. Datasheet: POR następuje przy przejściu UVLO;
rejestry trzymają się, póki ogniwo (albo VBUS) zasila układ. Wracają do defaults po
odłączeniu ogniwa, zadziałaniu PCM, `REG_RST` albo wygaśnięciu watchdoga.

**Skutek.** „4,112 V dla 2× dłuższego życia” i „80 °C ze względu na temperaturę
dotykową” nie obowiązują przy pierwszym ładowaniu po montażu ani po wymianie pakietu,
jeśli kołyska jest otwarta. To nie jest przekroczenie specyfikacji ogniwa (≤ 1C, 4,2 V),
ale obietnice D2 i TREG są w tym scenariuszu puste.

**Poprawka.**
1. Kontrakt I²C: **najpierw `WD_RST = 1`** (wejście w host mode), potem reszta pól,
   w tym `WATCHDOG[1:0] = 00` i `TREG = 0` (80 °C). Sama zmiana watchdoga bez `WD_RST`
   może nie wystarczyć — datasheet: „By setting the WD_RST bit to 1, the charger mode
   changes from default mode to host mode”.
2. Pierwsze ładowanie po montażu / wymianie pakietu **przy włączonej kołysce**, żeby
   host zdążył zapisać rejestry. Potem ustawienia przeżywają otwarcie kołyski.
3. Zapisać to jako ograniczenie architektury w [charging.md](charging.md) — nie da się
   tego naprawić bez MCU na SYS, a to zaprzeczyłoby wyłącznikowi.

## 21. PSEL tylko do REGN (wysoka)

**Dowód.** Datasheet: PSEL wysoko = 500 mA, nisko = **2,4 A** (adapter). Detekcja źródła
biegnie „while REGN LDO is powered”. VIH PSEL = 1 V. W trybie domyślnym PSEL steruje
IINDPM w czasie rzeczywistym; w host mode firmware może IINDPM nadpisać.

**Skutek.** Podciągnięcie do `+3V3` przy otwartej kołysce daje PSEL = 0 → limit 2,4 A
na słabym porcie USB-A, zanim VINDPM zdąży zdławić. To odwraca sens „sprzętowego
bezpiecznika” z D6. PSEL chroni przed **martwym** firmware'em, nie przed **błędnym**
— po `WD_RST` host i tak ustawia IINDPM sam.

**Poprawka.** R_PSEL 100 kΩ **do REGN**, nigdy do `+3V3` ani do GND. Otwarte pytanie 6
w [charging.md](charging.md) zamknięte. Dodatkowo kontrakt firmware'u: **IINDPM ≤ 1,5 A**
nawet gdy CC reklamuje 3 A — więcej i tak nie potrzeba (960 mA ładowania + ~350 mA systemu),
a L4/FB1 są na to wymiarowane (#22).

## 22. Pozycje BOM poniżej prądów planu (wysoka)

Trzy niezależne przeciążenia, ten sam korzeń: plan deklaruje 0,9C / CC 1,5–3 A, a części
są z poprzedniej rewizji 500 mA.

| Część | Rating w planie | Co realnie płynie | Poprawka |
|-------|-----------------|-------------------|----------|
| J2 Molex PicoBlade 53261 | **1,0 A** / styk | 0,9C = 1080 mA | **ICHG ≤ 960 mA** (n = 16). 0,9C zostaje w menu jako „szybkie”, ale jest obcięte złączem, nie chemią |
| L4 1 µH, I_sat ≥ 2 A | 2 A | IINDPM 1,5 A → I_L ≈ 1,8 A średnio + ΔI/2 ≈ 0,3 A → **~2,1 A pk**; przy 3 A jeszcze gorzej | **I_sat ≥ 3 A**; IINDPM sufit 1,5 A (#21) |
| FB1 0402 | typ. 0,3–1 A DC | do 1,5 A na VBUS | **0805, I_R ≥ 2 A**, albo usunąć. Zostawiamy — filtr na RED art. 3.1(b); SGM41511 ma C_VBUS + C_PMID, ale ferryt tłumi USB |

**Nie podnosić IINDPM do 3 A** po detekcji CC. Port 3 A wolno rozpoznać i pokazać, ale
wpisać 1500 mA.

## 23. USB-C — USB4105 na stronie elektroniki (zamknięte)

Wcześniej BOM miał recessed C2906290, a schemat footprint GCT USB4105. To nie te same pady.

**Decyzja.** Zostaje **GCT USB4105**, top-mount, na **F.Cu**. Lico (B.Cu, przyciski) ma przylegać do obudowy na płasko, więc gniazdo nie idzie na tę stronę. Czoło jest równo z lewą krawędzią płytki i poza laminat nie wystaje. Otwór w obudowie jest przesunięty w stronę F.Cu, nie w osi grubości 1,6 mm. C2906290 odpada.

## 24. EStop przez współdzieloną magistralę I²C (wysoka)

**Dowód.** `/SW_ESTOP` → U5.GPB4 → I²C, odpytywany co 10 ms. Na tej samej magistrali
wisi OLED na 15–20 cm kabla Dupont i U3. MCP nie ma resetu programowego z MCU —
`/MCP_RST` to tylko pull-up.

**Skutek.** Zawieszona magistrala (SDA w niskim, OLED urwany w połowie transakcji) =
brak awaryjnego stopu lokomotywy.

**Poprawka.** SW12 równolegle na **GPIO15** (U1.27) z **R42 10 kΩ** do `+3V3`.
GPIO15 jest strappingiem JTAG, ale tylko gdy eFuse `JTAG_SEL_ENABLE` jest spalony;
domyślnie (0) stan GPIO15 przy resecie nic nie zmienia. **Nie spalać tego eFuse.**
Pull-up na PCB jest obowiązkowy: po resecie MCP ma `GPPU = 0x00`, więc bez R42 linia
pływa aż do `mcp_init`.

Wolnego GPIO na sterowanie `/MCP_RST` już nie ma. Zostaje pull-up R21 + pad testowy.
Odzysk po lock-upie I²C: przycisk EN albo USB. Fail-safe EStop-u: jeśli MCP zacisnie
GPB4 w niski, GPIO15 też widzi niski — fałszywy stop, nie fałszywy brak stopu.

## 25. Dzielnik VBAT na `/SYS` zamiast na ogniwie (średnia)

**Dowód.** [schematics.md](schematics.md) 212: `R7.2 → /SYS`. Tymczasem `components.md`,
`schematics.md` §3.4 i ten dokument §13 piszą „dzielnik jest za kołyską”. Sprzeczność.
Datasheet SGM41511: przy USB i rozładowanym ogniwie SYS jest regulowane do
**VSYS_MIN + 190 mV** ≈ 3,79 V.

**Skutek.** Wskaźnik baterii przy wpiętym USB pokazuje „OK” na pustym ogniwie.
Dokumentacja o poborze „za kołyską, więc nie ma znaczenia” jest nieprawdziwa.

**Poprawka.** R7 na **`/BAT_CELL`**. 7 µA przy 4,2 V wobec 20–40 µA Iq U3 — do przyjęcia.
W firmware **ignorować procenty, gdy `VBUS_STAT ≠ 0`**: napięcie ładowanego ogniwa nie
jest miarą SoC. Alternatywa 100k/36k z §13 przestaje być „za darmo” (pobór stały), więc
zostajemy przy 442k/160k.

## 26. Placement przetwornicy vs RF (średnia)

**Dowód.** [005](005-pcb-to-production.md) §3a pkt 4 wymaga U3+L4 „na przeciwnym końcu
płytki niż u.FL, w stronę rosnącego X”. Realny stan (`review.md` §9): U3 (19; 18),
U4 (24; 22), u.FL (19,5; 5,5), J2 (5,5; 31), J1 na lewej krawędzi. Cała moc, RF i USB
w lewych ~25 mm. Para USB z J1 do U1 (32; 19,5) przechodzi przez region ładowarki.
005 §1b: „U1 nie obracać — pin 1 RF już patrzy na u.FL”.

**Poprawka.** Przed Etapem 3 **przenieść U3, L4, C_PMID/C_SYS/C_BAT, J2 w +X od U1**
(w stronę środka / prawej połowy). Szyna `/VBUS_FILT` 0,8 mm na 25–30 mm przy 1,5 A
to nic. Nie ruszać U1 ani u.FL. Nie routingować USB ani `/VBAT_ADC` pod L4. Zostawienie
jak jest łamie własny wymóg EMC planu i Etap 4 pójdzie do przeróbki.

## 27. Dwustronne SMT nie jest zadeklarowane (średnia)

**Dowód.** 001 §6: „docelowo jedna strona elektroniki”. 005 audyt: 59 footprintów F.Cu,
16 B.Cu (14 tact SMD na licu). Fiducjały Etapu 5 tylko na F.Cu.

**Poprawka.** Zamówienie JLCPCB to **dwustronne SMT**. Dopisać do 001 i 005. Fiducjały
także na B.Cu. Tact TL3305C na B.Cu zostaje — mechanika lica wiFred tego wymaga.

## 28. PSRR NCP167 przy 1,5 MHz (średnia)

**Dowód.** Argument „radio widzi LDO, nie węzeł SW” jest kierunkowo słuszny, ale PSRR
małych LDO przy 1,5 MHz to typowo 20–30 dB, nie 60. AoE ostrzega, że część śmieci
przełączania przeżyje filtrowanie (`07-voltage-regulators.md:221-227`).

**Poprawka.** Do test planu: porównać RSSI / czułość RX na baterii vs na USB podczas
ładowania CC. Jeśli różnica > 2–3 dB — ferryt + C na `/VIN_LDO` przy C4 (za kołyską).
Nie dokładamy tego do BOM, dopóki pomiar nie pokaże potrzeby.

## 29. RC na CHIP_PU (niska)

Checklista Espressif dla C6: 10 kΩ + **1 µF**. Plan: R19 10 kΩ + C11 **100 nF** (τ ≈ 1 ms),
jak TinyC6. LDO wstaje szybko, ryzyko małe.

**Decyzja:** zostaje **100 nF**. Świadome odstępstwo od checklisty, spójne z TinyC6.
Nie „optymalizować” w drugą stronę bez pomiaru resetu.

## 30. Wybudzanie z deep sleep tylko z enkodera (niska)

`/CHG_INT` (GPIO10) i `/MCP_INTA` (GPIO11) nie są LP GPIO (LP = GPIO0–7). Wpięcie USB
ani przycisk F/EStop nie wybudzą MCU. Wake zostaje na ENC_SW (GPIO0).

**Decyzja na v1:** zostaje. Opcja bez zmiany BOM na v2: I²C na GPIO10/11, nINT i INTA
na GPIO6/7. Nie ruszamy mapy teraz — GPIO3/5 są zajęte przez CC, GPIO15 przez EStop (#24).

## 31. BATFET OCP i nQON (niska)

Datasheet: przy `IBAT > IBATFET_OCP` BATFET wyłącza się i ustawia `BATFET_DIS`; wraca
dopiero po wpięciu VBUS albo impulsie na nQON. nQON jest NC.

**Poprawka.** TP4 na nQON (wewnętrzny pull-up, pad do recovery). W kontrakcie firmware'u:
**nie ustawiać `BATFET_DIS = 1`**. Zachowanie do dokumentacji użytkownika: „martwy pilot
po zwarciu na szynie = wpiąć USB”.

## 32. Stare fragmenty, nPG, DFM (niska)

Do posprzątania przy tej samej rewizji dokumentów:

- `components.md` tabela zbiorcza i sekcje FB1 / U4 / C1–C2 / off-board / H1 nadal
  mówią o D3, Q1, R9/R10, „odcięciu plusa ogniwa”, starym budżecie cieplnym LDO.
- 004 §3: GPIO10 = `VBUS_ADC`, GPIO5 = NC — mapa z przed SGM41511. Elektrycznie GPIO5
  jako ADC CC2 jest OK (strapping SDIO slave nie dotyczy tego bootu).
- `nPG` (U3.3) z pull-upem 10 kΩ do `+3V3` i bez odbiorcy. Datasheet nie wymaga pull-upu
  na nieużywanym nPG. **Usunąć R37.** nINT zostaje z 10 kΩ; STAT obsługuje LED.
- C_VBUS 1 µF / 25 V X7R w 0402 praktycznie nie istnieje → **0603**.
- Datasheet C_PMID = 10 µF; plan 22 µF jest OK (zapas na DC bias), tylko nie przypisywać
  22 µF datasheetowi.
- MCP23017-E/SS: C506653 (LCSC), nie „do potwierdzenia”.
- H1: 005 audyt `(14.3, 14.3)` vs §1c `(14, 3)`. Źródło prawdy: **(14, 3)**. Ø3,2 mm
  ze środkiem 3 mm od krawędzi zostawia 1,4 mm laminatu — łeb M3 wystaje poza obrys;
  sprawdzić z obudową.
- Checklistę bring-upu ponumerować po kolei (był punkt 12 przed 11).

## Dodatki do checklisty bring-upu

1. **Przed pierwszym uruchomieniem z baterii**: zmierzyć napięcie na `/VBAT_ADC`
   multimetrem, odczytać `raw` z logu, ustawić `LONGFRED_BATTERY_FACTOR` wg
   `suggested_factor` z logu firmware'u. Bez tego urządzenie zaśnie na pełnym ogniwie (#5).
   Dzielnik wisi na `/BAT_CELL` (#25), więc pomiar jest ważny także przy otwartej kołysce.
2. **Temperatura U4** (NCP167): USB wpięte, Wi-Fi w ruchu, 10 min, termopara lub kamera.
   Oczekiwane < 90 °C na obudowie (#4).
3. **Temperatura U3** (SGM41511) w trakcie CC przy ~960 mA: oczekiwane Tj ≈ 59 °C przy Ta 40 °C.
4. **Ładowanie przy otwartej kołysce**: ogniwo ma się ładować; **LED STAT ma świecić**
   (anoda na REGN, #19). Zmierzyć prąd do ogniwa.
5. **Pierwsze ładowanie po montażu** (#20): kołyska **włączona**, potem odczytać REG02/REG04
   i potwierdzić VREG = 4,112 V, ICHG zgodne z `LONGFRED_PACK_MAH`, TREG = 80 °C. Bez tego
   krok 4 ładuje do 4,208 V.
6. **Dropout**: rozładować ogniwo do ~3,4 V i sprawdzić szynę 3V3 w trakcie Wi-Fi TX (#7).
   Osobno na baterii i na USB — na USB ratuje nas VSYS_MIN = 3,6 V.
7. **I2C**: oscyloskopem tr na SCL z wpiętym OLED-em na kablu — ma być < 300 ns (#6).
8. **Termistor ogniwa** (#18): w pokojowej ładowanie ma ruszyć, LED STAT świeci ciągle.
   **Miganie 1 Hz = TS poza oknem**, czyli inny termistor albo zła kolejność pinów.
9. **Okno JEITA** (#18): schłodzić i podgrzać ogniwo poza 0–45 °C, potwierdzić, że ładowanie
   się zawiesza i że `NTC_FAULT` się ustawia.
10. **Watchdog** (#18, #20): po konfiguracji odczytać REG02/REG04 po kilku minutach i
    potwierdzić, że ICHG i VREG **nie** wróciły do 2040 mA / 4,208 V. Potwierdzić `WD_RST`
    na starcie sekwencji.
11. **`LONGFRED_PACK_MAH`** (#18): potwierdzić, że odpowiada wlutowanemu pakietowi.
    Jeśli karta pakietu nie deklaruje maksimum ≥ 1C, **tryb 0,9C zablokować**. Nawet przy
    Akyga 1C firmware **obcina ICHG do 960 mA** (#22).
12. **Wpięcie złącza ogniwa** (#18): J2 musi być **Molex PicoBlade**, nie JST GH —
    sprawdzić fizyczne pasowanie przy pierwszej płytce.
13. **Temperatura obudowy** (#18): ~960 mA + aktywne Wi-Fi, 30 min, pilot w dłoni, wobec
    limitu z EN 62368-1.
14. **PSEL** (#21): przy otwartej kołysce i porcie USB-A zmierzyć prąd wejściowy — ma być
    ≤ 500 mA, nie ~2 A.
15. **EStop przy zawieszonej magistrali** (#24): odłączyć OLED w trakcie transakcji albo
    trzymać SDA w niskim i potwierdzić, że GPIO15 nadal zatrzymuje pojazd.
16. **RSSI na USB vs bateria** (#28): różnica > 2–3 dB → ferryt na `/VIN_LDO`.
17. **USB-C** (#23): J1 na F.Cu, footprint USB4105, czoło na lewej krawędzi. Nie odwracać na B.Cu.
18. **nQON / ship mode** (#31): zwarcie SYS do GND (przez rezystor mocy, nie na sucho)
    ma zdjąć BATFET; odzysk po wpięciu USB. TP4 do potwierdzenia.

## Co zostało sprawdzone i jest poprawne

- **Load-share Q1** — kierunek diody pasożytniczej, dobór R30/R31, zachowanie w obu trybach.
  (Poprawny, ale po #18 usunięty razem z Q1 — zostaje tu jako ślad, że błąd nie leżał w analizie.)
- **Brak wiszących wejść CMOS** — firmware włącza wszystkie pull-upy MCP.
- **Odsprzęganie** — zgodne z wymogiem AoE (0,01–0,1 µF przy każdym układzie + bulk przy
  wejściu zasilania, `08-digital-electronics.md:2783-2788`). Jedna uwaga: 10 µF bulk warto
  mieć fizycznie przy pinach U1, nie tylko przy LDO — to jest „lokalna beczka ładunku”
  z `05-feedback-filters-oscillators.md:1026-1048`.
- **Ceramika, nie mylar** — AoE ostrzega, że zwijane kondensatory zachowują się jak
  indukcyjność przy HF (`01-foundations.md:2788-2793`); 0402/0201 ceramika jest OK.
- **Debounce przycisków** — MCP odpytywany co 10 ms z filtrem w firmware, enkoder dekoderem
  kwadraturowym; mieści się w granicy < 20 ms drgania styków z AoE.
- **GPIO10 jako wejście cyfrowe** (`/CHG_INT`), nie ADC — zgodne między `schematics.md` i firmware'em.
- **Kwarc** `Device:Crystal_GND24` + footprint 4-padowy — mapowanie padów 1/3 na kwarc,
  2/4 na masę potwierdzone w pliku footprintu.

## Uwaga metodyczna do `005`

*KiCad Like a Pro* rozstawia kondensatory **luźno**, grupuje R z R i C z C, i przenosi
układy na spód — wszystko dla montażu ręcznego (`04-esp32-clone.md:452-457`).
To jest **wprost sprzeczne** z ciasnym odsprzęganiem przy QFN. `longfred-v1` idzie na
montaż JLCPCB, więc obowiązuje odsprzęganie, nie wygoda lutownicy. Zapisane, żeby nikt
nie przeniósł tej reguły z książki.
