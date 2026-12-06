---
name: longfred-v1a PCB do produkcji
overview: "Doprowadzenie PCB longfred-v1a (119x35 mm, 4 warstwy, ESP32-C6 + u.FL, SGM41511/NCV8177, 2x MCP23017, ekspandery, ekran, EC11, MTS-103, rocker) do stanu gotowego do wydruku JLCPCB i przygotowanie do certyfikacji RED/RoHS."
todos:
  - id: e1
    content: "Etap 1: Kolizje i placement review - J5 vs TP1-TP3, grupowanie, otwory montazowe (user)"
    status: pending
  - id: e2
    content: "Etap 2: Board Setup GUI - stackup In1=GND/In2=PWR, ENIG, predefined track/via, tytul PCB (user)"
    status: pending
  - id: e3
    content: "Etap 3: Strefy miedzi - GND pour F.Cu/B.Cu/In1.Cu, +3V3 pour In2.Cu, RF keepout (Konnect)"
    status: pending
  - id: e4
    content: "Etap 4: Routing - fix vias, route unrouted nets, FreeRouting, manual USB/RF/power/I2C/SPI (Konnect + user)"
    status: pending
  - id: e5
    content: "Etap 5: Fiducialy FP1-FP3 i otwory montazowe (Konnect)"
    status: pending
  - id: e6
    content: "Etap 6: DRC = 0 - fix_connectivity, validate, iteracja az 0 bledow (Konnect)"
    status: pending
  - id: e7
    content: "Etap 7: BOM+LCSC, THT decision, Gerber+drill+CPL, validate_for_manufacturing, 3D (Konnect + user)"
    status: pending
  - id: e8
    content: "Etap 8: RED/RoHS - RoHS BOM, ENIG, antena z gain, lab zewnetrzny, dokumentacja"
    status: pending
isProject: false
---

# longfred-v1a - PCB do produkcji i RED/RoHS

## Cel i DoD

Doprowadzenie PCB `longfred-v1a` do stanu gotowego do zamowienia w JLCPCB (Gerber + drill + BOM + CPL, DRC=0) oraz przygotowanie dokumentacji do certyfikacji RED (2014/53/EU) i RoHS.

**DoD:** DRC=0, ERC=0, BOM z LCSC, Gerber+drill+CPL wyeksportowane, `validate_for_manufacturing` passed, stackup z plaszczyznami GND/PWR, fiducialy umieszczone, dokumentacja RoHS/RED gotowa.

## Bramka schematu — zamknięta

Zmiany z [review.md](review.md) (SGM41511, PicoBlade, SSOP-28, USB4105 na F.Cu, joystick SHOU HAN, kołyska na `SYS → VIN_LDO`) są w schemacie `longfred-v1a`. ERC tego arkusza jest czysty. Nie otwierać `longfred-v1.kicad_pcb`.

**Przed strefami miedzi (placement #26):** U3, L4, kondensatory przy U3 i J2 idą w **+X od U1**. Nie ruszać U1 ani u.FL. USB D+/D− nie prowadzić pod L4.

Następny krok: Board Setup, potem *Update PCB from Schematic* na `longfred-v1a`. Płytka jest pusta, starych ścieżek nie ma.

## Stan aktualny

- **Projekt:** `longfred-v1a/longfred-v1a/longfred-v1a.kicad_pcb` — plik pusty, bez obrysu i bez footprintów.
- **Schemat:** `longfred-v1a.kicad_sch` plus arkusz hierarchiczny `rf.kicad_sch`. ERC bez błędów.
- **Stackup, strefy, fiducjały, routing:** jeszcze nie na tej płytce. Ustawić w Board Setup: 4 warstwy, 1,6 mm, In1 masa, In2 zasilanie, ENIG.
- **Joystick:** SMD SHOU HAN na licu, footprint odbity na B.Cu. USB4105 zostaje na F.Cu.

## Wymaganie wstepne (user)

1. Otworzyc `longfred-hardware/longfred-v1a/longfred-v1a/longfred-v1a.kicad_pcb` w KiCad
2. Potwierdzic ze Konnect IPC wskazuje longfred-v1a (`get_board_info`)

---

## Etap 1 - Kolizje i placement (user wykonuje ruchy)

### 1a. J5 vs TP1-TP3 — brak kolizji (blad audytu, wycofane)

J5 origin (50.43, 2.5), rot -90. Pady THT ida w **-X**: pad 1 (GND) 50.43 → pad 10 (EPD_BUSY) 27.57, wszystkie y=2.5. Courtyard konczy sie ok. x=52.2.

TP1/TP2/TP3: 59.2 / 62.0 / 64.8 (y=2.5). Sa **na prawo** od pinu 1, poza courtyard. Luz pad-pad pad 1 J5 vs TP1 ≈ 7.2 mm. Nie przesuwac.

### 1b. Grupowanie — konkretne ruchy (user, krotsze sciezki)

> **Uwaga metodyczna.** *KiCad Like a Pro* rozstawia kondensatory **luzno**, grupuje R z R
> i C z C, i przenosi uklady na spod — wszystko dla montazu **recznego**
> (`knowledge-sources/kicad-like-a-pro/04-esp32-clone.md:452`). To jest wprost sprzeczne
> z ciasnym odsprzeganiem przy QFN. `longfred-v1` idzie na montaz JLCPCB, wiec
> **obowiazuje odsprzeganie, nie wygoda lutownicy** — nie przenosic tej reguly z ksiazki.

Nie ruszac: J1, J4, J5, U1, U5, U6, SW1–SW16, J6, H1/H4/H5, TP1–TP3. U1 nie obracac — pin 1 RF juz patrzy na u.FL.

**Ruszac (gate #26):** U3, L4, komplety C przy U3, J2 — w **+X od U1**, z dala od u.FL.
USB D+/D− nie prowadzic pod L4. [review.md](review.md) §26.

Strony U1 (32, 19.5): lewo RF/EN/enkoder, dol I2C/USB, prawo QSPI/UART, gora EPD/XTAL.

Kolejnosc w tabeli: [current.md](current.md) (Y1+C7+C8, C6/C11, C1–C5, USB 22 Ω, QSPI 0 Ω, EN).

### 1c. Otwory montazowe — decyzja

**Zostawiamy H1 + H4 + H5.** H2/H3 nie dodajemy. H1 (14, 3), H4 (110.7, 30.5), H5 tuleja MTS-103 (94, 17.5).

---

## Etap 2 - Board Setup GUI (user, instrukcja krok po kroku)

### 2a. Layer stackup (KRYTYCZNE dla RED/RF)

File -> Board Setup -> Physical Stackup. Ustawic In1.Cu = GND plane (ciagla), In2.Cu = PWR (+3V3) + GND. Konnect `add_layer` psuje plik - musi byc GUI.

**Przypiac dielektryki, nie tylko liczbe warstw.** Etap 4 wymaga linii 50 Ω (RF) i 90 Ω
(USB), a bez grubosci prepregu F.Cu→In1.Cu szerokosc sciezki jest **niezdefiniowana**.
Wybrac konkretny stos JLCPCB (np. **JLC04161H-7628**: prepreg 0,2 mm F→In1, rdzen 1,2 mm)
i z niego policzyc szerokosci w KiCad **Calculator Tools → Transmission Lines**, zanim
zacznie sie routing RF. Patrz [review.md](review.md) §11.

### 2b. Wykonczenie

ENIG (Electroless Nickel Immersion Gold). Wymagane dla USB-C goldfingers i u.FL.

### 2c. Predefined track/via

Track: 0.2, 0.25, 0.3 (sygnal), 0.5 (power), 0.8 (VBUS). Via: O0.6/0.3 (sygnal), O0.8/0.4 (power).

### 2d. Tytul PCB

Text Variables: BOARD_NAME=longfred-v1, BOARD_REVISION=1.0, COMPANY=(user).

---

## Etap 3 - Strefy miedzi (Konnect)

- **GND pour:** `add_zone` na F.Cu, B.Cu, In1.Cu - solid, net GND, keepout 0.5 mm od Edge.Cuts
- **+3V3 pour:** `add_zone` na In2.Cu - net +3V3
- **RF keepout:** **rule area (mechaniczny), NIE no-fill.** Wokol u.FL zabronic obcych
  footprintow, sciezek i przelotek obcych sieci — ale **masa zostaje**. Przy u.FL antena
  jest poza plytka, a linia 50 Ω wymaga ciaglej plaszczyzny odniesienia; wyciecie GND
  rozjedzie impedancje. Reguła „no GND under antenna” dotyczy anteny PCB/modulowej, nie
  zlacza koncentrycznego. Dodatkowo **via fencing** wzdluz linii RF. Patrz
  [review.md](review.md) §2.
- **Wyspy cieplne:** EPAD U4 (NCV8177) na plaszczyzne GND przez macierz przelotek —
  θ_JA XDFN4 = 223 °C/W. Po zmianie U3 na SGM41511 wejscie LDO idzie z `SYS` (3,6–4,2 V),
  wiec Tj przy 350 mA to 63–110 °C i ten budzet przestaje byc krytyczny, ale
  macierz przelotek zostaje. EPAD U3 (TQFN-4×4-24L, θ_JA = 37 °C/W) rowniez na GND przez
  macierz przelotek. Patrz [review.md](review.md) §4, §9, §18.

### 3a. Sekcja przetwornicy — wymogi EMC (KRYTYCZNE, RED art. 3.1(b))

SGM41511 przelacza z **1,5 MHz** na tej samej plytce co radio 2,4 GHz. AoE ostrzega wprost,
ze „czesc tych wysokoczestotliwosciowych smieci przetrwa nawet najstaranniejsze filtrowanie"
(`07-voltage-regulators.md:221-227`). Architektura odpowiada na to kaskada **buck + LDO** —
radio widzi wyjscie NCV8177, nie wezel SW — ale layout musi to wesprzec:

1. **Petla wejsciowa jak najmniejsza.** C_PMID miedzy PMID a GND **bezposrednio przy ukladzie,
   bez przelotek**, najmniejsza dostepna obudowa (wymog datasheetu, Layout Guidelines).
2. **Wezel SW minimalnej powierzchni.** Dlawik L4 tuz przy pinach 19/20. Sciezka szeroka
   (niesie prad ladowania), ale **krotka** — kazdy dodatkowy mm² to pojemnosc pasozytnicza
   sprzegajaca sie w sasiednie tory.
3. **Dlawik ekranowany.** Nieekranowany rozsiewa pole magnetyczne w plaszczyzne GND.
4. **U3 + L4 na przeciwnym koncu plytki niz u.FL.** u.FL lezy na (19,5; 5,5) — sekcja
   przetwornicy ma isc w strone rosnacego X, mozliwie daleko.
5. **Wezel SW nie moze biec w poblizu:** `/VBAT_ADC`, linii CC1/CC2 (nowe tory analogowe
   do GPIO3/GPIO5), kwarcu Y1 ani linii RF. Zadnego routingu tych sygnalow pod L4.
6. **GND wyjsciowego C_SYS** tak blisko pinu GND ukladu i GND C_PMID jak sie da, **bez
   przelotek** (wymog datasheetu).
7. **Petla ladowania J2 → U3** krotka — ogniwo i zlacze po tej samej stronie co U3.

---

## Etap 4 - Routing (Konnect + user)

- **Fix vias (Konnect):** usunac 17 vias O0.5, zastapic O0.6/0.3. Usunac duplikaty stacked vias
- **Route unrouted (Konnect):** `batch_connect_pins` / `fix_connectivity` dla 12+ nets
- **FreeRouting (Konnect):** `route_specctra_dsn` + `check_freerouting`
- **Manual krytyczny (user GUI):** USB diff pair 90 ohm, RF CLCCL+u.FL 50 ohm (szerokosc z
  przypietego stackupu, Etap 2a), power 0.5-0.8 mm, I2C **2.2k** pull-up, SPI/EPD length
  match, QSPI 0 ohm, decoupling via do GND
- **Petla ogniwa:** `/BAT_CELL` i `/VBAT` prowadzic jako ciasna pare z GND. J2 (5.5, 31)
  i J3 (80.5, 30) sa po przeciwnych stronach plytki, wiec petla jest duza i lezy blisko RF.
  Prad ladowania idzie tylko J2→U3 (~14 mm), bo `U3.BAT` jest **przed** kolyska — przez
  kolyske idzie sam prad systemu. Patrz [review.md](review.md) §1 i §10.
  **J12** (goldpin 1×3, DNP) stawiac przy J2. J2 jest na F.Cu, (26.5, 52.9). Pin 1
  (kwadratowy pad) = plus, jak przy PicoBlade. Mostek plusa krotki; J12 nie wydluza petli ladowania.
- **C5 (10 µF) fizycznie przy pinach zasilania U1**, nie przy LDO. Przy skoku 350 mA
  (Wi-Fi TX) liczy sie lokalny zbiornik ladunku, a U4 i U1 sa ~8 mm od siebie.

---

## Etap 5 - Fiducialy i otwory (Konnect)

- **FP1-FP3:** O1.0 mm fiducial na F.Cu. Pozycje: (5,5), (114,5), (5,30)
- **FP4-FP6:** te same pozycje lustrzane na B.Cu (dwustronne SMT, [review.md](review.md) §27)
- **H2/H3:** nie dodajemy (decyzja Etap 1)

---

## Etap 6 - DRC = 0 (Konnect)

`fix_connectivity`, `validate_wire_connections`, `validate_component_connections`. Iteracyjnie DRC -> fix -> DRC az 0 bledow.

---

## Etap 7 - BOM i produkcja (Konnect + user)

- **LCSC:** uzupelnic pola w schemacie. Sprawdzic `search_jlcpcb_parts`.
  J1 to GCT USB4105-GF-A-120 (C5184243) na F.Cu, czoło równo z lewą krawędzią ([review.md](review.md) §23). MCP23017-E/SS to **C506653**.
- **THT:** decyzja ktore THT ida do JLCPCB assembly vs reczny montaz
- **Export:** Gerber + drill + CPL, `validate_for_manufacturing`
- **3D:** STEP export

---

## Etap 8 - RED/RoHS (przygotowanie)

- **RoHS BOM:** wszystkie czesci z deklaracja RoHS (SGM41511, NCV8177, MCP23017, ESP32-C6, passives)
- **ENIG:** potwierdzone w Etapie 2b
- **Antena:** Airgain N2420, zysk szczytowy 3,3 dBi, złącze U.FL na J4. Specyfikacja i skutki dla EN 300 328: [002-sbom.md](002-sbom.md) §6.1. Goły ESP32-C6 = pełne testy RED (lab zewnętrzny), antena nie daje aprobaty modułowej
- **Art. 3.1(a) — bezpieczenstwo ogniwa (IEC 62368-1 Annex M):** dowodem jest okno ladowania
  **0–45 °C egzekwowane sprzetowo** przez pin TS + JEITA (RT1 = 9,31 kΩ, RT2 = 442 kΩ).
  Do dossier: karta ogniwa z zakresem temperatur, certyfikat **IEC 62133-2** ogniwa,
  potwierdzenie typu termistora, zrzut konfiguracji rejestrow U3.
- **Art. 3.1(a) — temperatura dotykowa (EN IEC 62368-1, Tab. 38):** pomiar obudowy przy
  0,9C + aktywne Wi-Fi, 30 min. Limity dla czesci trzymanych w dloni ok. 48 °C metal /
  60 °C plastik — **potwierdzic w aktualnym wydaniu normy**. Termoregulacja U3 ustawiona
  na **80 °C**, nie 120 °C, wlasnie z tego powodu.
- **Art. 3.1(b) — EMC (EN 301 489-1/-17):** sekcja przetwornicy 1,5 MHz jest nowym zrodlem
  zaburzen wzgledem poprzedniej rewizji. Wymogi layoutu w Etapie 3a; przy pomiarach
  przedcertyfikacyjnych sprawdzic emisje promieniowane **ponizej 1 GHz** ze szczegolna uwaga
  oraz **RSSI na USB vs bateria podczas CC** ([review.md](review.md) §28). Jesli roznica
  > 2–3 dB — ferryt + C na `/VIN_LDO`.
- **Dokumentacja:** `longfred/docs/hardware/longfred-v1.md` - BOM, test plan, provisioning

---

## Pliki

- PCB: `longfred-hardware/longfred-v1a/longfred-v1a/longfred-v1a.kicad_pcb`
- Schemat: `longfred-hardware/longfred-v1a/longfred-v1a/longfred-v1a.kicad_sch`
- Plany: `longfred-hardware/plans/001-004-*.md`
- Komponenty: `longfred/docs/components.md`
- Firmware: `longfred/crates/firmware/src/board/variants/longfred_v1.rs`

## Ograniczenia

- Wszystkie zapisy KiCad przez Konnect MCP (`user-kicad`), nigdy edycja `*.kicad_*` jako tekst
- `add_layer` psuje S-expr - stackup tylko GUI
- Konnect odmawia footprints z `unlocked` (KiCad 10) - workaround: `create_footprint`
- User chce optymalne sciezki; ruchy elementow wykonuje user po sugestiach
