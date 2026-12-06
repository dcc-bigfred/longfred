# 10×10×9-6P WX

Joystick pięciokierunkowy, korpus 10 × 10 mm, wysokość 9 mm, sześć wyprowadzeń, lutowanie pionowe SMT. Na longfred-v1a to **J6**.

Producent: SHOU HAN (首韩, Shenzhen). Numer na tabliczce rysunku: **10×10×9-6P WX**. LCSC: [C2858290](https://www.lcsc.com/product-detail/C2858290.html).

- Rysunek i specyfikacja z PDF przy C2858290, siedem stron. Wymagania techniczne są w tekście arkusza, obrys w rysunku.

Ta nota jest z 15 listopada 2026. Opisy pinów uzupełnione 21 listopada 2026. Rozkład pinów poprawiony 5 grudnia 2026, po sprawdzeniu na zmontowanych płytkach v1a.

## Co z tego wynika dla pilota

Pięć kierunków i wspólny. Każdy styk jest chwilowy i sam się rozłącza: wychylenie albo wciśnięcie zwiera swój pin z pinem 4.

Na rysunku obwodu wspólny jest opisany jako Public. Numery pinów z rysunku obwodu (电路图):

| Pin | Oznaczenie | Kierunek |
| --- | --- | --- |
| 1 | F3 | Wychylenie w stronę krawędzi przy pinach 1 i 6 |
| 2 | F2 | Wychylenie w stronę rzędu pinów 1–2–3 |
| 3 | F4 | Wychylenie w stronę krawędzi przy pinach 3 i 4 |
| 4 | Public | Wspólny |
| 5 | F5 | Wychylenie w stronę rzędu pinów 6–5–4 |
| 6 | F1 | Wciśnięcie trzpienia w osi |

Na rzucie z góry F3 jest przy górnej krawędzi (tej bez rzędu pinów), F4 przy dolnej, F2 przy lewym rzędzie, F5 przy prawym. F1 nie jest na boku: na widoku bocznym opis jest nad trzpieniem.

## Rozkład pinów (sprawdzony na płytce 2026-12-05)

Widok od góry, od strony trzpienia. Tak rysuje się footprint w KiCad. Arkusz obrócony tak, że pin 1 jest w lewym górnym rogu:

```
  1  F3                    6  F1

  2  F2                    5  F5
            o         o
  3  F4                    4  Public
```

- Lewa kolumna to piny 1, 2, 3 od góry, prawa to 6, 5, 4. Kolumny są 11,8 mm od siebie.
- Piny 1 i 3 są 3,25 mm od środka. Pin 2 jest przesunięty o 0,45 mm od środka w stronę pinu 3, tak samo pin 5 w stronę pinu 4. Otwory ustalające leżą po tej samej stronie, 2,2 mm od środka, w rozstawie 4,40 mm.
- Tak wygląda rysunek „印制板安装孔” na stronie 6 PDF, czytany wprost. Rysunek nie ma podpisu widoku, ale jest poprawny jako widok od góry. **Nie odbijać go.** Odbity rysunek daje dokładnie błąd z v1a.

### Błąd footprintu na v1a

Footprint `longfred:SW_5way_SH_10x10x9-6P` do 5 grudnia 2026 miał numerację padów w lustrzanym odbiciu: pin 1 na +Y lewej kolumny, otwory na y = −2,2. Na płytkach v1a (zamówienie JLC 13649432A) zamienione są kolumny: pad 1↔6, 2↔5, 3↔4.

Skąd odbicie [WNIOSEK z geometrii]: stary footprint to ten rysunek przepisany z osią Y w górę. „Pin 1 u góry” wpisano jako +Y, a w KiCad oś Y rośnie w dół. Rozkład wyszedł odbity góra–dół, czyli po obrocie o 180° z zamienionymi kolumnami. Na którym kroku to się stało (biblioteka EasyEDA czy przepisanie), nie da się już ustalić.

Dlaczego nikt tego nie złapał:

- Układ padów jest symetryczny względem osi między kolumnami (kolumny x = ±5,9, otwory x = ±2,2). Odbita część pasuje mechanicznie i lutuje się bez śladu.
- Kontrola orientacji w JLC po kropce pinu 1 łapie obrót, nie łapie lustra.
- Przegląd [review-10](../../plans/v1a/review-10-pre-order.md) uznał rozkład padów za zgodny z rysunkiem.

Jak sprawdzone (2026-12-05): firmware z sondą na U6 na zmontowanej płytce v1a. Wspólny (pin 4 Public) jest na padzie 3 PCB, sieć `/mcp-ui/JOY_D` (U6.P11). Styk F4 jest na padzie 4 (GND). Po przemapowaniu wszystkich pięciu styków w firmware działa każde wychylenie i wciśnięcie.

| Pad PCB v1a (stary numer) | Sieć na v1a | Styk faktycznie na padzie | Pin z karty = nowy numer padu |
| --- | --- | --- | --- |
| 1 | `/mcp-ui/JOY_U` (U6.P10) | F1, wciśnięcie | 6 |
| 2 | `/mcp-ui/JOY_L` (U6.P12) | F5 | 5 |
| 3 | `/mcp-ui/JOY_D` (U6.P11) | Public, wspólny | 4 |
| 4 | GND | F4 | 3 |
| 5 | `/mcp-ui/JOY_R` (U6.P13) | F2 | 2 |
| 6 | `/mcp-ui/JOY_OK` (U6.P14) | F3 | 1 |

Co z tego zostaje:

- **Footprint w bibliotece jest poprawiony** (`boards/common/footprints.pretty`, 2026-12-05): numery padów 1↔6, 2↔5, 3↔4, geometria bez zmian. Kropka pinu 1 na sitodruku i ścięty róg na F.Fab są teraz przy prawej kolumnie, obok nowego padu 1.
- Płytki v1a już wyprodukowane mają J6 odbity. Firmware to obchodzi: `LONGFRED_V1A_TCA9555` z `PinFn::Common`. Wspólny siedzi na linii portu, a F4 na masie.
- v1b z poprawionym footprintem nie potrzebuje obejścia, ale wymaga przeprowadzenia ścieżek J6 na nowo. Szczegóły: [v1b/002-changes.md](../../plans/v1b/002-changes.md) §6.4.

Zwarcie kierunku do wspólnego. Na płytce wspólny idzie na masę, a kierunki na porty U6. Mapa, który pin rysunku jest którym kierunkiem w firmware, jest przy symbolu `SW_5way_SH_10x10x9-6P`, nie w tej karcie.

Siła środka to 260 ± 70 gf, boków 160 ± 60 gf. Skok środka 0,15 ± 0,1 mm, boków 0,2 ± 0,1 mm. To jest krótki skok, pod kciuk na licu.

## Specyfikacja

Z listy wymagań na arkuszu i z punktu 1.2 / 1.3 warunków środowiskowych.

| Wielkość | Wartość |
| --- | --- |
| Napięcie i prąd | 12 V DC, 50 mA |
| Rezystancja styku | 100 mΩ maks. |
| Rezystancja izolacji | 100 MΩ min |
| Wytrzymałość | 250 V AC, 50 Hz |
| Żywotność | minimum 50 000 cykli |
| Praca | −20 °C do +70 °C |
| Składowanie | −30 °C do +80 °C |
| Korpus | 10 × 10 × 9 mm, z nazwy modelu na tabliczce |
| Pokrywa | stal nierdzewna |
| Przycisk i trzonek | PA9T, czarny |
| Sprężyna | stal nierdzewna, srebro |
| Styki w podstawie | brąz fosforowy, srebro |
| Podstawa | PA9T |

50 mA przy 12 V to parametr styku. Linie idą w port ekspandera z pull-upem 100 kΩ, prąd zwarcia jest mikroamperowy.

Lutowanie z arkusza: szczyt 260 °C na miedzi PCB w ciągu 20 s po wejściu w strefę grzania, podgrzew do 180 °C. Po położeniu na płytkę nie prowadzić już fali, bo topnik wchodzi w mechanizm. Nie naciskać trzpienia przy montażu, tylko korpus.
