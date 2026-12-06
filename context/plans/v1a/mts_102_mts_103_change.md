# Zmiana dźwigni kierunku: MTS-102 (ON-ON) → MTS-103 (ON-OFF-ON)

Data: 2026-11-10. Dotyczy płytki głównej [longfred-v1a](../longfred-v1a/longfred-v1a/) i płytki złącza
[connector](../longfred-v1a/connector/connector/).

## Cel

Dźwignia kierunku dostaje trzecią, środkową pozycję. Środek zatrzymuje pojazd. Logika STOP jest
w firmware. Płytka była gotowa do produkcji, więc zmiana miała ruszyć jak najmniej miedzi.

## Część

| | Było | Jest |
|---|---|---|
| Przełącznik | MTS-102, SPDT ON-ON | **MTS-103, SPDT ON-OFF-ON** |
| Korpus, blaszki, tuleja | 3 blaszki, raster 4,7 mm, tuleja 1/4″ | bez zmian |
| Footprint na płytce złącza | `connector:SW_MTS-102_Solder` | bez zmian |
| Otwór tulei H5 | NPTH Ø 6,5 | bez zmian |
| Źródło | Allegro 18602795823 / Superelektronika K416 | [AVT MTS-103](https://sklep.avt.pl/pl/products/przelacznik-on-off-on-spdt-3p-pojedynczy-mts-103-164856.html) |

Seria MTS ma wersje z gwintem 1/4″-40 i M6×0,75. Przy zakupie sprawdzić gwint i przymierzyć blaszki do
padów płytki złącza (otwory 1,3 × 2,8 mm), tak jak dla MTS-102 w [review-5.md](review-5.md) punkt 12.

## Dlaczego dwie linie, a nie jedna

Przed zmianą J8 dawał ekspanderowi jedną linię: COM dźwigni na U6.18 (P15), jedno ramię na GND,
drugie wolne. Jedno wejście cyfrowe ze stałym pull-upem 100 kΩ rozróżnia tylko dwa stany. Środek
i wolne ramię dawałyby ten sam poziom wysoki. TCA9555 nie ma wyłączanego pull-upu ani ADC, więc trzeci
stan wymaga drugiego wejścia.

Drugie wejście to **U6.19 (P16)**, wolny pin tuż obok P15. Rezystor nie jest potrzebny: TCA9555PWR ma
wewnętrzny pull-up 100 kΩ na każdym I/O.

## Połączenie

COM dźwigni idzie na masę, oba ramiona na wejścia ekspandera.

| J8 (obie płytki) | Pad MTS-103 | Płytka główna | Sieć na płytce głównej | Sieć na płytce złącza |
|---|---|---|---|---|
| 1 | 1, ramię „przód” | U6.19 P16 | `/mcp-ui/DIR_FWD` | `/DIR_FWD` |
| 2 | 2, COM | GND | `GND` | `/DIR_COM` |
| 3 | 3, ramię „tył” | U6.18 P15 | `/mcp-ui/DIR_REV` | `/DIR_REV` |

Kabel między płytkami jest **prosty, 1:1**. Pad 2 dźwigni jest nadal fizycznym COM.

Ramię „przód” to to samo ramię, które przed zmianą szło na GND i dawało Forward.

| Pozycja dźwigni | P16 (`DIR_FWD`) | P15 (`DIR_REV`) | Znaczenie |
|---|---|---|---|
| przód | L | H | jazda do przodu |
| środek | H | H | **STOP** |
| tył | H | L | jazda do tyłu |
| — | L | L | nie powinno wystąpić; traktować jak STOP |

## Płytka główna — schemat (`mcp-ui.kicad_sch`)

- J8: symbol `Switch:SW_SPDT` → **`Switch:SW_SPDT_MSM`** (SPDT z pozycją środkową OFF). UUID symbolu
  zachowany, więc powiązanie z footprintem na PCB się nie zmieniło. Footprint dalej
  `PinHeader_1x03_P2.54mm_Vertical`, Value `DIR`, DNP i poza BOM jak wcześniej.
- J8 obrócony i przesunięty obok U6 (106,68; 57,15), żeby przewody szły bez krzyżowań. Napis
  „Direction switch (ON-OFF-ON)” przeniesiony razem z nim.
- Połączenia: J8.2 → GND (`#PWR01`), J8.1 → U6 P16, J8.3 → U6 P15. Etykiety lokalne `DIR_FWD` i `DIR_REV`.
  Sieć `Net-(J8-B)` (dawny `/SW_DIR`) nie istnieje.
- Usunięte znaczniki no-connect z J8.3 i U6 P16.
- `#FLG02` (PWR_FLAG na GND) przeniesiony na nowy punkt masy przy J8.2. Stary symbol masy przy J8.1
  usunięty.
- Pola J8: `MPN` = MTS-103, `Description` i `Wiring` przepisane, `Datasheet` wyczyszczony (wskazywał
  stronę MTS-102). Pole `Wiring` przy U6 opisuje P15 i P16.

Uwaga do edycji przez Konnect: `add_power_symbol` wybrał numer `#PWR03` wolny tylko na tym arkuszu,
a `#PWR03` był już na `mcp-buttons`. KiCad potraktował duplikat jak brak numeracji i zablokował
aktualizację PCB. Poprawione na `#PWR01`. Przy kolejnych zmianach sprawdzać numery `#PWR` w całym projekcie.

ERC po zmianie: 0 błędów. Ostrzeżenia bez zmian: `lib_symbol_issues` U1, U3, U4 i wykluczone
`lib_symbol_mismatch` U3.

## Płytka główna — PCB

Zaktualizowana ze schematu i poprowadzona (zapis 2026-11-10 09:42). Tylko F.Cu przy U6 i J8:

- `DIR_REV`: U6.18 → (94,66; 46,63) → (100,95; 46,63) → J8.3 (101,5; 47,18).
- `DIR_FWD`: U6.19 → (97,42; 46,18) → J8.1 (101,5; 42,10).
- J8.2 jest na GND przez wylewki (In1 i strefy GND na F.Cu/B.Cu), bez osobnej ścieżki.
- B.Cu, In1, In2 i reszta płytki bez zmian.

DRC (`kicad-cli`, przelanie stref, wszystkie poziomy, parytet ze schematem): **0 naruszeń,
0 niepołączonych padów, 0 błędów parytetu**.

Kosmetyka, nieobowiązkowo: na B.Cu został odcinek (101,5; 41,5)–(101,5; 42,1) po dawnym połączeniu
J8.1 z GND, teraz w sieci `DIR_FWD`. Leży w całości w padzie J8.1 i nie jest zgłaszany przez DRC.
Można go usunąć.

Gerbery w `build/` są sprzed zmiany. Przed zamówieniem wyeksportować je ponownie.

## Płytka złącza — schemat (`connector.kicad_sch`)

- H3: symbol `Switch:SW_SPDT` → **`Switch:SW_SPDT_MSM`**, Value **MTS-103**, dodane pola `MPN`
  i `Wiring`, nowy `Description`. Footprint `connector:SW_MTS-102_Solder` bez zmian.
- Połączenia H3 ↔ J8 bez zmian (1↔1, 2↔2, 3↔3). Dodane etykiety `DIR_FWD`, `DIR_COM`, `DIR_REV`, bo
  nowy symbol ma inne nazwy pinów i automatyczne nazwy sieci zmieniłyby się na `Net-(H3-3)` itd.

ERC po zmianie: 0 naruszeń.

## Płytka złącza — PCB

**Do zrobienia:** „Update PCB from Schematic”. Zmienią się tylko nazwy sieci
(`Net-(H3-A/B/C)` → `/DIR_FWD`, `/DIR_COM`, `/DIR_REV`). Miedź, footprinty i Gerbery bez zmian.

## Firmware — do zrobienia

Dziś `direction_value` w `longfred/crates/firmware/src/input/expander.rs` czyta jeden bit portu A
MCP23017. Firmware i tak trzeba przepisać na TCA9555 ([review-6.md](review-6.md) punkt 8). Przy tej
okazji:

- Czytać U6 (0x21), port 1: bit 6 (P16) = `DIR_FWD`, bit 5 (P15) = `DIR_REV`, active-low.
- Środek (oba wysokie) i stan zabroniony (oba niskie) → STOP.
- Przy przestawieniu z przodu na tył dźwignia przechodzi fizycznie przez środek, więc pojawi się krótki
  STOP. Debounce go wygładzi, a zachowanie i tak jest poprawne.
- P16 zmienia stan, więc wyzwala INT jak każde inne wejście. Nie trzeba nic konfigurować.

## Rozważone i odrzucone

| Wariant | Dlaczego nie |
|---|---|
| Jedna linia, ramię 3 na +3V3 | Środek i ramię 3 dają ten sam poziom wysoki |
| Jedna linia z RC i pomiarem czasu | Działa tylko z dużym C i pomiarem przez I2C. Kruche, nie warto |
| Płytka główna: J8.1 = GND, J8.2 = P16, J8.3 = P15; kabel skrzyżowany 1↔2, żeby COM trafił na GND | Na płytce głównej podobna ilość pracy, a kabel przestaje być 1:1 i łatwo go złożyć źle |
| Jak wyżej, ale zamiana ścieżek H3 ↔ J8 na płytce złącza zamiast krzyżowania kabla | Krzyżowanie na 2 warstwach, zmiana miedzi na drugiej gotowej płytce |

Przyjęty wariant (COM na J8.2 = GND) zmienia miedź tylko na płytce głównej, przy U6 i J8, a płytka
złącza i kabel zostają bez zmian.

## Zaktualizowane dokumenty

- [001-requirements.md](001-requirements.md): H5, tabela wiFred (SW216), §4.2, wolne piny U6 w §4.3.
- [002-sbom.md](002-sbom.md): opis off-board, symbol J8, wolne piny U6, wiersz J8, wiersz dźwigni
  i źródło, otwór H5, podział zamówienia.
- [004-schematic.md](004-schematic.md): mapa portu A U6, bity 5 i 6.
- [005-pcb-to-production.md](005-pcb-to-production.md): przegląd i §1c.
- [b2-tca9555.md](b2-tca9555.md): sekcja U6, tabela, opis pozycji, wolne piny.
- [components.md](components.md): H5, U6, J8, nowa sekcja płytki złącza, tabela off-board.
- [schematics.md](schematics.md): tabela symboli, mechanika, liczba wejść (21), §10.
- [steps.md](steps.md): krok 2.

Przeglądy `review*.md` zostają bez zmian, bo opisują stan z dnia przeglądu. W [review-6.md](review-6.md)
opis U6 („P15 = `Net-(J8-B)`… P16 wolne”) jest od tej zmiany nieaktualny.
