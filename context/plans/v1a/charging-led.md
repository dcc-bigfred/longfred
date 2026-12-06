# Dioda ładowania — L-115WEGW na podarkuszu charging-led

Dwukolorowa dioda stanu ładowania obok istniejącej D2. Układ jest na podarkuszu `charging-led.kicad_sch` i na płytce longfred-v1a, strona bottom, w rogu przy złączu baterii. D2 (0402, anoda na `/REGN`, katoda przez R6 na `/STAT`) zostaje.

Zachowanie, jak przy D2 w [components.md](components.md): STAT układu U3 (SGM41511) jest open-drain. Niski = ładowanie, Hi-Z = koniec albo brak USB, miganie 1 Hz = błąd. Anody wiszą na `/REGN` (~4,65 V, jest tylko gdy jest USB), więc dioda działa przy otwartej kołysce. Brak USB gasi oba kolory, bo `/REGN` opada.

| Stan | `/STAT` | D3 | D2 |
|------|---------|----|----|
| Ładowanie | niski | czerwona | świeci |
| Koniec, USB jest | Hi-Z, podciągnięte do `/REGN` przez R49 | zielona | zgaszona |
| Brak USB | — | zgaszona | zgaszona |
| Błąd | miganie 1 Hz | kolory na zmianę | miga |

Prąd diody jest ten sam rząd co D2. Przy `/REGN` 4,65 V, Vce(sat) około 0,25 V i R = 2,2 kΩ: czerwona (Vf 2,0 V) około 1,1 mA, zielona (Vf 2,2 V) około 1,0 mA. Karta L-115WEGW podaje jasność przy 20 mA (40 mcd czerwona, 35 mcd zielona); tu dioda jest wskaźnikiem, nie latarką. Soczewka jest biała, dyfuzyjna, kąt 60°.

## 1. Podłączenie

Trzy piny podarkusza wchodzą w sieci głównego arkusza:

| Pin podarkusza | Dokąd na arkuszu głównym |
|----------------|--------------------------|
| `STAT` | U3 pin 4 oraz R6 pin 1. Odczep przed R6. Katoda D2 (R6 pin 2) to osobna sieć |
| `REGN` | U3 pin 22, ta sama sieć co anoda D2, C23, R36 i RT1 |
| `GND` | masa |

Na podarkuszu, pinout z rysunku karty Kingbright L-115WEGW (rev. V.7): pin 1 = anoda czerwona, pin 2 = wspólna katoda, pin 3 = anoda zielona. Symbol to `Device:LED_Dual_AKA`. `Device:LED_Dual_KAK` ma wspólną anodę i do tego footprintu nie pasuje.

| Element | Pin | Sieć |
|---------|-----|------|
| Q2 BC857B | E | `/REGN` |
| Q2 | B | R48 10 kΩ → `/STAT` |
| Q2 | C | R46 2,2 kΩ → D3 pin 1 (czerwona) |
| Q3 BC857B | E | `/REGN` |
| Q3 | B | R50 100 kΩ do `/REGN`, oraz kolektor Q4 |
| Q3 | C | R47 2,2 kΩ → D3 pin 3 (zielona) |
| Q4 BC847B | E | `GND` |
| Q4 | B | R51 442 kΩ → `/STAT` |
| Q4 | C | baza Q3 |
| R49 10 kΩ | — | `/REGN` → `/STAT` |
| D3 | 2 | `GND` |

STAT niski włącza Q2 i czerwoną. STAT wysoki włącza Q4, Q4 ściąga bazę Q3, Q3 włącza zieloną. R50 trzyma Q3 wyłączony, gdy Q4 nie przewodzi.

Numery pinów SOT-23 przy symbolach `Transistor_BJT:Q_NPN_BEC` i `Q_PNP_BEC`: 1 baza, 2 emiter, 3 kolektor. Tak samo Nexperia BC847B,215 i BC857B,215.

### Na płytce

Wszystkie nowe footprinty są na **bottom**. Płytka ma 144,1 × 35,3 mm. Klaster leży w rogu złącza baterii: J2 jest na top w (26,5; −52,9), D3 na bottom w (34,2; −53,6). U3 i D2 są na top, kilka milimetrów w stronę środka (U3 około (46,5; −43,0)).

Współrzędne z pliku pozycji, milimetry, oś Y jak w KiCad:

| Ref | X | Y | Obrót | Strona |
|-----|---|---|-------|--------|
| D3 | 34,2 | −53,6 | 0 | bottom |
| Q2 | 30,0 | −52,8 | 180 | bottom |
| Q3 | 27,2 | −55,9 | −90 | bottom |
| Q4 | 26,6 | −51,1 | −90 | bottom |
| R46 | 31,4 | −50,6 | 0 | bottom |
| R47 | 32,1 | −56,2 | 0 | bottom |
| R48 | 27,2 | −47,4 | 180 | bottom |
| R49 | 32,0 | −55,2 | 0 | bottom |
| R50 | 24,5 | −56,4 | 90 | bottom |
| R51 | 26,2 | −48,4 | 0 | bottom |

D3 jest THT 3 mm, okrągła, footprint `LED_THT:LED_D3.0mm-3`. Korpus na bottom, nóżki na top. Raster nóżek zostaje 2,54 mm, więc otwory i ścieżki są w tych samych miejscach co przy diodzie 5 mm. Zmienia się obrys: koło 3 mm. Pad 1 to anoda czerwona, pad 2 katoda, pad 3 anoda zielona. Nóżka 1 wchodzi w pad 1. Zamiana skrajnych nóżek zamienia kolory.

D3 lutujesz ręcznie. Nie wchodzi do zamówienia JLCPCB: symbol jest poza płytką i poza BOM, a footprint jest wykluczony z BOM i z pliku pozycji. Część to Kingbright L-115WEGW (LCSC C5879164 tylko jako identyfikacja). Kupić osobno, na przykład w TME.

Kontrola bez zasilania, bateria i USB odłączone:

| Pomiar | Ma być |
|--------|--------|
| D3 pad 2 ↔ masa (na przykład J2 pin 2) | zwarcie |
| D3 pad 1 ↔ jeden koniec R46 | zwarcie |
| D3 pad 3 ↔ jeden koniec R47 | zwarcie |
| D3 pad 1 ↔ D3 pad 3 | przerwa |
| D3 pad 1 ↔ masa | przerwa |
| U3 pin 4 ↔ R6 pin 1 ↔ R49 | jedna sieć `/STAT` |
| U3 pin 22 ↔ emiter Q2 ↔ emiter Q3 | jedna sieć `/REGN` |
| katoda D2 ↔ U3 pin 4 | przerwa (między nimi jest R6) |

## 2. Nowe symbole

Żadnego nowego symbolu w bibliotece projektu. Wszystko z bibliotek KiCad. Nowy jest podarkusz `charging-led` (plik `charging-led.kicad_sch`, strona 4 na arkuszu głównym).

| Ref | Wartość | Symbol | Footprint |
|-----|---------|--------|-----------|
| D3 | L-115WEGW | `Device:LED_Dual_AKA` | `LED_THT:LED_D3.0mm-3` |
| Q2, Q3 | BC857B | `Transistor_BJT:Q_PNP_BEC` | `Package_TO_SOT_SMD:SOT-23-3` |
| Q4 | BC847B | `Transistor_BJT:Q_NPN_BEC` | `Package_TO_SOT_SMD:SOT-23-3` |
| R46, R47 | 2,2 kΩ | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| R48, R49 | 10 kΩ | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| R50 | 100 kΩ | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |
| R51 | 442 kΩ | `Device:R` | `Resistor_SMD:R_0402_1005Metric` |

Numery R43–R45 są zajęte w [oled.md](oled.md). Q1 było load-share i jest skasowane ([components.md](components.md)); tego oznaczenia tu nie ma.

## 3. SBOM

Ceny jednostkowe z kart LCSC, 17 października 2026, pierwszy próg ilościowy, poza 10 kΩ i 442 kΩ, które są z [002-sbom.md](002-sbom.md). Klasa z bazy JLCPCB w Konnect. D3 nie wchodzi do BOM Tool: lutowanie ręczne, cena z TME.

Żaden rezystor tego układu nie dokłada nowego numeru LCSC. R46/R47 to C25879 (już R6, R17, R18). R48/R49 to C25744 (już R19 i sąsiedzi). R50 to C25741 (już R36). R51 to C5101 (już R7, RT2 i R43). Podajnik 47 kΩ (C25792) odpada.

| Ref | Wartość | Footprint | MPN | LCSC | Klasa | Ilość | Montaż | Cena / szt. | Stock |
|-----|---------|-----------|-----|------|-------|-------|--------|-------------|-------|
| R46, R47 | 2,2 kΩ 1% | 0402 | UNI-ROYAL 0402WGF2201TCE | [C25879](https://www.lcsc.com/product-detail/C25879.html) | Basic | 2 | SMT | $0.0011 (od 100) | 310 400 |
| R48, R49 | 10 kΩ 1% | 0402 | — | [C25744](https://www.lcsc.com/product-detail/C25744.html) | Basic | 2 | SMT | $0.0034 (002-sbom) | już na płytce |
| R50 | 100 kΩ 1% | 0402 | UNI-ROYAL 0402WGF1003TCE | [C25741](https://www.lcsc.com/product-detail/C25741.html) | Basic | 1 | SMT | $0.0016 (od 100) | 2 722 400 |
| R51 | 442 kΩ 1% | 0402 | — | [C5101](https://www.lcsc.com/product-detail/C5101.html) | Basic | 1 | SMT | $0.0014 (002-sbom) | już na płytce |
| Q2, Q3 | BC857B PNP | SOT-23 | Nexperia BC857B,215 | [C59205](https://www.lcsc.com/product-detail/C59205.html) | Extended | 2 | SMT | $0.0218 (od 20) | 60 080 |
| Q4 | BC847B NPN | SOT-23 | Nexperia BC847B,215 | [C57668](https://www.lcsc.com/product-detail/C57668.html) | Extended | 1 | SMT | $0.0087 (od 50) | 521 350 |
| D3 | L-115WEGW, wspólna katoda, czerwona / zielona, 3 mm | SIP-3, raster 2,54 mm | Kingbright L-115WEGW | [C5879164](https://www.lcsc.com/product-detail/C5879164.html) | Extended | 1 | ręcznie, poza zamówieniem JLCPCB | 0,57 PLN w TME | 20 461 (TME, 17.10.2026) |

RoHS: wszystkie pozycje. Pinout SOT-23 tych dwóch Nexperii zgadza się z symbolami BEC. D3: wspólna katoda, Vf 2,0 V (czerwona) i 2,2 V (zielona), 20 mA w karcie. JLCPCB jej nie lutuje i nie płaci za nią podajnika.

Pole `LCSC Part #` na symbolach w `charging-led.kicad_sch` jest zgodne z tabelą. Na płytce pola Value i LCSC trzeba zsynchronizować przez „Aktualizuj PCB ze schematu” (R51 ma tam jeszcze poprzedni numer). Nie włączać usuwania zbędnych footprintów, bo D3 jest poza listą ze schematu.

## 4. Koszt dodania układu

Płytka jest już dwustronna i idzie jako Standard PCBA. Setup dwustronny ($51,12) i szablon ($16,42) są kosztem płytki, nie tego układu. Cennik JLCPCB, strona [PCB Assembly Cost](https://jlcpcb.com/help/article/pcb-assembly-price), aktualizacja 9 września 2026, potwierdzony w ich wpisie z 14 października 2026.

W Standard każdy nowy numer LCSC na SMT kosztuje **$1,53** raz na zamówienie, także Basic. D3 jest poza tym zamówieniem, więc nie dokłada ani podajnika, ani opłaty za nóżki THT ($0,0164 za punkt i $3,58 raz na zamówienie).

Nowe podajniki, dwa:

| Numer | Co | Klasa | Podajnik |
|-------|-----|-------|----------|
| C57668 | BC847B, Q4 | Extended | $1,53 |
| C59205 | BC857B, Q2 i Q3 | Extended | $1,53 |
| C25879 | 2,2 kΩ, już na płytce | Basic | $0 |
| C25744 | 10 kΩ, już na płytce | Basic | $0 |
| C25741 | 100 kΩ, już na płytce | Basic | $0 |
| C5101 | 442 kΩ, już na płytce | Basic | $0 |
| C5879164 | L-115WEGW, ręcznie | — | $0 |

Podajniki razem: **$3,06** na zamówienie.

Na jedną płytkę, bez D3:

| Składnik | Rachunek | USD |
|----------|----------|-----|
| Części | 2×$0.0011 + 2×$0.0034 + $0.0016 + $0.0014 + 2×$0.0218 + $0.0087 | $0.0643 |
| SMT, 21 punktów (3× SOT-23 i 6× 0402) | 21 × $0.0016 | $0.0336 |
| Razem zmienne | | **$0.0979** |

Dioda dochodzi osobno: 0,57 PLN w TME i lutowanie ręczne.

Koszt dodania reszty układu do zamówienia JLCPCB, bez setupu płytki i bez diody:

| Płytek | Podajniki | Części i luty | Razem |
|--------|-----------|---------------|-------|
| 1 | $3.06 | $0.10 | **$3.16** |
| 5 | $3.06 | $0.49 | **$3.55** |
| 10 | $3.06 | $0.98 | **$4.04** |

Przy prototypie prawie całość to dwa podajniki tranzystorów. Cena w BOM Tool JLCPCB może odejść od tej kwoty. Do kwoty z tabeli doliczają jeszcze naddatek montażowy (attrition), kilka sztuk na pozycję.

## 5. Inne diody THT, które tu pasują

Footprint `LED_THT:LED_D3.0mm-3` jest pod okrągłą diodę 3 mm, raster 2,54 mm. Na rysunku L-115WEGW nóżka 1 to anoda czerwona, nóżka 2 wspólna katoda, nóżka 3 anoda zielona. L-115WEGW-CA ma wspólną anodę i do tego układu nie wchodzi. L-3VEGW jest też okrągła i 3 mm, ale raster ma 2 mm, więc w te otwory nie wejdzie.

Ceny netto TME z 17 października 2026, od 1 sztuki. Stock z tego samego dnia.

| Produkt | Soczewka | Vf | Jasność przy 20 mA | Nóżki | Cena, stock | Gdzie kupić |
|---------|----------|----|--------------------|-------|-------------|-------------|
| Kingbright L-115WEGW | biała dyfuzyjna, 60° | 2,0–2,5 / 2,2–2,5 V | 40 / 35 mcd, czerwona / zielona | 1 czerwona, 2 katoda, 3 zielona | 0,57 PLN, 20 461 szt. | [TME](https://www.tme.eu/pl/details/l-115wegw/diody-led-tht-okragle/kingbright-electronic/) |
| Kingbright L-115VEGW | biała dyfuzyjna, 60° | 2,0–2,5 / 2,2–2,5 V | 12–30 / 10–30 mcd, czerwona / zielona | wspólna katoda, raster 2,54 mm; rysunku tej karty nie otwierałem | 0,83 PLN, 4647 szt. | [TME](https://www.tme.eu/pl/details/l-115vegw/diody-led-tht-okragle/kingbright-electronic/) |
| Kingbright L-115WEYW | biała dyfuzyjna, 60° | 2,0–2,5 / 2,1–2,5 V | 40 / 20 mcd, czerwona / żółta | wspólna katoda, raster 2,54 mm; rysunku tej karty nie otwierałem | 0 szt. | [TME](https://www.tme.eu/pl/details/l-115weyw/diody-led-tht-okragle/kingbright-electronic/) |

L-115WEGW to ta z płytki, na LCSC jako [C5879164](https://www.lcsc.com/product-detail/C5879164.html). L-115VEGW jest z tej samej średnicy i ciemniejsza. L-115WEYW świeci żółto zamiast zielono i TME ma jej zero. Przed włożeniem innej niż L-115WEGW trzeba zestawić anodę czerwoną z padem 1.
