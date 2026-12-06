# Review 8 — longfred-v1a po dodaniu opcji zasilania, przed zamówieniem

Przegląd schematu i PCB [longfred-v1a](../longfred-v1a/longfred-v1a/) po zmianach z
[power-options.md](power-options.md): termistor na płytce (RT3, JP5) i wejście koszyczka 3×AAA
(J13, Q1, U7, U8, JP6, JP7). Poprzedni przegląd: [review-7-pre-order.md](review-7-pre-order.md).

Stan plików z 2026-11-14: commit `8a01409` plus niezacommitowane zmiany w `longfred-v1a.kicad_sch`,
`longfred-v1a.kicad_pcb` (zapis 17:25) i `longfred.kicad_sym`. KiCad był otwarty; plik autozapisu płytki
różni się od zapisanego tylko wypełnieniem stref. Firmware `longfred/crates/firmware`: commit `e9b08b8`,
bez zmian od review-5.

Wszystkie kontrole szły na kopii w `/tmp`. Żaden plik projektu nie był modyfikowany.

## Werdykt

**Elektrycznie płytka jest poprawna i nie znalazłem błędu, który uniemożliwia start, ładowanie albo pracę
z którymkolwiek źródłem.** Zamówić jej dziś nie można z innego powodu: pliki w `build/` są sprzed zmian,
a świeży eksport BOM i CPL jest błędny przez źle ustawione flagi nowych elementów (punkt 1).

| Pytanie | Odpowiedź |
|---------|-----------|
| Czy pilot się uruchomi? | **Tak.** Tor źródło → JP6 → kołyska J3 → U4 → +3V3 jest kompletny, fabryczny mostek JP6 1-2 daje dokładnie ten sam układ co w review-7. Bez kołyski (albo zworki) na J3 płytka nie wstanie |
| Czy będzie bezpieczny? | **Tak, w konfiguracji fabrycznej i w poprawnie przestawionej na AAA.** Dwie pomyłki przy przelutowaniu zworek są groźne i płytka przed nimi nie chroni (punkt 2). Z termistorem na płytce ładowarka nie widzi już temperatury ogniwa |
| Czy jest poprawny elektrycznie? | **Tak.** DRC 0 naruszeń i 0 niepołączonych, ERC 0 błędów, netlista różni się od poprzedniej dokładnie o 14 zaplanowanych elementów, pinouty U7, U8 i Q1 zgodne z kartami. Uwaga do rozmieszczenia C37 i C38 (punkt 3) |
| Czy będzie można sterować pociągami? | **Sprzętowo tak, z obecnym firmware nie.** Wi-Fi, enkoder i OLED działają, ale przyciski, joystick i dźwignia kierunku nie, bo firmware nadal mówi do MCP23017 (punkt 6). Bez zmian od review-7 |
| Czy układ ładowania zadziała poprawnie? | **Tak, bez firmware.** U3 i jego otoczenie są nietknięte. Nowość: z fabrycznym JP5 1-2 ładuje się także pakiet dwuprzewodowy bez NTC |
| Czy zadziała uruchomienie z AAA? | **Tak, po przelutowaniu.** Wlutować J13, JP6 przeciąć 1-2 i zlutować 2-3, JP7 tak samo dla pomiaru. Start od około 3,06–3,24 V, odcięcie przy 3,0 V, szyna za U7 najwyżej 3,86 V. Przy NiMH końcówka rozładowania jest ciasna dla 3V3 (sekcja „Praca z AAA”) |
| Czy zadziała uruchomienie z Li-Po? | **Tak.** Ogniwo → U3 (BATFET) → `/SYS` → JP6 1-2 → J3 → U4. Nic się tu nie zmieniło poza mostkiem JP6 w szeregu |
| Czy zadziała uruchomienie z USB? | **Tak, także bez ogniwa.** U3 zasila `/SYS` z VBUS z limitem 500 mA; pilot bierze w szczycie około 290 mA z USB |
| Czy Li-Po będzie się ładować z USB? | **Tak.** Limit wejścia 500 mA, około 0,55 A do ogniwa, koniec przy 4,208 V. Okno temperatur 0–45 °C mierzone teraz na płytce (RT3), nie w pakiecie |
| Czy wyświetlacz OLED zadziała poprawnie? | **OLED 0,91" I2C na J5: tak, od razu.** J9 i J10 sprzętowo poprawne, bez sterownika SPI w firmware. VBAT szkła na J10 jest chronione we wszystkich trybach (najwyżej 4,2 V z Li-Po, 3,86 V z AAA) |

## Lista zaleceń

| # | Waga | Gdzie | Zalecenie |
|---|------|-------|-----------|
| 1 | **blokuje zamówienie** | flagi JP5–JP7, J13, H1, H4, FP1–FP6, SW17; `build/` | Flagi „poza BOM / poza CPL / DNP” wpisane jako pola tekstowe, nie jako atrybuty. Poprawić w KiCadzie, potem `tools/gerbers.sh` i `tools/export-sbom.sh` |
| 2 | **ważne, decyzja** | JP6 (i JP7) | Na płytce jest zworka lutowana, a [power-options.md](power-options.md) zakładał rezystor 0 Ω właśnie po to, żeby nie dało się zewrzeć obu źródeł. Wrócić do rezystora albo świadomie przyjąć ryzyko i opisać je na płytce |
| 3 | ważne | C37, C38 ↔ U7 | Kondensatory U7 są po około 15–16 mm ścieżki i dwie przelotki od jego pinów. Przenieść pod U7 (B.Cu) |
| 4 | zalecane | sitodruk przy JP5, JP6, JP7 | Brak opisów pozycji; są tylko cyfry 1 i 3. Dopisać `INT/EXT`, `LiPo/AAA` |
| 5 | ważne | Y1, C255942 | W magazynie JLCPCB 128 sztuk (12 listopada 133). Zamawiać szybko albo mieć zamiennik |
| 6 | **firmware** | `longfred/crates/firmware` | Lista z review-7 bez zmian, plus profil baterii dla AAA. Nie blokuje zamówienia, blokuje sterowanie |
| 7 | niska | `/AAA_LIM` przy JP6.3, `/AAA_FB` | 0,67 mm ścieżki 0,2 mm w torze zasilania; 11 mm ścieżki węzła FB |
| 8 | dokumentacja | [power-options.md](power-options.md), [jlcpcb-order.md](jlcpcb-order.md) | Uzgodnić z płytką: JP6 jako zworka albo rezystor, lista części poza montażem (J13, SW17, J12) |

Przed zamówieniem: punkt 1 obowiązkowo, decyzja z punktu 2, najlepiej też punkt 3 i 4 (to ta sama sesja
w edytorze). Punkt 5 to powód, żeby nie zwlekać. Punkt 6 przy uruchomieniu.

Z review-7 zamknięte: błąd odstępu na płytce enkodera (DRC `rotary-connector` 0 naruszeń), H1, H4
i FP1–FP6 wróciły na płytkę. Otwarte bez zmian: linia antenowa około 70 Ω na zwykłym stosie (review-7
punkt 3) i brak ochrony przed odwrotną polaryzacją na J2 (review-7 punkt 4).

---

## Wyniki kontroli

- **ERC** (`kicad-cli` 10.0.6, wszystkie poziomy): 0 błędów, 4 ostrzeżenia, te same co wcześniej
  (symbole U1, U3, U4 spoza biblioteki `longfred`).
- **DRC z przelaniem stref, wszystkie poziomy:** 0 naruszeń, 0 niepołączonych.
- **Parytet schemat–płytka:** 4 ostrzeżenia. SW15: footprint `..._H20mm_Hole` i flaga DNP. SW17: flagi DNP
  i „wyklucz z BOM” (punkt 1).
- **Netlista wobec `8a01409`:** 135 → 149 elementów. Doszły C37, C38, J13, JP5, JP6, JP7, Q1, R52–R55,
  RT3, U7, U8. Nic nie ubyło. Zmienione sieci: U3.11, RT1.1 i RT2.1 na `/TS`, J3.1 na `/SW_IN`,
  R7.2 na `/VBAT_SENSE`. Brak sieci jednopinowych. Pozostałe sieci identyczne.
- **Pinouty nowych układów:** U7 TLV75801PDBVR (1 IN, 2 GND, 3 EN, 4 FB, 5 OUT) zgodny z kartą TI.
  U8 XC61CC3002MR-G (1 VOUT, 2 VSS, 3 VIN) zgodny z kartą Torex. Q1 AO3401A: dren do J13.1, źródło
  do `/AAA_IN`, bramka przez R52 do masy, czyli dioda podłożowa przewodzi przy poprawnej polaryzacji.
- **Miedź nowych sieci:** tor zasilania 0,4–0,6 mm (`/SYS` 0,6 mm, `/SW_IN` 0,5 mm, `/AAA_IN` i `/AAA_RAW`
  0,5 mm, `/AAA_LIM` 0,4–0,5 mm z jednym odcinkiem 0,2 mm). Fabryczny mostek JP6 ma 0,5 mm szerokości
  i 0,6 mm długości, dla 350 mA z dużym zapasem.
- **Płytki pomocnicze:** `rotary-connector` DRC 0 naruszeń, `connector` DRC 0.
- **Pliki produkcyjne:** wszystkie 11 warstw Gerbera różni się od `build/longfred-v1a-gerbers.zip`.
  BOM i CPL w `build/` mają 110 elementów, płytka ma ich do montażu 120.
- **Magazyn JLCPCB, 2026-11-14:** U7 C2877852 1021 szt., U8 C2456347 5252 szt., RT3 C77131 297 tys.,
  Q1 C15127 (basic) 1,5 mln, C37/C38 C5673 6,5 mln, Y1 C255942 128 szt. R52–R55 to wartości już używane
  na płytce. Pozostałych numerów nie sprawdzałem ponownie.
- **Nie uruchamiałem** kontroli Konnect (`find_shorted_nets`, `validate_for_manufacturing`,
  `run_design_review`). Zwarcia sieci pokrywa DRC z parytetem.

Poza nowymi elementami przesunęły się: RT1 i RT2 (do JP5, około 11–12 mm), R7 (do JP7), R8 i C13
(około 11 mm, bliżej U1), C3 (5,8 mm, nadal na `/BAT_CELL`), D3 (1,5 mm) oraz kosmetycznie C4 i R17.

## Przed zamówieniem

### 1. Flagi BOM, CPL i DNP nowych elementów

**Waga:** blokuje zamówienie · **Gdzie:** arkusz główny, płytka, `build/`

JP5, JP6, JP7 i J13 mają na schemacie **pola tekstowe** o nazwach `in_bom = no`, `in_pos_files = no`,
`dnp = yes`. KiCad ich nie interpretuje. Prawdziwe atrybuty symboli mówią: w BOM, w plikach pozycji,
obsadzany. Skutek w świeżym eksporcie (te same polecenia co `tools/export-sbom.sh`):

| Element | W BOM | W CPL | Powinno być |
|---------|-------|-------|-------------|
| JP5, JP6, JP7 | tak, bez numeru LCSC | tak | poza BOM i poza CPL (jak JP1–JP4) |
| J13 | tak, bez numeru LCSC | nie (footprint ma DNP) | poza BOM, DNP |
| H1, H4 | tak, bez numeru LCSC | tak | poza BOM i poza CPL |
| FP1–FP6 | tak, bez numeru LCSC | nie (skrypt je wycina) | poza BOM; footprinty straciły flagę „wyklucz z BOM” |
| SW17 | nie (schemat: DNP) | tak (footprint stracił DNP) | spójnie: albo montowany, albo nie |

BOM ma więc 4 wiersze bez numeru LCSC, a CPL 6 wierszy bez pokrycia w BOM. JLCPCB tego nie zmontuje
błędnie, ale import zatrzyma się na niedopasowanych pozycjach i łatwo wtedy o pomyłkę.

Naprawa w KiCadzie (nie w pliku): we właściwościach symboli zaznaczyć „Wyklucz z BOM”, „Wyklucz z plików
pozycji” i dla J13 „Nie obsadzaj”, usunąć trzy pola tekstowe, zdecydować o SW17, potem „Aktualizuj PCB
ze schematu”. Na koniec `tools/gerbers.sh` i `tools/export-sbom.sh`. Oczekiwany wynik: 47 pozycji BOM,
każda z numerem LCSC, i tyle samo elementów w BOM co wierszy w CPL (120 bez SW17, 121 z SW17).

### 2. JP6 jest zworką lutowaną, plan zakładał rezystor 0 Ω

**Waga:** ważne, decyzja · **Gdzie:** JP6 `SolderJumper-3_P1.3mm_Bridged12`, także JP7

[power-options.md](power-options.md) (decyzje P5 i P9) przewidywał w miejscu JP6 rezystor 0 Ω 0603 na
trzech padach: jeden element nie zewrze naraz obu pozycji. Na płytce jest zwykła zworka lutowana
z fabrycznym mostkiem 1-2. Żeby przejść na AAA, trzeba **przeciąć** mostek 1-2 i zlutować 2-3. Jeśli ktoś
tylko dolutuje 2-3, wszystkie trzy pady są zwarte.

| Pomyłka | Co się dzieje |
|---------|---------------|
| JP6 zwarte 1-2-3 | `/SYS` (Li-Po albo USB, do 4,2 V i więcej) trafia na wyjście U7. TLV758P nie ma ochrony przed prądem wstecznym: prąd płynie przez jego tranzystor na `/AAA_IN`, a Q1 jest wtedy otwarty, więc dalej do koszyczka. Baterie alkaliczne są ładowane, U7 pracuje poza kartą |
| JP7 zwarte 1-2-3 | `/BAT_CELL` połączone wprost z `/AAA_IN`, bez żadnego ogranicznika. Li-Po ładuje baterie w koszyczku przez otwarty Q1, a AAA mogą wypychać prąd do ogniwa poza kontrolą U3 |

Obie pomyłki wymagają jednocześnie wlutowanego koszyczka i podłączonego ogniwa albo USB, ale właśnie
taki stan powstaje przy przerabianiu pilota. Q1 chroni tylko przed odwrotnie włożonymi bateriami.

Do wyboru:

- **Rezystor 0 Ω zgodnie z planem** dla JP6 (i warto też dla JP7). Znika możliwość zwarcia trzech padów,
  przestawienie to przelutowanie jednego elementu. Koszt: jeden podajnik więcej, jeśli montuje JLCPCB.
- **Zostawić zworki** i dopisać ostrzeżenie na sitodruku i w dokumentacji: „najpierw przeciąć 1-2”.
  Bez kosztu, ochrona tylko proceduralna.

### 3. C37 i C38 daleko od U7

**Waga:** ważne · **Gdzie:** U7 na B.Cu (51,9; 56,1), C37 na F.Cu (37,7; 55,3), C38 na F.Cu (46,6; 55,4)

- **C38 (wyjście):** od pinu 5 U7 przelotka, 10,4 mm na In2 (0,4 mm), druga przelotka i około 4 mm
  na F.Cu. Razem około 15 mm.
- **C37 (wejście):** leży przy U8 i JP7. Do pinu 1 U7 jest około 16 mm przez dwie przelotki i Q1.

Karta TLV758P wymaga co najmniej 1 µF na wejściu i wyjściu „możliwie blisko” pinów; kondensator wyjściowy
jest częścią pętli regulacji. Kilkanaście nH i kilkadziesiąt mΩ w szereg najpewniej nie rozstroi tego
układu, ale tego nie da się potwierdzić bez pomiaru, a poprawka jest tania: C38 przy pinach 5 i 2,
C37 przy pinach 1 i 2, oba na B.Cu obok U7. Dzielnik R53/R55/R54 może zostać tam, gdzie jest.

### 4. Opisy zworek

**Waga:** zalecane · **Gdzie:** F.SilkS przy JP5 (45,8; 47,1), JP6 (46,3; 52,3), JP7 (33,8; 55,7)

Przy J13 jest „AAA”, „+” i „−”, i zgadzają się z miedzią (pad 1 = plus, pad 2 = masa). Przy zworkach są
tylko oznaczenia i cyfry 1 i 3. Dopisać znaczenie pozycji:

| Zworka | Pozycja 1-2 (fabryczna) | Pozycja 2-3 |
|--------|-------------------------|-------------|
| JP5 | termistor na płytce (RT3) | termistor w pakiecie (J2.3) |
| JP6 | zasilanie z `/SYS` (Li-Po, USB) | zasilanie z AAA |
| JP7 | pomiar napięcia Li-Po | pomiar napięcia AAA |

### 5. Kwarc Y1

**Waga:** ważne · **Gdzie:** Y1, Epson X1E0000210179, C255942

128 sztuk. Przy zerowym stanie JLCPCB wstrzyma montaż. Zamiennik: 40 MHz, 3225, CL 12 pF, ±10 ppm.

### 7. Drobiazgi miedzi

- Dojście do JP6.3 to 0,67 mm ścieżki 0,2 mm w torze, którym w trybie AAA płynie cały prąd pilota.
  Obciążalność wystarcza (350 mA w szczycie), ale reszta toru ma 0,4–0,5 mm. Poszerzyć przy okazji.
- `/AAA_FB` ma 11 mm ścieżki 0,2 mm przy impedancji węzła około 86 kΩ. Biegnie z dala od węzła `/SW`
  U3 (około 14 mm), więc zostawiłbym.

---

## Zasilanie: trzy drogi

### USB

VBUS → FB1 → U3. Bez zmian wobec review-7: PSEL przez R36 do REGN (limit 500 mA), nCE do masy,
D1 na liniach danych. U3 w trybie przetwornicy trzyma `/SYS` niezależnie od stanu ogniwa i od błędu
termistora, więc pilot wstaje z samego USB, także bez ogniwa. Pobór w szczycie Wi-Fi około 350 mA
z `/VIN_LDO`, czyli około 290 mA z USB.

Jeśli JP6 stoi w pozycji AAA, USB nie zasila pilota: `/SYS` jest wtedy odłączone od kołyski. To zamierzone.

### Li-Po

J2.1 → `/BAT_CELL` → U3 → `/SYS` → JP6 1-2 → `/SW_IN` → J3 → `/VIN_LDO` → U4 → +3V3. Jedyna różnica
to mostek JP6 w szeregu. JP7 1-2 zostawia R7 na `/BAT_CELL`, więc pomiar napięcia ogniwa i odczyty
podczas ładowania są takie jak dotąd. U7 i U8 są zasilane tylko z J13 i przy pustym koszyczku nie
biorą z ogniwa nic.

### Ładowanie Li-Po

U3, L4, C22–C25, C3 i dioda D2/D3 bez zmian. Zmieniło się tylko źródło sygnału TS:

- **JP5 1-2 (fabrycznie):** RT3 10 kΩ (Murata NCP15XH103F03RC, B 3380) na płytce. RT1 9,31 kΩ
  i RT2 442 kΩ dają zatrzymanie ładowania poniżej około 1 °C i powyżej około 45 °C. Pakiet nie musi
  mieć NTC.
- **JP5 2-3:** termistor pakietu z J2.3, jak w review-7.

Dwie uwagi do okna temperatur, obie liczone z progów JEITA karty SGM41511 (VT2 68,25 %, VT3 44,75 %
REGN), których w tym przeglądzie nie czytałem ponownie:

- Między około 1 a 7 °C ładowanie idzie z 20 % prądu.
- Powyżej około 32 °C U3 kończy ładowanie przy 4,1 V zamiast 4,208 V. RT3 mierzy płytkę, która w obudowie
  podczas ładowania jest cieplejsza od otoczenia, więc w ciepłym pokoju ogniwo może kończyć na około 90 %.
  Dla ogniwa to korzystne i zbieżne z docelowym 4,112 V z firmware. Dotyczyło to też pakietu z NTC.

RT3 leży w (37,4; 58,1), około 17 mm od U3 i 18 mm od U4, więc nie mierzy ich grzania wprost.

### AAA

J13.1 → Q1 → `/AAA_IN` → U7 → `/AAA_LIM` → JP6 2-3 → `/SW_IN` → J3 → U4.

- **Odwrotna polaryzacja:** Q1 zamknięty, dioda podłożowa zaporowo. Układ za Q1 nie widzi napięcia.
- **Ogranicznik:** R53 442 kΩ + R55 160 kΩ nad R54 100 kΩ, czyli 0,55 V × 7,02 = 3,86 V. Suma dzielnika
  702 kΩ mieści się w zaleceniu TI. Z tolerancjami około 3,76–3,96 V, poniżej 4,2 V dla VBAT szkła na J10
  i daleko od 5,5 V dla U4. Świeże alkaliczne (do 4,8–4,95 V) i litowe 1,5 V (do 5,4 V) mieszczą się
  w 6 V wejścia U7.
- **Ciepło U7:** przy 4,8 V i 350 mA w szczycie 0,33 W, średnio około 0,11 W, czyli około +20 °C.
- **Odcięcie:** U8 wyłącza U7 poniżej 3,0 V (1,0 V na ogniwo) i włącza z powrotem przy 3,06–3,24 V.
  Wyjście U8 jest typu push-pull, stan wysoki to napięcie baterii, próg EN U7 to 1,0 V.
- **Pobór w spoczynku** (kołyska wyłączona): około 40 µA, z czego 25 µA to U7. Baterie w koszyczku
  wystarczą na lata. Po odcięciu zostaje kilka µA.

## Praca z AAA: czego się spodziewać

- **Końcówka rozładowania.** U7 poniżej 3,86 V pracuje w nasyceniu, a U4 potrzebuje około 3,4–3,5 V
  na wejściu, żeby trzymać 3,3 V. Poniżej tego +3V3 opada razem z baterią: przy 3,0 V na bateriach szyna
  ma około 2,8 V, a ESP32-C6 jest specyfikowany od 3,0 V. Sprzętowe odcięcie U8 chroni ogniwa NiMH,
  ale to firmware powinno usypiać pilota wcześniej, przy około 3,3 V (1,1 V na ogniwo).
- **Możliwe restarty przy wyczerpanych bateriach.** Po odcięciu napięcie baterii bez obciążenia odbija,
  a histereza U8 to 60–240 mV. Przy bateriach o dużej rezystancji wewnętrznej pilot może kilka razy
  włączyć się i zgasnąć. Niegroźne; ten sam próg w firmware to usuwa.
- **Jasność szkła na J10.** VBAT panelu to 3,5–4,2 V. Z NiMH (3,6 V nominalnie) szkło pracuje przy dolnej
  granicy. OLED I2C na J5 jest zasilany z +3V3 i tego nie dotyczy.
- **Wskaźnik baterii.** Firmware ma krzywą Li-Po. Z AAA procenty będą błędne, dopóki nie dostanie profilu
  dla NiMH i alkalicznych.

## Bezpieczeństwo

Wszystkie napięcia na płytce są poniżej 6 V. Wobec review-7:

- **Nowe zabezpieczenia:** odwrotna polaryzacja koszyczka (Q1), ograniczenie napięcia dla U4 i J10 (U7),
  odcięcie głębokiego rozładowania (U8). Baterie w koszyczku nie są nigdy ładowane, jeśli zworki stoją
  poprawnie: `/SYS` i `/BAT_CELL` nie mają wtedy połączenia z `/AAA_IN`.
- **Nowe ryzyko: zworki** (punkt 2). To jedyna droga, którą Li-Po albo USB może trafić na baterie.
- **Termistor na płytce nie widzi ogniwa.** Przy JP5 1-2 ładowarka reaguje na temperaturę otoczenia
  i płytki, nie na grzejące się ogniwo. Przegrzanie ogniwa wyłapuje wtedy tylko PCM pakietu i licznik
  bezpieczeństwa U3. Przy prądzie około 0,55 A i pakiecie od 600 mAh jest to akceptowane w tej klasie
  urządzeń; pakiet z NTC i JP5 2-3 pozostaje wariantem bezpieczniejszym.
- **Bez zmian:** ochrona ogniwa jest w pakiecie (PCM wymagany), J2 nie ma ochrony przed odwrotną
  polaryzacją, pakiety poniżej 600 mAh dostają ponad 1C do czasu ustawienia ICHG przez firmware.
- **J13 i J12** to odkryte pady z napięciem baterii. W obudowie bez znaczenia.

## Uruchomienie i firmware

### Pierwsze włączenie

Kroki z review-7 punkt 4 bez zmian. Dodatkowo przed pierwszym użyciem koszyczka:

1. Odłączyć Li-Po i USB.
2. JP6: przeciąć 1-2, sprawdzić miernikiem przerwę, zlutować 2-3. JP7 tak samo.
3. Bez baterii zmierzyć, że między padami 1 i 3 JP6 oraz 1 i 3 JP7 nie ma przejścia.
4. Włożyć baterie, zmierzyć `/AAA_LIM` na JP6.3: nie więcej niż 3,96 V.

### 6. Firmware

Kod bez zmian od review-7, więc tabela stamtąd obowiązuje w całości. Sprawdziłem ponownie w źródłach:
`input/expander.rs` nadal obsługuje MCP23017, nie ma sterownika SGM41511 ani wyświetlacza SPI,
`ui/display.rs` to SSD1306 po I2C.

| Temat | Stan | Skutek dziś |
|-------|------|-------------|
| Sterownik TCA9555, kierunek na dwóch bitach | brak | Przyciski, joystick i dźwignia nie działają. Działa tylko enkoder, więc pociągami sterować się nie da |
| GPIO10 to `/CHG_INT`, nie VBUS | bez zmian | `charging` zawsze prawdziwe, uśpienie przy słabej baterii nie działa. Dzięki temu pilot z AAA wstanie mimo krzywej Li-Po, ale też nie uśpi się sam |
| Sterownik SGM41511 | brak | Ładowanie na ustawieniach domyślnych: 4,208 V |
| Wyświetlacz SPI (J9, J10) | brak | Działa tylko OLED I2C na J5 |
| Profil źródła AAA | brak (nowe) | Błędne procenty, brak progu uśpienia około 3,3 V |

## Czego ten przegląd nie potwierdza

- **Stabilności U7 z obecnym położeniem C37 i C38** oraz zachowania przy odcięciu U8. Wymaga pomiaru
  na egzemplarzu albo poprawki z punktu 3.
- **Progów pośrednich JEITA U3** (20 % prądu na zimno, 4,1 V na ciepło). Przyjęte z karty bez ponownego
  odczytu; progi 0 i 45 °C są zgodne z review-7.
- **Niezapisanych zmian w KiCadzie.** Przegląd dotyczy plików zapisanych o 17:25.
- **Wszystkiego, czego nie potwierdzał review-7:** kolejności pinów taśmy OLED w J10, strojenia RF,
  odchyłki kwarcu, mechaniki i kolorów D3. Dochodzi miejsce na koszyczek 3×AAA w obudowie.
- **Działania firmware na tej płytce.** Kod czytałem, nie uruchamiałem.
