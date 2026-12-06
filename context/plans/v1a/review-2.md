# Review 2 — połączenia i layout longfred-v1a

Przegląd schematu i PCB [longfred-v1a](../longfred-v1a/longfred-v1a/) wobec planów:
[001](001-requirements.md), [002](002-sbom.md), [004](004-schematic.md), [005](005-pcb-to-production.md),
[schematics.md](schematics.md) i [steps.md](steps.md).

Stan plików z 2026-09-29, z niezacommitowanymi zmianami w `longfred-v1a.kicad_pcb`. Kontrole przez Konnect MCP 0.11.1
(`run_erc`, `run_drc`, `find_shorted_nets`, `find_single_pin_nets`, `find_orphan_items`,
`validate_sheet_pins`, `audit_*`, `run_design_review`, `get_component_pads`, `score_placement`,
`validate_for_manufacturing`) oraz `kicad-cli` 10.0.6. KiCad nie był uruchomiony, więc narzędzia
wymagające IPC (`query_traces`, `query_vias`) nie działały. Długości ścieżek i przelotki odczytane
z pliku PCB, bez jego modyfikacji.

**Aktualizacja 2026-10-18:** U4 na płytce to NCV8177BMX330TCG (C604053), ten sam footprint XDFN4. Poniższy przegląd opisuje stan z NCP167.

**Aktualizacja 2026-10-03:** ponowne sprawdzenie na pliku PCB z 15:11.
DRC: 2 ostrzeżenia sitodruku (TP5), 121 niepołączonych elementów (88 GND, 18 +3V3, 15 bliźniaczych padów przycisków).
Przerw w sieciach sygnałowych nie ma. Wzorzec `/RF_ANT` jest. Numery LCSC SW1–SW14 i U5/U6 zgadzają się z SBOM.

Oznaczenia: [OK] zrobione, ◐ częściowo, ☐ otwarte.

**Werdykt: NOT READY.** Schemat jest połączony poprawnie. Rozstawienie RF, LDO i przetwornicy
jest już zgodne z planem w głównych punktach. Klasy sieci, nazwy USB i przerwy w sieciach sygnałowych
(#2) są domknięte. Otwarty bloker to brak stref miedzi (#1); do tego przeprowadzenie USB i zasilania oraz otwory.

## Lista ustaleń


| #   | Stan | Waga        | Obszar       | Ustalenie                                                                                                                                                                    |
| --- | ---- | ----------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | ☐    | **blocker** | PCB          | Brak stref miedzi — 73 niepołączone GND, 18 +3V3, brak odniesienia pod RF/USB                                                                                                |
| 2   | [OK] | —           | PCB          | [OK] I2C, `/MCP_RST`, SPICLK, `/CC2_ADC`, `/REGN`, dziura `/SW`. Zworki TL3305C z powrotem włączone na 15 footprintach (15:17) |
| 3   | ◐    | niska       | RF           | [OK] CLCCL, J4, tor bez przelotek, `RF_KO`, C15–C16 0,7 mm. Zostają przelotki GND boczników razem ze strefami (#1)                                                            |
| 4   | ◐    | średnia     | EMC          | [OK] L4 i wszystkie kondensatory U3 w 1,4–6 mm, węzeł SW 4,6 mm × 0,8 mm na F.Cu, `/PMID` 0,35–0,7 mm. Zostaje przelotki GND przy C21 (z #1) i decyzja o odległości L4 od RF |
| 5   | ◐    | **wysoka**  | produkcja    | [OK] Stos JLC04161H-3313, klasy, wzorzec `/RF_ANT`, ścieżki `/rf/*` mają 0,16 mm. Zostaje zaznaczyć kontrolę impedancji przy zamówieniu JLCPCB                                 |
| 6   | [OK] | niska       | USB          | [OK] Nazwy i trasa ~51 mm. USB Full Speed: długość, 2 przelotki i 0,2 mm zamiast 0,15/0,17 nie wymagają poprawki. Para idzie obok siebie, z dala od L4                       |
| 7   | [OK] | —           | zasilanie    | [OK] Etykiety, klasy, wzorzec `/RF_ANT`, `/VBUS`, szyjka `/VBUS_FILT` i `/VIN_LDO`                                                                                          |
| 8   | ◐    | **wysoka**  | mechanika    | [OK] H1, H4 i fiducjały FP1–FP3 (F.Cu) oraz FP4–FP6 (B.Cu). Zostaje H5: pozycja z planu wypada na padach SW16                                                                  |
| 9   | [OK] | —           | zegar        | Y1 przysunięty: pad 1 jest 5,8 mm od U1.38 (było 6,8 mm), `Net-(C8-Pad1)` 9,9 mm (było 12,2 mm). Bliżej się nie da                                                           |
| 10  | [OK] | —           | LDO          | U4 przeniesiony: C5 3,7 mm od U4.1, C4 2,3 mm od U4.4                                                                                                                        |
| 11  | [OK] | —           | reset        | C11 i R19 przeniesione spod SW17: 9,4–10 mm od U1.4 (było ~38 mm). SW17 zostaje. Bliżej się nie da                                                                           |
| 12  | [OK] | —           | mechanika    | Zostaje: U5, R22, R42, TP4 na B.Cu, J5 na F.Cu. Ekspander i J5 przy przyciskach, żeby nie mnożyć przelotek; TP4 po drugiej stronie, bo przy U1 brakło miejsca |
| 13  | [OK] | —           | odsprzęganie | C6, C12, C17 i C5 w 2,3–3,3 mm od pinów U1. C10 obrócony przy U1.28: 1,4 mm (było 5,9 mm)                                                                                    |
| 14  | [OK] | —           | obrys        | Wymiary 119 × 35,2 mm zostają (skrócenie do 35 mm odrzucone). Narożniki R = 1 mm zrobione                                                                                   |
| 15  | ◐    | niska       | BOM          | [OK] SW1–SW14 `C2886901`, U5/U6 `C506653` na schemacie i na płytce. Zostaje: MPN, LCSC pozostałych części, tytuł płytki                                                        |
| 16  | [OK] | —           | parytet      | [OK] Footprint U4, wartość J5 `J_DISP`, wartość SW17 `Reset` na schemacie i na płytce                                                                                       |


## Co jest poprawne

- **Schemat zgadza się z [schematics.md](schematics.md) pin po pinie** we wszystkich sekcjach
3–13. Sprawdzone m.in.: VAC zwarte z VBUS, PSEL do REGN przez R36, kołyska J3 na gałęzi
`SYS → VIN_LDO`, R7 na `/BAT_CELL`, D2 anodą na REGN, nPG/NC U3 niepodłączone, TP4 na nQON,
CLCCL (C14, L1, C15, C16, L3), L2 na XTAL_P, zwory 0 Ω na QSPI, mapy U5/U6, J5 i J6,
SW16 pad 2 jako COM.
- **Kontrole schematu czyste:** ERC 0 błędów (1 ostrzeżenie, #16), brak zwarć, brak sieci
jednopinowych, brak osieroconych elementów, piny arkusza `rf` zgodne. `audit_connections`
bez ustaleń.
- **U4:** stockowy `Package_DFN_QFN:OnSemi_XDFN4-1EP_1.0x1.0mm_EP0.52x0.52mm` ma identyczne
położenie i numerację padów jak `longfred:NCP167_XDFN4` (1 OUT, 2 GND, 3 EN, 4 IN, 5 EP).
Rozbieżność jest tylko w nazwie.
- **DRC:** 0 naruszeń reguł geometrii. Przelotki 0,6/0,3 mm, zgodne z JLCPCB.
- **J1 wystaje poza obrys o 0,4 mm** (`score_placement` zgłasza to jako twardy błąd). To jest
zamierzone — czoło USB4105 równo z krawędzią ([review.md](review.md) §23).
- **Ścieżek na In1/In2 nie ma** — zgodnie z [steps.md](steps.md) punkt 3.

## 1. Brak stref miedzi ☐

Na płytce nie ma żadnej strefy miedzi (jest tylko rule area `RF_KO`). DRC z 19:29: 91 niepołączonych
elementy, z czego 73 GND i 18 +3V3. 15 padów GND przycisków zniknęło z listy dzięki zworkom.
Linie RF i USB nie mają płaszczyzny odniesienia na In1,
więc ich impedancja jest dziś nieokreślona.

**Poprawka:** [steps.md](steps.md) punkt 3 — In1 GND, In2 +3V3, GND na F.Cu/B.Cu, wypełnić.

## 2. Przerwy w poprowadzonych sieciach [OK]

Współrzędne w mm w układzie pliku PCB, a nie w lokalnym układzie płytki; obrys zaczyna się w (22, 24).
Wyznaczone z wysp miedzi każdej sieci (ścieżki, przelotki i pady z warstwami): dla każdej pary z DRC
podana jest najbliższa odległość między dwiema niepołączonymi wyspami.

Prawdziwa dziura między dwiema ścieżkami była jedna:


| Stan | Sieć  | Wyspa 1      | Wyspa 2       | Dziura                                                                                   |
| ---- | ----- | ------------ | ------------- | ---------------------------------------------------------------------------------------- |
| [OK] | `/SW` | U3.20 + L4.1 | U3.19 + C24.2 | była 0,5 mm na F.Cu w (47,25–47,75; 40,45). Teraz jedna ścieżka 0,8 mm obejmuje oba piny |


Brakujące odcinki trasy, bez dziury do domknięcia:


| Stan | Sieć              | Opis                                                         | Najbliższe punkty                |
| ---- | ----------------- | ------------------------------------------------------------ | -------------------------------- |
| [OK] | `/I2C_SCL`        | połączone (08:31), 151 mm, F.Cu i B.Cu, 8 przelotek          | DRC nie zgłasza braku połączenia |
| [OK] | `/I2C_SDA`        | połączone, 157 mm, F.Cu i B.Cu, 6 przelotek                  | DRC nie zgłasza braku połączenia |
| [OK] | `/MCP_RST`        | gałąź do U5.18 poprowadzona, 57 mm, F.Cu i B.Cu, 3 przelotki | DRC nie zgłasza braku połączenia |
| [OK] | `Net-(U1-SPICLK)` | połączone (18:57), 27,5 mm ścieżki 0,2 mm                    | DRC nie zgłasza braku połączenia |
| [OK] | `/CC2_ADC`        | połączone (19:29), 30 mm, 4 przelotki                        | DRC nie zgłasza braku połączenia |
| [OK] | `/REGN`           | R36.1 podłączony, sieć 26 mm, 2 przelotki                    | DRC nie zgłasza braku połączenia |


[OK] Bliźniacze pady TL3305C (stan z 08:07). Wszystkie 15 footprintów na płytce
(`longfred:SW_SPST_TL3305C`, SW1–SW14 i SW17) ma `duplicate_pad_numbers_are_jumpers yes`.
DRC nie zgłasza już sieci przycisków ani `/EN` i `/SW_ESTOP`. Z listy GND zniknęło 15 padów.
Poniższa tabela zostaje jako zapis, które pady były wolne:


| Sieć            | Wolny pad | Pozycja                              |
| --------------- | --------- | ------------------------------------ |
| `Net-(U5-GPA0)` | SW1.1     | (96,500; 56,100)                     |
| `Net-(U5-GPA1)` | SW2.1     | (96,500; 45,100)                     |
| `Net-(U5-GPA2)` | SW3.1     | (96,500; 26,900)                     |
| `Net-(U5-GPA3)` | SW4.1     | (87,000; 56,100)                     |
| `Net-(U5-GPA4)` | SW5.1     | (87,000; 45,100)                     |
| `Net-(U5-GPA5)` | SW6.1     | (84,000; 26,900)                     |
| `Net-(U5-GPA6)` | SW7.1     | (77,500; 56,100)                     |
| `Net-(U5-GPB0)` | SW8.1     | (77,500; 45,100)                     |
| `Net-(U5-GPB1)` | SW9.2     | (74,500; 26,900)                     |
| `Net-(U5-GPB2)` | SW10.2    | (52,000; 52,600)                     |
| `Net-(U5-GPB3)` | SW11.2    | (49,900; 35,500) — SW11 przeniesiony |
| `/SW_ESTOP`     | SW12.2    | (121,600; 56,500)                    |
| `Net-(U5-GPB5)` | SW13.2    | (40,500; 32,600)                     |
| `Net-(U5-GPB6)` | SW14.2    | (107,500; 57,600)                    |
| `/EN`           | SW17.2    | (31,600; 29,000), F.Cu               |


**Poprawka dla bliźniaczych padów:** [OK] zrobiona flagą zworek, bez dodatkowych ścieżek.

## 3. Linia RF do u.FL ◐

Stan z pliku PCB z 2026-09-30 20:14 (geometria RF bez zmian od 07:09). Współrzędne w układzie
pliku PCB.

Tor RF ma ~20 mm, cały na F.Cu, bez przelotek (w pierwszej wersji płytki ~114 mm i 4 przelotki).
DRC nie zgłasza braku połączenia w żadnej sieci RF.


| Stan | Odcinek       | Z → do                                     | Długość ścieżki              | Ocena                |
| ---- | ------------- | ------------------------------------------ | ---------------------------- | -------------------- |
| [OK] | `/RF_ANT`     | U1.1 (59,55; 46,80) → C14.1 (58,52; 46,00) | **1,4 mm**                   | OK (było 6,8 mm)     |
| ◐    | `/RF_ANT`     | C14.1 → L1.1 (57,40; 45,12)                | 1,7 mm, 4 załamania          | OK, do wyprostowania |
| [OK] | `/rf/RF_M`    | L1.2 (57,40; 44,48) → C15.1 (57,12; 43,00) | **1,6 mm**                   | OK (było 3,8 mm)     |
| ☐    | `/rf/RF_M`    | C15.1 → C16.1 (57,12; 41,00)               | 2,0 mm                       | do skrócenia         |
| [OK] | `/rf/RF_M`    | C16.1 → L3.1 (57,20; 40,12)                | 0,9 mm                       | OK                   |
| [OK] | `Net-(J4-In)` | L3.2 (57,20; 39,48) → J4.1 (55,80; 27,35)  | 12,7 mm, jedno załamanie 45° | OK — strona 50 Ω     |


Zrobione:

- [OK] Geometria CLCCL zgodna z wytycznymi: pierwszy bocznik przy pinie, sieć zwarta w pasie
~7 mm, dłuższy odcinek dopiero za L3.
- [OK] J4 w (55,80; 25,83), prosto nad L3. W promieniu 5 mm od J4 nie ma obcych footprintów,
ścieżek ani przelotek.
- [OK] Keepout zaznaczony na płytce: rule area `RF_KO` na wszystkich warstwach miedzi
(x 51,4–60,1, y 24,0–29,2) bez własnych zakazów, pilnowany regułami w `.kicad_dru`, które
wyłączają GND, `Net-(J4-In)` i J4. DRC: 0 naruszeń.
- [OK] Sitodruk w klastrze RF i wiszący odcinek `Net-(U5-GPB5)` poprawione.

Zostaje do poprawy:

- ☐ **C15 → C16 = 2,0 mm.** Po zsunięciu sieci ten odstęp wzrósł z 1,0 mm. C16 to pozycja DNP,
więc wpływ jest mały, ale C16 można przysunąć do ~1 mm za C15, np. do y ≈ 42,0.
- ☐ **C14 → L1** idzie czterema krótkimi odcinkami z załamaniami. Jedna prosta ukośna
z (58,52; 46,00) do (57,40; 45,12) daje to samo połączenie bez nieciągłości.
- ☐ **Masa sieci RF** — część #1. Nadal nie ma ani jednej przelotki GND, ścieżki GND ani strefy.
C14.2 (57,88; 46,00), C15.2 (56,48; 43,00), C16.2 (56,48; 41,00) oraz pady GND J4
(54,33; 25,83) i (57,28; 25,83) potrzebują własnej przelotki do In1 przy padzie. C14.2 dostaje
stub z [schematics.md](schematics.md) §5.1. Via fencing wzdłuż linii RF po wylaniu stref
([review.md](review.md) §2).
- ☐ **Sąsiedztwo na F.Cu.** Ścieżka +3V3 0,6 mm z pinów 2/3 (y = 47,425) biegnie ~0,22 mm
(krawędź–krawędź) od `/RF_ANT` przy pinie 1. Przy koplanarnej linii obok RF powinna być GND,
nie +3V3. Poprawić przy strefach.

Szerokość ścieżek RF (0,2 mm) nadal zależy od wyboru stackupu (§5).

## 4. Sekcja przetwornicy SGM41511 ◐

Stan z pliku PCB z 2026-09-30 20:56. U3 stoi w (46,5; 43,0). Odległość w linii prostej od pinu U3
do padu tej samej sieci; w nawiasie pierwszy stan z review. GND kondensatora mierzone do
najbliższego pinu GND (9/17/18) i do najbliższej przelotki w EP (pad 25).


| Stan | Element      | Pin U3   | Odległość         | GND → piny GND / EP | Ocena                                 |
| ---- | ------------ | -------- | ----------------- | ------------------- | ------------------------------------- |
| [OK] | L4           | 19/20 SW | **3,4 mm** (13,7) | —                   | OK                                    |
| [OK] | C22 (C_SYS)  | 15 SYS   | **1,4 mm** (13,9) | 3,4 / 4,1 mm        | OK                                    |
| [OK] | C23 (C_REGN) | 22 REGN  | 3,5 mm (11,6)     | 5,7 / 5,8 mm        | akceptowalne                          |
| [OK] | C2 (C_VBUS)  | 24 VBUS  | **2,1 mm** (14,0) | 5,7 / 3,9 mm        | OK                                    |
| [OK] | C3 (C_BAT)   | 13 BAT   | 6,0 mm (22,2)     | 5,4 / 5,8 mm        | akceptowalne                          |
| [OK] | C21 (C_PMID) | 23 PMID  | **1,8 mm** (2,4)  | 5,3 / **3,2 mm**    | OK, GND przez przelotki — patrz niżej |
| [OK] | C24 (C_BTST) | 21 BTST  | 2,3 mm            | —                   | OK                                    |


**[OK] Węzeł** `/SW`**:** 4,6 mm ścieżki **0,8 mm**, tylko F.Cu, bez przelotek (było ~22,5 mm przez
4 przelotki, potem 6,8 mm × 0,2 mm przez B.Cu). Jedna ścieżka obejmuje piny 19 i 20, idzie
do L4.1 i do C24.2. Dziura z §2 zamknięta. `/EN` na B.Cu jest 1,3 mm od SW, a po wylaniu
In1 GND będzie od niego odseparowany płaszczyzną.

**[OK]** `/PMID`**:** C21 stoi poziomo w (44,4; 39,5). Ścieżka od pinu 23 ma 1,4 mm i 0,35 → 0,45 → 0,7 mm
(0,35 mm tylko przy samym pinie). GND C21 (43,45; 39,5) jest 3,2 mm od najbliższej przelotki EP U3,
ale bezpośrednią drogę na F.Cu zasłaniają ścieżki `/VBUS_FILT` przy pinach 1/24. Przy strefach:

- ☐ 2 przelotki GND tuż przy C21.1 do In1 (0,1 mm pod F.Cu) — pętla wejściowa zamyka się
wtedy przez In1 do przelotek EP bezpośrednio pod U3;
- ☐ F.Cu GND wokół C21.1 bez thermal reliefów.

**[OK]** `/BAT_CELL`**:** C3 pod U3, ścieżka U3.13 → C3 ~8 mm (0,3–0,4 mm), C3 → J2 ~33 mm
ścieżki 0,5 mm, razem ~43 mm, bez przelotek. Przy 0,96 A to ~40 mV spadku, czyli nieco dłuższa
faza CV, bez ryzyka przeładowania. Piny 13 i 14 łączy teraz 0,3 mm (szerokość padu), odcinka
0,2 mm już nie ma. Zostaje:

- ☐ U3 → C3 warto poszerzyć do 0,6–0,8 mm (opcjonalne);
- ☐ pod trasą ciągła GND na In1 (#1).

**☐ Odległość od RF — decyzja.** U3 i L4 nie są na przeciwnym końcu płytki niż u.FL, czego wymaga
[005](005-pcb-to-production.md) §3a.4. L4 jest 6,4 mm od C15/C16 i ~7,5 mm od L1, a U3
19,5 mm od J4. Po wylaniu GND i przy ekranowanym L4 może to wystarczyć, ale jest to odejście
od planu. Wymaga świadomej decyzji albo sprawdzenia widma na bring-upie
(ładowanie + Wi-Fi TX). [OK] Pozostałe wymogi §3a.5 są spełnione: najbliższy sygnał czuły to I2C,
4,1 mm od SW; Y1 jest 12 mm od L4.

## 5. Stackup ◐

**Stan z pliku PCB z 2026-09-30 21:19:** [OK] stos JLC04161H-3313 wpisany (prepreg 0,0994 mm / εr 4,1,
core 1,265 mm / εr 4,6, miedź 35/15,2/15,2/35 µm, maska 15 µm), [OK] *Impedance controlled*
(`dielectric_constraints yes`), [OK] szerokości policzone. Zostają kroki 5–7.

Stan pierwotny: w pliku był domyślny stos KiCad: prepreg F.Cu→In1 0,1 mm, rdzeń 1,24 mm, εr 4,5. Finisz ENIG
jest ustawiony. Impedancja obecnej ścieżki 0,2 mm (Hammerstad-Jensen, Cu 35 µm):


| Stos                                   | 0,2 mm daje | 50 Ω wymaga |
| -------------------------------------- | ----------- | ----------- |
| Plik (domyślny KiCad), 0,1 mm / εr 4,5 | ~44 Ω       | ~0,16 mm    |
| JLC04161H-3313, 0,0994 mm / εr 4,1     | ~46 Ω       | ~0,17 mm    |
| JLC04161H-7628, 0,2104 mm / εr 4,4     | ~67 Ω       | ~0,37 mm    |


Wartości w tabeli są szacunkiem, nie zastępują kalkulatora JLCPCB
([005](005-pcb-to-production.md) §2a, [review.md](review.md) §11).

**Poprawka krok po kroku** (parametry z [jlcpcb.com/impedance](https://jlcpcb.com/impedance)):

1. [OK] Wybór stosu: **JLC04161H-3313** (zalecany: 50 Ω ≈ 0,17 mm pasuje do padów 0201 i pinu QFN
  ESP32-C6) albo JLC04161H-7628 (50 Ω ≈ 0,37 mm, szersze niż pady CLCCL).
2. [OK] *File → Board Setup → Board Stackup → Physical Stackup*: 4 warstwy miedzi, grubość 1,6 mm.
  Wpisać (dla 3313):

  | Warstwa         | Typ          | Grubość   | εr  |
  | --------------- | ------------ | --------- | --- |
  | F.Cu            | copper       | 0,035 mm  | —   |
  | dielectric 1    | prepreg 3313 | 0,0994 mm | 4,1 |
  | In1.Cu          | copper       | 0,0152 mm | —   |
  | dielectric 2    | core         | 1,265 mm  | 4,6 |
  | In2.Cu          | copper       | 0,0152 mm | —   |
  | dielectric 3    | prepreg 3313 | 0,0994 mm | 4,1 |
  | B.Cu            | copper       | 0,035 mm  | —   |
  | F.Mask / B.Mask | solder mask  | 0,015 mm  | 3,8 |

3. [OK] *Board Setup → Physical Stackup* (*Fizyczny stos warstw*): zaznaczyć *Impedance controlled*
  (w pliku zapisuje się jako `dielectric_constraints yes`). To tylko informacja dla fabryki
   w plikach produkcyjnych; wiążący jest wybór stosu i *Impedance Control* w zamówieniu JLCPCB
   (krok 7). ENIG jest już ustawiony w *Board Finish*.
4. [OK] Szerokości: *Tools → Calculator Tools → Transmission Lines*. Microstrip dla 50 Ω
  (H = 0,0994, T = 0,035, εr = 4,1, 2,44 GHz), coupled microstrip dla 90 Ω różnicowo (USB).
   Wyniki sprawdzić w kalkulatorze impedancji JLCPCB dla tego samego stosu (uwzględnia maskę).
   [OK] Policzone dla JLC04161H-3313 (2026-09-30): wzory Hammerstad-Jensen oraz własny solver
   pola 2D (różnice skończone, siatka 4 µm) z maską JLCPCB: εr 3,8, 30 µm nad laminatem,
   15 µm nad ścieżką. Bez maski oba sposoby zgadzają się co do ~0,5 Ω.

  | Linia                 | Geometria                    | Bez maski | Z maską    |
  | --------------------- | ---------------------------- | --------- | ---------- |
  | RF microstrip         | w = 0,20 mm (dziś)           | 46,4 Ω    | 44,0 Ω     |
  | RF microstrip         | w = 0,17 mm                  | 51,0 Ω    | 48,1 Ω     |
  | RF microstrip         | **w = 0,16 mm**              | 52,3 Ω    | **49,3 Ω** |
  | RF CPWG (GND na F.Cu) | w = 0,16, odstęp 0,20 mm     | —         | 48,1 Ω     |
  | RF CPWG (GND na F.Cu) | **w = 0,16, odstęp 0,30 mm** | —         | **48,9 Ω** |
  | USB para              | w = 0,15, s = 0,15 mm        | 96,0 Ω    | 88,5 Ω     |
  | USB para              | **w = 0,15, s = 0,17 mm**    | —         | **~91 Ω**  |
  | USB para              | w = 0,15, s = 0,20 mm        | 99,8 Ω    | 92,7 Ω     |

   Wybór: **RF 0,16 mm, odstęp wylewki GND od linii 0,30 mm**; **USB 0,15 / 0,17 mm**
   (wynik 89–92 Ω, dokładność siatki ~±1 Ω). λg przy 2,44 GHz ≈ 68 mm. USB w ESP32-C6
   to Full Speed (12 Mbit/s), więc ±10% impedancji pary nie ma znaczenia; ważniejsze są
   ciągła GND pod parą i brak przelotek.
5. [OK] Klasy sieci mają już te szerokości: `RF` 0,16 mm, `USB` para 0,15 / 0,17 mm.
  Nie przepisują istniejących ścieżek (zostają 0,2 mm, §5 krok 6 i §6). Został wzorzec
   `/RF_ANT` → `RF`, bo `/rf/*` tej sieci nie łapie.
6. [OK] Ścieżki RF zostają 0,2 mm (~44 Ω; 0,16 mm dałoby ~49 Ω). Różnica
  jest do przyjęcia przy 2,4 GHz i sieci CLCCL do dostrojenia. USB zostaje 0,2 mm (Full Speed, §6).
   Przy wylewaniu GND na F.Cu odstęp strefy od linii RF 0,30 mm (reguła w `.kicad_dru` jest już
   wpisana). Przy odstępie 0,20 mm impedancja linii 0,16 mm spada do ~48 Ω.
7. ☐ Przy zamówieniu w JLCPCB: *Impedance Control: Yes* i wybrany stos (JLC04161H-3313).

## 6. USB [OK]

- [OK] Nazwy to `/USB_MCU_D+` i `/USB_MCU_D-`. KiCad rozpoznaje je jako parę. Klasa `USB` ma
0,15 / 0,17 mm.
- [OK] Trasa zostaje. Pomiar z 20:02: `/USB_MCU_D+` 50,6 mm, `/USB_MCU_D-` 50,4 mm (różnica 0,2 mm).
Z tego 46,6 i 45,3 mm na B.Cu, szerokość 0,2 mm, po 2 przelotki na linię
(przy R3/R4 około (36; 43) i przy U1 około (65; 53)). W linii prostej R3/R4 → U1 jest ~30 mm.
Długi odcinek pary idzie obok siebie (środki 0,35 mm od siebie) i schodzi do y ≈ 58,6.
Decyzja: nie skracać i nie zwężać do 0,15 / 0,17 mm.

**Długość zostaje.** ESP32-C6 ma USB Full Speed (12 Mbit/s). 51 mm to około 0,3 ns opóźnienia,
a kabel USB i tak ma do kilku metrów. Różnica długości linii wynosi 0,2 mm. Dwie przelotki
i szerokość 0,2 mm zamiast pary 0,15/0,17 mm nie wpływają na transmisję. Trasa nie biegnie pod L4
(najbliżej około 10 mm). Przy strefach wystarczy ciągła płaszczyzna pod parą na warstwie sąsiedniej.

## 7. Klasy sieci i szerokości zasilania ◐

Stan z pliku PCB z 22:25 i `.kicad_pro` z 07:18. Etykiety i klasy są. Stare nazwy
(`Net-(D1-VBUS)`, `Net-(J3-Pin_2)`, `Net-(J4-In)`, `/USB_D_PLUS_MCU`) już nie występują.
`/ANT` z planu nazywa się `/rf/ANT`.

Odcinki poniżej 0,4 mm:

- [OK] `/VBUS`: 42,8 mm, z czego poniżej 0,4 mm zostało 0,7 mm (szyjki przy padach);
- [OK] `/VBUS_FILT`: 3,1 mm ma 0,2–0,35 mm, bo piny U3 mają raster 0,5 mm i pad 0,35 mm.
Szersza ścieżka weszłaby w pin 23. Zostaje jako szyjka przy padzie;
- [OK] `/VIN_LDO` (20:47): od J3 do C4 jest 0,8 mm, od C4 w stronę U4 jest 0,5 mm (1,5 mm),
a ostatnie 1,0 mm przy padzie U4.3 ma 0,32 mm. DRC nie zgłasza tu odstępu;
- [OK] `/SW` 0,8 mm, `/PMID` 0,35–0,7 mm, `/BAT_CELL` ≥ 0,3 mm, `/SYS` 0,2 mm tylko w ostatnich
0,3 mm przy pinach U3 i J3 (przewężenie przy padzie, akceptowalne).

**Zostało:** wzorzec `/RF_ANT` → `RF`. `/VIN_LDO` jest poszerzone.
`/VBUS_FILT` przy pinach U3 zostaje (raster pinów). Ścieżki `+3V3` mają 29,8 mm poniżej 0,4 mm (klasa `3V3`
chce 0,4 mm przy nowych ścieżkach). Istniejąca miedź 0,2 mm przy prądzie LDO do ~350 mA jest
do przyjęcia i nie wymaga przerabiania.

Plan wykonania (ręcznie w KiCad):

1. [OK] Etykiety lokalne: `VBUS` na przewodzie J1 VBUS ↔ D1 ↔ FB1 (arkusz główny → `/VBUS`),
  `VIN_LDO` na przewodzie J3.2 ↔ C4 ↔ U4 (→ `/VIN_LDO`), `ANT` na przewodzie L3.2 ↔ J4
   w arkuszu `rf` (→ `/rf/ANT`, nie `/ANT`).
2. [OK] Zmiana nazw 2 + 2 etykiet `USB_D_PLUS_MCU` / `USB_D_MINUS_MCU` → `USB_MCU_D+` / `USB_MCU_D-`.
3. [OK] *Update PCB from Schematic*.
4. ◐ Klasy sieci (*Board Setup → Klasy sieci*). Stan z 2026-10-01 06:22: klasy `RF`, `USB`,
  `Power`, `3V3`, `VBUS` są, szerokości i para USB poprawne, reguła odstępu wylewki dopisana,
   `RF_KO` wyłącza `/rf/ANT`. Odstęp klas `VBUS` i `Power` to 0,15 mm, nie 0,2 mm: przerwa
   między padami złącza i między pinem a EP (U3, U4) jest mniejsza niż 0,2 mm. Szerokości
   ścieżek bez zmian. Zostało: wzorzec `/RF_ANT` → `RF` (`/rf/*` go nie łapie).

  | Klasa   | Ścieżka | Odstęp | Para (szer. / odstęp) | Wzorce                                                        |
  | ------- | ------- | ------ | --------------------- | ------------------------------------------------------------- |
  | `RF`    | 0,16    | 0,15   | —                     | `/RF_ANT`, `/rf/*`                                            |
  | `USB`   | 0,15    | 0,15   | 0,15 / 0,17           | `/USB_MCU_D*`                                                 |
  | `Power` | 0,5     | 0,15   | —                     | `/PMID`, `/SYS`, `/BAT_CELL`, `/VBUS_FILT`, `/VIN_LDO`, `/SW` |
  | `3V3`   | 0,4     | 0,15   | —                     | `+3V3`                                                        |
  | `VBUS`  | 0,8     | 0,15   | —                     | `/VBUS`                                                       |

   Odstęp `RF` celowo 0,15 mm, nie 0,30 — pin 1 U1 ma sąsiada +3V3 w rastrze 0,4 mm, a pady
   0201 CLCCL mają ~0,3 mm przerwy RF ↔ GND. Odstęp wylewki 0,30 mm daje osobna reguła:

## 8. Otwory, fiducjały, tuleja MTS-102 ☐

Na płytce jest 96 footprintów — dokładnie tyle, co symboli. Nie ma H1, H4, H5
ani fiducjałów 3 × F.Cu + 3 × B.Cu ([steps.md](steps.md) punkt 2, [005](005-pcb-to-production.md) §5).

SW16 używa `longfred:SW_MTS-102` (trzy pady THT, bez otworu). Otwór Ø 6,5 mm jest w osobnym
`SW_MTS-102_Hole`. Pozycja H5 z planu (lokalnie 94 / 17,5, czyli 116 / 41,5 w pliku) wypada
teraz na padach SW16 (118,5 / 41,5). Trzeba zdecydować, jak mocowana jest dźwignia:
tuleja przez PCB albo montaż w obudowie z przewodami do padów.

## 9–13. Ostrzeżenia

- [OK] **#9 Kwarc.** Y1 stoi w (61,6; 39,5). Pad 1 jest 5,8 mm od U1.38 (było 6,8 mm),
`Net-(C8-Pad1)` ma 9,9 mm (było 12,2 mm). Bliżej obudowa CLCCL nie puszcza.
- [OK] **#10 LDO.** U4 stoi w (52,47; 47,50), między J3 a C5. C5 jest 3,7 mm od U4.1
(ścieżka +3V3 0,6 mm), C4 2,3 mm od U4.4, a jego GND 2,4 mm od U4.2. Zasilanie z J3.2 do C4
idzie ścieżką 0,8 mm. Do dopilnowania przy strefach: macierz przelotek pod EP U4 (§3.3
[schematics.md](schematics.md)) omijająca pady SW10 na B.Cu.
- [OK] **#11 Reset.** C11 (53,6; 40,2) i R19 (53,6; 41,2) są 10,1 i 9,4 mm od U1.4
(było ~38 mm przy SW17). SW17 zostaje na lewej krawędzi. Bliżej pinu nie ma miejsca.
`/EN` ma nadal ~46 mm, w tym 39,5 mm po B.Cu ścieżką 0,15 mm.
- [OK] **#12 Strony montażu.** Zostaje tak, jak jest ułożone. U5 i rezystory przy nim (R22, R42) są na B.Cu, bo ekspander ma być przy przyciskach i nie ciągnąć tylu przelotek. J5 jest na F.Cu, blisko tych przycisków, z tego samego powodu. TP4 jest na B.Cu, bo przy U1 nie było miejsca. [001](001-requirements.md) §6 i [003](003-placement.md) §7 kładły elektronikę na F.Cu; ta decyzja je zastępuje.
- [OK] **#13 Odsprzęganie U1.** C6 2,9 mm (U1.5), C12 3,2 mm (U1.23), C17 2,3/3,3 mm (U1.40/37),
C5 3,2 mm (U1.2) — akceptowalne. ☐ C10 stoi w (68,7; 44,6), 4,8 mm od U1.28 (było 5,9 mm) — przysunąć do pasa x 65,1–67,5 przy pinie 28. [OK] C4 przy U4 (#10).

## 14–16. Drobne

- [OK] **#14 Obrys.** Wymiary zostają 119 × 35,2 mm (22–141 × 24–59,2). Skrócenie do 35 mm odrzucone. Narożniki mają promień 1 mm (łuki Edge.Cuts, stan z 10:54).
- ☐ **#15 BOM.** `check_bom_health`: brak MPN na U1–U6. Pola LCSC są tylko na U1, U3, U4, U5, U6
i SW1–SW14. SW1–SW14 mają C42416254, SBOM podaje C2886901. U5/U6 mają C47023, SBOM podaje
C506653 (MCP23017-E/SS). Uzupełnić z [002](002-sbom.md) §0 przed eksportem BOM.
Tytuł płytki i zmienne tekstowe (`BOARD_NAME`, `BOARD_REVISION`) są puste
([005](005-pcb-to-production.md) §2d).
- [OK] **#16 Parytet.** Footprint U4 to `Package_DFN_QFN:OnSemi_XDFN4-1EP_1.0x1.0mm_EP0.52x0.52mm` (skośne pady). Wartość J5 to `J_DISP`. Wartość SW17 to `Reset` na schemacie i na płytce (11:07 / 10:54).

Zgłoszenia Konnect uznane za fałszywe alarmy albo drobiazgi:

- `audit_decoupling`: brak kondensatora przy VBUS D1 — opcjonalne 100 nF, nie wymóg.
- `audit_power_rails`: brak bulk ≥ 10 µF na `VBUS_FILT` — C21 22 µF jest na PMID,
zgodnie z datasheetem SGM41511.
- `audit_manufacturing`: RT1 i RT2 0,99 mm od siebie.
- `score_placement`: J1 poza obrysem (patrz „Co jest poprawne”).

## Kolejność poprawek

Zgodnie z [steps.md](steps.md):

1. ◐ Schemat: [OK] etykiety `/VBUS`, `/VIN_LDO`, `/rf/ANT`, nazwy pary USB i wartość SW17 `Reset`; ☐
  pola LCSC/MPN.
2. ◐ Board Setup: [OK] stos JLC04161H-3313; [OK] klasy `USB`, `RF`, `Power`, `3V3`, `VBUS`
  (odstęp `Power`/`VBUS` 0,15 mm); ☐ wzorzec `/RF_ANT`.
3. ◐ Rozstawienie: [OK] CLCCL przy U1.1 i J4 zaraz za nim; [OK] U4 z C4 przy C5; [OK] L4 i kondensatory
  przy U3; [OK] Y1 i RC resetu przysunięte, ile się dało; ☐ decyzja o stronach U5 i J5;
   ☐ decyzja o odległości L4 od RF.
4. ☐ H1, H4, decyzja o H5/SW16, fiducjały.
5. ☐ Strefy In1 GND, In2 +3V3, wypełnienie.
6. ◐ Routing od nowa dla RF, USB i zasilania: [OK] geometria RF, węzeł SW, szerokość `/VBUS`,
  I2C, `/MCP_RST`, SPICLK, zworki TL3305C i para USB (długość zostaje, Full Speed);
   ☐ szerokość RF 0,16 mm,
   ☐ `/VIN_LDO` i `/VBUS_FILT`. [OK] CC2 i `/REGN`.
7. ☐ DRC do zera, wypełnienie stref, `validate_for_manufacturing`.

Przesuwanie elementów i trasowanie przez Konnect wymaga uruchomionego KiCad z włączonym IPC API.