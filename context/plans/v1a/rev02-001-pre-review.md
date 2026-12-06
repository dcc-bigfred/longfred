# Rev 02 / 001 — pre-review longfred-v1a pod rewizję 2

Data: 2026-12-03. Przedmiot: `boards/longfred-v1a/` w stanie, który poszedł na próbną serię 20 sztuk
(`longfred-v1a.kicad_sch` z 17.11, `longfred-v1a.kicad_pcb` z 18.11). Cel: lista zmian do rewizji 2,
która ma lepiej wypaść w badaniach CE/RED (EMC, ESD, radio, bezpieczeństwo ogniwa) i przy okazji
poprawić błędy rewizji 1. Osobno oceniam przejście na 6 warstw (§7).

Pliki projektu nie były modyfikowane. Netlista pochodzi z `kicad-cli sch export netlist`, geometria
z odczytu płytki przez API `pcbnew` (pozycje padów, długości ścieżek per warstwa, wypełnienia stref,
pokrycie ścieżek płaszczyzną odniesienia) oraz z renderów warstw.

## 0. Werdykt

**Rewizja 1 jest poprawna elektrycznie i nadaje się do uruchomienia firmware'u, ale w obecnej postaci
nie wysyłałbym jej do laboratorium.** Nie znalazłem błędu połączeń, który unieruchamia płytkę.
Znalazłem natomiast pięć grup problemów, z których każda może samodzielnie oblać badanie albo
uszkodzić egzemplarz:

1. **ESD.** Dźwignia przełącznika kierunku i wałek enkodera to metal dostępny dla palca, który nie
   jest połączony z niczym. Linie z tych elementów oraz z 14 przycisków i joysticka wchodzą prosto
   w piny układów o odporności 2 kV HBM (§2).
2. **Tor radiowy.** Linia 50 Ω, dopasowanie i filtr harmonicznych nie są ani zmierzone, ani
   kontrolowane w produkcji. Prototypy mają linię ok. 67–70 Ω (§1).
3. **Prądy powrotne.** Cała strona przycisków (B.Cu, 1,54 m ścieżek) odnosi się do płaszczyzny +3V3,
   a ta jest pocięta 418 mm ścieżek sygnałowych. Masa i +3V3 spotykają się w dziesięciu
   kondensatorach, z czego osiem leży na odcinku 40 mm (§3).
4. **Zegary i kable.** Zegar SPI wyświetlacza biegnie 138 mm przez całą płytkę bez rezystora
   szeregowego i wychodzi na goldpin. Zegar flasha ma 35 mm i rezystor po złej stronie (§3.3, §3.4).
5. **Bezpieczeństwo ogniwa.** Brak ochrony przed odwrotnym wpięciem pakietu, domyślny termistor to
   ten na płytce, a nie w pakiecie, a zworki JP6/JP7 pozwalają ładować baterie AAA (§5).

Przejście na **6 warstw rekomenduję** (§7). Nie jest warunkiem CE, ale usuwa problem 3 u źródła,
upraszcza 4 i kosztuje mniej niż jedna powtórka badań emisji.

Waga uwag:

| Znak | Znaczenie |
|---|---|
| **K** | krytyczne: realne ryzyko niezaliczenia badania albo uszkodzenia; w rewizji 2 obowiązkowo |
| **W** | ważne: wyraźnie poprawia margines; pominięcie wymaga świadomej decyzji |
| **D** | drobne: porządek i dobre praktyki |

Pewność: **[SPRAWDZONE]** — odczytane z plików projektu albo karty w repo; **[ANALIZA]** — mój
rachunek z tych danych; **[DO WERYFIKACJI]** — wiedza spoza repo, potwierdzić przed decyzją.

### Lista uwag

| # | Waga | Obszar | Skrót | § |
|---|---|---|---|---|
| 1 | **K** | ESD | Tuleja i dźwignia MTS-103 (H3) oraz korpus i wałek EC11 nie mają połączenia z GND | 2.1 |
| 2 | **K** | ESD | 21 linii przycisków, joysticka i kierunku bez rezystora szeregowego, prosto w TCA9555 i GPIO15 | 2.2 |
| 3 | **K** | RF | Zamówienie bez kontroli impedancji; linia 0,16 mm wychodzi ~67–70 Ω | 1.1 |
| 4 | **K** | RF | Dopasowanie C14/L1/C15 nigdy niestrojone; harmoniczne i moc niezmierzone | 1.2 |
| 5 | **K** | EMC | B.Cu odnosi się do +3V3 (In2); In2 niesie 418 mm sygnałów; rdzeń 1,265 mm | 3.1 |
| 6 | **K** | EMC | `/EPD_SCK` 138 mm, bez terminacji, nad przerwami In2, wychodzi na J5 | 3.3 |
| 7 | **K** | Bezp. | Brak ochrony przed odwrotnym wpięciem pakietu na J2 | 5.1 |
| 8 | **K** | Bezp. | JP5 domyślnie na RT3 (płytka), nie na NTC pakietu; słabszy dowód do Annex M | 5.2 |
| 9 | **K** | Bezp. | JP6/JP7: zmostkowanie trzech pól ładuje AAA z Li-Po albo USB | 5.3 |
| 10 | **W** | RF | Brak filtra LC na VDDA3P3 (U1 piny 2, 3) | 1.3 |
| 11 | **W** | RF | Pad sygnałowy J4 (1,05 × 1,0 mm) nad pełną masą In1 | 1.4 |
| 12 | **W** | RF | Brak miejsca na ekran nad U1, Y1, U2 i dopasowaniem | 1.5 |
| 13 | **W** | RF | Offset kwarcu niezmierzony; C7/C8 to wartości startowe | 1.6 |
| 14 | **W** | EMC | Flash 12 mm od U1; `SPICLK` 35 mm z dwiema przelotkami; R27 przy flashu, nie przy U1 | 3.4 |
| 15 | **W** | EMC | Kable ogniwa (J2) i kołyski (J3) bez filtracji przy złączu | 3.5 |
| 16 | **W** | EMC | Trzy złącza wyświetlacza na wspólnych sieciach; wariant do badań nie jest zamrożony | 3.6 |
| 17 | **W** | EMC | Szew masy na dolnej krawędzi ma przerwę 53 mm; płaszczyzny cofnięte jednakowo 0,53 mm | 3.7 |
| 18 | **W** | EMC | 86 ze 149 przelotek sygnałowych ma najbliższą przelotkę GND dalej niż 2 mm | 3.2 |
| 19 | **W** | ESD/USB | Brak kondensatora na surowym VBUS przy D1; brak ochrony CC1/CC2 | 2.3 |
| 20 | **W** | ESD/USB | Pady ekranu J1 na szprychach termicznych | 2.3 |
| 21 | **W** | ESD | `/EN`: 36 mm, 3 przelotki, 0,84 mm od linii RF; C11 5,2 mm od pinu | 2.4 |
| 22 | **W** | Zasil. | LDO ma słaby PSRR przy 1,5 MHz; `/VIN_LDO` biegnie 110 mm po In2 do J10 | 4.1 |
| 23 | **W** | Zasil. | C3 (BAT) 10 mm od U3; brak małego kondensatora HF na PMID | 4.2 |
| 24 | **W** | Zasil. | `/BAT_CELL` wąska i rozgałęziona; 32 mm odnogi do J12 pod gniazdem USB | 4.3 |
| 25 | **W** | Odsprz. | U1 ma 5 kondensatorów na 7 pinów zasilania; +3V3 dochodzi przez 1,38 mm przelotki | 4.4 |
| 26 | **W** | Test | Brak pól pomiarowych +3V3, SYS, VIN_LDO, BAT, EN, I²C, GND | 6.1 |
| 27 | **D** | EMC | Linie enkodera 45 mm wzdłuż krawędzi, 0,8–1,4 mm od niej | 3.7 |
| 28 | **D** | EMC | Szczelina FPC 1,5 × 18 mm przecina wszystkie płaszczyzny | 3.8 |
| 29 | **D** | RF | Przelotka `/I2C_SCL` 0,53 mm i ścieżka +3V3 0,53 mm od linii RF | 1.7 |
| 30 | **D** | USB | Para za R3/R4: 45 mm po B.Cu, 14 i 8 mm nad przerwami In2 | 3.2 |
| 31 | **D** | Porządek | Sitodruk „MCP”, land `_H9.0mm_COMPAT`, skos krawędzi 0,1 mm, symbole poza biblioteką | 6.2 |

## 1. Tor radiowy (RED art. 3.2, EN 300 328)

Stan: U1.1 → C14 1,5 pF do masy → L1 2,4 nH → C15 1,5 pF do masy (C16 DNP) → L3 0 Ω → J4 (u.FL).
Trzy odcinki na F.Cu, razem 23,4 mm (`/RF_ANT` 3,1 mm, `/rf/RF_M` 4,2 mm, `/rf/ANT` 16,1 mm),
szerokość 0,16 mm, odstęp wylewki 0,30 mm, 19 przelotek GND w pasie 1,6 mm, bez przelotek na linii.
Pod linią In1 jest ciągła. [SPRAWDZONE] To jest porządnie zrobione. Uwagi dotyczą tego, czego nie
widać w plikach.

### 1.1 Kontrola impedancji — K

Plik ma stackup JLC04161H-3313 (prepreg 0,0994 mm), dla którego 0,16 mm daje ok. 48–50 Ω.
[ANALIZA] Zamówienie poszło jednak bez kontroli impedancji, więc prototypy mają domyślny prepreg
ok. 0,21 mm i linię ok. 67–70 Ω ([review-7-pre-order.md](review-7-pre-order.md) #3,
[jlcpcb-order.md](jlcpcb-order.md)). Odcinek L3→J4 ma 16 mm, czyli blisko λ/4, więc
niedopasowanie nie jest pomijalne.

Dla rewizji 2: **zamówić z kontrolą impedancji i wskazanym stackupem.** Bez tego wynik strojenia
z §1.2 nie przenosi się między partiami, a badanie dotyczy konkretnej partii.

### 1.2 Strojenie i pomiar przewodzony — K

Wartości C14, L1, C15 są przepisane z TinyC6, a tamta płytka ma inny stackup i inną geometrię.
Sieć CLC pełni dwie role: dopasowuje i tłumi harmoniczne nadajnika. EN 300 328 mierzy emisje
niepożądane nadajnika, a druga i trzecia harmoniczna (4,8 i 7,2 GHz) to typowe miejsce porażki
gołego czipu. [DO WERYFIKACJI: limit i metoda w aktualnym wydaniu normy]

Złącze u.FL jest tu zaletą: pomiar przewodzony robi się wprost na J4. Plan dla rewizji 2:

- VNA na J4 z wylutowanym L3 w obie strony (impedancja czipu i impedancja toru antenowego);
- moc i harmoniczne na analizatorze widma przy firmware testowym Espressif;
- wynik wpisać do BOM-u jako wartości docelowe, C16 zostawić jako pole strojenia.

Strojenie na prototypach ma ograniczoną wartość, bo ich linia nie ma 50 Ω. Da się na nich
sprawdzić metodę i rząd wielkości harmonicznych, nie wartości końcowe.

### 1.3 Filtr na VDDA3P3 — W

U1 piny 2 i 3 siedzą wprost na +3V3. Najbliższe kondensatory to C17 (2,8 mm), C6 (3,4 mm) i C5
10 µF (3,5 mm). [SPRAWDZONE] Wytyczne Espressif dla ESP32-C6 przewidują na tych pinach filtr
CLC z małą indukcyjnością szeregową, właśnie pod harmoniczne. [DO WERYFIKACJI: wartości
z aktualnych „Hardware Design Guidelines”] Punkt był odłożony na rewizję 2 w
[review-3.md](review-3.md) #19. Dodać: 10 µF, indukcyjność szeregowa 0402, 100 nF + 1 µF przy
pinach.

### 1.4 Pad J4 nad masą — W

Pad sygnałowy u.FL ma 1,05 × 1,0 mm, a linia 0,16 mm. Nad pełną In1 w odległości 0,0994 mm pad
wnosi ok. 0,38 pF do masy, co przy 2,45 GHz daje samo z siebie odbicie rzędu −17 dB. [ANALIZA]
Standardowe rozwiązanie to wycięcie w najbliższej płaszczyźnie pod padem, tak żeby pad odnosił
się do głębszej warstwy masy. Na 4 warstwach głębiej jest +3V3, więc wycięcie wymaga lokalnej
wyspy GND na In2. Na 6 warstwach wychodzi naturalnie. Reguła `RF_KO` nie blokuje dziś miedzi
(strefa ma wyłączone wszystkie zakazy, działają tylko reguły z `.kicad_dru`). [SPRAWDZONE]

### 1.5 Miejsce na ekran — W

Wszystkie moduły Espressif mają puszkę ekranującą. Goły czip z flashem 12 mm dalej i kwarcem
obok linii RF jej nie ma i nie ma gdzie jej przylutować. Dodanie pól pod ramkę ekranu (U1, Y1,
C7, C8, L2, U2, dopasowanie, bez ładowarki) kosztuje tylko miejsce, a puszkę można obsadzić
dopiero wtedy, gdy pomiar pokaże potrzebę. Montrose zaleca dokładnie to: przelotki pod płot
wstawić od razu, bo dopisanie pozycji do BOM-u jest łatwiejsze niż zmiana płytki
(`knowledge-sources/emc-compliance-book/05-interconnects-io.md` §5.1.3).

### 1.6 Kwarc — W

C7 i C8 mają 15 pF jako wartość startową, a offset częstotliwości nigdy nie był zmierzony
([review-3.md](review-3.md) #27). EN 300 328 nie ma osobnego limitu ppm dla tej klasy urządzeń,
ale 802.11 w paśmie 2,4 GHz wymaga ±25 ppm, a offset przesuwa też widmo względem maski.
[DO WERYFIKACJI: oba zdania w aktualnych wydaniach] Zmierzyć na prototypie nośną CW i dobrać C7/C8.

Geometria jest akceptowalna: `/XTAL_N_MCU` 6,7 mm, `Net-(C8-Pad1)` 9,8 mm, `/XTAL_P_MCU` 2,5 mm,
pod spodem pełna In1. Ścieżka `/XTAL_P_MCU` biegnie 1,2 mm od linii RF, a C8 ok. 1,6 mm.
[SPRAWDZONE] W tym czipie piny kwarcu i antena leżą w jednym narożniku, więc bliskości nie da się
uniknąć. To kolejny argument za ekranem z §1.5.

### 1.7 Sąsiedzi linii RF — D

W odległości poniżej 1 mm od osi linii są: przelotka i ścieżki `/I2C_SCL` (0,53 mm), ścieżka
+3V3 na F.Cu (0,53 mm), `/EN` (0,84 mm). [SPRAWDZONE] I²C jest wolne i niegroźne dla radia, ale
w drugą stronę 2,4 GHz wchodzi w linię resetu (§2.4). W rewizji 2 trzymać obce przelotki
i ścieżki F.Cu co najmniej 3 szerokości od linii, za płotem z przelotek.

Ochrony ESD na linii antenowej ([review-3.md](review-3.md) #21) **nie polecam**. Złącze jest
wewnątrz plastikowej obudowy i nie jest dostępne dla wyładowania, a dioda dokłada pojemność
i nieliniowość w torze, który ma przejść badanie harmonicznych.

## 2. ESD (EN 301 489-1, EN 61000-4-2: ±4 kV kontakt, ±8 kV powietrze)

Obudowa jest plastikowa, więc nie ma chassis, do którego można odprowadzić wyładowanie. Montrose
dla takiego przypadku daje dwie drogi: odizolować albo cofnąć każdy metal dostępny z zewnątrz,
a tam, gdzie się nie da, ograniczyć prąd elementem szeregowym na każdej linii
(`knowledge-sources/emc-compliance-book/06-esd-protection.md` §6.3 i §6.4.2). Jedynym odbiornikiem
ładunku jest płaszczyzna masy, a ta jest tu dobra (In1 ciągła na całej płytce).

Kryterium z [006-red-config-sheet.md](006-red-config-sheet.md) §6: restart z samoczynnym powrotem
jest dopuszczalny, fałszywa komenda prędkości, kierunku albo zablokowany EStop nie.

### 2.1 Pływający metal pod palcem — K

| Element | Stan | Skutek |
|---|---|---|
| Przełącznik kierunku MTS-103, otwór H3 Ø 6,5 mm | Otwór NPTH, bez miedzi. Płytka `connector` łączy tylko trzy styki. Tuleja, nakrętka i dźwignia nie mają sieci. [SPRAWDZONE] | Wyładowanie kontaktowe w dźwignię ładuje korpus, a ten przebija na styki wewnątrz przełącznika i dalej na `/mcp-ui/DIR_FWD`, `/mcp-ui/DIR_REV`, czyli prosto w U6 P16 i P15 |
| Enkoder EC11E15244B2 | Wałek metalowy (nota w `context/datasheets/C470754-EC11E15244B2/`). Na płytce `rotary-connector` łapy korpusu mają pady bez sieci. [SPRAWDZONE] | Jak wyżej, na `/ENC_A`, B i przycisk. Tu jest 100 Ω i 10 nF, co przy wyładowaniu 8 kV z 150 pF zostawia na kondensatorze ok. 120 V i prąd rzędu 1 A w diody GPIO. [ANALIZA] |

Zmiany:

- **H3:** pierścień odsłoniętej miedzi GND wokół otworu po stronie nakrętki (albo podkładka
  z oczkiem lutowniczym) z połączeniem pełnym, nie przez szprychy, i przelotkami do In1 tuż obok.
- **EC11:** łapy korpusu na płytce `rotary-connector` do GND, a GND tej płytki do głównej krótkim,
  szerokim połączeniem. Dziś masa idzie pinami 3 i 4 złącza J7.
- **Linie A, B, SW:** podnieść R33–R35 ze 100 Ω do 470 Ω–1 kΩ. Stała czasowa z 10 nF rośnie do
  5–10 µs, co dla enkodera 15 impulsów na obrót jest bez znaczenia. Montrose podaje 1 kΩ jako
  wartość, którą wejście CMOS znosi bez problemu (§6.4.2).
- **Linie DIR:** rezystor szeregowy 470 Ω–1 kΩ przy U6 i mała dioda TVS albo 1 nF przy J8.

Jeśli dobór gałki i kapturka dźwigni pozwala na wersje izolowane, to jest to rozwiązanie
równoległe, nie zamiast: badanie robi się też wyładowaniem powietrznym w szczeliny.

### 2.2 Przyciski, joystick, EStop — K

SW1–SW14, pięć linii joysticka J6 i `/SW_ESTOP` wchodzą bez żadnego elementu szeregowego w piny
TCA9555 (2 kV HBM, 1 kV CDM wg noty w repo), a `/SW_ESTOP` dodatkowo wprost w GPIO15 U1.
[SPRAWDZONE] Kapturki przycisków wystają przez otwory obudowy, więc wyładowanie powietrzne 8 kV
ma do metalowej ramki przycisku kilka milimetrów po powierzchni plastiku.

Zmiana: drabinki rezystorowe 4 × 470 Ω–1 kΩ między przyciskami a ekspanderami, po stronie
układu. Pull-up wewnętrzny ma 100 kΩ, więc poziom niski zostaje poniżej 40 mV. Dla `/SW_ESTOP`
osobny rezystor przy GPIO15. To samo rozwiązanie jest już przyjęte w v1b („rezystory przy
układzie, klampy przy złączu, metal pod palcem do GND”,
[../v1b/004-pre-review-1.md](../v1b/004-pre-review-1.md) §1).

### 2.3 USB — W

D1 (USBLC6-2SC6) stoi 3 mm od padów J1, linie przechodzą przez jego pady, przelotka GND jest
1,1 mm od pinu 2. [SPRAWDZONE] To jest dobrze. Do poprawy:

- **Kondensator na surowym VBUS.** Pin 5 D1 siedzi na `/VBUS` przed ferrytem, a pierwszy
  kondensator (C1) jest dopiero za FB1. Diody sterujące D1 odprowadzają udar dodatni do szyny
  VBUS, która bez kondensatora jest dla szybkiego impulsu wysoką impedancją. Dodać 100 nF
  (C28 z [review-4.md](review-4.md) #12, do dziś nieobsadzony) przy pinie 5. Ten sam kondensator
  zwiera też w.cz. na żyle zasilania kabla.
- **CC1/CC2.** Bez ochrony; do GPIO3 i GPIO5 prowadzi tylko 10 kΩ. Styki CC leżą w gnieździe
  obok VBUS. Przy gnieździe z metalową osłoną EN 61000-4-2 każe wyładowywać w osłonę, nie
  w styki [DO WERYFIKACJI w normie], więc to margines, nie warunek. Najprościej wymienić D1 na czterokanałową matrycę obejmującą
  D+, D−, CC1, CC2 albo dodać dwie diody 0402, jak w v1b.
- **Ekran J1.** Cztery pady SH są THT i dostały szprychy termiczne (ustawienie strefy: relief
  tylko dla THT), a najbliższe przelotki GND są 2,1–2,9 mm dalej. [SPRAWDZONE] Wyładowanie
  kontaktowe w osłonę gniazda to najpewniejszy punkt badania. Dać połączenie pełne i po dwie
  przelotki przy każdym padzie; gniazdo lutuje JLCPCB, więc relief nie jest potrzebny.
- **TVS na VBUS.** Pole pod diodę SOD-323 między VBUS a GND przy gnieździe. Wartość to decyzja:
  5 V chroni najlepiej, ale spali się na wadliwej ładowarce 9–12 V, którą U3 by przeżył
  (maksimum 20 V). Proponuję pole i obsadzenie po pomiarze przepięcia przy wpinaniu kabla.

### 2.4 Reset — W

`/EN` ma 36 mm (24 mm po B.Cu), trzy przelotki, biegnie do nieobsadzonego SW17 przy lewej
krawędzi i mija linię RF w odległości 0,84 mm. C11 (1 µF) stoi 5,2 mm od U1.4, wbrew własnemu
kryterium ≤ 3 mm z [review-4.md](review-4.md) #6. [SPRAWDZONE] Długa linia resetu to pierwsze
miejsce, w którym ESD i pole własnego nadajnika zamieniają się w restart. Montrose opisuje ten
przypadek wprost (`08-additional-techniques.md` §8.1).

Zmiana: C11 albo dodatkowe 100 nF w odległości do 2 mm od pinu 4, przycisk reset blisko U1
(albo rezystor 1 kΩ szeregowo przy U1 w stronę przycisku), linia z dala od RF.

### 2.5 Co jest w porządku

- In1 jest jedną ciągłą płaszczyzną GND na całej płytce, bez podziałów. [SPRAWDZONE]
- Enkoder ma filtry RC przy złączu, czyli po właściwej stronie.
- Wyświetlacz i antena są wewnątrz obudowy. Dla okna wyświetlacza i szczelin obudowy liczy się
  droga po powierzchni; przyjąć co najmniej 8–10 mm od krawędzi otworu do najbliższego metalu.
  [DO WERYFIKACJI na obudowie]

## 3. EMC: emisja i odporność (RED art. 3.1(b), EN 301 489-1/-17)

### 3.1 Płaszczyzny odniesienia — K

Stackup: F.Cu / 0,0994 mm / In1 GND / **rdzeń 1,265 mm** / In2 +3V3 / 0,0994 mm / B.Cu.

| Warstwa | Co niesie | Odniesienie | Pomiar |
|---|---|---|---|
| F.Cu | elektronika, RF, ładowarka | In1 GND, ciągła | 1469 mm nad masą, 109 mm nad antypadami |
| B.Cu | przyciski, joystick, U5, ale też USB i SPI | In2 **+3V3** | 1340 mm nad +3V3, **201 mm nad przerwami** |
| In2 | +3V3 oraz 418 mm ścieżek 19 sieci | B.Cu (wylewka GND, pocięta) | 153 mm bez miedzi GND nad sobą |

[SPRAWDZONE: próbkowanie co 0,2 mm każdej ścieżki względem wypełnień stref]

Trzy konsekwencje:

- Prąd powrotny każdej ścieżki B.Cu płynie w +3V3, nie w masie. Do masy wraca tylko tam, gdzie
  stoi kondensator. Między In1 a In2 jest 1,265 mm rdzenia, co daje ok. 130 pF na całą płytkę,
  czyli nic. [ANALIZA] Montrose o takim układzie: odsprzęganie międzypłaszczyznowe „praktycznie
  nie istnieje”, a prąd powrotny warstwy przy zasilaniu jest przerwany, jeśli nie poprowadzi się
  obok ścieżki masy (`02-pcb-basics.md` §2.5.3).
- Kondensatorów +3V3–GND jest dziesięć: C5, C6, C17, C10, C12 przy U1, C26 przy U5, C9 przy U2,
  C27 przy U6, C33 i C35 przy J10. Na lewo od x = 55 mm nie ma żadnego, między x = 95
  a x = 150 mm też żadnego. Mediana odległości przelotki sygnałowej od najbliższego z nich to
  8,5 mm, 90. percentyl 23 mm. [SPRAWDZONE]
- In2 nie jest płaszczyzną, tylko trzecią warstwą sygnałową z wylewką. Najdłuższe: `/VIN_LDO`
  110 mm, `/EPD_DC` 62 mm, `/EPD_MOSI` 46 mm, `/MCP_INTA` 30 mm, `/NTC_INT` 23 mm, `/I2C_SCL`
  21 mm. Każda z nich to szczelina, nad którą przechodzą ścieżki B.Cu. Reguła Montrose'a: nie
  prowadzić ścieżek w płaszczyźnie ani przez jej podział (`02-pcb-basics.md` §2.12–2.13).

Ten sam mechanizm został już rozpoznany dla v1b
([../v1b/004-pre-review-1.md](../v1b/004-pre-review-1.md) §4.4) i doprowadził tam do 6 warstw.
Dla v1a nikt go wcześniej nie podniósł. Rozwiązanie w §7.

### 3.2 Przejścia między warstwami — W

Na płytce jest 149 przelotek sygnałowych. Dla 86 z nich najbliższa przelotka GND leży dalej niż
2 mm (mediana 2,1 mm, maksimum 5,1 mm). [SPRAWDZONE] Na obecnym stackupie przelotka GND i tak
nie zamyka pętli przy przejściu F.Cu→B.Cu, bo odniesienie zmienia się z GND na +3V3; robi to
tylko kondensator (Montrose, `04-clock-circuits.md` §4.9.2). Po zmianie stackupu na taki, w którym
obie warstwy zewnętrzne mają pod sobą GND, reguła „przelotka GND przy każdej zmianie warstwy”
zaczyna działać i trzeba ją wpisać do zasad routingu.

Para USB za R3/R4 idzie 45 mm po B.Cu, z czego `/USB_MCU_D+` 14 mm, a `/USB_MCU_D-` 8 mm nad
przerwami In2. Dla Full Speed to akceptowalne funkcjonalnie ([review-4.md](review-4.md) #7), ale
w rewizji 2 para powinna zostać na F.Cu nad In1.

### 3.3 Zegar SPI wyświetlacza — K

`/EPD_SCK`: U1.32 → J5.5, J9.4, JP2 → J10. Razem 138 mm (108 mm po B.Cu), 5 przelotek, 31 mm nad
przerwami In2, **bez rezystora szeregowego**. `/EPD_MOSI` 153 mm, `/EPD_CS` 147 mm, z czego 40 mm
nad przerwami. [SPRAWDZONE] Na J5 linie wychodzą na goldpin i dalej kablem Dupont do modułu.

Dla małych urządzeń emisję promieniowaną robi głównie prąd wspólny na kablach, a nie sama płytka
(`knowledge-sources/emc-compliance-guide/00-emc-testing-part-1.md` §1.1–1.2). Z wzoru podanego
tamże wynika, że na kablu 1 m przy 100 MHz limit klasy B wyczerpuje prąd wspólny rzędu kilku
mikroamperów. [ANALIZA] Niezakończona linia zegarowa o stromych zboczach, prowadzona nad
przerwami i wypuszczona na kabel, to podręcznikowy sposób na taki prąd.

Zmiany:

- rezystor szeregowy 33–47 Ω na SCK i MOSI **przy U1**, bez przelotki między pinem a rezystorem;
- w firmware najniższa siła wysterowania GPIO i najniższa częstotliwość SPI, przy której
  odświeżanie jest akceptowalne (Montrose: szybkość zbocza jest głównym źródłem EMI,
  `09-appendix-a.md` rozdz. 2 poz. 35);
- jedna warstwa, ciągła masa pod spodem, bez odnóg do nieużywanych złączy (§3.6).

### 3.4 Flash — W

U2 (SOIC-8 208 mil) stoi 12 mm od U1. Długości: `SPICLK` 34,7 mm z dwiema przelotkami
i odcinkiem B.Cu, `SPIHD` 27,9 mm, `SPICS0` 23,7 mm, `FLASH_D` 23,1 mm. R27 (zegar) leży przy
U2, 32 mm od nadajnika, więc jako terminacja źródłowa nie działa. [SPRAWDZONE] Harmoniczne
zegara flasha (40 albo 80 MHz) wypadają w paśmie 2,4 GHz i obniżają czułość odbiornika; z tego
powodu Espressif każe trzymać flash przy czipie. [DO WERYFIKACJI: zapis w wytycznych]

Opcje, od najskuteczniejszej:

1. **ESP32-C6FH8 albo FH4** (flash w obudowie, QFN32). Znika U2, R23–R29, C9 i cały problem.
   Wariant QFN32 ma 22 GPIO i nie wyprowadza GPIO10 ani GPIO11, na których są dziś `/CHG_INT`
   i `/MCP_INTA`. [DO WERYFIKACJI w pełnej karcie; nota w repo potwierdza tylko istnienie
   wierszy FH4/FH8 w QFN32] Oba sygnały są otwartym drenem, więc można je połączyć w jedną
   linię albo oddać pin jednego z pól testowych UART.
2. Flash w małej obudowie (USON/WSON) tuż przy pinach 20–26, wszystko na F.Cu, rezystor zegara
   przy U1.
3. Moduł ESP32-C6-MINI-1U (decyzja D1 w §8).

### 3.5 Kable wewnętrzne — W

| Kabel | Sieci | Stan | Zmiana |
|---|---|---|---|
| Ogniwo, J2 | `/BAT_CELL`, GND, `/BAT_NTC` | C3 (10 µF) 16 mm od złącza; na NTC nic | 100 nF + 1 nF przy J2.1; 1–10 nF i 1 kΩ szeregowo na `/BAT_NTC` przy złączu |
| Kołyska, J3 | `/SW_IN` (= SYS), `/VIN_LDO` | Oba przewody na potencjale wyjścia przetwornicy; pętla przez wyłącznik | Ferryt szeregowo w `/SW_IN` przy J3, 100 nF + 1 nF do GND na obu pinach; przewody skręcone |
| USB, J1 | VBUS, D±, CC, ekran | FB1, C1, C2 za ferrytem | 100 nF przed ferrytem (§2.3); pole pod dławik wspólny na D± mostkowane 0 Ω |
| Antena, J4 | koncentryk | ekran na dwóch padach GND z przelotkami | bez zmian |

Uzasadnienie: filtr działa tylko tuż przy wejściu kabla („cal może być za daleko”), a typowe
wartości dla wolnych linii to 470 pF–1 nF (`05-interconnects-io.md` §5.1.2, §5.3.1). Linia NTC
ma dodatkowy powód: kabel ogniwa leży w obudowie obok anteny, a pin TS jest wejściem
komparatorów ładowarki. Pole własnego nadajnika jest tam o rzędy silniejsze niż 3 V/m
z badania odporności, więc brak filtra może dawać fałszywe błędy temperatury podczas nadawania.
[ANALIZA]

### 3.6 Warianty wyświetlacza — W

J5 (goldpin 2×5), J9 (otwory modułu Waveshare) i J10 (ZIF pod szkło) wiszą na tych samych
sieciach, więc każdy nieużywany jest odnogą linii zegarowej. Badanie dotyczy konkretnej
konfiguracji, a zmiana wyświetlacza i jego okablowania to wariant wymagający oceny
(`emc-compliance-guide/00-emc-testing-part-1.md` §0.4). W
[006-red-config-sheet.md](006-red-config-sheet.md) wariant wyświetlacza jest nadal otwarty.

Dla rewizji 2: wybrać jeden wyświetlacz dla produktu badanego. Kabel Dupont z J5 jest
najgorszym wariantem pod emisję. Jeśli J5 ma zostać dla e-ink, to z rezystorami szeregowymi
i kondensatorami 100 pF przy złączu oraz z masą na co drugim pinie, nie na jednym
(`07-backplanes-cables.md` §7.2).

### 3.7 Krawędzie — W / D

- Szew przelotek GND przy krawędzi: góra 30 sztuk, największa przerwa 13,9 mm; **dół 22 sztuki,
  największa przerwa 53 mm**; boki co 4–6 mm. [SPRAWDZONE] Przerwa na dole pokrywa się
  z korytarzem `/VIN_LDO` na In2. Docelowo ≤ 5 mm, jak w v1b.
- GND i +3V3 kończą się tak samo, 0,53 mm od krawędzi. Reguła 20-H przy rdzeniu 1,265 mm
  wymagałaby cofnięcia +3V3 o 25 mm, czyli jest tu niewykonalna, i sam Montrose nie każe jej
  stosować zawsze (`08-additional-techniques.md` §8.2). Wystarczy cofnąć płaszczyzny zasilania
  o 1–2 mm względem masy i zamknąć krawędź szwem. Na 6 warstwach z §7.2 zasilanie to wyspy
  wewnątrz wylewki GND, więc do krawędzi w ogóle nie dochodzi.
- Linie enkodera biegną 41–46 mm wzdłuż krawędzi, 0,8–1,4 mm od niej (`Net-(U1-GPIO1)` na B.Cu
  0,82 mm). To sygnały wolne i przefiltrowane, więc waga D, ale reguła „nic krytycznego przy
  krawędzi” (`06-esd-protection.md` §6.4.2 poz. 11) powinna wejść do zasad rewizji 2.

### 3.8 Szczelina FPC — D

Szczelina 1,5 × 18 mm przy x ≈ 140 mm przecina wszystkie cztery warstwy, a obok niej stoją dwa
otwory montażowe J9, które zwężają mostki masy do ok. 4,7 mm (góra) i 5,2 mm (dół). [SPRAWDZONE]
Żadna ścieżka nie przechodzi nad szczeliną, więc nie jest pobudzana wprost. Zwracam uwagę
z jednego powodu: szczelina tej długości w laminacie rezonuje połówkowo w okolicy 4–5 GHz, czyli
blisko drugiej harmonicznej nadajnika. [ANALIZA, niepewne] Tani test: sonda pola bliskiego nad
szczeliną przy nadawaniu ciągłym. Jeśli zostaje tylko jeden wariant wyświetlacza bez taśmy przez
płytkę, szczelina znika.

## 4. Zasilanie i odsprzęganie

### 4.1 LDO i szyna VIN_LDO — W

NCV8177 ma przy 1,5 MHz PSRR rzędu 20–30 dB ([review-01.md](review-01.md) #28). Tętnienia
przetwornicy U3 trafiają więc na +3V3 i na zasilanie wzmacniacza mocy U1, co daje prążki
±1,5 MHz wokół nośnej. Punkt był odłożony „do pomiaru RSSI na USB”. Skoro rewizja 2 ma być
płytką do badań, dodać filtr teraz: ferryt i 10 µF przed U4, razem z filtrem przy J3 z §3.5.

`/VIN_LDO` biegnie 110 mm po In2 wzdłuż dolnej krawędzi tylko po to, żeby zasilić VBAT szkła OLED
(J10 pin 6). To niefiltrowana szyna przetwornicy poprowadzona przez całą długość płytki. Zasilić
ten pin z +3V3 albo przez lokalny filtr RC przy J10, zgodnie z kartą szkła. [DO WERYFIKACJI:
dopuszczalny zakres VBAT sterownika]

### 4.2 Ładowarka U3 — W

Rozmieszczenie jest dobre: C21 (PMID) 1,4 mm od pinu 23, węzeł `/SW` 4,7 mm ścieżki 0,8 mm bez
przelotek, C22 i C25 1,4–2,0 mm od pinów SYS, C24 przy pinach. [SPRAWDZONE] Do poprawy:

- **Pętla PMID.** Masa C21 wraca do pinów 17/18 przez przelotkę, In1 i przelotki pod padem
  termicznym (przyjęte w [review-3.md](review-3.md) #4). Dołożyć 100 nF 0402 między PMID a masę
  pada, możliwie na F.Cu, żeby szybkie zbocza zamykały się w małej pętli.
- **C3 (BAT)** stoi 10 mm od pinów 13/14. Przenieść do 2–3 mm
  ([review-10-pre-order.md](review-10-pre-order.md) #9).
- **C21 ma 22 µF** przy zaleceniu karty 10 µF. Po uwzględnieniu spadku pojemności pod napięciem
  mieści się w limicie USB 10 µF na wejściu, ale bez zapasu. [ANALIZA] Zostawić albo zejść do
  10 µF 25 V.

### 4.3 Ścieżka ogniwa — W

`/BAT_CELL` ma 80 mm ścieżek o szerokości 0,3–0,5 mm, w tym 32 mm odnogi po B.Cu do
nieobsadzanego J12, która przechodzi pod gniazdem USB. [SPRAWDZONE] Odcinek J2→U3 przy 0,4 mm
ma rząd 30–40 mΩ, co przy 0,96 A daje 30–40 mV błędu napięcia końcowego widzianego przez ogniwo
i wydłuża fazę CV. [ANALIZA] W rewizji 2: J2→U3 jako krótka ścieżka ≥ 0,8 mm albo wylewka,
J12 usunąć albo odciąć zworką. Długa, niezabezpieczona odnoga plusa ogniwa to także argument
z §5.1.

### 4.4 Odsprzęganie U1 — W

U1 ma siedem pinów zasilania (2, 3, 5, 23, 28, 37, 40) i pięć kondensatorów: C5 10 µF, C6, C10,
C17 po 100 nF, C12 1 µF. Odległości pin–kondensator: pin 28 → C10 1,4 mm; pin 40 → C17 2,3 mm;
pin 37 → C17 3,3 mm; piny 2, 3 → C17 2,8 mm; pin 23 → C12 3,2 mm; pin 5 → C6 3,4 mm.
[SPRAWDZONE] Wcześniejsze review uznały to za wystarczające i funkcjonalnie tak jest. Dwie uwagi
pod EMC:

- Piny i kondensatory łączą się przez In2, a ta leży 1,38 mm pod F.Cu. Każde przejście to
  1,38 mm przelotki w jedną i drugą stronę, czyli ok. 1–2 nH na pętlę ponad to, co konieczne
  (Montrose, `03-bypassing-decoupling.md` §3.5.5). Na 6 warstwach płaszczyzna zasilania jest
  0,65 mm pod F.Cu, a masa 0,1 mm.
- Dodać po 100 nF dla pinów 5 i 37 oraz komplet z §1.3 dla pinów 2 i 3. Kondensatory tej samej
  wartości obok siebie są w porządku; mieszanie wartości różniących się mniej niż 100× tworzy
  antyrezonans (§3.3 tamże).

Pozostałe układy: U2 → C9 2,0 mm, U5 → C26, U6 → C27, U4 → C4 2,4 mm, bez uwag. [SPRAWDZONE]

## 5. Bezpieczeństwo ogniwa (RED art. 3.1(a), EN IEC 62368-1)

To nie jest EMC, ale jest częścią tej samej deklaracji i w v1b ma priorytet 1.

### 5.1 Odwrotne wpięcie pakietu — K

J2 nie ma klucza elektrycznego ani ochrony; odwrócony pakiet niszczy U3
([review-3.md](review-3.md) #22, przyjęte tylko dla prototypów). Kolejność przewodów w pakietach
1,25 mm nie jest znormalizowana. Na płytce nie ma też bezpiecznika, a J12 pozwala wpiąć ogniwo
bez PCM. W rewizji 2 przenieść rozwiązanie z v1b: FS8205A w minusie ogniwa z detektorem na
2N7002 i klampem na `/TS` ([../v1b/000-intro.md](../v1b/000-intro.md)). Rozważyć bezpiecznik
polimerowy w plusie.

### 5.2 Termistor — K

JP5 jest fabrycznie zmostkowany na RT3, czyli termistor na płytce. Ładowarka mierzy wtedy
temperaturę laminatu, nie ogniwa. [001-requirements.md](001-requirements.md) §7 podaje okno
0–45 °C egzekwowane sprzętowo na NTC **pakietu** jako dowód zgodności z Annex M. Domyślne
położenie zworki temu przeczy. W rewizji 2: domyślnie NTC pakietu, RT3 jako opcja serwisowa.

### 5.3 Ścieżka AAA — K

JP6 i JP7 to zworki trójpolowe; zmostkowanie wszystkich trzech pól łączy AAA z szyną, na której
pracuje ładowarka ([review-8-pre-order.md](review-8-pre-order.md) #2). Ochrona jest wyłącznie
proceduralna. W produkcie z deklaracją to trudne do obrony. W rewizji 2 usunąć ścieżkę AAA
(U7, U8, Q1, J13, JP6, JP7), jak w v1b, albo zastąpić zworki rozwiązaniem, które fizycznie
wyklucza oba źródła naraz.

### 5.4 Firmware — poza płytką, ale blokuje badanie

Bez sterownika SGM41511 obowiązują wartości domyślne: 4,208 V i 2,04 A ograniczone przez PSEL
do ok. 0,55 A z portu. Pakiety poniżej 600 mAh dostają więcej niż 1C. Nie zmienia to płytki,
ale produkt nie może pójść do badań bez tego sterownika.

## 6. Dobre praktyki

### 6.1 Pola pomiarowe — W

Są tylko TP1–TP4 (UART, BOOT, nQON). Do uruchamiania i do pomiarów przedcertyfikacyjnych dodać:
+3V3, `/SYS`, `/VIN_LDO`, `/BAT_CELL`, `/EN`, SDA, SCL, `/CHG_INT` oraz co najmniej dwa pola GND
pod krótką sprężynkę sondy (sonda z przewodem masy 100 mm jest bezużyteczna przy 500 MHz,
`emc-compliance-guide/00-emc-testing-part-1.md` §1.5).

### 6.2 Porządek — D

- Sitodruk „MCP #1 (BTNS)” i „MCP#2(UI)”, nazwy sieci `/MCP_INTA`: układy to TCA9555.
- Przyciski 8,0 mm na landzie `..._H9.0mm_COMPAT` ([review-6.md](review-6.md) #3).
- Dolna krawędź ze skosem 0,1 mm; symbole U1, U3, U4 poza biblioteką projektu (4 ostrzeżenia ERC).
- Resztka ścieżki B.Cu w padzie J8.1.
- Przelotki pod padami termicznymi U1 i U3 otwarte i tylko zakryte maską; przy 6 warstwach
  via-in-pad z wypełnieniem jest wg [../v1b/007-six-layers.md](../v1b/007-six-layers.md) bez
  dopłaty, co zamyka temat z [review-3.md](review-3.md) #7.
- `005-pcb-to-production.md` i `jlcpcb-order.md` opisują stan sprzed kilku zmian (MCP23017,
  119 mm, stackup 7628). Dopisać nagłówek „zastąpione”.

### 6.3 Połączenia sprawdzone bez uwag

Przeszedłem netlistę (143 elementy) pod kątem błędów połączeń. [SPRAWDZONE]

- **U3:** VAC i VBUS razem na `/VBUS_FILT`, nCE do GND, PSEL przez R36 do REGN, BTST–SW 47 nF,
  REGN 4,7 µF, dzielnik TS z REGN, STAT na LED z REGN, nINT z pull-upem R38, nPG wolny.
- **U1:** CHIP_PU z R19/C11, GPIO8 i GPIO9 podciągnięte (R32, R20), GPIO15 z pull-upem R42,
  kwarc z L2 24 nH w XTAL_P, VDD_SPI zasilany z +3V3, flash z osobnym pull-upem HOLD (R29).
- **USB:** CC1 i CC2 po 5,1 kΩ osobno, D+ i D− zdublowane na A/B, SBU wolne, 22 Ω szeregowo.
- **U5/U6:** adresy 0x20 i 0x21, wspólny INT z R22, jedna para pull-upów I²C 2,2 kΩ.
- **Zasilanie wsteczne przy wyłączonej kołysce i wpiętym USB:** przez R40/R41 i dzielnik R7 do
  niezasilanego U1 płynie rząd 0,1 mA i 8 µA. Bez znaczenia. [ANALIZA]

Nie weryfikowałem ponownie pinologii J10 względem szkła (zrobione w review-11) ani mapy
rejestrów ładowarki.

## 7. Sześć warstw

### 7.1 Co to zmienia w liczbach

| Problem na 4 warstwach | Na 6 warstwach |
|---|---|
| 1,54 m ścieżek B.Cu nad +3V3, 201 mm nad przerwami | B.Cu ma własną ciągłą masę 0,1 mm pod sobą |
| 418 mm sygnałów w „płaszczyźnie” In2 | osobna warstwa sygnałowa między płaszczyznami |
| Prąd powrotny F.Cu↔B.Cu tylko przez 10 kondensatorów | przelotka GND obok przelotki sygnału zamyka pętlę |
| +3V3 1,38 mm pod F.Cu | zasilanie 0,65 mm, masa 0,1 mm pod F.Cu |
| Wycięcie pod padem J4 wymaga wyspy GND w +3V3 | głębsza masa jest pod spodem |
| 20-H niewykonalne (25 mm) | zasilanie jako wyspy w wylewce GND, z dala od krawędzi |

### 7.2 Proponowany układ

Ten sam co w v1b, żeby obie płytki miały wspólne reguły:
**JLC06161H-3313** ([../v1b/007-six-layers.md](../v1b/007-six-layers.md)).

| Warstwa | Rola w v1a rev 2 | Dielektryk pod spodem |
|---|---|---|
| F.Cu | elektronika, RF, USB, flash, ładowarka | prepreg 0,0994 mm |
| In1 | GND, pełna, bez ścieżek | rdzeń 0,55 mm |
| In2 | +3V3 jako wyspy tam, gdzie są odbiorniki; reszta GND; bez sygnałów | prepreg 0,1088 mm |
| In3 | długie wolne sygnały: przyciski, I²C, linie statyczne wyświetlacza | rdzeń 0,55 mm |
| In4 | GND, pełna, bez ścieżek | prepreg 0,0994 mm |
| B.Cu | przyciski, joystick, U5, lokalne połączenia | — |

Prepreg zewnętrzny jest ten sam co w 4-warstwowym 3313, więc geometria linii RF (0,16 mm /
0,30 mm) i pary USB zostaje bez zmian. v1a ma jedną szynę logiczną i pobór do 350 mA, więc In2
może być w większości masą; wtedy In3 ma masę z obu stron.

Układ zgadza się z zaleceniami Montrose'a: warstwa 2 jako masa, każda warstwa sygnałowa przy
płaszczyźnie, zegary przy masie, nie przy zasilaniu (`02-pcb-basics.md` §2.5, §2.12). Jego
preferowany wariant sześciowarstwowy ma zasilanie na warstwie 2 (§2.5.4); tu wybieram masę pod
F.Cu ze względu na linię RF i odsprzęganie U1.

### 7.3 Zasady routingu do wpisania razem ze stackupem

- In1 i In4 bez żadnych ścieżek. In2 bez sygnałów.
- Zegary (flash, SPI wyświetlacza), USB i RF tylko na F.Cu, na jednej warstwie od pinu do celu.
- Przy każdej zmianie warstwy sygnału przelotka GND w odległości do 1 mm.
- In3 nie przechodzi pod węzłem `/SW`, L4 ani pod linią RF; trzyma się ≥ 1 mm od krawędzi.
- Szew GND na obwodzie co ≤ 5 mm przez wszystkie warstwy masy.
- Wylewki zasilania cofnięte 2 mm względem masy.
- Zamówienie z kontrolą impedancji.

### 7.4 Czy to konieczne

Nie. Montrose: układ czterowarstwowy S/GND/PWR/S da się uratować ścieżkami masy obok sygnałów
i gęstym odsprzęganiem (§2.5.3, `04-clock-circuits.md` §4.9.2), a v1b 007 słusznie zastrzega, że
CE nie wymaga 6 warstw. Alternatywa czterowarstwowa to S/GND/GND/S z +3V3 prowadzonym ścieżką
0,5 mm i lokalnymi wylewkami. Tyle że wtedy 418 mm ścieżek z In2 musi wrócić na warstwy
zewnętrzne, a B.Cu jest już zajęta polami 14 przycisków. Przy tej gęstości nie widzę na to
miejsca bez wydłużania płytki. [ANALIZA]

Koszt 6 warstw dla formatu 144 × 35 mm nie jest ustalony (v1b 007 zostawia go do wyceny).
Do porównania: jedna powtórka badania emisji promieniowanej z poprawką płytki to kolejna
partia i kolejny termin w laboratorium.

## 8. Decyzje do podjęcia przed rysowaniem rewizji 2

| # | Decyzja | Moja rekomendacja |
|---|---|---|
| D1 | Goły czip czy moduł ESP32-C6-MINI-1U | Rozstrzygnąć teraz, bo zmienia pół płytki. Moduł usuwa §1.2–1.6, §3.4 i większość §4.4 oraz pozwala oprzeć się na raportach przewodzonych producenta ([007-red-cost-savings.md](007-red-cost-savings.md) §B). Jeśli celem rewizji 2 jest przejście badań najmniejszym kosztem, to moduł. Jeśli goły czip zostaje z innych powodów, to z FH8 i ekranem |
| D2 | 4 czy 6 warstw | 6, układ z §7.2 |
| D3 | Który wyświetlacz idzie do badań | Jeden. J9 albo J10; J5 tylko jako wariant deweloperski |
| D4 | Ścieżka AAA | Usunąć z rewizji 2 |
| D5 | Deklarowana moc EIRP | Poniżej 10 dBm, jak proponuje 007 §A; upraszcza zakres EN 300 328 i zmniejsza harmoniczne |

## 9. Co zmierzyć na prototypach, zanim rewizja 2 pójdzie do produkcji

Dwadzieścia płytek to okazja, żeby część hipotez z tego dokumentu zamienić na pomiary.
W kolejności od najtańszego:

1. **Offset kwarcu** na nośnej CW; korekta C7/C8 (§1.6).
2. **RSSI albo PER na USB w trakcie ładowania i na ogniwie.** Różnica powyżej 2–3 dB potwierdza
   §4.1.
3. **Sonda pola bliskiego** (pętla ~10 mm, w dwóch orientacjach, plus sonda pola E) nad: L4
   i `/SW`, U2 i liniami flasha, trasą `/EPD_SCK`, J5 z kablem, szczeliną FPC. Zapisać widma jako
   wzorzec do porównania z rewizją 2 (`emc-compliance-guide` §1.1, §1.9).
4. **Prąd wspólny na kablach** USB, ogniwa i kołyski sondą cęgową; to koreluje z wynikiem
   w komorze lepiej niż sonda pola bliskiego (tamże §1.2).
5. **Harmoniczne i moc na J4**, przewodzone, z firmware testowym (§1.2).
6. **Pistolet ESD:** ±4 kV kontakt w osłonę USB, dźwignię i wałek; ±8 kV powietrze w szczeliny
   przycisków i okno wyświetlacza. Spodziewam się, że dźwignia i wałek nie przejdą; to potwierdzi
   §2.1 i pokaże, co dzieje się z EStop.
7. **Jeden egzemplarz odłożyć jako wzorzec** z opisanym ustawieniem kabli i wersją firmware
   (tamże §1.9). Układ kabli potrafi zmienić wynik o ponad 20 dB.

Błąd pomiarów przedcertyfikacyjnych bywa rzędu ±20 dB (tamże §1.8), więc służą do porównań
i szukania źródeł, nie do orzekania o zgodności.

## 10. Zakres i źródła

**Nie oceniałem:** firmware'u, obudowy i położenia anteny w niej, płytek `connector`
i `rotary-connector` poza połączeniami korpusów, wymagań EN 18031 (cyberbezpieczeństwo; z punktu
widzenia płytki istotne jest tylko to, że zewnętrzny flash jest czytelny bez szyfrowania, a pola
UART i BOOT są dostępne). Koszty i terminy JLCPCB nie były sprawdzane.

**Źródła w repo:** `boards/longfred-v1a/*.kicad_sch`, `longfred-v1a.kicad_pcb`,
`longfred-v1a.kicad_dru`; `boards/connector/`, `boards/rotary-connector/`; noty w
`context/datasheets/`; `context/plans/v1a/` (review-01 … review-12, 001, 005–008);
`context/plans/v1b/` (000, 004, 007).

**Baza wiedzy** (ścieżki względem `contexts/longfred/knowledge-sources/`):

- `emc-compliance-book/` — Montrose, *PCB Design Techniques for EMC Compliance*. Główne źródło
  reguł. W konwersji wypadły wzory i część tabel, więc cytuję tylko zasady i liczby z tekstu.
- `emc-compliance-guide/` — Armstrong, Williams, badania emisji promieniowanej 30 MHz–1 GHz.
- `how-to-design-a-pcb-layout/` — ogólna lista kontrolna, bez liczb; nie cytuję.
- `emc-design-guide-for-pcb/` i `pcb-design-for-real-world-emi-control/` — pliki nie zostały
  skonwertowane (`00-unconverted.md` to notatka o błędzie), więc nie ma z nich nic.

Baza nie zawiera nic o layoucie przetwornic, torach 2,4 GHz, USB ani o RED. Uwagi w tych
obszarach opierają się na kartach w repo i na wiedzy ogólnej, oznaczonej [DO WERYFIKACJI] tam,
gdzie od niej zależy decyzja.
