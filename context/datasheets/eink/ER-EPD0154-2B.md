# ER-EPD0154-2B

Panel e-papieru 1,54", 200 × 200, czarny na białym, sterownik SSD1681, taśma FPC 24 piny ze stykiem od góry. Obraz zostaje po odłączeniu zasilania. Świeci odbitym światłem, bez podświetlenia.

Producent: EastRising (BuyDisplay). Numer zamówienia: **ER-EPD0154-2B**.

- Karta produktu: [1,54" e-paper 200×200, biały i czarny](https://www.buydisplay.com/1-54-inch-epaper-200x200-spi-e-ink-display-panel-white-black)
- Karta panelu, rew. 1.0 z 20 maja 2020: [ER-EPD0154-2](https://www.buydisplay.com/download/manual/ER-EPD0154-2_Datasheet.pdf). Obrys jest na arkuszu **3.1**, pinout na stronie 7.
- Sterownik, podgląd Solomon: [SSD1681](https://www.buydisplay.com/download/ic/SSD1681.pdf). Pompa, napięcia i sekwencja są w tej karcie. Karta EastRising ich nie podaje.

Ta nota jest z 14 listopada 2026. Rysunki poniżej są przerysem liczb z arkusza 3.1. Przy sporze liczy się PDF. Plan wpięcia surowego szkła na płytkę: [plans/eink.md](../../plans/eink.md).

## Co z tego wynika dla pilota

To surowy panel. Pompy ładunku na taśmie nie ma: piny GDR, RESE, VGH, VGL, VSH i VSL wychodzą na zewnątrz i chcą dławika, klucza, diod i kondensatorów obok gniazda.

Na schemacie longfred-v1a tego gniazda nie ma. Jest goldpin **J5** (2×5, raster 2,54 mm) z sześcioma liniami SPI e-papieru oraz +3V3 i masą. Surowa taśma 24 pin w J5 nie wejdzie. J5 może przyjąć moduł albo adapter, który pompę ma już u siebie. Wymagania płytki opisują w tym miejscu inny panel, 18-pinowy, z boostem na adapterze ([001-requirements.md](../../plans/001-requirements.md)). Ten wyrób ma 24 piny i SSD1681.

Plan [eink.md](../../plans/eink.md) dokłada gniazdo J11 i pompę przy nim. Tych części na schemacie nie ma. Poniższa mapa mówi, które sieci już są i czego panel jeszcze żąda.

Na płytce jest naraz jeden wyświetlacz. Przy tym szkle J9 i J10 zostają puste. Piny 3 i 4 J5 to I2C i ten panel ich nie używa.

Oś 37,32 mm jest dłuższa niż szerokość płytki zapisana w planie (35,35 mm). Szkło zostaje w obudowie, ogon przechodzi otworem.

Firmware `variant-longfred-v1` rysuje SSD1306 po I2C. GPIO18–23 są nazwane pod e-papier w `longfred_v1.rs` i dziś nie rysują tego panelu. Sterownika SSD1681 w drzewie nie ma.

## Który panel

Karta serii ER-EPD0154-2 ma jeden pinout i jeden obrys dla trzech barw. Przebieg fali w OTP jest osobny dla każdego pigmentu. Do pilota jest wariant czarno-biały.

| Numer | Barwa | Uwagi |
| --- | --- | --- |
| ER-EPD0154-2B | czarny na białym | ten wyrób |
| ER-EPD0154-2R | czerwony, biały, czarny | ten sam rysunek serii, inna fala |
| ER-EPD0154-2Y | żółty, biały, czarny | ten sam rysunek serii, inna fala |
| ER-EPD0154-2-5070 | z shieldem Arduino | moduł, nie gołe szkło |
| ER-EPD0154-2-5103 | z HAT Raspberry Pi | moduł, nie gołe szkło |

Sklep obiecuje dostawę przez co najmniej 10 lat od 2020. Masa samego szkła w karcie nie występuje. 25 g na stronie sklepu to masa brutto przesyłki.

## Wymiary

Widok od strony obrazu. Pin 1 jest z lewej, ogon zwisa w dół, złocenia są po tej samej stronie co obraz. Tak czyta to stopka footprintu `longfred:EPD_ER-EPD0154-2B_31.8x37.32mm`.

![Wymiary ER-EPD0154-2B](img/er-epd0154-2b-wymiary.svg)

![Grubość i koniec taśmy](img/er-epd0154-2b-fpc.svg)

| Wielkość | Wymiar | Skąd |
| --- | --- | --- |
| Obrys | 31,80 ± 0,2 × 37,32 ± 0,2 mm | arkusz 3.1 |
| Grubość bez folii maskującej | 0,90 ± 0,1 mm | arkusz 3.1, „without MF” |
| Obszar czynny | 27,00 ± 0,1 × 27,00 ± 0,1 mm | arkusz 3.1 |
| Raster piksela | 0,135 × 0,135 mm | 200 × 0,135 = 27,00 |
| Przekątna obszaru czynnego | 38,2 mm, czyli 1,50" | katalog podaje 1,54" |
| Margines poziomy | 2,40 mm z każdej strony | (31,80 − 27,00) / 2 |
| Folia FPC | 0,10 ± 0,03 mm | arkusz 3.1 |
| Koniec taśmy | szerokość 12,50 ± 0,1 mm | arkusz 3.1 |
| Raster styków | 0,50 ± 0,03 mm, 24 piny | skrajne 11,50 ± 0,05 mm |
| Palec | 0,15 ± 0,03 mm | arkusz 3.1 |
| Usztywnienie PI | grubość 0,2 mm | arkusz 3.1 |
| Stos na stykach, z PI | 0,30 ± 0,03 mm | arkusz 3.1 |
| Ogon poza szkłem | 14,30 mm | odczyt arkusza 3.1 |
| Długość usztywnienia | 3,5 mm | odczyt tego samego rysunku w stopce footprintu |
| Złącze w tabeli 2.1 | 24 piny, 0,5 mm, SMD, poziome, styk od góry | karta EastRising |

Pole widoczne na stronie sklepu jest równe obszarowi czynnemu, 27,00 × 27,00 mm. Osobnego pola karta nie rozpisuje. Kwadrat 27 mm jest na rysunku powyżej na środku obrysu. Poziomy margines 2,40 mm wynika z liczb. Pionowe odsunięcie rysunek 3.1 podaje dodatkowymi wymiarami, których tekst karty nie rozkłada na współrzędne.

Rysunek oznacza strefę gięcia („bending area, soft process”) i nie podaje promienia. Ogon idzie łagodnym łukiem. Załamanie przy krawędzi szkła i przy usztywnieniu psuje taśmę.

## Obraz i temperatura

Panel odbija światło. Kąt widzenia z karty: 85° w lewo, w prawo, w górę i w dół. Kontrastu i luminancji karta nie podaje. 80 cd/m² na stronie sklepu jest polem szablonu i nie jest światłem tego panelu. Czytelność w słońcu karta potwierdza.

| | ER-EPD0154-2B |
| --- | --- |
| Praca | 0 °C do 40 °C |
| Składowanie | 0 °C do 40 °C |
| Wilgotność, maksimum absolutne | 90%, i tylko do 60 °C |
| Warunek z rozdziału 7.6 | 40 °C i 50% RH |

Okno 0–40 °C jest ograniczeniem folii, nie samego krzemu. SSD1681 jako kość ma pracę −40 °C do 85 °C i składowanie −65 °C do 150 °C. Przy tym panelu obowiązuje węższe okno z karty EastRising. Poniżej 0 °C karta opisuje krzepnięcie i pęcherze. Pilot noszony zimą jest poza tą specyfikacją.

Obraz trzyma się bez zasilania. Długo ten sam rysunek zostawia poświatę. Po przerwie wraca.

## Parametry elektryczne

Napięcia względem VSS = 0 V. Pierwsza tabela jest z karty panelu, druga z karty SSD1681. Tam, gdzie panel milczy, obowiązuje sterownik.

### Maksimum absolutne panelu

| Wielkość | Min | Maks |
| --- | --- | --- |
| VCI i VDDIO | −0,5 V | 6,0 V |
| Wejście logiczne | −0,3 V | VDDIO + 0,3 V |

SSD1681 podaje wejście −0,5 V do VDDIO + 0,5 V i VCI −0,5 V do 6,0 V. Węższe liczby są z karty panelu.

### Zalecane

| Wielkość | Symbol | Min | Typ | Maks | Uwagi |
| --- | --- | --- | --- | --- | --- |
| Zasilanie | VCI | 2,2 V | 3,0 V | 3,7 V | na płytce +3V3, wewnątrz zakresu |
| Logika interfejsu | VDDIO | | | | zwarte z VCI |
| Rdzeń | VDD | 1,7 V | 1,8 V | 1,9 V | wyjście regulatora, pin 18 |
| Wejście wysokie | VIH | 0,8×VDDIO | — | VDDIO | przy 3,3 V próg to 2,64 V |
| Wejście niskie | VIL | 0 | — | 0,2×VDDIO | przy 3,3 V próg to 0,66 V |
| Wyjście wysokie | VOH | 0,9×VDDIO | — | — | 100 µA |
| Wyjście niskie | VOL | 0 | — | 0,1×VDDIO | 100 µA |
| Prąd odświeżenia | I UPDATE | — | 2 mA | — | karta panelu, bez maksimum |
| Prąd czuwania panelu | I STANDBY | — | — | 3 µA | karta panelu |
| OTP | VPP | 7,25 V | 7,5 V | 7,75 V | pin 19 zostaje otwarty |

+3V3 z NCV8177 mieści się w 2,2–3,7 V z zapasem. Progi przy 3,3 V spotykają się z GPIO ESP32-C6 z tej samej szyny.

Prąd 2 mA to średnia odświeżenia, nie impuls klucza. Tabela 12-1 wymiaruje dławik, MOSFET i diody na 500 mA. Ta pętla zostaje przy gnieździe i na szynę +3V3 wychodzi jako krótki impuls, a nie jako 500 mA ciągłe.

Uśpienie samego sterownika, bez obciążenia wyjść: tryb 1 typowo 1 µA (RAM zostaje, nie da się go czytać), tryb 2 typowo 0,7 µA (RAM znika). Obraz na folii zostaje w obu, bo folia nie potrzebuje napięcia, żeby trzymać pigment. Po komendzie `0x10` wyjście z uśpienia robi sprzętowy reset.

### Napięcia, które robi pompa

To wyjścia. Kondensator przy każdym, do masy, przy gnieździe. Na płytkę ich nie prowadzić.

| Pin | Sieć | Zakres z karty SSD1681 | Typ w pomiarze |
| --- | --- | --- | --- |
| 21 | VGH | 10 V do 20 V | 20 V |
| 23 | VGL | −VGH | −20 V |
| 20 | VSH1 | 2,4 V do 17 V | 15 V |
| 5 | VSH2 | 2,4 V do 17 V, nie wyżej niż VSH1 | 5 V |
| 22 | VSL | −17 V do −9 V | −15 V |
| 24 | VCOM | składowa stała −3,0 V do −0,2 V | −2 V |

Bramki panelu sięgają ±20 V, a suma międzyszczytowa 40 V. Stąd kondensatory na VGH, VGL, VSH i VSL są na 25 V, a diody i klucz na co najmniej 30 V.

## Pompa

Rysunek 12-1 i tabela 12-1 karty SSD1681. Wartości mogą się zmienić z obciążeniem folii. Solomon każe je sprawdzić na docelowym panelu.

| Element | Wartość | Dokąd |
| --- | --- | --- |
| C0 | 1 µF, X5R albo X7R, 6 V lub 25 V | VCI → masa |
| C1 | 1 µF, X5R albo X7R, 6 V lub 25 V | VDD → masa |
| C2 | 1 µF, X5R albo X7R, 25 V | VGH → masa |
| C3 | 1 µF, X5R albo X7R, 25 V | kondensator latający pompy ujemnej |
| C4 | 1 µF, X5R albo X7R, 25 V | VGL → masa |
| C5 | 1 µF, X5R albo X7R, 25 V | VSH1 → masa |
| C6 | 1 µF, X5R albo X7R, 25 V | VSH2 → masa |
| C7 | 1 µF, X5R albo X7R, 25 V | VSL → masa |
| C8 | 1 µF, X7R, 25 V | VCOM → masa |
| R1 | 2,2 Ω, 1%, co najmniej 0,05 W | RESE → masa |
| L1 | 47 µH, prąd do 500 mA | +3V3 → węzeł klucza. CDRH2D18 albo LDNP-470NC |
| Q1 | NMOS, Vds ≥ 30 V, Vgs(th) typ. 0,9 V i maks. 1,3 V, Rds(on) ≤ 2,1 Ω przy 2,5 V | bramka GDR, dren węzeł klucza, źródło RESE. Si1304BDL albo NX3008NBK |
| D1–D3 | Schottky, Vr ≥ 30 V, If ≥ 500 mA, Vf ≤ 430 mV | MBR0530. D1 na VGH, D2 i D3 na pompę ujemną |

```
+3V3 ---- L1 ---- węzeł klucza ---- D1 (anoda→katoda) ---- VGH ---- C2 ---- masa
                      |  |
                      |  C3
                      |  |
                      |  +---- D2 (anoda→katoda) ---- masa
                      |  |
                      |  +---- D3 (katoda) ; anoda D3 = VGL ---- C4 ---- masa
                      |
                     dren Q1
                     bramka = GDR (pin 2)
                     źródło = RESE (pin 3) ---- R1 2,2 Ω ---- masa
```

Plan J11 rozpisuje te elementy jako L5, Q2, D4–D6, R46 i C36–C44. C36 na dzisiejszym schemacie jest już kondensatorem pompy OLED, więc te numery są propozycją planu, a nie częściami na płytce. Jedna obsada wyświetlacza i tak wyklucza drugą.

## Interfejs

BS1 wybiera SPI. Na planie BS1 jest na masie, bez zworki.

| BS1 (pin 8) | Tryb |
| --- | --- |
| 0, masa | 4-wire SPI, bajt 8-bit, D/C# osobno |
| 1, +3V3 | 3-wire SPI, 9 bitów, D/C# na stałe nisko |

Zapis 4-wire: bity wchodzą na SDA przy narastającym zboczu SCL, od D7 do D0. D/C# trzyma poziom przez cały bajt. CS# jest aktywne nisko.

Pin 13 karta EastRising nazywa CSL, karta Solomon SCL. To zegar. Pin 14 SDA to dane SPI w obie strony przy odczycie statusu. Do rysowania wystarcza zapis. To nie jest magistrala I2C płytki.

BUSY jest wyjściem. Wysoki poziom znaczy, że kontroler rysuje falę, czyta temperaturę, liczy CRC albo pisze OTP. W tym czasie SPI milczy. Po skończeniu BUSY opada.

Zegar zapisu do 20 MHz, odczytu do 2,5 MHz (VDDIO 2,2–3,7 V, 25 °C, 20 pF). Czasy setupu w tabeli 11-1 są TBD, więc karta nie daje nanosekund do wstawienia w sterownik. Kilka megaherców zapisu jest wewnątrz 20 MHz.

Jedna płaszczyzna 200 × 200 to 5000 bajtów, bit na piksel. Sekwencja z rysunku 8-1 pisze RAM komendami `0x24` i `0x26`. Druga płaszczyzna w sterowniku nazywa się RED. Przy panelu czarno-białym nie ma czerwonego pigmentu. Fala w OTP decyduje, jak obie płaszczyzny schodzą na czarny i biały.

Czujnik temperatury jest w kontrolerze. TSCL i TSDA zostają otwarte. Gdyby szły na zewnątrz, chcą własnych pull-upów. To osobny port, obok magistrali `I2C_SCL` i `I2C_SDA`.

## Pinout

Numer pinu jest numerem palca. Pin 1 z lewej, gdy obraz jest do góry, a ogon w dół.

| Pin | Nazwa | Funkcja |
| --- | --- | --- |
| 1 | NC | otwarty. Osobno od pinu 4 |
| 2 | GDR | bramka klucza pompy |
| 3 | RESE | źródło klucza i rezystor 2,2 Ω |
| 4 | NC | otwarty. Osobno od pinu 1 |
| 5 | VSH2 | dodatnie źródło, kondensator do masy |
| 6 | TSCL | zegar czujnika temperatury. Otwarty |
| 7 | TSDA | dane czujnika. Otwarty |
| 8 | BS1 | masa, 4-wire SPI |
| 9 | BUSY | GPIO23, `EPD_BUSY` |
| 10 | RES# | GPIO22, `EPD_RST` |
| 11 | D/C# | GPIO21, `EPD_DC` |
| 12 | CS# | GPIO20, `EPD_CS` |
| 13 | CSL | GPIO19, `EPD_SCK` |
| 14 | SDA | GPIO18, `EPD_MOSI` |
| 15 | VDDIO | +3V3, zwarte z pinem 16 |
| 16 | VCI | +3V3, zasilanie kości i początek dławika |
| 17 | VSS | masa |
| 18 | VDD | wyjście 1,8 V, kondensator do masy |
| 19 | VPP | otwarty |
| 20 | VSH1 | dodatnie źródło, kondensator do masy |
| 21 | VGH | dodatnia bramka, do 20 V |
| 22 | VSL | ujemne źródło, do −17 V |
| 23 | VGL | ujemna bramka, około −VGH |
| 24 | VCOM | kondensator X7R do masy |

## Podłączenie do longfred-v1a

![Sygnały J5 i pompa, której płytka jeszcze nie ma](img/er-epd0154-2b-longfred.svg)

### Co już jest

J5, `PinHeader_2x05_P2.54mm_Vertical`, jest DNP i lutuje się przy składaniu. Numery jak w listwie 1×10. Na płytce nieparzyste i parzyste leżą w dwóch rzędach.

| Pin J5 | Sieć | Pin taśmy tego panelu |
| --- | --- | --- |
| 1 | GND | 17 VSS, oraz masa pompy |
| 2 | +3V3 | 15 VDDIO i 16 VCI |
| 3 | `I2C_SCL` | panel tego nie bierze |
| 4 | `I2C_SDA` | panel tego nie bierze |
| 5 | `EPD_SCK` | 13 CSL |
| 6 | `EPD_MOSI` | 14 SDA |
| 7 | `EPD_CS` | 12 CS# |
| 8 | `EPD_DC` | 11 D/C# |
| 9 | `EPD_RST` | 10 RES# |
| 10 | `EPD_BUSY` | 9 BUSY |

J9 niesie pięć linii SPI i nie niesie BUSY. Do tego panelu potrzebny jest BUSY, więc J9 sam nie wystarcza.

GPIO są w `longfred/crates/firmware/src/board/variants/longfred_v1.rs`: MOSI 18, SCK 19, CS 20, DC 21, RST 22, BUSY 23.

### Czego na płytce brakuje

Gniazdo 24 pin, raster 0,5 mm, styk od góry albo z obu stron, taśma o grubości końca 0,30 mm. Plan wskazuje Hirose FH34SRJ-24S-0.5SH. FH12 ma styk od dołu i tej taśmy nie złapie. Opcja na stronie sklepu to osobne ZIF 24 pin, 0,5 mm. Na płytce jej nie ma.

Do tego cała pompa z tabeli wyżej. VDD, VGH, VGL, VSH1, VSH2, VSL, VCOM, GDR i RESE zostają przy gnieździe.

Wejść nie wysterować, gdy VCI jest wyłączone. Taśmy nie wpinać przy włączonej kołysce. Przed dotknięciem ogona rozładować się o masę.

## Sekwencja z karty SSD1681

Rysunek 8-1. Fala siedzi w OTP i dobiera się do temperatury. Poza 0–40 °C ta folia nie ma już okna z karty EastRising, nawet jeśli kość ma LUT na szerszy zakres.

1. Podać VCI. Odczekać 10 ms.
2. Ustawić SPI, impuls RES#, komenda `0x12` (reset programowy), 10 ms.
3. Wyjście bramek `0x01`, okno RAM `0x11`, `0x44`, `0x45`, ramka `0x3C`.
4. Odczyt temperatury `0x18`, załadowanie LUT z OTP (`0x22`, `0x20`). Czekać, aż BUSY opadnie.
5. Zapis obrazu: adres `0x4E`, `0x4F`, dane `0x24` i `0x26`. Soft-start `0x0C`. Odświeżenie `0x22`, `0x20`. Czekać na BUSY.
6. Głębokie uśpienie `0x10`, potem zdjąć zasilanie.

Dana `0x01` przy `0x10` to uśpienie 1 (RAM zostaje, odczyt nie). Dana `0x03` to uśpienie 2 (RAM znika). BUSY po tej komendzie zostaje wysoki. Wyjście to sprzętowy reset. Przerywanie odświeżenia, gdy BUSY jest wysoki, psuje obraz.

## Firmware pilota

- Sterownik obrazu to SSD1306 po I2C, adres 0x3C, bufor 128×32.
- Komentarz przy GPIO18–23 mówi wprost, że linie e-papieru są wolne, dopóki siedzi OLED, i nie wolno ich zająć pod nawigację.
- Sterownika SSD1681, oczekiwania na BUSY i zapisu 5000-bajtowej płaszczyzny w tym wariancie nie ma.

Sam montaż panelu ekranu nie zapali.

## Obchodzenie się

Szkło pęka od uderzenia. Powierzchnia rysuje się miękko. Kurz zdejmuje się suchą miękką szmatką. Przy mocniejszym zabrudzeniu karta dopuszcza izopropanol. Woda, aceton, toluen i etanol polaryzatorowi szkodzą. Ślina i krople wody zdejmowane od razu.

NC zostają otwarte. Odwrotna polaryzacja VDD względem VSS, nawet krótka, jest poza maksimum. Zasilanie ma być bez szpilek powyżej 6 V na VCI.

Wilgoć na stykach przy włączonym prądzie je zżera. Składowanie w worku, z dala od słońca i od temperatury poniżej 0 °C. Folia ochronna przy zdzieraniu elektryzuje panel. Ciało i groty mają być na masie. Wilgotność stanowiska około 50–60%.

Płyn z pękniętego panelu zmywa się wodą z mydłem. Nie jest do połykania. Zużyty panel idzie jako odpad elektroniczny.
