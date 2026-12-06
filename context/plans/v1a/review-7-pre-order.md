# Review 7 — longfred-v1a przed zamówieniem w JLCPCB

Przegląd schematu i PCB [longfred-v1a](../longfred-v1a/longfred-v1a/) oraz płytek pomocniczych
[connector](../longfred-v1a/connector/connector/) i
[rotary-connector](../longfred-v1a/rotary-connector/rotary-connector/) pod kątem blokerów zamówienia.
Poprzedni przegląd: [review-6.md](review-6.md). Formularz: [jlcpcb-order.md](jlcpcb-order.md).

Stan plików z 2026-11-12: commit `2f28a7d`, drzewo robocze czyste. Firmware `longfred/crates/firmware`:
commit `e9b08b8`, bez zmian od review-5.

Wszystkie kontrole szły na kopii w `/tmp`. Żaden plik projektu nie był modyfikowany.

## Werdykt

**Płytkę główną można zamawiać: nie znalazłem blokera.** Blokuje jedna rzecz poza nią: płytka enkodera
`rotary-connector` ma błąd DRC (punkt 1), a bez niej enkoder nie ma jak usiąść na płytce głównej.

| Pytanie | Odpowiedź |
|---------|-----------|
| Czy płytka jest elektrycznie poprawna? | **Tak.** DRC 0 naruszeń i 0 niepołączonych, ERC 0 błędów, 0 zwarć sieci, netlista sprawdzona pin po pinie z pinoutami U1, U2, U3, U4, U5/U6, D1, J1, Y1 i J10 |
| Czy się uruchomi? | **Tak.** Tor ogniwo → U3 → kołyska J3 → U4 → +3V3 jest kompletny, EN ma 10 kΩ + 1 µF, GPIO8 i GPIO9 są podciągnięte, kwarc i flash są podłączone poprawnie. Bez kołyski (albo zworki) na J3 płytka nie wstanie |
| Czy przyciski zadziałają? | **Sprzętowo tak, z obecnym firmware nie.** 14 przycisków, joystick i dźwignia kierunku są poprawnie na U5/U6, ale firmware nadal mówi do MCP23017 (punkt 5) |
| Czy enkoder zadziała? | **Tak, po poprawce płytki enkodera** (punkt 1). Połączenia J7 ↔ J7 i pady SW15 zgadzają się między obiema płytkami |
| Czy wyświetlacz zadziała? | **OLED 0,91" I2C na J5: tak, od razu.** Szkło na J10 i moduł Waveshare na J9 są podłączone poprawnie, ale firmware nie ma sterownika SPI (punkt 5) |
| Czy ładowanie zadziała? | **Tak, bez firmware.** Tylko z pakietem 3-przewodowym z NTC; bez termistora U3 nie ładuje (zamierzone) |
| Czy dioda będzie sygnalizować? | **Tak.** D2 świeci przy ładowaniu. D3 (lutowana ręcznie): czerwona przy ładowaniu, zielona po zakończeniu, zgaszona bez USB |
| Czy Wi-Fi i antena zadziałają? | **Tak.** Sieć C14–L1–C15 i tor do u.FL są poprawne, masa na In1 jest ciągła pod całą linią. Na zwykłym stosie strata niedopasowania jest większa, niż zakłada [jlcpcb-order.md](jlcpcb-order.md) (punkt 3) |
| Czy jest bezpieczna dla użytkownika? | **Tak, z pakietem z PCM i NTC.** Uwagi w sekcji „Bezpieczeństwo” |
| Czy pliki produkcyjne są aktualne? | **Tak.** Gerbery, wiercenia, BOM i CPL w `build/` są identyczne ze świeżym eksportem |

## Lista zaleceń

| # | Waga | Gdzie | Zalecenie |
|---|------|-------|-----------|
| 1 | **blokuje płytkę enkodera** | `rotary-connector`, ścieżka `/ENC_A` na B.Cu | Odstęp 0,11 mm od padu S2 (GND). Zwęzić ścieżkę do 0,2 mm albo odsunąć, DRC, nowe Gerbery |
| 2 | ważne | Y1, C255942 | W magazynie JLCPCB zostały 133 sztuki (21 października było 1436). Zamawiać szybko albo mieć zamiennik |
| 3 | ważne, decyzja | tor antenowy, formularz | Na zwykłym stosie linia ma około 70 Ω i strata to około 0,4–0,5 dB, nie 0,1 dB. Działa; do decyzji, czy dopłacić za JLC04161H-3313 |
| 4 | ważne | J2, pakiet | Przed pierwszym wpięciem ogniwa sprawdzić miernikiem kolejność przewodów. Płytka nie ma ochrony przed odwrotną polaryzacją |
| 5 | **firmware** | `longfred/crates/firmware` | Sterownik TCA9555, kierunek na dwóch bitach, GPIO10, SGM41511, wyświetlacz SPI. Nie blokuje zamówienia, blokuje działanie pilota |
| 6 | do potwierdzenia | SW17, H1, H4, FP1–FP6 | Reset jest nieobsadzany, otwory M3 i fiducjały zniknęły z płytki. Potwierdzić, że to zamierzone |
| 7 | niska | `rotary-connector`, `connector` | Pusty schemat płytki enkodera, otwór Ø 8 mm przesunięty o 0,3 mm, nieodświeżone nazwy sieci płytki złącza |
| 8 | dokumentacja | [jlcpcb-order.md](jlcpcb-order.md) | Dopisać płytkę enkodera, SW17 i J12 na liście części poza montażem |

Przed zamówieniem: punkt 1 (dla płytki enkodera) i decyzje z punktów 3 i 6. Punkt 2 to powód, żeby nie
zwlekać. Punkty 4 i 5 przy uruchomieniu.

---

## Wyniki kontroli

- **ERC** (`kicad-cli` 10.0.6, wszystkie poziomy): 0 błędów, 4 ostrzeżenia, te same co w review-6
  (symbole U1, U3, U4 spoza biblioteki `longfred`).
- **DRC z przelaniem stref, wszystkie poziomy:** 0 naruszeń, 0 niepołączonych.
- **Parytet schemat–płytka:** 3 ostrzeżenia. SW15 ma na płytce footprint `..._H20mm_Hole`, a na schemacie
  `..._H20mm`, i różni się flagą DNP. SW17 różni się flagą „wyklucz z BOM”. Żadne nie zmienia plików
  produkcyjnych: obie części są poza BOM i poza CPL.
- **Konnect `find_shorted_nets`:** 0 zwarć.
- **Konnect `validate_for_manufacturing` (JLCPCB):** READY dla płytki głównej, NOT READY dla `rotary-connector`.
- **Konnect `run_design_review`:** status `complete`, 6 arkuszy, 215 symboli. Werdykt „NOT READY” tylko
  z heurystyki „brak 100 nF na VBUS przy D1” (opcjonalne, review-5 #10). Reszta to fałszywe alarmy znane
  z review-6: pull-upy I2C i kondensatory +3V3 są na arkuszu głównym, pary TP1/SW8 i C22/TP4 leżą po
  przeciwnych stronach płytki.
- **Gerbery i wiercenia:** świeży eksport z zapisanej płytki różni się od `build/*-gerbers.zip` wyłącznie
  datą w nagłówku, dla wszystkich trzech płytek. Wiercenia są już w osobnych plikach PTH i NPTH.
- **BOM i CPL:** 43 pozycje, 110 elementów, 110 wierszy CPL (83 Top, 27 Bottom). Każdy element BOM ma
  wiersz w CPL i odwrotnie, bez duplikatów, każda pozycja ma numer LCSC. CPL zgodny ze świeżym eksportem.
  R22 jest raz (review-6 #1 zamknięte).
- **Magazyn JLCPCB, 2026-11-12:** sprawdzone 17 z 43 numerów (układy, złącza, kwarc, dławik, ferryt,
  przyciski). Wszystkie dostępne. Drobnicy RLC nie sprawdzałem.

Zmiany od review-6, porównane na netliście i na miedzi: dźwignia kierunku na dwóch liniach (J8.1 → U6 P16,
J8.3 → U6 P15, J8.2 → GND), nowe nieobsadzane J12 (odczep `/BAT_CELL`, GND, `/BAT_NTC`), SW17 jako DNP,
footprint SW15 z otworem Ø 8 mm zamiast wycięcia, usunięte H1, H4 i FP1–FP6, usunięty zdublowany R22.
Reszta miedzi bez zmian.

## Przed zamówieniem

### 1. Płytka enkodera: ścieżka 0,11 mm od padu masy

**Waga:** blokuje `rotary-connector` · **Gdzie:** `rotary-connector.kicad_pcb`, B.Cu

Ścieżka `/ENC_A` (0,4 mm, od J7.2 w (95,1; 46,09) do (113,79; 46,09)) przechodzi 0,11 mm od padu S2
enkodera w (99,9; 47,25), który jest na GND. Reguła płytki to 0,2 mm, a minimum JLCPCB dla dwóch warstw to
0,127 mm. Pad jest lutowany ręcznie, więc mostek cyny jest tu realny. Zwarcie trzyma kanał A na masie
i enkoder przestaje działać.

Wystarczy zwęzić ten odcinek do 0,2 mm (odstęp rośnie do 0,21 mm) albo poprowadzić go na y ≤ 46,0.
Potem DRC i `tools/gerbers.sh`.

Poza tym płytka jest poprawna: A, B, C, S1, S2 i J7 mają te same sieci co na płytce głównej, a pady SW15,
J7 i otwory Ø 2,75 mm pokrywają się z płytką główną po nałożeniu jednej na drugą.

### 2. Kwarc Y1

**Waga:** ważne · **Gdzie:** Y1, Epson X1E0000210179, C255942

Stan spadł z 1436 do 133 sztuk w trzy tygodnie. Na to zamówienie wystarczy, ale przy zerowym stanie JLCPCB
wstrzyma montaż. Jeśli zamówienie się opóźni, wybrać zamiennik 40 MHz, 3225, CL 12 pF, ±10 ppm.

### 3. Linia antenowa na zwykłym stosie

**Waga:** ważne, decyzja · **Gdzie:** `/rf/ANT`, L3 → J4, 16,1 mm

Ścieżka 0,16 mm była liczona pod prepreg 0,1 mm stosu JLC04161H-3313. Przy „Impedance Control = No”
JLCPCB da stos domyślny z prepregiem około 0,21 mm. Odstęp od wylewki na F.Cu to 0,32 mm, więc linia
pracuje jak mikropasek i wychodzi około 70 Ω (dla εr około 4,4).

Odcinek 16,1 mm to przy 2,44 GHz prawie ćwierć fali, czyli najgorsza długość: antena 50 Ω jest widziana
jak około 100 Ω, a strata niedopasowania to około 0,4–0,5 dB, nie 0,1 dB z [jlcpcb-order.md](jlcpcb-order.md).

Wi-Fi będzie działać, zasięg spadnie o kilka procent. Sieć C14–L1–C15 i tak jest do strojenia i może
część tego skompensować. Stos 3313 ma sens dopiero przy płytce pod badanie RED, tak jak zakłada plan.

### 6. Do potwierdzenia: SW17, otwory, fiducjały

- **SW17 (Reset) jest DNP.** Reset zostaje tylko przez wyłączenie kołyski. Programowanie przez USB
  Serial/JTAG przycisku nie wymaga. Awaryjnie: TP3 (BOOT) do masy przy włączaniu.
- **H1 i H4 (M3) usunięte.** Na płytce zostały otwory Ø 2,5 mm J9, Ø 2,75 mm przy SW15 i Ø 6,5 mm tulei
  dźwigni. Sprawdzić, czy obudowa ma czym trzymać płytkę. [001-requirements.md](001-requirements.md) §3 nadal
  opisuje H1 i H4.
- **FP1–FP6 usunięte.** Formularz ma „Tooling holes / Fiducials: Added by JLCPCB”, więc montażu to nie blokuje.

### 7. Drobiazgi płytek pomocniczych

- `rotary-connector.kicad_sch` jest pusty, więc parytet tej płytki niczego nie sprawdza. Sieci sprawdziłem
  ręcznie na padach i ścieżkach.
- Otwór Ø 8 mm pod oś enkodera jest w (128,15; 41,8), a oś enkodera wypada w (128,13; 41,5). Przy tulei
  Ø 7 mm zostaje 0,2 mm luzu. Przymierzyć przed lutowaniem.
- `connector.kicad_pcb` ma jeszcze stare nazwy sieci (`Net-(H3-A)` zamiast `/DIR_FWD`). Miedź jest poprawna:
  kabel 1:1, COM dźwigni trafia na J8.2, czyli na masę płytki głównej. DRC 0.

---

## Bezpieczeństwo

Wszystkie napięcia na płytce są poniżej 6 V, więc ryzyko porażenia nie występuje. Zostaje ogniwo:

- **Ochrona ogniwa jest w pakiecie, nie na płytce.** Bez bezpiecznika i bez ochrony przed odwrotną
  polaryzacją na J2 (Q1 z [power-options.md](power-options.md) chroni tylko wejście koszyczka J13, nie J2).
  Pakiet musi mieć PCM. Odwrotnie wpięty pakiet niszczy U3.
- **Ładowanie bez firmware jest bezpieczne dla pakietu od 600 mAh.** Limit wejścia 500 mA (PSEL do REGN)
  daje do ogniwa około 0,55 A, napięcie końcowe 4,208 V, licznik bezpieczeństwa działa. Mniejsze pakiety
  dostałyby ponad 1C, dopóki firmware nie ustawi ICHG.
- **Okno temperatur jest sprzętowe.** RT1 9,31 kΩ i RT2 442 kΩ dają dla NTC 10 kΩ B3435 odcięcie przy 0 °C
  i przy 45 °C. Pakiet bez NTC nie ładuje się wcale, co jest stroną bezpieczną.
- **USB:** D1 przed rezystorami szeregowymi, ferryt 2 A na VBUS, U3 odcina wejście powyżej około 6,5 V.
- **J12** to odkryte pady z napięciem ogniwa przy lewej krawędzi. W obudowie bez znaczenia; przy pracy
  z gołą płytką nie kłaść jej na metalu.

## Uruchomienie i firmware

### 4. Pierwsze włączenie

1. Miernikiem sprawdzić wtyk pakietu: J2.1 plus, J2.2 masa, J2.3 termistor (około 10 kΩ do masy).
2. Antenę wpiąć do J4 przed włączeniem radia.
3. Na J3 musi być kołyska albo zworka.
4. Zmierzyć odchyłkę kwarcu. C7 i C8 15 pF dają z pojemnością ścieżek około 11 pF przy CL 12 pF.

### 5. Firmware

Bez tych zmian pilot wstanie i pokaże obraz na OLED 0,91", ale poza enkoderem nie przyjmie wejść, więc
nie da się nim sterować. Firmware czytałem, nie uruchamiałem go na tej płytce.

| Temat | Stan | Skutek dziś |
|-------|------|-------------|
| Sterownik TCA9555 (`input/expander.rs`) | brak, kod pisze do rejestrów MCP23017 | Przyciski, joystick i kierunek nie działają. Działa tylko enkoder |
| Kierunek na dwóch bitach (U6 P16, P15) | brak | Dźwignia MTS-103 nieobsługiwana, środek nie daje STOP |
| GPIO10 to `/CHG_INT`, nie VBUS (`power/battery.rs`) | bez zmian | `charging` zawsze prawdziwe, uśpienie przy słabej baterii nie działa |
| Sterownik SGM41511 | brak | Ładowanie na ustawieniach domyślnych: 4,208 V zamiast 4,112 V |
| Wyświetlacz SPI 128×64 (J9, J10) | brak | Działa tylko OLED I2C na J5. J10 w trybie I2C wymaga jeszcze CS# i D/C# w stanie niskim oraz impulsu RES# |

Szczegóły rejestrów: [review-6.md](review-6.md) punkt 8, [mts_102_mts_103_change.md](mts_102_mts_103_change.md),
[review-5.md](review-5.md) punkty 13, 14 i 16.

## Czego ten przegląd nie potwierdza

- **Kolejność pinów taśmy OLED w J10.** Z geometrii (szkło na licu, ogon przez szczelinę, wejście do J10
  od strony szczeliny) pin 1 taśmy trafia na pad 1 J10, przy założeniu z [oled.md](oled.md) §3, że pin 1 jest
  z lewej, gdy szkło świeci do góry, a ogon jest w dół. Tego założenia nie sprawdziłem z kartą szkła.
  W razie pomyłki zostają J9 i J5.
- **Strojenie RF i odchyłka kwarcu.** Wymagają pomiaru na egzemplarzu.
- **Mechanika.** Wysokość przycisków, odstęp płytki enkodera od płytki głównej i mocowanie w obudowie.
- **Kolory D3.** Zamiana czerwonej z zieloną naprawia się obrotem diody o 180°.
