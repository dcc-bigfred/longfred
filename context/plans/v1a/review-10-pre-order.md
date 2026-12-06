# Review 10 — longfred-v1a przed zamówieniem i przed pracą nad firmware

Przegląd schematu i PCB [longfred-v1a](../../longfred-v1a/longfred-v1a/) z kartami części
z [datasheets](../datasheets/). Dwa pytania: czy płytkę można puścić do produkcji i czy można zacząć
dostosowywać pod nią firmware.

**Stan plików, 2026-11-15:** `longfred-v1a.kicad_sch` zapisany o 13:14:59, `longfred-v1a.kicad_pcb`
o 13:20:13. Oba są bajt w bajt identyczne z kopią zapasową `longfred-v1a-2026-11-15_132013.zip`, czyli
z plikami, które oceniał [review-9](review-9-pre-order.md). **Od review-9 nic na płytce nie zostało
poprawione**, więc jego trzy punkty blokujące są nadal otwarte. KiCad był otwarty, a jego niezapisanego
stanu nie dało się odczytać (IPC Konnect nieosiągalne). Firmware `longfred/crates/firmware`: commit
`e9b08b8`, bez zmian.

Ten przegląd sprawdza wszystko od nowa i dokłada to, czego review-9 nie zrobił: rysunek katalogowy
Hirose dla J10, karty producentów U7, U8, Q1 i joysticka, DRC bez przelewania stref, kontrole Konnect,
magazyn wszystkich części i obrys płytki.

Wszystkie kontrole szły na kopiach w `/tmp/review10`. Żaden plik projektu nie był modyfikowany.

## Werdykt

**Płytka nie jest jeszcze gotowa do zamówienia. Firmware można zaczynać od razu.**

Elektrycznie projekt jest poprawny: netlista zgadza się z kartami wszystkich układów, ERC ma 0 błędów,
a DRC po przelaniu stref 0 naruszeń. Zamówienie blokują trzy rzeczy znane z review-9 (J10, SW17, stare
pliki w `build/`) i dwie nowe: zapisany plik PCB ma nieaktualne wypełnienia stref (punkt 4), a gniazda
kołyski J3 jest w magazynie 3 sztuki (punkt 5). Wszystko poza J3 da się zamknąć w jednej sesji
w edytorze.

| Pytanie | Odpowiedź |
|---------|-----------|
| Czy płytka jest gotowa do produkcji? | **Jeszcze nie.** Obowiązkowo punkty 1–5, najlepiej też 6 |
| Czy można zacząć dostosowywać firmware? | **Tak.** Mapa GPIO, adresy I2C i bity ekspanderów są ostateczne i nie zmienią się przy żadnej z zalecanych poprawek. Lista zmian w sekcji „Firmware” |
| Czy pilot się uruchomi? | **Tak**, o ile J3 będzie obsadzone: kołyska jest szeregowo w torze zasilania (punkt 5) |
| Czy jest poprawny elektrycznie? | **Tak.** Pinouty, wartości, napięcia znamionowe i połączenia sprawdzone z kartami |
| Czy będzie bezpieczny? | **Tak, w konfiguracji fabrycznej.** Przy przelutowaniu na AAA ochrona jest tylko proceduralna (punkt 6). Polaryzacja pakietu Li-Po do potwierdzenia (punkt 7) |
| Czy ładowanie zadziała? | **Tak, bez firmware.** Limit wejścia 500 mA z PSEL ogranicza prąd ogniwa do około 0,55 A |
| Czy wyświetlacz zadziała? | **OLED 0,91" na J5: tak.** Moduł na J9: sprzętowo tak, brak sterownika SPI w firmware. **Szkło na J10: nie** (punkt 1) |
| Czy będzie można sterować pociągami? | **Sprzętowo tak, z obecnym firmware nie**: firmware mówi do MCP23017 i ma starą mapę portów |

## Lista zaleceń

| # | Waga | Gdzie | Zalecenie |
|---|------|-------|-----------|
| 1 | **blokuje zamówienie** | J10 (145,75; 42,0), szczelina (139,6–141,1; 32,5–51,2) | Wejście taśmy patrzy w stronę przeciwną do szczeliny. Potwierdzone rysunkiem Hirose. Obrócić J10 o 180° z footprintem o odwróconej numeracji padów albo zamówić bez J10 i jego otoczenia |
| 2 | **blokuje zamówienie** | `build/` | Gerbery, BOM i CPL z 12 listopada. Po punktach 1, 3 i 4 uruchomić `tools/gerbers.sh` i `tools/export-sbom.sh` |
| 3 | **blokuje zamówienie** | SW17 | Na schemacie DNP i poza BOM, na płytce obsadzony. BOM ma 120 elementów, CPL 121 |
| 4 | **przed eksportem** | `longfred-v1a.kicad_pcb`, strefy GND i +3V3 przy U7 | Zapisane wypełnienia stref są starsze niż ścieżki `/AAA_LIM` i `/AAA_EN`: DRC bez przelewania daje 27 błędów, część z prześwitem 0. Przelać strefy (B) i zapisać |
| 5 | **przed zamówieniem** | J3, C189893 | W magazynie 3 szt. Bez J3 pilot się nie włączy. Sprawdzić koszyk JLCPCB, zamówić część z wyprzedzeniem albo lutować J3 ręcznie |
| 6 | zalecane | sitodruk JP5–JP7, U5, U6 | Opisy pozycji zworek i ostrzeżenie „CUT 1-2 FIRST”. Stare napisy „MCP #1 (BTNS)” i „MCP#2(UI)” |
| 7 | ważne, przed pierwszym ogniwem | J2 | Kolejność pinów pakietu Li-Po niepotwierdzona, J2 nie ma ochrony przed odwrotną polaryzacją |
| 8 | sprawdzić w koszyku | Y1, U1, SW1–SW14 | Y1 C255942 2142 szt., U1 C5364646 923 szt., TS010 C22392222 974 szt. (14 na płytkę) |
| 9 | drobne | `Edge.Cuts`, J10, C3 | Dolna krawędź jest skośna o 0,1 mm; model 3D J10 nie leży na padach; C3 jest 10 mm od pinu BAT U3 |
| 10 | **firmware** | `longfred/crates/firmware` | Sterownik TCA9555, mapa portów, dźwignia na dwóch bitach, GPIO10, GPIO15, krok enkodera, SGM41511, wyświetlacz SPI |
| 11 | dokumentacja | noty i plany | Brak not U7, U8, Q1, RT3; nota SGM41511 bez RT3 i JP5; po poprawce J10 opis footprintu i [oled.md](oled.md) §7.5 |

Kolejność: 1, 3, 6 i 9 w edytorze, potem 4 (przelanie i zapis), potem 2 (eksport), potem koszyk
z punktami 5 i 8. Punkt 10 można robić równolegle.

---

## Wyniki kontroli

- **ERC** (`kicad-cli` 10.0.6, wszystkie poziomy): 0 błędów, 4 ostrzeżenia, te same co wcześniej
  (symbole U1, U3, U4 spoza biblioteki `longfred`).
- **DRC z przelaniem stref i parytetem:** 0 naruszeń, 0 niepołączonych, 4 ostrzeżenia parytetu.
  SW15: footprint `..._Hole` i DNP, zamierzone. SW17: punkt 3.
- **DRC bez przelewania, na pliku tak jak jest zapisany:** 27 błędów (punkt 4). Poprzednie przeglądy
  uruchamiały DRC tylko z przelaniem i tego nie widziały.
- **Konnect:** `find_shorted_nets` 0, `find_single_pin_nets` 0, `find_orphan_items` 0.
  `run_design_review`: 6 arkuszy, 246 symboli, 150 footprintów, 131 sieci. `validate_for_manufacturing`
  zwraca „NOT READY” wyłącznie przez 27 błędów z punktu 4 i heurystyki, które sprawdziłem ręcznie
  i odrzuciłem: brak odsprzęgania D1 (to dioda TVS), brak pull-upów I2C i pojemności +3V3 na
  podarkuszach (są na arkuszu głównym: R17, R18 2,2 kΩ, C5 10 µF), brak pól MPN (projekt używa pola
  LCSC), bliskość FP1/FP4 (przeciwne strony płytki).
- **Netlista:** 149 elementów, 131 sieci, struktura bez zmian wobec review-9.
- **Pinouty z kartami:** U1 (QFN40, strapping GPIO8/9, EN z R19 10 kΩ i C11 1 µF), U2, U3, U4, U5 i U6
  (adresy 0x20 i 0x21), D1, J1, Y1, J2, J3, J10 (wszystkie 30 pinów i elementy pompy), Q2–Q4, D2, D3.
  **Nowe, z kart producentów pobranych dziś:**
  - U7 TLV75801PDBVR (TI): 1 IN, 2 GND, 3 EN, 4 FB, 5 OUT, V_FB 0,55 V. Dzielnik R53 + R55 = 602 kΩ
    nad R54 100 kΩ daje 3,86 V. Zgodne.
  - U8 XC61CC3002MR-G (Torex), SOT-23: 1 VOUT, 2 VSS, 3 VIN, wyjście CMOS, próg 3,0 V. Zgodne.
  - Q1 AO3401A: 1 G, 2 S, 3 D, V_GS maks. ±12 V. Dren na plusie koszyczka, źródło na `/AAA_IN`, bramka
    przez R52 do masy: poprawna ochrona przed odwrotną polaryzacją.
  - J6 joystick: pin 4 to wspólny („Public”) i idzie do masy. Rozkład padów footprintu zgadza się
    z rysunkiem „印制板安装孔”.
- **Świeży eksport** (te same polecenia co skrypty w `tools/`): BOM 47 pozycji, 120 elementów, każda
  pozycja z numerem LCSC. CPL 121 wierszy (88 góra, 33 dół). Jedyna różnica to SW17.
- **`build/`:** BOM 43 pozycje i 110 elementów, CPL 110 wierszy. 13 z 14 plików Gerbera i wierceń
  `longfred-v1a` różni się od świeżych. W `rotary-connector` różni się B.Cu, `connector` bez różnic.
- **Geometria:** 4 warstwy, minimalny prześwit i ścieżka 0,15 mm, przelotki 0,6/0,3 mm (423 szt.).
  Ścieżki zasilania: `/VBUS` 0,8, `/SW` 0,8, `/SYS` 0,6, `/BAT_CELL` 0,5, `/VIN_LDO` 0,4–0,8,
  `/AAA_*` 0,4–0,5 mm. Wystarczające przy prądach poniżej 1 A.
- **Rozmieszczenie odsprzęgania:** U3: SYS–C22 1,4 mm, PMID–C21 1,8, VBUS–C2 2,1, BTST–C24 2,3,
  REGN–C23 3,6, BAT–C3 10,0 mm. U1: 1,4–3,5 mm. U4–C4 2,4 mm. U7–C38 1,7 mm, U7–C37 4,1 mm.
- **Okno temperaturowe ładowania** (RT1 9,31 kΩ, RT2 442 kΩ, NTC 10 kΩ B3380): odcięcie na zimno około
  0–1 °C, ograniczenie do 4,1 V od około 32 °C, odcięcie na gorąco około 45 °C. Jak w review-8.
- **Płytki pomocnicze:** `rotary-connector` i `connector` zgodne siecią i geometrią z J7 i J8.

---

## Przed zamówieniem

### 1. J10 stoi tyłem do szczeliny

**Waga:** blokuje zamówienie · **Gdzie:** J10 na F.Cu (145,75; 42,0), obrót 90°

Bez zmian od review-9. Review-9 nie miał rysunku Hirose (403); teraz go mam i wniosek się potwierdza.

**Jak jest na płytce.** Pady sygnałowe w rzędzie x = 145,75 (pad 1 na y = 49,25, pad 30 na y = 34,75),
blaszki mocujące MP na x = 148,25, korpus x 145,1–148,9. Szczelina na ogon szkła jest po lewej,
x 139,6–141,1.

**Jak jest w złączu.** Cztery niezależne źródła mówią to samo: nóżki sygnałowe wychodzą z tyłu, spod
rygla, a blaszki mocujące i otwór na taśmę są z przodu.

- Katalog Hirose FH34SRJ, „Connector Dimensions” i „Recommended PCB Mounting Pattern”: rząd nóżek po
  jednej stronie korpusu, blaszki 3,3 mm dalej, po stronie przeciwnej. Opis serii: „Back-Flip”, rygiel
  otwiera się od tyłu.
- Siatka modelu 3D z EasyEDA: nóżki pod czarnym ryglem, blaszki i otwór styków po drugiej stronie.
- Opis LCSC dla C324727: „Flip-top (front insert, rear flip)”.
- [oled.md](oled.md) §7.5: „taśma wchodzi od przodu, a dźwignia z tyłu gniazda się podnosi”.

**Skutek.** Wejście taśmy jest przy x ≈ 148,9 i patrzy w +x, od szczeliny. Ogon, który po przejściu
przez szczelinę biegnie po stronie F w kierunku +x, trafia na rygiel i nóżki. Przed otworem stoją
C29–C36 i R43–R45 (x 149,2–154), więc obejście łukiem odpada. Ogon ma 12 mm.

**Poprawka zalecana (wariant A z review-9):**

1. Skopiować footprint pod nową nazwą z padem *n* w miejscu padu 31 − *n*.
2. Obrócić J10 o 180° (do 270°), tak żeby blaszki MP i otwór były po stronie szczeliny.
3. Poprowadzić od nowa 30 krótkich ścieżek, przenieść znacznik pinu 1.

Po tej zmianie pad na dużym y nadal niesie sieć palca 1 taśmy, więc schemat, szkło i firmware zostają
bez zmian. Kierunek sprawdziłem jeszcze raz: szkło leży po stronie B świecącą stroną na zewnątrz,
z ogonem w stronę szczeliny, pin 1 jest wtedy przy dużym y, a owinięcie wokół krawędzi szczeliny nie
zmienia współrzędnej y. Złocenia po owinięciu patrzą od płytki; FH34SRJ ma styki z obu stron.

Dwie uwagi do wykonania:

- **Numeracja.** Opis footprintu mówi „underside view, mirrored so pin 1 is at -X”. Według mojego odczytu
  rysunku katalogowego wzór padów jest widokiem od strony elementu (styk nr 1 jest po tej samej stronie
  co na widoku złącza z góry), a „Connector image: underside” opisuje tylko przerywany obrys spodu.
  Odwrócona numeracja z kroku 1 byłaby więc po prostu numeracją katalogową, bez lustra. Fizycznie
  nie ma to znaczenia, bo złącze jest symetryczne i liczy się tylko, która sieć jest na którym y.
- **Długość ogona.** Przy przesunięciu J10 o około 1 mm w +x otwór wypada przy x ≈ 143,6, czyli 2,5 mm
  od krawędzi szczeliny. Usztywnienie taśmy ma 4,5 mm i przy wsunięciu na około 2,5–3 mm wystaje
  1,5–2 mm przed gniazdo, kończąc się tuż przed szczeliną. Na stronę B zostaje szacunkowo 2,5–3,5 mm
  ogona. To mój szacunek, nie wymiar z karty: przed poprawką przyłożyć szkło i gniazdo do wydruku 1:1.

**Wariant C:** zamówić bez J10, C29–C36 i R43–R45 (DNP), a szkło odłożyć do v1b. Wyświetlacz wtedy
na J5 albo J9.

### 2. Pliki produkcyjne w `build/`

**Waga:** blokuje zamówienie

Wszystko z 2026-11-12, sprzed opcji zasilania AAA. Po punktach 1, 3 i 4 uruchomić oba skrypty.
Oczekiwany wynik w wariancie A: BOM 47 pozycji, 120 elementów, tyle samo wierszy w CPL.

### 3. SW17

**Waga:** blokuje zamówienie · **Gdzie:** SW17 (Reset)

Symbol ma DNP i „wyklucz z BOM”, footprint jest obsadzony. BOM idzie ze schematu, CPL z płytki, więc
SW17 jest w CPL bez pozycji w BOM. „Aktualizuj PCB ze schematu” przeniesie flagi. Jeśli SW17 ma być
montowany, odwrotnie: zdjąć DNP z symbolu i dać numer LCSC.

### 4. Nieaktualne wypełnienia stref w zapisanym pliku

**Waga:** przed eksportem · **Gdzie:** okolice U7, x 42–53, y 55–58; strefy GND (F.Cu, B.Cu) i +3V3 (In2.Cu)

Nowe. Ścieżki i przelotki `/AAA_LIM` oraz jedna ścieżka `/AAA_EN` były przesuwane po ostatnim przelaniu
stref, a plik zapisano bez przelania. Miedź stref zapisana w pliku zachodzi więc na te ścieżki: 20
naruszeń prześwitu i 7 naruszeń odstępu od otworu, kilka z prześwitem 0,0000 mm. Dosłownie wzięta
miedź z pliku zwierałaby `/AAA_LIM` z masą i z +3V3.

Autozapis z 13:20:30 różni się od zapisanego pliku tylko wypełnieniami stref, czyli przelanie zostało
zrobione, ale nie zapisane.

`tools/gerbers.sh` używa `--check-zones` i przelewa strefy przy eksporcie. Sprawdziłem: gerbery miedzi
z tą opcją i bez niej się różnią, a z nią są poprawne. Skrypt jest więc bezpieczny. Ryzyko dotyczy
każdej innej drogi: eksportu z wyłączonym sprawdzaniem stref albo wysłania samego pliku `.kicad_pcb`.
Naprawa: B w edytorze PCB, zapis, DRC.

### 5. Gniazdo kołyski J3

**Waga:** przed zamówieniem · **Gdzie:** J3, JST SM02B-GHS-TB(LF)(SN), C189893

Nowe. Magazyn: **3 sztuki**. Kołyska na J3 jest szeregowo między `/SW_IN` a `/VIN_LDO`, więc płytka
bez J3 nie ma +3V3.

Możliwości:

- Sprawdzić w koszyku JLCPCB; jeśli brakuje, zamówić część przez JLCPCB z wyprzedzeniem.
- Oznaczyć J3 jako DNP i wlutować ręcznie (dwa pady sygnałowe i dwie blaszki, raster 1,25 mm).
- Zamiennik XYECONN XY-SM02B-GHS-TB, C54582897, 3917 szt. Nie ma karty, a podany korpus jest szerszy
  (5,0 mm zamiast 4,13 mm). Bez rysunku nie potwierdzam, że pasuje do footprintu.

### 6. Sitodruk

**Waga:** zalecane · **Gdzie:** F.SilkS przy JP5, JP6, JP7; napisy przy U5 i U6

Bez zmian od review-9. Przy zworkach są tylko cyfry 1 i 3. Decyzja P5
w [power-options.md](power-options.md) opiera bezpieczeństwo przelutowania na AAA na procedurze, więc
opis powinien być na płytce:

| Zworka | 1-2 (fabrycznie) | 2-3 | Ostrzeżenie |
|--------|------------------|-----|-------------|
| JP5 | `INT` (RT3) | `EXT` (NTC pakietu) | — |
| JP6 | `LiPo` | `AAA` | „CUT 1-2 FIRST” |
| JP7 | `LiPo` | `AAA` | „CUT 1-2 FIRST” |

Napisy „MCP#2(UI)” (F.SilkS, 88,1; 52,8) i „MCP #1 (BTNS)” (B.SilkS, 55; 36,7) opisują układy, których
na płytce nie ma. Zamienić na TCA9555 albo usunąć.

### 7. Kolejność pinów pakietu Li-Po

**Waga:** ważne, przed pierwszym ogniwem · **Gdzie:** J2

J2: pin 1 `/BAT_CELL`, pin 2 GND, pin 3 `/BAT_NTC`. Kolejność przewodów we wtyku pakietu nie jest
potwierdzona, a J2 nie ma ochrony. Zamówienia to nie blokuje. Przed pierwszym włożeniem ogniwa: miernik
na wtyku, plus na pinie 1.

### 8. Magazyn

Stan z narzędzia JLC, 2026-11-15. Poza J3 wszystkie części są dostępne. Najniższe stany: U1 923,
TS010 974 (14 na płytkę), U7 1006, L4 1797, J1 1921, Y1 2142. Review-8 widział dla Y1 128 szt.
w magazynie JLCPCB, więc te liczby mogą pochodzić z innego magazynu niż ten, z którego idzie montaż.
Rozstrzyga koszyk. L1, L3, C14 i C15 (0201) wymagają montażu Standard, zgodnie z planem.

### 9. Drobne

- **Obrys.** Dolna krawędź biegnie od (24; 59,2) do (150; 59,3): płytka ma 34,9 mm wysokości z lewej
  i 35,0 mm z prawej. Nieszkodliwe; wyrównać, jeśli obudowa zakłada 35,0 mm na całej długości.
- **Model 3D J10.** Nie leży nóżkami na padach ani w bibliotece, ani w instancji na płytce. Kosmetyka,
  ale po poprawce z punktu 1 warto go ustawić, bo podgląd 3D jest najprostszą kontrolą orientacji.
- **C3.** 10 µF na `/BAT_CELL` jest 10 mm od pinów BAT U3, dużo dalej niż pozostałe kondensatory
  ładowarki. Nota w `datasheets` nie podaje wymaganej odległości, więc traktuję to jako dobrą praktykę,
  nie błąd. Przy okazji przeróbek przysunąć; samo w sobie nie blokuje.
- **Stos warstw.** W pliku płytki jest stos jak JLC04161H-3313, a [jlcpcb-order.md](jlcpcb-order.md)
  każe zamawiać bez kontroli impedancji. Linia antenowa ma wtedy około 67–70 Ω. Decyzja znana
  i przyjęta od review-7.

---

## Firmware

**Można zaczynać.** Mapa poniżej nie zmieni się przy żadnym z punktów 1–9. Kod czytałem na commicie
`e9b08b8`, nie uruchamiałem. Proponuję nowy wariant (np. `variant-longfred-v1a`) zamiast przerabiania
`longfred_v1.rs`, którego komentarze odsyłają do nieistniejącego już `plans/004-schematic.md`.

### Mapa GPIO

| GPIO | Sieć | Funkcja | W firmware dziś |
|------|------|---------|-----------------|
| 0 | `/ENC_SW_MCU` (R35, C20) | przycisk enkodera, aktywny niski, wybudzanie z deep sleep | `ENCODER_BUTTON`, `WAKE_PIN`: zgodne |
| 1 | enkoder A (J7.2, R33, C18) | kwadratura, bez zewnętrznego pull-upu | `ENCODER_A`: zgodne |
| 2 | enkoder B (J7.1, R34, C19) | jw. | `ENCODER_B`: zgodne |
| 3 | `/CC1_ADC` | pomiar CC1 USB-C | brak |
| 4 | `/VBAT_ADC` | dzielnik R7 442 kΩ / R8 160 kΩ (×3,76), C13; źródło wybiera JP7 | `BATTERY_ADC`, współczynnik 1,7: do kalibracji |
| 5 | `/CC2_ADC` | pomiar CC2 USB-C | brak |
| 6, 7 | `/I2C_SDA`, `/I2C_SCL` (R17, R18 2,2 kΩ) | U3, U5, U6, OLED | zgodne |
| 8 | R32 10 kΩ do +3V3 | strapping, wolny | — |
| 9 | `/BOOT` (R20, TP3) | strapping | — |
| 10 | `/CHG_INT` (R38 10 kΩ do +3V3) | przerwanie SGM41511, otwarty dren | **`VBUS_PIN` z pull-down: błędne** |
| 11 | `/MCP_INTA` (R22 10 kΩ) | INT U5 i U6 razem, otwarty dren | `MCP_INT` zdefiniowany, nieużywany |
| 12, 13 | USB D−, D+ | USB-Serial-JTAG | — |
| 15 | `/SW_ESTOP` (R42 do +3V3) | E-STOP bezpośrednio, równolegle z U5.P04 | **brak** |
| 16, 17 | `/U0TXD`, `/U0RXD` (TP1, TP2) | UART0 | — |
| 18–23 | `EPD_MOSI`, `SCK`, `CS`, `DC`, `RST`, `BUSY` | SPI do J5, J9, J10 | zdefiniowane, bez sterownika |

Uściślenie wobec review-9: ESP32-C6 wybudza się z deep sleep tylko pinami LP, czyli GPIO0–7. Z tej
płytki są to przycisk enkodera i linie A/B. GPIO15 (E-STOP), GPIO11 i GPIO10 mogą wybudzać tylko z light
sleep. GPIO15 jest pinem strappingu JTAG, ale przy fabrycznych eFuse wciśnięty E-STOP przy starcie
niczego nie zmienia.

### Adresy I2C

0x20 U5, 0x21 U6, 0x6B U3 (SGM41511), 0x3C OLED na J5 albo szkło na J10 w trybie I2C. Bez konfliktów.

### Ekspandery TCA9555

| Układ | Port 0 | Port 1 |
|-------|--------|--------|
| U5, 0x20 | P00 F7, P01 F8, P02 Shift1, P03 Shift2, P04 E-STOP, P05 Menu, P06 Back, P07 wolny | P10–P16 F0–F6, P17 wolny |
| U6, 0x21 | wolny | P10 góra, P11 dół, P12 lewo, P13 prawo, P14 OK, P15 `DIR_REV`, P16 `DIR_FWD`, P17 wolny |

Wszystkie wejścia aktywne niskie. TCA9555 ma wewnętrzne pull-upy 100 kΩ i po włączeniu wszystkie porty
są wejściami, więc inicjalizacja nie jest potrzebna. Odczyt: dwa bajty od rejestru 0x00 (port 0, potem
port 1). Odczyt kasuje INT.

### Co zmienić

| # | Temat | Teraz | Ma być |
|---|-------|-------|--------|
| 1 | Sterownik ekspanderów (`input/expander.rs`) | rejestry MCP23017: zapis 0x00 i 0x0C, odczyt od 0x12 | TCA9555: tylko odczyt od 0x00, bez zapisów inicjalizujących. 0x0C i 0x12 nie są rejestrami TCA9555, więc zachowanie obecnego kodu jest nieokreślone |
| 2 | Mapa przycisków (`config/board.rs`) | F0–F6 w pierwszym bajcie U5, joystick w pierwszym bajcie U6 | F7–Back w bajcie 0 (port 0), F0–F6 w bajcie 1 (port 1). Joystick i kierunek w bajcie 1 U6 |
| 3 | Dźwignia kierunku | jeden bit (`MCP_DIR_PORT_A_BIT = 5`) | dwa bity: `DIR_FWD` niski = naprzód, `DIR_REV` niski = wstecz, oba wysokie = środek |
| 4 | GPIO10 (`power/battery.rs`) | wejście VBUS z pull-down | `/CHG_INT`: zbocze opadające, obecność USB i stan ładowania z rejestrów statusu U3. Pull-down usunąć |
| 5 | E-STOP | tylko przez U5.P04, odpytywanie co 10 ms | dodatkowo GPIO15 z przerwaniem |
| 6 | Krok enkodera (`input/quadrature.rs`) | `DETENT_STEPS = 4` | EC11E15244B2: 30 zatrzasków na 15 impulsów, czyli 2 |
| 7 | Sterownik SGM41511 | brak | skasować watchdog, ustawić ICHG pod ogniwo i VREG, potem wyłączyć albo karmić watchdog; czytać błędy i TS |
| 8 | Wyświetlacz (`ui/display.rs`, `variants/mod.rs`) | SSD1306 I2C, 128×32 | dodać SSD1306 po SPI 128×64 dla J10 (fabrycznie 4-wire SPI przez JP1–JP4) i J9 |
| 9 | Bateria | krzywa Li-Po, współczynnik 1,7 | kalibracja dzielnika; profil AAA z uśpieniem około 3,3 V wybierany w konfiguracji, bo JP7 jest niewidoczny dla firmware |
| 10 | Kierunki joysticka | — | sprawdzić na egzemplarzu, w razie potrzeby zamienić bity P10–P13 |

Punkty 1–3 są warunkiem sterowania pociągami. Punkty 4–6 są małe. Punkty 7–9 mogą przyjść po pierwszym
uruchomieniu; bez punktu 7 ładowanie działa na ustawieniach domyślnych i jest bezpieczne.

## Czego ten przegląd nie potwierdza

- **Próby na fizycznych częściach.** Orientacja J10 wynika z rysunku Hirose, modelu 3D i opisów, nie
  z przyłożenia gniazda i szkła do płytki. Budżet długości ogona w punkcie 1 to szacunek.
- **Niezapisanego stanu w KiCadzie.** Oceniam pliki z 13:14 i 13:20.
- **Stanu magazynu JLCPCB.** Liczby pochodzą z narzędzia JLC; rozstrzyga koszyk.
- **J9.** Kolejności pinów i orientacji modułu Waveshare nie porównałem z rysunkiem modułu.
- **Pracy I2C w trybie samego AAA.** Bez Li-Po i USB układ U3 jest niezasilony i wisi na magistrali.
  Karta nie mówi, czy jego piny wtedy nie obciążają SDA i SCL. Sprawdzić skanem I2C przy pierwszym
  uruchomieniu z AAA.
- **VBAT szkła OLED na USB.** `/VIN_LDO` zasila pin VBAT pompy (zalecane 3,5–4,2 V, maksimum
  bezwzględne 5 V) i przy pełnym ogniwie na USB może być kilkadziesiąt mV powyżej 4,2 V. Niskie ryzyko.
- **Kart RT3 i progów pośrednich JEITA U3.**
- **Strojenia RF, odchyłki kwarcu, mechaniki, kolorów D3, miejsca na koszyczek 3×AAA.**
- **Działania firmware na tej płytce.**

Pobrane dziś karty (katalog Hirose FH34SRJ, TLV758P, XC61C, AO3401A, joystick) leżą tylko
w `/tmp/review10/ds`. Warto je przenieść do `context/datasheets` razem z notami U7, U8 i Q1.
