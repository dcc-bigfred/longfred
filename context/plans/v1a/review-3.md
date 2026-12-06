# Review 3 — gotowość longfred-v1a do produkcji

Przegląd schematu i PCB [longfred-v1a](../longfred-v1a/longfred-v1a/) przed zamówieniem w JLCPCB.
Odniesienia: [001](001-requirements.md), [002](002-sbom.md), [005](005-pcb-to-production.md),
[schematics.md](schematics.md), [components.md](components.md), [review-2.md](review-2.md).

Stan plików z 2026-10-06: commit `de249cb` („Pour GND and 3V3 planes…”), drzewo bez zmian.
Kontrole: `kicad-cli` 10.0.6 (ERC, DRC z przelaniem stref i wszystkimi poziomami ważności,
netlista, eksport warstw do SVG), odczyt pliku PCB przez `pcbnew` z Pythona (tylko odczyt)
oraz Konnect MCP. Żaden plik projektu nie był modyfikowany.

**Aktualizacja 2026-10-18:** U4 na płytce to NCV8177BMX330TCG (C604053). Poniższy przegląd opisuje stan z NCP167.

Współrzędne w mm są w układzie pliku PCB, tak jak w [review-2.md](review-2.md). Obrys płytki zaczyna
się w (22, 24) i ma 119 × 35,2 mm.

## Werdykt

**Elektrycznie: pilot się uruchomi. Produkcja: jeszcze nie — NEEDS ATTENTION.**

Nie ma błędu połączeń, który uniemożliwiłby start po podłączeniu ogniwa, kołyski, wyświetlacza
i elementów THT. Przed zamówieniem trzeba jednak poprawić uziemienie toru radiowego, kondensatory
kwarcu, pojemność na SYS i przelotki w padach, oraz przymierzyć enkoder. Bez tego płytka najpewniej
zadziała, ale z gorszym zasięgiem, ryzykiem niestabilnej ładowarki bez baterii, słabszym uzyskiem
montażu i możliwą przeróbką mechaniczną enkodera.

## Wyniki kontroli automatycznych

- **ERC:** 0 błędów, 4 ostrzeżenia — punkty [13](#13-nazwa-biblioteki-w-footprintach-j7-i-j8),
[14](#14-aktualizacja-symbolu-u3-sgm41511) i [15](#15-wiszący-przewód-na-schemacie-głównym).
- **DRC (strefy przelane, wszystkie poziomy):** 0 naruszeń, 0 niepołączonych elementów.
- **Parytet schemat–płytka:** 10 ostrzeżeń. H1, H4 i FP1–FP6 istnieją tylko na płytce (zamierzone),
J7 i J8 mają niezgodny footprint (punkt 13).
- **Zwarcia, sieci jednopinowe, piny arkusza** `rf`**:** bez uwag.

## Co jest poprawne

- **Netlista zgadza się z [schematics.md](schematics.md) pin po pinie.**
- **Ścieżka zasilania:** ogniwo J2 → tranzystor bateryjny SGM41511 (domyślnie włączony) → SYS →
kołyska J3 → `VIN_LDO` → NCP167 → +3V3. Start z samej baterii działa, bez USB.
- **ESP32-C6:** wariant QFN40 bez flasha (C5364646) z zewnętrznym W25Q64, VDD_SPI z +3V3,
podciągnięcia GPIO8 i GPIO9 dają start z SPI. Kwarc 40 MHz z L2 24 nH na XTAL_P.
- **SGM41511:** rozkład pinów zgodny z kartą, PSEL do REGN (500 mA z nieznanego źródła),
dzielnik TS 9,31 k / 422 k, nCE do GND, nQON na TP4.
- **I2C:** MCP23017 na 0x20 i 0x21, SGM41511 na 0x6B, OLED na 0x3C — bez konfliktów.
- **Elementy THT:**
  - Joystick J6: pin 4 to wspólny GND, zgodnie z kartą katalogową.
  - Enkoder SW15: A, B i S1 przez 100 Ω z 10 nF do GND. J7 to równoległe złącze na moduł enkodera
  w kolejności B, A, GND, GND, SW.
  - Przełącznik kierunku na J8: pin 1 GND, pin 2 do U6 GPA5, pin 3 niepodłączony. Działa z wewnętrznym
  podciągnięciem MCP.
  - TL3305C i joystick 5-way mają footprinty zgodne z kartami.
- **Stos warstw JLC04161H-3313:** In1 to ciągła płaszczyzna GND, In2 to +3V3. Ścieżka RF ma 0,16 mm
z odstępem 0,3 mm od wylewki nad prepregiem 0,0994 mm, czyli ok. 50 Ω jako linia koplanarna.

## Lista zaleceń


| #   | Waga         | Obszar      | Gdzie zmiana           | Zalecenie                                                           |
| --- | ------------ | ----------- | ---------------------- | ------------------------------------------------------------------- |
| 1   | **wysoka**   | RF          | PCB                    | Przelotki GND przy padach masy u.FL (J4) [ZROBIONE]                 |
| 2   | **wysoka**   | RF          | PCB                    | Przelotki GND przy kondensatorach równoległych C15 i C16 [ZROBIONE] |
| 3   | średnia      | RF          | PCB                    | Rząd przelotek GND wzdłuż ścieżki RF [ZROBIONE]                     |
| 4   | średnia      | EMC         | PCB                    | Zszycie wylewek GND [OK, AKCEPTOWALNE]                              |
| 5   | średnia      | zegar       | schemat / BOM          | C7 i C8: 12 pF → 15 pF [ZROBIONE]                                   |
| 6   | średnia      | zasilanie   | schemat / PCB          | Druga pojemność 22 µF na SYS [ZROBIONE]                             |
| 7   | **wysoka**   | produkcja   | PCB lub zamówienie     | 37 otwartych przelotek w padach SMD [ZROBIONE]                      |
| 8   | **wysoka**   | mechanika   | footprint / przymiarka | Footprint enkodera EC11 niezgodny z rysunkiem Alps [OK]             |
| 9   | średnia      | mechanika   | przymiarka             | Miejsce na nakrętkę MTS-102 przy H3                                 |
| 10  | niska        | sitodruk    | PCB                    | Zamienione napisy „BAT” i „PWR ON/OFF” [ZROBIONE]                   |
| 11  | niska        | sitodruk    | PCB                    | Oznaczenia pinów złącza ogniwa J2 [ZROBIONE]                        |
| 12  | średnia      | BOM         | schemat                | Atrybut DNP dla C16 [ZROBIONE]                                      |
| 13  | niska        | BOM         | schemat                | Nazwa biblioteki w footprintach J7 i J8 [ZROBIONE]                  |
| 14  | niska        | schemat     | schemat                | Aktualizacja symbolu U3 (SGM41511)                                  |
| 15  | niska        | schemat     | schemat                | Wiszący przewód na schemacie głównym [ZROBIONE]                     |
| 16  | niska        | BOM         | schemat / PCB          | TP1–TP6 wyłączone z BOM i pliku pozycji [ZROBIONE]                  |
| 17  | średnia      | zamówienie  | formularz JLCPCB       | Kontrola impedancji                                                 |
| 18  | niska        | zamówienie  | formularz JLCPCB       | Ramki technologiczne a J1 wystające 0,4 mm                          |
| 19  | opcjonalna   | EMC         | schemat / PCB          | Filtr LC na VDDA3P3                                                 |
| 20  | opcjonalna   | reset       | schemat / BOM          | C11 na CHIP_PU: 100 nF → 1 µF [ZROBIONE]                            |
| 21  | opcjonalna   | RF          | schemat / PCB          | Ochrona ESD na antenie                                              |
| 22  | uruchomienie | zasilanie   | —                      | Kolejność pinów pakietu baterii                                     |
| 23  | uruchomienie | zasilanie   | —                      | Termistor NTC pakietu                                               |
| 24  | uruchomienie | zasilanie   | —                      | Kołyska przy programowaniu przez USB                                |
| 25  | uruchomienie | RF          | —                      | Antena przed włączeniem radia                                       |
| 26  | uruchomienie | wyświetlacz | —                      | Montaż J5 i podłączenie wyświetlacza                                |
| 27  | uruchomienie | zegar       | —                      | Pomiar odchyłki częstotliwości kwarcu                               |
| 28  | firmware     | zasilanie   | —                      | Watchdog i rejestry SGM41511                                        |
| 29  | firmware     | UI          | —                      | Konfiguracja MCP23017 i odpytywanie U6                              |
| 30  | firmware     | zasilanie   | —                      | Wybudzanie z deep sleep tylko z GPIO0–7                             |
| 31  | firmware     | zasilanie   | —                      | Kalibracja pomiaru napięcia ogniwa                                  |


Punkty 1–16 trzeba zamknąć przed wygenerowaniem plików produkcyjnych, punkty 17–18 przy
składaniu zamówienia. Punkty 19–21 można zrobić teraz albo w następnej rewizji. Punkty 22–31
dotyczą montażu, uruchomienia i firmware.

Po zmianach z punktów 1–16 zawsze na końcu:

1. Wypełnij wszystkie strefy (`B`).
2. Uruchom DRC z zaznaczonym „Przelej strefy” i „Sprawdź zgodność schematu z płytką”.
  Cel: 0 naruszeń, 0 niepołączonych, w parytecie tylko H1, H4 i FP1–FP6.
3. Uruchom ERC. Cel: 0 błędów, 0 ostrzeżeń.
4. Zacommituj zmiany przed eksportem Gerberów.

---

## Przed zamówieniem — PCB i schemat

### 1. Przelotki GND przy padach masy u.FL (J4) [ZROBIONE]

**Waga:** wysoka · **Gdzie:** PCB, F.Cu przy J4

**Problem.** Pady masy J4 leżą na (53,80–54,85; 24,73–26,93) i (56,75–57,80; 24,73–26,93).
Najbliższa przelotka GND jest 6,7–7,2 mm dalej, na (57,1; 32,5). Masa złącza jest połączona
z płaszczyzną In1 tylko przez wylewkę F.Cu. Przy 2,4 GHz (długość fali w laminacie ok. 68 mm)
7 mm to już ok. λ/10, więc ekran kabla nie ma niskoimpedancyjnego powrotu do płaszczyzny
odniesienia ścieżki 50 Ω. Skutek: odbicia, gorsze dopasowanie i promieniowanie z samego złącza.

[005-pcb-to-production.md](005-pcb-to-production.md) Etap 3 wymaga przelotek przy u.FL i wzdłuż linii RF.

**Kroki:**

1. W edytorze PCB włącz tylko warstwy F.Cu, In1.Cu, F.Silkscreen i Edge.Cuts.
2. Ustaw rozmiar przelotki 0,6/0,3 mm (taki jak reszta płytki) na pasku narzędzi.
3. Narzędziem „Dodaj przelotkę” (`Ctrl+Shift+V`) postaw po dwie przelotki przy każdym padzie GND:
  - na zewnętrznej stronie padu, czyli od strony przeciwnej do pinu sygnałowego:
   dla lewego padu ok. x = 53,2, dla prawego ok. x = 58,4;
  - na wysokości ok. y = 25,2 i y = 26,5;
  - krawędź pierścienia przelotki maksymalnie blisko krawędzi padu, przy zachowaniu odstępu z DRC.
4. Zaznacz każdą nową przelotkę, `E`, i upewnij się, że ma sieć `GND`. Jeśli KiCad nie przypisał
  sieci automatycznie, wybierz `GND` ręcznie.
5. Nie stawiaj przelotek między padem sygnałowym (55,3–56,3; 26,82–27,88) a padami masy ani na
  ścieżce `/rf/ANT`. Strefa `RF_KO` pozwala na przelotki sieci GND, więc reguła ich nie zablokuje.
6. Zachowaj odstęp od krawędzi płytki: górna krawędź jest na y = 24,0, strefy mają 0,5 mm odsunięcia
  od obrysu. Nie przesuwaj przelotek wyżej niż ok. y = 25,0.
7. `B`, potem DRC.

**Sprawdzenie:** w każdym padzie GND J4 najbliższa przelotka GND ≤ 1 mm od krawędzi padu,
DRC bez nowych naruszeń.

> Review 3.1: Zgadzam się, waga wysoka zasadna. 7 mm do najbliższej przelotki GND przy 2,4 GHz
> to realny problem dopasowania, a naprawa to cztery przelotki. Pozycje x = 53,2 / 58,4
> i y ≥ 25,0 dają ok. 0,3 mm do krawędzi padu i ok. 0,9 mm do krawędzi płytki — mieści się w DRC.

> **Stan 2026-10-07 (plik PCB z 09:06):** [ZROBIONE]. Przy każdym padzie GND J4 stoi przelotka
> GND: (53,7; 25,8) i (57,8; 25,8), 0–0,1 mm od krawędzi padu. Dodatkowo (55,2; 28,8) i (56,4; 28,8)
> po obu stronach początku ścieżki. Kryterium ≤ 1 mm spełnione, DRC 0 naruszeń.
> Uwaga kosmetyczna: otwory obu przelotek przy padach nachodzą na krawędź padu — prawa ma środek
> dokładnie na krawędzi (57,80), lewa zachodzi otworem o 0,05 mm. Przy otwartych przelotkach cyna
> może spływać z padu GND złącza. Przesunąć o 0,2 mm na zewnątrz, na x = 53,5 i x = 58,0,
> albo zamówić przelotki wypełnione (punkt 7).

### 2. Przelotki GND przy kondensatorach równoległych C15 i C16 [ZROBIONE]

**Waga:** wysoka · **Gdzie:** PCB, F.Cu przy sieci dopasowania CLCCL

**Problem.** Pady GND C15 (56,65–57,11; 42,80–43,20) i C16 (56,65–57,11; 43,50–43,90) mają
najbliższą przelotkę GND 2,5–3,1 mm dalej. Przy 1,5 pF i 2,4 GHz każdy milimetr wylewki
do przelotki dokłada indukcyjność rzędu 0,5–1 nH w szereg z kondensatorem. Filtr CLCCL się odstraja,
a wartości ze strojenia przestają odpowiadać schematowi. C14 ma przelotkę (w padzie — zob. punkt 7).

**Kroki:**

1. Postaw jedną przelotkę 0,6/0,3 GND na lewo od padów GND C15 i C16, ok. (56,2; 43,35), czyli
  między nimi. Jedna przelotka obsłuży oba pady, bo są 0,7 mm od siebie.
2. Jeśli DRC pozwala, postaw drugą na (56,2; 42,6) albo (56,2; 44,1), żeby zmniejszyć indukcyjność.
3. Pierścień przelotki ma dotykać wylewki GND łączącej oba pady. Nie wchodź przelotką w pad
  (zob. punkt 7).
4. Sprawdź, czy przelotka nie wpada pod L1 (57,2–57,6; 44,25–45,35) ani w ścieżkę `/rf/RF_M`
  na x = 57,52. Odstęp krawędzi pierścienia od ścieżki RF ≥ 0,3 mm.
5. Przenieś przelotkę C14 z padu na zewnątrz: obecna jest na (57,73; 46,00), czyli w padzie 0201.
  Nowa pozycja np. (57,15; 46,3), po lewej stronie padu GND, z krótkim połączeniem przez wylewkę.
6. `B`, potem DRC.

**Sprawdzenie:** każdy pad GND C14, C15 i C16 ma przelotkę GND ≤ 0,6 mm od krawędzi padu,
żadna nie leży w padzie.

> Review 3.1: Zgadzam się. Przy 1,5 pF każdy nH w szereg jest widoczny, a dopasowanie strojone
> na płytce bez tych przelotek nie przeniesie się na kolejne egzemplarze. Przeniesienie przelotki
> C14 z padu pokrywa się z punktem 7 — zrobić razem.

> **Stan 2026-10-07 (plik PCB z 11:17):** [ZROBIONE]. C15 i C16 bez zmian: przelotki GND
> (56,3; 43,0) i (56,3; 43,7), 0,35 mm od krawędzi padów, poza padami. Przelotka C14 stoi
> na (57,24; 45,81), 0,32 mm od krawędzi padu GND i poza padem. Kryterium ≤ 0,6 mm spełnione
> dla wszystkich trzech. Szczelina pierścienia tej przelotki do ścieżki RF to 0,33 mm.

### 3. Rząd przelotek GND wzdłuż ścieżki RF [ZROBIONE]

**Waga:** średnia · **Gdzie:** PCB, F.Cu wzdłuż `/rf/ANT`, `/rf/RF_M`, `/RF_ANT`

**Problem.** Ścieżka RF biegnie od J4 (55,8; 27,35) w dół do (55,8; 34,9), skośnie do (57,7; 36,8),
dalej przez L3, C15/C16, L1 i C14 do pinu anteny U1 przy (59,55; 46,8) — razem ok. 18 mm.
Wylewka F.Cu po obu stronach ścieżki tworzy linię koplanarną z masą, ale nie jest przyszyta do In1.
Takie „pływające” paski masy mogą rezonować w paśmie 2,4 GHz i zmieniać impedancję linii.

**Kroki:**

1. Odcinek pionowy J4 → (55,8; 34,9): postaw przelotki GND po obu stronach ścieżki,
  środki na x ≈ 54,9 i x ≈ 56,7, co 1,5–2 mm, od y ≈ 28,5 do y ≈ 34,5.
   Wartość 0,9 mm od osi ścieżki = połowa szerokości (0,08) + odstęp wylewki (0,3) + promień przelotki
   (0,3) + zapas.
2. Odcinek skośny (55,8; 34,9) → (57,7; 36,8): przelotki co 1,5–2 mm po obu stronach, w tej samej
  odległości od osi (ok. 0,9 mm prostopadle do ścieżki).
3. Odcinek pionowy x = 57,7 od y = 36,8 do L3 (y ≈ 39,3): środki na x ≈ 56,8 i x ≈ 58,6.
4. Przy L3, C15/C16, L1 i C14 przelotki z punktu 2 wystarczą. Nie wciskaj dodatkowych przelotek
  między elementy 0201, jeśli brakuje miejsca.
5. Pomiń miejsca, gdzie przelotka koliduje z inną ścieżką albo przelotką sygnałową. Na prawo od toru
  przy y ≈ 32–36 są dwie przelotki sygnałowe z napisem „radio CLCCL” — omiń je.
6. Opcjonalnie: przelotki można stawiać ręcznie albo wtyczką z PCM, np. „Via Stitching” lub
  „RF-tools” (via fence). Po użyciu wtyczki sprawdź, czy każda przelotka ma sieć GND.
7. `B`, potem DRC.

**Sprawdzenie:** wzdłuż całej linii od J4 do L3 przelotki GND po obu stronach co ≤ 2 mm,
odstęp krawędzi pierścienia od ścieżki RF ≥ 0,3 mm.

> Review 3.1: Zasadne, ale uzasadnienie przesadzone: wylewka F.Cu jest połączona z In1
> w kilku miejscach, więc nie „pływa”, a 18 mm linii nie zrezonuje w paśmie. Raster 1,5–2 mm
> jest gęstszy niż potrzeba (λ/20 w FR4 ≈ 3,4 mm); 2,5–3 mm wystarczy. To higiena, nie warunek
> zasięgu — punkty 1 i 2 są ważniejsze.

> **Stan 2026-10-07 (plik PCB z 11:17):** [ZROBIONE]. Po lewej stronie odcinka pionowego doszła
> przelotka (54,9; 32,4); luki po tej stronie to 1,6 / 2,0 / 1,9 mm. Po prawej największa luka
> to 3,1 mm, między (56,7; 31,2) a (56,7; 34,3) — tuż nad limitem 3 mm z uwagi wyżej, punkt zamknięty.
> Najmniejsza szczelina pierścień–ścieżka RF to 0,33 mm, czyli ≥ 0,3 mm. Odcinek skośny
> i odcinek do L3 bez zmian, luki ≤ 1,8 mm.

### 4. Zszycie wylewek GND na całej płytce [OK, AKCEPTOWALNE]

**Waga:** średnia · **Gdzie:** PCB, F.Cu i B.Cu

**Problem.** Na całej płytce są 22 przelotki GND (147 przelotek łącznie). Do tego GND łączą warstwy
przelotki w padach termicznych U1 (16 szt.) i U3 (9 szt.) oraz piny THT. Część kondensatorów ma
daleko do najbliższej przelotki GND:


| Element | Rola                   | Najbliższa przelotka GND |
| ------- | ---------------------- | ------------------------ |
| C3      | C_BAT                  | 9,7 mm                   |
| C9      | odsprzęganie flasha U2 | 6,9 mm                   |
| C23     | przy U3                | 4,9 mm                   |
| C22     | C_SYS                  | 4,3 mm                   |
| Y1      | pady GND kwarcu        | 2,8–3,5 mm               |


DRC przechodzi, bo wylewki są połączone, ale prąd powrotny płynie długimi drogami po F.Cu i B.Cu,
a fragmenty wylewki między ścieżkami mogą działać jak anteny.

Uwaga: dla C3, C21 i C22 [005-pcb-to-production.md](005-pcb-to-production.md) Etap 3a wymaga
połączenia GND z GND U3 **po F.Cu, bez przelotek**. Przelotki można dodać obok, ale nie zastępują
krótkiej drogi po wylewce na F.Cu.

**Kroki:**

1. Ustaw przelotkę 0,6/0,3 i sieć GND.
2. Wzdłuż obrysu płytki postaw przelotki co 3–5 mm, ok. 1 mm od krawędzi (poza odsunięciem strefy
  0,5 mm).
3. Na większych polach wylewki F.Cu i B.Cu, szczególnie między przyciskami na B.Cu i w okolicy
  U5/U6, postaw siatkę przelotek co ok. 5 mm.
4. Przy C9 i przy padach GND Y1 dodaj po jednej przelotce obok padu GND (nie w padzie).
5. Przy C3 i C23 dodaj po przelotce obok padu GND, nie przerywając drogi po F.Cu do U3.
6. Opcjonalnie użyj wtyczki „Via Stitching” z PCM: zaznacz strefę GND, siatka 4–5 mm,
  sprawdź, czy wtyczka nie postawiła przelotek w strefie `RF_KO` poza miejscami z punktu 1.
7. `B`, potem DRC. Wyłącz wszystkie warstwy poza F.Cu i sprawdź wzrokowo, czy nie ma
  wysp wylewki bez przelotki; to samo dla B.Cu.

**Sprawdzenie:** każdy obszar wylewki GND ma co najmniej jedną przelotkę do In1, a przy każdym
kondensatorze odsprzęgającym przelotka GND jest ≤ 1,5 mm od padu GND.

> Review 3.1: Sensowne jako higiena EMC, nie warunek działania. W drzewie roboczym jest już
> 39 przelotek GND (164 łącznie), więc liczby w tym punkcie są nieaktualne — po skończeniu
> zszywania sprawdzić skryptem, nie z tej tabeli. Najważniejsze zdanie punktu to zachowanie drogi
> GND C3/C21/C22 → U3 po F.Cu bez przelotek (005 Etap 3a). Do uzupełnienia: sprawdzić, czy pady
> THT na GND (J2, J5, J6, J7, J8, SW15) mają połączenie termiczne ze strefami, nie „solid” —
> przy czterech warstwach miedzi lutowanie ręczne bez thermal relief jest bardzo trudne.

> **Stan 2026-10-07 (plik PCB z 22:57):** [OK, AKCEPTOWALNE]. Kondensatory odsprzęgające są domknięte,
> wszystkie ≤ 0,90 mm od przelotki i poza padem. Przelotek GND jest 170.
>
> **Przelotki wokół obrysu: [OK, AKCEPTOWALNE].** W pasie 2,5 mm od krawędzi największe luki to
> 8,8 mm na górze (x = 108,1–116,9), 10,4 mm na dole (x = 58,4–68,8), 6,2 mm na lewej
> krawędzi i 8,6 mm na prawej. Krok 2 chciał co 3–5 mm. Zostaje tak.
>
> **Przerwania wysp: [OK, AKCEPTOWALNE].** Na F.Cu C3, C21, C22 i pin 9 U3 są na jednej
> wyspie. Osobno zostają piny 17 i 18 oraz miedź przy padzie termicznym. In1 jest jedną
> wylewką i spina wszystkie te punkty. Zlepianie na F.Cu nie jest potrzebne.
>
> **Wnętrze: [OK, AKCEPTOWALNE].** Największe pola dalej niż 5 mm od przelotki: x ≈ 91–113,
> y ≈ 47–53 (do 7,5 mm, przy przyciskach) oraz x ≈ 101–115, y ≈ 31–39 (do 6,8 mm,
> pod wyświetlaczem). Zostaje tak.
>
> Odciążenie termiczne padów przewlekanych jest ustawione („Połączenia termiczne dla PTH”
> na strefach GND i +3V3). DRC po tej zmianie był czysty poza jedną szprychą przy J5.1,
> którą domknięto ścieżką na B.Cu.

### 5. C7 i C8: 12 pF → 15 pF [ZROBIONE]

**Waga:** średnia · **Gdzie:** schemat (arkusz główny), BOM

**Problem.** Kwarc Y1 to Epson X1E0000210179 (C255942), 40 MHz, pojemność obciążenia CL = 12 pF,
±10 ppm. Pojemność widziana przez kwarc to:

 C_L = \frac{C_7 \cdot C_8}{C_7 + C_8} + C_{stray} 

Przy 12 pF + 12 pF i pojemności pasożytniczej 3–4 pF (piny ESP32-C6 + ścieżki) wychodzi 9–10 pF,
czyli za mało. Kwarc pójdzie szybciej: szacunkowo +20…+35 ppm (przy typowej pojemności
dynamicznej 3 fF, której karta nie podaje). Wi-Fi 802.11g/n dopuszcza ±20 ppm, a do tego dochodzi
tolerancja kwarcu ±10 ppm.

Przy 18 pF + 18 pF wychodzi 9 pF + 3–4 pF = 12–13 pF, czyli w punkt.

**Kroki:**

1. Otwórz schemat główny, zaznacz C7, `E`.
2. Zmień `Value` na `18pF`, pole `LCSC Part #` na `C1549`
  (FH 0402CG180J500NT, 18 pF 50 V C0G ±5 %, część Basic JLCPCB).
3. To samo dla C8.
4. W [002-sbom.md](002-sbom.md) zmień wiersz „12 pF 0402 C0G 50 V (C7, C8)” i wiersz `C_xtal`
  na 18 pF / C1549. Dopisz uzasadnienie: CL kwarcu 12 pF = 18 pF szeregowo + ok. 3 pF pasożytniczych.
5. W edytorze PCB `F8` („Aktualizuj PCB ze schematu”), zaznacz aktualizację wartości. Footprint
  0402 się nie zmienia.
6. Po uruchomieniu zmierz odchyłkę (punkt 27). Jeśli wyjdzie > +5 ppm, zwiększ do 20–22 pF;
  jeśli < −5 ppm, zmniejsz do 15 pF: `C1548` (FH 0402CG150J500NT, 15 pF 50 V C0G ±5 %,
  0402, Basic, ta sama seria co C1549).

**Sprawdzenie:** w BOM C7 i C8 = 18 pF / C1549.

> Review 3.1: Wzór i kierunek poprawne, ale pewność konkluzji mniejsza, niż sugeruje tekst —
> wszystko zależy od C_stray (3–4 pF to szacunek; przy 5–6 pF 18 pF przestrzeli w drugą stronę).
> Plan z 004/components.md brzmiał „12 pF startowo, strojenie po pomiarze”; tu zmieniamy tylko
> strzał startowy. Zmiana jest darmowa (ten sam footprint), więc OK, ale to lepszy punkt wyjścia,
> nie naprawa błędu. Decyduje pomiar z punktu 27. Wariant pośredni: 15 pF, `C1548`.

> **Stan 2026-10-08:** [ZROBIONE], wariant 15 pF. Na schemacie i na płytce C7 i C8 mają wartość
> `15pF`, `LCSC Part #` `C1548`, footprint 0402. Po pomiarze z punktu 27 można zejść albo
> wejść wyżej bez zmiany footprintu. [002-sbom.md](002-sbom.md) nadal ma 12 pF / C1547.

### 6. Druga pojemność 22 µF na SYS [ZROBIONE]

**Waga:** średnia · **Gdzie:** schemat (sekcja ładowarki), PCB przy U3

**Problem.** Na SYS jest tylko C22, 22 µF 0805 X5R 10 V. Przy 3,6–4,2 V taki kondensator traci przez
efekt DC bias mniej więcej połowę pojemności, zostaje ok. 10–12 µF. [002-sbom.md](002-sbom.md)
(wiersz C_SYS) mówi, że pętla kompensacji SGM41511 jest zoptymalizowana pod > 22 µF **efektywnej**
pojemności. Za mała pojemność grozi oscylacjami i większymi spadkami SYS przy skokach prądu (Wi-Fi TX),
najbardziej przy zasilaniu z USB bez baterii, gdy SYS nie ma wsparcia ogniwa.

**Wariant A (zalecany) — drugi kondensator:**

1. Na schemacie skopiuj C22 (`Ctrl+D`), nowy element dostanie numer C25. Podłącz go równolegle
  do C22: pin 1 do `/SYS`, pin 2 do GND. Wartość `22uF`, `LCSC Part #` = `C29277`, footprint
   `Capacitor_SMD:C_0805_2012Metric` — tak jak C22.
2. ERC.
3. `F8` w edytorze PCB, C25 pojawi się przy kursorze.
4. Postaw C25 na F.Cu tuż obok C22, równolegle do niego, np. w (50,6; 45,2) z obrotem 180°
  (pad `/SYS` po lewej, GND po prawej, tak jak C22). Kandydat sprawdzony pod kątem obudów:
   U4 zaczyna się na y = 46,72, C5 na x = 53,77, więc obudowy się nie stykają. Ścieżek w tym miejscu
   nie sprawdzałem — jeśli coś przeszkadza, szukaj miejsca jak najbliżej pinów SYS U3
   (15, 16 na (48,29; 42,75–43,25)).
5. Pad `/SYS` połącz ścieżką 0,5–0,8 mm z padem 2 C22 albo bezpośrednio z pinami 15/16 U3.
6. Pad GND ma się łączyć z wylewką GND na F.Cu, która prowadzi do pinów GND 17/18 U3,
  **bez przelotek po drodze** (wymóg z [005](005-pcb-to-production.md) Etap 3a). Przelotkę do In1 możesz
   dodać obok, ale nie zamiast tej drogi.
7. `B`, DRC.
8. Dopisz C25 do [002-sbom.md](002-sbom.md) w wierszu „22 µF 0805 X5R 10 V” i w wierszu C_SYS.

**Wariant B (tylko BOM, gdy nie ma miejsca):**

1. Zmień C22 na 47 µF 0805 X5R 6,3 V — Samsung CL21A476MQYNNNE, `C16780` (Basic).
2. Sprawdź krzywą DC bias w narzędziu Samsunga: przy 4,2 V powinno zostać wyraźnie więcej niż
  10–12 µF, ale mniej niż w wariancie A z dwoma 22 µF. Margines napięcia 6,3 V przy SYS ≤ 4,5 V
   jest akceptowalny.

**Sprawdzenie:** suma pojemności na SYS ≥ 44 µF nominalnie (wariant A), GND nowego kondensatora
połączone po F.Cu z GND U3.

> **Stan 2026-10-08:** [ZROBIONE], wariant A. C25 to 22 µF, `C29277`, 0805, na F.Cu w
> (51,2; 45,2), obrót 180°. Pad 2 jest na `/SYS` i idzie ścieżką 0,6 mm do pada 2 C22 oraz
> do pinów 15/16 U3. Pad 1 jest na GND i leży na tej samej wyspie F.Cu co pad masy C22.
> Do pinów 17/18 U3 ta wyspa dochodzi przez In1, tak jak zaakceptowane przy punkcie 4.
> Nominalnie na SYS jest 44 µF. [002-sbom.md](002-sbom.md) nie ma jeszcze C25.

> Review 3.1: Wariant A tak. Wariant B skreśliłbym: 47 µF 0805 na 6,3 V przy 4,2 V traci przez
> DC bias procentowo więcej niż 22 µF/10 V, więc zysk względem stanu obecnego może być pomijalny.
> Jeśli nie ma miejsca na C25, lepiej szukać miejsca niż zmieniać wartość.

### 7. 37 otwartych przelotek w padach SMD [ZROBIONE]

**Waga:** wysoka · **Gdzie:** PCB albo formularz zamówienia JLCPCB

**Problem.** W 37 padach SMD środek otworu przelotki leży w samym padzie, a w kolejnych 3 pierścień
przelotki nachodzi na koniec pinu:

- **najbardziej ryzykowne:** C14.2 (0201), U4.2 (XDFN, pad 0,26 × 0,23 mm — przelotka jest większa
niż pad), U1.2, U1.3 i U1.11 (pierścień dotyka końca pinu QFN 0,4 mm);
- **0402:** C1.1, C6.1, C6.2, C7.2, C9.1, C11.1, C12.1, C12.2, R17.1, R18.1, R19.2, R21.2, R22.2, R26.1,
R29.2, R38.1, R41.2, R42.2, RT2.2;
- **większe:** C2.2, C5.1, C21.1, D1.2, FB1.2, U5.9, U6.9, U6.15, U6.22, U6.24, SW2.2, SW3.2, SW7.2,
SW10.1, SW11.1, SW13.1.

Otwarty otwór 0,3 mm w padzie wciąga pastę lutowniczą na drugą stronę płytki. Przy 0201, 0402 i XDFN
kończy się to zimnymi lutami, „nagrobkami” (element staje na jednym padzie) i kulkami cyny
po drugiej stronie, która też jest montowana. JLCPCB przy zamówieniu z montażem zgłosi to jako
ryzyko albo poprosi o zgodę.

**Wariant A (zalecany) — przelotki wypełnione i zamknięte:**

1. W formularzu JLCPCB, w sekcji PCB, ustaw „Via Covering” na **„Epoxy Filled & Capped”**
  (wypełnienie żywicą i pokrycie miedzią, tzw. POFV).
2. Sprawdź koszt w konfiguratorze — dla 4 warstw bywa dopłatą, dla 6+ warstw zwykle jest w cenie.
3. Dopisz to w [005-pcb-to-production.md](005-pcb-to-production.md) Etap 7 jako parametr zamówienia.
4. Ten wariant rozwiązuje też przelotki w padach termicznych U1 (16 × 0,2 mm) i U3 (9 × 0,3 mm),
  przez które spływa pasta spod padu termicznego.

**Wariant B — przelotki obok padów (bez dopłaty, więcej pracy):**

1. Dla każdego elementu z listy: przesuń przelotkę tak, żeby pierścień nie dotykał padu
  („dog-bone”), i połącz ją z padem krótką ścieżką 0,2–0,3 mm (zasilanie) albo pozwól wylewce
   GND ją objąć.
2. Zacznij od C14, U4.2 i U1.2/U1.3/U1.11 — tu ryzyko jest największe.
3. Dla U4 pad 2 (GND): przelotkę ustaw poza obudową, na zewnątrz od padu, z krótką ścieżką.
4. Pady termiczne U1 i U3 zostaw — przy nich wariant A jest lepszy, a bez niego JLCPCB zwykle
  przyjmuje otwarte przelotki 0,2–0,3 mm w padzie termicznym.
5. `B`, DRC.

**Sprawdzenie:** skrypt albo wzrokowo w edytorze — żadna przelotka nie ma środka w padzie SMD
(wariant B), albo w zamówieniu zaznaczone „Epoxy Filled & Capped” (wariant A).

> Review 3.1: Potwierdzone w pliku roboczym: 34 pady SMD ze środkiem przelotki w padzie, lista
> pokrywa się z powyższą. Waga wysoka zasadna. U4.2 trzeba naprawić niezależnie od wariantu —
> przelotka większa od padu to brak padu. C14.2 i U1.2/3/11 też ręcznie (wariant B), nawet jeśli
> reszta pójdzie wariantem A. Wybór A/B to decyzja kosztowa: dopłata za POFV przy 4 warstwach
> vs godzina–dwie przesuwania przelotek. Brakuje tu apertury pasty na padach termicznych U1 i U3
> (windowpane, 50–70 % pokrycia) — przy pełnej aperturze QFN „pływa” i piny boczne nie zwilżają.

> **Stan 2026-10-08 (plik PCB z 00:03):** [ZROBIONE], wariant B. Żadna przelotka nie ma środka
> w padzie SMD. D1.2 jest 0,60 mm od pada. Muśnięcia przy J4.2 i U1.2 zniknęły: najbliższe
> przelotki stoją na (58,2; 26,5) i (58,42; 47,42). Zostają dwa zachodzenia pierścienia
> poniżej 0,05 mm, bez otworu w padzie: Y1.2 o 0,045 mm i C5.1 o 0,025 mm.

### 8. Footprint enkodera EC11 niezgodny z rysunkiem Alps [OK]

**Waga:** wysoka · **Gdzie:** `footprints.pretty/RotaryEncoder_Alps_EC11E-Switch_Vertical_H20mm`, SW15 na B.Cu

**Problem.** Własny footprint `longfred:RotaryEncoder_Alps_EC11E-Switch_Vertical_H20mm` różni się od
stockowego `Rotary_Encoder:RotaryEncoder_Alps_EC11E-Switch_Vertical_H20mm` i od rysunku Alps EC11E:


| Cecha                 | Stockowy / Alps                                                | longfred (na płytce)                                           |
| --------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| Rząd A, C, B          | rozstaw 2,5 mm                                                 | A (139,05; 39,0), C (…; 41,5), B (…; 44,0)                     |
| Rząd S1, S2           | 14,5 mm od rzędu A/C/B, rozstaw 5 mm                           | x = 124,0, czyli **15,05 mm** od rzędu A/C/B                   |
| Blaszki mocujące (MP) | 2 sloty 2,8 × 1,5 mm, 7,5 mm od rzędu A/C/B, 3,1 mm poza A i B | **brak**                                                       |
| Dodatkowe otwory      | —                                                              | 2 × NPTH 2,75 mm na (137,2; 50,05) i (120,2; 50,05)            |
| Wycięcie w obrysie    | —                                                              | ok. 12,3 × 12,2 mm, przesunięte o 0,5 mm, nie obejmuje blaszek |


Przy 0,55 mm różnicy rozstawu nóżki S1/S2 trzeba będzie odginać, a bez slotów na blaszki enkoder
trzyma się tylko na pięciu nóżkach — przy kręceniu gałką i wciskaniu przycisku pady się wyrwą.

**Kroki:**

1. Ustal, czy otwory 2,75 mm i wycięcie są celowe (np. pod obudowę albo moduł). Jeśli tak, opisz to
  w [components.md](components.md) przy SW15.
2. Przymiarka:
  1. Plik → Drukuj, warstwy B.Cu, B.Silkscreen, B.Fab i Edge.Cuts, skala 1:1, bez dopasowania
    do strony. Jeśli płytka ma być oglądana od strony montażu SW15, zaznacz lustro.
  2. Zmierz wydruk suwmiarką (np. długość płytki 119 mm), żeby wykluczyć skalowanie drukarki.
  3. Przyłóż prawdziwy EC11E15244B2 i sprawdź: nóżki A/C/B, nóżki S1/S2, blaszki, korpus względem
    wycięcia i wysokość wałka nad obudową pilota.
3. Poprawka footprintu (jeśli przymiarka potwierdzi problem):
  1. Otwórz Edytor footprintów, bibliotekę `longfred`, footprint
    `RotaryEncoder_Alps_EC11E-Switch_Vertical_H20mm`.
  2. Przesuń pady S1 i S2 tak, żeby były 14,5 mm od rzędu A/C/B (w układzie footprintu: x = 14,5).
  3. Skopiuj ze stockowego footprintu dwa pady `MP` (prostokątny pad 3,2 × 2 mm, otwór owalny
    2,8 × 1,5 mm) i wklej je w tych samych współrzędnych: (7,5; −3,1) i (7,5; 8,1).
  4. Jeśli otwory 2,75 mm nie są celowe — usuń je.
  5. Dopasuj wycięcie Edge.Cuts tak, żeby nie przecinało slotów MP. Jeśli korpus enkodera ma
    przechodzić przez płytkę, wycięcie musi mieć wymiar korpusu + 0,2–0,3 mm luzu, a blaszki
     muszą trafić w sloty na krawędzi albo poza wycięciem.
  6. Zapisz footprint.
4. W edytorze PCB zaznacz SW15, prawy przycisk → „Aktualizuj footprint z biblioteki”.
  Sprawdź, czy pozycja i obrót zostały, a ścieżki do A, B, C, S1 i S2 nadal dochodzą
   (S1/S2 przesuną się o 0,55 mm — popraw końcówki ścieżek).
5. Alternatywa: zamień footprint na stockowy (prawy przycisk → „Zmień footprint”) i osobno dodaj
  wycięcie w obrysie płytki na warstwie Edge.Cuts.
6. Powtórz wydruk 1:1 i przymiarkę.
7. `B`, DRC.

**Sprawdzenie:** enkoder wchodzi w otwory bez odginania nóżek, blaszki trafiają w sloty
i dają się zagiąć albo przylutować.

> Review 3.1: Potwierdzone w PCB: S1/S2 na x = 124,0 wobec A/C/B na x = 139,05 (15,05 mm), brak
> padów MP, NPTH 2,75 mm na y = 50,05. To najpoważniejszy punkt całej listy — błąd mechaniczny
> w THT kończy się odginaniem nóżek albo nową rewizją. Krok 1 (czy otwory i wycięcie są celowe,
> np. pod moduł z J7) jest rozstrzygający i trzeba go zamknąć przed resztą; jeśli są celowe,
> powrót do footprintu stockowego nie jest rozwiązaniem. Przymiarkę 1:1 zrobić jako pierwszą
> czynność, przed przelotkami.

> **Stan 2026-10-08:** [OK]. Przymiarka fizyczna: EC11E15244B2 wchodzi w otwory z prawie 1 mm
> zapasu, nóżek nie trzeba odginać. Odstępstwo od rysunku Alps jest celowe. Dwa otwory NPTH
> 2,75 mm to opcjonalny montaż płytki KY-040, którą da się kupić lokalnie. Goldpin J7 jest
> dopasowany jako alternatywne piny do tej samej płytki. Blaszki mocujące Alps nie są używane.

### 9. Miejsce na nakrętkę MTS-102 przy H3 [DO ZROBIENIA]

**Waga:** średnia · **Gdzie:** mechanika, otwór H3 Ø 6,5 mm na (112,7; 42,6)

**Problem.** Od środka H3 do narożnika korpusu joysticka J6 (102–112 × 27,5–37,5, na B.Cu) jest
ok. 5,15 mm. MTS-102 mocuje się nakrętką i podkładką od strony czołowej, czyli od strony B.Cu,
tej samej co joystick. Jeśli połowa przekątnej nakrętki albo promień podkładki (z ząbkiem
przeciwobrotowym) przekracza ok. 5 mm, nakrętka oprze się o korpus joysticka.

**Kroki:**

1. Zmierz suwmiarką nakrętkę dostarczoną z MTS-102: przekątną (od narożnika do narożnika)
  i średnicę podkładki.
2. Policz potrzebny promień: max(przekątna / 2, średnica podkładki / 2) + 0,3 mm na klucz.
3. Jeśli wynik ≤ 5,1 mm — zostaw.
4. Jeśli więcej:
  - przesuń H3 w prawo albo w dół (w stronę rosnącego x lub y), sprawdzając J7 (x = 119,2)
   i J8 (106,4; 42,4) oraz ścieżki;
  - albo obróć/przesuń J6;
  - albo użyj cieńszej nakrętki lub pomiń podkładkę z ząbkiem, jeśli obudowa trzyma przełącznik.
5. Jeśli H3 się przesuwa, zaktualizuj otwór w modelu obudowy (`longfred-3d`).
6. Wydruk 1:1 z punktu 8 nadaje się też do tej przymiarki.

**Sprawdzenie:** nakrętka z podkładką obraca się kluczem bez kontaktu z korpusem joysticka.

> Review 3.1: Rozsądne — rozstrzyga suwmiarka, nie plik. Nakrętka MTS-102 ma zwykle ok. 8–9 mm
> między płaszczyznami, czyli ok. 5 mm od środka do narożnika — na granicy; podkładka ząbkowana
> (10–12 mm średnicy) raczej się nie zmieści. Spodziewałbym się, że skończy się na pominięciu
> podkładki albo przesunięciu H3.

> **Stan 2026-10-08 (plik PCB z 20:04):** częściowo. H3 jest na (112,7; 44,0), było (112,7; 42,6).
> Od środka otworu do narożnika korpusu joysticka (112,05; 37,80) jest 6,2 mm. Nakrętka o
> promieniu narożnika ok. 5 mm ma ok. 1,2 mm luzu. Podkładka ząbkowana o średnicy 12 mm
> (promień 6 mm) ma 0,2 mm do narożnika, czyli nadal praktycznie na styk. Otwór jest 2,2 mm
> od J8 i 2,4 mm od J7. Zostaje przymiarka prawdziwej nakrętki; podkładkę ząbkowaną lepiej pominąć.

### 10. Zamienione napisy „BAT” i „PWR ON/OFF” [ZROBIONE]

**Waga:** niska · **Gdzie:** PCB, F.Silkscreen

**Problem.** Napis „PWR ON/OFF” (29,7–33,0 × 49,9–56,1) stoi przy J2, czyli złączu ogniwa
(PicoBlade 3-pin, sieci `/BAT_CELL`, GND, `/BAT_NTC`). Napis „BAT” (54,05–55,75 × 52,5–55,4) stoi przy
J3, czyli złączu kołyski (JST GH 2-pin, `/SYS` → `/VIN_LDO`). Wtyczek nie da się pomylić, bo to różne
rodziny złączy, ale opis myli przy montażu i serwisie.

**Kroki:**

1. W edytorze PCB kliknij dwukrotnie napis „PWR ON/OFF” przy J2 i zmień treść na `BAT`.
2. Kliknij dwukrotnie napis „BAT” przy J3 i zmień treść na `ON/OFF` (jedna linia — przy J3 jest
  ok. 1,7 mm szerokości na tekst obrócony o 90°). Jeśli się zmieści, może być `PWR ON/OFF`
   w dwóch liniach.
3. Zostaw wysokość tekstu ≥ 1,0 mm i grubość linii ≥ 0,15 mm (minimum JLCPCB dla czytelnego sitodruku).
4. DRC — sprawdź ostrzeżenia „Sitodruk nachodzi na pady” i „Sitodruk przycięty przez maskę”.

**Sprawdzenie:** w podglądzie 3D napis „BAT” przy złączu 3-pin, „ON/OFF” przy złączu 2-pin.

> Review 3.1: Zgadzam się, waga niska. Naprawa trwa minutę, a przy serwisie napis myli.

> **Stan 2026-10-08:** [ZROBIONE]. „BAT” stoi przy J2 (31,3; 54,4), „PWR SW.” przy J3 (55,8; 58,0).

### 11. Oznaczenia pinów złącza ogniwa J2 [ZROBIONE]

**Waga:** niska · **Gdzie:** PCB, F.Silkscreen przy J2 (22,8–29,6 × 47,5–58,3)

**Problem.** Pin 1 J2 jest oznaczony tylko małym trójkątem na warstwie F.Fab, która nie trafia na
płytkę. Płytka nie ma ochrony przed odwrotną polaryzacją ogniwa, a gotowe pakiety bywają
zarobione z różną kolejnością przewodów (zob. punkt 22).

**Kroki:**

1. Najedź kursorem na każdy pad J2 i odczytaj numer: 1 = `/BAT_CELL` (+), 2 = GND (−),
  3 = `/BAT_NTC` (T).
2. Narzędziem „Dodaj tekst” na F.Silkscreen postaw obok padów 1, 2 i 3 napisy `+`, `−` i `T`,
  wysokość 1,0 mm, grubość 0,15 mm.
3. Jeśli przy padach nie ma miejsca, postaw jeden napis obok złącza, np. `+ − T` w kolejności
  pinów, z kropką lub trójkątem przy pinie 1.
4. DRC — sprawdź, czy napisy nie nachodzą na pady.

**Sprawdzenie:** na podglądzie 3D widać, gdzie jest +, a gdzie − ogniwa.

> Review 3.1: Zgadzam się. W połączeniu z brakiem ochrony przed odwrotną polaryzacją (punkt 22)
> to najtańsze zabezpieczenie, jakie mamy. Niska waga, ale obowiązkowe.

> **Stan 2026-10-08:** [ZROBIONE]. Przy J2 jest napis `+ - T` i `BAT` (32,8; 55,4).

### 12. Atrybut DNP dla C16 [ZROBIONE]

**Waga:** średnia · **Gdzie:** schemat, arkusz `rf`

**Problem.** C16 ma wartość „DNP”, ale atrybut „Nie montować” jest wyłączony. Eksport BOM/CPL
potraktuje go jako zwykły element bez numeru LCSC — JLCPCB zgłosi brak części albo, przy ręcznym
uzupełnianiu BOM, ktoś wstawi kondensator do sieci dopasowania.

**Kroki:**

1. Otwórz arkusz `rf`, zaznacz C16, `E`. W oknie „Właściwości symbolu”, w ramce „Atrybuty”:
  - zaznacz „Nie obsadzony” (to jest DNP),
  - zaznacz „Wyklucz z listy materiałowej”,
  - zaznacz „Wyklucz z plików położeń”.
  „Wyklucz z płytki” zostaw puste — inaczej znikną pady do strojenia.
2. Wartość możesz zostawić `DNP` albo wpisać przewidywaną wartość strojeniową (np. `1.5pF`) —
  wtedy dopisz w polu `Opis`, że to pozycja strojeniowa.
3. `F8` w edytorze PCB. We właściwościach footprintu C16 sprawdź, czy „Nie obsadzony”,
  „Wyklucz z listy materiałowej” i „Wyklucz z plików położeń” są zaznaczone.
4. Wyeksportuj BOM i plik pozycji (CPL) próbnie i sprawdź, że C16 w nich nie ma.

**Sprawdzenie:** C16 nie występuje w BOM ani CPL; na płytce zostaje pad do strojenia.

> Review 3.1: Potwierdzone — footprint C16 nie ma atrybutu DNP. Zasadne, inaczej BOM i CPL
> będą wymagały ręcznej korekty przy każdym eksporcie.

> **Stan 2026-10-09:** [ZROBIONE]. Na schemacie i na płytce C16 jest „Nie obsadzony”, poza BOM i poza plikami położeń, pady zostały (`on_board`). C15 (1,5 pF) jest z powrotem obsadzony i w BOM.

### 13. Nazwa biblioteki w footprintach J7 i J8 [ZROBIONE]

**Waga:** niska · **Gdzie:** schemat, arkusz główny (J8 przy (87,63; 172,72), J7 przy (105,41; 220,98))

**Problem.** J7 ma footprint `PinHeader_1x05_P2.54mm_Vertical`, a J8
`PinHeader_1x03_P2.54mm_Vertical` — bez nazwy biblioteki przed dwukropkiem. ERC zgłasza
„Obecna konfiguracja nie zawiera biblioteki footprintów ''”, a DRC — niezgodność footprintu
schemat–płytka. Przy następnym `F8` KiCad może nie znaleźć footprintu.

**Kroki:**

1. Zaznacz J7, `E`, pole `Footprint`: wpisz
  `Connector_PinHeader_2.54mm:PinHeader_1x05_P2.54mm_Vertical`.
2. Zaznacz J8, `E`, pole `Footprint`: wpisz
  `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical`.
3. ERC — oba ostrzeżenia `footprint_link_issues` mają zniknąć.
4. `F8` w edytorze PCB, zaznacz „Aktualizuj footprinty”. Footprinty się nie zmienią fizycznie,
  tylko ich identyfikator biblioteki.
5. DRC z parytetem — ostrzeżenia dla J7 i J8 mają zniknąć.

**Sprawdzenie:** ERC i parytet DRC bez wpisów o J7 i J8.

> Review 3.1: Zgadzam się. Drobne, ale dopóki nie zniknie, każde `F8` jest ryzykiem.

> **Stan 2026-10-09:** [ZROBIONE]. Na schemacie i na płytce J7 i J8 mają
> `Connector_PinHeader_2.54mm:PinHeader_1x05_P2.54mm_Vertical` i
> `…PinHeader_1x03_P2.54mm_Vertical`. ERC nie zgłasza już `footprint_link_issues`. Zostało jedno
> ostrzeżenie: niezgodność symbolu U3 (punkt 14).

### 14. Aktualizacja symbolu U3 (SGM41511)

**Waga:** niska · **Gdzie:** schemat, arkusz główny, U3 przy (130,81; 53,34)

**Problem.** ERC: „Symbol 'SGM41511' nie odpowiada jego kopii w bibliotece 'longfred'”.
Kopia w schemacie jest sprawdzona pin po pinie z kartą katalogową. Nie wiadomo, czy różnica
dotyczy tylko grafiki i pól, czy pinów. Ślepa aktualizacja z biblioteki może przesunąć piny i
odłączyć przewody.

**Kroki:**

1. Zaznacz U3. Menu **Inspekcja → Porównuje symbol z biblioteką**. Przejrzyj zakładki
  podsumowania i porównania graficznego. Tego polecenia nie ma w menu po prawym
  przycisku. Można je też odpalić z okna ERC: prawy przycisk na ostrzeżeniu o U3 →
  „Uruchom: Porównuje symbol z biblioteką”.
2. Jeśli różnią się tylko pola, grafika albo opisy:
  1. Prawy przycisk na U3 → „Uaktualnij symbol z biblioteki…”.
  2. W oknie zostaw zaznaczone zachowanie wartości pól (`Value`, `Footprint`, `LCSC Part #`).
3. Jeśli różnią się numery, nazwy albo położenie pinów — **wersja w schemacie jest właściwa**:
  1. Zaznacz U3 i otwórz go w edytorze symboli (`Ctrl+E`). Otworzy się kopia ze schematu,
    nie wersja z biblioteki.
  2. Plik → „Zapisz jako…” do biblioteki `longfred` pod nazwą `SGM41511`, nadpisując starą wersję.
4. ERC — ostrzeżenie `lib_symbol_mismatch` ma zniknąć.
5. Wyeksportuj netlistę i porównaj połączenia U3 z [schematics.md](schematics.md) — muszą być bez zmian.

**Sprawdzenie:** ERC bez ostrzeżenia dla U3, połączenia U3 w netliście identyczne jak przed zmianą.

> Review 3.1: Zgadzam się, zwłaszcza z kolejnością: najpierw porównać, nie aktualizować w ciemno.
> Wersja w schemacie jest zweryfikowana z kartą, więc w razie różnic pinów to ona idzie
> do biblioteki.

### 15. Wiszący przewód na schemacie głównym [ZROBIONE]

**Waga:** niska · **Gdzie:** schemat, arkusz główny, (95,25; 163,83)

**Problem.** ERC: „Końcówka niedokończonego połączenia”, przewód pionowy 8,89 mm. Leży w pobliżu
J8 (przełącznik kierunku), którego pin 3 jest niepodłączony. To prawdopodobnie pozostałość
po przeróbce. Nie zmienia netlisty, ale zaśmieca ERC i może ukryć prawdziwy problem w przyszłości.

**Kroki:**

1. Kontrola → ERC, kliknij ostrzeżenie — KiCad pokaże przewód.
2. Sprawdź, dokąd prowadzi drugi koniec:
  - jeśli to kikut przy pinie 3 J8 — usuń przewód i postaw na pinie 3 znacznik „Brak połączenia”
   (`Q`);
  - jeśli miał łączyć dwie sieci — dociągnij go do właściwego pinu lub etykiety (rzadkie, bo
  netlista zgadza się ze specyfikacją).
3. ERC — ostrzeżenie `unconnected_wire_endpoint` ma zniknąć.

**Sprawdzenie:** ERC 0 ostrzeżeń po punktach 13–15.

> Review 3.1: Zgadzam się. Kosmetyka, ale ERC ma być zero, żeby następne ostrzeżenie było widoczne.

> **Stan 2026-10-08:** [ZROBIONE]. ERC nie zgłasza już `unconnected_wire_endpoint`. Zostały 3 ostrzeżenia: J7, J8 (punkt 13) i symbol U3 (punkt 14).

### 16. TP1–TP6 wyłączone z BOM i pliku pozycji [ZROBIONE]

**Waga:** niska · **Gdzie:** schemat i PCB

**Problem.** Punkty testowe TP1–TP6 (`TestPoint_Pad_D1.5mm`) to same pady miedzi, ale są w BOM
i w pliku pozycji. Nie mają numeru LCSC, więc JLCPCB zgłosi brakujące części w BOM.

**Kroki:**

1. Na schemacie zaznacz TP1–TP6 po kolei, `E`. W ramce „Atrybuty” zaznacz:
  - „Wyklucz z listy materiałowej” (to jest wykluczenie z BOM),
  - „Wyklucz z plików położeń”.
  „Nie obsadzony” i „Wyklucz z płytki” zostaw puste. Punkt testowy ma zostać na płytce jako
  pad miedzi; nie jest częścią do kupienia, ale też nie jest pozycją DNP.
2. `F8` w edytorze PCB.
3. W edytorze PCB zaznacz TP1–TP6, `E`, i sprawdź, czy te dwa pola są zaznaczone. Przy
  zaznaczeniu wielu footprintów naraz można to zrobić w jednym oknie.
4. Typ footprintu zostaw jako SMD — pady muszą mieć odkrytą maskę.
5. Próbny eksport BOM i CPL: TP1–TP6 nie występują.

**Sprawdzenie:** BOM i CPL bez TP1–TP6; pady widoczne w Gerberach F.Cu/F.Mask (TP4 na B.Cu/B.Mask).

> Review 3.1: Zgadzam się. Narzędzie BOM JLCPCB zgłosi brak numerów i trzeba będzie to klikać
> ręcznie przy każdym zamówieniu.

---

## Przy zamówieniu

### 17. Kontrola impedancji

**Waga:** średnia · **Gdzie:** formularz JLCPCB

**Problem.** Szerokość ścieżki RF 0,16 mm z odstępem 0,3 mm daje ok. 50 Ω tylko przy stosie
JLC04161H-3313 (prepreg 0,0994 mm, εr 4,1 między F.Cu i In1). Bez kontroli impedancji fabryka może
użyć innego prepregu. [review-2.md](review-2.md) #5 zostawił to otwarte.

**Kroki:**

1. W formularzu: Layers = 4, grubość 1,6 mm, „Impedance Control” = **Yes**,
  „Layer Stackup” = **JLC04161H-3313**.
2. Kalkulatorem impedancji JLCPCB sprawdź: linia koplanarna z masą (coplanar waveguide with ground),
  warstwa L1 (F.Cu), odniesienie L2 (In1), szerokość 0,16 mm, odstęp 0,3 mm, cel 50 Ω.
   Jeśli kalkulator poda inną szerokość, a różnica przekracza ±0,02 mm, popraw ścieżki `/rf/*`
   i `/RF_ANT` (klasa sieci `RF`) przed eksportem.
3. Wykończenie: ENIG (zgodnie z [005](005-pcb-to-production.md) Etap 2b).
4. Zapisz parametry zamówienia w [005](005-pcb-to-production.md) Etap 7.

**Sprawdzenie:** w podsumowaniu zamówienia widnieje JLC04161H-3313 i „Impedance Control: Yes”.

> Review 3.1: Zgadzam się. Rachunek dla 0,16 mm / 0,3 mm na prepregu 0,0994 mm jest wiarygodny
> (mikropasek na 0,1 mm przy εr 4,1 wychodzi ok. 0,17 mm, koplanarna masa lekko to obniża).
> Bez zaznaczonej kontroli impedancji JLCPCB nie gwarantuje stackupu, więc to nie jest opcja.

### 18. Ramki technologiczne a J1 wystające 0,4 mm

**Waga:** niska · **Gdzie:** formularz JLCPCB

**Problem.** J1 (USB-C) wystaje 0,4 mm poza lewą krawędź płytki — to zamierzone, czoło gniazda
ma być równo z obudową ([review-2.md](review-2.md)). Płytka ma 35,2 mm wysokości, więc do montażu
SMT JLCPCB doda ramki technologiczne. Ramka na lewej krawędzi zderzyłaby się z J1.

**Kroki:**

1. W formularzu PCB Assembly: „Edge Rails/Fiducials” = **Added by JLCPCB**, ramki tylko na
  **dwóch długich krawędziach** (górnej i dolnej).
2. W uwagach do zamówienia dopisz: „J1 overhangs left board edge by 0.4 mm intentionally; please add
  rails only on top and bottom edges”.
3. Jeśli płytki mają być w panelu, przerwy między płytkami wzdłuż lewej krawędzi ≥ 2 mm albo
  frezowanie zamiast V-cut na tej krawędzi.
4. Przy weryfikacji DFM od JLCPCB sprawdź podgląd ramek i pozycję J1.

**Sprawdzenie:** podgląd panelu z JLCPCB pokazuje ramki tylko na długich krawędziach.

> Review 3.1: Zgadzam się, standardowa praktyka. Uwaga po angielsku z kroku 2 jest kluczowa —
> bez niej DFM JLCPCB zgłosi J1 jako element poza obrysem i zatrzyma zamówienie.

---

## Opcjonalne — teraz albo w następnej rewizji

### 19. Filtr LC na VDDA3P3 [Na rev2]

**Waga:** opcjonalna · **Gdzie:** schemat (sekcja MCU), PCB przy U1 pin 2/3

**Problem.** VDDA3P3 (U1 piny 2 i 3) jest podłączone wprost do +3V3 przelotką na (59,55; 47,38),
z 10 µF (C5) na szynie. Espressif w „ESP32-C6 Hardware Design Guidelines” zaleca na VDDA3P3 filtr LC
tłumiący harmoniczne nadajnika. Bez niego radio działa, ale łatwiej o problemy z emisjami
niepożądanymi w testach RED (EN 300 328).

**Kroki:**

1. Sprawdź w aktualnych Hardware Design Guidelines Espressif (rozdział o zasilaniu ESP32-C6)
  zalecane wartości L i C oraz minimalny prąd znamionowy dławika (≥ 500 mA).
2. Na schemacie rozdziel sieć: +3V3 → dławik 0402 → nowa sieć `VDDA3P3` → U1 piny 2 i 3,
  z kondensatorem do GND po stronie U1 (wartości z punktu 1). C5 zostaw na +3V3 przed dławikiem.
3. W PCB postaw dławik i kondensator tuż przy pinach 2/3, przelotka +3V3 z In2 przed dławikiem.
4. ERC, `F8`, `B`, DRC.
5. Dopisz części do [002-sbom.md](002-sbom.md).

**Sprawdzenie:** piny 2/3 U1 zasilane przez dławik, kondensator ≤ 1 mm od pinów.

> Review 3.1: Słusznie opcjonalne. Bez certyfikacji RED na tym etapie można odłożyć do następnej
> rewizji; wymaga przeróbki PCB przy U1, gdzie jest ciasno, i dokłada element w sieci zasilania RF.

### 20. C11 na CHIP_PU: 100 nF → 1 µF [ZROBIONE]

**Waga:** opcjonalna · **Gdzie:** schemat, BOM

**Problem.** RC na `/EN` to R19 10 kΩ i C11 100 nF, czyli τ = 1 ms. Espressif zaleca 10 kΩ i 1 µF
(τ = 10 ms), żeby CHIP_PU wstał dopiero po ustaleniu się zasilania. Zwykle 1 ms wystarcza,
ale kołyska przy włączaniu drga stykami, a wtedy możliwe są pojedyncze nieudane starty.

**Kroki:**

1. Zaznacz C11, `E`, `Value` = `1uF`, `LCSC Part #` = `C52923`
  (Samsung CL05A105KA5NQNC, 1 µF 25 V X5R 0402, Basic).
2. `F8` — footprint 0402 bez zmian.
3. Zaktualizuj [components.md](components.md) (C11) i [002-sbom.md](002-sbom.md).
4. Uwaga: przycisk reset SW17 zwiera C11; przy 1 µF puszczenie resetu będzie trwało ~10 ms
  dłużej — bez znaczenia w praktyce.

**Sprawdzenie:** w BOM C11 = 1 µF / C52923.

> Review 3.1: Przeniósłbym do „przed zamówieniem” — to zmiana tylko w BOM, ten sam footprint,
> zgodna z zaleceniem Espressif. Zrobić razem z punktem 5.

> **Stan 2026-10-09:** [ZROBIONE]. Na schemacie i na płytce C11 to `1uF`, `C52923`, footprint
> 0402. Pin 1 jest na `/EN`, pin 2 na GND. [002-sbom.md](002-sbom.md) nadal wymienia C11 w wierszu
> 100 nF / C1525, a [components.md](components.md) opisuje go jako 100 nF.

### 21. Ochrona ESD na antenie [Na rev2]

**Waga:** opcjonalna · **Gdzie:** schemat (arkusz `rf`), PCB przy J4

**Problem.** Tor RF nie ma zabezpieczenia ESD. Antena zewnętrzna na kablu u.FL jest w plastikowej
obudowie, więc ryzyko jest małe, ale przy dotknięciu złącza anteny wyładowanie trafia wprost
w pin anteny ESP32-C6.

**Kroki:**

1. Dobierz diodę TVS do RF o pojemności ≤ 0,3 pF w 0201 lub 0402 (szukaj w LCSC: „ESD RF
  0.2pF 0201”), z napięciem pracy ≥ 3,3 V.
2. Na schemacie `rf`: TVS między `/rf/ANT` a GND, przy J4.
3. Na PCB: TVS tuż przy padzie sygnałowym J4, z własną przelotką GND (zob. punkt 1). To wymaga
  dodania wyjątku w regule `RF_KO: obce footprinty` w `longfred-v1a.kicad_dru` (np. dopisać
   `&& A.Reference != 'D3'`).
4. Pojemność TVS odstroi dopasowanie — uwzględnij ją przy strojeniu CLCCL.

**Sprawdzenie:** TVS przy J4, DRC bez naruszeń reguły `RF_KO`.

> Review 3.1: Słusznie opcjonalne. Antena w obudowie, złącze u.FL nie jest dotykane w normalnym
> użyciu. Jeśli dodawać, to dopiero po strojeniu CLCCL, bo pojemność TVS wejdzie do dopasowania.

---

## Montaż i uruchomienie

### 22. Kolejność pinów pakietu baterii

**Waga:** uruchomienie · **Gdzie:** pakiet Akyga LP503759 z wtykiem Molex 51021-0300

**Problem.** Płytka oczekuje na J2: pin 1 = + (`/BAT_CELL`), pin 2 = − (GND), pin 3 = NTC
(`/BAT_NTC`). Nie ma ochrony przed odwrotną polaryzacją — zamiana + i − uszkodzi SGM41511
i najpewniej resztę układu.

**Kroki:**

1. Przed pierwszym podłączeniem zmierz multimetrem napięcie na wtyku pakietu: między którymi
  pinami jest 3,6–4,2 V i który jest dodatni.
2. Zmierz rezystancję między pinem NTC a minusem: ok. 10 kΩ w 25 °C.
3. Porównaj z oznaczeniami z punktu 11. Jeśli kolejność się nie zgadza — przepnij piny we wtyku
  (PicoBlade pozwala wyjąć styki) albo zamów pakiet z właściwą kolejnością.
4. Pierwsze uruchomienie z zasilacza laboratoryjnego 3,8 V z ograniczeniem prądu 200 mA zamiast
  ogniwa.

**Sprawdzenie:** + pakietu trafia w pin 1 J2.

> Review 3.1: Zgadzam się w pełni. Brak ochrony przed odwrotną polaryzacją oznacza, że pomyłka
> kosztuje płytkę. Krok 4 (zasilacz laboratoryjny z limitem prądu przy pierwszym starcie) jest
> najważniejszy z całej sekcji uruchomieniowej.

### 23. Termistor NTC pakietu

**Waga:** uruchomienie · **Gdzie:** J2 pin 3

**Problem.** Bez podłączonego NTC wejście TS SGM41511 widzi stan „za zimno” i ładowanie jest
wstrzymane. System działa normalnie z ogniwa.

**Kroki:**

1. Używaj pakietu z NTC 10 kΩ (Ropla AKY1190 lub AKY2286, zob. [002-sbom.md](002-sbom.md)).
2. Do testów bez pakietu z NTC wepnij między pin 3 J2 a GND rezystor 10 kΩ — ładowarka uzna,
  że jest 25 °C.
3. Jeśli ładowanie nie rusza mimo NTC — odczytaj rejestr stanu NTC SGM41511 przez I2C (0x6B).

**Sprawdzenie:** dioda D2 świeci przy podłączonym USB i ogniwie, rejestr NTC pokazuje stan normalny.

> Review 3.1: Zgadzam się. Rezystor 10 kΩ zamiast NTC do testów to standard; warto go mieć
> gotowego na wtyku PicoBlade w zestawie uruchomieniowym.

### 24. Kołyska przy programowaniu przez USB

**Waga:** uruchomienie · **Gdzie:** J3

**Problem.** ESP32-C6 jest zasilany przez LDO za kołyską J3. Przy wyłączonej kołysce USB ładuje
ogniwo, ale procesor nie ma zasilania i nie da się go zaprogramować.

**Kroki:**

1. Do programowania i uruchomienia włącz kołyskę albo zmostkuj piny J3 (np. wtykiem GH 2-pin
  ze zwartymi przewodami).
2. ESP32-C6 zgłasza się jako USB Serial/JTAG i `esptool` zwykle sam wprowadza go w tryb
  programowania. Jeśli to nie zadziała: zewrzyj BOOT (TP3) do GND, wciśnij i puść Reset (SW17),
   rozewrzyj BOOT.

**Sprawdzenie:** `esptool.py chip_id` odpowiada przy włączonej kołysce.

> Review 3.1: Zgadzam się. Zapisać to też w README firmware — to pierwsze, o co potknie się
> każdy, kto programuje płytkę po raz pierwszy.

### 25. Antena przed włączeniem radia

**Waga:** uruchomienie · **Gdzie:** J4

**Problem.** Nadawanie bez anteny (otwarte u.FL) odbija moc z powrotem do wzmacniacza.
ESP32-C6 zwykle to przeżywa, ale długie nadawanie bez obciążenia nie jest zalecane, a pomiary
zasięgu i odchyłki będą bez sensu.

**Kroki:**

1. Podłącz antenę Airgain N2420 do J4 przed pierwszym uruchomieniem firmware z Wi-Fi/BLE.
2. Do testów bez anteny zablokuj radio w firmware albo wepnij obciążenie 50 Ω u.FL.

**Sprawdzenie:** antena zapięta przed pierwszym startem radia.

> Review 3.1: Zgadzam się. Obciążenie 50 Ω u.FL do testów bez anteny warto dokupić razem z płytkami.

### 26. Montaż J5 i podłączenie wyświetlacza

**Waga:** uruchomienie · **Gdzie:** J5 (goldpin 1×10 na F.Cu)

**Problem.** J5 jest montowany od strony F.Cu, więc końcówki pinów wychodzą po stronie czołowej,
pod wyświetlaczem. Wyświetlacz e-ink wymaga zewnętrznej przetwornicy wysokiego napięcia
(na module/adapterze), płytka jej nie ma. OLED korzysta tylko z pinów 1–4.

**Kroki:**

1. Po przylutowaniu J5 przytnij końcówki pinów po stronie czołowej do wysokości 0,5–1 mm
  i sprawdź, czy wyświetlacz leży płasko.
2. E-ink: używaj modułu z adapterem (przetwornica + bufor), podłączonego do SPI na GPIO18–23
  zgodnie z [schematics.md](schematics.md).
3. OLED: wepnij w piny 1–4 J5 w kolejności GND, VCC, SCL, SDA. Sprawdź kolejność pinów na module —
  część modułów ma VCC i GND zamienione.
4. Pierwsze uruchomienie bez wyświetlacza, potem z wyświetlaczem — łatwiej oddzielić problem
  zasilania od problemu wyświetlacza.

**Sprawdzenie:** wyświetlacz działa, nic nie zwiera pod spodem.

> Review 3.1: Zgadzam się, szczególnie z krokiem 4 (najpierw bez wyświetlacza). Krok 3 o zamienionych
> VCC/GND na modułach OLED jest z doświadczenia prawdziwy — sprawdzić nadruk, nie zakładać.

### 27. Pomiar odchyłki częstotliwości kwarcu

**Waga:** uruchomienie · **Gdzie:** Y1, C7, C8

**Problem.** Wartość C7/C8 z punktu 5 to estymata. Pojemność pasożytnicza płytki jest znana dopiero
po zmierzeniu.

**Kroki:**

1. Wgraj firmware testowy Espressif (ESP RF Test Tool albo `cert_test` z ESP-IDF) i uruchom
  nadawanie ciągłej fali nośnej (CW) na znanym kanale, np. 2442 MHz.
2. Zmierz częstotliwość analizatorem widma albo SDR obejmującym 2,4 GHz (np. HackRF).
3. Policz odchyłkę w ppm: (f_zmierzona − f_nominalna) / f_nominalna × 10⁶.
4. Cel: |odchyłka| ≤ 10 ppm. Korekta:
  - za szybko (dodatnia) → zwiększ C7 i C8;
  - za wolno (ujemna) → zmniejsz C7 i C8;
  - ok. 1–2 pF na stronę na każde 5–10 ppm.
5. Zapisz wynik i ostateczną wartość w [002-sbom.md](002-sbom.md).

**Sprawdzenie:** odchyłka ≤ 10 ppm na 2–3 płytkach.

> Review 3.1: Zgadzam się — ten pomiar jest ważniejszy od punktu 5, bo dopiero on mówi, jaka
> naprawdę jest C_stray. Korekta „1–2 pF na stronę na 5–10 ppm” jest rozsądnym przybliżeniem
> przy CL 12 pF.

---

## Firmware

### 28. Watchdog i rejestry SGM41511

**Waga:** firmware · **Gdzie:** sterownik ładowarki, I2C 0x6B

**Problem.** Wygaśnięcie watchdoga I2C SGM41511 przywraca ICHG = 2040 mA i VREG = 4,208 V,
czyli prąd ładowania ok. 1,7C dla ogniwa 1200 mAh. Szczegóły: [components.md](components.md) (U3),
[schematics.md](schematics.md).

**Kroki:**

1. Przy starcie: `WD_RST = 1`, potem konfiguracja ICHG (z `LONGFRED_PACK_MAH`), VREG, ITERM, IPRECHG.
2. Na końcu `WATCHDOG[1:0] = 00` (wyłączony) albo cykliczne odświeżanie `WD_RST` częściej niż okres
  watchdoga.
3. Po każdym resecie ESP32-C6 konfiguruj ponownie — SGM41511 nie resetuje się razem z procesorem.

**Sprawdzenie:** po 3 minutach odczyt ICHG nadal równy skonfigurowanemu.

> Review 3.1: Zgadzam się w pełni — to punkt bezpieczeństwa, nie wygody. Wyłączenie watchdoga
> po konfiguracji jest prostsze i pewniejsze niż cykliczne odświeżanie. Dodać w firmware kontrolę
> okresową: odczyt ICHG i porównanie z zapisanym, z ponowną konfiguracją przy rozbieżności.

### 29. Konfiguracja MCP23017 i odpytywanie U6 [INTA obowiązkowo do podłączenia]

**Waga:** firmware · **Gdzie:** `input/expander.rs` (`mcp_init`)

**Problem.** Po resecie MCP23017 ma `GPPU = 0x00` (podciągnięcia wyłączone) — przyciski i nieużywane
piny pływają. U6 nie ma podłączonego INTA, więc przerwanie z niego nie przyjdzie.

// do podłączenia INTA

**Kroki:**

1. W `mcp_init` dla obu ekspanderów: `GPPU = 0xFF` na obu portach, `IODIR = 0x7F` tam, gdzie jeden
  pin jest wyjściem (zgodnie z mapą w [schematics.md](schematics.md)).
2. U5 (0x20): obsługa przez INTA na GPIO11 (z podciągnięciem R22).
3. U6 (0x21): odpytywanie rejestrów GPIO co 5–10 ms (przełącznik kierunku na GPA5, joystick).
4. Po zmianie mapy pinów zachowaj zasadę: każdy nieużywany pin z włączonym podciągnięciem.

**Sprawdzenie:** pobór prądu w uśpieniu bez skoków, wszystkie przyciski i joystick reagują.

> Review 3.1: Zgadzam się. Linia „// do podłączenia INTA” wygląda na notatkę roboczą, która
> została w dokumencie — jeśli INTA U6 ma być podłączone w następnej rewizji, zapisać to jako
> osobny punkt, a tę linię usunąć.

> **Stan 2026-10-09 (plik PCB z 19:33):** sprzęt podłączony. U6 pin 20 (INTA) jest na sieci
> `/MCP_INTA` razem z U5.20, R22.1 i U1.17 (GPIO11), na schemacie i na płytce. INTB (pin 19)
> zostaje wolny. Firmware nadal odpytuje oba MCP co 10 ms (`expander.rs`) i nie ustawia
> `IOCON.ODR = 1`. Zanim włączy się przerwanie na GPIO11, oba układy muszą mieć `ODR = 1`,
> inaczej dwa wyjścia push-pull zwarzą tę linię.

### 30. Wybudzanie z deep sleep tylko z GPIO0–7

**Waga:** firmware · **Gdzie:** obsługa uśpienia

**Problem.** ESP32-C6 budzi się z deep sleep tylko z pinów LP (GPIO0–7). Przycisk enkodera
(`/ENC_SW_MCU`, GPIO0) się nadaje; `MCP_INTA` (GPIO11) i EStop (GPIO15) — nie.

**Kroki:**

1. Ustaw wybudzanie z GPIO0, poziom niski (`esp_deep_sleep_enable_gpio_wakeup` z maską bitu 0).
2. Wybudzanie z przycisków na MCP i z EStop możliwe tylko w light sleep (GPIO wakeup działa
  na wszystkich pinach) — wybierz tryb uśpienia odpowiednio do wymagań.
3. Opisz w dokumentacji użytkownika: z głębokiego uśpienia budzi wciśnięcie gałki enkodera.

**Sprawdzenie:** z deep sleep budzi wciśnięcie enkodera; pobór prądu w uśpieniu zgodny z budżetem.

> Review 3.1: Zgadzam się. Ograniczenie wynika z architektury C6 i nie da się go obejść bez
> przełożenia sygnałów na GPIO0–7, które są zajęte. Light sleep jako tryb domyślny jest sensownym
> kompromisem; deep sleep zostawić na długie przerwy w użyciu.

### 31. Kalibracja pomiaru napięcia ogniwa

**Waga:** firmware · **Gdzie:** `LONGFRED_BATTERY_FACTOR`, dzielnik R7/R8 na IO4

**Problem.** Domyślny `BATTERY_CONVERSION_FACTOR` = 1,7 pochodzi z innej płytki. Dla dzielnika
442 k / 160 k teoretycznie 2,30–2,85. Przy 1,7 pełne ogniwo raportuje ~3,11 V → 0 % i urządzenie
od razu zasypia ([components.md](components.md)).

**Kroki:**

1. Przy pierwszym uruchomieniu zmierz multimetrem napięcie ogniwa na J2.
2. Odczytaj z logu firmware `suggested_factor`.
3. Ustaw `LONGFRED_BATTERY_FACTOR` tak, żeby odczyt zgadzał się z multimetrem w granicach ±20 mV.
4. Sprawdź przy dwóch napięciach (np. 3,7 V i 4,1 V) z zasilacza laboratoryjnego zamiast ogniwa.

**Sprawdzenie:** procent baterii w firmware zgadza się z napięciem z multimetru.

> Review 3.1: Zgadzam się. Przy 1,7 urządzenie zasypia od razu, czyli blokuje uruchomienie — warto
> zmienić domyślną wartość w kodzie na teoretyczną (ok. 2,6) jeszcze przed pierwszym startem,
> a nie tylko kalibrować po fakcie.

