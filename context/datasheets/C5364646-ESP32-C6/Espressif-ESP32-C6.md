# ESP32-C6

Goły SoC Wi-Fi 6, Bluetooth LE i 802.15.4 w QFN-40, 5 × 5 mm, bez flasha w obudowie. Na longfred-v1a to **U1**. Flash jest obok, jako U2. Antena idzie na J4 przez sieć CLCCL.

Producent: Espressif Systems. Numer fabryczny z tabeli zamówień karty: **ESP32-C6** (wiersz bez flasha w obudowie, QFN40). LCSC: [C5364646](https://www.lcsc.com/product-detail/C5364646.html).

- Karta serii, wersja 1.6: [ESP32-C6 Series Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-c6_datasheet_en.pdf). Liczby poniżej są z tej wersji.
- Szczegóły rejestrów: ESP32-C6 Technical Reference Manual, osobny dokument.

Ta nota jest z 15 listopada 2026.

## Co z tego wynika dla pilota

W tabeli zamówień wiersz **ESP32-C6** to QFN40, zakres −40 °C do 105 °C, rewizje krzemu v0.0 / v0.1 / v0.2, bez flasha w obudowie. Wiersze ESP32-C6FH4 i FH8 są w QFN32 i mają flash w środku. Na płytce siedzi wiersz QFN40, a 8 MB jest w U2.

Karta, rozdział zegara: czip **nie pracuje bez zewnętrznego kwarcu**. Źródło szybkiego zegara to 40 MHz. Y1 jest więc częścią startu, nie opcją.

Wszystkie szyny zasilania (VDDA1, VDDA2, VDDA3P3, VDDPST1, VDDPST2, VDD_SPI jako wejście) mają ten sam zalecany zakres: 3,0 V do 3,6 V, typ 3,3 V. Daje je U4. Maksimum absolutne pinów zasilania to 3,6 V. Przy paleniu eFuse napięcie na VDDPST2 ma zostać do 3,3 V.

USB device to GPIO12 (D−, pin 18) i GPIO13 (D+, pin 19), zasilane z VDDPST2. Szeregowo stoją R3 i R4 po 22 Ω, a przed nimi USBLC6-2SC6.

Pin 1 na karcie nazywa się ANT. Na schemacie ta sieć to LNA_IN. Dalej idzie C14, L1, C15, C16 i L3, dopasowanie z checklisty Espressifa, w 0201, i gniazdo J4.

GPIO8 (pin 14) jest pinem strappingu. Joint Download Boot chce GPIO8 = 1, stąd R32, 10 kΩ do +3V3.

## Obudowa

QFN40, 5 × 5 mm, z padem termicznym. 30 GPIO. Flash zewnętrzny bierze sześć pinów SPI (CS, Q, WP, HD, CLK, D), na płytce przez zwory R23–R28.

| Pin | Nazwa | Na longfred-v1a |
| --- | --- | --- |
| 1 | ANT | sieć CLCCL, na schemacie LNA_IN, potem J4 |
| 2, 3 | VDDA3P3 | +3V3, bulk C5 |
| 4 | CHIP_PU | /EN, R19, SW17, C11 |
| 5 | VDDPST1 | +3V3, C6 |
| 14 | GPIO8 | R32 do +3V3, Joint Download Boot |
| 18 | GPIO12, USB_D− | R4, D1, J1 |
| 19 | GPIO13, USB_D+ | R3, D1, J1 |
| 20–22, 24–26 | SPI flash | U2 przez R23–R28 |
| 23 | VDD_SPI | C12, 1 µF; flash 3,3 V |
| 28 | VDDPST2 | +3V3, C10 |
| 37, 40 | VDDA1, VDDA2 | +3V3, C17 |
| 38, 39 | XTAL_N, XTAL_P | Y1; pin 39 przez L2 |

VDD_SPI zasilany z VDDPST2 ma wewnętrzny rezystor typowo **3 Ω** (tabela 5-3, wiersz dla flasha 3,3 V). Przy prądzie odczytu flasha z karty U2 (typowo 12 mA, maks. 20 mA przy 133 MHz, Quad) spadek na tym rezystorze jest rzędu dziesiątek miliwoltów. Minimum U2 to 2,7 V, szyna ma 3,3 V.

## Zasilanie

Tabela 5-1, maksimum absolutne. Tabela 5-2, warunki zalecane. Pomiar prądów: 3,3 V, 25 °C. Prąd nadawania jest przy wypełnieniu 100 %.

| Wielkość | Min | Typ | Maks |
| --- | --- | --- | --- |
| Piny zasilania, maksimum absolutne | −0,3 V | — | 3,6 V |
| VDDA, VDDPST1, VDDPST2, VDD_SPI | 3,0 V | 3,3 V | 3,6 V |
| Skumulowany prąd wejściowy IVDD | 0,5 A | — | — |
| Skumulowany prąd wyjść IO, maksimum absolutne | — | — | 1000 mA |
| Temperatura otoczenia | −40 °C | — | 105 °C |
| Składowanie | −40 °C | — | 150 °C |

0,5 A w kolumnie minimum IVDD jest tym samym rzędem co limit U4 (500 mA). Szczyt nadawania Wi-Fi z tabeli 5-7 mieści się pod tym sufitem, z zapasem, który znika, gdy dołożą się ekspandery, OLED i ładowarka.

## Wejścia i wyjścia

Tabela 5-4, 3,3 V, 25 °C. VDD to napięcie danej domeny.

| Wielkość | Min | Typ | Maks | Warunki |
| --- | --- | --- | --- | --- |
| VIH | 0,75 × VDD | — | VDD + 0,3 V | |
| VIL | −0,3 V | — | 0,25 × VDD | |
| IIH, IIL | — | — | 50 nA | |
| IOH | — | 40 mA | — | VDD 3,3 V, VOH ≥ 2,64 V, PAD_DRIVER = 3 |
| IOL | — | 28 mA | — | VDD 3,3 V, VOL = 0,495 V, PAD_DRIVER = 3 |
| Pull-up wewnętrzny | — | 45 kΩ | — | |
| Pull-down wewnętrzny | — | 45 kΩ | — | |
| Pojemność pinu | — | 2 pF | — | |
| Zwolnienie resetu, CHIP_PU | 0,75 × VDD | — | VDD + 0,3 V | |
| Reset, CHIP_PU | −0,3 V | — | 0,25 × VDD | |

Progi TCA9555 i SSD1306 liczą się od tego samego 3,3 V. 0,75 × 3,3 V to 2,48 V. Wyjście wysokie ekspandera przy VCC 3,3 V jest powyżej tego progu.

## Prąd

Tabela 5-7, Wi-Fi 2,4 GHz, szczyt. Tabela 5-8 i 5-9, BLE i 802.15.4. Tabela 5-11, tryby niskiego poboru, wartości typowe.

| Tryb | Warunek | Prąd |
| --- | --- | --- |
| TX Wi-Fi | 802.11b, 1 Mb/s, 21,0 dBm | 354 mA |
| TX Wi-Fi | 802.11g, 54 Mb/s, 19,5 dBm | 300 mA |
| TX Wi-Fi | 802.11n HT20 MCS7, 18,5 dBm | 280 mA |
| TX Wi-Fi | 802.11ax MCS9, 16,5 dBm | 252 mA |
| RX Wi-Fi | 802.11b/g/n HT20 | 78 mA |
| RX Wi-Fi | 802.11n HT40 | 82 mA |
| TX BLE | 20,0 dBm | 315 mA |
| TX BLE | 0 dBm | 130 mA |
| TX 802.15.4 | 20,0 dBm | 305 mA |
| Light-sleep | CPU i radio wyłączone, zegary peryferiów stoją, GPIO w wysokiej impedancji | 180 µA |
| Light-sleep | CPU, radio i peryferia wyłączone, GPIO w wysokiej impedancji | 35 µA |
| Deep-sleep | zegar RTC i pamięć LP włączone | 7 µA |
| Power-off | CHIP_PU nisko | 1 µA |

Karta podaje też sufity mocy: do +21 dBm dla 802.11b, do +19,5 dBm dla 802.11ax, tryb wysokiej mocy do 20 dBm. Antena Airgain N2420 ma zysk szczytowy 3,3 dBi. Limit EIRP 20 dBm w 2,4 GHz jest w [002-sbom.md](../../plans/002-sbom.md) §6.1. Tabela mocy w firmware ma zostać poniżej maksimum czipa.

## Radio i zegar

Jedna antena na Wi-Fi, BLE i 802.15.4. Pasmo 2,4 GHz. Impedancja toru, którą stroi CLCCL, jest 50 Ω, tak samo jak J4 i antena.

Kwarc zewnętrzny jest obowiązkowy. Y1 to Seiko Epson TSX-3225, 40,000000 MHz, CL 12 pF. Obciążenie na płytce dają C7 i C8 po 15 pF C0G plus pojemność ścieżek. Szeregowo na XTAL_P stoi L2, 24 nH.
