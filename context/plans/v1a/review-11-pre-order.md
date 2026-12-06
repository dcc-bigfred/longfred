# Review 11 — longfred-v1a przed zamówieniem i przed pracą nad firmware

Przegląd schematu i PCB [longfred-v1a](../../longfred-v1a/longfred-v1a/) po poprawce J10. Poprzedni
przegląd, [review-10-pre-order.md](review-10-pre-order.md), oceniał pliki z 13:20, w których gniazdo
stało jeszcze tyłem do szczeliny.

**Stan plików, 2026-11-15:** `longfred-v1a.kicad_sch` zapisany o 21:54, `longfred-v1a.kicad_pcb`
o 22:27. Firmware `longfred/crates/firmware`: commit `e9b08b8`, bez zmian. Kontrole szły na kopii
w `/tmp`. Poza footprintem `_Reversed` i flagami SW17 pliki projektu nie były modyfikowane.

Od review-10 zmieniło się J10: obrót −90°, footprint z odwróconą numeracją, ścieżki i elementy pompy
poprowadzone od nowa. O 22:21 doszły świeże gerbery, BOM i CPL (punkt 2). O 22:27 flagi SW17 na płytce zrównały się
ze schematem, a o 22:28 BOM i CPL wyeksportowano ponownie, już bez SW17 (punkt 3). Ten sam zapis
płytki ma przelane strefy: DRC bez przelewania daje 0 błędów (punkt 4).

## Werdykt

**Pliki do zamówienia są zgodne. J3 idzie jako zamiennik Bossie, bo JST ma 3 sztuki. Firmware można zaczynać od razu.**

J10 jest poprawne: wejście taśmy patrzy na szczelinę, a pad 1 leży tam, gdzie schodzi palec 1 szkła.
DRC po przelaniu stref ma 0 naruszeń i 0 niepołączonych. Gerbery są z 22:21, BOM i CPL z 22:28. SW17 jest DNP i nie wchodzi do żadnego z tych plików
(punkt 3). J3 na zamówieniu to Bossie BX-GH1.25-2PWT, C18077718, bo JST zostało 3 sztuki
(punkt 5).

| Pytanie | Odpowiedź |
|---------|-----------|
| Czy płytka jest gotowa do produkcji? | **Tak.** J3 to Bossie C18077718, bo JST C189893 ma 3 sztuki (punkt 5). Warto jeszcze dopisać sitodruk zworek (punkt 6) |
| Czy można zacząć dostosowywać firmware? | **Tak.** Mapa GPIO, adresy I2C i bity ekspanderów są ostateczne. Lista w sekcji „Firmware” |
| Czy pilot się uruchomi? | **Tak**, o ile J3 będzie obsadzone: kołyska jest szeregowo w torze zasilania |
| Czy jest poprawny elektrycznie? | **Tak.** DRC na zapisie z 22:27 ma 0 błędów także bez przelewania stref |
| Czy będzie bezpieczny? | **Tak, w konfiguracji fabrycznej.** Przy przelutowaniu na AAA ochrona jest tylko proceduralna (punkt 6). Polaryzacja pakietu Li-Po do potwierdzenia (punkt 7) |
| Czy ładowanie zadziała? | **Tak, bez firmware.** Limit wejścia 500 mA z PSEL ogranicza prąd ogniwa do około 0,55 A |
| Czy wyświetlacz zadziała? | **OLED 0,91" na J5: tak.** J9 i szkło na J10: sprzętowo tak, firmware nie ma sterownika SPI. Kolejność pinów J10 zgadza się z taśmą |
| Czy będzie można sterować pociągami? | **Sprzętowo tak, z obecnym firmware nie**: firmware mówi do MCP23017 i ma starą mapę portów |

## Lista zaleceń

| # | Waga | Gdzie | Zalecenie |
|---|------|-------|-----------|
| 1 | zamknięte 22:06 | J10 (148,4; 42,1), obrót −90°, footprint `_Reversed` | Wejście patrzy na szczelinę, pad 1 przy y = 49,35. Sieci zgodne z kartą szkła |
| 2 | zamknięte 22:28 | `build/` | Gerbery z 22:21. BOM i CPL z 22:28: 47 pozycji, 120 elementów, każdy z numerem LCSC, tyle samo wierszy w CPL |
| 3 | zamknięte 22:28 | SW17 | Schemat i płytka: DNP, poza BOM, poza plikiem pozycji. Nie ma go w BOM ani w CPL. Parytet bez ostrzeżenia o SW17 |
| 4 | zamknięte 22:27 | strefy w `longfred-v1a.kicad_pcb` | Zapis z 22:27 ma aktualne wypełnienia. DRC bez przelewania: 0 błędów |
| 5 | zamknięte | J3, C18077718 | JST C189893 ma 3 sztuki. Na schemacie jest Bossie BX-GH1.25-2PWT: ten sam land GH, korpus 5,0 mm zamiast 4,13 mm, mieści się w obrysie J3 |
| 6 | zalecane | sitodruk JP5–JP7, U5, U6 | Opisy `INT/EXT`, `LiPo/AAA` i „CUT 1-2 FIRST”. Stare napisy „MCP #1 (BTNS)” i „MCP#2(UI)” |
| 7 | ważne, przed pierwszym ogniwem | J2 | Kolejność pinów pakietu Li-Po niepotwierdzona, brak ochrony przed odwrotną polaryzacją |
| 8 | sprawdzić w koszyku | Y1, U1, SW1–SW14 | Stany z review-10: Y1 2142, U1 923, TS010 974 (14 na płytkę). Rozstrzyga koszyk JLCPCB |
| 9 | drobne | obrys, model 3D J10, C3 | Dolna krawędź skośna o 0,1 mm; model 3D J10 nie leży na padach; C3 jest 10 mm od pinu BAT |
| 10 | **firmware** | `longfred/crates/firmware` | TCA9555, mapa portów, dźwignia na dwóch bitach, GPIO10, GPIO15, krok enkodera, SGM41511, SPI |
| 11 | dokumentacja | noty i plany | Nota SGM41511 bez RT3 i JP5; opis footprintu J10 i [oled.md](oled.md) §7.5 po zmianie numeracji |

Do zamówienia zostaje koszyk z punktem 8. Punkt 6 najlepiej przed wysłaniem, bo sitodruk jest
już w gerberze z 22:21 i dopisek wymaga nowego zipa. Punkt 10 można robić równolegle.

---

## Wyniki kontroli

- **DRC z przelaniem stref i parytetem**, na pliku z 22:27: 0 naruszeń, 0 niepołączonych.
  Parytet na pliku z 22:27: SW15 (footprint `..._Hole` i DNP, zamierzone) oraz puste pole Datasheet
  na J10. Ostrzeżenia o SW17 już nie ma. Na schemacie J10 jest adres karty Hirose. Na montaż to nie wpływa.
- **DRC bez przelewania**, na pliku z 22:27: 0 błędów. Wypełnienia stref są zapisane razem ze
  ścieżkami. Na pliku z 22:06, przed tym zapisem, było 76 błędów.
- **J10:** footprint `_Reversed`, obrót −90°, pady sygnałowe na x = 148,4, pady MP na x = 145,9.
  Pad 1 na y = 49,35, pad 30 na y = 34,85. Przód korpusu około 4,1 mm od krawędzi szczeliny.
- **Pinout J10** zgodny z kartą ER-OLED0.96-1.3W. Szczegóły w punkcie 1.
- **ERC, netlista, pinouty pozostałych układów, magazyn i geometria zasilania:** bez zmian od
  review-10. Tego przeglądu nie powtarzałem w całości.
- **Pliki w `build/`.** Gerbery z 22:21, BOM i CPL z 22:28. BOM: 47 pozycji, 120 oznaczeń, każda
  z numerem LCSC, J10 jako `Hirose_FH34SRJ-30S-0.5SH_1x30-1MP_P0.50mm_Horizontal_Reversed` (C324727).
  CPL: 120 wierszy, te same oznaczenia co BOM. SW17 nie występuje w żadnym z nich. Gerber ma 14 plików
  (miedź czterech warstw, maska, pasta i sitodruk obu stron, obrys, wiercenia PTH i NPTH, plik
  zadania). Zmiana flag SW17 nie rusza miedzi, więc zipa z 22:21 nie trzeba generować ponownie.

## Przed zamówieniem

### 1. J10, zamknięte

**Waga:** zamknięte 22:06 · **Gdzie:** J10 (148,4; 42,1), obrót −90°

Gniazdo ma footprint `longfred:Hirose_FH34SRJ-30S-0.5SH_1x30-1MP_P0.50mm_Horizontal_Reversed`:
pad *n* leży tam, gdzie w oryginale leży pad 31 − *n*. Pady mocujące są od strony szczeliny, nóżki
i rygiel od strony przeciwnej, czyli taśma wchodzi od szczeliny. Palec 1 szkła, leżącego na licu po
prawej stronie szczeliny, wypada przy dużym y i trafia na pad 1.

| Pin | Funkcja | Sieć | Najbliższy element |
|-----|---------|------|--------------------|
| 2, 3 | C2P, C2N | C30 | 6,1 i 5,5 mm |
| 4, 5 | C1P, C1N | C29 | 4,0 i 3,4 mm |
| 6 | VBAT | `/VIN_LDO` | C32, 1,6 mm |
| 9 | VDD | +3V3 | C33, 1,9 mm |
| 11 | BS1 | JP1.2 | 9,7 mm |
| 13, 14 | CS#, RES# | `/EPD_CS`, `/EPD_RST` | R44 1,4 mm, R45 1,6 mm |
| 15 | D/C# | `/EPD_DC` | — |
| 18 | D0 | JP2.2 | 11,7 mm |
| 19, 20 | D1, D2 | JP3.2 i JP4 | JP4, 6,8 mm |
| 26, 27, 28 | IREF, VCOMH, VCC | R43, C34, C31 i C36 | 2,2 / 1,8 / 1,8 mm |

Piny 1, 8, 10, 12, 16, 17, 21–25, 29 i 30 są na GND. Pin 7 jest niepodłączony. W korytarzu taśmy,
między szczeliną a przodem gniazda, nie ma elementów. Są tam ścieżki i przelotki pod maską.

Ogon ma 12 ± 0,3 mm, z tego 4,5 mm usztywnienia. Od krawędzi szczeliny do przodu korpusu jest około
4,1 mm, dochodzi grubość płytki i łuk. Szkło musi leżeć tuż przy szczelinie. Przed wpięciem warto
przyłożyć szkło i gniazdo do wydruku 1:1.

### 2. Pliki produkcyjne w `build/`, zamknięte

**Waga:** zamknięte 22:21

Gerbery są z 22:21. BOM i CPL wyeksportowano ponownie o 22:28, już po zmianie flag SW17. BOM ma
47 pozycji i 120 elementów, wszystkie z numerem LCSC. CPL ma 120 wierszy i dokładnie te same
oznaczenia. J10 jest w BOM jako footprint `_Reversed`, C324727.

### 3. SW17, zamknięte

**Waga:** zamknięte 22:28 · **Gdzie:** SW17 (Reset), płytka zapisana o 22:27

Symbol bez zmian od 21:54: DNP, poza BOM, na płytce. Footprint na płytce ma teraz te same flagi:
nieobsadzony, wykluczony z BOM i z pliku pozycji. Parytet schemat–płytka nie zgłasza już SW17.
W BOM i CPL z 22:28 nie ma tego oznaczenia. Przycisk resetu zostaje do wlutowania ręcznie, jeśli
będzie potrzebny.

### 4. Wypełnienia stref, zamknięte

**Waga:** zamknięte 22:27

Plik z 22:06 miał nieaktualne wypełnienia i DRC bez przelewania dawał 76 błędów. Zapis z 22:27 ma
wypełnienia zgodne ze ścieżkami: ten sam DRC daje 0 błędów. Gerbery z 22:21 i tak powstawały
z przelaniem w `tools/gerbers.sh`.

### 5. Gniazdo kołyski J3, zamknięte

**Waga:** zamknięte · **Gdzie:** J3, Bossie BX-GH1.25-2PWT, C18077718

JST SM02B-GHS-TB (C189893) ma 3 sztuki. Na schemacie i na płytce numer LCSC to C18077718. Footprint zostaje
`Connector_JST:JST_GH_SM02B-GHS-TB_1x02-1MP_P1.25mm_Horizontal`: karta Bossie ma te same pady
sygnałowe 0,60 × 1,70 mm w rastrze 1,25 mm. Korpus ma 5,0 mm szerokości zamiast 4,13 mm i mieści
się w obrysie J3. Styk jest z brązu fosforowego, prąd 1 A. Kołyska dalej siedzi szeregowo między
`/SW_IN` a `/VIN_LDO`.

### 6. Sitodruk

**Waga:** zalecane

Przy JP5, JP6 i JP7 są tylko cyfry 1 i 3. Bezpieczeństwo przelutowania na AAA opiera się na procedurze,
więc opis powinien być na płytce: JP5 `INT` / `EXT`, JP6 i JP7 `LiPo` / `AAA` oraz „CUT 1-2 FIRST”
przy JP6 i JP7. Napisy „MCP #1 (BTNS)” i „MCP#2(UI)” opisują układy, których na płytce nie ma.

### 7. Kolejność pinów pakietu Li-Po

**Waga:** ważne, przed pierwszym ogniwem · **Gdzie:** J2

Pin 1 to `/BAT_CELL`, pin 2 masa, pin 3 `/BAT_NTC`. Kolejność przewodów we wtyku pakietu nie jest
potwierdzona, a J2 nie ma ochrony. Zamówienia to nie blokuje. Przed pierwszym ogniwem: plus na pinie 1.

### 8. Magazyn

Liczby z review-10, 15 listopada. Poza J3 wszystkie części były dostępne. Najniższe stany: U1 923,
TS010 974 (14 na płytkę), U7 1006, L4 1797, J1 1921, Y1 2142. Review-8 widział dla Y1 128 sztuk
w magazynie JLCPCB, więc rozstrzyga koszyk. L1, L3, C14 i C15 (0201) wymagają montażu Standard.

### 9. Drobne

Bez ponownego pomiaru, z review-10. Przeróbka J10 ich nie ruszała.

- Dolna krawędź biegnie od (24; 59,2) do (150; 59,3): 34,9 mm z lewej i 35,0 mm z prawej.
- Model 3D J10 nie leży nóżkami na padach. Nowy footprint używa tego samego modelu i tego samego
  przesunięcia, więc podgląd 3D nadal nie jest kontrolą orientacji.
- C3, 10 µF na `/BAT_CELL`, jest 10 mm od pinów BAT U3. Nota nie wymaga mniejszej odległości.
- Stos warstw jest jak JLC04161H-3313, a zamówienie idzie bez kontroli impedancji. Linia antenowa ma
  wtedy około 67–70 Ω. Przyjęte od review-7.

## Firmware

**Można zaczynać.** Mapa nie zmieni się przy punktach 2–9. Kod czytany na `e9b08b8`, nie uruchamiany.
Proponuję nowy wariant, na przykład `variant-longfred-v1a`, zamiast przerabiania `longfred_v1.rs`.

### Mapa GPIO

| GPIO | Sieć | Funkcja | W firmware dziś |
|------|------|---------|-----------------|
| 0 | `/ENC_SW_MCU` | przycisk enkodera, wybudzanie z deep sleep | zgodne |
| 1, 2 | enkoder A, B | kwadratura, pull-up wewnętrzny | zgodne |
| 3, 5 | `/CC1_ADC`, `/CC2_ADC` | pomiar CC USB-C | brak |
| 4 | `/VBAT_ADC` | dzielnik 442 kΩ / 160 kΩ, źródło wybiera JP7 | współczynnik 1,7, do kalibracji |
| 6, 7 | I2C | U3 0x6B, U5 0x20, U6 0x21, OLED 0x3C | zgodne |
| 8, 9 | strapping | R32 do +3V3, `/BOOT` | — |
| 10 | `/CHG_INT` | przerwanie SGM41511 | **traktowane jak VBUS z pull-down: błędne** |
| 11 | `/MCP_INTA` | INT obu TCA9555 | zdefiniowane, nieużywane |
| 15 | `/SW_ESTOP` | E-STOP, równolegle z U5.P04 | **brak** |
| 18–23 | SPI wyświetlacza | J5, J9, J10 | zdefiniowane, bez sterownika |

Z deep sleep budzą tylko GPIO0–7. GPIO10, GPIO11 i GPIO15 budzą z light sleep. GPIO15 przy fabrycznych
eFuse nie zmienia trybu startu.

### Ekspandery TCA9555

| Układ | Port 0 | Port 1 |
|-------|--------|--------|
| U5, 0x20 | F7, F8, Shift1, Shift2, E-STOP, Menu, Back | F0–F6 |
| U6, 0x21 | wolny | góra, dół, lewo, prawo, OK, `DIR_REV`, `DIR_FWD` |

Wejścia aktywne niskie. Pull-upy 100 kΩ są w układzie, po włączeniu porty są wejściami. Odczyt to dwa
bajty od rejestru 0x00.

### Co zmienić

| # | Temat | Ma być |
|---|-------|--------|
| 1 | `input/expander.rs` | Odczyt TCA9555 od 0x00, bez zapisów do rejestrów MCP23017 |
| 2 | `config/board.rs` | F7–Back w bajcie 0 U5, F0–F6 w bajcie 1. Joystick i kierunek w bajcie 1 U6 |
| 3 | Dźwignia | `DIR_FWD` niski = naprzód, `DIR_REV` niski = wstecz, oba wysokie = środek |
| 4 | GPIO10 | `/CHG_INT` na zbocze opadające. Stan USB i ładowania z rejestrów U3. Zdjąć pull-down |
| 5 | E-STOP | Dodatkowo GPIO15 z przerwaniem |
| 6 | Enkoder | `DETENT_STEPS = 2` (30 zatrzasków na 15 impulsów) |
| 7 | SGM41511 | Skasować watchdog, wpisać ICHG i VREG, potem wyłączyć watchdog albo go karmić |
| 8 | Wyświetlacz | SSD1306 po SPI, 128×64, dla J10 i J9. Dziś jest I2C 128×32 |
| 9 | Bateria | Kalibracja dzielnika i profil AAA z uśpieniem około 3,3 V |
| 10 | Joystick | Kierunki sprawdzić na egzemplarzu |

Punkty 1–3 są warunkiem sterowania pociągami. Bez punktu 7 ładowanie idzie na ustawieniach domyślnych
i jest bezpieczne, bo prąd ogranicza PSEL.

## Czego ten przegląd nie potwierdza

- **Próby na fizycznych częściach.** Kolejność pinów J10 wynika z geometrii szkła i katalogu Hirose,
  nie z przyłożenia gniazda i taśmy do płytki. Budżet długości ogona to szacunek.
- **Całości review-10 powtórzonej na pliku z 22:06.** ERC, Konnect, magazyn, obrys, C3 i pinouty poza
  J10 przyjąłem z review-10. Od tamtego przeglądu ruszało się J10 i jego otoczenie.
- **Stanu magazynu JLCPCB.** Liczby J3 i pozostałych części są z review-10. Rozstrzyga koszyk.
- **J9.** Kolejności pinów modułu Waveshare review-10 nie porównał z rysunkiem modułu.
- **Pracy I2C w trybie samego AAA.** Bez Li-Po i USB układ U3 jest niezasilony i wisi na magistrali.
- **VBAT szkła na USB.** `/VIN_LDO` przy pełnym ogniwie może być kilkadziesiąt mV powyżej 4,2 V.
  Maksimum bezwzględne karty to 5 V.
- **Strojenia RF, odchyłki kwarcu, mechaniki i miejsca na koszyczek 3×AAA.**
- **Działania firmware na tej płytce.** Kod czytałem, nie uruchamiałem.
