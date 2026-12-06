# OLED 0,96" FPC — podłączenie ER-OLED0.96-1.3W

Szkło: [BuyDisplay 128×64, FPC, SSD1306](https://www.buydisplay.com/128x64-oled-i2c-0-96-display-white-color-connector-fpc-ssd1306), symbol katalogowy **ER-OLED0.96-1.3W**. Karta: [ER-OLED0.96-1 Series](https://www.buydisplay.com/download/manual/ER-OLED0.96-1_Series_Datasheet.pdf), arkusz 1.4.2 (FPC top contact) i rozdział 1.6.2 (VCC z wewnętrznej pompy).

To nie jest moduł z goldpinem. Na płytkę wchodzi gniazdo ZIF i elementy przy nim. Szkło zostaje w obudowie, ogon przechodzi otworem i wpina się w ZIF. Footprint szkła `longfred:OLED_ER-OLED0.96-1.3W_26.7x19.26mm` nie idzie na miedź: jego pady to złocenia taśmy, nie luty.

Mapa GPIO i obecne złącza: [004-schematic.md](004-schematic.md) §3 i §5. Ten plan ich nie zastępuje. J5 (e-ink albo OLED 0,91") i J9 (Waveshare) zostają na schemacie, ale przy tym szkle nie są obsadzane. Jedna obsada wyświetlacza naraz.

## 1. Interfejs

Tytuł sklepu mówi I2C. Pinout szkła to pełny SSD1306 COG i sam wybiera protokół pinami BS. Tryb ustala sprzęt, nie firmware: karta SSD1306, §8.1, „hardware selection on BS[2:0] pins”.

Płytka jest do samodzielnego montażu, a wyświetlacz da się wymienić, więc J10 obsługuje oba tryby. Wybiera się je czterema zworkami lutowanymi JP1–JP4 (§2). Domyślnie, z fabryki, jest **4-wire SPI**: zworki mają mostki z miedzi i płytka działa bez lutowania. **I2C** wymaga przecięcia trzech mostków i czterech kropli cyny (§7).

| BS2 (12) | BS1 (11) | BS0 (10) | Tryb |
|----------|----------|----------|------|
| 0 | 0 | 0 | 4-wire SPI — domyślnie |
| 0 | 1 | 0 | I2C — zworki przełożone |

BS0 i BS2 na stałe do GND. BS1 idzie przez JP1 na GND albo na +3V3.

Według tabeli 8-1 karty SSD1306 ([Rev 1.1](https://cdn-shop.adafruit.com/datasheets/SSD1306.pdf)) w obu trybach D3–D7, R/W# i E/RD# idą do GND, a RES# na GPIO. Różnią się te piny:

| Pin | 4-wire SPI | I2C |
|-----|------------|-----|
| D0 (18) | SCLK ← `EPD_SCK` (GPIO19) | SCL ← `I2C_SCL` (GPIO7) |
| D1 (19) | SDIN ← `EPD_MOSI` (GPIO18) | SDAin ← `I2C_SDA` (GPIO6) |
| D2 (20) | NC — „D2 should be kept NC” | SDAout, zwarty z D1 |
| CS# (13) | `EPD_CS` (GPIO20) | GPIO20 trzymany nisko przez firmware |
| D/C# (15) | `EPD_DC` (GPIO21), dane/komenda | SA0: GPIO21 nisko = adres **0x3C** |

W SPI maksymalny zegar to 10 MHz (karta EastRising, 3.3.3: tcycle ≥ 100 ns), pełna klatka 1 KB to około 1 ms. W I2C, przy 400 kHz, klatka trwa około 25 ms.

I2C idzie na **główną magistralę** GPIO6/7, nie na osobne piny. Pull-upy R17 i R18 (2,2 kΩ) już na niej są, adres 0x3C jest zarezerwowany dla OLED w [004-schematic.md](004-schematic.md) §3, a dzisiejszy firmware rysuje SSD1306 właśnie tam. ESP32-C6 ma jeden zwykły kontroler I2C (drugi, LP I2C, jest związany z GPIO6/7), więc osobna magistrala na GPIO18/19 wymagałaby przełączania pinów w locie albo programowego I2C.

## 2. Co dodać na schemat

J10 to jedyna nowa część lutowana od strony złącza. Kondensatory i rezystor siedzą przy nim, pętle pompy bez długich ścieżek. Numery są wolne po C28, R42 i J9. JP1–JP4 też są wolne: na schemacie nie ma żadnej zworki.

Kolumna „1.6.2” to oznaczenie z rysunku karty. Na tym rysunku 4,7 µF X7R stoi na VCOMH, a na VBAT jest 1 µF.

| Ref | 1.6.2 | Wartość | Sieć | Rola |
|-----|-------|---------|------|------|
| J10 | — | ZIF 30 pin, raster 0,5 mm, **top contact**, poziomy, zamek, taśma 0,3 mm. Hirose FH34SRJ-30S-0.5SH(50), C324727. Footprint `longfred:Hirose_FH34SRJ-30S-0.5SH_1x30-1MP_P0.50mm_Horizontal` | tabela §3 | Gniazdo ogona. Styk od góry, tak jak złocenie ER-OLED0.96-1.3W. Land pattern z katalogu Hirose, nie z FH12 |
| C29 | C5 | 1 µF | pin 4–5, C1P–C1N | Kondensator latający |
| C30 | C6 | 1 µF | pin 2–3, C2P–C2N | Kondensator latający. Pin 2 to C2P, pin 3 to C2N |
| C31 | C3 | 1 µF, 25 V, X5R, 0603, C5673 | pin 28 VCC → GND | Jedna połowa C3. Razem z C36 daje 2,0 µF zamiast 2,2 µF. Wyjście pompy, 7–7,5 V, to nie jest +3V3 |
| C36 | C3 | 1 µF, 25 V, X5R, 0603, C5673 | pin 28 VCC → GND | Druga połowa, równolegle z C31. W [eink.md](eink.md) C36 jest zapisany na bulk VCI; te dwie obsady nie idą razem, więc przy nanoszeniu e-papieru numer trzeba przesunąć |
| C32 | C2 | 4,7 µF, X5R, 10 V | pin 6 VBAT → GND | Wejście pompy na `VIN_LDO`. Karta daje 1 µF; więcej, bo VBAT przychodzi długą ścieżką (§4) |
| C33 | C1 | 1 µF | pin 9 VDD → GND | Logika |
| C34 | C4 | **4,7 µF, X7R, 25 V, 0805**. Samsung CL21B475KAFNNNE, C98195 | pin 27 VCOMH → GND | VCOMH to ułamek VCC, przy `0xDB, 0x40` około 6 V |
| C35 | — | 100 nF | +3V3 przy J10 → GND | Odprzężenie przy gnieździe, obok C33 |
| R43 | R1 | 442 kΩ, 0402, C5101 (ten sam co R7) | pin 26 IREF → GND | Zamiast 390 kΩ z karty. Prąd o około 11,8% niższy, nadal poniżej 12,5 µA |
| R44 | — | 10 kΩ | CS# → +3V3 | Panel odznaczony, zanim GPIO wstaną |
| R45 | — | 10 kΩ | RES# → +3V3 | Reset nie wisi w czasie startu |
| JP1 | — | zworka lutowana 3-polowa, mostek 1–2 | 1 GND, **2 BS1 (pin 11)**, 3 +3V3 | Tryb: 1–2 = SPI, 2–3 = I2C |
| JP2 | — | zworka lutowana 3-polowa, mostek 1–2 | 1 `EPD_SCK`, **2 D0 (pin 18)**, 3 `I2C_SCL` | Zegar: 1–2 = SPI, 2–3 = I2C |
| JP3 | — | zworka lutowana 3-polowa, mostek 1–2 | 1 `EPD_MOSI`, **2 D1 (pin 19)**, 3 `I2C_SDA` | Dane: 1–2 = SPI, 2–3 = I2C |
| JP4 | — | zworka lutowana 2-polowa, otwarta | 1 D2 (pin 20), 2 D1 (pin 19) | Otwarta = SPI, zwarta = I2C |

Zworki JP1–JP3: symbol `Jumper:SolderJumper_3_Bridged12`, footprint `Jumper:SolderJumper-3_P1.3mm_Bridged12_RoundedPad1.0x1.5mm_NumberLabels`. JP4: `Jumper:SolderJumper_2_Open`, footprint `Jumper:SolderJumper-2_P1.3mm_Open_RoundedPad1.0x1.5mm`. Pin 2 zworki 3-polowej to środkowe pole, wspólne. Zworki to sama miedź: bez numeru LCSC, bez podajnika, poza BOM.

Mostki 1–2 są fabryczne, więc żadne wejście nie wisi, nawet jeśli nikt nie dotknie zworek. JP4 jest otwarta fabrycznie, bo w SPI D2 ma być NC.

Na płytce:

- Zworki stoją przy J10, po stronie dostępnej bez wyjmowania szkła. Pola mają 1,0 × 1,5 mm, kroplę cyny robi się zwykłym grotem.
- Sitodruk przy każdej zworce: numer pola 1 i 3 oraz napisy „SPI” po stronie pola 1 i „I2C” po stronie pola 3. Przy JP4 napis „I2C = zwarte”. Obok jedna linijka: „SPI: fabrycznie. I2C: przeciąć 1–2 na JP1–JP3, zlutować 2–3 i JP4”.
- Przy J10 wyraźny znacznik pinu 1, bo instrukcja w §7.5 się na nim opiera.

C34 nie może być C1705 (4,7 µF X5R 10 V z [002-sbom.md](002-sbom.md)): przy 6 V zostaje z niego mała część pojemności, a karta chce tu X7R. C32 może, bo VBAT pracuje do 4,2 V (karta, 3.2).

Gniazdo musi być top contact. FH12 i BuyDisplay ER-CON30HB-1 są bottom contact i tej taśmy nie złapią. Taśma ma na stykach 0,3 ± 0,03 mm z usztywnieniem (rysunek 1.4.2), więc gniazdo musi przyjmować FPC 0,3 mm.

J10 to **Hirose FH34SRJ-30S-0.5SH(50), LCSC C324727**. Według LCSC i bazy JLCPCB (15 października 2026) ma styki dwustronne („Top and Bottom”), przyjmuje FPC 0,3 mm, zamek flip-top, jest Extended, kosztuje 0,368 $ i ma na stanie 11 245 szt. Do dopisania w [002-sbom.md](002-sbom.md) razem z C34.

Symbol szkła `longfred:OLED_ER-OLED0.96-1.3W` nie wchodzi na arkusz jako drugi element na tych samych pinach. Mapę pinów trzyma ta tabela, a lutowaną częścią jest J10.

## 3. Piny J10

Numer pinu J10 = numer palca taśmy. Pin 1 taśmy jest z lewej, gdy strona świecąca jest do góry, a ogon w dół. Obrót J10 na płytce da się zamknąć dopiero po rysunku zagięcia przez otwór, bo obrót ogona potrafi przenieść pin 1 na drugi koniec rzędu.

| Pin | Nazwa | Dokąd |
|-----|--------|--------|
| 1 | NC (GND) | GND |
| 2 | C2P | C30 |
| 3 | C2N | C30 |
| 4 | C1P | C29 |
| 5 | C1N | C29 |
| 6 | VBAT | `VIN_LDO`, C32 do GND. Nie +3V3 |
| 7 | NC | zostaje otwarty, nie zwierać z pinem 1 ani 30 |
| 8 | VSS | GND |
| 9 | VDD | +3V3, C33 i C35 do GND |
| 10 | BS0 | GND |
| 11 | BS1 | JP1.2. SPI: GND, I2C: +3V3 |
| 12 | BS2 | GND |
| 13 | CS# | `EPD_CS` (GPIO20), R44 do +3V3. W I2C firmware trzyma nisko |
| 14 | RES# | `EPD_RST` (GPIO22), R45 do +3V3 |
| 15 | D/C# | `EPD_DC` (GPIO21). W I2C to SA0, firmware trzyma nisko (0x3C) |
| 16 | R/W# | GND |
| 17 | E/RD# | GND |
| 18 | D0 | JP2.2. SPI: `EPD_SCK` (GPIO19), I2C: `I2C_SCL` (GPIO7) |
| 19 | D1 | JP3.2 i JP4.2. SPI: `EPD_MOSI` (GPIO18), I2C: `I2C_SDA` (GPIO6) |
| 20 | D2 | JP4.1. SPI: otwarty, I2C: zwarty z D1 |
| 21–25 | D3–D7 | GND |
| 26 | IREF | R43 do GND |
| 27 | VCOMH | C34 do GND |
| 28 | VCC | C31 i C36 do GND. Wyjście pompy, nigdzie dalej |
| 29 | VLSS | GND |
| 30 | NC (GND) | GND |

## 4. Jakie linie pociągnąć

Pięć linii SPI już jest między J5 i J9, a I2C dochodzi do J5. J10 wpina się w te same sieci, bez nowych GPIO. Nowa jest tylko linia `VIN_LDO` do VBAT.

| Sieć | Skąd | Dokąd przy J10 |
|------|------|----------------|
| `EPD_SCK` | GPIO19, już na J5.5 i J9.4 | JP2.1 |
| `EPD_MOSI` | GPIO18, już na J5.6 i J9.5 | JP3.1 |
| `I2C_SCL` | GPIO7, już na J5.3 | JP2.3 |
| `I2C_SDA` | GPIO6, już na J5.4 | JP3.3 |
| `EPD_CS` | GPIO20, już na J5.7 i J9.3 | pin 13, CS# |
| `EPD_DC` | GPIO21, już na J5.8 i J9.2 | pin 15, D/C# |
| `EPD_RST` | GPIO22, już na J5.9 i J9.1 | pin 14, RES# |
| `VIN_LDO` | J3.2, przed U4 | pin 6, VBAT |
| `+3V3` | szyna za U4, strefa na In2 | pin 9, VDD, oraz JP1.3 |
| GND | strefa | piny 1, 8, 10, 12, 16, 17, 21–25, 29, 30, JP1.1 oraz drugie końce C29–C36 i R43 |

Pola 3 na JP2 i JP3 to w SPI krótkie odgałęzienia głównej magistrali I2C, otwarte na końcu. Przy 400 kHz nie mają znaczenia. Pole 1 w I2C to otwarty koniec linii SPI, która dalej idzie do J5 i J9.

Szerokość tych odcinków zostaje 0,2 mm. VBAT bierze do 32 mA (karta, 3.2: 25,6 mA typ., 32 mA maks. przy całym ekranie zapalonym).

### VBAT z `VIN_LDO`

Karta, tabela 3.2: przy włączonej pompie VBAT ma 3,5–4,2 V, absolutne maksimum 5 V. +3V3 daje 3,3 V, czyli poniżej minimum. `VIN_LDO` przy USB trzyma co najmniej 3,6 V (VSYS_MIN w [charging.md](charging.md)), a na baterii ma napięcie ogniwa. Pod 3,5 V schodzi dopiero pod koniec rozładowania, kiedy U4 i tak wchodzi w dropout. Prąd pompy nie idzie przez U4.

VDD zostaje na +3V3. Logika musi mieć ten sam poziom co GPIO ESP32-C6, a VDD ma maksimum 3,3 V.

Kolejność zasilania z karty (4.2.1, najpierw VDD, potem VCC) trzyma się sama: J3 włącza obie szyny naraz, a VCC powstaje dopiero po `0x8D, 0x14` i `0xAF` (§5).

### Trasa `VIN_LDO` — In2 przy dolnej krawędzi

`VIN_LDO` jest tylko przy lewym końcu płytki (J3, U4, C4 przy x ≈ 51–52), a J10 stoi przy szkle, na drugim końcu. Linia ma 70–100 mm, zależnie od miejsca J10. Na F.Cu i B.Cu przy krawędzi brakuje na nią miejsca. In1 (GND) nie jest brana pod uwagę, bo jest odniesieniem dla F.Cu i toru RF.

Idzie na **In2**, wzdłuż dolnej krawędzi. Taka ścieżka nie dzieli strefy +3V3: wycina pasek około 0,5 mm, a kawałek strefy między ścieżką a krawędzią łączy się z resztą na obu końcach. Przez środek In2 nie wolno jej prowadzić.

- **Nad rzędem przelotek GND, nie pod nim.** Krawędź jest na y = 59,2, odstęp miedzi od krawędzi 0,5 mm, więc miedź kończy się na y = 58,7. Przelotki GND 0,6 mm stoją na y ≈ 57,1–58,4 i mają pady na In2. Pod przelotką na y = 58,2 zostaje 0,05 mm. Ścieżka idzie około y = 56,3.
- **Wąskie gardło przy x ≈ 59–65**, obok U1: przelotki enkodera (`GPIO1`, `GPIO2`, `ENC_SW_MCU`), trzy `+3V3` i dwie GND z rzędu przy krawędzi w pasie y ≈ 55,1–58,4. Jedną albo dwie przelotki GND z tego rzędu przesuwa się o około 0,5 mm. To szycie masy przy krawędzi, nie część toru RF.
- Dalej, x ≈ 65–150, pas nad przelotkami jest prawie pusty.
- Na obu końcach przelotka: przy J3.2/C4 i przy J10, obok C32.
- Szerokość 0,2–0,3 mm. Przy 0,2 mm i 100 mm ścieżka ma około 0,25 Ω, spadek przy 32 mA około 8 mV.

Zostają przy J10 i nie idą przez płytkę: C29, C30, C31, C36, C34, R43 oraz sieć VCC. VCC to około 7 V z pompy, nie wolno jej połączyć z +3V3.

Nie ciągnąć:

- `I2C_SDA` / `I2C_SCL` (GPIO6/7) dalej niż do pól 3 na JP3/JP2. Nie łączyć ich z D2 ani z siecią SPI na stałe.
- `EPD_BUSY` (GPIO23). OLED go nie ma. Zostaje tylko na J5.10.
- VCC na jakąkolwiek inną sieć.
- VBAT na +3V3. Idzie tylko z `VIN_LDO`.
- Pinu 20 (D2) nigdzie poza JP4. Pinu 7 (NC) nigdzie.

## 5. Firmware

Dziś `variant-longfred-v1` rysuje SSD1306 po I2C, adres 0x3C, bufor 128×32 (`DisplaySize128x32` w `crates/firmware/src/board/variants/mod.rs`). Ten panel jest 128×64 i domyślnie mówi SPI. Samo podłączenie go nie zapali. W trybie I2C magistrala i adres są te same co dziś, ale rozmiar bufora i inicjalizacja pompy (niżej) i tak się zmieniają.

R45 trzyma RES# wysoko, więc reset robi firmware: po starcie GPIO22 idzie na chwilę w stan niski.

### Wykrycie trybu

Jeden firmware na oba tryby. Zworek nie da się odczytać z MCU, więc firmware pyta panel:

1. GPIO20 (CS#) i GPIO21 (D/C#, w I2C to SA0) na wyjście, stan niski. GPIO19 (SCK) w stanie niskim, bez zboczy.
2. Impuls na GPIO22 (RES#), potem kilka ms przerwy.
3. Zapytanie o adres 0x3C na głównej magistrali I2C.
   - Jest ACK: tryb I2C. CS# i D/C# zostają w stanie niskim na stałe, GPIO18/19 wolne.
   - Brak ACK: tryb SPI. Panel nie widział żadnego zbocza zegara, więc nic nie zapisał. Dalej zwykły sterownik SPI.

0x3C ma też OLED 0,91" na J5. Tu się to nie gryzie, bo na płytce jest naraz jedna obsada wyświetlacza.

Do inicjalizacji pompy, zanim `display on`, idą komendy ładunku **0x8D, 0x14**. Bez nich szkło jest ciemne przy poprawnym zasilaniu. Karta (4.4) daje dla pompy wewnętrznej także inne wartości dwóch rejestrów niż przy zewnętrznym VCC:

| Komenda | Pompa wewnętrzna | Zewnętrzne VCC |
|---------|------------------|----------------|
| Charge pump `0x8D` | `0x14` | `0x10` |
| Kontrast `0x81` | `0xCF` | `0x9F` |
| Pre-charge `0xD9` | `0xF1` | `0x22` |

Reszta sekwencji z 4.4: `0xAE`, `0xD5 0x80`, `0xA8 0x3F`, `0xD3 0x00`, `0x40`, `0xA1`, `0xC8`, `0xDA 0x12`, `0xDB 0x40`, `0xA4`, `0xA6`, czyszczenie ekranu, `0xAF`. Przy wyłączaniu (karta, 4.2.2): `0xAE`, potem 100 ms na rozładowanie panelu, zanim zniknie VDD.

## 6. Propozycja — mniej podajników JLCPCB

Sekcja 2 ma już wartości z tej podmiany: są naniesione na podarkusz `oled.kicad_sch`. Zworki JP1–JP4 nie mają numerów LCSC i nie wchodzą w ten rachunek. Płytka jest dwustronna, więc idzie jako Standard: każdy nowy numer LCSC to $1,53 raz na zamówienie (cennik JLCPCB, 14 października 2026). W Standard opłata dotyczy też części Basic, więc wybór Basic zamiast Extended niczego tu nie oszczędza.

Po zmianie zostają dwa nowe podajniki: J10 (C324727) i C34 (C98195). C31, C36 i R43 schodzą na numery, które i tak są w [002-sbom.md](002-sbom.md). Dwa podajniki mniej to $3,06 na zamówienie. C1705 na C32 też już tam jest.

| Było w §2 | Propozycja | LCSC | Skutek |
|-----------|------------|------|--------|
| C31, 2,2 µF ≥16 V, osobny numer | dwa 1 µF 0603 25 V równolegle, pin 28 VCC → GND | C5673, ten sam co C2 | 2,0 µF. Mieści się w ±10% kondensatora 2,2 µF |
| R43, 390 kΩ, osobny numer | jeden 442 kΩ, pin 26 IREF → GND | C5101, ten sam co R7 | prąd IREF o około 11,8% niższy niż przy 390 kΩ |

VCC pompy pracuje do 7,5 V, a absolutne maksimum pinu to 11 V (karta, rozdział 2). C1705, 4,7 µF na płytce, ma 10 V i X5R, więc nie wchodzi ani na VCC, ani na VCOMH (C34). Drugi 1 µF dostał numer C36. Ta obsada i [eink.md](eink.md) nie idą razem; w tamtym planie C36 jest bulk VCI i przy nanoszeniu e-papieru trzeba mu dać inny numer.

Dokładne 2,2 µF nominalnie dają te dwa 1 µF plus dwa 100 nF (C1525). Przy 7,5 V biasu i tak liczy się pojemność skuteczna, więc dwa 100 nF nic nie zmieniają w podajnikach i dokładają dwa pola.

Do 390 kΩ brakuje równolegle około 5,1 MΩ przy 422 kΩ albo około 3,3 MΩ przy 442 kΩ, a takich rezystorów na płytce nie ma. Szeregowo prąd spada. Karta liczy R1 = (napięcie na IREF − VSS) / IREF i każe trzymać prąd poniżej 12,5 µA, więc wyższa rezystancja zostaje po bezpiecznej stronie. Jasność i tak ustawia rejestr kontrastu.

Bliżej nominału są cztery 100 kΩ szeregowo (C25741, ten sam co R36): 400 kΩ, prąd niższy o 2,5%. To cztery pola 0402 zamiast jednego. Do tego panelu wystarczy jeden 442 kΩ.

## 7. Montaż wyświetlacza — instrukcja dla składającego

Elementy SMD, w tym J10, montuje JLCPCB. Składający wpina szkło i, jeśli chce I2C, przekłada zworki.

### 7.1 Jakie szkło pasuje do J10

- **ER-OLED0.96-1.3W** i jego warianty kolorystyczne z tej samej karty: 1.3B (niebieski), 1.3YB (żółto-niebieski). Ten sam pinout, taśma top contact.
- Inne szkło 30-pin, raster 0,5 mm, SSD1306, tylko jeśli:
  - pinout zgadza się z tabelą §3 pin po pinie, zwłaszcza 6 (VBAT), 26 (IREF), 27 (VCOMH) i 28 (VCC);
  - ma pompę wewnętrzną (VCC z VBAT, jak rysunek 1.6.2 w karcie EastRising). Szkło, które chce zewnętrznego VCC 8,5–9,5 V (rysunek 1.6.1), tu nie zadziała, bo płytka nie ma takiego źródła;
  - taśma ma na stykach 0,3 mm.
- J10 ma styki z obu stron, więc elektrycznie złapie też taśmę bottom contact (wariant 1.1). Tego wariantu nie sprawdzono na prototypie.
- Moduły z goldpinem nie idą do J10: e-ink i OLED 0,91" wchodzą do J5, a Waveshare 0,96" do J9 ([004-schematic.md](004-schematic.md) §5). Wtedy J10 zostaje puste, a pozycja zworek nie ma znaczenia.

Tryb (SPI albo I2C) zależy od zworek, nie od szkła. To samo szkło 30-pin działa w obu trybach.

### 7.2 Zanim cokolwiek się zlutuje albo wepnie

- Kołyska J3 wyłączona, USB odłączone, bateria wypięta z J2. Zworek nie przekłada się pod napięciem.
- Najpierw dotknąć masy (na przykład obudowy złącza USB), potem taśmy.

### 7.3 Tryb SPI — domyślny

Nic nie trzeba lutować. Kontrola multimetrem na ciągłość, przy odłączonym zasilaniu:

| Zworka | 1–2 | 2–3 |
|--------|-----|-----|
| JP1 | zwarte | przerwa |
| JP2 | zwarte | przerwa |
| JP3 | zwarte | przerwa |
| JP4 | przerwa | — |

Dalej §7.5.

### 7.4 Tryb I2C

1. Na **JP1, JP2 i JP3** przeciąć mostek między polem 1 a polem 2. Skalpelem: dwa nacięcia w poprzek mostka i wydłubanie miedzi między nimi. Multimetr: 1–2 ma pokazać przerwę na każdej z trzech zworek.
2. Na JP1, JP2 i JP3 zlutować kroplą cyny pola **2–3**. Kropla nie może dotknąć pola 1. Na JP2 i JP3 wszystkie trzy pola razem zwierają linię SPI z magistralą I2C, a wtedy MCP i ładowarka też przestają odpowiadać.
3. Zlutować **JP4**.
4. Kontrola multimetrem:

| Pomiar | Ma być |
|--------|--------|
| JP1.2 ↔ +3V3 (dodatni koniec C35) | zwarcie |
| JP1.2 ↔ GND | przerwa |
| JP2.2 ↔ TP6 (`I2C_SCL`) | zwarcie |
| JP3.2 ↔ TP5 (`I2C_SDA`) | zwarcie |
| JP4: pole 1 ↔ pole 2 | zwarcie |
| JP2.2 ↔ JP3.2 | **nie zwarcie** (SCL i SDA osobno) |
| JP2.2 albo JP3.2 ↔ +3V3 | około 2,2 kΩ, przez R17/R18. Zwarcie to błąd |
| JP2.2 albo JP3.2 ↔ GND | przerwa |

Dalej §7.5.

**Powrót z I2C do SPI.** Plecionką zdjąć cynę z 2–3 na JP1–JP3 i z JP4. Mostków z miedzi już nie ma, więc 1–2 na JP1–JP3 zlutować kroplą cyny. Potem kontrola z §7.3.

### 7.5 Wpinanie taśmy — oba tryby

J10 (FH34SRJ) ma zamek flip-top od tyłu: taśma wchodzi od przodu, a dźwignia z tyłu gniazda się podnosi i opuszcza.

1. Podnieść dźwignię paznokciem albo plastikową szpatułką. Nie podważać od strony wejścia taśmy.
2. Przeprowadzić ogon przez otwór w płytce. Ogon gnie się łagodnym łukiem, bez załamania przy krawędzi szkła i przy usztywnieniu.
3. Wsunąć usztywnienie prosto, do oporu. Pin 1 taśmy po stronie znacznika pin 1 przy J10 na sitodruku.
4. Opuścić dźwignię. Taśma nie może wyjść przy lekkim pociągnięciu.
5. Folię ochronną ze szkła zdjąć na samym końcu, przy wkładaniu szkła w obudowę.

### 7.6 Pierwsze uruchomienie

Firmware sam wykrywa tryb (§5). Gdy ekran jest ciemny:

| Objaw | Gdzie szukać |
|-------|--------------|
| Ciemno w SPI, reszta działa | Mostki 1–2 na JP1–JP3 (czy któryś nie jest przecięty), JP4 ma być otwarta, taśma do oporu i prosto, pin 1 |
| Ciemno w I2C; skan I2C widzi 0x20, 0x21 i 0x6B, ale nie 0x3C | JP1 nie jest na 2–3 (panel dalej w SPI), brak JP4, taśma |
| W I2C znikają też 0x20, 0x21 i 0x6B | Zwarcie na JP2/JP3: kropla przez wszystkie trzy pola albo SCL zwarty z SDA |
| Obraz jest, ale bardzo ciemny | Firmware bez `0x8D, 0x14` albo z wartościami dla zewnętrznego VCC (§5) |

Adresy w skanie I2C: 0x20 (U5), 0x21 (U6), 0x6B (U3) i 0x3C (OLED, tylko w trybie I2C).
