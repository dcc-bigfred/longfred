# Review 9 — longfred-v1a przed zamówieniem i przed pracą nad firmware

Przegląd schematu i PCB [longfred-v1a](../../longfred-v1a/longfred-v1a/) po poprawkach z
[review-8-pre-order.md](review-8-pre-order.md), tym razem z kartami części z [datasheets](../datasheets/).
Dwa pytania: czy płytkę można puścić do produkcji i czy można zacząć dostosowywać pod nią firmware.

Stan plików z 2026-11-15: commit `8a01409` plus niezacommitowane zmiany w `longfred-v1a.kicad_sch`
(zapis 13:14), `longfred-v1a.kicad_pcb` (13:20) i `longfred.kicad_sym`. KiCad był otwarty. Punktem
odniesienia jest stan z review-8, czyli kopia zapasowa `longfred-v1a-2026-11-14_172527.zip`. Firmware
`longfred/crates/firmware`: commit `e9b08b8`, bez zmian od review-5.

Wszystkie kontrole szły na kopii w `/tmp`. Żaden plik projektu nie był modyfikowany.

**Aktualizacja 2026-11-15, 22:06.** J10 ma footprint
`Hirose_FH34SRJ-30S-0.5SH_1x30-1MP_P0.50mm_Horizontal_Reversed`, obrót −90°, wejście taśmy patrzy na
szczelinę, a pad 1 leży przy y = 49,35. Kolejność pinów zgadza się z taśmą szkła. DRC 0 naruszeń
i 0 niepołączonych. Punkt 1 zamknięty. Zostają punkty 2 i 3.

## Werdykt

**Elektrycznie płytka jest gotowa, ale w tym stanie bym jej nie zamawiał.** Netlista jest identyczna
z review-8, ERC i DRC są czyste, a pinouty wszystkich układów i złączy zgadzają się z kartami. Jest
jednak błąd przy J10, którego wcześniejsze przeglądy nie złapały: gniazdo stało tyłem do szczeliny,
a po samym obrocie kolejność pinów była odwrócona. **O 22:06 jest poprawione** (punkt 1). Do zamówienia
zostają pliki w `build/` (punkt 2) i flagi SW17 (punkt 3).

**Firmware można zaczynać od razu.** Mapa GPIO, adresy I2C i bity ekspanderów są ostateczne. Zalecana
poprawka J10 nie zmienia żadnej sieci ani GPIO.

| Pytanie | Odpowiedź |
|---------|-----------|
| Czy płytka jest gotowa do produkcji? | **Jeszcze nie.** J10 jest poprawne. Zostają SW17 (punkt 3) i świeże pliki produkcyjne (punkt 2). Najlepiej też opisy zworek na sitodruku (punkt 4) |
| Czy można zacząć dostosowywać firmware? | **Tak.** Lista zmian jest w sekcji „Firmware”. Najpilniejsze są sterownik TCA9555 i nowa mapa przycisków, bo bez nich działa tylko enkoder |
| Czy pilot się uruchomi? | **Tak.** Tor źródło → JP6 → kołyska J3 → U4 → +3V3 bez zmian od review-8 |
| Czy będzie bezpieczny? | **Tak, w konfiguracji fabrycznej.** Przy przelutowaniu JP6/JP7 na AAA ochrona przed zwarciem trzech padów jest tylko proceduralna, a na sitodruku nadal nie ma ostrzeżenia (punkt 4). Kolejność pinów pakietu Li-Po na J2 trzeba potwierdzić przed pierwszym podłączeniem (punkt 5) |
| Czy jest poprawny elektrycznie? | **Tak.** DRC 0 naruszeń i 0 niepołączonych, ERC 0 błędów, netlista bez zmian wobec review-8, napięcia znamionowe kondensatorów i prądy cewek z zapasem |
| Czy będzie można sterować pociągami? | **Sprzętowo tak, z obecnym firmware nie.** Firmware dalej mówi do MCP23017 i ma inną mapę portów |
| Czy układ ładowania zadziała poprawnie? | **Tak, bez firmware.** Domyślne ICHG to 2,04 A, ale limit wejścia 500 mA (PSEL) ogranicza prąd ogniwa do około 0,55 A |
| Czy zadziała uruchomienie z AAA? | **Tak, po przelutowaniu JP6 i JP7.** C37 i C38 są teraz przy U7 |
| Czy zadziała uruchomienie z Li-Po i z USB? | **Tak.** Bez zmian od review-8 |
| Czy wyświetlacz zadziała? | **OLED 0,91" I2C na J5: tak.** Moduł Waveshare na J9 i szkło na J10: sprzętowo tak, firmware nie ma sterownika SPI. Kolejność pinów J10 zgadza się z taśmą |

## Lista zaleceń

| # | Waga | Gdzie | Zalecenie |
|---|------|-------|-----------|
| 1 | zamknięte 22:06 | J10 (148,4; 42,1), obrót −90°, footprint `_Reversed` | Wejście patrzy na szczelinę, pad 1 przy y = 49,35. Sieci pinów zgodne z kartą szkła, DRC czysty |
| 2 | **blokuje zamówienie** | `build/` | Gerbery, BOM i CPL z 12 listopada. Po poprawkach uruchomić `tools/gerbers.sh` i `tools/export-sbom.sh` |
| 3 | **blokuje zamówienie** | SW17 | Na schemacie DNP i poza BOM, na płytce obsadzony i w CPL. BOM ma 120 elementów, CPL 121. Uzgodnić przez „Aktualizuj PCB ze schematu” |
| 4 | zalecane | sitodruk JP5, JP6, JP7, U5, U6 | Opisy pozycji zworek i ostrzeżenie przy JP6 („najpierw przeciąć 1-2”), o które opiera się decyzja P5. Stare napisy „MCP #1 (BTNS)” i „MCP#2(UI)” |
| 5 | ważne, przed pierwszym podłączeniem | J2, pakiet Li-Po | Kolejność pinów pakietu nie jest potwierdzona, a J2 nie ma ochrony przed odwrotną polaryzacją |
| 6 | sprawdzić przy zamówieniu | Y1, C255942 | LCSC 2142 szt. W review-8 magazyn JLCPCB pokazywał 128. Sprawdzić w koszyku JLCPCB |
| 7 | **firmware** | `longfred/crates/firmware` | Sterownik TCA9555, mapa portów, dźwignia na dwóch bitach, GPIO10, GPIO15, krok enkodera, SGM41511, wyświetlacz SPI |
| 8 | dokumentacja | noty i plany | Nota SGM41511 opisuje tylko NTC pakietu; brak not U7, U8, Q1, RT3; po poprawce J10 instrukcja w [oled.md](oled.md) §7.5 |

Przed zamówieniem: punkty 2 i 3 obowiązkowo, punkt 4 w tej samej sesji. Punkt 5 przed pierwszym
włożeniem ogniwa. Punkt 7 można robić równolegle, zanim płytki przyjdą.

Z review-8 zamknięte: punkt 1 prawie w całości (flagi JP5–JP7, J13, H1, H4, FP1–FP6 są prawdziwymi
atrybutami, zostało SW17), punkt 2 (zworka lutowana przyjęta w [power-options.md](power-options.md) P5,
brakuje tylko ostrzeżenia na sitodruku), punkt 3 (C37 i C38 przy U7) i punkt 7 (`/AAA_LIM` ma 0,5 mm).
Otwarte bez zmian: linia antenowa około 70 Ω na zwykłym stosie (review-7 punkt 3) i brak ochrony przed
odwrotną polaryzacją na J2 (review-7 punkt 4).

---

## Wyniki kontroli

- **ERC** (`kicad-cli` 10.0.6, wszystkie poziomy): 0 błędów, 4 ostrzeżenia, te same co w review-8
  (symbole U1, U3, U4 spoza biblioteki `longfred`).
- **DRC z przelaniem stref, wszystkie poziomy:** 0 naruszeń, 0 niepołączonych.
- **Parytet schemat–płytka:** 4 ostrzeżenia. SW15: footprint `..._H20mm_Hole` zamiast `..._H20mm` i flaga
  DNP, oba znane i zamierzone. SW17: flagi DNP i „wyklucz z BOM” (punkt 3).
- **Netlista wobec review-8:** identyczna, 149 elementów, te same sieci i te same połączenia pinów.
- **Zmiany na płytce wobec review-8:** C37 na B.Cu (47,5; 57,7), około 5,2 mm od pinu 1 U7. C38 na B.Cu
  (55,5; 56,9), około 1,8 mm od pinu 5 U7. Oba bez przelotek. `/AAA_LIM` przy JP6.3 poszerzony do 0,5 mm.
- **Flagi BOM i CPL:** JP5–JP7, J13 (z DNP), H1, H4 i FP1–FP6 mają atrybuty „wyklucz z BOM” i „wyklucz
  z plików pozycji”. Na symbolach JP5–JP7 i J13 zostały stare pola tekstowe `in_bom` i `in_pos_files`.
  KiCad ich nie czyta, więc to kosmetyka.
- **Świeży eksport** (te same polecenia co `tools/export-sbom.sh`): BOM 47 pozycji, wszystkie z numerem
  LCSC, 120 elementów. CPL 121 wierszy; różnica to SW17.
- **Pliki w `build/`** są z 2026-11-12: BOM i CPL mają po 110 elementów, wszystkie warstwy Gerbera
  i wiercenia `longfred-v1a` różnią się od świeżych. W `rotary-connector` różni się B.Cu; `connector`
  bez różnic.
- **Płytki pomocnicze:** `connector` DRC 0 naruszeń (10 znanych ostrzeżeń parytetu ze starymi nazwami
  sieci), `rotary-connector` DRC 0 naruszeń.
- **Pinouty z kartami** ([datasheets](../datasheets/)): U2 GD25Q64E, U3 SGM41511, U4 NCV8177, U5 i U6
  TCA9555 (adresy 0x20 i 0x21), D1 USBLC6, Y1, J1 USB4105, J2 Molex 53261, J3 JST GH, J6 joystick
  (wspólny pin), J10 wszystkie 30 pinów i elementy pompy, Q2–Q4, D2, D3, SW15 przez J7. Q1, U7 i U8 nie
  mają not w `datasheets`; ich pinouty sprawdził review-8 z kart producentów.
- **Napięcia znamionowe i prądy:** wszystkie kondensatory mają zapas. Najmocniej obciążone są C31 i C36
  na VCC pompy OLED (około 7,25 V przy 25 V znamionowych, X5R). C21 na PMID ma 10 V przy około 5 V.
  L4: Isat 3,1 A przy prądzie przetwornicy poniżej 1 A. FB1: 2 A przy limicie wejścia 500 mA.
- **Magazyn LCSC, 2026-11-15:** Y1 C255942 2142 szt., U7 C2877852 1006 szt., J10 C324727 9182 szt.,
  U3 C699848 3201 szt. Pozostałe jak w review-8.
- **Nie uruchamiałem** kontroli Konnect (`find_shorted_nets`, `validate_for_manufacturing`,
  `run_design_review`). Zwarcia sieci pokrywa DRC z parytetem.

## Przed zamówieniem

### 1. J10: kierunek wejścia i kolejność pinów

**Waga:** zamknięte 22:06 · **Gdzie:** J10 na F.Cu (148,4; 42,1), obrót −90°, szczelina w `Edge.Cuts`
(139,6–141,1; 32,5–51,2)

**Stan o 22:06.** Schemat (21:54) i płytka (22:06) mają footprint
`longfred:Hirose_FH34SRJ-30S-0.5SH_1x30-1MP_P0.50mm_Horizontal_Reversed`. Pad 1 jest na y = 49,35,
pad 30 na y = 34,85, pady MP na x = 145,9. Przód korpusu (x ≈ 145,3) patrzy na szczelinę, około 4,1 mm
od jej krawędzi. DRC z regułami projektu: 0 naruszeń, 0 niepołączonych. Parytet bez zmian poza pustym
polem Datasheet na J10 (schemat ma adres karty Hirose). Historia poniżej opisuje stan sprzed tej
podmiany.

**Jak działa FH34SRJ.** To złącze z ryglem odchylanym do tyłu (back flip). Taśma wchodzi od przodu,
rygiel jest z tyłu, a nóżki lutownicze wychodzą spod rygla, z tyłu korpusu. Blaszki mocujące (pady MP
w footprincie) są przy przedniej krawędzi, obok otworu na taśmę. Źródła:

- katalog Hirose FH34: „This connector uses a back flip type structure, and the FPC insertion direction
  and actuator are in different directions. Do not open from the FPC insertion side”;
- RS DesignSpark o FH34SRJ: „The actuators are located on opposite sides of the FPC insertion direction”;
- opis LCSC dla C324727: „Flip-top (front insert, rear flip)”;
- zdjęcia LCSC i zdjęcia producenta: od tyłu nóżki w kształcie J pod czarnym ryglem, od przodu otwory
  styków, metalowe blaszki i taśma wchodząca od strony przeciwnej do rygla;
- [nota FH34SRJ](../datasheets/C324727-FH34SRJ-30S-0.5SH%2850%29/Hirose-FH34SRJ-30S-0.5SH%2850%29.md) i
  [oled.md](oled.md) §7.5: rygiel odchylany do tyłu, taśma od przodu.

Katalog ma osobne oznaczenia „Contact No.1 (Top Contact)” i „Contact No.1 (Bottom Contact)”. Numeracja
gniazda jest więc etykietą; palec taśmy łączy się z padem leżącym na tej samej wysokości.

**Stan przed obrotem (13:20).** J10 w (145,75; 42,0), obrót 90°, pady MP na x = 148,25. Wejście
patrzyło w +x, od szczeliny, a przed nim stały elementy pompy. Taśmy nie dało się wpiąć.

**Stan po obrocie (15:39, autozapis 21:08).** J10 w (148,4; 42,1), obrót −90°. Pady sygnałowe na
x = 148,4, pady MP na x = 145,9, przód korpusu przy x ≈ 145,0, około 3,9 mm od krawędzi szczeliny.
**Kierunek wejścia jest teraz dobry.** Pad 1 leży na y = 34,85, pad 30 na y = 49,35. Elementy pompy
stoją za gniazdem, przy swoich pinach. DRC: 0 niepołączonych; w pliku z 15:39 dwa ostrzeżenia
(wisząca przelotka na `Net-(J10-Pin_18)`, opis R43 na JP4), w autozapisie żadnych.

**Kolejność pinów w stanie z 21:08 była odwrócona.** Rachunek, który do tego doprowadził:

- Szkło leży na licu (B.Cu, [003-placement.md](003-placement.md) §6), w polu J9, na prawo od szczeliny.
  Po lewej po stronie B stoi enkoder SW15, więc innego miejsca nie ma.
- Ogon wychodzi ze szkła w −x, do szczeliny. Strona świecąca patrzy od płytki (+z po stronie B).
- Karta szkła: pin 1 z lewej, gdy patrzy się na stronę świecącą, a ogon jest w dół. Patrząc na lico
  (oś x odbita, y w dół) i obracając widok tak, żeby ogon był w dół, „lewo” wypada na +y. **Palec 1
  taśmy jest przy dużym y.**
- Ogon przechodzi przez szczelinę i zawraca w +x do J10. To zagięcia wokół osi y, więc kolejność
  palców w y się nie zmienia. Złocenia patrzą od płytki, czyli styk od góry, tak jak trzeba.
- Pad przy dużym y był wtedy padem 30. Palec *k* trafiał na pad 31 − *k*.

Skutek, gdyby taśmę wpiąć w tamtym stanie:

| Palec szkła | Funkcja | Pad J10 | Sieć na płytce |
|-------------|---------|---------|----------------|
| 6 | VBAT | 25 | GND |
| 9 | VDD | 22 | GND |
| 25 | D7 (wejście) | 6 | `/VIN_LDO`, 3,4–4,2 V |
| 22 | D4 (wejście) | 9 | +3V3 |
| 28 | VCC (pompa) | 3 | C30 |
| 13 | CS# | 18 | D0 przez JP2 |

Sterownik dostaje VDD na masie i napięcie zasilania na wejściach danych. Prąd płynie przez diody
zabezpieczające wejść, więc szkło najpewniej się uszkodzi, a +3V3 i `/VIN_LDO` dostaną obciążenie.
W tamtym stanie nie wolno było wpinać szkła. Po podmianie footprintu ten układ już nie występuje.

Przed obrotem kolejność była dobra: pad 1 leżał przy y = 49,25. Pośrednio potwierdza to też układ
zworek: JP1 (BS1, pin 11) stoi na dole, a JP2 i JP3 (D0, D1, piny 18 i 19) na górze. Przy obecnym
obrocie pin 11 jest u góry, a piny 18 i 19 na dole, stąd po około 19 mm ścieżki z przelotkami na D0
i D1.

**Poprawka, zrobiona.** Footprint `_Reversed` ma pad *n* w miejscu padu 31 − *n* oryginału, pady MP
bez zmian i znacznik pinu 1 po stronie +X. Na płytce z 22:06 pad 1 jest przy y = 49,35. Elementy pompy
zostały po stronie nóżek, czyli tam, gdzie były przed obrotem, i sieci się zgadzają:

| Pin | Funkcja | Sieć | Najbliższy element |
|-----|---------|------|--------------------|
| 2, 3 | C2P, C2N | C30 | 6,1 i 5,5 mm |
| 4, 5 | C1P, C1N | C29 | 4,0 i 3,4 mm |
| 6 | VBAT | `/VIN_LDO` | C32, 1,6 mm |
| 9 | VDD | +3V3 | C33, 1,9 mm |
| 11 | BS1 | JP1.2 | 9,7 mm |
| 13, 14 | CS#, RES# | `/EPD_CS`, `/EPD_RST` | R44 1,4 mm, R45 1,6 mm |
| 18 | D0 | JP2.2 | 11,7 mm |
| 19, 20 | D1, D2 | JP3.2, JP4 | JP4, 6,8 mm |
| 26, 27, 28 | IREF, VCOMH, VCC | R43, C34, C31 i C36 | 2,2 / 1,8 / 1,8 mm |

Piny 1, 8, 10, 12, 16, 17, 21–25, 29 i 30 są na GND, pin 7 jest niepodłączony. W korytarzu taśmy,
między szczeliną a przodem gniazda, nie ma elementów. Są tam ścieżki i przelotki pod maską.

Mój wariant B z pierwszej wersji tego przeglądu („obrócić szkło w obudowie”) był błędny. Położenie
szkła wyznaczają szczelina i strona świecąca, więc obrót szkła wyprowadza ogon na przeciwną krawędź.
Wariant C (zamówić bez J10, z J10, C29–C36 i R43–R45 jako DNP) jest nadal możliwy.

**Długość ogona.** Ogon ma 12 ± 0,3 mm poza szkłem, z tego 4,5 mm usztywnienia na końcu. Od krawędzi
szczeliny (x = 141,1) do przodu korpusu (x ≈ 145,3) jest około 4,1 mm, dochodzi grubość płytki 1,6 mm
i łuk. Na odcinek od krawędzi szkła do szczeliny po stronie lica zostaje około 2–3 mm. Szkło musi więc
leżeć tuż przy szczelinie i nisko nad płytką. Do sprawdzenia w modelu obudowy.

### 2. Pliki produkcyjne w `build/`

**Waga:** blokuje zamówienie · **Gdzie:** `build/longfred-v1a-gerbers.zip`, `build/jlcpcb/`

Wszystko z 2026-11-12, sprzed opcji zasilania. Po punktach 1 i 3 uruchomić `tools/gerbers.sh`
i `tools/export-sbom.sh`. Oczekiwany wynik z J10 na płytce: 47 pozycji BOM, każda z numerem LCSC,
i tyle samo elementów w BOM co wierszy w CPL (120 bez SW17). Przy wariancie C BOM ma o jedną pozycję
mniej (J10), a BOM i CPL po 12 elementów mniej.

### 3. SW17

**Waga:** blokuje zamówienie · **Gdzie:** SW17 (Reset)

Symbol ma DNP i „wyklucz z BOM”, footprint jest obsadzony i w BOM. Eksport BOM idzie ze schematu, a CPL
z płytki, więc SW17 jest w CPL bez pozycji w BOM. [jlcpcb-order.md](jlcpcb-order.md) zakłada SW17 poza
montażem. „Aktualizuj PCB ze schematu” przeniesie flagi na footprint. Jeśli SW17 ma być montowany,
odwrotnie: zdjąć DNP z symbolu i dać mu numer LCSC.

### 4. Sitodruk

**Waga:** zalecane · **Gdzie:** F.SilkS przy JP5, JP6, JP7, U5, U6

Decyzja P5 w [power-options.md](power-options.md) zostawia JP6 jako zworkę lutowaną. Jedynym
zabezpieczeniem przed zwarciem `/SYS` z AAA jest więc procedura, a na płytce dalej są tylko oznaczenia
i cyfry 1 i 3. Dopisać:

| Zworka | Pozycja 1-2 (fabryczna) | Pozycja 2-3 | Ostrzeżenie |
|--------|-------------------------|-------------|-------------|
| JP5 | `INT` (RT3) | `EXT` (NTC pakietu) | — |
| JP6 | `LiPo` | `AAA` | „CUT 1-2 FIRST” |
| JP7 | `LiPo` | `AAA` | „CUT 1-2 FIRST” |

Przy U5 i U6 są napisy „MCP #1 (BTNS)” i „MCP#2(UI)”. Na płytce są TCA9555; zamienić albo usunąć.

### 5. Kolejność pinów pakietu Li-Po

**Waga:** ważne, przed pierwszym podłączeniem · **Gdzie:** J2, Molex 53261-0371

[Nota J2](../datasheets/C293630-53261-0371/Molex-53261-0371.md) zakłada pin 1 = plus ogniwa, 2 = masa,
3 = NTC, i oznacza to jako niepotwierdzone. Zamiana 1 z 2 przykłada ogniwo odwrotnie do pinu BAT U3,
a J2 nie ma ochrony. Zamówienia płytki to nie blokuje, bo przewody we wtyku pakietu da się przepiąć.
Przed pierwszym włożeniem ogniwa: miernik na wtyku pakietu, plus musi być na pinie 1.

### 6. Kwarc Y1

Narzędzie JLC pokazuje dziś 2142 szt. w LCSC; review-8 podawał 128 szt. w magazynie JLCPCB. To mogą
być różne magazyny. Przed zamówieniem sprawdzić w koszyku JLCPCB. Zamiennik: 40 MHz, 3225, CL 12 pF,
±10 ppm.

---

## Zasilanie, ładowanie, bezpieczeństwo

Schemat zasilania jest identyczny z review-8, więc tamtejsze sekcje „Zasilanie: trzy drogi”, „Praca
z AAA” i „Bezpieczeństwo” obowiązują. Z not w `datasheets` dochodzi:

- **Domyślne rejestry SGM41511:** VREG 4,208 V, ICHG 2,04 A. Dla ogniwa LP503759 (1200 mAh) 2,04 A to
  ponad 1C. Na płytce prąd ogniwa i tak ogranicza limit wejścia 500 mA z PSEL (około 0,55 A), więc bez
  firmware ładowanie jest bezpieczne. Inaczej będzie przy zasilaczu, który podniesie IINDPM przez
  firmware: wtedy ICHG trzeba ustawić wcześniej.
- **Watchdog I2C SGM41511:** po wygaśnięciu wraca do domyślnych rejestrów poza IINDPM. Firmware, które
  zapisze ICHG i VREG, musi potem wyłączyć watchdog albo go karmić (sekcja „Firmware”).
- **C37 i C38** są teraz przy U7, więc zastrzeżenie review-8 o stabilności U7 odpada.
- **Diody stanu:** D2 (STAT, około 1,2 mA) i D3 (około 1 mA na kolor) zgodne z kartami. D3 wymaga
  zachowania kolejności nóżek: pin 1 czerwona, pin 2 wspólna katoda, pin 3 zielona.

## Firmware

**Można zaczynać.** Poniższa mapa nie zmieni się przy poprawce J10 z punktu 1. Kod czytałem,
nie uruchamiałem.

### Mapa GPIO

| GPIO | Sieć | Funkcja | W firmware dziś |
|------|------|---------|-----------------|
| 0 | `/ENC_SW_MCU` (R35 100 Ω, C20 10 nF) | przycisk enkodera, aktywny niski, wybudzanie | `ENCODER_BUTTON`, zgodne |
| 1 | enkoder A (J7.2, R33, C18) | kwadratura, bez zewnętrznego pull-upu | `ENCODER_A`, pull-up wewnętrzny, zgodne |
| 2 | enkoder B (J7.1, R34, C19) | jw. | `ENCODER_B`, zgodne |
| 3 | `/CC1_ADC` | pomiar CC1 USB-C | brak |
| 4 | `/VBAT_ADC` | dzielnik R7 442 kΩ / R8 160 kΩ (×3,76), C13 100 nF; źródło wybiera JP7 | `BATTERY_ADC`, współczynnik 1,7 „empiryczny”, do kalibracji |
| 5 | `/CC2_ADC` | pomiar CC2 USB-C | brak |
| 6, 7 | `/I2C_SDA`, `/I2C_SCL` (R17, R18 2,2 kΩ) | U3, U5, U6, OLED na J5 | zgodne |
| 8 | R32 10 kΩ do +3V3 | strapping, wolny | — |
| 9 | `/BOOT` (TP3) | strapping | — |
| 10 | `/CHG_INT` (R38 10 kΩ do +3V3) | przerwanie SGM41511, otwarty dren | **`VBUS_PIN` z pull-down: błędne** |
| 11 | `/MCP_INTA` (R22 10 kΩ) | INT U5 i U6 razem, otwarty dren | `MCP_INT` zdefiniowany, nieużywany (odpytywanie) |
| 12, 13 | USB D−, D+ | USB-Serial-JTAG, flashowanie i log | — |
| 15 | `/SW_ESTOP` | E-STOP bezpośrednio, równolegle z U5.P04 | **brak** |
| 16, 17 | `/U0TXD`, `/U0RXD` (TP1, TP2) | UART0 | — |
| 18–23 | `EPD_MOSI`, `SCK`, `CS`, `DC`, `RST`, `BUSY` | SPI do J5 (e-ink), J9, J10 | zdefiniowane, bez sterownika |

GPIO15 jest pinem strappingu wyboru źródła JTAG, ale działa to tylko przy wypalonym eFuse. Przy
fabrycznych eFuse wciśnięty E-STOP przy starcie niczego nie zmienia.

### Adresy I2C

0x20 U5, 0x21 U6, 0x6B U3 (SGM41511), 0x3C OLED 0,91" na J5 (albo szkło na J10 w trybie I2C).
Bez konfliktów.

### Ekspandery TCA9555

| Układ | Port 0 | Port 1 |
|-------|--------|--------|
| U5, 0x20 | P00 F7, P01 F8, P02 Shift1, P03 Shift2, P04 E-STOP, P05 Menu, P06 Back, P07 wolny | P10–P16 F0–F6, P17 wolny |
| U6, 0x21 | wolny | P10 góra, P11 dół, P12 lewo, P13 prawo, P14 OK, P15 `DIR_REV`, P16 `DIR_FWD`, P17 wolny |

Wszystkie wejścia są aktywne niskie. TCA9555 ma na każdym porcie wewnętrzny pull-up 100 kΩ i po
włączeniu zasilania wszystkie porty są wejściami, więc inicjalizacja nie jest potrzebna. Odczyt to
dwa bajty od rejestru 0x00 (najpierw port 0, potem port 1). Odczyt portu kasuje INT.

### Co zmienić w firmware

| # | Temat | Teraz | Ma być |
|---|-------|-------|--------|
| 1 | Sterownik ekspanderów (`input/expander.rs`) | rejestry MCP23017: zapis 0x00 i 0x0C, odczyt od 0x12 | TCA9555: tylko odczyt od 0x00. 0x0C i 0x12 nie są rejestrami TCA9555 |
| 2 | Mapa przycisków (`config/board.rs`) | F0–F6 na pierwszym bajcie U5, joystick na pierwszym bajcie U6 | F0–F6 na porcie 1 U5, F7–Back na porcie 0. Joystick i kierunek na porcie 1 U6 (tabela wyżej) |
| 3 | Dźwignia kierunku | jeden bit, GPA5 U6 | dwa bity: `DIR_FWD` niski = naprzód, `DIR_REV` niski = wstecz, oba wysokie = środek |
| 4 | GPIO10 | VBUS z pull-down, `charging` zawsze prawdziwe | `/CHG_INT` z SGM41511: przerwanie na zbocze opadające, obecność VBUS i stan ładowania z rejestrów statusu U3 |
| 5 | E-STOP | tylko przez U5.P04 (odpytywanie co 10 ms) | dodatkowo GPIO15: natychmiastowa reakcja, możliwe źródło wybudzania |
| 6 | Krok enkodera (`input/quadrature.rs`) | `DETENT_STEPS = 4`, krok na pełny cykl kwadratury | EC11E15244B2 ma 30 zatrzasków przy 15 impulsach, czyli dwa zatrzaski na cykl. Przy 4 pilot reaguje co drugie kliknięcie; ma być 2 |
| 7 | Sterownik SGM41511 | brak | skasować watchdog, wpisać ICHG pod ogniwo i VREG (docelowe 4,112 V), potem wyłączyć albo karmić watchdog; czytać błędy i stan TS |
| 8 | Wyświetlacz | SSD1306 I2C 128×32 (J5) | dodać SSD1306 po SPI, 128×64, dla szkła na J10 (fabrycznie 4-wire SPI przez JP1–JP4); moduł na J9 też po SPI, jego sterownika nie ma w `datasheets`, wybór wariantu cechą albo detekcją |
| 9 | Bateria | krzywa Li-Po, współczynnik 1,7 | kalibracja dzielnika 442/160 kΩ; profil AAA i uśpienie przy około 3,3 V, wybór profilu w konfiguracji (JP7 jest niewidoczny dla firmware) |
| 10 | Kierunki joysticka | — | J6 to 10×10×9 6P; karta nie wiąże pinów z kierunkami względem płytki. Sprawdzić na egzemplarzu i w razie potrzeby zamienić bity |

Punkty 1–3 są warunkiem sterowania pociągami. Punkty 4–6 są małe i warto je zrobić razem. Punkty 7–9
mogą przyjść po pierwszym uruchomieniu.

## Uruchomienie

Kroki z review-7 punkt 4 i review-8 („Pierwsze włączenie”) bez zmian. Dochodzi:

1. Przed pierwszym ogniwem: polaryzacja wtyku pakietu (punkt 5).
2. Po wpięciu szkła: ciemny ekran przy działającym sterowniku SPI to najpierw kontrola pinu 1 taśmy
   i pozycji zworek JP1–JP4.
3. Skan I2C ma pokazać 0x20, 0x21 i 0x6B, a z OLED na J5 także 0x3C.

## Czego ten przegląd nie potwierdza

- **Kolejności pinów taśmy w J10 na fizycznych częściach.** Na płytce z 22:06 numeracja zgadza się
  z rachunkiem geometrii (szkło na licu, na prawo od szczeliny, palec 1 przy dużym y). Kierunek wejścia
  potwierdza katalog Hirose. Przed wpięciem szkła warto przyłożyć je do wydruku płytki 1:1.
- **Progów pośrednich JEITA U3** (20 % prądu na zimno, 4,1 V na ciepło). Nota SGM41511 ich nie podaje.
- **Kart U7, U8, Q1 i RT3.** Nie ma ich w `datasheets`; pinouty sprawdził review-8.
- **Niezapisanych zmian w KiCadzie.** Przegląd dotyczy plików zapisanych o 13:14 i 13:20.
- **Wszystkiego, czego nie potwierdzały review-7 i review-8:** strojenia RF, odchyłki kwarcu, mechaniki,
  kolorów D3, miejsca na koszyczek 3×AAA w obudowie.
- **Działania firmware na tej płytce.** Kod czytałem, nie uruchamiałem.

Do dokumentacji: nota SGM41511 opisuje TS tylko z NTC pakietu, bez RT3 i JP5. Plany przeniesione
z `plans/` do `context/plans/` są w gicie widoczne jako usunięte.
