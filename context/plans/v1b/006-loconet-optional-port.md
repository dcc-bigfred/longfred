# 006 — Opcjonalny port LocoNet (rozszerzenie v1b)

Data: 2026-11-25, trasa `/LN_*` na In3 po przejściu na 6 warstw 2026-12-03 ([007](007-six-layers.md)). Wejście: [000-intro.md](000-intro.md) (priorytety, certyfikacja), [001-usb-version.md](001-usb-version.md) §6 (RED, EMC), [002-changes.md](002-changes.md) §3.5 (mapa pinów, wolne piny), [003-schematics.md](003-schematics.md) (strefy, obudowa), [005-nets.md](005-nets.md) (zasady kolejności na sieciach). Specyfikacja: Digitrax *LocoNet Personal Use Edition 1.0* (§10).

## 0. Decyzje (2026-11-25)

| # | Decyzja | Dlaczego |
|---|---|---|
| 1 | **Port LocoNet jest opcjonalnym rozszerzeniem v1b**, na osobnym arkuszu hierarchicznym `loconet.kicad_sch` | Praca przewodowa, gdy nie ma Wi-Fi (wystawy, spotkania FREMO, zatłoczone 2,4 GHz). Jeden arkusz łatwo dodać albo usunąć bez ruszania reszty schematu |
| 2 | **Bramka wydania:** elementy trafiają na płytkę w pcbnew, a decyzja o wydaniu płytki z LocoNet zapada po przymiarce (§7) | Lewy koniec płytki jest ciasny (J1, H4, ochrona ogniwa, dioda ładowania na B.Cu) |
| 3 | **Bez zasilania z RailSync.** Piny 1 i 6 RJ12 niepodłączone | §2. Pilot pracuje z ogniwa; w trybie przewodowym dongle i boost są wyłączone, więc ogniwo wystarcza na ~30 h |
| 4 | **Zmiany pod EMC przyjęte:** dwukierunkowa TVS, łagodne zbocze nadajnika, kondensator RF przy gnieździe (C77, montowany), szeregowa dioda w nadajniku | §8. Nowy port z długim kablem dokłada badania z EN 55032 / EN 55035 |
| 5 | **Zabezpieczenie przed zablokowaniem magistrali** (C75, sprzężenie AC bazy nadajnika) | Linia w stanie niskim > 100 ms to DISCONNECT dla całej makiety. Błąd firmware pilota nie może zatrzymać cudzego układu (000 §6, pomyłka nie prowadzi do niebezpiecznego stanu) |

Oznaczenia elementów są propozycją, kontynuują numerację schematu z 2026-11-25 (ostatnie zajęte: C71, D8, J14, Q7, R71, U10). Po adnotacji KiCad liczy się rola.

## 1. LocoNet — parametry z specyfikacji

| Parametr | Wartość (LocoNet PE 1.0) | Skutek w projekcie |
|---|---|---|
| Złącze | RJ12 6P6C: **1 RAIL_SYNC−, 2 GND, 3 LOCONET−, 4 LOCONET+, 5 GND, 6 RAIL_SYNC+** | 3 i 4 zwarte przy gnieździe (tryb single-ended, niewrażliwy na odwrócenie kabla); 2 i 5 do GND |
| Stan spoczynku (MARK) | linia > 4,0 V; nominalnie +12 V, maks. +24 V | Wejście komparatora przy 24 V: 3,08 V (< 3,3 V) |
| SPACE | linia < 4,0 V | — |
| Histereza odbiornika | 1,0 V wokół 4,0 V | Progi 4,50 V ↑ / 3,45 V ↓ (§3.1) |
| Impedancja wejścia | ≥ 47 kΩ do GND | 172 kΩ; obciążenie linii ~70 µA przy 12 V |
| Podciągnięcie | jedno w sieci, zwykle w centrali: źródło 15 mA z +12 V | Pilot nie podciąga i nie zasila się z linii danych |
| Nadajnik | otwarty kolektor do GND; ≥ 50 mA przy ≤ 1,6 V; ≥ 35 V w stanie OFF | ~1,25 V przy 50 mA; BC847B 45 V + BAT54WS 30 V w szeregu |
| Zbocza | narastanie w obszarze 2–7 V ≥ 0,35 V/µs; opadanie ≥ 0,75 V/µs | C77 1 nF przy 15 mA: 15 V/µs ✓; opadanie ~1 µs (C76): ~10 V/µs ✓ |
| Ramka | 16,66 kbaud ±1,5 %, 8N1, LSB first, half-duplex, kolizje przez echo | Sprzętowy USART |
| Dostęp | CD backoff 20 bitów (1,2 ms), master delay +6 bitów, priorytet do 20 bitów, BREAK 15 bitów po kolizji | Firmware, timer SCT (§5) |
| DISCONNECT | SPACE > 100 ms; po nim 250 ms startup backoff | Detekcja podłączenia bez osobnego pinu (§3.4); granica dla zabezpieczenia przed blokadą (§3.2) |
| RailSync | do 15 mA, tylko przy napięciu > 7 V; jałowo 12–26 V. Na gniazdach pilotów często lokalna kopia z ograniczeniem prądu | §2 |

## 2. Zasilanie — bez RailSync

| Źródło | Dostępne | Ocena |
|---|---|---|
| Linia danych (3, 4) | 0 — 15 mA to terminacja magistrali | Pobór ściągałby linię w stronę SPACE |
| RailSync (1, 6) | ≤ 15 mA przy > 7 V: 105 mW (7 V) … ~180 mW (12 V) | Odrzucone, powody niżej |
| Uhlenbrock LocoNet-T | wg dccwiki bez RailSync; zasilanie z zasilacza wtyczkowego (~500 mA łącznie, instrukcja Luisa); co jest na pinach 1/6 — [DO WERYFIKACJI] | Niepewne źródło |
| Z21 i inne centrale | [DO WERYFIKACJI] | — |

Powody odrzucenia RailSync:

1. SGM41511: IINDPM min. 100 mA, VINDPM maks. 5,4 V (v1a `charging.md`). Pobór 15 mA z 12 V wymaga ogranicznika, UVLO 7 V, buck do 5 V i współpracy dwóch pętli regulacji — ryzyko pracy cyklicznej.
2. Wejście z LocoNet na VBUS ładowarki wymaga idealnej diody na torze USB-C; bez niej napięcie wraca na pin VBUS J1 (niezgodne z USB-C) i oszukuje detekcję `/USB0_VBUS` (pin 78).
3. Port stałby się też portem zasilania DC (dodatkowe badania odporności), a buck — kolejnym źródłem emisji na kablu (§8).
4. RailSync często nie ma albo jest dzielony między wiele pilotów.

**Budżet w trybie przewodowym** (dongle i boost U9 wyłączone, `USB_A_EN` = 0):

| Odbiornik | Prąd z ogniwa |
|---|---|
| MCU bez PHY HS (USB1 wyłączony) | 8–15 mA |
| OLED | ~20 mA |
| Reszta (LDO, ekspandery, pull-upy) | ~2 mA |
| Interfejs LocoNet (U11 5 µA, Vref 28 µA, baza Q8 tylko przy nadawaniu) | < 0,1 mA |
| **Razem** | **~30–37 mA → ~30–37 h z 1100 mAh** (Wi-Fi: ~10,5 h, 002 §7.1) |

Wartości z kart katalogowych, nie z pomiaru — do potwierdzenia przy bring-upie (R64 0 Ω nie mierzy tego trybu; prąd ogniwa mierzyć na J12).

## 3. Układ (arkusz `loconet.kicad_sch`)

### 3.1 Odbiornik

```
J15.3 ‖ J15.4 = /LN_DATA ─┬─ D9 SMF24CA (dwukier.) ─ GND
                          ├─ C77 1 nF ─ GND
                          └─ R72 150k ─ /LN_SENSE ─┬─ R73 22k ─ GND
                                                   ├─ C72 100 pF ─ GND
                                                   ├─ R74 470k ─ U11.OUT   (histereza)
                                                   └─ U11.IN+
+3V3 ─ R75 100k ─ /LN_VREF ─┬─ R76 20k ─ GND
                            ├─ C73 100 nF ─ GND
                            └─ U11.IN−
U11.OUT = /LN_RX → (sheet pin LN_RX) → U1.74
```

Rachunek [ANALIZA]: G = 1/150k + 1/22k + 1/470k = 54,25 µS. IN+ = 0,1229·V_line (OUT = 0) albo 0,1229·V_line + 0,1294 V (OUT = 1). Vref = 3,3 · 20/120 = 0,550 V.

| | Wartość |
|---|---|
| Próg narastający (OUT 0 → 1) | 0,550 / 0,1229 ≈ **4,47 V** |
| Próg opadający (OUT 1 → 0) | (0,550 − 0,1294) / 0,1229 ≈ **3,42 V** |
| Histereza / środek | 1,05 V / 3,95 V (wymóg: 1,0 V wokół 4,0 V) |
| IN+ przy 24 V, OUT = 1 | 3,08 V |
| Filtr wejścia | 19,2 kΩ · 100 pF ≈ 1,9 µs (bit 60 µs) |
| Impedancja od strony linii | 172 kΩ |

Polaryzacja: MARK (linia wysoko) → OUT wysoko → RX w spoczynku wysoko. Odbiornik nie odwraca, RXPOL = 0.

### 3.2 Nadajnik z zabezpieczeniem przed blokadą

```
U1.77 FC2_TXD ─ R77 1k (przy U1) ─ /LN_TX (sheet pin) ─ C75 4,7 µF ─ /LN_TX_B ─┬─ Q8.B (BC847B)
                                                                               ├─ R78 10k ─ GND
                                                                               ├─ C76 1 nF ─ GND
                                                                               └─ D10 BAT54WS: katoda do bazy, anoda do GND
Q8.C ─ D11 BAT54WS (katoda do Q8.C) ─ R79 10 Ω 0603 ─ /LN_DATA          Q8.E ─ GND
```

- **Nadawanie odwrócone:** TX wysoko → Q8 przewodzi → linia nisko. USART w FC2 z **TXPOL = 1**, tak żeby w spoczynku pin był nisko i Q8 wyłączony. [DO WERYFIKACJI w UM11126: bity TXPOL/RXPOL w USART CFG, BREAK przez TXBRKEN.]
- **Spadek przy 50 mA:** V_CE(sat) ~0,15 V + BAT54WS ~0,6 V + 10 Ω · 50 mA = 0,5 V → ~1,25 V (wymóg ≤ 1,6 V). Przy 15 mA (typowa terminacja) ~0,75 V.
- **Zabezpieczenie przed blokadą [ANALIZA, do symulacji]:** τ = R77·C75 = 4,7 ms. Najdłuższy poprawny stan niski to BREAK (15 bitów = 0,9 ms): prąd bazy spada z ~2,6 do ~2,2 mA, Q8 nasycony. Gdy TX utknie wysoko, prąd bazy spada poniżej progu podtrzymania 15 mA po ~15–20 ms → linia zwolniona przed progiem DISCONNECT (100 ms). D10 rozładowuje C75 po powrocie TX do zera. Przy długich ciągach bajtów z przewagą zer C75 częściowo się ładuje: przy 90 % czasu w stanie niskim na linii prąd bazy ~0,3 mA, β ≥ 200 → ≥ 60 mA — wystarcza. Gdyby to przeszkadzało, w miejsce C75 wlutować 0 Ω (ten sam footprint 0603).
- **C76 1 nF:** opadanie zbocza ~1 µs (R77·C76). Ogranicza widmo na kablu (§8), wymóg ≥ 0,75 V/µs spełniony.
- **D11:** blokuje prąd przy ujemnym napięciu na pinach 3/4 (np. wpięcie w inną magistralę na RJ12). Bez niej złącze C–B Q8 i D10 przewodziłyby z GND do linii.
- **Stan bez zasilania / w resecie:** pin 77 w stanie Z (karta: reset state Z), R78 trzyma bazę przy GND → linia zwolniona.

### 3.3 Piny MCU

| Sieć | Pin | Port | Funkcja | Uwagi |
|---|---|---|---|---|
| `/LN_RX` | **74** | PIO0_20 | **FC7_RXD_SDA_MOSI_DATA (f7)**; alternatywnie SCT0_GPI2 (f4), CTIMER_INP15 (f3) | Lewy bok, dolny narożnik — obok wiązki W3 |
| `/LN_TX_MCU` | **77** | PIO1_25 | **FC2_TXD_SCL_MISO_WS (f1)** | Dolny bok, lewy narożnik |
| `/LN_RX_SCT` (opcja) | **76** | PIO0_21 | SCT0_GPI3 (f4) | Przez R80 0 Ω **DNP**. Detekcja nośnej i backoff w SCTimer albo programowy UART |

Nadawanie przez FC2, odbiór przez FC7 — oba Flexcommy wolne (zajęte: FC0 ISP/UART, FC1 I²C, FC3 SPI ekranu, FC8 HS SPI). Echo z linii wraca do FC7. Na lewym i dolnym boku nie ma pary RXD/TXD jednego Flexcommu na wolnych pinach: FC7_TXD to PIO0_19 (pin 90, `/EPD_BUSY`) albo PIO1_30 (pin 65, `USB_A_OC`), FC4_RXD to PIO0_5 (pin 88, ISP). Funkcje sprawdzone w tab. 3 karty LPC55S6x Rev 2.5; piny 74, 76, 77 są na liście wolnych w 002 §3.5.

Bez LocoNet piny 74, 76, 77 zostają wolne (no-connect na symbolu U1), jak dziś.

### 3.4 Detekcja podłączenia

Bez kabla R73 ściąga `/LN_SENSE` do zera → RX stale nisko = DISCONNECT wg specyfikacji. Firmware: RX wysoko > 250 ms → tryb przewodowy (`USB_A_EN` = 0, USB1 wyłączony); RX nisko > 100 ms → rozłączenie. Osobny pin nie jest potrzebny. Wybudzanie ze snu: PINT na pinie 74 — PINT ma jeden wolny kanał (002 §3.5.1). [DO WERYFIKACJI w UM11126: czy PINT odczytuje pin ustawiony na funkcję Flexcomm; jeśli nie — R80 i pin 76.]

### 3.5 Interfejs arkusza

| Pin arkusza | Kierunek | Sieć na korzeniu | Do |
|---|---|---|---|
| `LN_RX` | wyjście | `/LN_RX` | U1.74 |
| `LN_RX_SCT` | wyjście | `/LN_RX_SCT` | U1.76 (R80 na arkuszu `loconet`, na płytce przy U1) |
| `LN_TX` | wejście | `/LN_TX` | R77 → U1.77 (R77 na korzeniu przy U1, jak R58/R59) |
| zasilanie | — | +3V3, GND (globalne) | — |

R77 stoi na korzeniu, bo należy do pinu MCU (rezystor u źródła, 005 „Zasady”). Na korzeniu sieć między U1.77 a R77 to `/LN_TX_MCU`.

## 4. BOM

| Ref | Wartość / część | Obudowa | LCSC | Ilość | Miejsce | Rola |
|---|---|---|---|---|---|---|
| J15 | RJ12 6P6C, kątowe, EVERCOM 5303-6P6C (12 × 13,04 × 11,5 mm) | THT | C3097718 | 1 | lewa krawędź, F.Cu (§6) | Gniazdo LocoNet. Alternatywa: EVERCOM 5301-6P6C C3097716 (13,3 × 18,05 × 11,45 mm). Kit: może być DNP do wlutowania przez użytkownika |
| D9 | SMF24CA, TVS dwukierunkowa, 24 V / 38,9 V | SOD-123FL | C123811 | 1 | ≤ 3 mm od J15.3/4 | ESD i przepięcia; dwukierunkowa — nie przewodzi przy ujemnym napięciu na linii |
| C77 | 1 nF 50 V X7R | 0402 | C14442 | 1 | ≤ 2 mm od J15.3/4, masa przy J15.2/5 | Zwiera RF wspólny z kabla (EN 55035 CS, EFT) |
| R72 | 150 kΩ 1 % | 0402 | C25755 | 1 | przy D9 | Górny rezystor dzielnika RX |
| R73 | 22 kΩ 1 % | 0402 | C25768 | 1 | przy U11.IN+ | Dolny rezystor dzielnika |
| R74 | 470 kΩ 1 % | 0402 | C25790 | 1 | przy U11 | Histereza |
| C72 | 100 pF C0G | 0402 | C1546 | 1 | ≤ 1 mm od U11.IN+ | Filtr RC wejścia |
| R75 | 100 kΩ 1 % | 0402 | C25741 | 1 | przy U11 | Vref górny |
| R76 | 20 kΩ 1 % | 0402 | C25765 | 1 | przy U11 | Vref dolny (0,55 V) |
| C73 | 100 nF | 0402 | C1525 | 1 | przy U11.IN− | Filtr Vref |
| U11 | TLV7011DBVR, komparator push-pull, 260 ns, 5 µA | SOT-23-5 | C702117 | 1 | ≤ 15 mm od J15 | Odbiornik. Alternatywa: TLV7031DBVR C2869832 (3 µs, 315 nA, większy stan) |
| C74 | 100 nF | 0402 | C1525 | 1 | ≤ 1 mm od U11.V+ | Odsprzęganie |
| Q8 | BC847B, NPN 45 V | SOT-23 | C57668 | 1 | ≤ 10 mm od J15 | Nadajnik, otwarty kolektor |
| R77 | 1 kΩ | 0402 | C11702 | 1 | ≤ 2 mm od U1.77 (korzeń) | Rezystor u źródła, τ z C75/C76 |
| C75 | 4,7 µF 10 V | 0603 | C1705 | 1 | przy Q8 | Zabezpieczenie przed blokadą (albo 0 Ω) |
| C76 | 1 nF | 0402 | C14442 | 1 | przy Q8.B | Łagodne zbocze (EMC) |
| R78 | 10 kΩ | 0402 | C25744 | 1 | przy Q8 | Baza do GND |
| D10 | BAT54WS | SOD-323 | C124205 | 1 | przy Q8.B | Rozładowanie C75, ograniczenie bazy |
| D11 | BAT54WS | SOD-323 | C124205 | 1 | między Q8.C a R79 | Blokada prądu wstecznego |
| R79 | 10 Ω | 0603 | C22859 | 1 | między D11 a /LN_DATA | Ograniczenie prądu ESD w kolektorze |
| R80 | 0 Ω, **DNP** | 0402 | C17168 | 1 | przy U1.74/76 | Drugi pin RX (SCT) |

Razem 21 pozycji (20 montowanych + R80 DNP). Koszt części ~1,1 USD/szt. Pozycje extended w JLCPCB (opłata za załadunek): TLV7011, SMF24CA, BC847B, 150 kΩ, 470 kΩ; J15 jako THT — montaż ręczny albo DNP w kicie. Nowe footprinty: RJ12 EVERCOM 5303-6P6C (sprawdzić w bibliotece JLC / rysunku C3097718), SOD-123FL.

## 5. Kolejność na sieciach (uzupełnienie 005)

Diagram połączeń pin do pinu, strefy bliskości A–D i szkic rozmieszczenia: [006-loconet-wiring.svg](006-loconet-wiring.svg) (PNG obok; generator `tools/loconet-wiring-diagram.py`, `python3 tools/loconet-wiring-diagram.py <wyjście.svg>`).

![Połączenia i rozmieszczenie portu LocoNet](006-loconet-wiring.png)

| Sieć | Kolejność | Dlaczego |
|---|---|---|
| `/LN_DATA` | J15.3 ‖ J15.4 (zwarte przy gnieździe) → D9 ‖ C77 → R72; odgałęzienie → R79 → D11 → Q8.C | Klampa i C przy złączu, zanim cokolwiek innego. Ścieżka 0,3 mm (do 50 mA) |
| GND LocoNet | J15.2 ‖ J15.5 → ≥ 2 przelotki do In1 i In4 przy każdym pinie; masy D9, C77 przy tych przelotkach | Pierwsza droga wyładowania z kabla |
| `/LN_RS−`, `/LN_RS+` | J15.1, J15.6 — NC | 12–26 V przebiegu DCC: odstęp ≥ 0,5 mm od innych sieci |
| `/LN_SENSE` | R72 → węzeł (R73 ‖ C72 ‖ R74) → U11.3 | Węzeł wysokoimpedancyjny ≤ 3 mm, przy komparatorze |
| `/LN_VREF` | +3V3 → R75 → węzeł (R76 ‖ C73) → U11.4 | — |
| VCC U11 | +3V3 → C74 → U11.5; U11.2 → GND | Pinout DBV: 1 OUT, 2 V−, 3 IN+, 4 IN−, 5 V+ [sprawdzić w karcie TLV7011] |
| `/LN_RX` | U11.1 → długa linia ~50 mm (In3, [007](007-six-layers.md) §4) → U1.74; opcjonalnie R80 → U1.76 | Sygnał CMOS 3,3 V, niska impedancja. ≥ 5 mm od L4, L6 i węzłów SW U3/U9 |
| `/LN_TX_MCU` → `/LN_TX` | U1.77 → R77 (≤ 2 mm) → długa linia obok `/LN_RX` → C75 | Rezystor u źródła |
| `/LN_TX_B` | C75 → Q8.B ‖ R78 ‖ C76 ‖ D10 | Węzeł bazy mały, przy Q8 |
| Q8.E | → GND, przelotka przy padzie | — |

Szerokości: `/LN_DATA` i odgałęzienie do Q8 0,3 mm; reszta 0,2 mm (Default).

## 6. Rozmieszczenie (orientacyjnie, ±3 mm)

Lewy koniec płytki = dół pilota, tam gdzie port ładowania; kabel wychodzi spod dłoni.

| Element | Miejsce | Uwagi |
|---|---|---|
| **J15** | F.Cu, **x ≈ 20–33, y ≈ 46,5–58,5**, czoło ~2 mm poza krawędzią (jak J11), zatrzask od strony dna | Wysokość 11,5 mm przy 14,6 mm miejsca pod F.Cu (`build_case.py`: F.Cu z = −1,6, dno z = −16,2). Narożnik wnętrza R 5 mm: punkt (22; 58,5) w odległości 4,8 mm od środka łuku (26; 55,8) — mieści się na granicy |
| D9, C77, R72 | ≤ 3 mm od J15.3/4 | — |
| U11, R73–R76, C72–C74 | ≤ 15 mm od J15, F.Cu | Nad ciągłą GND na In1 |
| Q8, C75, C76, R78, D10, D11, R79 | ≤ 10 mm od J15 | — |
| R77, R80 | przy U1.77 / U1.74–76 | Lewy dolny narożnik U1 |

Kolizje do sprawdzenia w pcbnew (stan z `longfred-v1b.kicad_pcb` 2026-11-25):

- F.Cu w obrysie J15: RT1 (34,1; 58,3), RT2 (33,7; 56,8), RT3 (34,7; 46,6), R68 (36,2; 56,9), Q6 (39,0; 60,3). RT3 ma zostać przy ogniwie J2 (003 §2.1) — przy J2 na x 60,5 i tak trzeba go przesunąć.
- B.Cu (piny THT i kołki J15): układ diody ładowania Q2–Q4, R46–R51 (x 29–35, y 49–56). D3 (38,6; 52,3) zostaje poza obrysem, otwór LED w obudowie bez zmian.
- J1 (USB-C, y 36,5–45,5): przy obu wtykach wpiętych naraz ~0,6 mm między wtykiem USB-C (~12 mm szerokości) a RJ12 (~9,7 mm). Przesunięcie J1 o 2–3 mm w górę (y ≈ 38) daje zapas; H4 (26,1; 31,9) ogranicza od góry.
- Obudowa: otwór w ścianie końcowej ~7 × 10 mm z kołnierzem przenoszącym siłę z kabla na obudowę.
- Trasa `/LN_RX`, `/LN_TX` (~50 mm) przez strefę ładowarki: na In3, rzut ≥ 5 mm od L4/węzła SW U3, bez przecinania w poprzek pasa 5 V na In2 (007 §3).

**Wariant zapasowy, gdyby RJ12 się nie zmieścił:** gniazdo jack 3,5 mm (tip = LocoNet, tuleja = GND) i kabel przejściowy na RJ12. LocoNet PE §k przewiduje wtyk stereo 1/4" z tym przypisaniem; zwarcie tip–ring przy wkładaniu jest bezpieczne, bo linia ma terminację 15 mA. Wymaga osobnej decyzji (niestandardowe złącze w kicie).

## 7. Bramka wydania — decyzja w pcbnew

Elementy z §4 wchodzą na płytkę razem z resztą v1b. Płytka wychodzi z LocoNet, jeśli:

- [ ] J15 mieści się w obrysie z §6 bez kolizji 3D z obudową i z wtykiem USB-C;
- [ ] RT1–RT3, R68, Q6 i układ diody ładowania dają się przenieść bez łamania 003 §2.1 (Q6 ≤ 10 mm od J2/J12, RT3 przy ogniwie, pętla `/BAT_N` krótka);
- [ ] `/LN_RX` i `/LN_TX` mają trasę na In3 ≥ 5 mm od węzłów SW, bez przecinania pasa 5 V na In2 i bez przelotek w korytarzu USB (y 26–29);
- [ ] DRC czysty, przelotki GND przy J15.2/5 i szew masy przy krawędzi zachowane.

Jeśli nie: arkusz `loconet` schodzi ze schematu, R77 z korzenia (R80 jest na arkuszu `loconet`), piny 74, 76, 77 dostają no-connect. W symbolu `longfred:LPC55S69JBD100K` te piny zmieniono 2026-11-25 z `no_connect` na `LN_RX` (wejście), `LN_RX_SCT` (wejście), `LN_TX` (wyjście) — bez LocoNet przywrócić `PIO0_20`, `PIO0_21`, `PIO1_25` z typem `no_connect`, inaczej ERC zgłosi niepodłączone piny. Reszta v1b się nie zmienia — dlatego interfejs to trzy linie i wspólne +3V3/GND.

## 8. CE / EMC

| Akt | Skutek LocoNet |
|---|---|
| RED 2014/53/UE | **Bez zmian.** LocoNet to transmisja przewodowa, bez celowej emisji fal radiowych (art. 2 ust. 1 pkt 1). [WNIOSEK] Argument z 001 §6.1 się wzmacnia: pilot ma pełną funkcję główną bez radia, Wi-Fi to opcjonalne rozszerzenie wpinane przez użytkownika (RED Guide §1.6.3.1, „Non-radio products which function with radio equipment” — oprzeć na Supplementary Guidance, 001 §6.3). Warunek: dokumentacja i sprzedaż opisują wyrób jako pilota LocoNet z portem rozszerzeń, nie jako pilota Wi-Fi |
| EMC 2014/30/UE | Nadal ocena wewnętrzna (załącznik II). Rośnie zakres: nowy port z kablem > 3 m, druga konfiguracja badań (tabela niżej) |
| LVD 2014/35/UE | Bez zmian: magistrala ≤ 24 V, RailSync ≤ 26 V, poniżej 75 V DC |
| CRA 2024/2847 | Bez zmiany klasyfikacji (pilot już ma połączenie z siecią). Do modelu zagrożeń: wejście LocoNet — parser odporny na błędne i złośliwe komunikaty |

| Badanie | Co dochodzi | Środek w układzie |
|---|---|---|
| EN 55032, emisja przewodzona | Jeśli laboratorium uzna port za „wired network port”: emisja wspólna na kablu 150 kHz–30 MHz, klasa B. **Klasyfikacja portu [DO WERYFIKACJI z laboratorium]** — to jedyna pozycja, która realnie zmienia wycenę | C76 (zbocze ~1 µs), C77, krótka masa przy J15; w trybie przewodowym boost U9 wyłączony |
| EN 55032, emisja promieniowana | Kabel LocoNet jako antena dla szumu masy | Jak wyżej; LocoNet w spoczynku jest cichy (brak ruchu = brak zboczy) |
| EN 55035, ESD | Styki RJ12 (zagłębione — raczej wyładowanie w powietrzu) | D9, R79, przelotki GND przy J15.2/5 |
| EN 55035, EFT | 0,5 kV cęgami na kablu > 3 m | D9, C77, filtr R72/C72, histereza komparatora |
| EN 55035, zaburzenia przewodzone RF | 0,15–80 MHz, 3 V na kablu > 3 m | C77, C72, histereza |
| EN 55035, udary | tylko kable wychodzące na zewnątrz budynku — [WNIOSEK] nie dotyczy | D9 i tak ogranicza do 38,9 V |

Konfiguracje do badań: (1) Wi-Fi z donglem i ładowarką z instrukcji, (2) LocoNet z centralą albo symulatorem z terminacją 15 mA i kablem typowej długości. Albo jedna najgorsza z uzasadnieniem w dokumentacji technicznej.

Kryteria działania (dopisać do 002 §5.6):

- A (ciągłe zaburzenia): żadna komenda nie ginie, brak DISCONNECT, brak fałszywego przejścia w tryb Wi-Fi.
- B (EFT, ESD): retransmisje dozwolone, powrót bez interwencji użytkownika, **linia nigdy nie zostaje zablokowana** w stanie niskim > 100 ms (C75 + watchdog).

## 9. Firmware (zakres, nie implementacja)

- FC2 USART TX i FC7 USART RX, 16 666 baud, 8N1; TXPOL = 1, RXPOL = 0. Pin 77 przełączać na FC2 dopiero po ustawieniu TXPOL.
- Echo: każdy nadany bajt porównać z odebranym przez FC7; różnica → BREAK 15 bitów (TXBRKEN) i ponowna próba.
- CD backoff 1,2 ms od ostatniego SPACE, master delay 360 µs, priorytet do 20 bitów; ≥ 25 prób i ≥ 15 ms na próbę przed zgłoszeniem błędu. Timer w SCT (pin 76 przez R80 albo PINT na 74).
- Detekcja podłączenia wg §3.4; tryb przewodowy wyłącza `USB_A_EN` i USB1.
- Sloty: odświeżanie prędkości co ~100 s (purge ~200 s w DT200).
- Watchdog: reset → pin 77 w stanie Z → R78 wyłącza Q8.

## 10. Do sprawdzenia przed rysowaniem

- [ ] UM11126: TXPOL/RXPOL, TXBRKEN w USART; PINT na pinie z funkcją Flexcomm.
- [ ] Karta TLV7011: pinout DBV, zachowanie wejść bez zasilania (pilot wyłączony: do martwej szyny +3V3 wpływa przez R72 i diodę ESD najwyżej kilkadziesiąt µA — zmierzyć przy bring-upie).
- [ ] Rysunek EVERCOM 5303-6P6C (C3097718): rozstaw pinów, kołki, położenie czoła; footprint i model 3D.
- [ ] Pinouty innych magistral na RJ12 (XpressNet i in.) — jeśli któraś ma zasilanie na pinie 2 albo 5, zwarcie 2–5 na płytce zewrze jej zasilanie. Ostrzeżenie w instrukcji i na obudowie („tylko LocoNet”).
- [ ] Symulacja nadajnika (C75, D10, C76): czas zwolnienia przy zablokowanym TX, nasycenie Q8 przy BREAK i długich ciągach zer.
- [ ] Laboratorium: klasyfikacja portu LocoNet w EN 55032/EN 55035.

## 11. Źródła

- Digitrax, *LocoNet Personal Use Edition 1.0* — https://www.digitrax.com/support/loconet/loconetpersonaledition.pdf (§ Physical, Electrical a–k, Network Timing)
- Digitrax KB714, LocoNet Overview — https://digitrax.com/tsd/KB714/loconet-overview
- Digitrax, Throttle Jacks vs. LocoNet Jacks — https://digitrax.com/tsd/layout-power-and-wiring/universal-panels-easy-access-to-loconet/throttle-jacks-vs-loconet-jacks
- dccwiki, Uhlenbrock (LocoNet-T / LocoNet-B) — https://dccwiki.com/Uhlenbrock
- Uhlenbrock Luisa, instrukcja (Bes62280) — https://www.uhlenbrock.de/de_DE/service/download/handbook/de/Bes62280.pdf
- NXP LPC55S6x, karta Rev 2.5, tab. 3 — `context/datasheets/C5194741-LPC55S69JBD100K/LPC55S6x-DS-Rev2.5.md`
- RED Guide 2018 — `context/others/RED-Guide-2014-53-EU-2018-06-05.md`
