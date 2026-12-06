# ER-OLED0.96-1.3W

Szkło OLED 0,96", 128 × 64, białe piksele na czarnym, sterownik SSD1306, taśma FPC 30 pinów ze stykiem od góry. Na longfred-v1a wchodzi w gniazdo **J10**.

Producent: EastRising (BuyDisplay). Numer zamówienia: **ER-OLED0.96-1.3W**.

- Karta produktu: [128×64 OLED I2C 0,96", FPC, SSD1306](https://www.buydisplay.com/128x64-oled-i2c-0-96-display-white-color-connector-fpc-ssd1306)
- Karta serii, rew. 3.0 z 12 listopada 2020: [ER-OLED0.96-1 Series](https://www.buydisplay.com/download/manual/ER-OLED0.96-1_Series_Datasheet.pdf). Wymiary wariantu z taśmą top contact są na arkuszu **1.4.2**.
- Sterownik: [SSD1306](https://www.buydisplay.com/download/ic/SSD1306.pdf)

Ta nota jest z 14 listopada 2026. Rysunki poniżej są przerysem liczb z arkusza 1.4.2. Przy sporze liczy się PDF.

Instrukcja wpinania taśmy i przekładania zworek: [docs/src/user-guide/oled.md](../../docs/src/user-guide/oled.md). Uzasadnienie wartości na płytce: [plans/oled.md](../plans/oled.md).

## Co z tego wynika dla pilota

To gołe szkło z ogonem. Moduły na goldpinach idą do J5 albo J9. Gniazdo i elementy przy J10 lutuje montaż. Składający wpina taśmę i, gdy chce I2C, przekłada zworki.

Tytuł w sklepie mówi „I2C” i „wystarczy 3,3 V”. Karta jest szersza:

- Protokół wybierają piny BS. Płytka z fabryki stoi w **4-wire SPI**. I2C jest po przełożeniu JP1–JP4.
- Pompa wewnętrzna chce dwóch napięć. **VDD** to logika, 1,65–3,3 V, na płytce +3V3. **VBAT** to zasilanie pompy, **3,5–4,2 V**. +3V3 jest poniżej tego minimum, więc pin 6 idzie z `VIN_LDO`, za kołyską i przed stabilizatorem 3,3 V.
- **VCC** (pin 28) jest wyjściem pompy, typowo 7,25 V. Zostaje przy gnieździe, na dwóch kondensatorach do masy.

Na płytce jest naraz jeden wyświetlacz. J5 to e-papier albo OLED 0,91" na I2C, J9 to moduł Waveshare. Przy tym szkle J5 i J9 zostają puste.

Firmware wariantu `variant-longfred-v1` rysuje SSD1306 po I2C, adres 0x3C, z buforem **128×32** (`PanelSize` w `longfred/crates/firmware/src/board/variants/mod.rs`). To szkło ma 64 wiersze i z fabrycznych zworek mówi SPI. Samo wpięcie taśmy go nie zapala. Szczegóły w sekcji o firmware.

## Które szkło pasuje

| Numer | Taśma | Kolor | Do J10 |
| --- | --- | --- | --- |
| ER-OLED0.96-1.3W | FPC, styk od góry, raster 0,5 mm | biały | ten wyrób |
| ER-OLED0.96-1.3B | ten sam pinout i taśma | niebieski | tak |
| ER-OLED0.96-1.3YB | ten sam pinout i taśma | żółty i niebieski | tak |
| ER-OLED0.96-1.1W / 1.1B / 1.1YB | FPC, styk od dołu | — | inna strona złocenia |
| ER-OLED0.96-1W / 1B / 1YB | ogon do lutowania, raster 0,7 mm | — | inne gniazdo |

Sklep obiecuje dostawę tego wyrobu przez co najmniej 10 lat od 2015. Masa modułu z karty: 1,54 g. Cena i opcje (złącze ZIF, ramka) są na stronie sklepu i się zmieniają. Ramki ze sklepu pilot nie używa.

## Wymiary

Widok od strony świecącej. Pin 1 jest z lewej, ogon zwisa w dół. Kapsel 15,5 mm jest dorysowany od krawędzi przeciwnej do taśmy: z 19,26 mm szkła zostaje 3,76 mm przy wyjściu ogona. Karta podaje te dwa wymiary osobno, bez odsunięcia kapsli od krawędzi.

![Wymiary ER-OLED0.96-1.3W, widok od strony świecącej](img/er-oled0.96-1.3w-wymiary.svg)

![Grubość stosu i koniec taśmy](img/er-oled0.96-1.3w-fpc.svg)

Na zdjęciu produktu szyjka taśmy, między szkłem a końcówką, jest węższa niż koniec stykowy. Wymiar 15,5 ± 0,1 mm opisuje szeroki koniec, ten który wchodzi w ZIF. Szerokości szyjki tekst karty nie podaje. Do otworu w płytce miarodajny jest szeroki koniec i łagodny łuk ogona.

| Wielkość | Wymiar | Skąd |
| --- | --- | --- |
| Szkło, szerokość × wysokość | 26,70 ± 0,2 × 19,26 ± 0,2 mm | arkusz 1.4.2 |
| Grubość szkła | 1,4 ± 0,1 mm | arkusz 1.4.2 |
| Zarys w tabeli 1.2 serii | 26,70 × 19,26 × 1,45 mm | 1,45 mm mieści się w 1,4 ± 0,1 |
| Kapsel | 26,70 ± 0,2 × 15,5 ± 0,2 mm | arkusz 1.4.2 |
| Polaryzator | 25,7 ± 0,5 × 14,4 ± 0,5 mm, grubość 0,2 mm | arkusz 1.4.2 |
| Pole widoczne | 23,744 × 12,864 mm | arkusz 1.4.2, strona sklepu 23,74 × 12,86 |
| Obszar czynny | 21,744 × 10,864 mm | 0,17×128 − 0,016 i 0,17×64 − 0,016 |
| Piksel | 0,154 × 0,154 mm, raster 0,17 × 0,17 mm | arkusz 1.3 |
| Koniec taśmy | szerokość 15,5 ± 0,1 mm | arkusz 1.4.2 |
| Raster styków | 0,50 mm, 30 pinów, skrajne 14,5 ± 0,05 mm | P×(30−1) |
| Palec | szerokość 0,30 ± 0,03 mm | arkusz 1.4.2 |
| Grubość na stykach, z usztywnieniem | 0,30 ± 0,03 mm | arkusz 1.4.2 |
| Długość ogona poza szkłem | 12 ± 0,3 mm | razem ze szkłem 31,26 mm |
| Usztywnienie | 4,5 ± 0,5 mm na końcu ogona | arkusz 1.4.2 |
| Folia ochronna | maks. 0,15 mm | zdejmuje się przed włożeniem szkła w obudowę |
| Otwory | 2 × Ø 0,8 ± 0,1 mm | arkusz 1.4.2, bez osobnych współrzędnych środków |
| Tolerancja ogólna | ± 0,3 mm, kąt ± 1° | gdy wymiar nie ma własnej |

Pole widoczne i obszar czynny są na rysunku współśrodkowe ze szkłem. Margines poziomy wychodzi z liczb: (26,70 − 23,744) / 2 = 1,478 mm do pola widocznego i (26,70 − 21,744) / 2 = 2,478 mm do obszaru czynnego. Pionowe odsunięcie na karcie jest podane w nawiasach i nie zmienia obrysu szkła ani taśmy.

Materiał z tabliczki rysunku: szkło sodowe / poliimid. Układ w COG.

## Obraz

Pomiar optyczny karty: VDD = 2,8 V, VCC = 9 V albo 7,25 V, inicjalizacja z rozdziału 4.4. Longfred używa pompy wewnętrznej, więc kolumna „wewnętrzna” jest tą, która obowiązuje na płytce.

| Wielkość | Min | Typ | Maks | Warunki |
| --- | --- | --- | --- | --- |
| Jasność, VCC z zewnątrz | 100 | 120 cd/m² | — | z polaryzatorem |
| Jasność, pompa wewnętrzna | 80 | 100 cd/m² | — | z polaryzatorem |
| Kontrast | — | powyżej 2000:1 | — | ciemnia |
| Kąt widzenia | powyżej 160° | — | — | sklep rozpisuje to jako 80° w każdą stronę |
| Barwa CIE, bez polaryzatora | x 0,25 / y 0,27 | x 0,29 / y 0,31 | x 0,33 / y 0,35 | jedna tabela optyki karty serii |

Strona sklepu podaje 120 cd/m². To typ dla VCC podanego z zewnątrz. Przy pompie na płytce karta daje 100 cd/m².

| | |
| --- | --- |
| Praca | −30 °C do 70 °C |
| Składowanie | −40 °C do 80 °C |
| Żywotność świecenia | 10 000 h do 50% jasności początkowej, 100 cd/m², 25 °C, 50% RH, szachownica 50% |
| Składowanie | 20 000 h |

Długo palony stały obraz zostawia poświatę. Po przerwie wraca. Sterownik COG karta każe osłonić przed światłem w obudowie i przy kontroli: oświetlony zachowuje się jak ogniwo.

## Parametry elektryczne

Napięcia względem VSS = 0 V.

### Maksimum absolutne

Przekroczenie może zniszczyć szkło. Warunki pracy są w następnej tabeli.

| Wielkość | Symbol | Min | Maks |
| --- | --- | --- | --- |
| Logika | VDD | −0,3 V | 4 V |
| Panel | VCC | 0 V | 11 V |
| Pompa | VBAT | −0,3 V | 5 V |
| Temperatura pracy | TOP | −30 °C | 70 °C |
| Temperatura składowania | TSTG | −40 °C | 80 °C |

### Zalecane, prąd stały

| Wielkość | Symbol | Min | Typ | Maks | Uwagi |
| --- | --- | --- | --- | --- | --- |
| Logika | VDD | 1,65 V | 2,8 V | 3,3 V | na płytce +3V3, czyli na górnej granicy zalecanej |
| Panel, zasilany z zewnątrz | VCC | 8,5 V | 9 V | 9,5 V | tego źródła płytka nie ma |
| Pompa, gdy włączona | VBAT | 3,5 V | — | 4,2 V | na płytce `VIN_LDO` |
| Panel z pompy | VCC | 7 V | 7,25 V | 7,5 V | wyjście, pin 28 |
| Wejście wysokie | VIH | 0,8×VDD | — | VDD | przy 3,3 V próg to 2,64 V |
| Wejście niskie | VIL | 0 | — | 0,2×VDD | przy 3,3 V próg to 0,66 V |
| Wyjście wysokie | VOH | 0,9×VDD | — | VDD | IOUT = 100 µA, 3,3 MHz |
| Wyjście niskie | VOL | 0 | — | 0,1×VDD | IOUT = 100 µA, 3,3 MHz |
| Prąd logiki | IDD | — | 180 µA | 300 µA | |
| Prąd VCC, 50% ekranu | ICC | — | 7,3 mA | 9,1 mA | VCC zewnętrzne 9 V |
| Prąd VCC, 100% ekranu | ICC | — | 12,3 mA | 15,4 mA | VCC zewnętrzne 9 V |
| Prąd VBAT, 50% ekranu | IBAT | — | 18,8 mA | 23,5 mA | VCC z pompy 7,25 V |
| Prąd VBAT, cały ekran zapalony | IBAT | — | 25,6 mA | 32,0 mA | VCC z pompy 7,25 V |
| Uśpienie, VDD i VCC | | — | 1 µA | 5 µA | osobno dla każdej szyny |

OLED bierze prąd od zapalonych pikseli. 32 mA to cały biały ekran. Interfejs pilota jest w większości czarny, więc średni prąd VBAT jest bliżej ułamka tej wartości. Samo IDD przy radiu nie waży.

Przy VDD = 3,3 V progi logiczne spotykają się z GPIO ESP32-C6 zasilanym z tej samej szyny. Zalecane maksimum VDD i nominalne +3V3 są tą samą liczbą. Maksimum absolutne to 4 V.

`VIN_LDO` przy pakiecie Li-Po dochodzi do 4,2 V, czyli do górnej granicy VBAT. Z paluszków ogranicznik na płytce trzyma tę szynę w okolicy 3,86 V. Trzy ogniwa NiMH, nominalnie 3,6 V, pracują przy dolnej granicy 3,5 V. Poniżej 3,5 V pompa jest już poza zalecanym zakresem. Dzieje się to pod koniec rozładowania, kiedy stabilizator 3,3 V i tak wchodzi w dropout.

## Pompa i elementy przy szkle

Longfred używa rysunku **1.6.2**: VCC robi wewnętrzna pompa, z VBAT. Rysunek 1.6.1, z VCC 8,5–9,5 V podanym z zewnątrz, na tej płytce nie ma źródła.

Karta, rysunek 1.6.2:

| Element karty | Wartość z karty | Piny | Na longfred-v1a |
| --- | --- | --- | --- |
| C1 | 1 µF | 9 VDD → masa | C33, 1 µF |
| C2 | 1 µF | 6 VBAT → masa | C32, **4,7 µF**. Więcej, bo `VIN_LDO` idzie przez płytkę |
| C3 | 2,2 µF | 28 VCC → masa | C31 i C36, po 1 µF, razem 2,0 µF |
| C4 | 4,7 µF, X7R | 27 VCOMH → masa | C34, 4,7 µF, X7R, 25 V, 0805 |
| C5 | 1 µF | 4 C1P – 5 C1N | C29 |
| C6 | 1 µF | 2 C2P – 3 C2N | C30 |
| R1 | 390 kΩ | 26 IREF → masa | R43, **442 kΩ** |

R1 = (napięcie na IREF − VSS) / IREF, a prąd IREF karta każe trzymać poniżej 12,5 µA. 442 kΩ zamiast 390 kΩ obniża ten prąd o 11,8%. Jasność i tak ustawia rejestr kontrastu.

Przy gnieździe jest jeszcze C35, 100 nF, z +3V3 do masy. To odprzężenie szyny, nie element z rysunku 1.6.2.

C29, C30, C31, C36, C34 i R43 zostają przy J10. VCC, około 7–7,5 V, i VCOMH, około 6 V przy komendzie `0xDB, 0x40`, nie idą w głąb płytki.

Dodatkowo, spoza karty szkła: R44 i R45 po 10 kΩ podciągają CS# i RES# do +3V3, żeby te wejścia nie wisiały, zanim GPIO wstaną.

## Interfejs

Piny BS wybierają protokół sprzętowo. Na płytce BS0 i BS2 są na masie, więc zostają dwa tryby.

| BS2 (12) | BS1 (11) | BS0 (10) | Tryb | Na longfred-v1a |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 4-wire SPI | zworki z fabryki |
| 0 | 1 | 0 | I2C | JP1 na +3V3, JP2 i JP3 na magistralę, JP4 zwarta |
| 1 | 0 | 0 | 3-wire SPI | BS0 jest na masie, tryb niedostępny |
| 0 | 0 | 1 | równoległy 6800 | BS2 jest na masie, tryb niedostępny |
| 0 | 1 | 1 | równoległy 8080 | BS2 jest na masie, tryb niedostępny |

W SPI i w I2C: D3–D7, R/W# i E/RD# na masie. RES# na GPIO.

| Pin szkła | 4-wire SPI | I2C |
| --- | --- | --- |
| D0 (18) | SCLK, z GPIO19 | SCL, z GPIO7 |
| D1 (19) | SDIN, z GPIO18 | SDAin, z GPIO6 |
| D2 (20) | zostaje otwarty | zwarty z D1, to SDAout |
| CS# (13) | GPIO20 | GPIO20 trzymany nisko |
| D/C# (15) | GPIO21, dane albo komenda | SA0. GPIO21 nisko daje adres **0x3C** |

Adres I2C jest 7-bitowy: `011110` plus SA0. SA0 = 0 to 0x3C (zapis na magistrali 0x78). SA0 = 1 to 0x3D. Płytka trzyma SA0 nisko.

### Czasy

VDD − VSS od 1,65 V do 3,3 V, 25 °C. Podane minima.

4-wire SPI, zegar do 10 MHz (tcycle ≥ 100 ns):

| Symbol | Min |
| --- | --- |
| tcycle | 100 ns |
| tAS, tAH, tDSW, tDHW | 15 ns |
| tCSS | 20 ns |
| tCSH | 10 ns |
| tCLKL, tCLKH | 20 ns |
| tR, tF | maks. 40 ns |

Pełna klatka 128 × 64 to 1024 bajty. Przy 10 MHz sam transfer danych mieści się w około 1 ms, bez narzutu komend.

I2C, tcycle ≥ 2,5 µs, czyli do 400 kHz:

| Symbol | Min |
| --- | --- |
| tcycle | 2,5 µs |
| tHSTART, tSSTART, tSSTOP | 0,6 µs |
| tHD dla SDAOUT | 0 |
| tHD dla SDAIN | 300 ns |
| tSD | 100 ns |
| tIDLE | 1,3 µs |
| tR, tF | maks. 300 ns |

Ta sama klatka przy 400 kHz trwa około 25 ms. Pull-upy magistrali to R17 i R18, 2,2 kΩ do +3V3, wspólne z ekspanderami i ładowarką.

## Pinout

Numer pinu J10 jest numerem palca taśmy. Pin 1 jest z lewej, gdy świecąca strona jest do góry, a ogon w dół. Złocenia są po tej samej stronie co obraz (styk od góry).

| Pin | Nazwa | Na longfred-v1a |
| --- | --- | --- |
| 1 | NC (GND) | masa. Podpora taśmy |
| 2 | C2P | C30 |
| 3 | C2N | C30 |
| 4 | C1P | C29 |
| 5 | C1N | C29 |
| 6 | VBAT | `VIN_LDO`, C32 do masy |
| 7 | NC | otwarty |
| 8 | VSS | masa |
| 9 | VDD | +3V3, C33 i C35 do masy |
| 10 | BS0 | masa |
| 11 | BS1 | JP1. SPI: masa. I2C: +3V3 |
| 12 | BS2 | masa |
| 13 | CS# | `EPD_CS`, GPIO20, R44 do +3V3 |
| 14 | RES# | `EPD_RST`, GPIO22, R45 do +3V3 |
| 15 | D/C# | `EPD_DC`, GPIO21. W I2C to SA0 |
| 16 | R/W# | masa |
| 17 | E/RD# | masa |
| 18 | D0 | JP2. SPI: `EPD_SCK` GPIO19. I2C: `I2C_SCL` GPIO7 |
| 19 | D1 | JP3. SPI: `EPD_MOSI` GPIO18. I2C: `I2C_SDA` GPIO6 |
| 20 | D2 | JP4 do pinu 19. W SPI otwarty |
| 21–25 | D3–D7 | masa |
| 26 | IREF | R43 do masy |
| 27 | VCOMH | C34 do masy |
| 28 | VCC | C31 i C36 do masy. Wyjście pompy |
| 29 | VLSS | masa |
| 30 | NC (GND) | masa. Podpora taśmy |

## Podłączenie do longfred-v1a

![Sygnały i zasilanie J10](img/er-oled0.96-1.3w-longfred.svg)

Gniazdo **J10** to Hirose FH34SRJ-30S-0.5SH(50), LCSC C324727. Raster 0,5 mm, 30 pinów, styk z obu stron, taśma 0,3 mm, zamek od góry. Footprint `longfred:Hirose_FH34SRJ-30S-0.5SH_1x30-1MP_P0.50mm_Horizontal`. FH12 ma styk od dołu i tej taśmy nie złapie.

Opcja na stronie sklepu, „30 Pins 0.50 mm Pitch ZIF”, to osobna część **ER-CON30HT-1**: poziome SMD, styk od góry. Na płytce jej nie ma. Gniazdo jest już Hirose.

### Zworki

JP1–JP3 mają z fabryki mostek miedziany 1–2. JP4 jest otwarta. Zworki są poza BOM, to sama miedź.

| Zworka | Pole 1 | Pole 2, środek | Pole 3 | SPI, z fabryki | I2C |
| --- | --- | --- | --- | --- | --- |
| JP1 | masa | BS1, pin 11 | +3V3 | 1–2 | przeciąć 1–2, zlutować 2–3 |
| JP2 | `EPD_SCK` GPIO19 | D0, pin 18 | `I2C_SCL` GPIO7 | 1–2 | przeciąć 1–2, zlutować 2–3 |
| JP3 | `EPD_MOSI` GPIO18 | D1, pin 19 | `I2C_SDA` GPIO6 | 1–2 | przeciąć 1–2, zlutować 2–3 |
| JP4 | D2, pin 20 | D1, pin 19 | — | otwarta | zwarta |

Kropla cyny na wszystkich trzech polach JP2 albo JP3 zwiera linię SPI z magistralą I2C. Wtedy milknie też ekspander i ładowarka. SCL i SDA zostają osobnymi sieciami: między JP2.2 a JP3.2 ma być przerwa.

Zworek nie przekłada się pod napięciem. Kołyska wyłączona, USB odłączone, bateria wypięta. Przed dotknięciem taśmy warto najpierw dotknąć masy, na przykład obudowy gniazda USB.

### Zasilanie

`VIN_LDO` jest za kołyską J3, na wejściu stabilizatora U4. Wyłączona kołyska odcina i VBAT szkła, i +3V3. VDD i VBAT pojawiają się razem. VCC powstaje później, dopiero po komendzie pompy i `0xAF`, więc kolejność „najpierw VDD, potem VCC” z rozdziału 4.2.1 trzyma się sama.

Ścieżka VBAT idzie warstwą wewnętrzną wzdłuż dolnej krawędzi i ma kilkadziesiąt milimetrów. Przy pinie 6 jest dlatego 4,7 µF. Rysunek 1.6.2 podaje w tym miejscu 1 µF.

### Wpięcie taśmy

J10 ma zamek od tyłu gniazda: taśma wchodzi od przodu, dźwignia jest z tyłu.

1. Podnieść dźwignię paznokciem albo plastikową szpatułką.
2. Przełożyć ogon przez otwór w płytce łagodnym łukiem. Karta nie podaje minimalnego promienia. Załamanie przy krawędzi szkła i przy usztywnieniu psuje taśmę.
3. Pin 1 taśmy po stronie znaczka pin 1 przy J10.
4. Wsunąć usztywnienie prosto, do oporu, i opuścić dźwignię. Lekkie pociągnięcie taśmy nie może jej wyciągnąć.
5. Folię ze szkła zdjąć przy wkładaniu w obudowę.

Kroki przekładania zworek, pomiary i objawy ciemnego ekranu są w [instrukcji OLED](../../docs/src/user-guide/oled.md).

## Inicjalizacja

Komendy z rozdziału 4.4 karty. Kolumna „pompa” jest tą dla longfreda. Wartości „VCC z zewnątrz” gaszą albo przyciemniają to szkło, bo pompa wtedy nie wstaje.

| Krok | Komenda | Pompa wewnętrzna | VCC z zewnątrz |
| --- | --- | --- | --- |
| Wyłączenie obrazu | `0xAE` | | |
| Zegar | `0xD5, 0x80` | | |
| Multipleks | `0xA8, 0x3F` | 64 wiersze | |
| Offset | `0xD3, 0x00` | | |
| Linia startu | `0x40` | | |
| Pompa | `0x8D` | `0x14` | `0x10` |
| Odbicie kolumn | `0xA1` | | |
| Kierunek COM | `0xC8` | | |
| Układ COM | `0xDA, 0x12` | | |
| Kontrast | `0x81` | `0xCF` | `0x9F` |
| Precharge | `0xD9` | `0xF1` | `0x22` |
| VCOMH | `0xDB, 0x40` | | |
| Treść z RAM | `0xA4` | | |
| Obraz normalny | `0xA6` | | |
| Wyczyszczenie RAM | | | |
| Włączenie obrazu | `0xAF` | po ustabilizowaniu VCC, karta daje 100 ms | |

Kolejność włączenia z 4.2.1: VDD, `0xAE`, inicjalizacja, czyszczenie, włączenie VCC, 100 ms, `0xAF`. Przy pompie wewnętrznej „włączenie VCC” jest komendą `0x8D, 0x14`. Wyłączenie: `0xAE`, zejście VCC, 100 ms na rozładowanie panelu, potem zejście VDD.

RES# w stanie niskim ustawia, między innymi: obraz wyłączony, tryb 128×64, zwykłe mapowanie (SEG0 na kolumnę 0, COM0 na wiersz 0), licznik kolumn na 0, kontrast 0x7F, tryb równoważny `0xA4`. R45 trzyma RES# wysoko. Impuls niskiego stanu daje firmware na GPIO22.

Wejść nie wolno wysterować, gdy VDD jest wyłączone. Karta każe też co jakiś czas powtórzyć komendy i treść RAM, gdy w obudowie jest dużo zakłóceń.

## Firmware pilota

Stan kodu w dniu tej noty:

- Sterownik w `ui/display.rs` to SSD1306 po I2C, adres `OLED_I2C_ADDRESS = 0x3C`.
- `variant-longfred-v1` ma `PanelSize = DisplaySize128x32`. Multipleks i układ COM idą wtedy pod 32 wiersze. To szkło chce `0xA8, 0x3F` i `0xDA, 0x12`.
- Sterownika SPI dla J10 w tym wariancie nie ma. Zworki z fabryki zostawiają szkło w SPI, a firmware odpytuje magistralę I2C.

Żeby ten panel zagrał z dzisiejszym firmware, zworki muszą być w I2C, a bufor i inicjalizacja muszą być 128×64 z pompą `0x8D, 0x14`. Adres 0x3C jest ten sam co u OLED 0,91" na J5. Na płytce i tak siedzi jeden wyświetlacz.

Przy I2C skan magistrali pokazuje 0x20 i 0x21 (ekspandery), 0x6B (ładowarka) i 0x3C (to szkło). Brak samych 0x20, 0x21 i 0x6B oznacza zwarcie na JP2 albo JP3.

## Obchodzenie się

Szkło pęka od uderzenia. Polaryzator rysuje się miękko. Brud zbiera się taśmą klejącą w rodzaju Scotch 810. Woda, ketony, alkohole i rozpuszczalniki aromatyczne matowią polaryzator.

Wilgoć na elektrodach przy włączonym prądzie je zżera. Moduł trzyma się w worku antystatycznym, z dala od słońca i od temperatury poniżej 0 °C. Przed montażem rozładować siebie o masę. Folia ochronna przy zdzieraniu sama potrafi naelektryzować szkło.

Karta zaleca bezpiecznik 0,5 A na VDD. Na pilocie VDD jest za stabilizatorem 3,3 V, a prąd logiki to setki mikroamperów. Osobnego bezpiecznika przy J10 nie ma.

Organika ze stłuczonego panelu nie jest do wdychania ani do połykania. Zużyte szkło idzie jako odpad elektroniczny.
